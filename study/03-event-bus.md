# 事件总线

## 概述

OpenCode 使用事件驱动架构实现组件间的松耦合通信。事件总线（Event Bus）是这个架构的核心，它允许不同模块在不直接依赖的情况下进行通信。

**核心文件**：
- [packages/opencode/src/bus/index.ts](../packages/opencode/src/bus/index.ts) - Bus 主实现
- [packages/opencode/src/bus/bus-event.ts](../packages/opencode/src/bus/bus-event.ts) - 事件定义
- [packages/opencode/src/bus/global.ts](../packages/opencode/src/bus/global.ts) - 全局事件总线

## 核心概念

| 概念 | 说明 |
|------|------|
| **BusEvent** | 类型安全的事件定义，使用 Zod schema 验证 |
| **Bus** | Instance 级别的事件总线，发布/订阅模式 |
| **GlobalBus** | 跨 Instance 的全局事件总线 |
| **通配符订阅** | 使用 `*` 订阅所有事件 |

## 架构设计

### 事件流向

```
┌─────────────────────────────────────────────────────────────────────┐
│                          事件发布流程                                │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│   发布者                    Bus                      订阅者          │
│  ┌─────────┐           ┌─────────┐           ┌─────────────────┐   │
│  │  Tool   │──publish──│         │──notify──▶│  特定事件订阅者  │   │
│  │ Session │           │   Bus   │           └─────────────────┘   │
│  │ Provider│           │         │           ┌─────────────────┐   │
│  └─────────┘           │         │──notify──▶│  通配符订阅者 *  │   │
│                        └────┬────┘           └─────────────────┘   │
│                             │                                       │
│                             │ emit                                  │
│                             ▼                                       │
│                      ┌───────────┐                                  │
│                      │ GlobalBus │  跨 Instance 传播                │
│                      └───────────┘                                  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

### 双层事件总线

```
┌─────────────────────────────────────────────────────────────────────┐
│                                                                     │
│  Instance A                          Instance B                     │
│  ┌─────────────────────┐            ┌─────────────────────┐        │
│  │        Bus          │            │        Bus          │        │
│  │  (项目 A 的事件)     │            │  (项目 B 的事件)     │        │
│  └──────────┬──────────┘            └──────────┬──────────┘        │
│             │                                   │                   │
│             └───────────────┬───────────────────┘                   │
│                             │                                       │
│                             ▼                                       │
│                      ┌───────────┐                                  │
│                      │ GlobalBus │                                  │
│                      │ (全局事件) │                                  │
│                      └───────────┘                                  │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

## 源码分析

### 事件定义 (BusEvent)

```typescript
// packages/opencode/src/bus/bus-event.ts
export namespace BusEvent {
  // 全局事件注册表
  const registry = new Map<string, Definition>()

  // 定义类型安全的事件
  export function define<Type extends string, Properties extends ZodType>(
    type: Type,
    properties: Properties
  ) {
    const result = {
      type,        // 事件类型字符串，如 "session.created"
      properties,  // Zod schema，定义事件属性
    }
    registry.set(type, result)
    return result
  }

  // 生成所有事件的联合类型（用于 API schema）
  export function payloads() {
    return z.discriminatedUnion(
      "type",
      registry.entries().map(([type, def]) => {
        return z.object({
          type: z.literal(type),
          properties: def.properties,
        })
      }).toArray()
    )
  }
}
```

**设计要点**：
- 使用 Zod schema 确保事件属性的类型安全
- 全局 registry 收集所有事件定义，便于生成 API schema
- `payloads()` 生成 discriminated union，用于 SSE 事件流

### Bus 实现

