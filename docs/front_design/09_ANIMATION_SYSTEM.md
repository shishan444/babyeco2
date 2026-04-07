# BabyEco 动效系统

> 版本：V1.0 | 日期：2026-03-29

---

## 1. 动效库分工

| 库 | 职责 | 使用场景 |
|---|------|---------|
| GSAP 3 | 数字动画、进度条推进、庆祝动效、序列动画 | 积分数字滚动、目标进度条、打卡成功动效、称号解锁全屏庆祝 |
| Framer Motion | 页面过渡、元素进出、布局动画 | 路由切换过渡、列表项排序、Tab 切换 |
| React Spring | 弹性质感交互、物理反馈 | 按钮点击回弹、卡片拖拽、下拉刷新 |
| CSS Transition | 简单状态切换 | hover 效果、展开收起、Tab 指示器 |

### 选择决策树

```
需要动效
│
├── 页面/路由级过渡？
│   → Framer Motion
│
├── 数字/进度条/序列动画？
│   → GSAP
│
├── 需要物理弹性/拖拽？
│   → React Spring
│
├── 简单的 CSS 状态切换？
│   → CSS Transition
│
└── 3D 增强视觉？（可选模块）
    → Three.js / React Three Fiber
```

---

## 2. 孩子端动效清单（MVP）

### 2.1 积分到账动画

| 触发 | 打卡审核通过时、阅读问答积分发放时 |
|------|-------------------------------|
| 时长 | 1200ms |
| 行为 | 数字从旧值滚动到新值（ease-out）；同时积分图标放大 + 粒子散射 |
| GSAP 时间线 | |
| | 0ms: 播放"叮"音效 |
| | 0-600ms: 积分图标 scale 1.0 → 1.3 → 1.0 (elastic.out) |
| | 0-1200ms: 数字从 oldBalance 滚动到 newBalance (power2.out) |
| | 200-800ms: +N 积分文字从底部飘入并渐隐 (power1.out) |
| | 400-1000ms: 金色粒子从图标散射 (随机 8-12 颗) |
| 性能约束 | 仅操作 transform + opacity，不触发 layout/paint |

### 2.2 目标进度条推进动画

| 触发 | 每次赚取积分后 |
|------|--------------|
| 时长 | 800ms |
| 行为 | 进度条宽度从旧比例平滑过渡到新比例；百分比数字同步更新 |
| GSAP 时间线 | |
| | 0-800ms: width 旧% → 新% (power2.inOut) |
| | 0-800ms: 百分比数字同步更新 |
| | 800ms: 达到 100% 时触发庆祝动画 |
| 性能约束 | 进度条使用 CSS transform: scaleX() 实现 |

### 2.3 打卡成功动效

| 触发 | 打卡提交成功后 |
|------|--------------|
| 时长 | 1500ms |
| 行为 | 全屏半透明遮罩 + 居中勾选图标放大 + 短促振动反馈 |
| GSAP 时间线 | |
| | 0ms: 播放"success"音效 |
| | 0-300ms: 遮罩 opacity 0 → 0.3 (power2.out) |
| | 100-600ms: 勾选图标 scale 0 → 1.2 → 1.0 (back.out) |
| | 600-1200ms: 积分值文字淡入 |
| | 1200-1500ms: 整体淡出 |
| 性能约束 | 勾选图标使用 SVG + transform |

### 2.4 连续奖励庆祝动效（全屏）

| 触发 | 达成连续打卡目标天数 |
|------|-------------------|
| 时长 | 3000ms |
| 行为 | 全屏彩带/烟花 + 奖励积分数字飞入 + 鼓励文字 |
| GSAP 时间线 | |
| | 0ms: 播放"庆祝"音效 |
| | 0-500ms: 遮罩 opacity 0 → 1 (power2.out) |
| | 200-1500ms: 彩带粒子系统（Canvas 2D，40-60 颗） |
| | 300-1000ms: 奖励文字 + 积分数字 scale 进入 (back.out) |
| | 1500-2500ms: 文字保持展示 |
| | 2500-3000ms: 整体淡出 |
| 性能约束 | 彩带使用 Canvas 2D 独立层，不影响 DOM |

