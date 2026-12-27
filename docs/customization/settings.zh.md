# 设置

VNote 的大部分行为都可以调整，既可以通过**设置**标签页，也可以直接编辑配置文件。本页说明 VNote 的配置是如何分层的、文件位于何处，以及如何让 VNote 便携化。

## 设置标签页

从主工具栏选择**设置 → 设置**，它会以标签页的形式在主窗口中打开，你可以在其中更改常用选项——外观与[主题](themes-and-styles.md)、编辑器行为、[Vi 模式](../editing/vi-mode.md)、阅读/渲染选项、[图床](../editing/images-and-image-host.md)等。点击**应用（Apply）**或使用编辑器的**保存**快捷键（默认为 `Ctrl+S`）来保存改动。大多数支持即时更新的设置会直接生效；若选项提示需要重启或重新打开，请按提示操作。设置工具栏的**编辑 JSON（Edit JSON）**会在 VNote 中打开你的 `vnotex.json`，便于配置表单未提供的选项；配置层级见下文。

![设置标签页](../assets/screenshots/settings.webp){ .screenshot loading=lazy }

## 常规设置 { #general-settings }

**设置 → 常规**可以控制启动方式、显示名称和快捷键策略：

- **应用显示名称（Application display name）**会更改窗口标题、系统托盘和**关于**中显示的名称。保存后请重启 VNote；留空会把名称重置为 `VNote`。
- **系统启动时启动 VNote（Start VNote on system startup）**仅在 Windows 上提供。启用后，当前 VNote 可执行文件会在你登录 Windows 账户时自动启动。如果无法更新当前用户的启动项，保存设置时会报告错误。
- **允许 Ctrl+Alt 快捷键（Allow Ctrl+Alt shortcuts）**默认开启。如果某些键盘布局的 `AltGr` 键发生冲突，可以关闭此项并重启 VNote。它会停用包含 `Ctrl+Alt` 的已配置快捷键（包括全局热键），但不会删除你的自定义绑定。

## 键盘快捷键 { #keyboard-shortcuts }

