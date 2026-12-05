# 跨租户（跨库）撮合 V2 实现计划

| 项 | 内容 |
| --- | --- |
| 项目 | HX.Matching（`HX.Matching.sln`） |
| 任务类型 | requirement-to-design（方案文档，本阶段不改业务代码） |
| 权限 | L2 写 SimpX 档案；业务仓只读 |
| 风险 | 高（资金、订单状态、多库一致性、对外行为） |
| 原型来源（2026-12-04 重读） | Axure `8gsd7u.axshare.com`；配置/订单/撮合池以 Netlify `candid-cobbler-ca9454.netlify.app` 为准；旧 v3 `singular-chimera-78e437.netlify.app` 仅参考；撮合池可视化 `astonishing-zabaione-7a3f4d.netlify.app` |
| 文档状态 | 方案收口 + 契约成册；**本金清算以实现专章** `plans/cross-tenant-principal-wallet-clearing.md` **为准**；成册见 `plans/cross-tenant-matching-v2-contracts/`；业务仓按专章开写 |

---

## 2026-12-04 拍板（以新原型为准）

原型以 Axure「租户撮合管理（V2）」各页指向的 Netlify `candid-cobbler-ca9454.netlify.app` 为准；Axure「（废弃-仅参考）跨租户撮合」与 `singular-chimera-78e437` 只作参考。下文配置相关章节与新原型冲突处，以本节为准，待改写。

| 项 | 结论 | 依据 |
| --- | --- | --- |
| 配置生效 | 租户和平台都能改买单 / 卖单设置，**保存立即生效、不需要审核**，以最后一次保存为准；每次保存记修改记录（时间、操作人带「租户 / 平台」、修改内容） | 新原型开关与修改记录说明 |
| 开关 | 平台按买单、卖单分别授权；租户买单、卖单各一个开关；授权和开关都开才参与 | 新原型配置列表与编辑弹窗 |
| 费率 | 每租户买单、卖单各一张金额段费率表：左开右闭、首尾相连、不重叠；订单金额不在任何段内不参与外部撮合；对方同金额段卖单费率 ≥ 本方买单费率才撮合；按收方卖单费率算费，撮合时记快照 | 新原型金额段费率说明 |
| 平台费率区间 | 买单 0.10%–0.60%、卖单 0.30%–1.00%；调小区间后超出的租户按新区间边界值计费，下次保存要改回区间内 | 新原型「费率区间设置」（推翻 N6 的笔误判断） |
| 删除配置 | 租户不再参与，租户开关不可用，并从其他租户的指定名单移除；**金额段费率保留**，重新新增后恢复 | 新原型删除确认 |
| 撮合方向 | 代收单（买单）发起：本租户池未匹配 → 其他租户池 → 仍未匹配走本租户原渠道（现有代码即此方向）；新原型订单详情「撮合流转记录」写反，按笔误处理 | 废弃页流程图、需求说明、新原型开关说明 |
| 金额段取哪个金额 | 按现有逻辑：本次撮合金额（取段与算费同一个数） | 用户拍板 |
| 平台佣金 | 跨租户单本期不收平台佣金，列表费用列本租户显示佣金、跨租户显示撮合费；`CrossTenantRate` 一期不做 | Axure「撮合佣金模式」说明 |
| 争议终审 | 对齐本租户审单，见 4.10.11a | 用户拍板 |
| 每笔最多跨几个租户 | 不限制：`MaxTenantsPerOrder=0`；`public_baseline.sql` 默认值仍是 3，需改 0 | 用户拍板 |

## 调度状态

- 当前阶段：必须补已落地一轮；MaxTenantsPerOrder 改为 0=不限制
- 已落地：公共失败回滚收方；对账补写付方/结算 + 异常日志；`MaxTenantsPerOrder>0` 才限制一段代付跨几个付方租户；租户自审拦截跨租户；取消服务+审单失败挂接；预扣前余额校验；刷搜索；允许跨租户拉单；列表费用列按撮合范围互斥；列表/导出主读段投影 `hxcrossmatch_query`（一份=跨租户单号，含进度与显示名；失败回退公共索引 SQL；超过一万用 search_after）
- SQL 已收口：公共库 `Sql/multi-tenant/2026-12-04_cross_match_v2_public.sql`；租户库 `Sql/multi-tenant/2026-12-04_cross_match_v2_tenant.sql`（旧 jobs/menu/散脚本仅留跳转）
- **仍可延后**：公共审单队列表；站内信/池统计等若环境未全开再验；DDL 全环境执行；前端联调；QA
- 成册路径：`projects/examples/hx-matching/plans/cross-tenant-matching-v2-contracts/`（DATA 1.1.0 存 int）
- 禁止：为本需求新引入 CAP 或 MassTransit；资金 / 审单抢单不以搜索索引为准；禁止跨租户大列表一次查遍多租户库；**禁止把跨租户撮合费记成平台撮合佣金流水**；**禁止只清算撮合费却对外宣称租户钱包已担保本金**
- **资金模型（已确认）**：`hx_tenant_wallet` 支撑 MatchingFee / CrossFee / **CrossPrincipal**；银行式预扣 → 结清 / 释放；不够本段不撮；Balance&lt;0 停撮合+现网 Job。专章 `cross-tenant-principal-wallet-clearing.md`。
- **T0001**：Cross 上 CrossPrincipal + CrossFee 同一规则；MatchingFee Cross 不扣；**Local 现网豁免保持不变**。
- **C13**：钱包与索引不同物理事务；幂等靠流水唯一键 + Outbox + Saga；Hold 顺序**先本金后费**；不足走停撮合+现网 Job。
- **备资**：开户钱包线下上分；不够本段不撮；Balance&lt;0 停撮合。
- **Conflict 本金**：与费侧一致，告警人工；无索引孤儿仍自动退。

---

## 0. 术语表（全文一律按此用词）

| 规范用语 | 含义 | 不要混用 |
| --- | --- | --- |
| **跨租户撮合** | 业务能力总称；订单 `MatchScope=Cross` | 正文少用「跨库撮合」当业务名；「跨库」仅指多租户库技术事实 |
| **本租户撮合** | 同一租户库内撮合；`MatchScope=Local` | 勿称「旧版撮合」除非特指兼容策略 |
| **外部撮合** | 原型租户侧开关文案，= 允许参与跨租户撮合 | 与「跨租户撮合」同指开关语义，配置字段用「外部撮合开关」 |
| **跨租户能撮合的前提** | 平台挂单权限、租户外部撮合开关都已打开（生效值） | 不要只用一个含糊的 Enabled；平台权限和租户开关要分开说 |
| **收方** | 代付单（提款）所属租户；钱包付钱 | 代码侧常见 `Withdrawal*`；勿与「付方」对调 |
| **付方** | 支付单（充值/代收）所属租户；钱包收钱 | 代码侧常见 `Recharge*` |
| **代付单费率** | 收方配置；结算与付钱按此费率 | 英文字段建议 `PayoutFeeRate` |
| **支付单费率** | 付方配置；匹配用的**最低费率要求**，不算费 | 英文字段建议 `PayinFeeRate` |
| **结算费率** | = 收方代付单费率快照 | 勿用支付单费率算费 |
| **跨租户撮合费** | 收方付、付方得、平台不抽成的那笔钱包费用 | 勿称「佣金」「预付撮合服务费」 |
| **预付撮合服务费** | 平台向租户预收的服务费（`MatchingFee*`） | Cross **不记**；Local（含 T0001 豁免）现网不变 |
| **平台撮合佣金** | `CommissionAccrualService`；仅本租户撮合 | Cross 单不记此佣金（已定） |
| **公共库 / 租户库** | 平台元数据与钱包 / 各租户业务库 | 「主库」「首库」仅在特指 T0001 库时用 |
| **T0001** | 首租户 / Legacy；可与跨租户撮合并存（C1=B） | 勿再写「T0001 默认不进 Cross」 |
| **本池未匹配** | 本租户 Redis 撮合池里没有匹配到合适单 | 正文用「未匹配」，代码里如需简写可写 miss |
| **预扣（本金）** | 匹配成功时付方钱包锁定本段本金（**先于费**） | `CrossPrincipalHold*`；成功结清给收方，失败释放 |
| **预扣（撮合费）** | 匹配成功时收方钱包扣撮合费（C5；**本金之后**） | `CrossFeeHold*` |
| **跨租户本金清算** | 付方 −本金 → 收方 +本金（公共钱包内） | 与商户账并行；银行式两阶段见专章 §2 |
| **公共撮合索引** | 表 `hx_cross_match_index` | 不是账本；费用与本金流水在公共库钱包表 |
| **凭证审单** | 一审 / 二审 / 争议终审（订单） | 与「配置审核」「平台改费率免审」区分 |
| **配置审核** | 租户申请外部开关/费率的平台审核 | 勿与凭证审单混称「后台审核」 |
| **Elasticsearch** | 检索投影；首次可写 ES，后文可写「搜索索引」 | 勿说「读写分离=所有读都走搜索索引」 |
| **多租户散列查询** | 运行时连 N 个租户库拼一页 | 说明用中文写清楚即可 |
| **跨租户 Outbox** | 公共库待办表 + Job 拉取执行下一步 | **不用** CAP、**不用** MassTransit；现网入撮合等原生 Rabbit 队列保持不动 |

代码标识（`MatchScope`、`CrossMatchId`、类名等）保持原文，不翻译。

---

## 1. 目标与验收口径

### 1.1 目标

在**不破坏本租户撮合（含 T0001/V1 现网）**前提下，实现原型 V2「跨租户撮合」闭环：

1. 平台授权挂单权限 + 撮合模式 + 费率区间  
2. 租户与平台均可改外部开关/费率，**保存立即生效、不需要审核**，以最后一次保存为准并记修改记录  
3. 平台挂单权限和租户外部撮合开关都打开后：本池未匹配 → 外部撮合 → 仍失败走本租户原渠道  
4. 成交后按「收方付 / 付方得、平台不抽成」做租户钱包**撮合费**结算  
5. 成交段按「付方租户付本金 / 收方租户收本金」做租户钱包**本金清算**（与商户账并行，方案 2）  
6. 跨租户订单查询、详情、流转记录、审单兼容、撮合池可视化  

> 用词见 §0。实现上每租户独立库，故跨租户撮合必然跨库，但业务叙述统一称「跨租户撮合」。

### 1.2 成功标准（可验收）

| # | 标准 | 证据形态 |
| --- | --- | --- |
| A | 仅平台开或仅租户开时，订单**不会**跨租户匹配 | 集成用例 + 日志 |
| B | 平台挂单权限和租户外部撮合开关都打开，且模式允许时，本池未匹配后能在目标租户池匹配，并写 `MatchScope=Cross` | 库表 / 搜索索引 + 流转记录 |
| C | 按收方代付单费率结算跨租户撮合费；付方得同等金额；平台对该笔撮合费抽成为 0 | 双边钱包 `CrossFee*` 账变 |
| C2 | 每段成交本金经租户钱包：付方 −本金、收方 +本金；与商户账并行且可对上 `CrossMatchId` | 双边钱包 `CrossPrincipal*` + 商户账差分 |
| D | 本租户撮合路径与关跨租户配置时行为与现网一致（T0001 可回归） | 回归用例 |
| E | 一侧写库失败可补偿到一致或可对账标记 `CrossSyncState` | 故障注入 + 对账 Job |
| F | 原型菜单能力均可操作（配置/查询/池数据；配置审核页已废弃），废弃页不实现 | 接口 + AdminV2 开关 |

---

## 2. 最新原型业务细节（实现必须覆盖）

### 2.1 需求介绍（Axure）四根支柱

| 支柱 | 业务问题 | 实现落点 |
| --- | --- | --- |
| ① 租户钱包 | 跨租户资金担保（费用 + **本金**） | 公共库 `hx_tenant_wallet`：`MatchingFee*` + `CrossFee*` + `CrossPrincipal*`；详见本金清算专章 |

| ② 资源共享权限 | 代付资源不想给所有租户 | 挂单权限（支付单/代付单分开关）+ 模式（全部/指定）+ 白名单 |
| ③ 跨租户撮合费率 | 别人用资源不能白用 | 租户代付单费率 / 支付单费率；结算用收方费率 |
| ④ 撮合关系链 | 订单/资金/商户/租户可追溯 | 撮合单双边租户码、快照费率、流转记录、跨租户订单查询 |

### 2.2 挂单权限、外部撮合开关与配置

**平台侧（总后台 · 租户撮合配置 V2 / Netlify「跨租户撮合配置」）**

- 挂单权限：允许跨租户挂**支付单**、允许跨租户挂**代付单**（可独立）  
- 撮合模式：全部租户 / 指定租户（白名单）  
- 费率：平台直接改租户「展示/授权侧」费率，**免审、立即生效、通知租户**  
- 列表展示：租户状态、挂单权限、模式、撮合租户、代付/支付费率、**租户外部撮合开关（只读，来自审核生效值）**、待审申请数  

**租户侧（撮合设置 V2）**

- 「允许外部撮合」开关；平台未授权对应挂单权限时**不能开**  
- 代付单费率：我方代付被外部撮合成功时，按此费率**付给对方**  
- 支付单费率：我方愿意撮合外部代付的**最低费率**；成功后按**对方代付单费率**获得  
- 只能在平台区间内填；超出标红不可提交  
- 同一租户同时只能 1 条待审核；审核中不可改/不可再提；可撤回  
- 审核前始终按「当前生效」撮合  

**审核（租户配置审核 V2）**

- 申请类型：开关 / 费率 / 开关+费率  
- 通过：立即生效 **或** 指定时间生效（到点前「已通过·待生效」）  
- 驳回必填意见；平台授权（挂单/模式）**不在**租户申请范围  

### 2.3 撮合流转（原型详情时间线）

```
本租户下单入本池
  → 本池未匹配
  → 平台挂单权限和租户外部撮合开关都打开，按挂单权限 / 模式 / 最低费率要求筛选目标租户
  → 在目标租户池匹配成功，锁定费率快照
  → 付方上传凭证 → 凭证审单（一审 / 二审 / 争议）
  → 完成 → 结算跨租户撮合费：收方钱包 −费用，付方钱包 +费用
  → 跨租户仍失败 → 继续本租户原有渠道（供应商等）
```

角色与结算定义见 §0、§核实·C7。

### 2.4 跨租户订单查询

- 只列 `MatchScope=Cross`；本库撮合仍在原审单查询  
- 筛：收/付方租户、撮合单号、双边交易单号/商户订单号、商户、状态、用户、时间  
- 汇总：笔数、撮合金额、费用合计；可导出  
- 详情 Tab：撮合信息 / 订单信息 / 付款凭证 / 审核记录 + 流转记录 + 费用结算块  

### 2.5 撮合池数据 V2

- 跨租户（或可选全部租户）按金额聚合待撮合代付单量、5 分钟内即将过期量/金额占比  
- 用途：运营通知商户优先跑哪些金额代收  
- 实现可对 Redis 各租户池索引聚合或维护公共只读汇总  

### 2.6 计算方式说明页

- 讨论的是**平台撮合佣金**（阶梯按量）实时 vs 周期末反算，与跨租户撮合费（收方付 / 付方得）分属不同账本。  
- 实现时：跨租户撮合费与平台撮合佣金必须分账、分开关；禁止用 `CommissionAccrualService` 的本租户逻辑直接套用到 `MatchScope=Cross`。

### 2.7 菜单范围（做 / 不做）

| 做 | 不做 |
| --- | --- |
| 租户撮合配置 V2、配置审核 V2、跨租户订单查询 V2、撮合池数据 V2、租户撮合设置 V2 | ~~跨租户撮合（废弃-仅参考）~~ |
| 凭证审单 V2 兼容跨租户撮合 | 用废弃页字段当契约 |

---

## 3. 现状（代码证据）

| 能力 | 现状 | 证据 |
| --- | --- | --- |
| 公共配置表 | 有 `hx_tenant_cross_match` / `_target`（Enabled/Mode/MaxTenantsPerOrder/白名单） | `Sql/multi-tenant/public_baseline.sql`；`HxTenantCrossMatch.cs` |
| 订单跨租户字段 | `MatchScope`、`RechargeTenantCode`、`WithdrawalTenantCode`、`CrossMatchedAmount`、`CrossSyncState`、`CrossCancelRequestedTime` | Model + `T0002_01_init_db.sql` |
| 撮合写入 | **固定** `MatchScope=Local`，双边租户码=当前租户 | `MatchmakingService` ~2094–2096 |
| 平台撮合佣金 | `MatchScope=Cross` 时直接 return，不记平台撮合佣金 | `CommissionAccrualService` |

| 佣金模式跨租户费率 | DTO 预留，**一期忽略不落库** | `CommissionModeDto`；`HxPlatformCommissionV2ApplicationService` |
| AdminV2 路由开关 | `api/v2/platform/crossMatch/` 有开关，**无实现 Controller/Application** | `V2SwitchTable.CrossMatchPage` |
| 撮合池 | Redis Hash + 按 Pond 的 ZSet，Key 经 `TenantCacheKey` **租户隔离** | `OrderMemoryStoreServices` |
| 一致性设施 | 已有佣金 Outbox、平台同步 Outbox、撮合费对账补偿 | `CommissionChangeOutboxWriter`；`PlatformSyncOutboxService`；`TenantMatchingFeeSettleService` |
| T0001 | Local 现网兼容另测；**Cross 上本金/CrossFee 一视同仁**（专章 P4）；MatchingFee 默认不跟 Cross | Cross 实现禁止 `IsLegacyTenantCode` 跳过 CrossPrincipal/CrossFee |
| 生命周期 | 删租户时清 cross_match 配置 | `TenantLifecycleService` |
| 列表展示 | 已有「本租户撮合 / 跨租户撮合」文案 | `OrderCommissionListDisplay.FormatMatchScopeText` |

结论：数据与展示约预留三成；**撮合主流程、配置审核接口、双侧租户库写入、跨租户撮合费结算、跨池检索均未落地**。

---

## 4. 回答用户六个问题

### 4.1 基于现有逻辑，哪些地方需要修改

#### A. 配置与审核（公共库 + AdminV2 + 租户后台）

| 改动点 | 说明 |
| --- | --- |
| 扩展 `hx_tenant_cross_match`（或拆表） | 挂单权限两布尔；租户外部开关生效值；代付/支付费率生效值；平台费率区间引用；备注/操作人 |
| 新增申请单表 | 申请类型、变更摘要、当前/申请值、状态机（待审/通过/驳回/撤回/通过待生效）、生效时间、审核意见 |
| 全局费率区间 | 原型「全局费率设置」——需公共配置表或 sys_config；现表无区间字段 |
| `HxTenantCrossMatchTarget` | 继续服务「指定租户」白名单 |
| AdminV2 | 实现 `api/v2/platform/crossMatch/**`：配置 CRUD、审核、订单查询、池数据 |
| 租户后台 V2 | 撮合设置：读授权、提申请、撤回、看生效/审核中 |
| 通知 | 平台改费率立即通知租户；审核结果通知 |

#### B. 撮合主流程（核心）

| 改动点 | 说明 |
| --- | --- |
| `MatchmakingService.RechargeInMatchmaking` | 本池未匹配后进入跨租户候选；支付单最低费率要求过滤；跨租户锁定 |
| `WithdrawInMatchmaking` / 入池 DTO | 标记是否允许被外部拉取；累计 `CrossMatchedAmount` |
| `OrderMemoryStoreServices` | 支持按租户读池；禁止跨租户权限或开关未打开时扫描全部租户池 |
| 撮合成功写单 | `MatchScope=Cross`；填写双边租户码；写入费率快照字段（缺列则补） |
| `EnterPriseMatchingCallbackHandler` / 凭证审单完成 | 触发跨租户撮合费结算；状态同步对端租户库 |
| 取消 / 超时 / 争议 | 使用 `CrossSyncState` / `CrossCancelRequestedTime`；双侧补偿 |


#### C. 资金与账本

| 改动点 | 说明 |
| --- | --- |
| `TenantWalletService` | 跨租户撮合费：收方扣、付方加；与预付撮合服务费分账变类型 |
| **不要**走 `CommissionAccrualService` | 本租户撮合佣金路径对 Cross 已跳过；另建 `CrossMatchFeeSettleService` |
| 对账 Job | 扫描 `CrossSyncState != Normal` 或结算失败 Outbox |


#### D. 查询 / 审单 / 池可视化 / ES

| 改动点 | 说明 |
| --- | --- |
| 跨租户订单查询 | 按 §4.8：列表主读搜索索引；详情回源 SQL；公共撮合索引辅助 |
| 凭证审单 V2 | 队列带双边租户；判定结果同步对端（C4=平台审） |
| 撮合池数据接口 | 聚合各租户 Redis 池（§4.8 S13） |
| 搜索索引字段 | 补齐 `MatchScope`、双边租户、费率快照、费用等投影写入 |


#### E. 明确不动或慎动

- V1 `Admin.WebApi` 默认路径；T0001 Cross 资金不特殊豁免（专章 P4）  

- 废弃 Axure 页  
- 商户 OpenAPI 下单契约（跨租户对商户透明）  
- 跨租户检索投影：业务提交后写 Outbox，由 Job 调现有/扩展的订单搜索同步；不引入 CAP

---

### 4.2 核心实现放在哪里

推荐分层（贴合现有边界）：

```
AdminV2.WebApi
  └─ Application/*CrossMatch*ApplicationService   # 配置/审核/查询/池数据 API

ServiceCore/MultiTenant/
  ├─ CrossMatchConfigService          # 读挂单权限、外部撮合开关、模式、白名单、生效费率（带缓存）
  ├─ CrossMatchApplicationService     # 申请单状态机（亦可放 Admin 应用层调 Domain）
  ├─ CrossMatchCandidateSelector      # 本池未匹配 → 筛目标租户
  ├─ CrossMatchCoordinator            # 跨租户撮合编排（Saga 入口）
  ├─ CrossMatchFeeSettleService       # 跨租户撮合费（收方付 / 付方得）
  └─ CrossMatchOutbox*                # 公共库 hx_cross_match_outbox（§4.10）

ServiceCore/Services/OrderMatchmakingServices/
  └─ MatchmakingService               # 增加跨租户分支调 Coordinator；本租户主路径保持

Quartz.Job
  ├─ 审核定时生效
  ├─ Job_CrossMatchOutbox / Cleanup / Reconcile
  └─ 撮合池汇总（可选）
```

**原则**

- 撮合主流程仍由 `MatchmakingHostedService` → `MatchmakingService` 进入，避免第二套入队拓扑。  
- 双侧租户库写入、撮合费结算、补偿进 `ServiceCore/MultiTenant`；AdminV2 只做配置 / 审核 / 查询编排。  
- Redis 撮合池仍按租户隔离；跨租户匹配通过 `RunAsTenant` 读目标租户池，不把多租户订单写入同一 `TenantCacheKey`。

---

### 4.3 本租户撮合与跨租户撮合如何并存（含 T0001）

#### 两套规则

| 规则集 | 何时用 | 内容 |
| --- | --- | --- |
| **本租户撮合** | 默认；或平台挂单权限或租户外部撮合开关未打开；或本池已匹配 | 出售/购买规则、撮合池、固定金额、骗单、再走供应商渠道；`MatchScope=Local` |
| **跨租户撮合** | 本池未匹配 **且** 平台挂单权限和租户外部撮合开关都打开 **且** 模式允许且满足最低费率要求 | 目标租户筛选 + 他池匹配 + 费率快照 + 跨租户撮合费；`MatchScope=Cross` |

#### 兼容策略（已按 C1=B 定稿）

1. **默认关闭参与**：新租户外部撮合开关默认关；要先有平台挂单授权 + 租户申请通过后才进跨租户撮合。  
2. **分支顺序**（与原型一致）：  
   `本池匹配 →（可选）跨租户撮合 → 本租户渠道/供应商`  
   跨租户失败不得跳过再走供应商渠道（除非本租户规则本身禁止）。  
