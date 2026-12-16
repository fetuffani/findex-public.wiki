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
blocked (HTTP 429). Basic auth sends the password in every request, so use it behind HTTPS (a reverse
proxy such as Caddy or nginx) on untrusted networks.

## Options

| Option | |
|---|---|
| `--bind <addr:port>` | listen address (default `127.0.0.1:8088`) |
| `--user <name>`, `--password-hash <PHC>` | enable authentication |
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
| `sort` | `name`, `path`, `size`, `dm`, with optional `-descending` |

```sh
curl -u me:secret 'http://127.0.0.1:8088/api/search?q=ext:pdf&count=5&sort=size-descending'
```

Returns the same envelope as `findex -json` (total, elapsed time and results).

### `GET /api/stats`

Index statistics.

### `GET /download?path=…`

Only when downloads are allowed, and only for paths that are in the index.
