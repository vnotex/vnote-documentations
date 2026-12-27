# 命令行

你可以从终端、脚本或桌面的“打开方式”菜单启动 VNote。传入文件路径即可直接打开它们，另有若干选项可以改变 VNote 的启动方式。

!!! tip "脚本与终端笔记本客户端（`vnote-cli`）"
    如果需要在终端或脚本中浏览、搜索、编辑笔记，或管理笔记本、文件夹和标签（支持连接运行中的桌面端或离线访问），请使用 VNote 4.21.0 引入的独立命令行客户端 [`vnote-cli`](../productivity/vnote-cli.md)。

```bash
vnote [选项] [路径...]
```

## 打开文件

任何位置参数都会被当作要打开的文件或文件夹。路径可以是相对路径或绝对路径，文件也不必属于某个笔记本——VNote 会将其作为独立的缓冲区打开。

如果 VNote 已在运行，再次调用不会启动新进程：路径会被转发给正在运行的实例，由它打开文件并激活窗口。

## 选项

| 选项 | 作用 |
|------|------|
| `-h`、`--help` | 打印选项列表并退出。 |
| `-v`、`--version` | 打印版本号并退出。 |
| `--verbose` | 打印更多日志。 |
| `--log-stderr` | 将日志输出到 stderr，而不仅仅写入日志文件。 |
| `--quiet` | 抑制非关键的控制台日志。 |
| `--watch-themes` | 监视主题文件夹的变化，在你编辑主题时自动重新加载。制作[主题](../customization/themes-and-styles.md)时很有用。 |
| `--detached-view` | 在分离的视图分屏中打开指定文件。 |
| `--read-mode` | 显式以阅读模式打开指定文件。 |
| `--edit-mode` | 显式以编辑模式打开指定文件。 |

## 阅读与编辑模式 { #read-and-edit-modes }

`--read-mode` 与 `--edit-mode` 互斥，同时使用会报错。显式指定的模式会在启动及转发到正在运行的实例时保留。这些选项只选择打开模式，不会授予修改只读或受保护文件的权限。参见 [v4.14.4 选项解析器](https://github.com/vnotex/vnote/blob/v4.14.4/src/commandlineoptions.cpp)。

```bash
vnote --read-mode --detached-view notes/todo.md
vnote --edit-mode notes/todo.md
```

第一条命令在独立窗口中阅读，第二条在主窗口中编辑。[Windows 右键菜单操作](installation.md#windows-context-menus)使用相同模式。

## 分离视图

使用 `--detached-view` 时，文件会在一个独立的顶层窗口中打开，而不是主窗口的标签页，并且主窗口不会被置前。这让 VNote 很适合用来查看需要与其他应用并排显示的文件：

```bash
vnote --detached-view notes/todo.md
```

分离窗口详见[编辑器基础](../editing/editor-basics.md)，在那里你也可以把已经打开的标签页分离出去。

!!! note "很少需要"
    VNote 还接受少量 QtWebEngine 参数——`--remote-debugging-port <port_number>`、`--no-sandbox` 和 `--disable-gpu`。它们不会出现在 `--help` 中，仅用于调试以及规避显卡驱动问题。
