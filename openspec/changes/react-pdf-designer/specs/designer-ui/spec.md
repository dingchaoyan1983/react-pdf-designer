## ADDED Requirements

### Requirement: 设计器三栏布局

设计器 UI SHALL 采用三栏布局：左侧结构树/调色板、中间画布、右侧属性面板。底部 SHALL 显示 Page Tab 栏。

#### Scenario: 默认布局展示
- **WHEN** 设计器首次加载
- **THEN** SHALL 显示左侧栏、画布、右侧栏，且画布占用主要空间
- **THEN** 底部 SHALL 显示 Page Tab，默认包含一个名为"Page 1"的 Tab

### Requirement: 多页管理

设计器 SHALL 支持在底部 Tab 栏增删切换页面。

#### Scenario: 新增页面
- **WHEN** 用户点击底部 Tab 栏的 `+` 按钮
- **THEN** SHALL 在 pages 数组末尾新增一页，包含默认三块 bands（header/content/footer）

#### Scenario: 切换编辑页面
- **WHEN** 用户点击底部 Tab
- **THEN** 画布 SHALL 切换显示该页的内容，结构树 SHALL 展示该页的 bands 和元素

#### Scenario: 删除页面
- **WHEN** 用户右键 Tab 选择删除
- **THEN** SHALL 从模板中移除该页及其所有 bands 和元素
- **THEN** 如果删除的是当前编辑页，SHALL 自动切换到相邻页

### Requirement: 画布渲染 — Band 模式

画布 SHALL 以 HTML div 模拟 PDF 页面。header/footer band 使用绝对定位渲染，content band 使用流式渲染。

#### Scenario: header/footer band 渲染
- **WHEN** band 的 type 为 'header' 或 'footer'
- **THEN** SHALL 渲染为固定高度的 div，底部用虚线分隔
- **THEN** band 内部的 elements SHALL 用 `position: absolute` 定位（相对于 band div 的左上角）
- **THEN** band div SHALL 标记 `data-band-id={band.id}` 和 `data-band-type={band.type}`

#### Scenario: content band 渲染
- **WHEN** band 的 type 为 'content'
- **THEN** SHALL 渲染为高度自适应的 div，左右两侧有竖线标记边界
- **THEN** band 内部的 elements SHALL 按数组顺序纵向排列（从上到下）
- **THEN** band 底部显示"预估高度: Npt"标签

#### Scenario: band 样式区分
- **WHEN** 画布展示页面
- **THEN** header/footer band SHALL 有浅色背景
- **THEN** content band SHALL 为白色背景
- **THEN** band 之间的分隔线 SHALL 可拖拽调整高度（仅 header/footer）

### Requirement: 结构树

左侧栏 SHALL 以三级树形结构展示模板层级：Page → Band → Element。

#### Scenario: 树节点层级
- **WHEN** 结构树渲染
- **THEN** 根级 SHALL 为当前 Page 的 bands
- **THEN** 第二级 SHALL 为每个 Band（header/content/footer）
- **THEN** 第三级 SHALL 为每个 Band 内的元素
- **WHEN** band 为 header/footer 类型
- **THEN** 元素节点 SHALL 显示坐标信息 (x, y)
- **WHEN** band 为 content 类型
- **THEN** 元素节点 SHALL 显示序号 ① ② ③

#### Scenario: 树节点选中同步
- **WHEN** 用户在结构树中点击一个元素节点
- **THEN** 画布上对应的元素 SHALL 被选中高亮
- **THEN** 属性面板 SHALL 展示该元素的属性
- **WHEN** 点击 Band 节点
- **THEN** 画布上对应 band 区域 SHALL 高亮边框显示

### Requirement: 画布命中检测

画布 SHALL 使用浏览器原生 API `document.elementsFromPoint()` 进行命中检测。

#### Scenario: 点击 header/footer 元素
- **WHEN** 用户在 header/footer band 内点击一个元素
- **THEN** 系统 SHALL 通过 `elementsFromPoint` 查找 `data-element-id`
- **THEN** 系统 SHALL 选中该元素（header/footer 内元素命中机制同前）

