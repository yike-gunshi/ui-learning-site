# UI 完整学习手册

> 这是一份给 **设计新手但学习能力很强的人** 准备的完整 UI 学习手册。它不仅告诉你该看哪些 UI 库，也告诉你应该如何观察、如何拆解、如何检查，以及后续该去哪继续深挖。

## 主入口

- 网页版：`index.html`
- Markdown 版：`00-ui-complete-guide.md`
- GitHub 调研：`05-github-research-summary.md`
- GitHub 最佳实践总结：`06-best-practices-from-github.md`
- 参考来源总表：`07-reference-sources.md`

## 读完这份手册，你应该获得什么

1. 知道 UI 学习不只是“看好看的组件”
2. 知道如何用层级、状态、密度、结构、反馈来分析界面
3. 知道哪些设计系统适合建立默认产品感，哪些适合学复杂业务、哪些适合学展示型效果
4. 知道高级交互到底是什么，以及什么时候该用
5. 知道进一步该去看哪些官方文档、GitHub 仓库、最佳实践

## 一张图先理解：UI 在学什么

![Hierarchy 图例](assets/diagram-hierarchy.svg)

UI 至少有四层：**视觉层、组件层、结构层、交互层**。真正成熟的界面，是这四层一起工作，而不是只靠颜色和圆角。

## UI 学习地图

### 现代产品组件路线

