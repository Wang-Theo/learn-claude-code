# s19 MCP Tools 学习总结

## 一句话理解
- MCP（Model Context Protocol）让外部服务通过标准协议暴露工具：server 实现 `tools/list` + `tools/call`，Agent 端通过 `MCPClient` 发现并调用。`assemble_tool_pool` 将内置工具和 MCP 工具动态合并，`mcp__{server}__{tool}` 前缀避免名称冲突。

## 方案：MCPClient + 动态工具池

```
connect_mcp("docs")
     ↓
MCPClient 连接 server → tools/list 发现工具
     ↓
assemble_tool_pool → [builtin... , mcp__docs__search, mcp__docs__get_version]
     ↓
agent_loop 使用动态工具池 → LLM 看到 mcp__docs__search 并调用
     ↓
MCPClient.call_tool("search", {...}) → server 执行 → 返回结果
```

## 工作原理

### MCPClient：发现 + 调用
- `register(tool_defs, handlers)`：模拟 `tools/list`，接收工具定义和对应的 handler 函数
- `call_tool(tool_name, args)`：模拟 `tools/call`，路由到对应 handler 执行
- 教学版用 Python 函数 mock server；真实 MCP 通过 JSON-RPC over stdio 与子进程通信

### connect_mcp：连接外部 server
- Lead 工具，输入 server 名，创建 `MCPClient` 实例并注册到 `mcp_clients` 字典
- 连接后触发 `assemble_tool_pool` 重建工具池，新工具立即可用
- 教学版从 `MOCK_SERVERS` 字典获取预定义的 mock server

### assemble_tool_pool：动态组装
- 每次 LLM 调用前执行，把内置工具 + 所有已连接 MCP server 的工具合并
- MCP 工具名加 `mcp__{server}__{tool}` 前缀，server 名和工具名经 `normalize_mcp_name` 规范化
- 去掉了 s10 起的 prompt 缓存——工具池变化后缓存失效，继续用会导致模型调不到新工具

### normalize_mcp_name：名称安全
- 所有非 `[a-zA-Z0-9_-]` 字符替换为 `_`，防止 server 名或工具名中特殊字符导致命名冲突或注入

### MCP 工具仅 Lead 可用
- `connect_mcp` 是 Lead 工具，`assemble_tool_pool` 只服务于 Lead 的 agent_loop
- 队友使用固定 8 个子集工具，不含 MCP 工具
- 教学简化；真实 CC 中子 agent 继承父级 MCP 配置

## 真实 CC 的差异
- 6 种 Transport 类型（MCP Client 和 Server 之间的通信方式）：
  - `stdio`：启动子进程，stdin/stdout 收发 JSON-RPC（本地命令行，默认）
  - `sse`：HTTP Server-Sent Events，Server 单向推送
  - `http`：Streamable HTTP，POST 发请求 + SSE 收响应
  - `ws`：WebSocket，全双工双向实时通信
  - `sse-ide`：IDE 内嵌 SSE，VS Code 扩展内部
  - `sdk`：进程内直接调用，不走网络
- 完整的 OAuth 认证流程、资源订阅、轮询机制
- MCP 工具对主 agent 和子 agent 都可用，子 agent 继承父级 MCP 配置
- 教学版仅 mock 了 stdio 场景，省略网络通信和进程管理

---
[← 返回总目录](README.md)
