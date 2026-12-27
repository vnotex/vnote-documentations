# Export

VNote exports Markdown, [AsciiDoc](../editing/asciidoc.md), plain text, [Rich Text](../editing/rich-text.md), mind maps and native Typst notes to shareable formats. Since [VNote 4.13](https://github.com/vnotex/vnote/releases/tag/v4.13.0), export targets and options follow the selected source types. **Custom** commands, such as **Pandoc**, provide additional formats for supported types.

## Starting an export

Open the export dialog from the main file toolbar, from the Markdown **read-mode context menu → Export**, or with `Ctrl+G, T`. Right-click the background of a mind map to find **Export** there too. In Markdown read mode, right-click plain document content rather than a link or image to see Export. A file opened from outside any notebook can be exported too.

[Encrypted note bodies](../managing-notes/encrypted-notes.md) cannot be exported or printed, even while unlocked. If an export selection contains encrypted notes, VNote refuses the export rather than exporting a partial selection.

## General settings

In the export dialog you choose the scope and the target:

- **Scope** — **Current buffer** uses the open editor's live content, including unsaved changes; **Current note**, folder, and notebook exports use saved files on disk. Save first if you want those scopes to include your latest edits. **Custom** without **Use HTML input** is an exception: it always passes original disk files to the command. The notebook scope shows the notebook name.
- **Target format** — only targets supported by every selected source type are offered; see the table below. Incompatible selections are rejected before creating output.
- **Rendering style / Syntax style** — choose styles for the exported page and code highlighting, independently of the editor (styles come from your [theme](../customization/themes-and-styles.md)). The first opening of the dialog in each session selects the active theme's styles; later choices are retained. Click the compact palette-icon **Follow Theme** button to select the current theme again.

| Source type | Available targets |
| --- | --- |
| Markdown or plain text | Markdown, HTML, PDF, Custom |
| AsciiDoc (`.adoc`, `.asciidoc`, `.asc`) | AsciiDoc (native source), HTML, PDF |
| Rich Text (`.vhtml`) | Markdown (`.md` conversion), HTML, PDF, Custom |
| Mind map | MindMap (`.mmm` source), Markdown, HTML, PDF, Custom |
| Typst | Typst (`.typst` source), HTML, PDF, Custom |

A mixed Markdown/Typst selection therefore offers HTML, PDF, and Custom, while a mixed Markdown/AsciiDoc selection offers only HTML and PDF (AsciiDoc does not offer **Custom**). Unsupported options are hidden; in mixed selections, visible options may apply only to compatible source types. See the [4.22.0 export targets and options](https://github.com/vnotex/vnote/blob/v4.22.0/src/export/exportbuiltinrenderers.cpp).

## Download export tools on Windows { #windows-tools }

On Windows, the [export dialog](https://github.com/vnotex/vnote/blob/v4.19.0/src/widgets/dialogs/exportdialog2.cpp) uses a [PowerShell helper](https://github.com/vnotex/vnote/blob/v4.19.0/scripts/download-vnote-util.ps1) to download and extract either tool next to VNote. The application folder must be writable. Check the export log for the installed path or any errors.

- **PDF:** enable **Use wkhtmltopdf (outline supported)** and click **Download** beside **Wkhtmltopdf path**. VNote fills in the path after downloading. The button is hidden when a path is already set; clear the field to show it again.
- **Custom:** click **Download Pandoc**. Use the path to `pandoc.exe` in your scheme's **Command**. Downloading does not rewrite the command. If you're starting from a built-in scheme, duplicate it first to edit it.

## Source copies { #source-copies }

Choose **AsciiDoc**, **Typst**, or **MindMap** to preserve the native source, rather than converting it to Markdown. Internal relative images are copied with their directory layout. Absolute paths, remote resources, and paths escaping the source directory are not bundled. Typst imports and dynamic image references are not bundled either; check the export log and supply needed dependencies yourself. **Export attachments** separately copies the note's attachment folder when selected; source export is not a general project packager.

## Markdown

Exports Markdown source into a single folder with its referenced images; select **Export attachments** to include the attachment folder. For mind maps, this target converts topics and node content to a readable Markdown document. It is not available for native Typst.

## HTML

Exports a browser-readable `HTML` page. The following page-packaging and reader controls apply to Markdown/text; Rich Text, native Typst and mind maps use their own HTML renderers and do not offer these controls. **Complete page (pack all resources)** copies the resources the page references next to the exported file — or embeds them when **Embed images** is also checked — so the page renders standalone.

HTML uses the selected theme’s palette, including table borders and other themed colors. **Add outline panel** supplies a collapsible outline with active-section highlighting and keyboard-accessible controls. Code blocks retain **Copy** and **Collapse/Expand** controls; copying a collapsed block copies all its code. [Heading folding](../editing/editor-basics.md) also applies to HTML export when enabled.

Following a relative `.md` link in an exported page offers the corresponding `.html` target, preserving any query string or heading fragment. Accept to follow the HTML version, or decline to keep the original Markdown target. This choice does not create or check the target file: export the linked notes and keep their relative layout yourself.

## PDF

**Typst** uses its bundled native compiler, preserving authored page layout; it does not use web rendering/syntax styles, HTML-based PDF **Page layout** controls, `wkhtmltopdf`, custom export styles, or PDF **All-in-one** (see [Typst PDF output](../editing/typst.md#pdf-output-and-printing)). **AsciiDoc** uses its own native PDF path with **Page layout** support, but likewise does not use `wkhtmltopdf`, custom export styles, or PDF **All-in-one** (see [AsciiDoc](../editing/asciidoc.md#export)).

**Markdown, text, Rich Text and mind maps** use **Page layout** and export to `PDF` either directly or via `wkhtmltopdf`. **Use wkhtmltopdf (outline supported)** adds support for a document **outline** (bookmarks); the fields that only apply to it, **Wkhtmltopdf path** and **Wkhtmltopdf arguments**, are greyed out while the option is off.

CJK text and Mermaid labels render correctly in `wkhtmltopdf` output; if no CJK-capable font can be loaded, the dialog warns you instead of quietly producing boxes. Mermaid diagrams are rasterized at their printed size and 384 dpi, so they stay sharp in print.

If the `wkhtmltopdf` process fails, the failure is reported in the dialog's log pane rather than producing nothing without explanation.

**All-in-one** is available for batch PDF export only when every selected source uses HTML-based PDF and **Use wkhtmltopdf** is enabled. A selection containing Typst cannot use it. **Add table of contents** applies only to Markdown.

## Rich Text exports { #rich-text-exports }

Keep the original `.vhtml` for editing. The [Rich Text exporter](https://github.com/vnotex/vnote/blob/v4.19.0/src/export/richtextexporter.cpp) converts the note rather than offering a native source-copy target.

- **Markdown** converts headings, lists, checkboxes, links and code blocks to `.md`. Simple tables become pipe tables; complex tables, such as those with merged cells, use HTML. VNote copies supported relative images alongside the document, keeping subfolders. Embedded images stay embedded.
- **HTML** creates a self-contained page with supported fonts, colors, alignment and image dimensions. Choose it over Markdown when appearance matters. It embeds supported images automatically. Rendering and syntax styles, transparent background and the Markdown outline panel do not apply; **Apply custom styles** is still available.
- **PDF** and **Custom → Use HTML input** use the same rendered HTML. Without **Use HTML input**, the command gets the saved `.vhtml` file, even for **Current buffer**.

For converted output, use embedded raster images or relative paths inside the note's folder. VNote skips remote images, absolute paths, paths containing `..` and unavailable or unsupported images, logging a warning and keeping any alternative text. [Image limits](https://github.com/vnotex/vnote/blob/v4.19.0/src/controllers/richtextviewwindowcontroller.cpp) are 32 MiB per image and 16,384 pixels per dimension. Links may be relative or use `http`, `https`, `mailto` or `tel`; unsupported destinations leave only the label.

## Mind-map exports

Mind maps support native **MindMap** source copies as well as **Markdown**, **HTML**, and **PDF**, including independent trees:

- **Markdown** produces a readable document from the topics and their content, rather than a picture of the canvas. Peer roots remain at the same heading level.
- **HTML** includes a full-width map at its natural size, with selectable topic text and SVG connectors. Topic links lead to continuous articles containing node notes, images, icons, tags, and links.
- **PDF** fits the map onto the first page, then places the node articles on subsequent pages for reading. This differs from printing the canvas alone.

Use **Current buffer** to include live edits; **Current note** and batch exports read the saved map. The exporter waits for images and fonts before PDF output and reports rendering or output failures in the log pane.

## Printing

For Markdown, **Print** uses the rendered document in read mode and the current source in edit mode, including selections and live-preview split layouts. Switch to read mode first when you want a formatted document rather than source text.

For a mind map, choose **Print** from the editor toolbar's three-dot **Menu**. It fits the current canvas layout onto one page, including vector text, images, links, and any active inline draft. Use PDF export instead when you also want the node articles.

For Typst, export a native PDF and open it in a PDF application to print typeset pages.

## Custom

The **Custom** target runs a command of your choice, most often [Pandoc](https://pandoc.org/), to reach formats such as `docx`, `epub`, and many more. Refer to Pandoc's documentation for the details, or plug in your own script.

**Use HTML input** renders the selected content before running the command, so **Current buffer** includes its unsaved snapshot. With HTML input off, the command receives the original source file on disk even for Current buffer: save first, and ensure the external tool understands that source format. Batch custom exports can use their own **All-in-one** option; it is separate from the PDF backend restriction.

For example, on Windows, replace the executable path below with your [downloaded Pandoc](#windows-tools) path and set **Target suffix** to `docx`, `epub` or another supported format:

```
"c:\your\path\to\pandoc.exe" --resource-path=.;%2 --css=%3 --css=%4 -s -o %5 %1
```

On non-Windows platforms, change the path separator from `;` to `:`.

## Custom export styles { #custom-export-styles }

Use the shared **Apply custom styles** checkbox and **Edit** button (shown for **HTML**, HTML-backed **PDF**, and **Custom** with **HTML input** enabled, and hidden for native Typst PDF and raw source exports since 4.16.0) to edit the shared `web/css/export.css` under your user configuration folder. Save that file before exporting. This user-preserved stylesheet applies to HTML and the HTML inputs used by PDF/Custom conversions, not native Typst PDF or custom commands using original source files. It is separate from each theme's rendering and syntax styles. See [Themes & Styles](../customization/themes-and-styles.md#applying-export-styles).

## Tips

- Markdown HTML/PDF export uses **read-mode** rendering. Check math, diagrams, and images there first — see [Editor Basics](../editing/editor-basics.md). Typst math and fenced `typst` blocks embedded in Markdown are supported; this is different from exporting a native `.typst` note.
- For HTML-based `PDF` with a clickable outline, install `wkhtmltopdf` (or [download it on Windows](#windows-tools)) and select it in the dialog.
- For repeatable, scriptable conversions, a [Task](tasks.md) that calls Pandoc can complement the export dialog.
