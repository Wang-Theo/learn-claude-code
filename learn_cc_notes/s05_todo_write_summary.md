# s05 TodoWrite 学习总结

## 一句话理解
- `todo_write` 是一个元工具（meta-tool）：不操作文件，只维护任务状态列表，把模型"心里想的计划"显式记录下来。模型自主决定何时调用，每次全量提交完整列表；harness 不干预调用时机，但会盯着——太久没更新就塞一条提醒催它。

## 工作机制
- **非自动运行**：模型自主决定何时调用 `todo_write`，harness 不强制。和 bash、read_file 地位完全平等
- **全量替换**：每次调用覆盖整个 `CURRENT_TODOS` 列表，不是增量更新。模型必须每次传完整列表
- **三种状态**：`pending` → `in_progress` → `completed`，模型自己维护状态流转
- **Nag Reminder**：连续 3 轮 LLM 调用没调 `todo_write` → 注入 `<reminder>Update your todos.</reminder>` 到对话中，催促模型更新计划
  - 计数器：每次 LLM 调用后 `rounds_since_todo += 1`，调了 `todo_write` 则归零
  - 教学版机制，真实 CC 无固定"3轮"逻辑

## 容错处理
- 模型可能传 JSON 字符串而非数组，`_normalize_todos` 做 `json.loads` + `ast.literal_eval` 两层兜底
- 逐项校验 `content` 和 `status` 字段，不合法则拒绝并返回错误信息
- 给模型写工具，容错是必须的

## 设计洞见
- `todo_write` 不读文件、不跑命令、不写磁盘。它增加的是**规划能力**，不是执行能力
- 不是所有工具都用来"做事"，有的工具用来帮模型思考
- 长任务中对话上下文会被工具结果逐渐稀释，TODO 列表帮助模型保持目标不偏航

## SYSTEM Prompt 变更
- s04：通用提示
- s05：加入 `"Before starting any multi-step task, use todo_write to plan your steps. Update status as you go."`
- 工具摆在那，prompt 不引导，模型不会主动用

## V1 vs V2（真实 Claude Code）
| | 教学版 V1 (s05) | 真实 CC V2 (s12) |
|---|---|---|
| 存储 | 内存，退出即丢 | 文件持久化 |
| 结构 | 平铺列表 | 带 `blockedBy` 依赖图 |
| 并发 | 无锁 | proper-lockfile |
| 工具数 | 1 个 | 4 个（Create/Get/Update/List）|

---
[← 返回总目录](README.md)
