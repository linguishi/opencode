# 权限系统

## 概述

权限系统是 OpenCode 安全模型的核心，控制 Agent 可以执行的操作（如文件读写、命令执行）。它基于规则集（Ruleset）进行权限评估，支持通配符匹配和用户交互式授权。

## 核心概念

### 权限动作 (Action)

| 动作 | 说明 | 行为 |
|------|------|------|
| `allow` | 允许 | 直接执行，不询问 |
| `deny` | 拒绝 | 直接拒绝，不执行 |
| `ask` | 询问 | 弹出确认对话框 |

### Ruleset 结构

```typescript
interface Ruleset {
  // 权限类型：read, write, bash, mcp, etc.
  permission: string;
  
  // 匹配模式，支持通配符
  pattern: string;
  
  // 权限动作
  action: "allow" | "deny" | "ask";
}
```

### 通配符匹配

```typescript
// 示例规则
[
  { permission: "read", pattern: "**/*.ts", action: "allow" },
  { permission: "write", pattern: "**/node_modules/**", action: "deny" },
  { permission: "bash", pattern: "npm *", action: "ask" }
]
```

## 架构设计

### 权限评估流程

```mermaid
flowchart TD
    A[Tool 请求执行] --> B[提取权限类型和目标]
    B --> C[加载 Ruleset]
    C --> D[匹配规则]
    
    D --> E{找到匹配规则?}
    E -->|否| F[使用默认动作]
    E -->|是| G{规则动作}
    
    G -->|allow| H[直接执行]
    G -->|deny| I[拒绝执行]
    G -->|ask| J[弹出权限对话框]
    
    J --> K{用户选择}
    K -->|once| L[本次允许]
    K -->|always| M[添加 allow 规则]
    K -->|reject| N[拒绝]
```

### 权限类型

```typescript
type PermissionType = 
  | "read"      // 文件读取
  | "write"     // 文件写入
  | "bash"      // 命令执行
  | "mcp"       // MCP 工具调用
  | "fetch"     // 网络请求
  | "subagent"; // 子 Agent 调用
```

### 用户响应选项

当权限动作为 `ask` 时，用户有以下选项：

| 选项 | 快捷键 | 效果 |
|------|--------|------|
| Allow Once | `a` | 仅本次允许 |
| Always Allow | `A` | 添加永久 allow 规则 |
| Reject | `d` | 拒绝本次请求 |

## 源码分析

### 关键文件

**权限核心**: `packages/opencode/src/permission/next.ts`

```typescript
// 待填充：分析权限评估逻辑
```

### 关键函数

```typescript
// 权限评估
export function evaluate(opts: {
  permission: PermissionType;
  target: string;
  ruleset: Ruleset[];
}): "allow" | "deny" | "ask" {
  // 待填充
}

// 请求用户授权
export async function ask(opts: {
  permission: PermissionType;
  target: string;
  description: string;
}): Promise<"allow" | "deny"> {
  // 待填充
}
```

### 规则匹配算法

```typescript
// 通配符匹配
function matchPattern(pattern: string, target: string): boolean {
  // 使用 minimatch 或类似库
  // 待填充
}
```

## 设计思考

### 为什么需要细粒度权限？

1. **安全性**：防止 Agent 意外修改重要文件
2. **可控性**：用户可以精确控制 Agent 行为
3. **审计**：权限检查提供操作日志

### allow vs ask 的选择

| 场景 | 推荐动作 | 原因 |
|------|----------|------|
| 读取项目代码 | allow | 频繁操作，无风险 |
| 修改配置文件 | ask | 可能影响项目运行 |
| 删除文件 | ask | 高风险操作 |
| 执行构建命令 | allow | 常见安全操作 |
| 执行任意 bash | ask | 潜在破坏性 |

### 规则优先级

1. 更具体的规则优先于通用规则
2. 后定义的规则覆盖先定义的规则
3. 显式规则优先于默认规则

## 实践练习

### 练习 1：查看当前权限规则

观察 `.opencode/config.json` 中的权限配置。

### 练习 2：配置自定义权限规则

```json
// .opencode/config.json
{
  "permission": {
    "ruleset": [
      {
        "permission": "write",
        "pattern": "**/package.json",
        "action": "ask"
      },
      {
        "permission": "bash",
        "pattern": "rm *",
        "action": "deny"
      }
    ]
  }
}
```

### 练习 3：测试权限评估

1. 配置一个 `ask` 规则
2. 触发该权限请求
3. 观察权限对话框的行为

### 练习 4：对比 build 和 plan Agent

切换 Agent，观察相同操作的权限行为差异。

## 总结

- 权限动作包括 **allow**、**deny**、**ask** 三种
- 使用 **Ruleset** 定义权限规则，支持 **通配符匹配**
- 用户可以响应 **once**、**always**、**reject**
- 不同 Agent 有不同的 **默认权限配置**

---

**上一篇**: [05-Prompt工程](./05-prompt-engineering.md)  
**下一篇**: [07-Session生命周期](./07-session-lifecycle.md)
