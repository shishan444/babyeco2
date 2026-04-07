# BabyEco 路由架构

> 版本：V1.0 | 日期：2026-03-29

---

## 1. 路由设计原则

| 原则 | 说明 |
|------|------|
| App Router | 使用 Next.js App Router（不使用 Pages Router） |
| 路由组隔离布局 | (auth) 无侧边栏，(main) 有侧边栏/底部 Tab |
| SSR 优先 | 数据获取页使用 Server Component，交互页使用 Client Component |
| 权限守卫 | 通过 middleware.ts + layout 嵌套实现路由级鉴权 |
| 操作深度 | 每个界面核心操作不超过 3 步（需求约束） |

---

## 2. 家长端路由表

### 2.1 认证路由组 `(auth)`

无侧边栏布局，未登录可访问。

| 路由路径 | 页面类型 | 认证 | 说明 |
|---------|---------|------|------|
| `/login` | CSR | 无需 | 家长登录页 |
| `/register` | CSR | 无需 | 家长注册页 |

### 2.2 主路由组 `(main)`

左侧边栏布局，必须家长认证。

| 路由路径 | 页面类型 | SSR/CSR | 说明 |
|---------|---------|---------|------|
| `/dashboard` | 首页仪表盘 | SSR | 孩子概览、待审数量、最近活动 |
| `/children` | 列表页 | SSR | 孩子档案列表 |
| `/children/new` | 表单页 | CSR | 创建孩子档案（5步引导） |
| `/children/[childId]` | 详情页 | SSR | 孩子档案详情/编辑 |
| `/children/[childId]/invite-code` | 详情页 | SSR | 邀请码管理 |
| `/tasks` | 列表页 | SSR | 任务列表（支持筛选） |
| `/tasks/new` | 表单页 | CSR | 创建任务 |
| `/tasks/[taskId]` | 详情页 | SSR | 任务详情/编辑 |
| `/tasks/templates` | 列表页 | SSR | 任务模板库 |
| `/reviews` | 列表页 | SSR | 审核中心（Tab: 打卡/愿望/兑换） |
| `/reviews/check-ins/[checkInId]` | 详情页 | CSR | 打卡审核详情 |
| `/reviews/wishes/[wishId]` | 详情页 | CSR | 愿望审核详情 |
| `/reviews/redemptions/[redemptionId]` | 详情页 | CSR | 兑换审核详情 |
| `/points` | 概览页 | SSR | 积分概览（选中孩子） |
| `/points/deduct` | 表单页 | CSR | 发起扣分 |
| `/points/health-check` | 概览页 | SSR | 积分健康检测 |
| `/rewards` | 列表页 | SSR | 兑换项管理列表 |
| `/rewards/new` | 表单页 | CSR | 创建兑换项 |
| `/rewards/[itemId]` | 详情页 | SSR | 编辑兑换项 |
| `/entertainment` | 列表页 | SSR | 电子书管理列表 |
| `/entertainment/new` | 表单页 | CSR | 上传电子书 |
| `/entertainment/[bookId]` | 详情页 | SSR | 编辑电子书 |
| `/reading` | 列表页 | SSR | 阅读报告列表 |
| `/reading/[readingId]` | 详情页 | SSR | 单次阅读报告（四维分析） |
| `/growth` | 概览页 | SSR | 成长看板（镜像孩子视角） |
| `/ai-reports` | 列表页 | SSR | AI 对话聚合报告 |
| `/notifications` | 列表页 | SSR | 通知中心 |
| `/settings` | 设置页 | CSR | 通知设置、账户设置 |

### 2.3 独立路由

| 路由路径 | 说明 |
|---------|------|
| `/onboarding` | 新手引导（5 步流程，独立布局） |

---

## 3. 孩子端路由表

### 3.1 认证路由组 `(auth)`

全屏布局，未登录可访问。

| 路由路径 | 页面类型 | 认证 | 说明 |
|---------|---------|------|------|
| `/bind` | CSR | 无需 | 邀请码绑定页 |
| `/login` | CSR | 无需 | 孩子登录页 |

### 3.2 主路由组 `(main)`

底部 Tab 布局，必须孩子认证。

| 路由路径 | Tab | 页面类型 | 说明 |
|---------|-----|---------|------|
| `/home` | 首页 | CSR | 积分总览 + 当前目标进度 + 快捷任务 |
| `/tasks` | 任务 | CSR | 任务列表 |
| `/tasks/[taskId]` | 任务 | CSR | 任务详情 + 打卡 |
| `/rewards` | 兑换 | CSR | 兑换列表 + 愿望清单 |
| `/rewards/wishes/new` | 兑换 | CSR | 添加愿望 |
| `/rewards/redemptions/[redemptionId]` | 兑换 | CSR | 兑换详情/计时器 |
| `/entertainment` | 娱乐 | CSR | 电子书列表 |
| `/entertainment/[bookId]` | 娱乐 | CSR | 阅读页面 + 问答入口 |
| `/ai-chat` | - | CSR | AI 角色选择 |
| `/ai-chat/[conversationId]` | - | CSR | AI 对话页 |
| `/growth` | - | CSR | 成长看板 |
| `/profile` | - | CSR | 个人中心（设置） |

