# Agent 系统

## 概述

Agent 是 OpenCode 的核心概念，代表一个具有特定能力和行为的 AI 助手。每个 Agent 有自己的模型配置、权限设置和 Prompt 模板。

## 核心概念

### Agent 类型

OpenCode 定义了两种主要的 Agent 类型：

1. **primary** - 主 Agent，直接与用户交互
   - `build` - 完整权限开发 Agent
   - `plan` - 只读分析 Agent

2. **subagent** - 子 Agent，由主 Agent 调用
   - `general` - 多步骤任务子 Agent
   - `explore` - 快速代码探索子 Agent

### 隐藏 Agent

还有一些系统内部使用的隐藏 Agent：

- `compaction` - 上下文压缩 Agent
- `title` - 会话标题生成 Agent
- `summary` - 内容摘要 Agent

### Agent 属性

```typescript
interface AgentDefinition {
  // 基本信息
  name: string;           // Agent 名称
  mode: "primary" | "subagent";  // Agent 类型
  
  // 模型配置
  model: string;          // 使用的模型
  temperature?: number;   // 温度参数
  maxTokens?: number;     // 最大 token 数
  
  // 权限配置
  permission: PermissionConfig;
  
  // Prompt 配置
  prompt: string;         // System Prompt
  
  // 执行限制
  steps?: number;         // 最大步骤数
}
```

## 架构设计

### 内置 Agent 对比

```mermaid
graph TB
    subgraph Primary["主 Agent"]
        Build["build<br/>完整权限开发"]
        Plan["plan<br/>只读分析"]
    end
    
    subgraph SubAgent["子 Agent"]
        General["general<br/>多步骤任务"]
        Explore["explore<br/>快速探索"]
    end
    
    subgraph Hidden["隐藏 Agent"]
        Compact["compaction<br/>上下文压缩"]
        Title["title<br/>标题生成"]
        Summary["summary<br/>内容摘要"]
    end
    
    Build -->|调用| General
    Build -->|调用| Explore
    Plan -->|调用| Explore
```

### Agent 权限矩阵

| Agent | 文件读取 | 文件写入 | Bash 执行 | 子 Agent |
|-------|----------|----------|-----------|----------|
| build | ✅ | ✅ | ✅ | ✅ |
| plan  | ✅ | ❌ | 询问 | ✅ |
| general | ✅ | ✅ | ✅ | ❌ |
| explore | ✅ | ❌ | ❌ | ❌ |

### Agent 执行流程

```mermaid
sequenceDiagram
    participant User as 用户
    participant Primary as 主 Agent (build)
    participant Session as Session
    participant SubAgent as 子 Agent (general)
    
    User->>Primary: 发送消息
    Primary->>Session: 创建/更新 Session
    Primary->>Primary: 生成响应
    
    alt 需要复杂任务
        Primary->>SubAgent: 调用子 Agent
        SubAgent->>SubAgent: 执行多步骤任务
        SubAgent-->>Primary: 返回结果
    end
    
    Primary-->>User: 返回响应
```

## 源码分析

### 关键文件

**Agent 核心定义**: `packages/opencode/src/agent/agent.ts`

```typescript
// 待填充：分析 Agent 定义和加载逻辑
```

### Agent 配置示例

```json
// build Agent 配置
{
  "name": "build",
  "mode": "primary",
  "model": "claude-3.7-sonnet",
  "temperature": 0.7,
  "permission": {
    "read": { "action": "allow" },
    "write": { "action": "allow" },
    "bash": { "action": "allow" }
  }
}
```

```json
// plan Agent 配置
{
  "name": "plan",
  "mode": "primary",
  "model": "claude-3.7-sonnet",
  "permission": {
    "read": { "action": "allow" },
    "write": { "action": "deny" },
    "bash": { "action": "ask" }
  }
}
```

## 设计思考

### 为什么区分 Primary 和 SubAgent？

1. **职责分离**：主 Agent 处理用户交互，子 Agent 处理特定任务
2. **权限隔离**：子 Agent 可以有更受限的权限
3. **资源管理**：子 Agent 可以使用不同的模型配置

### build vs plan 的设计意图

| 场景 | 推荐 Agent | 原因 |
|------|------------|------|
| 实际开发 | build | 需要完整的读写权限 |
| 代码审查 | plan | 只需查看，避免误修改 |
| 学习代码库 | plan | 安全地探索代码 |
| 重构代码 | build | 需要修改文件 |

### 子 Agent 的使用场景

- **general**: 需要多个工具配合的复杂任务
- **explore**: 快速查找代码，不需要修改

## 实践练习

### 练习 1：切换 Agent

在 OpenCode TUI 中按 `Tab` 键切换 build 和 plan Agent，观察权限的变化。

### 练习 2：创建自定义 Agent

在 `.opencode/agents/` 目录创建自定义 Agent：

```json
// .opencode/agents/reviewer.json
{
  "name": "reviewer",
  "mode": "primary",
  "model": "claude-3.7-sonnet",
  "permission": {
    "read": { "action": "allow" },
    "write": { "action": "deny" },
    "bash": { "action": "deny" }
  },
  "prompt": "You are a code reviewer. Focus on code quality, security, and best practices."
}
```

### 练习 3：调用子 Agent

使用 `@general` 语法调用子 Agent：

```
@general 请帮我分析这个项目的目录结构并生成文档
```

## 总结

- Agent 分为 **primary** (用户交互) 和 **subagent** (任务执行)
- 内置 Agent：**build** (完整权限)、**plan** (只读)、**general** (多步骤)、**explore** (快速探索)
- 每个 Agent 有独立的 **模型**、**权限** 和 **Prompt** 配置
- 可以在 `.opencode/agents/` 创建 **自定义 Agent**

---

**上一篇**: [03-事件总线](./03-event-bus.md)  
**下一篇**: [05-Prompt工程](./05-prompt-engineering.md)
