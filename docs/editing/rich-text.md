# Rich Text

Choose **Rich Text** if you want to format a note directly without writing Markdown. Since [VNote 4.19.0](https://github.com/vnotex/vnote/releases/tag/v4.19.0), these notes have their own editor and use the `.vhtml` extension. Pasting formatted content into a [Markdown note](editor-basics.md#rich-text-and-html-paste) is a separate workflow.

## Create and format a note

1. Select a notebook folder, choose **New Note**, set **Type** to **Rich Text**, and name the note.
2. Type a section title and use the heading control on the toolbar to set its level. Use headings rather than just increasing the font size if you want the sections to appear in the outline.
3. Select text and choose **Fonts** to change its typeface, size, or style. Use **Text Color** (`Ctrl+Shift+C`) or **Background Color** (`Ctrl+Shift+B`) to open a palette; clear the color in the palette to return to the theme default, or click **Clear Format** (4.20.0) to clear all text formatting without removing embedded objects. Custom text styling is disabled inside code blocks (4.22.0). Use **Paste as Plain Text** (4.21.0) to paste without incoming formatting.
4. Use the toolbar to add a task list, insert a table by selecting its dimensions, or start a code block. Tables support moving, copying, cutting, and pasting rows and columns as well as **Resize Table** (4.21.0), and pasted HTML tables normalize font sizes so zooming stays consistent (4.22.0). Hover over a code block to choose its syntax highlighting language.

Switching [themes](../customization/themes-and-styles.md) changes the editor's default colors without saving them into the note. Colors you apply yourself are part of the note.

## Insert images and links { #insert-images-and-links }

Paste or drag an image or file into the editor. The choices depend on what you dropped: for example, **Insert As Image** displays a picture, **Insert as Base64** embeds the image data in the note, and **Insert As Relative Link** points to a file instead of copying it. When backing up a note, include any separate image files it uses.

You can resize a picture in the note. If an image won't load, try a PNG or JPEG: the [Rich Text image loader](https://github.com/vnotex/vnote/blob/v4.19.0/src/controllers/richtextviewwindowcontroller.cpp) excludes SVG and SVGZ and limits image files to 32 MiB and 16,384 pixels per side.

To turn existing text into a link, select it and choose **Insert Link** (which supports `#` heading search for Rich Text headings since 4.22.0, stripping section numbers from self-file heading titles). Hover over the link to see its full destination in the status bar. Right-click a heading to copy its heading link (4.20.0), or right-click a link to **Edit Link**, **Copy Link**, or **Remove Link** (since [5.0.0](https://github.com/vnotex/vnote/releases/tag/v5.0.0)). `Ctrl+Click` previews supported targets when [link previews](editor-basics.md#link-previews) are enabled, and `Ctrl+Click` on an image opens the image viewer (4.22.0); **Open Link** bypasses the preview.

## Navigate and reorganize sections

Use **Outline** to jump to a heading. Automatic heading section numbers are supported for Rich Text notes since [4.20.0](https://github.com/vnotex/vnote/releases/tag/v4.20.0). For a visual overview, choose **Mind Map** (`Ctrl+G, F`). In a writable note, you can rename a heading, add a heading, or move a section from this [outline mind map](mind-maps.md#outline-mind-maps). These edits change the source note, not a separate mind-map file.

Use [Links Graph](editor-basics.md#links-graph) to explore links between notes rather than headings within one note.

## Adjust the editor

Open **Settings → Editor → Rich Text Editor**. The [editor settings](https://github.com/vnotex/vnote/blob/v4.19.0/src/widgets/dialogs/settings/richtexteditorpage.cpp) control how you work without requiring manual changes to each note.

| Setting | Effect |
| --- | --- |
| **Line spacing** | A multiplier from `1.0` (default) to `5.0`. |
| **Constrain image width to viewport** | Scales wide images proportionally to fit the editor. On by default. |
| **Maximum image width** | Caps the displayed width in pixels. `0` removes the fixed cap without disabling the viewport limit. |
| **Code block language selector** | Shows the floating language control on the active or hovered block. On by default. |
| **Wrap lines in code blocks** | Off by default. Enable it to use the editor's **Wrap mode** for long lines of code. |

If line spacing or wrapping in an existing code block hasn't changed, save and reopen the note. VNote applies these changes on load or when the note has no undo history. New code blocks use the new wrapping setting immediately.

## Share a copy

Choose [Export](../productivity/export.md#rich-text-exports) (`Ctrl+G, T`) for **Markdown**, **HTML**, **PDF**, or **Custom** output. Keep the original `.vhtml` for editing: Markdown cannot represent every font and color choice. Rich Text does not support [note-body encryption](../managing-notes/encrypted-notes.md).