```typescript
// packages/opencode/src/bus/index.ts
export namespace Bus {
  // 使用 Instance.state() 管理订阅列表
  const state = Instance.state(
    () => {
      const subscriptions = new Map<any, Subscription[]>()
      return { subscriptions }
    },
    // dispose 回调：Instance 销毁时通知通配符订阅者
    async (entry) => {
      const wildcard = entry.subscriptions.get("*")
      if (!wildcard) return
      const event = {
        type: InstanceDisposed.type,
        properties: { directory: Instance.directory },
      }
      for (const sub of [...wildcard]) {
        sub(event)
      }
    },
  )

  // 发布事件
  export async function publish<Definition extends BusEvent.Definition>(
    def: Definition,
    properties: z.output<Definition["properties"]>,
  ) {
    const payload = { type: def.type, properties }

    // 通知特定事件订阅者和通配符订阅者
    const pending = []
    for (const key of [def.type, "*"]) {
      const match = state().subscriptions.get(key)
      for (const sub of match ?? []) {
        pending.push(sub(payload))
      }
    }

    // 同时发送到 GlobalBus
    GlobalBus.emit("event", {
      directory: Instance.directory,
      payload,
    })

    return Promise.all(pending)
  }

  // 订阅特定事件
  export function subscribe<Definition extends BusEvent.Definition>(
    def: Definition,
    callback: (event: {
      type: Definition["type"]
      properties: z.infer<Definition["properties"]>
    }) => void,
  ) {
    return raw(def.type, callback)
  }

  // 一次性订阅
  export function once<Definition extends BusEvent.Definition>(
    def: Definition,
    callback: (event: {...}) => "done" | undefined,
  ) {
    const unsub = subscribe(def, (event) => {
      if (callback(event)) unsub()
    })
  }

  // 订阅所有事件（通配符）
  export function subscribeAll(callback: (event: any) => void) {
    return raw("*", callback)
  }

  // 底层订阅实现
  function raw(type: string, callback: (event: any) => void) {
    const subscriptions = state().subscriptions
    let match = subscriptions.get(type) ?? []
    match.push(callback)
    subscriptions.set(type, match)

    // 返回取消订阅函数
    return () => {
      const match = subscriptions.get(type)
      if (!match) return
      const index = match.indexOf(callback)
      if (index === -1) return
      match.splice(index, 1)
    }
  }
}
```

### GlobalBus 实现

```typescript
// packages/opencode/src/bus/global.ts
import { EventEmitter } from "events"

export const GlobalBus = new EventEmitter<{
  event: [
    {
      directory?: string  // 来源 Instance 的目录
      payload: any        // 事件内容
    },
  ]
}>()
```

**设计要点**：
- 使用 Node.js 原生 EventEmitter
- 携带 directory 信息，标识事件来源
- 用于 Server 向所有客户端广播事件

## 事件定义示例

### Session 事件

```typescript
// packages/opencode/src/session/index.ts
export namespace Session {
  export namespace Event {
    export const Created = BusEvent.define(
      "session.created",
      z.object({ info: Info }),
    )
    export const Updated = BusEvent.define(
      "session.updated",
      z.object({ info: Info }),
    )
    export const Deleted = BusEvent.define(
      "session.deleted",
      z.object({ sessionID: z.string() }),
    )
    export const Diff = BusEvent.define(
      "session.diff",
      z.object({
        sessionID: z.string(),
        diff: z.record(z.string(), z.any()),
      }),
    )
    export const Error = BusEvent.define(
      "session.error",
      z.object({
        sessionID: z.string(),
        error: z.any(),
      }),
    )
  }
}
```

### Message 事件

```typescript
// packages/opencode/src/session/message-v2.ts
export namespace MessageV2 {
  export namespace Event {
    export const Updated = BusEvent.define(
      "message.updated",
      z.object({ sessionID: z.string(), message: Info }),
    )
    export const Removed = BusEvent.define(
      "message.removed",
      z.object({ sessionID: z.string(), messageID: z.string() }),
    )
    export const PartUpdated = BusEvent.define(
      "message.part.updated",
      z.object({
        sessionID: z.string(),
        messageID: z.string(),
        part: Part,
      }),
    )
    export const PartRemoved = BusEvent.define(
      "message.part.removed",
      z.object({
        sessionID: z.string(),
        messageID: z.string(),
        partID: z.string(),
      }),
    )
  }
}
```

