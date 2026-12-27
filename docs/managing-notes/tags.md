# Tags

Folders organize notes by location — a note lives in exactly one folder. **Tags** organize notes by topic, and a note can carry as many tags as you like. Together they let you keep a tidy folder tree while still grouping related notes that live far apart in it.

!!! note "Tags require a bundled notebook"
    Tags are stored in the notebook's index, which only [bundled notebooks](notebooks-folders-notes.md#which-type-should-i-use) have. In a raw notebook the **Tags** button is not shown, and the tag popup reports that tags are not supported for that notebook type.

## What tags are for

Use tags whenever a single folder can't capture how you think about a note. A meeting note might be tagged `project-x` and `2026-q1`; a code snippet note might be tagged `python` and `reference`. Later you can pull up every note with a given tag regardless of where it sits in the folder tree.

Tags are stored in the notebook's configuration, so they travel with the notebook when you copy or [sync](notebook-sync.md) it.

## Add and remove tags

Open a note and use the **Tags** button in the note's toolbar to add one or more tags in the tag popup. Type a new tag name to create it, or pick from tags you already use. Remove a tag from a note the same way. A note keeps working exactly as before — tagging changes nothing in the Markdown file's content.

![Adding a tag to a note from the tag popup](../assets/screenshots/tag-new.webp){ .screenshot loading=lazy }

### Edit tags on several files

Select several notes in the notebook explorer, right-click one of the selected notes, and choose **Tags** to apply one change to the whole selection. The dialog distinguishes three states: a normal selected tag is on every file, an italic partial tag is on only some files and shows an “N of M” tooltip, and an unselected tag is on none of them.

Click a partial or unselected tag to add it to every selected file; click a tag that is already on every file to remove it from all of them. Leaving a partial tag untouched preserves each file's existing state. Only eligible files from the clicked writable bundled notebook are included; folders and the notebook root are ignored.

## Markdown inline `#hashtags` and YAML tags { #markdown-inline-and-yaml-tags }

Since [4.21.0](https://github.com/vnotex/vnote/releases/tag/v4.21.0), Markdown notes also support **inline `#tags`** (including nested paths such as `#project/topic`) and **YAML frontmatter `tags`**:

- Inline hashtags are styled distinctly in both Edit and Read modes.
- Notes carrying inline or YAML tags appear in the **Tags** explorer (displayed without the `#` prefix) and in tag search alongside manual index tags.
- The toolbar tag popup and batch tag picker show dedicated icons indicating whether each tag comes from inline hashtags, YAML frontmatter, or manual index tags. Edit inline and YAML tags directly in the note, or apply tags from other notes as manual tags.
- While typing `#` in a Markdown note, VNote suggests matching notebook tags in the `Ctrl+N` completion popup. Press `Enter` or `Tab` to insert a tag, or `Esc` to keep typing. Disable **Settings → Markdown Editor → Suggest tags when typing #** if you prefer manual `Ctrl+N` completion only.

## Browse notes by tag

The **Tags** dock widget lists all tags in the current notebook. Select a tag to see every note that carries it, then open a note directly from the list. This turns a scattered set of notes into a focused, topic-based view. Long tag names are not truncated: the explorer scrolls horizontally when a label overflows.

![The Tags dock widget listing every tag in the notebook](../assets/screenshots/tags.webp){ .screenshot loading=lazy }

## Change the tag hierarchy { #change-the-tag-hierarchy }

In the **Tags** tree of a writable bundled notebook, drag a tag onto another tag to make it a child of that tag. This changes the parent hierarchy, not the notes' folder locations. Moves stay within the same notebook, and a tag cannot be moved under itself or one of its descendants. Hierarchy drag-and-drop was added in [4.13.0](https://github.com/vnotex/vnote/releases/tag/v4.13.0).

## Find notes by tag with United Entry

[United Entry](../search/united-entry.md) can search by tag, so you can jump to tagged notes from the keyboard without opening the dock. Use the `>find` command with the tag object and a scope; the `>` prefix is required:

- `>find -b tag -s notebook` — search by tag in the current notebook.
- `>find -b tag -s folder` — search by tag in the current folder.
- `>find -b tag -s all_notebook` — search by tag across all notebooks.

Type the command, then the tag keyword, to filter instantly.

## Tips

- Keep a small, consistent vocabulary of tags — a handful of well-chosen tags is more useful than many one-off ones.
- Combine tags with [Quick Access & History](quick-access-history.md) and [Search](../search/index.md) to move quickly between related notes.