#### Scenario: 点击 content band 元素
- **WHEN** 用户在 content band 内点击一个元素
- **THEN** 系统 SHALL 通过 `elementsFromPoint` 查找 `data-element-id`
- **THEN** 系统 SHALL 选中该流式元素

#### Scenario: 点击 band 空白区域
- **WHEN** 用户在 band 内空白处点击
- **THEN** 系统 SHALL 通过 `elementsFromPoint` 找到 `data-band-id`
- **THEN** 系统 SHALL 选中该 band，属性面板显示 band 属性（header/footer 显示高度可编辑，content 显示只读提示）

### Requirement: 元素调色板

左侧栏 SHALL 提供元素调色板，按可放入的 band 类型分组显示。

#### Scenario: 调色板分组
- **WHEN** 调色板渲染
- **THEN** SHOULD 按"页眉/页脚元素"和"内容元素"分组
- **THEN** "页眉/页脚元素"组包括 Text、Image、Rect、Line（绝对定位）
- **THEN** "内容元素"组包括 Text、Table、Image（流式排列）

#### Scenario: 拖拽到对应 band 类型
- **WHEN** 用户从调色板拖拽一个"页眉元素"到 content band
- **THEN** 系统 SHALL 阻止放置，或显示不允许的提示
- **WHEN** 用户从调色板拖拽一个元素到合法的 band 区域
- **THEN** 系统 SHALL 调用 `BlockManager.create(type, bandType)` 生成正确的元素（AbsoluteElement 或 FlowElement）
- **THEN** 系统 SHALL 通过 `form.mutators.addElement` 添加到对应 band 的 elements 数组

### Requirement: content band 内元素拖拽排序

画布 SHALL 支持在 content band 内拖拽元素调整排列顺序。

#### Scenario: 拖拽调整顺序
- **WHEN** 用户在 content band 内拖拽一个元素上移或下移
- **THEN** 画布 SHALL 实时显示占位线指示目标位置
- **WHEN** 用户松手
- **THEN** 系统 SHALL 通过 `form.mutators.moveElement` 更新 elements 数组顺序

### Requirement: 画布选中与编辑

画布 SHALL 支持鼠标点击选中元素，选中状态独立于 final-form values 管理。

#### Scenario: 元素选中
- **WHEN** 用户在画布上点击一个元素
- **THEN** 该元素 SHALL 显示选中边框
- **THEN** 结构树 SHALL 同步高亮
- **THEN** 属性面板 SHALL 展示该元素的属性

#### Scenario: 选中状态独立存储
- **WHEN** 用户点击选中一个元素或 band
- **THEN** 选中状态（`{ pageIndex, bandId?, elementId? }`）SHALL 存储在独立的 React useState 中
- **THEN** 选中状态 SHALL 不存储在 final-form values 中

### Requirement: 画布元素拖拽 — 按 mode 区分交互

画布 SHALL 根据元素 mode 提供不同的拖拽交互。absolute 模式支持拖拽移动和缩放手柄，flow 模式只支持拖拽排序。

#### Scenario: absolute 模式 — 拖拽移动
- **WHEN** 用户选中一个 absolute 模式的元素，并在画布上拖拽
- **THEN** 拖拽过程中 SHALL 实时更新元素在画布上的视觉位置（使用本地 React state，不修改 final-form values）
- **WHEN** 用户松手完成拖拽
- **THEN** 系统 SHALL 通过 `form.batch` 批量更新该元素的 layout.x 和 layout.y
- **THEN** 本地拖拽 state SHALL 重置
- **WHEN** 拖拽过程中鼠标移出页面内容区
- **THEN** 元素 SHALL 被限制在页边距内，不超出

#### Scenario: absolute 模式 — 缩放手柄
- **WHEN** 用户选中一个 absolute 模式的元素
- **THEN** 元素右下角 SHALL 显示缩放手柄（小方块）
- **WHEN** 用户拖拽缩放手柄
- **THEN** 拖拽过程中 SHALL 实时更新元素宽度和高度（本地 state）
- **WHEN** 用户松手
- **THEN** 系统 SHALL 通过 `form.batch` 更新 layout.width 和 layout.height

