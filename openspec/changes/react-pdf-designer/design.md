## Context

团队需要一套通用的、基于 React 技术栈的 PDF 模板设计器。核心链路为：设计器可视化编辑 → 导出模板 JSON → 运行时模板 JSON + 数据 JSON → react-pdf 渲染 → PDF 文件。

现有方案：PDFme 功能有限且扩展性差，商业方案闭源且非 React 生态，react-pdf 本身只提供渲染层无设计器。

项目为全新启动，从零搭建。

## Goals / Non-Goals

**Goals:**
- 定义通用 PDF 模板 JSON Schema，支持 text/image/table/rect/line/container 等元素
- 实现可视化设计器 UI：结构树 + 画布预览 + 属性面板（Mode C 混合模式）
- 实现渲染引擎：模板 JSON → react-pdf 组件树，支持数据绑定、条件渲染、循环展开
- 提供 CLI 批量渲染能力
- monorepo 架构，核心包可独立 npm 发布

**Non-Goals:**
- 不处理图表渲染（柱状图/折线图等，留给 future 扩展）
- 不处理表单填写交互（只做展示型 PDF）
- 不处理签名/加密等安全特性
- 不处理富文本编辑器内联样式（Text 元素不支持部分文字不同样式）
- 不处理跨 Page 元素级联动（Page 2 的元素不能引用 Page 1 的数据上下文）

## Decisions

### 1. 状态管理：react-final-form

**选择**: 使用 react-final-form 作为设计器的状态管理核心，而不是 zustand/immer/useReducer。

**理由**:
- 内置订阅机制：画布按需渲染、结构树独立渲染、属性面板独立刷新
- mutators 机制：适合封装树节点增删改查等复合操作
- batch 批量更新：一次拖拽操作可能涉及 addElement + selectElement + scrollTo，batch 保证只触发一次渲染
- Field name 路径：直接通过字符串路径操作深层嵌套
- easy-email-editor 生产验证过此方案

**放弃的选项**:
- `zustand + immer`：需要手写订阅选择器，没有路径级别的更新
- `useReducer`：树操作 reducer 代码量大且难以维护
- `jotai/xstate`：对于编辑器场景过重

### 2. 模板 JSON Schema — 多页 + Band 布局

**选择**: 模板顶层为 `pages` 数组，每个 Page 纵向排列 Bands。Band 分两类：固定高度的 header/footer（内部元素绝对定位），和内容自动撑高的 content（内部元素流式排列）。

**核心类型**:

```
Template = {
  pages: Page[]
}

Page = {
  id: string
  name: string
  page: {
    size: 'A4' | 'LETTER' | [number, number]
    orientation: 'portrait' | 'landscape'
    margin: number | { top, right, bottom, left }
  }
  bands: Band[]
}

Band = BandFixed | BandContent

BandFixed = {                    // 固定高度带（页眉/页脚）
  id: string
  type: 'header' | 'footer'
  height: number                // 固定高度 pt
  repeatable: boolean           // 是否每页重复
  elements: AbsoluteElement[]   // 内部绝对定位（坐标相对于 band 左上角）
}

BandContent = {                  // 内容带（数据正文）
  id: string
  type: 'content'
  elements: FlowElement[]       // 内部流式排列（无 x/y，纵向堆叠）
}

AbsoluteElement = {              // 绝对定位元素（用于 header/footer band）
  id: string
  type: string
  layout: { x, y, width, height }
  style: Record<string, any>
  data: { content, hidden? }
}

FlowElement = {                  // 流式元素（用于 content band）
  id: string
  type: string
  width: number                 // 宽度（占 band 宽度的比例或固定值）
  style: Record<string, any>
  data: {
    content: string | DataBinding
    hidden?: DataBinding
    overflow: 'clip' | 'expand' | 'paginate'
  }
}
```

**理由**:
- Band 模型匹配检测报告的天然结构：页眉 → 内容 → 页脚
- header/footer 用绝对定位满足精确对齐需求（LOGO位置、报告编号）
- content band 用流式排列，元素按顺序堆叠，内容撑高时自动推下后续元素
- 分页引擎处理 content band 溢出时，保留 header/footer band 重复渲染

### 3. 元素系统：工厂模式

