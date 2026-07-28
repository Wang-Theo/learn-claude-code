# s12 Task System 学习总结

## 一句话理解
- TodoWrite 的持久化升级版：每个任务一个 JSON 文件，通过 `blockedBy` 列表构成有向无环图（DAG），五个独立工具分管创建/查看/认领/完成，跨会话可恢复，支持多 Agent 协作。

## 在总链路中的位置

```
用户请求
  ↓
SYSTEM prompt（含 task 工具描述）
  ↓
LLM 调用
  ↓
工具 dispatch → create_task / list_tasks / get_task / claim_task / complete_task
  ↓              ↕ 读写 .tasks/{id}.json
工具结果返回
  ↓
下一轮 LLM
```

## 工作原理：JSON 文件 DAG

- 每个任务是一个 `Task` 数据类：`id`、`subject`、`description`、`status`、`owner`、`blockedBy`
- 持久化到 `.tasks/task_{timestamp}_{random}.json`，每个文件一个任务
- `blockedBy` 字段记录依赖的任务 ID 列表，构成 DAG：
  ```
  schema ──→ endpoints ──→ tests
     └─────→ docs
  ```
- `owner` 字段记录认领者，多 Agent 场景下防止重复认领

### 状态机：两个动作，三个状态

```
pending ──claim──→ in_progress ──complete──→ completed
```

`claim` / `complete` 是动作，`pending` / `in_progress` / `completed` 是状态：

- **claim_task**: `pending → in_progress`。设置 owner，开始工作。
- **complete_task**: `in_progress → completed`。把任务标记为完成，并解锁下游。

## 五个工具

| 工具 | 功能 |
|------|------|
| `create_task` | 创建任务，指定 `subject`、`description`、`blockedBy`，自动生成 ID 并写入 JSON 文件，状态初始为 `pending` |
| `list_tasks` | 列出所有任务的一行摘要（id + subject + status + owner） |
| `get_task` | 返回单个任务的完整 JSON（含 description 和 blockedBy 详情），跨会话恢复时用 |
| `claim_task` | 认领任务：检查 `can_start`（所有 blockedBy 都是 completed）→ 检查 status 必须是 pending → 设置 owner + 状态改为 in_progress。依赖未完成或已被认领则拒绝 |
| `complete_task` | 完成任务：状态改为 completed → 扫描全部 pending 任务，找出 blockedBy 刚被满足的（下游刚解锁），返回解锁列表给 Agent |

- `can_start` 不是工具，是 `claim_task` 内部调用的依赖检查函数
- `complete_task` 完成后自动报告解锁的下游任务

## 教学版省略
- 无 DAG 环检测（只检查 blockedBy，不验证图中是否有环）
- 无 release 回退路径（真实 CC 中若 agent 终止或 shutdown，清除 owner 并将 status 重置为 pending）
- ID 用 `timestamp + random` 生成（真实 CC 用顺序 ID + highwatermark 防止 ID 重用）
- 无文件锁并发控制（真实 CC 用 proper-lockfile）

---
[← 返回总目录](README.md)
