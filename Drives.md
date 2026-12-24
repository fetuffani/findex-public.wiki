# Drives: internal, USB and encrypted

How to get a drive into the search, and what to do when its files do not show up. This page is about findex 0.4.1 and later.

## Encrypted drive (LUKS, BitLocker)

**An encrypted drive is never indexed by itself: findex waits for your permission.** Unlock and mount it as usual, then:

1. Open **Options** (Ctrl+P) **→ Indexes** and scroll down to **Mounted drives**.
2. Click **Index** on the drive's row. The row now asks for your decision.
3. Click **Index and save names**. The row changes to *kept indexed for you by the service*, and its files appear in the search within seconds.

In Portuguese: **Opções → Índices → Discos montados → Indexar → Indexar e salvar os nomes**.

You do this once per drive. findex recognises it the next time you unlock it.

**Why it asks:** the index is saved on your system disk. It holds the names, sizes and dates of the files, not what is inside them. After you lock the drive
findex takes the names out of the index, but until the next save, and possibly as traces on the disk afterwards, someone who can read your system disk could
find them. Choose **Do not index** if that matters to you. If the system disk is encrypted too, the names are protected there: you still click **Index** once, but
findex does not ask about saving them.

**Force rebuild does not add a drive.** It only reads again what is already indexed.

## Other drives

| Your drive | What happens |
|---|---|
| Internal disk or USB stick, with the [findex service](Daemon#machine-wide-service-r166) (Linux) | Indexed by itself, usually within half a minute of being mounted, while the app is open |
| The same, without the service | Click **Index** in **Mounted drives**, then **OK**; it takes effect the next time findex starts. **Index drives automatically when they are mounted** does it for all of them |
| Encrypted | Only with your permission, see above |
| Network share (SMB, NFS) or sshfs, rclone, gocryptfs | Listed, but the service cannot index it. Without the service, add its folder in **Options → Folders** |
| Windows drives | **Options → NTFS drives** or **ReFS drives** |

Turn off **Index drives automatically when they are mounted** to choose every drive yourself. A drive you stopped is not added again by itself.

## The list, line by line

| The row says | Meaning | What you can do |
|---|---|---|
| not indexed | Nobody indexes it | **Index** |
| kept indexed for you by the service | You added it, or findex did it for you | **Stop**, **Rescan** (once a minute) |
| indexed by the service | It is inside a folder the service already indexes | Nothing to do |
| kept indexed by the service for someone else | Another person added it; you find in it only what you may open | Nothing to do |
| indexed by findex itself | The app's own index has it (no service) | **Stop** |
| offline (not mounted now) | findex remembers it and indexes it when it is back | **Stop** forgets it |
| the service cannot index it | Network share or user-space filesystem | See the table above |

## It still does not show up

1. **Is the drive in the list?** If not, open it in your file manager first: only mounted drives that you can read are listed.
2. **"The installed findex service is older than this program…"** Restart the service: `sudo systemctl restart findexd`.
3. **"No findex service is running…"** The app is using its own index. That works too; to use the service, start it with
   `sudo systemctl start findexd`, quit findex completely (also in the tray) and open it again.
4. **The row says indexed, but a file is missing.** It may be [junk](Search-Syntax#junk-files), which is hidden: try `junk:` before your search. Also check **Options → Exclude**.
5. **"The administrator turned off adding drives…"** `drives_on_request` is off in `/etc/findex/config.toml`.

Still nothing? [Open an issue](https://github.com/fetuffani/findex-public/issues/new/choose) with what the row says and the output of these commands. Remove names you do not want to publish:

```sh
grep -E '/run/media|/media|/mnt' /proc/self/mountinfo
journalctl -u findexd -n 40 --no-pager
```

## Good to know

- **Who sees the files:** with the service, only people who can open the drive find its files. For anyone else the drive does not appear at all.
- **Ejecting:** findex does not keep a drive busy. While a scan is running, wait a moment and try again. In 0.4.0 and older the service did keep drives busy; update findex.
- **Unplugged drives** leave the search and come back when you mount them again, also at another place.
- **Limits:** 8 drives per person and 32 in total. An administrator can change the first with `drives_per_person`.
