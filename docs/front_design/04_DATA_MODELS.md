# BabyEco 前端数据模型

> 版本：V1.0 | 日期：2026-03-29
> 本文档定义前端 Domain 层所有类型，与后端数据模型一一对应。

---

## 1. Entity 定义

### 1.1 Parent（家长）

```typescript
interface Parent {
  parentId: string;
  phone: string;
  nickname: string;
  avatar: string | null;
  createdAt: string;   // ISO 8601
  updatedAt: string;
}
```

### 1.2 Child（孩子档案）

```typescript
interface Child {
  childId: string;
  parentId: string;
  name: string;
  birthYear: number | null;
  avatar: string | null;
  inviteCode: string | null;
  inviteCodeExpiresAt: string | null;
  isBound: boolean;
  createdAt: string;
  updatedAt: string;
}
```

### 1.3 Task（任务）

```typescript
interface Task {
  taskId: string;
  parentId: string;
  childId: string | null;       // null = 家庭任务
  title: string;
  description: string | null;
  difficulty: TaskDifficulty;
  points: number;
  taskType: TaskType;
  status: TaskStatus;
  reviewMode: ReviewMode;
  reviewTimeoutAction: ReviewTimeoutAction | null;
  countLimit: number | null;
  countUsed: number;
  timePeriodEnd: string | null;
  streakConfig: StreakConfig | null;
  currentStreak: number;
  recurrence: RecurrenceType;
  createdAt: string;
  updatedAt: string;
}

interface StreakConfig {
  streakDays: number;
  bonusPoints: number;
}
```

### 1.4 CheckIn（打卡记录）

```typescript
interface CheckIn {
  checkInId: string;
  taskId: string;
  childId: string;
  status: CheckInStatus;
  points: number;
  photoUrl: string | null;
  note: string | null;
  parentComment: string | null;
  childFeedback: string | null;
  streakBonusAwarded: number;
  submittedAt: string;
  reviewedAt: string | null;
}
```

### 1.5 PointAccount（积分账户）

```typescript
interface PointAccount {
  childId: string;
  balance: number;
  frozen: number;
  available: number;       // 计算属性: balance - frozen
  totalEarned: number;
  totalDeducted: number;
  totalSpent: number;
  isInDebt: boolean;       // 计算属性: balance < 0
  debtClearanceHint: DebtClearanceHint | null;
}

interface DebtClearanceHint {
  tasks: Array<{ taskId: string; title: string; points: number }>;
  message: string;         // "完成 [按时起床] x 2 次即可还清！"
}
```

### 1.6 PointTransaction（积分流水）

```typescript
interface PointTransaction {
  transactionId: string;
  childId: string;
  type: PointTransactionType;
  amount: number;
  balanceAfter: number;
  sourceType: PointSourceType;
  sourceId: string | null;
  description: string | null;
  createdAt: string;
}
```

### 1.7 PointDeduction（扣分记录）

```typescript
interface PointDeduction {
  deductionId: string;
  childId: string;
  parentId: string;
  amount: number;
  reason: string;
  reasonTemplateId: string | null;
  status: DeductionStatus;
  requiresForceConfirm: boolean;
  balanceAfterPreview: number;
  warnings: DeductionWarning[];
  confirmedAt: string | null;
  timeoutAt: string | null;
  createdAt: string;
}

interface DeductionWarning {
  code: string;
  message: string;
  detail: Record<string, unknown>;
}
```

### 1.8 Reward（兑换项）

```typescript
interface Reward {
  itemId: string;
  parentId: string;
  title: string;
  description: string | null;
  points: number;
  rewardType: RewardType;
  sourceType: RewardSourceType;
  isActive: boolean;
  timeDurationMinutes: number | null;
  wishChildId: string | null;
  wishStatus: WishStatus | null;
  wishRejectReason: string | null;
  createdAt: string;
  updatedAt: string;
}
```

### 1.9 Redemption（兑换记录）

