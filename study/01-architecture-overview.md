# OpenCode 架构总览

## 概述

OpenCode 是一个开源的 AI 编程助手，类似于 Claude Code，但具有以下特点：
- 100% 开源
- Provider 无关（支持 Claude、OpenAI、Google、本地模型等 20+ 提供商）
- 内置 LSP 支持
- 客户端/服务器架构
- 专注于终端 UI (TUI)

本文档介绍 OpenCode 的整体架构，帮助你建立全局视角。

## 核心概念

| 概念 | 说明 |
|------|------|
| **Instance** | 项目实例，每个工作目录对应一个 Instance |
| **Session** | 会话，一次对话的完整上下文 |
| **Agent** | 代理，执行任务的 AI 角色（如 build、plan、explore） |
| **Provider** | AI 模型提供商（如 Anthropic、OpenAI） |
| **Tool** | 工具，Agent 可以调用的能力（如 bash、read、edit） |
| **MCP** | Model Context Protocol，扩展 Agent 能力的协议 |

## Monorepo 结构

OpenCode 使用 Bun workspaces + Turbo 管理的 monorepo 结构：

```
opencode/
├── packages/
│   ├── opencode/      # 🔥 核心包：CLI、Server、Agent、Tool、Provider
│   ├── app/           # Web UI 组件（SolidJS）
│   ├── desktop/       # 桌面应用（Tauri 封装 app）
│   ├── console/       # 后台控制台系统
│   │   ├── core/      #   - 数据库模型、业务逻辑
│   │   ├── app/       #   - 控制台 Web UI
│   │   ├── function/  #   - Serverless 函数
│   │   └── mail/      #   - 邮件服务
│   ├── sdk/js/        # JavaScript SDK
│   ├── plugin/        # 插件系统 (@opencode-ai/plugin)
│   ├── util/          # 共享工具库
│   ├── ui/            # UI 组件库
│   ├── web/           # 官网（Astro）
│   ├── extensions/    # 编辑器扩展（Zed）
│   ├── slack/         # Slack 集成
│   ├── enterprise/    # 企业版功能
│   └── ...
├── package.json       # Monorepo 配置
├── turbo.json         # Turbo 构建配置
└── sst.config.ts      # SST 基础设施配置
```

### 包依赖关系

```
┌─────────────────────────────────────────────────────────────┐
│                        用户界面层                            │
│  ┌─────────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐        │
│  │   CLI   │  │   App   │  │ Desktop │  │   SDK   │        │
│  │  (TUI)  │  │  (Web)  │  │ (Tauri) │  │  (API)  │        │
│  └────┬────┘  └────┬────┘  └────┬────┘  └────┬────┘        │
└───────┼────────────┼────────────┼────────────┼──────────────┘
        │            │            │            │
        └────────────┴─────┬──────┴────────────┘
                           │
┌──────────────────────────┼──────────────────────────────────┐
│                          ▼                                   │
│  ┌─────────────────────────────────────────────────────┐    │
│  │              packages/opencode (核心)                │    │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐   │    │
│  │  │  Agent  │ │ Session │ │Provider │ │  Tool   │   │    │
│  │  └─────────┘ └─────────┘ └─────────┘ └─────────┘   │    │
│  │  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐   │    │
│  │  │   MCP   │ │   LSP   │ │ Plugin  │ │ Server  │   │    │
│  │  └─────────┘ └─────────┘ └─────────┘ └─────────┘   │    │
│  └─────────────────────────────────────────────────────┘    │
│                          核心业务层                          │
└─────────────────────────────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────┐
│  ┌─────────┐  ┌┐  ┌─────────┐                     │
│  │  util   │  │ plugin  │  │   ui    │     共享库层         │
│  └─────────┘  └─────────┘  └─────────┘                     │
└─────────────────────────────────────────────────────────────┘
```

## packages/opencode 核心结构

这是最重要的包，包含所有核心业务逻辑：