3. **T0001**  
   - 本租户撮合（Local）：回归现网；MatchingFee 是否豁免按 Local 兼容策略单测，**不得**借此跳过 CrossPrincipal / CrossFee。  
   - 跨租户撮合：可作收方或付方；**CrossPrincipal / CrossFee 与其他租户同一规则**（一视同仁）；MatchingFee 默认不记（C6）。  
4. **费用**  
   - 本租户：平台撮合佣金按现网（Legacy 是否跳过佣金保持现码）。  
   - 跨租户：走 CrossFee + CrossPrincipal；不写平台撮合佣金快照；不走 MatchingFee；T0001 对本金/CrossFee 不特殊豁免。  



5. **功能开关**：`V2:CrossMatchPage` + 租户配置；关闭后撮合主流程不进入候选筛选。  
6. **数据兼容**：历史单无 `MatchScope` 视作本租户撮合。

```
代付/代收入撮合
        │
        ▼
   本池匹配 ──成功──► MatchScope=Local
        │未匹配
        ▼
  权限与开关未开？──否──► 本租户渠道/供应商
        │是
        ▼
  目标租户池匹配 ──成功──► MatchScope=Cross + 快照 + Outbox
        │失败
        ▼
   本租户渠道/供应商
```

---

### 4.4 分布式事务一致性怎么解决

**不采用**跨库 2PC / 分布式事务协调器。

采用与现网一致的 **「单库本地事务 + Outbox + 补偿」Saga**：

#### 阶段切分

| 步骤 | 本地事务边界 | 失败策略 |
| --- | --- | --- |
| 1 锁定收方代付剩余额 / 写匹配意图 | 收方租户库 | 失败则不进入 Cross |
| 2 在付方库创建/关联充值撮合侧 | 付方租户库 | 失败 → Outbox 回滚收方锁定或标记 `CrossSyncState=Conflict` |
| 3 双侧写 `HxOrderMatching` 镜像（同 MatchId/业务关联号） | 各库本地 | 以「主侧成功 + 对端 Pending」为中间态 |
| 4 审单终态 | 公共审队列 + 主侧订单（C4=强制平台审） | 终态进 Outbox `SyncPeerState` 同步对端 |
| 5 费用结算 | 公共库钱包 | **匹配成功已预扣（C5）**；二审通过后付方入账/预扣转实扣；失败重试 |
| 6 取消/超时 | 发起侧先标 `CrossCancelRequested` | 对端消费取消；对账 Job 扫悬挂 |

#### 关键机制

- **幂等键**：`CrossMatchId`（平台级雪花/公共库发号）+ 租户内 OrderId。  
- **状态机**：订单/索引上的 `CrossSyncState`（如 `Normal | PendingPeer | Conflict | Cancelling | Settling`），与现默认 `Normal` 兼容。  
- **Outbox（已定）**：公共库表 `hx_cross_match_outbox`；业务与待办同库事务写入；`HX.Matching.Quartz.Job` 扫表消费并 `RunAsTenant` 执行。写法对齐现网 `PlatformSyncOutbox`。  
- **明确不用**：CAP、MassTransit（用户 2026-12-04 拍板）。跨租户编排不新开消息框架；现网撮合入队等原生 Rabbit 消费者保持原样。  
- **对账**：定时比对双侧订单状态、钱包账变与撮合单费用；可人工在跨租户订单详情看 Conflict。  
- **钱包**：匹配成功先付方本金 Hold、再收方费 Hold；取消/失败双退；结清见本金专章。

#### 一致性目标

- **不追求**撮合瞬间双侧强一致。  
- **追求**最终一致 + 资金不丢不重（钱包流水幂等）+ 运营可对账。

---

### 4.5 产品原型细节如何全部落地（能力矩阵）

| 原型能力 | 落点 | 优先级 |
| --- | --- | --- |
| 跨租户能撮合的前提（权限+开关） | `CrossMatchConfigService.CanParticipate` | P0 |
| 挂单权限分支付/代付 | 配置表两字段 | P0 |
| 全部/指定租户 | Mode + Target 表 | P0 |
| 平台改费率免审即时生效 | 平台写生效费率 + 通知 | P0 |
| 租户申请/撤回/单待审 | 申请单状态机 | P0 |
| 审核立即/定时生效 | 审核 API + Quartz | P0 |
| 本池优先再外部再渠道 | `MatchmakingService` 分支 | P0 |
| 支付单费率作最低价过滤 | CandidateSelector | P0 |
| 结算费率=收方代付费率；平台不抽成 | `CrossMatchFeeSettleService` | P0 |
| 费率快照与流转记录 | 撮合单扩展字段 + 流水表或生命周期日志 | P0 |
| 跨租户订单查询/详情/导出 | AdminV2 + ES/SQL | P0 |
| 审单 V2 兼容 | Review 队列带 MatchScope/双边租户；费用列按 N1 互斥填值 | P0 |
| 撮合池按金额+即将过期 | 池数据 API | P1 |
| 租户钱包担保 | 钱包校验/账变 | P0 |
| 关系链追溯 | 审单/代收等详情弹窗；发起=付方、匹配=收方（附录 D · N2） | **P0**（与审单 V2 同批） |
| 费用列展示（佣金/撮合费） | **同一列、按 MatchScope 互斥取值**（附录 D · N1）；账本仍分路径 | P0 |
| 废弃页 | 不实现 | — |
| 佣金阶梯讨论页 | 独立于 Cross 费；不阻塞 P0 | 另项 |

---

### 4.6 拍板决策卡（可落地规格）

> 用法：每张卡只选一个字母。拍板后实现按卡内「落库 / 代码钩子 / 验收」拆，不再另解语义。

#### 4.6.0 已收回拍板（2026-12-04）

| ID | 用户结论 | 落地口径 |
| --- | --- | --- |
| **C1** | 否定「T0001 不进 Cross」；要旧+新兼容 | **B**：T0001 可进 Cross；本金/CrossFee 同一规则；MatchingFee 不记（C6）。Local 另测回归 |
| **C2** | 同意 | **A + 区间 A2**：平台改生效费率免审即时生效；区间全局表 |
| **C3** | 否定「只跨一个」；直接跨多个 | **改定为 A**：读 `MaxTenantsPerOrder`（默认 3）；一笔代付可拆多对手租户；每跨一段写一条 Cross 索引+撮合单，累加 `CrossMatchedAmount` |
| **C5** | 同意 | **A**：匹配成功预扣收方费；取消退预扣；完成付方入账费。本金对称见专章（先本金后费） |
| **C4** | **A** | Cross 订单**强制平台审**（忽略两侧 ReviewOwner）；租户自审接口对 Cross 返回 403 |
| **C7** | 要按原型举例弄懂 | **按下方例表锁定 A**（最低费率要求）；例表不对再改 |
| **C8** | 公共订单索引（账变在公共钱包同库） | 索引定位/列表 ES；本金与费用均走租户钱包 |
| **产品-本金清算** | 方案 2 · 已确认 | 租户钱包清算本金；确认包见专章 §0（含 MatchingFee 不扣、先本金后费、Conflict 告警人工） |
| **C13** | 事务完整性 | 单库事务 + 表 Outbox + 补偿；见澄清·C13 |
| **C15** | 存储按业务选型 | 见 §4.8 场景矩阵：强事务/撮合主流程≠ES；跨租户检索/导出才主读 ES |
| **C16** | 不用 CAP / MassTransit | **已定**：跨租户只用公共库 Outbox 表 + Job（§4.10）；现网 Rabbit 入撮合等不动；仓库原 CAP 脚手架已拆除，禁止再引入 |

**已齐拍板包**：

`C1=B, C2=A+A2, C3=A, C4=A, C5=A, C6=A(+N1同列互斥展示), C7=A, C8=A, C9=B→A, C10=A, C11=A, C12=A, C13=A, C15=按场景矩阵, C16=表Outbox+Job（无CAP/MT）`  

**原型复核包（附录 D）**：`N1=同列互斥, N2=关系链同批/发起=付方, N3=禁删在途+停用不参与, N4=读现字段, N5=后端只管接口, N6=认租户页区间口径, N7=本版支持Cross展示, N8=中间态勿伪装完成`

---

#### 核实 · C4「是不是不用后台审核？」

**结论：跨租户成交单仍要走凭证审单；原型没有「成交免审自动完成」。**

易混的三处「审核」：

| 场景 | 原型怎么说 | 要不要审 |
| --- | --- | --- |
| 平台改租户费率 | 「平台在这里修改费率**免审核、立即生效**」 | **免审**（配置） |
| 租户改开关/费率申请 | 「租户配置审核」「待平台审核」 | **要审**（配置） |
| 跨租户撮合订单 | 详情 Tab 有「**审核记录**」；流转：`付方上传付款凭证` → `**二审判定**双方交易成功，订单完成` → 再费用结算；状态含待确认/申诉中 | **要审**（订单，与现网凭证一审/二审同族） |

Axure 总后台菜单仍保留：撮合凭证一审/二审/争议终审/审单查询（V2），与跨租户订单查询并列。

因此 C4 争论点不是「审不审」，而是 **Cross 单由谁审**：

- A 平台客服强制审（忽略两侧 ReviewOwner）  
- B 跟收方租户 ReviewOwner  
- C 跟付方租户 ReviewOwner  

（T0001 若仍 `ReviewOwner=Tenant`，选 B/C 时 T0001 侧会进租户自审；选 A 则一律平台。）

---

#### 核实 · C7 按原型逐条列举（锁定实现）

**角色（原型固定）**

| 称呼 | 订单 | 钱包动作 |
| --- | --- | --- |
| **收方** | 代付单（提款）所属租户 | **付钱**（−fee） |
| **付方** | 支付单（充值）所属租户 | **收钱**（+fee） |

**两句费率（原型原文，实现就按这俩字段）**

1. **代付单费率**（收方配置）：被外部撮合成功时，**我按这个比例付钱给对方**。  
2. **支付单费率**（付方配置）：我愿意撮合外部代付的**最低费率**；成功后钱按**对方的代付单费率**到账（不是按我的支付单费率算钱）。

**结算公式（原型详情 + 设置页示例，无第二种算法）**

```text
结算费率 = 收方.代付单费率
费用金额 = 撮合金额 × 结算费率
收方钱包 −费用金额
付方钱包 +费用金额
平台抽成 = 0
```

**原型已写死的成交例**

| # | 来源 | 金额 | 收方代付费率 | 付方支付费率（快照） | 结算费率 | 收方 | 付方 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| E1 | 订单详情 CH2125270090 | 600 | 0.50% | 0.30% | **0.50%** | −3.00 | +3.00 |
| E2 | 撮合设置页示例 | 1000 | 0.40% | （未写） | **0.40%** | −4.00 | +4.00 |
| E3 | 列表行「0.50% / 3.00」等 | 600 | 0.50% | — | 0.50% | −3.00 | +3.00 |

注意：E1 里付方支付费率 0.30% **只作快照展示**，**不算费**；算费只用 0.50%。

---

**「支付单费率 = 最低费率」在匹配时怎么用（C7=A）**

付方说：外面代付愿意付的费率若低于我的支付单费率，我就不接。

用原型数字列匹配结果：

| 例 | 收方.代付费率 Y | 付方.支付费率 X（最低） | Y≥X？ | 能否撮合 | 若撮合成功怎么结算 |
| --- | --- | --- | --- | --- | --- |
| M1（对齐详情 E1） | 0.50% | 0.30% | 是 | **能** | fee=金额×0.50% |
| M2 | 0.40% | 0.40% | 是 | **能** | fee=金额×0.40% |
| M3 | 0.25% | 0.30% | 否 | **不能**（付方嫌少） | — |
| M4 | 0.60% | 0.25% | 是 | **能** | fee=金额×0.60% |
| M5 同租户 Local | — | — | — | 不走本规则 | 旧逻辑 |

代码谓词（唯一实现）：

```csharp
bool feeOk = cfgWithdrawal.PayoutFeeRate >= cfgRecharge.PayinFeeRate;
decimal settleRate = cfgWithdrawal.PayoutFeeRate; // 快照进单
decimal fee = amount * settleRate / 100m;
```

**拍板**：C7 = **A**（按上表；若某行与产品意图不符，指出行号改表，不另发明公式）。

---

#### 澄清 · C8「不是跨库账变」指什么

| 对象 | 落在哪 | 是不是跨库事务 |
| --- | --- | --- |
| 租户钱包 ±跨租户费（C5） | **公共库** `hx_tenant_wallet` + ledger | **否**：同库可闭环 |
| 租户钱包 ±跨租户本金（方案 2） | **同一公共库钱包** | **否**：付方 −本金、收方 +本金也在同库；与费并行、SubType 分开 |
| 商户余额/订单状态 | **各租户库** | 是跨库，走 Saga/Outbox（C13）；**与租户钱包本金并行，不互相替代** |
| `hx_cross_match_index`（C8） | **公共库** | 查询/对账索引，**不是账本** |

一句话：**商户本金账变仍在各租户库；租户之间的费用与本金清算都在公共钱包内闭环，不靠「跨库转商户账」。**

---

#### 澄清 · C13 事务完整性如何保证（无 2PC）

目标：**不丢资金、不双花剩余额、最终双侧订单一致或进 Conflict 可修。**

**分层保证：**

1. **单库本地事务（强一致）**  
   - 收方库一步内：扣 `RemainMatchingAmount` / 累加 `CrossMatchedAmount` + 插 matching +（可选）写本地 outbox 行，同连接提交。  
   - **钱包预扣**（CrossFee + CrossPrincipal）：各自在钱包事务内完成；顺序见专章 §2（**先本金后费**；失败双 Refund）。  
   - **索引 + Outbox**：另一事务写 `hx_cross_match_index` 并入队；与预扣不同物理事务。索引失败 → 双 Refund。余额不足本段禁撮并记结构化日志（专章 §2.2）。

2. **跨库用 Outbox 接力（最终一致）**  
   - 收方成功后才投递 `CreatePeer`；消费者在付方库本地事务写对端；`IdempotentKey=CrossMatchId` 防重。  
   - 付方失败：重试 N 次 → 补偿命令 `ReleaseReceiver`（收方释放额度 + **收方费 Hold 退回 + 付方本金 Hold 退回**）→ 索引 `Conflict` 若补偿也失败。

3. **金额不变量（断言，QA 必测）**  
   - 同一代付：`Σ Cross 段金额 + RemainMatchingAmount + 已 Local/渠道金额 = 下单金额`（在误差 0 下）。  
   - 同一 `CrossMatchId`：费与本金各自 `HoldDebit` 与 `HoldRefund/Settle/冲正` 配对；Ledger `OrderNo=CrossMatchId` + SubType 唯一约束防双扣。

4. **对账 Job（发现漂移）**  
   - 扫 `PendingPeer` 超时、`Settling` 超时、索引与两侧 matching 状态不一致 → 告警 + Conflict。

5. **做不到的**  
   - 无法保证「收方提交的同一毫秒付方库一定可见」；只保证分钟级最终一致或可人工解。

**多段跨租户（C3=A）**：每一段独立 `CrossMatchId`、独立 Saga；一段失败不影响已 Settled 段；进行中段按上表补偿。

---

#### D0 · 配置落库形状（实现前提，随 C2 固化）

公共库扩展（相对现 `hx_tenant_cross_match`）：

```text
hx_tenant_cross_match  （一租户一行，公共库）
  TenantCode PK
  AllowHangPayin bit          -- 平台：允许跨租户挂支付单
  AllowHangPayout bit         -- 平台：允许跨租户挂代付单
  Mode varchar(20)            -- All | Whitelist（沿用现 Mode）
  ExternalEnabled bit         -- 租户外部撮合「当前生效」开关（仅审核/平台生效写入）
  PayoutFeeRate decimal(9,4)  -- 生效：代付单费率 %
  PayinFeeRate  decimal(9,4)  -- 生效：支付单费率 %
  PayoutFeeMin/Max decimal    -- 平台区间（或改挂全局表，见 C2）
  PayinFeeMin/Max  decimal
  Remark, Create_*, Update_*
  -- 删除/停用对 MaxTenantsPerOrder 的业务依赖：见 C3

hx_tenant_cross_match_target  （已有）TenantCode + TargetTenantCode

hx_tenant_cross_match_apply   （新建）
  ApplyNo PK, TenantCode
  ApplyType: Switch | Fee | SwitchAndFee
  FromExternalEnabled / ToExternalEnabled
  FromPayoutFeeRate / ToPayoutFeeRate
  FromPayinFeeRate / ToPayinFeeRate
  Status: Pending | Approved | Rejected | Withdrawn | ApprovedPendingEffect
  EffectMode: Immediate | Scheduled
  EffectTime datetime null
  AuditBy, AuditTime, AuditRemark
  SubmitBy, SubmitTime
  UNIQUE partial: 同一 TenantCode 最多一条 Status=Pending

hx_cross_match_global_fee_range （若 C2 选区间全局化；否则区间列挂在 cross_match 行上）
```

跨租户能否参与（运行时判断）（所有选项共用，写入 `CrossMatchConfigService`）：

```csharp
// 收方=代付租户 W，付方=充值租户 R
bool W_ok = cfgW.AllowHangPayout && cfgW.ExternalEnabled;
bool R_ok = cfgR.AllowHangPayin  && cfgR.ExternalEnabled;
bool mode_ok = ModeAllows(cfgW, R) && ModeAllows(cfgR, W); // 双向都要允许对方
// 再叠加 C7 费率过滤
```

---

#### C1 · T0001（Legacy）是否进入 Cross

**业务问题**：首租户 T0001 订单能不能成为收方或付方参与跨租户撮合？

**代码钩子**：`CrossMatchCandidateSelector` 入口；`TenantMatchingFeeRules` / `MultiTenantRuntime.IsLegacyTenantCode`。

| 选项 | 行为（写进代码的 if） | 落库/配置 | 验收 |
| --- | --- | --- | --- |
| **A** | `IsLegacyTenantCode(anySide) → 禁止 Cross` | （已否决） | — |
| **B（已定）** | T0001 可进 Cross；本金+CrossFee 不因 Legacy 跳过；MatchingFee 不记（C6）；Local 回归单独保证 | 上线前 `hx_tenant_wallet` 有 T0001 行；禁止 `IsLegacyTenantCode` 跳过 CrossPrincipal/CrossFee | ① 关 Cross 时 Local 回归 ② Cross 成交 T0001↔其他租户本金/CrossFee 流水与非 T0001 同规则 |
| **C** | 只出不进 | （未选） | — |

**拍板**：C1 = **B**

---

#### C2 · 平台「改费率免审立即生效」改的是哪一列

**业务问题**：总后台编辑框里的「代付单费率 / 支付单费率」保存后，租户「当前生效」变不变？

**原型原文**：平台修改费率免审核、立即生效，并通知租户。

| 选项 | 保存时写哪些列 | 租户申请还能改什么 | 验收 |
| --- | --- | --- | --- |
| **A（建议，贴原型）** | 直接写 `PayoutFeeRate`/`PayinFeeRate`（生效值）；要落在 Min/Max 内；**变更记录 + 站内信**（附录 C · 产品-通知；**不做 TG**） | 租户仍可申请改生效值（走审核）；平台改不等待审 | 平台改完后新 Cross 单快照=新费率；租户页「当前生效」同步变 |
| **B** | 平台只能改 `*FeeMin/*FeeMax`；**不能**直接改生效费率 | 生效值只来自审核通过的申请 | 平台改区间后，租户超出区间的待审单自动驳回或禁止提交 |

区间存放：

- A1：区间列在每租户 `hx_tenant_cross_match`（可租户差异化）  
- A2：全局一张 `hx_cross_match_global_fee_range`（所有租户同一区间）  

**拍板**：C2 = **A**；区间 = **A2**（全局区间；与 §4.6.0 拍板包一致）

**区间数字与校验（N6，用户 2026-12-04）**：

- **以租户后台「撮合设置」展示的「平台允许区间」为认数口径**（原型样例：代付 `0.40%～1.20%`，支付 `0.10%～0.50%`；上线以库内全局区间为准，该页只读回显）。  
- 租户填写的生效/申请费率**必须落在平台允许区间内**，否则不能提交。  
- Netlify 总后台编辑弹窗旁另一组数字（`0.30%～1.00%` / `0.10%～0.60%`）视为原型笔误，**不实现两套区间**。  
- 后端：公共库一份全局 Min/Max + 读写/校验接口即可；页面落点归前端（N5）。

---

#### C3 · 一笔代付能否跨多个租户拆单撮合

**业务问题**：`1000` 元代付是否允许 `400@T002 + 600@T003`？现列 `MaxTenantsPerOrder=3`。

**代码钩子**：`WithdrawInMatchmaking` 剩余额循环；`CrossMatchedAmount`。

| 选项 | 行为 | 表字段 | 验收 |
| --- | --- | --- | --- |
| **A（已定）** | 允许拆多段；上限=`MaxTenantsPerOrder`（现默认 3）；每一段独立 `CrossMatchId`+Saga；累加 `CrossMatchedAmount`；达上限或剩余不足则剩余走 Local/渠道 | 保留并**读取** MaxTenantsPerOrder；平台配置可改 | 单代付可出现 ≥2 个不同对手租户的 Cross 段；总和守恒 |
| **B** | 一期只跨 1 个对手 | （已否决） | — |

**拍板**：C3 = **A**（用户 2026-12-04）  

**N4 补充（2026-12-04）**：基于现表字段即可——撮合主流程**读**已有 `MaxTenantsPerOrder`（默认 3）；**本期不强制**为该字段新做配置页；总后台以后要改再复用读写接口即可。

---

#### C4 · Cross 单谁审（一审/二审/争议）

**业务问题**：凭证进哪套队列、哪类客服账号能点通过？

**现状**：`hx_tenant.ReviewOwner` = `Platform|Tenant`；平台队列表 `hx_review_queue` 已有 `MatchScope/RechargeTenantCode` 但注释写「暂不使用」；V2 平台审靠 `PlatformReview*` + `RunAsTenant`。

| 选项 | 入队 | 客服操作落库 | 对端订单 | 验收 |
| --- | --- | --- | --- | --- |
| **A（建议）** | Cross **强制**进平台审：写/更新公共库 `hx_review_queue`（`MatchScope=Cross`），`Job_PlatformReview` 可分配；**忽略**两侧 ReviewOwner=Tenant | 平台客服在 AdminV2 审；通过后 Outbox 同步两侧租户库撮合/订单状态 | 租户后台对 Cross 单只读，无「提交审核」写接口 | Cross 单不出现在租户自审待办 |
| **B** | 以**收方（代付）租户** ReviewOwner 为准：Tenant→收方自审；Platform→平台审 | 收方审通过后 Outbox 同步付方 | 付方租户不可改判 | 收方 Tenant 审通过后付方状态一致 |
| **C** | 以**付方（充值）租户**为准（付方上传凭证场景） | 同上对称 | 收方只读 | 同 B 对称用例 |

**实现约束（选 A 时）**：

- `OrderMatchingReviewService` 增加：`if MatchScope==Cross → ReviewOwner 视作 Platform`  
- 租户侧 `[TenantSelfReviewOnly]` 对 Cross 返回 403  
- 详情仍可在两侧只读看凭证  

**拍板**：C4 = **A**（用户 2026-12-04）

---

#### C5 · 跨租户费何时动钱包

**业务问题**：收方付费 / 付方得费发生在匹配成功还是审单完成？

**现状**：`hx_tenant_wallet` **无冻结字段**，只有 `Balance+Version`；账变有 `MatchingFeeDebit/Credit`（平台撮合服务费，语义不同）。

