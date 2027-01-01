# 仪表盘

打开 VNote 后，你会进入它的主界面。本页介绍你每天都会用到的区域，让文档的其余部分读起来更加顺畅。

## 主界面

VNote 的窗口分为三部分：两侧的停靠部件、中间的内容区，以及顶部的工具栏和菜单。

![VNote 主窗口：两侧是停靠部件，中间是内容区](../assets/screenshots/main.webp){ .screenshot }

## 笔记本面板

左侧的**笔记本**面板以树状结构显示你的**笔记本**、**文件夹**和**笔记**。用它来切换笔记本、展开任意层级的文件夹以及打开笔记。右键点击任意项即可进行创建、重命名、导入、导出等操作。面板标题栏菜单提供两种布局：**组合视图**在同一棵树中显示文件夹和笔记，**分离视图，双列**则把文件夹树和所选文件夹中的笔记并排显示。参见[笔记本、文件夹与笔记](../managing-notes/notebooks-folders-notes.md)。

![双列布局下的笔记本面板](../assets/screenshots/notes-two-columns.webp){ .screenshot loading=lazy }

## 内容区

中间区域是**内容区**，你在这里阅读和编辑笔记。VNote 以**标签页**的形式打开笔记，因此你可以同时保留多篇笔记并在它们之间切换。标签页可以拆分为多个并排视图，方便对比笔记或一边写作一边参考另一篇。

## 停靠部件

内容区周围是停靠部件。它们可以自由拖放，停靠到窗口的左、上、右或下方。最常用的有：

- **笔记本**——上文所述的笔记本/文件夹/笔记树。
- **大纲**——当前笔记的可交互标题结构；点击标题即可跳转。
- **搜索**——跨笔记本的全文与名称搜索；参见[搜索面板](../search/search-panel.md)。
- **标签**——按[标签](../managing-notes/tags.md)浏览和筛选笔记。
- **历史**——最近打开的笔记；参见[快速访问与历史](../managing-notes/quick-access-history.md)。
- **片段**——插入可复用文本；参见[片段](../editing/snippets.md)。
- **评论（Comments）**——用于 [PDF 阅读器](../managing-notes/pdf-viewer.md)等支持评论的视图；不支持时会隐藏。
- **工具（Tools）**——承载当前视图提供的工具，例如[思维导图节点属性](../editing/mind-maps.md)。标题随当前工具面板变化；当前视图不提供面板时不可用。

通过**视图 → 窗口列表（Windows List）**显示或隐藏可用的停靠面板。重新排列后，可用**设置 → 重置主窗口布局（Reset Main Window Layout）**恢复布局。

## 便签（Stickers）

