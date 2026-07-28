# s07 Skill Loading 学习总结

## 一句话理解
- 技能内容通过 `load_skill` 工具的 tool_result 注入 messages 历史，而非塞进 SYSTEM prompt。SYSTEM 只携带技能目录（名称 + 一句话描述），实现"菜单永远在线，菜品按需端上"。

## 两级加载设计
| 层 | 位置 | 内容量 | 时机 | 每轮都带？ |
|---|---|---|---|---|
| 目录 | SYSTEM prompt | ~100 tokens/skill | 启动时注入 | 是 |
| 正文 | messages（tool_result） | ~2000 tokens/skill | 模型调用 load_skill 时 | 否，用到才进上下文 |

## 启动时扫码
- `_scan_skills()` 在模块加载时运行一次，遍历 `skills/` 目录，每个子目录一个技能
- 读取子目录下的 `SKILL.md`，解析 YAML frontmatter 提取 `name` 和 `description`，正文部分作为完整技能内容
- 注册方式：`SKILL_REGISTRY[name] = {"name": name, "description": desc, "content": raw}` —— 以技能名称作 key，元数据和全文作 value
- `build_system()` 遍历注册表，调用 `list_skills()` 生成目录文本（`- **name**: description` 格式），拼入 SYSTEM prompt
- `load_skill(name)` 通过注册表 key 查找技能全文，不走文件路径，无路径遍历风险

## 运行时按需加载
- `load_skill(name)` 是一个标准 agent tool，注册方式和 bash/task 完全一致
- 模型在 SYSTEM 里看到目录列表，判断需要某技能时调用 `load_skill("code-review")`
- harness 从 `SKILL_REGISTRY` 取出完整 SKILL.md 内容，作为 tool_result 返回
- 下一轮 LLM 调用时，完整技能内容已在 messages 历史中

## 为什么不塞 SYSTEM prompt
- SYSTEM prompt 每轮 LLM 调用都携带，塞入所有技能文档会浪费大量 token
- 改 CSS 时不需要 SQL 规范，修 bug 时不需要 PDF 处理指南
- messages 历史中的技能内容随着对话推进可能被后续压缩/截断，而 SYSTEM 内容无法动态移除

---
[← 返回总目录](README.md)
