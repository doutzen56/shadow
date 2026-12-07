# 跨租户撮合 V2 · 最终定稿方案

| 项 | 内容 |
| --- | --- |
| 项目 | HX.Matching（`HX.Matching.sln`） |
| 文档状态 | **定稿已收口**（与业务仓实现对齐；W7 场景验收另开） |
| 任务类型 | 方案定稿 + 代码落地对照 |
| 权限 | 业务仓 L2–L3；本文件 L1 |
| 落地进度（2026-12-07） | **W0–W6 已落地**（ServiceCore/AdminV2 可编译；未跑测）。另补：原审单/代收字段·筛选·下拉·导出、站点审单不展示跨租户、代收表冗余 `CrossMatchId`、代收导出撮合类型、Index 两侧商户用户列+列表回落映射、TG 文案己方商户用户/对方仅租户。未闭合：**W7 场景验收** |
| 风险 | 高（资金、订单状态、多库一致性、枚举存库形态、对外列表字段） |
| 本金清算 | 仍以 `plans/cross-tenant-principal-wallet-clearing.md` 为准（已落地代码，本文件不重复改口径） |
| 原型与需求来源（2026-12-07 完整重读） | ① Google 需求说明书（Axure「需求说明（V2）」链出）`docs.google.com/document/d/1KxbNq3Yr7DCBF0FTYvc9Cn08Fs6jhNts`；② 交互界面：Netlify `candid-cobbler-ca9454.netlify.app`（配置/订单/池）；③ Axure `8gsd7u` 菜单与站点地图；废弃页「（废弃-仅参考）跨租户撮合」与旧 Netlify 仅参考 |

---

## 0. 调度与拍板摘要

### 0.1 已定、不再改

| ID | 结论 | 依据 |
| --- | --- | --- |
| C-配置 | 保存即生效，无审核页、无每月改次上限、不区分全局/专属区间、平台不抽成 | 需求说明 §4「本次取消的设计」 |
| C-开关 | 平台按买单/卖单分别授权；租户买单、卖单各一个「允许外部撮合」开关；两边都开才参与 | 需求说明 §2、§5.2 |
| C-时长 | 本租户时长=出售挂单规则「匹配时长-分钟」；跨租户时长=「转抢单时长-分钟」；不新增配置项 | 需求说明 §3 |
| C-费率 | 左开右闭金额段；卖单费率≥买单费率才撮；费=金额×卖单费率快照，卖单付买单得 | 需求说明 §6 |
| C-方向 | 代码主路径：买单发起扫卖单池；详情「流转记录」若写反按笔误，以需求流程与现码为准 | 需求说明流程 + 现码 Coordinator |
| C-本金 | 公共钱包 `CrossPrincipal*` 与 `CrossFee*`；先本金后费；见本金专章 | 已实现 |
| C-枚举库 | 跨租户相关字段：**实体属性用 `string`，库列 varchar，存枚举名**（对齐 `OrderState`）。赋值处 `ToString()` / 比较处直接比字符串或临时 `Enum.TryParse`。**不搞**专用 DbEnum 助手、**不做**历史数据/反向迁移 | 用户 2026-12-07 拍板 |
| C-数据 | 本功能按**新功能**交付；不迁、不兼容旧 int/旧单开关历史行。SQL 只保证目标列类型正确且**幂等**可重复执行 | 用户 2026-12-07 拍板 |
| C-TG | 群组类型新增「跨租户撮合群」；双方各自群都推，只露己方商户用户、对方仅租户标识；无配置则回落原撮合群 | 需求说明 §8 |

### 0.2 补齐项对照（相对开改前）

| # | 项 | 状态 |
| --- | --- | --- |
| 1 | 实体与 SQL 枚举列改字符串 + 幂等脚本 | **已落地** |
| 2 | 外部开关拆买单/卖单 | **已落地** |
| 3 | 订单列表/详情/筛选/时间线等字段 | **已落地**（含补充单申诉→DisplayStatus、跨租开放时刻、代收冗余 CrossMatchId） |
| 4 | 修改记录列表 API | **已落地** |
| 5 | 撮合池窗口/汇总/复制清单 | **已落地** |
| 6 | TG 跨租户撮合群 | **已落地**（CrossMatching 群优先，无则 Matching；成功/取消双推；己方商户/用户明文、对方仅租户） |
| 7 | 申请审核遗留清理 | **已标注废弃/空转** |
| 8 | 站点不展示跨租户审单/字段 | **已落地**（仅总后台可见） |

---

## 1. 术语（与需求说明书一致）

| 用语 | 含义 | 代码常见字段 |
| --- | --- | --- |
| 卖单 | 代付订单（出售挂单） | Withdrawal / Payout |
| 买单 | 代收（支付）订单 | Recharge / Payin |
| 收方 | 卖单所属租户（收款方是其代付用户） | `WithdrawalTenantCode` |
| 付方 | 买单所属租户（其用户付款） | `RechargeTenantCode` |
| 外部撮合 | 租户侧开关文案 | `ExternalEnabledPayin` / `ExternalEnabledPayout`（定稿字段名） |
| 平台授权 | 总后台挂买单/卖单权限 | `AllowHangPayin` / `AllowHangPayout` |
| 费率快照 | 撮合成功瞬间锁定双方费率 | `PayoutFeeRateSnapshot` / `PayinFeeRateSnapshot` / `SettleFeeRate` |

正文统一用「跨租户撮合」；「跨库」仅指多租户库技术事实。

---

## 2. 枚举与数据库：字符串存法（定稿）

### 2.1 原则（保持简单）

对齐现网订单状态写法（`HxOrderMatching.State` 是 `string`，库里存枚举名如 `Processing`）：

```csharp
// 实体：库列对应 string
[SugarColumn(Length = 16, IsNullable = true)]
public string MatchScope { get; set; }

// 写入：赋值时转一下
row.MatchScope = MatchScopeEnum.Cross.ToString();          // "Cross"
row.CrossSyncState = CrossSyncStateEnum.Normal.ToString(); // "Normal"

// 读取比较：直接比字符串，或临时 Parse（哪里用哪里写，不必抽公共助手）
if (row.MatchScope == MatchScopeEnum.Cross.ToString()) { /* ... */ }
// 或
if (Enum.TryParse<MatchScopeEnum>(row.MatchScope, out var scope) && scope == MatchScopeEnum.Cross) { /* ... */ }
```

