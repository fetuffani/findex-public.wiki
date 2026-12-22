# ETP/FTP server

> This connects **findex to findex**. It is not compatible with Everything's ETP server or client, and that
> compatibility is not planned at the moment. Any FTP program can browse and download files.

Open **Tools → Options → ETP/FTP server**, enable the server and click Apply.
The default address is `127.0.0.1:2121`, using an unprivileged port.
To listen on all IPv4 interfaces, enter `0.0.0.0:2121` and set a user name
and password. Anonymous login is available only on loopback with no configured credentials.
FTP transmits credentials and files in plain text.

The desktop runs the listener over its local index. The configuration is saved in
`config.toml`:

```toml
[ftp]
enabled = true
bind = "127.0.0.1:2121"
allow_download = true
log_enabled = false
log_max_kb = 4096
```

Optional `username` and `password_hash` use the same argon2id format as the
[HTTP server](HTTP-Server). A blank password field preserves the saved hash.
The optional log records client addresses, times and command names, excludes arguments,
and truncates when its size limit is reached. The default filename is `ftp.log` in
the data directory.

## FTP commands

Use passive mode (PASV or EPSV). Login uses USER and PASS (user `anonymous`
for anonymous access). SYST, FEAT, PWD, CWD, TYPE, LIST, NLST, SIZE, MDTM, RETR,
NOOP and QUIT are supported. Transfers preserve the original bytes.
FTP's initial directory `/` is a virtual search view. LIST and NLST there return
absolute indexed paths, up to 1000 results. CWD with an absolute directory path
under an indexed root opens a real folder. CWD / returns to the search view.
RETR, SIZE and MDTM accept absolute paths or paths relative to the current real
folder, within indexed roots. RETR is available when **Allow file download over FTP**
is enabled. Active transfers and filesystem writes are unsupported.

## ETP-style search extension

Everything's ETP is FTP extended with search commands, as described in the
[Everything ETP documentation](https://voidtools.com/support/everything/etp).
findex follows this general model and standard passive FTP commands.
The QUERY command and its reply format below are specific to findex, so Everything cannot use them.

After login, send a query using the normal findex [search syntax](Search-Syntax):

```text
QUERY ext:txt
200-Search results
 /home/me/Documents/alpha.txt
 /home/me/Documents/beta.txt
200 End
```

The control-channel multiline response contains up to 1000 full paths, each
prefixed by a space. The command also selects that query for subsequent LIST
and NLST at the virtual root. A new QUERY replaces the previous one, and an
empty QUERY selects all entries. The query is evaluated again on listing.

## ETP client and link type

Tools → Connect to Server and Options → General → Startup index → Remote server
accept `etp://[user:password@]host[:port]` (default port 21) next to the
`http(s)://` address of a findex server. The client logs in (anonymous when no
user name is given), sends `QUERY`, and reads size, date and file/folder from
`LIST`. Results are read-only rows. Searches use the server's default matching
and name order, and at most 1000 results are returned. A failed connection reopens
the Connect dialog and keeps the local index.

The **Link type** says how a result path of the server opens on this computer;
it applies to Open, Open path, Show in folder and Copy path while a remote
server is connected (HTTP or ETP):

| Link type | Result `C:\Users\a.txt` becomes |
|---|---|
| `\\server\C` | `\\server\C\Users\a.txt` (a single-letter share is replaced by the result's drive: `D:\x` → `\\server\D\x`) |
| `ftp://host` | `ftp://host/C/Users/a.txt` (segments percent-encoded) |
| `/mnt/server` | `/mnt/server/C/Users/a.txt` (POSIX results: `/home/a` → `/mnt/server/home/a`) |
| empty | unchanged |

TLS for FTP and Everything's own ETP commands are not supported.
