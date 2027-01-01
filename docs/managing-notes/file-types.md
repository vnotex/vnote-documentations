# File Types

A VNote note is just a file on disk, and VNote recognizes a handful of built-in file types by their extension. The type decides which editor or viewer opens the file, and whether you can create a new note of that type.

## Supported types

| Type | Extensions | Opens in | Create as a new note? |
|------|------------|----------|-----------------------|
| **Markdown** | `.md`, `.mkd`, `.rmd`, `.markdown` | Markdown editor | Yes |
| **AsciiDoc** | `.adoc`, `.asciidoc`, `.asc` | [Native AsciiDoc editor and reader](../editing/asciidoc.md) | Yes |
| **Text** | `.txt`, `.text`, `.log`, many source and configuration suffixes, and any other file detected as plain text | Text editor | Yes |
| **Rich Text** | `.vhtml` | [Rich Text editor](../editing/rich-text.md) | Yes |
| **Mind Map** | `.mmm` (preferred), `.emind` | Native mind-map editor | Yes |
| **Typst** | `.typst` | [Native Typst editor and PDF preview](../editing/typst.md) | Yes |
| **TODO** | `.todo` | [Native TODO Planner](../productivity/todo-planner.md) | Yes |
| **Momo** | `.momo` | [Native Momo quick-capture & browse editor](../productivity/momo.md) | Yes |
| **PDF** | `.pdf` | [Built-in PDF viewer](pdf-viewer.md) | No — view only |
| **Image** | image suffixes configured in File Associations, such as `.png`, `.jpg`, `.webp`, and `.gif` | Read-only image viewer (with animated GIF support since 4.22.0) | No — view only |
| **Others** | anything else | System application | Yes — no extension is added |

Markdown is the core note type and gets VNote's full editing experience — see [Editing](../editing/index.md). Text and source files open in the [text editor](../editing/text.md), and mind maps are a distinct visual note type covered in [Mind Maps](../editing/mind-maps.md).

TODO notes provide a task-oriented planner backed by Markdown, with automatic saving independent of the global save policy. Since [4.15.2](https://github.com/vnotex/vnote/releases/tag/v4.15.2), node explorers use distinct built-in file-type icons based on Tabler artwork, making note types easier to distinguish.

![A PDF opened in VNote's built-in viewer](../assets/screenshots/pdf.webp){ .screenshot loading=lazy }

## How the type is chosen

For ordinary, unencrypted files, VNote matches the extension against the table above. A file whose extension is not listed but whose contents are plain text is treated as a **Text** file, so you can open and edit it directly. Inferred text and image types retain their built-in editors or viewers. Anything left over falls under **Others** and opens with the system application, not the text editor. When restoring a previous session, VNote skips unsupported tabs instead of launching external applications. This behavior changed in [4.14.0](https://github.com/vnotex/vnote/releases/tag/v4.14.0).

To open a given extension somewhere else, add an entry under **Settings → File Associations → External Programs**. You can point a suffix at a specific command or at your system's default application, and from then on VNote hands those files over instead of opening them itself. The same settings page is where you edit the suffix list of each built-in type; existing custom mind-map suffixes are retained.

In an external program's **Command**, use `%1` for the file path, `%2` for the line, and `%3` for the column. For example, `code --goto "%1:%2:%3"` opens the file at that position in Visual Studio Code if `code` is on your path. Positions start at 1 and default to 1 when unavailable. [Tasks](../productivity/tasks.md) use `${lineNumber}` and `${columnNumber}` instead.

On Windows, the same page also manages per-user **Read in VNote** and **Edit in VNote** context-menu entries for applied built-in suffixes. See [Windows context menus](../getting-started/installation.md#windows-context-menus).

### Encrypted-note exception

Bundled notebooks can protect the bodies of Markdown, text, and mind-map notes. VNote does not offer encryption for AsciiDoc, Rich Text, Typst, TODO, or Momo notes. Protected notes are not ordinary plaintext files for external programs: VNote unlocks them and uses their protected note type to choose the editor. Do not rename an encrypted file's extension to convert it or expect an external editor to read it. See [Encrypted Notes](encrypted-notes.md) for supported operations and protection limits.

## Creating notes

In **New Note**, the **Type** dropdown offers **Markdown**, **AsciiDoc**, **Text**, **Rich Text**, **Mind Map**, **Typst**, **TODO**, **Momo**, and **Others**. Choose **Others** to create a file without adding an extension. PDF and Image are view-only types: open existing files rather than creating new notes of those types. VNote can still *export* supported notes to PDF — see [Export](../productivity/export.md) and [Typst](../editing/typst.md).

Because everything is just files, you can also drop files of any of these types into a notebook folder on disk, and VNote opens supported types in the matching editor or viewer and hands **Others** to the system application.
