# BabyEco 样式系统

> 版本：V1.0 | 日期：2026-03-29

---

## 1. CSS Variable 三层架构

```
┌─────────────────────────────────────────────────────────┐
│  Layer 1: Primitive Tokens (原始令牌)                     │
│  定义在：globals.css :root                                │
│  职责：色值、字号、间距的原始值，不含语义                     │
├─────────────────────────────────────────────────────────┤
│  Layer 2: Semantic Tokens (语义令牌)                      │
│  定义在：variables.css                                    │
│  职责：映射原始令牌到语义名，按主题切换                      │
├─────────────────────────────────────────────────────────┤
│  Layer 3: Component Tokens (组件令牌)                     │
│  定义在：组件级 CSS 或 Tailwind 配置                       │
│  职责：特定组件的样式变量，引用语义令牌                       │
└─────────────────────────────────────────────────────────┘
```

---

## 2. Primitive Tokens

### 2.1 家长端色板

```css
:root {
  /* 品牌色 - 沉稳蓝 */
  --color-primary-50: #eff6ff;
  --color-primary-100: #dbeafe;
  --color-primary-200: #bfdbfe;
  --color-primary-500: #3b82f6;
  --color-primary-600: #2563eb;
  --color-primary-700: #1d4ed8;

  /* 功能色 */
  --color-success-500: #22c55e;
  --color-warning-500: #f59e0b;
  --color-error-500: #ef4444;
  --color-info-500: #3b82f6;

  /* 中性色 */
  --color-gray-50: #f9fafb;
  --color-gray-100: #f3f4f6;
  --color-gray-200: #e5e7eb;
  --color-gray-300: #d1d5db;
  --color-gray-400: #9ca3af;
  --color-gray-500: #6b7280;
  --color-gray-600: #4b5563;
  --color-gray-700: #374151;
  --color-gray-800: #1f2937;
  --color-gray-900: #111827;

  /* 背景 */
  --color-bg-primary: #ffffff;
  --color-bg-secondary: #f9fafb;
  --color-bg-tertiary: #f3f4f6;
}
```

### 2.2 孩子端色板

```css
:root {
  /* 品牌色 - 温暖橙黄 */
  --color-primary-50: #fff7ed;
  --color-primary-100: #ffedd5;
  --color-primary-200: #fed7aa;
  --color-primary-500: #f97316;
  --color-primary-600: #ea580c;

  /* 积分金色 */
  --color-gold-300: #fcd34d;
  --color-gold-400: #fbbf24;
  --color-gold-500: #f59e0b;

  /* 成功绿 */
  --color-success-300: #86efac;
  --color-success-500: #22c55e;

  /* 警示红（温和） */
  --color-warm-red-300: #fca5a5;
  --color-warm-red-500: #ef4444;

  /* 蓝色（信息） */
  --color-blue-300: #93c5fd;
  --color-blue-500: #3b82f6;

  /* 紫色（AI 模块） */
  --color-purple-300: #c4b5fd;
  --color-purple-500: #8b5cf6;

  /* 背景 */
  --color-bg-primary: #fffbf5;
  --color-bg-secondary: #fff7ed;
  --color-bg-card: #ffffff;

  /* 文字 */
  --color-text-primary: #1f2937;
  --color-text-secondary: #6b7280;
  --color-text-muted: #9ca3af;
}
```

---

## 3. Semantic Tokens

