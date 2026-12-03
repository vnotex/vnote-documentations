# 多词搜索

[统一入口](united-entry.md)与[搜索面板](search-panel.md)共用 VNote 的内置搜索引擎（自 [4.15.1](https://github.com/vnotex/vnote/releases/tag/v4.15.1) 起启用）。普通文本查询只按单个字面子串匹配，因此在**内容**搜索中查找多个词（**OR** 或 **AND**）可以通过**正则表达式**实现。

## VNote 正则搜索的工作方式

- **仅适用于内容搜索**——正则表达式仅在搜索笔记**内容**时生效。在搜索面板中，**正则表达式（Regex）**复选框仅在**内容**模式下可用（见 [`searchpanel2.cpp`](https://github.com/vnotex/vnote/blob/v4.15.2/src/widgets/searchpanel2.cpp)）；在统一入口中，`-r` / `--regular-expression` 对文件名、路径和标签搜索无效（见 [`searchcontroller.cpp`](https://github.com/vnotex/vnote/blob/v4.15.2/src/controllers/searchcontroller.cpp)）。
- **ECMAScript 语法**——VNote 使用 C++ `std::regex` 的 `ECMAScript` 语法编译内容正则，默认不区分大小写，除非开启**区分大小写**（`-c`）（见 [vxcore `simple_search_backend.cpp`](https://github.com/vnotex/vxcore/blob/ac75f0bec056e4d0e967cbcd4685ed0445dcf87a/src/search/simple_search_backend.cpp)）。
- **按行匹配**——内容搜索逐行独立评估笔记文本。因此，正则 **AND** 模式匹配的是所有目标词出现在**同一行**的情况，无法跨行匹配同一篇笔记中不同行里的词。

## OR 搜索（匹配任意一个词）

使用分支运算符 `|` 匹配包含任意一个词的行：

| 目标 | 正则模式 | 匹配示例 |
| ---- | -------- | -------- |
| `alpha` 或 `beta` | `alpha|beta` | `alpha test` 或 `beta release` |
| 三个词中的任意一个 | `alpha|beta|gamma` | `gamma notes` |
| 共享前缀或后缀 | `(alpha|beta) release` | `alpha release` 或 `beta release` |
| 仅匹配完整 ASCII 单词 | `\b(cat|dog)\b` | `the cat sat`（不匹配 `catalog`） |

## AND 搜索（同一行同时包含多个词）

由于内容搜索逐行执行，在同一行中要求多个词同时出现有三种写法：

| 目标 | 正则模式 | 行为说明 |
| ---- | -------- | -------- |
| 按固定顺序出现 | `alpha.*beta` | 当同一行中 `alpha` 出现在 `beta` 之前时匹配。 |
| 两个词任意顺序 | `alpha.*beta|beta.*alpha` | 两种顺序均可匹配，并高亮两词之间的区间。 |
| 两个或更多词任意顺序 | `(?=.*alpha)(?=.*beta).*` | 使用 ECMAScript 正向先行断言，可扩展到 3 个及以上词（`(?=.*alpha)(?=.*beta)(?=.*gamma).*`）。 |

!!! tip "为什么建议在先行断言末尾加上 `.*`？"
    单独写 `(?=.*alpha)(?=.*beta)` 只在第 0 列产生零长度匹配，统一入口会跳过零长度高亮区间。末尾加上 `.*` 可以覆盖整行匹配文本，让搜索结果中的高亮更清晰。

## 在搜索面板中执行多词正则搜索

1. 打开**搜索**停靠部件。
2. 将**模式**设为**内容**，并选择**范围**（**缓冲区**、**当前文件夹**、**当前笔记本**或**所有笔记本**）。
3. 勾选**正则表达式（Regex）**（按需勾选**区分大小写**）。
4. 在**关键词**输入框中直接输入正则模式（无需额外加引号），按 `Enter` 或点击**搜索**。

勾选**正则表达式**后可直接输入的示例：

- `alpha|beta`
- `(?=.*alpha)(?=.*beta).*`
- `(alpha|beta) release`

若同时使用[跨笔记替换](search-panel.md#replacing-across-notes)，请注意**替换为（Replace with）**始终按字面文本处理，正则模式下也不会展开捕获组或转义序列。

## 在统一入口中执行多词正则搜索

在[统一入口](united-entry.md)中，为 `>find` 或任意内容搜索别名（`>g`、`>G`、`>b`）加上 `-r`（或 `--regular-expression`）：

- `>g -r alpha|beta`——在当前笔记本中搜索包含 `alpha` 或 `beta` 的行。
- `>G -r (?=.*alpha)(?=.*beta).*`——在所有笔记本中搜索同一行同时包含 `alpha` 和 `beta`（顺序不限）的内容。
- `>b -r foo.*bar`——在已打开的缓冲区中搜索同一行内 `foo` 在 `bar` 之前的内容。
- `>find -s folder -b content -r alpha|beta`——在当前文件夹中搜索包含 `alpha` 或 `beta` 的内容。

### 统一入口中的空格与前导连字符 `-`

统一入口会先拆分参数，再交给 `QCommandLineParser` 解析（见 [`findunitedentry.cpp`](https://github.com/vnotex/vnote/blob/v4.15.2/src/unitedentry/findunitedentry.cpp)、[`processutils.cpp`](https://github.com/vnotex/vnote/blob/v4.15.2/src/utils/processutils.cpp)）：

- **包含空格的模式**——用双引号包裹模式以保留空白字符，例如 `>g -r "(alpha|beta) release"`。
- **以 `-` 开头的模式**——仅加双引号会在选项解析前被去掉，前导 `-` 仍会被当作选项参数。应在模式前加上 `--` 结束选项解析，例如 `>g -r -- "-alpha|beta"`。
- **字面双引号**——在统一入口命令中，连续三个双引号 `"""` 表示一个字面量 `"`。

如果你经常执行正则内容搜索，还可以在 `vnotex.json` 中添加一个专用别名，例如 `gr` 展开为 `find --scope notebook --object content -r`（参见[统一入口别名（v3 到 v4）](united-entry-aliases.md)）。

## 文件名与标签模式下的多词查询

由于正则仅作用于内容搜索，其他模式请使用各自的原生语法：

- **文件名**——支持 `*`（零个或多个字符）和 `?`（单个字符）通配符，且不区分大小写。按顺序匹配多个词时可用 `*` 连接，例如 `*release*plan*`（或 `>n *release*plan*`）。文件名搜索不支持正则 `|` 或匹配。
- **标签**——用逗号分隔多个标签即可执行 **AND** 搜索（匹配同时包含所有指定标签的笔记）：在搜索面板的**标签**模式下输入 `tag1, tag2`，或在统一入口中输入 `>t tag1,tag2` / `>T tag1,tag2`。

## 转义正则特殊字符

在正则模式下，`.`、`(`、`)`、`[`、`]`、`+`、`?`、`*`、`|`、`^`、`$`、`\` 具有特殊含义。若要按字面匹配这些字符，请在前面加上 `\`，例如用 `v4\.15|v4\.16` 匹配 `v4.15` 或 `v4.16`。正则语法无效时，状态栏或统一入口弹窗会显示错误提示。
