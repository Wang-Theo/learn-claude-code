# s01 Agent Loop 学习总结

## 一句话理解
- 一个 `while True` 循环 + 一个 bash 工具 = 最小可运行的 Agent。模型决定要不要调工具，harness 负责执行并把结果喂回去。后面所有章节都在这个循环上叠加机制，循环本身始终不变。

## 核心机制

```
messages = [{"role": "user", "content": query}]
     ↓
while True:
    LLM 调用（system + messages + tools）
     ↓
    stop_reason == "tool_use"?
      是 → 执行工具 → tool_result 追加到 messages → 继续循环
      否 → 退出循环，返回文本
```

## 关键设计
- 循环只看一个信号：`stop_reason == "tool_use"` 继续，否则退出
- s01 只有一个 bash 工具，模型通过拼 shell 命令完成所有操作
- 不到 30 行代码，是最小可运行的 harness 内核
- 真实 CC 的 1729 行 query.ts 核心就是这个 while True，额外的是生产级保护（流式执行、多退出路径、状态追踪等）

---
[← 返回总目录](README.md)
