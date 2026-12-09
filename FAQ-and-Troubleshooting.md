## Installation

**macOS says the app "can't be opened" or is damaged.**
The app is not notarized yet. Open it once, then go to **System Settings → Privacy & Security** and click **Open Anyway**, or run `xattr -dr com.apple.quarantine /Applications/nerTorrent.app`. On macOS 15 and later right-click → Open no longer bypasses this. It repeats after a `brew upgrade`.

**Windows shows "Windows protected your PC".**
The installer is not code-signed yet. Click **More info**, then **Run anyway**.

**The AppImage does not start on Ubuntu 24.04.**
Install `libfuse2t64`: `sudo apt install libfuse2t64`.

## Downloads

**A torrent stays at 0 peers.**
- Check that the listen port (6881 by default) is reachable; enable port forwarding in Settings or forward it on the router.
- In Docker, give the container IPv6 (see [ntd daemon](ntd-Daemon#docker)): many public swarms are mostly IPv6, and Docker's default network is IPv4-only.
- If you bound torrent traffic to a network interface, the status bar says when that interface is down; traffic resumes when it returns.
- Private torrents use only their trackers (no DHT, PEX or local discovery), so they depend on the tracker working.

**A torrent shows "Save location unavailable".**
The drive or folder it saves to is gone, for example an unplugged external drive. Plug it back in: the torrent checks its data and continues on its own.

**Does a restart recheck everything?**
No. Resume data is saved regularly and on a clean quit, so torrents continue without a full recheck. A recheck is only needed when the data on disk may have changed.

**Can I use a VPN?**
Yes. On Linux and macOS you can bind torrent traffic to the VPN interface (desktop: Settings → Connection → Network interface; daemon: `network_interface` in [Configuration](Configuration#engine)). If the VPN drops, torrent traffic stops instead of leaking over the normal connection.

## Web UI and remote access

| Symptom | Cause and fix |
|---|---|
| 421 "Host not allowed." | Authentication is off and the host name is not an IP address, `localhost` or in `rpc.host_whitelist`. Set a password, or add the name to `host_whitelist`. |
| 403 "Invalid request origin or header." | A reverse proxy rewrites the `Host` header (for example nginx `$proxy_host`). Forward the original `Host`. |
| 401 "Authentication required." | Log in again; sessions end when the daemon restarts. |
| 403 "Too many failed logins; try again in a minute." | Ten failed logins from one address. Behind a reverse proxy all clients share the proxy's address. |
| 403 when adding, moving or saving settings | The save path is not inside `web.allowed_dirs`. Add the folder and restart `ntd`. |
| 503 "Too many event streams." | At most 16 live browser connections. Close other tabs. |
| Login works but you are logged out immediately | `secure_cookie = true` over plain HTTP. Use HTTPS or set it to `false`. |
| "Disconnected, retrying…" behind a proxy | The proxy buffers or times out the event stream. See the proxy settings in [Remote access and web UI](Remote-Access-and-Web-UI#reverse-proxy-ntd). |
| Connections refused while others work | The listener allows 64 connections in total and 16 per remote IP. 8 of the 64 stay reserved for local clients, and clients that are not logged in get at most 24 (8 per IP). A proxy on another host counts as one IP; run it on the same host as `ntd`. |

## Reporting a bug

Open an [issue](https://github.com/attilanemeth/nerTorrent/issues) with your OS, the nerTorrent version, what you did and what happened. For security problems follow the [security policy](https://github.com/attilanemeth/nerTorrent/blob/main/SECURITY.md) instead of opening a public issue.
