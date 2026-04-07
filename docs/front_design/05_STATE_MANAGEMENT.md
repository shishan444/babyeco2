# BabyEco 状态管理

> 版本：V1.0 | 日期：2026-03-29

---

## 1. 状态分层决策树

```
需要管理的状态
│
├── 来自服务端的数据？（积分余额、任务列表、兑换记录...）
│   YES → TanStack Query 管理缓存、重试、乐观更新
│   NO ↓
│
├── 跨多个页面/组件共享？（当前选中孩子、认证信息...）
│   YES → Zustand Store（持久化按需）
│   NO ↓
│
├── 仅单个组件内部使用？（表单临时值、弹窗开关...）
│   YES → React useState / useReducer
│   NO ↓
│
└── URL 参数驱动的状态？（分页游标、筛选条件...）
    YES → URL Search Params（Next.js useSearchParams）
```

### 状态管理分工

| 状态类型 | 管理工具 | 特征 | 示例 |
|---------|---------|------|------|
| 服务端状态 | TanStack Query | 需要缓存、自动刷新、乐观更新 | 任务列表、积分账户、通知列表 |
| 全局客户端状态 | Zustand | 跨页面共享、需持久化 | 认证信息、当前选中孩子、主题设置 |
| 局部 UI 状态 | React useState | 组件内部、生命周期短 | 弹窗开关、表单输入值、Tab 选中 |
| URL 状态 | URL Params | 可分享、可回退 | 分页游标、筛选条件、搜索词 |

---

## 2. Zustand Store Interface

### 2.1 Auth Store

双端共享认证状态，但 Token 类型不同。

```typescript
// shared/stores/auth.store.ts

interface AuthState {
  // State
  accessToken: string | null;
  refreshToken: string | null;
  expiresAt: string | null;
  userId: string | null;             // parentId 或 childId
  userType: 'parent' | 'child' | null;
  isAuthenticated: boolean;

  // Actions
  setAuth: (tokens: TokenResponse, userType: 'parent' | 'child', userId: string) => void;
  clearAuth: () => void;
  refreshAccessToken: (newToken: string, expiresAt: string) => void;
}

// Token 持久化到 localStorage（通过 storage 抽象层）
// persist middleware: { name: 'babyeco-auth' }
```

### 2.2 Parent App - Child Selection Store

```typescript
// parent-app/features/children/stores/child.store.ts

interface ChildSelectionState {
  // State
  selectedChildId: string | null;
  children: Child[];

  // Actions
  setSelectedChild: (childId: string) => void;
  setChildren: (children: Child[]) => void;
  removeChild: (childId: string) => void;
}

// persist middleware: { name: 'babyeco-selected-child' }
```

### 2.3 Child App - Entertainment Timer Store

```typescript
// child-app/features/entertainment/stores/entertainment.store.ts

interface TimerState {
  // State
  activeTimer: {
    redemptionId: string;
    startedAt: string;
    expiresAt: string;
    remainingSeconds: number;
  } | null;

  // Actions
  startTimer: (redemptionId: string, expiresAt: string) => void;
  tick: () => void;
  stopTimer: () => void;
}
```

### 2.4 Reading Challenge Store

```typescript
// child-app/features/reading/stores/reading.store.ts

interface ChallengeState {
  // State
  challengeId: string | null;
  currentRound: number;
  totalRounds: number;
  messages: ChallengeMessage[];
  status: 'idle' | 'in_progress' | 'completed' | 'abandoned';
  result: ChallengeResult | null;

  // Actions
  startChallenge: (challengeId: string, totalRounds: number, aiMessage: string) => void;
  addAiMessage: (content: string) => void;
  addChildMessage: (content: string) => void;
  setRound: (round: number) => void;
  completeChallenge: (result: ChallengeResult) => void;
  resetChallenge: () => void;
}

interface ChallengeMessage {
  role: 'ai' | 'child';
  content: string;
  roundNumber: number;
  timestamp: string;
}

interface ChallengeResult {
  overallScore: number;
  level: ReadingLevel;
  levelLabel: string;
  stars: number;
  pointsAwarded: number;
  dimensions: ReadingDimensions;
  aiSummary: string;
}
```

