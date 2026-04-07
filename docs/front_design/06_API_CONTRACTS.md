# BabyEco 前端 API 契约

> 版本：V1.0 | 日期：2026-03-29

---

## 1. HTTP 客户端规范

### 1.1 Axios 实例配置

```typescript
// shared/src/infrastructure/api/client.ts

const apiClient = axios.create({
  baseURL: process.env.NEXT_PUBLIC_API_BASE_URL || '/api/v1',
  timeout: 15000,
  headers: {
    'Content-Type': 'application/json',
  },
});

// 请求拦截器：注入 Token
apiClient.interceptors.request.use((config) => {
  const token = tokenStorage.getAccessToken();
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// 响应拦截器：统一错误处理 + Token 刷新
apiClient.interceptors.response.use(
  (response) => response,
  async (error) => {
    const originalRequest = error.config;

    // 401 且非刷新请求 → 尝试刷新 Token
    if (error.response?.status === 401 && !originalRequest._retry) {
      originalRequest._retry = true;
      try {
        const newToken = await refreshAccessToken();
        originalRequest.headers.Authorization = `Bearer ${newToken}`;
        return apiClient(originalRequest);
      } catch {
        // 刷新失败 → 清除认证状态，跳转登录页
        clearAuthAndRedirect();
        return Promise.reject(error);
      }
    }

    return Promise.reject(error);
  }
);
```

### 1.2 响应类型封装

```typescript
// 统一响应类型
interface ApiResponse<T> {
  code: number | string;
  message: string;
  data: T;
}

// 分页响应
interface PaginatedData<T> {
  items: T[];
  nextCursor: string | null;
  total: number;
}

// 错误响应
interface ApiError {
  code: string;         // 如 "TK_4001"
  message: string;      // 如 "任务不存在"
  detail: unknown | null;
}
```

### 1.3 API 函数签名约定

```typescript
// 命名规范：{verb}{Entity}，如 getTasks, createTask, updateTask

// 查询类（返回 Promise<ApiResponse<T>>）
function getTasks(params: TaskListParams): Promise<ApiResponse<PaginatedData<Task>>>;
function getTaskDetail(taskId: string): Promise<ApiResponse<Task>>;

// 创建类
function createTask(data: CreateTaskRequest): Promise<ApiResponse<Task>>;

// 更新类
function updateTask(taskId: string, data: Partial<CreateTaskRequest>): Promise<ApiResponse<Task>>;

// 操作类
function archiveTask(taskId: string): Promise<ApiResponse<{ message: string }>>;
function approveCheckIn(checkInId: string, data: { encouragement?: string }): Promise<ApiResponse<ApproveResponse>>;
```

---

## 2. 完整接口列表

### 2.1 认证模块 (auth)

| 方法 | 路径 | 认证 | 请求体 | 响应 data | 说明 |
|------|------|------|--------|----------|------|
| POST | /auth/parent/register | 无 | `{ phone, password, nickname }` | `{ parent_id, access_token, refresh_token, expires_at }` | 家长注册 |
| POST | /auth/parent/login | 无 | `{ phone, password }` | 同注册 | 家长登录 |
| POST | /auth/token/refresh | 无 | `{ refresh_token }` | `{ access_token, expires_at }` | 刷新 Token |
| POST | /auth/child/bind | 无 | `{ invite_code, child_device_id? }` | `{ child_id, child_name, parent_nickname, access_token, refresh_token }` | 孩子绑定 |
| POST | /auth/child/login | 无 | `{ child_id, device_id }` | 同绑定 | 孩子登录 |

### 2.2 用户档案模块 (user_profile)

| 方法 | 路径 | 认证 | 请求体 | 响应 data |
|------|------|------|--------|----------|
| POST | /profile/children | 家长 | `{ name, birth_year, avatar? }` | Child + invite_code |
| GET | /profile/children | 家长 | - | `Child[]` |
| PUT | /profile/children/:id | 家长 | `{ name?, birth_year?, avatar? }` | Child |
| DELETE | /profile/children/:id | 家长 | - | `{ message }` |
| POST | /profile/children/:id/regenerate-invite | 家长 | - | `{ invite_code, invite_code_expires_at }` |

### 2.3 任务模块 (task)

