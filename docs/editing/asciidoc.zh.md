# AsciiDoc

VNote 4.20.0 引入了原生 **AsciiDoc** 笔记（`.adoc`、`.asciidoc` 与 `.asc`）：支持语法高亮、代码折叠、原地预览、独立阅读视图以及受限渲染与导出。AsciiDoc 走独立的原生处理路径，而不是先转换为 Markdown。

## 创建 AsciiDoc 笔记 { #create-an-asciidoc-note }

选择**新建笔记 → 类型 → AsciiDoc** 即可创建 `.adoc` 文件，也可以直接打开已有的 `.adoc`、`.asciidoc` 或 `.asc` 文件。内置的 `title.adoc` [模板](templates.md)会使用不含扩展名的文件名插入文档标题；升级时会保留已有的模板映射。

AsciiDoc 笔记要求为未加密文件，不支持[笔记正文加密](../managing-notes/encrypted-notes.md)。

## 编辑、预览与阅读 { #edit-preview-and-read }

- **编辑模式**提供语法高亮、源码折叠、代码块高亮、标题跳转以及可选的原地预览。
- **菜单 → 实时预览（Live Preview）**用于开关编辑器旁的并排预览窗格（默认关闭）。
- **菜单 → 原地预览（In-Place Preview）**用于控制源码编辑器内部的预览（默认开启）。
- **阅读模式**在独立阅读视图中渲染笔记，支持**编辑**、**导出**、长代码列表的**折叠/展开**，以及对已授权位图执行**查看图片**。

### 标记隐藏 { #markers-concealment }

在 AsciiDoc 编辑器右上角三点**菜单 → 标记隐藏（Markers Concealment）**中，可以选择四种预设：**无（None）**、**被动（Passive）**、**适中（Moderate）**或**激进（Aggressive）**。该设置与 Markdown 的[标记隐藏](editor-basics.md#markers-concealment)预设相互独立保存。

## 表格 { #tables }

交互式表格预览与 Markdown 共用同一套可编辑表格视图：可以直接编辑单元格、使用 `Alt+Enter` 插入换行、向单元格粘贴或拖入图片、插入链接并通过 `Ctrl+Click` 访问、合并/拆分单元格、调整列对齐，以及移动、复制、剪切、粘贴行列或调整整张表格大小。修改会直接写回为原生 AsciiDoc 表格语法。

超过 300 个网格单元或 200 列的表格会保持为纯源码文本，不切换为交互式表格预览。

## 数学公式、图表与远程图片 { #math-diagrams-and-remote-images }

AsciiDoc 渲染器支持围栏图表与数学块，包括 `mermaid`、`flow`/`flowchart`、`wavedrom`/`wave`（本地渲染）、Graphviz（`graphviz`、`dot`、`neato`、`twopi`、`circo`、`fdp`、`patchwork`、`osage`）、`plantuml`/`puml`（复用 Markdown 的 PlantUML Web 模式与服务覆盖配置）、`typst` 与 `mathjax`。

出于安全与隐私考虑，交互式 AsciiDoc 视图在加载每个新来源（origin）的 HTTPS 远程外链图片前都会弹出确认提示；该选择仅对当前文档绑定生效。导出过程永远不会抓取远程外链图片。但请注意：如果 PlantUML 处于 **Web service** 模式（服务地址留空时会使用公共 HTTPS PlantUML 服务），渲染或导出 PlantUML 图表会将图表源码发送至该服务；AsciiDoc 不支持本地 PlantUML JAR 渲染，关闭 Web 模式后 AsciiDoc 中的 PlantUML 代码块将不会渲染（机密图表请改用外部生成的本地图片）。

## 高亮评论、大纲与链接 { #highlights-outline-and-links }

- **高亮评论：**自 [4.21.0](https://github.com/vnotex/vnote/releases/tag/v4.21.0) 起，在编辑模式或阅读模式中选中文本并右键选择**高亮（Highlight）**，即可添加带评论的高亮，且不会改动 AsciiDoc 源码或导出结果。若评论脱离了锚点，请在笔记中选中对应文本，再点击该脱离评论上的**重新关联（Reattach）**按钮。
- **大纲与链接关系图：**AsciiDoc 标题会显示在**大纲**面板中，并在[插入链接](editor-basics.md#insert-link)中支持 `#` 标题搜索。AsciiDoc 的笔记链接会被索引进元数据，并展示在[链接关系图](editor-basics.md#links-graph)中。
- **图片与预览：**图片预览使用统一的原生 **ImageViewer** 浮层，支持缩放、平移与 GIF 动图播放（4.22.0），并可通过 `Ctrl+Click` 直接查看图片。**复制原地预览（Copy In-Place Preview）**可将当前渲染的预览位图复制到剪贴板。**粘贴为纯文本（Paste as Plain Text）**可跳过资源导入。

## 导出 { #export }

在[导出](../productivity/export.md)对话框（`Ctrl+G, T`）中，AsciiDoc 笔记支持 **AsciiDoc**（保留本地相对图片的原生源码复制）、**HTML** 与 **PDF**。AsciiDoc 不提供**自定义（Custom）**导出，原生 AsciiDoc PDF 也不支持 `wkhtmltopdf`、自定义导出样式或 PDF **合并为一个文件（All-in-one）**。混合选中 Markdown 与 AsciiDoc 时，仅提供 **HTML** 与 **PDF** 目标。
