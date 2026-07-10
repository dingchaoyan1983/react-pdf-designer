## 1. Monorepo 初始化

- [ ] 1.1 初始化 pnpm workspace，配置 root package.json 和 pnpm-workspace.yaml
- [ ] 1.2 创建 packages/core、packages/designer、packages/renderer、packages/element-library 骨架
- [ ] 1.3 配置 TypeScript、ESLint、Prettier、Vite 构建

## 2. Core 包：类型系统与模板引擎

- [ ] 2.1 定义核心类型：Band（header/footer/content）、AbsoluteElement、FlowElement、Page
- [ ] 2.2 定义 Template JSON Schema（pages[] → bands[] → elements 三级结构）
- [ ] 2.3 实现 BlockManager 工厂（register / create / get / getList，支持 allowedBands）
- [ ] 2.4 实现模板序列化（toJSON / fromJSON）与结构校验

## 3. Data Binding 引擎

- [ ] 3.1 实现 `{{path}}` 占位符解析与数据替换
- [ ] 3.2 实现 `{{#each array}}...{{/each}}` 循环语法
- [ ] 3.3 实现 `{{#if condition}}...{{/if}}` 条件语法
- [ ] 3.4 实现 `{{value | formatter}}` 格式化管道
- [ ] 3.5 实现表达式运算（+ - * / %，白名单安全求值）
- [ ] 3.6 实现循环嵌套、条件嵌套、混合使用

## 4. 元素库

- [ ] 4.1 实现 Text 元素（绝对定位模式 + 流式模式，overflow clip/expand/paginate）
- [ ] 4.2 实现 Image 元素（绝对定位模式 + 流式模式）
- [ ] 4.3 实现 Rect 元素（仅 header/footer band 绝对定位）
- [ ] 4.4 实现 Line 元素（仅 header/footer band 绝对定位）
- [ ] 4.5 实现 Table 元素（仅 content band 流式模式，列定义 + 动态行数据 + 行级拆分）
- [ ] 4.6 实现自定义元素扩展测试案例

## 5. Renderer 包：模板 → react-pdf 编译

- [ ] 5.1 实现 Band 渲染器（header/footer 绝对定位 + content 流式排列）
- [ ] 5.2 实现 Resolver：数据注入 + 绑定解析 + 条件/循环展开 + 表达式运算
- [ ] 5.3 实现绝对定位布局转换（band 内 layout → style.position absolute + top/left）
- [ ] 5.4 实现多页模板渲染（遍历 pages[] 输出多个 Page）
- [ ] 5.5 实现自动分页引擎（band 累加高度 → 溢出创建续页 → repeatable band 重复）
- [ ] 5.6 实现表格行级拆分（跨页续行 + 表头重复 + 固定行高策略）
- [ ] 5.7 实现 renderToFile / renderToStream API
- [ ] 5.8 集成 element-library 的所有内置元素渲染

## 6. Designer 包：可视化设计器 UI

- [ ] 6.1 搭建 react-final-form 状态管理层，定义 mutators（addBand / addElement / moveElement / removeElement / updateProps）
- [ ] 6.2 实现三栏布局容器（LeftSidebar / Canvas / RightPanel）
- [ ] 6.3 实现底部 Page Tab 栏 + 多页管理
- [ ] 6.4 实现 Band 画布渲染（header/footer 固定高度 + content 自适应 + 分隔线可拖拽）
- [ ] 6.5 实现元素调色板 + 按 band 类型分组 + 拖拽验证（allowedBands）
- [ ] 6.6 实现画布命中检测（elementsFromPoint → data-element-id / data-band-id）
- [ ] 6.7 实现 header/footer 元素拖拽移动 + content 元素拖拽排序
- [ ] 6.8 实现结构树三级展示（Page → Band → Element）+ 节点选中 + 拖拽重排
- [ ] 6.9 实现属性面板（band 属性 / 绝对元素属性 / 流式元素属性 + overflow 选项）
- [ ] 6.10 实现撤销/重做
- [ ] 6.11 实现 PDFViewer 真实预览切换

## 7. Designer App

- [ ] 7.1 搭建 Vite + React 项目，引入 designer 包
- [ ] 7.2 实现模板的新建/打开/保存/另存为
- [ ] 7.3 实现数据导入（JSON 文件）与预览

## 8. Render CLI

- [ ] 8.1 实现 CLI 脚手架，支持 template + data → pdf 命令
- [ ] 8.2 支持批量渲染（多数据生成多份 PDF）

## 9. 测试与文档

- [ ] 9.1 core 包单元测试覆盖（类型校验、模板序列化、BlockManager）
- [ ] 9.2 data-binding 单元测试覆盖（变量解析、循环、条件、格式化、表达式）
- [ ] 9.3 renderer 集成测试（模板 + 数据 → PDF 输出验证，含 band 分页场景）
- [ ] 9.4 编写 README 和基本使用文档
