This page is the `ntd.toml` reference for the [ntd daemon](ntd-Daemon). The desktop app is configured in its Settings window; see [Getting started](Getting-Started#settings).

Print a commented template with `ntd --print-default-config`. Default locations: `$XDG_CONFIG_HOME/ntd/ntd.toml` (Linux), `~/Library/Application Support/ntd/ntd.toml` (macOS), `%APPDATA%\ntd\ntd.toml` (Windows); the Debian package uses `/etc/ntd/ntd.toml`.

```toml
state_dir = "~/.local/share/ntd"   # torrent list, resume data, ntd.json; never the desktop app's directory
download_dir = "~/Downloads"       # default save folder
incomplete_dir = ""                # folder for unfinished downloads
incomplete_dir_enabled = false

[rpc]
enabled = true                     # false: HTTP 404 on all Transmission RPC paths
bind = "127.0.0.1:9091"
path = "/transmission/rpc"
username = ""
password = ""                      # or password_file = "/run/secrets/ntd"
allow_unauthenticated = false      # needed for a non-loopback bind without a password
host_whitelist = []                # extra Host names allowed without auth

[web]
enabled = true                     # the web UI and /api/v1 on the RPC address
allowed_dirs = []                  # empty uses download_dir
secure_cookie = false              # true behind an HTTPS reverse proxy
session_idle_days = 7

# Repeat to watch up to 16 folders for .torrent files.
# [[watch]]
# dir = "~/Torrents/incoming"      # required, outside state_dir
# download_dir = "~/Downloads"     # optional
# start_paused = true              # optional, default false
# after_add = "rename"             # "rename" (append .added) or "delete"
# [watch_options]
# interval_secs = 5                # 1 to 3600

[update]
check = true                       # release notifications (NTD_UPDATE_CHECK=0 also disables)
interval_hours = 24                # 1 to 168

[engine]                           # every field optional
listen_port = 6881
enable_portmap = true              # ask the router to forward listen_port (UPnP, NAT-PMP, PCP)
metainfo_url_allow_local = false   # allow .torrent URL downloads from private or local addresses
# network_interface = "any"        # or { interface = "wg0" } or { address = "10.8.0.2" }
announce_to_all_tiers = true
announce_to_all_trackers = false

# [engine.proxy]
# kind = "socks5"                  # "none", "socks5" or "http" (HTTP CONNECT)
# host = "127.0.0.1"
# port = 1080
# username = ""
# password = ""
# peers = true                     # which traffic uses the proxy
# trackers = true
# web_seeds = true
# force_proxy = false              # everything through the proxy; UDP, DHT, uTP and incoming connections off
```

## Top level

- `state_dir`: where the daemon keeps its torrent list, resume data and live settings. It must not be the desktop app's state directory.
- `download_dir`: default save folder. Must be absolute after `~` expansion; created if missing.
- `incomplete_dir`, `incomplete_dir_enabled`: keep unfinished downloads in a separate folder and move them to the download folder once they are complete and safely on disk. Sonarr and Radarr see a torrent as complete only after the move.

## [[watch]]

- Each `[[watch]]` table watches one folder (up to 16). A `.torrent` file is added once it is fully written, then renamed to `.added` (or deleted with `after_add = "delete"`). Duplicates are skipped and invalid files are renamed to `.invalid`.
- `[watch_options] interval_secs` sets how often the folders are scanned.

## [rpc]

- A non-loopback `bind` needs a password, or `allow_unauthenticated = true`.
- `password_file` reads the password from a file (Docker secrets, for example).
- The same address and credentials serve the web UI and the native API.

## [web]

- `allowed_dirs`: save paths sent through the web UI or Transmission RPC must be absolute paths inside one of these folders (after resolving `..` and symlinks). Empty means only `download_dir`. Include `download_dir` in an explicit list if clients use it. `["/"]` allows anything on Unix; on Windows list drive roots, for example `allowed_dirs = ['C:\', 'D:\']`.
- `secure_cookie`: mark the login cookie HTTPS-only. Set it behind a TLS proxy; over plain HTTP the login will not stick.

## [engine]

- `listen_port`: port for incoming peers (TCP and UDP).
- `enable_portmap`: router port mapping. On for native installs; the Docker image's default config turns it off because a bridge network cannot reach the router. Set it to `true` with `--network host`.
- `metainfo_url_allow_local`: adding torrents from HTTP(S) links refuses private and local network addresses unless this is `true`.
- `[engine.proxy]`: a SOCKS5 or HTTP CONNECT proxy for peer connections, HTTP(S) trackers and web seeds. UDP trackers, DHT and uTP are not proxied; `force_proxy = true` turns them off along with incoming connections. The web Settings can edit the proxy too; after the first edit there, its copy in `ntd.json` replaces this table. Proxy changes apply after a restart.
- `network_interface` (Linux and macOS): bind torrent traffic to a VPN interface (`{ interface = "wg0" }`) or an exact local IP (`{ address = "10.8.0.2" }`). Torrent traffic stops while the binding is unavailable and resumes when it returns. The web and RPC listeners keep their own bind. Not available on Windows.
- `announce_to_all_tiers` / `announce_to_all_trackers`: by default public torrents announce to one working tracker in every tier. Turn off the first to use lower tiers only as fallbacks; turn on the second to contact every tracker in each tier. Private torrents always use one tracker at a time.

Changes in the file apply on restart. Settings changed from the web UI or a Transmission client (default and incomplete download folders, normal and alternative speed limits and their weekly schedule, queue sizes, seeding goals, labels and their default folders, the proxy) are saved in `state_dir/ntd.json` and take precedence over the file on later starts.

## Validation

`ntd` refuses to start, with a clear message, when the config is invalid: for example a non-loopback bind without a password, a relative `download_dir` or `allowed_dirs` entry, an `interval_hours` outside 1–168, or a `state_dir` equal to the desktop app's.
