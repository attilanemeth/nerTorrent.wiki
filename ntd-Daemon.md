`ntd` is the headless nerTorrent daemon for a NAS, server or seedbox. It serves the same interface as the desktop app in a browser and a Transmission-compatible RPC for Sonarr, Radarr and Transmission remote apps. The `nt` CLI ships with it.

## Run

```sh
ntd --print-default-config > ntd.toml   # commented template
ntd --config ntd.toml
```

Without `--config` it reads `$XDG_CONFIG_HOME/ntd/ntd.toml` (Linux), `~/Library/Application Support/ntd/ntd.toml` (macOS) or `%APPDATA%\ntd\ntd.toml` (Windows). A missing default file means the defaults. Stop it with Ctrl-C or SIGTERM: in-flight requests finish, then the engine saves its resume data. Log level: `--log-level info` (or `RUST_LOG`).

Then open http://127.0.0.1:9091/. See [Remote access and web UI](Remote-Access-and-Web-UI) to reach it from other devices, and [Configuration](Configuration) for every setting.

## Debian / Ubuntu package

Install from the [APT repository](Installation#apt-repository-debian-ubuntu) with `sudo apt install ntd`. The package installs `ntd` and `nt` but does not start the service:

```sh
sudoedit /etc/ntd/ntd.toml            # optional
sudo systemctl enable --now ntd
sudo journalctl -u ntd -f             # follow the logs
```

The stock config listens on `127.0.0.1:9091`, keeps state in `/var/lib/ntd` and downloads in `/var/lib/ntd/downloads`.

### Additional download directories

1. Give `ntd` write access through the directory's group. If `/srv/media/downloads` belongs to the `media` group: `sudo usermod -aG media ntd`. The group must be able to traverse the parent directories and write to the download directory.
2. Run `sudo systemctl edit ntd` and add:

   ```ini
   [Service]
   ReadWritePaths=/srv/media/downloads
   ```

3. In `/etc/ntd/ntd.toml`, under `[web]`, set `allowed_dirs = ["/var/lib/ntd/downloads", "/srv/media/downloads"]`, then `sudo systemctl restart ntd`.

### Removal

`sudo apt remove ntd` keeps the config and the service account; `sudo apt purge ntd` removes both. Neither deletes `/var/lib/ntd` (including downloads) or extra download directories.

## Docker

Images for amd64 and arm64: `ghcr.io/attilanemeth/ntd` (`latest` for the current stable release, or an exact version tag). Docker Compose with a password file (readable by UID 1000 in the container):

```yaml
services:
  ntd:
    image: ghcr.io/attilanemeth/ntd:latest
    restart: unless-stopped
    ports:
      - "127.0.0.1:9091:9091"
      - "6881:6881/tcp"
      - "6881:6881/udp"
    volumes:
      - config:/config
      - downloads:/downloads
    secrets:
      - ntd_rpc_password

secrets:
  ntd_rpc_password:
    file: ./ntd_rpc_password.txt

volumes:
  config:
  downloads:
```

Run `docker compose up -d` and open http://127.0.0.1:9091/. The generated config uses an empty user name and the mounted password, listens on `0.0.0.0:9091` inside the container, keeps state in `/config/state` and saves downloads to `/downloads`. Port 6881 (TCP and UDP) is for incoming peers. Host bind mounts must be writable by UID and GID 1000.

- `NTD_RPC_PASSWORD` can be used instead of a secret file on first start. An existing `/config/ntd.toml` is used as is.
- `NTD_UPDATE_CHECK=0` turns off release notifications.
- **IPv6:** Docker's default bridge network is IPv4-only, and many public swarms are mostly reachable over IPv6, so downloads can stall. Give the container IPv6, for example `docker network create --ipv6 --subnet fd42:7171:7171::/64 ntd-net` and `docker run --network ntd-net ...`, or use `--network host` on a host with IPv6.
- Thread counts and memory buffers follow the container's CPU and memory limits (`--cpus`, `--memory`).

## Release notifications

`ntd` checks the public GitHub releases a few minutes after start and then every 24 hours, and announces a new version in the log and in the web UI. Installing it is a manual step. Turn it off with `check = false` under `[update]` or `NTD_UPDATE_CHECK=0`.
