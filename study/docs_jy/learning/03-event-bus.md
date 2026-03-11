# 事件总线

## 概述

OpenCode 使用发布/订阅模式的事件总线来实现组件之间的解耦通信。事件总线是整个应用的核心通信设施，让各个模块可以独立运作同时保持协调。

## 核心概念

### 发布/订阅模式

```
发布者 (Publisher) → 事件总线 (Bus) → 订阅者 (Subscriber)
```

- **发布者**：触发事件的模块（如 Session 状态变化）
- **事件总线**：中央消息调度器
- **订阅者**：响应事件的处理器（如 UI 更新）

### BusEvent 类型安全定义

使用 `BusEvent.define()` 创建类型安全的事件：

```typescript
// 定义事件
export const SessionCreated = BusEvent.define<{
  sessionID: string;
  title: string;
}>("session.created");

// 发布事件
Bus.publish(SessionCreated, {
  sessionID: "abc123",
  title: "New Session"
});

// 订阅事件
Bus.subscribe(SessionCreated, (event) => {
  console.log(event.sessionID); // 类型安全
});
```

### 通配符订阅

支持使用通配符订阅多个相关事件：

```typescript
// 订阅所有 session 相关事件
Bus.subscribe("session.*", (event) => {
  console.log("Session event:", event.type);
});

// 订阅所有事件
Bus.subscribe("*", (event) => {
  console.log("Any event:", event.type);
});
```

## 架构设计

### 事件流程图

```mermaid
flowchart LR
    subgraph Publishers["发布者"]
        Session["Session 模块"]
        Provider["Provider 模块"]
        Tool["Tool 模块"]
    end
    
    subgraph Bus["事件总线"]
        Dispatcher["事件调度器"]
    end
    
    subgraph Subscribers["订阅者"]
        TUI["TUI 界面"]
        Logger["日志系统"]
        Storage["存储系统"]
    end
    
    Session -->|"session.created"| Dispatcher
    Provider -->|"provider.connected"| Dispatcher
    Tool -->|"tool.executed"| Dispatcher
    
    Dispatcher -->|广播| TUI
    Dispatcher -->|广播| Logger
    Dispatcher -->|广播| Storage
```

### 常见事件类型

```typescript
// Session 事件
namespace SessionEvent {
  export const Created = BusEvent.define("session.created");
  export const Updated = BusEvent.define("session.updated");
  export const Deleted = BusEvent.define("session.deleted");
  export const Diff = BusEvent.define("session.diff");
  export const Error = BusEvent.define("session.error");
}

// Message 事件
namespace MessageEvent {
  export const Added = BusEvent.define("message.added");
  export const Updated = BusEvent.define("message.updated");
  export const PartAdded = BusEvent.define("message.part.added");
}

// Tool 事件
namespace ToolEvent {
  export const Started = BusEvent.define("tool.started");
  export const Completed = BusEvent.define("tool.completed");
  export const Error = BusEvent.define("tool.error");
}
```

## 源码分析

### 关键文件

**事件总线核心**: `packages/opencode/src/bus/index.ts`

```typescript
// 待填充：分析 Bus 实现
```

**事件定义**: `packages/opencode/src/bus/bus-event.ts`

```typescript
// 待填充：分析 BusEvent.define() 实现
```

### 关键函数

```typescript
// Bus.publish() 实现
export function publish<T>(event: BusEventType<T>, payload: T): void {
  // 待填充
}

// Bus.subscribe() 实现
export function subscribe<T>(
  event: BusEventType<T> | string,
  handler: (payload: T) => void
): Unsubscribe {
  // 待填充
}
```

## 设计思考

### 为什么使用事件总线？

1. **解耦**：模块之间不直接依赖，通过事件通信
2. **扩展性**：新增功能只需订阅相关事件
3. **可测试性**：可以模拟事件来测试订阅者

### 同步 vs 异步事件

| 类型 | 场景 | 优点 | 缺点 |
|------|------|------|------|
| 同步 | UI 更新 | 即时响应 | 阻塞发布者 |
| 异步 | 日志记录 | 不阻塞 | 顺序不确定 |

### 与 EventEmitter 的对比

| 特性 | 事件总线 | EventEmitter |
|------|----------|--------------|
| 类型安全 | ✅ BusEvent.define | ❌ 字符串类型 |
| 通配符 | ✅ 支持 | ❌ 不支持 |
| 全局/局部 | 全局单例 | 实例级别 |

## 实践练习

### 练习 1：订阅 Session 事件

```typescript
import { Bus, SessionEvent } from './bus';

// 订阅 session 创建事件
const unsubscribe = Bus.subscribe(SessionEvent.Created, (data) => {
  console.log(`New session: ${data.sessionID}`);
});

// 取消订阅
unsubscribe();
```

### 练习 2：创建自定义事件

```typescript
// 定义自定义事件
const MyCustomEvent = BusEvent.define<{
  message: string;
  timestamp: number;
}>("custom.my-event");

// 发布
Bus.publish(MyCustomEvent, {
  message: "Hello",
  timestamp: Date.now()
});
```

### 练习 3：调试事件流

1. 使用通配符订阅所有事件
2. 运行 OpenCode 并观察事件流
3. 绘制事件触发的时序图

## 总结

- 事件总线采用 **发布/订阅模式**，解耦组件通信
- `BusEvent.define()` 提供 **类型安全** 的事件定义
- 支持 **通配符订阅** (如 `session.*`)
- 事件驱动架构使得 **扩展和测试** 更加容易

---

**上一篇**: [02-配置系统](./02-config-system.md)  
**下一篇**: [04-Agent系统](./04-agent-system.md)
