# 配置系统

## 概述

OpenCode 的配置系统是一个多层级、可扩展的配置管理方案。它支持从多个来源加载配置，并按优先级合并，最终形成运行时配置。

**核心文件**：[packages/opencode/src/config/config.ts](../packages/opencode/src/config/config.ts)

## 核心概念

| 概念 | 说明 |
|------|------|
| **配置层级** | 多个配置源按优先级合并（remote < global < custom < project） |
| **JSONC** | 支持注释的 JSON 格式 |
| **环境变量替换** | `{env:VAR}` 语法引用环境变量 |
| **文件引用** | `{file:path}` 语法引用外部文件内容 |
| **Markdown 配置** | Agent/Command 使用 Markdown + YAML frontmatter 定义 |

## 架构设计

### 配置加载流程

```
┌─────────────────────────────────────────────────────────────────────┐
│                        配置加载优先级（从低到高）                      │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  1. Remote/Well-known Config (最低优先级)                            │
│     └─ 从认证的远程服务器获取 /.well-known/opencode                   │
│                                                                     │
│  2. Global User Config                                              │
│     └─ ~/.config/opencode/opencode.json[c]                          │
│                                                                     │
│  3. Custom Config Path                                              │
│     └─ OPENCODE_CONFIG 环境变量指定的路径                            │
│                                                                     │
│  4. Project Config (最高优先级)                                      │
│     └─ 项目目录中的 opencode.json[c]                                 │
│                                                                     │
│  5. Inline Config Content (覆盖一切)                                 │
│     └─ OPENCODE_CONFIG_CONTENT 环境变量                              │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 配置目录结构

```
~/.config/opencode/              # 全局配置目录 (XDG_CONFIG_HOME)
├── opencode.json[c]             # 全局配置文件
├── agent/                       # 自定义 Agent
│   └── my-agent.md
├── command/                     # 自定义命令
│   └── my-command.md
├── plugin/                      # 本地插件
│   └── my-plugin.ts
└── tool/                        # 自定义 Tool
    └── my-tool.ts

<project>/.opencode/             # 项目级配置目录
├── opencode.json[c]             # 项目配置文件
├── agent/                       # 项目级 Agent
├── command/                     # 项目级命令
├── plugin/                      # 项目级插件
└── tool/                        # 项目级 Tool
```

### XDG 目录规范

OpenCode 遵循 XDG Base Directory 规范：

```typescript
// packages/opencode/src/global/index.ts
export namespace Global {
  export const Path = {
    home: os.homedir(),
    data: "~/.local/share/opencode",     // XDG_DATA_HOME
    cache: "~/.cache/opencode",          // XDG_CACHE_HOME
    config: "~/.config/opencode",        // XDG_CONFIG_HOME
    state: "~/.local/state/opencode",    // XDG_STATE_HOME
    bin: "~/.local/share/opencode/bin",
    log: "~/.local/share/opencode/log",
  }
}
```

## 源码分析

### 配置加载入口

```typescript
// packages/opencode/src/config/config.ts:38-187
export const state = Instance.state(async () => {
  let result: Info = {}

  // 1. 加载远程配置（最低优先级）
  for (const [key, value] of Object.entries(auth)) {
    if (value.type === "wellknown") {
      const response = await fetch(`${key}/.well-known/opencode`)
      const wellknown = await response.json()
      result = mergeConfigConcatArrays(result, await load(JSON.stringify(wellknown.config)))
    }
  }

  // 2. 加载全局配置
  result = mergeConfigConcatArrays(result, await global())

  // 3. 加载自定义路径配置
  if (Flag.OPENCODE_CONFIG) {
    result = mergeConfigConcatArrays(result, await loadFile(Flag.OPENCODE_CONFIG))
  }

  // 4. 加载项目配置（最高优先级）
  for (const file of ["opencode.jsonc", "opencode.json"]) {
    const found = await Filesystem.findUp(file, Instance.directory, Instance.worktree)
    for (const resolved of found.toReversed()) {
      result = mergeConfigConcatArrays(result, await loadFile(resolved))
    }
  }

  // 5. 内联配置覆盖一切
  if (Flag.OPENCODE_CONFIG_CONTENT) {
    result = mergeConfigConcatArrays(result, JSON.parse(Flag.OPENCODE_CONFIG_CONTENT))
  }

  // 加载 .opencode 目录中的 Agent、Command、Plugin
  for (const dir of directories) {
    result.command = mergeDeep(result.command ?? {}, await loadCommand(dir))
    result.agent = mergeDeep(result.agent, await loadAgent(dir))
    result.plugin.push(...(await loadPlugin(dir)))
  }

  return { config: result, directories }
})
```

### 配置合并策略

```typescript
// 自定义合并函数：数组字段拼接而非替换
function mergeConfigConcatArrays(target: Info, source: Info): Info {
  const merged = mergeDeep(target, source)

  // plugin 和 instructions 数组拼接并去重
  if (target.plugin && source.plugin) {
    merged.plugin = Array.from(new Set([...target.plugin, ...source.plugin]))
  }
  if (target.instructions && source.instructions) {
    merged.instructions = Array.from(new Set([...target.instructions, ...source.instructions]))
  }

  return merged
}
```

### 环境变量和文件引用

```typescript
// packages/opencode/src/config/config.ts:1092-1132
async function load(text: string, configFilepath: string) {
  // 1. 环境变量替换: {env:VAR_NAME}
  text = text.replace(/\{env:([^}]+)\}/g, (_, varName) => {
    return process.env[varName] || ""
  })

  // 2. 文件引用替换: {file:path}
  const fileMatches = text.match(/\{file:[^}]+\}/g)
  if (fileMatches) {
    for (const match of fileMatches) {
      let filePath = match.replace(/^\{file:/, "").replace(/\}$/, "")

      // 支持 ~ 展开
      if (filePath.startsWith("~/")) {
        filePath = path.join(os.homedir(), filePath.slice(2))
      }

      const resolvedPath = path.isAbsolute(filePath)
        ? filePath
        : path.resolve(configDir, filePath)

      const fileContent = await Bun.file(resolvedPath).text()
      text = text.replace(match, JSON.stringify(fileContent).slice(1, -1))
    }
  }

  // 3. 解析 JSONC
  const data = parseJsonc(text, errors, { allowTrailingComma: true })

  // 4. Zod 验证
  const parsed = Info.safeParse(data)
  if (parsed.success) return parsed.data

  throw new InvalidError({ path: configFilepath, issues: parsed.error.issues })
}
```

### Markdown 配置解析

Agent 和 Command 使用 Markdown 文件定义，包含 YAML frontmatter：

```typescript
// packages/opencode/src/config/markdown.ts
export namespace ConfigMarkdown {
  export async function parse(filePath: string) {
    const template = await Bun.file(filePath).text()
    const md = matter(template)  // 使用 gray-matter 解析
    return md  // { data: frontmatter, content: markdown内容 }
  }
}
```

**Agent Markdown 示例**：

```markdown
---
description: "专门用于代码审查的 Agent"
mode: subagent
temperature: 0.3
permission:
  edit: deny
  bash: deny
