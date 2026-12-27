# AsciiDoc

VNote 4.20.0 introduced native **AsciiDoc** notes (`.adoc`, `.asciidoc`, and `.asc`): edit source with syntax highlighting, folding, in-place previews, a dedicated reading view, and restricted rendering and export. AsciiDoc uses its own native path rather than converting through Markdown.

## Create an AsciiDoc note

Choose **New Note → Type → AsciiDoc** to create an `.adoc` file, or open an existing `.adoc`, `.asciidoc`, or `.asc` file. The bundled `title.adoc` [template](templates.md) inserts a document title using the filename without its extension; existing template mappings are preserved on upgrade.

AsciiDoc notes require unencrypted files; they do not support [note-body encryption](../managing-notes/encrypted-notes.md).

## Edit, preview, and read

- **Edit mode** provides syntax highlighting, source folding, source-block highlighting, heading navigation, and optional in-place previews.
- **Menu → Live Preview** toggles a side-by-side preview pane next to the editor (off by default).
- **Menu → In-Place Preview** controls previews directly inside the source editor (on by default).
- **Read mode** renders the note in a dedicated reading view with **Edit**, **Export**, **Collapse/Expand** for long listings, and **View Image** for authorized raster images.

### Markers Concealment

Under the AsciiDoc editor's three-dot **Menu → Markers Concealment**, choose one of four presets: **None**, **Passive**, **Moderate**, or **Aggressive**. This setting is saved independently from Markdown's [Markers Concealment](editor-basics.md#markers-concealment) preset.

## Tables

Interactive table previews share the same editable sheet used by Markdown: edit cells directly, use `Alt+Enter` for line breaks, paste or drop images into cells, insert links and follow them with `Ctrl+Click`, merge/split cells, align columns, and move, copy, cut, or paste rows and columns or resize the whole table. Changes write back as native AsciiDoc table syntax.

Tables exceeding 300 grid slots or 200 columns remain as plain source text rather than switching to the interactive sheet.

## Math, diagrams, and remote images

The AsciiDoc renderer supports fenced diagram and math blocks including `mermaid`, `flow`/`flowchart`, `wavedrom`/`wave` (rendered locally), Graphviz (`graphviz`, `dot`, `neato`, `twopi`, `circo`, `fdp`, `patchwork`, `osage`), `plantuml`/`puml` (sharing Markdown's PlantUML web mode and service override), `typst`, and `mathjax`.

For security and privacy, interactive AsciiDoc views prompt before loading HTTPS remote linked images from each new origin; your choice applies only to that document binding. Export never fetches remote linked images. Note that if PlantUML is configured in **Web service** mode (a blank service override uses the public HTTPS PlantUML server), rendering or exporting PlantUML diagrams sends diagram source to that service; AsciiDoc does not support local PlantUML JAR rendering, so disabling web mode leaves AsciiDoc PlantUML blocks unrendered (use externally generated local images for confidential diagrams instead).

## Highlights, outline, and links

- **Highlight comments:** Since [4.21.0](https://github.com/vnotex/vnote/releases/tag/v4.21.0), select text in Edit or Read mode and right-click **Highlight** to add comment-backed highlights without modifying the AsciiDoc source or exported output. To reattach a detached comment, select the corresponding text in the note and click **Reattach** on the detached comment.
- **Outline & Links Graph:** AsciiDoc headings populate the **Outline** dock and support `#` heading search in [Insert Link](editor-basics.md#insert-link). AsciiDoc note links are indexed into metadata and appear in [Links Graph](editor-basics.md#links-graph).
- **Images & previews:** Image previews use the unified native **ImageViewer** overlay with zoom, pan, and animated GIF playback (4.22.0), and `Ctrl+Click` opens image viewing directly. **Copy In-Place Preview** copies the current rendered preview raster to the clipboard. **Paste as Plain Text** bypasses resource import.

## Export

In the [Export](../productivity/export.md) dialog (`Ctrl+G, T`), AsciiDoc notes support **AsciiDoc** (native source copy with local relative images), **HTML**, and **PDF**. **Custom** export is not offered for AsciiDoc, and native AsciiDoc PDF does not use `wkhtmltopdf`, custom export styles, or PDF **All-in-one**. A mixed Markdown and AsciiDoc selection offers **HTML** and **PDF**.