| 方法 | 路径 | 认证 | 请求体 | 响应 data |
|------|------|------|--------|----------|
| POST | /tasks | 家长 | CreateTaskRequest | Task |
| GET | /tasks | 家长/孩子 | Query: child_id, status, cursor, limit | PaginatedData\<Task\> |
| GET | /tasks/:id | 家长/孩子 | - | Task |
| PUT | /tasks/:id | 家长 | Partial\<CreateTaskRequest\> | Task |
| POST | /tasks/:id/archive | 家长 | - | `{ message }` |
| GET | /task-templates | 家长 | Query: category, age_range | `TaskTemplate[]` |
| POST | /tasks/:id/check-in | 孩子 | `{ photo_url?, note? }` | CheckIn |
| GET | /tasks/:id/check-ins | 家长/孩子 | Query: cursor, limit | PaginatedData\<CheckIn\> |
| POST | /check-ins/:id/approve | 家长 | `{ encouragement? }` | `{ check_in_id, status, points_awarded, streak_bonus }` |
| POST | /check-ins/:id/reject | 家长 | `{ reason }` | `{ check_in_id, status }` |
| POST | /check-ins/:id/feedback | 孩子 | `{ feedback }` | `{ message }` |
| GET | /reviews/pending | 家长 | Query: child_id, type, cursor, limit | PaginatedData\<ReviewItem\> |

### 2.4 积分模块 (point)

| 方法 | 路径 | 认证 | 请求体 | 响应 data |
|------|------|------|--------|----------|
| GET | /points/account | 孩子(家长+child_id) | Query: child_id | PointAccount |
| GET | /points/transactions | 孩子/家长 | Query: child_id, type, cursor, limit | PaginatedData\<PointTransaction\> |
| POST | /points/deduct | 家长 | `{ child_id, amount, reason, reason_template_id? }` | DeductionResponse |
| POST | /points/deduct/:id/force-confirm | 家长 | - | `{ deduction_id, status }` |
| POST | /points/deduct/:id/confirm | 孩子 | - | DeductionConfirmResponse |
| POST | /points/deduct/:id/force-execute | 家长 | - | DeductionConfirmResponse |
| POST | /points/deduct/:id/cancel | 家长 | - | `{ message }` |
| GET | /points/health-check | 家长 | Query: child_id | HealthCheckResponse |

### 2.5 兑换模块 (reward)

| 方法 | 路径 | 认证 | 请求体 | 响应 data |
|------|------|------|--------|----------|
| POST | /rewards/items | 家长 | CreateRewardRequest | Reward |
| GET | /rewards/items | 家长/孩子 | Query: child_id, is_active, type, cursor, limit | PaginatedData\<Reward\> |
| PUT | /rewards/items/:id | 家长 | Partial\<CreateRewardRequest\> | Reward |
| DELETE | /rewards/items/:id | 家长 | - | `{ message }` |
| POST | /rewards/wishes | 孩子 | `{ title, description }` | WishResponse |
| POST | /rewards/wishes/:id/review | 家长 | `{ action, points?, reject_reason? }` | `{ wish_id, status, points }` |
| POST | /rewards/wishes/:id/pin | 孩子 | - | PinResponse |
| POST | /rewards/redemptions | 孩子 | `{ item_id }` | Redemption |
| POST | /rewards/redemptions/:id/review | 家长 | `{ action, reject_reason? }` | `{ redemption_id, status, cooldown_ends_at? }` |
| GET | /rewards/redemptions | 孩子/家长 | Query: child_id, status, cursor, limit | PaginatedData\<Redemption\> |
| POST | /rewards/redemptions/:id/start-timer | 孩子 | - | TimerResponse |
| POST | /rewards/redemptions/:id/fulfill | 家长 | - | `{ redemption_id, status, completed_at }` |

### 2.6 娱乐模块 (entertainment)

| 方法 | 路径 | 认证 | 请求体 | 响应 data |
|------|------|------|--------|----------|
| POST | /entertainment/books | 家长 | CreateBookRequest | Book |
| GET | /entertainment/books | 孩子/家长 | Query: child_id, status, cursor, limit | PaginatedData\<Book\> |
| PUT | /entertainment/books/:id | 家长 | Partial\<CreateBookRequest\> | Book |
| POST | /entertainment/books/:id/toggle-status | 家长 | `{ status }` | `{ message }` |
| POST | /entertainment/books/:id/start-reading | 孩子 | - | `{ reading_id, book_id, started_at }` |
| POST | /entertainment/readings/:id/finish | 孩子 | `{ action }` | FinishReadingResponse |
| GET | /entertainment/daily-earn-status | 孩子 | - | DailyEarnStatus |

### 2.7 阅读学习模块 (reading)

