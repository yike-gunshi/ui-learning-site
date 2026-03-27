# UI 库地图
这份地图回答 3 个问题：
1. **有哪些库值得看**
2. **它们分别适合学什么**
3. **作为设计新手，先看谁、后看谁**

## 一张图先理解
```
UI 学习资料
├─ A. 现代产品组件路线
│  ├─ shadcn/ui
│  ├─ Radix UI
│  ├─ Origin UI
│  ├─ HeroUI
│  ├─ Chakra UI
│  └─ Mantine
├─ B. 成熟企业产品路线
│  ├─ MUI
│  ├─ Joy UI
│  └─ Ant Design
├─ C. 视觉/展示灵感路线
│  ├─ Magic UI
│  └─ Aceternity UI
└─ D. 设计教科书 / 参考系
   ├─ Material Design 3
   ├─ Apple HIG
   ├─ Atlassian Design System
   ├─ Carbon Design System
   └─ Shopify Polaris
```

## A. 现代产品组件路线
## shadcn/ui

![shadcn/ui](assets/shadcn-ui.png)
- **官方**：https://ui.shadcn.com/docs/components
- **技术路线**：Open code / Tailwind / Radix
- **视觉气质**：中性、克制、现代产品感
- **最适合学**：做自己的设计系统起点；理解现代 Web 产品组件的默认长相
- **浏览重点**：重点看 Button、Input、Dialog、Sheet、Table、Tabs、Sidebar、Command
- **为什么值得看**：不是黑盒组件库，更像“把源码放进你项目里”的起点。学它最适合建立组件基本盘。

## Radix UI

![Radix UI](assets/radix-ui.png)
- **官方**：https://www.radix-ui.com/primitives/docs/overview/introduction
- **技术路线**：Unstyled primitives / Accessibility first
- **视觉气质**：几乎无视觉，专注交互骨架
- **最适合学**：理解弹窗、菜单、Popover、Tabs、Select 这些组件的本质结构
- **浏览重点**：重点看 Dialog、Dropdown Menu、Popover、Tabs、Tooltip、Select
- **为什么值得看**：它不是“好看库”，而是“交互原理库”。理解它后，看别的库会更通透。

## Origin UI

![Origin UI](assets/origin-ui.png)
- **官方**：https://originui.com/
- **技术路线**：Base UI / modern React
- **视觉气质**：比 shadcn 稍微更成品、更细腻
- **最适合学**：看“同样是现代极简产品风，还能怎么做更精致”
- **浏览重点**：重点看 Date Picker、Command、Sheet、Input Group、Table、Tabs
- **为什么值得看**：很适合拿来补 shadcn 的“更完整成品感”。

## HeroUI

![HeroUI](assets/heroui.jpg)
- **官方**：https://heroui.com/docs/react/components
- **技术路线**：Tailwind v4 / React Aria
- **视觉气质**：漂亮、现代、默认完成度高
- **最适合学**：快速看大量组件的成品形态和分组方式
- **浏览重点**：重点看 Button、Card、Listbox、Date Picker、Alert Dialog、Progress
- **为什么值得看**：适合“我想先看好看的成品组件长什么样”。

## Chakra UI

![Chakra UI](assets/chakra-ui.png)
- **官方**：https://chakra-ui.com/docs/components/concepts/overview
- **技术路线**：Styled React components / token-driven
- **视觉气质**：清晰、可读、学习成本低
- **最适合学**：系统学习变体、尺寸、状态、可访问性
- **浏览重点**：重点看 Button、Input、Card、Drawer、Menu、Tabs、Toast
- **为什么值得看**：组件页通常把 sizes / variants / states 组织得很好，对新手非常友好。

## Mantine

![Mantine](assets/mantine.png)
- **官方**：https://mantine.dev/core/package/
- **技术路线**：React components + hooks
- **视觉气质**：成熟产品风，覆盖全
- **最适合学**：建立“产品里到底常见哪些组件”的完整脑图
- **浏览重点**：重点看 AppShell、Stepper、Date/Time、Notification、Table、Combobox
- **为什么值得看**：组件数量非常全，适合当“组件词典”。

## B. 成熟企业产品路线

## MUI

![MUI](assets/mui.jpg)
- **官方**：https://mui.com/material-ui/getting-started/
- **技术路线**：Material Design / React
- **视觉气质**：标准化、成熟、大厂感
- **最适合学**：建立“工业级标准组件”认知，尤其后台和复杂表单
- **浏览重点**：重点看 Data Grid、Dialog、Autocomplete、Tabs、Drawer、Form 系列
- **为什么值得看**：适合学“为什么成熟产品界面看起来稳定、可预测、可扩展”。

## Joy UI

![Joy UI](assets/joy-ui.png)
- **官方**：https://mui.com/joy-ui/getting-started/
- **技术路线**：MUI family / design-token oriented
- **视觉气质**：比 Material UI 更轻、更柔和、更现代
- **最适合学**：看“成熟体系下，非 Material 风格的现代组件”
- **浏览重点**：重点看 Button、Card、Chip、Sheet、Typography、Color inversion
- **为什么值得看**：如果你喜欢 shadcn 的现代感，但又想看更系统的变体设计，Joy UI 很值得。

