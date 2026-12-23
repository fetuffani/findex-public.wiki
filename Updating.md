# Updating

findex can update itself from its [public releases](https://github.com/fetuffani/findex-public/releases).
It never installs anything without asking.

## From the app

- **Help → Check for Updates…** looks for a newer version. If there is one, it shows the release notes and an
  **Install** button.
- **Pre-releases.** Only when you choose Check for Updates yourself, findex also looks at test builds
  (pre-releases). If a newer normal release exists, it is offered first and the dialog mentions the pre-release. If the newest version is a pre-release, findex says so and asks whether you
  want to install it anyway. The check on startup never mentions pre-releases.
- **Options → General → Check for updates on startup** is **on by default**: findex contacts GitHub at
  startup, at most once a day, to look for a new release. It stays silent when you are up to date or offline,
  never delays the window, and no file names or search terms are sent. Untick the option to turn it off; your
  choice is kept. Runs started with an explicit `-root` or `--file-list` never check.

Afterwards, restart any open findex window to use the new version.

## From the command line

| Command | What it does |
|---|---|
| `findex update` | download and install the newest normal release (a newer pre-release is only mentioned) |
| `findex update -check` | only report whether there is one |
| `findex update -prerelease` | include pre-releases |

## Installed with a package manager

Copies installed from the `.deb` or `.rpm` contain a file named `findex.managed` next to the programs. They never
replace their own files: Check for Updates and `findex update` still say when a newer version exists. Download the new
package from the [releases page](https://github.com/fetuffani/findex-public/releases) and install it over the old one,
for example `sudo apt install ./findex-search_0.3.1_amd64.deb`. Your settings and index are kept.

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
