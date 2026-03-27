# Feedback 图鉴（Toast / Alert / Skeleton / Notification）

> 一个成熟产品不是只会显示内容，它还必须会“说话”：成功时怎么说、出错时怎么说、加载时怎么说、没有结果时怎么说。

![反馈状态图例](../assets/diagram-feedback-states.svg)

## 1. Feedback 的本质

反馈组件的任务是降低不确定性：

- 告诉用户系统正在发生什么
- 告诉用户操作是否成功
- 告诉用户出了什么问题
- 告诉用户下一步怎么恢复

所以反馈系统本质上是在建立 **信任感**。

---

## 2. 最常见的反馈组件

| 组件 | 适合场景 | 不适合场景 |
|---|---|---|
| Toast / Snackbar | 短反馈、轻确认 | 长说明、复杂错误 |
| Alert / Inline Message | 页面内重要反馈 | 一闪而过的短成功提示 |
| Notification | 更完整的系统通知 | 替代页面内状态提示 |
| Skeleton | 预加载、布局占位 | 长时间无上下文等待 |
| Spinner / Loader | 很短加载 | 长时间等待且无其他说明 |
| Empty State | 无内容状态 | 系统错误 |
| Result / Error State | 完整成功/失败页面 | 高频小反馈 |

---

## 3. Toast 最容易做错的地方

- 把所有错误都塞进 toast
- toast 文案太长
- 没有 undo / retry 等可行动作
- 连续弹太多，用户疲劳

### 简单原则
Toast 最适合“短、轻、可扫一眼”的反馈。

---

## 4. Skeleton 最容易做错的地方

- 做成与真实布局毫无关系的灰条
- 等太久却不给额外反馈
- 在本来可以秒开的场景过度使用 skeleton

Skeleton 的意义是：
**让等待更可预测，而不是只是更好看。**

---

## 5. 值得横向学习的系统

| 系统 | 适合看什么 |
|---|---|
| shadcn/ui Toast / Sonner / Skeleton | 现代产品反馈基础形态 |
| Chakra UI Toast / Skeleton | 状态和 API 组织清楚 |
| Mantine Notification / Skeleton | 中高完成度反馈体系 |
| Ant Design Alert / Notification / Skeleton | 业务产品反馈密度 |
| MUI Snackbar / Alert / Skeleton | 标准化反馈模式 |
| Radix UI Toast | 更底层的反馈交互骨架 |
| Apple HIG Status | 平台级状态表达思路 |
| Material Design 3 Snackbar | 规范化反馈语气 |
| Atlassian Inline Message | SaaS 场景中的页面内反馈 |

---

## 6. 推荐直达链接

- [shadcn/ui Toast](https://ui.shadcn.com/docs/components/radix/toast)
- [shadcn/ui Sonner](https://ui.shadcn.com/docs/components/radix/sonner)
- [shadcn/ui Skeleton](https://ui.shadcn.com/docs/components/radix/skeleton)
- [Chakra UI Toast](https://chakra-ui.com/docs/components/toast)
- [Chakra UI Skeleton](https://chakra-ui.com/docs/components/skeleton)
- [Mantine Notification](https://mantine.dev/core/notification/)
- [Mantine Skeleton](https://mantine.dev/core/skeleton/)
- [Ant Design Alert](https://ant.design/components/alert/)
- [Ant Design Notification](https://ant.design/components/notification/)
- [Ant Design Skeleton](https://ant.design/components/skeleton/)
- [MUI Snackbar](https://mui.com/material-ui/react-snackbar/)
- [MUI Alert](https://mui.com/material-ui/react-alert/)
- [MUI Skeleton](https://mui.com/material-ui/react-skeleton/)
- [Radix UI Toast](https://www.radix-ui.com/primitives/docs/components/toast)
- [Apple HIG Status](https://developer.apple.com/design/human-interface-guidelines/status)
- [Material Design 3 Snackbar](https://m3.material.io/components/snackbar)
- [Atlassian Inline Message](https://atlassian.design/components/inline-message)

---

## 7. 一个非常实用的判断标准

问自己：

- 这是短反馈，还是重要反馈？
- 用户需要立即恢复吗？
- 用户需要再次查看这个反馈吗？

如果需要长时间可见和可恢复，往往应该用 inline alert / result / page state，而不是 toast。

---

## 8. Do / Don't

### Do
- 短反馈用 toast
- 重要反馈用 inline alert / notification
- 长等待用 skeleton + 进度说明
- 出错时给 retry / undo / next step

### Don't
- 所有反馈都做成 toast
- 错误信息只说失败，不说怎么办
- skeleton 和真实布局完全不一致
- 连续弹十几个通知

---

## 9. 学完 Feedback 之后你应该获得什么

- 能区分 toast / alert / notification / skeleton / empty / result 的职责
- 能开始理解“系统如何说话”是 UI 设计的重要部分
- 能判断一个产品为什么让人安心，或者为什么让人焦虑