```typescript
interface Redemption {
  redemptionId: string;
  childId: string;
  rewardId: string;
  itemTitle: string;
  points: number;
  status: RedemptionStatus;
  frozenAmount: number;
  cooldownEndsAt: string | null;
  timerStartedAt: string | null;
  timerExpiresAt: string | null;
  remainingSeconds: number | null;
  fulfilledAt: string | null;
  rejectReason: string | null;
  createdAt: string;
  updatedAt: string;
}
```

### 1.10 Book（电子书）

```typescript
interface Book {
  bookId: string;
  parentId: string;
  title: string;
  description: string | null;
  coverUrl: string | null;
  contentUrl: string;
  contentType: BookContentType;
  pointsConfig: BookPointsConfig;
  fullScorePoints: number | null;
  dailyEarnCap: number | null;
  unlockCondition: UnlockCondition;
  status: BookStatus;
  isUnlocked?: boolean;            // 孩子端计算属性
  unlockConditionMet?: boolean;    // 孩子端计算属性
  hasReadingRecord?: boolean;      // 孩子端计算属性
  createdAt: string;
  updatedAt: string;
}

interface BookPointsConfig {
  mode: PointsConfigMode;
  points: number | null;
}

interface UnlockCondition {
  type: UnlockConditionType;
  taskCount?: number;
  period?: string;
}
```

### 1.11 Reading（阅读记录）

```typescript
interface Reading {
  readingId: string;
  bookId: string;
  bookTitle?: string;
  childId: string;
  startedAt: string;
  finishedAt: string | null;
  status: ReadingStatus;
  challengeExpiresAt: string | null;
  createdAt: string;
}
```

### 1.12 ReadingChallenge（阅读问答）

```typescript
interface ReadingChallenge {
  challengeId: string;
  readingId: string;
  status: ChallengeStatus;
  totalRounds: number;
  currentRound: number;
  completedRounds: number;
  isCompleted: boolean;
  result: ChallengeResult | null;
  aiMessage: string | null;
  question: string | null;
  createdAt: string;
}

interface ChallengeResult {
  overallScore: number;
  level: ReadingLevel;
  levelLabel: string;
  stars: number;
  pointsAwarded: number;
  dimensions: ChallengeDimensions;
  aiSummary: string;
}

interface ChallengeDimensions {
  contentAccuracy: DimensionScore;
  comprehensionDepth: DimensionScore;
  expressionCompleteness: DimensionScore;
  participation: DimensionScore;
}

interface DimensionScore {
  score: number;
  weight: number;
}
```

### 1.13 AIRole（AI 角色）

```typescript
interface AIRole {
  roleId: string;
  name: string;
  avatar: string | null;
  description: string | null;
  isAvailable: boolean;
}
```

### 1.14 AIConversation（AI 对话）

```typescript
interface AIConversation {
  conversationId: string;
  roleId: string;
  roleName: string;
  greeting?: string;
  createdAt: string;
}
```

### 1.15 AIMessage（AI 消息）

```typescript
interface AIMessage {
  messageId: string;
  conversationId: string;
  role: MessageRole;
  content: string;
  category: MessageCategory | null;
  emotionAlert: boolean;
  createdAt: string;
}
```

### 1.16 Notification（通知）

```typescript
interface Notification {
  notificationId: string;
  type: NotificationType;
  title: string;
  content: string | null;
  isRead: boolean;
  actionUrl: string | null;
  createdAt: string;
}
```

### 1.17 TaskTemplate（任务模板）

```typescript
interface TaskTemplate {
  templateId: string;
  title: string;
  description: string | null;
  difficulty: TaskDifficulty;
  suggestedPoints: number;
  category: TemplateCategory;
  ageRange: string | null;
}
```

---

## 2. Enum 定义

