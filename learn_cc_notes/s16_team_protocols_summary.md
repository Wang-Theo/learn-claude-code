# s16 Team Protocols 学习总结

## 一句话理解
- 在 s15 松散文本通信之上，为 Agent 之间加入结构化请求-响应协议。通过唯一 `request_id` 关联请求与回复，`ProtocolState` 追踪状态机（pending → approved/rejected），`dispatch_message` 按消息类型路由。

## 两种协议，一套机制

| 协议 | 方向 | 用途 |
|------|------|------|
| shutdown_request / response | Lead → 队友 | 体面关机握手 |
| plan_approval_request / response | 队友 → Lead | 队友提交计划供 Lead 审批 |

## 方案：request_id + 状态机 + 类型路由

```
① Lead 发请求                           ② 队友收 → dispatch
   req_id = new_request_id()               inbox 轮询 → 按 msg_type 路由
   pending_requests[req_id] = State()      shutdown_request → handle_shutdown
   BUS.send("shutdown_request",            plan_approval_response → handle_plan_response
            {request_id})                  
                                          ③ 队友回复
④ Lead 匹配响应                            BUS.send("shutdown_response",
   consume_lead_inbox → match_response       {request_id, approve: True})
   → pending_requests[req_id].status
      = approved/rejected
```

## 工作原理

### ProtocolState + 状态机
- 每次请求创建一条 `ProtocolState` 记录：`request_id`（唯一关联键）、`type`（协议类型）、`sender`/`target`、`status`（pending/approved/rejected）、`payload`
- 一条 FSM 服务所有协议类型：`pending → approved` 或 `pending → rejected`

### dispatch_message：队友侧按类型路由
- 队友收到 inbox 消息后，根据 `msg["type"]` 分发到不同处理器
- `shutdown_request` → 回复 `shutdown_response` + 停止循环
- `plan_approval_response` → 将审批结果（approved/rejected）注入 messages
- 新增协议类型只需加新分支
- `msg["type"]` 由各工具的 handler 硬编码生成：`request_shutdown` 的 handler 写死 `"shutdown_request"`，`send_message` 写死 `"message"`。模型只管决定调哪个工具，工具名与消息类型一一绑定

### match_response：Lead 侧响应匹配与校验
- Lead 收到 inbox 消息后，通过 `request_id` 找到对应的 `ProtocolState` 记录
- 三重校验：
  1. `request_id` 是否存在（不存在的 ID 直接跳过）
  2. 响应类型与请求类型是否匹配（shutdown_response 不能误匹配 plan_approval 请求）
  3. 状态是否仍为 pending（防止重复处理，approved/rejected 后不再变更）
- 校验通过后更新状态：`status = "approved" if approve else "rejected"`

### consume_lead_inbox：s15 读 inbox 升级版
- s15 的 `check_inbox` 工具和主循环末尾都直接读 inbox（读 + 删 + 返回内容）
- s16 升级为 `consume_lead_inbox`：在原有"读 + 删 + 返回内容"基础上加入 `match_response`（更新 ProtocolState），两处共用同一个函数
- 文件读即删，协议状态和消息消费必须在同一次调用里完成，否则消息删了状态来不及更新就永远丢了
- 主循环末尾注入 inbox 到 history（`[Inbox]...`），下一轮 LLM 调用时看到；`check_inbox` 工具走 tool_result 路径，当前轮就能返回给模型

### 队友 idle loop（s16 新增）
- s15 队友跑完 10 轮退出；s16 改为 idle loop
- LLM 返回非 tool_use 后不退出，每秒轮询 inbox
- 收到 shutdown_request → 回复 + 退出；收到新消息 → 继续干活
- 真实 CC 在 idle 时还发 `idle_notification` 通知 Lead

### Lead 新增工具
- `request_shutdown(name)`：向指定队友发关机请求
- `request_plan(name)`：要求队友提交计划
- `review_plan(name, approve)`：审批队友提交的计划

## 真实 CC 的差异
- shutdown 拆成 `shutdown_approved` / `shutdown_rejected` 两种独立消息类型（教学版用 `shutdown_response` + approve 字段统一）
- 关机是三向通信：确认后系统自动清理 pane、unassign 任务、从 team config 移除成员
- 执行门控：队友遇高风险操作会被拦截，必须等审批通过才能执行（教学版只演示消息流程，未实现拦截）
- 消息用 Zod schema 验证（教学版用简单 type + metadata 字典）

---
[← 返回总目录](README.md)
