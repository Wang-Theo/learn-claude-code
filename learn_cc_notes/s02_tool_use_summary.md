# s02 Tool Use 学习总结

## 一句话理解
- 加一个工具只需两步：在 TOOLS 数组加一条定义 + 在 TOOL_HANDLERS 字典加一行映射。循环不变，模型自主决定调哪个。

## 核心机制

```
s01: 只有 bash
     run_bash(command)       ← 硬编码，直接调用

s02: 5 个工具，查表分发
     TOOL_HANDLERS = {
         "bash": run_bash, "read_file": run_read,
         "write_file": run_write, "edit_file": run_edit,
         "glob": run_glob,
     }
     
     循环里只改一行：run_bash() → TOOL_HANDLERS[block.name]()
```

## 新增的 4 个工具
- `read_file(path, limit?)`：读文件内容，受 `safe_path` 路径校验
- `write_file(path, content)`：写文件，受 `safe_path` 保护
- `edit_file(path, old_text, new_text)`：精确文本替换一次
- `glob(pattern)`：文件模式匹配

## 关键设计
- 工具定义和实现分离：TOOLS 告诉模型能做什么，TOOL_HANDLERS 执行
- 模型可一次返回多个 tool_use，教学版按原始顺序逐个执行
- 真实 CC 按并发安全性分批：安全的并行，不安全的串行

---
[← 返回总目录](README.md)
