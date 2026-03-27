# Table 图鉴

> 真正复杂的产品 UI，往往不是输在 Button，而是输在 Table、List、Filters、Empty State 这些高密度区域。

![表格图例](../assets/diagram-table-states.svg)

## 1. Table 的本质

表格的目标不是“把数据排成网格”，而是：

- 让用户快速扫描
- 让用户比较差异
- 让用户筛选 / 排序 / 选择 / 批量操作
- 让用户在高信息密度下仍然不迷失

所以 Table 是 **信息架构能力** 的考试题。

---

## 2. 什么时候该用 Table，什么时候不该

### 适合 Table
- 字段稳定
- 需要横向比较
- 需要排序 / 过滤 / 选择 / 批量处理
- 数据量较大

### 更适合 List / Cards
- 字段差异很大
- 内容更偏叙事或媒体展示
- 移动端优先
- 重点不是比较，而是浏览

---

## 3. 一个成熟 Table 页面通常有哪些区块

- Page title / table title
- Search
- Filters
- Sort
- Row selection
- Bulk actions
- Table body
- Empty state
- Loading state
- Pagination / infinite scroll
- Row actions

不要只看表格 body，要看整套页面结构。

---

## 4. Table 最该观察的 5 件事

### A. 可扫描性
- 列顺序是否合理
- 文本是否对齐清楚
- 重要列是否足够靠前

### B. 状态
- selected
- hover
- sorted
- empty
- loading
- error

### C. 操作节奏
- 搜索、筛选、排序是否互相打架
- 批量操作是否清楚
- 行级操作是否不会误触

### D. 密度
- 行高是否适合该场景
- 字体和间距是否支持快速浏览
- 是否在清晰和效率之间找到平衡

### E. 响应式策略
- 窄屏时如何降级
- 是否切换成卡片 / list / 详情展开

---

## 5. Table 最常见的错误

- 把所有列都做成一样重要
- 数据一多就彻底乱掉
- 空状态只写“暂无数据”
- 只做默认态，不做 loading / empty / selected
- 搜索、筛选、导出、批量操作挤在一起没有主次
- 移动端直接硬塞完整表格

---

## 6. 推荐怎么横向学习

| 系统 | 适合学什么 |
|---|---|
| shadcn/ui Table / Data Table | 现代产品表格骨架 + TanStack 组合方式 |
| Ant Design Table | 复杂业务表格能力最强之一 |
| MUI Table / Data Grid | 标准化工业级数据展示 |
| Carbon Data Table | 企业级信息秩序 |
| Shopify Polaris | 电商 / 运营后台列表体验 |
| Material Design 3 | 数据展示的规则参考 |

---

## 7. 推荐直达链接

### 核心必看
- [shadcn/ui Table](https://ui.shadcn.com/docs/components/radix/table)
- [shadcn/ui Data Table](https://ui.shadcn.com/docs/components/radix/data-table)
- [Ant Design Table](https://ant.design/components/table/)
- [MUI Table](https://mui.com/material-ui/react-table/)

### 扩展参考
- [MUI Data Grid](https://mui.com/x/react-data-grid/)
- [Carbon Design System Data Table](https://carbondesignsystem.com/components/data-table/overview/)
- [Shopify Polaris](https://polaris.shopify.com/)
- [Material Design 3 Data tables](https://m3.material.io/components/data-tables/overview)

---

## 8. 一个很重要的能力：空状态设计

表格空状态不能只说：
- 暂无数据

更好的空状态应该包含：
- 为什么为空
- 现在可以做什么
- 有没有推荐下一步

例如：
- “还没有发票。创建第一张发票开始收款。”
- “没有符合筛选条件的结果。清除筛选重新查看。”

---

## 9. Do / Don't

### Do
- 把重要列放前面
- 给搜索、筛选、排序明确结构
- 做好 empty / loading / selected / bulk actions
- 根据密度调整行高与列宽

### Don't
- 所有列都居中
- 什么都放进表格
- 空状态没有下一步
- 移动端照搬桌面表格

---

## 10. 学完 Table 之后你应该获得什么

- 能看懂高密度业务产品为什么需要秩序感
- 能判断一个表格页面是不是可扫描、可比较、可操作
- 能意识到复杂产品 UI 的难点常常在数据展示，而不在按钮样式
- 能开始区分 table / list / card / dashboard block 的适用边界
