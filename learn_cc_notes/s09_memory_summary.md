# s09 Memory 学习总结

## 一句话理解
- 在 s08 压缩管线之上增加一层不参与压缩、跨会话持久化的记忆系统。索引常驻 SYSTEM，内容按需注入，每轮结束自动提取新记忆，积累到阈值自动整理去重。

## 在总链路中的位置

```
每轮对话：
  SYSTEM ← MEMORY.md 索引导入
     ↓
  load_memories() ← 按需注入相关记忆正文
     ↓
  s08 压缩管线（L3→L1→L2→L4）
     ↓
  LLM 调用
     ↓
  工具执行 / 模型停止
     ↓
  extract_memories() ← 从原始对话提取新记忆（仅当模型停止时）
     ↓
  consolidate_memories() ← 检查是否需要整理（≥10 个文件时触发）
```

## 存储
- 目录结构：
  ```
  .memory/
    MEMORY.md                    ← 索引文件，Markdown 链接列表
    user-preference-tabs.md      ← 单个记忆文件（YAML frontmatter + 正文）
    feedback-no-mock.md
    project-auth-refactor.md
  ```
- 每个记忆一个 `.md` 文件，带 YAML frontmatter（`name` / `description` / `type`）
- `MEMORY.md` 也在 `.memory/` 内，内容是 `- [name](filename.md) — description`，一行一个记忆。重建索引时遍历目录下所有 `.md` 但跳过自身
- 写入新记忆时自动调用 `_rebuild_index()` 重建索引
- 四种记忆类型：`user`（用户偏好）、`feedback`（行为指导）、`project`（项目事实）、`reference`（外部线索）

## 加载（两条路径）
- **路径一**：索引导入 SYSTEM prompt，每轮都带。`build_system()` 读取 `MEMORY.md` 注入，模型始终知道有哪些记忆可用（~100 token/记忆）
- **路径二**：相关记忆正文按需注入。`select_relevant_memories()` 把最近对话 + 记忆目录（name + description）发给 LLM 做 side-query，选出相关文件；`load_memories()` 读取文件内容注入当前 turn，最多 5 条。side-query 失败时降级到关键词匹配
  - 流程：收集最近 3 条用户消息 → 列出所有记忆文件的 name + description → 发给 LLM 选择相关的记忆文件，返回数字索引如 `[0, 2]` → 按索引读对应 `.md` 全文 → 拼到当前 user 消息前面，形成 `<relevant_memories>...全文...</relevant_memories>` 再进压缩管线和 LLM 调用

## 提取
- `extract_memories(messages)` 在每轮模型停止时运行（stop_reason ≠ tool_use）
- 把最近 10 条消息发给 LLM，要求返回 `{name, type, description, body}` 的 JSON 数组
- 先列出已有记忆避免重复，只有确实有新信息时才写文件
- 用户不需要显式说"记住"，散落在正常对话中的偏好也会被提取

## 整理
- `consolidate_memories()` 在记忆文件数 ≥ 10 时触发
- 把全部记忆内容发给 LLM，要求去重、合并、淘汰过时记忆，返回精简后的记忆列表
- 删除所有旧文件，用精简结果重写
- 真实 CC 叫 Dream，有四层门控（时间间隔、扫描节流、会话数、文件锁），教学版简化为文件数阈值

---
[← 返回总目录](README.md)
