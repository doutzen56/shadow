# 跨租户本金清算 · 确认方案与实现说明

| 项 | 内容 |
| --- | --- |
| 项目 | HX.Matching |
| 关联总计划 | `cross-tenant-matching-v2-final.md`（旧 v2-plan / contracts 已废止） |
| 状态 | 已确认（方案冻结）；枚举存库改字符串见总定稿 §2，本专章业务口径不变 | |
| 实现状态 | **已落地代码**（2026-12-05）：`CrossMatchPrincipalSettleService` + 索引本金列 + Coordinator/Release/Settle/Orphan；公共库 DDL 已并入 `2026-12-04_cross_match_v2_public.sql`；场景验收另开 |
| 落点 | 类目录跟现网 Cross：`ServiceCore/MultiTenant/CrossMatch`；模型 `Model/.../CrossMatch`；公共库 SQL |

---

## 0. 先消除误区（读完再往下）

| 容易搞错的想法 | 正确口径 |
| --- | --- |
| 租户钱包本金替代商户账 | **否**。商户代收/代付账变仍在各租户库按现网走；钱包是**另一本账**（租户间清算） |
| Cross 还要再扣 MatchingFee | **否**。Cross 只动 `CrossFee*` + `CrossPrincipal*` |
| T0001 全程特殊豁免 | **否**。Cross 上本金/CrossFee 与别的租户一样；**仅 Local 本租户** MatchingFee 豁免保持现网 |
| 预扣 = 数据库冻结列 | **否**。与现 CrossFee 一样：`Balance` 直接减 + 流水；无 Freeze 列 |
| 钱包预扣与写索引同一事务 | **否**。分事务；靠 Refund / Orphan / Release 最终一致 |
| 余额不够只发站内信就算完 | **否**。当下不够 → **本段不成交**；扣后余额&lt;0 → **停撮合**（现网 `wallet:matchStop` + Job/提醒） |
| Conflict 上锁着的本金自动退 | **否**。有索引且 Conflict → **告警人工**；**无索引**孤儿才自动退 |
| 「第二次」= 业务又撮一次 | **否**。第二次 = Job/Outbox **重试**；靠流水唯一键防双花 |

**收方 / 付方（全文固定）**

- **收方** = 代付单所在租户 = 代码 `WithdrawalTenantCode` / `PayoutTenant` → 付 **CrossFee**，收 **本金**  
- **付方** = 代收单所在租户 = 代码 `RechargeTenantCode` / `PayinTenant` → 付 **本金**，收 **CrossFee**

---

## 1. 确认包（全部已定）

| ID | 结论 |
| --- | --- |
| 产品 | 方案 2：公共库租户钱包清算跨租户本金，与商户账并行 |
| P1 | 匹配成功时预扣本金（与 C5 费对称） |
| P2 | 付方本金不足 → 本段失败，可试下一候选 |
| P3 | 完成后争议：按 `CrossMatchId` 自动冲本金；费走产品-争议费 |
| P4 | Cross：T0001 本金/CrossFee 不特殊；Local：T0001 MatchingFee 现网不变 |
| P5 | 详情展示本金清算块 |
| MatchingFee | Cross **不扣** |
| 备资 | 开户钱包 + 线下上分；程序只校验 `Balance` |
| 不足 | 本段不撮；&lt;0 停撮合 + 现网 Job/提醒（文案扩展到租户+平台） |
| Hold 顺序 | **先付方本金，再收方费** |
| 释放 | 必须双退：付方本金 Hold + 收方费 Hold |
| Conflict | 有索引 Conflict 仍 Held → 告警人工；无索引孤儿 → Orphan 自动退 |

---

## 2. 两本账、三笔钱

| 账本 | 表/位置 | Cross 记什么 | 何时动 |
| --- | --- | --- | --- |
| 租户钱包 | 公共库 `hx_tenant_wallet` + `hx_tenant_wallet_ledger` | `CrossPrincipal*`、`CrossFee*` | 匹配预扣 / 结清 / 释放 / 冲正 |
| 商户账 | 各租户库商户余额流水 | 代收+、代付−（现网） | 订单完成等现网时点 |
| MatchingFee | 同上钱包，SubType `MatchingFee*` | **Cross 不写** | 仅 Local 非 T0001 现网路径 |

一笔 Cross 成功后的直觉净效果（金额 100、费率 0.5% → 费 0.50）：

- 付方钱包：−100 本金，+0.50 费  
- 收方钱包：+100 本金，−0.50 费  
- 两边商户账：仍按现网各走各的  

---

## 3. 端到端时序（实现必须按此序）

对齐现网：先扣收方代付额度，再动钱包；钱包侧 **先本金后费**。