| 选项 | 匹配成功时 | 二审成功时 | 取消/失败时 | 新账变 SubType（建议名） | 验收 |
| --- | --- | --- | --- | --- | --- |
| **A（已定）** | **预扣**：收方 `Balance -= fee`；流水 `CrossFeeHoldDebit`；索引 `HoldAmount`/`HoldLedgerId`；余额不足 → 本段失败可换候选。本金 Hold 在费之前（专章） | 费：付方 `CrossFeeCredit`；`FeeSettleStatus=Settled`。本金：收方 Credit（专章） | 费 `CrossFeeHoldRefund`；本金双退见专章 | 见左 + 专章 SubType | 不足不成交；取消双退 |
| **B** | 只校验 `Balance >= fee`，**不扣** | 收方 `CrossFeeDebit`；付方 `CrossFeeCredit`；若此时余额不足 → `FeeSettleStatus=Failed` + 告警人工 | 无需退回预扣 | `CrossFeeDebit/Credit` | 匹配多、事后余额被掏空时出现 Failed 单 |

**钱包担保与停撮合**：沿用现逻辑 `Balance<0` 停撮合。

**拍板**：C5 = **A**（用户 2026-12-04）  
附加（**已锁定，附录 E · 软默认**）：预扣导致 Bal&lt;0 时 **停全部撮合**（与现网钱包规则一致）；**不**做「仅停 Cross」。

---

#### C6 · 跨租户撮合费 vs 撮合佣金模式

**业务问题**：Cross 成交后还要不要记 `CommissionAccrualService` 那套平台佣金？

| 选项 | Cross 成交时 | `HxCommissionMode.CrossTenantRate` | 验收 |
| --- | --- | --- | --- |
| **A（建议）** | **只**走钱包跨租户费；`CommissionAccrualService` 对 Cross **继续 return**（保持现码） | 继续忽略、UI 隐藏 | 一笔 Cross 只有 CrossFee\* 账变，无 CommissionAmount |
| **B** | 跨租户费 + 另记平台佣金（用 CrossTenantRate 或 Local 模式） | 启用字段 | 同单两套费用都有快照 |

**拍板**：C6 = **A**（与 §4.6.0 拍板包一致）

##### C6 补充 · 列表/详情「费用列」怎么展示（**N1，关键，用户 2026-12-04 定稿**）

两笔钱**不是一码事**（平台佣金 ≠ 跨租户撮合费），但**一笔撮合单只可能是一种撮合类型**（`Local` 或 `Cross`），不会同单两套费用并存。因此：

| 规则 | 口径 |
| --- | --- |
| **展示** | **同一列**展示「本单费用结果」（费率 / 金额）；按 `MatchScope` **互斥填值** |
| Local | 列内存放**平台撮合佣金**（现网计算方式） |
| Cross | 列内存放**跨租户撮合费**（结算费率=收方代付单费率；平台抽成=0） |
| **记账** | **必须分路径**：佣金仍走原佣金账变；撮合费走公共库钱包 Cross 账变；禁止把撮合费写成佣金流水 |
| 接口 | 必须带 `MatchScope`（或等价撮合类型）；可复用现有佣金展示字段名填入互斥值，或提供统一 `FeeRate`/`FeeAmount` + 类型；前端用类型决定文案提示（「佣金」vs「撮合费」） |
| 原型对照 | Netlify 跨租户订单详情「费用结算」= 撮合费；Axure 审单/代收旧「佣金」列对 Cross 样例未改完——**实现以本条为准**，Cross 不得再填平台佣金 |

**验收**：任意一单，费用列有且仅有一套非空费用语义；Cross 单无 `CommissionAccrual` 流水；Local 单无 Cross 撮合费钱包流水。

---

#### C7 · 费率匹配不等式（支付单费率含义）

**原型**：支付单费率 =「我方愿意撮合外部代付单的**最低费率**；成功后按**对方代付单费率**获得」。结算费率=收方代付费率。

**数值例**（写入单测）：

- 收方 W：`PayoutFeeRate=0.50%`（成交后 W 付、R 得）  
- 付方 R：`PayinFeeRate=0.30%`（门槛）  
- 金额 600 → fee=3.00  

| 选项 | 匹配条件（代码） | 0.50 vs 0.30 | 0.20 vs 0.30 |
| --- | --- | --- | --- |
| **A（建议）** | `cfgW.PayoutFeeRate >= cfgR.PayinFeeRate` 才允许配对 | 匹配 | 不匹配 |
| **B** | `cfgW.PayoutFeeRate <= cfgR.PayinFeeRate` | 不匹配 | 匹配 |
| **C** | 不做费率过滤，只校验双边开关；结算仍用 W.PayoutFeeRate | 都匹配 | 都匹配 |

快照字段（租户库 `hx_order_matching` 或公共索引，随 C8）：

- `CrossPayoutFeeRateSnapshot`（收方）  
- `CrossPayinFeeRateSnapshot`（付方）  
- `CrossSettleFeeRate`（= 收方快照）  
- `CrossFeeAmount`  

**拍板**：C7 = **A**（按「核实 · C7」例表 M1–M5；2026-12-04 锁定）

---

#### C8 · 跨租户撮合「主索引」落哪

**业务问题**：总后台「跨租户订单查询」扫什么表？双侧租户库怎么关联？

| 选项 | 匹配成功写 | 查询 | Outbox | 验收 |
| --- | --- | --- | --- | --- |
| **A（已定）** | ① 公共库 `hx_cross_match_index` 一行（主键 `CrossMatchId`）；② 收方库 matching+订单；③ 付方库 matching+订单 | **列表主读 ES**（§4.8 S6）；索引供详情定位/对账；详情 `RunAsTenant` 回源 SQL | Outbox 挂公共库，按 `CrossMatchId` 消费 | 列表不扫 N 库；关一侧租户库时列表仍可出，详情可能部分失败有标 |
| **B** | 只写两侧租户库，靠 `RechargeTenantCode/WithdrawalTenantCode`+单号互指 | 查询时一次查遍所有租户库 / 或只靠 ES | Outbox 难单点 | 租户库全活才能完整列表 |

**`hx_cross_match_index` 最小列（选 A）**：

```text
CrossMatchId bigint PK
WithdrawalTenantCode, WithdrawalOrderId, WithdrawalMatchingOrderId
RechargeTenantCode, RechargeOrderId, RechargeMatchingOrderId
Amount, PayType, State, FlowStatus
SettleFeeRate, FeeAmount, FeeSettleStatus, FeeHoldLedgerId
CrossSyncState, CreatedTime, CompletedTime
```

**拍板**：C8 = **A**（订单公共索引；商户账仍在各租户库；租户侧费用与本金账变在公共钱包同库）。本金清算见 `cross-tenant-principal-wallet-clearing.md`。

---

#### C9 · 怎么找「外部池」候选

**业务问题**：本池未匹配后，到哪些 Redis 池里找代付/代收？

**现状**：`OrderMemoryStoreServices` Key = `TenantCacheKey.Build(...)`，租户隔离。

| 选项 | 算法 | 一期范围 | 验收 |
| --- | --- | --- | --- |
| **A** | 维护公共 Redis/表「Cross 候选索引」（入池/出池双写） | Mode=All 也要用 | 压测 All 模式延迟 |
| **B（建议一期）** | 实时：算目标租户列表（Whitelist 或 All 的启用租户，上限 N）→ 逐个 `RunAsTenant` + `GetByPondAsync` | **强制**：Mode=All 时也先限制为「最近活跃且双开租户 Top N」（配置 `CrossScanMaxTenants`，默认 20） | 白名单 2 租户可撮合；All+超 N 时行为有文档 |
| **B→A** | 一期 B，租户数&gt;阈值或 All 全量需求时再上 A | 升级安排在 **§7 阶段·加固上线**（候选索引 + 压测），**不是**附录 C「产品-通知」 | — |

**拍板**：C9 = **B→A**（拍板包已定；细则见 §4.9）；`CrossScanMaxTenants` 默认 20，截断后扫不到更远租户**一期接受**（附录 E · 软默认）。

---

#### C10 · 「已通过·待生效」期间平台关挂单权限

**业务问题**：申请单 `ApprovedPendingEffect`，EffectTime 未到，平台把 `AllowHangPayout` 关掉，到点怎么办？

| 选项 | Job 到点逻辑 | 验收 |
| --- | --- | --- |
| **A（建议）** | 到点重新检查：平台挂单权限仍覆盖申请涉及的开关/费率项，且区间仍包含申请费率 → 才写入生效列；否则 Status=`CancelledByGate`，通知租户 | 关权限后到点不生效 |
| **B** | 到点无条件写生效值（权限关了也写 ExternalEnabled=true，但撮合主流程仍会因权限或开关未开而进不了跨租户撮合） | 配置显示「开」但撮合不出去——页面显示与实际撮合不一致 |
| **C** | 平台关权限时**立即**作废所有待生效申请 | 关权限瞬间待生效消失 |

**拍板**：C10 = **A**（与 §4.6.0 拍板包一致）

---

#### C11 · 商户后台 / OpenAPI 是否暴露跨租户

| 选项 | MerchantAdmin 列表 | OpenAPI 查单 | 验收 |
| --- | --- | --- | --- |
| **A（建议）** | 可显示 `MatchScopeText=跨租户撮合`；**不**显示对手租户码/对手商户 | 响应不新增对手租户字段 | 抓包无 TargetTenant |
| **B** | 显示对手租户码 | 可选扩展字段 | 需商户合同允许 |
| **C** | 商户侧完全不展示跨租户字样（与 Local 无区别） | 无字段 | 仅总后台可见 |

**拍板**：C11 = **A**（与 §4.6.0 拍板包一致）

---

#### C12 · 租户后台订单列表（代收 V2 等）展示粒度

| 选项 | 租户代收/代付/撮合列表 | 租户能否点进对手详情 | 验收 |
| --- | --- | --- | --- |
| **A（建议）** | 显示「跨租户撮合」+ 本侧单号；对手租户显示 **码或名**（运营要追溯）；对手商户用户脱敏 | 不可 `RunAs` 进对手库写操作；只读摘要来自公共索引 | 租户客服能知对手租户，不能改对手单 |
| **B** | 只显示「跨租户」，不显示对手是谁 | 不能 | — |
| **C** | 与总后台同级穿透 | 能打开对手订单全文 | 权限模型大改，不建议一期 |

**拍板**：C12 = **A**（与 §4.6.0 拍板包一致）

---

#### C13 · 匹配成功后双侧订单写序（补强，原方案过粗）

**固定算法（若反对请改选项）**：

1. 公共库发号 `CrossMatchId`（雪花/序列表）  
2. **先收方库**：扣减代付剩余可撮金额 + 插/更 `HxOrderMatching`（`MatchScope=Cross`）+ 本地事务提交  
3. Outbox：`CreatePeerRechargeSide`  
4. 消费者 **付方库**：写充值侧 matching/关联；失败重试；超限 → 收方补偿释放 + 索引 `CrossSyncState=Conflict`  
5. 收方成功后：先钱包双 Hold（本金→费），再公共库索引 `PendingPeer` + Outbox `CreatePeer`（预扣与索引不同事务，见 §4.10 / 本金专章）；付方 Job 成功 → `MatchedBoth`/`Normal`；审过后再结清费入付方、本金入收方

| 选项 | 说明 |
| --- | --- |
| **A（已定）** | 「收方先、付方后」+ 预扣时机按 C5/§4.10 |
| **B** | 付方先、收方后 |
| **C** | 先写公共索引 Pending，再并行写两侧（更易双悬空，要更强对账） |

**拍板**：C13 = **A**（收方先）+ 完整性见「澄清 · C13」与 §4.10。

---

#### C14 · CrossSyncState 枚举定稿

| 值 | 含义 | 谁可写 |
| --- | --- | --- |
| `Normal` | 双侧一致、可审/可结 | Coordinator |
| `PendingPeer` | 主侧已写，等对端 | Coordinator |
| `Settling` | 终态后钱包处理中 | FeeSettle |
| `Conflict` | 超限仍不一致，人工 | ReconcileJob |
| `Cancelling` | 取消同步中 | Cancel flow |

现列默认 `'Normal'` 保留。充值单已有 `CrossSyncState`；**建议**公共索引也存一份；代付单若缺列则补同名列（实现任务写明 ALTER）。

**拍板**：C14 = **采用上表**（与订单列对齐；公共索引同步存一份。编排细态另见 §4.10 `SagaState`，二者映射见表后说明）

`SagaState`（编排）↔ `CrossSyncState`（订单/运营）：`PendingPeer→PendingPeer`；`MatchedBoth/Settled→Normal`；`Settling→Settling`；`Cancelling→Cancelling`；`Conflict→Conflict`。

---

### 4.7 拍板回复模板（复制即可）

```text
跨租户撮合拍板：
按建议包
或：
C1= A/B/C
C2= A/B ；区间= A1/A2
C3= A/B
C4= A/B/C
C5= A/B ；Bal<0= 停全部/仅停Cross
C6= A/B
C7= A/B/C
C8= A/B
C9= A/B/B→A
C10= A/B/C
C11= A/B/C
C12= A/B/C
C13= A/B/C
C14= 采用 / 修改说明
```

**阻塞规则（更新）**：主拍板 + 附录 C/D/E 已齐；`@@TL` 批附录 E 契约后开「阶段·配置域」。存储按 §4.8 场景矩阵实施，禁止「所有读都走搜索索引 / 写完后读是否立即可见不管」。

---

### 4.8 存储选型：按业务场景（C15，不要不加区分地一律套用）

先前「读一律 ES、写一律 SQL」过粗。正确做法是：**先问业务要强一致还是要吞吐/跨库检索**，再选 SQL / ES / Redis / 公共库索引。

#### 4.8.1 选型准则（四问）

1. **错一点是否直接亏钱或错撮？** → 必须 SQL（或 Redis 原子结构），ES 最多异步镜像。  
2. **是否跨多个租户库才能拼出一页？** → 列表主读 ES 或公共库索引；禁止运行时一次查遍 N 个租户库。  
3. **是否秒级实时、且键空间有限（池内挂单）？** → Redis（现网撮合池已如此），上 ES 只会更慢也更不准。  
4. **量是否小、变更是否配置型？** → 纯 SQL 即可，不上 ES。

写路径共性：凡改余额、额度、订单状态、跨租户权限与开关配置，**先 SQL 提交**；需要被检索的再 **Outbox → ES upsert**（复用/扩展现有 `OrderEsSyncService`）。ES **永远不是**账本或撮合锁。

#### 4.8.2 场景矩阵（适合 / 不适合）

| # | 业务场景 | 主存 | 是否上 ES | 原因 |
| --- | --- | --- | --- | --- |
| S1 | 挂单权限与外部撮合开关/费率/白名单判定（撮合主流程） | 公共库 SQL + 短 TTL 缓存 | **不适合 ES** | 要强一致；ES 延迟会导致错配或漏配 |
| S2 | 本池 / 跨池候选扫描 | **Redis** 租户池（现网） | **不适合 ES** | 实时、高频、按金额/池过滤；ES 非撮合锁 |
| S3 | 匹配成功写 matching、扣剩余额、`CrossMatchedAmount` | 各租户库 SQL 事务 | 事后同步 ES | 事务与补偿在 SQL；ES 仅供以后查询 |
| S4 | 钱包预扣 / 退回预扣 / 收付结算（C5） | **公共库 SQL** ledger | **不以搜索索引为准**；流水列表一期 SQL | 资金对账以库里的流水为准；量明显变大后再考虑 ledger 只读索引 |
| S5 | Outbox / `CrossSyncState` / 对账 Job | SQL | 不上 ES | 状态机与重试依赖关系库 |
| S6 | 总后台「跨租户订单查询」列表+筛选+页合计 | 段投影 `hxcrossmatch_query`（一份=CrossMatchId） | **适合且已实现** | 组装公共索引+收付双方摘要与显示名；可筛 SagaState |
| S7 | 同上「导出」大结果 | 同 S6；≤1万 from/size，>1万 search_after；失败回退公共索引 SQL | 适合且已实现 | 避免导出打爆租户库；不扫 N 库 |
| S8 | 订单/撮合**详情**（凭证、审核记录、即时状态） | **SQL 回源**（ES 可先定位 `CrossMatchId`） | 详情不要只信搜索索引 | 刚二审完要立刻看见；凭证大字段不在 ES |
| S9 | 平台审单待办（抢单、分配、提交一审/二审） | SQL（`hx_review_queue` 等） | **列表可辅 ES，写/抢单必须 SQL** | 抢单要行锁/版本号；ES 无法做「抢到唯一客服」 |
| S10 | 审单查询（历史已审、多条件检索） | ES 主读（现网审单查询可对齐） | 适合 | 偏检索、可接受秒级延迟 |
| S11 | 租户后台本租户代收/代付/撮合列表 | **本租户 SQL 或已有单租户 ES 通道** | 单租户可沿用现网；**不必**为 Cross 再强制 ES | 不必跨多个租户库拼页；与 Local 一致即可 |
| S12 | 租户看 Cross 单上的「对手租户摘要」 | 公共库 `hx_cross_match_index` 点查 或 ES get | 点查 SQL 索引即可；列表多再 ES | 单条强一点；不是大扫描 |
| S13 | 撮合池数据 V2（金额档、即将过期） | **Redis 聚合**（扫各租户池或维护计数） | 一期不上 ES；历史趋势才考虑 | 要「当前池」不是「历史订单」 |
| S14 | 配置、申请单、审核流、全局费率区间 | 公共库 SQL | **不上 ES** | 量小、要立即生效（C2） |
| S15 | 流转记录/操作日志（详情时间线） | SQL 生命周期/专用 log 表 | 量大后再归档 ES | 详情与审单同屏，宜跟单号 SQL 查 |
| S16 | 商户 OpenAPI 查单 | 本租户 SQL（现网） | 保持 | 商户契约延迟敏感，不引入 ES 依赖 |

#### 4.8.3 和「读写分离」的准确说法

| 说法 | 对本项目 |
| --- | --- |
| 所有读走 ES | **否** — 撮合主流程、资金、详情、抢单、配置、池子都不该 |
| 所有写走 SQL | **是** — 业务写一律 SQL（+ Redis 池结构） |
| 跨租户大检索读 ES | **是** — S6/S7/S10 |
| SQL 与 ES 双写同步 | **仅对需要被 S6/S7/S10 检索的实体**（Cross 撮合/订单投影），不是全库每张表 |

#### 4.8.4 Cross 相关同步范围（避免「什么都 sync」）

**必须进 ES 投影的字段（供 S6）**：段投影 `hxcrossmatch_query` 一份=`CrossMatchId`；含 `SagaState`/`CrossSyncState`/`FeeSettleStatus` 原始 int + 中文冗余、双边租户码/名、商户码/名、单号、金额费率、`displayStatus`、时间。  

**不要指望 ES 的**：钱包余额、Remaining 额度、跨租户相关开关、池内排队位置、Outbox 游标、凭证图片二进制。

同步时机：S3/审单终态/取消补偿等 **SQL 成功之后** Outbox → upsert；允许列表晚 1～数秒；详情 S8 不依赖这场同步完成。

#### 4.8.5 验收（按场景）

| 场景 | 断言 |
| --- | --- |
| S1/S2 | 关掉 ES，撮合与跨池匹配仍可用 |
| S4 | 对账只比对库里的流水 |
| S6 | 跨租户列表不访问 N 个租户连接串 |
| S8 | 二审提交返回后详情 SQL 已是新状态（允许列表 ES 稍后） |
| S9 | 两客服同时抢同一待审单，只有一人成功（SQL 版本号） |
| S13 | 池看板与 Redis 池计数误差在约定刷新周期内 |
| S14 | 平台改费率后下一次撮合判定读到新值（缓存失效），不经 ES |

---

### 4.9 撮合池专项设计（可落地）

> 结论先行：**不新建「全球大一统 Redis 池」**。继续「每租户一套 Redis 池」；跨租户只是多读几套池。看板用计数索引，不拿 Elasticsearch 做撮合。

#### 4.9.1 现网基线（必须保留）

| 结构 | Key（经 `TenantCacheKey`，非 T0001 带 `t:{code}:`） | 作用 |
| --- | --- | --- |
| Hash | `WithdrawOrder_QKey` → field=`OrderId`，value=`OrderWithdrawalInQDto` | 代付挂单正文 |
| ZSet | `WithdrawOrderPondIndexKey:{pondId}`，score=创建时间 | 按撮合池取候选 |

证据：`OrderMemoryStoreServices`（扫头 320 + 尾 640，批量 HGET，清过期）。

本租户撮合路径：**零改语义**，仍只碰当前租户前缀下的 Key。

#### 4.9.2 目标形态：三层池

```text
┌─────────────────────────────────────────────────────────┐
│ L1 租户业务池（撮合读写以这里为准）                            │
│   每租户：Hash + Pond ZSet（现网，可扩展字段）              │
├─────────────────────────────────────────────────────────┤
│ L2 跨租户路由（不算池，是选「去谁的 L1」）                  │
│   公共库配置 + 短缓存 → 目标租户列表（C9 一期）             │
│   后期可选：mt:cross:pond:{pondId}:amt 候选索引（C9 二期） │
├─────────────────────────────────────────────────────────┤
│ L3 看板计数（只读运营，非撮合锁）                           │
│   mt:cross:poolstats:{tenant|ALL}:{amount} → 待撮合/将过期 │
└─────────────────────────────────────────────────────────┘
```

| 层 | 谁写 | 谁读 | 可否 ES |
| --- | --- | --- | --- |
| L1 | 入池/更新/出池/撮合锁定 | 本租户匹配；跨租户时 `BuildFor(目标租户)` 读 | 否 |
| L2 | 配置变更失效缓存；二期入出池双写索引 | `CrossMatchCandidateSelector` | 否 |
| L3 | 入出池时 INCR/DECR 或定时扫 L1 重算 | 撮合池数据 V2 API | 否（历史趋势另议） |

#### 4.9.3 入池（代付进 L1）

触发：现网 `WithdrawInMatchmaking` 进 NXH 成功时 `AddAsync`。

相对现网增量：

1. DTO 增加（或并行小 Hash）：`TenantCode`、`AllowCrossPull`（跨租户可被拉取；**一期赋值=租户级权限∧外部开关，注释写明后续可按商户扩展**）、`PayoutFeeRate`（入池时生效代付单费率）、可选 `PayType`/`Channel` 已有则复用。  
2. `AllowCrossPull=false` 的单：**本池可撮，跨租户扫描直接跳过**（关掉跨租户开关后 Update 写成 false，或出池重入）。  
3. 入池成功后维护 L3：按金额档 `HINCRBY` 待撮合笔数；记录 `ExpirationTime` 供将过期统计。  
4. **不**在入池时写入对端租户池；单始终只存在于归属租户 L1。

代收侧：现网是「拉代付候选」，一般不把代收长期丢进同一 Withdraw Hash；跨租户保持该模型——**池里挂的是收方代付单，付方带着金额来匹配**。

#### 4.9.4 本租户匹配（不变）

```text
付方代收请求 → GetByPondAsync(本租户 pondId, predicate, amount)
             → 匹配到则本租户撮合成交
             → 未匹配 → 进入 4.9.5
```

#### 4.9.5 跨租户匹配（读多个 L1）

```text
1. 断言本侧平台挂单权限与外部撮合开关 + 本侧挂单方向权限
2. ResolveTargets(本租户配置)：
     Mode=Whitelist → target 表
     Mode=All       → 双开租户 ∩ CrossScanMaxTenants（默认 20，可配）
3. 按稳定顺序（如租户码 / 最近成交分）遍历目标租户 T：
     a. BuildFor(T) + GetByPondAsync(pondId, predicate, amount)
     b. predicate 额外：AllowCrossPull
                      && 对端平台挂单权限与外部撮合开关（缓存）
                      && Mode 双向允许
                      && 收方.PayoutFeeRate >= 付方.PayinFeeRate（C7）
                      && 钱包预估可预扣（C5，可先轻量校验再锁）
     c. 选中一单 → 分布式锁（见 4.9.6）→ Coordinator 写库（C13）
4. 全部没有匹配到 → 本租户渠道/供应商
```

一期 **不做** 把多租户订单合并进同一个 ZSet；二期若 All 模式租户过多，再上 L2 候选索引（按 `pondId+amount` 存 `tenantCode:orderId`），入出池双写，匹配先查索引再 `BuildFor` 精读 Hash。

