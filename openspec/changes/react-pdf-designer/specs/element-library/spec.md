## ADDED Requirements

### Requirement: Text 元素 — 绝对定位模式（header/footer）

Text 元素在 header/footer band 中作为 AbsoluteElement，使用 layout.x/y 定位。

#### Scenario: 创建绝对定位 Text
- **WHEN** 用户拖拽 Text 到 header band
- **THEN** 新元素 SHALL 是 AbsoluteElement，包含 layout 坐标（相对于 band）
- **THEN** 默认内容 "文本"，默认字号 12

#### Scenario: 绝对定位 Text 样式
- **WHEN** 用户设置 style
- **THEN** 支持 fontSize、fontFamily、color、fontWeight、textAlign

### Requirement: Text 元素 — 流式模式（content）

Text 元素在 content band 中作为 FlowElement，不包含 x/y。

#### Scenario: 创建流式 Text
- **WHEN** 用户拖拽 Text 到 content band
- **THEN** 新元素 SHALL 是 FlowElement，不包含 layout.x/y
- **THEN** 默认包含 width（100%）、overflow（'clip'）

#### Scenario: 流式 Text overflow expand
- **WHEN** content band 内 Text 的 overflow 设为 'expand'
- **THEN** 渲染时按内容实际高度撑开

### Requirement: Image 元素 — 通用定位模式

Image 元素 SHALL 支持 `mode` 属性，值为 `'absolute'` 或 `'flow'`。mode 决定 Image 使用 layout 坐标还是流式排列。

#### Scenario: 默认 mode 为 absolute
- **WHEN** 用户拖拽 Image 到任何 band
- **THEN** 新元素 SHALL 默认 mode 为 'absolute'
- **THEN** 新元素 SHALL 包含 layout（x/y/width/height）、style、data

#### Scenario: absolute 模式渲染
- **WHEN** Image 的 mode 为 'absolute'
- **THEN** renderer SHALL 使用 `style.position: 'absolute'` + top/left/width/height 定位
- **THEN** 该 Image SHALL 不参与流式排列，不影响其他元素位置
- **WHEN** Image 放在 content band elements 数组的第一个位置
- **THEN** 该 Image SHALL 作为整页背景图渲染（所有后续元素叠在其上方）
- **WHEN** Image 放在 header/footer band
- **THEN** 其 layout 坐标 SHALL 相对于 band 左上角

#### Scenario: flow 模式渲染
- **WHEN** 用户在属性面板将 Image 的 mode 改为 'flow'
- **THEN** 该 Image SHALL 转为流式排列（layout.x/y 不生效）
- **THEN** 引擎按数组顺序在 content band 中从上到下渲染，不遮挡其他元素

### Requirement: Table 元素（仅 content band）

Table 元素 SHALL 只能添加到 content band 中。

#### Scenario: 创建 Table
- **WHEN** 用户拖拽 Table 到 content band
- **THEN** 新元素 SHALL 包含列定义（header/field/weighting）和 dataSource
- **WHEN** 用户尝试拖拽 Table 到 header/footer band
- **THEN** 系统 SHALL 阻止放置

#### Scenario: 列宽使用 weightings 比例
- **WHEN** 用户配置列的 weighting
- **THEN** 所有列的 weighting 值 SHALL 按比例分配总宽度（如 [0.25, 0.25, 0.25, 0.25] 表示四列等宽）
- **THEN** 系统 SHALL 不暴露 pt 固定宽度或百分比模式

#### Scenario: 动态行数据
- **WHEN** Table 的 dataSource 绑定了数据
- **THEN** 渲染时根据数据行数动态生成表格行，支持自动分页行级拆分

### Requirement: Rect 元素（仅 header/footer band）

Rect 元素 SHALL 只能添加到 header/footer band 中。

#### Scenario: 创建 Rect
- **WHEN** 用户拖拽 Rect 到 header/footer band
- **THEN** 新元素 SHALL 包含 layout 坐标
- **THEN** 默认边框样式

### Requirement: Line 元素（仅 header/footer band）

Line 元素 SHALL 只能添加到 header/footer band 中。

#### Scenario: 创建 Line
- **WHEN** 用户拖拽 Line 到 header/footer band
- **THEN** 新元素 SHALL 包含 layout 坐标
- **THEN** 默认为水平分割线

### Requirement: 自定义元素扩展

系统 SHALL 支持开发者注册自定义元素类型。

#### Scenario: 注册自定义元素
- **WHEN** 开发者通过 BlockManager.register 注册 type 为 "chart" 的元素
- **THEN** 注册参数 SHALL 指定 allowedBands
- **THEN** 只有合法的 band 类型才能使用该元素