定稿约束：

- **要**：实体属性 `string` + `SugarColumn(Length=…)`；库列 `varchar`/`nvarchar`；值 = 枚举名。
- **不要**：`CrossMatchDbEnum` / `CrossMatchEntityBoundary` 一类「枚举↔字符串」包装类；SqlSugar 实体继续挂 `enum`（会默认落 int）；历史兼容与反向迁数。
- C# 里 `MatchScopeEnum` 等枚举类型**保留且为唯一语义源**；持久化层属性用 `string`；边界处直接 `ToString()` / `Enum.TryParse`，不另建常量目录、不另建转换类。
- ES 与库一致：相关字段存枚举名字符串；`*Text` 中文展示可保留。
- 非跨租户专有约定不动：本租户 `OrderState` 已是字符串；`ChannelType` / 审单 `FlowStatus` 等仍跟现网（`FlowStatus` 本期继续 int，不打穿本租户审单）。

**SqlSugar 查询硬规则（避免 SQL 出现 CAST）：**

- 枚举类型仍是**唯一语义源**；实体列是 `string`，存枚举名。
- **不要**平行字符串常量目录；`CrossMatchConstants` 只放数量配置。
- **禁止**在 `Where` / `SetColumns` 等会翻成 SQL 的表达式里写 `XxxEnum.Yyy.ToString()`：SqlSugar 会翻成 `CAST(N'Yyy' AS …)`（见 SqlSugar issue #1298）。现网部分 `OrderState` 写法也有此风险，跨租户新码不要再跟错。
- **推荐**（常量、无 CAST）：

```csharp
// nameof 是编译期字符串常量，SQL 侧就是 = N'Pending'，不会 CAST
.Where(x => x.Status == nameof(CrossOutboxStatusEnum.Pending))
.SetColumns(x => x.Status == nameof(CrossOutboxStatusEnum.Processing))

// 运行期才有的枚举值：先落到局部变量再进表达式
var sagaName = query.SagaState!.Value.ToString();
.Where(x => x.SagaState == sagaName)
```

- 内存赋值（不进 SQL 表达式）仍可用 `row.Status = CrossOutboxStatusEnum.Pending.ToString()`，或同样写 `nameof(...)`。
- **禁止** `x.MatchScope == MatchScopeEnum.Cross`（string 列对枚举 → 易 CAST）。

### 2.2 纳入本口径的字段（存枚举名）

| 语义（枚举类型可保留） | 库存值示例 | 出现位置 |
| --- | --- | --- |
| `MatchScopeEnum` | `Local` / `Cross` | 撮合单、支付/代付分表、ES |
| `CrossSyncStateEnum` | `Normal` / `PendingPayin` / `Settling` / `Conflict` / `Cancelling` | 索引、撮合单、分表、ES |
| `CrossSagaStateEnum` | `PendingPayin` / `MatchedBoth` / … / `Conflict` | 索引、ES |
| `CrossFeeSettleStatusEnum` | `None` / `Held` / `Settled` / `Refunded` / `Reversed` | 索引费/本金结算列 |
| `CrossModeEnum` | `All` / `Whitelist` | `hx_tenant_cross_match.Mode` |
| `CrossMatchFeeSideEnum` | `Payin` / `Payout` | 金额段 `Side` |
| `CrossOutboxCommandEnum` / `Status` | 命令名 / 状态名 | Outbox |
| 申请流相关 | 正式不用；若动表也建成字符串即可 | apply 表（遗留） |

### 2.3 SQL 口径（幂等、无迁数）

直接改现有跨租户脚本（或追加同目录幂等补丁），目标只有两件事：

1. **列类型是字符串**（新建用 varchar；已存在且类型不对 → 幂等改成 varchar，**不**做 CASE 迁旧值）。
2. **可重复执行**：`IF COL_LENGTH … IS NULL` 才 ADD；类型不对则 drop+add 或等价幂等分支；已是预期类型则 `PRINT skip`。

删掉 / 停用 `2026-12-04_*` 里把 Mode、MatchScope、CrossSyncState **转成 int** 的段落（改成建字符串或 no-op）。**不考虑**库里是否已有 int 业务数据。

---

## 3. 撮合业务规则（定稿摘录）

完整叙述以 Google 需求说明书为准；此处只钉实现约束。

### 3.1 阶段

1. 卖单进本租户池 → 仅本租户买单可撮（时长=匹配时长）。
2. 本租户超时 → 判断是否允许跨租户：平台已授权卖单 **且** 租户卖单外部开关开 **且** 金额落在卖单某一金额段 → 进跨租户池；否则走渠道。
3. 跨租户阶段时长=转抢单时长；可被本租户及符合条件的他租户买单撮合。
4. 再超时 → 渠道；渠道失败 → 原失败结果。

### 3.2 买单可撮条件（同时满足）

- 平台授权买单 + 租户买单外部开关开。
- 撮合模式双向允许（全部或指定名单含对方）。
- 同一金额逻辑下：卖单段费率 ≥ 买单段费率。
- 双方租户状态正常。
- 优先级：剩余跨租户时长更短的卖单优先。

### 3.3 钱包（不改专章）

- Cross：**不**记 MatchingFee / 平台佣金。
- 本金：付方 − → 收方 +；费：收方 − → 付方 +；先本金后费；双退/孤儿/冲正见本金专章。

---

## 4. 菜单与页面清单（原型 + 需求）

| 端 | 菜单位置 | 页面 | 类型 |
| --- | --- | --- | --- |
| 总后台 | 租户撮合管理 | 跨租户撮合配置 | 新增 |
| 总后台 | 同上 | 买单撮合设置 | 与租户后台共用 |
| 总后台 | 同上 | 卖单撮合设置 | 与租户后台共用 |
| 总后台 | 同上 | 跨租户订单查询 | 新增 |
| 总后台 | 同上 | 撮合池数据 | 归入本菜单 |
| 总后台 | 同上 | 需求说明（V2） | 文档链，无后端 |
| 租户后台 | 撮合规则 | 买单撮合设置 | 新增 |
| 租户后台 | 撮合规则 | 卖单撮合设置 | 新增 |
| 总后台 | TG群组管理 | 群组编辑 | 群类型下拉加项 |
| — | — | 租户配置审核 | **明确不做** |

