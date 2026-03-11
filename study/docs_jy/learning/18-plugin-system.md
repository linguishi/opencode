# Plugin 系统

## 概述

Plugin 系统允许通过 npm 包或本地文件扩展 OpenCode 的功能。Plugin 可以提供 Tool、Hook、Provider 等扩展能力。

## 核心概念

### Plugin 来源

| 来源 | 说明 | 示例 |
|------|------|------|
| npm 包 | 发布到 npm 的插件 | `@opencode/plugin-xxx` |
| 本地文件 | 项目本地的插件 | `.opencode/plugin/xxx.ts` |

### 内置 Plugin

```typescript
const BUILTIN_PLUGINS = [
  "copilot-auth",      // GitHub Copilot 认证
  "anthropic-auth",    // Anthropic OAuth
  "gitlab-auth",       // GitLab 认证
];
```

### Plugin 结构

```typescript
interface Plugin {
  // 标识
  name: string;
  version: string;
  
  // 扩展能力
  tools?: Tool[];           // 提供的 Tool
  hooks?: Hook[];           // 注册的 Hook
  providers?: Provider[];   // 提供的 Provider
  
  // 生命周期
  init?: () => Promise<void>;
  destroy?: () => Promise<void>;
}
```

## 架构设计

### Plugin 加载流程

```mermaid
flowchart TD
    A[启动 OpenCode] --> B[读取 plugins 配置]
    B --> C[加载内置 Plugin]
    C --> D[解析 npm 包]
    D --> E[加载本地文件]
    E --> F[调用 init()]
    F --> G[注册 Tools]
    G --> H[注册 Hooks]
    H --> I[注册 Providers]
```

### Hook 系统

```mermaid
sequenceDiagram
    participant OpenCode as OpenCode
    participant Hook as Hook 系统
    participant Plugin as Plugin
    
    OpenCode->>Hook: trigger("before-llm-call")
    Hook->>Plugin: 调用注册的 handler
    Plugin->>Hook: 返回修改后的数据
    Hook->>OpenCode: 继续执行
```

### Hook 触发点

| Hook | 触发时机 | 用途 |
|------|----------|------|
| `before-llm-call` | LLM 调用前 | 修改请求 |
| `after-llm-call` | LLM 调用后 | 处理响应 |
| `before-tool-execute` | Tool 执行前 | 验证参数 |
| `after-tool-execute` | Tool 执行后 | 处理结果 |
| `on-session-create` | Session 创建 | 初始化 |

## 源码分析

### 关键文件

**Plugin 核心**: `packages/opencode/src/plugin/index.ts`

```typescript
// 待填充：分析 Plugin 加载和管理逻辑
```

### 关键函数

```typescript
// 加载 Plugin
export async function load(config: PluginConfig): Promise<Plugin> {
  // 待填充
}

// 注册 Hook
export function registerHook(name: string, handler: HookHandler): void {
  // 待填充
}

// 触发 Hook
export async function trigger<T>(name: string, data: T): Promise<T> {
  // 待填充
}
```

### Plugin 开发示例

```typescript
// my-plugin.ts
import { Plugin, Tool } from "opencode";

const myTool: Tool = {
  id: "my-custom-tool",
  parameters: z.object({
    input: z.string()
  }),
  execute: async (ctx, { input }) => {
    return { text: `Processed: ${input}` };
  }
};

export default {
  name: "my-plugin",
  version: "1.0.0",
  tools: [myTool],
  hooks: [
    {
      name: "before-llm-call",
      handler: async (data) => {
        console.log("LLM call starting...");
        return data;
      }
    }
  ],
  init: async () => {
    console.log("Plugin initialized");
  }
} satisfies Plugin;
```

## 设计思考

### 为什么需要 Plugin 系统？

1. **扩展性**：不修改核心代码的情况下添加功能
2. **模块化**：功能按需加载
3. **社区**：允许第三方贡献

### npm 包 vs 本地文件

| 方式 | 适用场景 | 优点 | 缺点 |
|------|----------|------|------|
| npm 包 | 通用插件 | 版本管理、共享 | 需要发布 |
| 本地文件 | 项目专用 | 灵活、快速 | 难以共享 |

### Hook 的设计原则

1. **非侵入**：不修改核心逻辑
2. **可组合**：多个 Hook 可以链式执行
3. **可选**：没有 Hook 也能正常运行

## 实践练习

### 练习 1：配置使用 Plugin

```json
// .opencode/config.json
{
  "plugins": {
    "copilot-auth": {
      "enabled": true
    },
    "custom-plugin": {
      "path": ".opencode/plugin/custom.ts"
    }
  }
}
```

### 练习 2：创建简单 Plugin

```typescript
// .opencode/plugin/greeting.ts
export default {
  name: "greeting",
  version: "1.0.0",
  tools: [{
    id: "greet",
    parameters: z.object({ name: z.string() }),
    execute: async (ctx, { name }) => ({
      text: `Hello, ${name}! Welcome to OpenCode.`
    })
  }]
};
```

### 练习 3：使用 Hook

```typescript
// 添加日志 Hook
export default {
  name: "logger",
  hooks: [{
    name: "before-tool-execute",
    handler: async (data) => {
      console.log(`Executing tool: ${data.toolName}`);
      return data;
    }
  }]
};
```

### 练习 4：分析内置 Plugin

查看 `copilot-auth` Plugin 的实现，理解认证流程。

## 总结

- Plugin 来源：**npm 包** 和 **本地文件**
- 提供能力：**Tools、Hooks、Providers**
- 内置 Plugin：**copilot-auth、anthropic-auth、gitlab-auth**
- Hook 系统支持 **before/after** 生命周期

---

**上一篇**: [17-LSP集成](./17-lsp-integration.md)  
**下一篇**: [19-CLI命令](./19-cli-commands.md)
