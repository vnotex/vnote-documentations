# 编辑器基础

编辑器是你花时间最多的地方，因此它的设计让 Markdown 用起来自然顺手：写作时你能把握内容，阅读时又能看到精美的渲染。本页介绍编辑模式、大纲、标签页与分屏，以及构成一次写作会话的日常操作。

标签页、分屏和笔记导航在各编辑器间共用。原生 AsciiDoc 文档参见 [AsciiDoc](asciidoc.md)；排版文档参见 [Typst](typst.md)；若想直接设置格式而不编写标记，参见[富文本](rich-text.md)。下文的模式与预览针对 Markdown。

## 编辑模式与阅读模式 { #edit-mode-and-read-mode }

Markdown 笔记以两种模式之一打开：

- **编辑模式**显示你的 Markdown 源码，并带有丰富的**语法高亮**。标题、强调、链接、代码等元素就地着色，因此无需单独的预览，文本依然易读。这正是 VNote 对常见「编辑与预览」割裂问题的回答——参见[为什么选择 VNote](../getting-started/why-vnote.md)。
- **阅读模式**将笔记渲染为最终的排版形式，便于舒适地阅读与分享。

在阅读模式中，可以继续向下滚动，让最后一行移到窗格中部附近。[底部的半屏留白](https://github.com/vnotex/vnote/blob/v4.22.0/src/data/extra/web/css/globalstyles.css)不会在笔记、打印结果或 PDF 中添加空行。自 [4.22.0](https://github.com/vnotex/vnote/releases/tag/v4.22.0) 起，在编辑模式与阅读模式间切换时内容保持可见且不再出现初始滚动条闪烁，会复用已就绪的阅读视图、保留最近两个隐藏阅读视图为热态，并在隐藏时释放 Qt Quick 场景图以节省内存。

从编辑器工具栏或用模式快捷键在两者间切换。导出也基于阅读模式——参见[导出](../productivity/export.md)。

**设置 → 笔记管理 → 默认打开模式（Default open mode）**可选择**编辑（Edit）**或**阅读（Read）**。从 4.15.1 起默认使用编辑模式。**从任何低于 4.15.1 的版本升级时，之前的打开模式偏好会一次性重置为编辑**，包括此前已保存的阅读选择。之后可以重新选择并保存阅读模式；后续启动与升级会尊重该偏好。参见[该版本的设置项](https://github.com/vnotex/vnote/blob/v4.15.2/src/widgets/dialogs/settings/notemanagementpage.cpp)及[一次性迁移实现](https://github.com/vnotex/vnote/blob/v4.15.2/src/core/mainconfig.cpp)。

以下截图来自 Windows 上的 VNote 4.9.1，使用英文界面和[示例笔记本](../getting-started/quick-start.md#try-the-demo-notebook)中的中文笔记。

![编辑模式下的 Markdown 导览，显示语法高亮和原位表格预览](../assets/screenshots/demo-edit.webp){ .screenshot loading=lazy }

![阅读模式下的欢迎页，显示渲染后的标题和示例笔记间链接](../assets/screenshots/demo-read.webp){ .screenshot loading=lazy }

## 标记隐藏 { #markers-concealment }

在 Markdown 编辑器右上角的三点**菜单（Menu）→ 标记隐藏（Markers Concealment）**中选择一个会被保存的预设。这只改变源码的显示方式，不改动内容：

| 预设 | 编辑行为 |
|------|----------|
| **无（None）** | 显示全部 Markdown 源码。 |
| **温和（Passive）** | 显示 Markdown 语法，同时缩短较长的链接、图片和引用网址。 |
| **适中（Moderate）** | 隐藏支持的 Markdown 标记和链接语法，光标移入时显示，并缩短较长的图片和引用网址。 |
| **强烈（Aggressive）** | 编辑时持续隐藏支持的格式标记，光标移动会跳过这些标记；链接语法在光标移入前隐藏，并缩短较长的图片和引用网址。 |

默认使用**强烈**。这些预设取代了旧版独立的标记隐藏与长链接隐藏开关；4.14.2 引入预设时没有迁移旧设置。若希望显示源码中的每个字符，请选择**无**。

**选择 Markdown 编辑体验（Choose Markdown Editing Experience）**对话框提供三种选择：**隐藏 Markdown 标记（Conceal Markdown markers）**对应**强烈**；**左右两种方式看起来都不错（Both the left and the right look correct）**对应**适中**；**显示 Markdown 标记（Show Markdown markers）**对应**温和**，而不是**无**。从低于 4.14.4 的版本升级时会再次显示选择框，但在确认选择前保留已保存的预设。以后可以随时通过工具栏菜单更改。参见 [4.14.4 版本说明](https://github.com/vnotex/vnote/releases/tag/v4.14.4)及[该版本的选择框与预设实现](https://github.com/vnotex/vnote/blob/v4.14.4/src/widgets/markdownviewwindow2.cpp)。

即使启用了标记隐藏，空的 Markdown 元素也会保持可见，避免在输入内容之前标记就消失（[4.15.1](https://github.com/vnotex/vnote/releases/tag/v4.15.1)）。自 [4.17.1](https://github.com/vnotex/vnote/releases/tag/v4.17.1) 起，在选中内部文本时输入格式标记会自动去除外层成对的行内标记（如 `**bold**`），并在表格预览中保留单元格选区。

使用**适中**预设时，在元素末尾继续输入，已显示的标记会保持可见。隐藏标记时，若只选中 `**bold**` 内的文字，替换后仍保留粗体。若从文字开头选到整个元素之后，或从元素之前选到文字末尾，复制、剪切或替换时会一并包含边界处的隐藏标记。参见[跨越隐藏标记的选区处理](https://github.com/vnotex/vtextedit/commit/f07fffc37214e5c72675b901623f6bbd8ef89402)。

## 选择整行 { #selecting-whole-lines }

单击行号可选中整行源码。在行号栏上下拖动可选中多行，按住 `Shift` 单击行号可扩展选区。[选区涉及的折叠区域会自动展开](https://github.com/vnotex/vtextedit/commit/8aaec392157360d6195de85149dc781d7914e977)。

## 实时预览 { #live-preview }

在编辑模式下，VNote 无需切到阅读模式即可预览富元素：

- **原位预览**把图片、数学公式、图表和表格等元素直接渲染在编辑器内、它们在文本中出现的位置。原位预览会随编辑器一同缩放；预览出现时其源码块会自动折叠——如果你手动展开，VNote 会尊重这一选择，不再自动折叠。
- **并排预览**在编辑器旁打开一个渲染面板，随你输入同步滚动，适合你希望一边写作一边看到完整结果时使用。

按笔记的需要选用；在 Markdown 编辑器工具栏的三点**菜单（Menu）**中切换**实时预览（Live Preview）**或**原地预览（In-Place Preview）**，即可分别显示或隐藏对应预览（自 [5.0.0](https://github.com/vnotex/vnote/releases/tag/v5.0.0) 起，两项开关状态均会跨会话持久化保存）。这是当前笔记的预览，并非第二个编辑器分组。

![Markdown 导览的源码位于左侧，右侧实时预览显示同一篇笔记的渲染效果](../assets/screenshots/demo-preview.webp){ .screenshot loading=lazy }

**交互式表格预览**默认启用：Markdown 表格会以可直接编辑的表格形式预览，单元格带语法高亮，可从其**表格**菜单进行行、列、对齐及**删除表格（Delete Table）**操作，支持带表格边框的**复制为 HTML（Copy as HTML）**（[4.17.0](https://github.com/vnotex/vnote/releases/tag/v4.17.0)），在最后一个单元格按 `Enter` 还会追加一行。自 4.20.0–4.22.0 起，还支持在单元格内粘贴或拖入图片（4.22.0 提供完整图片右键菜单）、插入链接并通过 `Ctrl+Click` 访问、用 `Alt+Enter` 插入 `<br>` 换行、移动/复制/剪切/粘贴行列以及调整整张表格大小，编辑长表格时会保持滚动位置。在编辑器或预览中选中文本时，另一侧会同步高亮匹配文本（4.21.0）。所有编辑都会写回 Markdown 源码。

**设置 → Markdown 编辑器**下有两个选项用于控制写回后的格式以及预览对源码的影响。**对齐表格源码（Align table source）**会把直接编辑的表格和通过预览改动的表格格式化为按列对齐的管道表格；已有表格只有在你编辑后才会重新格式化。**自动折叠已预览的块（Auto fold previewed blocks）**会在原位预览出现时折叠该块的源码；它要求启用文本折叠，关闭此选项也不会展开已经折叠的块。

在折叠块之后插入新行时，新行位于**整个块之后**，而不是隐藏的源码内部；Vi 与 VSCode 输入模式同样适用。VNote 4.15.2 还修复了折叠内容延伸到文档末尾时的光标跳动问题，[4.17.1](https://github.com/vnotex/vnote/releases/tag/v4.17.1) 进一步在折叠布局中收起已折叠预览块的标题行并以三个中点（`···`）显示。参见 [4.15.0](https://github.com/vnotex/vnote/releases/tag/v4.15.0)、[4.15.2](https://github.com/vnotex/vnote/releases/tag/v4.15.2) 及 [4.17.1 版本说明](https://github.com/vnotex/vnote/releases/tag/v4.17.1)。

大型笔记会渐进式渲染预览。屏幕外的表格会保留布局空间，仅在需要时构建；可见的图表预览会优先处理，阅读模式中的图表也会逐步显示。对于极端文档，表格单元格的语法高亮最多应用于 5000 个单元格；其余单元格和表格内容仍会正常渲染。

## 高亮评论 { #highlight-comments }

自 [4.20.0](https://github.com/vnotex/vnote/releases/tag/v4.20.0) 起，可在 Markdown 编辑模式、阅读模式与并排预览中为文本添加高亮与评论（自 4.21.0 起亦支持 [AsciiDoc](asciidoc.md)）。选中文本后，通过工具栏的**高亮（Highlight）**下拉按钮或右键菜单中的**高亮**（4.21.0）即可创建带评论的高亮。高亮会随编辑自动跟踪位置，且不修改笔记的 Markdown 源码或导出结果；它不同于 Markdown 的行内 `==标记==` 语法。若编辑导致评论脱离锚点，请在笔记中重新选中对应文本，然后点击该脱离评论上的**重新关联（Reattach）**按钮。笔记没有评论时，**批注**停靠面板不会自动弹出。

## 大纲

**大纲**停靠部件显示当前笔记的标题结构。它随你的写作而更新，并且完全可交互——点击任意标题即可直接跳转到该小节。在编辑模式下，它显示渲染后的标题文字而非原始 Markdown；当标签过长放不下时，面板还可以横向滚动。对于长笔记，大纲是移动位置和检查文档结构最快的方式。

在大纲中拖动标题可移动整个小节（包括子小节），VNote 会调整标题级别以保持层级关系。**设置 → Markdown 编辑器 → 阅读 → 标题折叠（Heading folding）**控制阅读模式和导出 HTML 中的标题折叠，默认开启；它与编辑器中的源码折叠相互独立。

使用视图工具栏的**思维导图（Mind Map）**（`Ctrl+G, F`）可通过导图在标题间跳转。在可写的 Markdown、Typst 和[富文本](rich-text.md)笔记中，还可以直接在[大纲思维导图](mind-maps.md#outline-mind-maps)中重命名有源映射的标题、添加标题或调整章节顺序。修改会应用到源笔记，而非单独的导图。

## 标题编号 { #heading-numbering }

自动编号分为两种，设置位于 **Markdown 编辑器**中：

- **阅读 → 自动章节编号（Auto Section Number）**从 4.15.0 起在新配置或设置缺失时默认关闭，已保存的偏好不变。启用后会为尚未编号的文档显示标题编号，不改动源码。大纲面板的自动编号仍默认开启。
- **编辑 → 自动章节编号（Auto Section Number）**默认关闭。开启后会在 **ATX 标题**（`# Heading`）源码中写入并维护编号，可能替换已有的数字前缀。它不会为 Setext 标题（用 `===` 或 `---` 作下划线）编号。空标题不参与源码编号计数。

两者与大纲共用 **设置 → 编辑器 → 章节编号模式（Section Number Pattern）**及**为章节编号检测一级标题（Detect Heading 1 for Section Number）**。后者默认开启：若文档开头只有一个一级标题，就把它视为标题而不编号；关闭后从第一个标题开始编号。

当前笔记视图的三点**菜单（Menu）**提供默认开启的**允许自动章节编号（Allow Auto Section Number）**，用于临时关闭该窗口的阅读、编辑及大纲自动编号，不改动已保存的全局设置。关闭时，仅还原当前编辑会话中由自动编号改动的源码前缀，不会清除所有手写编号；这些源码变动仍需保存。若提示无法还原，请让该笔记成为当前可编辑视图，再开启并关闭此选项重试。

这些默认值相互独立：参见该版本的 [Markdown 默认值](https://github.com/vnotex/vnote/blob/v4.15.2/src/core/markdowneditorconfig.h)、[大纲默认值](https://github.com/vnotex/vnote/blob/v4.15.2/src/core/widgetconfig.h)及[窗口级许可](https://github.com/vnotex/vnote/blob/v4.15.2/src/widgets/outlineprovider.h)。

## 演示模式 { #presentation-mode }

按 `F9` 将 Markdown 以幻灯片形式演示，按 `Escape` 退出。幻灯片使用内置的 reveal.js，可离线运行；笔记中的远程图片等资源仍需要网络。二级、三级标题划分幻灯片，三级标题幻灯片保留其父二级标题。使用左右方向键或空格翻页；内容过长时可在当前幻灯片内滚动，也可用上下方向键、`PageUp` 和 `PageDown` 滚动。演示不会改写笔记源码。

## 分离窗口 { #detached-windows }

视图不必一直留在主窗口中：

- 标签页右键菜单中的**分离（Detach）**（`Ctrl+G, Shift+D`）会把当前标签页移到独立的顶层窗口。
- 笔记本浏览器右键菜单中的**以分离方式打开（Open as Detached）**可直接在分离窗口中打开笔记。
- [命令行](../getting-started/command-line.md)选项 `--detached-view` 可从终端或脚本达成同样效果。

分离窗口带有**置顶（Stay on Top）**图钉（`F10`），可让它始终显示在其他窗口之上，方便你在别处工作时参考笔记或 [PDF](../managing-notes/pdf-viewer.md)。图钉旁的**附加到主窗口（Attach to Main Window）**会把其中所有标签页移到选中的主窗口分屏，同时保留未保存的编辑和撤销历史。将鼠标悬停在标签栏上可显示视图分屏角落的控件；标签位置保持不变，已打开的菜单仍可操作，控件隐藏时分离窗口快捷键也仍然有效。

关闭分离窗口会**关闭其中的标签页**，不再把它们放回主窗口。正常的保存确认仍然适用。分离标签页后，新窗口会激活，焦点会移到其编辑器。

## 主页标签页

VNote 启动时停留在[仪表盘](../getting-started/dashboard.md)主页标签页。当它是主区域中唯一的标签页时，在主区域打开文件会自动关闭它，免得留下一个无用的占位；而在分离窗口中打开文件则不会影响它。主区域再次清空时，主页标签页会重新出现。此行为无需配置。

## 重新加载

笔记可能在磁盘上发生变化——同步、其他编辑器或脚本都可能改动它。VNote 会检测到变化并重新加载缓冲区，之后光标位置会被恢复。手动重新加载、修改笔记编码，以及窗口重新获得焦点时的重新同步，同样会恢复光标位置。

## 标签页、分屏与导航 { #tabs-splits-and-navigation }

- **标签页**——笔记以标签页形式在内容区打开，你可以同时保留多篇并在它们之间切换。标签栏超出可见范围时，鼠标滚轮会滚动标签页，而不切换当前文档。
- **分屏**——把内容区分成并排的多个视图，用于对比两篇笔记，或在编辑一篇时参考另一篇。
- **快速跳转**——借助大纲、[搜索](../search/index.md)、[统一入口](../search/united-entry.md)和[历史](../managing-notes/quick-access-history.md)快速移动，在大型笔记本中尤为有用。
- **继续浏览**——在笔记本浏览器或文件列表中按 `Shift+Enter` 打开选中的笔记，键盘焦点仍留在列表中，可用方向键选择下一篇。若想在新标签页中打开，请按 `Ctrl+Enter`。

右键点击主窗口中的普通标签页，选择**固定标签页（Pin Tab）**。固定的标签页集中排列在所在分屏的最前面，不显示关闭按钮，也不会被批量关闭或复用。要关闭它，先点击标签页上的图钉或选择**取消固定标签页（Unpin Tab）**。重启后，VNote 会分别恢复各工作区的固定状态。主页、分离窗口和预览标签页不提供固定操作。参见[标签页控件](https://github.com/vnotex/vnote/blob/v4.19.0/src/widgets/viewsplit2.cpp)。

**设置 → 笔记管理 → 总是在新标签页中打开笔记（Always open notes in new tabs）**控制普通笔记的打开方式。关闭后可复用当前未固定的标签页；激活笔记时按住 `Ctrl` 可请求新标签页。替换时兼容的编辑器会保留缩放与布局偏好，但新文档有自己的编辑历史；未保存的修改与批注仍需确认。分离窗口和链接预览的打开不会替换主标签页。

重新打开文件时，可以从上次离开的位置继续。即使两个分屏显示同一文件，恢复分屏时也会分别还原各自的位置。若无分屏记录，则使用该文件上次处于活动状态时的位置。Markdown 和 Typst 分别记住源码与阅读位置。通过标题链接或搜索结果打开时，指定的目标优先。受保护笔记、临时预览、虚拟文档和仅驻留内存的文档不会保存位置。自 [4.22.0](https://github.com/vnotex/vnote/releases/tag/v4.22.0) 起，可使用 `Alt+Left` / `Alt+Right` 在窗口内位置历史中前后跳转，并使用 `Ctrl+Up` / `Ctrl+Down` 在任意视图窗口中滚动内容。

隐藏的 Markdown 网页视图默认在 **5 分钟**后释放。**设置 → Markdown 编辑器 → 阅读 → 卸载不活跃网页视图的等待时间（Unload inactive web view after）**接受 **0–1440 min**，**0 / 从不（Never）**表示不卸载。返回时会重新加载当前预览，不丢失未保存的源码或撤销历史。

![内容区被拆分为并排的多个视图](../assets/screenshots/splits.webp){ .screenshot loading=lazy }

标签页右键菜单中的**全部保存（Save All）**可保存所有已修改的笔记。视图工具栏保留**大纲**和**查找替换**，次要操作移入三点**菜单（Menu）**。导航模式可访问可见分屏中的 Markdown 内容，支持编辑和阅读模式。

## 链接预览 { #link-previews }

在 Markdown 编辑模式或[富文本](rich-text.md)中，**Ctrl+单击**会跳转链接；普通单击只移动光标。启用**设置 → 编辑器 → 在浮层中预览链接（Preview links in an overlay）**后，目标可解析到**已打开笔记本**的受支持本地文件链接会在当前笔记上方打开，不必离开源笔记。Markdown 链接若指向已打开笔记本之外的文件，则可能在本地文件警告确认后交给系统应用打开；独立文件旁的同级文件不会自动成为 VNote 预览。

浮层使用该文件通常对应的内置编辑器或查看器：可写的 Markdown、纯文本、富文本、Typst 和思维导图可以编辑，PDF 与图片仍然只读。外部网页不会作为可编辑笔记嵌入；文件关联和受保护笔记的授权规则仍然适用。受保护 Markdown 中的链接仅能打开已索引的笔记本笔记。

链接右键菜单中的**打开链接（Open Link）**会绕过预览：在 VNote 内打开文件时始终使用新标签页，不受**总是在新标签页中打开笔记**设置影响。Markdown、Typst、思维导图和[富文本](https://github.com/vnotex/vnote/blob/v4.19.0/src/widgets/richtextviewwindow.cpp)共用这一右键菜单行为；外部目标仍由系统应用打开。点击浮层外的源笔记背景，或使用**关闭预览（Close Preview）**，即可关闭浮层；未保存的编辑仍会触发正常的关闭确认。

在 Markdown **编辑模式**中，裸 URL 也会在右键菜单中提供**打开链接（Open Link）**与**复制链接（Copy Link）**。这些操作使用解析后的链接目标，而不是任意选中的文本；代码内形似 URL 的文本不在此列（[4.15.2](https://github.com/vnotex/vnote/releases/tag/v4.15.2)）。

浮层中的**在标签页中打开（Open in Tab）**按钮会把预览标签页移入源笔记所在的工作区（也支持分离的源工作区）。它保留现有编辑器、草稿和撤销历史，而非重新打开文件。如需替换重复标签页，VNote 会遵循**保存（Save）**、**丢弃（Discard）**和**取消（Cancel）**的选择；取消不会默默丢弃预览。

![本地 Markdown 链接在源笔记上方的可编辑预览中打开](../assets/screenshots/link-preview.webp){ .screenshot loading=lazy }

Windows 上的 VNote 4.12，英文界面，使用合成示例笔记。上方示例笔记本截图仍来自 VNote 4.9.1。

Markdown、Typst 和思维导图的各个链接打开路径共用已记住的警告选择。本地文件警告与自定义协议/外部链接警告各自提供**不再询问（Never Ask）**，并分别保存偏好：关闭一种不会关闭另一种。这些选择不会绕过受保护笔记的解锁、授权、锁定或其他受保护内容的安全限制。参见[设置](../customization/settings.md#markdown-safety-and-math)。

## 插入链接 { #insert-link }

自 [4.17.0](https://github.com/vnotex/vnote/releases/tag/v4.17.0) 起，**插入链接（Insert Link）**对话框默认聚焦**网址（Url）**输入框（位于**文本（Text）**上方），支持行内候选搜索以及文件/文件夹组合浏览：

- 在**网址**中输入关键词可搜索当前笔记本的笔记和文件夹，输入 `@` 可切换到其他已打开的笔记本搜索。
- 输入 `!` 可搜索当前笔记的附件；若无匹配项，输入新文件名即可创建并链接新附件。
- 输入尚不存在的笔记路径时，确认后会自动创建该笔记及缺失的父文件夹；新建的链接目标会在可编辑预览中打开（4.20.0）。
- 在候选列表中按 `Tab` 可原地自动补全；补全文件夹时会自动列出其子项。在手动修改链接**文本**之前，文本会随自动补全的 URL 变化保持同步。

若要直接链接到某个章节，而不是笔记开头，请在**网址**中使用[标题搜索](https://github.com/vnotex/vnote/releases/tag/v4.18.0)：

1. 输入 `#` 搜索当前笔记。若要搜索另一篇笔记，先选中或补全文件，再追加 `#`（如 `guide.md#`）。
2. 在 `#` 后输入标题或主题的一部分来筛选候选项。选中结果后，VNote 会填入锚点；若未手动编辑**文本**，还会自动填入标题（自 4.22.0 起，本文件标题链接会自动去除标题前缀的章节编号）。例如，输入 `guide.md#beta` 并选择 **Beta Details**，即可得到 `guide.md#beta-details`。

支持标题搜索的目标包括 Markdown 标题、[AsciiDoc](asciidoc.md) 标题、[富文本](rich-text.md)标题（4.22.0）、[Typst](typst.md) 标题和[思维导图](mind-maps.md)节点（导图使用节点 ID，而不是主题文字）。受保护笔记不提供标题搜索。以编辑模式打开 Markdown 笔记时，VNote 会等标题列表就绪后再跳转到锚点。

## 链接关系图与笔记链接 { #links-graph }

打开**链接关系图（Links Graph）**可以查看笔记间的关联，不会改动笔记。VNote 通过笔记本元数据跟踪 Markdown、[AsciiDoc](asciidoc.md)（4.20.0）、思维导图、Typst、TODO 和[富文本](rich-text.md)笔记中的链接，可在**设置 → 快捷键**中为 `LinksGraph` 指定自定义快捷键（4.20.0）。

- 从视图工具栏打开**链接关系图**可查看当前笔记的入链与出链。点击节点可逐跳展开相邻笔记，选中链接箭头可按需加载源码片段并跳转到精确的引用位置。
- 当关系图中存在无法解析的目标时，不可用目标横幅提供**详情（Details）**和**关闭（Close）**按钮（[4.17.0](https://github.com/vnotex/vnote/releases/tag/v4.17.0)）。
- 为保持编辑与自动保存流畅，常规保存与自动保存已与笔记链接快照解耦（[4.16.1](https://github.com/vnotex/vnote/releases/tag/v4.16.1)）：笔记链接会在缓冲区关闭、替换以及打开**链接关系图**时同步。笔记链接修复审核会忽略仅格式变更的修订，链接数据库出错时会提示重建数据库。

## 复制与粘贴 { #rich-text-and-html-paste }

除了普通的复制和粘贴，Markdown 编辑器还提供若干用于在 VNote 内外搬运内容的辅助功能：

- **从剪切板插入（Insert From Clipboard）**——粘贴一个 URL 时，VNote 不会直接插入裸文本，而是询问你希望以何种方式插入。**插入为链接**会把它包装成 Markdown 链接，**插入为文本**则原样粘贴；当该 URL 指向图片、本地文件，或可作为附件添加到笔记的文件时，还会出现更多选项。
- **交叉复制（Cross Copy）**——在**阅读模式**下，选中已渲染的内容，从右键菜单中使用**交叉复制**，即可将其作为针对特定目标应用优化过的富文本复制。VNote 会按目标改写底层 HTML——可选项包括**无背景**、**Evernote**、**OneNote**、**Microsoft Word**、**微信公众号编辑器**和**原始 HTML**——从而在粘贴到该应用时保留格式。
- **解析为 Markdown 并粘贴（Parse to Markdown and Paste）**——当剪贴板中含有 HTML（例如从网页复制的内容）时，从编辑器的右键菜单中使用**解析为 Markdown 并粘贴**（默认 `Ctrl+G, Ctrl+P`），即可把该 HTML 转换为 Markdown 并插入。如果在[设置](../customization/settings.md)中启用了**在“解析为 Markdown 并粘贴”时将图片抓取到本地**，粘贴内容中的远程图片会被下载到笔记的附件中，并改写其链接。

HTML 转 Markdown 粘贴会保留预格式化及带类名提示的代码块，包括缩进、语言提示和内嵌围栏，不复制代码块控件，也不吞掉周围正文（4.13）。粘贴到 Markdown 时会以 HTML 形式保留包含合并单元格的表格（4.21.0），自动合并相邻行内格式片段，并在执行**解析为 Markdown 并粘贴**期间于状态栏显示进度提示（4.22.0）。公式粘贴优先使用 KaTeX/MathML HTML 中注解的 TeX，缺少注解时从受支持的 MathML 恢复，支持将 Microsoft Word 的 **OMML** 公式转换为 TeX（4.22.0），并保留行内/独立显示方式，不重复插入渲染文本。公式粘贴方法参见[数学与图表](math-and-diagrams.md#pasting-formulas)。

![「从剪切板插入」弹窗，可选择插入为链接或插入为文本](../assets/screenshots/link-insert.webp){ .screenshot loading=lazy }

## 选区快捷操作 { #selection-actions }

自 [5.0.0](https://github.com/vnotex/vnote/releases/tag/v5.0.0) 起，在 Markdown、[AsciiDoc](asciidoc.md)、[Typst](typst.md)、[富文本](rich-text.md)或[纯文本](text.md)编辑器中选中文字并右键点击，可使用两项快速提取操作：

- **提升为附件（Promote as Attachment）**——在支持附件的可写缓冲区中可用。输入附件文件名（默认预填当前文件后缀，且拒绝 `comments.json` 等保留名称），即可将选中内容保存为笔记附件，并用指向该附件的链接替换原选区。在[加密笔记](../managing-notes/encrypted-notes.md)中，对话框会提示附件将以未加密方式保存。
- **添加为 TODO（Add as TODO）**——在不删除原选区的前提下，向[仪表盘 TODOs 便签](../getting-started/dashboard.md#todos-sticker)配置的 `.todo` 文件（未配置时自动解析默认 `My TODOs.todo`）创建一条或多条任务。可在确认前编辑任务标题（多行选区会询问按行创建多条任务还是合并为一条），选择目标列表与可选截止日期；每条新建任务会自动附带 `来源：[file](link)`（英文界面为 `Source: [file](link)`）回链备注。从加密笔记创建的任务（含来源链接）会以明文存储在 `.todo` 文件中。

## 嵌入式 Markdown 编辑 { #embedded-markdown-editing }

可编辑的嵌入式 Markdown 输入区域（包括 [TODO 任务备注](../productivity/todo-planner.md)）提供共享格式工具栏、可配置的编辑快捷键，以及**打开链接（Open Link）**与**复制链接（Copy Link）**右键处理（[4.17.0](https://github.com/vnotex/vnote/releases/tag/v4.17.0)）。无需另开 Markdown 文档，即可插入标题、强调、高亮、列表与检查列表、代码、引用、链接和表格。除明确要求显示原始源码的区域外，这些区域会沿用你的[标记隐藏](#markers-concealment)预设。只读区域会隐藏工具栏并停用格式快捷键。参见[键盘快捷键](../customization/keyboard-shortcuts.md)及[嵌入式编辑器](https://github.com/vnotex/vnote/blob/v4.19.0/src/widgets/editors/simplemarkdowneditor.cpp)。

## 日常编辑

编辑器支持常见的基本功能——撤销/重做、笔记内查找与替换、复制/粘贴——以及你将在后续页面见到的 VNote 专属加速器：

- [Markdown 语法](markdown-syntax.md)：VNote 能识别的格式。
- [图片与图床](images-and-image-host.md)：粘贴与管理图片。
- [数学与图表](math-and-diagrams.md)：公式与图表。
- [Typst](typst.md)：原生排版文档与 PDF 预览。
- [片段](snippets.md)与[模板](templates.md)：避免重复输入。
- [Vi 模式](vi-mode.md)：模式化、以键盘驱动的编辑。

几乎每个操作都有键盘快捷键；参见[键盘快捷键](../customization/keyboard-shortcuts.md)，让双手无需离开键盘。
