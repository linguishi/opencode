# 配置系统

## 概述

OpenCode 的配置系统负责加载、合并和验证配置。它支持多级配置来源，使用 Zod 进行类型验证，并支持环境变量替换和文件引用。

## 核心概念

### 配置层级

配置按以下优先级加载和合并（后者覆盖前者）：

```
remote → global → custom → project
```

1. **remote**: 远程配置（如云端同步）
2. **global**: 用户全局配置 (`~/.opencode/config.json`)
3. **custom**: 自定义路径配置
4. **project**: 项目本地配置 (`.opencode/config.json`)

### 动态值替换

配置支持两种动态值：

```json
{
  "apiKey": "{env:OPENAI_API_KEY}",
  "prompt": "{file:.opencode/system-prompt.txt}"
}
```

- `{env:VAR}` - 环境变量替换
- `{file:path}` - 文件内容引用

### Zod Schema 验证

所有配置都通过 Zod schema 进行类型验证：

```typescript
const ConfigSchema = z.object({
  providers: z.record(ProviderSchema),
  agents: z.record(AgentSchema),
  // ...
});
```

## 架构设计

### 配置加载流程

```mermaid
flowchart TD
    A[启动 OpenCode] --> B[读取 remote 配置]
    B --> C[读取 global 配置]
    C --> D[读取 custom 配置]
    D --> E[读取 project 配置]
    E --> F[深度合并配置]
    F --> G[解析动态值]
    G --> H{Zod 验证}
    H -->|通过| I[返回配置对象]
    H -->|失败| J[抛出验证错误]
```

### 配置文件结构

```typescript
interface Config {
  // Provider 配置
  providers: Record<string, ProviderConfig>;
  
  // Agent 配置
  agents: Record<string, AgentConfig>;
  
  // 自定义命令
  commands: Record<string, CommandConfig>;
  
  // Plugin 配置
  plugins: Record<string, PluginConfig>;
  
  // MCP 服务器
  mcpServers: Record<string, MCPServerConfig>;
  
  // LSP 服务器
  lsp: Record<string, LSPConfig>;
  
  // 其他设置
  debug: boolean;
  autoCompact: boolean;
  // ...
}
```

### `.opencode/` 目录结构

```
.opencode/
├── config.json        # 项目配置
├── agents/            # 自定义 Agent
│   └── my-agent.json
├── tool/              # 自定义 Tool
│   └── my-tool.ts
├── commands/          # 自定义命令
│   └── prime-context.md
└── prompts/           # 自定义 Prompt
    └── system.txt
```

## 源码分析

### 关键文件

**配置核心**: `packages/opencode/src/config/config.ts`

```typescript
// 待填充：分析配置加载逻辑
```

### 配置合并算法

```typescript
// 深度合并示例
function deepMerge(base: Config, override: Config): Config {
  // 待填充：分析合并策略
}
```

### 环境变量解析

```typescript
// {env:VAR} 替换逻辑
function resolveEnvVars(value: string): string {
  return value.replace(/\{env:(\w+)\}/g, (_, name) => {
    return process.env[name] ?? '';
  });
}
```

## 设计思考

### 为什么采用多级配置？

1. **灵活性**：项目级覆盖全局配置
2. **安全性**：敏感信息可以放在全局配置
3. **团队协作**：项目配置可以提交到版本控制

### 为什么使用 Zod？

1. **类型推断**：自动生成 TypeScript 类型
2. **运行时验证**：确保配置格式正确
3. **错误信息友好**：详细的验证错误提示

### 环境变量 vs 直接写入配置

| 方式 | 优点 | 缺点 |
|------|------|------|
| `{env:VAR}` | 安全、环境隔离 | 需要预先设置 |
| 直接写入 | 简单、即开即用 | 可能泄露密钥 |

## 实践练习

### 练习 1：创建项目配置

```bash
# 创建配置目录
mkdir -p .opencode

# 创建基础配置
cat > .opencode/config.json << 'EOF'
{
  "providers": {
    "openai": {
      "apiKey": "{env:OPENAI_API_KEY}"
    }
  },
  "agents": {
    "coder": {
      "model": "gpt-4o"
    }
  }
}
EOF
```

### 练习 2：调试配置加载

1. 在 `config.ts` 的 `load()` 函数设置断点
2. 观察每一层配置的加载顺序
3. 观察合并后的最终配置

### 练习 3：添加自定义 Agent 配置

在 `.opencode/agents/` 目录创建自定义 Agent 配置文件。

## 总结

- 配置采用 **四级层次结构**：remote → global → custom → project
- 支持 `{env:VAR}` 和 `{file:path}` **动态值替换**
- 使用 **Zod** 进行类型验证和推断
- 自定义 Agent/Tool/Command 从 `.opencode/` 目录加载

---

**上一篇**: [01-架构总览](./01-architecture-overview.md)  
**下一篇**: [03-事件总线](./03-event-bus.md)
