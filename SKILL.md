---
name: apple-design
description: "把苹果的界面手感讲成网页能用的规则：跟手、可打断、弹簧、速度衔接、惯性投影、空间一致、材质与深度。用户说「做出 iOS 那种手感」时用。"
metadata:
  version: "today.1"
  today:
    category: design
    include_in_prompt: [interaction, execution]
allowed-tools: "Read"
---

# apple-design（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：做手势驱动的界面：拖拽、滑动、底部抽屉
- **用**：做弹窗/转场的弹簧与惯性
- **用**：想让网页手感像 iOS
- **不用**：只改颜色字体（用 visual-design-foundations）
- **不用**：审已有动效（用 improve-animations）

## 怎么做

1. 先定「响应」：点击到反馈不能等。
2. 跟手：拖动跟手指 1:1，松手用弹簧收尾并带速度。
3. 保证可打断：动画途中能再接新手势。
4. 对齐路径与方向，处理好材质层次。

## 规则

- 响应延迟优先于动画好看。
- 用弹簧不用固定时长曲线做手势收尾。
- 尊重减少动态效果设置。
