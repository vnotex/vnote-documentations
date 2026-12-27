# Settings

Most of VNote's behavior can be adjusted, either through the **Settings** tab or by editing configuration files directly. This page explains how VNote's configuration is layered, where the files live, and how to make VNote portable.

## The Settings tab

Choose **Settings → Settings** from the main toolbar to open a tab in the main window, where you can change common options — appearance and [theme](themes-and-styles.md), editor behavior, [Vi mode](../editing/vi-mode.md), read/render options, [image host](../editing/images-and-image-host.md), and more. Click **Apply**, or use the editor **Save** shortcut (`Ctrl+S` by default), to save changed settings. Most supported changes apply immediately; follow any restart or reopen notice for the option you changed. **Edit JSON** on the Settings toolbar opens your `vnotex.json` in VNote for options not exposed in the form; see the configuration layers below.

![The Settings tab](../assets/screenshots/settings.webp){ .screenshot loading=lazy }

## General settings

Under **Settings → General**, you can control startup, naming, and shortcut policy:

- **Application display name** changes the name shown in window titles, the system tray, and **About**. Restart VNote after saving; an empty value resets the name to `VNote`.
- **Start VNote on system startup** is available on Windows. Enable it to launch the current VNote executable automatically when you sign in to your Windows account. Saving the setting reports an error if the per-user startup entry cannot be updated.
- **Allow Ctrl+Alt shortcuts** is on by default. Disable it to avoid conflicts with `AltGr` on some keyboard layouts, then restart VNote. It suppresses configured shortcuts containing `Ctrl+Alt`, including global hotkeys, without deleting your custom bindings.

## Keyboard shortcuts