Axure 嵌入 Netlify 的页面以 Netlify 字段为准；需求说明书补齐规则与字段语义。

---

## 5. 页面字段全表 × 现码缺口（开改前基线，勿当未做清单）

> **读法**：本节表格是 2026-12-07 开改前对照，保留作需求溯源。  
> **落地结论以文首进度、§0.2、§12 为准**；下列 ❌/⚠️ 多数已在 W0–W6 关闭。仍开项只看文首「未闭合」与 §12。

图例（开改前）：✅ 已有可用 · ⚠️ 有但不够/语义不对 · ❌ 缺失

### 5.1 跨租户撮合配置（总后台）

#### 查询

| 原型/需求字段 | 现码 | 缺口 |
| --- | --- | --- |
| 租户名称 | ⚠️ `TenantName` 模糊；另有 `TenantCode` | 保留编码筛；名称对齐即可 |
| 撮合模式（全部/指定） | ❌ 查询 DTO 无 `Mode` | **补** `Mode` 筛选项 |
| 查询 / 重置 | ✅ 有查询 | 重置属前端 |

#### 列表列

| 原型/需求字段 | 现码 DTO | 缺口 |
| --- | --- | --- |
| 租户名称 / 租户标识 | ✅ `TenantName` / `TenantCode` | — |
| 租户状态 正常/停用 | ✅ `TenantStatus` | 前端映射文案 |
| 平台授权 买单✓/— 卖单✓/— | ✅ `AllowHangPayin` / `AllowHangPayout` | — |
| 撮合模式 | ✅ `Mode` | 文案：全部租户 / 指定租户（不要只回 All/Whitelist 无中文时可加 `ModeText`） |
| 撮合租户 | ⚠️ `WhitelistSummary` | 模式=全部时固定显示「全部」 |
| 买单开关 / 卖单开关 | ⚠️ 仅 `ExternalEnabled` 一列 | **拆成** `ExternalEnabledPayin` / `ExternalEnabledPayout`；平台未授权该侧时回「未授权」展示态（可用计算字段 `PayinSwitchDisplay` / `PayoutSwitchDisplay`：开/关/未授权） |
| 更新信息 | ✅ `Update_by` / `Update_time` | — |
| 操作：编辑、买单设置、卖单设置、删除 | ⚠️ 有编辑删除；跳转买单/卖单设置带租户 | API 无需单独接口；前端带 `tenantCode` |

#### 新增/编辑弹窗

| 字段 | 规则 | 现码 | 缺口 |
| --- | --- | --- | --- |
| 请选择租户 | 新增仅未配置；编辑不可改 | ⚠️ 需确认「未配置列表」接口 | **补**候选租户接口或列表过滤 |
| 允许跨租户挂支付单（买单） | 至少勾一项 | ✅ `AllowHangPayin` | — |
| 允许跨租户挂代付单（卖单） | 同上 | ✅ `AllowHangPayout` | — |
| 撮合模式 | 全部/指定；全部时隐藏指定下拉 | ✅ `Mode` | — |
| 指定租户 | 多选，仅已开通跨租户的租户；≥1 | ✅ `TargetTenantCodes` | 候选源要过滤「已有配置」 |
| 备注 | 选填 | ✅ `Remark` | — |
| Google 验证码 | 必填 | ✅ `GoogleCode` | — |
| 保存即生效 | — | ✅ | — |

注意：金额段**不在**本弹窗配置。

#### 费率区间设置弹窗

| 字段 | 现码 | 缺口 |
| --- | --- | --- |
| 买单最低/最高 % | ✅ `PayinMin`/`PayinMax` | — |
| 卖单最低/最高 % | ✅ `PayoutMin`/`PayoutMax` | — |
| Google 验证码 | ✅ | — |
| 调小区间后超出按边界计费、下次保存须改回 | ⚠️ 读费率时钳制逻辑需核对 | **核** `ResolveFeeRate` / 保存校验是否完整 |

#### 删除

| 规则 | 现码 | 缺口 |
| --- | --- | --- |
| 二次确认后不再参与；他租户指定名单移除；开关置灰；金额段保留 | ⚠️ 需对照 `ConfigDelete` | **核**名单移除与段保留；开关拆列后两侧都置灰展示 |

---

### 5.2 买单撮合设置 / 卖单撮合设置（总后台 + 租户后台共用）

两页结构对称；总后台多「当前租户」下拉（只列平台已授权该侧的租户）。

| 区域 | 字段 | 现码 | 缺口 |
| --- | --- | --- | --- |
| 外部撮合 | 平台授权 已授权/未授权 | ✅ `PlatformAuth.AllowHang*` | 设置页按侧展示对应授权 |
| 外部撮合 | 允许买单（或卖单）外部撮合 | ⚠️ 共用 `ExternalEnabled` | **拆列**：买单页只读写 `ExternalEnabledPayin`；卖单页只读写 `ExternalEnabledPayout`；未授权置灰 |
| 外部撮合 | 未保存提示 | — | 前端 |
| 金额段 | 平台费率区间只读 | ✅ `GlobalFeeRange` | 按侧取 min/max |
| 金额段 | 起~止 左开右闭、首尾相连 | ✅ `CrossMatchFeeTierDto` | 保存校验文案「第 N 行：原因」 |
| 金额段 | 费率在区间内 | ✅ | — |
| 金额段 | 示例文案（卖单算费 / 买单门槛） | ❌ 纯前端或后端给 `ExampleText` | 前端按公式算即可 |
| 金额段 | 添加/删除/取消/保存；无段可保存=不参与 | ⚠️ | **核**空段保存语义与 `CanParticipate*`（无段视为不可参与） |
| 修改记录 | 时间 / 操作人（平台\|租户）/ 修改内容 | ⚠️ 只写 `hx_tenant_cross_match_change_log` | **补**分页列表 API；Summary 须含开关变化 + 变更后全部金额段 |

#### 配置实体定稿字段（`hx_tenant_cross_match`）

