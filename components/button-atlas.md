# Button 图鉴

> 按钮是 UI 学习最好的起点，因为它同时涉及：层级、状态、语气、危险操作、反馈。

![按钮图例](../assets/diagram-button-variants.svg)

## 1. Button 到底解决什么问题

按钮的本质不是“一个可点击的矩形”，而是：

- 告诉用户 **这里可以行动**
- 告诉用户 **哪个行动最重要**
- 告诉用户 **这个行动有多危险 / 多确定 / 多轻量**

所以按钮设计的核心不是颜色，而是 **优先级表达**。

---

## 2. 最常见的 Button 变体

| 变体 | 典型用途 | 常见特征 | 什么时候用 |
|---|---|---|---|
| Primary | 主行动 | 实色 / 最重 | 一个区域最重要的操作 |
| Secondary | 次行动 | 边框或较弱底色 | 与主行动并列但优先级更低 |
| Ghost / Text | 轻量操作 | 几乎无底色 | 工具栏、辅助操作、次级跳转 |
| Destructive | 危险操作 | 红色 / 警示语气 | 删除、清空、永久移除 |
| Icon Button | 高频紧凑操作 | 只有图标 | 需要空间效率，但要保证可识别 |
| Split Button | 主动作 + 次选项 | 主按钮 + 下拉 | 导出、分享、批量动作 |

---

## 3. 你看 Button 时真正应该观察什么

### A. 层级
- 一个区域里是不是只有一个真正的 primary
- secondary 是否真的退让了
- destructive 是否有额外风险感

### B. 状态
- hover
- focus
- active
- disabled
- loading
- icon only

### C. 语气
- 它是“鼓励去做”
- “我给你另一个选择”
- 还是“你确定要承担风险吗”

---

## 4. Button 最常见的错误

- 一个操作区放 2~3 个 primary
- 用颜色堆优先级，导致页面很吵
- icon button 没有可理解语义
- destructive 看起来和普通按钮差不多
- loading 态只有转圈，没有告诉用户正在做什么

---

## 5. 不同设计系统里，Button 可以怎么学

| 系统 | 适合学什么 | 你该重点看 |
|---|---|---|
| shadcn/ui | 现代产品默认按钮长相 | default / secondary / outline / ghost / destructive |
| Chakra UI | 变体、尺寸、状态组织 | variant / size / loading / disabled |
| Joy UI | 更柔和、更现代的 token 化表达 | solid / soft / outlined / plain |
| Material Design 3 | 规范化的按钮角色 | filled / tonal / outlined / text |
| MUI | 工业级产品按钮体系 | text / contained / outlined + icon / loading |
| Mantine | 实战型按钮状态与组合 | loading、group、left/right section |
| Ant Design | 业务产品常用按钮模式 | primary / default / dashed / text / link / danger |

---

## 6. 推荐直达链接

### 核心必看
- [shadcn/ui Button](https://ui.shadcn.com/docs/components/button)
- [Chakra UI Button](https://chakra-ui.com/docs/components/button)
- [Joy UI Button](https://mui.com/joy-ui/react-button/)
- [Material Design 3 Buttons](https://m3.material.io/components/buttons/overview)

### 扩展参考
- [MUI Button](https://mui.com/material-ui/react-button/)
- [Mantine Button](https://mantine.dev/core/button/)
- [Ant Design Button](https://ant.design/components/button/)

---

## 7. 一个实战观察方法

找同一个场景：

**“删除项目 / 保存草稿 / 发布 / 返回”**

然后分别看 4 套系统怎么做：
- 谁是 primary
- 谁是 secondary
- 谁是 destructive
- loading 如何表现
- 按钮之间的视觉重量怎么分布

这是最快建立“按钮层级感”的方法。

---

## 8. Do / Don't

### Do
- 一个区块只有一个主行动
- 用按钮重量区分优先级
- 给危险操作明确语义
- 给 loading 足够反馈

### Don't
- 所有按钮都做成亮色
- 只靠颜色区别所有语义
- 把链接、按钮、标签混成一种东西
- icon-only 按钮不加说明

---

## 9. 学完 Button 之后你应该获得什么

- 能看出一个页面谁是主行动
- 能理解次行动为什么要“退让”
- 能分辨危险按钮、轻量按钮、工具型按钮
- 能开始判断一个产品是否“按钮层级混乱”
