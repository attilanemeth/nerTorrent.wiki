This page covers the desktop app. For a server or NAS see [ntd daemon](ntd-Daemon); for a terminal see [Command-line client](Command-Line-Client).

## Add a torrent

- Open a `.torrent` file, paste a magnet link, or drag either onto the window. nerTorrent also handles `magnet:` links from the browser.
- Before the download starts you can choose which files to download and set their priorities. Large file lists open in pages and can be filtered.
- Downloads go to the default folder set in **Settings → General** unless you pick another one when adding.

## While it runs

- The torrent table can be filtered by state and by label.
- The detail pane has **General** (with a piece map), **Files**, **Peers**, **Trackers**, **Pieces** and **Speed** tabs. Speed shows live download and upload graphs with 1, 5 and 30 minute ranges.
- You can pause, resume, recheck, move storage, reorder the queue and remove torrents, change file priorities, and add, edit or remove trackers on an existing torrent.
- A system notification is sent when a download finishes, even with the window hidden (can be turned off in Settings).

## Create a torrent

Use **Create Torrent…** to make a v1, v2 or hybrid `.torrent` from a file or folder, with trackers, web seeds, piece size, a comment and the private flag. You can start seeding it straight away. The same is available from the terminal as `nt create`.

## Settings

Settings has these sections:

| Section | What is there |
|---|---|
| General | Default download folder, start torrents paused, download-finished notifications, appearance (light / dark), keep resume data, automatic update checks. |
| Connection | Listen port, port forwarding, peer and connection limits, encryption, uTP, DHT, PEX, trackers, local peer discovery, network interface (Linux and macOS), tracker announce policy. |
| Bandwidth | Global download and upload limits, queue sizes (active downloads, seeds, checking) and default seeding goals. |
| Advanced | Preallocation, store buffer, disk / hasher / network thread counts, resume checkpoint interval. Most of these apply after a restart. |
| Remote access | Control the app from a browser on another device. See [Remote access and web UI](Remote-Access-and-Web-UI). |

## External drives

If the drive with your downloads is unplugged, affected torrents show "Save location unavailable" and wait. When the drive comes back they verify their data and continue on their own.

## Updates

On macOS, Windows and AppImage installs the app checks GitHub Releases for signed updates and can install them. Turn off automatic checks or use **Check now** in **Settings → General**. Other Linux installs update through their package manager.