```text
① 收方库事务
   扣 RemainMatchingAmount / 累加 CrossMatchedAmount
   写收方 matching
   失败 → 本段结束

② 预检（未写钱包）
   付方 Balance >= 本金金额（= 本段撮合金额）
   收方 Balance >= 撮合费（= Round(金额 × 收方代付费率/100, 2)）
   任一侧不够 → 回滚①，本段失败，可试下一候选
   （不写匹配成功；不进入③）

③ 钱包事务：付方 CrossPrincipalHoldDebit −本金
   OrderNo = CrossMatchId
   失败 → 回滚①

④ 钱包事务：收方 CrossFeeHoldDebit −fee（现 ICrossMatchFeeSettleService.HoldAsync）
   失败 → Refund ③ 的本金，再回滚①

⑤ 公共库事务：插 hx_cross_match_index + 入队 CreatePeer
   写入费字段（现有）+ 本金字段（新增，见 §5）
   失败 → 双 Refund（本金+费），再回滚①
   ※ ③④ 与 ⑤ 不同物理事务；③④ 成功⑤ 前崩溃 → Orphan 自动双退

⑥ Job：CreatePeer 写付方库
   失败重试 → 超限 ReleaseReceiver：
     释放收方额度 + Refund 本金 + Refund 费 + 索引 Cancelled/Conflict

⑦ 审过：Saga=Settling → Outbox SettleWallet
   本金：收方 CrossPrincipalCredit +成交额；多预扣一次 CrossPrincipalHoldRefund 退差额
   费：付方 CrossFeeCredit；多预扣退收方（现逻辑）
   索引 PrincipalSettleStatus / FeeSettleStatus = Settled
   ※ 成功路径不 Refund「已扣住的成交部分」；只退多预扣差额

⑧ 取消 / 审失败（未结清）：Release → 双 Refund
⑨ 已结清后争议：本金 Reverse*；费按产品-争议费；商户账现网入口
```

---

## 4. 幂等（防双花）

| 层 | 规则 |
| --- | --- |
| 流水 | `(TenantCode, OrderNo=CrossMatchId, SubType)` **UNIQUE**（现网费已有；本金共用同一约束） |
| 行为 | Hold / Refund / Credit / Reverse 前先查是否已有该 SubType；有则 **返回成功、不再改 Balance** |
| Outbox | 命令唯一键防重复投递；重试会「第二次调用」，靠流水唯一键兜底 |
| 索引 | `PrincipalSettleStatus` / `FeeSettleStatus` 已 Settled/Refunded/Reversed → 跳过对应步骤 |
| 部分成交退差额 | 每个 CrossMatchId 每种 Refund SubType **只有一条**；金额必须第一次写对 |

---

## 5. 数据模型改动

### 5.1 `TenantWalletSubType` 新增

| 常量 | 租户 | 符号 | 时机 |
| --- | --- | --- | --- |
| `CrossPrincipalHoldDebit` | 付方 | −本金 | 匹配预扣 |
| `CrossPrincipalHoldRefund` | 付方 | + | 失败释放 / 部分成交退差额 |
| `CrossPrincipalCredit` | 收方 | +本金 | 审过结清 |
| `CrossPrincipalReverseDebit` | 收方 | − | 完成后冲正 |
| `CrossPrincipalReverseCredit` | 付方 | + | 完成后冲正 |

接入 `TenantWalletService`：`TradeSubTypes` / `IsDebit` 与 CrossFee 同等登记。

### 5.2 `hx_cross_match_index` 新增列（镜像费字段）

| 列 | 含义 |
| --- | --- |
| `PrincipalAmount` | 结清本金（可小于预扣；部分成交下调） |
| `PrincipalHoldAmount` | 匹配时预扣本金（一般=撮合金额） |
| `PrincipalHoldLedgerId` | 付方 Hold 流水 Id |
| `PrincipalSettleStatus` | 复用 `CrossFeeSettleStatusEnum`：None/Held/Settled/Refunded/Reversed |

DDL：公共库增量脚本（与 `Sql/multi-tenant/` 现风格一致）；索引表 `Version` 乐观锁继续用于结清更新。

### 5.3 Outbox Payload

`CrossMatchOutboxPayload` 增加本金金额字段（或结清时只读索引）；`ReleaseReceiver` / `SettleWallet` 处理时同时动本金。

---

## 6. 代码落点（按现网类扩展）

