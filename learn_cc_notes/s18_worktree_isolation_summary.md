# s18 Worktree Isolation 学习总结

## 一句话理解
- 通过 `git worktree` 为每个 task 任务创建独立的工作目录和独立分支，队友认领后自动切换 cwd，解决多 Agent 并行操作同一仓库时的文件冲突和 git 状态污染。隔离只管干活空间，不管最终合并。

## 问题：s17 所有 Agent 共享同一个目录

```
Alice: write_file("config.py", ...)
Bob:   write_file("config.py", ...)   → 互相覆盖
Alice: git add → Bob: git commit      → git 状态混乱
```

## 方案：git worktree + Task 绑定

```
Lead: create_task + create_worktree
        ↓
.tasks/task_001.json   → {"worktree": "auth-refactor", "status": "pending"}
.worktrees/auth-refactor/          ← git worktree，独立分支 wt/auth-refactor
.worktrees/events.jsonl            ← 生命周期事件审计日志
        ↓
队友 scan_unclaimed → claim task_001 → harness 自动切 cwd
        ↓
队友 bash/read/write 全在 .worktrees/auth-refactor/ 下执行
        ↓
完成后 Lead 决定 keep_worktree（审计标记）或 remove_worktree（有改动时默认拒绝）
```

- worktree 是按任务绑定，不是按 Agent：一个任务一个 worktree，Agent 认领哪个任务就在哪个 worktree 干活。同一 Agent 做不同任务会自动切换目录
- create/remove/keep 三个 worktree 操作都是 Lead 的工具函数，和其他工具一样注册在 TOOLS + TOOL_HANDLERS 中，走同一条 dispatch。队友不操作 worktree，只负责在切换后的目录里干活

## 工作原理

### 创建：`git worktree add` 原生命令
- `run_git(["worktree", "add", ".worktrees/{name}", "-b", "wt/{name}", "HEAD"])`
- 基于当前 HEAD 创建完整代码副本 + 独立分支
- `validate_worktree_name`：只允许 `[A-Za-z0-9._-]{1,64}`，拒绝路径穿越
- 可选绑定 task：`task.worktree = name`，不改 task 状态（保持 pending 等队友认领）

### 队友 cwd 切换：harness 自动，LLM 无感
- 队友 claim 带 worktree 的任务时，harness 静默设置 `wt_ctx["path"]`
- 之后所有 bash/read_file/write_file 都在 worktree 目录下执行
- LLM 不感知自己是否在 worktree 里——它只看到文件操作结果

### 收尾：keep 或 remove
- `keep_worktree`：只写一条审计日志到 events.jsonl（`{"type": "keep", ...}`），不做任何文件操作。worktree 本来就在磁盘上，keep 只是标记"故意保留"以便事后区分"忘了删"还是"留着 review"
- `remove_worktree`：删 worktree 目录 + 对应 git 分支。默认先检查未提交改动（`git status --porcelain`），有改动则拒绝；Lead 模型可根据需要传 `discard_changes=true` 强制删除。不自动 complete task，操作独立
- 两个 worktree 是独立分支，同时 keep 不会立即冲突。冲突发生在后续人工 `git merge` 时，worktree 系统不处理合并——这一步回到人工解决
- 教学版人机互动只靠对话文字：Lead 把队友结果汇报给你，你在终端 merge，回来告诉 Lead。真实 CC 有权限冒泡 UI（弹窗审批）和 worktree 状态面板，人可以直接在 UI 里 review 和操作

### 事件日志
- 每次 create/remove/keep 写入 `.worktrees/events.jsonl`
- git 命令成功后才记录，保证日志反映真实状态

## Lead 新增工具
- `create_worktree(name, task_id?)`：创建 worktree + 可选绑定 task
- `remove_worktree(name, discard_changes?)`：安全删除
- `keep_worktree(name)`：写审计日志标记保留

---
[← 返回总目录](README.md)