### 2.5 称号解锁动画（全屏）

| 触发 | 历史累计积分达到称号阈值 |
|------|----------------------|
| 时长 | 4000ms |
| 行为 | 全屏背景渐变 + 称号图标从远处飞入 + 光芒扩散 |
| GSAP 时间线 | |
| | 0ms: 播放"升级"音效 |
| | 0-800ms: 背景从透明变为渐变色 (power2.out) |
| | 500-1500ms: 称号图标 scale 0.3 → 1.5 → 1.0 (elastic.out) + rotation 360deg |
| | 1000-2500ms: 光芒粒子从中心向外扩散（20 颗，radial） |
| | 2000-3500ms: 称号名称文字淡入 + 副标题淡入 |
| | 3500-4000ms: 整体淡出 |
| 性能约束 | 图标使用 Lottie 或 SVG；光芒粒子用 CSS animation |

### 2.6 阅读问答等级揭晓动画

| 触发 | 阅读问答完成后 |
|------|--------------|
| 时长 | 2500ms |
| 行为 | 星星逐颗点亮 + 等级文字弹出 + 积分数字动画 |
| GSAP 时间线 | |
| | 0ms: 播放"揭晓"音效 |
| | 0-500ms: 第一颗星星 scale 0 → 1 (back.out) + 发光效果 |
| | 400-900ms: 第二颗星星（如有） |
| | 800-1300ms: 第三颗星星（如有） |
| | 1200-1800ms: 等级标签 scale 进入 (back.out) |
| | 1500-2200ms: 积分数字滚动 |
| | 2000-2500ms: AI 点评文字逐行淡入 |
| 性能约束 | 星星使用 SVG + CSS filter: drop-shadow |

### 2.7 负债引导动画

| 触发 | 积分被扣到负数时 |
|------|---------------|
| 时长 | 持续展示（非一次性） |
| 行为 | 展示推荐的还清路径，带有柔和呼吸动画引导操作 |
| 实现 | CSS keyframe 呼吸动画 (2s, ease-in-out, infinite) |
| 性能约束 | 仅 box-shadow + opacity，不触发 layout |

---

## 3. 家长端动效清单

家长端动效克制，以高效不打扰为原则。

### 3.1 审核通过微动效

| 触发 | 家长点击"通过"按钮后 |
|------|-------------------|
| 时长 | 300ms |
| 行为 | 审核卡片向右滑出 + 勾选图标闪烁 |
| 实现 | Framer Motion exit 动画 (x: 0 → 100, opacity: 1 → 0) |

### 3.2 积分变动指示器

| 触发 | 积分数字变化时 |
|------|-------------|
| 时长 | 600ms |
| 行为 | 变动数字（+30 / -50）在积分旁短暂显示后飘出消失 |
| GSAP 时间线 | |
| | 0-600ms: 数字 y: 0 → -20, opacity: 1 → 0 (power2.out) |

### 3.3 通知徽标脉冲

| 触发 | 新通知到达时 |
|------|-----------|
| 时长 | 2000ms（3 次脉冲后停止） |
| 行为 | 红色圆点 scale 脉冲 |
| 实现 | CSS keyframe (0.67s, scale 1 → 1.3 → 1, repeat 3) |

---

## 4. 三段式交互规格

所有动效交互遵循"准备 → 执行 → 恢复"三段式模型。

### 4.1 按钮交互（React Spring）

```
准备（idle）: scale=1.0
执行（press）: scale=0.95, 150ms, tension=300, friction=20
恢复（release）: scale=1.05 → 1.0, 300ms, tension=200, friction=15
```

### 4.2 卡片交互（React Spring）

```
准备（idle）: scale=1.0, shadow=default
执行（hover）: scale=1.02, shadow=elevated, 200ms
恢复（leave）: scale=1.0, shadow=default, 200ms
执行（press）: scale=0.98, shadow=flat, 100ms
恢复（release）: scale=1.02 → 1.0, 200ms
```

