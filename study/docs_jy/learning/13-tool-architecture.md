# Tool 架构

## 概述

Tool 是 Agent 与外部世界交互的桥梁。OpenCode 的 Tool 系统采用统一接口设计，支持内置 Tool、自定义 Tool 和 Plugin 提供的 Tool。

## 核心概念

### Tool 接口

```typescript
interface Tool {
  // 标识
  id: string;
  
  // 初始化（可选）
  init?: () => Promise<void>;
  
  // 参数定义（Zod schema）
  parameters: z.ZodSchema;
  
  // 执行函数
  execute: (ctx: ToolContext, args: unknown) => Promise<ToolResult>;
}
```

### Tool Context

工具执行时的上下文信息：

```typescript
interface ToolContext {
  // 会话信息
  sessionID: string;
  messageID: string;
  
  // Agent 信息
  agent: Agent;
  
  // 控制信号
  abort: AbortSignal;
  
  // 工具方法
  metadata(): ToolMetadata;
  ask(question: string): Promise<string>;
}
```

### Tool 来源

| 来源 | 位置 | 说明 |
|------|------|------|
| 内置 | `packages/opencode/src/tool/` | 核心工具 |
| 自定义 | `.opencode/tool/` | 项目自定义 |
| Plugin | npm 包或本地文件 | 插件提供 |
| MCP | MCP 服务器 | 远程工具 |

## 架构设计

### Tool 注册流程

```mermaid
flowchart TD
    A[启动 OpenCode] --> B[加载内置 Tool]
    B --> C[扫描 .opencode/tool/]
    C --> D[加载 Plugin Tool]
    D --> E[连接 MCP 服务器]
    E --> F[发现 MCP Tool]
    F --> G[注册到 Registry]
    G --> H[Agent 可用]
```

### Tool 执行流程

```mermaid
sequenceDiagram
    participant LLM as LLM
    participant Loop as 处理循环
    participant Registry as Tool Registry
    participant Permission as 权限系统
    participant Tool as Tool 实例
    
    LLM->>Loop: tool_call (name, args)
    Loop->>Registry: 查找 Tool
    Registry->>Loop: 返回 Tool
    
    Loop->>Permission: 检查权限
    Permission->>Loop: allow/deny/ask
    
    alt 权限通过
        Loop->>Tool: execute(ctx, args)
        Tool->>Tool: 执行逻辑
        Tool->>Loop: 返回结果
        Loop->>LLM: 添加到上下文
    else 权限拒绝
        Loop->>LLM: 返回错误
    end
```

### Tool 分类

```mermaid
graph TB
    subgraph FileTools["文件工具"]
        Read["read"]
        Write["write"]
        Edit["edit"]
        Patch["patch"]
    end
    
    subgraph SearchTools["搜索工具"]
        Glob["glob"]
        Grep["grep"]
        LS["ls"]
    end
    
    subgraph ExecuteTools["执行工具"]
        Bash["bash"]
        Task["task"]
    end
    
    subgraph OtherTools["其他工具"]
        Fetch["fetch"]
        Diagnostics["diagnostics"]
        Question["question"]
    end
```

## 源码分析

### 关键文件

**Tool 接口**: `packages/opencode/src/tool/tool.ts`

```typescript
// 待填充：分析 Tool 接口定义
```

**Tool 注册**: `packages/opencode/src/tool/registry.ts`

```typescript
// 待填充：分析 Tool 注册逻辑
```

### 关键函数

```typescript
// 注册 Tool
export function register(tool: Tool): void {
  // 待填充
}

// 获取 Tool
export function get(id: string): Tool | undefined {
  // 待填充
}

// 获取所有 Tool
export function list(): Tool[] {
  // 待填充
}
```

## 设计思考

### 为什么使用 Zod 定义参数？

1. **类型安全**：自动生成 TypeScript 类型
2. **验证**：运行时参数验证
3. **描述**：生成 JSON Schema 给 LLM

### Tool Context 的设计

- **sessionID/messageID**：追踪和日志
- **abort**：支持取消操作
- **ask()**：交互式询问用户

### 权限集成

每个 Tool 需要声明需要的权限：

```typescript
const readTool: Tool = {
  id: "read",
  permission: "read",  // 需要读权限
  // ...
};
```

## 实践练习

### 练习 1：查看内置 Tool

```bash
# 列出所有内置 Tool 文件
ls packages/opencode/src/tool/

# 查看 read Tool 实现
cat packages/opencode/src/tool/read.ts
```

### 练习 2：创建自定义 Tool

```typescript
// .opencode/tool/hello.ts
import { z } from "zod";
import { Tool } from "opencode";

export default {
  id: "hello",
  parameters: z.object({
    name: z.string().describe("Name to greet")
  }),
  execute: async (ctx, { name }) => {
    return { text: `Hello, ${name}!` };
  }
} satisfies Tool;
```

### 练习 3：调试 Tool 执行

1. 在 Tool 的 `execute` 函数设置断点
2. 触发 Tool 调用
3. 观察 ToolContext 内容

### 练习 4：分析 Tool 参数

查看 `grep` Tool 的 Zod schema，理解参数定义和描述。

## 总结

- Tool 接口包含 **id、parameters (Zod)、execute**
- ToolContext 提供 **session 信息、abort 信号、ask() 方法**
- Tool 来源：**内置、自定义 (.opencode/tool/)、Plugin、MCP**
- 执行前进行 **权限检查**

---

**上一篇**: [12-LLM流式处理](./12-llm-streaming.md)  
**下一篇**: [14-内置Tool](./14-builtin-tools.md)
