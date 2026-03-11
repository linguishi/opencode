# 内置 Tool 参考

## 概述

OpenCode 提供了一套完整的内置 Tool，覆盖文件操作、代码搜索、命令执行等常见场景。本章详细介绍每个内置 Tool 的功能和使用方法。

## 核心 Tool 列表

| Tool | 功能 | 权限 |
|------|------|------|
| `read` | 读取文件内容 | read |
| `write` | 写入文件内容 | write |
| `edit` | 编辑文件（智能替换） | write |
| `patch` | 应用 diff 补丁 | write |
| `glob` | 文件名匹配搜索 | read |
| `grep` | 文件内容搜索 | read |
| `ls` | 列出目录内容 | read |
| `bash` | 执行 Shell 命令 | bash |
| `task` | 调用子 Agent | subagent |
| `question` | 询问用户 | none |
| `fetch` | 获取 URL 内容 | fetch |
| `diagnostics` | 获取 LSP 诊断 | none |

## 文件操作 Tool

### read

读取文件内容，支持分页：

```typescript
// 参数
{
  file_path: string;     // 文件路径
  offset?: number;       // 起始行
  limit?: number;        // 读取行数
}

// 示例
{ file_path: "src/index.ts", offset: 0, limit: 100 }
```

### write

创建或覆盖文件：

```typescript
// 参数
{
  file_path: string;     // 文件路径
  content: string;       // 文件内容
}

// 示例
{ file_path: "README.md", content: "# My Project\n..." }
```

### edit ⭐

智能编辑文件，支持 9 种回退策略：

```typescript
// 参数
{
  file_path: string;     // 文件路径
  old_string: string;    // 要替换的内容
  new_string: string;    // 新内容
}

// 示例
{
  file_path: "src/utils.ts",
  old_string: "function old() {}",
  new_string: "function new() {}"
}
```

**9 种回退策略**：

1. 精确匹配
2. 忽略空白差异
3. 忽略缩进
4. 模糊匹配
5. 行号范围
6. 正则匹配
7. AST 节点匹配
8. 相似度匹配
9. 最后手段：全文替换

### patch

应用 unified diff 格式的补丁：

```typescript
// 参数
{
  file_path: string;     // 文件路径
  diff: string;          // diff 内容
}

// 示例
{
  file_path: "src/index.ts",
  diff: `--- a/src/index.ts
+++ b/src/index.ts
@@ -1,3 +1,3 @@
-old line
+new line`
}
```

## 搜索 Tool

### glob

按文件名模式搜索：

```typescript
// 参数
{
  pattern: string;       // glob 模式
  path?: string;         // 搜索目录
}

// 示例
{ pattern: "**/*.ts", path: "src/" }
```

### grep

搜索文件内容：

```typescript
// 参数
{
  pattern: string;       // 搜索模式
  path?: string;         // 搜索目录
  include?: string[];    // 包含的文件模式
  literal_text?: boolean; // 是否字面匹配
}

// 示例
{
  pattern: "function.*export",
  path: "src/",
  include: ["*.ts"]
}
```

### ls

列出目录内容：

```typescript
// 参数
{
  path?: string;         // 目录路径
  ignore?: string[];     // 忽略的模式
}

// 示例
{ path: "src/", ignore: ["node_modules"] }
```

## 执行 Tool

### bash

执行 Shell 命令：

```typescript
// 参数
{
  command: string;       // 命令
  timeout?: number;      // 超时（毫秒）
}

// 示例
{ command: "npm run build", timeout: 60000 }
```

**Tree-sitter 解析**：

OpenCode 使用 Tree-sitter 解析 bash 命令，识别潜在危险操作：

- 删除命令 (`rm`)
- 系统修改 (`sudo`)
- 网络请求 (`curl`, `wget`)

### task

调用子 Agent 执行任务：

```typescript
// 参数
{
  prompt: string;        // 任务描述
}

// 示例
{ prompt: "分析项目结构并生成文档" }
```

## 其他 Tool

### question

询问用户获取输入：

```typescript
// 参数
{
  question: string;      // 问题内容
}

// 示例
{ question: "你想使用哪个数据库？" }
```

### fetch

获取 URL 内容：

```typescript
// 参数
{
  url: string;           // URL
  format: "text" | "html" | "markdown";
  timeout?: number;
}

// 示例
{ url: "https://api.example.com/data", format: "text" }
```

### diagnostics

获取 LSP 诊断信息：

```typescript
// 参数
{
  file_path?: string;    // 文件路径（可选）
}

// 示例
{ file_path: "src/index.ts" }
```

## 源码分析

### 关键文件

- `packages/opencode/src/tool/bash.ts` - Shell 执行
- `packages/opencode/src/tool/read.ts` - 文件读取
- `packages/opencode/src/tool/edit.ts` - 文件编辑
- `packages/opencode/src/tool/write.ts` - 文件写入
- `packages/opencode/src/tool/task.ts` - 子 Agent 调用
- `packages/opencode/src/tool/grep.ts` - 内容搜索
- `packages/opencode/src/tool/glob.ts` - 文件匹配

## 实践练习

### 练习 1：分析 edit Tool 的回退策略

查看 `edit.ts` 源码，理解 9 种回退策略的实现。

### 练习 2：测试 bash Tool 的命令解析

```bash
# 触发一个 bash 调用
# 观察 Tree-sitter 如何解析命令
```

### 练习 3：对比 write vs edit

- 使用 write 覆盖整个文件
- 使用 edit 修改部分内容
- 理解两者的适用场景

### 练习 4：使用 task 调用子 Agent

在对话中使用 `@general` 调用子 Agent 执行复杂任务。

## 总结

- **文件操作**：read、write、edit (9种回退策略)、patch
- **搜索**：glob (文件名)、grep (内容)、ls (目录)
- **执行**：bash (命令)、task (子 Agent)
- **交互**：question (用户输入)、fetch (URL)、diagnostics (LSP)

---

**上一篇**: [13-Tool架构](./13-tool-architecture.md)  
**下一篇**: [15-输出截断](./15-output-truncation.md)
