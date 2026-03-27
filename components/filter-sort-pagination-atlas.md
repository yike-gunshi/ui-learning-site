# Filter / Sort / Pagination 图鉴

> 复杂列表页真正难的，不是表格样式，而是控制栏：搜索、筛选、排序、分页、批量操作怎么一起工作。

![控制栏图例](../assets/diagram-filter-bar.svg)

## 1. 先分清几个角色

| 组件 | 职责 |
|---|---|
| Search | 找到目标内容 |
| Filter | 缩小结果集合 |
| Sort | 调整结果顺序 |
| Pagination | 分批浏览大量内容 |
| Bulk actions | 对选中结果批量处理 |

这些能力经常出现在一起，但不要混成一团。

---

## 2. Filter 最容易做错的地方

- 筛选项过多但没有分组
- 把“搜索”也塞进筛选器里
- 选中后页面没有明确反馈
- 应用筛选后没有快速清除路径

### 好的 filter 应该做到
- 用户知道当前筛选条件有哪些
- 用户能快速移除单个条件或全部清除
- 筛选条件命名接近业务语言

---

## 3. Sort 最容易做错的地方

- 默认排序不符合用户任务
- 排序名称含糊（比如“推荐”到底是什么意思）
- 用户看不出当前是否已经排序

### 一个简单原则
Sort 负责“顺序”，Filter 负责“范围”，不要互相替代。

---

## 4. Pagination 最容易做错的地方

- 分页器太弱，用户不知道自己在哪一页
- 结果总数、每页数量、当前范围不清楚
- 移动端分页过于复杂
- 列表非常适合 infinite scroll 却硬做分页，或者反过来

---

## 5. 什么时候用 Pagination，什么时候用 Infinite Scroll

### 用 Pagination
- 后台工具
- 需要明确页面边界
- 需要定位到某一页
- 需要批量处理和结果总量感知

### 用 Infinite Scroll
- 内容流、信息流、探索型浏览
- 用户更关注持续浏览，而不是精确定位页码

后台产品通常更偏 Pagination。

---

## 6. 值得横向学习的系统

| 系统 | 适合看什么 |
|---|---|
| shadcn/ui Pagination / Data Table | 现代产品控制栏骨架 |
| Ant Design Table / Pagination | 复杂业务列表能力 |
| MUI Pagination / Table | 工业级标准模式 |
| Mantine Pagination | 轻量而清楚的分页体验 |
| Shopify Polaris | 商业后台的筛选与索引列表 |
| Atlassian Design Pagination | SaaS 产品分页结构 |

---

## 7. 推荐直达链接

- [shadcn/ui Pagination](https://ui.shadcn.com/docs/components/radix/pagination)
- [shadcn/ui Data Table](https://ui.shadcn.com/docs/components/radix/data-table)
- [Mantine Pagination](https://mantine.dev/core/pagination/)
- [MUI Pagination](https://mui.com/material-ui/react-pagination/)
- [Ant Design Pagination](https://ant.design/components/pagination/)
- [Ant Design Table](https://ant.design/components/table/)
- [Atlassian Design Pagination](https://atlassian.design/components/pagination)
- [Shopify Polaris](https://polaris.shopify.com/)

---

## 8. 一个实用判断标准

看一个列表页时问：

1. 我能快速缩小范围吗？
2. 我能看出当前排序逻辑吗？
3. 我知道自己现在浏览到哪里了吗？
4. 我能快速恢复到“全量视图”吗？

如果答不上来，这个控制栏通常还不够成熟。

---

## 9. Do / Don't

### Do
- 把 Search / Filter / Sort / Pagination 分角色组织
- 保持当前条件可见
- 提供 clear all / reset
- 用分页强化定位感和总量感

### Don't
- 所有控制入口混成一个下拉
- 筛选后不提示当前条件
- 排序逻辑含糊不清
- 强交互后台盲目用 infinite scroll

---

## 10. 学完这一章之后你应该获得什么

- 能分辨复杂列表页为何“顺手”或“很乱”
- 能看懂 search / filter / sort / pagination 的边界
- 能开始理解产品效率感很大部分来自控制栏设计
