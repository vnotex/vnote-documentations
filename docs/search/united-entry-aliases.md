# United Entry Aliases (v3 to v4)

VNote v4 redesigned the default [United Entry](united-entry.md) aliases around a smaller set of mnemonic, case-sensitive shortcuts (`>n`, `>N`, `>g`, `>G`, `>b`, `>f`, `>t`, `>T`) and introduced an explicit `>` prefix for commands and aliases (since [4.14.0](https://github.com/vnotex/vnote/releases/tag/v4.14.0)). If you are coming from VNote v3, several v3 default aliases moved to different letters, a few scope/object combinations no longer ship with a default alias, and folder/notebook targets were removed from `>find`.

This guide compares every v3 default alias with v4 and shows how to add the missing aliases — or restore the v3 keyboard layout — in `vnotex.json`.

## What changed between v3 and v4

- **Configuration key** — v3 stored aliases under `core.united_entry.alias` (`src/data/core/vnotex.json` in [v3.18.1](https://github.com/vnotex/vnote/blob/v3.18.1/src/data/core/vnotex.json)); v4 uses `core.unitedEntry.alias` ([v4.19.0 defaults](https://github.com/vnotex/vnote/blob/v4.19.0/src/core/coreconfig.cpp)).
- **`>` prefix at input time** — in v4, you type `>` before commands and aliases (for example `>g keyword`), while plain text without `>` searches filenames across all open notebooks. In JSON, **omit `>`** from both `"name"` and `"value"` ([`unitedentryalias.cpp`](https://github.com/vnotex/vnote/blob/v4.15.2/src/unitedentry/unitedentryalias.cpp)).
- **Removed `--target` option** — v3 `find` accepted `--target file`, `--target folder`, and `--target notebook`. In v4, `>find` no longer supports `--target`; file-name searches match files only (`includeFolders = false` in [`findunitedentry.cpp`](https://github.com/vnotex/vnote/blob/v4.15.2/src/unitedentry/findunitedentry.cpp)), and notebook-name search is not available through `>find`.
- **Reassigned letters** — `f`, `t`, and `g` exist in both v3 and v4 defaults, but mean completely different searches in v4 (`>f` is file names in the current folder instead of folder content, `>t` is notebook tag instead of buffer name, `>g` is notebook content instead of buffer content).

## v3 to v4 default alias comparison

The table below maps all 12 default aliases from VNote v3.18.1 to their status in VNote v4:

| v3 Alias | v3 Search | v4 Default | Status in v4 | v4 Expansion |
| -------- | --------- | ---------- | ------------ | ------------ |
| `q` | Folders & files by name in all notebooks | `>N` (or plain text without `>`) | Partial equivalent (files only; folders not matched) | `find --scope all_notebook --object name` |
| `a` | Files by content in all notebooks | `>G` | Moved to `>G` | `find --scope all_notebook --object content` |
| `z` | Files by tag in all notebooks | `>T` | Moved to `>T` | `find --scope all_notebook --object tag` |
| `w` | Notebooks by name in all notebooks | None | Removed (`--target notebook` no longer exists) | — |
| `e` | Folders & files by name in current notebook | `>n` | Partial equivalent (files only; folders not matched) | `find --scope notebook --object name` |
| `d` | Files by content in current notebook | `>g` | Moved to `>g` | `find --scope notebook --object content` |
| `c` | Files by tag in current notebook | `>t` | Moved to `>t` | `find --scope notebook --object tag` |
| `r` | Folders & files by name in current folder | `>f` | Files only; press **Space** after `>f` to list them without a keyword | `find --scope folder --object name` |
| `f` | Files by content in current folder | None | **Missing default** (`>f` now searches file names in the current folder) | `find --scope folder --object content` |
| `v` | Files by tag in current folder | None | **Missing default** | `find --scope folder --object tag` |
| `t` | Files by name in open buffers | None | **Missing default** (`>t` now searches notebook by tag) | `find --scope buffer --object name` |
| `g` | Files by content in open buffers | `>b` | Moved to `>b` (`>g` now searches notebook by content) | `find --scope buffer --object content` |

In short, three supported scope/object combinations from v3 no longer have a default alias in v4:

1. **Content in current folder** (`find --scope folder --object content`, formerly `f`)
2. **Tag in current folder** (`find --scope folder --object tag`, formerly `v`)
3. **File name in open buffers** (`find --scope buffer --object name`, formerly `t`)

## Important rules before editing `vnotex.json`

!!! warning "JSON arrays replace the entire default list"
    VNote merges `vnotex.json` onto built-in defaults using RFC 7386 JSON Merge Patch ([`configmgr2.cpp`](https://github.com/vnotex/vnote/blob/v4.15.2/src/core/configmgr2.cpp)), where arrays replace wholesale rather than appending. If you define `core.unitedEntry.alias` in `vnotex.json`, include every default alias you still want to keep — any omitted default alias will disappear.

- **Keep alias names unique** — do not define two aliases with the same `name`, and do not reuse a built-in command name (`find`, `help`, `history`, `windows`, `task`).
- **Omit `>` in JSON** — write `"name": "F"` and `"value": "find --scope folder --object content"`, then invoke it as `>F keyword`.
- **Restart VNote** after saving `vnotex.json` so the updated aliases are loaded. Open United Entry (`Ctrl+G, G`) with empty input or type `>help` to verify your list.

### Listing candidates before typing a keyword

In [4.19.0](https://github.com/vnotex/vnote/releases/tag/v4.19.0), type `>f` and press **Space** to list files in the current folder, then type to filter by name. The `f` alias is the only default with `"list_all": true`. Set this field on other `find` aliases for `name`, `path`, or `tag` to get the same behavior. Content searches still need a keyword.

When upgrading from 4.18.0 or an earlier stable release, [VNote fills in missing `list_all` fields](https://github.com/vnotex/vnote/blob/v4.19.0/src/core/mainconfig.cpp) only where both the case-sensitive alias name and command match a default. It preserves explicit values, including `false`, and leaves custom commands alone. If you copy a list by hand, include `"list_all": true` wherever you want this behavior; an omitted field defaults to `false`.

## Option 1: Keep v4 defaults and add the 3 missing aliases

Choose **Settings → Settings** and click **Edit JSON** on the Settings toolbar (or open `vnotex.json` from **Settings → Open Configuration Folder** — see [Settings](../customization/settings.md)). Merge the `unitedEntry` block below into the existing `"core"` object of your `vnotex.json` (do not overwrite unrelated keys under `"core"`). It keeps all 8 v4 defaults and adds the 3 missing combinations with unused letters — for example `F` (folder content), `v` (folder tag), and `B` (buffer file name):

```json
"core": {
    "unitedEntry": {
        "alias": [
            {
                "name": "n",
                "description": "Search for files by name in current notebook",
                "value": "find --scope notebook --object name"
            },
            {
                "name": "N",
                "description": "Search for files by name in all notebooks",
                "value": "find --scope all_notebook --object name"
            },
            {
                "name": "g",
                "description": "Search for files by content in current notebook",
                "value": "find --scope notebook --object content"
            },
            {
                "name": "G",
                "description": "Search for files by content in all notebooks",
                "value": "find --scope all_notebook --object content"
            },
            {
                "name": "b",
                "description": "Search for files by content in open buffers",
                "value": "find --scope buffer --object content"
            },
            {
                "name": "B",
                "description": "Search for files by name in open buffers",
                "value": "find --scope buffer --object name"
            },
            {
                "name": "f",
                "description": "Search for files by name in current folder",
                "value": "find --scope folder --object name",
                "list_all": true
            },
            {
                "name": "F",
                "description": "Search for files by content in current folder",
                "value": "find --scope folder --object content"
            },
            {
                "name": "v",
                "description": "Search for files by tag in current folder",
                "value": "find --scope folder --object tag"
            },
            {
                "name": "t",
                "description": "Search for files by tag in current notebook",
                "value": "find --scope notebook --object tag"
            },
            {
                "name": "T",
                "description": "Search for files by tag in all notebooks",
                "value": "find --scope all_notebook --object tag"
            }
        ]
    }
}
```

You can pick any unused letter or short word (such as `fc`, `ft`, `bn`) instead of `F`, `v`, and `B`.

## Option 2: Restore the v3 keyboard layout

If you prefer v3's left-hand QWERTY column layout (`q/a/z` all notebooks, `e/d/c` current notebook, `r/f/v` current folder, `t/g` buffers), you can define those 11 aliases in `vnotex.json`. This restores the keyboard layout for all supported v4 searches, with two v4 differences to keep in mind: `q`, `e`, and `r` match files only (not folders), and v3's `w` (search notebooks by name) is omitted because `--target notebook` no longer exists.

Because `f`, `t`, and `g` are reused here with their v3 meanings, this list replaces the v4 default set. In this layout, type `>r` and press **Space** to list current-folder files; `>f keyword` searches their contents. Merge this `unitedEntry` block into the existing `"core"` object of your `vnotex.json`:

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
                "name": "d",
                "description": "Search for files by content in current notebook",
                "value": "find --scope notebook --object content"
            },
            {
                "name": "c",
                "description": "Search for files by tag in current notebook",
                "value": "find --scope notebook --object tag"
            },
            {
                "name": "r",
                "description": "Search for files by name in current folder",
                "value": "find --scope folder --object name",
                "list_all": true
            },
            {
                "name": "f",
                "description": "Search for files by content in current folder",
                "value": "find --scope folder --object content"
            },
            {
                "name": "v",
                "description": "Search for files by tag in current folder",
                "value": "find --scope folder --object tag"
            },
            {
                "name": "t",
                "description": "Search for files by name in open buffers",
                "value": "find --scope buffer --object name"
            },
            {
                "name": "g",
                "description": "Search for files by content in open buffers",
                "value": "find --scope buffer --object content"
            }
        ]
    }
}
```

You can also add regex-enabled shortcuts — for example `"name": "gr"` with `"value": "find --scope notebook --object content -r"` — for frequent [multi-word regex searches](multi-word-search.md).

## Related pages

- [United Entry](united-entry.md) — built-in commands, `>find` options, and everyday usage.
- [Multi-Word Search](multi-word-search.md) — searching multiple words with OR and AND in United Entry and the Search Panel.
- [Settings](../customization/settings.md) — editing `vnotex.json` and how configuration layers merge.