#### 4.9.6 锁定与防双花（池层）

现网有订单锁语义；跨租户必须显式：

| 步骤 | 机制 |
| --- | --- |
| 候选选中后 | Redis 锁 `mt:cross:lock:{tenant}:{orderId}`，TTL 短（如 15～30s），value=LockerToken |
| 锁失败 | 换下一候选 |
| SQL 扣减剩余额成功 | 更新 L1 DTO（剩余额/MatchedMoney）或出池；释放锁 |
| SQL 失败 / 超时 | 释放锁；L1 保持可撮 |
| 多段拆单（C3） | 每段锁同一代付单一次；剩余额以 SQL 为准，L1 跟 SQL 成功后更新 |

禁止：只改 Redis 不算成交；禁止无锁跨租户「先出池再写库」导致他租户并发吃同一单。

#### 4.9.7 出池 / 过期

| 事件 | L1 | L3 |
| --- | --- | --- |
| 全额撮完 / 转供应商 / 取消 | `RemoveAsync` | 对应金额档计数 −1 |
| 部分成交（拆段） | `UpdateAsync` 剩余额 | 金额档可能迁移（−旧档 +新档）或只调剩余展示 |
| `ExpirationTime` 到期 | 现网扫描删除 | 计数校正（定时全量对账 Job 校正） |

#### 4.9.8 撮合池数据 V2（看板）

原型：按金额看待撮合笔数、5 分钟内将过期笔数/金额。

| 方案 | 做法 | 适用 |
| --- | --- | --- |
| **推荐一期** | L3 计数 + 可选「将过期」ZSet（score=过期时间）；API 读 `ALL` 或按租户过滤 | 运维看板 |
| 定期校正 | Job 每 N 分钟按双开租户 `BuildFor` 扫 Pond ZSet 重算 L3 | 防计数漂移 |
| 不采用 | 每次打开看板实时扫全部租户全量 Hash | 租户一多会超时或扛不住 |
| 不采用 | 用订单搜索索引当「当前池」 | 延迟大，且已出池单仍在索引 |

接口形态建议：`GET api/v2/platform/crossMatch/poolStats?scope=ALL|tenant&payType=` → 金额档数组。

#### 4.9.9 与 PondId / 通道的关系

- 跨租户仍要求 **支付方式 / 池 Impedance 与现网 predicate 一致**（同一 `MatchingPondId` 语义或映射表）。  
- 若各租户 Pond 配置不一致：配置域增加「跨租户可比对池」约定（同 PayType 默认 pond=1 等），实现时写进 `CrossMatchCandidateSelector`，避免跨池乱配。  
- **已定（P1，用户 2026-12-04）**：跨租户通道/池过滤 **沿用现网本池规则**（同 `MatchingPondId` 取候选 + 现网 `ChannelType` 谓词，含 ZFB 代收可配 ZFB/YHK 代付等现网特例）；**不**另做更松或更严的跨租户专用映射。

#### 4.9.10 验收（池专项）

1. 关跨租户配置：T0001/任意租户入池出池与现网一致。  
2. 仅本池有单、且两侧权限与开关都打开：本池未匹配后能匹配到目标租户池中的单。  
3. 目标单 `AllowCrossPull=false`：跨租户匹配选不中。  
4. 两租户并发抢同一代付：仅一笔成交（锁 + SQL）。  
5. 一笔代付拆两段跨两租户：L1 剩余额与 `CrossMatchedAmount` 与 SQL 一致。  
6. 看板金额档与抽样 Redis 实扫误差在校正周期内。  
7. 停搜索索引：撮合与看板仍可用。

---

### 4.10 Saga + 公共库 Outbox + Job（实现规格）

本节把 C13/C16 落到 **类、表、状态、命令、Job 算法**。Outbox/Saga 以本节为准；**本金+费钱包时序、SubType、Conflict/孤儿**以 `cross-tenant-principal-wallet-clearing.md` 为准（与本节冲突时改本节）。

#### 4.10.1 三件套各自干什么（不要混）

| 组件 | 是什么 | 不是什么 | 落点 |
| --- | --- | --- | --- |
| **Saga（编排）** | 一段 Cross 成交的**状态机 + 下一步决策**；决定「该写谁、失败写补偿还是 Conflict」 | 不是框架（无 MassTransit Saga、无 CAP）；不是跨库事务 | `CrossMatchCoordinator` + 公共索引 `SagaState`/`CrossSyncState` |
| **Outbox（待办表）** | 公共库里「下一步要做的命令」行；与**同一步的公共库业务**同事务写入 | 不是 MQ；不替代现网入撮合 Rabbit | 表 `hx_cross_match_outbox` |
| **Job（消费者）** | Quartz 定时扫 Pending、原子领取、按命令 `RunAsTenant` 执行、标成功/重试/失败 | 不是撮合主流程；不在 MerchantApi 同步等对端写完 | `HX.Matching.Quartz.Job` → `CrossMatchOutboxProcessor` |

**一句话**：撮合主流程保证「收方库落库 → 钱包双 Hold（本金后费，独立事务）→ 公共索引+Outbox 同事务落库」；对端库、审单同步、补偿、ES 由 Job 最终一致执行。

#### 4.10.2 对齐现网写法（证据）

现网可抄的模式：`PlatformSyncOutboxService`（公共库 `hx_platform_sync_outbox`）：

- 入队：`Insertable` Status=`Pending`
- 消费：`ProcessPendingAsync` → 超时 Processing 回收 → 按 Id 取候选 → `TryClaim`（`Pending→Processing` 且 `ExecuteCommand==1`）→ `Apply` → `Succeeded`；失败加 `RetryCount`、`NextRetryTime` 退避，超限 `Failed`
- 幂等：唯一索引 `(BizType, TargetTenantCode, BizKey, Version)`

跨租户 Outbox **复用同一套领取/重试语义**，单独建表（字段多 `CrossMatchId`、`Command`、补偿关联），**不要**把资金类命令塞进 `hx_platform_sync_outbox`（菜单同步与撮合资金混表不利于对账与限流）。

租户切换：一律 `TenantContextExecutor.RunAsTenantAsync(tenantCode, TenantContextSource.Job, …)`（与 `PlatformReviewAssignService` / `TenantJobRunner` 一致）。

#### 4.10.3 代码落点（给 @@BE）

```
ServiceCore/MultiTenant/CrossMatch/
  CrossMatchCoordinator.cs          # Saga 入口：匹配成功/审单终态/取消发起
  CrossMatchSagaStates.cs           # 状态常量
  CrossMatchOutboxCommands.cs       # Command 常量 + Payload DTO
  CrossMatchOutboxWriter.cs         # 公共库同事务入队
  CrossMatchOutboxProcessor.cs      # ProcessPending + Claim + 分发
  CrossMatchOutboxHandlers/
    CreatePeerHandler.cs            # 付方库写对端
    ReleaseReceiverHandler.cs       # 补偿：释放收方额度 + 退本金Hold + 退费Hold
    SyncPeerStateHandler.cs         # 审单/完成态同步对端
    CancelPeerHandler.cs            # 取消对端
    SettleWalletHandler.cs          # 结清：费入付方 + 本金入收方 / 退差额
    UpsertEsHandler.cs              # 可选：调现有 OrderEs 同步
  CrossMatchPrincipalSettleService.cs # 本金 Hold/Refund/Credit/Reverse（本金专章）
  CrossMatchReconcileService.cs     # 对账 → Conflict 告警 / 补投 Outbox
  CrossMatchOrphanHoldReconciler.cs # 无索引孤儿：费+本金自动退

Model/.../HxCrossMatchIndex.cs      # 公共索引 + SagaState
Model/.../HxCrossMatchOutbox.cs     # Outbox 实体（IPublicDbEntity）

Quartz.Job 或 Tasks/
  Job_CrossMatchOutbox.cs           # 每 2～5s 调 ProcessPending
  Job_CrossMatchReconcile.cs        # 每 1～5min 扫悬挂

Sql/multi-tenant/
  2026-12-04_cross_match_v2_public.sql   # 公共库一份（表+任务+菜单）
  2026-12-04_cross_match_v2_tenant.sql   # 租户库一份（每库执行）
```

撮合主流程挂点：`MatchmakingService` 本池未匹配且权限与开关都开 → `CrossMatchCoordinator.TryMatchAsync`；**不**新建第二套撮合入队。

#### 4.10.4 表：`hx_cross_match_index`（Saga 真相源）

公共库一行 = 一段 Cross（C3 多段则多行，各有独立 `CrossMatchId`）。

| 列 | 说明 |
| --- | --- |
| `CrossMatchId` | PK；平台发号（雪花/序列） |
| `WithdrawalTenantCode` / `RechargeTenantCode` | 收方 / 付方 |
| `WithdrawalOrderId` / `RechargeOrderId` | 两侧业务单号（付方可能 Pending 时空） |
| `MatchingOrderId` 或两侧 Matching 号 | 与现 `HxOrderMatching` 对齐字段以实现时定 |
| `Amount` / `SettleRate` / `FeeAmount` | 金额与费率快照 |
| `SagaState` | 见下表状态机（编排用） |
| `CrossSyncState` | 与订单列对齐：`Normal/PendingPeer/Settling/Conflict/Cancelling`（运营/对账用） |
| `HoldLedgerId` / `HoldAmount` | 费预扣流水引用（C5） |
| `PrincipalHoldLedgerId` / `PrincipalHoldAmount` / `PrincipalAmount` / `PrincipalSettleStatus` | 本金预扣与结清（见本金专章 §5） |
| `CreateTime` / `UpdateTime` / `Version` | 乐观并发；Handler 更新索引时带 Version |

唯一约束建议：`(WithdrawalTenantCode, WithdrawalOrderId, CrossMatchId)`；列表索引：`SagaState + UpdateTime`。

#### 4.10.5 表：`hx_cross_match_outbox`（命令队列）

对齐 `hx_platform_sync_outbox`，加 Cross 专用列：

```text
hx_cross_match_outbox（公共库）
  Id              bigint identity PK
  CrossMatchId    varchar/bigint  NOT NULL   -- 归属哪段 Saga
  Command         varchar(64)     NOT NULL   -- 见命令表
  TargetTenantCode varchar(16)    NOT NULL   -- RunAs 目标；公共库命令可用空串或 PUBLIC
  BizKey          varchar(128)    NOT NULL   -- 默认 = CrossMatchId；同命令多次用后缀
  Version         bigint          NOT NULL   -- 入队时取索引 Version 或单调序号
  Payload         nvarchar(max)   NULL       -- JSON：金额、单号、费率快照等
  Status          varchar(20)     NOT NULL   -- Pending/Processing/Succeeded/Failed/Dead
  RetryCount      int             NOT NULL default 0
  NextRetryTime   datetime        NULL
  LastError       nvarchar(2000)  NULL
  CreateTime / UpdateTime
```

索引：

- `IX_cross_outbox_poll`：`(Status, NextRetryTime, Id)` 供 Job 拉取  
- `UQ_cross_outbox_idem`：`(Command, TargetTenantCode, BizKey, Version)` 防重复入队  

**入队铁律**：Outbox 行必须与**同一步公共库索引写入**在同一 SqlSugar 事务提交。**钱包预扣不在该事务内**（先本金 Hold、再费 Hold，各自钱包事务；见本金专章 §3、F.10）。租户库已提交、公共库未提交的窗口，靠对账 Job 修补（见 4.10.10）。

#### 4.10.6 Saga 状态机（`SagaState`）

```
(无)
  │ Coordinator：收方库成功后开公共事务
  ▼
PendingPeer ──────── Outbox: CreatePeer
  │ Job 付方库写成功
  ▼
MatchedBoth ──────── 可选 Outbox: UpsertEs；进平台审队列
  │ 平台审终态（通过；出售方优先成功后判失败也算通过，见 4.10.11a）
  ▼
Settling ─────────── Outbox: SettleWallet
  │                   费：付方 CrossFeeCredit；多预扣退收方
  │                   本金：收方 CrossPrincipalCredit；多预扣退付方
  │ 钱包成功（费+本金状态均 Settled）
  ▼
Settled              终态；Outbox: SyncPeerState(Completed) + UpsertEs

任一步可转入：
  Cancelling ── Outbox: CancelPeer / ReleaseReceiver ──► Cancelled
  Conflict   ── 超限失败或对账发现漂移；人工；可补投 Outbox 修复
```

与订单 `CrossSyncState` 映射：`PendingPeer→PendingPeer`；`MatchedBoth/Settled→Normal`；`Settling→Settling`；`Cancelling→Cancelling`；`Conflict→Conflict`。

#### 4.10.7 命令清单（`Command`）

| Command | TargetTenant | 做什么 | 成功后索引 | 失败超限 |
| --- | --- | --- | --- | --- |
| `CreatePeer` | 付方 | 付方库插/更 matching+充值关联；幂等键=CrossMatchId | → `MatchedBoth`；可再入队 `UpsertEs` | 入队 `ReleaseReceiver`；索引仍 PendingPeer 直至补偿成功或 Conflict |
| `ReleaseReceiver` | 收方（+公共） | 释放收方额度；**退付方本金 Hold + 退收方费 Hold**；索引 Cancelled 或 Conflict | → `Cancelled` 或 `Conflict` | → `Conflict` + 告警（Held 不自动退，人工） |
| `SyncPeerState` | 对端租户 | 把审单/完成/失败态写到对端订单与 matching | 不改 Saga 主态（已 Settled/Cancelled） | 重试；对账扫 |
| `CancelPeer` | 对端 | 对端取消；与发起侧 `CrossCancelRequested` 配对 | → `Cancelled`（两侧都完） | Conflict |
| `SettleWallet` | PUBLIC | 预扣转实扣、付方可得入账（若拆步）；Ledger 幂等 `OrderNo=CrossMatchId` | → `Settled` | 重试；Settling 超时对账 |
| `UpsertEs` | PUBLIC/两端 | 调现有/扩展订单搜索同步 | 不改 Saga | 失败可丢（列表可晚），不影响资金 |

禁止：在 Handler 里再开分布式事务；禁止 Handler 同步连环写三个库还不入队。

#### 4.10.8 主路径时序（匹配成功，C13=A）

```
MatchmakingService（收方租户上下文）
  │ 本池未匹配 && CanParticipate
  ▼
CrossMatchCoordinator.TryMatchAsync
  │1. 选目标租户池命中付方候选（RunAs 读池，不写付方）
  │2. 收方库本地事务：
  │     扣 RemainMatchingAmount / 加 CrossMatchedAmount
  │     写 HxOrderMatching MatchScope=Cross, CrossSyncState=PendingPeer
  │     提交
  │3. 预检：付方余额够本金；收方余额够费 —— 不够则回滚②，试下一候选
  │4. 钱包事务：付方 CrossPrincipalHoldDebit（先本金）
  │5. 钱包事务：收方 CrossFeeHoldDebit（后费；失败则退④）
  │6. 公共库本地事务（失败则双 Refund + 回滚②；见 4.10.10 / F.10）：
  │     发号 CrossMatchId（若未提前发号则此处发）
  │     插 hx_cross_match_index（含费+本金 Hold 字段）SagaState=PendingPeer
  │     插 outbox CreatePeer (Target=付方, BizKey=CrossMatchId)
  │     提交
  │7. 返回撮合主流程：本侧已匹配；对端稍后由 Job 补齐
  ▼
Job_CrossMatchOutbox（秒级）
  Claim CreatePeer → RunAs(付方) 写对端
  成功：索引 MatchedBoth + CrossSyncState=Normal；写平台审队列（C4）
  失败：重试 → 超限入队 ReleaseReceiver（退本金+退费+释放额度）
```

**撮合主流程不 await 付方库。** 商户下单接口/撮合消费只感知收方侧成功。

#### 4.10.9 Job 消费算法（照抄并加强）

`CrossMatchOutboxProcessor.ProcessPendingAsync(take)`：

1. 回收：`Processing` 且 `UpdateTime < now-10min` → `Pending`（防进程崩溃死锁）。  
2. 查询：`Status=Pending AND (NextRetryTime IS NULL OR <= now)` OrderBy Id Take N。  
3. 逐条 `UPDATE … SET Status=Processing WHERE Id=@id AND Status=Pending`；影响行≠1 则跳过。  
4. `switch(Command)` 调 Handler；Handler **必须幂等**（先查对端是否已有 CrossMatchId / Ledger）。  
5. 成功：Outbox=`Succeeded`；按命令更新索引 `SagaState`（带 Version 乐观锁，冲突则视为并发已处理）。  
6. 失败：`RetryCount++`；`NextRetryTime=now+min(300, 5*RetryCount)` 秒；未超限回 `Pending`，超限（建议 8，与平台 Outbox 一致）→ `Dead`，并按命令表入队补偿或标 `Conflict`。  
7. 全局限流：单次 take 默认 50；可按 Command 分两个 Job（资金类 / ES 类）避免 ES 拖慢补偿。

部署：默认只在 **`HX.Matching.Quartz.Job`** 跑消费；多实例时靠 Claim 行锁，不必另加全局 Redis 锁（可选 `mt:job:CrossMatchOutbox` 减并发噪音）。

#### 4.10.10 裂缝与对账（必须实现，不是可选）

| 裂缝 | 现象 | 修复 |
| --- | --- | --- |
| 收方库已提交，公共事务失败 | 有 Cross matching，无索引/无 Outbox | Coordinator：`RollbackReceiver`；若回滚也失败 → 公共库落/抬 `Conflict` 线索（`TryMarkConflictClue`）；预扣孤儿由对账退 |
| CreatePeer 一直失败 | 索引 PendingPeer 超时 | 2 分钟补投 CreatePeer；10 分钟改 Cancelling + 同事务入队 ReleaseReceiver |
| 付方已写，Outbox 标成功前崩溃 | 对端有单，Outbox 仍 Processing→回收再跑 | Handler 幂等：发现已有镜像直接 Succeeded |
| 审单通过但 SyncPeer 失败 | 一侧终态一侧处理中 | Sync Dead → 索引 Conflict；对账 ≥30 分钟把 Dead Sync/Upsert **原地救活**为 Pending |
| 预扣成功结算失败 | Settling 超时 | 5 分钟补投 SettleWallet；人工看 Ledger |
| 取消无 Held / 撮合已 Fail | 卡在 Cancelling | 取消发起端与对账**一律**入队 ReleaseReceiver；Handler 即使 matching 已 Fail/缺失仍 RefundHold + 收到 Cancelled + UpsertEs |
| 索引已改、Outbox 没入上 | 进度变了任务丢 | Cancel / 审单通过 / PendingPeer 超时释放：公共库**同事务**改索引 + Enqueue |
| 预扣成功、索引未写（进程崩） | Ledger 有 HoldDebit 无索引 | 对账扫 HoldDebit>2 分钟且无 Refund/Credit：直接 `RefundHold`；终态索引仍 Held 同退并标 Refunded |
| 乐观并发覆盖 | 双 Job 抢改索引 | 关键更新带 `Version` 条件；对账补投也 bump Version |

`Job_CrossMatchReconcile`：扫 `SagaState in (PendingPeer, Settling, Cancelling)` 且 `UpdateTime` 超时；扫 `CrossSyncState=Conflict` 告警；**不自动改资金**除非对应补偿命令明确。

#### 4.10.11 审单与取消（挂到同一套）

- **审单（C4）**：平台审通过/拒绝只改公共审队列 + 主侧（约定收方）订单态，同事务入队 `SyncPeerState`；通过后再入队 `SettleWallet`（若预扣需转实扣）。  
- **取消/超时**：发起侧标 `CrossCancelRequested` + 索引 `Cancelling` + Outbox `CancelPeer`；若仍 `PendingPeer`（对端未建）则 `ReleaseReceiver` 即可。  
- **多段（C3）**：每段独立 `CrossMatchId`、独立 Outbox 行；一段 Conflict 不回滚已 `Settled` 段。

#### 4.10.11a 凭证审单终态与撮合费（2026-12-04 已定：对齐本租户审单）

原则：跨租户单的审单流程、订单处理与本租户撮合完全一致（`OrderMatchingReviewService` 一审 / 二审 / 终审，原型「撮合争议终审（V2）」即终审）；**撮合费跟着代付实际成交金额走**。

进入终审的情况与本租户一致：一审判出售方优先成功或不判定；一审成功、二审失败；二审判出售方优先成功或不判定；超时或商户查单机器人转终审。

| 审单结论 | 双方订单（同本租户） | 跨租户撮合费 |
| --- | --- | --- |
| 判定双方成功（一审 / 二审 / 终审） | 两边都成功 | 全额结算：收方预扣转给付方 |
| 判定双方失败（前面没有出售方优先成功） | 两边都失败 | 不结算：走取消，预扣全额退回收方 |
| 一审 / 二审判出售方优先成功 | 代付先成功，支付单等终审 | 先不结算也不退，等终审 |
| 终审判出售方优先成功 | 代付成功，流程结束 | 全额结算 |
| 出售方优先成功后，终审判失败 | 只把支付单做失败，撮合单和代付单保持成功 | 全额结算（代付已成交） |
| 终审部分成功（前面没有出售方优先成功） | 按审核金额成功 | 按 审核金额 × 结算费率快照 结算（舍入同预扣），多预扣的部分退回收方 |
| 出售方优先成功后，终审部分成功 | 代付已全额成功，支付单按审核金额成功 | 全额结算（代付已全额成交） |

实现落点：

- `OrderMatchingReviewService.FinalReviewAsync`：失败分支带「此前是否出售方优先成功」；部分成功分支带审核金额；终审出售方优先成功分支补上跨租户通知。
- `CrossMatchReviewBridge`：此前已出售方优先成功的失败按通过处理；部分成功时把索引 `FeeAmount` 改成实际撮合费（不超过 `HoldAmount`），与改 `Settling`、入队 `SettleWallet` 同一事务。
- `CrossMatchFeeSettleService.SettleAfterReviewAsync`：只处理 `Settling`；付方入账 `FeeAmount`，`HoldAmount - FeeAmount > 0` 时用 `CrossFeeHoldRefund` 退回收方；更新索引带 `Version` 和 `SagaState=Settling` 条件。
- 不加表、不加字段：`HoldAmount` 记预扣，`FeeAmount` 记最终结算额。

#### 4.10.12 与现网消息的边界

| 通道 | 用途 |
| --- | --- |
| 现网 Rabbit 入撮合等 | **保持不动**；Cross 仍从同一 `MatchmakingHostedService` 进 |
| `hx_cross_match_outbox` + Quartz | **仅**跨租户双侧写、补偿、结算、审单同步、ES 投影 |
| CAP / MassTransit | **不引入**；仓库内原 CAP 脚手架已按产品决定拆除，新代码禁止再引用 |

#### 4.10.12a Outbox 自动维护（已定）

| 状态 | 保留策略 | 实现 |
| --- | --- | --- |
| `Succeeded` | **自动清理删除**（不长期堆在 SQL） | `Job_CrossMatchOutboxCleanup`：按 `UpdateTime` 删除成功行；建议宽限期默认 **24h**（配置 `CrossOutbox:SucceededRetainHours`，便于短时排障），到期物理 `DELETE`；也可在标 Succeeded 后异步删，但仍建议保留短宽限期 |
| `Pending` / `Processing` | 一直保留到完成或进 Dead | 消费 Job + 超时回收 |
| `Dead` / 明确失败需人工 | **保留更久**（建议 30～90 天）再删或迁历史表 | 清理 Job 另阈值；删前可打运维告警摘要 |
| 清理与业务审计 | **Outbox 不是审计账本** | 业务追溯靠订单生命周期、撮合单、钱包流水、公共索引；不靠 Outbox 成功行 |

验收：成功积压不无限涨；配置缩短宽限期后清理 Job 能删光到期 Succeeded；误删不影响幂等（业务侧已按 `CrossMatchId` 落库）。

#### 4.10.12b 审计 / 撮合记录 / 订单生命周期与现网兼容（已定）

