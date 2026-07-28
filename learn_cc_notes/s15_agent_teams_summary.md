# s15 Agent Teams 学习总结

## 一句话理解
- 一个 Lead Agent 通过 `spawn_teammate` 工具启动多个队友 Agent，每个跑在独立 daemon 线程里并行工作。队友通过文件收件箱异步通信、通过磁盘上的 task 系统共享任务状态，最终结果汇入 Lead 对话。

## vs s06 子 Agent

| | s06 子 Agent | s15 队友 |
|---|---|---|
| 生命周期 | 一次性，用完销毁 | 多轮持续运行（教学版 10 轮） |
| 通信 | 只回传结论 | 随时通过收件箱双向通信 |
| 上下文 | 完全隔离 | 通过消息共享信息 |
| 数量 | 主 + 临时子 Agent | Lead + 多个并行队友 |
| 共享资源 | 无 | task 系统（`.tasks/`）+ 工作目录文件 |

## 整体架构

```
Lead 主线程                     Alice 线程                    Bob 线程
  system prompt                 system prompt                 system prompt
  (identity + 全套工具)          (role-specific)               (role-specific)
       │                            │                            │
  agent_loop                   自己的 agent_loop             自己的 agent_loop
    ├─ LLM 调用                 ├─ LLM 调用                  ├─ LLM 调用
    ├─ 工具 dispatch             ├─ 读 inbox                   ├─ 读 inbox
    │  ├─ spawn_teammate        ├─ bash/read/write            ├─ bash/read/write
    │  ├─ send_message           │  send_message               │  send_message
    │  ├─ check_inbox           ├─ 写文件到工作目录            ├─ 读工作目录文件
    │  ├─ task 工具（共享）       ├─ claim_task（共享）          ├─ complete_task（共享）
    │  └─ bash/read/write       │                            │
    └─ 查 inbox → 注入 history   └─ 完成 → send 到 Lead        └─ 完成 → send 到 Lead

共享层：
  .tasks/         ← 所有 Agent 共享的任务状态
  .mailboxes/     ← 文件收件箱（通信）
  工作目录文件     ← bash/write 产物，所有 Agent 可见
```

## 工作原理

### 1. Lead 启动队友
- Lead 调用 `spawn_teammate(name, role, prompt)` 工具
- 为队友分配独立的 system prompt（`"You are '{name}', a {role}"`）+ 独立 messages 列表
- `threading.Thread(target=run, daemon=True).start()` 启动队友线程
- 队友工具集：bash、read_file、write_file、send_message（简化集，但通过 handler 可操作共享的 task 系统）

### 2. 队友独立运行
- 在自己的线程内跑自己的 agent_loop（教学版限 10 轮）
- 每轮开始先查收件箱，有消息注入 messages
- 可读写工作目录文件（产物对所有 Agent 可见）
- 真 实 CC 队友用 idle loop：跑完一轮后发 `idle_notification`，等待 inbox 消息或 `shutdown_request`

### 3. 通信：文件收件箱 MessageBus
- 每个 Agent 在 `.mailboxes/` 下有 `{name}.jsonl` 收件箱
- 发消息 = 往对方文件追加一行 JSON；读消息 = 读文件 + 删除（消费式）
- Lead 每轮主循环末尾查收件箱，注入 history；队友每轮内部循环开始时查收件箱
- 队友完成后自动 `BUS.send(name, "lead", summary)` 汇报结果

### 4. 协作：通过磁盘共享
- **Task 系统共享**：所有 Agent 的 handler 指向同一份 `.tasks/` 目录和 create/claim/complete 函数，Alice 创建的任务 Bob 可以 claim
- **文件产物共享**：Alice 的 write_file 写入的代码，Bob 可以用 read_file 读到
- cron 和后台任务各 Agent 独立运行

## Lead 的三个团队工具
- `spawn_teammate(name, role, prompt)`：启动队友线程
- `send_message(to, content)`：向指定 Agent 发消息
- `check_inbox`：查看自己的收件箱
- 三个工具和 bash、read_file 同样注册在 `TOOLS` 列表和 `TOOL_HANDLERS` 字典中，走同一条 dispatch 路径。Lead 模型自主决定何时调用，harness 不强制

## 真实 CC 的设计差异
- 收件箱路径 `~/.claude/teams/{team}/inboxes/{agentName}.json`，用 `proper-lockfile` 防并发写
- 15 种结构化消息类型（idle_notification、permission_request、permission_response、plan_approval_request 等）
- 权限冒泡：队友遇审批 → 发 permission_request 到 Lead → Lead 的 useInboxPoller（每 1s）检测 → 用户审批 → 回复 permission_response → 队友的 useSwarmPermissionPoller（每 500ms）收到
- 教学版仅实现 plain text 通信，省略权限冒泡和结构化消息

---
[← 返回总目录](README.md)
