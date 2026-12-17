This page covers the desktop app. For a server or NAS see [ntd daemon](ntd-Daemon); for a terminal see [Command-line client](Command-Line-Client).

## Add a torrent

- Open a `.torrent` file, add a magnet or HTTP(S) link, or drag or paste them onto the window. You can add many links at once with one download folder and labels for all of them. nerTorrent also handles `magnet:` links from the browser.
- If a torrent contains suspicious files (for example `movie.mkv.exe`), you are warned and the riskiest files are left unselected.
- Before the download starts you can choose which files to download and set their priorities. Large file lists open in pages and can be filtered.
- Downloads go to the default folder set in **Settings → General** unless you pick another one when adding, or a label you choose has its own default folder.

## While it runs

- The torrent table can be filtered by state and by label. Right-click the column header to show, hide or reset columns (Added, Completed, Ratio, Seeds, Queue and more); drag to reorder or resize them.
- The status bar switches between normal and alternative speed limits; the alternative limits can also follow a weekly schedule.
- In the **Files** tab you can change the priority of a whole folder, and double-click a finished file to open it.
- The detail pane has **General** (with a piece map), **Speed**, **Files**, **Trackers** and **Peers** tabs. Speed shows live download and upload graphs with 1, 5 and 30 minute ranges.
- You can pause, resume, recheck, move storage, reorder the queue and remove torrents, change file priorities, and add, edit or remove trackers on an existing torrent.
- A system notification is sent when a download finishes, even with the window hidden (can be turned off in Settings).

## Play while downloading

Right-click an audio or video file in the **Files** tab (or a torrent with one media file) and choose **Play**. It plays in an external player such as VLC, IINA or mpv, with seeking, even while the file is still downloading. The first **Play** asks for a player; change it in **Settings → Player**. The player gets a local `127.0.0.1` address that works only on this computer while the app runs. Playback is in the desktop app only.

## Create a torrent

Use **Create Torrent…** to make a v1, v2 or hybrid `.torrent` from a file or folder, with trackers, web seeds, piece size, a comment and the private flag. You can start seeding it straight away. The same is available from the terminal as `nt create`.

## Settings

Settings has these sections:

| Section | What is there |
|---|---|
| General | Default and incomplete download folders, start torrents paused, download-finished notifications, appearance (light / dark), keep resume data, automatic update checks. |
| Labels | Labels and their default download folders. |
| Connection | Listen port, port forwarding, peer and connection limits, encryption, uTP, DHT, PEX, trackers, local peer discovery, network interface (Linux and macOS), tracker announce policy. |
| Proxy | SOCKS5 or HTTP CONNECT proxy, with authentication, which traffic uses it, and force-proxy mode. Applies after a restart. |
| Bandwidth | Global download and upload limits, alternative limits and their weekly schedule, queue sizes (active downloads, seeds, checking) and default seeding goals. |
| Advanced | Preallocation, store buffer, disk / hasher / network thread counts, resume checkpoint interval. Most of these apply after a restart. |
| Player | The media player used by **Play**. |
| Watch folders | Folders where new `.torrent` files are added automatically. |
| Remote access | Control the app from a browser on another device. See [Remote access and web UI](Remote-Access-and-Web-UI). |

## External drives

If the drive with your downloads is unplugged, affected torrents show "Save location unavailable" and wait. When the drive comes back they verify their data and continue on their own.

## Updates

The Microsoft Store version is updated by the Store. On macOS, the Windows installers from GitHub and AppImage installs the app checks GitHub Releases for signed updates and can install them. Turn off automatic checks or use **Check now** in **Settings → General**. Other Linux installs update through their package manager.
