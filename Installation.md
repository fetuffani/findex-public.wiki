# Installation

Download the archive for your system from the
[Releases](https://github.com/fetuffani/findex-public/releases) page and check it against `SHA256SUMS`.

| System | File |
|---|---|
| Linux x86_64 | `findex-<version>-linux-x86_64.tar.gz`, or a package: `findex-search_<version>_amd64.deb`, `findex-search-<version>-1.x86_64.rpm` |
| Windows x86_64 | `findex-<version>-windows-x86_64.zip` ([0.3.1](https://github.com/fetuffani/findex-public/releases/tag/v0.3.1) is the latest for Windows). An installer (`.msi`) is [planned, not published yet](#windows) |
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

## Linux packages (.deb and .rpm)

Easiest for Debian, Ubuntu, Linux Mint, Fedora and relatives. Download the file for your system from the
[Releases](https://github.com/fetuffani/findex-public/releases) page (not the Source code links).

| System | Install |
|---|---|
| Debian, Ubuntu, Linux Mint, Pop!_OS | `sudo apt install ./findex-search_<version>_amd64.deb` |
| Fedora, RHEL and relatives | `sudo dnf install ./findex-search-<version>-1.x86_64.rpm` |
| openSUSE | `sudo zypper install ./findex-search-<version>-1.x86_64.rpm`. zypper warns that the package is unsigned and asks whether to continue: findex packages are not signed with an OpenPGP key (see below). |

From version 0.3.2 on, copies installed this way update from the app (Help → Check for Updates) or with `findex update`: they ask for your administrator password and install the new package for you, see [Updating](Updating#installed-from-a-deb-or-rpm-package-032-and-later). Coming from 0.3.1 or older, install the new package by hand once with the commands above.

Use `./` before the file name, so that apt and dnf read the file instead of looking for a package by name.
The package puts the programs in `/usr/lib/findex-search`, links them in `/usr/bin`, and adds the menu entry, icon and a
systemd *user* unit (`findexd.service`, not enabled: `systemctl --user enable --now findexd`).

- **They are unsigned packages.** There is no apt or dnf repository yet, so there is no package signing key to
  trust. You can still check the file: the release lists every package in `SHA256SUMS`, and that file is signed with
  the findex release key. See [How updates are verified](FAQ#how-updates-are-verified) for the `minisign` command, then
  run `sha256sum -c --ignore-missing SHA256SUMS` in the folder with the downloaded files.
- **Updating:** a package install never updates itself. Help → Check for Updates and `findex update` tell you when a
  new version exists; download the new file from the Releases page and install it the same way, over the old one.
- **Another program called findex:** the Linux application launcher *findex* by mdgaziur also provides `/usr/bin/findex`.
  The two cannot be installed together: this package is named `findex-search` and declares a conflict with a package
  named `findex`, so your package manager will ask to remove the other one first.
- **Remove:** `sudo apt remove findex-search` (or `sudo dnf remove findex-search`). Your settings and index in
  `~/.config/findex` and `~/.local/state/findex` are kept; delete them by hand to remove everything.

## Linux (archive)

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

**The `.msi` installer is planned and not published yet** (it is written, but nobody has built or run it on Windows;
the first releases that carry it will say so). Until then use the `.zip`.

**`.zip` (portable, available now):** unzip to a folder such as `C:\Program Files\findex`, add it to `PATH` if you want
the CLI, and start `findexd.exe`. To start it at login, put a shortcut to `findexd.exe` in `shell:startup`. A copy from
the `.zip` updates itself from the app.

**`.msi` (planned):** `findex-<version>-windows-x86_64.msi` (or `-arm64`) installs for all users into
`C:\Program Files\findex`, with a Start menu shortcut, an optional desktop shortcut and an optional **Findex service**
feature (off by default; it can also be turned on later from Options). Double-click it, or install silently with
`msiexec /i findex-<version>-windows-x86_64.msi /qn`; add `ADDLOCAL=ALL` to include the service. The installer is in
English. A newer `.msi` installs over an older one, and an older one is refused; uninstall from **Settings → Apps**
keeps your settings and index. Because it is not signed with a Windows certificate, SmartScreen may warn: the
signature that matters is the one on `SHA256SUMS`, which findex checks itself ([docs](Updating)). If you already
turned the service on from a `.zip` folder, installing the service feature moves it to the protected copy in
Program Files.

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
