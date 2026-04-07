# BabyEco 前端架构总览

> 版本：V1.0 | 日期：2026-03-29
> 产品：儿童行为激励经济系统 | 双端独立 Web APP（家长端 + 孩子端）

---

## 1. 系统定位

BabyEco 是一套由家长制定规则、儿童自主参与的积分经济系统。前端承担 **家长端** 和 **孩子端** 两个独立 Web APP，通过同一后端 API (`/api/v1`) 交互。

| 端 | 用户 | 核心职能 | 设计风格 |
|----|------|---------|---------|
| 家长端 | 监护人（单一主账号） | 规则制定、任务发布、审核确认、内容管控、数据分析 | 高效、不打扰；通知精准；操作不超过 3 步 |
| 孩子端 | 6-12 岁儿童 | 任务打卡、积分消费、娱乐使用、AI 问答、成长看板 | 温暖、游戏化、充满成就感；图标+文字并存；大量即时动效和音效反馈 |

---

## 2. 技术栈

| 分类 | 技术 | 版本 | 职责 |
|------|------|------|------|
| 框架 | Next.js (App Router) | >= 14 | SSR/CSR 混合渲染、路由、API 代理 |
| 语言 | TypeScript | >= 5.0 | 类型安全 |
| 样式 | Tailwind CSS + CSS Variables | >= 3.4 | 原子化样式 + 动态主题 |
| 组件库 | shadcn/ui + Radix UI | latest | 无障碍基础组件 |
| 动效（主力） | GSAP 3 + ScrollTrigger + Flip | >= 3.12 | 积分动画、进度条、庆祝动效 |
| 动效（路由） | Framer Motion | >= 11 | 页面级过渡动画 |
| 物理交互 | React Spring | >= 9 | 弹性质感交互 |
| 状态管理 | Zustand | >= 4.5 | 全局状态、模块 Store |
| 数据请求 | TanStack Query (React Query) | >= 5 | 服务端状态缓存、乐观更新 |
| 表单 | React Hook Form + Zod | latest | 表单校验 |
| 图表 | Recharts | >= 2.10 | 家长端数据可视化 |
| 电子书阅读器 | epub.js / 自定义 PDF Viewer | - | 娱乐模块电子书渲染 |
| 3D（可选） | Three.js + React Three Fiber | - | 称号解锁等增强视觉 |

---

## 3. 四层整洁架构

```
┌─────────────────────────────────────────────────────────┐
│  Presentation Layer（表现层）                              │
│  Pages / Layouts / UI Components                          │
│  职责：渲染 UI、用户交互、调用 Hooks                        │
├─────────────────────────────────────────────────────────┤
│  Application Layer（应用层）                               │
│  Hooks / Stores / Orchestrators                           │
│  职责：状态管理、业务编排、调用 Services                     │
├─────────────────────────────────────────────────────────┤
│  Domain Layer（领域层）                                    │
│  Entities / DTOs / Value Objects / Enums / Validators     │
│  职责：业务规则、类型定义、纯函数                             │
├─────────────────────────────────────────────────────────┤
│  Infrastructure Layer（基础设施层）                        │
│  API Client / SDK / Storage / Analytics                   │
│  职责：HTTP 通信、本地存储、第三方集成                        │
└─────────────────────────────────────────────────────────┘

依赖方向：外层 → 内层（严格单向）
禁止：内层不得导入外层模块
```

### 层间通信规则

```
Presentation → Application：调用 Hook/Store 的 action 和 selector
Application → Domain：使用 Entity/DTO 类型，调用纯函数验证器
Application → Infrastructure：调用 API Client 方法
Domain 不依赖任何外层
Infrastructure 仅依赖 Domain 的类型定义（泛型约束）
```

---

## 4. 双端共享策略

家长端和孩子端是两个独立构建，共享 Domain 层和 Infrastructure 层代码。

```
packages/
├── shared/                  # 双端共享
│   ├── domain/              # Entity / DTO / Enum / Validator
│   └── infrastructure/      # API Client / Storage / Constants
│
├── parent-app/              # 家长端独立构建
│   ├── app/                 # Next.js App Router
│   ├── features/            # 业务模块
│   └── ...
│
└── child-app/               # 孩子端独立构建
    ├── app/                 # Next.js App Router
    ├── features/            # 业务模块
    └── ...
```

| 共享内容 | 不共享内容 |
|---------|-----------|
| API Client 和请求封装 | 页面组件 |
| Entity/DTO 类型定义 | 状态 Store |
| 通用常量、枚举 | 业务 Hook |
| Zod 校验 Schema | 动效编排 |
| 工具函数（日期、格式化） | 样式主题 |

---

## 5. 性能基准

| 指标 | 目标值 | 测量方式 |
|------|--------|---------|
| 首屏加载（FCP） | < 1500ms | Lighthouse / Web Vitals |
| 可交互时间（TTI） | < 3000ms | Lighthouse |
| 页面切换 | < 300ms | Framer Motion 过渡完成 |
| API 请求响应（缓存命中） | < 50ms | TanStack Query staleTime |
| 积分动画帧率 | >= 55fps | GSAP ticker |
| 打卡提交反馈 | < 200ms | 本地乐观更新 |
| JS Bundle（单端） | < 250KB (gzipped) | Next.js 构建分析 |
| 图片/资源 | WebP/AVIF + lazy load | Next.js Image |

