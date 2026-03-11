# 输出截断

## 概述

当 Tool 输出内容过大时，OpenCode 会自动截断以避免消耗过多 Token 和影响性能。本章介绍输出处理的策略和机制。

## 核心概念

### 截断阈值

```typescript
const TRUNCATION_THRESHOLDS = {
  lines: 2000,      // 最大行数
  bytes: 50 * 1024, // 50KB
};
```

### 截断策略

| 输出类型 | 策略 | 说明 |
|----------|------|------|
| 文件内容 | 头尾保留 | 保留开头和结尾 |
| 命令输出 | 尾部保留 | 保留最新输出 |
| 搜索结果 | 计数限制 | 限制结果数量 |
| 错误信息 | 完整保留 | 不截断错误 |

### 大输出处理

超过阈值的输出会被写入临时文件：

```
原始输出 (100KB)
    ↓ 超过阈值
截断摘要 + 临时文件路径
```

## 架构设计

### 截断处理流程

```mermaid
flowchart TD
    A[Tool 执行完成] --> B[获取输出]
    B --> C{检查大小}
    
    C -->|行数 > 2000| D[行数截断]
    C -->|字节 > 50KB| E[字节截断]
    C -->|正常| F[直接返回]
    
    D --> G{仍然过大?}
    E --> G
    
    G -->|是| H[写入临时文件]
    G -->|否| I[返回截断内容]
    
    H --> J[返回摘要 + 路径]
```

### 截断内容结构

```
┌────────────────────────────────┐
│         保留的头部              │
│   (前 N 行或 N 字节)            │
├────────────────────────────────┤
│                                │
│   ... [截断 X 行/字节] ...      │
│                                │
├────────────────────────────────┤
│         保留的尾部              │
│   (后 M 行或 M 字节)            │
└────────────────────────────────┘
```

### 不同 Tool 的截断行为

```mermaid
graph TB
    subgraph ReadTool["read Tool"]
        Read["文件读取"] --> ReadLimit["分页 limit 参数"]
    end
    
    subgraph BashTool["bash Tool"]
        Bash["命令执行"] --> BashTrunc["保留尾部输出"]
    end
    
    subgraph GrepTool["grep Tool"]
        Grep["搜索结果"] --> GrepLimit["限制匹配数量"]
    end
    
    subgraph GlobTool["glob Tool"]
        Glob["文件列表"] --> GlobLimit["限制文件数量"]
    end
```

## 源码分析

### 关键文件

**截断核心**: `packages/opencode/src/tool/truncation.ts`

```typescript
// 待填充：分析截断逻辑
```

### 关键函数

```typescript
// 检查是否需要截断
export function shouldTruncate(output: string): boolean {
  const lines = output.split('\n').length;
  const bytes = Buffer.byteLength(output);
  return lines > 2000 || bytes > 50 * 1024;
}

// 执行截断
export function truncate(output: string, opts: TruncateOptions): TruncateResult {
  // 待填充
}

// 写入临时文件
async function writeToTempFile(content: string): Promise<string> {
  // 待填充
}
```

### 截断消息格式

```
[Output truncated: 10,000 lines → 2,000 lines]
Full output saved to: /tmp/opencode-output-abc123.txt

--- First 1000 lines ---
...content...

--- Last 1000 lines ---
...content...
```

## 设计思考

### 为什么需要截断？

1. **Token 成本**：大输出消耗大量 Token
2. **模型限制**：上下文窗口有限
3. **性能**：减少处理和传输时间

### 阈值的选择

| 参数 | 当前值 | 考量 |
|------|--------|------|
| 行数 | 2000 | 大多数代码文件 |
| 字节 | 50KB | 避免过大 Token |

### 保留头尾 vs 只保留尾部

| 策略 | 适用场景 | 优点 |
|------|----------|------|
| 头尾 | 文件内容 | 看到结构和结尾 |
| 只尾 | 命令输出 | 最新状态重要 |

## 实践练习

### 练习 1：触发截断

```bash
# 读取一个大文件触发截断
# 观察截断后的输出格式
```

### 练习 2：分析临时文件

1. 触发一个产生大输出的命令
2. 找到生成的临时文件
3. 对比截断内容和完整内容

### 练习 3：调整阈值

修改配置测试不同阈值的效果。

### 练习 4：查看截断统计

观察截断日志，了解截断发生的频率。

## 总结

- 截断阈值：**2000 行** 或 **50KB**
- 策略：**头尾保留**（文件）、**尾部保留**（命令）
- 大输出 **写入临时文件**
- 错误信息 **不截断**

---

**上一篇**: [14-内置Tool](./14-builtin-tools.md)  
**下一篇**: [16-MCP集成](./16-mcp-integration.md)