- **[shadcn/ui](https://ui.shadcn.com/docs/components)**｜中性、克制、现代产品感｜做自己的设计系统起点；理解现代 Web 产品组件的默认长相｜浏览重点：重点看 Button、Input、Dialog、Sheet、Table、Tabs、Sidebar、Command
- **[Radix UI](https://www.radix-ui.com/primitives/docs/overview/introduction)**｜几乎无视觉，专注交互骨架｜理解弹窗、菜单、Popover、Tabs、Select 这些组件的本质结构｜浏览重点：重点看 Dialog、Dropdown Menu、Popover、Tabs、Tooltip、Select
- **[Origin UI](https://originui.com/)**｜比 shadcn 稍微更成品、更细腻｜看“同样是现代极简产品风，还能怎么做更精致”｜浏览重点：重点看 Date Picker、Command、Sheet、Input Group、Table、Tabs
- **[HeroUI](https://heroui.com/docs/react/components)**｜漂亮、现代、默认完成度高｜快速看大量组件的成品形态和分组方式｜浏览重点：重点看 Button、Card、Listbox、Date Picker、Alert Dialog、Progress
- **[Chakra UI](https://chakra-ui.com/docs/components/concepts/overview)**｜清晰、可读、学习成本低｜系统学习变体、尺寸、状态、可访问性｜浏览重点：重点看 Button、Input、Card、Drawer、Menu、Tabs、Toast
- **[Mantine](https://mantine.dev/core/package/)**｜成熟产品风，覆盖全｜建立“产品里到底常见哪些组件”的完整脑图｜浏览重点：重点看 AppShell、Stepper、Date/Time、Notification、Table、Combobox

### 成熟企业产品路线

- **[MUI](https://mui.com/material-ui/getting-started/)**｜标准化、成熟、大厂感｜建立“工业级标准组件”认知，尤其后台和复杂表单｜浏览重点：重点看 Data Grid、Dialog、Autocomplete、Tabs、Drawer、Form 系列
- **[Joy UI](https://mui.com/joy-ui/getting-started/)**｜比 Material UI 更轻、更柔和、更现代｜看“成熟体系下，非 Material 风格的现代组件”｜浏览重点：重点看 Button、Card、Chip、Sheet、Typography、Color inversion
- **[Ant Design](https://ant.design/components/overview/)**｜业务密度高、后台感强｜学习复杂业务型组件、表格、表单、状态反馈｜浏览重点：重点看 Table、Form、DatePicker、Steps、Tabs、Empty、Result

### 展示 / 动效灵感路线

- **[Magic UI](https://magicui.design/docs/components)**｜炫、快、展示型、动效驱动｜学习营销页、展示型组件、视觉吸引力｜浏览重点：重点看 Bento Grid、Border Beam、Shimmer Button、Animated Text、Warp Background
- **[Aceternity UI](https://ui.aceternity.com/)**｜强视觉、landing page 友好｜看 Hero section、feature section、视觉动效卡片｜浏览重点：重点看 Hero、Spotlight、Animated Cards、Sections、Buttons

### 设计教科书 / 参考系

- **[Material Design 3](https://m3.material.io/components)**｜规范化、系统化、规则清晰｜学习组件 anatomy、状态、可用性规范与组件目的｜浏览重点：重点看 Buttons、Cards、Dialogs、Navigation、Search、Text Fields
- **[Apple HIG](https://developer.apple.com/design/human-interface-guidelines/components)**｜克制、自然、平台一致性极强｜学习平台感、层级、留白、系统组件的克制感｜浏览重点：重点看 Navigation、Selection/Input、Presentation、Status
- **[Atlassian Design System](https://atlassian.design/components)**｜产品化、协作工具风、结构非常稳｜学大型 SaaS 产品的结构、反馈、布局与文档写法｜浏览重点：重点看 Page、Modal Dialog、Inline Message、Table、Primitives
- **[Carbon Design System](https://carbondesignsystem.com/components/overview/components/)**｜理性、企业级、结构严谨｜学复杂企业产品的组件体系和信息表达｜浏览重点：重点看 Data Table、Notification、Structured List、Content blocks
- **[Shopify Polaris](https://polaris.shopify.com/)**｜清晰、商业产品感、运营后台友好｜学习电商后台、运营工具、表单与列表设计｜浏览重点：重点看 Card、Badge、Index Table、Filters、Empty state、Resource list

## 第一部分：基础原则

### 1. 层级（Hierarchy）
- 用户应该一眼知道先看哪里、先点哪里。
- 如果页面里所有元素都一样重，层级就失败了。

### 2. 间距与节奏（Spacing & Rhythm）
- 高级感大量来自节奏稳定，而不是特效。
- 卡片内外间距、模块间距、行高都应该有规律。

### 3. 文字系统（Typography）
- 标题、正文、标签、说明、数字应该有稳定角色。
- 没有文字系统，页面很难成熟。

### 4. 颜色与对比（Color & Contrast）
- 颜色首先是信息工具，其次才是风格工具。
- 主色不要滥用，状态色要稳定，对比要清楚。

### 5. 状态（States）
- 真正成熟的设计不是静态图，而是一整套状态系统。
- hover / focus / active / disabled / loading / empty / error 都必须被考虑。

### 6. 密度（Density）
- 不是越空越高级，也不是越密越专业；关键看任务。
- 产品后台和营销页的密度标准完全不同。

### 7. 结构与导航（Layout & Navigation）
- 很多“高级感”来自信息架构清楚，而不是颜色漂亮。
- 顶部、侧边栏、正文区、操作区应该一眼可懂。

### 8. 动效与反馈（Motion & Feedback）
- 动效应该帮助理解，而不是只为炫。
- 系统反馈应该降低不确定性，而不是制造噪音。

## 第二部分：组件图例

### 按钮变体

![按钮图例](assets/diagram-button-variants.svg)

- 按钮最重要的不是“好不好看”，而是是否表达清楚优先级。
- 推荐横向对比：[shadcn/ui](https://ui.shadcn.com/docs/components)、[Chakra UI](https://chakra-ui.com/docs/components/concepts/overview)、[Joy UI](https://mui.com/joy-ui/getting-started/)、[Material Design 3](https://m3.material.io/components)

### 表单单元

![表单图例](assets/diagram-form-anatomy.svg)

- 一个成熟的表单单元至少包含：Label、Input、Help text、Validation。
- 推荐横向对比：[Mantine](https://mantine.dev/core/package/)、[Chakra UI](https://chakra-ui.com/docs/components/concepts/overview)、[Ant Design](https://ant.design/components/overview/)、[shadcn/ui](https://ui.shadcn.com/docs/components)

### 弹窗与打断

![弹窗图例](assets/diagram-dialog-anatomy.svg)

- Dialog 适合需要停下来做决定的时刻。
- 内容复杂时考虑 Drawer / Sheet / 新页面。
- 推荐横向对比：[Radix UI](https://www.radix-ui.com/primitives/docs/overview/introduction)、[shadcn/ui](https://ui.shadcn.com/docs/components)、[MUI](https://mui.com/material-ui/getting-started/)、[Chakra UI](https://chakra-ui.com/docs/components/concepts/overview)

### 表格与数据展示

![表格图例](assets/diagram-table-states.svg)

- 高级表格的关键不是漂亮，而是可扫描、可筛选、可比较、可反馈。
- 推荐横向对比：[Ant Design](https://ant.design/components/overview/)、[MUI](https://mui.com/material-ui/getting-started/)、[Carbon Design System](https://carbondesignsystem.com/components/overview/components/)、[Shopify Polaris](https://polaris.shopify.com/)

### 产品页与展示页的差异

![产品页 vs 展示页](assets/diagram-product-vs-marketing.svg)

- 产品 UI 追求清楚、稳定、效率。
- 营销 UI 追求吸引力、记忆点、情绪。
- 千万不要把 landing page 的强表现力直接照搬到后台。

### 反馈状态

![反馈状态图例](assets/diagram-feedback-states.svg)

- 空状态、错误状态、成功状态、Toast、Skeleton 都是成熟产品的重要组成部分。
- 推荐横向对比：[Chakra UI](https://chakra-ui.com/docs/components/concepts/overview)、[Ant Design](https://ant.design/components/overview/)、[Mantine](https://mantine.dev/core/package/)、[Material Design 3](https://m3.material.io/components)

## 组件图鉴深挖（本地文档）

如果你准备开始系统看组件，可以直接继续读这四篇：

- [Button 图鉴](components/button-atlas.md)
- [Form 图鉴](components/form-atlas.md)
- [Dialog 图鉴](components/dialog-atlas.md)
- [Table 图鉴](components/table-atlas.md)
- [Empty State 图鉴](components/empty-state-atlas.md)
- [Search / Command 图鉴](components/search-command-atlas.md)
- [Navigation / Sidebar / Tabs 图鉴](components/navigation-atlas.md)
- [Feedback 图鉴](components/feedback-atlas.md)
- [Card / Dashboard 图鉴](components/card-dashboard-atlas.md)
- [Filter / Sort / Pagination 图鉴](components/filter-sort-pagination-atlas.md)
- [Date / Calendar / Time 图鉴](components/date-time-atlas.md)

这十一篇会分别把用途、变体、状态、常见错误、横向对比和官方直达链接拆开讲。

## 第三部分：高级交互

你最应该重点研究的高级交互有 6 类：

1. **Command Palette** — 搜索、跳转、执行命令三合一
2. **Keyboard Shortcuts** — 给高频用户效率通道
3. **Inline Edit** — 减少页面跳转
4. **Undo / Redo** — 给危险操作恢复能力
5. **Optimistic UI** — 提升感知速度
6. **Skeleton / Progressive Loading** — 降低等待焦虑

## 第四部分：30 天学习路径

### 第 1 周：建立视觉词汇
- 看 shadcn/ui、Mantine、Chakra UI
- 只研究 Button / Input / Card / Dialog / Tabs / Table
- 每个组件都记录：用途、变体、状态、常见错误

### 第 2 周：建立系统意识
- 看 Joy UI、MUI、Ant Design
- 重点研究导航、复杂表单、表格、反馈、空状态
- 开始用 hierarchy / state / density / tone 去描述界面

### 第 3 周：建立规则感
- 看 Material Design 3、Apple HIG、Atlassian Design、Polaris、Carbon
- 从“长什么样”升级到“为什么这样设计”

### 第 4 周：建立边界感
- 看 Magic UI、Aceternity UI
- 专门研究哪些效果适合首页，哪些不适合后台
- 研究 Command、Inline Edit、Undo、Skeleton

## 第五部分：GitHub 调研层

这次我额外把 GitHub 上值得长期学的 README / 风格指南 / 最佳实践仓库也整理进来了。

### 最推荐优先看的 5 个 GitHub 仓库

- **[awesome-design-systems](https://github.com/alexpate/awesome-design-systems)** — 它最有价值的地方不是告诉你“哪个好看”，而是建立一个观察框架：一个成熟设计系统往往不止有组件，还会有语气、规范、设计资源和可复用代码。
- **[design-resources-for-developers](https://github.com/bradtraversy/design-resources-for-developers)** — 它提醒我们：学 UI 不是只看 Button 和 Card，还需要一整套周边材料与资源生态支持。
- **[awesome-ui](https://github.com/Edovalm/awesome-ui)** — 它的价值在于告诉你：UI 学习需要理论、模式、技术与工具一起推进。
- **[design-systems-diary](https://github.com/ChrisUser/design-systems-diary)** — 它很适合模仿：不是单纯贴链接，而是把主题、经验、实用工具和说明放在同一页。
- **[Thinkmill design-system](https://github.com/Thinkmill/design-system)** — 它最强的启发是：设计系统不只是组件，而是一套组织协作和命名边界的方法。

## 第六部分：从 GitHub 抽出来的最佳实践

- 设计系统不是组件堆，而是一套语言、命名、边界与协作方法。
- 学 UI 不能只看视觉，还要看模式、状态、a11y、文档、测试与维护。
- 真正长期有价值的学习仓库，必须同时有：地图、手册、图例、清单、来源。
- 文档和预览同等重要；未来独立成仓库时，最好考虑 Storybook / 文档站思路。
- 可访问性和质量检查应成为主线，而不是附录。

## 第七部分：参考来源

- GitHub：[awesome-design-systems](https://github.com/alexpate/awesome-design-systems)
- GitHub：[design-resources-for-developers](https://github.com/bradtraversy/design-resources-for-developers)
- GitHub：[awesome-ui](https://github.com/Edovalm/awesome-ui)
- GitHub：[design-systems-diary](https://github.com/ChrisUser/design-systems-diary)
- GitHub：[Thinkmill design-system](https://github.com/Thinkmill/design-system)
- GitHub：[Storybook Design System](https://github.com/storybookjs/design-system)
- GitHub：[Primer React](https://github.com/primer/react)
- GitHub：[accessibility-resources](https://github.com/ediblecode/accessibility-resources)
- GitHub：[Checklists](https://github.com/SteveBarnett/Checklists)
- GitHub：[UI testing best practices](https://github.com/NoriSte/ui-testing-best-practices)
- Official：[shadcn/ui](https://ui.shadcn.com/docs/components)
- Official：[Radix UI](https://www.radix-ui.com/primitives/docs/overview/introduction)
- Official：[Origin UI](https://originui.com/)
- Official：[HeroUI](https://heroui.com/docs/react/components)
- Official：[Chakra UI](https://chakra-ui.com/docs/components/concepts/overview)
- Official：[Mantine](https://mantine.dev/core/package/)
- Official：[MUI](https://mui.com/material-ui/getting-started/)
- Official：[Joy UI](https://mui.com/joy-ui/getting-started/)
- Official：[Ant Design](https://ant.design/components/overview/)
- Official：[Magic UI](https://magicui.design/docs/components)
- Official：[Aceternity UI](https://ui.aceternity.com/)
- Official：[Material Design 3](https://m3.material.io/components)
- Official：[Apple HIG](https://developer.apple.com/design/human-interface-guidelines/components)
- Official：[Atlassian Design System](https://atlassian.design/components)
- Official：[Carbon Design System](https://carbondesignsystem.com/components/overview/components/)
- Official：[Shopify Polaris](https://polaris.shopify.com/)