```typescript
// 任务难度
type TaskDifficulty = 'easy' | 'medium' | 'hard';

// 任务类型
type TaskType = 'count_based' | 'time_period' | 'family' | 'daily' | 'weekly';

// 任务状态
type TaskStatus = 'active' | 'archived';

// 审核模式
type ReviewMode = 'auto' | 'manual';

// 审核超时处理
type ReviewTimeoutAction = 'auto_approve' | 'keep_reminding';

// 复发类型
type RecurrenceType = 'none' | 'daily' | 'weekly';

// 打卡状态
type CheckInStatus = 'pending_review' | 'approved' | 'rejected';

// 积分变动类型
type PointTransactionType = 'earn' | 'deduct' | 'freeze' | 'unfreeze';

// 积分来源
type PointSourceType =
  | 'task_reward'
  | 'streak_bonus'
  | 'entertainment_reward'
  | 'reading_reward'
  | 'deduction'
  | 'redemption'
  | 'redemption_refund';

// 扣分状态
type DeductionStatus =
  | 'pending_parent_confirm'
  | 'pending_child_confirm'
  | 'confirmed'
  | 'cancelled'
  | 'force_executed';

// 兑换类型
type RewardType = 'time' | 'money' | 'goods';

// 兑换来源
type RewardSourceType = 'system' | 'wish';

// 愿望状态
type WishStatus = 'pending_review' | 'approved' | 'rejected';

// 兑换记录状态
type RedemptionStatus =
  | 'pending_review'
  | 'approved'
  | 'rejected'
  | 'fulfilling'
  | 'completed'
  | 'expired';

// 电子书内容类型
type BookContentType = 'upload' | 'external_link';

// 积分配置模式
type PointsConfigMode = 'spend' | 'earn' | 'free';

// 解锁条件类型
type UnlockConditionType = 'none' | 'task_completion';

// 电子书状态
type BookStatus = 'active' | 'inactive';

// 阅读状态
type ReadingStatus =
  | 'reading'
  | 'finished'
  | 'challenge_pending'
  | 'challenge_ready'
  | 'challenging'
  | 'completed';

// 问答状态
type ChallengeStatus = 'in_progress' | 'completed' | 'abandoned' | 'expired';

// 阅读等级
type ReadingLevel =
  | 'reading_master'
  | 'good_understanding'
  | 'keep_going'
  | 'participation';

// 阅读等级标签映射
const READING_LEVEL_LABELS: Record<ReadingLevel, string> = {
  reading_master: '阅读达人',
  good_understanding: '理解不错',
  keep_going: '继续加油',
  participation: '参与奖',
};

// AI 消息角色
type MessageRole = 'user' | 'assistant';

// AI 消息分类
type MessageCategory = 'knowledge' | 'emotion' | 'out_of_scope';

// 通知类型
type NotificationType =
  | 'check_in_review'
  | 'deduction_confirm'
  | 'reward_review'
  | 'emotion_alert'
  | 'reading_report'
  | 'system';

// 模板分类
type TemplateCategory = 'study' | 'life' | 'sport';

// 健康检测等级
type HealthLevel = 'reasonable' | 'caution' | 'high' | 'suggest_adjust';
```

---

## 3. Value Objects

### 3.1 Pagination

```typescript
interface PageRequest {
  cursor: string | null;
  limit: number;   // 默认 20，最大 100
}

interface PageResponse<T> {
  items: T[];
  nextCursor: string | null;
  total: number;
}
```

### 3.2 API Response

```typescript
interface ApiResponse<T> {
  code: number | string;
  message: string;
  data: T;
}

interface ApiErrorResponse {
  code: string;
  message: string;
  detail: unknown | null;
}
```

### 3.3 Reading Level Mapping

```typescript
// 等级与积分倍率映射
const READING_LEVEL_MULTIPLIERS: Record<ReadingLevel, number> = {
  reading_master: 1.0,
  good_understanding: 0.7,
  keep_going: 0.4,
  participation: 0.2,
};

// 等级与星星数映射
const READING_LEVEL_STARS: Record<ReadingLevel, number> = {
  reading_master: 3,
  good_understanding: 2,
  keep_going: 1,
  participation: 0,
};
```

### 3.4 Health Check Result

