# 跨租户（跨库）撮合 V2 实现计划

| 项 | 内容 |
| --- | --- |
| 项目 | HX.Matching（`HX.Matching.sln`） |
| 任务类型 | requirement-to-design（方案文档，本阶段不改业务代码） |
| 权限 | L2 写 SimpX 档案；业务仓只读 |
| 风险 | 高（资金、订单状态、多库一致性、对外行为） |
| 原型来源（2026-12-04 重读） | Axure `8gsd7u.axshare.com`（总后台 V2 菜单 / 撮合设置 V2 / 需求介绍 / 撮合池 / 计算方式说明）；Netlify v3 `singular-chimera-78e437.netlify.app`；撮合池可视化 `astonishing-zabaione-7a3f4d.netlify.app` |
| 文档状态 | 方案收口 + 契约成册；**本金清算实现以** `plans/cross-tenant-principal-wallet-clearing.md` **为准**（时序/SubType/DDL/类落点/验收）；业务仓按该文开写 |

---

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
| **预扣（撮合费）** | 匹配成功时收方钱包先扣撮合费（C5） | 账变子类型 `CrossFeeHold*` |
| **预扣（本金）** | 匹配成功时付方钱包锁定撮合段本金（已确认） | `CrossPrincipalHold*`；成功结清给收方，失败释放 |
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
2. 租户申请外部撮合开关/费率 → 平台审核（立即/定时生效）  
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
| F | 原型菜单能力均可操作（配置/审核/查询/池数据），废弃页不实现 | 接口 + AdminV2 开关 |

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
- **钱包**：匹配成功预扣收方（C5 已定）；取消退回预扣。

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
| **C5** | 同意 | **A**：匹配成功预扣收方；取消时退回预扣；完成付方入账 |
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
| **A（建议）** | **预扣**：收方 `Balance -= fee`（乐观锁）；流水 `CrossFeeHoldDebit`；公共索引记 `FeeHoldAmount/FeeHoldLedgerId`；余额不足 → **本次 Cross 匹配失败**（回退锁定，可试下一候选） | 收方预扣转为实扣确认（或保持已扣）；付方 `CrossFeeCredit +fee`；标 `FeeSettleStatus=Settled` | 收方 `CrossFeeHoldRefund +fee`；付方不入账 | 见左 | 余额不足单不会卡在「已撮合待付款」却无法结算；取消后收方余额恢复 |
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
5. 公共库在收方成功后的同一步（见 §4.10）：索引 `PendingPeer` + **预扣** + Outbox `CreatePeer`；付方 Job 成功 → `MatchedBoth`/`Normal`；**付方入账在二审通过后**（C5），不是等双侧写完才首次扣款  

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

本节把 C13/C16 落到 **类、表、状态、命令、Job 算法**；实现时以本节为准，§4.4 / 澄清·C13 是原则摘要。

#### 4.10.1 三件套各自干什么（不要混）

| 组件 | 是什么 | 不是什么 | 落点 |
| --- | --- | --- | --- |
| **Saga（编排）** | 一段 Cross 成交的**状态机 + 下一步决策**；决定「该写谁、失败写补偿还是 Conflict」 | 不是框架（无 MassTransit Saga、无 CAP）；不是跨库事务 | `CrossMatchCoordinator` + 公共索引 `SagaState`/`CrossSyncState` |
| **Outbox（待办表）** | 公共库里「下一步要做的命令」行；与**同一步的公共库业务**同事务写入 | 不是 MQ；不替代现网入撮合 Rabbit | 表 `hx_cross_match_outbox` |
| **Job（消费者）** | Quartz 定时扫 Pending、原子领取、按命令 `RunAsTenant` 执行、标成功/重试/失败 | 不是撮合主流程；不在 MerchantApi 同步等对端写完 | `HX.Matching.Quartz.Job` → `CrossMatchOutboxProcessor` |

**一句话**：撮合主流程只保证「收方库落库 + 公共索引/预扣/Outbox 落库」；对端库、审单同步、补偿、ES 投影一律变成 Outbox 命令，由 Job 最终一致执行。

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
    ReleaseReceiverHandler.cs       # 补偿：释放收方额度 + 退预扣
    SyncPeerStateHandler.cs         # 审单/完成态同步对端
    CancelPeerHandler.cs            # 取消对端
    SettleWalletHandler.cs          # 预扣转实扣 / 退回（若与匹配步拆开）
    UpsertEsHandler.cs              # 可选：调现有 OrderEs 同步
  CrossMatchReconcileService.cs     # 对账扫描 → Conflict / 补投 Outbox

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
| `HoldLedgerId` / `HoldAmount` | 预扣流水引用（C5） |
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

**入队铁律**：Outbox 行必须与**同一步公共库写入**（索引变更、钱包预扣等）在**同一 SqlSugar 事务 / 同一连接**提交。租户库已提交、公共库未提交的窗口，靠对账 Job 修补（见 4.10.10），不要幻想 2PC。

#### 4.10.6 Saga 状态机（`SagaState`）

```
(无)
  │ Coordinator：收方库成功后开公共事务
  ▼
PendingPeer ──────── Outbox: CreatePeer
  │ Job 付方库写成功
  ▼
MatchedBoth ──────── 可选 Outbox: UpsertEs；进平台审队列
  │ 平台审终态（通过）
  ▼
Settling ─────────── Outbox: SettleWallet（预扣转实扣；付方入账若未在预扣对称完成）
  │ 钱包成功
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
| `ReleaseReceiver` | 收方（+公共） | 释放收方剩余额/`CrossMatchedAmount`；钱包预扣退回；索引 Cancelled 或 Conflict | → `Cancelled` 或 `Conflict` | → `Conflict` + 告警 |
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
  │3. 公共库本地事务（失败则依赖对账；见 4.10.10）：
  │     发号 CrossMatchId
  │     插 hx_cross_match_index SagaState=PendingPeer
  │     钱包预扣 Hold（C5；Ledger 唯一键防重）
  │     插 outbox CreatePeer (Target=付方, BizKey=CrossMatchId)
  │     提交
  │4. 返回撮合主流程：本侧已匹配；对端稍后由 Job 补齐
  ▼
Job_CrossMatchOutbox（秒级）
  Claim CreatePeer → RunAs(付方) 写对端
  成功：索引 MatchedBoth + CrossSyncState=Normal；写平台审队列（C4）
  失败：重试 → 超限入队 ReleaseReceiver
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
  E --> F[② 再在公共库<br/>生成跨租户单号<br/>登记订单索引<br/>先扣一笔撮合费预扣<br/>写下待办：去付方建单]
  F --> G[撮合这边先返回成功<br/>不用等付方库写完]
  G --> H[后台定时任务<br/>来取待办]
  H --> I[到付方库<br/>把对端订单也建好]
  I -->|建成功| J[两边都齐了<br/>进入平台审凭证]
  I -->|多次重试仍失败| R[回滚：退回收方额度<br/>退回预扣的钱]
  R --> X[这笔跨租户作废<br/>或标成需人工处理]
  J --> K{平台客服审凭证}
  K -->|通过| S[扣成正式费用<br/>并把结果同步到两边订单]
  K -->|拒绝或超时取消| Q[取消两边订单<br/>并退预扣]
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
| S5 | 已结清冲正 | 撮合费与商户本金**分开**走现网争议/冲正入口；幂等键 `CrossMatchId` |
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