主页标签页本身由**便签**组成——它们是排布在网格上的小面板。全新配置默认包含**问候（Greeting）**、**日历（Calendar）**、**活动（Activity）**、**历史（History）**、**TODOs** 以及（自 [5.0.0](https://github.com/vnotex/vnote/releases/tag/v5.0.0) 起）**Momo**。使用**添加便签（Add Sticker）**可以添加更多，**重置仪表盘（Reset Dashboard）**可恢复默认布局；便签标题栏上有**移除（Remove）**按钮。升级会保留已有布局：若已自定义面板，请通过**添加便签**添加 **TODOs** 或 **Momo**，无需重置。

面板默认处于**锁定**状态，以免误拖打乱布局。选择**解锁仪表盘（Unlock Dashboard）**即可重新排布：

- 拖动便签中央可移动它，拖动边缘或角可调整大小。
- 使用键盘时，按 `Tab` 聚焦便签，然后用方向键移动、用 `Shift` 加方向键调整大小——每按一次移动或改变一个网格单元。
- 面板解锁时，点击作用于布局而非便签内容。拖到面板之外会被拉回边界内，拖到已被占用的区域会被拒绝，按 `Esc` 或右键点击可取消拖动。

完成后记得重新锁定面板。移动与调整大小都在面板上直接完成：原先标题栏中的**移动**子菜单和**调整大小…**对话框已被移除，标题栏只保留**移除（Remove）**。

### 问候与使用提示

**问候**便签通常显示与当前时段对应的问候语，每小时的前五分钟则改为显示使用提示。此外，VNote 可在启动时显示每日一次的 **VNote 提示（VNote Tip）**通知：选择**确定（OK）**将其关闭，或选择**不再显示（Never show again）**停用后续每日提示。提示语言跟随界面语言偏好，而非日期、数字的地区格式。

### TODOs 便签 { #todos-sticker }

**TODOs** 便签管理实际 `.todo` 文件中的待办事项，与 [TODO 规划器](../productivity/todo-planner.md)共用数据，不属于执行程序的[任务](../productivity/tasks.md)系统。若尚未配置文件，请留意**待办事项**通知：VNote 找到并读取默认文件 `My TODOs.todo` 后，会在通知中显示完整路径，并将其记入会话设置。若想使用其他已有的 TODO 文件，请点击便签上的**设置（Settings）**图标。

若配置的 TODO 文件缺失，VNote 可在可写位置创建它，不会覆盖已有内容。若提示笔记本不可用、位置只读或存在未保存的草稿，请按提示处理，不要直接替换文件。

- 在视图选择器中选择实际列表、**我的一天（My Day）**、**重要（Important）**或**计划（Planned）**。
- 在**添加任务（Add Task）**中输入内容并按 `Enter`。必要时会弹出对话框，要求选择目标列表；从**计划**添加时还需选择截止日期。
- 在**日历**便签中选择日期，即可显示当天到期的任务；自 [4.17.0](https://github.com/vnotex/vnote/releases/tag/v4.17.0) 起，日历便签导航栏新增了**今天（Today）**按钮，可快速跳回当天日期。选择其他列表或智能视图即可退出按截止日期筛选的视图；此操作不会修改任务日期或“我的一天”归属。
- 直接使用任务行上的圆形完成控件、重要性星标和“我的一天”太阳图标。展开或折叠**已完成（Completed）**区域以查看已完成的任务。
- 双击任务，或选中后按 `Enter`，即可在规划器中打开它。仅选择任务行或切换行内控件时仍停留在仪表盘。仅含图标的**编辑（Edit）**操作可打开关联文件，进行更完整的编辑。

这些控件在仪表盘锁定、供正常使用时可用。“我的一天”与截止日期的区别参见[规划视图](../productivity/todo-planner.md#planning-views)。来源：[4.15.0](https://github.com/vnotex/vnote/releases/tag/v4.15.0)、[4.15.1](https://github.com/vnotex/vnote/releases/tag/v4.15.1)、[便签控件](https://github.com/vnotex/vnote/blob/v4.19.0/src/widgets/dashboard/todosticker.cpp)及[默认文件通知](https://github.com/vnotex/vnote/blob/v4.19.0/src/controllers/todostickercontroller.cpp)。

### Momo 便签 { #momo-sticker }

自 [5.0.0](https://github.com/vnotex/vnote/releases/tag/v5.0.0) 起新增的 **Momo** 便签支持在主页直接快速记录闪念，底层与 [Momo](../productivity/momo.md) 共用真实的 `.momo` 文件。若尚未配置文件，VNote 会自动查找或创建 `My Momos.momo`——若默认笔记本已打开则优先使用，否则使用当前或首个已打开的笔记本（仅在没有任何已打开笔记本时尝试打开默认笔记本）——随后通过通知显示所选完整路径并记入会话设置。点击便签上的**设置（Settings）**图标可改选其他已有的 `.momo` 文件。

在输入框中写下想法并按 `Ctrl+Enter` 即可追加为带时间戳的速记。通过便签记录会保留完整 Momo 视图中未提交的尾部草稿，并能在同步或外部文件更新后可靠恢复。

## 通知

工具栏中的通知按钮会在有需要你留意的事情时显示角标。点击它会打开通知中心，这是一个最新在前的列表，条目可以提供**详情（Details）**或各自的操作，**全部清除（Clear All）**可清空列表。重要消息还会以浮层提示出现在窗口之上——若主窗口已隐藏，则显示为托盘气泡。上文的每日提示停用选项不会禁用其他通知。

## 工具栏与菜单 { #toolbar-and-menus }

窗口顶部提供常用操作的快捷入口——新建笔记、导入、导出、[快速访问](../managing-notes/quick-access-history.md)、[任务](../productivity/tasks.md)、[统一入口](../search/united-entry.md)、[设置](../customization/settings.md)等。**新建 → 快速笔记**让你在还没决定归属之前就能立即记下想法——参见[快速笔记](../productivity/quick-note.md)。

纯文字的**视图**菜单包含窗口、布局控制以及**窗口列表**。纯文字的**设置**菜单包含**设置**、**主题**、**打开配置文件夹**，以及 **Markdown 指南（Markdown Guide）**、**快捷键帮助（Shortcuts Help）**和 **2026 年度回顾（2026 Year in Review）**等帮助入口（自 [5.0.0](https://github.com/vnotex/vnote/releases/tag/v5.0.0) 起提供，可本地动态生成包含 Mermaid 图表的只读 Markdown 年度报告，汇总你的活动、笔记本与标签；若存在符合条件的 2026 年活动或笔记且尚未自动展示过，升级后也会自动打开一次）。其中的**全部锁定（Lock All）**操作参见[加密笔记](../managing-notes/encrypted-notes.md)。

## 键盘优先的导航 { #keyboard-first-navigation }

除了点击，VNote 更是为键盘而生。按下[统一入口](../search/united-entry.md)快捷键，输入普通文本即可跨所有已打开的笔记本搜索文件名，或使用 `>history`、`>task` 等带显式 `>` 前缀的命令；并可借助[键盘快捷键](../customization/keyboard-shortcuts.md)——包括完整的 [Vi 模式](../editing/vi-mode.md)——让双手不离主键位地工作。

## 下一步

- 从[管理笔记](../managing-notes/index.md)开始组织你的笔记。
- 在[编辑器基础](../editing/editor-basics.md)中了解编辑器。
