# Keyboard Shortcuts

VNote supports both single key combinations and **chords** (press one combination, then another). Use **Settings → Shortcuts** to change bindings without editing JSON.

## Customizing a shortcut

1. Open **Settings → Shortcuts**. Filter by action name, action ID (for example `SearchDock`), shortcut, or scope (**General**, **Global**, **Editor**, or **Mind Map**). Custom bindings appear in bold.
2. Double-click the action or select **Edit…**. Press the keys you want to record. **Global** hotkeys take one combination; other scopes accept a sequence of up to four. For **Mind Map** actions, use **Add Alternative** to assign another shortcut to the same action.
3. Check any conflict warning, then click **OK**. To remove all bindings for an action, select it and click **Clear** instead. **Restore Default** returns it to the built-in setting.
4. Click **Apply**, then **restart VNote**. Saving the settings does not switch the active shortcuts until restart.

The [shortcut editor](https://github.com/vnotex/vnote/blob/v4.19.0/src/widgets/dialogs/settings/shortcutspage.cpp) warns about identical sequences and prefixes across scopes. For example, `Ctrl+K` conflicts with `Ctrl+K, F` because the first combination is already an action. The warning names the other action and its scope but does not prevent saving. If both actions can run in the same context, change or clear one binding.

## Chord shortcuts

Some VNote shortcuts are chords, written as two parts separated by a comma. For example:

- `Ctrl+G, S` — open the [snippet](../editing/snippets.md) panel: press `Ctrl+G`, release, then press `S`.
- `Ctrl+G, I` — apply a snippet at the cursor.
- `Ctrl+G, G` — activate [United Entry](../search/united-entry.md).

The `Ctrl+G` prefix leads to a family of "go / global" actions; type the prefix and VNote shows you the follow-up keys.

## Navigation mode

**Navigation mode** lets you reach a widget in a few keystrokes, without the mouse. Press `Ctrl+G, W` and VNote overlays key labels on whatever you can navigate to right now — a whole widget, or the individual items inside one; type the key, or the two-key sequence, shown on the one you want. Any key that does not match cancels the mode, so `Esc` gets you out.

![Navigation mode, with key labels overlaid on the interface](../assets/screenshots/navigation-mode.webp){ .screenshot loading=lazy }

## Default dock and window shortcuts

These application-level actions are the ones you reach for daily. The names are the keys used under `core.shortcuts`, and `Ctrl+G` is the configurable leader key:

| Action | Default | What it does |
|--------|---------|--------------|
| `NavigationDock` | `Ctrl+G, A` | Focus the Notebooks dock. |
| `OutlineDock` | `Ctrl+G, U` | Focus the Outline dock. |
| `SnippetDock` | `Ctrl+G, S` | Focus the Snippets dock. |
| `LocationListDock` | `Ctrl+G, C` | Focus the Location List dock. |
| `SearchDock` | unbound | Focus the Search dock. |
| `HistoryDock` | unbound | Focus the History dock. |
| `TagDock` | unbound | Focus the Tags dock. |
| `ConsoleDock` | unbound | Focus the Console dock. |
| `CloseFocus` | `Ctrl+G, X` | Close the focused dock — or the current tab when the editor has focus. |
| `Detach` | `Ctrl+G, Shift+D` | Detach the current view into its own window. |
| `StayOnTop` | `F10` | Pin a detached window above the others. |
| `Export` | `Ctrl+G, T` | Open the [Export](../productivity/export.md) dialog. |
| `UnitedEntry` | `Ctrl+G, G` | Activate [United Entry](../search/united-entry.md). |

To assign an unbound action, search for its ID in **Settings → Shortcuts**.

In the notebook explorer or file list, press `Shift+Enter` to open the selected note while keeping keyboard focus in the list. Press `Ctrl+Enter` to request a new tab, or `Ctrl+Shift+Enter` to do both. [Pinned tabs](../editing/editor-basics.md#tabs-splits-and-navigation) are never reused for another note.

!!! note "`CloseTab` was renamed"
    The action formerly called `CloseTab` is now `CloseFocus`. A customized `CloseTab` binding in an existing `vnotex.json` is still honored, and is written back as `CloseFocus` the next time the configuration is saved.

## View presentation and global Quick Note

**PresentationMode** defaults to `F9` and belongs to `editor.core.shortcuts`, not the application-level table above. It presents the active [Markdown](../editing/editor-basics.md), [Rich Text](../editing/rich-text.md), [text](../editing/text.md), [Typst](../editing/typst.md), [mind-map](../editing/mind-maps.md), or [PDF](../managing-notes/pdf-viewer.md) view; `Escape` exits. It is distinct from the main-window `FullScreen` action (`F11`).

**NewQuickNote** uses `core.shortcuts.NewQuickNote` (default `Ctrl+Alt+Q`) and is registered as a global hotkey while VNote is running, subject to operating-system availability and shortcut conflicts. It creates a [Quick Note](../productivity/quick-note.md) directly when only one scheme is available, skipping the scheme picker; with multiple schemes it opens the picker. This also works when the main window is hidden. The default-on **Allow Ctrl+Alt shortcuts** setting can disable this and other `Ctrl+Alt` bindings after a restart; see [Settings](settings.md#general-settings).

## Mind Map and task-list shortcuts { #mind-map-and-task-list-shortcuts }

**MindMap**, under `editor.core.shortcuts.MindMap`, defaults to `Ctrl+G, F`. It invokes the shared view-window **Mind Map** action; for document outlines, see [Outline mind maps](../editing/mind-maps.md#outline-mind-maps). Existing profiles inherit the 4.14.4 default unless the binding was explicitly customized or disabled.

In Markdown, `Ctrl+8` inserts an unchecked task-list item and `Ctrl+9` inserts a checked one. These defaults replaced the unordered/ordered-list bindings in 4.13.

## Per-window navigation, scrolling, and Links Graph { #per-window-navigation }

- **Position history (`NavigateBack` / `NavigateForward`):** Since [4.22.0](https://github.com/vnotex/vnote/releases/tag/v4.22.0), press `Alt+Left` and `Alt+Right` to jump backward and forward through your per-window editing and reading position history.
- **Keyboard scrolling:** Since 4.22.0, `Ctrl+Up` and `Ctrl+Down` scroll the active view across all note view windows.
- **Links Graph (`LinksGraph`):** Since [4.20.0](https://github.com/vnotex/vnote/releases/tag/v4.20.0), **Links Graph** is a configurable editor shortcut under `editor.core.shortcuts.LinksGraph` (unbound by default; assign one in **Settings → Shortcuts**).

## Color palettes

In [Rich Text](../editing/rich-text.md) notes and [mind maps](../editing/mind-maps.md), press `Ctrl+Shift+C` for **Text Color** (`TypeTextColor`) or `Ctrl+Shift+B` for **Background Color** (`TypeBackgroundColor`, the selected node's fill on a mind map). Type a swatch's two digits to apply it, `11` for **Auto**, or `Esc` to cancel. Remap these shared palettes under **Editor**; the mind map properties shortcuts `C` and `F` are separate.

## Text-field shortcuts { #text-field-shortcuts }

In editable plain-text fields, `Ctrl+W` deletes selected text or the previous word, and `Ctrl+U` deletes selected text or everything back to the start of the current paragraph. In a single-line field, `Ctrl+U` deletes back to the field's start. These shortcuts act on the focused input field, not on the note tab, and do not modify read-only fields.

## Where shortcuts are defined

For manual changes, choose **Edit JSON** in [Settings](settings.md) and edit the existing keys in `vnotex.json`. **General** and **Global** actions use `core.shortcuts`, and **Editor** actions use `editor.core.shortcuts`. Each takes one sequence as a string, with commas between combinations, or `""` to disable it. For example:

```json
"core": {
    "shortcuts": {
        "UnitedEntry": "Ctrl+G, G",
        "FullScreen": "F11"
    }
},
"editor": {
    "core": {
        "shortcuts": {
            "ApplySnippet": "Ctrl+G, I",
            "PresentationMode": "F9",
            "MindMap": "Ctrl+G, F"
        }
    }
}
```

**Mind Map** actions use arrays under `editor.mindMapEditor.shortcuts`. For example, `"addChild": ["Tab", "Ctrl+J"]` assigns two alternatives. An empty array (`[]`) disables the action's shortcuts; removing the override restores the defaults. Save the file and restart VNote after manual edits. To carry your bindings between machines, see [Make VNote portable](settings.md#make-vnote-portable).

## Shortcuts and Vi mode

When [Vi mode](../editing/vi-mode.md) is enabled, Vi keys handle text editing **inside** a note (motions, operators, insert/normal/visual modes), while VNote's application shortcuts continue to handle app-level actions — switching notes, toggling docks, opening United Entry, applying snippets, and so on. The two layers coexist: Vi for editing text, VNote shortcuts for driving the application.

## Tips

- Learn the `Ctrl+G` prefix first — it unlocks snippets and United Entry, two of the biggest time-savers.
- Navigation mode (`Ctrl+G, W`) is the fastest way to reach a widget you rarely click.
- `Ctrl+G, A` jumps straight to the Notebooks dock without entering navigation mode.
- Reference shortcuts from [tasks](../productivity/tasks.md) with `${config:main.core.shortcuts.<Action>}` if you script around them.
- If a shortcut is inactive, check **Settings → Shortcuts** for conflicts and restart after applying changes. A saved `Ctrl+Alt` binding can still be disabled by the [General settings](settings.md#general-settings). Global hotkeys must also be available system-wide.
