# 命令行客户端（`vnote-cli`）

VNote 4.21.0 引入了独立的命令行客户端 **`vnote-cli`**，随桌面端一同打包分发。你可以使用它在终端或脚本中浏览、搜索和编辑笔记，管理笔记本、文件夹和标签，既可连接正在运行的桌面端，也可在 VNote 关闭时离线访问已保存的笔记。

如果你需要带文件路径或启动参数来拉起 VNote 桌面图形界面本身，请参阅[命令行](../getting-started/command-line.md)。

## 运行打包的 CLI { #running-the-packaged-cli }

- **Windows ZIP：**在 `VNote.exe` 所在目录运行 `.\vnote-cli.exe`（或使用完整路径），保持其与打包的动态库及便携 `config` 目录位于同一目录。
- **macOS：**运行 `/Applications/VNote.app/Contents/MacOS/vnote-cli --help`（如安装位置不同，请调整路径）。
- **Linux 系统安装：**从安装目录的 `bin` 子目录运行 `vnote-cli`。
- **Linux AppImage：**直接运行 AppImage 会启动桌面 GUI。请先在新建目录中解压 AppImage，再配合其内置库运行命令行程序：

```sh
./VNote-*.AppImage --appimage-extract
LD_LIBRARY_PATH="$PWD/squashfs-root/usr/lib" "$PWD/squashfs-root/usr/bin/vnote-cli" --help
```

## 访问模式与后端 { #access-modes-and-backends }

`vnote-cli` 支持两种认证模式（`--auth`）与四种连接后端（`--backend`）：

- **`--auth owner`**（未设置客户端凭据时的默认模式）：完整的个人所有者权限，可通过 **`--backend ipc`**（通过所有者 IPC 连接运行中的桌面端）或 **`--backend local`**（VNote 关闭时以独占方式离线访问已注册笔记本）执行。**`--backend auto`**（默认）会自动选择运行中的桌面端或在合适时使用本地访问，且失败时不会自动切换其他后端重试。
- **`--auth client`**（当设置了 `VNOTE_API_TOKEN`、`VNOTE_API_URL`、`--backend http` 或使用 `rpc` 子命令时自动启用）：受限客户端模式，使用在**设置 → HTTP API** 中签发的 Bearer 令牌鉴权。客户端可通过 **`--backend http`**（默认 `http://127.0.0.1:18765/api/v1`，仅限本机回环 `127.0.0.1` 或 `[::1]`）访问，或在启用离线授权后使用 **`--backend local`**。

所有者模式不可与客户端凭据（`VNOTE_API_TOKEN`）或 HTTP 配置（`VNOTE_API_URL` / `--backend http`）混用。设置 `VNOTE_API_URL` 时也无法使用 `--backend local` 离线模式。

## 命令分类 { #command-families }

运行 `vnote-cli --help` 可查看完整参数列表。添加 `--json` 会在标准输出返回单个结构化 JSON 结果；`-q` 与 `--verbose` 用于控制输出详细程度。

