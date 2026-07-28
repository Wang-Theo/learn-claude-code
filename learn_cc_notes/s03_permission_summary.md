# s03 Permission 学习总结

## 一句话理解
- 工具执行前插入三道闸门：拒绝列表（直接禁止）→ 规则匹配（触发审批）→ 用户审批（人工决定）。循环不变，只在工具执行前加一行 `check_permission()`。

## 三道闸门

```
工具调用
  ↓
闸门 1：拒绝列表（DENY_LIST）
  → rm -rf /、sudo、shutdown 等 → 直接拒绝
  ↓ 通过
闸门 2：规则匹配（PERMISSION_RULES）
  → 写工作区外、破坏性 bash → 触发闸门 3
  ↓ 通过
闸门 3：用户审批（ask_user）
  → 暂停等用户 y/N
  ↓ 通过
执行工具
```

## 循环只加了一行

```python
# s02: 直接执行
output = TOOL_HANDLERS[block.name](**block.input)

# s03: 执行前加判断
if not check_permission(block):       # ← 只加这一行
    results.append({"content": "Permission denied."})
    continue
output = TOOL_HANDLERS[block.name](**block.input)
```

## 关键设计
- 三道闸门顺序固定：硬拒绝优先，软询问次之，都没命中直接执行
- bash 工具不受 `safe_path` 保护（s02 遗留问题），s03 通过闸门 1+2 补上
- 教学版用简单字符串匹配；真实 CC 有 4 种 PermissionResult、8 个规则来源、YoloClassifier 自动审批、权限冒泡等机制

---
[← 返回总目录](README.md)
