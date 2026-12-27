# 键盘快捷键

VNote 支持单个按键组合，也支持**组合序列快捷键**（先按一个组合，再按另一个）。在**设置 → 快捷键**中即可更改绑定，无需编辑 JSON。

## 自定义快捷键 { #customizing-a-shortcut }

1. 打开**设置 → 快捷键**，按操作名称、操作 ID（如 `SearchDock`）、快捷键或范围（**通用**、**全局**、**编辑器**或**思维导图**）筛选。自定义绑定以粗体显示。
2. 双击操作或选中后点击**编辑…**，按下要录入的按键。**全局**热键只接受一个按键组合，其他范围最多可以连续录入四个组合。对于**思维导图**操作，还可以点击**添加备用快捷键**为同一操作指定其他快捷键。
3. 检查冲突提示后点击**确定**。如果要移除某个操作的全部绑定，直接选中该操作并点击**清空**。点击**恢复默认值**可恢复内置设置。
4. 点击**应用**，然后**重启 VNote**。仅保存设置不会立即切换快捷键。

[快捷键编辑器](https://github.com/vnotex/vnote/blob/v4.19.0/src/widgets/dialogs/settings/shortcutspage.cpp)会跨范围检查相同的按键序列，以及一个序列是另一个序列前缀的情况。例如，`Ctrl+K` 本身就能触发一个操作，因此会与 `Ctrl+K, F` 冲突。提示会列出另一操作及其范围，但不会阻止保存。如果两个操作能在同一场景下触发，请更改或清空其中一个绑定。

## 组合序列快捷键

VNote 的部分快捷键是组合序列，写作以逗号分隔的两部分。例如：

- `Ctrl+G, S`——打开[片段](../editing/snippets.md)面板：按 `Ctrl+G`，松开，再按 `S`。
- `Ctrl+G, I`——在光标处应用一个片段。
- `Ctrl+G, G`——激活[统一入口](../search/united-entry.md)。

`Ctrl+G` 前缀引出一系列「跳转 / 全局」操作；输入前缀后，VNote 会向你显示后续按键。

## 导航模式

**导航模式**让你只需几次按键就能抵达某个部件，无需使用鼠标。按下 `Ctrl+G, W`，VNote 会在你此刻可以导航到的对象上叠加按键标签——可能是整个部件，也可能是其中的各个条目；输入目标上显示的按键或两键序列即可。任何不匹配的按键都会取消该模式，因此按 `Esc` 就能退出。

![导航模式：界面上叠加了按键标签](../assets/screenshots/navigation-mode.webp){ .screenshot loading=lazy }

## 停靠部件与窗口的默认快捷键

下面这些应用级操作是你日常最常用的。名称即 `core.shortcuts` 中使用的键名，`Ctrl+G` 是可配置的前导键：

| 操作 | 默认按键 | 作用 |
|------|----------|------|
| `NavigationDock` | `Ctrl+G, A` | 聚焦笔记本停靠部件。 |
| `OutlineDock` | `Ctrl+G, U` | 聚焦大纲停靠部件。 |
| `SnippetDock` | `Ctrl+G, S` | 聚焦片段停靠部件。 |
| `LocationListDock` | `Ctrl+G, C` | 聚焦位置列表停靠部件。 |
| `SearchDock` | 未绑定 | 聚焦搜索停靠部件。 |
| `HistoryDock` | 未绑定 | 聚焦历史停靠部件。 |
| `TagDock` | 未绑定 | 聚焦标签停靠部件。 |
| `ConsoleDock` | 未绑定 | 聚焦控制台停靠部件。 |
| `CloseFocus` | `Ctrl+G, X` | 关闭当前聚焦的停靠部件——若焦点在编辑器上，则关闭当前标签页。 |
| `Detach` | `Ctrl+G, Shift+D` | 把当前视图分离为独立窗口。 |
| `StayOnTop` | `F10` | 把分离窗口固定在其他窗口之上。 |
| `Export` | `Ctrl+G, T` | 打开[导出](../productivity/export.md)对话框。 |
| `UnitedEntry` | `Ctrl+G, G` | 激活[统一入口](../search/united-entry.md)。 |

要为未绑定的操作指定快捷键，可在**设置 → 快捷键**中搜索其 ID。

在笔记本资源管理器或文件列表中按 `Shift+Enter`，即可打开选中的笔记并将键盘焦点留在原处。按 `Ctrl+Enter` 可请求在新标签页中打开；按 `Ctrl+Shift+Enter` 可同时保留焦点并请求新标签页。[已固定的标签页](../editing/editor-basics.md#tabs-splits-and-navigation)不会被复用于其他笔记。

!!! note "`CloseTab` 已改名"
    原先名为 `CloseTab` 的操作现已改名为 `CloseFocus`。已有 `vnotex.json` 中自定义的 `CloseTab` 绑定仍然有效，并会在下次保存配置时以 `CloseFocus` 写回。

## 视图演示与全局快速笔记

**PresentationMode** 默认为 `F9`，属于 `editor.core.shortcuts`，不在上面的应用级操作表中。它会演示当前的 [Markdown](../editing/editor-basics.md)、[富文本](../editing/rich-text.md)、[文本](../editing/text.md)、[Typst](../editing/typst.md)、[思维导图](../editing/mind-maps.md)或 [PDF](../managing-notes/pdf-viewer.md) 视图，按 `Escape` 退出。它与主窗口的 `FullScreen` 操作（`F11`）不同。

**NewQuickNote** 使用 `core.shortcuts.NewQuickNote`（默认为 `Ctrl+Alt+Q`），VNote 运行期间会将其注册为全局热键，能否使用取决于操作系统支持及快捷键冲突情况。仅有一个可用方案时，它会直接创建[快速笔记](../productivity/quick-note.md)，跳过方案选择器；有多个方案时则打开选择器。主窗口隐藏时也可使用。默认开启的**允许 Ctrl+Alt 快捷键**设置可在关闭并重启后停用它及其他 `Ctrl+Alt` 绑定；参见[设置](settings.md#general-settings)。

## 思维导图与任务列表快捷键 { #mind-map-and-task-list-shortcuts }

**MindMap** 位于 `editor.core.shortcuts.MindMap`，默认为 `Ctrl+G, F`。它调用共用的视图窗口**思维导图（Mind Map）**操作；文档大纲的用途参见[大纲思维导图](../editing/mind-maps.md#outline-mind-maps)。已有配置会继承 4.14.4 的默认按键，除非已经显式自定义或禁用了该绑定。

在 Markdown 中，`Ctrl+8` 插入未完成任务列表项，`Ctrl+9` 插入已完成任务列表项。这两个默认按键在 4.13 取代了无序/有序列表绑定。

## 窗口内导航、滚动与链接关系图 { #per-window-navigation }

- **位置历史（`NavigateBack` / `NavigateForward`）：**自 [4.22.0](https://github.com/vnotex/vnote/releases/tag/v4.22.0) 起，按 `Alt+Left` 与 `Alt+Right` 可在当前窗口的编辑与阅读位置历史中后退或前进。
- **键盘滚动：**自 4.22.0 起，所有笔记视图窗口均支持使用 `Ctrl+Up` 与 `Ctrl+Down` 滚动内容。
- **链接关系图（`LinksGraph`）：**自 [4.20.0](https://github.com/vnotex/vnote/releases/tag/v4.20.0) 起，**链接关系图**在 `editor.core.shortcuts.LinksGraph` 下提供可配置的编辑器快捷键（默认未绑定，可在**设置 → 快捷键**中指定）。

## 调色板 { #color-palettes }

在[富文本](../editing/rich-text.md)笔记和[思维导图](../editing/mind-maps.md)中，按 `Ctrl+Shift+C` 打开**文字颜色**调色板（`TypeTextColor`），按 `Ctrl+Shift+B` 打开**背景色**调色板（`TypeBackgroundColor`，在思维导图中为所选节点的填充色）。输入色块上的两位数字即可应用该颜色，输入 `11` 选择**自动**，按 `Esc` 取消。在**编辑器**范围下可更改这两个共用快捷键；思维导图属性面板的 `C` 和 `F` 快捷键与它们相互独立。

## 文本输入框快捷键 { #text-field-shortcuts }

在可编辑的纯文本输入框中，`Ctrl+W` 删除选中文字或前一个词，`Ctrl+U` 删除选中文字或从光标到当前段落开头的全部内容。在单行输入框中，`Ctrl+U` 删除到输入框开头。这些快捷键作用于当前聚焦的输入框，而不是笔记标签页，也不会修改只读输入框。

## 快捷键在哪里定义

如需手动修改，在[设置](settings.md)中点击**编辑 JSON**，修改 `vnotex.json` 中的现有配置键。**通用**和**全局**操作位于 `core.shortcuts`，**编辑器**操作位于 `editor.core.shortcuts`。每个操作对应一个按键序列字符串，多个组合之间用逗号分隔，`""` 表示禁用。例如：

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

**思维导图**操作使用 `editor.mindMapEditor.shortcuts` 下的数组。例如，`"addChild": ["Tab", "Ctrl+J"]` 表示两个快捷键均可添加子节点。空数组（`[]`）会禁用该操作的快捷键，删除该项则恢复默认值。手动修改后请保存文件并重启 VNote。如需在不同机器间携带快捷键配置，参见[让 VNote 便携化](settings.md#make-vnote-portable)。

## 快捷键与 Vi 模式

启用 [Vi 模式](../editing/vi-mode.md)后，Vi 按键处理笔记**内部**的文本编辑（移动、操作符，插入/普通/可视模式），而 VNote 的应用快捷键继续处理应用级操作——切换笔记、切换停靠部件、打开统一入口、应用片段等等。两层共存：Vi 用于编辑文本，VNote 快捷键用于操控应用。

## 小贴士

- 先掌握 `Ctrl+G` 前缀——它解锁片段与统一入口这两项最省时的功能。
- 导航模式（`Ctrl+G, W`）是抵达那些你很少点击的部件的最快方式。
- `Ctrl+G, A` 无需进入导航模式，可直接跳转到笔记本停靠部件。
- 如果你围绕快捷键编写脚本，可在[任务](../productivity/tasks.md)中用 `${config:main.core.shortcuts.<Action>}` 引用它们。
- 如果快捷键无效，请在**设置 → 快捷键**中检查冲突，并确认应用更改后已重启 VNote。即使已保存 `Ctrl+Alt` 绑定，[常规设置](settings.md#general-settings)仍可能将其停用。全局热键还必须在系统中可用。
