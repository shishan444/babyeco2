# BabyEco 开发公约

> 版本：V1.0 | 日期：2026-03-29
> 本文档全部为必须/禁止规则，无建议/推荐。

---

## 1. TypeScript 规则

### 必须

| # | 规则 | 说明 |
|---|------|------|
| T-01 | 所有函数参数和返回值必须有类型标注 | 禁止隐式 any |
| T-02 | 所有 API 响应必须定义响应类型 | 禁止使用 `unknown` 接收后强制转换 |
| T-03 | 枚举使用 `const enum` 或联合字面量类型 | 减少运行时体积 |
| T-04 | Props 必须定义独立 interface | 禁止内联类型 `{ prop: type }` |
| T-05 | 使用 `type` 代替 `interface` 定义数据结构 | 保持一致性 |
| T-06 | 所有 event handler 必须标注事件类型 | `(e: React.MouseEvent<HTMLButtonElement>)` |
| T-07 | tsconfig 开启 strict + noUncheckedIndexedAccess | 禁止关闭 |

### 禁止

| # | 规则 | 反例 |
|---|------|------|
| T-10 | 禁止使用 `any` | `function fn(arg: any)` |
| T-11 | 禁止使用 `@ts-ignore` / `@ts-expect-error` | `// @ts-ignore` |
| T-12 | 禁止非空断言 `!`（除非有明确注释） | `data!.items` |
| T-13 | 禁止使用 `as` 类型断言（Zod 校验除外） | `data as Task[]` |
| T-14 | 禁止使用 `eval` / `Function` 构造器 | `eval(code)` |

---

## 2. 组件规则

### 必须

| # | 规则 | 说明 |
|---|------|------|
| C-01 | 每个文件只导出一个组件 | 禁止单文件多组件导出 |
| C-02 | 组件文件名使用 kebab-case | `task-card.tsx`，不是 `TaskCard.tsx` |
| C-03 | 组件名使用 PascalCase | `export function TaskCard()` |
| C-04 | 客户端组件必须标记 `'use client'` | 文件顶部第一行 |
| C-05 | 服务端组件不标记 `'use client'` | 保持 Server Component 默认行为 |
| C-06 | Props interface 名为 `{ComponentName}Props` | `TaskCardProps` |
| C-07 | 组件必须有 JSDoc 注释（公共组件） | 描述组件用途 |
| C-08 | 条件渲染使用 early return | 减少嵌套层级 |

### 禁止

| # | 规则 | 反例 |
|---|------|------|
| C-10 | 禁止在组件中直接调用 API | `fetch('/api/v1/tasks')` in component |
| C-11 | 禁止在组件中硬编码业务逻辑 | `if (task.points > 100 && task.type === 'daily')` |
| C-12 | 禁止在 page.tsx 中写复杂 JSX | 超过 30 行必须拆分为 Feature Component |
| C-13 | 禁止在 `useEffect` 中做数据获取 | 使用 TanStack Query |
| C-14 | 禁止使用 `React.memo` 除非有性能证据 | 需 React DevTools Profiler 截图证明 |
| C-15 | 禁止内联对象/数组作为 Props | `style={{ color: 'red' }}` 或 `items={[1,2,3]}` |

---

## 3. Hook 规则

### 必须

| # | 规则 | 说明 |
|---|------|------|
| H-01 | 自定义 Hook 以 `use` 前缀命名 | `useTasks`, `useCheckIn` |
| H-02 | Query Hook 导出对应 queryKey | `export const taskKeys = { ... }` |
| H-03 | Mutation Hook 必须处理 onSuccess | 失效相关缓存 |
| H-04 | Mutation Hook 必须处理 onError | Toast 提示 + 乐观更新回滚 |
| H-05 | Hook 内使用 `useCallback` 包裹函数 | 防止不必要的重渲染 |

### 禁止

| # | 规则 | 反例 |
|---|------|------|
| H-10 | 禁止在 Hook 中返回 JSX | `return <div>...</div>` |
| H-11 | 禁止在 useEffect 中做数据获取 | `useEffect(() => { fetch(...) }, [])` |
| H-12 | 禁止在 Hook 中硬编码 API 路径 | `fetch('/api/v1/tasks')` |

