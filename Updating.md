# Updating

findex can update itself from its [public releases](https://github.com/fetuffani/findex-public/releases).
It never installs anything without asking.

## From the app

- **Help → Check for Updates…** looks for a newer version. If there is one, it shows the release notes and an
  **Install** button.
- **Options → General → Check for updates on startup** does the same check each time findex starts. It stays
  silent unless there is an update. It is off by default.

Afterwards, restart any open findex window to use the new version.

## From the command line

| Command | What it does |
|---|---|
| `findex update` | download and install the newest release |
| `findex update -check` | only report whether there is one |
| `findex update -prerelease` | include test builds |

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
