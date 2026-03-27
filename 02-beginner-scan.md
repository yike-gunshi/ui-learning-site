# 入门扫盲版：给完全没学过设计的人

这份文档的目标不是“看全”，而是 **最快建立 UI 直觉**。你只需要看 5 组内容，就能知道：
- 常见组件长什么样
- 为什么同样是 Button，不同库差别这么大
- 什么叫产品感、企业感、展示感

## 一句话方法

每个库都不要全看，**只看 6 类组件**：
1. Button
2. Input / Select
3. Card
4. Dialog / Drawer / Sheet
5. Tabs / Navigation
6. Table / Data display

---

## 1. shadcn/ui：现代产品默认长相的起点

![shadcn/ui](assets/shadcn-ui.png)

- 官方：https://ui.shadcn.com/docs/components
- 为什么第一个看它：它的默认风格非常接近现在很多独立产品、AI 产品、SaaS 产品的“通用高级感”
- 先看哪些：Button / Input / Dialog / Sheet / Tabs / Table / Sidebar / Command
- 你应该观察什么：
  - 边框通常多轻？
  - 阴影是不是很克制？
  - 文本层级怎么区分？
  - 组件的圆角、间距、状态统一吗？

### 看完你会得到什么
- 你会知道“现在的现代产品组件大概长什么样”
- 你会理解为什么很多团队把它当设计系统起点

---

## 2. Mantine：把“产品常见组件全集”补齐

![Mantine](assets/mantine.png)

- 官方：https://mantine.dev/core/package/
- 为什么第二个看它：组件覆盖非常全，能让你迅速知道一个成熟产品里常见的组件族到底有哪些
- 先看哪些：AppShell / Stepper / Notification / Date Picker / Combobox / Table
- 你应该观察什么：
  - 一个成熟库会不会把边角组件也照顾到？
  - 布局组件和表单组件是如何衔接的？
  - 是否能支持完整流程，而不仅是几个漂亮按钮？

### 看完你会得到什么
- 你的“组件词汇量”会暴涨
- 你会更容易在脑中构建完整页面

---

## 3. Chakra UI：最适合学习“变体、尺寸、状态”

![Chakra UI](assets/chakra-ui.png)

- 官方：https://chakra-ui.com/docs/components/concepts/overview
- 为什么第三个看它：文档组织对新手很友好，通常会把 sizes / variants / loading / disabled / icon 等讲得很清楚
- 先看哪些：Button / Input / Card / Drawer / Menu / Tabs / Toast
- 你应该观察什么：
  - 同一个组件能有几种 variants？
  - small / medium / large 之间真正变了什么？
  - disabled / loading / hover / focus 的差异清不清楚？

### 看完你会得到什么
- 你会开始理解“设计不是画一个样子，而是定义一套状态系统”

---

## 4. MUI / Joy UI：建立成熟产品与设计系统的秩序感

![MUI](assets/mui.jpg)

![Joy UI](assets/joy-ui.png)

- MUI 官方：https://mui.com/material-ui/getting-started/
- Joy UI 官方：https://mui.com/joy-ui/getting-started/
- 为什么这一组要一起看：
  - MUI 代表“成熟工业级标准体系”
  - Joy UI 代表“同样系统化，但更现代、更柔和的视觉表达”
- 先看哪些：Button / Card / Chip / Dialog / Drawer / Autocomplete / Data Grid
- 你应该观察什么：
  - 同一个设计系统如何处理默认风格与可扩展性？
  - 为什么成熟系统看起来没有那么“惊艳”，但非常稳？

### 看完你会得到什么
- 你会更理解“为什么大厂产品都不花哨，但很耐用”

---

## 5. Magic UI / Aceternity UI：补视觉表现力

![Magic UI](assets/magic-ui.png)

![Aceternity UI](assets/aceternity-ui.png)

- Magic UI：https://magicui.design/docs/components
- Aceternity UI：https://ui.aceternity.com/
- 为什么最后看它们：它们不是用来建立基础规则的，而是用来补“吸引力”和“页面记忆点”的
- 先看哪些：Hero / Bento / Animated button / Spotlight / Borders / Backgrounds
- 你应该观察什么：
  - 哪些动效真的加分？
  - 哪些效果只适合营销页，不适合后台？
  - 什么叫“点缀一两个亮点”，而不是“全站都在发光”？

### 看完你会得到什么
- 你会开始区分 **产品 UI** 和 **展示 UI**

---

## 新手 7 天浏览计划

### Day 1
- shadcn/ui：Button / Input / Dialog / Tabs

### Day 2
- shadcn/ui：Table / Sidebar / Command / Card

### Day 3
- Mantine：AppShell / Stepper / Date / Notification

### Day 4
- Chakra UI：Button / Input / Drawer / Menu / Toast

### Day 5
- Joy UI / MUI：Card / Chip / Dialog / Autocomplete

### Day 6
- Magic UI / Aceternity UI：Hero / Bento / Animated components

### Day 7
- Material 3 / Apple HIG：回头看规范，建立“为什么”的理解

---

## 只记这 4 个判断标准

以后看任何组件，强迫自己问：
1. **它解决什么问题？**
2. **它有哪些状态？**
3. **它和旁边组件的关系清楚吗？**
4. **它属于产品型还是展示型？**

如果你能持续这样看，UI 理解会涨得很快。
