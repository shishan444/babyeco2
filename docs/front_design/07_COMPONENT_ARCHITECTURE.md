# BabyEco 组件架构

> 版本：V1.0 | 日期：2026-03-29

---

## 1. 组件三层模型

```
┌──────────────────────────────────────────────────────────┐
│  Page Component（页面组件）                                │
│  位置：src/app/*/page.tsx                                 │
│  职责：路由入口、布局编排、数据获取（调用 Hook）               │
│  特征：服务端组件优先（RSC），必要时标记 'use client'        │
│  禁止：业务逻辑、直接 API 调用、复杂状态管理                 │
├──────────────────────────────────────────────────────────┤
│  Feature Component（业务组件）                             │
│  位置：src/features/*/components/                         │
│  职责：业务交互、调用 Hook/Store、组合 UI 组件              │
│  特征：始终是客户端组件（'use client'）                     │
│  示例：TaskCard, CheckInForm, PointDisplay               │
├──────────────────────────────────────────────────────────┤
│  UI Component（基础组件）                                  │
│  位置：src/components/ui/                                 │
│  职责：纯展示、无业务逻辑、通过 Props 接收数据               │
│  特征：可复用、与业务无关、shadcn/ui 扩展                   │
│  示例：Button, Input, Card, Badge, Dialog                │
└──────────────────────────────────────────────────────────┘

依赖方向：Page → Feature → UI（严格单向）
```

### 层间通信

| 调用方 | 被调用方 | 通信方式 |
|--------|---------|---------|
| Page → Feature | 通过 Props 传递参数，通过 children 嵌套 | `<TaskPage>` 使用 `<TaskList>` |
| Feature → UI | 通过 Props 传递展示数据 | `<TaskCard>` 使用 `<Card>` + `<Badge>` |
| Feature → Hook | 调用 Hook 获取数据和操作 | `const { data, mutate } = useTasks()` |
| Feature → Store | 通过 Store 的 action/selector | `const { selectedChild } = useChildStore()` |

---

## 2. 模块详细设计

### 2.1 家长端 - 任务管理模块

```
TaskPage (page.tsx)
├── TaskList (feature)
│   ├── TaskFilters (feature) ──── useSearchParams
│   ├── TaskCard (feature) × N ── useTasks Hook
│   │   ├── Card (ui)
│   │   ├── Badge (ui) - difficulty
│   │   ├── Badge (ui) - taskType
│   │   └── Button (ui) - 编辑/归档
│   └── Pagination (shared)
│
├── CreateTaskPage (page.tsx)
│   └── TaskForm (feature) ────── useCreateTaskMutation
│       ├── Input (ui) - title, description
│       ├── Select (ui) - difficulty, taskType
│       ├── NumberInput (ui) - points
│       ├── StreakConfig (feature)
│       ├── ReviewModeConfig (feature)
│       └── Button (ui) - 提交
│
└── TemplatePickerPage (page.tsx)
    └── TemplatePicker (feature) ── useTaskTemplates
        ├── TemplateCard (feature) × N
        └── Button (ui) - 一键引用
```

### 2.2 家长端 - 审核中心模块

```
ReviewsPage (page.tsx)
├── ReviewTabs (feature) ─── useSearchParams
│   ├── Tab (ui) - 打卡审核
│   ├── Tab (ui) - 愿望审核
│   └── Tab (ui) - 兑换审核
│
├── CheckInReviewList (feature) ──── usePendingReviews({ type: 'check_in' })
│   └── CheckInReviewCard (feature)
│       ├── Card (ui)
│       ├── Avatar (ui) - 孩子头像
│       ├── ImagePreview (feature) - 打卡照片
│       ├── TextContent (feature) - 打卡说明
│       ├── Button (ui) - 通过
│       ├── Button (ui) - 驳回
│       └── ApproveDialog (feature) ── useApproveCheckInMutation
│           ├── TextArea (ui) - 鼓励语
│           └── Button (ui) - 确认
│
├── WishReviewList (feature) ────── usePendingReviews({ type: 'wish' })
│   └── WishReviewCard (feature)
│       ├── Card (ui)
│       ├── NumberInput (ui) - 定价
│       ├── Button (ui) - 通过/驳回
│       └── RejectDialog (feature)
│
└── RedemptionReviewList (feature) ─ usePendingReviews({ type: 'redemption' })
    └── RedemptionReviewCard (feature)
        ├── Card (ui)
        ├── PointsPreview (feature) - 积分影响预览
        └── Button (ui) - 同意/拒绝
```

### 2.3 孩子端 - 任务打卡模块

```
TasksPage (page.tsx)
├── TaskList (feature) ──── useTasks Hook
│   └── TaskCard (feature) × N
│       ├── Card (ui)
│       ├── Icon + Text (ui) - 任务名
│       ├── PointsBadge (feature) - 积分值
│       ├── StreakDisplay (feature) - 连续天数
│       └── Button (ui) - 打卡
│
└── TaskDetailPage (page.tsx)
    ├── TaskInfo (feature) - 任务描述、积分、连续奖励
    ├── CheckInForm (feature) ── useCheckInMutation
    │   ├── ImageUploader (feature) - 拍照上传
    │   ├── TextArea (ui) - 文字说明
    │   └── Button (ui) - 提交打卡
    │
    ├── CheckInSuccessOverlay (feature) - 打卡成功动效
    │   ├── GSAP PointsAnimation
    │   └── SoundEffect
    │
    └── CheckInHistory (feature) ── useCheckInHistory
        └── CheckInItem (feature) × N
```

### 2.4 孩子端 - 积分展示模块

