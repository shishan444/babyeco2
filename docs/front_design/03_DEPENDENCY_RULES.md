# BabyEco 前端依赖规则

> 版本：V1.0 | 日期：2026-03-29

---

## 1. 四层依赖方向图

```
┌─────────────────────────────────────────────────┐
│  Presentation Layer                              │
│  (pages, components/ui, components/layout)       │
│                                                   │
│  可以导入 ↓↓↓↓                                    │
└───────────┬─────────────────────────────────────┘
            │
            v
┌─────────────────────────────────────────────────┐
│  Application Layer                               │
│  (features/*/hooks, features/*/stores)           │
│                                                   │
│  可以导入 ↓↓↓↓                                    │
└───────────┬─────────────────────────────────────┘
            │
            v
┌─────────────────────────────────────────────────┐
│  Domain Layer (packages/shared/src/domain)       │
│  (entities, enums, value-objects, validators)    │
│                                                   │
│  零导入（不依赖任何层）                             │
└─────────────────────────────────────────────────┘
            ^
            │
┌───────────┴─────────────────────────────────────┐
│  Infrastructure Layer (packages/shared/src/       │
│                        infrastructure)            │
│  (api, storage, constants)                        │
│                                                   │
│  仅导入 Domain 类型定义                            │
└─────────────────────────────────────────────────┘
```

### 核心原则

**依赖方向严格单向：外层 → 内层。内层绝对不感知外层。**

```
Presentation → Application → Domain ← Infrastructure
                                  ↑
                           （仅类型引用）
```

---

## 2. 层间允许/禁止矩阵

### 2.1 允许的导入关系

| 导入方 | 被导入方 | 允许内容 |
|--------|---------|---------|
| Presentation | Application | 调用 Hook 返回值、Store 的 action/selector |
| Presentation | Domain（间接） | 使用 Entity 类型做 Props 类型标注 |
| Presentation | Infrastructure（禁止） | -- |
| Application | Domain | 使用 Entity/DTO 类型、调用 Validator |
| Application | Infrastructure | 调用 API Client 方法 |
| Infrastructure | Domain | 使用 Entity/DTO 类型做泛型约束和返回值标注 |

### 2.2 禁止的导入关系

| 导入方 | 被导入方 | 原因 |
|--------|---------|------|
| Domain | 任何外层 | Domain 层必须零外部依赖 |
| Infrastructure | Application | 基础设施不感知业务编排 |
| Infrastructure | Presentation | 基础设施不感知 UI |
| Application | Presentation | 应用层不感知 UI 组件 |
| 同层不同模块（features）互导 | 模块间 | 避免模块耦合 |

### 2.3 Presentation 层内部规则

```
app/                → features/*/components, components/ui, components/layout, components/shared
features/*/components/ → features/*/hooks（调用 Hook）
components/ui/      → 无外部依赖（纯 UI 组件）
components/layout/  → components/ui, features/*/hooks
components/shared/  → components/ui
```

### 2.4 Application 层内部规则

```
features/*/hooks    → features/*/stores, infrastructure/api, domain/*
features/*/stores   → domain/*（不调用 API，由 Hook 驱动）
features/*/hooks    禁止导入其他 features 的 hooks/stores
features/*/stores   禁止导入其他 features 的 stores
```

---

## 3. 跨模块通信规则

### 3.1 禁止直接导入

```typescript
// 禁止：task 模块直接导入 point 模块的 Hook
import { usePointAccount } from '@/features/point/hooks/use-point-account';

// 正确：task 模块使用自己的 API Client，通过 TanStack Query 的 invalidation 触发 point 数据刷新
await createCheckIn(taskId, data);
queryClient.invalidateQueries({ queryKey: ['point-account'] });
```

### 3.2 跨模块数据同步方式

| 方式 | 使用场景 | 示例 |
|------|---------|------|
| Query Key Invalidation | 操作后刷新其他模块数据 | 打卡通过后 invalidate 积分数据 |
| 共享 Store | 双端跨页面状态同步 | 当前选中的孩子 ID |
| 事件总线（可选） | 松耦合通知 | 全屏庆祝动效触发 |

### 3.3 共享状态规则

仅有以下数据允许通过共享 Store 传递：

| 共享数据 | Store | 使用方 |
|---------|-------|-------|
| 当前认证用户信息 | `useAuthStore` | 所有模块 |
| 当前选中孩子 ID（家长端） | `useChildStore` | 家长端所有模块 |
| 全局加载状态 | `useAppStore` | 布局组件 |

---

## 4. 包间依赖规则

### 4.1 pnpm workspace 依赖方向

