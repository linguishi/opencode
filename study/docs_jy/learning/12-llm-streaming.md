# LLM 流式处理

## 概述

OpenCode 使用 Vercel AI SDK 的 `streamText` 进行流式处理，实现实时响应和更好的用户体验。本章介绍 LLM 集成层的实现。

## 核心概念

### Vercel AI SDK 集成

```typescript
import { streamText } from "ai";

const result = await streamText({
  model: provider.model,
  messages,
  system: systemPrompt,
  tools,
  // ...options
});
```

### System Prompt 构建

System Prompt 在调用 LLM 前构建，包含：

1. **Header**：基础信息（时间、目录）
2. **Provider Prompt**：Provider 特定优化
3. **Custom Prompts**：用户自定义指令
4. **Tool 说明**：可用工具列表

### Prompt Caching

部分 Provider 支持 Prompt Caching 以提高性能：

| Provider | 支持 | 说明 |
|----------|------|------|
| Anthropic | ✅ | Beta 功能 |
| OpenAI | ❌ | 不支持 |
| Google | ✅ | 自动缓存 |

## 架构设计

### 流式处理架构

```mermaid
flowchart TD
    subgraph Input["输入准备"]
        Messages["消息历史"]
        System["System Prompt"]
        Tools["工具定义"]
    end
    
    subgraph Transform["Provider 转换"]
        Options["Provider 选项"]
        Middleware["Model Middleware"]
    end
    
    subgraph Streaming["流式处理"]
        Stream["streamText()"]
        Delta["Delta 处理"]
        Parts["Part 解析"]
    end
    
    Input --> Transform
    Transform --> Streaming
    
    Parts --> Text["TextPart"]
    Parts --> Reasoning["ReasoningPart"]
    Parts --> ToolCall["ToolPart"]
```

### 流数据处理

```mermaid
sequenceDiagram
    participant SDK as Vercel AI SDK
    participant LLM as LLM 层
    participant Processor as 处理器
    participant Message as 消息存储
    
    SDK->>LLM: streamText()
    
    loop 流式响应
        SDK->>LLM: delta (text-delta)
        LLM->>Processor: 收集文本
        Processor->>Message: 更新 TextPart
        
        SDK->>LLM: delta (tool-call)
        LLM->>Processor: 解析工具
        Processor->>Message: 添加 ToolPart
        
        SDK->>LLM: delta (reasoning)
        LLM->>Processor: 收集推理
        Processor->>Message: 更新 ReasoningPart
    end
    
    SDK->>LLM: finish
    LLM->>Processor: 完成信号
```

### Model Middleware

Middleware 用于包装和修改模型行为：

```typescript
const wrappedModel = wrapLanguageModel({
  model: baseModel,
  middleware: {
    // 请求转换
    transformRequest: async (opts) => {
      // 添加缓存控制
      // 添加自定义 header
      return opts;
    },
    // 响应转换
    transformResponse: async (result) => {
      // 日志记录
      // 错误处理
      return result;
    }
  }
});
```

## 源码分析

### 关键文件

**LLM 接口**: `packages/opencode/src/session/llm.ts`

```typescript
// 待填充：分析 streamText 调用逻辑
```

**Provider 转换**: `packages/opencode/src/provider/transform.ts`

```typescript
// 待填充：分析 Provider 选项转换
```

### 关键函数

```typescript
// 调用 LLM
export async function callLLM(opts: {
  agent: Agent;
  messages: Message[];
  tools: Tool[];
}): Promise<StreamResult> {
  // 待填充
}

// 构建 Provider 选项
function buildProviderOptions(provider: string): ProviderOptions {
  // 待填充
}
```

## 设计思考

### 为什么使用 Vercel AI SDK？

1. **统一接口**：支持多种 Provider
2. **流式优先**：原生流式支持
3. **工具集成**：内置工具调用处理

### 流式 vs 非流式

| 特性 | 流式 | 非流式 |
|------|------|--------|
| 用户体验 | 实时反馈 | 等待完成 |
| 错误处理 | 可部分恢复 | 全部重试 |
| 实现复杂度 | 较高 | 较低 |
| 资源占用 | 更高 | 更低 |

### Prompt Caching 的价值

- **成本降低**：缓存命中时不重复计费
- **延迟降低**：跳过重复内容处理
- **限制**：仅部分 Provider 支持

## 实践练习

### 练习 1：观察流式响应

1. 在 `llm.ts` 的 stream 处理设置断点
2. 发送消息
3. 观察 delta 事件的类型和内容

### 练习 2：分析 Provider 选项

对比不同 Provider（Anthropic vs OpenAI）的选项差异。

### 练习 3：测试 Prompt Caching

1. 使用 Anthropic
2. 发送相同的长 System Prompt
3. 观察第二次请求的缓存命中

### 练习 4：自定义 Middleware

```typescript
// 添加日志 middleware
const loggingMiddleware = {
  transformRequest: async (opts) => {
    console.log("Request:", opts);
    return opts;
  }
};
```

## 总结

- 使用 **Vercel AI SDK** 的 `streamText` 进行流式调用
- System Prompt 包含 **Header + Provider Prompt + Custom + Tools**
- 流数据解析为 **TextPart、ReasoningPart、ToolPart**
- 支持 **Prompt Caching**（Anthropic、Google）
- **Middleware** 用于包装和修改模型行为

---

**上一篇**: [11-Provider系统](./11-provider-system.md)  
**下一篇**: [13-Tool架构](./13-tool-architecture.md)