### 2.5 Notification Store

```typescript
// 双端各自实例化

interface NotificationState {
  // State
  unreadCount: number;

  // Actions
  setUnreadCount: (count: number) => void;
  incrementUnread: () => void;
  clearUnread: () => void;
}
```

---

## 3. TanStack Query 策略

### 3.1 Query Key 命名空间

每个模块的 queryKey 命名空间隔离，防止冲突。

```typescript
const taskKeys = {
  all: ['tasks'] as const,
  lists: () => [...taskKeys.all, 'list'] as const,
  list: (filters: TaskFilters) => [...taskKeys.lists(), filters] as const,
  detail: (id: string) => [...taskKeys.all, 'detail', id] as const,
  templates: (category?: string) => [...taskKeys.all, 'templates', category] as const,
};

const pointKeys = {
  all: ['points'] as const,
  account: (childId: string) => [...pointKeys.all, 'account', childId] as const,
  transactions: (childId: string, filters?: TransactionFilters) =>
    [...pointKeys.all, 'transactions', childId, filters] as const,
  healthCheck: (childId: string) => [...pointKeys.all, 'health-check', childId] as const,
};

const rewardKeys = {
  all: ['rewards'] as const,
  items: (filters?: RewardFilters) => [...rewardKeys.all, 'items', filters] as const,
  item: (id: string) => [...rewardKeys.all, 'item', id] as const,
  redemptions: (childId: string, filters?: RedemptionFilters) =>
    [...rewardKeys.all, 'redemptions', childId, filters] as const,
};

const readingKeys = {
  all: ['reading'] as const,
  history: (childId: string) => [...readingKeys.all, 'history', childId] as const,
  report: (readingId: string) => [...readingKeys.all, 'report', readingId] as const,
};

const notificationKeys = {
  all: ['notifications'] as const,
  list: (filters?: NotificationFilters) => [...notificationKeys.all, 'list', filters] as const,
  unreadCount: () => [...notificationKeys.all, 'unread-count'] as const,
};
```

### 3.2 缓存策略

| 数据类型 | staleTime | gcTime | refetchOnWindowFocus | refetchInterval |
|---------|-----------|--------|---------------------|----------------|
| 认证 Token | Infinity | Infinity | false | - |
| 孩子档案列表 | 5min | 30min | true | - |
| 任务列表 | 30s | 10min | true | - |
| 积分账户 | 10s | 5min | true | 30s (孩子端) |
| 积分流水 | 30s | 10min | true | - |
| 兑换项列表 | 2min | 10min | true | - |
| 阅读报告 | 5min | 30min | false | - |
| 通知列表 | 0 (always fresh) | 5min | true | - |
| 未读通知数 | 0 | 5min | true | 30s |
| AI 角色 | 10min | 30min | false | - |
| 任务模板 | 30min | 60min | false | - |

### 3.3 乐观更新策略

以下操作使用乐观更新，提升用户感知响应速度：

| 操作 | 乐观更新行为 | 回滚条件 |
|------|------------|---------|
| 孩子打卡 | 立即在任务列表中显示新打卡状态 | API 返回错误 |
| 家长审核通过 | 立即从待审列表移除，积分数字动画增加 | API 返回错误 |
| 家长审核驳回 | 立即从待审列表移除 | API 返回错误 |
| 孩子发起兑换 | 立即冻结积分，添加兑换记录 | API 返回积分不足等错误 |
| 家长扣分确认 | 积分数字减少动画 | API 返回保护机制触发 |
| 通知标记已读 | 立即更新未读计数 | - |

### 3.4 乐观更新伪代码骨架