### Permission 事件

```typescript
// packages/opencode/src/permission/next.ts
export namespace Permission {
  export namespace Event {
    export const Asked = BusEvent.define("permission.asked", Request)
    export const Replied = BusEvent.define(
      "permission.replied",
      z.object({
        requestID: z.string(),
        action: z.enum(["allow", "deny"]),
        remember: z.boolean(),
      }),
    )
  }
}
```

### 其他常见事件

```typescript
// 文件编辑
File.Event.Edited = BusEvent.define("file.edited", z.object({
  file: z.string(),
  content: z.string(),
}))

// 文件监视
FileWatcher.Event.Updated = BusEvent.define("file.updated", z.object({
  file: z.string(),
  event: z.enum(["create", "change", "delete"]),
}))

// PTY 终端
Pty.Event.Created = BusEvent.define("pty.created", z.object({ info: Info }))
Pty.Event.Updated = BusEvent.define("pty.updated", z.object({ info: Info }))
Pty.Event.Exited = BusEvent.define("pty.exited", z.object({
  id: z.string(),
  exitCode: z.number(),
}))

// LSP
Lsp.Event.Updated = BusEvent.define("lsp.updated", z.object({}))
LspClient.Event.Diagnostics = BusEvent.define("lsp.diagnostics", z.object({
  uri: z.string(),
  diagnostics: z.array(...),
}))

// MCP
Mcp.ToolsChanged = BusEvent.define("mcp.tools.changed", z.object({}))

// TUI
TuiEvent.PromptAppend = BusEvent.define("tui.prompt.append", z.object({
  text: z.string(),
}))
TuiEvent.ToastShow = BusEvent.define("tui.toast.show", z.object({
  message: z.string(),
  type: z.enum(["info", "error", "success"]),
}))
```

## 使用示例

### 发布事件

```typescript
// 文件编辑后发布事件
// packages/opencode/src/tool/edit.ts
await Bus.publish(File.Event.Edited, {
  file: filePath,
  content: newContent,
})

// Session 状态更新
// packages/opencode/src/session/status.ts
Bus.publish(Event.Status, {
  sessionID,
  status: "running",
})

// Todo 更新
// packages/opencode/src/session/todo.ts
Bus.publish(Event.Updated, {
  sessionID,
  todos: newTodos,
})
```

### 订阅事件

```typescript
// 订阅文件编辑事件，自动格式化
// packages/opencode/src/format/index.ts
Bus.subscribe(File.Event.Edited, async (payload) => {
  await formatFile(payload.properties.file)
})

// 订阅消息更新，同步到分享服务
// packages/opencode/src/share/share-next.ts
Bus.subscribe(MessageV2.Event.Updated, async (evt) => {
  await syncToShare(evt.properties.sessionID, evt.properties.message)
})

// 订阅文件变化，更新 VCS 状态
// packages/opencode/src/project/vcs.ts
const unsubscribe = Bus.subscribe(FileWatcher.Event.Updated, async (evt) => {
  await updateBranchStatus()
})

// 订阅命令执行
// packages/opencode/src/project/bootstrap.ts
Bus.subscribe(Command.Event.Executed, async (payload) => {
  // 处理命令执行后的逻辑
})
```

### 一次性订阅

```typescript
// 等待诊断结果
// packages/opencode/src/lsp/client.ts
Bus.once(Event.Diagnostics, (event) => {
  if (event.properties.uri === targetUri) {
    resolve(event.properties.diagnostics)
    return "done"  // 返回 "done" 自动取消订阅
  }
})
```

### 取消订阅

```typescript
// subscribe 返回取消订阅函数
const unsub = Bus.subscribe(MessageV2.Event.PartUpdated, async (evt) => {
  // 处理逻辑
})

// 在适当时机取消订阅
unsub()
```

## 设计思考

### 为什么使用事件驱动？

