# BabyEco 前端目录结构

> 版本：V1.0 | 日期：2026-03-29

---

## 1. Monorepo 顶层结构

```
babyeco-frontend/
├── pnpm-workspace.yaml
├── package.json                    # 根 package.json（scripts、devDependencies）
├── turbo.json                      # Turborepo 配置（可选）
├── tsconfig.base.json              # 共享 TS 配置
├── tailwind.config.base.ts         # 共享 Tailwind 配置
├── .eslintrc.base.js               # 共享 ESLint 配置
│
├── packages/
│   ├── shared/                     # 双端共享代码
│   │   ├── package.json
│   │   ├── tsconfig.json
│   │   └── src/
│   │       ├── domain/             # 领域层
│   │       │   ├── entities/       # 实体类型
│   │       │   │   ├── parent.ts
│   │       │   │   ├── child.ts
│   │       │   │   ├── task.ts
│   │       │   │   ├── check-in.ts
│   │       │   │   ├── point-account.ts
│   │       │   │   ├── point-transaction.ts
│   │       │   │   ├── point-deduction.ts
│   │       │   │   ├── reward.ts
│   │       │   │   ├── redemption.ts
│   │       │   │   ├── book.ts
│   │       │   │   ├── reading.ts
│   │       │   │   ├── reading-challenge.ts
│   │       │   │   ├── ai-role.ts
│   │       │   │   ├── ai-conversation.ts
│   │       │   │   ├── notification.ts
│   │       │   │   └── index.ts
│   │       │   ├── enums/          # 枚举定义
│   │       │   │   ├── task.ts
│   │       │   │   ├── point.ts
│   │       │   │   ├── reward.ts
│   │       │   │   ├── reading.ts
│   │       │   │   └── index.ts
│   │       │   ├── value-objects/  # 值对象
│   │       │   │   ├── pagination.ts
│   │       │   │   ├── api-response.ts
│   │       │   │   ├── money.ts
│   │       │   │   └── index.ts
│   │       │   └── validators/     # Zod Schema
│   │       │       ├── task.schema.ts
│   │       │       ├── reward.schema.ts
│   │       │       ├── point.schema.ts
│   │       │       └── index.ts
│   │       │
│   │       └── infrastructure/     # 基础设施层
│   │           ├── api/            # HTTP 客户端
│   │           │   ├── client.ts       # axios 实例 + 拦截器
│   │           │   ├── types.ts        # 通用响应类型
│   │           │   ├── auth.api.ts
│   │           │   ├── user-profile.api.ts
│   │           │   ├── task.api.ts
│   │           │   ├── point.api.ts
│   │           │   ├── reward.api.ts
│   │           │   ├── entertainment.api.ts
│   │           │   ├── reading.api.ts
│   │           │   ├── ai-chat.api.ts
│   │           │   ├── growth.api.ts
│   │           │   ├── notification.api.ts
│   │           │   └── index.ts
│   │           ├── storage/        # 本地存储抽象
│   │           │   ├── token.storage.ts
│   │           │   ├── settings.storage.ts
│   │           │   └── index.ts
│   │           └── constants/      # 常量
│   │               ├── api-routes.ts
│   │               ├── error-codes.ts
│   │               └── index.ts
│   │
│   ├── parent-app/                 # 家长端
│   └── child-app/                  # 孩子端
│
└── ...config files
```

---

## 2. 家长端目录结构

