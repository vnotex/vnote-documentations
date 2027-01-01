# VNote

**A pleasant note-taking platform.**

VNote is a free, open-source note-taking app that makes writing, organizing, and exploring your notes simple and enjoyable.

[Get Started](getting-started/index.md){ .md-button .md-button--primary }
[Download VNote](https://github.com/vnotex/vnote/releases/latest){ .md-button }
[Download VNote from Gitee](https://gitee.com/vnotex/vnote/releases){ .md-button }

![The VNote main window](assets/screenshots/main.webp){ .screenshot }

!!! info "Documentation for VNote 5.0.0"
    This guide covers [VNote 5.0.0](https://github.com/vnotex/vnote/releases/tag/v5.0.0) and includes upgrade notes back to 4.13.0. When upgrading, check [platform requirements](getting-started/installation.md#requirements), the [Aurora Light default theme migration](customization/themes-and-styles.md#themes), the [opening-mode reset](editing/editor-basics.md#edit-mode-and-read-mode), [clipboard image defaults](editing/images-and-image-host.md), [notebook task trust](productivity/tasks.md), and [encrypted-note format changes](managing-notes/encrypted-notes.md).

## Recent releases

| Stable release | Highlights and guides |
| --- | --- |
| [5.0.0](https://github.com/vnotex/vnote/releases/tag/v5.0.0) · 2026-12-31 | New [Momo](productivity/momo.md) (`.momo`) quick-capture memo notes with Capture/Browse modes and [Momo dashboard sticker](getting-started/dashboard.md#momo-sticker); editor [**Promote as Attachment** and **Add as TODO**](editing/editor-basics.md#selection-actions) selection actions and separately grouped **Highlight** context action; [TODO Planner](productivity/todo-planner.md) multi-line paste prompt, **Remove Due Date**, and **Copy Title**; persisted Live Preview and In-Place Preview toggles for Markdown and [Typst](editing/typst.md) with improved initial Markdown preview split; [Rich Text](editing/rich-text.md) **Remove Link** and formatting/copy-paste refinements; **Browse Online Themes** button in Settings, restored tab scroll arrows across themes, and [LaTeX theme](customization/themes-and-styles.md#latex-light-and-latex-dark) removal from the built-in bundle; [2026 Year in Review](getting-started/dashboard.md#toolbar-and-menus) report; new calligraphic app icon; Git sync rebase resume after restart, Windows updater transient-retry fixes, `wkhtmltopdf` code-block background preservation, external-file reopening and portable shortcut parsing fixes, and United Entry auto-hide on minimize/deactivation. |
| [4.22.0](https://github.com/vnotex/vnote/releases/tag/v4.22.0) · 2026-12-27 | New [Aurora Light and Aurora Dark](customization/themes-and-styles.md#themes) themes with Aurora Light as the default, faster Markdown reading across mode switches, unified [ImageViewer overlay](editing/images-and-image-host.md#viewing-images) with animated GIF playback and `Ctrl+Click` viewing, Word OMML formula paste, VB.NET/VBA code highlighting, Rich Text `#` heading search, `Alt+Left`/`Alt+Right` [position history](customization/keyboard-shortcuts.md), `Ctrl+Up`/`Ctrl+Down` scrolling, and Notebook Explorer **Collapse All**. |
| [4.21.0](https://github.com/vnotex/vnote/releases/tag/v4.21.0) · 2026-12-24 | Inline Markdown `#hashtags` and YAML frontmatter tags in [Tags](managing-notes/tags.md) with `Ctrl+N` tag completion, standalone [`vnote-cli`](productivity/vnote-cli.md) client (IPC, HTTP, offline local, and JSON RPC), local and remote GitHub/Gitee [theme installation](customization/themes-and-styles.md#add-a-theme), table row/column Move/Copy/Cut/Paste and Resize Table, AsciiDoc highlight comments, Vi `:s` substitution, and Planned quick-add defaulting to today. |
| [4.20.0](https://github.com/vnotex/vnote/releases/tag/v4.20.0) · 2026-12-20 | Native [AsciiDoc](editing/asciidoc.md) notes with four independent concealment presets, diagrams, and native export; Markdown [highlight comments](editing/editor-basics.md#highlight-comments); interactive table image/link editing; asset-backed images and attachment archiving in [TODO Planner](productivity/todo-planner.md); Rich Text heading numbering and **Clear Format**; Typst toolbar formatting; and configurable Links Graph shortcut. |
| [4.19.0](https://github.com/vnotex/vnote/releases/tag/v4.19.0) · 2026-12-17 | Create [Rich Text notes](editing/rich-text.md), [customize shortcuts](customization/keyboard-shortcuts.md), [pin tabs and resume reading](editing/editor-basics.md#tabs-splits-and-navigation), and browse the current folder with [United Entry](search/united-entry.md). Also includes [TODO](productivity/todo-planner.md) and [mind-map](editing/mind-maps.md) improvements, a WaveDrom security fix, and a [Windows ARM64 ZIP](getting-started/installation.md). |
| [4.18.0](https://github.com/vnotex/vnote/releases/tag/v4.18.0) · 2026-12-13 | [Search for headings when inserting links](editing/editor-basics.md#insert-link), jump to Typst headings and mind-map nodes, configure [WebDAV collection takeover and TLS options](managing-notes/notebook-sync.md), use variables in [notebook paths](managing-notes/notebooks-folders-notes.md), and download [export tools](productivity/export.md#windows-tools) on Windows. |
| [4.17.1](https://github.com/vnotex/vnote/releases/tag/v4.17.1) · 2026-12-10 | Folded preview block headers collapse to `···`, typing a marker over an inner selection unwraps surrounding inline formatting while keeping table-cell selection, fenced code highlight bounds fixes, explorer nested-folder reload fix, and Windows 10 pre-1903 packaging compatibility. |
| [4.17.0](https://github.com/vnotex/vnote/releases/tag/v4.17.0) · 2026-12-09 | Smart [Insert Link](editing/editor-basics.md#insert-link) dialog (`@`, `!`, `Tab` completion, on-the-fly note creation), metadata-backed [Links Graph](editing/editor-basics.md#links-graph) across Markdown, Mind Map, Typst and TODO notes, [TODO Planner](productivity/todo-planner.md) Report view, copy/export and toolbar, [inline search results](search/search-panel.md), Quick Access snippet variables, Calendar **Today** button, and macOS Finder / `open -a` support. |
| [4.16.1](https://github.com/vnotex/vnote/releases/tag/v4.16.1) · 2026-12-04 | Faster Markdown viewer opening (lazy library loading and warm viewer pool), decoupled note-link syncing and autosave retry cap, native KSyntax highlighting replacing Prism, interactive [Links Graph](editing/editor-basics.md#links-graph) previews, shared [export custom styles](productivity/export.md#custom-export-styles), and native Linux ARM64 AppImages (building on the [v4.16.0](https://github.com/vnotex/vnote/releases/tag/v4.16.0) tag). |
| [4.15.2](https://github.com/vnotex/vnote/releases/tag/v4.15.2) · 2026-11-26 | [TODO Planner](productivity/todo-planner.md) midnight handling, detail toggling and remembered sorting; bare-URL [Open Link and Copy Link](editing/editor-basics.md#link-previews); lossless [PNG clipboard images](editing/images-and-image-host.md) for new, missing or invalid settings, while saved JPEG choices stay JPEG at quality 100; file-type icons and Pure theme tree connectors. |
| [4.15.1](https://github.com/vnotex/vnote/releases/tag/v4.15.1) · 2026-11-23 | [Edit is the default opening mode](editing/editor-basics.md#edit-mode-and-read-mode): upgrading from below 4.15.1 resets the old preference once; later saved Read choices remain respected. Shared [Input Mode settings](customization/settings.md), built-in [search](search/search-panel.md), and direct My Day controls in the planner and [dashboard](getting-started/dashboard.md). |
| [4.15.0](https://github.com/vnotex/vnote/releases/tag/v4.15.0) · 2026-11-19 | Native Markdown-backed [TODO Planner](productivity/todo-planner.md) with lists, groups, My Day, due dates and archiving; a [TODOs dashboard sticker](getting-started/dashboard.md); Markdown [read numbering off by default](editing/editor-basics.md#heading-numbering); manual-check [Windows Update Now](getting-started/installation.md#explicit-windows-updates) and confirmed backup cleanup. |
| [4.14.4](https://github.com/vnotex/vnote/releases/tag/v4.14.4) · 2026-11-12 | Four [Markers Concealment presets](editing/editor-basics.md#markers-concealment), three Markdown editing experiences, `Ctrl+G, F` for [outline mind maps](editing/mind-maps.md#outline-mind-maps), and direct [Quick Note](productivity/quick-note.md) creation when only one scheme is available. |
| [4.14.2](https://github.com/vnotex/vnote/releases/tag/v4.14.2) · 2026-11-10 | Local trust for [notebook tasks](productivity/tasks.md), Windows [Read/Edit context menus](managing-notes/file-types.md), authenticated [delta updates](getting-started/installation.md#explicit-windows-updates), and [Attach to Main Window](editing/editor-basics.md#detached-windows). |
| [4.14.1](https://github.com/vnotex/vnote/releases/tag/v4.14.1) · 2026-11-08 | Edit Markdown and safely mapped Typst headings through [outline mind maps](editing/mind-maps.md#outline-mind-maps), with source-linked saving and Undo/Redo. |
| [4.14.0](https://github.com/vnotex/vnote/releases/tag/v4.14.0) · 2026-11-05 | Opt-in, notebook-scoped [HTTP API](productivity/http-api.md), formula-preserving [HTML-to-Markdown paste](editing/editor-basics.md#rich-text-and-html-paste), and [United Entry](search/united-entry.md) filename search with explicit `>` commands. |
| [4.13.0](https://github.com/vnotex/vnote/releases/tag/v4.13.0) · 2026-11-02 | Source-bound outline and node-note previews, native [Typst HTML/PDF export](editing/typst.md#pdf-output-and-printing), [source-aware exports](productivity/export.md), and shared [export styling](customization/themes-and-styles.md#applying-export-styles). |

The 4.14.3 release was aborted (its changes are included in 4.14.4), and 4.16.0 was superseded by 4.16.1. Screenshot captions identify older captures where applicable.

## What is VNote?

Whether you're keeping a personal journal, building a knowledge base, taking study notes, writing documentation, or organizing ideas, VNote gives you a comfortable place to keep your work together.

VNote is especially well suited to **Markdown**, combining a powerful editor with practical note-management features. You can also capture quick thoughts in [**Momo**](productivity/momo.md), write native [**AsciiDoc**](editing/asciidoc.md) and [**Typst**](editing/typst.md) documents, format [**Rich Text**](editing/rich-text.md) notes directly, work with **mind maps** and **plain text files**, organize tasks in the [**TODO planner**](productivity/todo-planner.md), and automate notebooks with [`vnote-cli`](productivity/vnote-cli.md).

## Why VNote

<div class="grid cards" markdown>

-   :material-pencil-outline:{ .lg .middle } __Write comfortably__

    ---

    A comfortable editing experience helps you concentrate on your content, whether you're jotting down a thought or writing something longer.

-   :material-folder-multiple-outline:{ .lg .middle } __Keep your notes organized__

    ---

    Organize notes into notebooks and folders, and quickly find what you need as your collection grows.

-   :material-language-markdown:{ .lg .middle } __Use Markdown without the friction__

    ---

    Write and preview Markdown naturally, whether you're new to Markdown or already use it every day.

-   :material-sitemap:{ .lg .middle } __Turn ideas into mind maps__

    ---

    Create and edit mind maps to explore connections and give your ideas a clear visual structure.

-   :material-file-document-outline:{ .lg .middle } __Work with more than notes__

    ---

    Edit plain-text files, write Typst documents with live PDF preview, and read PDFs without switching between apps.

-   :material-lock-outline:{ .lg .middle } __Keep your files in your hands__

    ---

    Keep your work in local files, with notebooks you can back up, move, and manage using familiar tools.

</div>

## Your notes, your way

VNote gives you a flexible workspace built around local files, with support for open formats such as Markdown, plain text, and Typst. Your notes stay under your control.

Start with a few Markdown notes, build a personal knowledge base, sketch an idea as a mind map, or simply use VNote as a pleasant place to write.

**VNote is a home for your notes, ideas, and knowledge.**

## Explore the documentation

<div class="grid cards" markdown>

-   :material-rocket-launch-outline:{ .lg .middle } __Getting Started__

    ---

    Install VNote, take your first note, and get to know the dashboard.

    [:octicons-arrow-right-24: Getting Started](getting-started/index.md)

-   :material-notebook-outline:{ .lg .middle } __Managing Notes__

    ---

    Organize notebooks, folders, and notes; use tags, sync, quick access, and history.

    [:octicons-arrow-right-24: Managing Notes](managing-notes/index.md)

-   :material-pencil-outline:{ .lg .middle } __Editing__

    ---

    Write and format across VNote's editors — Markdown, Rich Text, Typst, math, diagrams, snippets, templates, mind maps, and Vi mode.

    [:octicons-arrow-right-24: Editing](editing/index.md)

-   :material-magnify:{ .lg .middle } __Search__

    ---

    Find notes fast with the search panel and the united entry.

    [:octicons-arrow-right-24: Search](search/index.md)

-   :material-lightning-bolt-outline:{ .lg .middle } __Productivity__

    ---

    Plan your day with the TODO planner, automate work with executable tasks, and export your notes to other formats.

    [:octicons-arrow-right-24: Productivity](productivity/index.md)

-   :material-cog-outline:{ .lg .middle } __Customization__

    ---

    Configure settings, apply themes and styles, and tailor keyboard shortcuts.

    [:octicons-arrow-right-24: Customization](customization/index.md)

</div>

## Open source and free

- Licensed under [GNU LGPLv3](https://opensource.org/licenses/LGPL-3.0).
- Powered by Qt and C++.
- Available on Linux, Windows, and macOS.

## Get involved

- Star and follow VNote on [GitHub](https://github.com/vnotex/vnote).
- Report issues via [GitHub Issues](https://github.com/vnotex/vnote/issues).

!!! tip "Need help?"
    Check the [Help](help/index.md) section for frequently asked questions and data migration guidance.
