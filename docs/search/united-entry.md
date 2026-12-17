# United Entry

**United Entry** is VNote's keyboard-first quick search. Type ordinary text to search **file names across all open notebooks**. To use a command or alias instead, start with an explicit **`>`** prefix — for example, `>history` or `>g interface`. Without `>`, even words such as `task` or `find` are filename queries. This input model was introduced in [4.14.0](https://github.com/vnotex/vnote/releases/tag/v4.14.0).

## Activation

Press `Ctrl+G, G` to activate United Entry. To change this shortcut, find **United Entry** in [Settings → Shortcuts](../customization/keyboard-shortcuts.md#customizing-a-shortcut), record a new binding, apply the change, and restart VNote.

Empty input shows the available commands. Type `>` and a command or alias to narrow the suggestions, then press **Space** to run it. For example, `>find` followed by **Space** shows search help, while `>f` followed by **Space** lists files in the current folder before you type a keyword.

**Settings → United Entry → Expand All** controls automatic expansion of result groups. It is enabled by default for new configurations, while saved choices are retained. The preference moved to this dedicated settings page in [4.14.1](https://github.com/vnotex/vnote/releases/tag/v4.14.1).

![United Entry, with an entry command typed in](../assets/screenshots/united-entry.webp){ .screenshot loading=lazy }

## Entry commands

United Entry ships with five built-in commands plus a few short aliases for common searches. Start each command or alias with `>` and separate it from its arguments with a space.

Built-in commands:

| Command    | Description                             |
| ---------- | --------------------------------------- |
| `>find`     | Search for files in notebooks           |
| `>help`     | Help information about United Entry      |
| `>history`  | Recently opened files                   |
| `>windows`  | Open windows across workspaces          |
| `>task`     | Run a task                              |

The `>task` command lists the runnable [tasks](../productivity/tasks.md) you have defined, so you can start one without opening the Tasks dock. Only leaf tasks are listed, because only they can be run; a task inside a group is shown as `parent/child`. Typing after the command filters the list by label, ignoring case. With nothing to show it says **No tasks**, and when a filter excludes everything, **No matching tasks**. Notebook-scoped tasks still require [local notebook trust](../productivity/tasks.md#notebook-task-trust) before variable evaluation or execution.

Default aliases (shortcuts for common `>find` queries) are case-sensitive: `>n`, `>g`, and `>t` search the current notebook; `>N`, `>G`, and `>T` search all notebooks. This alias selection is separate from `--case-sensitive`, which controls matching the search text.

| Alias | Description                                    | Expands to                              |
| ----- | ---------------------------------------------- | --------------------------------------- |
| `>n`   | Search files by name in the current notebook   | `>find --scope notebook --object name`   |
| `>g`   | Search files by content in the current notebook| `>find --scope notebook --object content`|
| `>t`   | Search files by tag in the current notebook    | `>find --scope notebook --object tag`    |
| `>N`   | Search files by name in all notebooks          | `>find --scope all_notebook --object name` |
| `>G`   | Search files by content in all notebooks       | `>find --scope all_notebook --object content` |
| `>T`   | Search files by tag in all notebooks           | `>find --scope all_notebook --object tag` |
| `>b`   | Search files by content in open buffers        | `>find --scope buffer --object content`  |
| `>f`   | List files in the current folder or filter by name | `>find --scope folder --object name` (`list_all: true`) |

Only `>f` has [**`list_all`** enabled by default](https://github.com/vnotex/vnote/blob/v4.19.0/src/core/coreconfig.cpp). If the list reaches **Settings → Note Management → Search maximum results**, VNote shows a truncation notice. Start typing a filename to narrow the results.

You can also call `>find` directly with options for full control:

- `-s, --scope` — `buffer`, `folder`, `notebook`, or `all_notebook`.
- `-b, --object` — `name`, `content`, `tag`, or `path`.
- `-p, --pattern` — a wildcard file pattern to restrict the search.
- `-c, --case-sensitive` — match case exactly.
- `-r, --regular-expression` — treat the keyword as a regular expression in content search (see [Multi-Word Search](multi-word-search.md) for OR/AND patterns).

## Adding your own aliases

Define short aliases under `core.unitedEntry.alias` in [Settings → Edit JSON](../customization/settings.md). Choose unused names rather than overriding defaults such as `t`. Each alias has a `name`, a `description` shown in help, and a `value` containing the command expansion. **Do not include `>` in the JSON `name` or `value`**: the [alias parser](https://github.com/vnotex/vnote/blob/v4.19.0/src/unitedentry/unitedentryalias.cpp) adds it for you.

Add `"list_all": true` to a `find` alias to list candidates without a keyword for `name`, `path`, or `tag`. This is a JSON field, not a `>find` option. Omit it or set it to `false` to show help instead. [Content searches](https://github.com/vnotex/vnote/blob/v4.19.0/src/unitedentry/findunitedentry.cpp) always require a keyword. In the example below, type `>o` and press **Space** to list open buffers, or type `>o draft` to filter by name.

!!! warning "Custom `alias` lists replace the default list"
    `core.unitedEntry.alias` is a JSON array, so defining it in `vnotex.json` replaces the built-in default aliases wholesale. Keep any default aliases you still want in the array — see [United Entry Aliases (v3 to v4)](united-entry-aliases.md) for complete alias-array snippets to merge into `"core"`.

```json
"core": {
    "unitedEntry": {
        "alias": [
            {
                "name": "q",
                "description": "Search for files by name in all notebooks",
                "value": "find --scope all_notebook --object name"
            },
            {
                "name": "a",
                "description": "Search for files by content in all notebooks",
                "value": "find --scope all_notebook --object content"
            },
            {
                "name": "z",
                "description": "Search for files by tag in all notebooks",
                "value": "find --scope all_notebook --object tag"
            },
            {
                "name": "e",
                "description": "Search for files by name in current notebook",
                "value": "find --scope notebook --object name"
            },
            {
                "name": "c",
                "description": "Search for files by tag in current notebook",
                "value": "find --scope notebook --object tag"
            },
            {
                "name": "o",
                "description": "Search for files by name in open buffers",
                "value": "find --scope buffer --object name",
                "list_all": true
            }
        ]
    }
}
```

Mix and match any `--scope` with any `--object` (`name`, `content`, `tag`, `path`) to build the shortcuts you use most. Restart VNote for new aliases to take effect.

!!! note "Migrating aliases from VNote v3"
    VNote v3 stored aliases under `core.united_entry.alias` and used a `--target file|folder|notebook` option. In v4, aliases live under `core.unitedEntry.alias` and `>find` no longer takes `--target` — use `--scope` and `--object` instead. See [United Entry Aliases (v3 to v4)](united-entry-aliases.md) for a full v3-to-v4 comparison and how to add the missing aliases.

When upgrading from a version below **4.14.1**, VNote adds missing default aliases to a **nonempty** saved list, preserving custom definitions. An explicitly empty list stays empty. This migration is documented in the [4.14.2 release notes](https://github.com/vnotex/vnote/releases/tag/v4.14.2).

## Examples

- `release plan` — search filenames across all open notebooks; no command is needed.
- `>history` — list recently opened files.
- `>task Git` — filter runnable tasks by label.
- `>f` followed by **Space** — list current-folder files; continue typing, for example `>f meeting`, to filter by filename.
- `>n 02` — find files whose name contains `02` in the current notebook.
- `>g interface` — search the current notebook for notes whose content contains `interface`.
- `>G interface` — search all notebooks for content containing `interface`.
- `>t java` / `>T java` — find notes tagged `java` in the current notebook / all notebooks.
- `>b task` — find `task` among the currently open buffers.
- `>find -b tag -s all_notebook java` — find notes tagged `java` across all notebooks.
- `>find -b path -s all_notebook architecture` — find files across all notebooks whose relative path (parent folders and filename) contains `architecture`.

### Searching by folder name

United Entry's `>find` returns files only (not folder entries themselves), so `--object name` checks only the filename. To locate notes by a parent folder's name, use `--object path` (`-b path`), which matches against each file's relative path in the notebook (including parent folder names and the filename itself):

- `>find -b path architecture/` — find files in the current notebook inside a folder whose name ends with `architecture` (the trailing `/` avoids matching filenames that only contain `architecture`).
- `>find -b path -s all_notebook projects/2026/` — match files across all notebooks whose relative path contains `projects/2026/` (substring match, so paths such as `subprojects/2026/note.md` also match).
- `>find -b path *projects*2026/*` — match against the full relative path using `*` (zero or more characters) or `?` (single character) wildcards, for example matching both `projects/q1-2026/note.md` and `projects2026/note.md`.

If you use folder-path search frequently, add a custom alias such as `"name": "p"` with `"value": "find --scope all_notebook --object path"` under `core.unitedEntry.alias` (see [Adding your own aliases](#adding-your-own-aliases), and remember to keep the default aliases you want in the array). Because United Entry matches files only, empty folders do not appear in results; to search for folder entries directly, use the [Search Panel](search-panel.md) in **Name** mode.

## Locating a result

!!! warning "This behaves differently per operating system"

    **macOS** — after results appear, press `Tab` to move the cursor into the results list below, then press `Enter` to open the target.

    **Windows** — after searching, the first result is selected by default, so you can press `Enter` to open it immediately, or move the selection first and then open.

## United Entry vs. the search panel

United Entry is fastest when you know what you want and want to jump. When you need browsable results and refinement options (regex, case sensitivity), use the [Search Panel](search-panel.md) instead — both use the same underlying search.

Content search skips [encrypted note bodies](../managing-notes/encrypted-notes.md) and shows an exclusion notice; names and tags remain searchable. For replacement across notes, review results and use the replacement actions in the [Search Panel](search-panel.md#replacing-across-notes), including its save and recovery warnings.
