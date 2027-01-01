# TODO Planner

The native **TODO Planner** turns a `.todo` note into lists of actionable tasks, with daily planning, due dates, reporting, Markdown notes and checklist steps. Introduced in [4.15.0](https://github.com/vnotex/vnote/releases/tag/v4.15.0), it is separate from [Tasks](tasks.md), the JSON-based system for running programs and scripts.

## Create or open a planner { #create-or-open }

1. Select a notebook folder and choose **New Note**.
2. Set **Type** to **TODO**, name the note and create it. The note uses the `.todo` extension.
3. Open the note from the notebook tree. Existing `.todo` files also open in the native planner.
4. Select **Tasks** to start with the default list, or choose **New List**, enter a name and choose a group or **No group** for a top-level list. In the selected list, type in **Add a task** and press `Enter`. Since [5.0.0](https://github.com/vnotex/vnote/releases/tag/v5.0.0), pasting two or more non-empty lines into **Add a task** prompts whether to immediately **Add N Tasks** (one per line, using the current destination list, due date, and view defaults) or paste as **One Task** (flattening line breaks into spaces in the input for you to edit and submit).

The planner is a **Tasks-only**, full-width interface, not a Markdown source/preview split. Its minimal toolbar provides **Attachments** and **Links Graph** buttons ([4.17.0](https://github.com/vnotex/vnote/releases/tag/v4.17.0)). Its underlying file is Markdown-backed, but you work through the planner controls. Changes save automatically **independently of the global save policy**. TODO notes require unencrypted files; see [File Types](../managing-notes/file-types.md).

For a quick entry point from Home, use the [TODOs dashboard sticker](../getting-started/dashboard.md#todos-sticker) and choose this same file in the sticker's **Settings**.

## Organize lists and groups { #lists-and-groups }

Use lists for projects or areas such as work and home, and groups to gather related lists. The **New group** icon beside **New List** creates a group. Single-click a group heading to expand or collapse it. Lists belonging to **Default** appear at the top level rather than beneath a Default heading; custom groups appear before these ungrouped lists.

The built-in **Tasks** entry shows only the default list. Adding or moving a task there creates the list if needed. A list you name “Tasks” yourself stays separate. VNote writes the generated headings `Default` (group) and `Tasks` (list) in the `.todo` file regardless of the interface language. Switching languages changes the displayed label, not the stored headings.

- **Rename a list:** edit its title above the task area, or use **Rename** in its menu. The name is committed when editing finishes. Pending names are preserved when switching lists or saving.
- **Add context:** open **More → Edit Description**. The description appears below the list title.
- **Choose an icon:** click the icon beside the list title. Search emoji names or paste an emoji into the selector, then select it; **Remove icon** clears the list icon.
- **Reorganize:** drag lists to reorder them or move them into groups; drag group headings to reorder groups. The list menu also offers **Move List To Group** and, for grouped lists, **Remove from Group**. Groups stay before ungrouped lists.
- **Reuse a list:** choose **Duplicate** from its menu.
- **Copy a list as plain text:** right-click the list and choose **Copy**. The clipboard includes completion marks, indented notes without Markdown formatting, checklist steps and completed tasks even if **Completed** is collapsed. To copy only the current search results or smart view, use **More → Copy** in that view.
- **Manage a group:** right-click its heading for **Rename**, **New List** or **Ungroup Lists**.

Deleting a list also deletes its tasks; read the confirmation before proceeding. Use the archive operation below when you want to retain completed work instead.

## Plan your day and dates { #planning-views }

Every task belongs to a real list. The sidebar's smart views collect tasks from lists in the **current file**; selecting a view does not move the tasks.

| View | What it shows | How to use it |
|------|---------------|---------------|
| **My Day** | Tasks assigned to today | Toggle the sun beside a task's star, or use **Add to My Day** / **Remove from My Day** in its context menu. |
| **Important** | Tasks marked important | Toggle the importance star. |
| **Planned** | Tasks with a due date | Set a due date in task details or its context menu. |
| **All Tasks** | Tasks across all lists in this file | Review the whole planner. Switch to a list or another planning view to add tasks. |
| **Report** | Completed tasks from the last seven calendar days (with a completion date) | Review recently completed tasks grouped under dated headings, and use **More** to copy or export them as **Markdown** or **HTML** ([4.17.0](https://github.com/vnotex/vnote/releases/tag/v4.17.0)). |

**My Day is not a due date.** A task can be important, due next week and still be something you want to work on today. My Day membership is date-specific: yesterday's tasks stop belonging to today's My Day after midnight, without being deleted or marked complete. In 4.15.2 the row labels and My Day actions refresh to reflect the new day, including previously expired membership. Add a task again if you want it in today's plan.

### Add or move a task

1. In a list, **My Day**, **Important** or **Planned**, type in **Add a task**. Quick add is hidden in **All Tasks**, **Report** and search results.
2. Hover over **Select List** to check the destination. It defaults to the open list or, in a smart view, **Tasks**. Click the icon to choose another list. Switching lists or views resets the destination but keeps your draft text and due date. Searching and clearing the search within the same view keeps all three.
3. Use **Add Due Date** if needed (in **Planned**, quick-add defaults to **Today** since 4.21.0), then press `Enter` in the task field. Adding from **My Day** puts the task in today's plan; adding from **Important** stars it.

You can also select text in Markdown, AsciiDoc, Typst, Rich Text, or Plain Text editors and right-click [**Add as TODO**](../editing/editor-basics.md#selection-actions) to create tasks with an automatic source back-link note.

To move an existing task, right-click it and choose **Move Task to...**. This menu and **Select List** follow sidebar order: **Tasks**, grouped lists (including those in collapsed groups), then ungrouped lists. The move menu omits the task's current list.

To change an existing task's date, open its details and click **Add Due Date** or the current date. Choose **Today**, **Tomorrow**, **Next Week**, **Pick A Date** or **Remove Due Date** as appropriate (due-date presets are grouped as radio actions since 4.21.0). The task context menu also provides common date actions, including **Due Next Week** ([4.17.0](https://github.com/vnotex/vnote/releases/tag/v4.17.0)) and **Remove Due Date** when a due date is set ([5.0.0](https://github.com/vnotex/vnote/releases/tag/v5.0.0)).

## Complete tasks and edit details { #task-details }

Use the circle on a task row to complete or reopen it, the star to change importance, and the sun to change My Day membership without opening details. Completed tasks move into the collapsible **Completed** section; expand it to review or reopen them. Count badges help you see outstanding work.

Long task titles wrap to fit the task pane. Right-click a task to reuse it:

- **Duplicate** creates a separate task in the same list with “(copy)” added to the title and a new creation time. The copy keeps the original's completion state, importance, My Day and due dates, notes and checklist steps. Reopen the copy if you want to repeat a completed task.
- **Copy Title** (previously **Copy Task Title** before 5.0.0) puts just the title on the clipboard. It also works in read mode, but is disabled for a blank title.

Click a task's body to open **Task details**. In 4.15.2, clicking the already selected task again toggles the details pane. You can also select a task and press `Enter` to open details, or use the pane's close button to return to the task list.

In the details pane:

- Edit the task title and its completion, importance and My Day controls.
- Type into **Add a step** and press `Enter` to add a checklist step nested under the task. Edit step titles and check them off independently; completed steps use strikethrough. A step's options menu can mark it complete or incomplete, or **Delete** it; an incomplete step also offers **Promote to Task**.
- Use the due-date control to plan a deadline.
- Write supporting information in **Add note (markdown supported)**. This embedded Markdown editor fills the available notes area, supports the shared formatting toolbar (including the **Image** button to paste or insert asset-backed images with in-place previews and automatic unused-image cleanup since 4.20.0), configurable editing shortcuts, per-instance font sizing, smart [Insert Link](../editing/editor-basics.md#insert-link) with document context, **Open Link** / **Copy Link**, and `Ctrl+Click` link previews ([4.16.0–4.20.0](https://github.com/vnotex/vnote/releases/tag/v4.20.0)), so you can format and link from task notes without leaving the planner.

## Search and sorting { #search-and-sorting }

Type in **Search tasks** in the sidebar to search across the current file. Matching is case-insensitive and includes task titles, notes, step titles, list names, group names and existing task tag metadata. Search results can come from outside the previously selected list or smart view, hide the quick-add row, and can navigate back to their containing lists (4.16.0); clear the search to return to the previous view. Lists and tasks also support keyboard navigation mode.

The underlying planner supports tag filtering, but the task interface does not expose a separate tag editor or tag-filter control. Use **Search tasks** to find existing tag text; do not assume that typing a hashtag creates task metadata. This is separate from tagging whole notes with the notebook [Tags](../managing-notes/tags.md) panel.

Open **More → Sort by** to choose **Importance**, **Due Date**, **Added to My Day**, **Name** or **Creation Date**, and toggle **Sort by Completion Date** for completed tasks ([4.17.0](https://github.com/vnotex/vnote/releases/tag/v4.17.0)). The chosen task sort order is remembered across TODO files and application restarts. Choose **Manual** to restore document order. To arrange task rows by dragging, select a real list, clear search and use **Manual**.

To share the current view in its sorted order, open **More** and choose **Copy** for plain text, or copy or export as **Markdown** or **HTML**. **Copy as Markdown** escapes punctuation in titles so that literal text such as `*urgent*` stays literal. Markdown formatting in task notes is preserved.

## Adjust the layout { #layout }

Drag the pane dividers to adjust the **Lists** and **Task details** widths. VNote remembers those widths across list switches, narrow layouts and restarts. In a narrow window, use the **Show lists and search** navigation button to reach the sidebar, and close task details to return to the task list.

Document zoom is not supported in the TODO editor, keeping the task layout stable; task-note details support per-instance Markdown font sizing. Adjust the panes or window size for the overall planner layout.

## Archive completed work { #archive-completed }

Archiving moves completed tasks out of the active planner without throwing away their notes or checklist steps.

1. Open an editable `.todo` file that contains completed tasks.
2. Click the **Archive Completed Tasks** icon beside the list-creation controls.
3. Read the confirmation: the operation covers **all completed tasks in this file**, not just the currently visible list or search results.
4. Confirm to move them into a new sibling `.archived.todo` file. VNote reports the archive destination when the operation finishes.

The archive retains the tasks' Markdown notes, nested steps, metadata, and referenced attachments and images (copied into the archive's assets with rewritten links since 4.20.0; files still referenced by remaining tasks stay in the original note, and Undo restores the tasks without deleting the archive), together with their containing group/list hierarchy. The original file keeps **all its groups and lists**, even those left empty. Open the reported archive file in the planner to review it.

!!! warning "If the move is incomplete"
    Keep the archive file and read the error message. If VNote could not save the original before archiving, it reports that no tasks were archived. If the archive was written but the original changed, the tasks remain in the original. If the archive was written but the final source save failed, save the original document to finish the move. Check the reported archive and original before retrying or deleting anything; an incomplete move is not a reason to discard the archive.

## Sources { #sources }

The procedures above follow the tagged 4.19.0 implementation: [planner controls and menus](https://github.com/vnotex/vnote/blob/v4.19.0/src/widgets/editors/todoeditor.cpp), [task rows](https://github.com/vnotex/vnote/blob/v4.19.0/src/widgets/editors/todotaskview.cpp), [views, filtering and sorting](https://github.com/vnotex/vnote/blob/v4.19.0/src/models/todomodels.cpp), [automatic saving and full-width view](https://github.com/vnotex/vnote/blob/v4.19.0/src/widgets/todoviewwindow.cpp), and [duplication, copying and archiving](https://github.com/vnotex/vnote/blob/v4.19.0/src/controllers/todoviewwindowcontroller.cpp).
