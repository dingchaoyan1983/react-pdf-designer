## ADDED Requirements

### Requirement: 变量占位符语法

数据绑定系统 SHALL 支持 `{{path.to.field}}` 语法引用数据中的字段。

#### Scenario: 简单变量解析
- **WHEN** 模板中包含 `{{name}}`
- **THEN** 渲染时从数据中取 `data.name` 替换

#### Scenario: 嵌套路径解析
- **WHEN** 模板中包含 `{{customer.address.city}}`
- **THEN** 渲染时从数据中取 `data.customer.address.city` 替换

#### Scenario: 数组下标访问
- **WHEN** 模板中包含 `{{items[0].name}}`
- **THEN** 渲染时从数据数组的第一项取 name

### Requirement: 表达式运算

数据绑定系统 SHALL 支持在 `{{}}` 中执行基础表达式运算，包括算术运算（+ - * / %）和比较运算。

#### Scenario: 算术运算
- **WHEN** 模板中包含 `{{price * quantity}}`
- **THEN** SHALL 计算 price 和 quantity 的乘积并输出

#### Scenario: 混合变量与字面量
- **WHEN** 模板中包含 `{{total * 1.13}}`
- **THEN** SHALL 支持变量与数字字面量的混合运算

#### Scenario: 条件表达式
- **WHEN** 模板中包含 `{{score >= 60}}`
- **THEN** SHALL 输出 true/false

### Requirement: 默认值回退

系统 SHALL 支持在变量不存在时使用默认值。

#### Scenario: 缺失字段使用默认值
- **WHEN** 数据中 `{{title}}` 路径不存在，但模板配置了 defaultValue: "未命名"
- **THEN** 渲染结果使用 "未命名"

### Requirement: 循环语法

系统 SHALL 支持 `{{#each array}}...{{/each}}` 循环语法。

#### Scenario: #each 循环
- **WHEN** 模板包含 `{{#each items}}项目: {{name}}{{/each}}`
- **THEN** SHALL 为 items 数组中每一项渲染一次块内内容

#### Scenario: 循环内上下文变量
- **WHEN** 在 `{{#each}}` 块内使用 `{{this}}`
- **THEN** SHALL 引用当前迭代项

#### Scenario: 空数组处理
- **WHEN** `{{#each items}}` 中 items 为空数组
- **THEN** SHALL 不输出任何内容

### Requirement: 条件语法

系统 SHALL 支持 `{{#if condition}}...{{/if}}` 条件语法。

#### Scenario: #if 为真渲染
- **WHEN** `{{#if showHeader}}` 条件为真
- **THEN** SHALL 渲染块内内容

#### Scenario: #if 为假跳过
- **WHEN** `{{#if showHeader}}` 条件为假
- **THEN** SHALL 跳过块内内容

#### Scenario: #if 嵌套
- **WHEN** `{{#if a}}{{#if b}}...{{/if}}{{/if}}`
- **THEN** SHALL 支持条件嵌套

### Requirement: 格式化函数

系统 SHALL 支持通过 `{{value | formatter}}` 语法对输出值进行格式化。

#### Scenario: 日期格式化
- **WHEN** 模板包含 `{{date | date:YYYY-MM-DD}}`
- **THEN** SHALL 将日期值格式化为指定格式

#### Scenario: 数字格式化
- **WHEN** 模板包含 `{{price | number:2}}`
- **THEN** SHALL 将数值格式化为指定位数小数

#### Scenario: 自定义格式化函数
- **WHEN** 用户注册了自定义格式化函数
- **THEN** SHALL 可在模板中使用 `{{value | customFormatter}}`
