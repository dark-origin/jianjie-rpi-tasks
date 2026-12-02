# AGENTS.md — poc 目录代理指引

本目录是 `rpi-todo`（上游 v0.3.6）的**只读参考快照**，供开发带层级关系的 todo 工具时对照学习。

## 硬性约束

- **禁止修改** `poc/rpi-todo/` 下任何文件；它不是本项目构建目标，不参与编译。
- **禁止**将 `poc/rpi-todo` 加入本仓库 workspace / Cargo.toml 成员。
- 不基于本目录直接改代码出补丁；新实现放到仓库其他目录，引用时注明出处（文件 + 行号区域）。

## 本参考代码的关键事实（已核实）

- 单 crate cdylib，`#![forbid(unsafe_code)]`，仅两个源文件：
  - `src/lib.rs`：数据结构、恢复/持久化、纯函数业务逻辑、工具 schema、全部单元测试；
  - `src/lifecycle.rs`：注册清理钩子、128 个 execute slot、legacy 单例回退。
- 与宿主的全部耦合面：
  - runtime actions：`GetSessionBranch`、`AppendEntry`；
  - 事件：`SessionStart`、`SessionTree`（触发预恢复）；
  - customType 字符串：`todo-state`（宿主只按名过滤，不解析内容）；
  - 工具结果 envelope：`{"content":[{"type":"text","text":...}],"details":...}`。
- 平铺数据结构：`TodoState { todos: Vec<Todo>, next_id: u64 }`，`Todo { id, text, done, in_progress }`；
  序列化为 `status: pending|in_progress|completed`，解析兼容旧 `done`-only 快照。
- 故障语义（新实现必须保留同等级别）：
  - 恢复失败 → `Recovery::Blocked`，读写全部拒绝，直到显式 session 重载；
  - append 被拒 → 不提交，内存与 nextId 不变；
  - append 确认缺失/不可读 → 视为"可能已写入"，锁死而非重试；
  - 宿主调用期间不持有 store 锁；`commit_gate` 串行化恢复+提交。

## 阅读索引

| 主题 | 位置 |
|---|---|
| 行为契约文档 | `rpi-todo/README.md` |
| 数据结构与快照格式 | `src/lib.rs`：`TodoState`/`Todo`/`parse_todos`/`state_json` |
| 恢复与并发流程 | `src/lib.rs`：`Registration::{restore_from_branch, current_state, todo}` |
| action 业务逻辑（纯函数） | `src/lib.rs`：`candidate`、`render`、`result` |
| 工具 schema（含条件必填） | `src/lib.rs`：`tool_schema` |
| 注册与生命周期 | `src/lifecycle.rs` |
| 故障/并发测试范例 | `src/lib.rs` 末尾 `MockHost` 相关测试 |
| 真实宿主冒烟测试 | `tests/native_todo_smoke.py` |

## 改造为层级 todo 时

- 机制层（恢复、快照、门控、append 确认、事件惰性恢复）与数据结构正交，可整体复用；
- 只需替换 `parse_todos`/`state_json`/`candidate` 三个纯函数并新增层级语义
  （parent 指针 + 同级 order、深度上限、级联完成规则、remove 子树语义）；
- 新实现使用新工具名与新 customType，避免与已安装的 rpi-todo 冲突；
- details 建议同时输出平铺视图（兼容现有宿主 UI）与层级结构字段；
- 测试照搬 `MockHost` 模式，重点覆盖：分支切换不误用缓存、恢复失败锁死、append 竞争序列化。
