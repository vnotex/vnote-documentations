# Multi-Word Search

Both [United Entry](united-entry.md) and the [Search Panel](search-panel.md) share VNote's built-in search engine (introduced in [4.15.1](https://github.com/vnotex/vnote/releases/tag/v4.15.1)). Plain text queries search for a single literal substring, so searching for multiple words with **OR** or **AND** logic in **Content** search is done with **regular expressions**.

## How regex search works in VNote

- **Content search only** — regular expressions apply only when searching note **Content**. In the Search Panel, the **Regex** checkbox is enabled only in **Content** mode ([`searchpanel2.cpp`](https://github.com/vnotex/vnote/blob/v4.15.2/src/widgets/searchpanel2.cpp)); in United Entry, `-r` / `--regular-expression` has no effect on file-name, path, or tag searches ([`searchcontroller.cpp`](https://github.com/vnotex/vnote/blob/v4.15.2/src/controllers/searchcontroller.cpp)).
- **ECMAScript syntax** — VNote compiles content regexes with C++ `std::regex` in `ECMAScript` mode, case-insensitive by default unless you enable **Case Sensitive** (`-c`) ([vxcore `simple_search_backend.cpp`](https://github.com/vnotex/vxcore/blob/ac75f0bec056e4d0e967cbcd4685ed0445dcf87a/src/search/simple_search_backend.cpp)).
- **Line-by-line matching** — content search evaluates each line of a note independently. As a result, regex **AND** patterns match when all required words appear on the **same line**, not across separate lines of the same note.

## OR search (match any word)

Use the alternation operator `|` to match lines containing any of the listed words:

| Goal | Regex pattern | Example match |
| ---- | ------------- | ------------- |
| Either `alpha` or `beta` | `alpha|beta` | `alpha test` or `beta release` |
| Any of three words | `alpha|beta|gamma` | `gamma notes` |
| Shared prefix or suffix | `(alpha|beta) release` | `alpha release` or `beta release` |
| Whole ASCII words only | `\b(cat|dog)\b` | `the cat sat` (not `catalog`) |

## AND search (match all words on the same line)

Because content search runs per line, you have three ways to require multiple words on the same line:

| Goal | Regex pattern | Behavior |
| ---- | ------------- | -------- |
| Words in a fixed order | `alpha.*beta` | Matches when `alpha` appears before `beta` on the same line. |
| Two words in any order | `alpha.*beta|beta.*alpha` | Matches either order and highlights the span between the two words. |
| Two or more words in any order | `(?=.*alpha)(?=.*beta).*` | Uses ECMAScript positive lookaheads; scales cleanly to 3+ words (`(?=.*alpha)(?=.*beta)(?=.*gamma).*`). |

!!! tip "Why include the trailing `.*` with lookaheads?"
    A bare lookahead such as `(?=.*alpha)(?=.*beta)` matches at column 0 with zero length, so United Entry skips highlighting the match span. Appending `.*` makes the match cover the matched line so results highlight clearly.

## Running multi-word regex in the Search Panel

1. Open the **Search** dock widget.
2. Set **Mode** to **Content** and choose your **Scope** (**Buffers**, **Current Folder**, **Current Notebook**, or **All Notebooks**).
3. Check **Regex** (and **Case Sensitive** if needed).
4. Enter the pattern directly in **Keyword** — no extra quoting is needed — and press `Enter` or click **Search**.

Examples to type into **Keyword** with **Regex** checked:

- `alpha|beta`
- `(?=.*alpha)(?=.*beta).*`
- `(alpha|beta) release`

If you also use [cross-note replacement](search-panel.md#replacing-across-notes), remember that **Replace with** is always treated as literal text, even in Regex mode.

## Running multi-word regex in United Entry

In [United Entry](united-entry.md), pass `-r` (or `--regular-expression`) to `>find` or any content alias (`>g`, `>G`, `>b`):

- `>g -r alpha|beta` — match `alpha` or `beta` in the current notebook.
- `>G -r (?=.*alpha)(?=.*beta).*` — match lines containing both `alpha` and `beta` in any order across all notebooks.
- `>b -r foo.*bar` — match `foo` followed by `bar` in open buffers.
- `>find -s folder -b content -r alpha|beta` — match `alpha` or `beta` in the current folder.

### Spaces and leading hyphens in United Entry

United Entry splits arguments before passing them to `QCommandLineParser` ([`findunitedentry.cpp`](https://github.com/vnotex/vnote/blob/v4.15.2/src/unitedentry/findunitedentry.cpp), [`processutils.cpp`](https://github.com/vnotex/vnote/blob/v4.15.2/src/utils/processutils.cpp)):

- **Patterns with spaces** — wrap the pattern in double quotes so whitespace stays intact, for example `>g -r "(alpha|beta) release"`.
- **Patterns starting with `-`** — double quotes alone are stripped before option parsing, so a leading `-` would be parsed as a flag. Put `--` before the pattern to end option parsing, for example `>g -r -- "-alpha|beta"`.
- **Literal double quotes** — inside a United Entry command, three consecutive quotes `"""` represent a literal `"`.

If you run regex content searches often, you can also add a dedicated alias such as `gr` -> `find --scope notebook --object content -r` in `vnotex.json` (see [United Entry Aliases (v3 to v4)](united-entry-aliases.md)).

## Multi-word queries in File Name and Tag modes

Because regex mode applies to Content search only, use these native mechanisms for other modes:

- **File Name** — supports `*` (zero or more characters) and `?` (single character) wildcards, case-insensitively. To match multiple ordered terms in a filename, separate them with `*`, such as `*release*plan*` (or `>n *release*plan*`). File-name search does not support regex `|` alternation.
- **Tag** — separate multiple tags with commas to perform an **AND** search (notes carrying every listed tag): enter `tag1, tag2` in the Search Panel's **Tag** mode, or `>t tag1,tag2` / `>T tag1,tag2` in United Entry.

## Escaping special regex characters

In Regex mode, characters such as `.`, `(`, `)`, `[`, `]`, `+`, `?`, `*`, `|`, `^`, `$`, and `\` have special meaning. Prefix them with `\` to match them literally — for example `v4\.15|v4\.16` to match `v4.15` or `v4.16`. Invalid regex syntax is reported as an error in the status area or United Entry popup.
