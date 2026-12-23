# Daemon: `findexd`

`findexd` builds and maintains the index and answers queries from the GUI, the CLI and the HTTP server
over a local socket (Linux) or named pipe (Windows). The default per-user endpoint is separate from the machine-wide service endpoint.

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

## Machine-wide service (R166)

Install from **Options → General → findex service** and approve the administrator prompt, or run
`findexd --install-service` from an administrator shell. The control displays whether the service is
missing, stopped or running. Clicking a stopped service starts it; clicking a running service stops
and removes it. `findexd --uninstall-service` removes it, and `findexd --service-status` reports its state.

Linux uses the system `findexd.service` unit, enabled at boot. It indexes `/` by default and uses
`/etc/findex/config.toml`, `/var/lib/findex` and `/run/findex/findexd.sock`. The socket is accessible
to local users (mode 0666); the index and configuration directories are administrator-only. The
existing `systemctl --user` unit remains supported. Windows uses the automatic service `findex`,
running under LocalSystem, with its own profile configuration and data directories and the pipe
`\\.\pipe\findex-system.sock`. Authenticated local users have request/response access to
the pipe, and LocalSystem and administrators control its server instances.

Install the binaries in an administrator-controlled directory before enabling the service. The
service uses the installed daemon executable. On Linux, installation checks that the executable and
its parent directories are owned by root and writable only by root. Updates to an administrator-owned
installation and service restart require administrator permission. Local users can query the shared index, including
filenames and indexed metadata from locations they normally cannot read. Only enable it on
machines where this is acceptable. Service shutdown, rescan and forced index saving are restricted
on its IPC endpoint. Use the service manager for lifecycle operations.

**Disk usage with the service (R253).** The Disk usage tab and `findex du` ask the service for a copy of
the index reduced to what *you* may see. The service identifies the process on the other end of the socket
(on Linux from the kernel, on Windows from the pipe client) and checks every folder with that person's own
permissions, including groups and ACLs. Folders you may list show their contents as usual. A folder you may not
list still appears by name in its parent, with its total size, but closed: no contents, no counts, it cannot be
entered and it is one grey block in the treemap. Reports use only what you can see; the total of the disk still
includes closed folders. Administrators (root, or an elevated Windows token) see everything. Your growth
history is kept in your own data folder. An older service that does not know this request makes the
Disk usage tab say that the service must be updated. Search results are not filtered per person yet.

Default clients prefer the running machine service. Explicit instances and `FINDEX_SOCKET` retain
their separate endpoint. The desktop uses its embedded index when the service is unavailable.
