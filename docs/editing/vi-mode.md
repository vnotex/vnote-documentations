# Vi Mode

VNote grew out of a Vim-inspired workflow, and it offers a built-in **Vi mode** for modal, keyboard-driven editing. If you think in terms of motions and operators, Vi mode lets you edit notes without leaving the home row.

## Enabling Vi mode

Vi is one of the editor's three **input modes**, chosen under **Settings → Editor → Input Mode → Input mode**: **VSCode** (the default), **Normal**, and **Vi**. Select **Vi** and the editor starts in **normal mode**, and the usual modal editing applies across your notes. This shared settings page replaces the old Text Editor location from 4.15.1 while preserving existing choices; see [Shared input mode](../customization/settings.md#shared-input-mode).

## The modes

Vi mode brings the familiar states of a modal editor:

- **Normal** — keys are commands. Move and manipulate text without inserting it.
- **Insert** — type text as usual. Enter with `i`, `a`, `o`, and friends; leave with `Esc`.
- **Visual** — select text by motion, then act on the selection.
- **Command-line** — `:` commands for line-oriented actions.

## What's supported

Vi mode implements the motions and operators you reach for most:

- **Motions** — `h j k l`, `w b e`, `0 ^ $`, `gg G`, paragraph and search motions, and counts like `3w`.
- **Operators** — `d` (delete), `c` (change), `y` (yank), combined with motions and text objects (`diw`, `ci"`, `dd`, `yy`).
- **Editing** — `x`, `r`, `p`/`P`, `u` (undo) and redo, `.` to repeat.
- **Search and substitution** — `/` and `?` to search (with persistent match highlights, match count, and status messages that keep the search prompt visible since 4.20.0), `n`/`N` to repeat, and `:s` substitution (4.21.0).
- **Registers, marks, and visual objects** — yanking, jumping back with <code>&#96;&#96;</code> or `''`, and improved Visual-mode paragraph and sentence selection (4.21.0).

It aims to cover everyday editing rather than every corner of Vim; deeply specialized plugins and Ex features are outside its scope.

## Vi mode and VNote shortcuts

Vi mode governs text editing inside a note. VNote's application-level actions — switching notes, opening panels, [United Entry](../search/united-entry.md), [snippets](snippets.md) — still use their own [keyboard shortcuts](../customization/keyboard-shortcuts.md), many of which are themselves chord-based (for example `Ctrl+G, I`). The two work together: Vi for editing, VNote shortcuts for navigating the app.

## If you don't use Vi

Vi mode is entirely optional and off unless you select it — the editor uses the **VSCode** input mode by default. Either way, see [Keyboard Shortcuts](../customization/keyboard-shortcuts.md) to customize how you drive VNote.