#### Scenario: flow 模式 — 拖拽排序
- **WHEN** 用户选中一个 flow 模式的元素，并在画布上垂直拖拽
- **THEN** 画布 SHALL 显示占位线指示目标插入位置
- **WHEN** 用户松手
- **THEN** 系统 SHALL 通过 `form.mutators.moveElement` 更新 elements 数组顺序
- **WHEN** 用户尝试水平拖拽 flow 元素
- **THEN** SHALL 不修改 marginLeft 或 alignSelf（这些属性在属性面板编辑）

#### Scenario: flow 模式 — 不可缩放
- **WHEN** 用户选中一个 flow 模式的元素
- **THEN** SHALL 不显示缩放手柄
- **THEN** 元素宽度由 width 属性和属性面板控制，不支持画布拖拽调整

### Requirement: 属性面板 — Schema 驱动

右侧属性面板 SHALL 根据选中对象的类型和 mode，读取对应 schema 自动渲染属性编辑表单。

#### Scenario: schema 与 mode 绑定
- **WHEN** 选中元素为 absolute 模式（header/footer band 内元素，或 Image 的 mode='absolute'）
- **THEN** 属性面板 SHALL 显示：布局（layout.x / layout.y / layout.width / layout.height）、样式、数据
- **WHEN** 选中元素为 flow 模式（content band 内元素，且 mode='flow'）
- **THEN** 属性面板 SHALL 显示：宽度（width）、布局（marginLeft / alignSelf / textAlign）、样式、数据、溢出（overflow）
- **THEN** flow 模式 SHALL 不显示 layout.x 和 layout.y

#### Scenario: absolute 模式属性分组
- **WHEN** 选中 absolute 模式元素
- **THEN** SHALL 按以下分组展示：

```
┌──────────────────────┐
│ 布局                  │
│  X: [40    ] Y: [10 ]│ ← layout
│  W: [100   ] H: [50 ]│
├──────────────────────┤
│ 样式                  │
│  字号: [12          ] │ ← style（视觉属性）
│  颜色: [#000000    ■] │
│  加粗: [□]           │
├──────────────────────┤
│ 数据                  │
│  内容: [{{title}}   ] │ ← data
└──────────────────────┘
```

#### Scenario: flow 模式属性分组
- **WHEN** 选中 flow 模式元素
- **THEN** SHALL 按以下分组展示：

```
┌──────────────────────┐
│ 布局                  │
│  宽度: [100%     ▼]  │ ← width
│  左边距: [0         ] │ ← style.marginLeft
│  水平对齐: [居左 ▼]   │ ← style.alignSelf
│                       │
├──────────────────────┤
│ 样式                  │
│  字号: [12          ] │ ← style（visual）
│  颜色: [#000000    ■] │
│  加粗: [□]           │
├──────────────────────┤
│ 数据                  │
│  内容: [{{title}}   ] │ ← data
│  溢出: [clip ▼]       │ ← overflow
└──────────────────────┘
```

#### Scenario: 属性编辑实时生效
- **WHEN** 用户在属性面板修改任意属性
- **THEN** 系统 SHALL 通过 `form.change` 更新 final-form values 的对应字段
- **THEN** 画布 SHALL 实时重新渲染该元素（absolute 元素位置移动、flow 元素边距/对齐变化）
- **THEN** 结构树 SHALL 同步更新（如显示新坐标或新样式摘要）

#### Scenario: 选中 header/footer band
- **WHEN** 用户选中一个 header 或 footer band
- **THEN** 属性面板 SHALL 显示 band 属性：height（数字输入）、repeatable（开关）

#### Scenario: 选中 content band
- **WHEN** 用户选中 content band
- **THEN** 属性面板 SHALL 显示只读信息："高度由内容自动撑开"

### Requirement: 缩放控制

设计器 SHALL 提供画布缩放功能，支持预设比例（50%/75%/100%/150%）和自适应。

#### Scenario: 缩放切换
- **WHEN** 用户选择 50% 缩放
- **THEN** 画布上的所有内容 SHALL 按比例缩放

### Requirement: 撤销与重做

设计器 SHALL 支持撤销（Undo）和重做（Redo）操作。

#### Scenario: 撤销操作
- **WHEN** 用户添加了一个元素后点击撤销
- **THEN** 该操作 SHALL 回滚
