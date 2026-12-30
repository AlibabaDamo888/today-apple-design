# today-apple-design

```yaml
skill: apple-design
repo: https://github.com/AlibabaDamo888/today-apple-design
for: Today (todayai.cn) local skill
category: design
what: "把苹果的界面手感讲成网页能用的规则：跟手、可打断、弹簧、速度衔接、惯性投影、空间一致、材质与深度。"
use_when:
  - "做手势驱动的界面：拖拽、滑动、底部抽屉"
  - "做弹窗/转场的弹簧与惯性"
  - "想让网页手感像 iOS"
not_for:
  - "只改颜色字体（用 visual-design-foundations）"
  - "审已有动效（用 improve-animations）"
triggers:
  - "做出 iOS 那种手感"
  - "抽屉拖拽怎么跟手"
  - "可打断的转场"
  - "苹果设计原则"
skill_path: ~/.today/skills/user/apple-design/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-apple-design.git ~/.today/skills/user/apple-design
commands:
  - "读 references/upstream-skill.md 的完整流程（emilkowalski/skills）"
input: "一个交互场景或组件描述"
output: "设计原则 + 可落地的参数建议"
runtime: "纯提示词"
upstream: https://github.com/emilkowalski/skills
upstream_stars: "68902"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [emilkowalski/skills](https://github.com/emilkowalski/skills)（2026-12-28：68902 ★ · MIT · 最近更新 2026-12-28）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-apple-design.git ~/.today/skills/user/apple-design
```

「我要做个底部抽屉，要 iOS 那种手感」这样问。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/upstream-skill.md
```

## 致谢

- 上游：[emilkowalski/skills](https://github.com/emilkowalski/skills)

## 许可证

MIT，见 `LICENSE`。