---

你是一个代码审查专家。你的任务是：
1. 分析代码质量
2. 发现潜在问题
3. 提供改进建议

请仔细审查用户提供的代码。
```

### Agent 加载

```typescript
// packages/opencode/src/config/config.ts:256-286
const AGENT_GLOB = new Bun.Glob("{agent,agents}/**/*.md")

async function loadAgent(dir: string) {
  const result: Record<string, Agent> = {}

  for await (const item of AGENT_GLOB.scan({ cwd: dir, absolute: true })) {
    const md = await ConfigMarkdown.parse(item)
    if (!md.data) continue

    // 从文件路径提取 Agent 名称
    const patterns = ["/.opencode/agent/", "/.opencode/agents/", "/agent/", "/agents/"]
    const file = rel(item, patterns) ?? path.basename(item)
    const agentName = trim(file)  // 去掉 .md 扩展名

    const config = {
      name: agentName,
      ...md.data,           // frontmatter 作为配置
      prompt: md.content.trim(),  // markdown 内容作为 prompt
    }

    const parsed = Agent.safeParse(config)
    if (parsed.success) {
      result[config.name] = parsed.data
    }
  }

  return result
}
```

### 配置 Schema (Zod)

```typescript
// packages/opencode/src/config/config.ts:840-1050
export const Info = z.object({
  $schema: z.string().optional(),

  // 基础配置
  theme: z.string().optional(),
  username: z.string().optional(),
  logLevel: Log.Level.optional(),

  // 模型配置
  model: z.string().optional(),           // "provider/model" 格式
  small_model: z.string().optional(),     // 用于标题生成等轻量任务
  default_agent: z.string().optional(),

  // Agent 配置
  agent: z.object({
    plan: Agent.optional(),
    build: Agent.optional(),
    general: Agent.optional(),
    explore: Agent.optional(),
    // ...
  }).catchall(Agent).optional(),

  // Provider 配置
  provider: z.record(z.string(), Provider).optional(),

  // MCP 配置
  mcp: z.record(z.string(), Mcp).optional(),

  // 权限配置
  permission: Permission.optional(),

  // 快捷键配置
  keybinds: Keybinds.optional(),

  // 插件
  plugin: z.string().array().optional(),

  // LSP 配置
  lsp: z.union([z.literal(false), z.record(...)]).optional(),

  // 实验性功能
  experimental: z.object({...}).optional(),
})
```

## 配置示例

### 基础配置 (opencode.json)

```jsonc
{
  "$schema": "https://opencode.ai/config.json",

  // 默认模型
  "model": "anthropic/claude-sonnet-4-20250514",
  "small_model": "anthropic/claude-haiku",

  // 主题
  "theme": "catppuccin-mocha",

  // 权限配置
  "permission": {
    "bash": "ask",           // 执行 shell 命令需要确认
    "edit": "allow",         // 允许编辑文件
    "external_directory": {  // 外部目录访问
      "/tmp/*": "allow",
      "*": "deny"
    }
  },

  // Agent 配置
  "agent": {
    "build": {
      "temperature": 0.7,
      "steps": 50
    }
  },

  // MCP 服务器
  "mcp": {
    "filesystem": {
      "type": "local",
      "command": ["npx", "-y", "@modelcontextprotocol/server-filesystem", "/path/to/dir"]
    }
  }
}
```

### 使用环境变量

```jsonc
{
  "provider": {
    "openai": {
      "options": {
        "apiKey": "{env:OPENAI_API_KEY}"
      }
    }
  }
}
```

### 使用文件引用

```jsonc
{
  "agent": {
    "custom": {
      "prompt": "{file:./prompts/custom-agent.txt}"
    }
  }
}
```

## 设计思考

### 为什么使用多层级配置？

1. **灵活性**：用户可以在全局设置默认值，在项目中覆盖
2. **团队协作**：项目配置可以提交到版本控制，团队共享
3. **企业支持**：远程配置支持企业统一管理

### 为什么使用 JSONC？

1. **注释支持**：配置文件可以添加注释说明
2. **尾逗号**：减少编辑时的语法错误
3. **兼容性**：与 JSON 高度兼容

### 为什么 Agent 使用 Markdown？

1. **可读性**：Prompt 通常是长文本，Markdown 更易读
2. **分离关注点**：frontmatter 存配置，内容存 prompt
3. **编辑器支持**：Markdown 有良好的编辑器支持

### 数组合并 vs 替换

```typescript
// 插件和指令使用拼接策略
// 全局: ["plugin-a"]
// 项目: ["plugin-b"]
// 结果: ["plugin-a", "plugin-b"]  ✓ 拼接

