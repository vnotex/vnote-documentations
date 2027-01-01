# 主题与样式

**主题**控制 VNote 的外观——界面、编辑器与阅读模式，以及代码块的语法高亮。VNote 自带若干主题，而且由于主题只是一个装着文件的文件夹，你可以复制一份并加以调整，把 VNote 变成你自己的样子。

## 主题 { #themes }

一个主题对应 `themes` 文件夹内的一个文件夹。通过主工具栏的**设置 → 主题**切换主题，也可以在设置标签页中管理外观。配置文件夹与主题文件夹的位置参见[设置](settings.md)。

![应用了 Pure 主题的主界面](../assets/screenshots/main-pure.webp){ .screenshot loading=lazy }

### 内置主题、Aurora 默认主题与即时切换 { #light-themes-and-live-switching }

自 [4.22.0](https://github.com/vnotex/vnote/releases/tag/v4.22.0) 起，VNote 内置了 **Aurora Light** 与 **Aurora Dark** 主题，并将 **Aurora Light** 设为新的默认主题。从低于 4.21.1 的版本升级且原先使用 **Pure** 主题的配置会自动迁移至 **Aurora Light**；其他已保存的主题选择保持不变。4.22.0 同时改善了 **Pure** 与 **Moonlight** 的 WCAG 对比度、焦点环和阅读模式 CSS。

其他内置浅色主题包括 **Pure**、**Pink Shock**、**Lucius**、**Dreamy（梦幻）**、**Jadeite（翡翠）**、**Solarized Light**、**Vue Light** 和 **VX Idea**；内置深色主题包括 **Aurora Dark**、**Moonlight**、**Everforest Dark**、**Solarized Dark**、**VSCode Dark** 和 **Vue Dark**。Lucius 采用柔和克制的浅色调，Jadeite 结合亚麻色与青绿色，Dreamy 采用受 Phycat Mauve 启发的浅色调色板，搭配淡紫背景、梅紫强调色与圆角渐变标题。

**Native** 主题的内容区域使用系统文字颜色，思维导图也不例外。切换主题会直接刷新已打开 Markdown 笔记的代码块、数学公式语法颜色及工具栏布局，无需重新打开，也不会丢失草稿、选区或撤销/重做历史。加密 Markdown 预览同样使用内置主题样式；其限制参见[加密笔记](../managing-notes/encrypted-notes.md)。

VNote 4.14.4 中，除 **Native** 外的内置主题使用更小的树形缩进和水平间距，同时保留行高。切回 Native 会恢复树形视图原有的间距。任务、搜索结果、设置和统一入口也采用了与笔记本、标签及大纲一致的展开/折叠动画。

自 4.15.0 起，节点浏览器树形视图中的计数徽章固定在可见区域的右边缘，网页滚动条的颜色和滑块宽度与原生控件一致，编辑器状态标签也使用当前主题颜色。4.15.2 中，**Pure** 重新显示树分支连接线，同时保留展开/折叠箭头。[4.17.0](https://github.com/vnotex/vnote/releases/tag/v4.17.0) 进一步优化了实时预览任务复选框与 **Pure** 主题，在 macOS 上优先使用系统原生界面字体、Menlo 代码字体和 PingFang SC 中文字体，并通过 `--vx-code-block-bg` 恢复了阅读模式代码块背景色。

### 笔记本项目颜色 { #notebook-item-colors }

要为笔记本导航中的笔记或文件夹着色，请使用其右键菜单中的**标记 → 文字色（Mark → Text）**或**标记 → 背景色（Mark → Background）**。这些菜单替代旧版的标记对话框，各提供 12 种色块。**自动（Auto）**仅清除所选的文字色或背景色覆盖，不重置另一种颜色。这里设置的是笔记本项目颜色，而非思维导图画布中主题的格式。

### LaTeX Light 与 LaTeX Dark（5.0.0 起移出内置主题包） { #latex-light-and-latex-dark }

在 VNote 4.22.0 及更早版本中，**LaTeX Light** 和 **LaTeX Dark** 作为内置主题提供纸墨衬线观感。它们不附带任何字体，会回退到系统中已有的字体；可选安装 **Latin Modern**（书写中文时加上 **Noto Serif CJK**）可获得预期效果。自 [VNote 5.0.0](https://github.com/vnotex/vnote/releases/tag/v5.0.0) 起，这两个主题不再随内置主题包分发，可通过 [`vnotex/vx-latex-theme`](https://github.com/vnotex/vx-latex-theme) 作为自定义主题安装。

### 添加、更新与删除主题 { #add-a-theme }

自 [4.21.0](https://github.com/vnotex/vnote/releases/tag/v4.21.0) 起，你可以直接在**设置 → 主题（Theme）**中安装和管理自定义主题：

- **添加（本地）：**选择**本地（Local）**并选取本地主题文件夹，将其复制到用户 `themes` 目录中。
- **添加（远程）：**选择**远程（Remote）**，选择 **Gitee** 或 **GitHub**，并按 `user/repo` 格式输入仓库（已登记的在线主题见[精选主题](awesome-themes.md)）。VNote 会显示下载进度对话框，覆盖已有自定义主题前会弹出确认。
- **更新（Update）：**更新所选远程主题仓库（自 4.22.0 起，若已安装提交已是最新则自动跳过下载）。
- **删除（Delete）：**删除所选自定义主题（内置主题不可删除；删除当前正在使用的主题时会回退至 **Aurora Light**）。对于远程安装的主题，删除操作会移除该仓库登记及该仓库安装的所有本地自定义主题——确认前请仔细核对确认列表。
- **浏览在线主题（Browse Online Themes）：**自 [5.0.0](https://github.com/vnotex/vnote/releases/tag/v5.0.0) 起，可直接在浏览器中打开对应语言的[精选主题](awesome-themes.md)页面。

如需手动基于现有主题制作自定义主题，可将主题文件夹复制到**用户配置**文件夹下的 `themes` 目录，重命名后按需编辑其中的文件。

### 主题里有什么

主题的关键文件：

- `palette.json`——主题的调色板；定义在整个主题中复用的颜色。
- `interface.qss`——一份 [Qt 样式表](http://doc.qt.io/qt-5/stylesheet-reference.html)，为每个控件设置样式；它使用 `palette.json` 中的颜色。
- `text-editor.theme`——文本、Markdown、[AsciiDoc](../editing/asciidoc.md) 和[富文本](../editing/rich-text.md)编辑器的样式（自 4.20.0 起包含独立 AsciiDoc 样式，自 4.21.0 起包含 `TableHeader` 样式）。富文本样式可参考 [Pure 主题](https://github.com/vnotex/vnote/blob/v4.22.0/src/data/extra/themes/pure/text-editor.theme)中 `richtext-styles` 下的 `CodeBlock`、`InlineCode`、`Blockquote` 和 `Link`。
- `web.css`——Markdown**阅读模式**的样式表。
- 自 4.16.0 起，阅读模式和独立导出中的代码块语法高亮改用基于主题的原生 **KSyntax** 配色，取代了旧版的 Prism `highlight.css`。
- `icons/`——可选的自定义图标文件夹。

## 自定义字体

### 阅读模式

阅读模式字体在 `web.css` 中设置。正文文本使用 `body` 上的 `font-family` 和 `font-size`：

```css
body {
    font-family: -apple-system, "Noto Sans", "Segoe UI", sans-serif;
    font-size: 16px;
    line-height: 1.5;
}
```

代码字体在 `code` 和 `pre code` 上设置：

```css
code {
    font-family: Consolas, Monaco, Monospace, Courier;
}
```

阅读模式代码块的背景色可在 `web.css` 中通过 `--vx-code-block-bg` 调整，语法配色则直接来自主题的原生 KSyntax 调色板，不再使用单独的 Prism `highlight.css`。

### 文本与 Markdown 编辑器

编辑器字体在 `text-editor.theme` 中设置。在编辑器的 `Text` 样式下设置 `font-family` 和 `font-size`：

```json
{
    "editor-styles": {
        "Text": {
            "font-family": "Consolas, Monaco, Monospace, Courier New",
            "font-size": 12
        }
    }
}
```

Markdown 编辑器有一个对应的 `markdown-editor-styles` 块。

### 界面字体

界面控件默认继承系统字体，除非在 `interface.qss` 中覆盖（内置主题未设置全局 `font-size`）。要更改界面字体（菜单、树、文件列表），请在 `interface.qss` 中添加 Qt 样式表规则。[Qt 文档](https://doc.qt.io/qt-5/stylesheet-examples.html)提供了许多示例。

```css
/* 主窗口与通用界面控件 */
QWidget { font-size: 12pt; }

/* 所有树视图与列表视图 */
QTreeView, QListView { font-size: 12pt; }

/* 笔记本节点浏览器树视图（合并模式，以及双栏模式的文件夹面板） */
vnotex--NotebookNodeView { font-size: 14pt; }

/* 双栏模式下的文件列表 */
vnotex--FileListView { font-size: 12pt; }

/* 同时作用于节点浏览器内的两个面板 */
vnotex--NotebookExplorer2 QTreeView,
vnotex--NotebookExplorer2 QListView { font-size: 12pt; }
```

节点浏览器字号说明：

- 在 `vnotex--NotebookNodeView` 中，文件夹的子项计数徽章会自动缩放为视图字号的 85%。
- 在 `vnotex--FileListView`（双栏模式）中，条目主标题使用视图字体的粗体，预览副标题自动比主标题小 `1pt`，标签徽章小 `2pt`。副标题与标签无法通过 QSS 单独设置字号。
- 为 `vnotex--FileListView` 设置 `font-size` 时请使用 `pt` 而非 `px`。使用像素字号会跳过 `-1pt` / `-2pt` 的递减计算，导致预览副标题和标签与主标题以相同字号渲染。

## 自定义图标

把图标文件放进主题的 `icons` 文件夹即可覆盖 VNote 的图标。图标文件名的完整列表参见 [VNote 4.19.0 源码中的 icons](https://github.com/vnotex/vnote/tree/v4.19.0/src/data/core/icons)。节点浏览器现使用基于上游 Tabler 图标的不同内置[文件类型图标](../managing-notes/file-types.md)。

一个典型的主题目录：

```
.
├── cover.png          （可选）
├── icons
│   ├── ***.svg
│   └── ***.svg
├── interface.qss
├── palette.json
├── text-editor.theme
└── web.css
```

一些常被替换的图标：

- **笔记：**`folder_node.svg`（文件夹）、`file_node.svg`（笔记）。
- **顶部菜单栏：**`new_note.svg`、`quick_access_menu.svg`、`united_entry.svg`、`expand.svg`、`settings.svg`、`task_dock.svg`、`split_menu.svg`、`search.svg`、`menu.svg`。
- **左侧导航栏：**`navigation_dock.svg`、`history_dock.svg`、`tag_dock.svg`、`search_dock.svg`、`snippet_dock.svg`。

## 添加树形分支连接线 { #tree-branch-connector-lines }

**Pure** 主题会在 `QTreeView` 控件（例如笔记本节点浏览器）中同时显示展开/折叠箭头与树形分支连接线。其他内置主题默认在 `QTreeView::branch` 上设置了 `border-image: none;`。要在其他主题中启用分支连接线（请先按[添加主题](#add-a-theme)的步骤将其复制到用户配置目录下的 `themes` 文件夹）：

1. **复制三个分支 SVG 文件**：从 [Pure 主题](https://github.com/vnotex/vnote/tree/v4.19.0/src/data/extra/themes/pure)中将以下三个文件复制到目标主题文件夹的**根目录**（与 `interface.qss` 同级，不要放进 `icons/`）：
   - `branch_line.svg`——用于下方仍有同级节点的祖先缩进列的竖向延续线（`|`）。
   - `branch_more.svg`——用于下方仍有同级节点的条目的 T 形连接线（`|-`）。
   - `branch_end.svg`——用于同级中最后一个子项的 L 形拐角线（`|_`）。

   这三个 SVG 使用适配浅色背景的固定颜色 `fill="#d0d0d0"`。对于深色或彩色主题，请打开这三个 SVG 文件，将 `fill="#d0d0d0"` 改为与主题树形背景协调的颜色。

2. **更新 `interface.qss` 中的 `QTreeView::branch` 规则**：用下面的样式片段替换原有的 `QTreeView::branch` 规则（原规则带有 `border-image: none;`），并保留目标主题根目录中原有的 `branch_closed.svg` 和 `branch_open.svg` 文件：

```css
/* Set branch background to match tree view */
QTreeView::branch {
    background-color: @widgets#qtreeview#bg;
}

QTreeView::branch:has-siblings:!adjoins-item {
    border-image: url(branch_line.svg) 0;
}

QTreeView::branch:has-siblings:adjoins-item {
    border-image: url(branch_more.svg) 0;
}

QTreeView::branch:!has-siblings:adjoins-item {
    border-image: url(branch_end.svg) 0;
}

QTreeView::branch:has-children:!has-siblings:closed,
QTreeView::branch:closed:has-children:has-siblings {
    image: url(branch_closed.svg);
}

QTreeView::branch:open:has-children:!has-siblings,
QTreeView::branch:open:has-children:has-siblings {
    image: url(branch_open.svg);
}
```

修改其他主题原有规则时，需要注意两处细节：

- 从 `:closed` 和 `:open` 规则中移除 `border-image: none;`，否则 Qt 会隐藏展开/折叠箭头背后的连接线。
- 将第三条选择器从 `QTreeView::branch:!has-children:!has-siblings:adjoins-item` 改为 `QTreeView::branch:!has-siblings:adjoins-item`，确保作为最后一个子项的文件夹也会显示 L 形连接线。

3. **重新加载主题**：在**设置 → 主题**中先切换到其他主题再切回，或使用 `--watch-themes` 启动 VNote（参见[命令行](../getting-started/command-line.md)）以实时预览修改效果。

## 自定义代码块语法高亮 { #code-block-syntax-highlighting }

Markdown 编辑模式、Markdown 阅读模式、独立导出以及纯文本编辑器中的代码块语法高亮均由 **KSyntaxHighlighting** 主题驱动。先按[添加主题](#add-a-theme)的步骤将一个主题复制到用户配置目录下的 `themes` 文件夹，再选择其他内置语法主题或提供自定义的 `.theme` 文件。

### 解析优先级

对于某个 VNote 主题文件夹，VNote 按以下顺序解析语法高亮主题：

1. **Markdown 笔记（编辑模式、阅读模式与导出）：**主题文件夹中的 `markdown-editor-highlight.theme` → `palette.json` 中的 `metadata.markdown-editor-highlight-theme` → 下方的文本编辑器回退项。
2. **纯文本 / 源码编辑器：**主题文件夹中的 `editor-highlight.theme` → `palette.json` 中的 `metadata.editor-highlight-theme` → KSyntaxHighlighting 默认的浅色或深色主题。

如果主题文件夹中存在 `markdown-editor-highlight.theme` 或 `editor-highlight.theme` 文件，它将优先生效，`palette.json` 中对应的元数据键会被忽略。

### 方式一：切换为其他内置 KSyntaxHighlighting 主题

如果不想自己编写配色文件，只需编辑自定义主题文件夹中的 `palette.json`，在 `metadata` 下设置 `editor-highlight-theme` 和/或 `markdown-editor-highlight-theme`（将 `markdown-editor-highlight-theme` 留空即可复用 `editor-highlight-theme`）。同时删除同一文件夹内的 `editor-highlight.theme` 或 `markdown-editor-highlight.theme`，以免覆盖 `palette.json` 的设置：

```json
{
    "metadata": {
        "editor-highlight-theme": "Catppuccin Latte",
        "markdown-editor-highlight-theme": "Catppuccin Latte"
    }
}
```

内置的 KSyntaxHighlighting 主题名称包括 `Breeze Light`、`Breeze Dark`、`Catppuccin Latte`、`Catppuccin Frappe`、`Catppuccin Macchiato`、`Catppuccin Mocha`、`Atom One Light`、`Atom One Dark`、`GitHub Light`、`GitHub Dark`、`Gruvbox Light`、`Gruvbox Dark`、`Solarized Light`、`Solarized Dark`、`Dracula`、`Ayu Light`、`Ayu Dark` 和 `Ayu Mirage`（完整列表参见 [vnotex/syntax-highlighting](https://github.com/vnotex/syntax-highlighting/tree/master/data/themes)）。

### 方式二：使用 `.theme` 文件自定义词法配色

若要精细调整各类语法词元（关键字、字符串、注释、数字、函数等）的颜色，可在主题文件夹根目录放置一份 KSyntaxHighlighting JSON 文件：`editor-highlight.theme`（同时作用于纯文本和 Markdown 编辑器，除非被后者覆盖）或 `markdown-editor-highlight.theme`（仅作用于 Markdown）。建议以现有内置文件作为模板，例如 [Dreamy 的 `editor-highlight.theme`](https://github.com/vnotex/vnote/blob/v4.19.0/src/data/extra/themes/dreamy/editor-highlight.theme)：

```json
{
    "metadata": {
        "revision": 1,
        "name": "My Custom Syntax"
    },
    "text-styles": {
        "Normal": { "text-color": "#333333", "selected-text-color": "#4a235a" },
        "Keyword": { "text-color": "#6a3f7a", "bold": true },
        "ControlFlow": { "text-color": "#6a3f7a", "bold": true },
        "Function": { "text-color": "#805700" },
        "Variable": { "text-color": "#365f91" },
        "String": { "text-color": "#326c4c" },
        "DecVal": { "text-color": "#96501b" },
        "Comment": { "text-color": "#6f6077", "italic": true }
    },
    "editor-colors": {
        "background-color": "#f5f5f5",
        "line-numbers": "#6f6077",
        "icon-border": "#f5f5f5",
        "separator": "#d0d0d0",
        "selection": "#c5cae9"
    }
}
```

`text-styles` 下的每一项都支持 `text-color`、`selected-text-color`、`background-color`、`selected-background-color`、`bold`、`italic`、`underline` 和 `strike-through`。与 `palette.json` 或 `text-editor.theme` 不同，高亮 `.theme` 文件由 KSyntaxHighlighting 直接读取，必须使用十六进制颜色值（`#rrggbb`），不支持 `@palette#...` 引用。

### 代码块背景、行号栏与字体

- **阅读模式与导出背景：**在 `web.css` 的 `body` 上设置 `--vx-code-block-bg`（例如 `--vx-code-block-bg: @palette#bg3_5;`）。未设置时，阅读模式会回退到当前语法主题中的 `editor-colors.background-color`。行号栏使用 `editor-colors.line-numbers`、`icon-border` 和 `separator`。
- **Markdown 编辑模式回退颜色与字体：**编辑模式下未指定语言的代码块颜色以及代码块字体来自 `text-editor.theme` 中的 `markdown-syntax-styles.FENCEDCODEBLOCK`。
- **重新加载修改：**在**设置 → 主题**中先切换到其他主题再切回，或使用 `--watch-themes` 启动 VNote（参见[命令行](../getting-started/command-line.md)）以实时预览修改效果。

## 应用导出样式 { #applying-export-styles }

Markdown 阅读模式的渲染与语法样式也驱动[导出](../productivity/export.md)；可在导出对话框中选择其他样式，或使用**跟随主题（Follow Theme）**选用当前主题的样式。可用控件取决于源类型：原生 Typst 和思维导图输出不使用 Markdown 渲染样式控件。

自 [VNote 4.13](https://github.com/vnotex/vnote/releases/tag/v4.13.0) 起，**用户配置**文件夹下提供独立、共享的 `web/css/export.css`，它不属于某个主题目录。在导出对话框中，**应用自定义样式（Apply custom styles）**复选框和**编辑（Edit）**按钮作为共享控件直接显示在 **HTML**、基于 HTML 的 **PDF** 以及启用了 **HTML 输入**的**自定义**导出中（4.16.0）。**导出前请保存样式表**；VNote 读取的是已保存的文件。升级时会保留已有的用户样式。

该样式表用于导出的 HTML，以及 PDF 或自定义转换的 HTML 输入。它**不**影响原生 Typst PDF、源文件副本，或接收原始源文件的自定义命令，对应的控件在这些目标中会自动隐藏。原生 Typst PDF 的页面布局和字体排版应在 Typst 源码中指定。