```
packages/parent-app/
├── package.json
├── next.config.ts
├── tsconfig.json
├── tailwind.config.ts
├── postcss.config.js
├── .env.local
│
├── public/
│   ├── images/
│   ├── icons/
│   └── sounds/
│
├── src/
│   ├── app/                        # Next.js App Router
│   │   ├── layout.tsx                  # 根布局（字体、全局 Provider）
│   │   ├── page.tsx                    # 首页（重定向至 /dashboard）
│   │   ├── not-found.tsx
│   │   ├── error.tsx
│   │   │
│   │   ├── (auth)/                     # 认证路由组（无侧边栏布局）
│   │   │   ├── layout.tsx
│   │   │   ├── login/
│   │   │   │   └── page.tsx
│   │   │   └── register/
│   │   │       └── page.tsx
│   │   │
│   │   ├── (main)/                     # 主路由组（侧边栏布局）
│   │   │   ├── layout.tsx
│   │   │   │
│   │   │   ├── dashboard/              # 首页仪表盘
│   │   │   │   └── page.tsx
│   │   │   │
│   │   │   ├── children/               # 孩子档案管理
│   │   │   │   ├── page.tsx                # 孩子列表
│   │   │   │   ├── [childId]/
│   │   │   │   │   ├── page.tsx            # 孩子详情/编辑
│   │   │   │   │   └── invite-code/
│   │   │   │   │       └── page.tsx        # 邀请码管理
│   │   │   │   └── new/
│   │   │   │       └── page.tsx            # 创建孩子档案
│   │   │   │
│   │   │   ├── tasks/                  # 任务管理
│   │   │   │   ├── page.tsx                # 任务列表
│   │   │   │   ├── [taskId]/
│   │   │   │   │   └── page.tsx            # 任务详情
│   │   │   │   ├── new/
│   │   │   │   │   └── page.tsx            # 创建任务
│   │   │   │   └── templates/
│   │   │   │       └── page.tsx            # 模板库
│   │   │   │
│   │   │   ├── reviews/                # 审核中心
│   │   │   │   ├── page.tsx                # 待审列表（全部）
│   │   │   │   ├── check-ins/
│   │   │   │   │   └── [checkInId]/
│   │   │   │   │       └── page.tsx        # 打卡审核
│   │   │   │   ├── wishes/
│   │   │   │   │   └── [wishId]/
│   │   │   │   │       └── page.tsx        # 愿望审核
│   │   │   │   └── redemptions/
│   │   │   │       └── [redemptionId]/
│   │   │   │           └── page.tsx        # 兑换审核
│   │   │   │
│   │   │   ├── points/                 # 积分管理
│   │   │   │   ├── page.tsx                # 积分概览
│   │   │   │   ├── deduct/
│   │   │   │   │   └── page.tsx            # 发起扣分
│   │   │   │   └── health-check/
│   │   │   │       └── page.tsx            # 健康检测
│   │   │   │
│   │   │   ├── rewards/                # 兑换项管理
│   │   │   │   ├── page.tsx                # 兑换项列表
│   │   │   │   ├── new/
│   │   │   │   │   └── page.tsx            # 创建兑换项
│   │   │   │   └── [itemId]/
│   │   │   │       └── page.tsx            # 编辑兑换项
│   │   │   │
│   │   │   ├── entertainment/          # 娱乐内容管理
│   │   │   │   ├── page.tsx                # 电子书列表
│   │   │   │   ├── new/
│   │   │   │   │   └── page.tsx            # 上传电子书
│   │   │   │   └── [bookId]/
│   │   │   │       └── page.tsx            # 编辑电子书
│   │   │   │
│   │   │   ├── reading/                # 阅读报告
│   │   │   │   ├── page.tsx                # 阅读报告列表
│   │   │   │   └── [readingId]/
│   │   │   │       └── page.tsx            # 单次阅读报告
│   │   │   │
│   │   │   ├── growth/                 # 成长看板（镜像）
│   │   │   │   └── page.tsx
│   │   │   │
│   │   │   ├── ai-reports/             # AI 对话报告
│   │   │   │   └── page.tsx
│   │   │   │
│   │   │   ├── notifications/          # 通知中心
│   │   │   │   └── page.tsx
│   │   │   │
│   │   │   └── settings/               # 设置
│   │   │       └── page.tsx
│   │   │
│   │   └── onboarding/                 # 新手引导
│   │       └── page.tsx
│   │
│   ├── features/                   # 业务模块
│   │   ├── auth/
│   │   │   ├── hooks/
│   │   │   │   ├── use-auth.ts
│   │   │   │   └── use-login-mutation.ts
│   │   │   ├── stores/
│   │   │   │   └── auth.store.ts
│   │   │   └── components/
│   │   │       ├── login-form.tsx
│   │   │       └── register-form.tsx
│   │   │
│   │   ├── children/
│   │   │   ├── hooks/
│   │   │   │   ├── use-children.ts
│   │   │   │   ├── use-child-detail.ts
│   │   │   │   └── use-invite-code.ts
│   │   │   ├── components/
│   │   │   │   ├── child-card.tsx
│   │   │   │   ├── child-form.tsx
│   │   │   │   └── invite-code-display.tsx
│   │   │   └── stores/
│   │   │       └── child.store.ts
│   │   │
│   │   ├── task/
│   │   │   ├── hooks/
│   │   │   │   ├── use-tasks.ts
│   │   │   │   ├── use-task-templates.ts
│   │   │   │   ├── use-create-task.ts
│   │   │   │   └── use-task-detail.ts
│   │   │   ├── components/
│   │   │   │   ├── task-form.tsx
│   │   │   │   ├── task-card.tsx
│   │   │   │   ├── template-picker.tsx
│   │   │   │   └── streak-config.tsx
│   │   │   └── stores/
│   │   │       └── task.store.ts
│   │   │
│   │   ├── review/
│   │   │   ├── hooks/
│   │   │   │   ├── use-pending-reviews.ts
│   │   │   │   ├── use-approve-check-in.ts
│   │   │   │   ├── use-reject-check-in.ts
│   │   │   │   ├── use-review-wish.ts
│   │   │   │   └── use-review-redemption.ts
│   │   │   ├── components/
│   │   │   │   ├── check-in-review-card.tsx
│   │   │   │   ├── wish-review-card.tsx
│   │   │   │   ├── redemption-review-card.tsx
│   │   │   │   └── review-tabs.tsx
│   │   │   └── stores/
│   │   │       └── review.store.ts
│   │   │
│   │   ├── point/
│   │   │   ├── hooks/
│   │   │   │   ├── use-point-account.ts
│   │   │   │   ├── use-point-transactions.ts
│   │   │   │   ├── use-deduct-points.ts
│   │   │   │   └── use-health-check.ts
│   │   │   ├── components/
│   │   │   │   ├── deduct-form.tsx
│   │   │   │   ├── health-check-result.tsx
│   │   │   │   └── transaction-list.tsx
│   │   │   └── stores/
│   │   │       └── point.store.ts
│   │   │
│   │   ├── reward/
│   │   │   ├── hooks/
│   │   │   │   ├── use-rewards.ts
│   │   │   │   └── use-reward-crud.ts
│   │   │   ├── components/
│   │   │   │   ├── reward-form.tsx
│   │   │   │   └── reward-card.tsx
│   │   │   └── stores/
│   │   │       └── reward.store.ts
│   │   │
│   │   ├── entertainment/
│   │   │   ├── hooks/
│   │   │   │   ├── use-books.ts
│   │   │   │   └── use-book-crud.ts
│   │   │   ├── components/
│   │   │   │   ├── book-upload-form.tsx
│   │   │   │   ├── book-card.tsx
│   │   │   │   └── points-config-form.tsx
│   │   │   └── stores/
│   │   │       └── entertainment.store.ts
│   │   │
│   │   ├── reading/
│   │   │   ├── hooks/
│   │   │   │   ├── use-reading-reports.ts
│   │   │   │   └── use-reading-detail.ts
│   │   │   ├── components/
│   │   │   │   ├── report-card.tsx
│   │   │   │   ├── dimension-radar.tsx
│   │   │   │   └── growth-trend-chart.tsx
│   │   │   └── stores/
│   │   │       └── reading.store.ts
│   │   │
│   │   ├── ai-chat/
│   │   │   ├── hooks/
│   │   │   │   └── use-ai-reports.ts
│   │   │   ├── components/
│   │   │   │   └── report-card.tsx
│   │   │   └── stores/
│   │   │       └── ai-chat.store.ts
│   │   │
│   │   ├── notification/
│   │   │   ├── hooks/
│   │   │   │   ├── use-notifications.ts
│   │   │   │   └── use-unread-count.ts
│   │   │   ├── components/
│   │   │   │   └── notification-badge.tsx
│   │   │   └── stores/
│   │   │       └── notification.store.ts
│   │   │
│   │   └── onboarding/
│   │       ├── hooks/
│   │       │   └── use-onboarding.ts
│   │       ├── components/
│   │       │   ├── step-indicator.tsx
│   │       │   └── template-recommend.tsx
│   │       └── stores/
│   │           └── onboarding.store.ts
│   │
│   ├── components/                 # 通用 UI 组件
│   │   ├── ui/                     # shadcn/ui 基础组件
│   │   │   ├── button.tsx
│   │   │   ├── input.tsx
│   │   │   ├── select.tsx
│   │   │   ├── dialog.tsx
│   │   │   ├── toast.tsx
│   │   │   ├── tabs.tsx
│   │   │   ├── card.tsx
│   │   │   ├── badge.tsx
│   │   │   └── ...
│   │   ├── layout/
│   │   │   ├── app-shell.tsx
│   │   │   ├── sidebar.tsx
│   │   │   ├── header.tsx
│   │   │   └── breadcrumb.tsx
│   │   └── shared/
│   │       ├── loading-spinner.tsx
│   │       ├── error-boundary.tsx
│   │       ├── empty-state.tsx
│   │       ├── pagination.tsx
│   │       └── confirm-dialog.tsx
│   │
│   ├── lib/                        # 工具库
│   │   ├── utils.ts
│   │   ├── format.ts               # 日期、数字格式化
│   │   └── query-client.ts         # TanStack Query 配置
│   │
│   └── styles/
│       ├── globals.css
│       └── variables.css
```

