## ADDED Requirements

### Requirement: 模板编译为 react-pdf 组件树

渲染引擎 SHALL 将模板 JSON 编译为 react-pdf 组件树。

#### Scenario: 编译 header band
- **WHEN** 模板包含 type 为 'header' 的 band
- **THEN** 渲染引擎 SHALL 输出 `<View>` 组件，高度为 band.height，style.position 为 relative
- **THEN** band 内的 elements SHALL 使用 `style.position: 'absolute'` 相对于 band 定位

#### Scenario: 编译 content band
- **WHEN** 模板包含 type 为 'content' 的 band
- **THEN** 渲染引擎 SHALL 输出 `<View>` 组件，不设高度
- **THEN** band 内的 FlowElement SHALL 按数组顺序输出，从上到下排列

### Requirement: 渲染顺序控制 z-order

渲染引擎 SHALL 按 elements 数组顺序渲染，后渲染的元素显示在上层。

#### Scenario: 数组顺序决定层级
- **WHEN** elements 数组为 `[Image(absolute), Text, Table]`
- **THEN** Image SHALL 先渲染，Text 和 Table 叠在 Image 上方
- **WHEN** elements 数组为 `[Image(flow), Image(absolute)]`
- **THEN** flow Image 按文档流排列，absolute Image 定位于其上
- **THEN** 用户可通过调整数组顺序控制前后层级

#### Scenario: 编译 footer band
- **WHEN** 模板包含 type 为 'footer' 的 band
- **THEN** 渲染方式同 header band

### Requirement: 数据绑定解析

渲染引擎 SHALL 支持在渲染时注入数据，解析模板中的 `{{path}}` 占位符。

#### Scenario: 简单字段替换
- **WHEN** 模板内容为 `客户名称: {{customer.name}}`，数据为 `{ customer: { name: "张三" } }`
- **THEN** 渲染结果 SHALL 为 `客户名称: 张三`

#### Scenario: 缺失字段处理
- **WHEN** 模板引用的数据路径在数据中不存在
- **THEN** 渲染结果 SHALL 保留空字符串或回退到 defaultValue

### Requirement: 循环渲染

渲染引擎 SHALL 支持 `{{#each items}}...{{/each}}` 语法。

#### Scenario: 简单列表循环
- **WHEN** 模板包含 `{{#each items}}项目: {{name}}{{/each}}`，数据 items 为数组
- **THEN** SHALL 为每个数组元素生成对应的输出

### Requirement: 条件渲染

渲染引擎 SHALL 支持 `{{#if condition}}...{{/if}}` 语法。

#### Scenario: 条件显示
- **WHEN** 条件为真
- **THEN** SHALL 渲染条件块内的内容
- **WHEN** 条件为假
- **THEN** SHALL 跳过条件块

### Requirement: 自动分页 — Band 驱动

渲染引擎 SHALL 按 Band 顺序渲染，检测每页内容是否溢出，溢出时自动创建新页。

#### Scenario: header + content + footer 渲染
- **WHEN** 模板包含 header + content + footer 三块 bands
- **THEN** 渲染引擎 SHALL 按 header → content → footer 顺序渲染在同一 Page 内
- **THEN** header/footer 取自各自的 height，content 高度由 elements 实际撑开

#### Scenario: content band 溢出分页
- **WHEN** content band 的元素内容使总高度超出 page 内容区
- **THEN** 渲染引擎 SHALL 创建新 Page
- **THEN** 新 Page SHALL 渲染所有 repeatable: true 的 bands（header/footer）
- **THEN** 新 Page SHALL 只渲染溢出部分的内容元素（不移除已完成渲染的元素）

#### Scenario: repeatable band 续页重复
- **WHEN** header band 标记了 repeatable: true
- **THEN** 在自动分页创建的每一续页上，SHALL 在顶部重复渲染该 band

#### Scenario: 表格跨页行级拆分
- **WHEN** content band 内的表格渲染到第 N 行时超出页面高度
- **THEN** 第 N 行及之后的行 SHALL 移至续页
- **THEN** 续页的表格 SHALL 重复渲染列头（header row）
- **THEN** 续页 SHALL 同时重复渲染 repeatable bands

### Requirement: Text overflow expand

渲染引擎 SHALL 支持 Text 元素的 overflow 属性为 'expand' 时按内容实际高度渲染。