**选择**: 每个元素类型注册 BlockManager，统一创建、校验、渲染。

```
BlockManager.register({
  type: 'text',
  create: (defaults) => Element,
  render: (element, data) => react-pdf component,
  palette: { icon, label, category },
  validParents: ['root', 'container'],
  schema: { ... }  // 属性面板定义
})
```

**理由**: easy-email 已验证此模式。统一 create 保证每个元素都有完整默认值，render 分离使设计器和渲染器共享逻辑。

### 4. 画布策略：Band 渲染 + 实时高度反馈

**选择**: 画布用 HTML div 模拟 PDF 页面。header/footer band 内元素绝对定位，content band 内元素流式排列。content band 的高度由内容实时撑开。

**画布结构**:

```
┌──────────────────────────────────┐
│  Page 内容区                      │
│  ┌────────────────────────────┐  │
│  │ 📐 header band (80pt)      │  │  ← 固定高度，底部有拖拽手柄调整
│  │  LOGO         报告编号     │  │     元素用 absolute 定位
│  └────────────────────────────┘  │
│  ┌────────────────────────────┐  │
│  │ 📐 content band            │  │  ← 高度由内容撑开
│  │  {{description}}           │  │     元素从上到下排列
│  │  ┌────────┬────────┐      │  │
│  │  │ 项目   │ 结果   │      │  │
│  │  ├────────┼────────┤      │  │
│  │  │ XX     │ 0.3    │      │  │
│  │  │ YY     │ 12     │      │  │
│  │  └────────┴────────┘      │  │
│  │  结论: 合格               │  │
│  └────────────────────────────┘  │
│  ┌────────────────────────────┐  │
│  │ 📐 footer band (50pt)      │  │  ← 固定高度
│  │  主管: 张三          第1页 │  │
│  └────────────────────────────┘  │
└──────────────────────────────────┘
```

**交互**:
- header/footer band：拖拽元素、调整大小、调整 band 高度（拖拽 band 底边）
- content band：拖拽元素调整顺序、删除；height 来自内容，用户不可设置
- band 之间可以拖拽调整顺序（但 page 自动保证 header 在最上面，footer 在最下面）
- 设计器用虚线分隔 band 边界，content band 显示实时预估高度

### 5. 自动分页引擎策略 — Band 驱动

**选择**: Renderer 中内置分页引擎，按 Band 顺序渲染。header/footer band 固定高度，content band 内容撑高后判断是否溢出。

**工作原理**:

```
PaginationEngine.render(Page, data):
  1. 遍历 Page.bands（按数组顺序）
  
  2. 每个 Band 渲染结果累加到 currentY：
     
     对于 header/footer band：
       band.height 是固定的，直接累加
       内部 elements 用绝对定位（不影响 band 高度）
     
     对于 content band：
       逐 element 流式渲染
       Text overflow: expand → 取实际高度
       Text overflow: clip  → 取 layout height
       Table               → 行数 × 行高
       累加到 currentY
  
  3. 当 currentY > page.contentHeight 时：
     a. 找到当前是哪个 element 导致溢出
     b. 创建新 Page，clone 所有 repeatable=true 的 band
     c. 溢出 element 拆到新页（表格行级拆分，Text 整段移动）
     d. 继续渲染直到全部完成
```

**content band 的流式溢出**：
- content band 不设固定高度，由内容决定
- 渲染到 content band 中某个 element 时超页 → 整个 element 移到下一页
- Table 行级拆分：行高累积到超页时，当前行移到下一页，表头在续页重复

**Designer 侧配合**:
- header/footer band 显示固定高度预览
- content band 用虚线框表示，高度根据 mock 数据实时计算显示
- content band 内元素用序号表示排列顺序（非坐标）

### 6. 设计器多页 + Band 管理

**选择**: 设计器底部用 Page Tab 切换，每页内按 Band 渲染。结构树展示 Page → Band → Element 三级。

**画布和结构树**:

