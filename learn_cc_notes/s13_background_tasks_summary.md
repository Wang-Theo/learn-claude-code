# s13 Background Tasks 学习总结

## 一句话理解
- 慢操作扔到 daemon 线程异步执行，Agent 不干等继续跑循环，后台完成后以通知形式注入对话。`run_in_background` 参数与工具类型无关，理论上任何慢操作（bash 安装、读大文件、调远程 API 等）都可以后台执行。教学版启发式只写了 bash 作为示例。

## 方案流程（示例：bash 慢命令）

```
LLM 调 bash("npm install", run_in_background=true)       ← 任何工具都可以加这个参数
     ↓
should_run_background() → True
     ↓
start_background_task() → 起 daemon 线程跑命令
     ↓                     返回占位 tool_result: "[Background task bg_0001 started]"
Agent 继续下一轮 LLM 调用（不等）
     ↓
后台线程完成 → 写入 background_results
     ↓
下一轮循环 collect_background_results() 扫描
     ↓
找到 bg_0001 完成 → 格式化为 <task_notification>
     ↓
与当前轮 tool_result 合并为一条 user 消息 → LLM 看到通知
```

## 工作原理：同步 vs 后台

| | 同步 (s12) | 后台 (s13) |
|---|---|---|
| 慢操作 | Agent 干等 | daemon 线程执行 |
| Agent 空闲 | 是 | 否，继续处理 |
| 工具结果 | 立即返回 | 先回占位，完成后注入通知 |
| 通知格式 | — | `<task_notification>`（不复用原始 tool_use_id） |

## 关键函数

### should_run_background
- 双路径判断，与工具类型无关：
  - 模型显式传 `run_in_background=true` → 直接后台（任何工具都支持）
  - 模型没指定 → 启发式兜底：教学版只对 bash 做了关键词匹配（`install`/`build` 等），真实场景可扩展到任何工具
- 都不满足 → 同步执行

### start_background_task
- 分配唯一 `bg_id`，在 `background_tasks` 字典里记录状态为 `running`
- 把工具执行包装为 `worker()` 函数，扔到 `threading.Thread(daemon=True)` 里跑
- 立即返回占位 tool_result：`"[Background task bg_0001 started]"`
- daemon 线程：主进程退出时线程自动终止

### collect_background_results
- 在 agent_loop 的 `while True` 主循环中每轮末尾调用，不是单独起轮询线程
- 扫描 `background_tasks` 字典中 `status == "completed"` 的条目
- 取出结果，格式化为 `<task_notification>` 注入当前轮 user 消息
- 通知与当前轮 tool_result 合并为同一条 user 消息，LLM 一次性看到通知 + 新结果
- 通知不复用原始 `tool_use_id`：原始 tool call 已用占位回复，Messages API 要求一对一

## 教学版简化
- 后台任务状态：
  - 教学版：`background_tasks: dict` + `background_results: dict`，存在进程内存，进程退出即丢
  - 真实 CC：各工具有各自的后台状态管理。以 bash 为例，`LocalShellTaskState` 把输出重定向到磁盘文件，中途可 `tail` 查看已有输出，主循环重启后状态不丢，可随时 `kill` 后台进程。`LocalShellTaskState` 是 Shell 专用，不代表 CC 只有 bash 能后台运行
- 通知收集方式：
  - 教学版：主循环每轮末尾调 `collect_background_results()` 扫一遍
  - 真实 CC：`messageQueueManager`，后台线程完成后主动把通知推入消息队列，下一次 user turn 构造时自动附带，主循环不需要主动轮询

## 与 s12 Task System 的关系
- 两层不同的事，可以共存：
  - s12 管**任务状态**：谁在做什么、做到哪了、依赖满足了吗（`.tasks/{id}.json`）
  - s13 管**执行方式**：这个工具调用是同步等还是丢后台线程跑
- 组合使用：Agent 用 `claim_task` 认领任务 → 其中的慢操作用 `run_in_background=true` 后台跑 → Agent 不干等去干别的 → 后台完成注入通知 → `complete_task` 标记完成

## 后台执行如何实现
- 工具 schema 里多一个 `run_in_background: boolean` 可选参数，不限于 bash，任何工具都可以加。模型不感知实现
- harness 在 agent loop 里检查该字段分叉：
  - `false`（默认）→ 同步路径：直接调 handler，结果立即返回
  - `true` → 后台路径：`Thread.start()` 跑 worker，先回占位 tool_result
- 模型只管声明意图（这个操作慢不慢），不管线程怎么起

---
[← 返回总目录](README.md)
