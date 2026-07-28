# s08 Context Compact 学习总结

## 一句话理解
- 上下文窗口有限，不能暴力截断。每轮 LLM 调用前固定跑三层 0-API 预处理器削减体积，仍超阈值才触发 LLM 全量摘要；API 实际报错时走应急压缩。核心原则：便宜的先跑，贵的后跑。

## 四层压缩管线（执行顺序固定：L3 → L1 → L2 → L4）

| 层 | 触发方式 | API 调用 | 做什么 |
|----|---------|---------|--------|
| L3 大结果落盘 | 每轮自动 | 0 | 最后一条 user 消息里 tool_result 总大小 > 200KB → 按大小降序，逐个落盘到 `.task_outputs/`，上下文只留前 2000 字符预览 |
| L1 裁减中间 | 每轮自动 | 0 | 消息数 > 50 → 保留头 3 条 + 尾 47 条，中间裁掉。切口处保护 tool_use/tool_result 配对不被拆散 |
| L2 旧结果占位 | 每轮自动 | 0 | 只保留最近 3 条 tool_result 完整内容，更旧的替换为 `[Earlier tool result compacted. Re-run if needed.]` |
| L4 LLM 摘要 | token > 50K 阈值 | 1 | 保存完整 transcript → 调 LLM 总结 → 旧消息全替换为一条 `[Compacted]` 摘要，整个 messages 只剩这一条。连续失败 3 次熔断 |

## 两种应急触发
- **token 超阈值**：L1-L3 跑完后 `estimate_size(messages) > 50000` → 触发 L4，1 次 API 调用
- **API 报 prompt_too_long**：L1-L4 全跑了还是太长 → `reactive_compact`：LLM 摘要前部对话 + 保留尾部 5 条消息。只重试 1 次

## 模型主动触发
- `compact` 是一个可选工具，模型可在对话中主动调用，触发 L4 全量摘要

## 各层触发条件与数据命运

| 层 | 触发条件 | 没触发时 | 触发后数据是否持久化 |
|----|---------|---------|-------------------|
| L3 | 最后一轮 tool_result 总计 > 200KB | 不写磁盘 | 大结果落盘到 `.task_outputs/` |
| L1 | 消息数 > 50 | 不做任何操作 | 不落盘，中间消息直接丢弃 |
| L2 | tool_result 总数 > 3 | 不做任何操作 | 不落盘，旧结果替换为占位符 |
| L4 | 总量 > 50K 字符 | 不做任何操作 | transcript 写入 `.transcripts/`（但此时 messages 已被 L1 裁过，裁掉的内容不在 transcript 里） |

- 大部分轮次不触发任何落盘（正常工具结果几 KB、短对话不超阈值）
- **模型实际看到的永远是头 3 + 尾 47 条消息**：L4 压缩后的摘要在 messages 里也只算一条，同样遵守 L1 的 50 条上限

### L3 大结果落盘
- 超大 tool_result 写入 `.task_outputs/tool-results/toolu_xxx.txt`，上下文中替换为 `<persisted-output>` 标记 + 文件路径 + 前 2000 字符预览
- 不回读也不自动恢复——落盘只是为了腾位置
- 模型看到路径后可用 `read_file` 读回完整内容，不需要专门建新工具
- L2 在 L3 之后运行，如果落盘过的结果不在"最近 3 条"内，会被替换为 `[Earlier tool result compacted...]` 占位符，连路径都消失
- **落盘文件最终变死文件**：带路径的消息几轮后被 L2 覆盖为占位符，路径引用丢失，磁盘文件成孤儿
- L3 用 `tool_use_id` 作文件名，每次不同，不会覆盖

### L4 LLM 全量摘要
- 先保存完整 transcript 到 `.transcripts/transcript_{timestamp}.jsonl`，用时间戳作文件名，不会覆盖
- 调 LLM 将对话历史总结为一段文本（保留当前目标、关键发现、已改文件、剩余工作、用户约束）
- 旧 messages 全量替换为一条 `[Compacted]` 摘要消息，原来 160 条只剩 1 条
- 连续失败 3 次熔断，防止死循环浪费 API
- **中间没有大 tool_result 的小消息全部丢失**：L1 裁掉的中间对话既不落盘也不在 L4 transcript 里

---
[← 返回总目录](README.md)
