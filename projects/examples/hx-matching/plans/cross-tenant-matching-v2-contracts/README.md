# 跨租户撮合 V2 · 可编码契约成册

主方案：`../cross-tenant-matching-v2-plan.md`。  
本金清算实现：`../cross-tenant-principal-wallet-clearing.md`（与主方案资金段冲突时以专章为准）。

| 文件 | 类型 | 用途 |
| --- | --- | --- |
| `API-HX-CROSS-MATCH.yaml` | api | URL、权限、错误码、开关前缀 |
| `DATA-HX-CROSS-MATCH-ENUMS.yaml` | data | 状态/申请/费用枚举与列表映射 |
| `impl-specs-t1-t10.md` | 实现细则 | 关键断言与落点（任务卡必引；正文用白话标题） |
| `endpoints.md` | 接口正文 | 方法/路径/权限/入出参要点（给人看） |

状态约定：契约头 `status=review`，`approved_by` 空；`@@TL` 批准后改为 `approved` 并填 `approved_by: "@@TL"`，实现任务方可 Ready。

校验：

```text
python orchestration/tools/contract_validate.py projects/examples/hx-matching/plans/cross-tenant-matching-v2-contracts
```
