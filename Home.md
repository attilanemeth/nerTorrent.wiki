![nerTorrent](images/nertorrent-banner.png)

**nerTorrent** is a fast, simple, cross-platform BitTorrent client for Linux, macOS and Windows. The engine is written from scratch in Rust; the desktop app is built with Tauri 2.

It comes in three forms that share the same engine:

- **Desktop app** (`nerTorrent`): torrent list with filters, labels and customizable columns, detail pane with piece map and speed graphs, add by file, magnet or HTTP(S) link, drag and drop or paste (many at once), file selection and folder priorities, play audio and video while downloading in an external player, torrent creation, tray icon, system notifications and a built-in updater (the Microsoft Store version is updated by the Store).
- **`ntd` daemon**: headless, for a NAS, server or seedbox. Serves the same interface in a browser and a Transmission-compatible RPC, so Sonarr, Radarr and Transmission remote apps work with it.
- **`nt` command-line client**: inspect, download, seed and create torrents from a terminal.

## Highlights

- BitTorrent v1, v2 and hybrid torrents, magnet links, DHT (IPv4 and IPv6), PEX, Local Service Discovery, uTP, web seeds.
- Protocol encryption (MSE/PE), UPnP / NAT-PMP / PCP port mapping, SOCKS5 and HTTP proxies, IP blocklists.
- Alternative speed limits with a weekly schedule, default download folders per label, watch folders and a separate folder for incomplete downloads.
- Warnings about suspicious files in a torrent (for example `movie.mkv.exe`); the riskiest files are left unselected.
- Binding torrent traffic to a VPN interface or local IP (Linux and macOS); traffic stops if the binding goes away.
- Torrents wait safely when an external save drive disappears and recover when it returns.
- Designed for performance: thousands of peer connections and dozens of active torrents without starving each other.

## Pages

- [Installation](Installation)
- [Getting started](Getting-Started)
- [Command-line client (nt)](Command-Line-Client)
- [ntd daemon](ntd-Daemon)
- [Remote access and web UI](Remote-Access-and-Web-UI)
- [Sonarr, Radarr and Transmission clients](Sonarr-and-Radarr)
- [Configuration reference](Configuration)
- [Supported BEPs](Supported-BEPs)
- [FAQ and troubleshooting](FAQ-and-Troubleshooting)
- [Building from source](Building-from-Source)
- [Roadmap and releases](Roadmap)

## Links

- [Website](https://nertorrent.com)
- [Releases and downloads](https://github.com/attilanemeth/nerTorrent/releases)
- [Changelog](https://github.com/attilanemeth/nerTorrent/blob/main/CHANGELOG.md)
- [Report a bug or request a feature](https://github.com/attilanemeth/nerTorrent/issues)
- [Security policy](https://github.com/attilanemeth/nerTorrent/blob/main/SECURITY.md)
- [Contributing](https://github.com/attilanemeth/nerTorrent/blob/main/CONTRIBUTING.md)

nerTorrent is dual licensed under MIT or Apache-2.0.
