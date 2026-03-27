# 从 GitHub 学到的 UI / 设计系统最佳实践

下面这些不是从单一仓库抄出来的，而是从多个 GitHub 仓库与公开设计系统中**归纳出来的共识**。这部分最适合直接变成你未来仓库的原则层。

## 1. 设计系统不是“组件堆”，而是一套语言与协作方法

- 来自 Thinkmill / Primer / Storybook 的共同启发：design system 需要术语、边界、贡献流程、主题与组件治理。
- 结论：未来仓库里应该把 `principles / tokens / components / patterns / review / references` 分层。

## 2. 学 UI 不能只看视觉，还要看结构、文档、状态与质量

- `awesome-ui` 和 `design-systems-diary` 都不只谈视觉，还谈 patterns、disciplines、accessibility、maintenance、feedback。
- 结论：学习资料要覆盖按钮、表单、导航、表格、反馈、动效、a11y、testing。

## 3. 好的学习仓库需要“索引层”

- `awesome-design-systems`、`design-resources-for-developers` 的价值在于把庞杂资源组织成可检索的入口。
- 结论：未来独立仓库不能只有长文，还要有资源索引、按主题分类、按用途分类。

## 4. 文档与预览必须同等重要

- Storybook Design System 告诉我们：组件开发、文档展示、视觉回归、分发最好是一体化。
- 结论：如果后面你把这份资料做成真正站点，可以加入组件预览、状态展示、Do / Don't。

## 5. Accessibility 不应是附录

- `accessibility-resources` 和各种 checklist 类项目都在强调：对比度、键盘、读屏、语义、焦点、错误提示都必须从一开始纳入。
- 结论：未来每个组件章节都应加一个 `Accessibility checks` 小节。

## 6. 最终要形成“检查能力”

- `Checklists`、`UI testing best practices` 说明：成熟团队不会只“会做”，还会“会检查”。
- 结论：未来仓库里必须有 review checklist、交互 checklist、a11y checklist、testing checklist。

## 7. 真实世界的设计系统都很重视贡献流程

- Primer README 直接提供 documentation、template、contributing、新组件 proposal 流程。
- 结论：如果这个文件夹未来变仓库，最好提前想好：如何接受新增资源、如何更新、如何给新章节命名。

## 推荐落地目录结构（为未来独立仓库准备）

```
ui-learning/
├─ index.html                    # 单页完整网站
├─ 00-ui-complete-guide.md       # 单文件总手册
├─ 01-foundations/               # 层级、留白、颜色、文字、状态
├─ 02-components/                # Button、Form、Dialog、Table...
├─ 03-patterns/                  # Empty、Search、Command、Undo、Inline Edit...
├─ 04-references/                # shadcn、MUI、Material 3、Apple HIG...
├─ 05-github-research/           # GitHub 仓库调研与摘要
├─ 06-checklists/                # UI review / a11y / testing checklists
├─ assets/                       # 图例、插图、截图
└─ sources/                      # 原始来源归档
```

## 一句话总纲

一个真正有长期价值的 UI 学习仓库，应该同时具备：

- **地图**：知道去哪里看
- **手册**：知道为什么
- **图例**：知道长什么样
- **清单**：知道怎么检查
- **来源**：知道结论从哪里来
