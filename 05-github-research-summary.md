# GitHub 调研总结：适合长期学习 UI / 设计系统的仓库

这份文档专门总结 **GitHub 上值得长期跟踪的 UI / 设计系统 / 最佳实践仓库**。不是所有仓库都适合初学者，但下面这些很适合构成你的第二层学习资料。

## 我怎么筛选

- 不是单纯“组件库”，而是最好同时包含 **文档 / 方法论 / 学习资源 / 维护方式**
- 尽量优先 **能教你怎么组织 UI 知识** 的仓库
- 同时覆盖：案例索引、理论学习、工程实践、质量保障、可访问性

## awesome-design-systems

- **仓库**：https://github.com/alexpate/awesome-design-systems
- **类型**：案例索引 / 设计系统地图
- **为什么值得看**：把大量公开 design systems 用统一维度列出来：是否有 components、voice & tone、design kit、source code。
- **一句话总结**：它最有价值的地方不是告诉你“哪个好看”，而是建立一个观察框架：一个成熟设计系统往往不止有组件，还会有语气、规范、设计资源和可复用代码。

**最值得偷走的做法**

- 用统一维度比较不同设计系统，而不是只比视觉风格。
- 学习时优先找“文档 + 组件 + 源码 + kit”都完整的系统。
- 把它当成“案例池”，遇到某类产品先找对应行业参考。

## design-resources-for-developers

- **仓库**：https://github.com/bradtraversy/design-resources-for-developers
- **类型**：设计资源总表
- **为什么值得看**：把 UI graphics、字体、颜色、图标、mockups、组件库、灵感站、模板站全部放在一个入口。
- **一句话总结**：它提醒我们：学 UI 不是只看 Button 和 Card，还需要一整套周边材料与资源生态支持。

**最值得偷走的做法**

- 为未来独立仓库保留“资源索引层”，把颜色、图标、模板、灵感、组件分开整理。
- 不要把“学习 UI”局限为看组件库；资源生态也很重要。
- 做项目时可以按任务找资源：图标、插画、模板、图表，而不是临时搜索。

## awesome-ui

- **仓库**：https://github.com/Edovalm/awesome-ui
- **类型**：学习路线 / 理论索引
- **为什么值得看**：把 principles、books、articles、disciplines、patterns、techniques、tools 连成一条学习线。
- **一句话总结**：它的价值在于告诉你：UI 学习需要理论、模式、技术与工具一起推进。

**最值得偷走的做法**

- 把 UI 学习拆成 principles、patterns、techniques，而不是只看截图。
- 把信息架构、交互设计、可访问性、研究方法都纳入 UI 学习。
- 为你的资料仓库加入“继续阅读”层，而不只是仓库列表。

## design-systems-diary

- **仓库**：https://github.com/ChrisUser/design-systems-diary
- **类型**：设计系统学习笔记 / 实践集合
- **为什么值得看**：从颜色、标准、可访问性、动画、文档、维护、反馈到 best practices，组织成一本长期更新的学习笔记。
- **一句话总结**：它很适合模仿：不是单纯贴链接，而是把主题、经验、实用工具和说明放在同一页。

**最值得偷走的做法**

- 做学习仓库时，允许它像“持续追加的 diary”，而不追求一开始就完美。
- 把颜色、反馈、文档、维护都视为 design system 的组成部分。
- 保留“best practice dump”式的经验碎片，它们对初学者很有价值。

## Thinkmill design-system

- **仓库**：https://github.com/Thinkmill/design-system
- **类型**：设计系统方法论
- **为什么值得看**：强调 design system 是文化与协作的产物，并区分 design language、design system、tokens、theme、packages、components、state 等概念。
- **一句话总结**：它最强的启发是：设计系统不只是组件，而是一套组织协作和命名边界的方法。

**最值得偷走的做法**

- 在独立仓库里定义清楚 terminology。
- 明确 tokens、theme、components、packages 的边界。
- 把“文档为什么这样组织”说清楚，而不是只写组件 API。

## Storybook Design System

