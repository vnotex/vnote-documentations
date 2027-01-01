# 文件类型

VNote 的笔记就是磁盘上的文件，而 VNote 会根据扩展名识别若干内置文件类型。类型决定了用哪种编辑器或查看器打开文件，以及能否新建该类型的笔记。

## 支持的类型

| 类型 | 扩展名 | 打开方式 | 能否新建笔记？ |
|------|--------|----------|----------------|
| **Markdown** | `.md`、`.mkd`、`.rmd`、`.markdown` | Markdown 编辑器 | 可以 |
| **AsciiDoc** | `.adoc`、`.asciidoc`、`.asc` | [原生 AsciiDoc 编辑器与阅读视图](../editing/asciidoc.md) | 可以 |
| **Text（文本）** | `.txt`、`.text`、`.log`、许多源代码与配置文件后缀，以及任何被识别为纯文本的文件 | 文本编辑器 | 可以 |
| **Rich Text（富文本）** | `.vhtml` | [富文本编辑器](../editing/rich-text.md) | 可以 |
| **Mind Map（思维导图）** | `.mmm`（首选）、`.emind` | 原生思维导图编辑器 | 可以 |
| **Typst** | `.typst` | [原生 Typst 编辑器与 PDF 预览](../editing/typst.md) | 可以 |
| **TODO** | `.todo` | [原生 TODO 规划器](../productivity/todo-planner.md) | 可以 |
| **Momo** | `.momo` | [原生 Momo 闪念速记与浏览编辑器](../productivity/momo.md) | 可以 |
| **PDF** | `.pdf` | [内置 PDF 阅读器](pdf-viewer.md) | 不可以——仅供查看 |
| **Image（图片）** | 文件关联中配置的图片后缀，如 `.png`、`.jpg`、`.webp` 和 `.gif` | 只读图片查看器（自 4.22.0 起支持 GIF 动图播放） | 不可以——仅供查看 |
| **Others（其他）** | 其余任何文件 | 系统应用 | 可以——不会添加扩展名 |

Markdown 是核心笔记类型，享有 VNote 完整的编辑体验——参见[编辑](../editing/index.md)。文本与源代码文件在[文本编辑器](../editing/text.md)中打开；思维导图则是一种独立的可视化笔记类型，详见[思维导图](../editing/mind-maps.md)。

TODO 笔记提供基于 Markdown 的任务规划界面，自动保存独立于全局保存策略。自 [4.15.2](https://github.com/vnotex/vnote/releases/tag/v4.15.2) 起，节点浏览器使用基于 Tabler 图标的不同内置文件类型图标，让笔记类型更易区分。

![在 VNote 内置查看器中打开的 PDF](../assets/screenshots/pdf.webp){ .screenshot loading=lazy }

## 类型如何确定

对于普通的未加密文件，VNote 会将扩展名与上表逐一匹配。若某文件的扩展名不在表中，但其内容为纯文本，则会被当作 **Text** 文件处理，因此你可以直接打开并编辑它。自动识别出的文本和图片类型仍使用内置编辑器或查看器。其余情况归入 **Others（其他）**，改由系统应用打开，而非文本编辑器。恢复上次会话时，VNote 会跳过不支持的标签页，不会启动外部应用。此行为在 [4.14.0](https://github.com/vnotex/vnote/releases/tag/v4.14.0) 中变更。

若想用别的程序打开某个扩展名，可在**设置 → 文件关联 → 外部程序**中添加一条规则。你可以把某个后缀指向特定命令，或指向系统默认应用；此后 VNote 便会把这类文件交出去，而不再自行打开。各内建类型的后缀列表也在同一个设置页面中编辑；已有的自定义思维导图后缀会保留。

在外部程序的**命令**中，`%1` 表示文件路径，`%2` 表示行号，`%3` 表示列号。例如，如果系统路径中有 `code`，可用 `code --goto "%1:%2:%3"` 在 Visual Studio Code 中打开文件并跳转到相应位置。行号和列号从 1 开始，无法获取时默认为 1。[任务](../productivity/tasks.md)则使用 `${lineNumber}` 和 `${columnNumber}`。

在 Windows 上，同一设置页面还可为已应用的内置后缀管理当前用户的**使用 VNote 阅读（Read in VNote）**和**使用 VNote 编辑（Edit in VNote）**右键菜单项。参见 [Windows 右键菜单](../getting-started/installation.md#windows-context-menus)。

### 加密笔记的例外

捆绑笔记本可保护 Markdown、文本和思维导图笔记的正文。VNote 不支持加密 AsciiDoc、富文本、Typst、TODO 和 Momo 笔记。受保护的笔记不是供外部程序直接处理的普通明文文件：VNote 会先解锁，再根据受保护笔记的类型选择编辑器。不要通过重命名加密文件的扩展名来转换类型，也不要期待外部编辑器能读取其正文。支持的操作与保护范围参见[加密笔记](encrypted-notes.md)。

## 新建笔记

在**新建笔记**的**类型**下拉框中，可选择 **Markdown**、**AsciiDoc**、**Text**、**Rich Text**、**Mind Map**、**Typst**、**TODO**、**Momo** 或 **Others**。选择 **Others** 会创建一个不添加扩展名的文件。PDF 和 Image 是只读类型：请打开已有文件，而非新建这些类型的笔记。VNote 仍可将支持的笔记*导出*为 PDF——参见[导出](../productivity/export.md)与 [Typst](../editing/typst.md)。

由于一切皆为文件，你也可以把上述任意类型的文件放入磁盘上的笔记本文件夹中，VNote 会用对应的编辑器或查看器打开受支持的类型，并将 **Others（其他）**交给系统应用。
