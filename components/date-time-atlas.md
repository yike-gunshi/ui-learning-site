# Date / Calendar / Time 图鉴

> 日期时间组件常常被低估，但它其实是最容易引发理解错误、业务错误和本地化问题的输入组件之一。

![日期时间图例](../assets/diagram-date-time.svg)

## 1. 日期时间组件为什么难

因为它不只是“选一天”，而是可能同时涉及：

- 日期
- 时间
- 日期区间
- 时间区间
- 时区
- 禁用日期
- 快捷范围
- 本地格式
- 业务规则（例如 T+1、工作日、结算周期）

---

## 2. 最常见的日期时间组件

| 组件 | 适合场景 |
|---|---|
| Calendar | 可视化选择某天 |
| Date Picker | 输入 + 弹层选日历 |
| Range Picker | 选择时间区间 |
| Time Picker | 精确时间选择 |
| DateTime Picker | 日期 + 时间一起选 |
| Preset ranges | 今天 / 本周 / 近 30 天 |

---

## 3. 最容易做错的地方

- 没有说明日期格式
- 范围选择起止关系不清楚
- 时区影响被忽略
- 业务限制（禁用日期、最小/最大日期）没有明示
- 快捷选项缺失，导致重复操作成本很高

---

## 4. 你看 Date / Time 组件时最该观察什么

### A. 输入方式
- 纯手输
- 手输 + 日历
- 日历为主
- 快捷范围 + 精细选择

### B. 业务约束
- 是否支持禁用日期
- 是否支持最小 / 最大范围
- 是否有默认快捷选项（Today / Last 7 days）

### C. 反馈
- 非法日期如何提示
- 日期区间是否清楚高亮
- 当前时区是否被说明

---

## 5. 值得横向学习的系统

| 系统 | 适合看什么 |
|---|---|
| shadcn/ui Date Picker / Calendar | 现代产品化日期选择 |
| Mantine Date Picker | 输入与日期选择结合 |
| MUI X Date Picker | 企业级复杂日期输入能力 |
| Ant Design DatePicker | 业务型产品常见能力 |
| Material Design 3 Date Pickers | 规范化日期选择思路 |
| Shopify Polaris Date Picker | 商业 / 运营场景时间范围 |

---

## 6. 推荐直达链接

- [shadcn/ui Date Picker](https://ui.shadcn.com/docs/components/radix/date-picker)
- [shadcn/ui Calendar](https://ui.shadcn.com/docs/components/radix/calendar)
- [Mantine Date Picker](https://mantine.dev/dates/date-picker/)
- [MUI X Date Picker](https://mui.com/x/react-date-pickers/date-picker/)
- [Ant Design DatePicker](https://ant.design/components/date-picker/)
- [Material Design 3 Date Pickers](https://m3.material.io/components/date-pickers/overview)
- [Shopify Polaris Date Picker](https://polaris.shopify.com/components/selection-and-input/date-picker)

---

## 7. 一个很重要的问题：你到底是在选“某一天”，还是在表达“一个业务时间范围”

这两类需求差别很大：

- 选某一天：会议、生日、截止日期
- 表达时间范围：报表、对账、运营分析、结算区间

后者通常更需要：
- 快捷时间范围
- 区间高亮
- 默认推荐值
- 与图表 / 表格联动

---

## 8. Do / Don't

### Do
- 明确日期格式
- 给出范围选择反馈
- 提供快捷时间范围
- 说明时区和业务限制

### Don't
- 假设所有人都理解默认格式
- 让用户反复点 60 次选日期区间
- 忽略本地化和时区问题
- 出错时只说“格式不正确”却不给示例

---

## 9. 学完 Date / Time 之后你应该获得什么

- 能意识到日期时间组件的复杂度远超普通输入框
- 能区分“选一个点”和“选一个区间”的设计差异
- 能在产品里更早识别这类高风险输入控件
