# s17 Autonomous Agents 学习总结

## 一句话理解
- 队友仍然由 Lead 启动，但不再等 Lead 分配任务。空闲时每 5 秒轮询共享任务看板，自行发现、认领、完成，做完继续找下一个，60 秒无任务自动关机。

## vs s16

| | s16 | s17 |
|------|------|------|
| 启动队友 | Lead spawn | Lead spawn（不变） |
| 分配任务 | Lead 手动发给每个队友 | 队友自己扫看板认领 |
| 干完后 | 退出 | 进 IDLE，继续找活 |
| 生命周期 | WORK → 退出 | WORK → IDLE → WORK → ... → SHUTDOWN |
| 队友工具 | bash/read/write/send/submit_plan | + list_tasks, claim_task, complete_task |
| shutdown | 只在 WORK 阶段 dispatch | IDLE 阶段也直接检查并回复 |

## 三阶段生命周期

```
Lead spawn_teammate("alice")
     ↓
  WORK：inbox → LLM → 工具执行（最多 10 轮 LLM）
     ↓
  IDLE：每 5s 轮询
     ├─ inbox 有普通消息 → 注入 → 回 WORK
     ├─ inbox 有 shutdown_request → SHUTDOWN
     ├─ 看板有未认领任务 → claim → 回 WORK
     └─ 60s 超时（12 次轮询）→ SHUTDOWN
     ↓
  SHUTDOWN：发 summary 给 Lead → 退出
```

- 外层 `while True`：WORK 和 IDLE 交替进行，直到超时或收到关机请求
- 内层 `for _ in range(10)`：WORK 阶段最多 10 轮 LLM 调用，防止无限循环
- shutdown_request 两阶段都能响应：WORK 通过 dispatch 分发；IDLE 由 `idle_poll` 直接处理

## 关键机制

### idle_poll：空闲轮询
- 每 5 秒一次，最多 12 次（60 秒超时）
- 优先级：inbox 消息 > 任务看板
- shutdown_request 在 IDLE 阶段直接处理并回复退出，不等到下轮 WORK
- 超时后自动关机，发 summary 给 Lead

### scan_unclaimed_tasks：自动找活
- 三重过滤：`status == "pending"` + `owner == None` + `can_start`（所有依赖已完成）
- 按文件名排序取第一个可认领的

### claim_task：owner 检查 + 竞争问题
- 自动认领时 `claim_task` 拒绝已有 owner 的任务，防止两个队友认领同一个
- 教学版无文件锁：scan 和 claim 不是原子操作，两个队友可能同时 scan 到同一个任务。`owner` 检查只能拦"先写者赢、后写者被拒"的情况，不能完全防止
- 真实 CC 用 `proper-lockfile` 在文件锁内完成读-改-写

### 身份重注入
- 队友内部的 agent_loop 长期运行后 messages 累积过多，触发自身压缩时，原始角色描述和初始任务会随旧消息被摘要替代
- 每次进 WORK 前检查 `len(messages) <= 3`，太短就重新注入 `"You are '{name}', role: {role}. Continue your work."`
- 教学版未实现队友侧压缩，这是防御性设计预留的接口

### 队友工具集扩展
- s16 队友：bash、read_file、write_file、send_message、submit_plan（5 个）
- s17 新增：list_tasks、claim_task、complete_task（8 个）
- 需要这些工具才能自主扫板子、认领、完成

---
[← 返回总目录](README.md)