| 对象 | 现网 | Cross 怎么兼容 |
| --- | --- | --- |
| 订单生命周期 | 租户库 `hx_order_life` + 现网 `OrderLifeQueue` 写入 | **继续走同一套**：两侧租户在本库各写自己的生命周期；文案/扩展字段带上 `CrossMatchId`、对手租户码；**不**新建第二套「跨租户专用 life 表」替掉现网 |
| 撮合单 | 租户库 `HxOrderMatching`，现网 Local 写 `MatchScope=Local` | Cross 同行扩展：`MatchScope=Cross` + 同步态字段；Local 路径零改语义 |
| 流转/操作审计（详情时间线） | 跟单号查 SQL 生命周期（§4.8 S15） | 详情仍 SQL 回源；列表检索不靠 life 进 ES |
| 平台侧跨租户追溯 | 无统一索引时靠扫库 | 公共库 `hx_cross_match_index` 做段级台账；总后台跨租户列表主读 **订单/撮合 ES 投影**，不是 life 表 |
| 钱包/费用审计 | 公共库 ledger（Cross 撮合费） | 与订单 life 分离：钱看 ledger，单看 life + matching |
| T0001 / 关跨租户 | 仅 Local life | 行为与现网一致，无额外 Cross 生命周期行 |

原则：**审计真相在业务表（订单 life、matching、ledger、审队列）**；Saga/Outbox 只负责推进，不承担合规留存。

#### 4.10.12c 成功 Outbox /「消息表」要不要进 ES？（已定：**不必、默认不做**）

| 要不要 ES copy | 结论 |
| --- | --- |
| `hx_cross_match_outbox` 成功行 | **不进 ES**。执行完即临时数据，清理删除即可；ES 存这份无检索价值，还双份运维 |
| 现网 Rabbit 入撮合等消费成功痕迹 | **不按 Outbox 方式抄进 ES**；保持现网习惯 |
| 真正要进 ES 的 | 仅 §4.8 规定的 **订单/撮合检索投影**（跨租户列表、导出、可选历史审单查询） |
| 若运维要「待办执行痕迹」 | 打 **结构化日志 / NLog**（含 CrossMatchId、Command、耗时），或短宽限期内查 SQL；不要为 Outbox 建 ES 索引 |

一句话：成功消息表行 = 可删的进度条；要留存的是订单生命周期和资金流水，不是 Outbox 副本。

#### 4.10.13 实现约束（@@BE）/ 验证重点（@@QA）

**@@BE**

- 公共库实体实现 `IPublicDbEntity`；路由走 `TenantDbRouter.For<T>`。  
- 禁止在 Coordinator 撮合主流程 `RunAs` 写付方库（只读池选单除外）。  
- Ledger / matching 插入必须以 `CrossMatchId` 做业务幂等。  
- Outbox Payload 用 System.Text.Json，字段版本化，未知 Command 打 Dead 而非空 Succeeded。  
- 不把 Outbox 消费注册进 AdminV2/MerchantApi 宿主。

**@@QA 必测**

1. 付方库宕机：收方成功 → PendingPeer → 重试 → Release → 额度与预扣回到匹配前。  
2. CreatePeer 重复执行两次：付方仅一条镜像。  
3. 进程在 Processing 中杀：10 分钟内回收再跑且幂等。  
4. 审单通过后付方库断：Settled 侧与 Sync 重试最终一致。  
5. 两段 Cross：一段补偿不影响另一段 Settled。  
6. T0001 Local 回归：关跨租户配置时零 Outbox。

#### 4.10.14 最小 DDL 草案（实现任务可原样落库）

```sql
-- 公共库
CREATE TABLE dbo.hx_cross_match_outbox (
  Id bigint IDENTITY(1,1) NOT NULL CONSTRAINT PK_hx_cross_match_outbox PRIMARY KEY,
  CrossMatchId varchar(32) NOT NULL,
  Command varchar(64) NOT NULL,
  TargetTenantCode varchar(16) NOT NULL,
  BizKey varchar(128) NOT NULL,
  Version bigint NOT NULL,
  Payload nvarchar(max) NULL,
  Status varchar(20) NOT NULL,
  RetryCount int NOT NULL CONSTRAINT DF_hx_cross_match_outbox_RetryCount DEFAULT (0),
  NextRetryTime datetime NULL,
  LastError nvarchar(2000) NULL,
  CreateTime datetime NULL,
  UpdateTime datetime NULL
);
CREATE INDEX IX_hx_cross_match_outbox_poll ON dbo.hx_cross_match_outbox (Status, NextRetryTime, Id);
CREATE UNIQUE INDEX UQ_hx_cross_match_outbox_idem ON dbo.hx_cross_match_outbox (Command, TargetTenantCode, BizKey, Version);
```

索引表字段以实现任务 ALTER/CREATE 为准；必须含 `CrossMatchId`、`SagaState`、`CrossSyncState`、两侧租户与单号、金额费率快照、Hold 引用。

#### 4.10.15 完整流程（端到端 · 白话版，可转发同事）

> 读图约定：**收方** = 代付单那边的租户（付钱）；**付方** = 支付/代收单那边的租户（收钱）。  
> 「待办表」= 公共库里记下一步要做的事；「后台定时任务」隔几秒来执行。技术字段名见上文 §4.10.1～4.10.14。

##### A. 一张图看懂（从进撮合到结清）

```mermaid
flowchart TD
  A[订单进入撮合] --> B{本租户撮合池<br/>有没有合适单?}
  B -->|有| L[本租户撮合成功<br/>流程结束]
  B -->|没有| C{平台允许挂单<br/>且租户打开了外部撮合?}
  C -->|没有开| CH[走本租户自己的<br/>渠道/供应商]
  C -->|都开了| D[去别的租户池里找单]
  D -->|找不到| CH
  D -->|找到了| E[① 先在收方自己库里<br/>扣掉可撮合额度<br/>记下跨租户撮合单]
  E --> F[② 预检余额后<br/>先付方本金预扣<br/>再收方撮合费预扣<br/>再写公共索引+待办]
  F --> G[撮合这边先返回成功<br/>不用等付方库写完]
  G --> H[后台定时任务<br/>来取待办]
  H --> I[到付方库<br/>把对端订单也建好]
  I -->|建成功| J[两边都齐了<br/>进入平台审凭证]
  I -->|多次重试仍失败| R[回滚：退收方额度<br/>退本金Hold+退费Hold]
  R --> X[这笔跨租户作废<br/>或标成需人工处理]
  J --> K{平台客服审凭证}
  K -->|通过| S[结清本金入收方<br/>结清费入付方<br/>同步两边订单]
  K -->|拒绝或超时取消| Q[取消两边订单<br/>并双退预扣]
  S --> T[全部结清]
  Q --> U[已取消]
```

##### B. 正常成功时，谁先谁后

```mermaid
sequenceDiagram
  participant 队列 as 撮合队列
  participant 撮合 as 撮合服务
  participant 收方库 as 收方租户库
  participant 公共库 as 公共库
  participant 待办 as 待办表
  participant 定时 as 后台定时任务
  participant 付方库 as 付方租户库
  participant 总后台 as 总后台审单

  队列->>撮合: 来一单要撮合
  撮合->>撮合: 本租户池没匹配上
  撮合->>撮合: 去别的租户池挑到合适单
  撮合->>收方库: 扣额度、写本侧撮合单
  收方库-->>撮合: 写成功
  撮合->>公共库: 登记索引、预扣撮合费、写入待办
  公共库-->>撮合: 写成功
  撮合-->>队列: 本侧已匹配成功（先不等付方）

  loop 每隔几秒
    定时->>待办: 领取待办
    定时->>付方库: 在付方建对端订单
    付方库-->>定时: 建好了
    定时->>公共库: 标记两边已齐，进待审
    定时->>待办: 这条待办完成
  end

  总后台->>公共库: 客服审凭证通过
  总后台->>待办: 记下「结算」和「同步两边状态」
  定时->>公共库: 预扣转成正式扣费，付方入账
  定时->>付方库: 把完成状态写过去
  定时->>公共库: 标记整笔已结清
```

##### C. 付方那边一直建不出来时

```mermaid
flowchart LR
  P[付方建单反复失败] -->|重试多次仍不行<br/>或等太久| RR[启动回滚]
  RR --> W[把收方扣掉的额度加回去]
  RR --> H[把预扣的撮合费退回]
  RR --> I[这笔跨租户作废<br/>或标成需人工处理]
```

##### D. 中途取消或超时

```mermaid
flowchart TD
  A[订单超时或运营点取消] --> B[先在本侧记下要取消]
  B --> C{付方订单建好了没有?}
  C -->|还没建| D[只退收方额度<br/>并退预扣即可]
  C -->|已经建好了| E[两边都要取消<br/>并退预扣]
  D --> F[取消完成]
  E --> G[后台任务去取消对端<br/>并退钱]
  G --> F
```

##### E. 步骤对照表（发给同事用）

| 步 | 在干什么 | 数据写在哪 | 谁来做 | 做到哪一步了 |
| --- | --- | --- | --- | --- |
| 0 | 本租户池撮合 | 本租户库 | 撮合服务 | 本租户成交（不走跨租户） |
| 1 | 跨租户：先锁收方额度 | 收方租户库 | 撮合服务 | 本侧已记下 |
| 2 | 登记 + 预扣 + 写下待办 | 公共库 | 撮合服务（同一次提交） | 等付方建单 |
| 3 | 去付方建对端订单 | 付方租户库 | 后台定时任务 | 两边都齐，待审 |
| 4 | 平台审凭证 | 审单队列 + 主侧订单 | 总后台客服 | 待结算 |
| 5 | 正式扣费并同步两边 | 公共钱包 / 对端库 | 后台定时任务 | 已结清 |
| 补 | 建对端失败则回滚 | 收方库 + 公共钱包 | 后台定时任务 | 已作废 / 需人工 |
| 账 | 定期扫卡住的单 | 补写待办或告警 | 对账定时任务 | 卡住或需人工 |

一笔代付拆成多段、对接多个租户时：每一段都按上面走一遍；某一段失败，不影响已经结清的其它段。

---

## 5. 推荐总体方案（一句话）

在本租户撮合之后增加可开关的跨租户分支：公共库管授权与申请；池仍按租户隔离（§4.9）；撮合主流程用 Saga + **公共库 Outbox 表 + Job**（§4.10）写双侧订单并结算跨租户撮合费与本金；T0001 Local 路径兼容现网，参与 Cross 时资金与其他租户一视同仁（专章 P4）。

---

## 6. 影响范围

| 领域 | 路径 | 角色 |
| --- | --- | --- |
| 后端核心 | `HX.Matching.ServiceCore`（Matchmaking + MultiTenant） | @@BE |
| 模型/SQL | `HX.Matching.Model`；`Sql/multi-tenant/*` | @@BE / @@DEVOPS |
| 平台 API | `HX.Matching.AdminV2.WebApi` | @@BE |
| 租户后台 API | MerchantAdmin / AdminV2 tenant | @@BE |
| 任务 | `HX.Matching.Quartz.Job` | @@BE / @@DEVOPS |
| 前端 | 总后台/租户后台 V2 页（仓外或姊妹仓） | @@FE |
| 测试 | 双租户库集成、钱包、补偿、T0001 回归 | @@QA |

---

## 7. 分阶段实施

> 命名避让：下表「阶段」≠ 附录 C「产品-通池/通知」等拍板编号。口语可说「配置域阶段」「加固阶段」。

| 阶段 | 内容 | 退出条件 |
| --- | --- | --- |
| 阶段·设计 | 拍板齐；§4.10；附录 E 契约目录经 @@TL approved | @@TL 批准 |
| 阶段·配置域 | 配置+申请+审核+通知；无撮合主流程 | 管理端可配可审 |
| 阶段·撮合主流程 | Candidate + Coordinator；仅测试租户 | 双租户撮合成功打 Cross |
| 阶段·结算审单 | 钱包结算、审单同步、取消补偿 | 资金对账用例过（含 UC1～UC5） |
| 阶段·查询池 | 按 §4.8：列表/导出主读 ES；详情/审单写 SQL；池看板 Redis | S6 不扫多库；S8/S9 强一致 |
| 阶段·加固上线 | C9 二期候选索引（若需要）、压测、T0001 回归、开关预案 | @@QA 通过，@@TL 同意上线 |

---

## 8. 风险

| 风险 | 影响对象 | 触发 | 失败后果 | 缓解 |
| --- | --- | --- | --- | --- |
| 撮合主流程误伤本站撮合 | 全部租户含 T0001 | Cross 分支条件写错 | 撮合失败/错配 | 默认关；T0001 回归；特性开关 |
| 双侧状态分裂 | 跨租户订单 | 对端写失败未补偿 | 一边完成一边处理中 | Outbox+对账+Conflict 人工 |
| 钱包超扣/漏加 | 租户资金 | 结算重试非幂等 | 资金差错 | 账变幂等键=CrossMatchId |
| 扫池性能 | Job/MerchantApi | 全部租户模式 | 撮合超时 | 白名单优先；公共索引 |
| 审单归属不清 | 客服/合规 | Cross 单进入错误队列 | 无法结案 | 先定 C4 |

---

## 9. 验证要点（@@QA）

1. 权限与开关组合：平台×租户×挂单类型×模式×白名单  
2. Local 回归：关 Cross 时与基线一致；T0001 全链路  
3. Cross 成功：字段、快照、钱包 ±、流转日志  
4. 故障注入：付方库宕机、Outbox 积压、重复消费  
5. 审核：待生效、撤回、单待审约束  
6. 查询：仅 Cross；导出；详情穿透权限  

### 9.1 五条核心用例（含计算，后期必测）

> 约定：租户 **A**=收方（代付），租户 **B**=付方（代收）。钱包先本金后费；商户账并行；Cross 无 MatchingFee。实现细节与断言口径见 `cross-tenant-principal-wallet-clearing.md`。

#### UC1 · 主路径算清两本账（商户账 + 租户费 + 租户本金）

| 项 | 内容 |
| --- | --- |
| **目的** | 证明商户入账、租户撮合费、租户本金清算是三笔可对账流水；出款租户能从付方租户收回本金 |
| **前置** | A/B 双开跨租户；A 代付费率 **3%**，B 支付费率 **1%**（3≥1 可配）；**B 钱包余额 ≥100+缓冲**，A 钱包够扣费；白名单互允许 |
| **步骤** | ① A 商户 M1 挂代付 **100** ② 本池不配，B 商户 M2 代收 **100** 入撮合 ③ 跨租户匹配成功 ④ Job 建付方单 ⑤ M2 上传凭证 ⑥ 平台审通过至完成 |
| **计算** | 撮合费 `100 × 3% = 3`；本金清算 **100** |
| **断言** | **匹配成功**：A 钱包 **−3（费预扣）**；B 钱包 **−100（本金预扣）**。**完成后**：A 钱包 **+100（本金入账）**，费预扣结清；B 钱包 **+3（费入账）**，本金预扣结清；**无** MatchingFee* 流水（C6）。M2 商户按现网代收 **+100−手续费**；M1 商户按现网代付扣款口径。Local 对照：同金额无租户本金 ±100、无 CrossFee |
| **失败判据** | 完成后 A 未收到租户本金 +100；或把商户账与租户钱包串加；或费方向反了（B 付费）；或同单又扣 MatchingFee |

#### UC2 · 最低费率门槛（配得上 / 配不上）

| 项 | 内容 |
| --- | --- |
| **目的** | 验证支付单费率只做门槛、不算费 |
| **前置** | A 代付费率 **0.50%**；准备两笔 B：B1 支付费率 **0.30%**，B2 支付费率 **0.60%**；代付金额 **600** |
| **步骤** | ① A 挂 600 代付 ② 仅 B2 在池：应**不能**跨租户成交（0.50&lt;0.60）③ 换 B1 在池：应**能**成交 |
| **计算** | 可成交时 fee=`600 × 0.50% = 3.00`（不是 ×0.30%） |
| **断言** | B2 场景走渠道/本池失败路径且无 Cross 索引；B1 场景 A 预扣 **3.00**，快照：结算费率 0.50%、付方支付费率快照 0.30% 仅展示 |
| **失败判据** | 用 0.30% 算出 1.80 去扣钱包；或 0.50&lt;0.60 仍成交 |

#### UC3 · 一笔代付拆两段（金额守恒）

| 项 | 内容 |
| --- | --- |
| **目的** | C3 多段 + 本池拆单；两段独立 CrossMatchId；费用与本金各自算 |
| **前置** | `MaxTenantsPerOrder≥2`；A 代付 **1000**，费率 **0.40%**；B 池有代收 **400**；C 池有代收 **600**（均过门槛）；B/C 钱包本金余额够各自段 |
| **步骤** | A 本池未配 → 先跨到 B 撮 400 → 再跨到 C 撮 600（或按现网拆单顺序）→ 两段均审过完成 |
| **计算** | 段1 fee=`400 × 0.40% = 1.60`（A− / B+），本金 **400**（B−→A+）；段2 fee=`600 × 0.40% = 2.40`（A− / C+），本金 **600**（C−→A+）；合计撮合费 **4.00**；本金合计 **1000**；`CrossMatchedAmount` 累加 **1000**，剩余可撮 **0** |
| **断言** | 两个 `CrossMatchId`；匹配时各段付方有对应本金 Hold；一段失败不影响另一段已 Settled；`Σ Cross 段 + 剩余 + Local/渠道 = 1000` |
| **失败判据** | 两段共用一个 CrossMatchId；或总额费按 1000 扣两次；或本金只 Hold 一次 1000 |

#### UC4 · 付方建单失败 → 退预扣（未结清）

| 项 | 内容 |
| --- | --- |
| **目的** | 未结清时费 Hold + 本金 Hold 均退；Outbox 补偿完整 |
| **前置** | 同 UC1 数字（100，3%→fee=3）；B 钱包已够本金；人为让付方库不可写或 CreatePeer 连续失败超限 |
| **步骤** | 匹配成功（A 已预扣费 3、B 已预扣本金 100、额度已扣）→ Job CreatePeer 失败达上限 → ReleaseReceiver |
| **计算** | 费预扣 3、本金预扣 100 必须全额退回；额度 100 回到匹配前 |
| **断言** | A、B 钱包余额均回到匹配前；无 B +3 费入账、无 A +100 本金入账；索引 Cancelled/Conflict；M1 剩余可撮恢复；商户 M2 **无**代收入账 |
| **失败判据** | 只退费不退本金、或只退本金不退费；额度回了钱没退；或 B 仍入账 +3 |

#### UC5 · 审过结清后再冲正（已结清）+ 平台争议

| 项 | 内容 |
| --- | --- |
| **目的** | 已结清后本金按 P3 自动冲；费按产品-争议费；争议也平台审；不能静默乱退 |
| **前置** | UC1 跑到 **已 Settled**（A 费实扣 3 且本金 +100；B 费 +3 且本金 Hold 结清；M2 已按现网入账） |
| **步骤** | ① 租户自审接口对 Cross 单应 **403** ② 平台走争议/冲正入口 ③ 分别记录本金冲正与费冲正前后钱包与商户账 |
| **计算** | **本金**：A −100（`CrossPrincipalReverseDebit`）、B +100（`CrossPrincipalReverseCredit`）。**费**：按产品-争议费（可与本金分流）。**商户 ±100** 按现网失败/冲正回调，与钱包冲正分开断言 |
| **断言** | 本金冲正幂等；费冲正幂等；两边可分开查流水；不得把商户 100、本金 100、费 3 捆成一笔「亏 203」乱调 |
| **失败判据** | 租户自审能改 Cross；本金只冲一边；或把三本账串加 |

#### UC6 · 白名单必须双边允许

| 项 | 内容 |
| --- | --- |
| **目的** | 验证 `ModeAllows(W,R) && ModeAllows(R,W)`；只配一边不能撮 |
| **前置** | W 指定白名单含 R；R 模式=指定但白名单**不含** W；双开开关与挂单权限均开；费率过门槛 |
| **步骤** | 本池未配后尝试跨租户 |
| **断言** | **不能**成交；无 Cross 索引；可记日志「对端未允许本租户」；配置保存若导致单向，接口/文案提示「双方须互相允许」 |
| **失败判据** | 单向白名单仍成交 |

#### UC7 · 单边挂单权限（只当收方或只当付方）

| 项 | 内容 |
| --- | --- |
| **目的** | 仅支付单 / 仅代付单授权时方向正确 |
| **前置** | T003 仅 `AllowHangPayin`；T004 仅 `AllowHangPayout`；外部开关均开；费率过门槛 |
| **步骤** | ① T004 代付 + T003 支付 → **应能** Cross（T004 收方、T003 付方）② 对调方向尝试 T003 挂代付被外部拉 → **不能**（无代付挂单权限） |
| **断言** | 租户设置页只回显已授权费率项；错误方向无 Cross |
| **失败判据** | 无代付权限仍作收方成交 |

**套件用法**：UC1 必过才能讲清资金模型；UC2～3 测规则与守恒；UC4～5 测失败与已结清；UC6～7 测权限与白名单。自动化优先断言**租户钱包流水 SubType + CrossMatchId + 金额**，商户账用现网余额差分段记。

---

## 10. 回滚

- 配置级关闭全部租户 Cross / 关 `V2:CrossMatchPage`  
- 撮合主流程短路：CandidateSelector 直接返回空  
- 不回滚 Local 数据；Cross 在途单走补偿完成或人工 Conflict  
- DB 新列保持可空/默认，避免硬回滚迁移  

---

## 11. 知识复用

- 已用：`flows-order-and-matching.md`、`flows-multitenant-and-review.md`、`boundaries.md`、`cross-tenant-principal-wallet-clearing.md`（Cross 上 T0001 一视同仁）  
- 未单独复用旧「废弃跨租户页」设计  
- 实现前需再回读：`MatchmakingService` 入池与匹配段、`TenantWalletService`、`OrderMatchingReviewService` 平台分支  

---

## 12. 阶段结论

| 项 | 结论 |
| --- | --- |
| 设计方向 | **可继续**：本租户优先；Saga + 公共库 Outbox 表 + Job（§4.10） |
| 阻塞 | **无产品硬阻塞**；待 `@@TL` 将成册 API/DATA 标 `approved` 后拆实现 |
| 复核 | 附录 C/D/E + **成册** `plans/cross-tenant-matching-v2-contracts/`；N1 为关键费用契约 |
| 本文档 | SimpX：`projects/examples/hx-matching/plans/cross-tenant-matching-v2-plan.md` |

---

## 附录 A · 原型与代码差异速查

| 原型 | 代码 |
| --- | --- |
| 挂单权限分支付/代付 | 仅总 `Enabled` |
| 租户外部开关+审核流 | 无申请表 |
| 费率区间+双费率 | 无 |
| 本池→外部→渠道 | 仅本池→渠道 |
| MatchScope=Cross 写入 | 只写 Local |
| 收方付/付方得 | 无；佣金服务跳过 Cross |
| 跨租户订单查询 | 路由占位无实现 |
| 撮合池跨租户可视化 | 无 |

## 附录 B · 关键链接

- Axure 总后台：`https://8gsd7u.axshare.com/?code=efa7a5d96e30ea727b28876ec829b88f&id=djipaw`  
- Axure 撮合设置 V2：`https://8gsd7u.axshare.com/?code=efa7a5d96e30ea727b28876ec829b88f&id=91jq1p`  
- Netlify 配置/审核/订单/设置：`https://singular-chimera-78e437.netlify.app/`  
- 撮合池：`https://astonishing-zabaione-7a3f4d.netlify.app/`  

---

## 附录 C · 深度复核清单（2026-12-04 @@X）

> 通读全文后的缺口与已修正项。产品拍板与实现默认已齐；契约与状态见附录 E / D.1。

### C.1 本次已在正文修正的文档问题

