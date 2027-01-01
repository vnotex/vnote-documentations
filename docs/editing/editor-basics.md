# Editor Basics

VNote's editor is where you spend most of your time, so it is built to make Markdown feel natural: you keep track of your content while you write, and see a beautiful rendering when you read. This page covers the editing modes, the outline, tabs and splits, and the everyday actions that make up a writing session.

Tabs, splits, and note navigation are shared across editors. For native AsciiDoc documents, see [AsciiDoc](asciidoc.md); for typeset documents, see [Typst](typst.md); to format text directly without writing markup, see [Rich Text](rich-text.md). The modes and previews below describe Markdown.

## Edit mode and read mode { #edit-mode-and-read-mode }

A Markdown note opens in one of two modes:

- **Edit mode** shows your Markdown source with rich **syntax highlighting**. Headings, emphasis, links, code, and other elements are styled in place, so the text stays readable without a separate preview. This is VNote's answer to the usual "edit vs. preview" split — see [Why VNote](../getting-started/why-vnote.md).
- **Read mode** renders the note to its final, formatted form for comfortable reading and sharing.

In read mode, scroll past the last line to bring it toward the middle of the pane. This [extra half-screen of space](https://github.com/vnotex/vnote/blob/v4.22.0/src/data/extra/web/css/globalstyles.css) adds no blank lines to your note or to printed or PDF output. Since [4.22.0](https://github.com/vnotex/vnote/releases/tag/v4.22.0), switching between Edit and Read modes keeps Markdown content visible without an initial scrollbar flash, reuses settled readers, keeps the two most recent hidden readers warm, and releases hidden Qt Quick scene graphs to save memory.

Toggle between the two from the editor toolbar or with the mode shortcut. Read mode is also what export is based on — see [Export](../productivity/export.md).

**Settings → Note Management → Default open mode** selects **Edit** or **Read**. Edit is the default from 4.15.1. **Upgrading from any version below 4.15.1 resets the previous opening-mode preference to Edit once**, including a previously saved Read choice. Afterwards, you can select and save Read again; later starts and upgrades respect that saved preference. See the [tagged setting](https://github.com/vnotex/vnote/blob/v4.15.2/src/widgets/dialogs/settings/notemanagementpage.cpp) and [one-time migration](https://github.com/vnotex/vnote/blob/v4.15.2/src/core/mainconfig.cpp).

The examples below use the [demo notebook](../getting-started/quick-start.md#try-the-demo-notebook) in VNote 4.9.1 on Windows, with the English interface.

![Markdown Tour in edit mode, with syntax highlighting and an in-place table preview](../assets/screenshots/demo-edit.webp){ .screenshot loading=lazy }

![Welcome in read mode, with rendered headings and links between demo notes](../assets/screenshots/demo-read.webp){ .screenshot loading=lazy }

## Markers Concealment { #markers-concealment }

In the Markdown editor's top-right three-dot **Menu → Markers Concealment**, choose one saved preset. This changes only the source's appearance, not its contents:

| Preset | Editing behavior |
|--------|------------------|
| **None** | Show all Markdown source. |
| **Passive** | Show Markdown syntax while shortening long link, image, and reference URLs. |
| **Moderate** | Hide supported Markdown markers and link syntax, reveal them when the cursor enters, and shorten long image and reference URLs. |
| **Aggressive** | Keep supported formatting markers hidden while editing, with cursor movement skipping them; hide link syntax until cursor entry, and shorten long image and reference URLs. |

**Aggressive** is the default. These presets replace the old separate marker/long-link concealment switches; those old settings were not migrated when presets arrived in 4.14.2. Use **None** if you want every source character visible.

The **Choose Markdown Editing Experience** dialog offers three choices: **Conceal Markdown markers** selects **Aggressive**; **Both the left and the right look correct** selects **Moderate**; **Show Markdown markers** selects **Passive**, not **None**. The chooser appears again when upgrading from a version below 4.14.4, but your saved preset remains unchanged until you accept a choice. You can change it later in the toolbar menu. See the [4.14.4 release notes](https://github.com/vnotex/vnote/releases/tag/v4.14.4) and [tagged chooser and preset implementation](https://github.com/vnotex/vnote/blob/v4.14.4/src/widgets/markdownviewwindow2.cpp).

Empty Markdown elements remain visible even with concealment enabled, so their markers do not disappear before you have entered content ([4.15.1](https://github.com/vnotex/vnote/releases/tag/v4.15.1)). Since [4.17.1](https://github.com/vnotex/vnote/releases/tag/v4.17.1), typing a formatting marker over an inner selection unwraps matching surrounding inline markers (such as `**bold**`) while preserving cell selection inside table previews.

With **Moderate**, revealed markers stay visible as you type at the end of the element. When markers are hidden, selecting only the text inside `**bold**` lets you replace the word without losing the bold formatting. If the selection runs from the start of the word past the whole element, or from before the element to the end of the word, VNote includes the hidden boundary marker when copying, cutting, or replacing the selection. See [selection across hidden markers](https://github.com/vnotex/vtextedit/commit/f07fffc37214e5c72675b901623f6bbd8ef89402).

## Selecting whole lines { #selecting-whole-lines }

To select a whole source line, click its line number. Drag up or down in the line-number column to select several lines, or `Shift+click` a line number to extend the selection. [Folds in the selected range open automatically](https://github.com/vnotex/vtextedit/commit/8aaec392157360d6195de85149dc781d7914e977).

## Live preview

While in edit mode, VNote can preview rich elements without sending you to read mode:

- **In-place preview** renders elements such as images, math, diagrams, and tables directly inside the editor, right where they appear in the text. In-place previews zoom together with the editor, and the source block is folded automatically when its preview appears — if you unfold it by hand, VNote leaves it unfolded.
- **Side-by-side preview** opens a rendered pane next to the editor that scrolls in sync as you type, when you prefer to see the full result while writing.

Use whichever fits the note; toggle **Live Preview** or **In-Place Preview** in the Markdown editor toolbar’s three-dot **Menu** to show or hide each preview (both toggle states are persisted across sessions since [5.0.0](https://github.com/vnotex/vnote/releases/tag/v5.0.0)). This is a preview of the current note, not a second editor group.

![Markdown Tour with source on the left and the same note rendered in Live Preview on the right](../assets/screenshots/demo-preview.webp){ .screenshot loading=lazy }

The **interactive table preview** is enabled by default: a Markdown table is previewed as a real editable sheet with syntax-highlighted cells, row, column, alignment, and **Delete Table** operations from its **Table** menu, **Copy as HTML** with table borders ([4.17.0](https://github.com/vnotex/vnote/releases/tag/v4.17.0)), and `Enter` in the last cell appending a row. Since 4.20.0–4.22.0, you can also paste or drop images into table cells (with full image context actions in 4.22.0), insert links and follow them with `Ctrl+Click`, insert `<br>` line breaks with `Alt+Enter`, move, copy, cut, and paste rows and columns, and resize the whole table while preserving scroll position in tall tables. Selecting text in either the editor or a preview highlights matching text across both (4.21.0). Edits go straight back into the Markdown source.

Two options under **Settings → Markdown Editor** control how that write-back looks and how previews affect the source. **Align table source** formats directly edited tables and changes made through the preview as column-aligned pipe tables; it never reformats existing tables until you edit them. **Auto fold previewed blocks** folds a block's source when its in-place preview appears; it requires text folding, and turning it off does not unfold blocks already folded.

When inserting a new line after a collapsed block, the line goes after the **entire block**, including in Vi and VSCode input modes, rather than into hidden source. VNote 4.15.2 also fixes cursor jumps when folded content reaches the document tail, and [4.17.1](https://github.com/vnotex/vnote/releases/tag/v4.17.1) collapses folded previewed block headers in folding layout and renders them as three middle dots (`···`). See the [4.15.0](https://github.com/vnotex/vnote/releases/tag/v4.15.0), [4.15.2](https://github.com/vnotex/vnote/releases/tag/v4.15.2), and [4.17.1 release notes](https://github.com/vnotex/vnote/releases/tag/v4.17.1).

Large notes render previews incrementally. Off-screen tables keep their layout space and are built only when needed, visible graph previews take priority, and read-mode diagrams appear progressively. Table cell syntax highlighting is capped at 5000 cells in extreme documents; the remaining cells and table content still render.

## Highlight comments { #highlight-comments }

Since [4.20.0](https://github.com/vnotex/vnote/releases/tag/v4.20.0), you can highlight text and attach comments in Markdown Edit mode, Read mode, and split preview (and in [AsciiDoc](asciidoc.md) since 4.21.0). Select text and use the toolbar **Highlight** split button or right-click **Highlight** (4.21.0) to create a comment-backed highlight. Highlights track edits without modifying the note's Markdown source or exported output; this is separate from Markdown's inline `==mark==` syntax. If edits detach a comment from its anchor, select the corresponding text in the note and click **Reattach** on the detached comment. The **Comments** dock stays hidden automatically when a note has no comments.

## The outline

The **Outline** dock widget shows the heading structure of the current note. It updates as you write and is fully interactive — click any heading to jump straight to that section. In edit mode it shows rendered heading titles rather than raw Markdown, and the pane scrolls horizontally when a label is too long to fit. For long notes, the outline is the fastest way to move around and to sanity-check your document's structure.

Drag a heading in the outline to move its whole section, including subsections; VNote adjusts heading levels to preserve the hierarchy. **Settings → Markdown Editor → Read → Heading folding**, enabled by default, controls foldable headings in read mode and exported HTML. It is separate from source folding in the editor.

Use **Mind Map** on the view toolbar (`Ctrl+G, F`) to navigate headings visually. In writable Markdown, Typst, and [Rich Text](rich-text.md) notes you can also rename mapped headings, add headings, and reorder sections directly in the [outline mind map](mind-maps.md#outline-mind-maps). Changes apply to the source note, not a separate map.

## Heading numbering { #heading-numbering }

There are two distinct numbering options under **Markdown Editor**:

- **Read → Auto Section Number** is off by default for new or missing settings since 4.15.0; saved preferences are preserved. When enabled, it displays numbers for headings in documents that are not already numbered without rewriting the source. The Outline panel's automatic numbering remains on by default.
- **Edit → Auto Section Number** is off by default. Enabling it writes and maintains numbers in **ATX headings** (`# Heading`), replacing existing numeric prefixes where necessary. It does not number Setext headings (underlined with `===` or `---`). Empty headings do not participate in source-numbering counters.

Both modes and the outline share **Settings → Editor → Section Number Pattern** and **Detect Heading 1 for Section Number**. The latter is on by default: a sole leading level-1 heading is treated as the document title and excluded; turn it off to number from the first heading.

The note view's three-dot **Menu** includes **Allow Auto Section Number**, on by default for each window. Turn it off to temporarily disable automatic numbering in that window's read mode, edit mode, and outline without changing saved global settings. Turning it off restores only source prefixes changed by automatic numbering during the current editor session, not every manually written number; source changes still need saving. If restoration cannot run, make the note current and editable, then turn the option on and off to retry.

These defaults are separate: see the tagged [Markdown defaults](https://github.com/vnotex/vnote/blob/v4.15.2/src/core/markdowneditorconfig.h), [Outline default](https://github.com/vnotex/vnote/blob/v4.15.2/src/core/widgetconfig.h), and [per-window allowance](https://github.com/vnotex/vnote/blob/v4.15.2/src/widgets/outlineprovider.h).

## Presentation mode

Press `F9` to present Markdown as slides and `Escape` to leave. The bundled reveal.js slide engine works offline; remote resources in your note, such as online images, still need a connection. Level-2 and level-3 headings start slides, and a level-3 slide retains its parent level-2 heading. Use Left/Right or Space to move between slides; oversized content scrolls within its slide, including with Up/Down, `PageUp`, and `PageDown`. Presentation does not rewrite the note source.

## Detached windows { #detached-windows }

A view does not have to stay inside the main window:

- **Detach** in the tab context menu (`Ctrl+G, Shift+D`) moves the current tab into its own top-level window.
- **Open as Detached** in the notebook explorer context menu opens a note directly in a detached window.
- The `--detached-view` [command line](../getting-started/command-line.md) option does the same from a terminal or a script.

A detached window carries a **Stay on Top** pin (`F10`) so you can keep it above other windows while you work elsewhere — useful for a reference note or a [PDF](../managing-notes/pdf-viewer.md). **Attach to Main Window**, beside the pin, moves all its tabs into the selected main-window split while preserving unsaved edits and Undo history. Hover over the tab strip to reveal the view-split corner controls; the tabs stay in place, open menus remain usable, and detached-window shortcuts still work while the controls are hidden.

Closing a detached window **closes its tabs**; it no longer reattaches them to the main window. Normal save confirmation still applies. Detaching a tab activates the new window and focuses its editor.

## The Home tab

VNote starts on the [Dashboard](../getting-started/dashboard.md) Home tab. Opening a file in the main area closes it when it is the only tab there, so you are not left with a stale placeholder; opening a file in a detached window leaves it alone. Home comes back as soon as the main area is empty again. There is no setting to configure.

## Reloading

A note can change on disk — a sync, another editor, a script. VNote detects the change and reloads the buffer, and your caret position is restored afterwards. The same applies to an explicit reload, to changing a note's encoding, and to the resynchronization that happens when the window regains focus.

## Tabs, splits, and navigation { #tabs-splits-and-navigation }

- **Tabs** — notes open as tabs in the content area, so you can keep several open and switch between them. When the tab strip overflows, the mouse wheel scrolls the tabs without switching the active document.
- **Splits** — divide the content area into side-by-side views to compare two notes, or to reference one while editing another.
- **Jump around** — use the outline, [Search](../search/index.md), [United Entry](../search/united-entry.md), and [History](../managing-notes/quick-access-history.md) to move quickly, especially in large notebooks.
- **Keep browsing** — in the notebook explorer or file list, press `Shift+Enter` to open the selected note while keeping keyboard focus in the list. Use the arrow keys to select the next note. `Ctrl+Enter` requests a new tab instead.

Right-click a regular tab in the main window and choose **Pin Tab**. Pinned tabs stay together at the start of their split, have no close button, and are skipped by bulk close commands and tab reuse. To close one, click its pin or choose **Unpin Tab** first. VNote remembers pins per workspace across restarts. Home, detached windows, and preview tabs do not offer **Pin Tab**. See [tab controls](https://github.com/vnotex/vnote/blob/v4.19.0/src/widgets/viewsplit2.cpp).

**Settings → Note Management → Always open notes in new tabs** controls ordinary note opening. Disable it to reuse the current unpinned tab, or hold `Ctrl` when activating a note to request a new tab. Compatible editors retain their zoom/layout preferences on replacement, but the new document has its own editing history; unsaved changes and comments still require confirmation. Detached and link-preview opens do not replace the main tab.

Reopen a file to resume where you left off. Each restored split keeps its own position, even for two views of the same file. Otherwise VNote uses the file's last active position. Markdown and Typst remember source and reading positions separately. A link to a heading or a search result takes priority. Positions are not saved for protected notes, temporary previews, or virtual or in-memory documents. Since [4.22.0](https://github.com/vnotex/vnote/releases/tag/v4.22.0), use `Alt+Left` and `Alt+Right` to navigate per-window position history, and `Ctrl+Up` / `Ctrl+Down` to scroll across any view window.

Hidden Markdown web views are released after **5 minutes** by default. **Settings → Markdown Editor → Read → Unload inactive web view after** accepts **0–1440 min**, with **0 / Never** disabling unloading. Returning reloads the current preview without losing unsaved source or Undo history.

![The content area split into side-by-side views](../assets/screenshots/splits.webp){ .screenshot loading=lazy }

Use **Save All** in a tab’s context menu to save all modified notes. **Outline** and **Find And Replace** remain on the view toolbar, while secondary actions live in the three-dot **Menu**. Navigation mode can reach Markdown content across visible splits in both edit and read modes.

## Link previews { #link-previews }

In Markdown edit mode or [Rich Text](rich-text.md), **Ctrl+click** follows a link; an ordinary click only positions the cursor. With **Settings → Editor → Preview links in an overlay** enabled, supported local file links whose targets resolve to an **open notebook** open over the current note rather than taking you away from it. A Markdown link to a file outside open notebooks can instead open through the system application, subject to the local-file warning; a standalone sibling file is not automatically a VNote preview.

The overlay uses the file's normal built-in editor or viewer: Markdown, plain text, Rich Text, Typst, and mind maps can be edited when writable, while PDF and image files remain read-only. External web pages are not embedded as editable notes; file associations and protected-note authorization still apply. Protected Markdown links can open only indexed notebook notes.

Use **Open Link** in the link's context menu to bypass preview: files opened inside VNote use a new tab, regardless of **Always open notes in new tabs**. Markdown, Typst, mind maps, and [Rich Text](https://github.com/vnotex/vnote/blob/v4.19.0/src/widgets/richtextviewwindow.cpp) share this context-menu behavior; external targets still use the system application. Click the source-note backdrop outside the overlay, or **Close Preview**, to dismiss it; unsaved edits still receive normal close confirmation.

In Markdown **edit mode**, bare URLs also offer **Open Link** and **Copy Link** in the context menu. These actions use the parsed link destination, not an arbitrary text selection; URL-like text inside code is excluded ([4.15.2](https://github.com/vnotex/vnote/releases/tag/v4.15.2)).

The overlay's **Open in Tab** button moves its preview tabs into the source note's workspace (including a detached source workspace). It keeps the existing editors, drafts, and Undo history rather than reopening the files. If a duplicate tab must be replaced, VNote honors **Save**, **Discard**, and **Cancel**; cancellation does not silently discard the preview.

![A local Markdown link opened in an editable preview over its source note](../assets/screenshots/link-preview.webp){ .screenshot loading=lazy }

VNote 4.12 on Windows, English interface, with synthetic sample notes. The demo-notebook screenshots above remain from VNote 4.9.1.

Markdown, Typst, and mind maps share remembered warning choices across their link-opening paths. Local-file warnings and custom-protocol/external-link warnings each offer **Never Ask** and retain separate preferences: opting out of one does not disable the other. These choices do not bypass protected-note unlocking, authorization, locking, or other protected-content safeguards. See [Settings](../customization/settings.md#markdown-safety-and-math).

## Insert Link { #insert-link }

Since [4.17.0](https://github.com/vnotex/vnote/releases/tag/v4.17.0), the **Insert Link** dialog focuses the **Url** field by default (placed above **Text**) and supports inline candidate search and combined file/folder browsing:

- Type a keyword in **Url** to search notes and folders in the current notebook, or type `@` to search another open notebook.
- Type `!` to search the current note's attachments, or enter a new filename when there is no match to create and link a new attachment.
- Enter a non-existent note path to create the note and any missing parent folders upon confirmation; newly created link targets open in an editable preview (4.20.0).
- Press `Tab` on a candidate to auto-complete it in place; completing a folder lists its children. Link **Text** stays synchronized with auto-completed URL changes until you edit it manually.

To link to a section rather than the top of a note, use [heading search](https://github.com/vnotex/vnote/releases/tag/v4.18.0) in **Url**:

1. Type `#` for the current note. For another note, select or complete the file first, then append `#` (for example, `guide.md#`).
2. Type part of the heading or topic after `#` to filter the list. Choose the result to fill in the anchor and, unless you edited **Text**, the title (leading section numbers are stripped automatically for self-file heading links since 4.22.0). For example, choosing **Beta Details** for `guide.md#beta` gives `guide.md#beta-details`.

Supported heading-search targets include Markdown headings, [AsciiDoc](asciidoc.md) headings, [Rich Text](rich-text.md) headings (4.22.0), [Typst](typst.md) headings, and [mind-map](mind-maps.md) nodes (using the node ID rather than topic text). Protected notes do not offer heading search. When a Markdown note opens in edit mode, VNote waits for its headings before jumping to the anchor.

## Links Graph and note links { #links-graph }

Open **Links Graph** to explore connections between notes without changing them. VNote tracks links in notebook metadata for Markdown, [AsciiDoc](asciidoc.md) (4.20.0), Mind Map, Typst, TODO, and [Rich Text](rich-text.md) notes. You can assign a custom keyboard shortcut to `LinksGraph` in **Settings → Shortcuts** (4.20.0).

- Open **Links Graph** from the view toolbar to inspect incoming and outgoing references around the active note. Selecting a node reveals its neighbors one hop at a time, and selecting a link arrow loads source snippets and lets you jump to the exact source occurrence.
- If a graph contains unresolved targets, the unavailable-targets banner offers **Details** and **Close** actions ([4.17.0](https://github.com/vnotex/vnote/releases/tag/v4.17.0)).
- To keep editing and autosave responsive, ordinary saves and autosaves are decoupled from note-link snapshotting ([4.16.1](https://github.com/vnotex/vnote/releases/tag/v4.16.1)): note links synchronize when a buffer closes or is replaced and when opening **Links Graph**. Lazy link repair ignores format-only revisions during repair review, and link database errors surface a rebuild-database prompt.

## Copying and pasting { #rich-text-and-html-paste }

Beyond plain copy and paste, the Markdown editor has several helpers for moving content in and out of VNote:

- **Insert From Clipboard** — paste a URL and VNote asks how you want it inserted instead of dropping in the bare text. **Insert As Link** wraps it in a Markdown link and **Insert As Text** pastes it verbatim; further choices appear when the URL points at an image, at a local file, or at a file you can attach to the note.
- **Cross Copy** — in **read mode**, select the rendered content and use **Cross Copy** from the context menu to copy it as rich text tuned for a specific target application. VNote rewrites the underlying HTML per target — options include **No Background**, **Evernote**, **OneNote**, **Microsoft Word**, **WeChat Public Account Editor**, and **Raw HTML** — so the formatting survives when you paste into that app.
- **Parse to Markdown and Paste** — when the clipboard contains HTML (for example content copied from a web page), use **Parse to Markdown and Paste** from the editor's context menu (default `Ctrl+G, Ctrl+P`) to convert that HTML to Markdown and insert it. If **Fetch images to local in Parse To Markdown And Paste** is enabled in [Settings](../customization/settings.md), remote images in the pasted content are downloaded into the note's assets and their links rewritten.

HTML-to-Markdown paste preserves preformatted and class-hinted code blocks, including indentation, language hints, and embedded fences, without copying code-block controls or swallowing surrounding prose (4.13). Merged-cell HTML tables are kept as HTML when pasted into Markdown (4.21.0), adjacent inline formatting runs are merged cleanly, and a status bar indicator appears while **Parse to Markdown and Paste** runs (4.22.0). Formula paste prefers annotated TeX in KaTeX/MathML HTML, recovers supported MathML when annotations are missing, converts Microsoft Word **OMML** formulas to TeX (4.22.0), and preserves inline/display placement without duplicate rendered text. See [Math & Diagrams](math-and-diagrams.md#pasting-formulas) for the formula workflow.

![The Insert From Clipboard popup, offering Insert As Link or Insert As Text](../assets/screenshots/link-insert.webp){ .screenshot loading=lazy }

## Selection actions { #selection-actions }

Since [5.0.0](https://github.com/vnotex/vnote/releases/tag/v5.0.0), right-clicking selected text in Markdown, [AsciiDoc](asciidoc.md), [Typst](typst.md), [Rich Text](rich-text.md), or [Plain Text](text.md) editors offers two quick extraction actions:

- **Promote as Attachment** — available in writable buffers that support attachments. Enter a filename (prefilled with the current file's suffix and rejecting reserved names such as `comments.json`) to save the selected text as a note attachment and replace the selection with a link to it. In [encrypted notes](../managing-notes/encrypted-notes.md), the dialog warns that attachments are stored unencrypted.
- **Add as TODO** — creates one or more tasks in the [TODOs dashboard sticker's](../getting-started/dashboard.md#todos-sticker) configured `.todo` file (resolving the default `My TODOs.todo` when none is configured) without deleting the selected text. Review or edit the proposed task titles (multi-line selections prompt whether to create one task per line or a single task), choose the destination list and optional due date, and confirm; each created task receives an automatic `Source: [file](link)` back-link note. Tasks created from encrypted notes are stored as plain text in the `.todo` file, including the source link.

## Embedded Markdown editing { #embedded-markdown-editing }

Editable embedded Markdown fields, including [TODO task notes](../productivity/todo-planner.md), have a shared formatting toolbar, configurable editing shortcuts, and **Open Link** / **Copy Link** context-menu handling ([4.17.0](https://github.com/vnotex/vnote/releases/tag/v4.17.0)). Use it for headings, emphasis, highlighting, lists and checklists, code, quotes, links, and tables without opening a separate Markdown document. These fields follow your [Markers Concealment](#markers-concealment) preset unless they explicitly show literal source. Read-only fields hide the toolbar and disable formatting shortcuts. See [Keyboard Shortcuts](../customization/keyboard-shortcuts.md) and the [embedded editor](https://github.com/vnotex/vnote/blob/v4.19.0/src/widgets/editors/simplemarkdowneditor.cpp).

## Everyday editing

The editor supports the usual essentials — undo/redo, find and replace within a note, and copy/paste — plus VNote-specific accelerators you will meet in the following pages:

- [Markdown Syntax](markdown-syntax.md) for the formatting VNote understands.
- [Images & Image Host](images-and-image-host.md) for pasting and managing images.
- [Math & Diagrams](math-and-diagrams.md) for formulas and diagrams.
- [Typst](typst.md) for native typeset documents and PDF previews.
- [Snippets](snippets.md) and [Templates](templates.md) to avoid repetitive typing.
- [Vi Mode](vi-mode.md) for modal, keyboard-driven editing.

Almost every action has a keyboard shortcut; see [Keyboard Shortcuts](../customization/keyboard-shortcuts.md) to work without reaching for the mouse.
