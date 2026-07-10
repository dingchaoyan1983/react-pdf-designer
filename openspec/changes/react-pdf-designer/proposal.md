## Why

react-pdf 是一个优秀的 React 生态 PDF 渲染方案，但它缺少上层可视化设计器。社区现有方案（如 PDFme）功能有限、扩展性差，而商业方案（如 FastReport、简道云）闭源且不基于 React 技术栈。团队需要一个通用的、开源的、基于 React 的可视化 PDF 设计器——设计师生成模板 JSON + 数据 → react-pdf 渲染出 PDF。

## What Changes

- 新增 `@react-pdf-designer/core` 包：定义模板 JSON schema、元素类型系统、数据绑定解析引擎
- 新增 `@react-pdf-designer/designer` 包：可视化设计器 UI（结构树 + 画布预览 + 属性面板）
- 新增 `@react-pdf-designer/renderer` 包：模板 JSON → react-pdf 组件树的渲染引擎
- 新增 `designer-app`：基于 Vite + React 的独立设计器桌面应用
- 新增 `render-cli`：命令行批量 PDF 渲染工具

## Capabilities

### New Capabilities

- `template-engine`: 模板 JSON schema 定义、元素工厂注册、数据绑定解析、条件/循环渲染
- `designer-ui`: 可视化设计器界面，包含元素调色板、拖拽放置、画布渲染、结构树、属性面板、缩放/撤销/重做
- `pdf-renderer`: 模板 JSON → react-pdf 组件树的编译，分页引擎，数据注入运行时
- `element-library`: 内置基础元素集（Text、Image、Table、Rect、Line、Container）及自定义元素扩展机制
- `data-binding`: 模板占位符 `{{path}}` 解析、条件渲染 `{{#if}}`、循环展开 `{{#each}}`，支持自定义格式化函数

### Modified Capabilities

（无，此为全新项目）

## Impact

- 新建 monorepo 项目，采用 pnpm workspace + TypeScript
- 依赖：react-pdf 作为渲染后端，react-final-form 作为设计器状态管理，react-dnd 或 dnd-kit 处理拖拽
- 产出：npm 可发布的 packages + 独立设计器应用 + CLI 工具