```typescript
interface HealthCheckResult {
  childId: string;
  redemptions: Array<{
    itemId: string;
    itemName: string;
    pointsRequired: number;
    estimatedDays: number;
    healthLevel: HealthLevel;
    healthMessage: string;
  }>;
  monthlyEarnEstimate: number;
  monthlyDeductionRatio: number;
}

// 健康等级与提示消息
const HEALTH_LEVEL_MESSAGES: Record<HealthLevel, string> = {
  reasonable: '目标设定合理，孩子近期可达成',
  caution: '较有挑战，孩子需持续努力',
  high: '目标偏高，孩子需坚持约1个月',
  suggest_adjust: '建议调低积分要求或增加任务，孩子可能难以坚持',
};
```

### 3.5 Growth Overview

```typescript
interface GrowthOverview {
  childId: string;
  childName: string;
  pointSummary: {
    balance: number;
    frozen: number;
    available: number;
    totalEarned: number;
  };
  currentGoal: {
    wishId: string;
    title: string;
    currentPoints: number;
    targetPoints: number;
    percentage: number;
  } | null;
  taskStats: {
    weeklyCompleted: number;
    weeklyTotal: number;
    monthlyCompleted: number;
    monthlyTotal: number;
    totalCompleted: number;
  };
  badges: Array<{
    badgeId: string;
    name: string;
    icon: string;
    earnedAt: string;
  }>;
  milestones: Array<{
    type: string;
    title: string;
    achievedAt: string;
  }>;
}
```

### 3.6 AI Report

```typescript
interface AIReport {
  childName: string;
  period: 'weekly' | 'monthly';
  startDate: string;
  endDate: string;
  totalQuestions: number;
  categoryDistribution: Record<string, number>;
  emotionAlertCount: number;
  insight: string;
}
```

---

## 4. DTO 定义

### 4.1 Auth DTOs

```typescript
interface LoginRequest {
  phone: string;
  password: string;
}

interface RegisterRequest {
  phone: string;
  password: string;    // 8-32位
  nickname: string;    // 1-20位
}

interface AuthResponse {
  parentId: string;
  accessToken: string;
  refreshToken: string;
  expiresAt: string;
}

interface ChildBindRequest {
  inviteCode: string;     // 8位字母数字
  childDeviceId?: string;
}

interface ChildBindResponse {
  childId: string;
  childName: string;
  parentNickname: string;
  accessToken: string;
  refreshToken: string;
}

interface RefreshTokenRequest {
  refreshToken: string;
}

interface RefreshTokenResponse {
  accessToken: string;
  expiresAt: string;
}
```

### 4.2 Task DTOs

```typescript
interface CreateTaskRequest {
  childIds: string[];
  title: string;                   // 1-50位
  description?: string;            // 最大 200 字
  difficulty: TaskDifficulty;
  points: number;
  taskType: TaskType;
  countLimit?: number;             // taskType=count_based 时必填
  timePeriodEnd?: string;          // taskType=time_period 时必填
  reviewMode: ReviewMode;
  reviewTimeoutAction?: ReviewTimeoutAction;  // reviewMode=manual 时必填
  streakConfig?: StreakConfig;
  recurrence?: RecurrenceType;
}

interface CheckInRequest {
  photoUrl?: string;
  note?: string;                   // 最大 100 字
}

interface ApproveCheckInRequest {
  encouragement?: string;          // 最大 100 字
}

interface RejectCheckInRequest {
  reason: string;                  // 1-200位
}

interface FeedbackRequest {
  feedback: string;                // 1-200位
}
```

### 4.3 Point DTOs

```typescript
interface DeductPointsRequest {
  childId: string;
  amount: number;
  reason: string;                  // 1-200位
  reasonTemplateId?: string;
}

interface DeductionConfirmResponse {
  deductionId: string;
  status: DeductionStatus;
  amount: number;
  balanceAfter: number;
}
```

### 4.4 Reward DTOs

```typescript
interface CreateRewardRequest {
  title: string;
  description?: string;
  points: number;
  rewardType: RewardType;
  timeDurationMinutes?: number;
  isActive?: boolean;
}

interface CreateWishRequest {
  title: string;
  description: string;
}

interface ReviewWishRequest {
  action: 'approve' | 'reject';
  points?: number;
  rejectReason?: string;
}

interface ReviewRedemptionRequest {
  action: 'approve' | 'reject';
  rejectReason?: string;
}
```

