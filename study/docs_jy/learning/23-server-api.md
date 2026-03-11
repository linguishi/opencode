# Server API

## 概述

OpenCode 提供 HTTP Server 模式，允许通过 API 访问其功能。这使得 OpenCode 可以被其他应用集成，如移动端、Web 界面等。

## 核心概念

### Server 模式

```bash
# 启动 Server
opencode serve

# 指定端口
opencode serve --port 3000
```

### API 架构

```
Client (Mobile/Web/CLI)
       ↓ HTTP
   OpenCode Server
       ↓
    Core Logic
```

### 认证方式

| 方式 | 说明 |
|------|------|
| API Key | Header: `X-API-Key: xxx` |
| Token | Header: `Authorization: Bearer xxx` |
| 无认证 | 仅本地访问 |

## 架构设计

### API 端点

```
POST   /api/sessions           # 创建 Session
GET    /api/sessions           # 列出 Sessions
GET    /api/sessions/:id       # 获取 Session
DELETE /api/sessions/:id       # 删除 Session

POST   /api/sessions/:id/messages  # 发送消息
GET    /api/sessions/:id/messages  # 获取消息

GET    /api/agents             # 列出 Agents
GET    /api/providers          # 列出 Providers
GET    /api/models             # 列出 Models
```

### 请求/响应格式

```typescript
// 发送消息请求
POST /api/sessions/:id/messages
{
  "content": "你好，请帮我分析这个项目",
  "agent": "build",           // 可选
  "model": "claude-3.7-sonnet" // 可选
}

// 响应（流式）
Content-Type: text/event-stream

data: {"type":"text","content":"让我"}
data: {"type":"text","content":"来分析"}
data: {"type":"tool","name":"ls","status":"running"}
data: {"type":"tool","name":"ls","status":"completed","result":"..."}
data: {"type":"done"}
```

### SSE 流式响应

```mermaid
sequenceDiagram
    participant Client as 客户端
    participant Server as Server
    participant Core as Core Logic
    
    Client->>Server: POST /api/sessions/:id/messages
    Server->>Core: 触发消息处理
    
    loop 流式响应
        Core->>Server: delta
        Server->>Client: SSE event
    end
    
    Core->>Server: 完成
    Server->>Client: done event
```

### Server 架构

```mermaid
graph TB
    subgraph Server["HTTP Server"]
        Router["路由器"]
        Auth["认证中间件"]
        Handler["请求处理器"]
    end
    
    subgraph Core["Core"]
        Session["Session"]
        Agent["Agent"]
        Provider["Provider"]
    end
    
    Router --> Auth
    Auth --> Handler
    Handler --> Session
    Handler --> Agent
    Handler --> Provider
```

## 源码分析

### 关键文件

**Server 核心**: `packages/opencode/src/server/server.ts`

```typescript
// 待填充：分析 Server 实现
```

### 关键函数

```typescript
// 启动 Server
export async function start(opts: {
  port: number;
  host?: string;
}): Promise<void> {
  // 待填充
}

// 消息处理
async function handleMessage(req: Request, res: Response): Promise<void> {
  // 待填充
}
```

## 设计思考

### 为什么需要 Server 模式？

1. **集成**：其他应用可以调用
2. **远程**：移动端可以控制
3. **解耦**：前后端分离

### REST vs WebSocket

| 特性 | REST + SSE | WebSocket |
|------|------------|-----------|
| 复杂度 | 低 | 中 |
| 双向通信 | 单向流 | 双向 |
| 浏览器支持 | 广泛 | 广泛 |
| 防火墙 | 友好 | 可能阻断 |

### 安全考虑

1. 本地模式：仅 localhost 访问
2. 远程模式：需要认证
3. HTTPS：生产环境必须

## 实践练习

### 练习 1：启动 Server

```bash
# 启动服务
opencode serve --port 3000

# 测试健康检查
curl http://localhost:3000/health
```

### 练习 2：创建 Session

```bash
curl -X POST http://localhost:3000/api/sessions \
  -H "Content-Type: application/json" \
  -d '{"directory": "."}'
```

### 练习 3：发送消息

```bash
curl -X POST http://localhost:3000/api/sessions/xxx/messages \
  -H "Content-Type: application/json" \
  -d '{"content": "列出项目文件"}'
```

### 练习 4：流式接收

```javascript
// 使用 EventSource
const es = new EventSource('/api/sessions/xxx/messages/stream');

es.onmessage = (event) => {
  const data = JSON.parse(event.data);
  console.log(data);
};
```

## API 参考

### 创建 Session

```
POST /api/sessions
{
  "directory": "/path/to/project",
  "title": "My Session"  // 可选
}
```

### 发送消息

```
POST /api/sessions/:id/messages
{
  "content": "message content",
  "agent": "build",       // 可选
  "model": "model-id"     // 可选
}
```

### 获取消息历史

```
GET /api/sessions/:id/messages
```

### 删除 Session

```
DELETE /api/sessions/:id
```

## 总结

- 使用 `opencode serve` 启动 **HTTP Server**
- 支持 **REST API** 和 **SSE 流式响应**
- 可以 **远程控制** OpenCode
- 安全模式：本地/认证

---

**上一篇**: [22-存储系统](./22-storage-system.md)  
**回到目录**: [00-学习指南](./00-学习指南.md)