| # | 问题 | 处理 |
| --- | --- | --- |
| D1 | C2/C6/C10/C11/C12/C14 分卡仍写 `____`，与 §4.6.0「已齐」矛盾 | 分卡改为与拍板包一致的字母 |
| D2 | C13 与 C5 钱包时点 | 匹配成功即预扣；完整性见澄清·C13 与 §4.10 |
| D3 | 补偿命令一名两写：`ReleasePayerSide` vs `ReleaseReceiver` | 统一 `ReleaseReceiver` |
| D4 | C8 查询写「只查公共索引」，§4.8 写列表主读 ES | C8 改为列表 ES、索引定位/对账 |
| D5 | §4.2 仍写旧名 CrossMatchSyncOutbox / CrossSync | 改为 Outbox Job 命名 |
| D6 | C14 与 §4.10 `SagaState` 两套状态易混 | 补映射说明 |

### C.2 产品拍板（2026-12-04 已齐；编号加前缀避与 §7「阶段」混淆）

| ID | 结论 |
| --- | --- |
| **产品-通池**（原 P1） | 通道/池 **沿用现网本池**（含 ZFB↔YHK 等特例） |
| **产品-外拉标记**（原 P2） | 入池带 `AllowCrossPull`；一期=租户级赋值；注释可扩商户 |
| **产品-拆段**（原 P3） | 拆段金额 **沿用现网本池** |
| **产品-争议费**（原 P4） | 未结清退预扣；已结清冲正或人工；争议也平台审 |
| **产品-通知**（原 P5） | 变更记录 + 站内信；**不做 TG**；审核通知同套 |

### C.3 实现规格（**已定默认**，任务卡必须带断言；详见附录 E）

| ID | 口径（已定） |
| --- | --- |
| **T1** | 收方库更新剩余额带版本/条件更新；失败则本段放弃试下一候选 |
| **T2** | 收方已提交、公共预扣失败：Reconcile 优先补投；失败再 Release |
| **T3** | 费用小数/四舍五入与现网金额费率工具一致 |
| **T4** | Matching 单号各租户库内唯一；跨库靠 `CrossMatchId` |
| **T5** | 与 Local 平台审 **共用** `hx_review_queue`，`MatchScope` 区分 |
| **T6** | 索引结清归档；ES 跟现网订单生命周期；Outbox Succeeded 24h 删 |
| **T7** | 代付缺 `CrossSyncState` 则 ALTER；实现前探测 |
| **T8** | 凭证在付方库；审队列公共库挂双边单号；详情拉付方凭证 |
| **T9** | 申请单 Status 枚举一次写全（含 `CancelledByGate`） |
| **T10** | 关 Cross 开关：不再新开；在途走完，不强制撕单 |

### C.4 文档结构债（不挡 P1，但易误导）

| # | 说明 |
| --- | --- |
| S1 | §4.4 与 §4.10 有重复；以实现以 **§4.10 为准**，§4.4 当原则摘要 |
| S2 | 白话流程图 §4.10.15 与技术命令名两套；对外转发用 15，开发用 4.10.7 |
| S3 | 「已齐拍板包」含 C6/C10～C12/C14，但对话里部分是建议默认收束——若产品推翻，先改 §4.6.0 再改分卡 |
| S4 | 现网 `PlatformReviewQuery` 仍有「扫租户库拼页」过渡路径；Cross 上线后平台待办应以队列为准，避免两套列表 |

### C.5 复核结论

| 项 | 结论 |
| --- | --- |
| 主链路（撮合→Outbox→审→结算） | **可开实现拆分**；附录 E 已补契约与状态映射 |
| 仍缺的硬拍板 | **无** |
| 实现易踩坑 | T1 并发扣额、T5 审队列、T8 凭证在付方、N1 费用列；以附录 E 任务断言为准 |
| 下一步 | `@@TL` 认 §4.10 + 附录 C/D/E → 拆实现 |

---

## 附录 D · 原型复核拍板（2026-12-04 @@X，用户已确认）

> 对照 Axure 总后台全部 `(V2)` 菜单 + 租户「撮合设置」+ Netlify。实现与验收以本附录 + C6 补充为准。