### 4.3 下拉刷新（React Spring）

```
准备（idle）: y=0
执行（pull）: y 跟随手指，阻尼系数 0.5
执行（threshold）: 释放后回弹到刷新位置 y=60
恢复（done）: y=60 → 0, 300ms, tension=180, friction=12
```

---

## 5. 音效系统

### 5.1 音效清单

| 场景 | 文件名 | 时长 | 格式 |
|------|--------|------|------|
| 积分到账 | `coin-earn.mp3` | <= 500ms | MP3 |
| 打卡成功 | `check-in-success.mp3` | <= 500ms | MP3 |
| 审核通过 | `approve.mp3` | <= 300ms | MP3 |
| 连续奖励 | `streak-bonus.mp3` | <= 1000ms | MP3 |
| 称号解锁 | `badge-unlock.mp3` | <= 1500ms | MP3 |
| 等级揭晓 | `level-reveal.mp3` | <= 800ms | MP3 |
| 按钮点击 | `tap.mp3` | <= 100ms | MP3 |
| 错误提示 | `error.mp3` | <= 300ms | MP3 |

### 5.2 音效约束

| 规则 | 说明 |
|------|------|
| 总音效包体积 | <= 200KB |
| 单文件时长 | <= 1500ms |
| 播放方式 | Web Audio API，预加载，同时播放上限 2 个 |
| 音量控制 | 默认开启，可在设置中关闭（孩子端/家长端独立） |
| 禁止场景 | 页面切换时不播放音效，避免干扰 |

---

## 6. 性能约束

### 6.1 动效性能预算

| 指标 | 目标 |
|------|------|
| 动画帧率 | >= 55fps |
| 主线程占用 | 单帧 < 16ms |
| 首屏可交互延迟 | 动效不阻塞交互（< 100ms 延迟） |
| GSAP timeline 数量 | 同一时刻 <= 3 个活跃 timeline |
| Canvas 粒子数 | <= 60 颗 |
| CSS 动画属性 | 仅限 transform + opacity |

### 6.2 性能检测手段

```typescript
// 开发环境下监控帧率
if (process.env.NODE_ENV === 'development') {
  gsap.ticker.fps(60);
  gsap.ticker.add((time) => {
    if (time > 16.67) console.warn(`Frame drop: ${time.toFixed(2)}ms`);
  });
}
```

### 6.3 降级策略

| 条件 | 降级行为 |
|------|---------|
| `prefers-reduced-motion: reduce` | 关闭所有非必要动画，仅保留 0ms 状态切换 |
| 低端设备（detect via navigator.hardwareConcurrency <= 2） | 禁用粒子系统，简化庆祝动效 |
| 帧率 < 30fps 持续 1s | 自动跳过当前非关键动画，仅保留状态变化 |

### 6.4 GSAP 使用约束

```typescript
// 禁止：触发 layout 的属性
gsap.to(element, { width: 300 });        // 禁止
gsap.to(element, { height: 200 });       // 禁止
gsap.to(element, { top: 100 });          // 禁止

// 正确：仅使用 transform + opacity
gsap.to(element, { x: 100 });            // 正确
gsap.to(element, { scale: 1.2 });        // 正确
gsap.to(element, { opacity: 0 });        // 正确
gsap.to(element, { rotation: 360 });     // 正确
```

### 6.5 Framer Motion 使用约束

```typescript
// 禁止：在列表项中使用 layoutId（大量元素性能差）
// 禁止：AnimatePresence 包裹超过 20 个元素
// 正确：使用 exitBeforeEnter 控制页面级过渡

// 页面过渡标准配置
const pageVariants = {
  initial: { opacity: 0, x: 20 },
  enter: { opacity: 1, x: 0, transition: { duration: 0.2, ease: 'easeOut' } },
  exit: { opacity: 0, x: -20, transition: { duration: 0.15, ease: 'easeIn' } },
};
```
