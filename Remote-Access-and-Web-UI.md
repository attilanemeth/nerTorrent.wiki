Both the desktop app and the `ntd` daemon can serve the nerTorrent interface in a browser: the torrent table with filters and labels, the detail pane, adding by file, magnet link or drop, settings, and live updates. It works on phones too.

## From the desktop app

Open **Settings → Remote access**:

1. Tick **Enable remote access** and set a password (required). The default port is `9092` and the default user name is `admin`.
2. To reach it from other devices, tick **Allow access from other devices on the network**. Off means only this computer can connect.
3. Under **Allowed folders**, list the folders remote users may save to. Empty means the download folder from Settings.

The section shows the addresses to open, with a copy button.

## From ntd

The web UI is on by default at the `[rpc] bind` address (`http://127.0.0.1:9091/`). To use it from another device:

```toml
[rpc]
bind = "0.0.0.0:9091"
username = "me"
password = "change me"        # or password_file = "/path/to/file"

[web]
allowed_dirs = ["/srv/media/downloads"]   # empty uses download_dir
```

The web UI and the Transmission RPC share the port and the password. Set `web.enabled = false` or `rpc.enabled = false` to turn either off. Browser sessions end after `web.session_idle_days` days without use and when the daemon restarts.

## Security

- There is **no built-in TLS**. Use it on a trusted LAN, over Tailscale or WireGuard, or behind a reverse proxy that terminates TLS, with `web.secure_cookie = true`. `ntd` logs a warning when it listens on a non-loopback address without `secure_cookie`.
- Save paths sent from a browser or a Transmission client must be inside the allowed folders. The UI never lists server folders.
- Ten failed logins from one address block it for a minute.
- Without a password, only `Host` names that are IP addresses, `localhost` or in `rpc.host_whitelist` are served (protection against DNS rebinding). A non-loopback bind without a password needs `allow_unauthenticated = true`.

## Reverse proxy (ntd)

Keep `rpc.bind` on loopback when the proxy runs on the same machine, set `web.secure_cookie = true`, pass the browser's original `Host` header, and don't buffer `/api/v1/events` (a Server-Sent Events stream).

**Caddy:**

```
nt.example.com {
    reverse_proxy 127.0.0.1:9091 {
        flush_interval -1
    }
}
```

**nginx** (inside the `server` block with `listen 443 ssl`):

```
location / {
    proxy_pass http://127.0.0.1:9091;
    proxy_set_header Host $http_host;
    proxy_http_version 1.1;
    proxy_buffering off;
    proxy_read_timeout 1h;
    client_max_body_size 32m;
}
```

`client_max_body_size` must allow `.torrent` uploads up to 32 MiB. `Host $http_host` keeps the port the browser used; nginx's default would break the origin check.

## Scripting

Scripts can call the native HTTP API under `/api/v1` with HTTP Basic authentication; POST requests need the `X-NT-Request: 1` header. The API is described in [docs/WEBUI.md](https://github.com/attilanemeth/nerTorrent/blob/main/docs/WEBUI.md#3-http-api-apiv1).

For error messages such as 421, 403 or "Disconnected, retrying…", see [FAQ and troubleshooting](FAQ-and-Troubleshooting#web-ui-and-remote-access).
