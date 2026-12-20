# Daemon: `findexd`

`findexd` builds and maintains the index and answers queries from the GUI, the CLI and the HTTP server
over a local socket (Linux) or named pipe (Windows). Only your user can connect to it.

```
findexd [--root DIR]... [--no-watch] [--no-content] [--instance NAME]
        [--config FILE] [--data-dir DIR] [--print-config]
```

| Option | |
|---|---|
| `--root DIR` | index these folders instead of the configured ones (repeatable) |
| `--no-watch` | don't watch for changes |
| `--no-content` | disable content indexing |
| `--instance NAME` | run a separate, independent instance |
| `--config FILE` | config file |
| `--data-dir DIR` | where the index and databases are stored |
| `--print-config` | print the effective configuration and exit |

## Lifecycle

1. **Start**: load the saved index (`index.fdx`) if it is valid and publish it right away, so search works
   within a second.
2. **Rescan** in the background, then apply live changes in batches.
3. **Save** every 5 minutes (`save_interval_secs`) and on shutdown, atomically, so a crash never leaves a
   broken index. A corrupt or incompatible index file is simply rebuilt.
4. **Content**: documents are queued and extracted at idle priority.

Stop it with `findex daemon-stop` (Linux or Windows), Ctrl+C or `SIGTERM` on Linux. The daemon saves before exiting.
The CLI acknowledges the shutdown request immediately. The updater waits for the daemon to exit before swapping
binaries and falls back to platform process control if the IPC shutdown fails.

## Instances

`--instance work` (or `FINDEX_INSTANCE=work`) gives a daemon its own config, data folder and socket.
Clients pick it with `-instance work`.

## Files on disk

| | Linux | Windows |
|---|---|---|
| Config | `~/.config/findex/` | `%APPDATA%\findex\` |
| Index, content DB, GUI state | `~/.local/state/findex/` | `%LOCALAPPDATA%\findex\` |
| Socket / pipe | `$XDG_RUNTIME_DIR/findex/findexd.sock` | `\\.\pipe\findex-<user>.sock` |

The data folder holds `index.fdx` (the name index), `content.sqlite` (document text), `gui.toml` and
`prompt-state.toml`. Deleting it just causes a fresh scan.

## Logs

```sh
FINDEX_LOG=findexd=debug,findex_service=debug findexd
```

## Memory

`findex status` shows how much memory the index uses.
