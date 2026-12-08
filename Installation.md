Downloads for every platform are on the [Releases page](https://github.com/attilanemeth/nerTorrent/releases).

## macOS

Requires macOS 15 (Sequoia) or later. Install with Homebrew:

```sh
brew tap attilanemeth/tap
brew trust attilanemeth/tap
brew install --cask nertorrent
```

The app is ad-hoc signed but not notarized yet, so macOS blocks the first launch. Open the app once (it is refused), then go to **System Settings → Privacy & Security**, scroll to the message about nerTorrent and click **Open Anyway**. Or clear the quarantine flag:

```sh
xattr -dr com.apple.quarantine /Applications/nerTorrent.app
```

This repeats after a `brew upgrade`. The in-app updater is the normal way to update.

## Windows

Download `nertorrent_<version>_x64-setup.exe` (or the `.msi`) from the Releases page and run it. The installer is not code-signed yet, so SmartScreen shows "Windows protected your PC" on the first run: click **More info**, then **Run anyway**. The app updates itself (Settings → check for updates).

The `nt` command-line client is in `nt_<version>_windows_x64.zip`.

## Linux desktop

- **AppImage:** download it from the Releases page, `chmod +x` it and run it. On Ubuntu 24.04 AppImages need `libfuse2t64` (`sudo apt install libfuse2t64`). AppImage installs can apply signed updates in the app.
- **.deb** from the APT repository below (amd64 and arm64).

## APT repository (Debian, Ubuntu)

The repository has the desktop app (`nertorrent`) and the daemon with the `nt` CLI (`ntd`).

```sh
sudo curl -fsSL https://attilanemeth.github.io/nerTorrent/apt/nertorrent-archive-keyring.gpg \
  -o /usr/share/keyrings/nertorrent-archive-keyring.gpg
gpg --show-keys --with-fingerprint /usr/share/keyrings/nertorrent-archive-keyring.gpg
```

Compare the printed fingerprint with the one in the release notes. Then create `/etc/apt/sources.list.d/nertorrent.sources`:

```
Types: deb
URIs: https://attilanemeth.github.io/nerTorrent/apt
Suites: stable
Components: main
Signed-By: /usr/share/keyrings/nertorrent-archive-keyring.gpg
```

```sh
sudo apt update
sudo apt install nertorrent   # desktop app
sudo apt install ntd          # daemon and the nt CLI
```

The `ntd` package does not start the service; see [ntd daemon](ntd-Daemon#debian--ubuntu-package). Set `Suites: testing` to receive eligible prereleases.

## Docker (ntd)

Images for amd64 and arm64 are at `ghcr.io/attilanemeth/ntd` (`latest` is the current stable release).

```sh
docker run -d --name ntd \
  -p 127.0.0.1:9091:9091 -p 6881:6881 -p 6881:6881/udp \
  -v ntd-config:/config -v /path/to/downloads:/downloads \
  -v /path/to/rpc_password.txt:/run/secrets/ntd_rpc_password:ro \
  ghcr.io/attilanemeth/ntd
```

Then open http://127.0.0.1:9091/. A Compose example and IPv6 setup are on the [ntd daemon](ntd-Daemon#docker) page.

## Other downloads

- A `.tar.gz` of the daemon for Linux is on the Releases page.
- To build from source, see [Building from source](Building-from-Source).
