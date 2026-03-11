# 快照与回滚

## 概述

OpenCode 的快照系统记录文件变更历史，支持回滚到之前的状态。这是保护用户代码的重要安全机制。

## 核心概念

### 快照点

每次文件修改前会创建快照：

```typescript
interface Snapshot {
  id: string;
  sessionID: string;
  messageID: string;
  
  // 文件信息
  filePath: string;
  content: string;      // 修改前的内容
  
  // 时间戳
  createdAt: Date;
}
```

### 回滚操作

```
当前状态   →   Snapshot N   →   Snapshot N-1   →   ...
   ↓              ↓                 ↓
[Revert]    恢复到此点        恢复到此点
```

### 与 Session 的关系

每个 Session 有独立的快照历史，回滚范围限定在当前 Session。

## 架构设计

### 快照创建流程

```mermaid
sequenceDiagram
    participant Tool as write/edit Tool
    participant Snapshot as 快照系统
    participant FS as 文件系统
    
    Tool->>FS: 准备写入文件
    Tool->>Snapshot: 请求创建快照
    Snapshot->>FS: 读取当前内容
    Snapshot->>Snapshot: 保存快照
    Snapshot->>Tool: 快照已创建
    Tool->>FS: 执行写入
```

### 回滚流程

```mermaid
flowchart TD
    A[用户请求回滚] --> B[选择回滚点]
    B --> C[加载快照]
    C --> D{验证快照}
    
    D -->|有效| E[恢复文件内容]
    D -->|无效| F[提示错误]
    
    E --> G[记录回滚操作]
    G --> H[更新 Session]
```

### 快照存储结构

```
.opencode/
├── snapshots/
│   ├── session-abc123/
│   │   ├── msg-001/
│   │   │   ├── src_index.ts.snap
│   │   │   └── src_utils.ts.snap
│   │   └── msg-002/
│   │       └── README.md.snap
│   └── session-def456/
│       └── ...
```

## 源码分析

### 关键文件

**快照核心**: `packages/opencode/src/snapshot/index.ts`

```typescript
// 待填充：分析快照创建和管理
```

**回滚逻辑**: `packages/opencode/src/session/revert.ts`

```typescript
// 待填充：分析回滚实现
```

### 关键函数

```typescript
// 创建快照
export async function create(opts: {
  sessionID: string;
  messageID: string;
  filePath: string;
}): Promise<Snapshot> {
  // 待填充
}

// 回滚到快照
export async function revert(snapshotID: string): Promise<void> {
  // 待填充
}

// 列出快照
export function list(sessionID: string): Snapshot[] {
  // 待填充
}
```

## 设计思考

### 为什么需要快照？

1. **安全**：防止误操作破坏代码
2. **可追溯**：了解每次修改
3. **恢复能力**：快速回退错误修改

### 快照 vs Git

| 特性 | OpenCode 快照 | Git |
|------|---------------|-----|
| 粒度 | 每次 Tool 调用 | 用户提交 |
| 范围 | 单文件 | 整个仓库 |
| 存储 | 临时目录 | .git |
| 生命周期 | Session 内 | 永久 |

### 快照清理策略

为避免占用过多磁盘，快照会被定期清理：

- Session 删除时清理对应快照
- 超过 N 天的快照自动清理
- 手动清理命令

## 实践练习

### 练习 1：观察快照创建

1. 让 Agent 修改一个文件
2. 查看 `.opencode/snapshots/` 目录
3. 检查快照内容

### 练习 2：执行回滚

1. 让 Agent 进行多次修改
2. 使用回滚功能恢复
3. 验证文件内容

### 练习 3：分析快照结构

```bash
# 查看快照目录结构
tree .opencode/snapshots/

# 查看单个快照内容
cat .opencode/snapshots/session-xxx/msg-001/file.snap
```

### 练习 4：对比快照和 Git

1. 进行修改
2. 分别查看 OpenCode 快照和 git diff
3. 理解两者的互补关系

## 总结

- 每次文件修改前 **自动创建快照**
- 快照关联到 **Session 和 Message**
- 支持 **回滚到任意快照点**
- 快照存储在 **`.opencode/snapshots/`**

---

**上一篇**: [20-TUI架构](./20-tui-architecture.md)  
**下一篇**: [22-存储系统](./22-storage-system.md)