```
parent-app  ──依赖──>  @babyeco/shared
child-app   ──依赖──>  @babyeco/shared
parent-app  ──禁止──>  child-app
child-app   ──禁止──>  parent-app
```

### 4.2 @babyeco/shared 导出规则

```typescript
// packages/shared/src/index.ts
export * from './domain/entities';
export * from './domain/enums';
export * from './domain/value-objects';
export * from './domain/validators';
export * from './infrastructure/api';
export * from './infrastructure/storage';
export * from './infrastructure/constants';
```

**@babyeco/shared 不得导入**：`next`, `react`, `zustand`, `@tanstack/react-query` 或任何 APP 特有依赖。

---

## 5. 第三方库依赖约束

### 5.1 允许在 Domain 层使用的库

| 库 | 用途 |
|----|------|
| zod | Schema 校验 |
| 类型工具（TypeScript 内置） | 类型定义 |

### 5.2 允许在 Infrastructure 层使用的库

| 库 | 用途 |
|----|------|
| axios | HTTP 客户端 |
| zod | 响应数据校验 |

### 5.3 仅允许在 Presentation 层使用的库

| 库 | 用途 |
|----|------|
| gsap | 动画 |
| framer-motion | 路由过渡 |
| react-spring | 物理交互 |
| recharts | 图表 |
| epubjs | 电子书渲染 |

### 5.4 全层可用

| 库 | 用途 |
|----|------|
| react | UI 框架 |
| next | 框架 |
| zustand | 状态管理 |
| @tanstack/react-query | 服务端状态 |
| tailwindcss | 样式 |

---

## 6. ESLint 拦截规则

### 6.1 禁止导入规则 (no-restricted-imports)

```javascript
// .eslintrc.base.js
rules: {
  "no-restricted-imports": ["error", {
    "patterns": [
      // Domain 层禁止导入外层
      {
        "group": ["**/features/**", "**/components/**", "**/app/**"],
        "message": "Domain layer must not import from outer layers."
      },
      // Infrastructure 层禁止导入 Application 层
      {
        "group": ["**/features/**/hooks/**", "**/features/**/stores/**"],
        "message": "Infrastructure layer must not import from Application layer."
      }
    ],
    "paths": [
      // 禁止直接使用 axios（必须通过 api/client.ts 封装）
      {
        "name": "axios",
        "message": "Use the API client from '@/infrastructure/api/client'."
      },
      // 禁止直接使用 localStorage
      {
        "name": "localStorage",
        "importNames": ["default"],
        "message": "Use the storage abstraction from '@/infrastructure/storage'."
      }
    ]
  }]
}
```

### 6.2 模块边界规则

```javascript
// 使用 eslint-plugin-boundaries（推荐）
{
  "plugins": ["boundaries"],
  "settings": {
    "boundaries": {
      "elements": [
        { "type": "domain", "pattern": "shared/src/domain/**" },
        { "type": "infrastructure", "pattern": "shared/src/infrastructure/**" },
        { "type": "feature", "pattern": "features/*/**" },
        { "type": "ui", "pattern": "components/**" },
        { "type": "page", "pattern": "app/**" }
      ],
      "rules": {
        "domain": { "allow": [] },
        "infrastructure": { "allow": ["domain"] },
        "feature": { "allow": ["domain", "infrastructure", "feature-self"] },
        "ui": { "allow": ["domain"] },
        "page": { "allow": ["feature", "ui", "domain"] }
      }
    }
  }
}
```

### 6.3 feature-self 说明

`feature-self` 表示一个 feature 模块可以导入自身内部的文件，但不能导入其他 feature 模块的文件。例如 `features/task/hooks` 可以导入 `features/task/stores`，但不能导入 `features/point/stores`。

---

## 7. 循环依赖检测

### 7.1 构建时检测

在 `next.config.ts` 中配置：

```typescript
// 构建时如果有循环依赖，发出警告或报错
// 使用 madge 工具检测
// pnpm exec madge --circular src/
```

### 7.2 运行时防护

TanStack Query 的 queryKey 命名空间隔离：

```typescript
// queryKey 命名规范，避免跨模块 key 冲突
const taskKeys = {
  all: ['tasks'] as const,
  lists: () => [...taskKeys.all, 'list'] as const,
  list: (filters: TaskFilters) => [...taskKeys.lists(), filters] as const,
  detail: (id: string) => [...taskKeys.all, 'detail', id] as const,
};

const pointKeys = {
  all: ['points'] as const,
  account: (childId: string) => [...pointKeys.all, 'account', childId] as const,
  transactions: (childId: string) => [...pointKeys.all, 'transactions', childId] as const,
};
```
