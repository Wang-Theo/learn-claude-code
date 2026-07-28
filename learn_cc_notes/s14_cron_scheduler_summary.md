# s14 Cron Scheduler 学习总结

## 一句话理解
- 独立的 daemon 调度线程每秒轮询 cron 表达式，时间匹配时把任务推入队列；Queue Processor 在 Agent 空闲时代为交付，启动一轮 agent_loop 执行。调度与执行通过队列解耦。

## 四层模型

```
Scheduler（daemon 线程）→ cron_queue → Queue Processor → Consumer（agent_loop）
    每秒检查时间              解耦缓冲       空闲时交付           消费并注入 messages
```

- **Scheduler**：独立 daemon 线程，每秒轮询，`cron_matches()` 判断是否触发
- **Queue**：`cron_queue: list[CronJob]`，调度线程写入，queue processor 读取
- **Queue Processor**：检查队列非空 + Agent 空闲（`agent_lock`），拉起 `agent_loop`
- **Consumer**：`agent_loop` 从队列取出 job，拼接 `[Scheduled] {prompt}` 注入 messages

## CronJob 数据结构
- `id`、`cron`（五段式：分 时 日 月 星期）、`prompt`（触发时注入 Agent 的消息）、`recurring`（周期/一次性）、`durable`（持久化/会话级）
- Durable：写入 `.scheduled_tasks.json`，重启后自动恢复。前提：调度器在进程内跑，进程关调度也停，不是系统级 crontab
- Session-only：只在内存，关闭即丢

## 关键机制

### 防重复触发：minute_marker
- 用 `"YYYY-MM-DD HH:MM"` 格式记录每个 job 最近一次触发的分钟
- 同一分钟内多次匹配不重复入队，同时不会跨天跳过

### 单 job 异常隔离
- `try/except` 包裹单个 job 的匹配逻辑，一个坏 job 不拖垮整个调度线程

### 校验前置
- `schedule_job` 注册前校验 cron 表达式合法性，非法直接拒绝。从磁盘加载 durable job 时跳过非法表达式，防止启动崩溃

### DOM/DOW 匹配语义
- 日（DOM）和星期（DOW）同时被约束时，任一匹配即触发（OR 语义）

## 三个 Agent 工具
- `schedule_cron`：注册定时任务，指定 cron 表达式 + prompt + recurring + durable
- `list_crons`：列出所有已注册的定时任务
- `cancel_cron`：取消指定任务，durable 任务同时从磁盘删除

---
[← 返回总目录](README.md)
