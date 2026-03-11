# Prompt 工程

## 概述

Prompt 是 Agent 行为的核心驱动力。OpenCode 采用模块化的 Prompt 设计，支持 Provider 特定优化和自定义指令加载。

## 核心概念

### System Prompt 结构

```
┌─────────────────────────────────┐
│         Header                  │  ← 基础信息（时间、目录等）
├─────────────────────────────────┤
│     Provider Prompt             │  ← Provider 特定优化 Prompt
├─────────────────────────────────┤
│     Custom Prompts              │  ← 用户自定义指令
│   - AGENTS.md                   │
│   - CLAUDE.md / OPENAI.md       │
│   - CONTEXT.md                  │
└─────────────────────────────────┘
```

### Provider 特定 Prompt

不同的 AI Provider 有不同的 Prompt 模板：

- `anthropic.txt` - Claude 模型优化
- `openai.txt` - GPT 模型优化
- `gemini.txt` - Gemini 模型优化

### 自定义指令文件

OpenCode 会自动加载项目中的以下文件作为自定义指令：

| 文件 | 作用 | 加载条件 |
|------|------|----------|
| `AGENTS.md` | 通用 Agent 指令 | 始终加载 |
| `CLAUDE.md` | Claude 专用指令 | 使用 Claude 时 |
| `OPENAI.md` | OpenAI 专用指令 | 使用 OpenAI 时 |
| `CONTEXT.md` | 项目上下文 | 始终加载 |

## 架构设计

### Prompt 构建流程

```mermaid
flowchart TD
    A[开始构建 Prompt] --> B[生成 Header]
    B --> C{检测 Provider}
    C -->|Anthropic| D1[加载 anthropic.txt]
    C -->|OpenAI| D2[加载 openai.txt]
    C -->|Google| D3[加载 gemini.txt]
    
    D1 --> E[查找自定义指令]
    D2 --> E
    D3 --> E
    
    E --> F{存在 AGENTS.md?}
    F -->|是| G1[加载 AGENTS.md]
    F -->|否| G2[跳过]
    
    G1 --> H{Provider 专用文件?}
    G2 --> H
    
    H -->|CLAUDE.md| I1[加载 CLAUDE.md]
    H -->|OPENAI.md| I2[加载 OPENAI.md]
    H -->|无| I3[跳过]
    
    I1 --> J[拼接最终 Prompt]
    I2 --> J
    I3 --> J
```

### 内置 Prompt 模板

```
packages/opencode/src/agent/prompt/
├── explore.txt      # explore Agent 专用
├── compaction.txt   # 上下文压缩 Agent
├── summary.txt      # 摘要生成 Agent
└── title.txt        # 标题生成 Agent
```

## 源码分析

### 关键文件

**System Prompt 构建**: `packages/opencode/src/session/system.ts`

```typescript
// 待填充：分析 System Prompt 构建逻辑
```

**Prompt 模板文件**:

```typescript
// explore.txt 示例
// 待填充：分析 explore Agent 的 Prompt
```

### 关键函数

```typescript
// buildSystemPrompt() 实现
export async function buildSystemPrompt(opts: {
  agent: AgentDefinition;
  provider: string;
  cwd: string;
}): Promise<string> {
  // 待填充
}
```

## 设计思考

### 为什么需要 Provider 特定 Prompt？

不同模型对 Prompt 的响应方式不同：

| Provider | 特点 | Prompt 优化 |
|----------|------|-------------|
| Claude | 擅长长上下文 | 更详细的指令 |
| GPT-4 | 擅长推理 | 结构化输出 |
| Gemini | 多模态能力 | 代码解释更多 |

### Prompt 设计原则

1. **明确角色**：清楚定义 Agent 的身份和能力
2. **具体指令**：避免模糊的表述
3. **示例驱动**：提供 few-shot 示例
4. **约束边界**：明确不该做什么

### AGENTS.md vs CLAUDE.md 的选择

- **AGENTS.md**：项目通用指令，所有模型共享
- **CLAUDE.md**：仅在使用 Claude 时加载，可以利用 Claude 特有能力

## 实践练习

### 练习 1：查看内置 Prompt

```bash
# 查看 explore Agent 的 Prompt
cat packages/opencode/src/agent/prompt/explore.txt

# 查看 compaction Agent 的 Prompt
cat packages/opencode/src/agent/prompt/compaction.txt
```

### 练习 2：创建 AGENTS.md

```markdown
# AGENTS.md

## 项目背景
这是一个 TypeScript 项目，使用 Bun 作为运行时。

## 代码规范
- 使用 ESM 模块
- 优先使用函数式编程
- 变量命名使用 camelCase

## 禁止事项
- 不要修改 package.json 的依赖版本
- 不要删除注释
```

### 练习 3：调试 Prompt 构建

1. 在 `system.ts` 的 `buildSystemPrompt` 设置断点
2. 观察各个部分如何组合
3. 打印最终的 System Prompt

### 练习 4：对比不同 Provider 的 Prompt

分别使用 Claude 和 OpenAI，对比它们的 System Prompt 有何不同。

## 总结

- System Prompt 由 **Header + Provider Prompt + Custom Prompts** 构成
- 支持 **Provider 特定优化**（anthropic/openai/gemini）
- 自动加载 **AGENTS.md、CLAUDE.md、CONTEXT.md** 等自定义文件
- 不同 Agent 类型（explore/compaction）有 **专用 Prompt**

---

**上一篇**: [04-Agent系统](./04-agent-system.md)  
**下一篇**: [06-权限系统](./06-permission-system.md)