### 4.5 Entertainment DTOs

```typescript
interface CreateBookRequest {
  title: string;
  description?: string;
  coverUrl?: string;
  contentUrl: string;
  contentType: BookContentType;
  pointsConfig: BookPointsConfig;
  fullScorePoints?: number;
  dailyEarnCap?: number;
  unlockCondition?: UnlockCondition;
}
```

### 4.6 Reading DTOs

```typescript
interface SubmitAnswerRequest {
  answer: string;                  // 1-500位
}

interface FinishReadingRequest {
  action: 'challenge_now' | 'later';
}
```

### 4.7 AI Chat DTOs

```typescript
interface CreateConversationRequest {
  roleId: string;
}

interface SendMessageRequest {
  content: string;                 // 1-500位
}

interface SendMessageResponse {
  messageId: string;
  reply: string;
  category: MessageCategory;
  emotionAlert: boolean;
}
```

---

## 5. 错误码映射

前端需处理的业务错误码（与后端错误码对应）：

```typescript
interface ErrorCodeMapping {
  // 认证错误
  AU_1001: '用户名或密码错误';
  AU_1002: 'Token 已过期';
  AU_1003: '无效 Token';

  // 用户错误
  PR_2001: '家长不存在';
  CH_3001: '孩子不存在';
  CH_3002: '邀请码无效';
  CH_3003: '孩子名称重复';

  // 任务错误
  TK_4001: '任务不存在';
  TK_4002: '任务已过期';
  TK_4003: '任务状态不允许此操作';
  TK_4004: '已达打卡上限';

  // 积分错误
  PT_5001: '积分不足';
  PT_5002: '单次扣分超限，需二次确认';
  PT_5003: '负债上限保护，无法执行';
  PT_5004: '扣分比例预警';  // 附带警告，不阻断

  // 兑换错误
  RW_6001: '兑换项不存在';
  RW_6002: '冷却期中，不可提交';
  RW_6003: '履约超时';

  // 娱乐错误
  EN_7001: '内容不存在';
  EN_7002: '内容未上架';
  EN_7003: '娱乐积分已达日上限';  // 附带警告，不阻断

  // 阅读错误
  RD_8001: '阅读记录不存在';
  RD_8002: '问答未完成';

  // AI 错误
  AI_9001: 'AI 服务不可用';

  // 格式错误
  FM_A001: '请求体格式错误';
  FM_A002: '缺少必填字段';
}
```

---

## 6. Entity 关系图（前端视角）

```
Parent (1) ──→ (N) Child
Child  (1) ──→ (1) PointAccount
Child  (1) ──→ (N) Task (via child_id or family)
Child  (1) ──→ (N) CheckIn
Child  (1) ──→ (N) PointTransaction
Child  (1) ──→ (N) PointDeduction
Child  (1) ──→ (N) Redemption
Child  (1) ──→ (N) Reading
Child  (1) ──→ (N) AIConversation
Parent (1) ──→ (N) Task (via parent_id)
Parent (1) ──→ (N) Reward
Parent (1) ──→ (N) Book
Task   (1) ──→ (N) CheckIn
Book   (1) ──→ (N) Reading
Reading(1) ──→ (0|1) ReadingChallenge
AIRole  (1) ──→ (N) AIConversation
AIConversation (1) ──→ (N) AIMessage
Reward (1) ──→ (N) Redemption (via wish flow)
```

---

## 7. Zod 校验 Schema 约定

每个创建/更新请求的 DTO 对应一个 Zod Schema，放在 `shared/src/domain/validators/` 目录下。

Schema 命名规则：`{Entity}Schema`，如 `createTaskRequestSchema`、`checkInRequestSchema`。

Schema 必须与后端的校验规则完全一致：
- 字符串长度限制
- 数字范围限制
- 枚举值约束
- 条件必填逻辑（如 taskType=count_based 时 countLimit 必填）
