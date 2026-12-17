nerTorrent implements these [BitTorrent Enhancement Proposals](https://www.bittorrent.org/beps/bep_0000.html). The full table, with notes and the crate that implements each, is in [docs/BEPS.md](https://github.com/attilanemeth/nerTorrent/blob/main/docs/BEPS.md).

## Supported

| BEP | Name |
|----:|------|
| 3 | The BitTorrent Protocol |
| 5 | DHT Protocol |
| 6 | Fast Extension |
| 7 | IPv6 Tracker Extension |
| 9 | Metadata exchange (magnet links) |
| 10 | Extension Protocol |
| 11 | Peer Exchange (PEX) |
| 12 | Multitracker Metadata Extension |
| 14 | Local Service Discovery |
| 15 | UDP Tracker Protocol |
| 19 | WebSeed (GetRight style) |
| 20 | Peer ID Conventions |
| 21 | Partial Seeds |
| 23 | Compact Peer Lists |
| 27 | Private Torrents |
| 29 | uTorrent Transport Protocol (uTP) |
| 32 | IPv6 Extension for DHT |
| 41 | UDP Tracker Protocol Extensions |
| 42 | DHT Security Extension |
| 43 | Read-only DHT Nodes |
| 48 | Tracker Scrape |
| 52 | BitTorrent v2 (v1, v2 and hybrid torrents) |
| 53 | Magnet: select specific file indices |
| 54 | `lt_donthave` |
| 55 | Holepunch |

**Partly supported:** 17 (HTTP seeding), 33 (DHT scrapes), 40 (canonical peer priority), 44 (arbitrary DHT data), 46 (updating torrents via DHT), 47 (padding files and attributes: pad files and symlinks yes, executable/hidden attributes not applied), 51 (DHT infohash indexing).

**Not supported:** 8, 16 (superseeding), 24, 30, 35, 38, 39, 49.

## Related protocols

- Message Stream Encryption / Protocol Encryption (MSE/PE), with plaintext fallback.
- Port mapping: UPnP IGD, NAT-PMP and PCP.
- Proxies: SOCKS5 and HTTP CONNECT for TCP peer connections, HTTP(S) trackers and web seeds. UDP trackers, DHT and uTP are not proxied: they connect directly unless force-proxy mode is on, which turns them off.