### 3.3 独立路由

| 路由路径 | 说明 |
|---------|------|
| `/onboarding` | 新手引导（首次绑定后引导第一次打卡） |

---

## 4. 路由守卫设计

### 4.1 Next.js Middleware

```typescript
// middleware.ts (parent-app)
export function middleware(request: NextRequest) {
  const token = request.cookies.get('access_token')?.value;
  const { pathname } = request.nextUrl;

  // 公开路由
  if (pathname.startsWith('/login') || pathname.startsWith('/register')) {
    if (token) return NextResponse.redirect(new URL('/dashboard', request.url));
    return NextResponse.next();
  }

  // 受保护路由
  if (!token) {
    return NextResponse.redirect(new URL('/login', request.url));
  }

  return NextResponse.next();
}

export const config = {
  matcher: ['/((?!api|_next/static|_next/image|favicon.ico).*)'],
};
```

### 4.2 角色校验（Layout 层）

```typescript
// (main)/layout.tsx
export default async function MainLayout({ children }) {
  const session = await getSession();

  if (!session) redirect('/login');
  if (session.userType !== 'parent') redirect('/login');

  return <AppShell>{children}</AppShell>;
}
```

---

## 5. 页面跳转流程图

### 5.1 家长端核心跳转

```
注册/登录
    │
    v
[首次?] ──YES──→ /onboarding（5步引导）
    │                    │
    NO                   v
    │              /dashboard
    v
/dashboard ←──────────────┐
    │                      │
    ├── [创建孩子] ──→ /children/new ──→ /children/[id]/invite-code
    │                                           │
    ├── [创建任务] ──→ /tasks/new ──→ /tasks     │
    │                                           │
    ├── [审核] ──→ /reviews ──→ /reviews/check-ins/[id]
    │              │          ──→ /reviews/wishes/[id]
    │              │          ──→ /reviews/redemptions/[id]
    │              │                              │
    ├── [扣分] ──→ /points/deduct                │
    │              │                              │
    ├── [电子书] ──→ /entertainment/new           │
    │              │                              │
    └── [报告] ──→ /reading ──→ /reading/[id]    │
                    │                              │
                    └──────────────────────────────┘
```

### 5.2 孩子端核心跳转

```
绑定/登录
    │
    v
[首次?] ──YES──→ /onboarding（引导第一次打卡）
    │                    │
    NO                   v
    │              /home
    v
/home（底部 Tab: 首页/任务/兑换/娱乐）
    │
    ├── [Tab:任务] ──→ /tasks ──→ /tasks/[id] ──打卡──→ 返回/tasks + 动效
    │
    ├── [Tab:兑换] ──→ /rewards
    │                  ├── [兑换] ──→ /rewards/redemptions/[id] ──等待审核
    │                  └── [许愿] ──→ /rewards/wishes/new ──等待家长定价
    │
    ├── [Tab:娱乐] ──→ /entertainment ──→ /entertainment/[bookId]
    │                                              │
    │                                          [读完] ──→ AI 问答挑战
    │                                              │
    │                                          [完成] ──→ 积分到账动效
    │
    ├── [AI问答] ──→ /ai-chat ──选择角色──→ /ai-chat/[conversationId]
    │
    └── [成长] ──→ /growth
```

### 5.3 审核流转跳转

```
孩子打卡 → 家长收到通知 → 家长 /reviews 页面
                                │
                          点击待审项 → /reviews/check-ins/[id]
                                │
                    ┌───────────┼───────────┐
                    v           v           v
               [通过]      [驳回]      [超时]
                    │           │           │
                    v           v           v
             积分到账      孩子收通知    按预设策略自动处理
             孩子收通知    可提交说明
             鼓励语展示
```

---

## 6. 路由级别数据加载

### 6.1 SSR 数据加载（家长端）

```typescript
// (main)/tasks/page.tsx (Server Component)
export default async function TasksPage({ searchParams }) {
  const session = await getSession();
  const tasks = await taskApi.getTasks({
    parentId: session.userId,
    status: searchParams.status || 'active',
  });

  return <TaskList initialData={tasks} />;
}
```

### 6.2 CSR 数据加载（孩子端）

```typescript
// (main)/home/page.tsx (Client Component)
'use client';

export default function HomePage() {
  const { data: account } = usePointAccount();
  const { data: goal } = useCurrentGoal();
  const { data: tasks } = useTasks({ status: 'active', limit: 3 });

  return (
    <>
      <PointDisplay account={account} />
      <CurrentGoalProgress goal={goal} />
      <QuickTaskList tasks={tasks} />
    </>
  );
}
```

### 6.3 并行数据加载

家长端仪表盘需要多个接口数据，使用 Next.js 并行加载：

```typescript
// dashboard/page.tsx
export default async function DashboardPage() {
  const session = await getSession();
  const [children, pendingCount, recentActivity] = await Promise.all([
    userProfileApi.getChildren(session.userId),
    reviewApi.getPendingCount(session.userId),
    notificationApi.getRecent(session.userId, 5),
  ]);

  return <Dashboard children={children} pendingCount={pendingCount} recentActivity={recentActivity} />;
}
```