| 列 | 类型 | 说明 |
| --- | --- | --- |
| `TenantCode` | varchar PK | — |
| `AllowHangPayin` / `AllowHangPayout` | bit | 平台授权 |
| `ExternalEnabledPayin` / `ExternalEnabledPayout` | bit | 租户/平台保存的两侧开关 |
| `ExternalEnabled` | bit | **废弃读写路径**；迁移期可用 `Payin OR Payout` 回填后停止写入 |
| `Mode` | **nvarchar 枚举名** | `All` / `Whitelist` |
| `MaxTenantsPerOrder` | int | 0=不限制（保持） |
| `PayoutFeeRate` / `PayinFeeRate` | decimal | 摘要列（首段或展示用） |
| `Remark` / 审计列 | — | — |

参与判断：

- 卖单进跨池：`AllowHangPayout && ExternalEnabledPayout && 金额命中卖单段`
- 买单可跨撮：`AllowHangPayin && ExternalEnabledPayin && 金额命中买单段`

---

### 5.3 跨租户订单查询（总后台）

只列跨租户成功进入跨租户流程的订单（`MatchScope=Cross`）；本租户撮合仍在原审单查询。

#### 筛选

| 原型/需求 | 现码 `CrossMatchOrderQueryDto` | 缺口 |
| --- | --- | --- |
| 收方租户（卖单） | ✅ `PayoutTenantCode` | — |
| 付方租户（买单） | ✅ `PayinTenantCode` | — |
| 撮合单号 | ⚠️ `MatchingOrderId` / `CrossMatchId` | 明确：列表「撮合单号」优先展示业务撮合单号；跨租户段号可同列或详情 |
| 订单状态 | ⚠️ `SagaState` | 原型「订单状态」偏业务展示态（撮合中/待确认/申诉中/已完成…）；**补** `DisplayStatus` 或业务 `State` 筛选；争议/审核中要能落到「申诉中」 |
| 收方交易单号 | ✅ `WithdrawalOrderId` | — |
| 付方交易单号 | ✅ `RechargeOrderId` | — |
| 商户用户信息 | ⚠️ 仅 `UserId`、`MerchantCode` | **补**能搜收/付两侧商户名、商户编码、用户 Id/用户名（与原型「商户用户信息」单一搜索框语义对齐，可后端 OR 多字段） |
| 订单创建时间 | ✅ `CreateBegin`/`CreateEnd` | — |
| 支付方式 | ✅ `PayType` | 列表要有，筛选项按需 |

#### 列表顶栏

| 字段 | 现码 | 缺口 |
| --- | --- | --- |
| 共 N 条 | ✅ `Summary.TotalCount` | — |
| 撮合金额合计 | ✅ `TotalAmount` | — |
| 费用合计 | ✅ `TotalFeeAmount` | — |
| 生成文件 / 下载文件 | ⚠️ | **核**是否已接导出；没有则对齐原审单导出 |

#### 列表列（需求 §5.3 逐项）

| # | 原型列 | 现码列表 DTO / ES | 缺口 |
| --- | --- | --- | --- |
| 1 | 序号 | 前端 | — |
| 2 | 撮合单号 | ⚠️ 有两侧 MatchingOrderId + CrossMatchId | 定展示主键：优先 `WithdrawalMatchingOrderId`/`RechargeMatchingOrderId` 之一或并列；UI 与导出一致 |
| 3 | 订单金额 | ✅ `Amount` | — |
| 4 | 支付方式 | ✅ `PayTypeName` | — |
| 5 | 订单状态 | ⚠️ `DisplayStatus` | **补**争议中→「申诉中」（现 `Resolve` 无此文案；需结合 `FlowStatus`/审核态） |
| 6 | 收方租户 | ✅ `PayoutTenantName`/`Code` | — |
| 7 | 收方交易单号 | ✅ `WithdrawalOrderId` | — |
| 8 | 收方商户 | ✅ `WithdrawalMerchantName`/`Code` | — |
| 9 | 收方商户用户 | ⚠️ ES 有 `WithdrawalUserId`，列表 DTO **未映射** | **补** `WithdrawalUserId`（及若有用户名则 `WithdrawalUserName`）到 ListItem |
| 10 | 付方租户 | ✅ Payin* | — |
| 11 | 付方交易单号 | ✅ `RechargeOrderId` | — |
| 12 | 付方商户 | ✅ RechargeMerchant* | — |
| 13 | 付方商户用户 | ⚠️ ES `RechargeUserId`，列表 DTO **未映射** | **补**同上 |
| 14 | 卖单费率 / 费用 | ⚠️ 有 `FeeAmount`；费率快照在 ES 有、列表 DTO 缺 | **补** `PayoutFeeRateSnapshot`（或 `SettleFeeRate`）到列表行 |
| 15 | 订单创建时间 | ✅ `CreateTime` | — |
| 16 | 操作·查看详情 | ✅ Detail API | — |

#### 详情弹窗 · 四页签

| 页签 | 需求内容 | 现码 | 缺口 |
| --- | --- | --- | --- |
| 撮合信息 | 基本信息；收方（卖单）；付方（买单）；费用结算（双方费率快照、结算费率、收方支付、付方获得、结算状态）；**撮合流转记录（含何时进入跨租户阶段）**；本金清算块（专章 P5） | ⚠️ Detail 有 Index、FeeSettle、PrincipalSettle、两侧 Review；**无结构化流转时间线** | **补** `Timeline`：至少节点「创建/进入本租户撮合/进入跨租户/撮合成功/进入审核/结算/完成/取消」+ 时间；进入跨租户时刻要有权威来源（索引字段或事件表，缺则补列 `CrossEnteredTime`） |
| 订单信息 | 与原审批详情一致 | ⚠️ 部分在 Review/Index | **核**字段是否与本租户审批详情同构 |
| 付款凭证 | 同原审批 | ⚠️ `ResourceUrl`/`PayUserName`/`UploadImageTime` 在索引 | 详情组装给前端 |
| 审核记录 | 同原审批 | ⚠️ `PayinReview`/`PayoutReview` | 对齐一审/二审/终审展示 |

费用结算展示字段（定稿）：

| 展示名 | 来源 |
| --- | --- |
| 卖单费率快照 | `PayoutFeeRateSnapshot` |
| 买单费率快照 | `PayinFeeRateSnapshot` |
| 结算费率 | `SettleFeeRate`（=卖单快照） |
| 收方支付（撮合费） | `FeeAmount`（卖单付） |
| 付方获得 | 同 `FeeAmount` |
| 撮合费结算状态 | `FeeSettleStatus`（字符串枚举） |
| 本金金额/预扣/状态 | `Principal*` |

