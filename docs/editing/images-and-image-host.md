# Images & Image Host

Notes often need pictures, and VNote makes images painless: paste one and it is saved into your notebook and linked automatically. When you want to share a plain Markdown file without shipping the image files, an **image host** stores your pictures online instead.

## Inserting images

Paste a screenshot or copied image into the editor, or use **Insert Image**. The dialog offers two choices:

- **Image file** saves a separate image and inserts its link. For local storage, the file goes into the notebook’s assets — by default `vx_assets` in the notebook root, in a per-note subfolder.
- **Base64** embeds the image bytes in the Markdown body using a reference-style image and a data-URI definition. It needs no separate image file; custom width/height fields are disabled for this choice.

**Image file** is the ordinary default; **Base64** is placed first and selected by default for encrypted Markdown. Base64 is encoding, not encryption: embedded bytes are protected only when saved inside an [encrypted note body](../managing-notes/encrypted-notes.md). Separate image files and image-host uploads are not protected by note encryption.

**Settings → Editor → Default image format** controls clipboard images saved as files. Since 4.15.2, **PNG** is the default for new profiles and missing or invalid format settings: it is lossless and preserves transparency. A saved **JPEG** preference is retained, with JPEG now encoded at **quality 100** and transparency composited onto white; quality 100 does not make JPEG lossless. Original files and URLs retain their formats, and Base64 insertion remains lossless. See the [4.15.2 release notes](https://github.com/vnotex/vnote/releases/tag/v4.15.2) and [tagged image encoder](https://github.com/vnotex/vnote/blob/v4.15.2/src/widgets/dialogs/imageinsertdialog.cpp).

You can also insert an image from a file, or drag and drop one into the editor. Because images live inside the notebook, they travel with it when you copy or [sync](../managing-notes/notebook-sync.md) the notebook.

![The Insert Image From Clipboard dialog, with a preview and fields for the title and alt text](../assets/screenshots/image-insert.webp){ .screenshot loading=lazy }

```md
![alt text](vx_assets/example.png)
```

## Viewing images { #viewing-images }

Open an image file directly to view it in a **read-only tab** (with animated GIF playback since 4.22.0); image file associations are configurable in **Settings**. This is separate from inserting an image into a note.

In Markdown, [AsciiDoc](asciidoc.md), [Rich Text](rich-text.md), and [Typst](typst.md), **View Image** (or `Ctrl+Click` on an image since [4.22.0](https://github.com/vnotex/vnote/releases/tag/v4.22.0)) opens the unified native **ImageViewer** overlay with zoom, pan, reset-to-fit controls, and animated GIF playback (including animated GIFs in Rich Text previews since [5.0.0](https://github.com/vnotex/vnote/releases/tag/v5.0.0)). In [mind maps](mind-maps.md) (including read-only maps), use **View Image** or double-click an image to open the static image viewer overlay. Close the overlay to return to the note; locking a protected note also closes its protected image previews.

## Image size

Images are inserted at their natural size, but you can give them an explicit one. The **Insert Image** dialog has optional **Width (px)** and **Height (px)** fields; they are empty by default, and the image's natural size is shown as the placeholder, so filling in just one of them is enough.

For an image that is already in the note, right-click it in edit mode; image actions now appear directly in the context menu:

- **View Image** opens a zoomable image overlay.
- **Copy Image** copies a local image to the clipboard; for an online image or rendered preview, **Copy In-Place Preview** copies what the in-place preview shows (aligned across Markdown, AsciiDoc, and Typst since [5.0.0](https://github.com/vnotex/vnote/releases/tag/v5.0.0)). Image context actions also work inside Markdown table cells (4.22.0).
- **Copy Image Address** copies the link target.
- **Resize Image** opens the width/height dialog with a **Scale (%)** slider. `100%` is the current size; moving the slider scales both dimensions proportionally. Manually changing dimensions establishes a new baseline. If dimensions are unavailable, enter both width and height to enable scaling; VNote does not fetch a remote image merely to resize it.

VNote rewrites the link with as little churn as possible:

- A Markdown image that gets a size is rewritten as an `<img …/>` tag, because Markdown alone cannot express one.
- Clearing the size of a Markdown link written with the `=WxH` suffix returns it to plain Markdown.
- An existing HTML `<img>` is edited in place. Entering `0` removes that dimension, and VNote converts the tag back to Markdown only when the result is a clean round trip.
- Hand-written attributes such as `class`, `style` and `data-*` are preserved.

Mind-map image context menus also offer **View Image**, **Copy Image**, **Copy Image Address**, and **Resize Image**. Resizing a node image participates in the map's Undo/Redo history; it does not rewrite Markdown source.

## Legacy image folders

Notes created by older VNote versions keep their pictures in a `vx_images` or `_v_images` folder instead of the assets folder. When you open such a note, an inline banner offers to tidy it up: **Migrate to Assets Folder**, **Not Now**, or **Don't Ask Again**.

Migration moves the files on disk. If another note links to the same picture in the shared legacy folder, that link breaks — so migrate a set of notes together, or leave them as they are. See [Notebooks, Folders & Notes](../managing-notes/notebooks-folders-notes.md) for how these folders relate to the notebook layout.

## Local images vs. image host

For images stored outside the note body, choose local storage or an image host in the editor:

- **Local images** — files are stored inside the notebook. Self-contained and offline-friendly.
- **Image host** — images are uploaded to an online service, and the note links to the online URL. The Markdown file then references nothing local, so you can share the plain text and readers see the images from anywhere.

A useful workflow when your connection is poor: insert images **locally** while writing, then **upload all images** in the note to an image host at the end.

## What an image host is

An **image host** is an online service that holds your images. Unlike local images, an image-hosted note carries no image files with it — you can hand someone just the Markdown text and they still see every picture, loaded online.

## Setting up an image host

First configure an image host in **Settings**. VNote supports three image-host types — **GitHub Repository**, **Gitee Repository**, and **Custom Command** — then choose local images or the image host in the editor.

### GitHub / Gitee

Gitee follows a similar process; GitHub is used here as the example.

1. In GitHub, go to **Settings → Developer settings** and generate a new **Personal access token**.
2. Select the **repo** scope, generate the token, and copy it.
3. Create a **public** repository to hold the images. Generate the default `README` so the repository has an initial commit.
4. In VNote, add a new image host and fill in the **Personal Access Token**, **User Name**, and **Repository Name**.

Once configured, uploading an image (or all images in a note) pushes the files to that repository and rewrites the links to their online URLs.

### Custom Command

The **Custom Command** type uploads images by running an external command you define, so you can integrate any uploader or image service that provides a command-line tool. VNote passes the image to your command and uses the URL it returns.

## How the editor manages image files

The editor keeps a note's local image files in step with its content, so you rarely have to touch the assets folder yourself:

- **Unused images are cleaned up.** When you close the last view of a note, VNote removes local image files that the note no longer references — images that were present when you opened it or inserted during the session but later deleted. This keeps the assets folder from filling up with orphaned files. Cleanup of unused images at an **image host** is optional and controlled by **Clear unused images at image host (based on current file only)** in [Settings](../customization/settings.md).
- **Linked images are copied on paste.** When you paste text that contains relative links to existing local images (for example content moved from another note), VNote asks whether to **Paste with Linked Images** or **Paste as Plain Text**. Choosing *Paste with Linked Images* copies each referenced image into the current note's assets and rewrites the links, so they stay valid in the new location; repeated references to the same source are copied only once, and a summary reports how many were copied or skipped.

## Tips

- Keep tokens private — treat a personal access token like a password.
- For portable, offline notes, prefer local images; for public sharing, prefer an image host.