---

## 3. 孩子端目录结构

```
packages/child-app/
├── package.json
├── next.config.ts
├── tsconfig.json
├── tailwind.config.ts
├── postcss.config.js
├── .env.local
│
├── public/
│   ├── images/
│   ├── icons/
│   └── sounds/                    # 音效文件（积分到账、庆祝等）
│
├── src/
│   ├── app/
│   │   ├── layout.tsx                  # 根布局
│   │   ├── page.tsx                    # 首页（重定向至 /home）
│   │   ├── not-found.tsx
│   │   ├── error.tsx
│   │   │
│   │   ├── (auth)/                     # 认证路由组
│   │   │   ├── layout.tsx
│   │   │   ├── bind/
│   │   │   │   └── page.tsx            # 邀请码绑定
│   │   │   └── login/
│   │   │       └── page.tsx            # 孩子登录
│   │   │
│   │   ├── (main)/                     # 主路由组（底部 Tab 布局）
│   │   │   ├── layout.tsx
│   │   │   │
│   │   │   ├── home/                   # 首页（积分总览 + 当前目标）
│   │   │   │   └── page.tsx
│   │   │   │
│   │   │   ├── tasks/                  # 任务列表
│   │   │   │   ├── page.tsx
│   │   │   │   └── [taskId]/
│   │   │   │       └── page.tsx        # 任务详情 + 打卡
│   │   │   │
│   │   │   ├── rewards/                # 兑换中心
│   │   │   │   ├── page.tsx                # 兑换列表 + 愿望清单
│   │   │   │   ├── wishes/
│   │   │   │   │   └── new/
│   │   │   │   │       └── page.tsx        # 添加愿望
│   │   │   │   └── redemptions/
│   │   │   │       └── [redemptionId]/
│   │   │   │           └── page.tsx        # 兑换详情/计时器
│   │   │   │
│   │   │   ├── entertainment/          # 娱乐模块
│   │   │   │   ├── page.tsx                # 电子书列表
│   │   │   │   └── [bookId]/
│   │   │   │       └── page.tsx            # 阅读页面
│   │   │   │
│   │   │   ├── ai-chat/                # AI 问答
│   │   │   │   ├── page.tsx                # 角色选择
│   │   │   │   └── [conversationId]/
│   │   │   │       └── page.tsx            # 对话页面
│   │   │   │
│   │   │   ├── growth/                 # 成长看板
│   │   │   │   └── page.tsx
│   │   │   │
│   │   │   └── profile/                # 个人中心
│   │   │       └── page.tsx
│   │   │
│   │   └── onboarding/                 # 新手引导
│   │       └── page.tsx
│   │
│   ├── features/
│   │   ├── auth/
│   │   │   ├── hooks/
│   │   │   │   ├── use-auth.ts
│   │   │   │   └── use-bind.ts
│   │   │   ├── stores/
│   │   │   │   └── auth.store.ts
│   │   │   └── components/
│   │   │       └── bind-form.tsx
│   │   │
│   │   ├── task/
│   │   │   ├── hooks/
│   │   │   │   ├── use-tasks.ts
│   │   │   │   └── use-check-in.ts
│   │   │   ├── components/
│   │   │   │   ├── task-card.tsx
│   │   │   │   ├── check-in-form.tsx
│   │   │   │   └── streak-display.tsx
│   │   │   └── stores/
│   │   │       └── task.store.ts
│   │   │
│   │   ├── point/
│   │   │   ├── hooks/
│   │   │   │   ├── use-point-account.ts
│   │   │   │   ├── use-point-transactions.ts
│   │   │   │   └── use-deduction-confirm.ts
│   │   │   ├── components/
│   │   │   │   ├── point-display.tsx        # 数字+图形双重展示
│   │   │   │   ├── debt-clearance-guide.tsx # 负债还清引导
│   │   │   │   └── transaction-item.tsx
│   │   │   └── stores/
│   │   │       └── point.store.ts
│   │   │
│   │   ├── reward/
│   │   │   ├── hooks/
│   │   │   │   ├── use-rewards.ts
│   │   │   │   ├── use-wish-crud.ts
│   │   │   │   └── use-redemption.ts
│   │   │   ├── components/
│   │   │   │   ├── reward-card.tsx
│   │   │   │   ├── wish-form.tsx
│   │   │   │   ├── progress-bar.tsx
│   │   │   │   └── timer-display.tsx
│   │   │   └── stores/
│   │   │       └── reward.store.ts
│   │   │
│   │   ├── entertainment/
│   │   │   ├── hooks/
│   │   │   │   ├── use-books.ts
│   │   │   │   └── use-reading-session.ts
│   │   │   ├── components/
│   │   │   │   ├── book-card.tsx
│   │   │   │   └── book-reader.tsx
│   │   │   └── stores/
│   │   │       └── entertainment.store.ts
│   │   │
│   │   ├── reading/
│   │   │   ├── hooks/
│   │   │   │   ├── use-challenge.ts
│   │   │   │   └── use-reading-history.ts
│   │   │   ├── components/
│   │   │   │   ├── socratic-chat.tsx
│   │   │   │   ├── score-reveal.tsx
│   │   │   │   └── level-badge.tsx
│   │   │   └── stores/
│   │   │       └── reading.store.ts
│   │   │
│   │   ├── ai-chat/
│   │   │   ├── hooks/
│   │   │   │   ├── use-ai-roles.ts
│   │   │   │   ├── use-conversation.ts
│   │   │   │   └── use-send-message.ts
│   │   │   ├── components/
│   │   │   │   ├── role-picker.tsx
│   │   │   │   ├── chat-bubble.tsx
│   │   │   │   └── chat-input.tsx
│   │   │   └── stores/
│   │   │       └── ai-chat.store.ts
│   │   │
│   │   ├── growth/
│   │   │   ├── hooks/
│   │   │   │   ├── use-growth-overview.ts
│   │   │   │   └── use-milestones.ts
│   │   │   ├── components/
│   │   │   │   ├── milestone-timeline.tsx
│   │   │   │   ├── badge-collection.tsx
│   │   │   │   └── stats-summary.tsx
│   │   │   └── stores/
│   │   │       └── growth.store.ts
│   │   │
│   │   └── notification/
│   │       ├── hooks/
│   │       │   └── use-notifications.ts
│   │       ├── components/
│   │       │   └── notification-toast.tsx
│   │       └── stores/
│   │           └── notification.store.ts
│   │
│   ├── components/
│   │   ├── ui/                     # shadcn/ui 基础组件（同家长端）
│   │   ├── layout/
│   │   │   ├── app-shell.tsx
│   │   │   ├── bottom-tabs.tsx     # 底部导航 Tab
│   │   │   └── header.tsx
│   │   └── shared/
│   │       ├── loading-spinner.tsx
│   │       ├── error-boundary.tsx
│   │       ├── empty-state.tsx
│   │       └── confirm-dialog.tsx
│   │
│   ├── lib/
│   │   ├── utils.ts
│   │   ├── format.ts
│   │   └── query-client.ts
│   │
│   └── styles/
│       ├── globals.css
│       └── variables.css
```

