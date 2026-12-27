# Command-Line Client (`vnote-cli`)

VNote 4.21.0 introduced **`vnote-cli`**, a standalone command-line client packaged alongside the desktop application. Use it to browse, search, and edit notes, manage notebooks, folders, and tags, or integrate scripts and external tools with VNote — either against the running desktop or offline while VNote is closed.

For launching the VNote desktop GUI itself with file paths or startup flags, see [Command Line](../getting-started/command-line.md).

## Running the packaged CLI { #running-the-packaged-cli }

- **Windows ZIP:** run `.\vnote-cli.exe` from the folder containing `VNote.exe` (or use its full path), keeping it alongside the packaged libraries and any portable `config` directory.
- **macOS:** run `/Applications/VNote.app/Contents/MacOS/vnote-cli --help` (adjust the path if VNote is installed elsewhere).
- **Linux system install:** run `vnote-cli` from the installation's `bin` directory.
- **Linux AppImage:** running the AppImage directly launches the desktop GUI. Extract the AppImage into a fresh directory and run the bundled executable with its packaged libraries:

```sh
./VNote-*.AppImage --appimage-extract
LD_LIBRARY_PATH="$PWD/squashfs-root/usr/lib" "$PWD/squashfs-root/usr/bin/vnote-cli" --help
```

## Access modes and backends

`vnote-cli` supports two authentication modes (`--auth`) and four connection backends (`--backend`):

- **`--auth owner`** (default when no client credentials are set): full personal owner access via **`--backend ipc`** (talking to the running desktop over owner IPC) or **`--backend local`** (exclusive offline access to registered notebooks when VNote is closed). **`--backend auto`** (default) selects the running desktop automatically or falls back to local access when appropriate, without retrying across backends on failure.
- **`--auth client`** (also selected automatically whenever `VNOTE_API_TOKEN`, `VNOTE_API_URL`, `--backend http`, or the `rpc` subcommand is used): restricted access authorized by a bearer token issued in **Settings → HTTP API**. Client commands talk over **`--backend http`** (defaulting to `http://127.0.0.1:18765/api/v1`; loopback `127.0.0.1` or `[::1]` only) or **`--backend local`** when offline grants are enabled.

Owner access cannot be combined with client credentials (`VNOTE_API_TOKEN`) or HTTP settings (`VNOTE_API_URL` / `--backend http`). Setting `VNOTE_API_URL` also prevents `--backend local` offline access.

## Command families

Run `vnote-cli --help` for the complete option list. Add `--json` to emit a single machine-readable JSON result on stdout, or `-q` / `--verbose` to control output verbosity.

| Family | Commands | Access & notes |
| --- | --- | --- |
| **Diagnostics** | `info`, `doctor` | Show API version, capabilities, limits, and visible notebooks. |
| **Notebooks** | `notebook list`, `notebook info` | Available in both owner and restricted client modes. |
| **Notebook management** | `notebook create <dir> --name <n> [--type bundled|raw]`, `notebook open <dir> [--type bundled|raw]`, `notebook close --confirm` | **Owner only** (IPC or local). `close` unregisters without deleting files; raw profile IDs are lost. |
| **Folders** | `folder list [path]`, `folder create <path>`, `folder rename <path> --name <n>`, `folder move <path> --to <dir>|--to-id <id>` | `folder list` is available to both modes; `create`, `rename`, and `move` are **owner only** (IPC or local; `move` also accepts `--to-notebook-id <id>` for another bundled notebook). |
| **Notes (read)** | `note list [path]`, `note info <path>`, `note read <path> [--live]` | `--live` requests unsaved editor content and requires the running desktop (unavailable in `--backend local`). |
| **Notes (write)** | `note create <path>`, `note append <path>`, `note edit <path>`, `note replace <path>`, `note rename <path> --name <n>`, `note trash <path>`, `note move <path> --to <dir>|--to-id <id>` | Supply content via `--stdin` or `--input <file>`. `note move` is **owner only** (also accepts `--to-notebook-id <id>` for another bundled notebook). Restricted clients can only run `note trash` over **HTTP** with the `notes:trash` scope. |
| **Tags** | `tag list`, `tag create --tag <n>`, `tag add <path> --tag <n>`, `tag remove <path> --tag <n>`, `tag delete --tag <n> --confirm` | **Owner only** (IPC or local), bundled notebooks only. `tag delete --confirm` recursively deletes the tag and its descendants from the notebook. |
| **Search & recovery** | `search <query> [--names]`, `operation get <id>` | `operation get` checks a write once without replaying it and requires the running desktop (unavailable in `--backend local`). |
| **JSON RPC** | `rpc` | **Client only.** Reads one v1 JSON request from stdin (requires a valid `VNOTE_API_TOKEN`) and returns JSON on stdout. |

Select a notebook by exact name (`-n` / `--notebook <name>`) or stable ID (`--notebook-id <id>`), and address folders or notes by relative path or `--id <id>`.

## Optimistic concurrency (`--if-match`)

Conditional mutations on existing notes and folders require `--if-match <version>` using the observed version from a prior read or metadata lookup (tag commands and `notebook close` do not accept `--if-match`):

- **`contentVersion`** for `note append`, `note edit`, and `note replace`.
- **`metadataVersion`** for `note rename`, `note move`, `folder rename`, and `folder move`.
- **`noteStateVersion`** for `note trash`.

For `note edit`, pass JSON containing `oldText` and `newText` via `--stdin` or `--input` to replace a unique match safely.

## Offline access and client token requirements

To use `--backend local` while VNote is closed:

1. For restricted `--auth client` offline access, issue a token in **Settings → HTTP API** while VNote is running with the dedicated offline permissions:

    - **`notes:offline`** (also requires `notes:read`) for offline saved reads and search.
    - **`notes:offline-write`** (also requires `notes:offline`, `notes:read`, and `notes:write`) for offline create, replace, append, and rename.

2. **Exit VNote normally** so desktop storage, credential registry updates, and locks are cleanly flushed and released.
3. Supply the issued token securely via the `VNOTE_API_TOKEN` environment variable, ensure `VNOTE_API_URL` is unset, and run `vnote-cli` with `--backend local` (for example `vnote-cli --auth client --backend local ...`). The HTTP listener can stay disabled when using `--backend local`. Live editor reads (`--live`), `note trash` for clients, `operation get`, and owner-only management commands are not available to restricted offline clients.

!!! warning "Offline grants and downgrading"
    While offline grants exist, VNote stores the credential registry in a versioned format that older VNote releases reject. Revoke offline grants before downgrading. If VNote shuts down abnormally or cannot finish saving the registry, offline access stays blocked until the storage issue is resolved and VNote exits cleanly; never delete `tokens.pending` or restore an older `tokens.json`, as that can reactivate revoked grants. See [HTTP API](http-api.md#offline-client-grants) for details.
