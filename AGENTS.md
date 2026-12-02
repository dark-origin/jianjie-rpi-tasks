# AGENTS.md — jianjie-rpi-tasks 代理指引

本文件由 AI 代理在本仓库工作时的约束与上下文入口。

## 项目一句话

开发带层级关系的 rpi todo 原生扩展，参考上游 rpi-todo（平铺、会话级、快照持久化）。

## 全局约束

- 默认简体中文输出；标识符（路径、customType、action 名、状态码）保持英文。
- 最小改动；未被要求不新建文档；未经明确要求不执行 git 写命令与破坏性操作。
- 不读取 `.env` / `.env.*`；机密不写入日志、补丁与输出。
- 临时文件写 `~/.rpi/tmp/` 独立子目录，任务完成即删除。
- 进入任务前先查技能目录（`~/.rpi/agent/skills/`），命中即读对应 `SKILL.md`。

## 目录约束

- `poc/rpi-todo/` 是上游 rpi-todo v0.3.6 的**只读快照**：
  - 禁止修改其中任何文件；
  - 禁止把它加入 Cargo workspace 成员或参与构建；
  - 引用其机制时注明出处（文件 + 行号区域）。
- 详细只读规则见 `poc/AGENTS.md`；阅读路径见 `poc/README.md`。
- 新实现代码不得放在 `poc/` 下；使用新工具名与新 customType，避免与已安装的 rpi-todo 冲突。

## 上游关键机制（实现前必读）

与宿主的全部耦合面（改动不得破坏）：

1. runtime actions：`GetSessionBranch`、`AppendEntry`；
2. 事件：`SessionStart`、`SessionTree`（预恢复；宿主可能不发，故需惰性恢复）；
3. customType 字符串自选，宿主只按名过滤、不解析内容；
4. 工具结果 envelope：`{"content":[{"type":"text","text":...}],"details":...}`；
5. 宿主 UI 消费 `details` 中的平铺任务视图——新实现 details 需同时保留平铺视图。

必须保留的上游故障语义（fail-closed）：

- 恢复失败 → Blocked 锁死，读写全拒，需显式会话重载；不暴露旧分支陈旧状态；
- append 被拒 → 不提交，内存与 nextId 不变；
- append 确认缺失/不可读 → 视为可能已写入，锁死而非重试；
- 宿主调用期间不持有 store 锁；`commit_gate` 串行化恢复+提交；
- 快照全量自包含，恢复只取分支最新一条（`newestFirst, limit:1, filtered:true`）。

## 层级改造的未决决策（动工前先与用户确认）

1. 级联规则：子全完成是否自动置父完成；`toggle` 父节点是否级联子树；
2. `remove` 语义：单节点、子树、还是含子孙整体删除；
3. 层级深度上限（建议 3–4）与同级排序方式（显式 `order` 字段）；
4. 旧平铺快照是否兼容迁移（建议：解析时全部提升为根任务）；
5. 工具名与 customType 定名（如 `todo_tree` / `todo-tree-state`）。

## 验证要求

- 单元测试沿用上游 `MockHost` 模式（见 `poc/rpi-todo/src/lib.rs` 末尾），至少覆盖：
  分支切换不误用缓存、恢复失败锁死与显式重载解锁、append 竞争与确认缺失、no-op 不写快照；
- 层级新增用例：父子挂载、级联完成、深度上限拒绝、remove 子树、ID 稳定性跨恢复；
- 构建验证：`cargo build --release` + `cargo test`；有匹配宿主时跑改造版 `native_todo_smoke.py`。