```
packages/opencode/src/
├── index.ts           # CLI 入口点
├── agent/             # Agent 定义和 Prompt
│   ├── agent.ts       #   - Agent 配置和内置 Agent
│   └── prompt/        #   - 各种 Agent 的 System Prompt
├── session/           # 会话管理
│   ├── index.ts       #   - Session CRUD
│   ├── prompt.ts      #   - 主处理循环 ⭐
│   ├── processor.ts   #n│   ├── llm.ts         #   - LLM 流式接口
│   └── message-v2.ts  #   - 消息数据模型
├── provider/          # AI Provider 集成
│   ├── provider.ts    #   - Provider 加载和管理
│   ├── auth.ts        #   - 认证
│   └── transform.ts   #   - 消息转换
├── tool/              # Tool 系统
│   ├── tool.ts        #   - Tool 接口定义
│   ├── registry.ts    #   - Tool 注册
│   ├── bash.ts        #   - Shell 执行
│   ├── read.ts        #   - 文件读取
│   ├── edit.ts        #   - 文件编辑
│   └── ...            #   - 其他 Tool
├── permission/        # 权限系统
├── mcp/               # MCP 协议集成
├── lsp/               # LSP 协议集成
├── plugin/            # 插件系统
├── config/            # 配置管理
├── s      # HTTP Server
├── cli/               # CLI 命令
│   └── cmd/
│       └── tui/       #   - TUI 实现（SolidJS + opentui）
├── project/           # 项目/实例管理
├── storage/           # 数据持久化
├── bus/               # 事件总线
└── util/              # 工具函数
```

## 架构设计

### Instance.state() 模式

OpenCode 使用一个核心的状态管理模式 `Instance.state()`，这是理解整个代码库的关键：

```typescript
// packages/opencode/src/project/instance.ts

export const Instance = {
  // 创建一个懒加载的单例状态
  state<S>(init: () => S, dispose?: (state: Awaited<S>) => Promise<void>): () => S {
    return State.create(() => Instance.directory, init, d
  },
  // ...
}
```

**工作原理：**

```
┌─────────────────────────────────────────────────────────────┐
│                    Instance.state() 模式                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│   const myState = Instance.state(async () => {              │
│     // 初始化逻辑，只执行一次                                  │
│     return { data: await loadData() }                       │
│   })                                                        │
│                                                             │
│   // 使用时                                                  │
│   const state = myState()  // 首次调用：执行 init            │
│   const state = myState()  // 后续调用：返回缓存的结果         │
│                                                             │
├─────────────────────────────────────────────────────────────┤
│  特点：                                                      │
│  1. 懒加载 - 只在首次调用时初始化                             │
│  2. 单例 - 同一 Instance 下只有一个实例                       │
│  3. 自动清理 - Instance 销毁时调用 dispose                   │
│  4. 按目录隔离 - 不同项目目录有独立的状态                      │
└─────────────────────────────────────────────────────────┘
```

### 我的笔记
```
结合源码逐行讲解：
1. 入口：Instance.state() (instance.ts:62-64)
state<S>(init: () => S, dispose?: (state: Awaited<S>) => Promise<void>): () => S {
  return State.create(() => Instance.directory, init, dispose)
}
- Instance.directory 作为缓存的 key（不同项目目录隔离）
- 返回 State.create() 的结果
2. 核心：State.create() (state.ts:12-29)
export function create<S>(root: () => string, init: () => S, dispose?: ...) {
  return () => {                           // 返回一个函数（懒加载）
    const key = root()                     // 1. 获取 key（Instance.directory）
    let entries = recordsByKey.get(key)    // 2. 查找该 key 下的所有状态
    if (!entries) {                        //    不存在则创建空 Map
      entries = new Map<string, Entry>()
      recordsByKey.set(key, entries)
    }
    const exists = entries.get(init)       // 3. 用 init 函数本身作为缓存键
    if (exists) return exists.state as S   // 4. 已缓存：直接返回
    const state = init()                   // 5. 未缓存：执行初始化
    entries.set(init, { state, dispose })  // 6. 存入缓存
    return state
  }
}
3. 数据结构 (state.ts:10)
const recordsByKey = new Map<string, Map<any, Entry>>()
// 结构：{ "/project/A" => { [init函数] => { state, dispose } } }
4. 清理：State.dispose() (state.ts:31-65)
export async function dispose(key: string) {
  const entries = recordsByKey.get(key)
  // 遍历所有 entry，调用 dispose 函数
  for (const entry of entries.values()) {
    if (!entry.dispose) continue
    await entry.dispose!(entry.state)
  }
  entries.clear()
  recordsByKey.delete(key)
}
流程图
Instance.state(() => data)          // 注册
        │
        ▼
   返回 getter 函数
        │
        ▼
   getter() 首次调用
        │
        ├─► key = Instance.directory
        ├─► entries.get(init) → undefined
        ├─► state = init()              // 执行初始化
        └─► 缓存并返回 state
        
   getter() 后续调用
        │
        └─► 直接返回缓存 state
```