| ID | 结论 |
| --- | --- |
| **N1（关键）** | 平台佣金与跨租户撮合费**不是一码事**；一单只可能一种撮合类型。**同一费用列互斥展示**：Local→平台佣金，Cross→撮合费。**记账必须分路径**（见 §4.6 C6 补充）。 |
| **N2** | 撮合关系链与审单 V2 **同批**；**发起=付方（支付/充值），匹配=收方（代付）**。 |
| **N3** | 有在途跨租户单则**禁止删除**配置；租户**停用**后撮合主流程不参与跨租户。文案用项目既有词（总后台/租户后台/跨租户撮合等），不另造词。 |
| **N4** | `MaxTenantsPerOrder` **基于现表字段读取**即可；本期不强制新配置页。 |
| **N5** | 全局费率区间：后端只负责数据与接口；页面归前端。 |
| **N6** | **只认一套**平台允许区间（以租户「撮合设置」回显口径为准）；租户费率必须落在区间内；总后台弹窗另一组样例数字当笔误。 |
| **N7** | 本版即支持跨租户；代收/**代付**等本侧列表字段对齐展示撮合类型（代付菜单未标 V2 不挡后端出字段）；**不做**「第一阶段没有跨租户」。 |
| **N8** | 见下方映射表 + 附录 E；**禁止把中间态伪装成已完成**。 |

### D.1 N8 状态映射（列表 / 详情）

| `SagaState`（编排） | `CrossSyncState`（订单/索引） | 列表建议文案（可与现网同义合并） | 详情必须能看出 |
| --- | --- | --- | --- |
| `PendingPeer` | `PendingPeer` | **撮合中** | 对端尚未建齐 / Job 处理中 |
| `MatchedBoth` | `Normal` | **待确认**（或现网「待审/待上传凭证」等价态） | 双边已齐，进平台审 |
| `Settling` | `Settling` | **结算中**（若列表无此态可暂显示待确认，**详情必露**） | 预扣转实扣 / 付方入账中 |
| `Settled` | `Normal` | **已完成** | 撮合费已结；FeeSettleStatus=Settled |
| `Cancelling` | `Cancelling` | **取消中** | 取消同步对端 |
| `Cancelled` | `Normal` 或终态字段 | **已取消** | 预扣已退（若曾预扣） |
| `Conflict` | `Conflict` | **异常待处理** | 需人工；不可当已完成 |
| （申诉中） | 跟现网争议态 | **申诉中** | 平台争议审；费用按产品-争议费 |

接口：列表可只返回聚合 `DisplayStatus` + `MatchScope`；详情必须返回 `SagaState`/`CrossSyncState`/`FeeSettleStatus` 原始值。

---

## 附录 E · 方案收口包（2026-12-04 @@X：契约 · 软默认 · 清单）

> 本节闭合此前「还没整干净」的全部项。  
> **可编码成册（已落地）**：`plans/cross-tenant-matching-v2-contracts/`  
> - `API-HX-CROSS-MATCH.yaml` + `endpoints.md`（URL/权限/错误码）  
> - `DATA-HX-CROSS-MATCH-ENUMS.yaml`（状态/申请/Outbox 枚举 + 列表映射）  
> - `impl-specs-t1-t10.md`（T1～T10 实现断言）  
> 契约头 `status=review`；`@@TL` 改为 `approved` 后方可 Ready 开写业务仓。  
> 开关：`V2SwitchTable.CrossMatchPage` → 前缀 `api/v2/platform/crossMatch/`（及租户侧路径）。

### E.1 API 契约目录（后端必实现；与成册 endpoints 同步）

权限码挂 `platform:crossMatch:*` / `tenant:crossMatch:*`（与菜单种子对齐）。敏感写操作 Google 验证码：**与现网同类保存一致**。

#### E.1.1 总后台 · 配置

| 方法 | 路径（建议） | 权限建议 | 说明 |
| --- | --- | --- | --- |
| GET | `/api/v2/platform/crossMatch/config/list` | `platform:crossMatch:list` | 租户撮合配置列表（含外部开关只读、待审数） |
| GET | `/api/v2/platform/crossMatch/config/{tenantCode}` | `platform:crossMatch:list` | 单租户详情+白名单 |
| POST | `/api/v2/platform/crossMatch/config/save` | `platform:crossMatch:edit` | 挂单权限/模式/白名单/生效费率/备注；费率须落在全局区间；**免审立即生效**；写变更记录+站内信 |
| POST | `/api/v2/platform/crossMatch/config/delete` | `platform:crossMatch:remove` | N3：存在在途 Cross → **拒绝**，文案「存在进行中的跨租户撮合订单，无法删除配置」 |
| GET | `/api/v2/platform/crossMatch/feeRange` | `platform:crossMatch:list` | 全局允许区间 |
| POST | `/api/v2/platform/crossMatch/feeRange/save` | `platform:crossMatch:edit` | 改全局 Min/Max（N5/N6） |

#### E.1.2 总后台 · 配置审核

| 方法 | 路径（建议） | 权限建议 | 说明 |
| --- | --- | --- | --- |
| GET | `/api/v2/platform/crossMatch/apply/list` | `platform:crossMatch:audit` | 筛租户/类型/状态/时间；Tab 计数 |
| GET | `/api/v2/platform/crossMatch/apply/{applyNo}` | `platform:crossMatch:audit` | 当前生效 vs 申请值 |
| POST | `/api/v2/platform/crossMatch/apply/approve` | `platform:crossMatch:audit` | 立即/定时生效；定时→`ApprovedPendingEffect` |
| POST | `/api/v2/platform/crossMatch/apply/reject` | `platform:crossMatch:audit` | 意见必填 |

#### E.1.3 总后台 · 跨租户订单 / 池 / 关系链

| 方法 | 路径（建议） | 权限建议 | 说明 |
| --- | --- | --- | --- |
| GET | `/api/v2/platform/crossMatch/order/list` | `platform:crossMatch:order` | **仅** `MatchScope=Cross`；主读 ES；汇总笔数/金额/费用 |
| GET | `/api/v2/platform/crossMatch/order/{crossMatchId}` | `platform:crossMatch:order` | 详情：撮合/订单/凭证/审核+流转+费用结算；SQL 回源 |
| POST | `/api/v2/platform/crossMatch/order/export` | `platform:crossMatch:export` | 导出（离线任务主读 ES，与列表同口径） |
| GET | `/api/v2/platform/crossMatch/order/{crossMatchId}/relation` | `platform:crossMatch:order` | 关系链：发起=付方、匹配=收方（N2） |
| GET | `/api/v2/platform/crossMatch/poolStats` | `platform:crossMatch:pool` | `scope=ALL\|tenant`；金额档+即将过期 |

#### E.1.4 租户后台 · 撮合设置

| 方法 | 路径（建议） | 权限建议 | 说明 |
| --- | --- | --- | --- |
| GET | `/api/v2/tenant/crossMatch/settings` | `tenant:crossMatch:settings` | 平台授权、当前生效、审核中、全局区间、仅已授权费率项 |
| POST | `/api/v2/tenant/crossMatch/apply/submit` | `tenant:crossMatch:settings` | 单待审约束；区间校验；类型 Switch/Fee/SwitchAndFee |
| POST | `/api/v2/tenant/crossMatch/apply/withdraw` | `tenant:crossMatch:settings` | 仅 Pending 可撤 |
| GET | `/api/v2/tenant/crossMatch/apply/history` | `tenant:crossMatch:settings` | 本租户申请历史 |

#### E.1.5 列表字段（审单 / 代收代付）· N1

| 字段 | Local | Cross |
| --- | --- | --- |
| `MatchScope` / 撮合类型文案 | 本租户撮合 | 跨租户撮合 |
| 费用列（可复用原佣金展示名） | 平台撮合佣金 | **跨租户撮合费**（结算费率×金额） |
| 关系链入口 | 可无 | 有（N2） |

响应必须带 `MatchScope`；禁止 Cross 再填 `CommissionAccrual` 结果。

#### E.1.6 关键错误码（文案规范）

| 场景 | 建议码/文案要点 |
| --- | --- |
| 删除配置但有在途 | 存在进行中的跨租户撮合订单，无法删除配置 |
| 租户停用仍参与 | 撮合主流程跳过；日志「租户已停用，不参与跨租户撮合」 |
| 白名单仅单向 | 匹配失败；配置侧提示「跨租户需双方互相允许对方」 |
| 费率超区间 | 超出平台允许区间，无法提交 |
| 平台未授权却开外部开关 | 平台未授权，不能打开外部撮合 |
| 同时两条待审 | 已有待审核申请，请先等待或撤回 |
| 租户自审 Cross | 403；跨租户订单由平台审核 |

### E.2 软默认（已锁定，无需再问产品）

| # | 项 | 锁定值 |
| --- | --- | --- |
| S1 | 预扣后 Bal&lt;0 | **停全部撮合**（同现网） |
| S2 | `CrossScanMaxTenants` | 默认 **20**；截断接受 |
| S3 | 配置保存 Google 验证码 | **跟现网敏感保存一致**，不单开通道 |
| S4 | 代付列表撮合类型 | **后端字段本版就出**；前端菜单是否标 V2 不挡 |
| S5 | 已结清冲正 | 租户钱包本金 Reverse* 自动冲；撮合费按产品-争议费；商户账现网入口；三套分开；幂等键 `CrossMatchId` |
| S6 | 通知 | 仅变更记录+站内信（产品-通知） |

### E.3 白名单 / 挂单方向（实现断言）

- 匹配谓词：`ModeAllows(W,R) && ModeAllows(R,W)`（已有）；配置保存可做弱校验提示，不强制改对方库。  
- 收方需要 `AllowHangPayout && ExternalEnabled`；付方需要 `AllowHangPayin && ExternalEnabled`。  
- 验收：§9 UC6、UC7。

### E.4 文档已修矛盾

| 原问题 | 处理 |
| --- | --- |
| C2 写 TG 通知 | 改为站内信；与产品-通知一致 |
| §7「P5-加固」与附录 C「P5 通知」撞名 | §7 改为「阶段·xxx」；附录 C 改为「产品-通池/通知」等 |
| C9「写在 P5」歧义 | 改为「阶段·加固上线」 |
| N8 映射未落正文 | 附录 D.1 + 本附录 |
| API/枚举未成册 | **已落地** `plans/cross-tenant-matching-v2-contracts/` |
| T1～T10 仅建议 | **已落地** `impl-specs-t1-t10.md`；C.3 + 任务卡必引 |

### E.5 收口检查清单（@@TL / 开写前）

- [ ] §4.10 Outbox/Saga 无异议  
- [ ] 附录 D N1 费用列互斥 + 分账  
- [ ] 批准 `API-HX-CROSS-MATCH` / `DATA-HX-CROSS-MATCH-ENUMS`（`review`→`approved`）  
- [ ] UC1～UC7 列入 @@QA；任务卡挂 T1～T10  
- [ ] V1/T0001 Local 回归范围确认  
- [ ] 不引入 CAP/MassTransit  

**方案 + 可编码契约成册：已落地。** 下一动作：`@@TL` 将两份 YAML 标 `approved` 后按 §7 拆任务开写。

---

## 附录 F · 上线前必修问题修复方案（2026-12-04 @@X，P1–P5 已拍板；代码已改、编译通过，真实库场景验证未执行，见 F.19）

总原则（ADR-2026-12-04-hx-matching-cross-not-break-local）：**跨租户撮合不能影响本租户撮合的原有逻辑**。共享方法里只加「是跨租户单才走」的分支，分支判断放在本租户单任何副作用之前；本租户路径不多查库、不多加锁、不改异常行为；抽公共方法算改本租户代码，要先拍板（本附录只有 P3 一处，已拍板）。

每条都写：现状（代码证据）→ 方案 → 本租户是否受影响 → 怎么验证。

### F.0 先说清：两侧数据现在长什么样

| 数据 | 收方库（代付方） | 付方库（代收方） |
| --- | --- | --- |
| 撮合单 | 撮合时写，单号 A（`CrossMatchCoordinator.TryOneAsync`） | 待办 `CreatePeer` 补写，**另一个单号 B**（`CrossMatchCreatePeerHandler`） |
| 审单记录 | 撮合时写一份 | `CreatePeer` 再写一份 |
| 代收单 | 无 | 有；`MatchingOrderIds` 先写 A、`CreatePeer` 后改成 B；付款凭证在这里 |
| 代付单 | 有 | 无 |

总后台审单列表 `PlatformReviewQueryService.QueryPageAsync` 逐个租户库扫审单记录，所以**一笔跨租户单在列表里出现两条**，点哪条就在哪个库里执行审单。

### F.1 审单入口和审单回调跨库（最高优先级）

**现状**

- 审单通过走 `EnterPriseMatchingCallbackHandler.RechargeOrderSuccessCallbackProcess`：先在当前库查代收单，再在当前库查撮合单 → 查代付单 → 判断代付单是否全部撮合成功 → 代付完成 + 商户回调。
- 在收方库那条审单记录上审：代收单不在这个库，直接返回「支付订单不存在」，审单做不下去。
- 在付方库那条审单记录上审：`RechargeSuccessProcess` 先发出代收商户入账消息（MQ，按单号和明细类型幂等），再开事务；事务里第一步就在付方库查代付单，查不到抛「获取提款订单信息失败」并回滚。结果是**代收商户已入账、代收单仍是审核中、撮合单和审单记录都没变**；再审一次还是同样失败（入账消息幂等不会重复加钱），这笔单永远走不完。
- 失败走 `RechargeOrderFailCallbackProcess` → `RechargeOrderFileCallbackProcess_NXH`：在当前库查代付单还额度，付方库查不到，返回「对应的撮合 提款单不存在」，代收单失败也做不成。
- 出售方优先成功走 `RechargeOrderPrioritizeSuccessCallbackProcess`，先处理代付一侧，同样跨库。
- `CrossMatchSyncPeerStateHandler` 只改对方库撮合单和审单记录的状态，不做代付完成、商户回调这些业务动作。

**方案**

1. **审单只在付方库（代收方）做**（P1 已同意）：一笔跨租户撮合在总后台只算一条审单；凭证、代收单、付款人都在付方库，本租户回调的代收一侧原样可用；审单详情要展示收款人、收款账号时从收方库或公共索引读，不另存审单。
   - `CrossMatchCoordinator` 不再给收方库写审单记录（收方撮合单照写）。
   - 付方库审单记录由 `CreatePeer` 写，写好前（两侧未对齐）本来就不可审。
    - ~~已有测试数据清理~~：作废，没有历史数据。
2. **回调按两侧拆开**，本租户方法只加跨租户分支，不改本租户走法：
   - 代收一侧（付方库，同步做）：照用本租户回调；在「查撮合单 → 查代付单」那一步之前判断撮合单是跨租户单，就不在本库查代付单、不还代付额度、不发撮合池消息。
   - 代付一侧（收方库，异步做）：新增待办命令「完成收方」，在收方库把撮合单 A 改成功，再判断「代付单下所有撮合单成功金额 = 代付金额」→ 代付完成 + 商户回调。失败由取消链路（F.2）还收方额度。
     - 改 A 时带 `State = 交易中` 条件并看影响行数；写 `ActualAmount`（部分成功写审核金额，`Amount` 不动）。收方代付单的自动推送、供应商整单判断、过期剩余金额都按 `ActualAmount` 算（F.16）。
     - 「代付单是否全部完成 → 代付完成 + 商户回调」从本租户回调里**抽成公共方法**（P3 已拍板），本租户和「完成收方」都调它。抽出来的方法对本租户单的结果、查库次数、锁、异常要和原代码一致；本租户原调用点只换成调用它；抽之前先补本租户回归场景（全部成功、部分成功、出售方优先成功），抽完跑同一套对比。
   - 出售方优先成功：付方库不动代收单，只入队「完成收方」；终审再按本租户 `OnlyRecharge*` 只处理代收一侧。
3. 撮合费结算时机不变：审单最终结果出来后入队结算（4.10.11a）。「完成收方」和「结算」都是待办命令，失败重试，超限标异常待人工。

**F.1 补充：本租户审单成功时代付一侧做了什么（代码核对，2026-12-04）**

本租户代收、代付在同一个库，代付一侧的改动和代收一侧在**同一个事务**里做完。跨租户要把其中代付一侧的部分原样搬到收方库的「完成收方」里。

| 审单结果 | 本租户代码 | 代付一侧在事务里改了什么 | 事务提交后 |
| --- | --- | --- | --- |
| 成功（一审 / 二审 / 终审） | `RechargeOrderSuccessCallbackProcess` → `RechargeSuccessProcess(isPieceSuccess: false)` | ① 插一条代付交易流水 `HxOrderTransaction`（`OrderType = Withdrawal`、`MatchingOrderId` = 撮合单号、`Fee` = 代收单手续费、`OrderAmount` = 代付金额、`MatchingAmount` = 撮合金额）；② 撮合单 `Reviewing → Success`，写 `ActualAmount`、`Fee`、`CompletionTime`；③ 代付单 `ActualAmount += 撮合金额`（条件：代付单交易中） | 代付单下成功撮合单的 **`Amount` 合计** = 代付金额 → `WithdrawSuccessProcess` + 代付商户回调 |
| 终审部分成功 | 同上，`isPieceSuccess: true` | 同上，但金额都用审核金额：撮合单 `ActualAmount` = 审核金额，`Fee` = 代收手续费 × 审核金额 / 撮合金额；代付单 `ActualAmount += 审核金额` | 同上。完成判断用的是撮合单 `Amount` 不是 `ActualAmount`，所以**部分成功的撮合单也算这部分已完成**：全部撮合单成功后代付单照样成功，`ActualAmount` 小于代付金额；差额**不还撮合池、不还剩余额度、不自动退代付商户**，商户回调和 TG 通知按部分成功发 |
| 出售方优先成功 | `RechargeOrderPrioritizeSuccessCallbackProcess` | ① 插代付交易流水（`Fee` = 撮合单 `Fee`、`MatchingAmount` = 撮合金额）；② 撮合单改 `Success`、`ActualAmount` = 撮合金额（全额）；③ 代付单 `ActualAmount += 撮合金额`；代收单不动 | 同上完成判断 |
| 优先成功后终审成功 / 部分成功 / 失败 | `OnlyRechargeOrderSuccessCallbackProcess` / `OnlyRechargeOrderFailCallbackProcess` | 只改代收单，代付一侧不动 | — |
| 失败 / 取消 | `RechargeOrderFileCallbackProcess_NXH` | 撮合单改失败或取消；代付单 `RemainMatchingAmount += 撮合金额`、`SubOrderCount -= 1`（按旧值做条件更新，超出代付金额或子单数为负就回滚）；已计佣的做佣金冲正 | 发撮合池消息：`MatchingAmount` / `RemainMatchingAmount` = 撮合金额、`SubOrderCount = 1` |

**「完成收方」照这张表做（收方库、收方租户上下文、一个事务）**

- 入参：跨租户单号、收方撮合单号 A、结果类型（成功 / 部分成功 / 出售方优先成功）、成交金额（成功和优先成功 = 撮合金额，部分成功 = 审核金额）、代收单手续费（部分成功按比例折算后的值）、付款时间。
- 事务内：插代付交易流水（字段同上表）→ A 改 `Success`（条件：A 是交易中或审核中，看影响行数）并写 `ActualAmount`、`Fee`、`CompletionTime` → 代付单 `ActualAmount += 成交金额`（条件：代付单交易中）。
- 提交后：调抽出来的公共方法（P3）——按成功撮合单 `Amount` 合计判断整单完成 → `WithdrawSuccessProcess` + 代付商户回调。
- 部分成功的差额和本租户一样：不还池、不还额度、不退款。撮合费按审核金额结算（4.10.11a），预扣多出的部分退回收方（F.7）。
- 优先成功之后的终审只在付方库改代收单，不再入队「完成收方」。
- 重试：事务里先改 A（带状态条件），影响行数为 0 说明已经做过，跳过流水和代付单两步，只重跑完成判断。代付交易流水实体上声明了唯一索引 `(OrderId, MatchingOrderId)`（`HxOrderTransaction` 的 `SugarIndex`），但 `Sql/multi-tenant/init/T0002_01_init_db.sql` 只建了主键，库里有没有这个索引取决于是否跑过建表同步，所以**防重以 A 的状态条件为准，不依赖索引**；验证时顺带查开发库有没有这个索引。
- 失败、取消不走「完成收方」，走收方释放（F.2），代付单字段照上表最后一行改，撮合池按 F.3。

**本租户影响**：本租户回调方法里多一个跨租户判断，本租户单判断不成立直接走原代码；判断要用的撮合范围字段放进原来那次查询里，不加查询。

**验证**：在付方库做一审通过、一审失败、出售方优先成功 + 终审成功 / 失败 / 部分成功共 5 个场景，核对两侧撮合单、代收单、代付单状态，代收商户、代付商户资金明细，商户回调记录，钱包三种账变；再跑同样 5 个场景的本租户单，结果和改之前一致。

### F.2 代收单失败、取消、超时（跨租户单现在取消不了）

**现状**：下面几处都在当前库查代付单、还额度、发撮合池消息（`ApiStoreAMessage`）。在付方库处理跨租户代收单时查不到代付单：

| 入口 | 位置 | 现在的结果 |
| --- | --- | --- |
| 审单失败 / 人工失败 | `RechargeOrderFileCallbackProcess_NXH` | 返回失败，代收单失败做不成 |
| 代收单超时 | `Job_RechargeOrderTimeout`（内循环分支） | 查不到代付单直接 `continue`，**代收单永远不过期**，收方额度一直占着 |
| 连续拉单自动取消旧单 | `UserConsumerHostedService.CancelOrder` | 按代收单号查到付方撮合单 B，再在本库查代付单查不到，直接 `continue`：旧代收单不取消，收方额度一直占着 |
| 人工取消已过期的撮合代收单 | V2 `OrderRechargeV2ApplicationService.Ops.CancelAsync`、V1 `HxOrderRechargeController.CancelOrder` | 本库代收单和 B 改取消，但还池消息带的是收方代付单号、发在付方租户，代付单日志也写进付方租户；**收方库额度、撮合池、预扣都没还** |
| 人工改状态（成功 / 取消） | V2 `Ops.ProcessAsync`、V1 `ProcessOrder` | 撮合单交易中时直接返回「已弃用」，本租户和跨租户一样，不改 |
| 成功后人工改失败 | `OrderRechargeService.ManualFailed` | 只改代收单（要求撮合单已成功），不碰代付单和撮合池，本租户和跨租户一样，不改 |

另外，跨租户单只在审单失败时会取消（`NotifyCrossTerminalAsync`），超时和取消都没接上。

**方案**：表里标了问题的入口（审单失败、代收单超时、连续拉单取消、人工取消过期单），遇到跨租户撮合单时：

- 本库只把代收单、付方撮合单 B、审单记录改成取消或失败（同本租户的状态值）；
- 不碰代付单、不发撮合池消息；
- 调 `CrossMatchCancelService.RequestCancelAsync`，由收方释放链路还代付额度和撮合池、退预扣。

**本租户影响**：每个入口多一个跨租户判断。**V1 宿主（`HX.Matching.Admin.WebApi`）的手工改状态也要加这个判断**，因为 T0001 可以参与跨租户撮合（C1=B）；和「V2 不改 V1」的约定冲突，P2 已拍板允许，只加跨租户判断，本租户单不变。

**验证**：跨租户代收单分别超时、用户取消、人工失败，检查代收单为取消或失败、收方代付单剩余额度和子单数还回去、收方撮合池额度还回去、预扣已退；本租户单同样操作结果不变。

### F.3 跨租户扣额度后没更新撮合池，导致本租户撮合跟着出错

**现状**：

- `CrossMatchCoordinator` 只在收方库扣了代付单剩余额度，没更新收方租户的 Redis 撮合池。
- 本租户撮合按池里的额度选代付单（`IsStillMatchable(latestInPond, …)`），数据库那步带额度条件（`RemainMatchingAmount >= 金额`），所以不会超扣。但会抛「修改订单单失败」，这笔代收单就转去走渠道；而且本租户写回池时用的就是虚高的那份值（`selectedOrder = latestInPond` 后加减），**偏差会一直留在池里**。
- 收方释放 `CrossMatchReleaseReceiverHandler`、回滚收方 `CrossMatchReceiverCompensation` 只还库里的额度，不还池。

**方案**：

- 跨租户扣额度提交后、释放代付单锁之前，在收方租户上下文按本租户同样的字段更新池：子单数 +1、已撮合金额增加、剩余金额减少、固定金额追加已撮合明细；用锁内回读的池内最新值，同本租户。
- 释放和回滚收方时，在收方租户上下文发和本租户失败回调一样的撮合池消息来还池；本租户失败回调不看代付单是否已终态，这里也不额外加条件（F.16）。
- `ApiStoreAMessage` 怎么找租户（2026-12-04 已查清）：
  - 消息体不带租户编码，租户放在 MQ 消息头 `x-tenant-code` 里：`RabbitMqPublisher.EnsureTenantHeader` 发消息时按当前 `TenantContext` 自动写头，多租户开着时没有租户上下文直接抛异常、不发。
  - 消费端 `RabbitMqConsumerHostedServiceBase` 用 `TenantMessageHeaders.RunWithHeaderAsync` 按消息头切到这个租户再处理；`ApiOrderConsumerHostedService` 里的代付单锁（`TenantCacheKey.Build`）和撮合池键（`OrderMemoryStoreServices` 全用 `TenantCacheKey.Build`）都跟着当前租户走。
  - 结论：**在谁的租户上下文里发，就改谁的撮合池**。现在 `CancelAsync` / V1 `CancelOrder` 在付方租户发收方代付单号的消息（F.2 表里那一行），改的是付方租户的池，池里没有这张代付单，等于没还。跨租户还池要在 `RunAsTenantAsync(收方租户)` 里发。
  - 消费端行为：池里没有这张代付单（已终态出池、已过期出池）就什么都不做；代付单已过期也不改；`SubOrderCount = 0` 时出池。所以收方释放晚到、代付单已经结束时发还池消息是安全的，和本租户失败回调一致，不用额外加条件。
- 跨租户扣额度更新池：照本租户撮合（`MatchmakingService` 约 2322–2342 行）在锁内**直接改池**，不走消息——在 `RunAsTenantAsync(收方租户)` 里 `GetAsync` 回读池内最新值，有这张代付单才改：`SubOrderCount + 1`、`MatchingAmount + 金额`、`RemainMatchingAmount − 金额`，固定金额用 `FixedMoneyPlan.AppendMatched` 追加，然后 `UpdateAsync`。池里没有就不改（和本租户一样，池里没有本来就撮不到）。
- 锁要同一把（2026-12-04 已核对 `TenantCacheKey`）：`BuildFor(租户)` 固定拼 `t:{租户}:`（首租户不加前缀）；`Build` 按当前上下文拼，只有上下文 `CacheKeyMode = Prefixed` 时才是 `t:{租户}:`，否则不加前缀。两者在大多数情况下一样，但不是代码上保证的。做法：跨租户代付单锁改成**进入 `RunAsTenantAsync(收方租户)` 之后再用 `TenantCacheKey.Build` 拿锁**，和本租户、撮合池消费端走同一个函数，不再依赖两种拼法碰巧一致。

**本租户影响**：只改跨租户代码；修好后本租户撮合不再因为池额度虚高选错单。

**验证**：同一张代付单先被跨租户撮合一笔，再被本租户撮合，核对池和库的剩余额度一致、本租户撮合成功；跨租户取消后池额度还回去。

### F.4 撮合主流程里跨租户成功后再出错，代收单会被派两次

**现状**：`MatchmakingService` 跨租户分支，`TryMatchAsync` 成功后更新代收单没带状态条件、也不看影响行数；这之后任何异常都被 `catch` 记一条警告，然后走后面的「未匹配 → 原渠道」。结果是收方已扣额度、已预扣，代收单又被派到渠道。

**方案**：

- 更新代收单带状态条件（同 `CreatePeer`：`None` / `NoneCode` / `Processing`）并检查影响行数。
- 用一个标记区分两段：`TryMatchAsync` 还没成功时出的异常，维持现在「记日志后走原渠道」；`TryMatchAsync` 已成功之后出的异常，先 `RequestCancelAsync` 撤销这笔跨租户撮合，再走原渠道。
- 撤销要在 `CreatePeer` 之前生效，靠 F.5 的状态检查保证。

**本租户影响**：本租户池未匹配后进跨租户、跨租户没成功后走原渠道的路径不变。

**验证**：在跨租户成功后人为让代收单更新失败，检查跨租户被取消、额度还回去、代收单只走一次渠道。

### F.5 写付方库可能把已取消的撮合重新建起来

**现状**：`CrossMatchCreatePeerHandler` 只按跨租户单号查付方库有没有镜像，不看公共索引进度；索引更新整行写、不带版本号。取消在前、`CreatePeer` 在后时，会写出付方撮合单和审单记录，把索引改回「两侧已撮合」。

**方案**：写付方库前读索引，只有「等付方库」才写；已是取消中或已取消就直接成功，不写。索引更新带版本号和「等付方库」条件；更新不到说明已被取消，交给取消链路清理付方库。

**本租户影响**：无。

**验证**：先入队取消再执行 `CreatePeer`，付方库不出现撮合单，索引仍是已取消。

### F.6 结算中被取消，撮合费付两次

**现状**：`CrossMatchCancelService` 只排除已结清和已取消；`CrossMatchReleaseReceiverHandler` 改索引时只排除已结清。结算中被取消，会退预扣，同时付方入账。

**方案**：取消发起、收方释放、对账补取消三处都排除「结算中」，索引更新带版本号。审单通过和审单失败本来就互斥（审单记录按状态条件更新），这里只防并发补投。

**本租户影响**：无。

**验证**：结算中发起取消，钱包只有预扣 + 入账两笔，没有退回。

### F.7 结算整行覆盖、不检查版本（工作区已改，未提交）

**现状**：`SettleAfterReviewAsync` 不看进度，整行写回。

**方案**：只处理「结算中」，按版本号更新；部分成功退回多预扣部分。代码已在工作区（`CrossMatchFeeSettleService`），随本附录一起评审，评审不过就还原。

### F.8 跨租户候选没按支付方式过滤

**现状**：`CrossMatchCandidateSelector` 的条件里没有支付方式；本租户是支付宝代收可配支付宝或银行卡代付，其余要同一支付方式（`MatchmakingService` 约 1854 行）。

**方案**：候选条件照抄本租户这条规则。

**本租户影响**：无。

**验证**：支付宝代收不配到微信代付，银行卡代收不配到支付宝代付。

### F.9 待办入队吞掉所有异常

**现状**：`CrossMatchOutboxWriter` 用 `catch (Exception)` 吞掉所有异常，注释说是为了唯一索引冲突。入队失败时调用方以为成功，订单卡住。

**方案**：只把唯一索引冲突（SQL Server 2601 / 2627）当作已入队，其余异常往外抛；调用方都在公共库事务里，抛出就回滚（撮合时回滚收方）。

**本租户影响**：无。

### F.10 预扣和索引不在同一事务；孤儿对账范围不对

**现状**：

- 预扣在钱包自己的事务里先提交，再开公共库事务写索引和待办。进程在两者之间崩掉，会留下没有索引的预扣。
- 收方库已提交、公共库失败且回滚收方也失败时，只写一条异常线索；收方撮合单没有对账扫描。
- `CrossMatchOrphanHoldReconciler` 对「已取消」和「异常待处理」都自动退预扣；「异常待处理」可能已经入账，退了会多给钱。

**方案**：

- 预扣并不进公共库事务（2026-12-04 已核对）：`TenantWalletService.ChangeAsync` 每次自己 `BeginTranAsync`，没有带外部事务的入参；要合并就得改钱包这个共享服务（所有钱包账变都走它），不划算。**保留「先预扣、再写索引」两步**，崩溃留下的「有预扣无索引」靠孤儿预扣对账（下一条）兜底。
- 孤儿预扣对账只退「已取消且没有入账流水」的；「异常待处理」不自动动钱，告警给人工。
- 收方孤儿：对账按开通跨租户的租户逐个扫收方库「等付方库」超过 10 分钟、公共库没有索引的跨租户撮合单，按回滚收方处理；每次限量。

**本租户影响**：无。

### F.11 跨租户撮合单的 `Fee` 和佣金字段被写成撮合费

**现状**：

- 本租户撮合单的 `Fee` 是代收单的商户手续费（`Fee = orderRecharge.Fee`）。跨租户两侧撮合单都写成撮合费（`Fee = feeAmount` / `p.FeeAmount`）。
- `CommissionRate` / `CommissionAmount` 在本租户是平台佣金，跨租户写成撮合费率和撮合费（列表靠 `OrderCommissionListDisplay` 按撮合范围换文案）。
- 代付单、代收单详情和列表（`OrderWithdrawalService`、`OrderRechargeService`）会把撮合单 `Fee` 当手续费展示和汇总。

**方案**：两侧撮合单 `Fee` 按本租户含义写（代收单手续费）；佣金字段不再借用，撮合费另存跨租户专用字段（见 F.18 的 P5 查证结果）。

**本租户影响**：无（只改跨租户写入的值）；但本租户的列表和汇总会因此显示正确。

### F.12 本租户审单为跨租户通知多查一次库

**现状**：审单服务一审 / 二审 / 终审成功或失败后都调 `NotifyCrossTerminalAsync`，它先按单号查一次完整撮合单，再判断是不是跨租户。本租户单每次审单都多一次查库（本轮终审出售方优先成功分支新加的调用也是这样）。

**方案**：调用前先看审单方法里已经查到的撮合范围，本租户单不调用。

**本租户影响**：去掉现有的多余查库，回到原来的样子。

### F.13 数据库字段类型和契约不一致

**现状**：租户库 `MatchScope varchar(10)`、代收单 `CrossSyncState varchar(20)`；契约 `DATA-HX-CROSS-MATCH-ENUMS.yaml` 要求状态类字段存 int。

**方案**：

- `MatchScope`：本租户代码已经写字符串 `"Local"`，改 int 要动本租户写入，**保留 varchar**，在契约里登记成例外。
- 代收单 `CrossSyncState`：只有跨租户代码写，改成 int，和撮合单一致。

**实施偏差（2026-12-04 开写时改定）**：代收单 `CrossSyncState` 也**保留 varchar**，一起登记为契约例外。原因：这一列在代收单实体 `HxOrderRecharge` 上是字符串、默认值 `Normal`，本租户建代收单时也会写它；代收单搜索文档和列表出参也是字符串。改 int 要动本租户建单写入、搜索文档、出参和全部月分表，违反 ADR「不影响本租户」。跨租户代码读写一律用枚举名字符串。

### F.14 建表脚本默认值

`Sql/public_baseline.sql`、`Sql/multi-tenant/public_baseline.sql` 第 5175 行 `MaxTenantsPerOrder DEFAULT (3)` 改成 0。

### F.15 撮合主流程里跨租户的耗时

**现状**：本租户池未匹配后先跑跨租户，再走原渠道。全部租户模式每次查库列目标租户（最多 20 个），租户是否启用的判断没缓存，每个目标租户还要读一次撮合池。开了跨租户的租户，代收单转渠道之前要多等这段时间。

**方案**（P4 已拍板：沿用现有超时）：目标租户列表和租户状态加短缓存（同配置的 30 秒）；**不新加整段耗时上限**——本租户撮合主流程和跨租户分支原来都没有整段上限，只有各调用自己的超时（如商户缓存 Redis 读 200 毫秒软超时）。

**本租户影响**：没开跨租户的租户不受影响；开了的租户少了每次查库列目标租户的耗时。

### F.16 收方代付单自己的处理（2026-12-04 已逐个核对）

**前提**：收方库的跨租户撮合单 A 在本租户代码眼里就是一条普通撮合单——`TransactionType = Gobetween`、带 `WithdrawalMerchantCode`、`RechargeOrderId` 是付方库的代收单号（本库没有这张代收单）。撮合后一直是「交易中」，直到「完成收方」改成功（F.1）或收方释放改取消（F.2）。跨租户撮合加锁用 `TenantCacheKey.BuildFor(收方租户, WithdrawOrderLockKey, 单号)`，和本租户代付单处理用的是同一把锁。

**结论：这几种处理都不会去本库找代收单，也不会多还额度；钱算得对。** 要修的是提示文字、两处日志/凭证跨库、一处驳回链路，外加给 F.1 / F.3 加两条约束。

| 处理 | 位置 | 遇到 A「交易中」 | A 结束后 | 要不要改 |
| --- | --- | --- | --- | --- |
| 人工处理失败（含 TG 机器人撤单） | `ProcessOrderService.ProcessOrder` 的 `Fail` 分支 | 拦住：「存在撮合中的撮合单，要先把充值单改为失败，充值单号 X」 | A 取消后照常失败：所有撮合单（含 A）改失败、全额退代付商户；不查代收单 | 改提示（见下） |
| 人工部分成功 / 成功 | 同上 `Success` 分支 | 拦住 | 用运营输入的成功金额，不看撮合单金额；不查代收单 | 改提示 |
| 人工推供应商 / 推撮合池 / 贴群代付 | 同上 `PushToSupplier` / `PushToNXH` / `PushToTGgroup` | 拦住 | 推送金额 = 代付金额 − 成功撮合单实际金额 − 供应商成功金额，A 成功时按实际金额算进去 | 改提示 |
| 超时、尾数自动推供应商 | `Job_WithdrawalTimeOut`、`Job_WithdrawalMantissa` | 跳过本单 | 同上算推送金额；A 部分成功（实际金额 < 金额）时转人工，和本租户一致 | 不改 |
| 供应商回调判断整单完成 | `EnterPriseMatchingCallbackHandler.WithdrawOrderCallbackProcess` → `GetSuccessAmountSum` | — | 成功撮合单实际金额（含 A）+ 本次供应商金额 = 代付金额才算整单完成 | 不改 |
| 代付过期出池 | `DataTimeOutService` → `WithdrawTimeOutProcess` | 跳过本单 | 剩余金额 = 代付金额 − 成功撮合单金额，发出池消息；跨租户撮合前也会检查过期时间 | 不改 |
| 代付整单完成写日志 | `WithdrawSuccessProcess`（平台类型为撮合池时） | — | 给每张成功撮合单的 `RechargeOrderId` 写「整单兑付完成」日志，A 的代收单号在付方库，日志写进了收方租户 | 改 |
| TG 机器人查代付凭证 | `TelegramBotHostedService`（约 2726 行） | — | 按撮合单的 `RechargeOrderId` 在本库查代收单凭证，A 查不到，收方商户在群里拿不到凭证 | 改 |
| 付款人反馈收款账户受限，自动驳回代付 | `CashierPayeeLimitedCoordinator`（付方库发起） | — | 在付方库查代付单查不到，只记一条警告，不驳回、不通知 | 改 |

**方案**

1. **拦截提示**：`ProcessOrder` 五处「存在撮合中的撮合单」提示，第一张交易中的撮合单是跨租户单时，改成「存在跨租户撮合中的撮合单（跨租户单号 CMxxx），由总后台审单处理，处理完后再操作」；本租户单提示原样。只改提示文字，拦截条件不动。
2. **整单完成日志**：`WithdrawSuccessProcess` 里跨租户撮合单只写撮合单自己的日志，不给付方代收单写；付方代收单日志由付方库审单回调写（本来就会写）。
3. **TG 查凭证**：跨租户撮合单按 `RechargeTenantCode` 切到付方租户读代收单凭证（只对跨租户撮合单多一次查询）；凭证文件是否能跨租户访问（文件服务按租户隔离）开写时核对，不能访问就返回「跨租户撮合单请到总后台查看凭证」。
4. **收款账户受限驳回**：跨租户撮合单按 `WithdrawalTenantCode` 切到收方租户，执行和本租户同一套「计数达标 → `ProcessOrder` 处理失败」；处理失败本身仍会因 A 交易中被拦住，和本租户「存在处理中撮合单就不驳回」一致。
5. **约束补进 F.1**：「完成收方」改 A 为成功时带 `State = 交易中` 条件，并写 `ActualAmount`（部分成功写审核金额、`Amount` 不动），否则上面自动推送、供应商整单判断、过期剩余金额都会算错。
6. **约束补进 F.3**：收方释放、回滚收方还撮合池时，按本租户失败回调同样的消息；本租户失败回调不看代付单是否已终态，跨租户这里也不额外加条件，保持一致。

**本租户影响**：第 1 条只改跨租户单的提示；第 2–4 条都在跨租户判断里，本租户单不多查库。

**验证**：A 交易中时对代付单分别点处理失败、部分成功、推供应商、贴群，都被拦住且提示跨租户单号；A 取消后处理失败，代付商户全额退款一次；A 部分成功后超时任务转人工；A 成功后推供应商金额 = 代付金额 − A 实际金额；本租户同样操作结果不变。

### F.17 方案自查（发现的问题）

1. 审单改到付方库做（F.1），和当初「收方先写、审单在收方」的写法不同；凭证本来就在付方库（T5 / T8），以付方为准更顺。已拍板（P1）。
2. F.2 要改 V1 宿主的手工改状态入口，和「V2 不改 V1」冲突；不改的话，T0001 的跨租户单在 V1 后台手工处理会出错。已拍板（P2）。
3. F.1「完成收方」要复用本租户「代付单是否全部完成」的判断。已拍板抽公共方法（P3），约束和回归要求写在 F.1。
4. 部分成功时代付一侧剩下的金额怎么处理：已查清，本租户差额不还池、不还额度、不退款，整单完成按撮合单 `Amount` 合计判断；跨租户照做，写在 F.1 补充。
5. `ApiStoreAMessage` 怎么找撮合池：已查清，按发消息时的租户上下文写进消息头，消费端按头切租户；写在 F.3。顺带发现 V2 / V1 人工取消过期单在付方租户发还池消息等于没还，已在 F.2。
6. 「完成收方」失败而撮合费已结算时，两侧会短暂不一致；靠重试和异常告警，不自动回滚资金。
7. ~~已经产生的跨租户测试数据要有清理或修正脚本~~：作废，跨租户撮合是新功能，没有历史数据（2026-12-04 用户确认）。
8. 2026-12-04 收尾核对：代付单锁拼法（F.3，改成进收方上下文后用 `Build`）、代付交易流水唯一索引（F.1 补充，防重不依赖它）、钱包能否带外部事务（F.10，不能，保留两步 + 对账）都已查清。

**开写时才能确认的（已给出兜底，不影响方案）**

| 项 | 为什么现在定不了 | 兜底 |
| --- | --- | --- |
| TG 机器人跨租户读付方凭证文件 | 已由 F.20 解决 | 付方上传时就解析成完整地址同步到 A，收方不再跨租户读文件 |
| 开发库是否已有代付交易流水唯一索引 | 要连开发库看 | 防重靠 A 状态条件，不依赖索引 |
| ~~已有跨租户测试数据的清理 / 修正脚本~~ | 作废：没有历史数据 | — |

### F.18 拍板项（2026-12-04 已全部拍板，结论见下方「用户拍板结果」）

| 编号 | 问题 | 当时建议 |
| --- | --- | --- |
| P1 | 跨租户单只在付方库审单 | 同意 |
| P2 | V1 宿主手工改状态入口加跨租户判断 | 同意（只加判断，本租户单不变） |
| P3 | 「代付单是否全部完成」照抄一份还是抽公共方法 | 照抄 |
| P4 | 跨租户整段耗时上限 | 300 毫秒，超时走原渠道 |
| P5 | 撮合单佣金字段是否继续借来存撮合费 | 先查报表再定 |

**2026-12-04 用户拍板结果**

| 编号 | 结论 |
| --- | --- |
| P1 | **同意**：一笔跨租户撮合在总后台只算一条审单，审单数据放付方库（理由见下） |
| P2 | 同意：V1 宿主手工改状态入口只加跨租户判断，本租户单不变 |
| P3 | **抽公共方法**（ADR-2026-12-04 第 5 条的「改共享代码要拍板」已拍）。约束：抽出来的方法对本租户单的输入输出、查询次数、锁、异常要和原代码一致；本租户原调用点只换成调用它，不顺手改别的；开写前先补本租户代付完成的回归场景（全部成功、部分成功、出售方优先成功），抽完跑同一套对比 |
| P4 | 沿用现有超时：查过代码，本租户撮合主流程和跨租户分支都没有整段耗时上限，只有各调用自己的超时（如商户缓存 Redis 读 200 毫秒软超时）。所以**不新加整段上限**，只做目标租户列表和租户状态的短缓存 |
| P5 | **同意**：跨租户撮合单不再写佣金字段，撮合单加 `CrossFeeRate` / `CrossFeeAmount`（详见下方查证） |
| 代码 | 上一轮未提交的改动（F.7 结算按版本号更新、争议终审对齐撮合费）留在工作区，随方案一起评审 |

**P1 建议：一笔跨租户撮合在总后台只算一条审单，审单数据放在付方库（代收方）**

- 审单是总后台的事（审单记录 `ReviewOwner = Platform`），放在哪个库只影响实现，业务上要的是「一笔撮合只审一次」。现在两边各一条，同一笔可能被两个人分别审成不同结果，这在本租户撮合里不会发生，必须改成一条。
- 审单要看的东西主要在付方库：付款凭证、付款人、代收单金额都在代收单上；本租户审单回调第一步就是处理代收单，在付方库审可以直接用本租户回调，改动最少。
- 收方库要的只是结果：撮合单成功或失败、代付单是否完成、给代付商户回调，这些本来就是审单之后的动作，交给待办命令「完成收方」做，和本租户「审完代收单再完成代付单」的先后顺序一致。
- 收款信息（收款人、收款账号）在收方代付单上，总后台审单详情需要展示时，从公共索引或收方库读来展示，不另存一份审单。
- 不建议放在收方库：凭证和代收单不在那边，审单回调第一步就要跨库，代收一侧的商户入账等于要整个改成异步，改动和风险都更大。

**P5 查证结果与建议（2026-12-04 用户已同意：不再借用，加跨租户专用字段）**

撮合单 `CommissionAmount` / `CommissionRate` 的读取方（代码证据）：

| 读取方 | 条件 | 跨租户撮合单会不会算进去 |
| --- | --- | --- |
| `TenantBizStatsSyncService`（租户首页「总佣金」`MatchingCommissionAmount`，`PlatformDashboardQueryService` 再按租户求和成总后台总佣金） | 撮合单成功 + 完成时间在当天 + `CommissionTenantCode` 等于本租户**或为空** | **会**。跨租户撮合单不写 `CommissionTenantCode`，两侧撮合单都带撮合费，收方、付方首页总佣金都多算一笔撮合费，总后台总佣金算两次 |
| `TenantCommissionDailySyncService`（佣金日报） | `CommissionTime` 不为空 | 不会（跨租户不计佣，`CommissionTime` 为空） |
| `TenantMatchingFeeSettleService`（佣金结算） | `CommissionTime` 不为空 | 不会 |
| `CommissionChangeOutboxWriter`（佣金变更） | `CommissionTime` 为空直接返回 | 不会 |
| `TenantOrderListEnricher` 撮合审单查询 | 没有跨租户分支 | 跨租户审单行显示成平台佣金文案 |

结论：借用已经造成首页、总后台总佣金多算，说明这两个字段在本租户统计里就是「平台佣金」的意思，跨租户借用违反 ADR 第 4 条。

建议：

1. 跨租户撮合单不再写 `CommissionRate` / `CommissionAmount`（保持为空，和还没计佣的本租户撮合单一样），本租户统计不用改任何条件就不会再算进去。
2. 撮合费以公共索引为准。撮合单加两个只给跨租户用的字段 `CrossFeeRate`（撮合费率）、`CrossFeeAmount`（撮合费），一起加进本分支还没上线的 `2026-12-04_cross_match_v2_tenant.sql` 和撮合单搜索文档；撮合时写、结算后随已有的「同步对方状态」待办改成最终撮合费（部分成功会变小）。
3. 列表展示：`TenantOrderListEnricher` 的跨租户分支改读这两个字段；撮合审单查询补上跨租户分支，显示「撮合费」。
4. ~~已有测试数据挪字段脚本~~：作废，没有历史数据。

不建议：

- 继续借用、在统计里加「排除跨租户」条件：要改本租户统计查询；以后每加一个按佣金汇总的地方都要记得排除，漏一次就多算钱。另外本租户老数据 `MatchScope` 为空，写成 `MatchScope <> 'Cross'` 会把它们也排除，口径容易写错。
- 不加字段、列表按跨租户单号去公共库查撮合费：每个列表、导出、搜索都要多一次跨库查询，搜索文档里也没有撮合费可排序、可筛选。

实施顺序建议：F.1 + F.2（不修这两条跨租户单走不完）→ F.3 + F.4（影响本租户撮合）→ F.5 + F.6 + F.10（资金）→ 其余。

### F.19 实施状态（2026-12-04 @@X，业务仓分支 `mark/多租户-跨库撮合`，未提交）

**状态**：代码已改（Implemented），整解编译通过；**真实库 / Redis / ES / MQ 场景验证未执行**，不能算 Verified。路径相对业务仓根。

| 条 | 落点 | 做了什么 |
| --- | --- | --- |
| F.1 | `ServiceCore/Services/EnterPrisePay/EnterPriseMatchingCallbackHandler.cs`、`MultiTenant/CrossMatch/CrossMatchCompleteReceiverHandler.cs`（新）、`CrossMatchPayinSideService.cs`（新）、`CrossMatchReviewBridge.cs`、`CrossMatchOutboxProcessor.cs`、`CrossMatchCoordinator.cs`、`CrossMatchCreatePeerHandler.cs` | 收方库不再写审单记录，只在付方库建；付方审单回调遇跨租户撮合单不查本库代付单，结算事务里入队「完成收方」（`CompleteReceiver = 6`，版本号 1）；收方处理时带「交易中」条件改 A 成功、写 `ActualAmount`，调抽出的公共方法 `TryCompleteWithdrawalAsync`（P3）判断代付整单完成。付方失败回调走取消链路 |
| F.2 | `CrossMatchPayinSideService.CancelPayinAsync`；`Tasks/TaskScheduler/Job_RechargeOrderTimeout.cs`；`Quartz.Job/Messaging/UserConsumerHostedService.cs`；`AdminV2.WebApi/Application/OrderRechargeV2ApplicationService.Ops.cs`；`Admin.WebApi/Controllers/System/HxOrderRechargeController.cs`（V1，P2）；`CrossMatchSyncPeerStateHandler.cs` | 超时、连续拉单取消、V2 / V1 人工取消过期单遇跨租户单都走 `CancelPayinAsync`（付方库改代收单 + 撮合单 B 带状态条件，再发取消）；各入口判断放在本租户副作用之前，本租户单原样 |
| F.3 | `CrossMatchCoordinator.cs`（`DeductPayoutPondAsync`）、`CrossMatchReleaseReceiverHandler.cs` | 加锁键进收方上下文后用 `TenantCacheKey.Build`；撮合成功后在收方上下文扣撮合池（子单数 +1、撮合中金额 +、剩余 −、定额计划记一笔）；收方释放在同一事务里改 A 失败 + 还代付单，再在收方上下文发 `ApiStoreAMessage` 还池 |
| F.4 | `ServiceCore/Services/OrderMatchmakingServices/MatchmakingService.cs` | 跨租户分支改代收单带「未撮合」条件；成功后再出错时还原内存字段并调 `ICrossMatchCancelService.RequestCancelAsync` 撤销，避免同一代收单再走渠道 |
| F.5 | `CrossMatchCreatePeerHandler.cs` | 开始前读索引，不是「待对方建单」直接返回；写完按版本号 CAS 改索引，CAS 不中且索引已在取消，就把刚建的 B、审单、代收单撤回（`RevokePeerAsync`）；付方代收单已不在可撮合状态则入队释放收方 |
| F.6 | `CrossMatchCancelService.cs`、`CrossMatchReleaseReceiverHandler.cs`、`CrossMatchOutboxFollowUp.cs` | 结算中 / 已结算不能取消；释放入队前先 CAS 改「取消中」，不中就不入队 |
| F.7 | `CrossMatchFeeSettleService.cs` | 上一轮已改（按版本号更新），随本次一起评审 |
| F.8 | `CrossMatchCandidateSelector.cs` | 候选池按支付方式过滤：支付宝可配支付宝 / 银行卡，其余同类型 |
| F.9 | `CrossMatchOutboxWriter.cs` | 只吞唯一键冲突（SqlException 2627 / 2601，含内层异常），其他异常照抛 |
| F.10 | `CrossMatchOrphanHoldReconciler.cs`、`CrossMatchReceiverCompensation.cs`、`CrossMatchReconcileService.cs` | 孤儿预扣只退「已取消」，冲突只告警；新增收方孤儿 A（10 分钟无索引）回滚；回滚带「交易中」条件可重复执行；重新入队建单沿用第一次的待办内容 |
| F.11 | `Model/System/Model/HxOrderMatching.cs` + DTO / ES 文档 / 映射 / 列表补全 | 撮合单加 `CrossFeeRate` / `CrossFeeAmount`；跨租户 `Fee` = 代收单手续费，不写佣金两列；同步对方状态时回写最终撮合费；列表和审单查询跨租户行显示「撮合费」 |
| F.12 | `ServiceCore/Services/OrderMatchingReviewService.cs` | `NotifyCrossTerminalAsync` 改传已查到的 `MatchScope`，本租户单直接返回，不再多查库 |
| F.13 | 无代码改动 | 两列都保留 varchar，登记契约例外（见 F.13 实施偏差） |
| F.14 | `Sql/public_baseline.sql`、`Sql/multi-tenant/public_baseline.sql`、`Sql/multi-tenant/2026-12-04_cross_match_v2_public.sql` | 建表默认值改 0；老库升级脚本同时改值和默认值约束 |
| F.15 | `CrossMatchConfigService.cs` | 目标租户列表、租户是否启用各加 30 秒缓存；改配置时清缓存 |
| F.16 | `ServiceCore/Services/ProcessOrderService.cs`、`EnterPriseMatchingCallbackHandler.WithdrawSuccessProcess`、`Quartz.Job/BackService/Telegram/TelegramBotHostedService.cs`、`ServiceCore/Services/CashierPayeeLimitedCoordinator.cs` | 五处拦截提示跨租户单带跨租户单号；整单完成日志不给付方代收单写；TG 凭证改由 F.20 同步到 A 后按原逻辑读（切付方读取已撤掉）；收款受限驳回按 `WithdrawalTenantCode` 切收方执行同一套逻辑 |
| SQL | `Sql/multi-tenant/2026-12-04_cross_match_v2_tenant.sql`、`init/T0002_01_init_db.sql` | 撮合单新增两列 |

**和方案不一致的地方**

1. F.13：代收单 `CrossSyncState` 没改 int（原因见 F.13）。
2. F.16 第 3 条「TG 切付方读凭证」已被 F.20 替代：A 上同步了凭证地址，TG 回到本租户原逻辑只读撮合单。
3. 不写历史数据修正脚本：跨租户撮合是新功能，没有要修的线上数据（2026-12-04 用户确认）。F.11 第 4 条、F.17 第 7 条一并作废。

**已验证（命令证据）**

- `dotnet build HX.Matching.sln -nologo -clp:ErrorsOnly`：0 个错误（警告为仓库原有）。
- `dotnet test HX.Matching.V2.Tests`：通过 186、失败 15、跳过 17；`dotnet test HX.Matching.Channels.Tests`：通过 219、失败 8。失败项逐条核对都不在本次改动文件内：联调宿主要求测试域名已开通（返回「当前域名尚未开通」）、验收编号挂接、权限清单、`TenantMerchantRulePolicy` 目录位置、渠道白名单 / 构造。本次改动前的失败基线未单独跑过。
- 改动文件编码自检：46 个文件无 BOM、无 UTF-16、无空字节、无乱码。
- 新增服务都用 `[AppService]` 自动注册；构造函数依赖人工核对无循环，宿主未实际启动。

**未验证（上线前要补，按 `testing.mdc` 3–7 个场景）**

1. 主路径：跨租户撮合 → 付方库审单通过 → 撮合费结算 → 收方 A 成功、代付整单完成、代付商户回调一次。
2. 部分成功：审核金额 < 撮合金额，A 写 `ActualAmount`，代付剩余转人工，撮合费按实际金额。
3. 失败 / 超时 / 连续拉单取消：代收单取消、B 失败、收方 A 失败、代付单和撮合池各还一次、预扣退一次。
4. 并发：建单途中取消（CreatePeer 撤回）、结算中取消被拒、重复「完成收方」只完成一次。
5. 孤儿对账：收方 A 写了但索引没写，10 分钟后回滚；预扣孤儿只退「已取消」。
6. 本租户回归（P3 约束）：本租户全部成功、部分成功、出售方优先成功三种代付完成，结果、查库次数和抽方法前一致。
7. F.20 的两侧信息同步场景见 F.20。

**残留风险**

| 影响对象 | 触发条件 | 后果 | 缓解 | 要不要拍板 |
| --- | --- | --- | --- | --- |
| 付方代收单缓存 | 同步对方状态里因失败取消付方代收单后 | 收银台短时间读到旧状态 | 缓存过期自愈；后续可在该分支补删缓存 | 否 |
| 跨租户取消 | 付方库已提交取消、再调 `RequestCancelAsync` 失败 | 索引没进「取消中」，对账不会自动补，收方 A 一直交易中 | 记错误日志，人工在总后台处理 | 否，上线后看告警量 |
| ES 撮合单月索引 | 新字段上线时当月索引已建 | 两个撮合费字段按动态映射成浮点，次月索引才按模板 | 不影响查询展示；如要排序精度可手工补映射 | 否 |
| 收款受限自动驳回 | 跨租户 A 仍是交易中 | 处理失败被拦，报「未能自动驳回」，要等收方释放后人工再驳 | 和本租户「有撮合中单不驳回」一致 | 否 |
| 租户停用 | 总后台在租户管理里停用某租户（不是改跨租户撮合配置） | 最多 30 秒内仍会被选为跨租户目标 | 改跨租户撮合配置会主动清缓存；停用租户不清，靠 30 秒过期；多实例时其他实例也靠过期 | 否 |

**回滚**：业务仓改动未提交，`git checkout` / `git revert` 即可；数据库新增的列都是可空列或带默认值，不回滚也不影响老代码。

### F.20 两侧撮合单信息对齐：以撮合索引为准（2026-12-04 用户已拍板）

**拍板结论**

1. 以公共库撮合索引为准：索引本来就是衔接多个租户库的桥梁；付方产生的信息先写索引，再同步到收方撮合单 A。
2. A 的状态必须和付方一致：付方上传凭证后 A 也改成审核中。
3. 凭证早于付方建单的缺陷要修。
4. 没有历史数据，不写修正脚本。

**现状（代码证据）**

本租户收方侧代码读的是撮合单自己的字段（凭证页 `OrderMatchingService.OrdercertificateInfo` 读撮合单的 `ResourceUrl`、`PayUserName`、`CompletionTime`），不去查代收单。跨租户的 A 缺三样：

| 缺什么 | 本租户怎么写 | 跨租户现在 | 证据 |
| --- | --- | --- | --- |
| 付款人 `PayUserName` | 撮合时写 `user.MerchantUsername` | A、B 都没写 | `MatchmakingService.cs` 2266 行；`CrossMatchCoordinator.cs`、`CrossMatchCreatePeerHandler.cs` 建撮合单处 |
| 凭证 `ResourceUrl`、`UploadImageTime` | 上传凭证时按代收单号更新本库撮合单 | 只更新到付方库的 B | `CashierVoucherUploadService.cs` 298–325 行 |
| 状态审核中 | 上传凭证时撮合单交易中 → 审核中 | A 一直交易中 | 同上 |

另有 B 漏写 `LabelId`。

**凭证早于建单的缺陷**：付款人在待办「写付方库撮合单」完成前上传凭证，上传接口按代收单号更新撮合单得 0 行，整笔回滚，返回「订单状态已发生变化」；建单本身也只认代收单「未撮合 / 交易中」，代收单若已是审核中会被当成付方没了，整笔去释放收方。

**方案**

1. **撮合时能拿到的两边一起写**：撮合主流程把付款人姓名传给跨租户协调器，写进 A、索引和建单待办；付方建单时 B 写付款人和 `LabelId`。
2. **付方之后产生的先写索引再同步 A**：付方上传凭证提交后，跨租户单在付方上下文把凭证地址解析成完整地址（文件记录在付方租户文件表），同一个公共库事务里更新索引的凭证、上传时间、业务状态，并把「付方信息版本号」加 1，再入队「同步付方信息」（`SyncPayinInfo = 7`，发收方，版本号用加 1 后的值）。
3. **收方处理以索引最新值为准**：不看待办内容，重新读索引写到 A：凭证、上传时间、付款人覆盖；状态只做交易中 → 审核中。待办重复或乱序都不会写错。
4. **状态安全**：本租户「存在撮合中的撮合单」拦截本来就含审核中（`ProcessOrderService.cs`）；完成收方、收方释放都已接受交易中 / 审核中，A 改审核中不影响取消、完成、拦截。
5. **修复凭证早于建单**：上传凭证的内循环分支里两次更新撮合单都是 0 行时，若代收单是跨租户单且本库还没有它的撮合单，只保留代收单上的凭证并提交（本租户单仍按原样回滚）；付方建单改代收单时也接受审核中且保持审核中，建 B 前在同一事务里重读代收单，带上凭证、上传时间和状态。
6. **收方读的地方不改**：凭证页、列表按付款人搜索、搜索文档同步、TG 凭证都按本租户原逻辑读 A；F.16 加的 TG 切付方读凭证删掉。
7. **总后台**：跨租户订单详情读索引的付款人、凭证、上传时间。

**改动范围**

| 位置 | 改什么 | 本租户影响 |
| --- | --- | --- |
| 公共库 `hx_cross_match_index` | 加 `PayUserName`、`ResourceUrl`、`UploadImageTime`、`RechargeFee`、`PayinInfoSeq` | 无 |
| `CrossOutboxCommandEnum` | 加 `SyncPayinInfo = 7` | 无 |
| `MatchmakingService` 跨租户分支、`CrossMatchCoordinator` | 传入并写付款人；索引写代收单手续费 | 只在跨租户分支 |
| `CrossMatchCreatePeerHandler` | B 写付款人、`LabelId`；接受审核中；带上凭证 | 无 |
| `CashierVoucherUploadService` | 凭证早于建单不回滚；提交后跨租户单写索引并入队 | 判断都在跨租户条件之后、本租户原本就回滚的位置 |
| `CrossMatchPayinSideService` | 新增「付方凭证同步」 | 无 |
| 新增 `CrossMatchSyncPayinInfoHandler`；`CrossMatchOutboxProcessor` | 收方按索引更新 A；分发新命令 | 无 |
| `TelegramBotHostedService` | 删掉切付方读凭证 | 回到原样 |
| 总后台跨租户订单详情 | 出参加付款人、凭证、上传时间 | 无 |
| `2026-12-04_cross_match_v2_public.sql` | 索引加列 | 无 |

**验证场景**

1. 正常顺序：撮合 → 建 B → 上传凭证；几秒内 A 的凭证、付款人、审核中都对，收方凭证页能打开。
2. 凭证早于建单：停掉待办处理后上传凭证，上传成功；恢复后 B 带着凭证、审核中建出来，A 同步上。
3. 重复和乱序：同一笔补传、待办跑两遍，A 和索引最终一致。
4. A 审核中时取消能释放、完成收方能完成、人工处理失败仍被拦。
5. 收方按付款人姓名能搜到 A。
6. 本租户回归：本租户上传凭证、凭证页、TG 凭证结果和查库次数不变。

**风险**

| 影响对象 | 触发条件 | 后果 | 缓解 |
| --- | --- | --- | --- |
| 收方站点后台 | 待办积压或收方库故障 | A 的凭证、状态晚于付方 | 待办自动重试；重试耗尽只记日志不标异常（不影响资金） |
| 凭证打开 | 凭证存本地磁盘且两个租户访问域名不同 | 完整地址在收方打不开 | 开发环境核对存储方式 |
| 付方凭证同步 | 代收单已提交、写索引或入队失败 | A 拿不到凭证 | 记错误日志；付款人补传或人工按跨租户单号重发 |
| 付款人已付款但撮合被取消 | 凭证早于建单，建单途中或之前收方已取消 | B 审核中（或还没建）、代收单审核中，收方 A 已失败 | 撤回时审核中的 B、代收单、审单都不动，记错误日志交人工；和「代收单已进审核不取消」一致 |

**实施状态（2026-12-05 @@X，代码已改、编译通过，场景验证未执行）**

| 落点 | 做了什么 |
| --- | --- |
| `Model/.../CrossMatch/HxCrossMatchIndex.cs`、`CrossMatchEnums.cs`、`CrossMatchOutboxPayload.cs` | 索引加 5 列；新命令 `SyncPayinInfo = 7`；待办带付款人、`LabelId` |
| `Sql/multi-tenant/2026-12-04_cross_match_v2_public.sql` | 索引补列（可重复执行） |
| `MatchmakingService.cs`、`CrossMatchCoordinator.cs` | 跨租户分支把 `user.MerchantUsername` 传给协调器，写进 A、索引、待办；索引写代收单手续费 |
| `CrossMatchCreatePeerHandler.cs` | 付款人以索引为准；改代收单接受审核中并保持审核中；同事务重读代收单，B 带凭证、上传时间、状态、`LabelId`；撤回只动交易中的 B，审核中的记错误日志 |
| `CashierVoucherUploadService.cs` | 内循环两次更新撮合单都 0 行、代收单是跨租户单且本库没有撮合单时不回滚；提交后跨租户单解析完整地址并调 `SyncPayinVoucherAsync` |
| `CrossMatchPayinSideService.cs` | 新增 `SyncPayinVoucherAsync`：同一公共库事务改索引（凭证、上传时间、版本号 +1、业务状态交易中 → 审核中，不动 `Version` / `UpdateTime`）并入队 |
| `CrossMatchSyncPayinInfoHandler.cs`（新）、`CrossMatchOutboxProcessor.cs` | 收方按索引最新值写 A，有凭证时交易中 → 审核中；重试耗尽不标异常 |
| `TelegramBotHostedService.cs` | 本轮改动整体还原，回到只读撮合单 |
| 总后台跨租户订单详情 | 不用改：详情出参本来就带索引整行（`CrossMatchOrderDetailDto.Index`），新列自动带出 |

核对过不用改的：同步对方状态（`CrossMatchSyncPeerStateHandler`）只把交易中的撮合单改终态，A 的成功由完成收方、失败由收方释放负责（都接受审核中），B 走付方本租户审单，所以 A / B 变审核中不影响它。

**验证（命令证据）**

- `dotnet build HX.Matching.sln -nologo -clp:ErrorsOnly`：0 个错误。
- `dotnet test`：V2 通过 186 / 失败 15 / 跳过 17，渠道通过 219 / 失败 8，和本轮改动前完全一样（失败项见 F.19）。
- 新写的两处条件更新（`SqlFunc.IIF`）用临时控制台让 SqlSugar 生成 SQL（不连库）：分别生成 `CASE WHEN [State] = N'Reviewing' THEN N'Reviewing' ELSE N'Processing' END` 和 `CASE WHEN [State] = N'Processing' THEN N'Reviewing' ELSE [State] END`、`[PayinInfoSeq] = ([PayinInfoSeq] + 1)`，符合预期；临时程序已删除。
- 改动文件编码自检 48 个通过。
- 上面 6 个验证场景都**未执行**（要开发库、Redis、待办任务一起跑）。
