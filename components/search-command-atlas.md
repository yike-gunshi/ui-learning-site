# Search / Command 图鉴

> 搜索与命令面板，是很多成熟产品从“能用”进化到“顺手”的关键一步。

![Command 图例](../assets/diagram-command-palette.svg)

## 1. Search 和 Command 的区别

很多人把它们都看成“一个输入框”，其实职责不一样：

| 类型 | 本质 | 典型用途 |
|---|---|---|
| Search | 帮你找到内容 | 搜文档、搜项目、搜成员 |
| Filter | 帮你缩小当前结果集 | 列表筛选、状态筛选 |
| Select / Combobox | 帮你从选项里选择 | 选成员、选标签、选城市 |
| Command Palette | 帮你搜索 + 跳转 + 执行动作 | 打开页面、运行命令、切换上下文 |

Command 比 Search 更强，因为它不只“找”，还会“带你去做”。

---

## 2. Command Palette 最值得学的地方

- 统一入口：搜索、跳转、执行动作合一
- 键盘优先：给高频用户效率通道
- 上下文切换更快：不用来回点导航
- 结果分类明确：页面、项目、动作、最近记录可以分组

---

## 3. 最常见的设计错误

- 把 search、filter、select、command 全混成一类
- 搜索结果没有分组，用户看不懂自己在选什么
- 命令面板里只能搜页面，不能做动作
- 只有鼠标能用，没有键盘体验
- 输入框 placeholder 太模糊，不知道能搜什么

---

## 4. 你观察 Search / Command 时该看什么

### A. 入口设计
- 有没有清楚的快捷键提示
- 有没有固定入口
- 占位文案是否说明能力范围

### B. 结果设计
- 是否分组：Pages / Projects / Actions / People
- 是否有最近搜索或最近操作
- 是否有空结果反馈

### C. 交互设计
- 键盘上下移动是否顺畅
- Enter / Esc / Tab 是否自然
- 是否支持模糊匹配和别名

---

## 5. 值得横向学习的系统

| 系统 | 适合看什么 |
|---|---|
| shadcn/ui Command | 现代产品里的 command palette 起点 |
| Radix UI / primitives 思路 | 组合式命令面板交互 |
| HeroUI | 搜索与组合式列表的完成度 |
| Atlassian Design | 大型 SaaS 的导航与搜索结构 |
| Material Design 3 Search | 更规范化的搜索交互参考 |

---

## 6. 推荐直达链接

- [shadcn/ui Command](https://ui.shadcn.com/docs/components/radix/command)
- [HeroUI Components](https://heroui.com/docs/react/components)
- [Atlassian Design Side Navigation](https://atlassian.design/components/side-navigation)
- [Material Design 3 Search](https://m3.material.io/components/search)
- [shadcn/ui Input](https://ui.shadcn.com/docs/components/radix/input)

---

## 7. Search / Command 的一个高级判断

问自己：

**“用户是在找内容，还是在找动作？”**

- 如果主要在找内容，用 search
- 如果主要在找操作或页面跳转，用 command
- 如果主要在缩小结果，用 filter

很多糟糕体验，都是因为这三者职责没分清。

---

## 8. Do / Don't

### Do
- 明确输入框能力边界
- 给结果分组
- 支持键盘操作
- 空结果时给替代路径

### Don't
- 用一个框承担所有语义却不解释
- 结果全混在一起
- 只有视觉好看，没有效率提升

---

## 9. 学完 Search / Command 之后你应该获得什么

- 能分清 search、filter、select、command 的职责
- 能看出一个产品是否真的在为高频用户优化效率
- 能理解 command palette 为什么常常是高级产品的标志之一
