# MCP 集成

## 概述

MCP (Model Context Protocol) 是一种标准化协议，用于扩展 AI 助手的能力。OpenCode 支持连接 MCP 服务器，获取额外的 Tool、Prompt 和 Resource。

## 核心概念

### MCP 服务器类型

| 类型 | 传输方式 | 适用场景 |
|------|----------|----------|
| `stdio` | 标准输入输出 | 本地工具 |
| `sse` | HTTP Server-Sent Events | 远程服务 |

### MCP 提供的能力

```mermaid
graph TB
    subgraph MCP["MCP 服务器"]
        Tools["Tools<br/>额外工具"]
        Prompts["Prompts<br/>提示模板"]
        Resources["Resources<br/>资源访问"]
    end
    
    subgraph OpenCode["OpenCode"]
        Registry["Tool Registry"]
        Session["Session"]
        Context["Context"]
    end
    
    Tools --> Registry
    Prompts --> Session
    Resources --> Context
```

### 连接生命周期

```
配置加载 → 连接建立 → 能力发现 → 运行时使用 → 断开清理
```

## 架构设计

### MCP 连接流程

```mermaid
sequenceDiagram
    participant Config as 配置
    participant OpenCode as OpenCode
    participant MCP as MCP 服务器
    
    Config->>OpenCode: mcpServers 配置
    
    alt stdio 类型
        OpenCode->>MCP: spawn 进程
        MCP->>OpenCode: 就绪信号
    else sse 类型
        OpenCode->>MCP: HTTP 连接
        MCP->>OpenCode: SSE 流建立
    end
    
    OpenCode->>MCP: 请求能力列表
    MCP->>OpenCode: 返回 tools/prompts/resources
    OpenCode->>OpenCode: 注册到 Registry
```

### MCP 配置结构

```typescript
interface MCPServerConfig {
  // stdio 类型
  type: "stdio";
  command: string;      // 可执行文件路径
  args?: string[];      // 命令参数
  env?: Record<string, string>; // 环境变量
  
  // 或 sse 类型
  type: "sse";
  url: string;          // 服务器 URL
  headers?: Record<string, string>; // HTTP 头
}
```

### OAuth 认证

```mermaid
flowchart TD
    A[连接 MCP 服务器] --> B{需要认证?}
    
    B -->|否| C[直接连接]
    B -->|是| D[发起 OAuth]
    
    D --> E[打开授权页面]
    E --> F[用户授权]
    F --> G[获取 Token]
    G --> H[带 Token 连接]
```

## 源码分析

### 关键文件

**MCP 核心**: `packages/opencode/src/mcp/index.ts`

```typescript
// 待填充：分析 MCP 连接和管理逻辑
```

### 关键函数

```typescript
// 连接 MCP 服务器
export async function connect(config: MCPServerConfig): Promise<MCPConnection> {
  // 待填充
}

// 发现工具
export async function discoverTools(conn: MCPConnection): Promise<Tool[]> {
  // 待填充
}

// 调用 MCP 工具
export async function callTool(
  conn: MCPConnection,
  toolName: string,
  args: unknown
): Promise<ToolResult> {
  // 待填充
}
```

## 设计思考

### 为什么使用 MCP？

1. **标准化**：统一的扩展协议
2. **生态系统**：丰富的第三方工具
3. **隔离性**：Tool 运行在独立进程

### stdio vs sse

| 特性 | stdio | sse |
|------|-------|-----|
| 延迟 | 低 | 中 |
| 部署 | 本地 | 远程 |
| 安全 | 沙箱 | 需要认证 |
| 调试 | 较难 | 较易 |

### MCP 工具的权限

MCP 工具需要通过 OpenCode 的权限系统：

```typescript
// MCP 工具会被包装
const mcpTool = {
  id: `mcp.${serverName}.${toolName}`,
  permission: "mcp",  // 需要 mcp 权限
  // ...
};
```

## 实践练习

### 练习 1：配置 stdio MCP 服务器

```json
// .opencode/config.json
{
  "mcpServers": {
    "filesystem": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/tmp"]
    }
  }
}
```

### 练习 2：配置 sse MCP 服务器

```json
{
  "mcpServers": {
    "remote": {
      "type": "sse",
      "url": "https://mcp.example.com/sse",
      "headers": {
        "Authorization": "Bearer token"
      }
    }
  }
}
```

### 练习 3：使用 MCP 工具

1. 配置一个 MCP 服务器
2. 重启 OpenCode
3. 在对话中使用 MCP 提供的工具

### 练习 4：调试 MCP 连接

观察 MCP 服务器的日志输出，理解通信过程。

## 总结

- MCP 类型：**stdio**（本地）和 **sse**（远程）
- 提供：**Tools、Prompts、Resources**
- 支持 **OAuth 认证**
- 连接生命周期：配置 → 连接 → 发现 → 使用 → 清理

---

**上一篇**: [15-输出截断](./15-output-truncation.md)  
**下一篇**: [17-LSP集成](./17-lsp-integration.md)
