`ntd` speaks the Transmission RPC protocol, so tools that support Transmission work with it: Sonarr, Radarr and Transmission remote apps. (The desktop app's remote access serves the web UI only.)

The RPC is on the `[rpc]` address, by default `127.0.0.1:9091` at `/transmission/rpc` (also `/transmission/rpc/` and `/rpc`). Set a password and a LAN `bind` if the client runs on another machine; see [Configuration](Configuration#rpc).

## Sonarr / Radarr

**Settings → Download Clients → + → Transmission**:

| Field | Value |
|---|---|
| Host | the machine running `ntd` |
| Port | `9091` |
| Use SSL | off (put a TLS proxy in front if you need it) |
| URL Base | `/transmission/` |
| Username / Password | as in `[rpc]` (empty when authentication is off) |

**Test** should succeed. Sonarr and Radarr can then add and track downloads, set seeding limits and labels, and remove imported torrents.

The save path they send must be inside `web.allowed_dirs` (empty means `download_dir`). If adds fail with a path error, add their download folder there and restart `ntd`.

## Transmission remote apps

Point the app at the same host, port and credentials. Supported: session settings and statistics, adding torrents (magnet links and `.torrent` files), start, stop, verify, move and remove, file selection and priorities, per-torrent speed limits, seeding limits, labels, queue order, and editing trackers.