```css
/* variables.css - 家长端 */

:root {
  /* 语义色 */
  --bg-page: var(--color-bg-secondary);
  --bg-card: var(--color-bg-primary);
  --bg-sidebar: var(--color-bg-primary);
  --bg-input: var(--color-bg-primary);

  --text-heading: var(--color-gray-900);
  --text-body: var(--color-gray-700);
  --text-muted: var(--color-gray-400);
  --text-inverse: #ffffff;

  --border-default: var(--color-gray-200);
  --border-focus: var(--color-primary-500);

  --accent: var(--color-primary-500);
  --accent-hover: var(--color-primary-600);
  --accent-light: var(--color-primary-50);

  /* 间距（4px 基数） */
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-5: 20px;
  --space-6: 24px;
  --space-8: 32px;
  --space-10: 40px;
  --space-12: 48px;

  /* 圆角 */
  --radius-sm: 6px;
  --radius-md: 8px;
  --radius-lg: 12px;
  --radius-xl: 16px;
  --radius-full: 9999px;

  /* 阴影 */
  --shadow-sm: 0 1px 2px 0 rgb(0 0 0 / 0.05);
  --shadow-md: 0 4px 6px -1px rgb(0 0 0 / 0.1);
  --shadow-lg: 0 10px 15px -3px rgb(0 0 0 / 0.1);

  /* 字号 */
  --font-xs: 12px;
  --font-sm: 14px;
  --font-base: 16px;
  --font-lg: 18px;
  --font-xl: 20px;
  --font-2xl: 24px;
  --font-3xl: 30px;
  --font-4xl: 36px;

  /* 行高 */
  --leading-tight: 1.25;
  --leading-normal: 1.5;
  --leading-relaxed: 1.75;
}

/* variables.css - 孩子端 */
:root {
  --bg-page: var(--color-bg-primary);
  --bg-card: var(--color-bg-card);
  --bg-bottom-tab: var(--color-bg-primary);

  --text-heading: var(--color-text-primary);
  --text-body: var(--color-text-primary);
  --text-muted: var(--color-text-muted);

  /* 孩子端按钮更大 */
  --radius-sm: 8px;
  --radius-md: 12px;
  --radius-lg: 16px;
  --radius-xl: 20px;

  /* 孩子端阴影更柔和 */
  --shadow-sm: 0 2px 4px 0 rgb(0 0 0 / 0.04);
  --shadow-md: 0 4px 12px 0 rgb(0 0 0 / 0.08);
  --shadow-lg: 0 8px 24px 0 rgb(0 0 0 / 0.12);

  /* 孩子端字号更大 */
  --font-xs: 14px;
  --font-sm: 16px;
  --font-base: 18px;
  --font-lg: 20px;
  --font-xl: 24px;
  --font-2xl: 28px;
  --font-3xl: 36px;
}
```

---

## 4. Design Token

### 4.1 孩子端 UI 规范（需求约束）

| 要素 | 规范值 | 说明 |
|------|--------|------|
| 按钮最小尺寸 | 48 x 48 dp | 可点击元素最小触控区域 |
| 主操作按钮 | 60 x 60 dp | 打卡、兑换等核心操作 |
| 操作深度 | <= 3 步 | 每个界面核心操作路径 |
| 图标与文字 | 并存 | 不依赖纯文字或纯图标 |
| 积分展示 | 数字 + 图形 | 双重展示，兼容 6-12 岁 |
| 反馈延迟 | < 200ms | 操作后即时视觉反馈 |

### 4.2 字体系统

| 用途 | 家长端 | 孩子端 |
|------|--------|--------|
| 标题 | 600 weight, --font-2xl/3xl | 700 weight, --font-2xl/3xl |
| 正文 | 400 weight, --font-base | 400 weight, --font-base |
| 辅助文字 | 400 weight, --font-sm, --text-muted | 400 weight, --font-sm, --text-muted |
| 数字（积分） | tabular-nums, 600 weight | tabular-nums, 700 weight, --font-3xl+ |
| 按钮 | 500 weight, 14-16px | 600 weight, 16-18px |

### 4.3 间距系统

统一使用 4px 基数（Tailwind 默认），通过 CSS Variable 引用。

```css
/* Tailwind 配置 */
spacing: {
  'safe-bottom': 'env(safe-area-inset-bottom, 0px)',
  'safe-top': 'env(safe-area-inset-top, 0px)',
}
```

---

## 5. Tailwind 配置

### 5.1 共享配置 (tailwind.config.base.ts)