---

## 4. 状态管理规则

### 必须

| # | 规则 | 说明 |
|---|------|------|
| S-01 | 服务端数据通过 TanStack Query 管理 | 禁止用 useState 存储服务端数据 |
| S-02 | Zustand Store 仅管理客户端状态 | UI 状态、认证信息、用户偏好 |
| S-03 | Zustand Store 使用 `create` + `persist` 按需 | 需持久化的 Store 配置 persist |
| S-04 | Zustand action 使用 immer middleware | 简化不可变更新 |

### 禁止

| # | 规则 | 反例 |
|---|------|------|
| S-10 | 禁止在 Zustand Store 中缓存服务端数据 | `set({ tasks: [...] })` where tasks come from API |
| S-11 | 禁止跨 feature 模块直接访问 Store | `useOtherFeatureStore()` |
| S-12 | 禁止直接修改 Store state | `state.tasks.push(newTask)` |

---

## 5. API 通信规则

### 必须

| # | 规则 | 说明 |
|---|------|------|
| A-01 | 所有 API 调用通过 `infrastructure/api/` 层 | 统一拦截器处理 |
| A-02 | API 函数返回 `Promise<ApiResponse<T>>` | 统一响应格式 |
| A-03 | API 路径使用 `api-routes.ts` 常量 | 禁止硬编码 URL |
| A-04 | 请求超时设置 15000ms | 大文件上传除外 |
| A-05 | Token 过期自动刷新 | 透明处理，用户无感知 |

### 禁止

| # | 规则 | 反例 |
|---|------|------|
| A-10 | 禁止在组件/Hook 中直接使用 axios/fetch | `axios.get('/api/v1/tasks')` |
| A-11 | 禁止在 API 函数中做业务逻辑 | API 层仅做 HTTP 通信 |
| A-12 | 禁止在 API 函数中操作 DOM/状态 | API 层无副作用 |

---

## 6. 文件组织规则

### 必须

| # | 规则 | 说明 |
|---|------|------|
| F-01 | 单文件不超过 400 行 | 超过则拆分 |
| F-02 | 函数不超过 50 行 | 超过则提取子函数 |
| F-03 | 嵌套层级不超过 4 层 | 超过则 early return 或提取函数 |
| F-04 | import 排序：React → 第三方 → 内部 → 类型 | 自动化 ESLint 规则 |
| F-05 | 未使用的 import 必须清除 | ESLint auto-fix |

### 禁止

| # | 规则 | 反例 |
|---|------|------|
| F-10 | 禁止 `export default`（页面组件除外） | `export default function helper()` |
| F-11 | 禁止循环依赖 | A imports B, B imports A |
| F-12 | 禁止 `barrel file` 导入全部 | `import * from './components'` |

---

## 7. 安全规则

### 必须

| # | 规则 | 说明 |
|---|------|------|
| SEC-01 | Token 存储使用 httpOnly Cookie（生产环境） | 开发环境可用 localStorage |
| SEC-02 | 所有用户输入必须经过 Zod 校验 | 提交前校验 |
| SEC-03 | XSS 防护：禁止 `dangerouslySetInnerHTML` | 使用文本渲染 |
| SEC-04 | 敏感数据禁止 console.log | 手机号、Token、密码 |
| SEC-05 | 图片 URL 必须校验来源域名 | 防止图片注入 |

### 禁止

| # | 规则 | 反例 |
|---|------|------|
| SEC-10 | 禁止在代码中硬编码密钥/Token | `const API_KEY = 'sk-xxx'` |
| SEC-11 | 禁止在前端存储密码 | `localStorage.setItem('password', ...)` |
| SEC-12 | 禁止使用 `javascript:` 协议 | `href="javascript:void(0)"` |

---

## 8. 性能规则

### 必须

