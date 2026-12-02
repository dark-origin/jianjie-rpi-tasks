# jianjie-rpi-tasks

为 rpi agent 开发**带层级关系的 todo 原生扩展**（Rust cdylib）。参考上游 [pi-rust/rpi-extension 的 rpi-todo](https://github.com/pi-rust/rpi-extension/tree/main/packages/rpi-todo)（会话级平铺 todo），在其机制基础上引入父子任务结构。

## 项目目标

在保留 rpi-todo 全部会话语义（分支快照持久化、fail-closed 故障恢复、稳定 ID）的前提下，把平铺任务列表改造为支持父子层级的任务树：

- 任务可挂父节点（`parent`），同级有稳定顺序（`order`），层级深度设上限；
- 状态机不变：`pending / in_progress / completed`；
- 级联规则待定稿：父完成 ⇄ 子状态、`toggle` 是否级联子树、`remove` 子树语义；
- 工具使用新名称（避免与已安装的 rpi-todo 冲突），持久化使用新 customType；
- 工具结果 `details` 同时输出平铺视图（兼容现有宿主 UI）与层级结构字段。

## 目录结构

```text
.
├── README.md            # 本文件
├── AGENTS.md            # AI 代理工作指引（约束、机制要点、验收标准）
└── poc/
    ├── README.md        # 参考代码说明与阅读路径
    ├── AGENTS.md        # 参考代码目录专属代理指引（只读约束）
    └── rpi-todo/        # 上游 rpi-todo v0.3.6 源码快照（只读，禁止修改）
```

## 上游机制（可直接复用的部分）

以下机制与数据结构正交，新实现照搬即可（详见 `poc/README.md`）：

- 快照持久化：变更先 `AppendEntry` 写全量自包含快照，非空 `entryId` 确认后才提交内存；
- 分支恢复：`GetSessionBranch`（`newestFirst, limit:1, filtered:true`），`SessionStart`/`SessionTree` 预恢复 + 惰性恢复；
- 故障语义：恢复失败/确认不可读 → 锁死（Blocked），禁止隐式重试，需显式会话重载；
- 并发：`commit_gate` 串行化，宿主调用期间不持有 store 锁。

只需替换三个纯函数（`parse_todos` / `state_json` / `candidate`）为树版本，并新增层级语义。

## 构建与验证（规划）

```bash
cargo build --release -p <新扩展包名>
# 冒烟测试参照上游 tests/native_todo_smoke.py 改造
```

上游冒烟测试覆盖：快照写入、no-op 读不写入、重启恢复、分支导航、ID 稳定性、状态与清空——新实现需在此基础上增加层级用例（父子挂载、级联、深度上限、remove 子树）。

## 状态

- [x] 上游源码调研与业务流程梳理
- [x] 参考代码落库（`poc/`，只读）
- [ ] 层级数据结构与级联规则定稿
- [ ] 新扩展实现
- [ ] 宿主 UI 兼容验证（details 平铺视图）