| 职责 | 建议 |
| --- | --- |
| 本金结算服务 | 新建 `ICrossMatchPrincipalSettleService` / `CrossMatchPrincipalSettleService`，API 镜像费服务：`HoldAsync(payin, id, amount)`、`RefundHoldAsync`、`CreditPayoutAsync`、`SettleAfterReviewAsync`（或并入统一 Settle）、`GetPayinBalanceAsync`、`ReverseAfterDisputeAsync` |
| 编排 | `CrossMatchCoordinator.CommitPublicAsync`：预检双边 → **先 Principal.Hold 再 Fee.Hold** → 写索引（带本金字段）→ 失败双 Refund |
| 释放 | `CrossMatchReleaseReceiverHandler`：现有费 Refund **之外** 调本金 Refund（付方） |
| 结清 | `SettleAfterReview` / Outbox `SettleWallet`：费逻辑保留；并行本金 Credit + 差额 Refund；两状态都 Settled 再推 Saga |
| 孤儿 | `CrossMatchOrphanHoldReconciler`：除 `CrossFeeHoldDebit` 外扫 `CrossPrincipalHoldDebit`；无索引或超时无配对 → Refund |
| 对账 | `CrossMatchReconcileService`：Conflict + Principal Held → **告警不自动退**（与费一致） |
| 停撮合 | 本金/费扣后走现 `TenantWalletBalanceEffects`；Cross 账变 **不得**对 T0001 跳过停撮合；Local MatchingFee 豁免逻辑不改 |
| 争议 | 平台争议终态挂 `ReverseAfterDisputeAsync`（本金）；费另入口 |
| 展示 | 详情/列表 DTO + ES 文档增加本金块；文案：锁定 / 已入账 / 已释放 / 已冲正 |
| 测试 | UC1～UC5（计划 §9）：断言 SubType + 金额 + 商户账分开 |

**禁止**

- `CommissionAccrualService` 对 Cross 打开 MatchingFee  
- `IsLegacyTenantCode` 跳过 CrossPrincipal / CrossFee  
- 成功结清时把已成交本金再 Refund 一遍（只退差额）  
- Conflict+Held 静默自动退本金  

---

## 7. 不足与停撮合（实现细则）

| 触发 | 程序动作 | 通知 |
| --- | --- | --- |
| ② 预检余额不够 | 本段失败；回滚额度；可换候选 | 结构化日志（租户、角色、缺本金/费、需要额、当前额、单号/候选） |
| 扣后 Balance&lt;0 | `wallet:matchStop`；拒绝继续撮合 | 沿用/扩展现网低余额：平台公告 + TG；**站内信租户+平台**，写明因本金或 CrossFee |

一期不新做「授信额度」；只认钱包 `Balance`。

---

## 8. 数字例

金额 100，收方代付费率 0.50% → 费 0.50。

| 时点 | 付方钱包 | 收方钱包 | 付方商户 | 收方商户 |
| --- | --- | --- | --- | --- |
| 匹配成功 | −100 Hold | −0.50 Hold | 不变 | 额度已占 |
| 全部审过 | 本金 Settled；+0.50 费 | +100 本金；费 Settled | 代收现网 | 代付现网 |
| 匹配后取消 | +100 Refund | +0.50 Refund | 现网取消 | 现网取消 |
| 预扣 100、实成 60 | Credit 收方 +60；付方 Refund +40 | 费按 60 结清并退费差额 | 现网按 60 | 现网按 60 |

---

## 9. 案例（验收对照）

**Hold 失败回滚**  
本金扣成功、费扣失败 → 立刻本金 Refund → 回滚收方额度 → 无索引。

**Job 重试**  
Settle 已 Credit 本金；Outbox 再投一次 → 查到已有 `CrossPrincipalCredit` → 成功返回，余额不变。

**无索引孤儿**  
Hold 已提交、索引未写入就宕机 → Orphan 扫到 Hold、无 index → 自动 Refund。

**Conflict**  
索引存在且 Conflict，本金仍 Held → 告警人工；**不**自动 Refund。

**争议**  
已 Settled 后平台认定失败 → `ReverseDebit` 收方、`ReverseCredit` 付方；商户账另走现网；费另算。

---

## 10. 回滚与上线

- 代码未上：现网无本金清算，仅有 CrossFee。  
- 上线后回滚：关 Cross / 缩白名单；已产生 `CrossPrincipal*` 流水保留审计，不静默抹账。  
- T0001 Local 回归：关 Cross 时 MatchingFee 行为与上线前一致。

---

## 11. @@BE 开工清单（建议顺序）

1. SubType + `IsDebit` + DDL 索引本金四列  
2. `CrossMatchPrincipalSettleService`（Hold/Refund/Credit/余额）  
3. Coordinator：预检 + 先本金后费 + 索引字段 + 失败双退  
4. ReleaseReceiver / SettleWallet 接本金  
5. Orphan 扫本金；Reconcile Conflict 告警  
6. 争议 Reverse  
7. 停撮合文案扩展（租户+平台）  
8. DTO/ES/详情本金块  
9. UC1～UC5 自动化断言  