---

## 6. 关键架构决策

| 决策 | 方案 | 理由 |
|------|------|------|
| 双端独立构建 vs 单端条件渲染 | **独立构建** | 孩子端和家长端 UI 差异极大（操作深度、视觉风格、动效密度），共享构建会增加孩子端不必要的体积 |
| Monorepo vs 多仓库 | **Monorepo (pnpm workspace)** | 共享 Domain 层和 Infrastructure 层，减少类型同步成本 |
| SSR vs CSR | **混合**：首屏 SSR + 交互 CSR | 孩子端打卡页需要快速可交互；家长端数据页需要 SEO 不敏感，但首屏数据可 SSR 加速 |
| 状态管理 | **Zustand + TanStack Query** | TanStack Query 管理服务端状态（缓存、重试、乐观更新）；Zustand 管理客户端 UI 状态 |
| 动效方案 | **GSAP 为主 + Framer Motion 路由过渡** | GSAP 性能优于 Framer Motion，适合积分数字动画、进度条推进等高频场景 |
| 电子书方案 | **epub.js 封装** | 成熟的 Web 电子书渲染库，支持翻页、目录、文字选择 |

---

## 7. 文档导航

| # | 文件名 | 职责 |
|---|--------|------|
| 1 | [01_OVERVIEW.md](./01_OVERVIEW.md) | 本文档：架构总览 + 四层说明 + 性能基准 |
| 2 | [02_DIRECTORY_STRUCTURE.md](./02_DIRECTORY_STRUCTURE.md) | 完整目录树 + 命名约定 + 禁止项 |
| 3 | [03_DEPENDENCY_RULES.md](./03_DEPENDENCY_RULES.md) | 层间依赖方向图 + 允许/禁止矩阵 + ESLint 拦截 |
| 4 | [04_DATA_MODELS.md](./04_DATA_MODELS.md) | Entity/DTO/ValueObject/Enum 定义 + ER 关系 |
| 5 | [05_STATE_MANAGEMENT.md](./05_STATE_MANAGEMENT.md) | 状态分层决策树 + Store Interface + Hook 契约 |
| 6 | [06_API_CONTRACTS.md](./06_API_CONTRACTS.md) | 完整接口列表 + HTTP 客户端规范 |
| 7 | [07_COMPONENT_ARCHITECTURE.md](./07_COMPONENT_ARCHITECTURE.md) | 组件三层模型 + 模块详细设计 + 异常处理 |
| 8 | [08_ROUTING_ARCHITECTURE.md](./08_ROUTING_ARCHITECTURE.md) | 路由表 + 路由组 + 页面跳转流程图 |
| 9 | [09_ANIMATION_SYSTEM.md](./09_ANIMATION_SYSTEM.md) | 动效库分工 + 三段式交互规格 + 性能约束 |
| 10 | [10_STYLING_SYSTEM.md](./10_STYLING_SYSTEM.md) | CSS Variable 三层架构 + Design Token + 响应式 |
| 11 | [11_DEV_CONVENTIONS.md](./11_DEV_CONVENTIONS.md) | 开发公约（全部必须/禁止） |

---

## 8. 后端 API 基础信息

| 项目 | 值 |
|------|-----|
| Base URL | `/api/v1` |
| 认证方式 | `Authorization: Bearer <jwt_token>` |
| 响应格式 | `{ code: 0, message: "success", data: {...} }` |
| 分页格式 | `{ items: [], next_cursor: string | null, total: number }` |
| 时间格式 | ISO 8601：`2026-03-29T10:30:00+08:00` |
| ID 格式 | UUID v4 字符串 |
| 后端技术栈 | FastAPI + PostgreSQL + Redis + Celery |

后端模块共 11 个：auth, user_profile, task, point, reward, entertainment, reading, ai_chat, growth, notification, health。

---

## 9. MVP 功能范围

### 孩子端 MVP

- 任务打卡（附照片/文字凭证）
- 积分查看（数字+图形双重展示）
- 兑换中心（系统兑换项 + 愿望清单 + 进度条）
- 娱乐模块（电子书阅读 + AI 苏格拉底问答）
- AI 问答（单角色 + 基础知识回答 + 情绪预警）
- 成长看板（积分总览 + 目标进度 + 流水明细）
- 新手引导（5 步冷启动）

### 家长端 MVP

- 孩子档案管理（创建/编辑/邀请码）
- 任务管理（创建/编辑/归档/模板库）
- 审核中心（打卡审核/愿望审核/兑换审核）
- 积分管理（扣分操作/健康检测/定价配置）
- 娱乐内容管理（电子书上传/上下架/积分配置）
- 阅读报告推送（单次报告 + 四维分析）
- 通知管理（提醒配置/消息列表）
