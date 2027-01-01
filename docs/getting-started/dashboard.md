# Dashboard

When VNote opens, you land in its main interface. This page introduces the areas you will use every day so the rest of the documentation feels familiar.

## The main interface

VNote's window is organized into three parts: the dock widgets on the sides, the content area in the middle, and the toolbar and menus along the top.

![VNote's main window: dock widgets on the sides, the content area in the middle](../assets/screenshots/main.webp){ .screenshot }

## Notebooks panel

On the left, the **Notebooks** panel shows your **notebooks**, **folders**, and **notes** in a tree. Use it to switch notebooks, expand folders to any depth, and open notes. Right-click any item for actions such as creating, renaming, importing, and exporting. The panel's title-bar menu offers two layouts: **Combined View**, which shows folders and notes in a single tree, and **Separate View, Double Columns**, which puts the folder tree and the selected folder's notes side by side. See [Notebooks, Folders & Notes](../managing-notes/notebooks-folders-notes.md).

![The Notebooks panel in the two-column layout](../assets/screenshots/notes-two-columns.webp){ .screenshot loading=lazy }

## Content area

The middle area is the **Content Area**, where you read and edit notes. VNote opens notes in **tabs**, so you can keep several notes at once and switch between them. Tabs can be split into multiple side-by-side views, which is handy for comparing notes or writing while referencing another.

## Dock widgets

Around the content area are dock widgets. They can be dragged and dropped freely and docked to the left, top, right, or bottom of the window. The most used are:

- **Notebooks** — the notebook/folder/note tree described above.
- **Outline** — the interactive heading structure of the current note; click a heading to jump to it.
- **Search** — full-text and name search across notebooks; see [Search Panel](../search/search-panel.md).
- **Tags** — browse and filter notes by [tag](../managing-notes/tags.md).
- **History** — recently opened notes; see [Quick Access & History](../managing-notes/quick-access-history.md).
- **Snippets** — insert reusable text; see [Snippets](../editing/snippets.md).
- **Comments** — available for views that support comments, such as the [PDF viewer](../managing-notes/pdf-viewer.md); hidden for unsupported views.
- **Tools** — hosts tools supplied by the active view, such as [mind-map node properties](../editing/mind-maps.md). Its title follows the active tool panel, and it is unavailable when the view supplies no panel.

Show or hide available docks through **View → Windows List**. Use **Settings → Reset Main Window Layout** to restore the layout after rearranging it.

## Stickers

The Home tab itself is built from **stickers** — small panels you arrange on a grid. A new configuration starts with **Greeting**, **Calendar**, **Activity**, **History**, **TODOs**, and (since [5.0.0](https://github.com/vnotex/vnote/releases/tag/v5.0.0)) **Momo**. Use **Add Sticker** to add more and **Reset Dashboard** to restore the default layout; a sticker's header has a **Remove** button. Upgrading preserves existing layouts: add **TODOs** or **Momo** with **Add Sticker** rather than resetting a board you have customized.

The board is **locked** by default, so a stray drag cannot disturb it. Choose **Unlock Dashboard** to rearrange:

- Drag a sticker's centre to move it, or drag an edge or a corner to resize it.
- From the keyboard, press `Tab` to focus a sticker, then move it with the arrow keys and resize it with `Shift` and the arrow keys — one grid cell per press.
- While the board is unlocked, clicks go to the layout rather than to a sticker's content. A drop outside the board is clamped back inside, a drop on an occupied region is rejected, and `Esc` or a right-click cancels the drag.

Lock the board again when you are done. Moving and resizing happen on the board itself: the old header **Move** submenu and **Resize…** dialog are gone, and the header keeps only **Remove**.

### Greetings and usage tips

The **Greeting** sticker normally shows a time-of-day greeting. During the first five minutes of each hour, it shows a usage tip instead. Separately, VNote can show a daily **VNote Tip** notification at startup: choose **OK** to dismiss it or **Never show again** to disable future daily tips. Tips follow the interface-language preference, rather than the regional date/number format.

### TODOs sticker { #todos-sticker }

The **TODOs** sticker manages tasks in a real `.todo` file, shared with the [TODO Planner](../productivity/todo-planner.md), not the executable [Tasks](../productivity/tasks.md) system. If no file is configured, look for the **TODOs** notification: once VNote finds and reads the default `My TODOs.todo`, it shows the full path and remembers it in session settings. To use another existing TODO file, click the sticker's **Settings** icon.

If the configured TODO file is missing, VNote can create it in a writable location without overwriting existing contents. If it reports a missing notebook, read-only location or unsaved draft, follow that message rather than replacing the file.

- Select a real list, **My Day**, **Important** or **Planned** from the view selector.
- Type in **Add Task** and press `Enter`. When needed, a dialog asks for the destination list; adding from **Planned** also asks for a due date.
- Select a date in the **Calendar** sticker to show tasks due on that date; since [4.17.0](https://github.com/vnotex/vnote/releases/tag/v4.17.0), the Calendar navigation bar also includes a **Today** button to jump back to the current date. Choose another list or smart view to leave this due-date view; this does not change tasks' dates or My Day membership.
- Use each row's circular completion control, importance star and My Day sun directly. Expand or collapse **Completed** to review finished tasks.
- Double-click a task, or select it and press `Enter`, to open it in the planner. Merely selecting a row or toggling its controls keeps you on the dashboard. The icon-only **Edit** action opens the backing file for fuller editing.

These controls are available when the dashboard is locked for normal use. See [planning views](../productivity/todo-planner.md#planning-views) for the distinction between My Day and a due date. Sources: [4.15.0](https://github.com/vnotex/vnote/releases/tag/v4.15.0), [4.15.1](https://github.com/vnotex/vnote/releases/tag/v4.15.1), [sticker controls](https://github.com/vnotex/vnote/blob/v4.19.0/src/widgets/dashboard/todosticker.cpp) and [default file notification](https://github.com/vnotex/vnote/blob/v4.19.0/src/controllers/todostickercontroller.cpp).

### Momo sticker { #momo-sticker }

Introduced in [5.0.0](https://github.com/vnotex/vnote/releases/tag/v5.0.0), the **Momo** sticker provides quick memo capture right on Home, backed by a real `.momo` file shared with [Momo](../productivity/momo.md). If no file is configured, VNote automatically locates or creates `My Momos.momo` — preferring the default notebook if it is open, otherwise using the current or first open notebook (or opening the default notebook when none are open) — shows a notification with the full chosen path, and remembers it in session settings. Click the sticker's **Settings** icon to choose another existing `.momo` file.

Type a thought in the editor and press `Ctrl+Enter` to append it as a timestamped memo. Recording from the sticker preserves any live trailing draft open in the full Momo view and recovers cleanly across sync or external file updates.

## Notifications

The toolbar notification button shows a badge when something needs your attention. It opens the notification centre, a newest-first list where an entry can offer **Details** or its own actions, and **Clear All** empties the list. Important messages also appear as a toast over the window — or as a tray balloon when the main window is hidden. The daily-tip opt-out described above does not disable other notifications.

## Toolbar and menus { #toolbar-and-menus }

The top of the window provides quick access to common actions — new note, import, export, [Quick Access](../managing-notes/quick-access-history.md), [Tasks](../productivity/tasks.md), [United Entry](../search/united-entry.md), [Settings](../customization/settings.md), and more. The **New → Quick Note** action lets you jot something down instantly without deciding where it belongs yet — see [Quick Note](../productivity/quick-note.md).

The text-only **View** menu contains window/layout controls and **Windows List**. The text-only **Settings** menu contains **Settings**, **Themes**, **Open Configuration Folder**, and help entries such as **Markdown Guide**, **Shortcuts Help**, and **2026 Year in Review** (since [5.0.0](https://github.com/vnotex/vnote/releases/tag/v5.0.0), a dynamically generated read-only local Markdown report with Mermaid charts summarizing your activity, notebooks, and tags; it also opens automatically once on upgrade when qualifying 2026 activity or notes exist and the report has not already been shown). Its **Lock All** action is described in [Encrypted Notes](../managing-notes/encrypted-notes.md).

## Keyboard-first navigation

Beyond clicking, VNote is built for the keyboard. Press the [United Entry](../search/united-entry.md) shortcut and type plain text to search filenames across all open notebooks, or use explicit `>` commands such as `>history` and `>task`, and use [Keyboard Shortcuts](../customization/keyboard-shortcuts.md) — including full [Vi mode](../editing/vi-mode.md) — to work without leaving the home row.

## Next steps

- Start organizing with [Managing Notes](../managing-notes/index.md).
- Learn the editor in [Editor Basics](../editing/editor-basics.md).