在**设置 → 快捷键**中，按操作、按键序列或范围筛选。双击操作即可录入快捷键并检查冲突，也可以选中操作后点击**清空**或**恢复默认值**。点击**应用**并重启 VNote 后生效。组合序列、全局热键和思维导图备用快捷键的用法见[自定义快捷键](keyboard-shortcuts.md#customizing-a-shortcut)。

## 共享输入模式 { #shared-input-mode }

通过**设置 → 编辑器 → 输入模式（Input Mode）→ 输入模式（Input mode）**选择 **Normal**、**Vi** 或 **VSCode**（默认）。同一页面还提供 **Vi 输入模式（Vi Input Mode）→ Ctrl+C/X 复制/剪切（Ctrl+C/X to copy/cut）**。从 4.15.1 起，输入模式设置统一到此处，不再位于文本编辑器设置中；文本与 Markdown 编辑器的已有选择会保留。参见 [Vi 模式](../editing/vi-mode.md)、[该版本的设置页面](https://github.com/vnotex/vnote/blob/v4.15.2/src/widgets/dialogs/settings/inputmodepage.cpp)及[偏好迁移实现](https://github.com/vnotex/vnote/blob/v4.15.2/src/core/configmgr2.cpp)。

## 标签页与预览 { #tabs-and-previews }

- **设置 → 笔记管理 → 默认打开模式（Default open mode）**可选择**编辑（Edit）**（默认）或**阅读（Read）**。从低于 4.15.1 的版本升级时，之前的打开模式会一次性重置为编辑；之后保存的阅读偏好仍会得到保留。参见[打开模式与升级行为](../editing/editor-basics.md#edit-mode-and-read-mode)。
- **设置 → 笔记管理 → 总是在新标签页中打开笔记（Always open notes in new tabs）**控制普通笔记的打开方式。关闭后会复用当前标签页；激活笔记时按住 `Ctrl` 可请求新标签页。替换前仍会询问如何处理未保存的修改。若要保留某个标签页，右键点击它并选择**固定标签页**。已固定的标签页不会被复用，批量关闭时也会跳过。参见[标签页、分屏与导航](../editing/editor-basics.md#tabs-splits-and-navigation)。
- **设置 → 编辑器 → 在浮层中预览链接（Preview links in an overlay）**会在源笔记上方打开受支持的本地文件链接。对于 Markdown 链接，目标必须可解析到已打开的笔记本；笔记本外的文件可能改由系统应用打开。链接右键菜单的**打开链接（Open Link）**可绕过浮层，并始终在新标签页中打开，不受普通新标签页偏好影响。参见[链接预览](../editing/editor-basics.md#link-previews)。
- **设置 → Markdown 编辑器 → 阅读 → 卸载不活跃网页视图的等待时间（Unload inactive web view after）**会在标签页隐藏指定分钟数后释放 Markdown 网页视图，默认 **5** 分钟。范围为 **0–1440 min**，**0** 显示为**从不（Never）**。返回标签页时会从当前 Markdown 重建预览，不丢失未保存的文本或撤销历史。

## 富文本编辑 { #rich-text-editing }

在**设置 → 编辑器 → 富文本编辑器（Rich Text Editor）**中，可以调整行距、让宽图适应编辑器宽度或设置图片最大宽度，还可以让代码块中的长行自动换行。编辑 `.vhtml` 笔记的方法见[富文本](../editing/rich-text.md)。

## Markdown 编辑体验 { #markdown-editing-experience }

Markdown 视图的工具栏菜单提供**标记隐藏（Markers Concealment）**预设：**无（None）**、**温和（Passive）**、**适中（Moderate）**和**强烈（Aggressive）**，替代旧版分别控制标记与长链接隐藏的开关。VNote 4.14.4 还提供三种编辑体验，从较早版本升级时会再次显示选择提示；在确认新选择之前，已保存的预设保持不变。各模式的区别及后续调整方式参见[标记隐藏](../editing/editor-basics.md#markers-concealment)。

从 4.15.0 起，**设置 → Markdown 编辑器 → 阅读 → 自动章节编号（Auto Section Number）**在新配置或设置缺失时默认关闭，已保存的偏好不变。编辑模式的编号仍默认关闭，大纲默认值及每个窗口的**允许自动章节编号（Allow Auto Section Number）**仍为开启。各项独立控制的说明参见[标题编号](../editing/editor-basics.md#heading-numbering)。

在**设置 → Markdown 编辑器**下，**输入 # 时建议标签（Suggest tags when typing #）**（自 4.21.0 起默认开启）控制输入 `#` 时是否自动弹出 `Ctrl+N` 标签补全；关闭后仅保留手动触发补全。[AsciiDoc](../editing/asciidoc.md) 独立保存其**标记隐藏**、**实时预览**和**原地预览**偏好。

## Markdown 安全与数学公式 { #markdown-safety-and-math }

**设置 → Markdown 编辑器 → 阅读 → 保护 Markdown 免受 XSS 攻击（Protect Markdown from XSS）**会阻止 Markdown 阅读器、实时预览和导出中的不安全 HTML 与 URL。请保持启用，仅在笔记完全可信时才关闭。[加密笔记](../managing-notes/encrypted-notes.md)始终强制过滤，不受此开关影响。

Markdown、[Typst](../editing/typst.md) 和思维导图共用外部链接警告及其已记住的**不再询问（Never Ask）**偏好。本地文件及自定义协议警告也提供**不再询问**，已保存的选择会在相应警告路径之间共享。仅在信任目标时才关闭警告；这些选择不会绕过受保护笔记的授权或锁定保护。

**设置 → Markdown 编辑器 → 数学公式渲染器（Math renderer）**可选择 **KaTeX**（默认）、**MathJax** 或 **Typst**。Typst 在原有美元符号分隔符内使用自己的语法；`typst` 围栏块不受该选择影响。示例与受保护笔记的限制参见[数学与图表](../editing/math-and-diagrams.md)。

## 文件关联与 HTTP API { #file-associations-and-http-api }

在 Windows 上，**设置 → 文件关联**可为已应用的内置后缀注册当前用户的**使用 VNote 阅读（Read in VNote）**和**使用 VNote 编辑（Edit in VNote）**右键菜单，无需管理员权限。阅读使用独立窗口，编辑使用主窗口。参见[文件类型](../managing-notes/file-types.md)。

**设置 → HTTP API**管理可选的回环监听器及按笔记本授权的客户端令牌。只有监听设置保存在本机 `session.json` 的 `httpApi` 下；`vnotex.json` 中的 HTTP API 设置会被忽略，不会迁移。令牌校验数据保存在独立的受保护注册表文件中，不在上述两个偏好文件内。请通过设置签发和撤销令牌，不需要时保持监听器关闭。权限、存储及网络安全说明参见 [HTTP API 指南](../productivity/http-api.md)。

## 配置的层级

VNote 的配置是分层的，按顺序应用：

- **默认配置**——应用内置的默认值。它们内建于程序之中，磁盘上没有可供复制的文件。若要自定义某个值，在你的*用户配置*文件中设置它，它会覆盖默认值。
- **用户配置**——你在用户配置文件夹中的主文件 `vnotex.json` 里的覆盖设置。受支持的主配置键优先于其默认值；HTTP API 监听器等仅限本机的设置单独管理。
- **会话配置**——会话状态，例如笔记本列表和主窗口的几何布局。它是 `session.json` 文件。VNote 在运行期间会持续写入它，并在关闭时刷新落盘，因此手动编辑前请先关闭 VNote。

## 配置文件夹里有什么

选择**设置 → 打开配置文件夹（Open Configuration Folder）**即可定位配置。该目录包含若干文件夹和主文件：

```
.
├── dicts               （拼写检查词典）
├── syntax-highlighting （文本编辑器的 Kate 语法高亮文件）
├── tasks               （任务定义；参见「任务」）
├── themes              （VNote 主题）
├── web                 （阅读模式使用的资源）
└── vnotex.json         （主配置文件）
```

要自定义 `vnotex.json` 的字段，添加或编辑你需要的键即可——VNote 会把你的文件合并到内置默认值之上。你在别处会看到引用的按功能划分的相关文件夹包括 `tasks`（参见[任务](../productivity/tasks.md)）和 `templates`（参见[模板](../editing/templates.md)）。

## 让 VNote 便携化 { #make-vnote-portable }

你可以把配置与可执行文件放在一起，让整套环境一同迁移——例如放在 U 盘上：

1. 先关闭 VNote。
2. 在可执行文件（如 `vnote.exe`）旁边创建一个名为 `config` 的文件夹。
3. 在其中，VNote 会使用两个子文件夹：`app`（应用设置，包含 `vnotex.json`）和 `local`（会话与缓存，包含 `session.json`）。VNote 会在首次运行时创建它们。

当启动时可执行文件旁存在 `config` 文件夹，VNote 就会在那里读写配置，而不再使用系统级位置。

## 相关自定义

- [主题与样式](themes-and-styles.md)——更改界面、编辑器和阅读模式的外观。
- [键盘快捷键](keyboard-shortcuts.md)——重新映射操作，包括[统一入口](../search/united-entry.md)。
- [思维导图](../editing/mind-maps.md)——原生编辑器设置，包括无需重新打开导图即可立即生效的节点属性面板位置。
- [笔记本、文件夹与笔记](../managing-notes/notebooks-folders-notes.md)——笔记本专属的回收站位置与保留期限设置。
- [加密笔记](../managing-notes/encrypted-notes.md)——保护设置与**设置 → 全部锁定（Lock All）**。
- 如果 VNote 在版本更新后崩溃，从用户配置文件夹删除 `vnotex.json` 是常见的修复方法——参见[常见问题](../help/faq.md)。
