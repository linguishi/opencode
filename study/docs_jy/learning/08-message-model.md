# 消息模型

## 概述

消息是 Session 中的基本通信单元。OpenCode 采用分层的消息模型，一条消息由多个 Part 组成，每个 Part 代表不同类型的内容。

## 核心概念

### 消息类型

| 类型 | 来源 | 说明 |
|------|------|------|
| `User` | 用户 | 用户发送的消息 |
| `Assistant` | Agent | Agent 生成的响应 |

### Part 类型

消息由多个 Part 组成：

```typescript
type MessagePart = 
  | TextPart         // 文本内容
  | ReasoningPart    // 推理过程
  | ToolPart         // 工具调用
  | FilePart         // 文件引用
  | AgentPart        // 子 Agent 调用
  | StepStartPart    // 步骤开始
  | StepFinishPart   // 步骤结束
  | PatchPart;       // 文件补丁
```

### Part 详解

```typescript
// 文本内容
interface TextPart {
  type: "text";
  text: string;
}

// 推理过程（思考链）
interface ReasoningPart {
  type: "reasoning";
  reasoning: string;
}

// 工具调用
interface ToolPart {
  type: "tool";
  toolName: string;
  toolArgs: Record<string, unknown>;
  status: "pending" | "running" | "completed" | "error";
  result?: ToolResult;
}

// 文件引用
interface FilePart {
  type: "file";
  path: string;
  content?: string;
}
```

## 架构设计

### 消息结构

```mermaid
graph TB
    subgraph Message["消息结构"]
        Meta["元数据<br/>id, role, timestamp"]
        Parts["Parts 列表"]
    end
    
    subgraph PartTypes["Part 类型"]
        Text["TextPart"]
        Reasoning["ReasoningPart"]
        Tool["ToolPart"]
        File["FilePart"]
        Agent["AgentPart"]
        Step["StepPart"]
    end
    
    Parts --> Text
    Parts --> Reasoning
    Parts --> Tool
    Parts --> File
    Parts --> Agent
    Parts --> Step
```

### Tool 状态机

```mermaid
stateDiagram-v2
    [*] --> pending: 创建 ToolPart
    pending --> running: 开始执行
    running --> completed: 执行成功
    running --> error: 执行失败
    completed --> [*]
    error --> [*]
```

### 消息流处理

```mermaid
sequenceDiagram
    participant LLM as LLM Provider
    participant Processor as 流处理器
    participant Message as 消息
    participant TUI as TUI
    
    LLM->>Processor: 流式响应开始
    
    loop 处理流
        LLM->>Processor: delta (text)
        Processor->>Message: 添加 TextPart
        Message->>TUI: 实时更新
        
        LLM->>Processor: delta (tool_call)
        Processor->>Message: 添加 ToolPart (pending)
        Message->>TUI: 显示工具调用
        
        Processor->>Message: 更新 ToolPart (running)
        Processor->>Message: 更新 ToolPart (completed)
    end
    
    LLM->>Processor: 流结束
    Processor->>Message: 完成消息
```

## 源码分析

### 关键文件

**消息模型**: `packages/opencode/src/session/message-v2.ts`

```typescript
// 待填充：分析消息模型定义
```

### 关键类型

```typescript
interface Message {
  id: string;
  sessionID: string;
  role: "user" | "assistant";
  parts: MessagePart[];
  createdAt: Date;
  updatedAt: Date;
}
```

### 错误处理

```typescript
interface ToolError {
  code: string;
  message: string;
  details?: unknown;
}

// 错误分类
type ErrorCategory = 
  | "permission_denied"
  | "file_not_found"
  | "execution_failed"
  | "timeout"
  | "unknown";
```

## 设计思考

### 为什么使用 Part 而非扁平结构？

1. **灵活性**：一条消息可以包含多种内容类型
2. **流式处理**：可以逐个添加 Part
3. **状态管理**：每个 Part 独立管理状态

### TextPart vs ReasoningPart

| Part | 显示 | 用途 |
|------|------|------|
| TextPart | 始终显示 | Agent 的直接回复 |
| ReasoningPart | 可折叠 | 思考过程（如 Claude 的 thinking） |

### ToolPart 状态流转

```
pending → running → completed
                  → error
```

- **pending**: LLM 生成了工具调用，等待执行
- **running**: 正在执行中
- **completed**: 执行成功
- **error**: 执行失败

## 实践练习

### 练习 1：观察消息结构

发送一条消息，在控制台打印消息对象，观察 Parts 列表。

### 练习 2：追踪 Tool 状态变化

1. 发送一个需要工具调用的请求
2. 设置断点观察 ToolPart 状态变化
3. 绘制状态流转图

### 练习 3：分析错误消息

故意触发一个错误（如读取不存在的文件），观察错误如何被包装到 ToolPart 中。

### 练习 4：对比不同模型的 ReasoningPart

使用支持 thinking 的模型（如 Claude），观察 ReasoningPart 的内容。

## 总结

- 消息分为 **User** 和 **Assistant** 两种角色
- 消息由 **Parts** 组成，支持 text、reasoning、tool、file 等类型
- **ToolPart** 有状态机：pending → running → completed/error
- 支持 **流式处理**，实时更新 UI

---

**上一篇**: [07-Session生命周期](./07-session-lifecycle.md)  
**下一篇**: [09-处理循环](./09-processing-loop.md)