---

### 5.4 撮合池数据（总后台）

| 原型/需求 | 现码 `CrossMatchPool*` | 缺口 |
| --- | --- | --- |
| 按租户筛选 | ⚠️ `Scope`/`TenantCode` | — |
| 即将过期窗口 3/5/10 分钟 | ⚠️ 桶内写死 5 分钟语义 | **补**查询参数 `ExpiringWindowMinutes` |
| 按金额/待撮合/即将过期排序 | ⚠️ | **核**排序参数 |
| 手动刷新；自动 5/10/20/30 秒；离页暂停 | — | 前端 |
| 复制待撮合清单 | ❌ | **补**清单接口或当前页导出文本 |
| 顶部 4 个汇总数字 + 各金额卡片 | ⚠️ 仅有 bucket 列表 | **补**汇总 DTO：待撮合总量、即将过期量、金额合计等（与原型四卡对齐） |
| 支付方式筛选 | ✅ `PayType` | — |

---

### 5.5 TG 跨租户撮合群

| 需求 | 现码 | 缺口 |
| --- | --- | --- |
| `TelegramGroupTypeEnum` 增「跨租户撮合群」 | ❌ 现有到 `Matching=6`、`Dispatch=7` | **补**枚举值（建议名 `CrossMatching`，Description「跨租户撮合群」）；若 GroupType 库为 int 则只加枚举值；若为字符串则存名 |
| 多群；无配置回落撮合群 | ❌ | 推送路由改造 |
| 双边各推；只露己方商户用户，对方仅租户标识 | ❌ | 消息模板分收方/付方视角 |
| 节点与文案后续细化 | — | 一期先打通类型+路由；文案可跟现撮合群最小集 |

---

### 5.6 账变

界面不改；数据上 Cross 完成后除商户账外写租户钱包本金+撮合费，关联撮合单号与费率快照。T0001 与其他租户一致。→ 见本金专章（已实现为主，缺的是对账展示核对）。

---

### 5.7 明确不做 / 遗留清理

| 项 | 动作 |
| --- | --- |
| 租户配置审核页、申请流、每月改次、平台抽成 | 产品不做 |
| `hx_tenant_cross_match_apply` / `ApplyEffectService` / Apply DTO | 停止当正式能力；Job 保持空转或下线调度；文档与 Swagger 去掉入口 |
| Axure「（废弃-仅参考）跨租户撮合」 | 不作为验收依据 |

---

## 6. 现码能力对照（保留项）

| 能力 | 状态 | 说明 |
| --- | --- | --- |
| Saga + 公共 Outbox + Quartz | 已实现 | 不引入 CAP/MT |
| Coordinator 撮合 + CreatePayin/Release/Settle/… | 已实现 | — |
| CrossFee / CrossPrincipal | 已实现 | 专章 |
| 金额段表 + FeeTierHelper | 已实现 | — |
| 配置保存即生效 + ChangeLog 写入 | 已实现 | 缺列表 API、缺双侧开关 |
| 列表主读 ES `hxcrossmatch_query` | 已实现 | 缺用户列映射等 |
| Cross 单租户自审拦截 | 已实现 | — |
| MatchingFee 对 Cross 不扣 | 已实现 | — |

---

## 7. 工作包（实现顺序建议）

| 包 | 内容 | 权限预估 | 依赖 |
| --- | --- | --- | --- |
| W0 | 实体改 string + 赋值 ToString；ES 同步；SQL 幂等建/纠正为 varchar；去掉转 int 段 | L3 | 无 |
| W1 | `ExternalEnabledPayin/Payout` 列迁移、配置/设置 API、参与判断、列表展示态 | L3 | W0 可并行准备 |
| W2 | 订单列表/筛选/详情 Timeline、用户字段、费率列、申诉中 DisplayStatus、导出核对 | L2–L3 | W0 |
| W3 | 修改记录列表 API；设置页 Summary 含全量金额段 | L2 | W1 |
| W4 | 撮合池窗口参数、汇总四卡、复制清单 | L2 | 低 |
| W5 | TG 跨租户撮合群枚举 + 推送分流（文案可二期） | L2 | 低 |
| W6 | 申请流遗留清理（调度/Swagger/注释） | L2 | 低 |
| W7 | 场景验收（资金/幂等/超时进跨/开关关闭走渠道/双向白名单/费率快照不变） | QA | W0–W5 |

验收场景（3–7 个，对齐需求 §9）：本租户撮成不进跨；本租户阶段他租户不可见；超时后他租户撮成+账变+列表可见；双时长超时走渠道；卖单开关关→不进跨；只授权买单；双向白名单失败；撮合后改费率不影响快照。

---

## 8. 兼容与回滚

- **数据**：按新功能交付，不做历史行兼容与反向迁数。
- **SQL**：幂等保证目标列类型；类型不对可 drop+add（开发/验收库可接受空列重建）。
- **开关**：直接使用 `ExternalEnabledPayin` / `ExternalEnabledPayout`；旧列 `ExternalEnabled` 可停写或删除，不做回落读。
- **功能止血**：去掉挂单授权或关闭两侧外部开关。
- **接口**：列表加字段向后兼容；设置 Save 双侧字段需前后端同发；Pool 返回结构若破坏性变更则加 V2 或同步改前端。

---

## 9. 文档治理

| 文件 | 处置 |
| --- | --- |
| `plans/cross-tenant-matching-v2-final.md` | **本定稿，唯一总方案** |
| `plans/cross-tenant-principal-wallet-clearing.md` | **保留**（本金清算已确认实现说明） |
| `plans/cross-tenant-matching-v2-plan.md` | **删除**（内容过时且与字符串枚举/双侧开关冲突） |
| `plans/cross-tenant-matching-v2-contracts/` | **删除**（成册基于旧 int 枚举与旧接口假设） |

实现阶段若需契约，按本定稿重新开册，不以旧 contracts 为准。

---

## 10. 拍板结论（2026-12-07）

| # | 结论 |
| --- | --- |
| 1 | 列表「撮合单号」主列 = **`CrossMatchId`**；收/付两侧 `*MatchingOrderId` 仍作独立列；筛选框「撮合单号」OR 匹配 `CrossMatchId` + 两侧 MatchingOrderId |
| 2 | TG 一期只做 **撮合成功 / 取消** 最小节点；群类型与分流先落地 |
| 3 | 枚举：**实体 string + 赋值 ToString()**；不要 `CrossMatchDbEnum`；**无反向迁数 / 无历史兼容**；SQL 幂等保证列类型 |
| 4 | 开改业务仓需用户再说「按定稿开改」；本轮只完善文档 |