1. **松耦合**：发布者不需要知道订阅者是谁
2. **可扩展**：新功能只需订阅相关事件，无需修改现有代码
3. **异步处理**：事件可以异步处理，不阻塞主流程
4. **调试友好**：所有事件都有日志，便于追踪

### 为什么有两层 Bus？

1. **Instance Bus**：项目级别的事件，隔离不同项目
2. **GlobalBus**：跨项目的事件传播，用于 Server 广播

```
用户打开项目 A 和项目 B
├── 项目 A 的 Session 事件只在 A 的 Bus 中传播
├── 项目 B 的 Session 事件只在 B 的 Bus 中传播
└── 两者都通过 GlobalBus 传播到 Server，再推送给客户端
```

### 为什么使用 Zod 定义事件？

1. **类型安全**：编译时检查事件属性
2. **运行时验证**：可以验证事件数据
3. **Schema 生成**：自动生成 API 文档和 SDK 类型

### 通配符订阅的用途

```typescript
// Server 使用通配符订阅所有事件，推送给客户端
Bus.subscribeAll((event) => {
  sseStream.push(event)
})
```

## 事件命名规范

OpenCode 的事件命名遵循以下规范：

```
<domain>.<action>
<domain>.<subdomain>.<action>
```

**示例**：
- `session.created` - Session 创建
- `session.updated` - Session 更新
- `message.updated` - 消息更新
- `message.part.updated` - 消息部分更新
- `permission.asked` - 权限请求
- `permission.replied` - 权限回复
- `file.edited` - 文件编辑
- `lsp.diagnostics` - LSP 诊断
- `tui.prompt.append` - TUI 输入追加

## 实践练习

### 练习 1：追踪事件流

```bash
# 搜索所有事件定义
grep -r "BusEvent.define" packages/opencode/src/

# 搜索事件发布
grep -r "Bus.publish" packages/opencode/src/

# 搜索事件订阅
grep -r "Bus.subscribe" packages/opencode/src/
```

### 练习 2：添加日志观察事件

```typescript
// 在 bus/index.ts 的 publish 函数中添加详细日志
export async function publish(...) {
  console.log("Event published:", def.type, properties)
  // ...
}
```

### 练习 3：创建自定义事件

```typescript
// 在你的模块中定义事件
import { BusEvent } from "../bus/bus-event"
import { Bus } from "../bus"
import { z } from "zod"

export namespace MyModule {
  export namespace Event {
    export const MyEvent = BusEvent.define(
      "mymodule.myevent",
      z.object({
        id: z.string(),
        data: z.any(),
      }),
    )
  }

  export function doSomething() {
    // 发布事件
    Bus.publish(Event.MyEvent, {
      id: "123",
      data: { foo: "bar" },
    })
  }
}

// 在其他地方订阅
Bus.subscribe(MyModule.Event.MyEvent, (evt) => {
  console.log("Received:", evt.properties)
})
```

## 常见问题

### Q: 事件订阅会内存泄漏吗？

需要在适当时机调用 `unsubscribe`。Instance 销毁时会自动清理该 Instance 的订阅。

### Q: 事件是同步还是异步？

`publish` 返回 `Promise.all(pending)`，等待所有订阅者处理完成。订阅者可以是异步函数。

### Q: 如何调试事件？

1. 查看日志：Bus 会记录 `publishing` 和 `subscribing` 日志
2. 使用通配符订阅：`Bus.subscribeAll(console.log)`
3. 在 Server 的 SSE 端点观察事件流

## 总结

- **BusEvent.define()** 创建类型安全的事件定义
- **Bus** 是 Instance 级别的发布/订阅实现
- **GlobalBus** 用于跨 Instance 的事件传播
- 支持 **通配符订阅** `*` 接收所有事件
- 事件命名遵循 `domain.action` 规范
- 使用 **Zod schema** 确保类型安全

## 下一步

继续学习 [04-agent-system.md](04-agent-system.md) - Agent 系统
