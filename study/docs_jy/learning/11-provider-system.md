# Provider 系统

## 概述

Provider 系统是 OpenCode 与各种 AI 模型服务对接的抽象层。它支持 20+ 种 Provider，包括 Anthropic、OpenAI、Google、AWS Bedrock 等。

## 核心概念

### Provider 来源

| 来源 | 说明 | 优先级 |
|------|------|--------|
| `env` | 环境变量 | 最高 |
| `config` | 配置文件 | 高 |
| `custom` | 自定义 Provider | 中 |
| `api` | OpenCode API | 低 |

### 内置 Provider 列表

```typescript
const PROVIDERS = [
  // 主流 Provider
  "anthropic",    // Claude
  "openai",       // GPT
  "google",       // Gemini
  
  // 云服务
  "azure",        // Azure OpenAI
  "bedrock",      // AWS Bedrock
  "vertexai",     // Google VertexAI
  
  // 其他
  "groq",         // Groq
  "mistral",      // Mistral
  "openrouter",   // OpenRouter
  "copilot",      // GitHub Copilot
  "local",        // 本地模型
  // ... 20+ 种
];
```

### Model Schema

```typescript
interface ModelSchema {
  // 模型标识
  id: string;
  name: string;
  provider: string;
  
  // 能力
  capabilities: {
    vision: boolean;      // 图像理解
    tools: boolean;       // 工具调用
    streaming: boolean;   // 流式响应
    thinking: boolean;    // 思考过程
  };
  
  // 费用（每 1M tokens）
  cost: {
    input: number;
    output: number;
  };
  
  // 限制
  limits: {
    contextWindow: number;
    maxOutputTokens: number;
  };
  
  // 变体
  variants?: ModelVariant[];
}
```

## 架构设计

### Provider 加载流程

```mermaid
flowchart TD
    A[启动 OpenCode] --> B[扫描环境变量]
    B --> C[读取配置文件]
    C --> D[加载自定义 Provider]
    D --> E[连接 OpenCode API]
    
    E --> F[合并 Provider 列表]
    F --> G[验证 API Key]
    G --> H{验证结果}
    
    H -->|有效| I[添加到可用列表]
    H -->|无效| J[标记为不可用]
```

### Provider 认证

```mermaid
sequenceDiagram
    participant User as 用户
    participant OpenCode as OpenCode
    participant OAuth as OAuth 服务
    participant Provider as AI Provider
    
    User->>OpenCode: 选择 Provider
    
    alt 有 API Key
        OpenCode->>Provider: 使用 API Key
    else 需要 OAuth
        OpenCode->>OAuth: 发起认证
        OAuth->>User: 授权页面
        User->>OAuth: 授权
        OAuth->>OpenCode: 返回 Token
        OpenCode->>Provider: 使用 Token
    end
    
    Provider->>OpenCode: 认证成功
```

### 模型能力矩阵

| Model | Vision | Tools | Streaming | Thinking |
|-------|--------|-------|-----------|----------|
| Claude 3.7 | ✅ | ✅ | ✅ | ✅ |
| GPT-4o | ✅ | ✅ | ✅ | ❌ |
| Gemini 2.5 | ✅ | ✅ | ✅ | ✅ |
| Llama 70B | ❌ | ✅ | ✅ | ❌ |

## 源码分析

### 关键文件

**Provider 核心**: `packages/opencode/src/provider/provider.ts`

```typescript
// 待填充：分析 Provider 定义和加载逻辑
```

**认证**: `packages/opencode/src/provider/auth.ts`

```typescript
// 待填充：分析 OAuth 认证流程
```

### 关键函数

```typescript
// 获取可用 Provider
export function getAvailableProviders(): Provider[] {
  // 待填充
}

// 获取 Provider 的模型列表
export function getModels(providerID: string): Model[] {
  // 待填充
}

// 验证 API Key
export async function validateAPIKey(opts: {
  provider: string;
  apiKey: string;
}): Promise<boolean> {
  // 待填充
}
```

## 设计思考

### 为什么需要 Provider 抽象？

1. **统一接口**：不同 Provider 有不同的 API
2. **易切换**：用户可以轻松切换模型
3. **扩展性**：新增 Provider 不影响现有代码

### API Key vs OAuth

| 认证方式 | 适用场景 | 优点 | 缺点 |
|----------|----------|------|------|
| API Key | 服务器端 | 简单、稳定 | 需要管理密钥 |
| OAuth | 桌面/Web | 无需暴露密钥 | 需要交互授权 |

### 模型选择策略

| 场景 | 推荐模型 | 原因 |
|------|----------|------|
| 复杂编码 | Claude 3.7 | 工具调用强 |
| 快速问答 | GPT-4o-mini | 响应快、成本低 |
| 代码审查 | Gemini 2.5 | 长上下文 |

## 实践练习

### 练习 1：配置 Provider

```json
// .opencode/config.json
{
  "providers": {
    "openai": {
      "apiKey": "{env:OPENAI_API_KEY}",
      "disabled": false
    },
    "anthropic": {
      "apiKey": "{env:ANTHROPIC_API_KEY}",
      "disabled": false
    }
  }
}
```

### 练习 2：切换模型

在 OpenCode TUI 中按 `Ctrl+O` 打开模型选择对话框。

### 练习 3：使用 GitHub Copilot

1. 确保已登录 VS Code GitHub Copilot
2. 在配置中启用 copilot provider
3. 选择 Copilot 提供的模型

### 练习 4：添加自定义 Provider

```json
{
  "providers": {
    "custom": {
      "type": "openai-compatible",
      "baseURL": "http://localhost:11434/v1",
      "models": ["llama3"]
    }
  }
}
```

## 总结

- Provider 来源：**env → config → custom → api**
- 支持 **20+** 种内置 Provider
- Model Schema 定义 **能力、费用、限制**
- 支持 **API Key** 和 **OAuth** 两种认证方式

---

**上一篇**: [10-上下文压缩](./10-context-compaction.md)  
**下一篇**: [12-LLM流式处理](./12-llm-streaming.md)
