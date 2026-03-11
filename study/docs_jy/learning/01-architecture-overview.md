# 架构总览

## 概述

OpenCode 是一个开源的 AI 编程助手，采用 **Monorepo** 架构组织代码。本章节将介绍项目的整体结构、核心设计模式以及各个包之间的关系。

## 核心概念

### Monorepo 结构

```
opencode/
├── packages/
│   ├── opencode/      # 🎯 核心包 - CLI 和 Agent 逻辑
│   ├── app/           # 移动端/桌面端应用
│   ├── desktop/       # Electron 桌面客户端
│   ├── console/       # Web 控制台
│   ├── sdk/           # 开发者 SDK
│   ├── ui/            # 共享 UI 组件
│   └── ...
├── sdks/              # 各语言 SDK
├── specs/             # API 规范
└── themes/            # 主题文件
```

### Instance.state() 模式

这是 OpenCode 中的核心设计模式 —— **全局懒加载单例模式**。

```typescript
// 示例：packages/opencode/src/project/instance.ts
export namespace Instance {
  let state: State | undefined;
  
  export function state(): State {
    if (!state) {
      state = initialize();
    }
    return state;
  }
}
```

**设计思想**：
- 延迟初始化，按需加载
- 全局唯一状态管理
- 避免循环依赖问题

### Namespace 模块组织

OpenCode 大量使用 TypeScript 的 `namespace` 来组织相关功能：

```typescript
export namespace Agent {
  export interface Definition { ... }
  export function create() { ... }
  export function list() { ... }
}
```

## 架构设计

### 包关系图

```mermaid
graph TB
    subgraph "前端层"
        Desktop["desktop<br/>Electron客户端"]
        Console["console<br/>Web控制台"]
        App["app<br/>移动端"]
    end
    
    subgraph "核心层"
        OpenCode["opencode<br/>核心包"]
        SDK["sdk<br/>开发者SDK"]
    end
    
    subgraph "基础设施"
        UI["ui<br/>共享组件"]
        Util["util<br/>工具函数"]
    end
    
    Desktop --> OpenCode
    Console --> OpenCode
    App --> OpenCode
    SDK --> OpenCode
    OpenCode --> UI
    OpenCode --> Util
```

### 核心包内部结构

```
packages/opencode/src/
├── index.ts           # CLI 入口
├── project/
│   └── instance.ts    # 全局状态管理
├── agent/             # Agent 系统
├── session/           # Session 管理
├── provider/          # LLM Provider
├── tool/              # 工具系统
├── permission/        # 权限控制
├── bus/               # 事件总线
├── config/            # 配置系统
├── mcp/               # MCP 协议
├── lsp/               # LSP 集成
├── plugin/            # 插件系统
├── storage/           # 存储系统
├── snapshot/          # 快照系统
└── server/            # HTTP Server
```

## 源码分析

### 关键入口文件

**CLI 入口**: `packages/opencode/src/index.ts`

```typescript
// 待填充：分析 index.ts 的核心逻辑
```

**Instance 状态管理**: `packages/opencode/src/project/instance.ts`

```typescript
// 待填充：分析 Instance.state() 的实现
```

## 设计思考

### 为什么使用 Monorepo？

1. **代码共享**：核心逻辑在 `opencode` 包，多端复用
2. **类型安全**：TypeScript 类型可以跨包共享
3. **统一发布**：版本管理和发布流程一致

### 为什么使用 Namespace 而非 Class？

1. **函数式风格**：更适合工具类函数的组织
2. **Tree-shaking 友好**：未使用的函数可以被移除
3. **避免 this 绑定问题**：纯函数更易测试

### 与其他 AI 编程工具的对比

| 特性 | OpenCode | Claude Code | Cursor |
|------|----------|-------------|--------|
| 开源 | ✅ | ❌ | ❌ |
| Provider 无关 | ✅ | ❌ | 部分 |
| LSP 支持 | ✅ | ❌ | ✅ |
| 终端优先 | ✅ | ✅ | ❌ |

## 实践练习

### 练习 1：探索项目结构

```bash
# 查看包列表
ls packages/

# 查看核心包结构
tree packages/opencode/src/ -L 1
```

### 练习 2：追踪 Instance.state()

1. 打开 `packages/opencode/src/project/instance.ts`
2. 在 `state()` 函数设置断点
3. 运行 `bun run dev` 观察初始化流程

### 练习 3：理解包依赖

查看 `packages/opencode/package.json` 中的依赖关系，理解核心包依赖了哪些外部库。

## 总结

- OpenCode 采用 **Monorepo** 架构，核心逻辑在 `packages/opencode/`
- **Instance.state()** 模式是全局状态管理的核心
- 使用 **Namespace** 组织模块，函数式风格
- 客户端 (desktop/console/app) 依赖核心包，实现多端复用

---

**下一篇**: [02-配置系统](./02-config-system.md)