---

## 11. 结合现码的可执行落地方案（施工图）

> 证据截止业务仓当前源码。本金/CrossFee 清算路径不重做，只在展示与枚举形态上衔接。

### 11.1 现状调用链（改之前先认路）

```
买单撮合未命中本池
  → CrossMatchCandidateSelector（读配置/金额段/双向模式）
  → CrossMatchCoordinator.TryMatch…（预扣本金→费→写卖单库→写 Index→Outbox CreatePayin）
  → CrossMatchOutboxProcessor + 各 Handler（CreatePayin / SettleWallet / UpsertEs / …）
  → CrossMatchReviewBridge（审单通过后 Settling → 钱包结清）
  → AdminV2 HxPlatformCrossMatchV2ApplicationService（Config* / Order* / PoolStats）
```

关键落点：

| 层 | 路径 |
| --- | --- |
| 枚举 | `HX.Matching.Model/.../CrossMatch/CrossMatchEnums.cs` |
| 实体 | `HxTenantCrossMatch`、`HxTenantCrossMatchFeeTier`、`HxCrossMatchIndex`、`HxCrossMatchOutbox`、`HxOrderMatching.MatchScope/CrossSyncState` |
| 配置 | `CrossMatchConfigService`、`CrossMatchFeeTier*`、`CrossMatchConfigChangeLogWriter` |
| 撮合 | `CrossMatchCoordinator`、`CandidateSelector`、`PayinSideService`、`Cancel/ReviewBridge/Reconcile*` |
| 查询 | `CrossMatchOrderQueryService`、`OrderListMapper`、`EsDocBuilder`、`HxCrossMatchQueryDocEs` |
| API | `HxPlatformCrossMatchV2ApplicationService(.Orders)`、`HxTenantCrossMatchV2ApplicationService` |
| SQL | 仅两份总脚本：`Sql/multi-tenant/2026-12-04_cross_match_v2_{public,tenant}.sql`（含双侧开关、varchar 枚举名纠正、代收 CrossMatchId、Index 用户列；不另拆补丁） |
| 订单状态样板 | `HxOrderMatching.State`：`string` + `SugarColumn(Length=20)` |

SqlSugar 实体挂 `enum` 默认落 int。跨租户这些列实体改成 `string` 即可，赋值 `ToString()`，无需全局配置、无需助手类。

---

### 11.2 W0 · 枚举改字符串（直接改代码，不搞复杂）

#### 11.2.1 做法

实体属性改成 `string`，写入 `XxxEnum.Yyy.ToString()`，比较用字符串或现场 `Enum.TryParse`。

**不新建** `CrossMatchDbEnum`。

```csharp
// 现：public MatchScopeEnum? MatchScope { get; set; }
// 改：
[SugarColumn(Length = 16, IsNullable = true, ColumnDescription = "撮合范围 Local/Cross")]
public string MatchScope { get; set; }
```

SqlSugar 实体若继续挂 `enum` 会默认落 int，所以持久化属性必须是 `string`。

DTO 对外仍可用枚举 + `*Text`：Mapper / Application 层读出字符串后再 `TryParse` 填 DTO（仅组装用，不是公共基础设施）。

#### 11.2.2 列清单（目标类型）

| 表/文档 | 列 | 目标 |
| --- | --- | --- |
| `hx_order_matching` 及支付/代付分表 | `MatchScope`、`CrossSyncState` | varchar 枚举名 |
| `hx_cross_match_index` | `SagaState`、`CrossSyncState`、`FeeSettleStatus`、`PrincipalSettleStatus` | varchar 枚举名 |
| `hx_cross_match_index` | `State` | 建议与订单一致存订单状态名字符串；`PayType` 可跟现网；`FlowStatus` **保持 int** |
| `hx_tenant_cross_match` | `Mode` | varchar：`All` / `Whitelist` |
| `hx_tenant_cross_match_fee_tier` | `Side` | varchar：`Payin` / `Payout` |
| `hx_cross_match_outbox` | `Command`、`Status` | varchar |
| ES `HxCrossMatchQueryDocEs` | 原 int 的 MatchScope/SagaState/… | 改 string 枚举名；保留 `*Text` |

#### 11.2.3 代码改动面

Grep：`MatchScopeEnum|CrossSyncStateEnum|CrossSagaStateEnum|CrossFeeSettleStatusEnum|CrossModeEnum|CrossOutbox`，重点：

- `ServiceCore/MultiTenant/CrossMatch/**`
- `AdminV2.../HxPlatformCrossMatchV2ApplicationService*.cs`
- `Services/OrderMatchingReviewService.cs`（`IsCrossMatchScope`：改为比 `"Cross"`）
- `Quartz.Job` 里 Cross 引用、`V2.Tests/CrossMatch/**`

示例：

```csharp
// OrderListMapper ES 过滤
Value = MatchScopeEnum.Cross.ToString(),  // 不要 (int)

// EsDocBuilder
MatchScope = MatchScopeEnum.Cross.ToString(),
SagaState = idx.SagaState, // idx 上已是 string
```

实体上原 `SetColumns(x => x.SagaState == CrossSagaStateEnum.Settled)` 一类，改为与字符串比较，例如：

`x.SagaState == CrossSagaStateEnum.Settled.ToString()`。

#### 11.2.4 SQL（幂等改类型，无迁数）

改 `2026-12-04_cross_match_v2_{public,tenant}.sql`（全部幂等写进这两份总脚本，不另拆补丁）：

- **CREATE**：上述列直接 `varchar(n)`，默认值用字符串（如 `DEFAULT ('PendingPayin')`）。
- **已存在**：
  - 无列 → `ADD` varchar；
  - 已是 varchar/nvarchar → skip；
  - 是 int 或其他 → **drop 后 ADD varchar**（不 CASE 转旧值；本功能无历史数据要保）。
- 删除脚本里「varchar→int」整段，避免再被执行。

伪代码：

