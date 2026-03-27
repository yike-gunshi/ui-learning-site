# Dialog 图鉴

> Dialog 是最能暴露设计成熟度的组件之一，因为它涉及“打断用户”这件事。

![弹窗图例](../assets/diagram-dialog-anatomy.svg)

## 1. Dialog 到底是什么

Dialog 的本质不是弹个框，而是：

- 暂时打断当前任务
- 让用户聚焦在一个决定上
- 强调风险 / 确认 / 关键补充信息

所以它应该谨慎使用。**不是所有内容都值得弹窗。**

---

## 2. 什么时候该用 Dialog，什么时候不该

### 适合用 Dialog
- 危险操作确认
- 需要立即回应的重要信息
- 短流程确认
- 小范围补充信息

### 更适合 Drawer / Sheet
- 信息很多，但不想完全切断上下文
- 需要一边看主页面一边编辑
- 移动端临时操作面板

### 更适合新页面
- 复杂表单
- 多步骤流程
- 需要保存草稿的大任务

### 更适合 Toast / Inline message
- 只需要短反馈，不需要用户停下来做决定

---

## 3. Dialog 结构里必须想清楚的 5 件事

1. **标题够不够直接**
2. **描述是否解释后果 / 风险 / 替代方案**
3. **主操作和次操作是否清楚**
4. **关闭路径是否自然**（Esc / Close / Cancel / 点击遮罩）
5. **尺寸是否与任务复杂度匹配**

---

## 4. 最常见的 Dialog 类型

| 类型 | 用途 | 风险 |
|---|---|---|
| Alert Dialog | 危险确认 | 文案不清会造成误删 |
| Modal Dialog | 聚焦一个任务 | 内容塞太多就会变笨重 |
| Drawer / Sheet | 侧滑补充操作 | 容易承载过多流程 |
| Popover | 轻量补充信息 / 操作 | 容量有限，不适合关键流程 |
| Tooltip | 瞬时提示 | 绝不能承载关键内容 |

---

## 5. Dialog 最常见的错误

- 什么事都弹窗
- 一个小弹窗里塞复杂长表单
- 主操作、次操作权重不清
- destructive 动作写得像普通确认
- 关闭逻辑混乱，用户不知道怎么退出
- tooltip / popover 被当成完整功能面板使用

---

## 6. 推荐怎么横向学习

| 系统 | 适合学什么 |
|---|---|
| Radix UI | 对话框的交互骨架与可访问性 |
| shadcn/ui | 现代产品化 dialog / sheet 形态 |
| Chakra UI | Dialog / Drawer 的状态与组织 |
| MUI | confirmation / form dialog / full-screen dialog |
| Ant Design | 业务产品里的 modal 模式 |
| Material Design 3 | 组件职责与规范表达 |

---

## 7. 推荐直达链接

### 核心必看
- [Radix UI Dialog](https://www.radix-ui.com/primitives/docs/components/dialog)
- [shadcn/ui Dialog](https://ui.shadcn.com/docs/components/radix/dialog)
- [Chakra UI Dialog](https://chakra-ui.com/docs/components/dialog)
- [MUI Dialog](https://mui.com/material-ui/react-dialog/)

### 扩展参考
- [shadcn/ui Sheet](https://ui.shadcn.com/docs/components/radix/sheet)
- [Mantine Modal](https://mantine.dev/core/modal/)
- [Ant Design Modal](https://ant.design/components/modal/)
- [Material Design 3 Dialogs](https://m3.material.io/components/dialogs)

---

## 8. 一个非常实用的判断问题

问自己：

**“这个任务值不值得让我强行停下来？”**

如果不值得，Dialog 可能就不是最好的选择。

---

## 9. Do / Don't

### Do
- 让标题直接说明决策内容
- 用描述解释后果与替代方案
- 用按钮层级明确主次
- 给危险动作更强提示
- 控制内容复杂度

### Don't
- 把复杂任务塞进小 modal
- 让用户只能点一个危险按钮才知道后果
- 用 tooltip 承担关键任务
- 过度打断本来流畅的流程

---

## 10. 学完 Dialog 之后你应该获得什么

- 能判断一个内容是否值得打断用户
- 能区分 dialog / drawer / page / toast / tooltip 的职责
- 能看出一个 overlay 是否“交互成熟”
- 能开始理解高级产品为什么这么重视确认、退出和恢复路径