```typescript
import type { Config } from 'tailwindcss';

const baseConfig: Config = {
  content: [
    './src/**/*.{ts,tsx}',
    '../../packages/shared/src/**/*.{ts,tsx}',
  ],
  theme: {
    extend: {
      colors: {
        primary: {
          50: 'var(--color-primary-50)',
          100: 'var(--color-primary-100)',
          500: 'var(--color-primary-500)',
          600: 'var(--color-primary-600)',
          700: 'var(--color-primary-700)',
        },
        gold: {
          300: 'var(--color-gold-300)',
          400: 'var(--color-gold-400)',
          500: 'var(--color-gold-500)',
        },
      },
      fontFamily: {
        sans: ['var(--font-sans)'],
        display: ['var(--font-display)'],
        mono: ['var(--font-mono)'],
      },
      fontSize: {
        '2xs': ['10px', { lineHeight: '14px' }],
      },
      borderRadius: {
        sm: 'var(--radius-sm)',
        md: 'var(--radius-md)',
        lg: 'var(--radius-lg)',
        xl: 'var(--radius-xl)',
      },
      boxShadow: {
        sm: 'var(--shadow-sm)',
        md: 'var(--shadow-md)',
        lg: 'var(--shadow-lg)',
      },
    },
  },
  plugins: [],
};

export default baseConfig;
```

### 5.2 家长端扩展

```typescript
// parent-app/tailwind.config.ts
import baseConfig from '../../tailwind.config.base';

export default {
  ...baseConfig,
  presets: [baseConfig],
  // 家长端特有扩展
};
```

### 5.3 孩子端扩展

```typescript
// child-app/tailwind.config.ts
import baseConfig from '../../tailwind.config.base';

export default {
  ...baseConfig,
  presets: [baseConfig],
  theme: {
    extend: {
      minHeight: {
        'touch': '48px',     // 最小触控区域
        'touch-lg': '60px',  // 主操作按钮
      },
      minWidth: {
        'touch': '48px',
        'touch-lg': '60px',
      },
    },
  },
};
```

---

## 6. 响应式策略

### 6.1 家长端响应式

| 断点 | 宽度 | 布局 |
|------|------|------|
| mobile | < 640px | 单列，底部 Tab（可选） |
| tablet | 640-1024px | 侧边栏折叠，内容区自适应 |
| desktop | > 1024px | 固定侧边栏 + 内容区 |

### 6.2 孩子端响应式

| 断点 | 宽度 | 说明 |
|------|------|------|
| 小屏手机 | < 375px | 最小适配，字号不缩放 |
| 标准手机 | 375-428px | 基准设计尺寸 |
| 大屏手机/平板 | > 428px | 内容区最大宽度 480px 居中 |

### 6.3 安全区域

```css
/* 底部 Tab 安全区域 */
.bottom-tabs {
  padding-bottom: env(safe-area-inset-bottom, 0px);
}

/* 顶部 Header 安全区域 */
.header {
  padding-top: env(safe-area-inset-top, 0px);
}
```

---

## 7. 暗色模式

MVP 阶段不支持暗色模式。预留暗色模式的 CSS Variable 结构：

```css
/* 未来暗色模式支持 */
@media (prefers-color-scheme: dark) {
  :root {
    /* 暗色 Token 预留 */
  }
}

/* 或通过 class 切换 */
.dark {
  --bg-page: #1a1a2e;
  --bg-card: #16213e;
  --text-heading: #e5e7eb;
  --text-body: #d1d5db;
}
```

---

## 8. 样式约束

| 规则 | 说明 |
|------|------|
| 禁止内联 style | 使用 Tailwind class 或 CSS Module |
| 禁止 !important | 通过提升选择器优先级解决 |
| 禁止魔法数字 | 间距/字号/颜色使用 Design Token |
| 禁止全局样式污染 | 组件级样式使用 Tailwind 或 CSS Module |
| 禁止 @media 硬编码断点 | 使用 Tailwind 响应式前缀 (sm:, md:, lg:) |
| z-index 最大值 | 50（Toast 层），模态框 40，下拉菜单 30，普通 0 |