```sql
-- EnsureVarchar '表','列', length, nullable, default
IF COL_LENGTH(...) IS NULL
  ALTER ADD varchar...
ELSE IF 类型不是 varchar/nvarchar
  BEGIN
    -- drop default constraint if any
    ALTER DROP COLUMN ...
    ALTER ADD varchar...
  END
ELSE
  PRINT N'skip 已是字符串'
```

#### 11.2.5 验证

- 编译通过；抽查实体属性与 SQL 列类型一致。
- 跑一笔 Cross 场景（有环境时）：库中看见 `"Cross"` / `"Normal"` 等，而不是 `0`/`1`。
- 不测「旧 int 行还能读」。

---

### 11.3 W1 · 外部开关拆买单/卖单

#### 11.3.1 表与实体

`hx_tenant_cross_match` 增列：

- `ExternalEnabledPayin bit NOT NULL DEFAULT 0`
- `ExternalEnabledPayout bit NOT NULL DEFAULT 0`

`HxTenantCrossMatch`：加 `ExternalEnabledPayin` / `ExternalEnabledPayout`；旧列 `ExternalEnabled` 停用（可不读不写，脚本可幂等保留列或删除，不要求回填历史）。

#### 11.3.2 参与判断（必须改）

现码 `CrossMatchConfigService`：

```csharp
// CanParticipateAsPayout：AllowHangPayout && ExternalEnabled
// CanParticipateAsPayin：AllowHangPayin && ExternalEnabled
```

定稿：

```csharp
AllowHangPayout && ExternalEnabledPayout
AllowHangPayin && ExternalEnabledPayin
```

`ResolveTargetsAsync` / `PoolStats` 里 `.Where(x => x.ExternalEnabled && …)`  
→ 改为 `(ExternalEnabledPayin || ExternalEnabledPayout) && (AllowHang…)`，池扫描卖单侧应用 **Payout** 开关。

金额段：无段则 `ResolveFeeRate` 失败 → 已有「不参与」效果；需在 CanParticipate 或 Selector 明示，避免只开开关无段仍进候选。

#### 11.3.3 API / DTO

| 现接口 | 改法 |
| --- | --- |
| `ConfigListAsync` / `ConfigDetailAsync` / `ConfigSaveAsync` | 列表两侧开关 + 展示态「开/关/未授权」；平台配置弹窗只做授权+模式，**不管**租户外部开关。`ConfigSaveRequest.ExternalEnabled` 删除或忽略 |
| `SettingsAsync` / `SettingsSaveAsync` | 请求/响应拆 `ExternalEnabledPayin` / `ExternalEnabledPayout`；或增加 `Side` 参数只改一侧（两页共用更贴原型） |
| `ConfigDeleteAsync` | 已删配置行+白名单、保留 fee_tier（现码已如此）；删除后设置页无行 → 前端置灰；**需保证** Settings 在无配置行时返回未授权+开关不可开 |

`CrossMatchConfigChangeLogWriter.BuildSummary`：改为记录两侧开关 + **序列化后的金额段全文**（需求：修改内容含变更后全部金额段）。

#### 11.3.4 新增 API

- `ChangeLogListAsync(tenantCode, page)` → 读 `hx_tenant_cross_match_change_log`
- （可选）`ConfigTenantCandidatesAsync` → 尚未出现在 `hx_tenant_cross_match` 的租户，供新增下拉

---

### 11.4 W2 · 订单列表 / 详情 / 展示字段

#### 11.4.1 列表 DTO 补字段（ES 已有、Mapper 丢掉）

`CrossMatchOrderListItemDto` + `ToOrderListItemFromEs` 增加：

| 字段 | ES 来源 |
| --- | --- |
| `WithdrawalUserId` | `d.WithdrawalUserId` |
| `RechargeUserId` | `d.RechargeUserId` |
| `PayoutFeeRateSnapshot` / `SettleFeeRate` | ES 已有 |
| （可选）用户名 | 若撮合单有 ReceiveUserName/PayUserName，ES 需扩字段，二期可做 |

主列约定：前端「撮合单号」绑 `CrossMatchId`；两侧 MatchingOrderId 已有属性。

#### 11.4.2 筛选

`CrossMatchOrderQueryDto`：

- 增加 `MerchantUserKeyword`（或复用并扩展现 `UserId`/`MerchantCode`）：ES bool should 打 `*UserId`、`*MerchantCode`、`*MerchantName`、`CrossMatchId` 等
- `MatchingOrderId` 条件增加 should `CrossMatchId`
- `DisplayStatus` 筛选：term 查 ES `DisplayStatus.keyword`（需确认 mapping）；或继续用 SagaState + Flow 组合
- 「申诉中」：**已落地**。定稿算法：

```text
若补充单 FlowStatus 为 BuyerAppeal/SellerAppeal，或审单 FlowStatus=PendingFinal（且 Saga 为 MatchedBoth/Settling）
→ DisplayStatus = "申诉中"
否则按 Saga 映射（撮合中/待确认/结算中/已完成/取消中/已取消/异常待处理）
```

落点：`CrossMatchDisplayStatus.Resolve` + `CrossMatchSupplementFlowResolver`；`EsDocBuilder`/`UpsertEs`/`OrderDetail` 写入；列表优先读 ES `DisplayStatus`。补充单表 `hx_order_matching_supplement` 若不存在则读失败静默跳过，仍靠 `PendingFinal`。

#### 11.4.3 详情 Timeline

现 `OrderDetailAsync` 只组 Index + Review + Fee/Principal，**无流转数组**。

定稿增加：

```csharp
public class CrossMatchTimelineItemDto {
  public string Code { get; set; }      // Created / CrossMatched / Reviewing / Settling / Settled / Cancelled …
  public string Text { get; set; }
  public DateTime? Time { get; set; }
  public string? Remark { get; set; }
}
```

数据来源（不新上消息总线的最小方案）：

| 节点 | 时间来源 |
| --- | --- |
| 创建/撮合成功 | `Index.CreateTime`（跨租户单创建即跨撮成功时刻） |
| 进入跨租户阶段 | **缺口**：卖单在本池等到跨池的时刻未落库。补列 `hx_cross_match_index.CrossEligibleTime` 或在卖单撮合单/代付单扩展字段；若一期抢不上游超时任务，可用「撮合单创建 − 转抢单时长」反推并标注「推算」——**推荐补列，在进入跨池写池时写入** |
| 审核/结算/完成/取消 | `UpdateTime`/`CompletedTime` + Saga 变更；或复用租户侧订单生命周期/审单日志 |