```
HomePage (page.tsx)
├── PointDisplay (feature) ──── usePointAccount
│   ├── AnimatedNumber (feature) - GSAP 数字滚动动画
│   ├── GraphicPointBar (feature) - 图形化积分展示
│   └── DebtClearanceGuide (feature) - 负债引导（条件渲染）
│
├── CurrentGoalProgress (feature) ── useCurrentGoal
│   ├── ProgressBar (feature) - GSAP 进度条动画
│   └── PercentageDisplay (feature)
│
├── QuickTaskList (feature) ──── useTasks (limit: 3)
│   └── MiniTaskCard (feature) × 3
│
└── RecentActivity (feature) ──── usePointTransactions (limit: 5)
    └── TransactionItem (feature) × 5
```

### 2.5 孩子端 - 阅读学习模块

```
ReadingPage (page.tsx) - 电子书阅读
├── BookReader (feature) - epub.js 封装
├── FinishReadingButton (feature) ── useFinishReading
│
├── ChallengePage - 问答挑战
│   ├── SocraticChat (feature) ──── useChallenge Store
│   │   ├── ChatBubble (feature) × N - AI 和孩子消息
│   │   ├── ChatInput (feature) - 回答输入
│   │   ├── EndChatButton (feature) - 主动结束
│   │   └── TimeoutNotice (feature) - 15分钟无互动提示
│   │
│   └── ScoreReveal (feature) ──── challenge completed
│       ├── GSAP CelebrationAnimation
│       ├── LevelBadge (feature) - 等级展示
│       ├── StarsDisplay (feature) - 星星数
│       ├── PointsAnimation (feature) - 积分到账动效
│       └── SoundEffect - 庆祝音效
```

### 2.6 孩子端 - AI 问答模块

```
AIChatPage (page.tsx)
├── RolePicker (feature) ──── useAIRoles
│   └── RoleCard (feature) × N
│       ├── Avatar (ui)
│       ├── Text (ui) - 角色名+描述
│       └── Button (ui) - 选择
│
└── ConversationPage (page.tsx)
    ├── ChatHeader (feature) - 角色信息
    ├── MessageList (feature) ──── useConversation
    │   └── ChatBubble (feature) × N
    │       ├── Avatar (ui)
    │       ├── Text (ui) - 消息内容
    │       └── CategoryTag (feature) - knowledge/emotion/out_of_scope
    ├── ChatInput (feature) ──── useSendMessageMutation
    └── EmotionAlertOverlay (feature) - 情绪预警提示（条件渲染）
```

---

## 3. 异常处理

### 3.1 错误边界层级

```
全局 Error Boundary (app/error.tsx)
├── 认证错误 → 重定向登录页
├── 网络错误 → 展示重试按钮
├── 404 → 展示"内容不存在"
└── 未知错误 → 展示通用错误页 + 反馈入口

模块级 Error Boundary (features/*/components/error-boundary.tsx)
├── API 业务错误 → 解析错误码，展示对应提示
├── 数据格式错误 → 降级展示，上报错误
└── 组件渲染错误 → 展示模块占位符，不影响其他模块

组件级错误处理
├── Mutation 错误 → Toast 提示 + 回滚乐观更新
├── Query 错误 → Error 状态展示（EmptyState + 重试按钮）
└── 表单校验错误 → 字段级错误提示
```

### 3.2 错误展示规则

| 错误类型 | 展示方式 | 持续时间 |
|---------|---------|---------|
| 表单校验失败 | 字段下方红色文字 | 直到修正 |
| Mutation 业务错误 | Toast（底部弹出） | 3s 自动消失 |
| Query 加载失败 | 页面内 Error 状态 + 重试按钮 | 持续展示 |
| 网络断开 | 全局顶部 Banner | 直到恢复 |
| Token 过期 | 静默刷新，用户无感知 | - |
| 刷新失败 | 重定向登录页 | - |
| AI 服务不可用 | 降级展示预设回复（阅读问答） | 本次会话 |

### 3.3 Toast 系统约定

```typescript
// 使用 shadcn/ui Toast + Sonner

// 成功操作
toast.success('任务创建成功');

// 业务错误（可恢复）
toast.error('积分不足，无法兑换');

// 警告（非阻断）
toast.warning('娱乐积分已达日上限，仍可继续使用');

// 带操作的提示
toast.info('扣分超过30%上限', {
  action: {
    label: '仍然扣分',
    onClick: () => forceConfirmDeduction(),
  },
});
```

---

## 4. 组件 Props 设计原则

### 4.1 必须遵守

| 规则 | 说明 |
|------|------|
| Props 必须有 TypeScript 接口 | 禁止使用 `any` 或隐式类型 |
| 回调函数以 `on` 前缀命名 | `onClick`, `onApprove`, `onSubmit` |
| 布尔 Props 以 `is/has/can` 前缀 | `isActive`, `hasPermission`, `canEdit` |
| 渲染组件通过 `children` | 禁止通过 Props 传递 JSX |
| 可选 Props 必须有默认值 | 通过解构赋值默认值 |

### 4.2 组件文件结构

```typescript
// task-card.tsx

// 1. 类型定义
interface TaskCardProps {
  task: Task;
  onCheckIn?: (taskId: string) => void;
  onEdit?: (taskId: string) => void;
  showActions?: boolean;
}

// 2. 默认值
const defaultProps = {
  showActions: true,
};

// 3. 组件实现
export function TaskCard({ task, onCheckIn, onEdit, showActions = defaultProps.showActions }: TaskCardProps) {
  // Hook 调用
  // 事件处理
  // JSX 返回
}

// 4. 导出（单文件单组件）
export default TaskCard;
```
