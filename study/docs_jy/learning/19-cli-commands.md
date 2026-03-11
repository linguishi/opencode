# CLI 命令

## 概述

OpenCode 提供了丰富的命令行接口，支持 TUI 模式、Headless 模式等多种使用方式。本章介绍 CLI 命令结构和使用方法。

## 核心概念

### 运行模式

| 模式 | 说明 | 用途 |
|------|------|------|
| TUI | 终端用户界面 | 交互式使用 |
| Headless | 无界面模式 | 脚本/自动化 |
| Server | HTTP 服务器 | API 访问 |

### 命令结构

```bash
opencode [options] [command]
```

## 架构设计

### 命令行参数

```bash
# 基本使用
opencode                    # 启动 TUI

# 常用选项
opencode -d                 # 启用调试模式
opencode -c /path/to/dir    # 指定工作目录
opencode -p "prompt"        # 非交互式运行

# 输出格式
opencode -p "..." -f json   # JSON 格式输出
opencode -p "..." -q        # 静默模式（无 spinner）
```

### 命令行选项

| 选项 | 短选项 | 说明 |
|------|--------|------|
| `--help` | `-h` | 显示帮助 |
| `--debug` | `-d` | 调试模式 |
| `--cwd` | `-c` | 工作目录 |
| `--prompt` | `-p` | 非交互式 prompt |
| `--output-format` | `-f` | 输出格式 (text/json) |
| `--quiet` | `-q` | 静默模式 |

### 命令流程

```mermaid
flowchart TD
    A[opencode] --> B{有 -p 参数?}
    
    B -->|是| C[Headless 模式]
    B -->|否| D{有 serve 命令?}
    
    D -->|是| E[Server 模式]
    D -->|否| F[TUI 模式]
    
    C --> G[执行单次 prompt]
    G --> H[输出结果]
    H --> I[退出]
    
    E --> J[启动 HTTP 服务器]
    J --> K[监听请求]
    
    F --> L[启动终端界面]
    L --> M[交互循环]
```

## 源码分析

### 关键文件

- `packages/opencode/src/cli/cmd/run.ts` - 主运行逻辑
- `packages/opencode/src/cli/cmd/serve.ts` - Server 模式

```typescript
// 待填充：分析 CLI 命令实现
```

### Yargs 命令定义

```typescript
// 命令定义示例
const cli = yargs
  .option('debug', {
    alias: 'd',
    type: 'boolean',
    description: 'Enable debug mode'
  })
  .option('cwd', {
    alias: 'c',
    type: 'string',
    description: 'Working directory'
  })
  .option('prompt', {
    alias: 'p',
    type: 'string',
    description: 'Run single prompt'
  })
  // ...
```

## 设计思考

### TUI vs Headless

| 模式 | 适用场景 | 优点 |
|------|----------|------|
| TUI | 日常开发 | 交互丰富 |
| Headless | CI/CD | 可自动化 |
| Server | 集成 | API 访问 |

### 输出格式选择

- **text**：人类可读，默认
- **json**：机器解析，脚本使用

### 权限处理

Headless 模式自动批准所有权限，避免交互等待。

## 实践练习

### 练习 1：基本使用

```bash
# 启动 TUI
opencode

# 指定目录
opencode -c /path/to/project

# 调试模式
opencode -d
```

### 练习 2：Headless 模式

```bash
# 单次 prompt
opencode -p "解释这个项目的结构"

# JSON 输出
opencode -p "列出所有函数" -f json

# 静默模式
opencode -p "..." -q > output.txt
```

### 练习 3：Server 模式

```bash
# 启动服务器
opencode serve

# 另一个终端调用 API
curl http://localhost:3000/api/prompt -d '{"message":"hello"}'
```

### 练习 4：管道集成

```bash
# 与其他命令集成
git diff | opencode -p "解释这些改动"

# 结果处理
opencode -p "生成 README" -f json | jq '.content'
```

## 总结

- 三种模式：**TUI、Headless、Server**
- 关键选项：**-d (debug)、-c (cwd)、-p (prompt)**
- 输出格式：**text (默认)、json**
- Headless 模式 **自动批准权限**

---

**上一篇**: [18-Plugin系统](./18-plugin-system.md)  
**下一篇**: [20-TUI架构](./20-tui-architecture.md)