| 方法 | 路径 | 认证 | 请求体 | 响应 data |
|------|------|------|--------|----------|
| POST | /reading/:readingId/challenge/start | 孩子 | - | ChallengeStartResponse |
| POST | /reading/challenges/:id/answer | 孩子 | `{ answer }` | AnswerResponse |
| POST | /reading/challenges/:id/end | 孩子 | - | AnswerResponse (final) |
| GET | /reading/history | 孩子/家长 | Query: child_id, cursor, limit | PaginatedData\<ReadingHistory\> |
| GET | /reading/:readingId/report | 家长 | - | ReadingReport |

### 2.8 AI 问答模块 (ai_chat)

| 方法 | 路径 | 认证 | 请求体 | 响应 data |
|------|------|------|--------|----------|
| GET | /ai-chat/roles | 孩子 | - | `AIRole[]` |
| POST | /ai-chat/conversations | 孩子 | `{ role_id }` | ConversationStartResponse |
| POST | /ai-chat/conversations/:id/messages | 孩子 | `{ content }` | SendMessageResponse |
| GET | /ai-chat/conversations/:id/messages | 孩子 | Query: cursor, limit | PaginatedData\<AIMessage\> |
| GET | /ai-chat/conversations | 孩子 | Query: role_id, cursor | PaginatedData\<ConversationSummary\> |
| GET | /ai-chat/reports | 家长 | Query: child_id, period | AIReport |

### 2.9 成长看板模块 (growth)

| 方法 | 路径 | 认证 | 请求体 | 响应 data |
|------|------|------|--------|----------|
| GET | /growth/overview | 孩子/家长 | Query: child_id | GrowthOverview |
| GET | /growth/milestones | 孩子/家长 | Query: child_id, cursor | PaginatedData\<Milestone\> |
| GET | /growth/mirror | 家长 | Query: child_id | GrowthOverview (含家长洞察) |

### 2.10 通知模块 (notification)

| 方法 | 路径 | 认证 | 请求体 | 响应 data |
|------|------|------|--------|----------|
| GET | /notifications | 家长/孩子 | Query: is_read, type, cursor | PaginatedData\<Notification\> + unread_count |
| POST | /notifications/:id/read | 家长/孩子 | - | `{ message }` |
| POST | /notifications/read-all | 家长/孩子 | - | `{ message }` |
| GET | /notifications/unread-count | 家长/孩子 | - | `{ unread_count }` |

### 2.11 健康检查

| 方法 | 路径 | 认证 | 响应 |
|------|------|------|------|
| GET | /health | 无 | `{ status, version, db, redis }` |

---

## 3. 请求/响应通用约定

### 3.1 分页请求

```typescript
interface PaginationParams {
  cursor?: string | null;    // 上一页最后一条的 ID
  limit?: number;            // 每页条数，默认 20，最大 100
}
```

### 3.2 分页响应

```typescript
interface PaginatedData<T> {
  items: T[];
  next_cursor: string | null;
  total: number;
}
```

### 3.3 无限滚动 Hook 模式

```typescript
function useInfiniteTasks(filters: TaskFilters) {
  return useInfiniteQuery({
    queryKey: taskKeys.list(filters),
    queryFn: ({ pageParam }) =>
      taskApi.getTasks({ ...filters, cursor: pageParam }),
    initialPageParam: null as string | null,
    getNextPageParam: (lastPage) => lastPage.next_cursor,
    staleTime: 30_000,
  });
}
```

### 3.4 错误处理约定

| HTTP 状态码 | 前端处理 |
|------------|---------|
| 400 | 解析 FM_A001/FM_A002，展示表单校验错误 |
| 401 | 触发 Token 刷新或重定向登录页 |
| 403 | 提示权限不足（孩子调用家长接口等） |
| 404 | 展示"内容不存在"，提供返回按钮 |
| 409 | 解析具体错误码，展示业务冲突提示 |
| 422 | 解析业务错误码（PT_5002 等），按业务规则处理 |
| 503 | AI 服务降级展示预设回复 |

### 3.5 API 函数实现模式

```typescript
// infrastructure/api/task.api.ts

export const taskApi = {
  getTasks: (params: TaskListParams) =>
    apiClient.get<ApiResponse<PaginatedData<Task>>>('/tasks', { params })
      .then(res => res.data.data),

  getTaskDetail: (taskId: string) =>
    apiClient.get<ApiResponse<Task>>(`/tasks/${taskId}`)
      .then(res => res.data.data),

  createTask: (data: CreateTaskRequest) =>
    apiClient.post<ApiResponse<Task>>('/tasks', data)
      .then(res => res.data.data),

  checkIn: (taskId: string, data: CheckInRequest) =>
    apiClient.post<ApiResponse<CheckIn>>(`/tasks/${taskId}/check-in`, data)
      .then(res => res.data.data),
};
```