---

## 4. 命名约定

### 文件命名

| 类型 | 命名规则 | 示例 |
|------|---------|------|
| 页面组件 | kebab-case | `page.tsx`, `check-in-review-card.tsx` |
| Hook 文件 | use-kebab-case | `use-auth.ts`, `use-tasks.ts` |
| Store 文件 | kebab-case.store.ts | `auth.store.ts`, `task.store.ts` |
| API 文件 | kebab-case.api.ts | `task.api.ts`, `point.api.ts` |
| 类型/Entity | kebab-case.ts | `point-account.ts`, `check-in.ts` |
| 工具函数 | kebab-case.ts | `format.ts`, `utils.ts` |
| 样式文件 | kebab-case.css | `globals.css`, `variables.css` |

### 目录命名

| 层级 | 命名规则 | 说明 |
|------|---------|------|
| features 下的模块 | kebab-case 单数 | `task/`, `reward/`, `ai-chat/` |
| hooks | `hooks/` | 模块内 Hook 集合 |
| stores | `stores/` | 模块内 Store 集合 |
| components | `components/` | 模块内组件集合 |

### 导出命名

| 类型 | 命名规则 | 示例 |
|------|---------|------|
| 组件 | PascalCase | `TaskCard`, `PointDisplay` |
| Hook | camelCase (use 前缀) | `useTasks`, `usePointAccount` |
| Store | camelCase (use 前缀) | `useAuthStore`, `useTaskStore` |
| 类型/接口 | PascalCase | `Task`, `PointAccount`, `CheckInStatus` |
| 枚举 | PascalCase | `TaskDifficulty`, `CheckInStatus` |
| 常量 | UPPER_SNAKE_CASE | `MAX_DEDUCTION_RATIO`, `DEFAULT_PAGE_SIZE` |
| API 函数 | camelCase | `getTasks`, `createCheckIn` |

---

## 5. 禁止项

| 禁止 | 说明 |
|------|------|
| 禁止在 `shared/domain` 中导入任何 APP 层代码 | Domain 层零外部依赖 |
| 禁止在 `features/` 模块间直接导入 | 模块通信通过共享 Store 或事件 |
| 禁止在页面组件 (`page.tsx`) 中写业务逻辑 | 页面仅做布局编排，逻辑在 Hook/Store |
| 禁止硬编码 API URL | 统一使用 `api-routes.ts` 常量 |
| 禁止直接使用 `localStorage` | 通过 `storage/` 抽象层访问 |
| 禁止在组件中直接调用 `fetch`/`axios` | 通过 `infrastructure/api/` 层调用 |
| 禁止文件名使用 PascalCase | React 组件文件名使用 kebab-case |
| 禁止单个文件超过 400 行 | 超过则拆分 |
| 禁止 `any` 类型 | 必须提供具体类型 |
