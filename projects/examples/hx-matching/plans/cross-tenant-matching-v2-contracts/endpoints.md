# 跨租户撮合 V2 · 接口正文（可编码）

契约头：`API-HX-CROSS-MATCH.yaml`（`status=approved`）。  
开关：`V2:CrossMatchPage` → `api/v2/platform/crossMatch/**`。

> 2026-12-05：配置侧按新原型 **保存立即生效、不需要审核**；申请/审核路由已下线。

## 1. 总后台 · 配置

| 方法 | URL | 权限 |
| --- | --- | --- |
| GET | `/api/v2/platform/crossMatch/config/list` | `platform:crossMatch:list` |
| GET | `/api/v2/platform/crossMatch/config/{tenantCode}` | `platform:crossMatch:list` |
| POST | `/api/v2/platform/crossMatch/config/save` | `platform:crossMatch:edit` |
| POST | `/api/v2/platform/crossMatch/config/delete` | `platform:crossMatch:remove` |
| GET | `/api/v2/platform/crossMatch/feeRange` | `platform:crossMatch:list` |
| POST | `/api/v2/platform/crossMatch/feeRange/save` | `platform:crossMatch:edit` |

### save 入参要点

- `tenantCode`
- `allowHangPayin` / `allowHangPayout`（bool）
- `externalEnabled`（bool；外部撮合开关，立即生效）
- `mode`：`All` \| `Whitelist`
- `targetTenantCodes[]`（Whitelist 时）
- `payoutFeeRate` / `payinFeeRate`（生效值；要落在全局区间；立即生效）
- `remark`
- 可选：现网敏感保存同款验证码字段
- 每次保存写修改记录（来源=平台）

### delete

- 入参：`tenantCode`
- 存在在途 Cross（未 Settled/Cancelled 终态）→ `CROSS_CFG_IN_FLIGHT`

### feeRange

- 出参：`payoutMin/Max`、`payinMin/Max`（全局一套；租户设置页只读回显）

### list 出参要点

- 租户状态、挂单权限、模式、白名单摘要、双费率、**外部开关**、更新人/时间

---

## 2. 总后台 · 配置审核（已下线）

原 `apply/list`、`apply/{applyNo}`、`apply/approve`、`apply/reject` 已移除。表 `hx_tenant_cross_match_apply` 保留不删，代码不再读写。

---

## 3. 总后台 · 订单 / 关系链 / 池

| 方法 | URL | 权限 |
| --- | --- | --- |
| GET | `/api/v2/platform/crossMatch/order/list` | `platform:crossMatch:order` |
| GET | `/api/v2/platform/crossMatch/order/{crossMatchId}` | `platform:crossMatch:order` |
| POST | `/api/v2/platform/crossMatch/order/export` | `platform:crossMatch:export` |
| GET | `/api/v2/platform/crossMatch/order/{crossMatchId}/relation` | `platform:crossMatch:order` |
| GET | `/api/v2/platform/crossMatch/poolStats` | `platform:crossMatch:pool` |

### order/list

- 仅 `MatchScope=Cross`
- 筛：收/付方租户、撮合单号、双边交易单号/商户订单号、商户、状态、用户、时间
- 汇总：笔数、撮合金额、费用合计
- 主读段投影索引 `hxcrossmatch_query`（一份文档 = 一个 `CrossMatchId`，含公共进度 + 收付双方摘要与显示名）；失败回退公共索引 SQL
- 行上直接带 `displayStatus`、租户名/商户名、枚举中文，不必再回查名字

### order/export

- 与列表同口径主读 `hxcrossmatch_query`；ES 失败回退公共索引 SQL
- 创建任务时写入 `queryBackend=Es`；不扫各租户业务库
- 总量不超过一万：普通分页 `from/size`；**超过一万**：`search_after` 游标连翻（整段从游标空开始，不与普通分页混用）

### order/{id} 详情

- Tab 数据：撮合信息 / 订单信息 / 付款凭证 / 审核记录 + 流转 + 费用结算
- **要带**原始：`sagaState`、`crossSyncState`、`feeSettleStatus`
- 费用结算：收方代付费率快照、付方支付费率快照、结算费率、±金额

### relation

- `initiator*` = 付方（支付/充值）
- `matched*` = 收方（代付）

### poolStats

- query：`scope=ALL|tenant`、`tenantCode?`、`payType?`
- 出参：金额档数组（待撮合笔数、5 分钟内即将过期笔数/金额）

---

## 4. 租户后台 · 撮合设置

| 方法 | URL | 权限 |
| --- | --- | --- |
| GET | `/api/v2/tenant/crossMatch/settings` | `tenant:crossMatch:settings` |
| POST | `/api/v2/tenant/crossMatch/settings/save` | `tenant:crossMatch:settings` |

### settings 出参

- 平台授权（可挂支付/代付）
- 当前生效（外部开关 + 双费率 + 更新时间）
- 全局允许区间
- **只返回已授权方向的费率展示标记**（`showPayoutFee` / `showPayinFee`）
- 不再返回待审申请

### settings/save 入参

- `externalEnabled`（bool）
- `payoutFeeRate?` / `payinFeeRate?`（仅已授权方向可改；要落在全局区间）
- 打开外部开关时平台挂单授权至少一侧为真
- **立即写生效值**；写修改记录（来源=租户）
- 原 `apply/submit`、`apply/withdraw`、`apply/history` 已移除

---

## 5. 横向字段（审单 / 代收 / 代付列表）

| 字段 | Local | Cross |
| --- | --- | --- |
| `matchScope` | Local | Cross |
| 费用列 | 平台撮合佣金 | 跨租户撮合费 |
| 关系链 | 可无 | 有 |

---

## 6. 枚举速查

见 `DATA-HX-CROSS-MATCH-ENUMS.yaml`（Saga / Sync / Apply 历史枚举仍保留 / Outbox / 列表文案映射）。