## Ant Design

![Ant Design](assets/ant-design.png)
- **官方**：https://ant.design/components/overview/
- **技术路线**：Enterprise React design system
- **视觉气质**：业务密度高、后台感强
- **最适合学**：学习复杂业务型组件、表格、表单、状态反馈
- **浏览重点**：重点看 Table、Form、DatePicker、Steps、Tabs、Empty、Result
- **为什么值得看**：适合学习“高信息密度产品是如何组织界面的”。

## C. 视觉 / 展示灵感路线

## Magic UI

![Magic UI](assets/magic-ui.png)
- **官方**：https://magicui.design/docs/components
- **技术路线**：Tailwind / animation-heavy
- **视觉气质**：炫、快、展示型、动效驱动
- **最适合学**：学习营销页、展示型组件、视觉吸引力
- **浏览重点**：重点看 Bento Grid、Border Beam、Shimmer Button、Animated Text、Warp Background
- **为什么值得看**：适合补“表现力”，不适合拿它当全部产品 UI 的标准。

## Aceternity UI

![Aceternity UI](assets/aceternity-ui.png)
- **官方**：https://ui.aceternity.com/
- **技术路线**：Tailwind / Framer Motion
- **视觉气质**：强视觉、landing page 友好
- **最适合学**：看 Hero section、feature section、视觉动效卡片
- **浏览重点**：重点看 Hero、Spotlight、Animated Cards、Sections、Buttons
- **为什么值得看**：非常适合快速提高“营销页审美”，但要避免全站都太炫。

## D. 设计教科书 / 参考系

## Material Design 3

![Material Design 3](assets/material-3.png)
- **官方**：https://m3.material.io/components
- **技术路线**：Design guideline + component spec
- **视觉气质**：规范化、系统化、规则清晰
- **最适合学**：学习组件 anatomy、状态、可用性规范与组件目的
- **浏览重点**：重点看 Buttons、Cards、Dialogs、Navigation、Search、Text Fields
- **为什么值得看**：它更像“教科书”，非常适合新手建立设计语言和组件职责感。

## Apple HIG

![Apple HIG](assets/apple-hig.jpg)
- **官方**：https://developer.apple.com/design/human-interface-guidelines/components
- **技术路线**：Human Interface Guidelines
- **视觉气质**：克制、自然、平台一致性极强
- **最适合学**：学习平台感、层级、留白、系统组件的克制感
- **浏览重点**：重点看 Navigation、Selection/Input、Presentation、Status
- **为什么值得看**：它不一定组件最多，但对“什么叫高级的克制”帮助很大。

## Atlassian Design System

![Atlassian Design System](assets/atlassian-design.png)
- **官方**：https://atlassian.design/components
- **技术路线**：Design system + tokens + primitives
- **视觉气质**：产品化、协作工具风、结构非常稳
- **最适合学**：学大型 SaaS 产品的结构、反馈、布局与文档写法
- **浏览重点**：重点看 Page、Modal Dialog、Inline Message、Table、Primitives
- **为什么值得看**：如果你想做类似 Jira / Confluence 这类复杂产品，这是很强的参考。

## Carbon Design System

![Carbon Design System](assets/carbon.png)
- **官方**：https://carbondesignsystem.com/components/overview/components/
- **技术路线**：IBM open-source design system
- **视觉气质**：理性、企业级、结构严谨
- **最适合学**：学复杂企业产品的组件体系和信息表达
- **浏览重点**：重点看 Data Table、Notification、Structured List、Content blocks
- **为什么值得看**：适合看“严谨企业级产品”如何在规则中保持质量。

## Shopify Polaris

![Shopify Polaris](assets/shopify-polaris.png)
- **官方**：https://polaris.shopify.com/
- **技术路线**：Commerce design system
- **视觉气质**：清晰、商业产品感、运营后台友好
- **最适合学**：学习电商后台、运营工具、表单与列表设计
- **浏览重点**：重点看 Card、Badge、Index Table、Filters、Empty state、Resource list
- **为什么值得看**：如果你做电商、SaaS 后台，它很值得长期收藏。

## 建议学习顺序

### 第 1 阶段：先建立“组件长相”的直觉
- shadcn/ui
- Mantine
- Chakra UI

### 第 2 阶段：建立“成熟产品长相”的秩序感
- Joy UI
- MUI
- Ant Design

### 第 3 阶段：补视觉表现力
- Magic UI
- Aceternity UI

### 第 4 阶段：补规则、原则和平台感
- Material Design 3
- Apple HIG
- Atlassian Design System / Carbon / Polaris

## 最后一句话

如果只选一个起点：**shadcn/ui**。
如果只选一个“组件词典”：**Mantine**。
如果只选一个“设计教科书”：**Material Design 3**。
如果只选一个“高级克制参考”：**Apple HIG**。
