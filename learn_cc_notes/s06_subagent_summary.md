# s06 Subagent 学习总结

## 一句话理解
- `task` 是一个 agent tool，主 Agent 调用它时，harness 内部启动一个拥有全新消息列表的临时 Agent 实例（spawn），独立完成子任务后只回传文本结论，中间对话全部丢弃。

## Spawn 机制
- `spawn_subagent(description)` 不是 fork 进程，是在函数内部跑一个完整的 agent loop：
  - 全新 `messages[]`，以 `description` 作为第一条 user message
  - 独立的 `SUB_SYSTEM` prompt："完成交给你的任务，返回简洁摘要，不要进一步委派"
  - 最多 30 轮（安全限制，防止无限循环）
  - 只返回最后一条 assistant 消息的文本内容，中间过程全部丢弃
- 主 Agent 看到的结果只是一段文本摘要，对主对话的上下文占用极低

## 四个关键设计决策
| 决策 | 做法 | 原因 |
|------|------|------|
| 上下文隔离 | 全新 `messages[]` | 子 Agent 的中间过程不污染主对话 |
| 只回传结论 | `extract_text(last_message)` | 不回传整个对话历史，节省主上下文 |
| 禁止递归 | 子 Agent 工具集无 `task` | 防止子生孙，无限嵌套 |
| 安全不跳过 | 子 Agent 也走 PreToolUse hook | 上下文隔离不等于权限隔离 |

## 子 Agent 的约束
- 工具集受限：bash / read / write / edit / glob，没有 `task`，没有 `todo_write`
- 独立的 System Prompt：`SUB_SYSTEM` 明确要求不要委派
- 30 轮安全上限：防死循环，超限则提取最后一段文本或返回 fallback 提示
- 即时生成，无需预配置：子 Agent 用同一套固定配置（SYSTEM + TOOLS），唯一的变量是主 Agent 传入的 `description`。不需要提前为不同任务类型定义不同子 Agent

## 工具集差异的设计逻辑
- 主 Agent 比子 Agent 多两个工具：`todo_write`（规划）和 `task`（委派）
- bash + 文件操作已覆盖所有执行层面操作，所以子 Agent 能完成被委派的任何具体任务
- 差异反映分工：**主 Agent 负责"想"（规划、拆解、委派），子 Agent 负责"做"（执行、报告）**
- 把工具配给谁的原则：全局感知类工具放主 Agent（帮它做决策），业务执行类工具可以放子 Agent（帮它干活，且中间过程不占主上下文）

## 与普通工具的本质区别
- bash / read_file 等工具：同步执行 → 返回原始输出 → 结束
- `task` 工具：启动一个内部 agent loop → 子 Agent 可以多轮调用其他工具 → 整理成摘要 → 结束
- `task` 是唯一一个"工具内部跑了一个完整 agent"的工具

## 真实 Claude Code 的三种执行模式（教学版只讲了一种）
| 模式 | 上下文 | 用途 |
|------|--------|------|
| Normal Subagent | 全新 messages[] | 教学版采用，概念最清晰 |
| Fork Subagent | 通过 buildForkedMessages() 构造 cache-friendly 前缀 | 共享 prompt cache，父子前缀一致以命中 API 缓存 |
| General-Purpose | 同 Normal | fork gate 关闭时的默认路径 |

此外真实 CC 还支持异步子 Agent（`run_in_background: true`，父不等待立即继续），教学版留给 s13。

---
[← 返回总目录](README.md)

---
