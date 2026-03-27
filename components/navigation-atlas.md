# Navigation / Sidebar / Tabs 图鉴

> 导航系统决定用户是否迷路。很多“产品感”强的界面，本质上是结构感强，而不是颜色更高级。

![导航图例](../assets/diagram-navigation-layout.svg)

## 1. 导航在 UI 里的作用

导航不是装饰，而是回答三件事：

- 我现在在哪
- 我能去哪
- 当前这一层和下一层是什么关系

如果这三件事不清楚，用户就算看到再漂亮的组件也会迷路。

---

## 2. 最常见的导航层级

| 组件 | 典型职责 |
|---|---|
| Top Navigation | 全局入口 / 产品级切换 |
| Sidebar | 一级信息架构 / 模块导航 |
| Tabs | 当前页面内部的平级切换 |
| Breadcrumb | 告诉你当前位置 |
| Drawer | 小屏下的临时导航或操作面板 |
| Stepper | 流程型导航 |
| Pagination | 长列表分页导航 |

---

## 3. Tabs 最容易做错的地方

- 用 tabs 承载过深结构
- 选中态不清楚
- tabs 太多，变成次级导航灾难
- 页面切换后没有上下文感

### 一个简单判断
Tabs 更适合 **平级内容切换**，不适合深层信息架构。

---

## 4. Sidebar 最容易做错的地方

- 层级太多但视觉上没有分组
- active item 不够明确
- 图标很多但文字关系不清楚
- 收起后完全失去可理解性

---

## 5. 值得横向学习的系统

| 系统 | 适合看什么 |
|---|---|
| shadcn/ui Sidebar / Tabs | 现代产品默认导航风格 |
| Radix UI Tabs | tabs 的骨架与交互 |
| Mantine AppShell / Tabs | 页面骨架和布局组织 |
| MUI Tabs / Drawer | 标准化导航模式 |
| Ant Design Tabs / Menu | 复杂后台导航结构 |
| Atlassian Design Page / Side Navigation | SaaS 级信息架构 |
| Apple HIG Navigation & Search | 平台级导航克制感 |
| Material Design 3 Navigation Drawer / Tabs | 规范化导航表达 |

---

## 6. 推荐直达链接

- [shadcn/ui Sidebar](https://ui.shadcn.com/docs/components/radix/sidebar)
- [shadcn/ui Tabs](https://ui.shadcn.com/docs/components/radix/tabs)
- [Radix UI Tabs](https://www.radix-ui.com/primitives/docs/components/tabs)
- [Mantine AppShell](https://mantine.dev/core/app-shell/)
- [Mantine Tabs](https://mantine.dev/core/tabs/)
- [MUI Tabs](https://mui.com/material-ui/react-tabs/)
- [MUI Drawer](https://mui.com/material-ui/react-drawer/)
- [Ant Design Tabs](https://ant.design/components/tabs/)
- [Atlassian Design Page](https://atlassian.design/components/page)
- [Atlassian Design Side Navigation](https://atlassian.design/components/side-navigation)
- [Apple HIG Navigation & Search](https://developer.apple.com/design/human-interface-guidelines/navigation-and-search)
- [Material Design 3 Tabs](https://m3.material.io/components/tabs/overview)
- [Material Design 3 Navigation Drawer](https://m3.material.io/components/navigation-drawer/overview)

---

## 7. 一个很重要的能力：分层

看一个产品时，试着把导航拆成：

- 一级：整个产品 / 工作区 / 模块
- 二级：当前模块下的页面
- 三级：当前页面内平级切换（tabs / filters / views）

如果你能快速拆出来，说明它结构清楚；拆不出来，多半就是信息架构混乱。

---

## 8. Do / Don't

### Do
- 用导航告诉用户当前位置
- 保持 active 状态明显
- 用 tabs 做平级切换
- 用 sidebar 承担模块级导航

### Don't
- 让 tabs 承载过深层级
- 让 sidebar 塞满没有分组的项目
- 只做图标导航却不提供语义支持

---

## 9. 学完 Navigation 之后你应该获得什么

- 能判断一个产品为什么“看起来清楚”
- 能分辨 top nav / sidebar / tabs / breadcrumb 各自职责
- 能开始理解“结构感”是 UI 高级感的重要来源