- **仓库**：https://github.com/storybookjs/design-system
- **类型**：组件工程 / 文档化实践
- **为什么值得看**：公开展示如何用 Storybook、组件库、打包、CI、视觉回归工具来维护设计系统。
- **一句话总结**：如果你后面要把这个文件夹独立成仓库，Storybook 那种“代码 + 文档 + 预览”的组织方式非常值得学。

**最值得偷走的做法**

- 把组件开发与文档展示放在一起。
- 引入视觉回归和持续集成，保证 UI 质量。
- 把“共享组件”当成真正跨产品资产来维护。

## Primer React

- **仓库**：https://github.com/primer/react
- **类型**：真实大规模产品设计系统
- **为什么值得看**：GitHub 自己的设计系统实现，README 直接指向详细文档、主题、组件与贡献流程。
- **一句话总结**：Primer 给人的启发不是“组件多”，而是它把组件库当成正式产品来维护，有规范、流程、模板和提案机制。

**最值得偷走的做法**

- 保留清晰的 getting started、documentation、template、contributing 入口。
- 给新组件建立 proposal 流程。
- 把设计系统看成长期维护产品，而不是一次性 UI 资产。

## accessibility-resources

- **仓库**：https://github.com/ediblecode/accessibility-resources
- **类型**：可访问性学习入口
- **为什么值得看**：集合立法、屏幕阅读器、工具、清单、课程、文章、人物，是补 a11y 的总入口。
- **一句话总结**：它提醒你：一个看起来“高级”的界面，如果键盘用不了、对比度不够、读屏读不通，就远谈不上成熟。

**最值得偷走的做法**

- 把 accessibility 视为 UI 学习的主线，而不是附录。
- 学习真正使用屏幕阅读器、对比检查器、模拟工具。
- 给仓库增加 a11y 专章与工具表。

## Checklists

- **仓库**：https://github.com/SteveBarnett/Checklists
- **类型**：审查清单
- **为什么值得看**：虽然 README 很短，但核心思想明确：用 checklist 审查网站，尤其关注 UX 与 accessibility。
- **一句话总结**：最重要的启发是：知识如果不能形成检查动作，就很难落地。

**最值得偷走的做法**

- 在仓库里加入 review checklist。
- 让学习产出能够直接转化为审查流程。
- 把“看懂 UI”变成“会检查 UI”。

## UI testing best practices

- **仓库**：https://github.com/NoriSte/ui-testing-best-practices
- **类型**：质量保障 / UI 测试
- **为什么值得看**：系统区分 component tests、UI integration tests、E2E tests，并强调不要一上来就过度完美主义。
- **一句话总结**：它告诉你：真正专业的 UI 学习最终一定会进入质量、回归、策略与验证，而不只停留在视觉层。

**最值得偷走的做法**

- 把“界面质量”纳入学习路径。
- 理解 UI integration tests 与 E2E 的边界。
- 把设计学习延伸到“如何验证界面没有坏”。

## 最推荐你优先看的 5 个

- **awesome-design-systems** — 它最有价值的地方不是告诉你“哪个好看”，而是建立一个观察框架：一个成熟设计系统往往不止有组件，还会有语气、规范、设计资源和可复用代码。（https://github.com/alexpate/awesome-design-systems）
- **design-systems-diary** — 它很适合模仿：不是单纯贴链接，而是把主题、经验、实用工具和说明放在同一页。（https://github.com/ChrisUser/design-systems-diary）
- **Thinkmill design-system** — 它最强的启发是：设计系统不只是组件，而是一套组织协作和命名边界的方法。（https://github.com/Thinkmill/design-system）
- **Storybook Design System** — 如果你后面要把这个文件夹独立成仓库，Storybook 那种“代码 + 文档 + 预览”的组织方式非常值得学。（https://github.com/storybookjs/design-system）
- **Primer React** — Primer 给人的启发不是“组件多”，而是它把组件库当成正式产品来维护，有规范、流程、模板和提案机制。（https://github.com/primer/react）
