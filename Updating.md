# Updating

findex can update itself from its [public releases](https://github.com/fetuffani/findex-public/releases).
It never installs anything without asking.

## From the app

- **Help → Check for Updates…** looks for a newer version. If there is one, it shows a short summary of the release notes
  (**Release notes** opens the full page) and an **Install** button.
- **Pre-releases.** Only when you choose Check for Updates yourself, findex also looks at test builds
  (pre-releases). If a newer normal release exists, it is offered first and the dialog mentions the pre-release. If the newest version is a pre-release, findex says so and asks whether you
  want to install it anyway. The check on startup never mentions pre-releases.
- **Options → General → Check for updates on startup** is **on by default**: findex contacts GitHub at
  startup, at most once a day, to look for a new release. It stays silent when you are up to date or offline,
  never delays the window, and no file names or search terms are sent. Untick the option to turn it off; your
  choice is kept. Runs started with an explicit `-root` or `--file-list` never check.

While the findex service restarts for the update, open windows keep their results, show "Reconnecting to the findex service…" and
wait for it (up to about a minute) instead of starting to index by themselves.

Afterwards, restart any open findex window to use the new version (for `.deb` and `.rpm` copies, findex offers to do it).

## From the command line

| Command | What it does |
|---|---|
| `findex update` | download and install the newest normal release (a newer pre-release is only mentioned) |
| `findex update -check` | only report whether there is one |
| `findex update -prerelease` | include pre-releases |

## Installed from a .deb or .rpm package (0.3.2 and later)

Copies installed from the `.deb` or `.rpm` contain a file named `findex.managed` next to the programs. They never
replace their own files; the package manager does it, and findex asks for it:

1. **Help → Check for Updates…** (or the check on startup) shows the new version with an **Install** button.
   `findex update` does the same in a terminal.
2. findex downloads the `.deb` or `.rpm` for your processor, `SHA256SUMS` and its signature into a private folder
   and checks them **before** asking for anything: the signature (with the key built into findex), the checksum,
   the package name, the processor and that the version is newer.
3. You are asked for your **administrator password**: a window from your desktop for the app (pkexec), the
   terminal for `findex update` (sudo; pkexec when there is no terminal). The password is asked every time.
4. The part that runs as administrator is `findexd --install-package`, a program that only the administrator can
   change. It does not trust the downloaded files: it copies them into a folder only the administrator can read,
   checks everything again there and then installs that copy with `apt` (Debian, Ubuntu, Linux Mint, Pop!_OS) or
   `dnf` (Fedora and relatives; `zypper` on openSUSE). It never removes other packages, never changes the system's
   package settings, and keeps the configuration files you edited.
5. If the findex service or `findexd` was running, it is started again on the new version. findex then asks
   **Restart findex now** or **Later**. Your settings and index are kept.

If anything goes wrong, nothing is changed and the dialog says why and offers **Open the downloads page**:

| What you see | Meaning | What to do |
|---|---|---|
| password window closed | you cancelled | try again |
| "The password was not accepted" | wrong password, or the account is not an administrator | try again, ask an administrator, or install the package by hand |
| "cannot ask for the administrator password" | `pkexec` and `sudo` are missing | install the package by hand |
| "did not pass the checks" | checksum, name, processor or version did not match | download from the releases page |
| "could not confirm that this update comes from the author" | signature | [The update could not be verified](Update-Not-Verified) |
| "another program is using the package system" | apt, dpkg, dnf or a software centre is running | wait for it to finish, try again |
| "package manager could not install" | for example a missing dependency | the message has the manager's last lines |
| "no supported package manager" | not apt, dnf or zypper | install by hand |

**Coming from 0.3.1 or older:** those versions lack the part that runs as administrator, so update **by hand once**:
download the new package from the [releases page](https://github.com/fetuffani/findex-public/releases) and install
it over the old one, for example `sudo apt install ./findex-search_<version>_amd64.deb` or
`sudo dnf install ./findex-search-<version>-1.x86_64.rpm`. From 0.3.2 on the app can do it itself.

## Installed from the Windows .msi (planned, not published yet)

> The `.msi` is written but has never been built or run on Windows, and no release carries it yet. This section
> describes what it is designed to do and will be corrected after the first real test.

A copy installed from the `.msi` has `findex.managed` containing `msi`. Like the `.deb`/`.rpm` above, it never replaces
its own files; Windows Installer does, and findex asks for it:

1. **Help → Check for Updates…**, the startup offer or `findex update` finds a newer release that has the `.msi` for
   your processor (`findex-<version>-windows-x86_64.msi` or `-arm64.msi`).
2. findex downloads it with `SHA256SUMS` and its signature and checks them **before** asking for anything: the
   signature with the key built into findex, the checksum, the name and that the version is newer.
3. Windows asks for **administrator permission** (the UAC prompt). Only the installed `findexd.exe`, which ordinary
   users cannot change, is started with it (`findexd --install-package`). It refuses unless it sits in a folder only
   administrators can change, copies the files into a folder only administrators can use, checks everything again on
   the copies and runs `msiexec` on the copy.
4. The installation replaces the programs, so **findex closes during it and opens again by itself** as you (not as
   administrator). A running findex service is stopped before its file is replaced and started again; your own
   background `findexd` is stopped first. Your settings and index are kept.
5. If Windows could not replace a file that was in use it says so: restart Windows to finish.

Errors leave the installed version untouched: the prompt refused, an account that is not an administrator, a failed
check ("did not pass the checks", or the [unverified release](Update-Not-Verified) page), or another installation
running (wait and try again). **Installing a service from a `.zip` folder first:** the `.msi` replaces that service by
one that runs from `C:\Program Files\findex`.

Other channels (the AUR, Homebrew, Chocolatey, winget, Microsoft Store, snap) keep updating through their own tool;
findex only tells you how.

## What happens during an update

1. findex downloads the archive for your system and processor.
2. It checks the file against the checksums published with the release. If they do not match, nothing is
   installed. [How updates are verified](FAQ#how-updates-are-verified) has the details.
3. It replaces the findex programs in their folder. If a step fails, the previous versions are restored.
4. If `findexd` was running, it is restarted on the new version.

Your settings and index are kept.

## If it does not work

- **"could not confirm that this update comes from the author":** nothing was installed. See
  [The update could not be verified](Update-Not-Verified).
- **findex cannot write to its folder:** a folder such as `C:\Program Files` or `/usr/local/bin` needs
  administrator rights. Run the update from an elevated terminal, or download the release and replace the files.
- **No internet access:** download the release on another computer and extract it over the old version.
- **Privacy:** the check contacts GitHub, which sees your IP address and the findex version. It does not send
  file names or any part of your index.