| 分类 | 命令 | 权限与说明 |
| --- | --- | --- |
| **诊断** | `info`、`doctor` | 查看 API 版本、能力、限制与可见笔记本。 |
| **笔记本读取** | `notebook list`、`notebook info` | 所有者模式与受限客户端模式均可用。 |
| **笔记本管理** | `notebook create <dir> --name <n> [--type bundled|raw]`、`notebook open <dir> [--type bundled|raw]`、`notebook close --confirm` | **仅限所有者**（IPC 或 local）。`close` 仅取消注册，不删除磁盘文件；原始笔记本的本地 ID 会丢失。 |
| **文件夹** | `folder list [path]`、`folder create <path>`、`folder rename <path> --name <n>`、`folder move <path> --to <dir>|--to-id <id>` | `folder list` 两种模式均可用；`create`、`rename`、`move` **仅限所有者**（IPC 或 local；跨捆绑笔记本移动时 `move` 同样支持 `--to-notebook-id <id>`）。 |
| **笔记读取** | `note list [path]`、`note info <path>`、`note read <path> [--live]` | `--live` 用于读取编辑器中未保存的实时内容，需要桌面端运行（`--backend local` 不可用）。 |
| **笔记写入** | `note create <path>`、`note append <path>`、`note edit <path>`、`note replace <path>`、`note rename <path> --name <n>`、`note trash <path>`、`note move <path> --to <dir>|--to-id <id>` | 通过 `--stdin` 或 `--input <file>` 提供正文。`note move` **仅限所有者**（跨捆绑笔记本移动时同样支持 `--to-notebook-id <id>`）。受限客户端仅能通过 **HTTP** 且具备 `notes:trash` 权限时执行 `note trash`。 |
| **标签** | `tag list`、`tag create --tag <n>`、`tag add <path> --tag <n>`、`tag remove <path> --tag <n>`、`tag delete --tag <n> --confirm` | **仅限所有者**（IPC 或 local），且仅支持捆绑笔记本。`tag delete --confirm` 会递归删除该标签及其所有子标签。 |
| **搜索与恢复** | `search <query> [--names]`、`operation get <id>` | `operation get` 用于查询一次写入操作的状态而不重放，需要桌面端运行（`--backend local` 不可用）。 |
| **JSON RPC** | `rpc` | **仅限受限客户端。**从标准输入读取一条 v1 JSON 请求（需设置有效的 `VNOTE_API_TOKEN`），并在标准输出返回 JSON。 |

可通过精确名称（`-n` / `--notebook <name>`）或稳定 ID（`--notebook-id <id>`）指定笔记本，并通过相对路径或 `--id <id>` 定位文件夹或笔记。

## 乐观并发控制（`--if-match`） { #optimistic-concurrency-if-match }

对已有笔记和文件夹的条件修改操作必须传入 `--if-match <version>`，其值来自此前读取或元数据查询返回的版本号（标签命令与 `notebook close` 不接受 `--if-match`）：

- **`contentVersion`**：用于 `note append`、`note edit` 与 `note replace`。
- **`metadataVersion`**：用于 `note rename`、`note move`、`folder rename` 与 `folder move`。
- **`noteStateVersion`**：用于 `note trash`。

执行 `note edit` 时，通过 `--stdin` 或 `--input` 传入包含 `oldText` 与 `newText` 字段的 JSON，以安全替换唯一匹配的文本。

## 离线访问与客户端令牌要求 { #offline-access-and-client-token-requirements }

在 VNote 关闭时使用 `--backend local`：

1. 若需使用受限 `--auth client` 离线访问，请先在 VNote 运行期间于**设置 → HTTP API** 中签发包含专用离线权限的令牌：

    - **`notes:offline`**（同时需要 `notes:read`）：允许离线读取已保存笔记并执行搜索。
    - **`notes:offline-write`**（同时需要 `notes:offline`、`notes:read` 与 `notes:write`）：允许离线创建、替换、追加和重命名笔记。

2. **正常退出 VNote**，确保桌面端干净落盘凭据注册表并释放存储锁。
3. 通过进程环境变量 `VNOTE_API_TOKEN` 安全提供已签发的令牌，确保未设置 `VNOTE_API_URL`，然后使用 `--backend local` 运行 `vnote-cli`（例如 `vnote-cli --auth client --backend local ...`）。使用 `--backend local` 时，HTTP 监听服务可以保持关闭。受限离线客户端不支持实时内容读取（`--live`）、回收站（`note trash`）、`operation get` 以及仅限所有者的管理命令。

!!! warning "离线授权与版本降级"
    存在离线授权时，凭据注册表会采用旧版 VNote 拒绝识别的版本化格式。降级前请先吊销所有离线授权。如果 VNote 异常退出或未能完成注册表保存，离线访问将保持锁定，直到修复存储问题并正常退出；切勿手动删除 `tokens.pending` 或恢复旧版 `tokens.json`，否则可能重新激活已吊销的令牌。详见 [HTTP API](http-api.md#offline-client-grants)。