In **Settings → Shortcuts**, filter by action, key sequence, or scope. Double-click an action to record a shortcut and check for conflicts, or select **Clear** or **Restore Default**. Click **Apply** and restart VNote to use the new bindings. See [Customizing a shortcut](keyboard-shortcuts.md#customizing-a-shortcut) for chords, global hotkeys, and alternative bindings for mind maps.

## Shared input mode { #shared-input-mode }

Choose **Settings → Editor → Input Mode → Input mode** to select **Normal**, **Vi**, or **VSCode** (the default). This shared page also contains **Vi Input Mode → Ctrl+C/X to copy/cut**. Since 4.15.1, input-mode settings are consolidated here rather than under Text Editor; existing selections are preserved across text and Markdown editors. See [Vi Mode](../editing/vi-mode.md), the [tagged settings page](https://github.com/vnotex/vnote/blob/v4.15.2/src/widgets/dialogs/settings/inputmodepage.cpp), and [preference migration](https://github.com/vnotex/vnote/blob/v4.15.2/src/core/configmgr2.cpp).

## Tabs and previews

- **Settings → Note Management → Default open mode** chooses **Edit** (the default) or **Read**. Upgrading from below 4.15.1 resets the previous opening mode to Edit once; Read preferences saved afterwards are honored. See [opening modes and the upgrade behavior](../editing/editor-basics.md#edit-mode-and-read-mode).
- **Settings → Note Management → Always open notes in new tabs** controls ordinary note opening. Disable it to reuse the current tab; hold `Ctrl` while activating a note to request a new tab. Replacement still asks about unsaved changes. To keep a tab open even when reuse is enabled, right-click it and choose **Pin Tab**. Pinned tabs are also skipped when closing tabs in bulk. See [Tabs, splits, and navigation](../editing/editor-basics.md#tabs-splits-and-navigation).
- **Settings → Editor → Preview links in an overlay** opens supported local file links over the source note. For Markdown links, the target must resolve to an open notebook; outside-notebook files may open through the system application instead. The link context menu's **Open Link** bypasses the overlay and opens in a new tab regardless of the ordinary new-tab preference. See [link previews](../editing/editor-basics.md#link-previews).
- **Settings → Markdown Editor → Read → Unload inactive web view after** releases a hidden tab's Markdown web view after the configured number of minutes (default **5**). The range is **0–1440 min**; **0** is displayed as **Never**. Returning rebuilds the preview from the current Markdown without losing unsaved text or Undo history.

## Rich Text editing

Use **Settings → Editor → Rich Text Editor** to adjust line spacing, fit wide images to the editor or set a maximum width, and wrap long lines in code blocks. See [Rich Text](../editing/rich-text.md) for editing `.vhtml` notes.

## Markdown editing experience

The Markdown view's toolbar menu offers **Markers Concealment** presets: **None**, **Passive**, **Moderate**, and **Aggressive**. They replace the older separate marker/long-link concealment toggles. VNote 4.14.4 also offers three editing experiences and shows the chooser again when upgrading from earlier versions; your saved preset remains unchanged until you accept a choice. See [Markers Concealment](../editing/editor-basics.md#markers-concealment) for the differences and how to change the experience later.

**Settings → Markdown Editor → Read → Auto Section Number** is off by default for new or missing settings since 4.15.0; saved preferences are preserved. Edit-mode numbering remains off by default, while the Outline default and each window's **Allow Auto Section Number** remain on. See [Heading numbering](../editing/editor-basics.md#heading-numbering) for these separate controls.

Under **Settings → Markdown Editor**, **Suggest tags when typing #** (enabled by default since 4.21.0) controls automatic hashtag completion in the `Ctrl+N` popup; turn it off to keep manual completion only. [AsciiDoc](../editing/asciidoc.md) saves its own independent **Markers Concealment**, **Live Preview**, and **In-Place Preview** preferences.

## Markdown safety and math

**Settings → Markdown Editor → Read → Protect Markdown from XSS** blocks unsafe HTML and URLs in Markdown readers, live previews, and exports. Keep it enabled; disable it only for trusted notes. Filtering is always enforced for [encrypted notes](../managing-notes/encrypted-notes.md), even if you turn this option off.

External-link warnings and their remembered **Never Ask** preference are shared across Markdown, [Typst](../editing/typst.md), and mind maps. Local-file and custom-protocol warnings also offer **Never Ask**, with the saved choice shared across their warning paths. Only suppress a warning when you trust the target; these choices do not bypass protected-note authorization or locking safeguards.

**Settings → Markdown Editor → Math renderer** selects **KaTeX** (default), **MathJax**, or **Typst**. Typst uses its own syntax inside the existing dollar delimiters; fenced `typst` blocks are independent of this choice. See [Math & Diagrams](../editing/math-and-diagrams.md) for examples and protected-note restrictions.

## File associations and HTTP API

On Windows, **Settings → File Associations** can register per-user **Read in VNote** and **Edit in VNote** context-menu actions for the applied built-in suffixes without administrator privileges. Reading opens a detached window; editing opens the main window. See [File Types](../managing-notes/file-types.md).

**Settings → HTTP API** manages the optional loopback listener and notebook-scoped client tokens. Only listener settings live under `httpApi` in local `session.json`; HTTP API settings in `vnotex.json` are ignored, not migrated. Token verifiers live in a separate protected registry, not in either preferences file. Use Settings to issue and revoke tokens, and keep the listener off unless needed. Follow the [HTTP API guide](../productivity/http-api.md) for permissions, storage, and network safety.

## Layers of configuration

VNote's configuration is layered, applied in order:

- **Default configuration** — the application's built-in defaults. These live inside the program itself; there is no annotated file on disk to copy from. To customize a value, set it in your *user configuration* file, where it overrides the default.
- **User configuration** — your overrides in the main `vnotex.json` file, in the user configuration folder. Supported main-configuration keys here take precedence over their defaults; local-only settings such as the HTTP API listener are separate.
- **Session configuration** — session state such as the notebook list and the main window's geometry. This is the `session.json` file. VNote writes it continuously while running and flushes it on close, so close VNote before editing it by hand.

## What's in the configuration folder

Choose **Settings → Open Configuration Folder** to locate your configuration. The folder contains several folders and the main file:

```
.
├── dicts               (dictionaries for spellcheck)
├── syntax-highlighting (Kate syntax-highlighting files for the text editor)
├── tasks               (task definitions; see Tasks)
├── themes              (VNote themes)
├── web                 (resources used by read mode)
└── vnotex.json         (main configuration file)
```

To customize the fields in `vnotex.json`, add or edit the keys you need — VNote merges your file over its built-in defaults. Related per-feature folders you will see referenced elsewhere include `tasks` (see [Tasks](../productivity/tasks.md)) and `templates` (see [Templates](../editing/templates.md)).

## Make VNote portable

You can bundle the configuration next to the executable so the whole setup travels together — for example on a USB drive:

1. Close VNote first.
2. Create a folder named `config` next to the executable (such as `vnote.exe`).
3. Inside it, VNote uses two subfolders: `app` (application settings, including `vnotex.json`) and `local` (session and cache, including `session.json`). VNote creates them on first run.

When a `config` folder exists next to the executable at startup, VNote reads and writes configuration there instead of the system-wide location.

## Related customization

- [Themes & Styles](themes-and-styles.md) — change the look of the interface, editor, and read mode.
- [Keyboard Shortcuts](keyboard-shortcuts.md) — remap actions, including [United Entry](../search/united-entry.md).
- [Mind Maps](../editing/mind-maps.md) — native editor settings, including node-properties placement that applies immediately without reopening the map.
- [Notebooks, Folders & Notes](../managing-notes/notebooks-folders-notes.md) — notebook-specific recycle bin location and retention settings.
- [Encrypted Notes](../managing-notes/encrypted-notes.md) — protection settings and **Settings → Lock All**.
- If VNote crashes after a version update, deleting `vnotex.json` from the user configuration folder is a common fix — see the [FAQ](../help/faq.md).
