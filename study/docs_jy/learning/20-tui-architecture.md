# TUI 架构

## 概述

OpenCode 的 TUI (Terminal User Interface) 使用 SolidJS 和 opentui 构建，采用 Worker 架构实现 UI 和逻辑分离。

## 核心概念

### 技术栈

| 技术 | 用途 |
|------|------|
| SolidJS | 响应式 UI 框架 |
| opentui | 终端渲染库 |
| Worker | 后台逻辑处理 |

### Worker 架构

```
┌─────────────────┐     消息      ┌─────────────────┐
│   Main Thread   │ ←────────→ │   Worker         │
│   (TUI 渲染)     │            │   (业务逻辑)      │
└─────────────────┘            └─────────────────┘
```

### TUI 组件结构

```
TUI
├── Header         # 标题栏
├── Messages       # 消息列表
│   ├── UserMessage
│   └── AssistantMessage
│       ├── TextPart
│       ├── ToolPart
│       └── ReasoningPart
├── Editor         # 输入编辑器
└── StatusBar      # 状态栏
```

## 架构设计

### 线程通信

```mermaid
sequenceDiagram
    participant TUI as Main Thread (TUI)
    participant Worker as Worker Thread
    participant Core as Core Logic
    
    TUI->>Worker: 用户输入消息
    Worker->>Core: 调用 Session API
    Core->>Worker: 流式响应
    Worker->>TUI: 更新 UI 状态
    TUI->>TUI: 重新渲染
```

### 事件通信

```mermaid
graph TB
    subgraph MainThread["Main Thread"]
        TUI["TUI 组件"]
        EventHandler["事件处理器"]
    end
    
    subgraph WorkerThread["Worker Thread"]
        MessageHandler["消息处理器"]
        Business["业务逻辑"]
    end
    
    subgraph SharedState["共享状态"]
        Sessions["Sessions"]
        Messages["Messages"]
        Settings["Settings"]
    end
    
    TUI --> EventHandler
    EventHandler -.->|postMessage| MessageHandler
    MessageHandler --> Business
    Business --> SharedState
    SharedState -.->|状态同步| TUI
```

### 组件层次

```mermaid
graph TB
    App["App"]
    App --> Layout["Layout"]
    
    Layout --> Header["Header<br/>标题/Agent/Model"]
    Layout --> Main["Main Content"]
    Layout --> Footer["Footer<br/>快捷键提示"]
    
    Main --> Thread["Thread (消息列表)"]
    Main --> Editor["Editor (输入框)"]
    
    Thread --> MessageList["MessageList"]
    MessageList --> UserMsg["UserMessage"]
    MessageList --> AssistantMsg["AssistantMessage"]
    
    AssistantMsg --> Parts["Parts"]
    Parts --> Text["TextPart"]
    Parts --> Tool["ToolPart"]
    Parts --> Reasoning["ReasoningPart"]
```

## 源码分析

### 关键文件

- `packages/opencode/src/cli/cmd/tui/` - TUI 目录
- `packages/opencode/src/cli/cmd/tui/thread.ts` - 消息线程

```typescript
// 待填充：分析 TUI 组件实现
```

### 关键组件

```typescript
// 消息列表组件
function Thread() {
  const messages = useMessages();
  
  return (
    <For each={messages()}>
      {(msg) => <Message message={msg} />}
    </For>
  );
}

// 编辑器组件
function Editor() {
  const [input, setInput] = createSignal("");
  
  const onSubmit = () => {
    sendMessage(input());
    setInput("");
  };
  
  // ...
}
```

### Worker 通信

```typescript
// Main Thread
const worker = new Worker("./worker.ts");

worker.postMessage({
  type: "SEND_MESSAGE",
  payload: { content: "..." }
});

worker.onmessage = (event) => {
  const { type, payload } = event.data;
  // 更新 UI 状态
};

// Worker Thread
self.onmessage = async (event) => {
  const { type, payload } = event.data;
  
  if (type === "SEND_MESSAGE") {
    // 处理消息
    self.postMessage({ type: "MESSAGE_SENT", ... });
  }
};
```

## 设计思考

### 为什么使用 Worker？

1. **非阻塞**：LLM 调用不阻塞 UI
2. **隔离**：业务逻辑和渲染分离
3. **性能**：充分利用多核

### SolidJS 的选择

| 特性 | SolidJS | React |
|------|---------|-------|
| 响应式 | 细粒度 | Virtual DOM |
| 包大小 | 更小 | 较大 |
| 性能 | 更快 | 良好 |

### 终端渲染的挑战

1. **字符边界**：不能任意定位
2. **颜色限制**：有限的色彩
3. **事件受限**：键盘为主

## 实践练习

### 练习 1：探索 TUI 目录

```bash
ls packages/opencode/src/cli/cmd/tui/
```

### 练习 2：分析组件结构

查看 `thread.ts`，理解消息列表的渲染逻辑。

### 练习 3：调试 Worker 通信

1. 在 Worker 消息处理添加日志
2. 观察消息流转过程

### 练习 4：自定义快捷键

理解快捷键如何绑定到操作。

## 快捷键参考

### 全局快捷键

| 快捷键 | 功能 |
|--------|------|
| `Ctrl+C` | 退出 |
| `Ctrl+?` | 帮助 |
| `Ctrl+L` | 查看日志 |
| `Ctrl+A` | 切换会话 |
| `Ctrl+K` | 命令面板 |
| `Ctrl+O` | 切换模型 |

### 编辑器快捷键

| 快捷键 | 功能 |
|--------|------|
| `Ctrl+S` | 发送消息 |
| `Ctrl+E` | 外部编辑器 |
| `Esc` | 退出编辑 |

## 总结

- 使用 **SolidJS + opentui** 构建终端界面
- **Worker 架构** 分离 UI 和业务逻辑
- 组件结构：**Header、Messages、Editor、StatusBar**
- 通过 **postMessage** 实现线程间通信

---

**上一篇**: [19-CLI命令](./19-cli-commands.md)  
**下一篇**: [21-快照与回滚](./21-snapshot-revert.md)
