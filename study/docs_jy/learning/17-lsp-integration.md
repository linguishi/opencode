# LSP 集成

## 概述

LSP (Language Server Protocol) 是一种标准化协议，用于提供代码智能功能。OpenCode 集成 LSP 以获取诊断信息、代码导航等能力。

## 核心概念

### LSP 功能

| 功能 | 说明 | 当前状态 |
|------|------|----------|
| Diagnostics | 错误和警告 | ✅ 已暴露 |
| Hover | 悬停信息 | 🔧 内部 |
| Definition | 定义跳转 | 🔧 内部 |
| References | 引用查找 | 🔧 内部 |
| Completions | 代码补全 | 🔧 内部 |
| Symbols | 符号搜索 | 🔧 内部 |

### 多语言支持

```json
{
  "lsp": {
    "go": { "command": "gopls" },
    "typescript": { "command": "typescript-language-server", "args": ["--stdio"] },
    "python": { "command": "pylsp" },
    "rust": { "command": "rust-analyzer" }
  }
}
```

### 文档操作

```typescript
// LSP 支持的文档操作
interface DocumentOperations {
  open(path: string): void;    // 打开文档
  close(path: string): void;   // 关闭文档
  update(path: string, content: string): void; // 更新内容
}
```

## 架构设计

### LSP 架构

```mermaid
graph TB
    subgraph OpenCode["OpenCode"]
        Client["LSP Client"]
        Diagnostics["diagnostics Tool"]
        FileWatch["文件监视器"]
    end
    
    subgraph Servers["LSP 服务器"]
        GoLSP["gopls<br/>Go"]
        TSLSP["typescript-language-server<br/>TypeScript"]
        PyLSP["pylsp<br/>Python"]
    end
    
    Client --> GoLSP
    Client --> TSLSP
    Client --> PyLSP
    
    FileWatch --> Client
    Diagnostics --> Client
```

### LSP 生命周期

```mermaid
sequenceDiagram
    participant Config as 配置
    participant OpenCode as OpenCode
    participant LSP as LSP Server
    
    Config->>OpenCode: lsp 配置
    OpenCode->>LSP: spawn & initialize
    LSP->>OpenCode: capabilities
    
    loop 文件操作
        OpenCode->>LSP: textDocument/didOpen
        OpenCode->>LSP: textDocument/didChange
        LSP->>OpenCode: textDocument/publishDiagnostics
    end
    
    OpenCode->>LSP: shutdown
    LSP->>OpenCode: exit
```

### Diagnostics 数据结构

```typescript
interface Diagnostic {
  // 位置
  range: {
    start: { line: number; character: number };
    end: { line: number; character: number };
  };
  
  // 严重程度
  severity: "error" | "warning" | "info" | "hint";
  
  // 信息
  message: string;
  source?: string;  // 如 "typescript", "eslint"
  code?: string;    // 错误代码
}
```

## 源码分析

### 关键文件

- `packages/opencode/src/lsp/index.ts` - LSP 管理
- `packages/opencode/src/lsp/client.ts` - LSP 客户端
- `packages/opencode/src/lsp/server.ts` - LSP 服务器封装

```typescript
// 待填充：分析 LSP 实现
```

### 关键函数

```typescript
// 启动 LSP 服务器
export async function startServer(config: LSPConfig): Promise<LSPServer> {
  // 待填充
}

// 获取诊断信息
export async function getDiagnostics(filePath: string): Promise<Diagnostic[]> {
  // 待填充
}

// 通知文件变更
export function notifyFileChange(filePath: string, content: string): void {
  // 待填充
}
```

## 设计思考

### 为什么集成 LSP？

1. **代码智能**：提供更准确的代码理解
2. **错误检测**：实时发现代码问题
3. **标准协议**：一次实现，支持多语言

### 仅暴露 Diagnostics 的原因

- **最有价值**：Agent 最需要知道代码错误
- **简化接口**：减少 Tool 复杂度
- **性能考虑**：避免过多 LSP 调用

### LSP vs 内置代码分析

| 方式 | 优点 | 缺点 |
|------|------|------|
| LSP | 准确、完整 | 需要安装服务器 |
| 内置分析 | 即开即用 | 功能有限 |

## 实践练习

### 练习 1：配置 LSP

```json
// .opencode/config.json
{
  "lsp": {
    "typescript": {
      "disabled": false,
      "command": "typescript-language-server",
      "args": ["--stdio"]
    }
  }
}
```

### 练习 2：使用 diagnostics Tool

在对话中让 Agent 检查文件的诊断信息：

```
请检查 src/index.ts 是否有任何错误或警告
```

### 练习 3：观察 LSP 通信

1. 启用 `debugLSP: true`
2. 观察 LSP 请求和响应
3. 理解通信协议

### 练习 4：安装语言服务器

```bash
# TypeScript
npm i -g typescript-language-server typescript

# Go
go install golang.org/x/tools/gopls@latest

# Python
pip install python-lsp-server
```

## 总结

- LSP 提供 **代码智能** 功能（诊断、跳转、补全等）
- 当前仅 **Diagnostics** 暴露给 Agent
- 支持 **多语言**：Go、TypeScript、Python 等
- 需要 **安装对应的语言服务器**

---

**上一篇**: [16-MCP集成](./16-mcp-integration.md)  
**下一篇**: [18-Plugin系统](./18-plugin-system.md)
