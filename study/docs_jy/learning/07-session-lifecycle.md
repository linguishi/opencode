# Session 生命周期

## 概述

Session 是用户与 Agent 交互的容器，管理一次会话的所有状态，包括消息历史、文件变更、权限状态等。

## 核心概念

### Session 结构

```typescript
interface Session {
  // 标识信息
  id: string;           // 唯一 ID
  slug: string;         // 人类可读标识
  projectID: string;    // 所属项目
  
  // 上下文信息
  directory: string;    // 工作目录
  title: string;        // 会话标题
  
  // 时间信息
  createdAt: Date;
  updatedAt: Date;
  
  // 状态信息
  permission: PermissionState;  // 权限状态
  parentID?: string;    // 父 Session（用于压缩后的新会话）
}
```

### Session 事件

| 事件 | 触发时机 | 携带数据 |
|------|----------|----------|
| `Created` | 新建 Session | sessionID, title |
| `Updated` | Session 更新 | sessionID, changes |
| `Deleted` | 删除 Session | sessionID |
| `Diff` | 文件变更 | sessionID, diff |
| `Error` | 错误发生 | sessionID, error |

### 父子 Session 关系

当上下文压缩发生时，会创建新的子 Session：

```
Session A (原始)
    ↓ 压缩
Session B (新) ← parentID: A
```

## 架构设计

### Session 生命周期

```mermaid
stateDiagram-v2
    [*] --> Created: 用户开始对话
    Created --> Active: 收到消息
    Active --> Active: 持续对话
    Active --> Compacting: 触发压缩
    Compacting --> NewSession: 创建子 Session
    Active --> Exported: 导出分享
    Active --> Deleted: 用户删除
    NewSession --> Active
    Deleted --> [*]
```

### Session 状态管理

```mermaid
flowchart TD
    subgraph SessionState["Session 状态"]
        Messages["消息列表"]
        Files["文件变更"]
        Permissions["权限状态"]
        Metadata["元数据"]
    end
    
    subgraph Operations["操作"]
        Send["发送消息"]
        Execute["执行工具"]
        Revert["回滚变更"]
        Export["导出分享"]
    end
    
    Send --> Messages
    Execute --> Files
    Execute --> Permissions
    Revert --> Files
    Export --> Metadata
```

### 事件流

```mermaid
sequenceDiagram
    participant User as 用户
    participant Session as Session
    participant Bus as 事件总线
    participant TUI as TUI
    participant Storage as 存储
    
    User->>Session: 创建会话
    Session->>Bus: SessionCreated
    Bus->>TUI: 更新界面
    Bus->>Storage: 持久化
    
    User->>Session: 发送消息
    Session->>Bus: SessionUpdated
    Bus->>TUI: 显示消息
    
    Session->>Session: 检测文件变更
    Session->>Bus: SessionDiff
    Bus->>TUI: 显示差异
```

## 源码分析

### 关键文件

**Session 核心**: `packages/opencode/src/session/index.ts`

```typescript
// 待填充：分析 Session 创建和管理逻辑
```

### 关键函数

```typescript
// 创建 Session
export async function create(opts: {
  directory: string;
  title?: string;
}): Promise<Session> {
  // 待填充
}

// 获取 Session
export function get(sessionID: string): Session | undefined {
  // 待填充
}

// 更新 Session
export async function update(
  sessionID: string,
  updates: Partial<Session>
): Promise<Session> {
  // 待填充
}
```

## 设计思考

### 为什么需要 Session？

1. **隔离性**：不同任务使用不同 Session
2. **可追溯**：完整的历史记录
3. **可恢复**：支持回滚到之前状态

### Session vs Thread 的区别

| 概念 | Session | Thread (其他平台) |
|------|---------|-------------------|
| 范围 | 单项目单任务 | 可能跨项目 |
| 状态 | 包含权限和文件变更 | 仅消息 |
| 生命周期 | 可压缩继承 | 无继承概念 |

### 分享与导出

Session 可以导出为可分享的格式：

- JSON 格式：完整数据
- Markdown：人类可读
- HTML：可预览

## 实践练习

### 练习 1：创建和切换 Session

```bash
# 启动 OpenCode
opencode

# 按 Ctrl+N 创建新 Session
# 按 Ctrl+A 查看和切换 Session
```

### 练习 2：观察 Session 事件

1. 订阅 Session 事件
2. 创建新会话
3. 发送消息
4. 观察事件触发顺序

### 练习 3：查看 Session 存储

```bash
# 查看本地存储的 Session 数据
ls .opencode/sessions/
```

### 练习 4：测试父子关系

1. 创建一个长对话触发压缩
2. 观察新 Session 的 parentID
3. 理解压缩继承机制

## 总结

- Session 是 **用户交互的容器**，管理消息、文件、权限状态
- 生命周期事件：**Created、Updated、Deleted、Diff、Error**
- 支持 **父子关系**（压缩后继承）
- 可以 **导出分享** 会话内容

---

**上一篇**: [06-权限系统](./06-permission-system.md)  
**下一篇**: [08-消息模型](./08-message-model.md)
