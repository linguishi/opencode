# 存储系统

## 概述

OpenCode 使用本地存储来持久化 Session、消息、配置等数据。本章介绍存储系统的架构和实现。

## 核心概念

### 存储内容

| 数据类型 | 存储位置 | 说明 |
|----------|----------|------|
| Sessions | `.opencode/sessions/` | 会话数据 |
| Messages | 嵌入 Session | 消息历史 |
| Snapshots | `.opencode/snapshots/` | 文件快照 |
| Config | `.opencode/config.json` | 项目配置 |
| Cache | `.opencode/cache/` | 临时缓存 |

### 存储格式

```typescript
// Session 存储格式
interface StoredSession {
  id: string;
  slug: string;
  title: string;
  projectID: string;
  directory: string;
  parentID?: string;
  messages: StoredMessage[];
  createdAt: string; // ISO 日期
  updatedAt: string;
}

// Message 存储格式
interface StoredMessage {
  id: string;
  role: "user" | "assistant";
  parts: MessagePart[];
  createdAt: string;
}
```

### 数据目录结构

```
.opencode/
├── config.json          # 项目配置
├── sessions/            # Session 数据
│   ├── abc123.json
│   └── def456.json
├── snapshots/           # 文件快照
│   └── ...
├── cache/               # 临时缓存
│   └── ...
└── tool/                # 自定义 Tool
    └── ...
```

## 架构设计

### 存储层次

```mermaid
graph TB
    subgraph Application["应用层"]
        Session["Session"]
        Message["Message"]
        Config["Config"]
    end
    
    subgraph Storage["存储层"]
        API["Storage API"]
        Serializer["序列化器"]
        FileSystem["文件系统"]
    end
    
    Session --> API
    Message --> API
    Config --> API
    
    API --> Serializer
    Serializer --> FileSystem
```

### 读写流程

```mermaid
sequenceDiagram
    participant App as 应用
    participant Storage as Storage API
    participant FS as 文件系统
    
    Note over App,FS: 写入流程
    App->>Storage: save(session)
    Storage->>Storage: serialize(session)
    Storage->>FS: writeFile(path, json)
    
    Note over App,FS: 读取流程
    App->>Storage: load(sessionID)
    Storage->>FS: readFile(path)
    FS->>Storage: json content
    Storage->>Storage: deserialize(json)
    Storage->>App: Session object
```

### 数据同步

```mermaid
flowchart TD
    A[内存状态] --> B{状态变更}
    B --> C[触发保存]
    C --> D[防抖处理]
    D --> E[序列化]
    E --> F[写入文件]
    
    G[启动加载] --> H[读取文件]
    H --> I[反序列化]
    I --> A
```

## 源码分析

### 关键文件

**存储核心**: `packages/opencode/src/storage/storage.ts`

```typescript
// 待填充：分析存储实现
```

### 关键函数

```typescript
// 保存 Session
export async function saveSession(session: Session): Promise<void> {
  // 待填充
}

// 加载 Session
export async function loadSession(id: string): Promise<Session | null> {
  // 待填充
}

// 列出所有 Session
export async function listSessions(): Promise<Session[]> {
  // 待填充
}

// 删除 Session
export async function deleteSession(id: string): Promise<void> {
  // 待填充
}
```

### 序列化

```typescript
// Session 序列化
function serializeSession(session: Session): string {
  return JSON.stringify({
    ...session,
    createdAt: session.createdAt.toISOString(),
    updatedAt: session.updatedAt.toISOString(),
  }, null, 2);
}

// Session 反序列化
function deserializeSession(json: string): Session {
  const data = JSON.parse(json);
  return {
    ...data,
    createdAt: new Date(data.createdAt),
    updatedAt: new Date(data.updatedAt),
  };
}
```

## 设计思考

### 为什么使用 JSON 文件？

1. **简单**：无需数据库依赖
2. **可读**：人类可检查
3. **便携**：易于备份和迁移

### JSON vs SQLite

| 特性 | JSON 文件 | SQLite |
|------|-----------|--------|
| 依赖 | 无 | 需要库 |
| 性能 | 中等 | 高 |
| 查询 | 有限 | 完整 SQL |
| 可读性 | 高 | 低 |

### 防抖保存

频繁的状态变更会触发防抖保存，避免过多 IO：

```typescript
const debouncedSave = debounce(saveSession, 500);
```

## 实践练习

### 练习 1：查看存储文件

```bash
# 查看 Session 文件
cat .opencode/sessions/xxx.json | jq

# 列出所有 Session
ls .opencode/sessions/
```

### 练习 2：手动编辑数据

1. 备份一个 Session 文件
2. 手动修改 title
3. 重启 OpenCode 查看效果

### 练习 3：分析数据结构

对比 Session 文件和 TypeScript 接口定义。

### 练习 4：数据迁移

尝试将一个 Session 复制到另一个项目。

## 总结

- 使用 **JSON 文件** 存储数据
- 数据目录：**`.opencode/`**
- 主要数据：**Sessions、Messages、Snapshots**
- 采用 **防抖保存** 优化性能

---

**上一篇**: [21-快照与回滚](./21-snapshot-revert.md)  
**下一篇**: [23-Server API](./23-server-api.md)
