# VNote

**一个舒适的笔记平台。**

VNote 是一款免费、开源的笔记应用，致力于让记录、整理和探索笔记变得简单而愉快。

[开始使用](getting-started/index.md){ .md-button .md-button--primary }
[从 Gitee 下载 VNote](https://gitee.com/vnotex/vnote/releases){ .md-button }
[下载 VNote](https://github.com/vnotex/vnote/releases/latest){ .md-button }

![VNote 主窗口](assets/screenshots/main.webp){ .screenshot }

!!! info "适用于 VNote 5.0.0 的文档"
    本指南适用于 [VNote 5.0.0](https://github.com/vnotex/vnote/releases/tag/v5.0.0)，并保留自 4.13.0 起的升级说明。升级时，请查看[平台要求](getting-started/installation.md#requirements)、[Aurora Light 默认主题迁移](customization/themes-and-styles.md#themes)、[默认打开模式重置](editing/editor-basics.md#edit-mode-and-read-mode)、[剪贴板图片默认格式](editing/images-and-image-host.md)、[笔记本任务信任](productivity/tasks.md)和[加密笔记格式变化](managing-notes/encrypted-notes.md)。

## 近期版本 { #recent-releases }

| 稳定版本 | 主要变化与使用指南 |
| --- | --- |
| [5.0.0](https://github.com/vnotex/vnote/releases/tag/v5.0.0) · 2026-12-31 | 新增 [Momo](productivity/momo.md)（`.momo`）闪念速记笔记（含速记/浏览模式）与[仪表盘 Momo 便签](getting-started/dashboard.md#momo-sticker)；编辑器新增[**提升为附件**与**添加为 TODO**](editing/editor-basics.md#selection-actions)选区操作并将**高亮**右键菜单独立分组；[TODO 规划器](productivity/todo-planner.md)支持多行粘贴批量添加任务、**移除截止日期**及**复制标题**；持久化 Markdown 与 [Typst](editing/typst.md) 的实时预览与原地预览开关并优化 Markdown 预览初始分栏；[富文本](editing/rich-text.md)新增**移除链接**并优化格式与代码块复制粘贴；设置中新增**浏览在线主题**按钮、修复所有主题的标签栏滚动箭头并将 [LaTeX 主题](customization/themes-and-styles.md#latex-light-and-latex-dark)移出内置包；新增 [2026 年度回顾](getting-started/dashboard.md#toolbar-and-menus)报告；启用全新书法风格应用图标；修复 Git 同步重启后继续变基、Windows 更新器临时网络错误重试、`wkhtmltopdf` 代码块背景保留、外部文件重新打开与可移植快捷键解析，以及统一入口在窗口最小化/失焦时自动隐藏。 |
| [4.22.0](https://github.com/vnotex/vnote/releases/tag/v4.22.0) · 2026-12-27 | 新增 [Aurora Light 与 Aurora Dark](customization/themes-and-styles.md#themes) 主题并将 Aurora Light 设为默认主题，更快更流畅的 Markdown 读写切换，统一的 [ImageViewer 图片浮层](editing/images-and-image-host.md#viewing-images)（支持 GIF 动图与 `Ctrl+Click` 查看），Word OMML 公式粘贴，VB.NET/VBA 代码高亮，富文本 `#` 标题搜索，`Alt+Left`/`Alt+Right` [位置历史导航](customization/keyboard-shortcuts.md)，`Ctrl+Up`/`Ctrl+Down` 滚动，以及笔记本资源管理器**全部收起**按钮。 |
| [4.21.0](https://github.com/vnotex/vnote/releases/tag/v4.21.0) · 2026-12-24 | 在[标签](managing-notes/tags.md)面板与搜索中支持 Markdown 行内 `#标签` 与 YAML frontmatter 标签及 `Ctrl+N` 标签补全，推出独立命令行客户端 [`vnote-cli`](productivity/vnote-cli.md)（支持 IPC、HTTP、离线本地访问与 JSON RPC），支持从本地目录或 GitHub/Gitee [安装与更新主题](customization/themes-and-styles.md#add-a-theme)，表格行列移动/复制/剪切/粘贴与调整表格大小，AsciiDoc 高亮评论，Vi `:s` 替换，以及“计划”视图快速添加默认今天截止。 |
| [4.20.0](https://github.com/vnotex/vnote/releases/tag/v4.20.0) · 2026-12-20 | 新增原生 [AsciiDoc](editing/asciidoc.md) 笔记（含独立四档标记隐藏预设、图表与原生导出）、Markdown [高亮评论](editing/editor-basics.md#highlight-comments)、交互式表格图片与链接编辑、[TODO 规划器](productivity/todo-planner.md)任务备注图片与归档资源迁移、富文本标题编号与**清除格式**、Typst 格式化工具栏以及可自定义的链接关系图快捷键。 |
| [4.19.0](https://github.com/vnotex/vnote/releases/tag/v4.19.0) · 2026-12-17 | 新建[富文本笔记](editing/rich-text.md)、[自定义快捷键](customization/keyboard-shortcuts.md)、[固定标签页与恢复阅读位置](editing/editor-basics.md#tabs-splits-and-navigation)，以及通过[统一入口](search/united-entry.md)浏览当前文件夹。另有 [TODO 规划器](productivity/todo-planner.md)和[思维导图](editing/mind-maps.md)改进、WaveDrom 安全修复及 [Windows ARM64 压缩包](getting-started/installation.md)。 |
| [4.18.0](https://github.com/vnotex/vnote/releases/tag/v4.18.0) · 2026-12-13 | [插入链接时搜索标题](editing/editor-basics.md#insert-link)、跳转到 Typst 标题和思维导图节点、配置 [WebDAV 集合接管与 TLS 选项](managing-notes/notebook-sync.md)、在[笔记本路径](managing-notes/notebooks-folders-notes.md)中使用变量，以及在 Windows 上下载[导出工具](productivity/export.md#windows-tools)。 |
| [4.17.1](https://github.com/vnotex/vnote/releases/tag/v4.17.1) · 2026-12-10 | 折叠预览块标题行收起并以 `···` 显示，选中内部文本输入格式标记时自动去除外层行内标记并保留表格单元格选区，修复围栏代码块高亮越界和资源管理器嵌套文件夹重载问题，并改善 Windows 10 1903 以下版本的打包兼容性。 |
| [4.17.0](https://github.com/vnotex/vnote/releases/tag/v4.17.0) · 2026-12-09 | 智能[插入链接](editing/editor-basics.md#insert-link)对话框（`@`、`!`、`Tab` 自动补全与直接创建笔记），将基于元数据的[链接关系图](editing/editor-basics.md#links-graph)扩展至 Markdown、思维导图、Typst 和 TODO 笔记，[TODO 规划器](productivity/todo-planner.md)新增报告视图、复制/导出与精简工具栏，[搜索面板行内结果](search/search-panel.md)、快速访问代码片段变量、日历**今天**按钮以及 macOS 访达 / `open -a` 支持。 |
| [4.16.1](https://github.com/vnotex/vnote/releases/tag/v4.16.1) · 2026-12-04 | 更快的 Markdown 视图打开速度（按需延迟加载库与热视图池）、解耦笔记链接同步与自动保存重试上限、以原生 KSyntax 高亮取代 Prism、可交互的[链接关系图](editing/editor-basics.md#links-graph)预览、共享[导出自定义样式](productivity/export.md#custom-export-styles)以及原生 Linux ARM64 AppImage（基于 [v4.16.0](https://github.com/vnotex/vnote/releases/tag/v4.16.0) 标签）。 |
| [4.15.2](https://github.com/vnotex/vnote/releases/tag/v4.15.2) · 2026-11-26 | [TODO 规划器](productivity/todo-planner.md)修复跨午夜状态、支持切换详情并记住排序方式；为裸 URL 提供[打开链接和复制链接](editing/editor-basics.md#link-previews)；新配置及设置缺失或无效时，剪贴板图片默认使用[无损 PNG](editing/images-and-image-host.md)，已有 JPEG 选择仍使用 JPEG，质量提高到 100；添加文件类型图标并恢复 Pure 主题树形连接线。 |
| [4.15.1](https://github.com/vnotex/vnote/releases/tag/v4.15.1) · 2026-11-23 | [默认以编辑模式打开](editing/editor-basics.md#edit-mode-and-read-mode)：从低于 4.15.1 的版本升级时重置旧偏好一次，之后保存的阅读模式选择仍被保留。统一[输入模式设置](customization/settings.md)、使用内置[搜索](search/search-panel.md)，并可在规划器和[仪表盘](getting-started/dashboard.md)中直接切换“我的一天”归属。 |
| [4.15.0](https://github.com/vnotex/vnote/releases/tag/v4.15.0) · 2026-11-19 | 基于 Markdown 的原生 [TODO 规划器](productivity/todo-planner.md)，支持列表、分组、我的一天、截止日期及归档；新增[仪表盘 TODOs 贴纸](getting-started/dashboard.md)；Markdown [阅读模式编号默认关闭](editing/editor-basics.md#heading-numbering)；手动检查更新可触发 [Windows 立即更新](getting-started/installation.md#explicit-windows-updates)，并在确认后清理更新备份。 |
| [4.14.4](https://github.com/vnotex/vnote/releases/tag/v4.14.4) · 2026-11-12 | 四种[标记隐藏预设](editing/editor-basics.md#markers-concealment)、三种 Markdown 编辑体验、用于[大纲思维导图](editing/mind-maps.md#outline-mind-maps)的 `Ctrl+G, F` 快捷键，以及仅有一个方案时直接创建[快速笔记](productivity/quick-note.md)。 |
| [4.14.2](https://github.com/vnotex/vnote/releases/tag/v4.14.2) · 2026-11-10 | [笔记本任务](productivity/tasks.md)的本机信任授权、Windows [阅读/编辑右键菜单](managing-notes/file-types.md)、经过认证的[增量更新](getting-started/installation.md#explicit-windows-updates)，以及[附加到主窗口](editing/editor-basics.md#detached-windows)。 |
| [4.14.1](https://github.com/vnotex/vnote/releases/tag/v4.14.1) · 2026-11-08 | 通过[大纲思维导图](editing/mind-maps.md#outline-mind-maps)编辑 Markdown 及具有可靠源映射的 Typst 标题，保存与撤销/重做均与源文档联动。 |
| [4.14.0](https://github.com/vnotex/vnote/releases/tag/v4.14.0) · 2026-11-05 | 按笔记本授权、需主动启用的 [HTTP API](productivity/http-api.md)、保留公式的 [HTML 转 Markdown 粘贴](editing/editor-basics.md#rich-text-and-html-paste)，以及[统一入口](search/united-entry.md)的文件名搜索与显式 `>` 命令。 |
| [4.13.0](https://github.com/vnotex/vnote/releases/tag/v4.13.0) · 2026-11-02 | 与源文档绑定的大纲及节点备注预览、原生 [Typst HTML/PDF 导出](editing/typst.md#pdf-output-and-printing)、[按源类型导出](productivity/export.md)，以及共享[导出样式](customization/themes-and-styles.md#applying-export-styles)。 |

4.14.3 已取消发布（其改动包含在 4.14.4 中），4.16.0 由 4.16.1 替代。较早版本的截图会在说明中标明。

## 什么是 VNote？

无论是记录生活、构建个人知识库、整理学习笔记、撰写文档，还是梳理灵感与想法，VNote 都能为你提供一个舒适、统一的工作空间。

VNote 尤其擅长 **Markdown**，将强大的编辑体验与实用的笔记管理功能结合在一起。你还可以用 [**Momo**](productivity/momo.md) 随手记录闪念，编写原生 [**AsciiDoc**](editing/asciidoc.md) 与 [**Typst**](editing/typst.md) 文档，直接为[**富文本笔记**](editing/rich-text.md)排版，编辑**思维导图**和**纯文本文件**，使用 [**TODO 规划器**](productivity/todo-planner.md)管理任务，并通过 [`vnote-cli`](productivity/vnote-cli.md) 在终端自动化管理笔记本。

## 为什么选择 VNote

<div class="grid cards" markdown>

-   :material-pencil-outline:{ .lg .middle } __舒适地写作__

    ---

    无论是随手记下一个想法，还是撰写一篇长文，舒适的编辑体验都能让你把注意力放在内容本身。

-   :material-folder-multiple-outline:{ .lg .middle } __井井有条地管理笔记__

    ---

    通过笔记本和文件夹整理笔记。即使笔记越来越多，也能快速找到需要的内容。

-   :material-language-markdown:{ .lg .middle } __轻松使用 Markdown__

    ---

    自然地编写和预览 Markdown。无论你刚刚接触 Markdown，还是已经每天都在使用它，都能轻松上手。

-   :material-sitemap:{ .lg .middle } __用思维导图整理想法__

    ---

    直接创建和编辑思维导图，梳理想法之间的联系，让思路与知识结构一目了然。

-   :material-file-document-outline:{ .lg .middle } __不止于笔记__

    ---

    编辑纯文本文件，通过实时 PDF 预览撰写 Typst 文档，还可以直接阅读 PDF，无需频繁在多个应用之间切换。

-   :material-lock-outline:{ .lg .middle } __文件始终掌握在自己手中__

    ---

    内容保存在本地文件中，你可以使用熟悉的工具备份、移动和管理笔记本。

</div>

## 你的笔记，由你掌控

VNote 围绕本地文件构建，支持 Markdown、纯文本和 Typst 等开放格式，为你提供灵活的工作空间，让笔记始终由你掌控。

你可以从几篇 Markdown 笔记开始，逐渐建立自己的知识库；也可以用思维导图梳理想法，或者仅仅把 VNote 当作一个舒适、愉快的写作空间。

**VNote，为你的笔记、想法与知识提供一个长久的家。**

## 浏览文档

<div class="grid cards" markdown>

-   :material-rocket-launch-outline:{ .lg .middle } __快速开始__

    ---

    安装 VNote，记录第一篇笔记，并了解仪表盘。

    [:octicons-arrow-right-24: 快速开始](getting-started/index.md)

-   :material-notebook-outline:{ .lg .middle } __管理笔记__

    ---

    组织笔记本、文件夹和笔记；使用标签、同步、快速访问和历史记录。

    [:octicons-arrow-right-24: 管理笔记](managing-notes/index.md)

-   :material-pencil-outline:{ .lg .middle } __编辑__

    ---

    在 VNote 的各类编辑器中书写与排版——Markdown、富文本、Typst、数学公式、图表、片段、模板、思维导图和 Vi 模式。

    [:octicons-arrow-right-24: 编辑](editing/index.md)

-   :material-magnify:{ .lg .middle } __搜索__

    ---

    通过搜索面板和统一入口快速找到笔记。

    [:octicons-arrow-right-24: 搜索](search/index.md)

-   :material-lightning-bolt-outline:{ .lg .middle } __效率__

    ---

    使用 TODO 规划器安排一天，通过可执行任务自动化工作，并将笔记导出为其他格式。

    [:octicons-arrow-right-24: 效率](productivity/index.md)

-   :material-cog-outline:{ .lg .middle } __自定义__

    ---

    配置设置，应用主题与样式，并自定义键盘快捷键。

    [:octicons-arrow-right-24: 自定义](customization/index.md)

</div>

## 开源和自由

- 遵从 [GNU LGPLv3](https://opensource.org/licenses/LGPL-3.0) 开源协议。
- 由 Qt 和 C++ 提供强劲性能。
- 支持 Linux、Windows 和 macOS。

## 参与其中

- 在 [GitHub](https://github.com/vnotex/vnote) 上关注并 Star VNote。
- 通过 [GitHub Issues](https://github.com/vnotex/vnote/issues) 反馈问题。

!!! tip "需要帮助？"
    请查阅[帮助](help/index.md)章节，获取常见问题解答和数据迁移指南。