| # | 规则 | 说明 |
|---|------|------|
| P-01 | 图片使用 Next.js Image 组件 | 自动优化 + lazy load |
| P-02 | 大组件使用 `dynamic import` | `const Editor = dynamic(() => import('./editor'))` |
| P-03 | 列表使用虚拟滚动（超过 100 项） | `@tanstack/react-virtual` |
| P-04 | 动画仅操作 transform + opacity | 不触发 layout/paint |

### 禁止

| # | 规则 | 反例 |
|---|------|------|
| P-10 | 禁止在渲染路径中做繁重计算 | `items.filter(expensiveFn)` in render |
| P-11 | 禁止在 useEffect 中做无限重渲染 | `useEffect(() => { setState(...) })` without deps |
| P-12 | 禁止同步阻塞操作 | `JSON.parse(largeString)` in render |

---

## 9. 测试规则

### 必须

| # | 规则 | 说明 |
|---|------|------|
| TST-01 | Hook 必须有单元测试 | `@testing-library/react-hooks` |
| TST-02 | API 函数必须有 mock 测试 | `msw` mock server |
| TST-03 | 关键用户流程有 E2E 测试 | Playwright |
| TST-04 | 测试覆盖率 >= 80% | CI 强制检查 |

### 关键用户流程（必须有 E2E 测试）

| 流程 | 端 | 覆盖范围 |
|------|-----|---------|
| 注册 → 创建孩子 → 生成邀请码 | 家长 | 冷启动主路径 |
| 绑定 → 打卡 → 等待审核 | 孩子 | 核心打卡流 |
| 审核 → 通过 → 积分到账 | 家长 | 审核主路径 |
| 发起扣分 → 孩子确认 | 双端 | 扣分流 |
| 积分兑换 → 审核 → 计时器 | 双端 | 兑换主路径 |
| 阅读 → 问答 → 积分到账 | 孩子 | 阅读学习闭环 |

---

## 10. Git 规则

### 必须

| # | 规则 | 说明 |
|---|------|------|
| G-01 | 提交信息使用 Conventional Commits | `feat(task): add check-in form` |
| G-02 | 每个 PR 只做一件事 | 禁止混合多种不相关改动 |
| G-03 | PR 必须通过 CI 检查 | lint + type-check + test |
| G-04 | PR 必须至少一人 Code Review | 所有修改需审查 |

### 提交类型

| 类型 | 用途 |
|------|------|
| `feat` | 新功能 |
| `fix` | Bug 修复 |
| `refactor` | 重构（不改变行为） |
| `style` | 样式调整 |
| `test` | 测试 |
| `docs` | 文档 |
| `chore` | 构建/工具/配置 |
| `perf` | 性能优化 |

### 禁止

| # | 规则 | 反例 |
|---|------|------|
| G-10 | 禁止直接 push 到 main 分支 | `git push origin main` |
| G-11 | 禁止提交 `.env` 文件 | `.env` in git |
| G-12 | 禁止提交 `console.log` 调试代码 | `console.log('debug', data)` |
| G-13 | 禁止 `--no-verify` 跳过 hooks | `git commit --no-verify` |

---

## 11. 可访问性规则

### 必须

| # | 规则 | 说明 |
|---|------|------|
| A11Y-01 | 所有图片必须有 alt 文字 | `alt="任务打卡照片"` |
| A11Y-02 | 所有表单控件必须有 label | 使用 `htmlFor` 或 `aria-label` |
| A11Y-03 | 按钮必须有可访问名称 | 文字或 `aria-label` |
| A11Y-04 | 颜色对比度 >= 4.5:1 (正文) | 使用工具检测 |
| A11Y-05 | 键盘可操作所有交互 | Tab 序、Enter/Space 触发 |

### 禁止

| # | 规则 | 反例 |
|---|------|------|
| A11Y-10 | 禁止仅依赖颜色传达信息 | 红色文字 + 图标双重表达 |
| A11Y-11 | 禁止自动播放音视频 | 用户主动触发 |
| A11Y-12 | 禁止模态框关闭后焦点丢失 | 焦点回到触发元素 |
