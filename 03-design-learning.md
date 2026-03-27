# 设计学习版：按组件横向建立 UI 理解

这份文档不是按“库”学，而是按 **组件类型** 学。这是最接近真正设计认知的方式，因为真实工作里你不是在设计某个库，而是在解决：
- 按钮怎么表达优先级
- 输入框怎么降低填写负担
- 对话框怎么建立明确决策
- 表格怎么承载密集信息

---

## 你要建立的 5 个核心维度

看任何组件，都从这 5 个维度观察：

1. **Purpose（用途）**：它到底解决什么问题？
2. **Hierarchy（层级）**：它是主角、配角还是背景？
3. **State（状态）**：hover / active / disabled / loading / selected / error 是否明确？
4. **Density（密度）**：信息是轻盈还是高密度？
5. **Tone（气质）**：它更偏产品感、企业感，还是展示感？

---

## 1. Button：最适合入门的组件

### 你要重点看什么
- 主按钮 vs 次按钮 vs 幽灵按钮
- 危险操作按钮怎么处理
- 带 icon 的按钮和纯文字按钮有什么差别
- loading / disabled 是否仍然清楚

### 推荐横向对比
- shadcn/ui Button
- Chakra UI Button
- Joy UI Button
- Material 3 Buttons

### 你会学到什么
- **优先级表达**：不是所有按钮都应该很抢眼
- **视觉重量**：填充色、边框、文字粗细、阴影都会影响“谁更重要”
- **风格差异**：
  - shadcn/ui：克制、现代、冷静
  - Chakra UI：学习友好、状态组织清晰
  - Joy UI：温和、精致、可塑性强
  - Material 3：规则完整、体系强

---

## 2. Input / Select / Form：理解“降低认知负担”

### 你要重点看什么
- 输入框高度、边框、占位文字如何避免吵闹
- label / help text / error message 怎么组成完整表单单元
- Select / Combobox / Search 是怎么区分职责的
- 焦点态（focus）是否明确但不过分刺眼

### 推荐横向对比
- shadcn/ui Input + Select + Form 相关组件
- Mantine Combobox / Date / Input 系列
- Chakra UI Input / Select
- Ant Design Form / DatePicker / Select

### 你会学到什么
- **表单不是单个输入框，而是一整套信息提示系统**
- **好的表单很少在视觉上“喊叫”**，而是通过结构降低思考成本
- **业务型产品** 往往更看重密度与效率，**展示型产品** 更看重气质与流畅感

---

## 3. Card：理解“信息分组”和“页面节奏”

### 你要重点看什么
- Card 是否真的需要边框/阴影
- 标题、描述、操作区、元信息如何组织
- 卡片之间的间距是否比卡片内部间距更大
- 一屏多个卡片时，节奏是否统一

### 推荐横向对比
- shadcn/ui Card
- Joy UI Card
- Material 3 Cards
- Shopify Polaris Card

### 你会学到什么
- Card 的本质不是“一个盒子”，而是 **把相关信息作为一个决策单元打包**
- 好的卡片设计，重点不在特效，而在 **层级和节奏**

---

## 4. Dialog / Drawer / Sheet：理解“打断”和“聚焦”

### 你要重点看什么
- 什么情况下用 Dialog，什么情况下用 Drawer / Sheet
- 标题、描述、主操作、次操作的关系清楚吗
- 关闭路径是否明确（Esc、右上角关闭、Cancel）
- 覆盖层和页面背景的对比是否足够

### 推荐横向对比
- shadcn/ui Dialog / Sheet
- Radix UI Dialog / Popover
- Chakra UI Dialog / Drawer
- MUI Dialog / Drawer

### 你会学到什么
- Overlay 类组件最能看出一个设计系统是否成熟
- 它考验的不只是“好不好看”，而是 **是否能让用户低成本做决定**

---

## 5. Tabs / Navigation / Sidebar：理解“信息架构”

### 你要重点看什么
- Tabs 适合平级切换还是流程导航
- Navigation 的选中态是否明确
- Sidebar 如何处理分组、层级和折叠
- active 项、hover 项、普通项的差别是否足够大

### 推荐横向对比
- shadcn/ui Tabs / Sidebar
- Atlassian Design Navigation / Page
- Material 3 Navigation 系列
- Ant Design Menu / Tabs

### 你会学到什么
- 导航不是装饰，而是 **产品结构的外显**
- 很多“高级感”，其实来自清晰的信息架构，而不是漂亮颜色

---

## 6. Table / Data Display：理解“高信息密度的秩序感”

### 你要重点看什么
- 标题栏、筛选、批量操作、分页如何协作
- 行高、列宽、对齐方式如何影响阅读效率
- hover / selected / empty / loading 状态是否明确
- 数据很多时，界面是否仍然稳

### 推荐横向对比
- Ant Design Table
- MUI Data Grid / Table
- Carbon Data Table
- Shopify Polaris Index Table

### 你会学到什么
- 复杂产品 UI 的核心能力不是“做一个美按钮”，而是 **把复杂信息组织得可读**
- 企业级设计的高级感，很多时候来自 **秩序和克制**

---

## 组件学习顺序建议

### 第一轮：基础认识
- Button
- Input
- Card
- Dialog

### 第二轮：结构理解
- Tabs
- Sidebar / Navigation
- Menu / Select / Combobox

### 第三轮：复杂产品能力
- Table
- Date Picker
- Form
- Notification / Toast / Empty State

---

## 推荐配对浏览方法

### 方法 1：一个组件看四个库
例子：Button
- shadcn/ui
- Chakra UI
- Joy UI
- Material 3

### 方法 2：一个页面拆成组件
随便找一个你喜欢的 SaaS 页面，拆成：
- 顶部导航
- 侧边栏
- 操作按钮
- 筛选区
- 数据表格
- 状态反馈

然后去这些库里分别找对应组件。

### 方法 3：每次只研究一个问题
比如今天只研究：
- 什么叫 primary button？
- 为什么这个 dialog 看起来更可信？
- 为什么这个 table 虽然密，但不乱？

这种方式比“刷很多截图”更有效。

---

## 最后：设计新手最容易犯的 4 个误区

1. **只看颜色，不看层级**
2. **只看一个静态样子，不看状态**
3. **把展示型页面的效果误用到产品后台**
4. **只记“好看”，不记“为什么这样设计”**

如果你能把“组件用途 + 状态 + 层级 + 密度”这套观察框架养成习惯，UI 理解会越来越稳。
