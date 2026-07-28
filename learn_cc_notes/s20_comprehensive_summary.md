# s20 Comprehensive Agent 学习总结

## 一句话理解
- 前 19 章的机制全部挂在同一个 `while True` 循环上。循环本身不变，变的是循环周围 harness 的完整度。

## 完整架构流程

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           s20 Comprehensive Agent                            │
│                      机制很多，循环一个。全部挂在 while True 上                 │
└─────────────────────────────────────────────────────────────────────────────┘

 用户输入
   │
   ▼
┌──────────────────────┐
│ ① UserPromptSubmit   │  s04 Hooks：输入验证、上下文注入、审计日志
│    hooks              │
└──────┬───────────────┘
       │
       ▼
┌──────────────────────┐
│ ② 记忆注入            │  s09 Memory：索引导入 SYSTEM + 相关记忆正文按需注入
│    索引 → SYSTEM      │  s07 Skill：技能目录导入 SYSTEM（用到时 load_skill）
│    正文 → user turn   │
└──────┬───────────────┘
       │
       ▼
┌──────────────────────┐
│ ③ cron / background   │  s14 Cron：定时任务到点 → 注入 [Scheduled] prompt
│    通知注入            │  s13 Background：后台任务完成 → 注入 <task_notification>
└──────┬───────────────┘
       │
       ▼
┌──────────────────────┐
│ ④ 上下文压缩           │  s08 Compact：四层管线（L3 大结果落盘 → L1 裁中间 → L2 旧结果占位 → L4 LLM 摘要）
│    compaction          │
└──────┬───────────────┘
       │
       ▼
┌──────────────────────┐
│ ⑤ SYSTEM 组装         │  s10 System Prompt：PROMPT_SECTIONS 按 context 状态拼接
│    prompt assembly     │  s19 MCP：assemble_tool_pool 合并内置 + MCP 工具
│    + 工具池组装         │  s05 TodoWrite：todo_write 工具定义在 TOOLS 中
└──────┬───────────────┘
       │
       ▼
┌──────────────────────┐
│ ⑥ LLM 调用            │  s11 Error Recovery：三层恢复
│    + error recovery    │    · max_tokens → 8K→16K 升级 → 续写
│                        │    · prompt_too_long → reactive compact
│                        │    · 429/529 → 指数退避 + 切换备用模型
└──────┬───────────────┘
       │
       ▼
  stop_reason != tool_use?
       │
   ┌───┴───┐
  是       否
   │        │
   ▼        ▼
┌──────┐  ┌──────────────────────┐
│ Stop │  │ ⑦ PreToolUse hooks    │  s04 Hooks + s03 Permission
│hooks │  │    permission check   │  拦截危险命令、写越界、破坏性 MCP 工具
└──────┘  └──────┬───────────────┘
   │              │
   ▼              ▼
  返回      ┌──────────────────────┐
            │ ⑧ 工具分发            │  s02 Tool Use：TOOL_HANDLERS dispatch
            │                      │  s19 MCP：mcp__server__tool → MCPClient.call_tool
            │                      │  s13 Background：慢操作 → daemon 线程
            │                      │  s06 Subagent：task → spawn_subagent
            │                      │  s15 Teams：spawn_teammate → 启动队友线程
            │                      │  s12 Task：CRUD 五个工具
            │                      │  s18 Worktree：create/remove/keep
            │                      │  s14 Cron：schedule/list/cancel
            │                      │  s16 Protocols：request_shutdown/plan/review
            └──────┬───────────────┘
                   │
                   ▼
            ┌──────────────────────┐
            │ ⑨ PostToolUse hooks   │  s04 Hooks：大输出告警、副作用处理
            └──────┬───────────────┘
                   │
                   ▼
            ┌──────────────────────┐
            │ ⑩ tool_result        │  s02：结果追加到 messages
            │    +                  │  s17 Autonomous：idle_poll 自动认领任务
            │    task_notification  │  s15/16 Lead inbox 注入
            │    + inbox 注入       │
            │    + 记忆提取          │  s09：extract_memories + consolidate
            └──────┬───────────────┘
                   │
                   ▼
              下一轮 while True ──→ 回到 ②
```

## 各模块在循环中的位置速查

| 位置 | 模块 | 章节 | 功能 |
|------|------|------|------|
| 用户输入后 | UserPromptSubmit hooks | s04 | 输入验证、上下文注入 |
| LLM 前 | 记忆注入 | s09 | 索引导入 SYSTEM + 正文按需注入 |
| LLM 前 | 技能目录 | s07 | 技能名 + 描述导入 SYSTEM |
| LLM 前 | cron/background 通知 | s14/s13 | 定时触发 + 后台完成通知注入 |
| LLM 前 | 上下文压缩 | s08 | 四层管线削减体积 |
| LLM 前 | SYSTEM 组装 | s10 | PROMPT_SECTIONS 按需拼接 |
| LLM 前 | 工具池组装 | s19/s02 | 内置 + MCP 动态合并 |
| LLM 调用 | 错误恢复 | s11 | 三条恢复路径 |
| 工具执行前 | PreToolUse + permission | s04/s03 | 危险操作拦截 |
| 工具分发 | 全部 27 个工具 | s02/s05/s06/s12-s19 | dispatch |
| 工具执行时 | 后台 dispatch | s13 | 慢操作 daemon 线程 |
| 工具执行后 | PostToolUse hooks | s04 | 大输出告警、副作用 |
| 返回循环 | tool_result + 通知 + 记忆 | s02/s09/s15/s17 | 结果回 messages |
| 停止时 | Stop hooks | s04 | 统计、审计 |
| 线程级 | Agent Teams | s15/s16/s17 | 队友线程 + 协议 + 自治 |
| 线程级 | cron scheduler | s14 | 独立调度线程 |
| 线程级 | background tasks | s13 | 后台 daemon 线程 |

---
[← 返回总目录](README.md)
