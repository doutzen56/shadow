# 代码摘要深挖卡模板

## 什么时候用

分组摘要（`knowledge/code-summaries/<project-id>/<group>.md`）只作路径、符号和风险标签的定位锚。

碰到资金、订单状态、权限、登录、回调、幂等这类高风险文件，分组摘要不够用时，才手写一张深挖卡，放在 `knowledge/code-summaries/<project-id>/cards/<summary_id>.md`。

- 卡片与当前源码对不上时，要回读源码后更新卡片和 `file_hash`。
- `file_hash` 是源码文件内容（UTF-8 读出）的 sha256。

## 文件开头（frontmatter，原样写在文件最前面）

```yaml
---
summary_id:
project_id:
file_path:
file_hash:
symbol:
symbol_kind:
role_scope: []
task_scope: []
risk_tags: []
last_seen:
---
```

## 职责

说明这个文件或符号负责什么业务能力。

## 契约

- 输入：
- 输出：
- 失败契约：

## 依赖

- DB：
- Redis：
- ES：
- MQ：
- 第三方：

## 状态与副作用

说明会改哪些状态、资金、订单、缓存或外部系统。

## 验证提示

列出 `@@BE` / `@@FE` 和 `@@QA` 可以复用的断言、命令或场景；需要特定环境的写给 `@@DEVOPS`。

## 风险说明

说明资金、权限、幂等、兼容、回调、生产配置等风险。

## 源码回读要求

涉及行为判断时，必须回读当前源码；本卡片只做定位和初筛。
