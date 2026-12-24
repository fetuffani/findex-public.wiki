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

Stopping cancels the background jobs (folder scan, watcher set-up, content extraction) instead of waiting for them,
so the process normally ends within about a second. A scan that was cancelled never replaces the saved index: the
last complete index stays on disk and the next start catches up with it. A save that has begun always finishes.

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
its parent directories are owned by root and writable only by root. On Windows it checks the owner and permissions of `findexd.exe` and of every folder above it: only SYSTEM, Administrators and TrustedInstaller may be able to change, delete or take ownership of them (the program's own folder also may not accept new files). A drive root that lets users create folders is fine; Program Files qualifies. If this cannot be determined the service is refused. Updates to an administrator-owned
installation and service restart require administrator permission. Each person who queries the shared index
sees only the names they could list themselves (see "What each person sees" below). Service shutdown and forced index saving are restricted on its IPC endpoint (rescans: see below). Use the service manager for lifecycle operations.

**What each person sees (R252).** The service identifies who is asking from the connection itself (on Linux
from the kernel, on Windows from the pipe client), never from what the program says. Search results, counts,
totals, sorting, selection, exports, duplicates, recent changes, content search, statistics and the live
indexing counters are limited to entries whose containing folder you may list and whose parent folders you may
all enter, groups and ACLs included. The name of a folder you may not enter is shown (its parent is listable),
with its total size and no counts of what it holds. When in doubt the name is hidden. Properties that need the
service to open the files (tags, hashes, image sizes) and the contents of files you may not read are not
available through the service. Root sees everything. The service checks permissions folder by folder, once,
and keeps the answer per account; a `chmod`, ownership or ACL change on a folder is noticed through the folder
watcher within moments, and everything is checked again at least every 30 seconds in the background (so a change
the watcher cannot report, such as group membership, takes at most about that long). Your own per-user service
and the app's built-in index are not filtered: they are yours.

**Show files of all users (Linux).** With the machine-wide service, **View → Show files of all users…** asks the
system for an administrator password (polkit action `io.github.fetuffani.findex.see-all`, never remembered) for
that window only. A red bar shows that the mode is on; turning it off, closing the window, losing the
connection or 15 minutes without a search end it, and the results on screen are replaced each time the mode
changes. The service logs who turned it on and off. Other windows, the command line, the HTTP server and the
ETP/FTP server never inherit it, and opening a file still follows its normal permissions. In this mode the Disk usage tab opens
every folder too; nothing seen that way is added to your own growth history.

**Disk usage with the service (R253).** The Disk usage tab and `findex du` ask the service for a copy of
the index reduced to what *you* may see. The service identifies the process on the other end of the socket
(on Linux from the kernel, on Windows from the pipe client) and checks every folder with that person's own
permissions, including groups and ACLs. Folders you may list show their contents as usual. A folder you may not
list still appears by name in its parent, with its total size, but closed: no contents, no counts, it cannot be
entered and it is one grey block in the treemap. Reports use only what you can see; the total of the disk still
includes closed folders. Administrators (root, or an elevated Windows token) see everything. Your growth
history is kept in your own data folder. An older service that does not know this request makes the
Disk usage tab say that the service must be updated.

**Drives mounted by the desktop (R261, Linux).** The service indexes `/`, and a scan of `/` does not enter `/run`
(a memory filesystem), so a drive mounted at `/run/media/you/DRIVE` is not indexed by itself. In **Options →
Indexes → Mounted drives** (steps and troubleshooting: [Drives](Drives)) the app lists every mounted drive you can read (internal, USB, encrypted; network and FUSE
mounts are shown as "cannot be indexed by the service") and asks the service to keep the ones you choose indexed;
by default it does this by itself for every readable local drive that appears, except encrypted ones. No password is needed: the
service checks, with your own permissions, that you can list the drive, that it is a real mount point and a local
filesystem, and other people who cannot list it never see its names (rule R252). Limits: 8 drives per person, 32
in total. Only who added a drive, or root, can stop it. The service remembers drives by filesystem UUID in
`/var/lib/findex/drives.toml`, so a drive that returns at another path or after being unplugged is indexed again
(unplugged drives follow `auto_remove_offline`). An unlocked LUKS or BitLocker drive asks once whether its names
may be saved on the system disk (they stay in the saved index until the drive is removed from the index); no
question when the system disk is encrypted too. An administrator can turn all of this off with
`drives_on_request = false` in `/etc/findex/config.toml` and change the limit with `drives_per_person`.
Keeping names of an unlocked drive in memory only is not possible without a larger change (the index, its growth
history and the content cache are all written from the one index).

**Rescans (R262).** With the machine service, **Options → Indexes → Force rebuild** and `findex reindex` ask for an
administrator password (polkit action `io.github.fetuffani.findex.rescan-all`, never remembered) unless you are
root. A drive you added can be rescanned from the drive list without a password, once a minute, one at a time.
Changing the service's folders is still done by an administrator in `/etc/findex/config.toml`.

Default clients prefer the running machine service. Explicit instances and `FINDEX_SOCKET` retain
their separate endpoint. The desktop uses its embedded index when the service is unavailable.