// 其他配置使用覆盖策略
// 全局: { model: "gpt-4" }
// 项目: { model: "claude-3" }
// 结果: { model: "claude-3" }  ✓ 覆盖
```

## 实践练习

### 练习 1：查看当前配置

```bash
# 运行 opencode 并查看加载的配置
bun dev
# 在 TUI 中按 <leader>s 查看状态
```

### 练习 2：创建项目配置

```bash
# 在项目根目录创建配置
mkdir -p .opencode
cat > .opencode/opencode.json << 'EOF'
{
  "$schema": "https://opencode.ai/config.json",
  "model": "anthropic/claude-sonnet-4-20250514",
  "permission": {
    "bash": "ask"
  }
}
EOF
```

### 练习 3：创建自定义 Agent

```bash
# 创建一个代码审查 Agent
mkdir -p .opencode/agent
cat > .opencode/agent/reviewer.md << 'EOF'
---
description: "代码审查专家"
mode: subagent
temperature: 0.3
permission:
  edit: deny
  bash: deny
---

你是一个代码审查专家。请仔细分析代码，关注：
1. 代码质量和可读性
2. 潜在的 bug 和安全问题
3. 性能优化建议
4. 最佳实践遵循情况
EOF
```

### 练习 4：调试配置加载

```typescript
// 在 config.ts 中添加日志
const log = Log.create({ service: "config" })
log.info("loading", { path: filepath })
```

## 常见问题

### Q: 配置不生效？

1. 检查文件路径是否正确
2. 检查 JSON 语法是否正确
3. 查看日志确认配置是否被加载

### Q: 如何查看最终合并的配置？

```typescript
import { Config } from "./config/config"
const config = await Config.get()
console.log(config)
```

### Q: 环境变量替换不工作？

确保环境变量已设置：
```bash
export MY_VAR="value"
# 然后在配置中使用 {env:MY_VAR}
```

## 总结

- 配置系统支持 **多层级合并**：remote → global → custom → project
- 使用 **JSONC** 格式，支持注释和尾逗号
- 支持 **环境变量** `{env:VAR}` 和 **文件引用** `{file:path}`
- Agent/Command 使用 **Markdown + YAML frontmatter** 定义
- 所有配置通过 **Zod schema** 验证
- 遵循 **XDG 目录规范**

## 下一步

继续学习 [03-event-bus.md](03-event-bus.md) - 事件总线
