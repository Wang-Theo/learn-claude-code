# s10 System Prompt 学习总结

## 一句话理解
- System prompt 不再是一行硬编码字符串，而是按主题拆成独立 section，运行时根据真实状态按需拼接。

## 分段定义
- `PROMPT_SECTIONS` 是一个字典，key 是主题名，value 是该段的 prompt 文本
- 教学版四个 section：`identity`（角色定义）、`tools`（工具列表）、`workspace`（工作目录）、`memory`（记忆内容）
- 实际可扩展加入 `skills` section，将 s07 的技能目录 `list_skills()` 作为一段拼入，与其他 section 独立维护
- 每个 section 独立维护，修改一段不影响其他段

## 按需拼接
- `assemble_system_prompt(context)` 根据 context 的真实状态决定加载哪些 section
- identity、tools、workspace 始终加载
- memory 只在 `.memory/MEMORY.md` 文件存在且有内容时才拼入
- 判断依据是真实状态（文件是否存在、工具是否注册），不分析对话内容、不靠关键词

## 缓存机制
- `get_system_prompt(context)` 在拼接前先检查缓存
- cache key = `json.dumps(context, sort_keys=True)` —— 把 context 字典序列化为确定性字符串
- 当前 context 字符串与上次完全一致 → 命中缓存，跳过拼接；任一字段变化 → 失效，重新拼接
- 用 `json.dumps` 而非 Python `hash()`：`hash()` 有进程随机化且不支持嵌套 dict；`json.dumps` 是确定性输出
- 缓存只省字符串拼接开销，不是 API prompt cache

## 核心架构价值（比缓存重要）
- **解耦**：换项目只改 identity，加工具只改 tools，互不影响
- **自动化**：memory 文件有了就自动带进 prompt，删了就自动消失，不需要手动改 SYSTEM 字符串
- **可扩展**：加新 section（如 skills 目录）只需在 `PROMPT_SECTIONS` 加一条 + `assemble_system_prompt` 加一行条件判断

---
[← 返回总目录](README.md)
