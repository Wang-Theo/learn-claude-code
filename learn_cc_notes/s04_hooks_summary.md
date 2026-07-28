# s04 Hooks 学习总结

## 一句话理解
- Hook 是 agent loop 上的固定扩展点：循环定义"何时触发"，注册表决定"触发什么"
- 格言：挂在循环上，不写进循环里

## Hook 系统怎么搭（三步）

**第一步：建注册表。** 一个字典，key 是固定的事件名，value 是空列表，等着装回调函数。
```
HOOKS = {"UserPromptSubmit": [], "PreToolUse": [], "PostToolUse": [], "Stop": []}
```

**第二步：写两个工具函数。**
- `register_hook(event, callback)` — 往对应事件的列表里追加回调。只管"挂上去"。
- `trigger_hooks(event, *args)` — 遍历该事件的回调列表，逐个调用。只管"跑一遍"。

**第三步：在 agent_loop 的固定位置插入 trigger_hooks 调用。** 四个位置：
- 用户输入之后、进 LLM 之前 → `trigger_hooks("UserPromptSubmit", query)`
- LLM 返回 tool_use、执行工具之前 → `trigger_hooks("PreToolUse", block)`
- 工具执行完之后 → `trigger_hooks("PostToolUse", block, output)`
- 循环要退出时 → `trigger_hooks("Stop", messages)`

三步做完，Hook 系统就搭好了。之后要加任何扩展行为，只需：
1. 写一个回调函数
2. 调用 `register_hook("某个事件", 你的回调)`

不用再碰 agent_loop。

---

## 四个固定事件节点
- **UserPromptSubmit**：用户输入后、进 LLM 前 → 输入验证、上下文注入（生产环境可修改用户输入）
- **PreToolUse**：工具执行前 → 权限审查、日志
- **PostToolUse**：工具执行后 → 输出检查、副作用（auto git add 等）
- **Stop**：循环即将退出时 → 收尾统计、完整性检查、可强制续跑

## 注册与触发
- 注册表：`HOOKS = {"事件名": [回调列表]}`，事件名固定，值是可追加的回调列表
- 注册：`register_hook(event, callback)` 往对应事件追加回调
- 触发：`trigger_hooks(event, *args)` 遍历该事件下所有回调，按注册顺序依次执行
- 同一事件下注册的每个回调都会调用（除非前面的返回非 None 触发短路）

## 阻断语义
- `trigger_hooks` 按注册顺序遍历回调，每个回调的返回值决定后续行为：
  - 返回 `None` → 继续执行下一个回调
  - 返回非 `None` → 立即停止遍历（短路），将该值返回给调用方
- 调用方拿到返回值后的处理，四个事件各不相同：
  - **PreToolUse**：非 None → 本次工具调用被跳过，返回值作为错误信息返回给模型
  - **Stop**：非 None → 循环不退出，返回值作为一条新的 user message 注入，模型被迫继续工作
  - **PostToolUse**：忽略返回值，回调返回什么都不影响流程
  - **UserPromptSubmit**：忽略返回值，回调返回什么都不影响流程

## 分事件挂载
- 不要把所有逻辑塞给同一个事件
- 审查类挂 PreToolUse，日志类挂 PostToolUse，各司其职
- 同一事件内需要精细化控制：回调内部自带条件判断（如只审查 bash），或注册时带过滤器（教学版未实现）

## Stop Hook 如何检测产物不完整（三层递进）
- 第一层：不做检测，信任模型（s04 教学版只打统计）
- 第二层：对比 `todo_write` 声明的计划，检查是否有 pending/in_progress 任务（结合 s05）
- 第三层：直接检查文件系统 — 产物是否存在、是否为空、测试是否通过

---
[← 返回总目录](README.md)
