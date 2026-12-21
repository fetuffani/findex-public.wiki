# HTTP server

`findex-server` lets you search from a browser, phone or script.

```sh
findex-server                        # http://127.0.0.1:8088, uses the running daemon
findex-server --bind 0.0.0.0:8088 --user me --password-hash "$HASH"
findex-server --root /srv/media      # no daemon: index a folder in-process
```

It listens on **localhost only** by default. Before exposing it to a network, set a user and password.

## Authentication

Passwords are stored only as an argon2id hash:

```sh
echo -n 'my secret' | findex-server --hash-password
# $argon2id$v=19$m=19456,t=2,p=1$...
```

Put the user and hash in `config.toml`:

```toml
[http]
enabled = true
bind = "0.0.0.0:8088"
username = "me"
password_hash = "$argon2id$v=19$..."
allow_download = false
```

Clients use HTTP Basic authentication. After repeated failed logins, the client's IP is temporarily
blocked (HTTP 429). Basic auth sends the password in every request, so use it with HTTPS (see below, or a
reverse proxy such as Caddy or nginx) on untrusted networks.

## HTTPS

With a certificate and key (PEM files) the server speaks **HTTPS only**; plain HTTP is not served on that port:

```toml
[http]
tls_cert = "/etc/ssl/findex/fullchain.pem"
tls_key  = "/etc/ssl/findex/privkey.pem"
```

```sh
findex-server --tls-cert fullchain.pem --tls-key privkey.pem
findex-server --tls-self-signed                 # quick start, see below
```

Unreadable or invalid files stop the server with an error naming the file. Setting only one of the two is an
error. Listening on a non-loopback address still requires a user name and password.

**Self-signed certificate.** `tls_self_signed = true` (or `--tls-self-signed`) generates a certificate valid for
`localhost`, `127.0.0.1`, `::1` and the bind host, stores it in the data folder (`http-self-signed-*.pem`) and
reuses it while the bind host is unchanged. Its SHA-256 fingerprint is logged at start. Browsers warn about it
until you accept it.

The desktop app has the same settings in **Options → HTTP server** (Certificate file, Key file, Use a
self-signed certificate); the status line then shows an `https://` address.

**Clients.** The desktop app (**Tools → Connect to Server…**) accepts `https://` addresses and verifies the
certificate against the built-in web roots. For a self-signed server, set the environment variable
`FINDEX_SERVER_CA` to the server's PEM certificate before starting the app; otherwise the connection is
refused. Certificate-fingerprint pinning is not supported. Automatic certificates (ACME / Let's Encrypt) are
not built in: use a reverse proxy or certbot and point `tls_cert`/`tls_key` at its files.

## Options

| Option | |
|---|---|
| `--bind <addr:port>` | listen address (default `127.0.0.1:8088`) |
| `--user <name>`, `--password-hash <PHC>` | enable authentication |
| `--tls-cert <file>`, `--tls-key <file>` | serve HTTPS with this PEM certificate and key |
| `--tls-self-signed` | serve HTTPS with a generated self-signed certificate |
| `--allow-download` | allow downloading files through `/download` |
| `--root <dir>` | index this folder in-process instead of using the daemon |
| `--instance <name>` | daemon instance |
| `--config <file>` | config file |
| `--hash-password` | read a password from stdin, print its hash |

## API

### `GET /api/search`

| Parameter | |
|---|---|
| `q` | search, same [syntax](Search-Syntax) |
| `offset`, `count` | paging |
| `sort` | `name`, `path`, `fullpath`, `size`, `dm`, `extension`, `type`, `attributes`, `dc`, `da`, `childfiles`, `childfolders`, `runcount`, `daterun`, `dimensions`, `length`, `title`, `artist`, `album`, `sizeondisk`, `owner`, `bitrate`, `samplerate`, `channels`, `year`, `genre`, `track`, `comment`, `rc`, `filelistfilename`, `filelistfullpath`, `authors`, `company`, `copyright`, `description`, `pagecount`, `wordcount`, `subject`, `keywords`, `fileversion`, `productversion`, `productname`, `originalfilename`, `internalname`, `width`, `height`, `datetaken`, `cameramaker`, `cameramodel`, `albumartist`, `crc32`, `md5`, `sha1`, `sha256`, with optional `-descending` |
| `ascending` | `true` or `false` to override the direction suffix |
| `properties` | optional comma-separated names for derived metadata columns |

`sort` also accepts a Windows property name such as `System.Category` or an alias such as `rating`.
The server evaluates named property filters and sorts using its own filesystem. Add
`properties=width,height,type` to request values for those columns. The response includes a
`properties` object on each result, with absent values omitted. A property request accepts up to
64 fields and returns up to 16 rows. Standard column names and shell property aliases work with
downloads disabled. Other named shell fields use the file-download permission.

```sh
curl -u me:secret 'http://127.0.0.1:8088/api/search?q=ext:pdf&count=5&sort=size-descending'
```

Returns the same envelope as `findex -json` (total, elapsed time and results). Each result also carries
`mtime_ns`, `ctime_ns`, `btime_ns`, `atime_ns`, `recently_changed_ns`, `file_list` and `flags`.
Unknown recent changes have value 0. The file list field contains the source EFU path or null.
The response reports the effective `sort` and `ascending`, including any query override.

### `GET /api/stats`

Index statistics.

### `GET /download?path=…`

Only when downloads are allowed, and only for paths that are in the index.

## Running the server from the desktop app

**Tools → Options → HTTP server** runs the server inside the desktop app, with no separate program: tick
**Enable HTTP server**, choose the address and port, and click **Apply**. The page shows whether it is
running and at which address. To reach it from other computers, listen on `0.0.0.0:8088` and set a user
name and password; findex refuses to listen beyond your computer without them. The password is stored only
as a hash.

![HTTP server options](images/options-http.png)

## Searching a server from the desktop app

**Tools → Connect to Server…** asks for the server address, for example `http://nas:8088`. If the server
has a password, type it in the address: `http://user:password@nas:8088`. Results then come from the
server, and the status bar shows `Server: http://nas:8088`. **Tools → Disconnect from Server** returns to
the local index, which keeps updating in the background while you are connected.

To always start connected, choose **Options → General → Startup index → Remote server** and enter the
address, or start the app with `findex-gui --server http://nas:8088`. findex remembers the last address
without its password.

While connected, the Disk usage tab is not available, and opening a result only works if its path also
exists on your computer (a shared drive mounted at the same path, for example).

![Searching a findex server](images/remote-server.png)


## Custom pages and request log

In Tools → Options → HTTP server, enable request logging, pick a log filename, and set the maximum
size in KB (default 4096). An empty filename uses `http.log` in the data directory. The log records
the time, client address, method, URL path and response status. Query parameters and credentials are
excluded. The file starts fresh when the size limit is reached.

Set **Serve pages from** to a folder containing custom static HTML and assets, and **Default page**
to the relative filename served at the root URL (default `index.html`). Leaving the folder empty
keeps the built-in search page. Static pages share the existing HTTP authentication and security
headers; API and indexed download routes still work with their configured permissions.

For passive FTP and indexed QUERY searches, see [ETP/FTP server](ETP-FTP-Server).
