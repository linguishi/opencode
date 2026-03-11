# 上下文压缩 (Context Compaction)

## 概述

当对话历史超过模型的上下文窗口限制时，OpenCode 会自动触发上下文压缩，将旧内容摘要化以腾出空间继续对话。

## 核心概念

### Token 溢出检测

```typescript
interface TokenUsage {
  used: number;      // 已使用 token
  limit: number;     // 模型限制
  threshold: number; // 触发阈值 (默认 95%)
}

// 当 used >= limit * threshold 时触发压缩
```

### 压缩策略

1. **自动压缩**：达到阈值自动触发
2. **手动压缩**：用户主动触发（Compact Session 命令）

### 压缩过程

```
原始 Session (Token 超限)
    ↓ Compaction
新 Session (包含摘要 + 最近消息)
```

## 架构设计

### 压缩触发流程

```mermaid
flowchart TD
    A[处理循环中] --> B[计算 Token 使用量]
    B --> C{超过阈值?}
    
    C -->|否| D[继续正常处理]
    C -->|是| E[触发压缩]
    
    E --> F[调用 compaction Agent]
    F --> G[生成会话摘要]
    G --> H[裁剪旧工具输出]
    H --> I[创建新 Session]
    I --> J[设置 parentID]
    J --> K[切换到新 Session]
```

### 压缩内容结构

```mermaid
graph TB
    subgraph Before["压缩前"]
        Msg1["消息 1"]
        Msg2["消息 2"]
        Msg3["消息 3 (大量工具输出)"]
        Msg4["消息 4"]
        Msg5["消息 5"]
        Msg6["消息 6"]
    end
    
    subgraph After["压缩后"]
        Summary["摘要消息<br/>(概括 1-4 的内容)"]
        Msg5New["消息 5"]
        Msg6New["消息 6"]
    end
    
    Before -->|压缩| After
```

### 裁剪策略

| 内容类型 | 裁剪策略 |
|----------|----------|
| 用户消息 | 保留文本，移除大文件 |
| 工具输出 | 截断或摘要化 |
| 推理过程 | 可选保留 |
| 错误信息 | 保留关键信息 |

## 源码分析

### 关键文件

**压缩核心**: `packages/opencode/src/session/compaction.ts`

```typescript
// 待填充：分析压缩逻辑
```

### 关键函数

```typescript
// 检测是否需要压缩
export function shouldCompact(opts: {
  tokenUsage: TokenUsage;
  config: Config;
}): boolean {
  // 待填充
}

// 执行压缩
export async function compact(opts: {
  sessionID: string;
  agent: Agent;
}): Promise<Session> {
  // 待填充
}

// 生成摘要
async function generateSummary(messages: Message[]): Promise<string> {
  // 待填充
}
```

### Compaction Agent Prompt

```
packages/opencode/src/agent/prompt/compaction.txt
```

## 设计思考

### 为什么需要压缩？

1. **模型限制**：LLM 有上下文窗口限制
2. **成本控制**：减少 Token 使用降低费用
3. **性能优化**：更短的上下文处理更快

### 自动 vs 手动压缩

| 方式 | 触发条件 | 适用场景 |
|------|----------|----------|
| 自动 | 达到 95% 阈值 | 默认行为 |
| 手动 | 用户命令 | 主动清理 |

### 保留内容的选择

需要在信息完整性和 Token 节省之间权衡：

- **最近消息**：通常最相关，优先保留
- **重要工具调用**：如文件创建，保留结果
- **错误信息**：有助于理解上下文

### 压缩的局限性

1. **信息丢失**：细节可能在摘要中丢失
2. **上下文断裂**：新 Session 可能缺少背景
3. **摘要质量**：取决于 compaction Agent

## 实践练习

### 练习 1：触发自动压缩

1. 进行一个长对话
2. 观察 Token 使用量
3. 等待自动压缩触发

### 练习 2：使用手动压缩

```bash
# 在 OpenCode 中使用 Compact Session 命令
# 或按 Ctrl+K 打开命令面板选择 Compact Session
```

### 练习 3：分析压缩结果

1. 查看压缩前后的消息数量
2. 对比 parentID 关系
3. 检查摘要内容质量

### 练习 4：配置压缩参数

```json
// .opencode/config.json
{
  "autoCompact": true,
  "compactThreshold": 0.9  // 90% 触发
}
```

## 总结

- 当 Token 使用达到 **95% 阈值** 时自动触发压缩
- 支持 **自动** 和 **手动** 两种压缩模式
- 压缩过程：**裁剪旧工具输出** + **生成摘要** + **创建新 Session**
- 新 Session 通过 **parentID** 关联原 Session

---

**上一篇**: [09-处理循环](./09-processing-loop.md)  
**下一篇**: [11-Provider系统](./11-provider-system.md)
