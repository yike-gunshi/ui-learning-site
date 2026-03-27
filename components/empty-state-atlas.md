# Empty State 图鉴

> 空状态不是“什么都没有”，而是系统在告诉用户：当前发生了什么、为什么会这样、你接下来可以做什么。

![空状态图例](../assets/diagram-empty-state.svg)

## 1. Empty State 的本质

空状态至少承担三个任务：

- 告诉用户 **当前为什么是空的**
- 告诉用户 **这不是系统坏了**
- 告诉用户 **下一步能做什么**

所以空状态既是解释层，也是引导层。

---

## 2. 常见的空状态类型

| 类型 | 场景 | 设计重点 |
|---|---|---|
| First-use empty | 第一次进入，还没有数据 | 强调“开始创建 / 导入 / 邀请” |
| Filtered empty | 筛选后无结果 | 强调“清除筛选 / 换关键词” |
| Search empty | 搜索无结果 | 强调“换词 / 检查拼写 / 创建新项” |
| Permission empty | 没权限看内容 | 强调“申请权限 / 联系管理员” |
| Error-like empty | 内容暂时加载失败但页面还在 | 强调“重试 / 查看状态 / 联系支持” |

---

## 3. 一个好的空状态通常包含什么

- 图标 / 插图（可选）
- 标题：当前是什么情况
- 描述：为什么空 / 有什么意义
- CTA：下一步动作
- 有时候还会附加文档链接、导入入口、示例数据

---

## 4. 空状态最常见的错误

- 只写“暂无数据”
- 不解释为空的原因
- 不给下一步动作
- 文案太长，像说明书
- 用过于夸张的插画，压过真正信息

---

## 5. 值得横向学习的系统

| 系统 | 适合看什么 |
|---|---|
| shadcn/ui Empty | 现代产品风的空状态基线 |
| Ant Design Empty | 业务系统中高频空状态模式 |
| Shopify Polaris | 运营、电商后台的引导式空状态 |
| Material Design 3 | 规范化的状态反馈思想 |
| Atlassian Design | SaaS 产品中的提示与引导语气 |

---

## 6. 推荐直达链接

- [shadcn/ui Empty](https://ui.shadcn.com/docs/components/radix/empty)
- [Ant Design Empty](https://ant.design/components/empty/)
- [Atlassian Design Empty State](https://atlassian.design/components/empty-state)
- [Shopify Polaris](https://polaris.shopify.com/)
- [Material Design 3](https://m3.material.io/components)

---

## 7. 一个很实用的判断标准

读完空状态后问自己：

1. 用户知道为什么这里是空的吗？
2. 用户知道这是不是异常吗？
3. 用户知道下一步该做什么吗？

如果三个问题里有两个答不上来，这个空状态就还不够好。

---

## 8. Do / Don't

### Do
- 解释当前状态
- 给明确下一步
- 根据场景调整文案
- 区分“第一次为空”和“筛选为空”

### Don't
- 所有空状态都复用一句话
- 只做可爱插画，不给行动引导
- 把错误态伪装成普通空状态

---

## 9. 学完 Empty State 之后你应该获得什么

- 能看出一个产品是否真正考虑了“无内容”场景
- 能区分 onboarding 空状态和筛选无结果空状态
- 能开始理解“状态文案”也是 UI 设计的一部分
