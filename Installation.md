# Installation

Download the archive for your system from the
[Releases](https://github.com/fetuffani/findex-public/releases) page and check it against `SHA256SUMS`.

| System | File |
|---|---|
| Linux x86_64 | `findex-<version>-linux-x86_64.tar.gz` |
| Windows x86_64 | `findex-<version>-windows-x86_64.zip` |
| Windows ARM64 and Linux ARM64 | Planned, not available yet |
| macOS | [Planned](#macos), not available yet |

Not sure which one? Most PCs are x86_64.

Each archive contains:

| Binary | Purpose |
|---|---|
| `findexd` | Indexing daemon (scans, watches for changes, keeps the index) |
| `findex-gui` | Desktop app |
| `findex` | Command line tool |
| `findex-server` | HTTP server and web UI |

## Linux

```sh
tar xzf findex-*-linux-*.tar.gz
cd findex-*-linux-*/
sudo install -m755 findex findexd findex-gui findex-server /usr/local/bin/
```

Run the daemon at login with a systemd user unit, `~/.config/systemd/user/findexd.service`:

```ini
[Unit]
Description=findex indexing daemon

[Service]
ExecStart=/usr/local/bin/findexd
Restart=on-failure
Nice=10

[Install]
WantedBy=default.target
```

```sh
systemctl --user enable --now findexd
```

The GUI needs an X11 or Wayland session with fontconfig available, which every desktop distribution has.

## Windows

Unzip to a folder such as `C:\Program Files\findex`, add it to `PATH` if you want the CLI, and start
`findexd.exe`. To start it at login, put a shortcut to `findexd.exe` in `shell:startup`.

## macOS

Not available yet. A macOS version is planned and may come soon; the [Changelog](Changelog) will announce it.

## Just the app

`findexd` is optional. If it isn't running, `findex-gui` runs the indexer itself: it loads the saved
index (instant start), watches for changes, indexes document contents and serves the `findex` command
line while it's open. The status bar then says *Built-in indexer*. Run `findexd` instead when you want
indexing to continue with no window open (servers, always-on machines).

`findex -root <dir>` and `findex-server --root <dir>` index just the folders you name, without either.

## Portable (USB stick)

Put an empty file named `findex.portable` next to `findex-gui` (or tick **Options → General → Portable**).
findex then keeps its settings and index in a `data` folder beside the program instead of your user folders,
so the whole folder can be copied to another computer. Switching copies your settings across; the index is
rebuilt on the next start. Environment variables such as `FINDEX_DATA_DIR` still take precedence.

## Uninstall

Delete the binaries, then the config and data folders listed in [Daemon → Files on disk](Daemon#files-on-disk).