#### Scenario: expand 模式
- **WHEN** Text 的 overflow 为 'expand' 且内容高度超过 layout height
- **THEN** 渲染引擎 SHALL 使用实际内容高度渲染

### Requirement: 字体注册

渲染引擎 SHALL 提供字体注册 API。

#### Scenario: 注册自定义字体
- **WHEN** 用户通过 `registerFont({ family: 'Noto Sans SC', src: '/path/to/font.ttf' })` 注册字体
- **THEN** 渲染时支持在元素的 style.fontFamily 中使用该字体

### Requirement: 输出格式

渲染引擎 SHALL 支持将渲染结果输出为 PDF 文件或数据流。

#### Scenario: 渲染为文件
- **WHEN** 用户通过 CLI 调用渲染
- **THEN** 系统 SHALL 输出 PDF 文件到指定路径

#### Scenario: 渲染为流
- **WHEN** 用户通过 API 调用渲染
- **THEN** 系统 SHALL 返回 PDF 数据流

### Requirement: Resolver + Compile 完整管道

渲染引擎 SHALL 按 Resolver → Compile 两步管道执行，Resolver 负责替换表达式，Compile 负责生成 react-pdf JSX。

```
输入:
  template = {
    pages: [{
      page: { size: 'A4', margin: 40 },
      bands: [
        { type: 'header', height: 60, repeatable: true, elements: [
            { type: 'text', mode: 'absolute', layout: { x: 40, y: 10, w: 200, h: 20 },
              data: { content: '报告编号: {{reportNo}}' } }
          ]
        },
        { type: 'content', elements: [
            { type: 'text', mode: 'flow', width: '100%', style: { marginBottom: 8 },
              data: { content: '客户: {{customer.name}}' } },
            { type: 'table', mode: 'flow', width: '100%',
              data: { dataSource: '{{results}}' },
              columns: [
                { header: '项目', field: 'item', weighting: 0.3 },
                { header: '结果', field: 'value', weighting: 0.4 },
                { header: '判定', field: 'pass', weighting: 0.3 }
              ] },
            { type: 'text', mode: 'flow', width: '100%',
              data: { content: '{{#if qualified}}结论: 合格{{/if}}' } }
          ]
        },
        { type: 'footer', height: 40, repeatable: true, elements: [
            { type: 'text', mode: 'absolute', layout: { x: 250, y: 10, w: 100, h: 20 },
              data: { content: '第 {{pageNo}} 页' } }
          ]
        }
      ]
    }]
  }

  data = {
    reportNo: 'JC-2024-001',
    customer: { name: 'XX公司' },
    qualified: true,
    results: [
      { item: '抗拉强度', value: '520MPa', pass: '合格' },
      { item: '屈服强度', value: '345MPa', pass: '合格' }
    ]
  }
```

#### Scenario: Resolver 伪代码

- **WHEN** render(template, data) 被调用
- **THEN** resolver SHALL 遍历所有 element 的 data / dataSource / columns，替换 {{}} 表达式

```
// ===== Resolver 阶段 =====
function resolveNode(node, data) {
  switch (node.type) {
    case 'text':
      // "客户: {{customer.name}}" + { customer: { name: 'XX公司' } }
      // → lexer & parser → AST → evaluator
      return '客户: XX公司'

    case 'if':
      // condition: 'qualified' + data → evaluate → true
      if (evaluate(node.condition, data)) {
        return resolveChildren(node.children, data)
      }
      return ''

    case 'each':
      // return results 数组 → 对每一项递归 resolve
      // 动态复制列定义生成行
    case 'expression':
      // "reportNo" → data.reportNo → "JC-2024-001"
      return deepGet(data, node.path) ?? ''
  }
}

function resolveElement(element, data) {
  return {
    ...element,
    data: {
      ...element.data,
      content: element.data.content
        ? resolveTemplate(element.data.content, data)
        : undefined,
      dataSource: element.data.dataSource
        ? deepGet(data, parsePath(element.data.dataSource))
        : undefined,
    }
  }
}
```

#### Scenario: Compile 伪代码

- **WHEN** Resolver 完成
- **THEN** compiler SHALL 将解析后的 element 树编译为 react-pdf 组件