进入跨池写点：卖单 `ExpirationTime`/挂单规则超时逻辑所在服务（与 `OrderMatchingService` 池过期、转渠道相关）——施工时 Grep `转抢`/`Grab`/`RemainMatching`/`GetByPondCandidates` 上游，在「允许跨租户」分支打点。

#### 11.4.4 导出

已有 `OrderExportAsync` + 离线下载总线。核对导出列是否含用户、费率；缺则与列表列对齐。

---

### 11.5 W3 · 修改记录列表

- 平台：`ChangeLogList(tenantCode)` 挂在设置页或配置详情旁
- 租户：本租户 `ChangeLogList` 不传租户或强制当前租户
- 返回：`Create_time`、`ActorSource`（映射「平台」/「租户」）、`ActorName`、`Summary`
- 写入路径已存在，只补查询 + Summary 内容增强（W1）

---

### 11.6 W4 · 撮合池

现码证据：`ScanTenantPoolIntoAsync` **写死** `AddMinutes(5)`；返回仅 `List<CrossMatchPoolBucketDto>`，无顶栏四卡；无复制清单。

落地：

1. `CrossMatchPoolStatsQueryDto` 增 `ExpiringWindowMinutes`（允许 3/5/10，默认 5）。
2. `ScanTenantPoolIntoAsync(tenant, buckets, windowMinutes)` 用参数替换 5。
3. 返回改为：

```csharp
class CrossMatchPoolStatsResultDto {
  CrossMatchPoolSummaryDto Summary; // 待撮合笔数/金额、即将过期笔数/金额（四卡）
  List<CrossMatchPoolBucketDto> Buckets;
}
```

4. `PoolPendingListAsync`（或同接口 `includeOrders=true`）：返回待撮合单号+金额+过期时间，供「复制清单」。注意权限与数据量，按租户+档位限制条数。
5. 缓存键带上 window，避免 3/5/10 串数据：`CrossMatchPoolStatsCache.Key(tenant, window)`。

---

### 11.7 W5 · TG 跨租户撮合群

1. `TelegramGroupTypeEnum` 追加例如：

```csharp
[Description("跨租户撮合群")]
CrossMatching = 8,
```

（若库存 int 枚举值即可；若有字符串存法跟群类型现网。）

2. 推送路由：在现撮合成功/取消通知处（Grep `TelegramGroupTypeEnum.Matching` 与订单通知发送点）增加：
   - 若撮合范围为跨租户（`MatchScope == "Cross"`）：查该租户 `GroupType==CrossMatching && IsAuthorization`；多群都发；没有则回落 `Matching`。
   - 收方租户、付方租户各发一次；模板参数：己方商户/用户明文，对方仅 `TenantCode`/`TenantName`。
3. 一期节点：成功、取消（拍板 §10）。

---

### 11.8 W6 · 申请流遗留

| 项 | 动作 |
| --- | --- |
| `CrossMatchApplyEffectService` | 保持空转或移出 Job 注册 |
| `CrossMatchApplyDtos` / 枚举注释 | 标明废弃，Swagger 不暴露 |
| 表 `hx_tenant_cross_match_apply` | 可留表不删数据 |

---

### 11.9 建议施工顺序与并行

```
W0 枚举字符串 ──────────────────────────────┐
W1 双侧开关（SQL 可与 W0 同批脚本）──────────┼→ W2 列表/详情 → W3 修改记录
W4 撮合池（独立）────────────────────────────┤
W5 TG（独立）────────────────────────────────┤
W6 清理（随时）──────────────────────────────┘
→ W7 QA 场景
```

W0 与 W1 建议同一发布：脚本与实体一次改对字符串列和双侧开关。

不允许改动：本金/费清算语义、Coordinator 主顺序（先本金后费）、无审核配置产品口径。

---

### 11.10 对前后端的契约要点（草案）

| 变更 | 兼容 |
| --- | --- |
| 配置列表两侧开关 + 展示态 | 新字段；旧 `ExternalEnabled` 可继续回传 `Payin\|\|Payout` 一版 |
| 设置 Save 双侧或 Side | 破坏性：前端两页要同发 |
| 订单列表用户/费率列 | 加字段，兼容 |
| ES 枚举改 string | 开发环境可清别名重建；不做旧 int 文档双读 |
| Pool 返回从数组改为 `{summary,buckets}` | **破坏性**，或保留旧接口加 `PoolStatsV2` |

---

### 11.11 回滚

1. 功能止血：关授权或关两侧外部开关。
2. 代码回滚按提交；开发库列类型可用幂等脚本再纠一次。
3. 不做「把字符串再迁回 int」的正式回滚方案。

---

## 12. 收口（文档与实现对齐）

| 项 | 说明 |
| --- | --- |
| 方案文档 | 本文件为唯一总方案；本金清算仍见 `cross-tenant-principal-wallet-clearing.md` |
| 业务仓 | W0–W6 已合入当前分支；验证以编译为准（按用户要求未跑测） |
| 硬规则补记 | 站点后台一/二/终审/审单查询不展示跨租户单与跨租字段；仅总后台（含代操作）可见 |
| 代收冗余 | 支付分表 `hx_order_recharge_*` 增加 `CrossMatchId`；跨撮成功写入；列表/筛选/导出（总后台）可用；站点仍抹掉跨租展示 |
| SqlSugar | Cross 域 `Where`/`SetColumns` 用 `nameof`/局部变量，避免 `Enum.ToString()` → CAST |
| `CrossEligibleTime` | 跨租户撮合单创建时从卖单 `LocalOnlyUntil`（本租户时长截止=可进跨租时刻）写入；撮合单表在撮成前不存在，故不在「进池瞬间」落 Index |
| Index 商户用户列 | `WithdrawalMerchantCode` / `WithdrawalUserId` / `ReceiveUserName` / `RechargeMerchantCode` / `RechargeUserId`；撮成写入；列表 SQL 回落可映射；ES 拼文档可回落读 Index |
| TG 文案 | 符合定稿 C-TG：己方商户编码+用户 Id/姓名；对方只写租户编码 |
| 未闭合 | **W7 场景验收** |

其余规则以本文件 + 需求说明书 + 本金专章为准。
