# Themes & Styles

A **theme** controls how VNote looks — the interface, the editor and read mode, and the syntax highlighting of code blocks. VNote ships with several themes, and because a theme is just a folder of files, you can copy one and tweak it to make VNote your own.

## Themes

A theme corresponds to a folder inside the `themes` folder. Switch themes through **Settings → Themes** on the main toolbar, or manage appearance in the Settings tab. See [Settings](settings.md) for where the configuration and theme folders live.

![The main interface with the Pure theme applied](../assets/screenshots/main-pure.webp){ .screenshot loading=lazy }

### Built-in themes, Aurora default, and live switching { #light-themes-and-live-switching }

Since [4.22.0](https://github.com/vnotex/vnote/releases/tag/v4.22.0), **Aurora Light** and **Aurora Dark** are bundled, and **Aurora Light** is the new default theme. Profiles upgrading from versions below 4.21.1 that used **Pure** migrate automatically to **Aurora Light**; any other saved theme choice is preserved. **Pure** and **Moonlight** also received improved WCAG contrast, focus rings, and reader CSS in 4.22.0.

Other built-in light themes include **Pure**, **Pink Shock**, **Lucius**, **Dreamy**, **Jadeite**, **Solarized Light**, **Vue Light**, and **VX Idea**; built-in dark themes include **Aurora Dark**, **Moonlight**, **Everforest Dark**, **Solarized Dark**, **VSCode Dark**, and **Vue Dark**. Lucius uses a restrained light palette, Jadeite combines linen and teal, and Dreamy uses a Phycat Mauve-inspired light palette with lavender surfaces, plum accents, and rounded gradient headings.

The **Native** theme follows system text colors for content, including mind maps. Switching themes refreshes Markdown code-block and math syntax colors and toolbar layouts in already-open notes without reopening them or discarding drafts, selection, or Undo/Redo history. Encrypted Markdown previews also follow the bundled theme styles; see [Encrypted Notes](../managing-notes/encrypted-notes.md) for their restrictions.

In VNote 4.14.4, bundled themes other than **Native** use smaller tree indentation and horizontal spacing while preserving row height. Returning to Native restores the trees' original spacing. Tasks, search results, Settings, and United Entry now use expansion/collapse animations consistent with Notebooks, Tags, and Outline.

Since 4.15.0, explorer-tree count badges stay at the visible right edge, web scrollbar colors and thumb widths match native widgets, and editor status chips use the active theme colors. In 4.15.2, **Pure** again shows tree branch connector lines alongside its expand/collapse arrows. In [4.17.0](https://github.com/vnotex/vnote/releases/tag/v4.17.0), live-preview task checkboxes and the **Pure** theme were polished, macOS uses platform-native UI fonts alongside Menlo for code and PingFang SC for CJK text, and read-mode code-block backgrounds are themed via `--vx-code-block-bg`.

### Notebook item colors { #notebook-item-colors }

To color a note or folder in notebook navigation, use its context menu **Mark → Text** or **Mark → Background**. These menus replace the old Mark dialog and each offer 12 color swatches. **Auto** clears only the selected text or background override; it does not reset the other color. These are notebook-item colors, not formatting for topics on a mind-map canvas.

### LaTeX Light and LaTeX Dark (removed from built-in bundle in 5.0.0) { #latex-light-and-latex-dark }

In VNote 4.22.0 and earlier, **LaTeX Light** and **LaTeX Dark** were bundled for a serif paper-and-ink look. No fonts are bundled with them: they fall back to system fonts you already have, and optionally installing **Latin Modern** (plus **Noto Serif CJK** for Chinese) gives the intended result. Since [VNote 5.0.0](https://github.com/vnotex/vnote/releases/tag/v5.0.0), both themes are no longer bundled and can be installed as custom themes from [`vnotex/vx-latex-theme`](https://github.com/vnotex/vx-latex-theme).

### Add, update, and delete themes { #add-a-theme }

Since [4.21.0](https://github.com/vnotex/vnote/releases/tag/v4.21.0), you can install and manage custom themes directly in **Settings → Theme**:

- **Add (Local):** choose **Local** and browse to a local theme folder to copy it into your user `themes` folder.
- **Add (Remote):** choose **Remote**, select **Gitee** or **GitHub**, and enter a repository in `user/repo` format (see [Awesome Themes](awesome-themes.md) for registered online themes). VNote downloads the theme with a progress dialog and prompts before overwriting existing custom themes.
- **Update:** updates the selected remote theme repository (skipping downloads when the installed commit is already up to date since 4.22.0).
- **Delete:** removes a selected custom theme (bundled themes cannot be deleted; deleting the active theme falls back to **Aurora Light**). For a remote theme installation, deleting removes the repository registration and all locally owned themes installed from that repository — review the confirmation list before proceeding.
- **Browse Online Themes:** since [5.0.0](https://github.com/vnotex/vnote/releases/tag/v5.0.0), opens the localized [Awesome Themes](awesome-themes.md) gallery directly in your browser.

To create your own theme from an existing one manually, copy a theme folder into the `themes` folder under your **user configuration** folder, rename it, and edit the files inside.

### What's in a theme

Key files of a theme:

- `palette.json` — the theme's palette; defines colors reused throughout the theme.
- `interface.qss` — a [Qt Style Sheet](http://doc.qt.io/qt-5/stylesheet-reference.html) that styles every widget; it uses the colors from `palette.json`.
- `text-editor.theme` — styles for the text, Markdown, [AsciiDoc](../editing/asciidoc.md), and [Rich Text](../editing/rich-text.md) editors (including `TableHeader` styles since 4.21.0 and dedicated AsciiDoc styles since 4.20.0). For Rich Text, see `CodeBlock`, `InlineCode`, `Blockquote`, and `Link` under `richtext-styles` in the [Pure theme](https://github.com/vnotex/vnote/blob/v4.22.0/src/data/extra/themes/pure/text-editor.theme).
- `web.css` — the style sheet for Markdown **read mode**.
- Code-block syntax highlighting in read mode and standalone exports uses native **KSyntax** tokens derived from the theme since 4.16.0 (replacing the legacy Prism `highlight.css` asset).
- `icons/` — optional folder of custom icons.

## Customizing fonts

### Read mode

Read-mode fonts are set in `web.css`. Body text uses `font-family` and `font-size` on `body`:

```css
body {
    font-family: -apple-system, "Noto Sans", "Segoe UI", sans-serif;
    font-size: 16px;
    line-height: 1.5;
}
```

Code fonts are set on `code` and `pre code`:

```css
code {
    font-family: Consolas, Monaco, Monospace, Courier;
}
```

Read-mode code-block background color can be themed via `--vx-code-block-bg` in `web.css`, while syntax token colors come from the theme's native KSyntax palette rather than a separate Prism `highlight.css` file.

### Text and Markdown editor

Editor fonts are set in `text-editor.theme`. Set `font-family` and `font-size` under the editor's `Text` style:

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

There is a parallel `markdown-editor-styles` block for the Markdown editor.

### Interface fonts

Interface widgets inherit the system default font unless overridden in `interface.qss` (the bundled themes do not set a global `font-size`). To change interface fonts (menus, trees, file lists), add Qt Style Sheet rules to `interface.qss`. The [Qt docs](https://doc.qt.io/qt-5/stylesheet-examples.html) have many examples.

```css
/* Main window and general interface widgets */
QWidget { font-size: 12pt; }

/* All tree and list views */
QTreeView, QListView { font-size: 12pt; }

/* Notebook explorer tree (Combined mode, and the folder pane in Two-Columns mode) */
vnotex--NotebookNodeView { font-size: 14pt; }

/* File list in Two-Columns mode */
vnotex--FileListView { font-size: 12pt; }

/* Both panes inside the notebook explorer */
vnotex--NotebookExplorer2 QTreeView,
vnotex--NotebookExplorer2 QListView { font-size: 12pt; }
```

Notes on explorer font sizing:

- In `vnotex--NotebookNodeView`, folder child-count badges automatically scale to 85% of the view's font size.
- In `vnotex--FileListView` (Two-Columns mode), each item's title uses the view's font in bold, while the preview subtitle is derived at `1pt` smaller and tag badges at `2pt` smaller. Neither the subtitle nor the tags can be sized independently in QSS.
- Use `pt` (not `px`) when setting `font-size` on `vnotex--FileListView`. Pixel-sized fonts bypass the `-1pt` / `-2pt` step-down, causing the preview subtitle and tag badges to render at the same size as the title.

## Customizing icons

Put icon files in a theme's `icons` folder to override VNote's icons. For the full list of icon file names, see the [icons in the VNote 4.19.0 source](https://github.com/vnotex/vnote/tree/v4.19.0/src/data/core/icons). Node explorers now use distinct built-in [file-type icons](../managing-notes/file-types.md), based on upstream Tabler artwork.

A typical theme directory:

```
.
├── cover.png          (optional)
├── icons
│   ├── ***.svg
│   └── ***.svg
├── interface.qss
├── palette.json
├── text-editor.theme
└── web.css
```

Some commonly replaced icons:

- **Notes:** `folder_node.svg` (folder), `file_node.svg` (note).
- **Top menu bar:** `new_note.svg`, `quick_access_menu.svg`, `united_entry.svg`, `expand.svg`, `settings.svg`, `task_dock.svg`, `split_menu.svg`, `search.svg`, `menu.svg`.
- **Left navigation bar:** `navigation_dock.svg`, `history_dock.svg`, `tag_dock.svg`, `search_dock.svg`, `snippet_dock.svg`.

## Adding tree branch connector lines { #tree-branch-connector-lines }

The **Pure** theme renders tree branch connector lines alongside expand/collapse arrows in `QTreeView` widgets (such as the notebook explorer). Other bundled themes set `border-image: none;` on `QTreeView::branch` by default. To add branch connector lines to another theme (start by copying it to your user `themes` folder as described in [Add a theme](#add-a-theme)):

1. **Copy the three branch SVG files** from the [Pure theme](https://github.com/vnotex/vnote/tree/v4.19.0/src/data/extra/themes/pure) into the **root** of your target theme folder (next to `interface.qss`, not inside `icons/`):
   - `branch_line.svg` — vertical continuation line for ancestor levels with siblings below (`|`).
   - `branch_more.svg` — T-junction for an item that has siblings below (`|-`).
   - `branch_end.svg` — L-corner for the last child in a group (`|_`).

   These SVGs use a fixed `fill="#d0d0d0"` stroke color tailored for light backgrounds. For dark or tinted themes, open each SVG and change `fill="#d0d0d0"` to a color that matches your theme's tree background.

2. **Update the `QTreeView::branch` rules in `interface.qss`:** replace the existing `QTreeView::branch` rules (which use `border-image: none;`) with the snippet below, keeping your theme's existing `branch_closed.svg` and `branch_open.svg` files in the theme root:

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

Notice two details when adapting another theme's existing rules:

- Remove `border-image: none;` from the `:closed` and `:open` rules; otherwise Qt suppresses the connector line behind the expand/collapse arrow.
- Change the third selector from `QTreeView::branch:!has-children:!has-siblings:adjoins-item` to `QTreeView::branch:!has-siblings:adjoins-item` so last-child folders also receive the L-corner connector.

3. **Reload the theme** by switching away and back under **Settings → Themes**, or launch VNote with `--watch-themes` (see [Command Line](../getting-started/command-line.md)) to preview edits live.

## Customizing code-block syntax highlighting { #code-block-syntax-highlighting }

Code-block syntax highlighting in Markdown edit mode, Markdown read mode, standalone exports, and the plain-text editor is driven by **KSyntaxHighlighting** themes. Start by copying a theme into your user `themes` folder (see [Add a theme](#add-a-theme)), then either pick a different built-in syntax theme or supply a custom `.theme` file.

### Resolution order

For a given VNote theme folder, VNote resolves syntax highlighting in this order:

1. **Markdown notes (edit mode, read mode, and exports):** `markdown-editor-highlight.theme` inside the theme folder → `metadata.markdown-editor-highlight-theme` in `palette.json` → the text-editor fallback below.
2. **Plain-text / source editor:** `editor-highlight.theme` inside the theme folder → `metadata.editor-highlight-theme` in `palette.json` → KSyntaxHighlighting's default light or dark theme.

If a `markdown-editor-highlight.theme` or `editor-highlight.theme` file exists in the theme folder, it takes precedence and the corresponding `palette.json` metadata key is ignored.

### Option 1: Switch to a built-in KSyntaxHighlighting theme

To switch without writing a color file, edit `palette.json` in your custom theme folder and set `editor-highlight-theme` and/or `markdown-editor-highlight-theme` under `metadata` (leave `markdown-editor-highlight-theme` empty to reuse `editor-highlight-theme`). Remove any `editor-highlight.theme` or `markdown-editor-highlight.theme` file in the same folder so it does not override `palette.json`:

```json
{
    "metadata": {
        "editor-highlight-theme": "Catppuccin Latte",
        "markdown-editor-highlight-theme": "Catppuccin Latte"
    }
}
```

Bundled KSyntaxHighlighting theme names include `Breeze Light`, `Breeze Dark`, `Catppuccin Latte`, `Catppuccin Frappe`, `Catppuccin Macchiato`, `Catppuccin Mocha`, `Atom One Light`, `Atom One Dark`, `GitHub Light`, `GitHub Dark`, `Gruvbox Light`, `Gruvbox Dark`, `Solarized Light`, `Solarized Dark`, `Dracula`, `Ayu Light`, `Ayu Dark`, and `Ayu Mirage` (see the full list in [vnotex/syntax-highlighting](https://github.com/vnotex/syntax-highlighting/tree/master/data/themes)).

### Option 2: Customize token colors with a `.theme` file

To fine-tune individual token colors (keywords, strings, comments, numbers, functions, etc.), place a KSyntaxHighlighting JSON file named `editor-highlight.theme` (for both editors unless overridden) or `markdown-editor-highlight.theme` (Markdown only) in the root of your theme folder. Use an existing bundled file such as [Dreamy's `editor-highlight.theme`](https://github.com/vnotex/vnote/blob/v4.19.0/src/data/extra/themes/dreamy/editor-highlight.theme) as a starting point:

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

Each entry under `text-styles` supports `text-color`, `selected-text-color`, `background-color`, `selected-background-color`, `bold`, `italic`, `underline`, and `strike-through`. Unlike `palette.json` or `text-editor.theme`, `.theme` highlight files are read directly by KSyntaxHighlighting and use literal hex colors (`#rrggbb`), not `@palette#...` references.

### Code-block background, gutter, and fonts

- **Read mode & export background:** Set `--vx-code-block-bg` on `body` in `web.css` (for example `--vx-code-block-bg: @palette#bg3_5;`). If unset, read mode falls back to `editor-colors.background-color` from the active syntax theme. The line-number gutter uses `editor-colors.line-numbers`, `icon-border`, and `separator`.
- **Markdown edit-mode fallback & font:** Unhighlighted code fences and code-block fonts in edit mode come from `markdown-syntax-styles.FENCEDCODEBLOCK` in `text-editor.theme`.
- **Reloading changes:** Switch away and back under **Settings → Themes**, or launch VNote with `--watch-themes` (see [Command Line](../getting-started/command-line.md)) to reload edits live.

## Applying export styles { #applying-export-styles }

Markdown read-mode rendering and syntax styles also drive [export](../productivity/export.md); select different styles in the export dialog or use **Follow Theme** to choose the active theme's styles. Available controls depend on the source type: native Typst and mind-map output do not use the Markdown rendering-style controls.

Since [VNote 4.13](https://github.com/vnotex/vnote/releases/tag/v4.13.0), a separate shared `web/css/export.css` lives under your **user configuration** folder, not inside an individual theme. In the export dialog, a shared **Apply custom styles** checkbox and **Edit** button appear directly for **HTML**, HTML-backed **PDF**, and **Custom** with **HTML input** enabled (4.16.0). **Save the stylesheet before exporting**; VNote reads the saved file. Existing user styles are preserved across upgrades.

This stylesheet applies to exported HTML and HTML inputs used for PDF or Custom conversion. It does **not** style native Typst PDF, source copies, or custom commands that receive original source files, and the controls are hidden for those targets. Specify native Typst PDF page layout and typography in the Typst source instead.
