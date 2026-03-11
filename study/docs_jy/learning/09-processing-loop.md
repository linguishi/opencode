# 处理循环 (Agentic Loop)

## 概述

处理循环是 OpenCode 的核心引擎，负责驱动 Agent 的执行。它接收用户输入，调用 LLM，解析工具调用，执行工具，然后继续对话直到任务完成。

## 核心概念

### Loop 函数

`loop()` 是 Agent 执行的核心驱动：

```typescript
async function loop(opts: {
  sessionID: string;
  agent: Agent;
  messages: Message[];
}): Promise<void> {
  while (shouldContinue) {
    // 1. 调用 LLM
    // 2. 处理响应
    // 3. 执行工具
    // 4. 检查是否继续
  }
}
```

### 循环终止条件

| 条件 | 说明 |
|------|------|
| 无工具调用 | LLM 返回纯文本，任务完成 |
| 达到步数限制 | 超过 Agent 的 steps 配置 |
| 用户取消 | 用户主动中断 |
| Doom Loop 检测 | 重复相同工具调用 |
| Token 溢出 | 触发 Compaction |

### Doom Loop 检测

当 Agent 陷入重复相同工具调用的循环时会被检测并中断：

```
Tool A → Tool B → Tool A → Tool B → ... (Doom Loop!)
```

## 架构设计

### 处理循环流程

```mermaid
flowchart TD
    A[接收用户消息] --> B[构建上下文]
    B --> C[调用 LLM]
    C --> D{处理响应}
    
    D -->|纯文本| E[结束循环]
    D -->|工具调用| F[解析工具]
    
    F --> G{权限检查}
    G -->|拒绝| H[返回错误]
    G -->|通过| I[执行工具]
    
    I --> J[添加结果到上下文]
    J --> K{检查终止条件}
    
    K -->|继续| C
    K -->|步数限制| L[强制结束]
    K -->|Doom Loop| M[检测警告]
    K -->|Token 溢出| N[触发 Compaction]
```

### 流处理架构

```mermaid
sequenceDiagram
    participant Loop as 处理循环
    participant LLM as LLM Provider
    participant Processor as 流处理器
    participant Tools as 工具系统
    participant Message as 消息存储
    
    Loop->>LLM: streamText()
    
    loop 流式处理
        LLM->>Processor: delta
        Processor->>Message: 更新 Part
        
        alt 是工具调用
            Processor->>Tools: 解析参数
            Tools->>Tools: 权限检查
            Tools->>Tools: 执行工具
            Tools->>Processor: 返回结果
            Processor->>Message: 添加结果
        end
    end
    
    LLM->>Processor: 流结束
    Processor->>Loop: 返回完成状态
```

### 多步骤执行

```mermaid
graph LR
    subgraph Step1["步骤 1"]
        LLM1["LLM 调用"] --> Tool1["Tool: read"]
    end
    
    subgraph Step2["步骤 2"]
        LLM2["LLM 调用"] --> Tool2["Tool: edit"]
    end
    
    subgraph Step3["步骤 3"]
        LLM3["LLM 调用"] --> Result["纯文本响应"]
    end
    
    Step1 --> Step2 --> Step3
```

## 源码分析

### 关键文件

**主处理循环**: `packages/opencode/src/session/prompt.ts`

```typescript
// 待填充：分析 loop() 函数
```

**流处理**: `packages/opencode/src/session/processor.ts`

```typescript
// 待填充：分析流处理逻辑
```

### 关键函数

```typescript
// 主循环
export async function loop(opts: LoopOptions): Promise<LoopResult> {
  // 待填充
}

// 处理单次 LLM 调用
async function processLLMResponse(stream: Stream): Promise<ProcessResult> {
  // 待填充
}

// Doom Loop 检测
function detectDoomLoop(history: ToolCall[]): boolean {
  // 待填充
}
```

## 设计思考

### 为什么使用循环而不是递归？

1. **可中断**：循环更容易实现中断逻辑
2. **状态管理**：循环变量更直观
3. **调试友好**：调用栈不会过深

### 流处理 vs 等待完成

| 方式 | 优点 | 缺点 |
|------|------|------|
| 流处理 | 实时反馈、更好的 UX | 实现复杂 |
| 等待完成 | 实现简单 | 用户等待时间长 |

### Doom Loop 的检测策略

1. **简单重复**：连续两次相同调用
2. **短周期循环**：A→B→A→B 模式
3. **参数相同**：工具名和参数都相同

## 实践练习

### 练习 1：追踪处理循环

1. 在 `loop()` 函数设置断点
2. 发送需要多步骤的请求
3. 观察每次循环的状态

### 练习 2：触发 Doom Loop

尝试构造一个会导致 Doom Loop 的请求，观察检测和处理逻辑。

### 练习 3：分析步骤限制

1. 配置一个低步数限制的 Agent
2. 发送复杂任务
3. 观察达到限制时的行为

### 练习 4：流处理调试

在 `processor.ts` 设置断点，观察流数据如何被解析为 Parts。

## 总结

- `loop()` 函数是 **Agent 执行的核心驱动**
- 循环终止条件：无工具调用、步数限制、用户取消、**Doom Loop 检测**
- 使用 **流处理** 实现实时反馈
- 每次迭代：LLM 调用 → 解析响应 → 权限检查 → 执行工具 → 检查终止

---

**上一篇**: [08-消息模型](./08-message-model.md)  
**下一篇**: [10-上下文压缩](./10-context-compaction.md)