**使用示例（遍布整个代码库）：**

```typescript
// Agent 状态
export namespace Agent {
  export const state = Instance.state(async () => {
    // 加载 Agent 配置...
    return { agents: [...] }
  })
}

// Provider 状态
export namespace Provider {
  export const state = Instance.state(async () => {
    // 加载 Provider 配置...
    return { providers: [...] }
  })
}

// Tool 注册表
export namespace ToolRegistry {
  export const state = Instance.state(async () => {
    // 加载 Tool...
    return { tools: [...] }
  })
}
```

### Namespace 模块组织

OpenCode 大量使用 TypeScript namespace 来组织代码：

```typescript
// 典型的模块结构
export namespace Agent {
  // 类型定义
  export const Info = z.object({...})
  export type Info = z.infer<typeof Info>

  // 状态
  export const state = Instance.state(...)

  // 方法
  export function get(name: string) {...}
  export function list() {...}
}
```

**优点：**
- 相关代码聚合在一起
- 类型和值可以同名
- 清晰的模块边界
- 便于 tree-shaking

### 事件驱动架构

OpenCode 使用事件总线进行组件间通信：

```
┌─────────┐     publish      ┌─────────┐     subscribe     ┌─────────┐
│ Session │ ───────────────► │   Bus   │ ◄─────────────── │   TUI   │
└─────────┘                  └─────────┘                   └─────────┘
                                  │
                                  │ subscribe
                                  ▼
                             ┌─────────┐
                             │ Storage │
                             └─────────┘
```

## 数据流概览

用户输入到 Agent 响应的完整流程：

```
用户输入
    │
    ▼
┌─────────────────┐
│   CLI / TUI     │  接收用户输入
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│    Session      │  创建/更新会话
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  SessionPrompt  │  构建 Prompt，解析 Tool
│    (prompt.ts)  │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│      LLM        │  调用 AI Provider
│    (llm.ts)     │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│   Processor     │  处理流式响应
│ (processor.ts)  │  执行 Tool 调用
└────────┬────────┘
         │
         ├──────────────────┐
         │                  │
         ▼                  ▼
┌─────────────────┐  ┌─────────────────┐
│     Tool        │  │    Message      │
│   Execution     │  │    Storage      │
└────────┬────────┘  └─────────────────┘
         │
         │ (如果有 Tool 调用，循环回到 LLM)
         │
         ▼
┌─────────────────┐
│        │
└─────────────────┘
```

## 设计思考

### 为什么使用 Instance.state() 模式？

1. **懒加载**：避免启动时加载所有资源
2. **单例保证**：确保同一项目下状态一致
3. **生命周期管理**：自动清理资源
4. **测试友好**：可以通过切换 Instance 隔离测试

### 为什么使用 Namespace？

1. **代码组织**：相关代码聚合
2. **类型安全**：类型和值可以同名（如 `Agent.Info` 既是类型也是 schema）
3. **避免循环依赖**：通过 namespace 延迟解析

### 为什么是 Monorepo？

1. **代码共享**：util、ui 等包可以被多个应用使用
2. **统一版本**：所有包使用相同的依赖版本
3. **原子提交**：跨包修改可以在一个 commit 中完成

## 实践练习

### 练习 1：运行项目

```bash
# 安装依赖
bun install

# 运行开发模式
bun dev

# 或指定目录
bun dev .
```

### 练习 2：追踪 Instance.state()

在代码中搜索 `Instance.state`，找出所有使用这个模式的地方：

```bash
# 使用 grep 搜索
grep -r "Instance.state" packages/opencode/src/
```

### 练习 3：理解模块结构

阅读以下文件，理解 namespace 组织方式：
- `packages/opencode/src/agent/agent.ts`
- `packages/opencode/src/session/index.ts`
- `packages/opencode/src/provider/provider.ts`

## 总结

- OpenCode 是一个 **Monorepo** 项目，核心逻辑在 `packages/opencode`
- 使用 **Instance.state()** 模式管理全局状态（懒加载单例）
- 使用 **Namespace** 组织模块代码
- 使用 **事件总线** 进行组件间通信
- 数据流：用户输入 → Session → LLM → Processor → Tool → 响应

## 下一步

继续学习 [02-config-system.md](02-config-system.md) - 配置系统