```
// ===== Compile 阶段 =====
function compile(template, resolvedData) {
  return (
    <Document>
      {template.pages.map(page => compilePage(page, resolvedData))}
    </Document>
  )
}

function compilePage(page, data) {
  const bands = page.bands.map(band => compileBand(band, data))

  return (
    <Page size={page.page.size} style={{ padding: page.page.margin }}>
      {bands}
    </Page>
  )
}

function compileBand(band, data) {
  if (band.type === 'header' || band.type === 'footer') {
    // 固定高度 band，内部 absolute 定位
    return (
      <View style={{ height: band.height, position: 'relative' }}>
        {band.elements.map(el => compileAbsoluteElement(el, data))}
      </View>
    )
  }

  if (band.type === 'content') {
    // 流式 band，flex column
    return (
      <View style={{ flexDirection: 'column' }}>
        {band.elements.map(el => compileFlowElement(el, data))}
      </View>
    )
  }
}

function compileAbsoluteElement(element, data) {
  const Comp = elementMap[element.type]  // text → Text, image → Image
  return (
    <Comp
      style={{
        position: 'absolute',
        left: element.layout.x,
        top: element.layout.y,
        width: element.layout.width,
        height: element.layout.height,
        ...element.style
      }}
    >
      {element.data.content}
    </Comp>
  )
}

function compileFlowElement(element, data) {
  if (element.type === 'table') {
    return compileTable(element, data)
  }

  const Comp = elementMap[element.type]
  return (
    <Comp style={{
      width: element.width,
      ...element.style
    }}>
      {element.data.content}
    </Comp>
  )
}

function compileTable(element, data) {
  // dataSource 已由 Resolver 解析为真实数组
  const rows = data.dataSource || []
  return (
    <Table weightings={element.columns.map(c => c.weighting)}>
      <TH>
        {element.columns.map(col => <TD key={col.field}>{col.header}</TD>)}
      </TH>
      {rows.map((row, i) => (
        <TR key={i}>
          {element.columns.map(col => <TD key={col.field}>{row[col.field]}</TD>)}
        </TR>
      ))}
    </Table>
  )
}
```

#### Scenario: 最终输出结构

- **WHEN** Compile 完成
- **THEN** 生成的 JSX 结构 SHALL 如下：

```
<Document>
  <Page size="A4" style={{ padding: 40 }}>

    {/* ===== 第 1 页 ===== */}

    {/* Header band — 固定高度 */}
    <View style={{ height: 60, position: 'relative' }}>
      <Text style={{ position: 'absolute', left: 40, top: 10, width: 200, height: 20 }}>
        报告编号: JC-2024-001
      </Text>
    </View>

    {/* Content band — 流式排列 */}
    <View style={{ flexDirection: 'column' }}>
      <Text style={{ width: '100%', marginBottom: 8 }}>
        客户: XX公司
      </Text>

      <Table weightings={[0.3, 0.4, 0.3]}>
        <TH><TD>项目</TD><TD>结果</TD><TD>判定</TD></TH>
        <TR><TD>抗拉强度</TD><TD>520MPa</TD><TD>合格</TD></TR>
        <TR><TD>屈服强度</TD><TD>345MPa</TD><TD>合格</TD></TR>
      </Table>

      <Text style={{ width: '100%' }}>
        结论: 合格
      </Text>
    </View>

    {/* Footer band — 固定高度 */}
    <View style={{ height: 40, position: 'relative' }}>
      <Text style={{ position: 'absolute', left: 250, top: 10, width: 100, height: 20 }}>
        第 1 页
      </Text>
    </View>

    {/* ===== 第 2 页（由 pagination engine 自动创建，仅含 repeatable bands + 溢出内容） ===== */}
    <Page size="A4" style={{ padding: 40 }}>
      <View style={{ height: 60, position: 'relative' }}>
        <Text style={{ position: 'absolute', left: 40, top: 10, width: 200, height: 20 }}>
          报告编号: JC-2024-001
        </Text>
      </View>
      {/* 续页内容（如表格剩余行） */}
      <View style={{ height: 40, position: 'relative' }}>
        <Text style={{ position: 'absolute', left: 250, top: 10, width: 100, height: 20 }}>
          第 2 页
        </Text>
      </View>
    </Page>

  </Page>
</Document>
```
