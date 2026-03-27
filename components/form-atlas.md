# Form 图鉴

> 表单不是“很多输入框排在一起”，而是一套帮助用户低负担表达信息的系统。

![表单图例](../assets/diagram-form-anatomy.svg)

## 1. Form 的本质

表单要解决的不是“收集字段”，而是：

- 让用户知道要填什么
- 让用户尽量少犯错
- 让用户出错时能快速恢复
- 让用户完成任务，而不是被表单拖住

所以一个好的表单，是 **信息设计 + 交互设计 + 反馈设计** 的组合。

---

## 2. 一个成熟表单单元应该包含什么

- Label
- Input / Select / Checkbox 等输入控件
- Help text / Description
- Validation / Error
- Focus state
- Clear next step

如果只有输入框和 placeholder，这通常不够。

---

## 3. 最常见的输入组件家族

| 组件 | 用途 | 最容易做错的地方 |
|---|---|---|
| Text Input | 自由文本 | 只用 placeholder，不给 label |
| Textarea | 长文本 | 高度过小，阅读压力大 |
| Select | 从有限选项中选一个 | 选项太多却没有搜索 |
| Combobox | 搜索 + 选择 | 和 Select 混用，语义不清 |
| Checkbox | 多选 / 开关某个项 | 把互斥选择做成 checkbox |
| Radio | 单选 | 选项太多时依然硬塞成 radio |
| Switch | 立即生效的开关 | 用它做“提交动作” |
| Date Picker | 日期时间输入 | 交互复杂但错误提示不足 |
| Search / Command | 查找 / 执行命令 | 和普通输入框混在一起 |

---

## 4. 你看表单时最该观察什么

### A. 文案清不清楚
- label 是否明确
- help text 是否提前减少疑问
- error 是否告诉你哪里错、怎么改

### B. 布局有没有减负
- 字段是否按逻辑分组
- 一行几个输入是否真的必要
- 间距是否让扫描路径自然

### C. 反馈是否及时
- 焦点态是否清楚
- 校验何时触发
- 成功 / 错误有没有明确语气

---

## 5. 表单最常见的错误

- 只放 placeholder，不放 label
- 一次性扔给用户太多字段
- 错误提示太晚，而且模糊
- 说明文案缺失，用户只能猜
- 选项过多但没有搜索、分组或推荐值

---

## 6. 推荐怎么横向学习

| 系统 | 适合看什么 | 原因 |
|---|---|---|
| shadcn/ui | Form / Field / Input / Select / Checkbox | 看现代产品表单默认长相 |
| Mantine | Input / Input.Wrapper / TextInput / Combobox | 看输入封装与说明信息组织 |
| Chakra UI | Input / Select / Field 相关组件 | 看状态、可访问性和变体 |
| Ant Design | Form / Select / DatePicker | 看复杂业务表单怎么搭 |
| Material Design 3 | Text fields / Search / Date pickers | 看规范与用途说明 |

---

## 7. 推荐直达链接

### 核心必看
- [shadcn/ui Forms](https://ui.shadcn.com/docs/forms)
- [shadcn/ui Input](https://ui.shadcn.com/docs/components/radix/input)
- [Mantine Input](https://mantine.dev/core/input/)
- [Mantine TextInput](https://mantine.dev/core/text-input/)
- [Chakra UI Input](https://chakra-ui.com/docs/components/input)
- [Ant Design Form](https://ant.design/components/form/)

### 扩展参考
- [Material Design 3 Text fields](https://m3.material.io/components/text-fields)
- [Material Design 3 Search](https://m3.material.io/components/search)
- [HeroUI Input](https://heroui.com/docs/components/input)

---

## 8. 一个高价值问题：什么时候该校验

### 立即校验
适合：格式错误很明确的字段
- 邮箱
- 密码规则
- URL

### 失焦校验（on blur）
适合：用户输入过程中不想被频繁打断的字段
- 姓名
- 标题
- 简短描述

### 提交后统一校验
适合：多字段之间互相依赖的复杂表单
- 地址
- 业务配置
- 多步流程表单

重点不是哪种绝对正确，而是 **别让用户在还没输入完时就被疯狂报错**。

---

## 9. Do / Don't

### Do
- 给输入项明确 label
- 用 description 提前减少疑问
- 用 error 提供具体可行动反馈
- 按逻辑分组字段
- 让焦点态可见

### Don't
- 只靠 placeholder 解释字段
- 把长表单一次性丢给用户
- 用 switch 承担提交动作
- 错误提示只写“输入有误”

---

## 10. 学完 Form 之后你应该获得什么

- 能判断一个表单是不是在“帮用户”
- 能分清 input / select / combobox / search / switch 的职责
- 能开始意识到 validation 和 help text 也是设计的一部分
- 能识别业务表单为何常常更强调结构与反馈，而不是视觉花样
