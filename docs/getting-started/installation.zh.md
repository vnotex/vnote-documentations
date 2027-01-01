# 安装

VNote 提供 **Linux**、**Windows** 和 **macOS** 版本。它免费且开源，无需注册账户——下载、运行，即可开始记笔记。

## 下载

各平台的独立安装包都发布在项目的发布页面：

- [GitHub Releases](https://github.com/vnotex/vnote/releases)
- [Gitee Releases](https://gitee.com/vnotex/vnote/releases)

日常使用推荐最新稳定版 [**v5.0.0**](https://github.com/vnotex/vnote/releases/tag/v5.0.0)。如果你想在正式发布前体验最新功能，可以尝试 `master` 分支的最新持续构建，但需要承担一定的稳定性风险。

## 系统要求 { #requirements }

VNote 基于 Qt 6 构建，提供以下平台的安装包：

| 安装包 | 说明 |
|--------|------|
| **Windows x64** | 适用于搭载 Intel 或 AMD 处理器的 Windows 10 或 Windows 11 设备。运行时要求见下文。 |
| **Windows ARM64** | 适用于 Windows on Arm 的原生 ZIP 包，需手动安装和更新。 |
| **Linux x64** | AppImage 基于 Ubuntu 22.04 构建；兼容性取决于发行版及其系统库。 |
| **Linux ARM64** | 原生 AppImage 基于 Ubuntu 24.04 构建（自 4.16.0 起）；需要 glibc 2.39 或更高版本。 |
| **macOS** | 面向 Intel 与 Apple Silicon 的通用（universal）版本。常规安装包需要 macOS 13 或更高版本。 |
| **macOS 12（`-macos12`）** | 独立的通用安装包，目标系统为 macOS 12.1 或更高版本。 |

请根据平台与架构选择对应的 [v5.0.0 安装包](https://github.com/vnotex/vnote/releases/expanded_assets/v5.0.0)。[macOS](https://github.com/vnotex/vnote/blob/v5.0.0/.github/workflows/ci-macos.yml) 和 [Linux](https://github.com/vnotex/vnote/blob/v5.0.0/.github/workflows/ci-linux.yml) 构建配置指定了上表所述目标。

VNote 4.11 及后续版本不再支持 Windows 7 和较旧的 Windows 10 版本。两种 [Windows 构建](https://github.com/vnotex/vnote/blob/v5.0.0/.github/workflows/ci-win.yml)均使用 Qt 6.10.3。[Qt 6.10 支持的平台](https://doc.qt.io/qt-6.10/supported-platforms.html#windows)列出的 x64 系统为 Windows 10 1809 或更高版本，以及 Windows 11；ARM64 系统为 Windows on Arm。这是 Qt 的支持基线，而不是经过单独测试的 VNote 最低要求：[VNote 4.11 发布说明](https://github.com/vnotex/vnote/releases/tag/v4.11.0)未指定准确的 Windows 10 版本。自 [4.17.1](https://github.com/vnotex/vnote/releases/tag/v4.17.1) 起，Windows 安装包不再打包系统内置的 ICU 存根 DLL（`icuuc.dll`、`icuin.dll`、`icu.dll`），确保低于 1903 版本的 Windows 10（如 LTSC 2019）正常启动。目前不再提供 Windows 7/8 安装包。

## Windows

1. **x64** 设备下载 `VNote-5.0.0-win64.zip`，**ARM64** 设备下载 `VNote-5.0.0-win64-arm64.zip`。`.delta.zip` 和清单、签名文件供 x64 更新器使用，不是独立安装包。
2. 解压压缩包，然后运行 `VNote.exe`。正常使用时安装目录无需可写，因此可以放在 `C:\Program Files`；但受保护的安装目录需要手动更新。

如果你使用 [Scoop](https://scoop.sh/)，VNote 已收录在 `extras` bucket 中：

```powershell
scoop bucket add extras
scoop install extras/vnote
```

### Windows 右键菜单 { #windows-context-menus }

在**设置 → 文件关联 → 系统右键菜单（System Context Menu）**中，选择**添加到右键菜单（Add to Context Menu）**，为已应用的内置文件后缀注册**使用 VNote 阅读（Read in VNote）**和**使用 VNote 编辑（Edit in VNote）**。修改后缀后，先应用设置，再次添加以同步已注册的扩展名。阅读操作在独立窗口中使用阅读模式，编辑操作在主窗口中使用编辑模式；转发到正在运行的实例时也会保留指定模式。注册仅对当前用户生效，无需管理员权限；**从右键菜单移除（Remove from Context Menu）**可撤销注册，旧版面向所有文件的菜单项也会被清理。参见 [4.14.2 发布说明](https://github.com/vnotex/vnote/releases/tag/v4.14.2)及对应的[命令行选项](command-line.md#read-and-edit-modes)。

## macOS

1. macOS 13 或更高版本下载 `VNote-5.0.0-mac-universal.dmg`，macOS 12.1–12.x 下载 `VNote-5.0.0-mac-universal-macos12.dmg`。打开后将 **VNote** 拖入 `Applications` 文件夹。
2. 首次启动时，macOS 可能提示该应用来自身份不明的开发者。右键点击应用并选择**打开**，然后确认。

此外也可能有社区维护的 **Homebrew Cask** 可供使用：

```bash
brew install --cask vnote
```

VNote 会注册一个系统**服务**：在任意应用中选中文本，然后选择**服务 → Create Note in VNote**，即可把它记成一篇笔记。macOS 可能需要先启动一次 VNote——偶尔还需要注销并重新登录——该菜单项才会出现。

自 [4.17.0](https://github.com/vnotex/vnote/releases/tag/v4.17.0) 起，VNote 还支持直接打开由 macOS 访达（Finder）和 `open -a` 传入的文件。

## Linux

VNote 以 **AppImage** 形式提供，同时支持 **x64**（基于 Ubuntu 22.04 构建）和 **ARM64**（基于 Ubuntu 24.04 构建）：

1. **x64** 设备下载 `VNote-5.0.0-linux-x64.AppImage`，**ARM64** 设备下载 `VNote-5.0.0-linux-arm64.AppImage`。
2. 赋予可执行权限：`chmod +x VNote-*.AppImage`。
3. 运行：`./VNote-*.AppImage`。

部分发行版有社区维护的软件包（例如 Arch Linux 的 **AUR** 中就有 VNote）。可用性与更新及时程度因发行版而异。

## 检查更新 { #checking-for-updates }

普通的更新检查只查询是否有新版本，不会下载或安装。只有 **Windows x64** 版本提供**立即更新（Update Now）**。使用 **Windows ARM64** 版本时，请点击**查看发布**或**打开发布页面**，下载新版的 `-win64-arm64.zip` 压缩包并手动安装。macOS 和 Linux 也需手动更新。

**手动检查**：在主窗口选择**设置 → 检查更新**。如果存在新版本，对话框会提供**打开发布页面**、**跳过此版本**和**稍后**等选项；Windows x64 版本还会提供**立即更新**。版本说明与所选更新源对应；如果 VNote 已是最新版本，则显示内置版本说明。

**自动检查**：**设置 → 常规 → 启动时检查更新**会在 VNote 启动时执行同样的检查，每 24 小时最多一次，并且只在确实有更新时才提示——此时会出现一条带**查看发布**操作的通知。新配置默认启用该选项。

**更新源**：同样位于**设置 → 常规**，用于选择向 GitHub 还是 Gitee 查询。新安装默认使用 **Gitee**；已有配置则保持原有设置不变。

### 主动执行 Windows 更新 { #explicit-windows-updates }

在 **Windows x64** 版本的手动检查更新对话框或启动更新通知中点击**立即更新（Update Now）**，即可启动外部更新器。符合条件时，它会在 VNote 保持运行期间下载经过签名认证的增量包，重建并验证完整目标文件，然后才请求 VNote 保存并关闭；否则使用签名完整安装包。只有关闭请求获准后，才会安装并重新启动；取消关闭或保存提示也会取消这次交接。

只有增量包不可用、已安装文件无法提供所需复用数据等安全情形才允许回退到完整安装包。签名、完整性、不安全路径及其他安全校验失败会终止更新，而不是绕过验证；取消操作和一般网络错误也不会触发静默回退。自 [5.0.0](https://github.com/vnotex/vnote/releases/tag/v5.0.0) 起，Windows 更新器会保留系统的默认 TLS 设置并自动重试临时下载失败。参见 [v5.0.0 更新器](https://github.com/vnotex/vnote/blob/v5.0.0/scripts/update-vnote.ps1)。

更新器会保留便携式 `config` 数据及不属于应用安装包的文件，并保留旧安装的恢复备份。对于受保护或不可写的安装目录，它会提示通过**查看发布（Check Release）**手动更新，而不会请求提权。

自 [4.15.0](https://github.com/vnotex/vnote/releases/tag/v4.15.0) 起，**更新器控制台**会在启动新版 VNote 后询问是否删除旧安装备份。请保持该控制台窗口打开，在 VNote 中检查笔记与配置，再返回控制台。**默认保留备份**：按 `Enter` 或输入 `N` 即可保留；只有输入 `y` 或 `yes` 才确认删除，并永久移除回退副本，包括该备份中的便携配置及其他文件。关闭控制台也会保留备份；VNote 内不会在之后再次提示清理。

!!! warning "保留仍可能需要的恢复数据"
    不要仅凭 `.vnote-old` 或 `.vnote-update` 等更新相关名称就删除文件夹。请保留更新器报告的恢复备份，尤其是在更新中断或失败后，并遵循其恢复说明。如果安装成功但无法重新启动，请从安装目录手动运行 `VNote.exe`。

## 便携式安装

你可以把 VNote 的配置与可执行文件放在一起，让整套环境可以放在 U 盘或同步文件夹中。步骤参见[将 VNote 便携化](../customization/settings.md#make-vnote-portable)。

## 下一步

- 跟随[快速上手](quick-start.md)创建你的第一个笔记本和笔记。
- 熟悉[仪表盘](dashboard.md)与主界面。
- 若你从终端或脚本启动 VNote，请参阅[命令行](command-line.md)选项。