```typescript
// use-check-in.ts
function useCheckIn(taskId: string) {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (data: CheckInRequest) => taskApi.checkIn(taskId, data),

    onMutate: async (data) => {
      // 取消正在进行的查询，防止覆盖乐观更新
      await queryClient.cancelQueries({ queryKey: taskKeys.detail(taskId) });

      // 保存快照用于回滚
      const previousTask = queryClient.getQueryData(taskKeys.detail(taskId));

      // 乐观更新任务详情中的打卡状态
      queryClient.setQueryData(taskKeys.detail(taskId), (old: Task) => ({
        ...old,
        // 更新乐观状态
      }));

      return { previousTask };
    },

    onError: (_err, _data, context) => {
      // 回滚到快照
      if (context?.previousTask) {
        queryClient.setQueryData(taskKeys.detail(taskId), context.previousTask);
      }
    },

    onSettled: () => {
      // 后台重新获取最新数据
      queryClient.invalidateQueries({ queryKey: taskKeys.detail(taskId) });
      queryClient.invalidateQueries({ queryKey: pointKeys.all });
    },
  });
}
```

---

## 4. Hook 契约

### 4.1 Query Hook 模式

所有 Query Hook 必须返回标准 TanStack Query 结果类型：

```typescript
// 命名规范：use{Entity}{Action}
// 返回 UseQueryResult 或 UseInfiniteQueryResult

function useTasks(filters: TaskFilters): UseQueryResult<PaginatedResponse<Task>> { ... }
function useTaskDetail(taskId: string): UseQueryResult<Task> { ... }
function usePointAccount(childId: string): UseQueryResult<PointAccount> { ... }
function usePendingReviews(filters?: ReviewFilters): UseQueryResult<PaginatedResponse<ReviewItem>> { ... }
```

### 4.2 Mutation Hook 模式

所有 Mutation Hook 必须返回标准 TanStack Mutation 结果类型：

```typescript
// 命名规范：use{Entity}{Action}Mutation
// 返回 UseMutationResult

function useCreateTaskMutation(): UseMutationResult<Task, Error, CreateTaskRequest> { ... }
function useCheckInMutation(taskId: string): UseMutationResult<CheckInResponse, Error, CheckInRequest> { ... }
function useApproveCheckInMutation(): UseMutationResult<ApproveResponse, Error, { checkInId: string; encouragement?: string }> { ... }
function useDeductPointsMutation(): UseMutationResult<DeductionResponse, Error, DeductPointsRequest> { ... }
```

### 4.3 Hook 实现约束

| 规则 | 说明 |
|------|------|
| 禁止 Hook 内直接使用 useState 管理服务端数据 | 服务端数据一律通过 TanStack Query |
| 禁止 Hook 内硬编码 API 路径 | 使用 `api-routes.ts` 常量 |
| 必须 导出 queryKey | 供外部组件做乐观更新或缓存失效 |
| 禁止 Hook 返回 JSX | Hook 只返回数据和操作函数 |
| Mutation Hook 必须处理 onSuccess | 失效相关 queryKey，触发缓存更新 |

---

## 5. 数据刷新策略

### 5.1 主动失效场景

| 用户操作 | 需要失效的 queryKey |
|---------|-------------------|
| 打卡成功 | taskKeys.detail(taskId), pointKeys.account, growthKeys.overview |
| 审核通过 | taskKeys.detail, pointKeys.account, notificationKeys.list |
| 发起扣分 | pointKeys.account, pointKeys.transactions |
| 兑换申请 | pointKeys.account, rewardKeys.redemptions |
| 兑换同意/拒绝 | pointKeys.account, rewardKeys.redemptions, notificationKeys.list |
| 愿望提交 | rewardKeys.items |
| 阅读问答完成 | readingKeys.history, pointKeys.account, entertainmentKeys.books |
| AI 发送消息 | aiChatKeys.conversation |
| 通知已读 | notificationKeys.list, notificationKeys.unreadCount |

### 5.2 轮询刷新场景

| 场景 | 轮询间隔 | 触发条件 |
|------|---------|---------|
| 孩子端积分余额 | 30s | 孩子端积分页面在前台 |
| 未读通知数 | 30s | 应用在前台运行 |
| 阅读问答等待 AI 回复 | 2s | AI 响应超时后的降级轮询（优先使用 SSE） |
