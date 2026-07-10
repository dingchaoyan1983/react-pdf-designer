## ADDED Requirements

### Requirement: Template JSON Schema — 多页 + Band 结构

系统 SHALL 定义一套标准化的 PDF 模板 JSON Schema，顶层为 `pages` 数组，每个 Page 由纵向排列的 `bands` 数组构成。

#### Scenario: 模板创建时默认包含三块
- **WHEN** 用户创建一个新模板
- **THEN** 模板 JSON 中 SHALL 包含 `pages` 数组，初始包含一页
- **THEN** 该页 SHALL 默认包含三块 bands：header（type: 'header', 固定高度）、content（type: 'content'）、footer（type: 'footer', 固定高度）

#### Scenario: 多页模板结构
- **WHEN** 用户添加了多个页面
- **THEN** 每个 Page SHALL 包含 `id`、`name`、`page`（size/margin/orientation）、`bands` 数组

#### Scenario: 不同页面不同尺寸
- **WHEN** Page 1 配置为 A4 portrait，Page 2 配置为 A4 landscape
- **THEN** 渲染时每页按各自配置渲染

### Requirement: Band 类型定义

系统 SHALL 定义两种 Band 类型：固定高度 Band（header/footer）和内容自动撑高 Band（content）。

#### Scenario: header/footer band 固定高度
- **WHEN** band 的 type 为 'header' 或 'footer'
- **THEN** 该 band SHALL 包含 `height: number` 固定高度值（单位 pt）
- **THEN** 该 band SHALL 标记 `repeatable: boolean` 控制是否在自动分页时重复
- **THEN** 该 band SHALL 包含 `elements: AbsoluteElement[]`
- **THEN** elements 中每个元素使用 `layout.x`、`layout.y` 相对于 band 左上角定位

#### Scenario: content band 自动撑高
- **WHEN** band 的 type 为 'content'
- **THEN** 该 band SHALL 不包含 height 属性（高度由内容决定）
- **THEN** 该 band SHALL 包含 `elements: FlowElement[]`
- **THEN** elements 中每个元素不包含 x/y，按数组顺序从上到下流式排列

### Requirement: AbsoluteElement 类型

系统 SHALL 定义 AbsoluteElement，用于 header/footer band 内的绝对定位元素。

#### Scenario: AbsoluteElement 属性
- **WHEN** 一个 AbsoluteElement 被创建
- **THEN** 该元素 SHALL 包含 `id`、`type`、`layout`（x/y/width/height）、`style`、`data`
- **THEN** layout 的 x/y 坐标 SHALL 相对于所在 band 的左上角

### Requirement: FlowElement 类型

系统 SHALL 定义 FlowElement，用于 content band 内的流式排列元素。

#### Scenario: FlowElement 属性
- **WHEN** 一个 FlowElement 被创建
- **THEN** 该元素 SHALL 包含 `id`、`type`、`width`、`style`、`data`
- **THEN** 该元素 SHALL 不包含 layout.x 和 layout.y
- **THEN** 该元素 SHALL 包含 `data.overflow` 字段，可选值为 'clip' | 'expand' | 'paginate'

#### Scenario: FlowElement overflow clip
- **WHEN** FlowElement 的 overflow 为 'clip'
- **THEN** 渲染时 SHALL 以固定高度显示，内容超出的部分截断

#### Scenario: FlowElement overflow expand
- **WHEN** FlowElement 的 overflow 为 'expand'
- **THEN** 渲染时 SHALL 按实际内容高度渲染，撑大所在 content band
- **WHEN** content band 总高度超出页高
- **THEN** 由 pagination engine 处理溢出元素移至续页

#### Scenario: FlowElement overflow paginate
- **WHEN** FlowElement 的 overflow 为 'paginate'
- **THEN** 渲染时 SHALL 自动切分内容跨页续写

### Requirement: 元素类型注册机制

系统 SHALL 提供 `BlockManager` 用于注册和获取元素类型。

#### Scenario: 注册时指定所属 Band 类型
- **WHEN** 外部代码通过 BlockManager.register 注册一个元素
- **THEN** 注册参数 SHALL 包含 `allowedBands: ('header' | 'footer' | 'content')[]`，控制该元素能被拖入哪种 band
- **THEN** BlockManager 根据 allowedBands 决定该元素是 AbsoluteElement 还是 FlowElement

#### Scenario: 获取元素实例
- **WHEN** 用户从调色板拖拽元素到某个 band
- **THEN** BlockManager SHALL 调用该元素类型的 `create()` 方法，传入 band 类型以生成正确的元素形状

### Requirement: 模板序列化与反序列化

系统 SHALL 支持将模板对象序列化为 JSON 字符串，以及从 JSON 字符串反序列化为模板对象。

#### Scenario: 序列化完整模板
- **WHEN** 用户导出模板
- **THEN** 系统 SHALL 输出包含 pages、bands、所有元素的完整 JSON 字符串

#### Scenario: 反序列化校验
- **WHEN** 用户导入模板 JSON
- **THEN** 系统 SHALL 校验 JSON 结构是否符合 Band Schema，不符合时提示具体错误
