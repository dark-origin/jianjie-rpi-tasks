# poc：rpi-todo 参考代码

本目录存放从 [pi-rust/rpi-extension](https://github.com/pi-rust/rpi-extension/tree/main/packages/rpi-todo) 下载的 `rpi-todo` 扩展源码（v0.3.6），作为本项目开发**带层级关系 todo 工具**的参考实现。

> ⚠️ **只读参考代码**：本目录内容为上游快照，禁止修改、构建或直接集成。所有新代码应放在仓库其他位置。

## 上游 rpi-todo 简介

rpi-todo 是 rpi Rust agent 的**会话级 todo 原生扩展**（cdylib）：

- 工具名 `todo`，提供 `list / add / update / toggle / clear` 五个 action；
- 任务 ID 零起始、稳定，不随删除/恢复变化；
- 数据结构为**平铺列表**：`Vec<Todo>`（`id/text/done/in_progress`）+ `nextId`；
- 持久化：每次成功变更向会话分支追加一条全量自包含快照（customType `todo-state`）；
- 恢复：读取分支最新一条快照（`newestFirst, limit:1`，要求 `filtered:true`）；
- 故障语义 fail-closed：恢复失败或 append 确认不可读时锁死，需显式会话重载。

详细行为见 `poc/rpi-todo/README.md`（上游原文）。

## 目录结构

```text
poc/
├── README.md            # 本文件
├── AGENTS.md            # 阅读本参考代码的 AI 代理指引
└── rpi-todo/            # 上游源码快照（只读）
    ├── Cargo.toml       # 包定义（name = rpi-todo, version 0.3.6）
    ├── CHANGELOG.md     # 上游变更日志
    ├── README.md        # 上游行为契约文档
    ├── src/
    │   ├── lib.rs       # 核心实现（约 1200 行，含单元测试）
    │   ├── lifecycle.rs # 注册生命周期与 slot 管理
    │   └── tests/shared.rs
    └── tests/
        └── native_todo_smoke.py  # 真实宿主回归脚本
```

## 阅读路径（按顺序）

1. `rpi-todo/README.md` — 行为契约与工具 schema 语义；
2. `rpi-todo/src/lib.rs` 前半部分（`TodoState`/`Todo`/`parse_todos`/`state_json`）— 数据结构与快照格式；
3. `Registration::restore_from_branch` / `current_state` / `todo` — 恢复、并发与持久化流程；
4. `candidate` / `render` / `result` — 纯函数业务逻辑与渲染；
5. `src/lifecycle.rs` — 插件注册、slot 复用与清理钩子；
6. `lib.rs` 末尾 `mod tests`（`MockHost`）— 故障语义与并发用例，新实现应复用这套测试思路。

## 层级 todo 改造要点（本项目目标）

- 现结构无 `parent_id`/层级；改造建议扁平存储 + parent 指针 + 同级 `order`；
- details 建议保留平铺 `todos` 视图（兼容宿主 UI），层级结构放独立字段；
- customType 建议换新名（如 `todo-tree-state`）避免与已安装的 rpi-todo 冲突；
- `restore_from_branch`、`commit_gate`、append 确认、事件惰性恢复等机制与数据结构正交，可整体照搬；
- 必须先定义：层级深度上限、子任务级联完成规则、`remove` 子树语义。
