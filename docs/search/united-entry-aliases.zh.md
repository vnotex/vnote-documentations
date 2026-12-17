# 统一入口别名（v3 到 v4）

VNote v4 重新设计了[统一入口](united-entry.md)的默认别名，改用更精简、区分大小写的助记短名（`>n`、`>N`、`>g`、`>G`、`>b`、`>f`、`>t`、`>T`），并从 [4.14.0](https://github.com/vnotex/vnote/releases/tag/v4.14.0) 起要求命令与别名使用显式的 `>` 前缀。如果你从 VNote v3 升级而来，会发现不少 v3 默认别名换了字母、有几组范围与对象的组合不再自带默认别名，而且 `>find` 移除了文件夹和笔记本目标。

本页将所有 v3 默认别名与 v4 逐一对照，并演示如何在 `vnotex.json` 中补回缺失的别名或恢复 v3 键位布局。

## v3 与 v4 的主要变化

- **配置键名变更**——v3 将别名保存在 `core.united_entry.alias` 下（见 [v3.18.1 `src/data/core/vnotex.json`](https://github.com/vnotex/vnote/blob/v3.18.1/src/data/core/vnotex.json)）；v4 改为 `core.unitedEntry.alias`（见 [v4.19.0 默认配置](https://github.com/vnotex/vnote/blob/v4.19.0/src/core/coreconfig.cpp)）。
- **输入时需带 `>` 前缀**——在 v4 中，调用命令或别名必须以 `>` 开头（例如 `>g keyword`），不带 `>` 的普通文本会直接跨所有已打开的笔记本搜索文件名。但在 JSON 配置中，**`"name"` 和 `"value"` 均不要包含 `>`**（见 [`unitedentryalias.cpp`](https://github.com/vnotex/vnote/blob/v4.15.2/src/unitedentry/unitedentryalias.cpp)）。
- **移除 `--target` 选项**——v3 的 `find` 支持 `--target file`、`--target folder` 和 `--target notebook`。v4 的 `>find` 不再接受 `--target`；按名称搜索仅匹配文件（[`findunitedentry.cpp`](https://github.com/vnotex/vnote/blob/v4.15.2/src/unitedentry/findunitedentry.cpp) 中 `includeFolders = false`），也不再支持通过 `>find` 按名称搜索笔记本。
- **字母含义变更**——`f`、`t`、`g` 在 v3 和 v4 默认列表中都存在，但含义完全不同（`>f` 从当前文件夹内容变为当前文件夹中的文件名，`>t` 从缓冲区文件名变为当前笔记本标签，`>g` 从缓冲区内容变为当前笔记本内容）。

## v3 与 v4 默认别名对照表

下表列出了 VNote v3.18.1 的全部 12 个默认别名及其在 VNote v4 中的对应状态：

| v3 别名 | v3 搜索内容 | v4 默认别名 | v4 状态 | v4 展开命令 |
| ------- | ----------- | ----------- | ------- | ----------- |
| `q` | 所有笔记本中按名称搜索文件夹和文件 | `>N`（或不带 `>` 直接输入） | 部分等价（仅匹配文件，不匹配文件夹） | `find --scope all_notebook --object name` |
| `a` | 所有笔记本中按内容搜索文件 | `>G` | 改为 `>G` | `find --scope all_notebook --object content` |
| `z` | 所有笔记本中按标签搜索文件 | `>T` | 改为 `>T` | `find --scope all_notebook --object tag` |
| `w` | 所有笔记本中按名称搜索笔记本 | 无 | 已移除（不再支持 `--target notebook`） | — |
| `e` | 当前笔记本中按名称搜索文件夹和文件 | `>n` | 部分等价（仅匹配文件，不匹配文件夹） | `find --scope notebook --object name` |
| `d` | 当前笔记本中按内容搜索文件 | `>g` | 改为 `>g` | `find --scope notebook --object content` |
| `c` | 当前笔记本中按标签搜索文件 | `>t` | 改为 `>t` | `find --scope notebook --object tag` |
| `r` | 当前文件夹中按名称搜索文件夹和文件 | `>f` | 仅匹配文件；输入 `>f` 后按**空格键**即可列出文件，无需关键词 | `find --scope folder --object name` |
| `f` | 当前文件夹中按内容搜索文件 | 无 | **缺失默认别名**（`>f` 现用于在当前文件夹中按文件名搜索） | `find --scope folder --object content` |
| `v` | 当前文件夹中按标签搜索文件 | 无 | **缺失默认别名** | `find --scope folder --object tag` |
| `t` | 打开的缓冲区中按名称搜索文件 | 无 | **缺失默认别名**（`>t` 现用于当前笔记本按标签搜索） | `find --scope buffer --object name` |
| `g` | 打开的缓冲区中按内容搜索文件 | `>b` | 改为 `>b`（`>g` 现用于当前笔记本按内容搜索） | `find --scope buffer --object content` |

概括来说，v3 中有 3 组在 v4 仍受支持的范围与对象组合不再提供默认别名：

1. **当前文件夹按内容搜索**（`find --scope folder --object content`，原 `f`）
2. **当前文件夹按标签搜索**（`find --scope folder --object tag`，原 `v`）
3. **打开的缓冲区按文件名搜索**（`find --scope buffer --object name`，原 `t`）

## 编辑 `vnotex.json` 前的注意事项

!!! warning "JSON 数组会整体替换默认列表"
    VNote 使用 RFC 7386 JSON Merge Patch 将 `vnotex.json` 合并到内置默认值之上（见 [`configmgr2.cpp`](https://github.com/vnotex/vnote/blob/v4.15.2/src/core/configmgr2.cpp)），其中数组是整体替换而非追加。只要在 `vnotex.json` 中配置了 `core.unitedEntry.alias`，就必须把你仍想保留的默认别名一并写入，未列出的默认别名会消失。

- **保持别名唯一**——不要定义两个相同的 `name`，也不要与内置命令（`find`、`help`、`history`、`windows`、`task`）重名。
- **JSON 中不要写 `>`**——应写成 `"name": "F"` 和 `"value": "find --scope folder --object content"`，使用时输入 `>F keyword`。
- **重启 VNote 生效**——保存 `vnotex.json` 后重启 VNote。打开统一入口（`Ctrl+G, G`）保持输入为空，或输入 `>help` 即可确认别名已加载。

### 输入关键词前列出候选项 { #listing-candidates-before-typing-a-keyword }

在 [4.19.0](https://github.com/vnotex/vnote/releases/tag/v4.19.0) 中，输入 `>f` 后按**空格键**即可列出当前文件夹中的文件，继续输入可按文件名筛选。默认别名中只有 `f` 设置了 `"list_all": true`。给其他按名称（`name`）、路径（`path`）或标签（`tag`）搜索的 `find` 别名加上此字段，也能在输入关键词前列出候选项。内容搜索仍然需要关键词。

从 4.18.0 或更早的稳定版升级时，只有别名的名称（区分大小写）和命令均与默认值一致，[VNote 才会补上缺失的 `list_all` 字段](https://github.com/vnotex/vnote/blob/v4.19.0/src/core/mainconfig.cpp)。已明确设置的值（包括 `false`）和自定义命令均保持不变。如果手动复制别名列表，请在需要此功能的别名中写明 `"list_all": true`，省略该字段时默认为 `false`。

## 方案一：保留 v4 默认别名并补全缺失的 3 项

打开**设置 → 设置**，点击设置工具栏上的**编辑 JSON（Edit JSON）**（或通过**设置 → 打开配置文件夹**打开 `vnotex.json`，参见[设置](../customization/settings.md)）。将下面的 `unitedEntry` 片段合并到 `vnotex.json` 现有的 `"core"` 对象中（不要覆盖 `"core"` 下的其他配置键）。它保留全部 8 个 v4 默认别名，并用未占用的字母补上缺失的 3 组搜索——例如 `F`（当前文件夹内容）、`v`（当前文件夹标签）和 `B`（缓冲区文件名）：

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

你也可以把 `F`、`v`、`B` 换成任意未占用的字母或短词（如 `fc`、`ft`、`bn`）。

## 方案二：恢复 v3 键盘列布局

如果你习惯了 v3 的左手 QWERTY 列布局（`q/a/z` 所有笔记本、`e/d/c` 当前笔记本、`r/f/v` 当前文件夹、`t/g` 缓冲区），可以在 `vnotex.json` 中直接定义这 11 个别名。这会为所有 v4 支持的搜索恢复原有键位，但需注意两点差异：`q`、`e`、`r` 仅匹配文件而不匹配文件夹；原 `w`（按名称搜索笔记本）由于不再支持 `--target notebook` 而无法保留。

由于这里的 `f`、`t`、`g` 沿用了 v3 含义，该列表会替代 v4 的默认别名集合。在此布局中，输入 `>r` 后按**空格键**可列出当前文件夹中的文件，输入 `>f 关键词` 则搜索文件内容。将下面的 `unitedEntry` 片段合并到 `vnotex.json` 现有的 `"core"` 对象中：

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

你还可以为常用的正则搜索定义快捷别名，例如 `"name": "gr"`、`"value": "find --scope notebook --object content -r"`，配合[多词搜索](multi-word-search.md)使用。

## 相关页面

- [统一入口](united-entry.md)——内置命令、`>find` 选项与日常用法。
- [多词搜索](multi-word-search.md)——在统一入口和搜索面板中使用正则实现多词 OR / AND 搜索。
- [设置](../customization/settings.md)——编辑 `vnotex.json` 以及配置层的合并规则。
