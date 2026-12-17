`nt` is the command-line client. It ships with the `ntd` Debian package and the Docker image, as a zip on Windows, and in the Linux CLI archive on the Releases page. Run `nt --help` or `nt <command> --help` for every option.

## Commands

| Command | What it does |
|---|---|
| `nt info <torrent>` | Print what a `.torrent` file or magnet link contains. |
| `nt download <torrent>` | Download a `.torrent` file or magnet link. |
| `nt create <path>` | Create a `.torrent` from a file or folder. |
| `nt verify <torrent> -o DIR` | Check the files in `DIR` against a `.torrent` and report how many pieces are good. |

The global option `--workers N` sets the engine's worker threads (default: a quarter of the cores, 4 to 16).

## Download

```sh
nt download ubuntu.iso.torrent -o ~/Downloads
nt download 'magnet:?xt=urn:btih:...' -o ~/Downloads --seed
```

Useful options:

- `-o, --output DIR`: where to save (default: current directory).
- `--seed`: keep seeding after the download finishes, until Ctrl-C.
- `--port N` or `--listen ADDR`: incoming connections (default port 6881).
- `--max-down-kib N`, `--max-up-kib N`: global speed limits in KiB/s.
- `--max-peers N`: maximum peer connections (default 100).
- `--encryption enabled|required|disabled`: protocol encryption (MSE/PE).
- `--utp enabled|prefer|disabled`: uTP transport.
- `--ip-filter FILE`: IP blocklist (eMule .dat, PeerGuardian or CIDR lines).
- `--no-dht`, `--no-lsd`, `--no-trackers`, `--no-webseed`, `--no-portmap`: turn off a peer source or port mapping.
- `--peer ADDR`: connect to a specific peer (repeatable).
- `--save-torrent PATH`: with a magnet link, write the fetched metadata as a `.torrent` file.
- If the save folder becomes unavailable (an external drive or network share goes away), `nt download` waits and continues when it comes back.
- Torrents with suspicious files (for example `movie.mkv.exe`) print a warning.
- `--state-dir PATH` / `--no-state`: where resume data and the DHT table are kept between runs. With state kept, a stopped or killed download continues without a full recheck.

## Create

```sh
nt create ./my-folder --tracker udp://tracker.example:1337/announce -o my-folder.torrent
```

- Hybrid v1 + v2 is the default; use `--v1` or `--v2` for one format only.
- `--tracker URL` (repeatable, each is its own tier), `--web-seed URL` (repeatable), `--piece-size 4MiB`, `--private`, `--comment TEXT`.
- There is an option to omit the creation date so the same input always produces the same file; see `nt create --help`.