```
┌──────────────────────────────────────────────────────────┐
│  结构树         │         画布               │  属性面板   │
│                 │                          │             │
│  Page 1         │   ┌──────────────────┐   │             │
│  ├─ 📐 Header   │   │  Header Band     │   │             │
│  │  ├─ Text     │   │  LOGO   #编号    │   │             │
│  │  └─ Text     │   └──────────────────┘   │             │
│  ├─ 📂 Content  │   ┌──────────────────┐   │             │
│  │  ├─ Text     │   │  Content Band    │   │             │
│  │  ├─ Table    │   │  {{description}} │   │             │
│  │  └─ Text     │   │  [检测结果表格]  │   │             │
│  │              │   │  结论: ...       │   │             │
│  │              │   └──────────────────┘   │             │
│  └─ 📐 Footer   │   ┌──────────────────┐   │             │
│     ├─ Text     │   │  Footer Band     │   │             │
│     └─ Text     │   │  签章     第N页  │   │             │
│                 │   └──────────────────┘   │             │
├─────────────────┴──────────────────────────┴─────────────┤
│  [+ Add Page]  │  Page 1: 检测报告  │  Page 2: 附录    │
└──────────────────────────────────────────────────────────┘
```

**操作**:
- 每页默认有 Header / Content / Footer 三个 band
- Header/Footer band：元素用绝对定位拖拽，band 高度可拖拽底边调整
- Content band：元素拖拽调整顺序，高度由内容撑开（用户不可设）
- 结构树三级展示，点击 Band 节点在画布高亮对应 band 区域
- 选中 band 时属性面板显示 band 属性（header/footer 显示 height；content 只读提示）

### 7. monorepo 组织

**选择**: pnpm workspace + TypeScript + Vite

```
packages/
  core/          依赖: none
  designer/      依赖: core, react-final-form, react-dnd
  renderer/      依赖: core, @react-pdf/renderer
  element-library/ 依赖: core
apps/
  designer-app/  依赖: designer
  render-cli/    依赖: renderer
```

**理由**: core 无 UI 依赖可在 Node 端使用，renderer 在浏览器和 CLI 中复用，designer 纯浏览器侧。

## Risks / Trade-offs

- **content band 高度预估偏差**: 设计器中的高度预估与 react-pdf 实际渲染可能不一致
  → content band 显示"预估高度"标签，提供 PDFViewer 真实预览切换做校对
- **react-final-form 的大 JSON 性能**: 模板有上千元素时，全量 values 订阅可能卡顿
  → 利用 Final Form 的 subscription 机制控制粒度，画布只订阅 bands path
- **content band 内元素溢出**: Text overflow expand 可能使 content band 高度大幅增加
  → 超出页高部分由 pagination engine 处理（移到续页），设计器显示当前页内容占比
- **Table 行高估算**: 行高不定时难以精确预测分页位置
  → V1 固定行高，复杂换行场景后续迭代
- **react-pdf 的局限性**: 部分 CSS 属性不支持，字体注册复杂
  → 设计器 style 属性做 subset，仅暴露 react-pdf 支持的属性

## Resolved Questions

### 1. 数据绑定支持表达式运算

**决策**: 支持表达式运算 `{{total * taxRate}}`，在渲染引擎中集成轻量级表达式解析器（如公式求值），不引入 eval 或 new Function。

**影响**:
- Resolver 阶段需要增加表达式解析步骤
- 变量占位符和表达式语法统一，`{{field}}` 是 `{{field}}` 的特例
- 安全性通过白名单操作符控制（仅支持 + - * / % 和比较运算）

### 2. 自定义字体通过 API 注册

**决策**: 渲染环节通过 API 预先注册字体，设计器不处理字体上传。

```
import { registerFont } from '@react-pdf-designer/renderer'

registerFont({
  family: 'Noto Sans SC',
  src: '/path/to/NotoSansSC-Regular.ttf',
  weight: 400,
})
```

**理由**: 字体文件通常较大，设计器管理字体文件超出范围。渲染侧通过 react-pdf 的 `Font.register` 注册。

### 3. 表格列宽支持百分比和固定宽度

**决策**: columns 定义中 width 属性可传入 `number`（pt 固定值）或 `string`（`"25%"` 百分比）。百分比相对于表格的 layout.width。

```
columns: [
  { header: '项目', field: 'item', width: 100 },     // 固定宽度
  { header: '占比', field: 'ratio', width: '25%' },   // 百分比
]
```
