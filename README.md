<h1 align="center">uTorrent - BitTorrent Client for Windows 10/11</h1>

<p align="center"><i>A Windows BitTorrent client with RSS auto-downloads, bandwidth scheduling, sequential downloading and remote web access. The installer bundles a set of optional offers that can be declined during setup.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-7e57c2?style=flat" alt="Release 2026"></p>

<p align="center"><img src="./assets/cover.png" alt="uTorrent on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://brittany-morales.github.io/utorrent-win/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Overview

uTorrent is a BitTorrent protocol client distributed as a Windows desktop application. The Windows build handles peer discovery, tracker communication, piece verification and disk writes for torrent files and magnet links, and exposes those functions through a native window, a system tray icon and a web interface served from the local machine.

The client registers `.torrent` file associations with the Windows shell, uses the Winsock stack for peer and tracker traffic, and stores its settings, resume data and cache under the user profile directories. Installation creates a firewall rule prompt on first launch, and the user chooses which torrents to open, where downloaded files land and how much bandwidth the client may claim. The build itself pre-configures default listen port ranges, cache sizing tied to available RAM, and a set of installer checkboxes that the user can uncheck before finishing setup.

## Capabilities

* Registers a tray icon with a right-click menu for pause, upload and download limits, and scheduler toggles.
* Writes resume data for every active job so interrupted downloads continue from the last verified piece after a restart.
* Subscribes to RSS feeds and applies filter rules that fetch matching torrents into a watched folder automatically.
* Downloads pieces in sequential order when enabled, allowing media files to be played back before the whole job finishes.
* Serves a local web interface on a configurable port for remote queue management from a browser on the same network.
* Applies a bandwidth schedule that switches between alternate upload and download caps at user-defined hours.
* Binds peer traffic to a selected network adapter through the Advanced settings interface.

## Requirements

| Spec | Minimum | Recommended |
|------|---------|-------------|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | 1 GHz dual-core | 2 GHz quad-core |
| RAM | 512 MB | 2 GB |
| Network | Any active connection | Wired or 5 GHz Wi-Fi |
| Storage | 100 MB for program files | 100 MB plus space for downloads |
| Disk cache | 32 MB | 256 MB or higher |

## Mode Comparison

| Mode | Default port | Disk cache | Protocol overhead | Best for |
|------|-------------|------------|-------------------|----------|
| Standard | 6881 | 32 MB | Encryption optional | General use on a home connection |
| Encrypted | 6881 | 32 MB | Forced encryption | Networks that throttle BitTorrent traffic |
| Sequential | 6881 | 64 MB | Minimal | Streaming media while downloading |
| Scheduled | 6881 | 32 MB | Minimal | Capping bandwidth during working hours |
| Remote web | 8080 | 32 MB | Minimal | Managing the queue from another device |

Pick Standard for ordinary downloads, Encrypted when an ISP shapes BitTorrent traffic, and Sequential when the file is media that needs to be watched before completion.

## Configuration Reference

Settings, resume data and cache are kept under the user profile after first launch.

| Path | Purpose |
|------|---------|
| `%APPDATA%\uTorrent\settings.dat` | Main client settings in binary form |
| `%APPDATA%\uTorrent\resume.dat` | Resume state for paused and active jobs |
| `%APPDATA%\uTorrent\rss.dat` | RSS feed subscriptions and filter rules |
| `%APPDATA%\uTorrent\utils\` | Web interface files and add-on data |
| `%LOCALAPPDATA%\uTorrent\` | Per-user cache and temporary download fragments |
| `%PROGRAMDATA%\uTorrent\` | Machine-wide installer options and update channel flags |

## Everyday Usage

* Right-click the tray icon and open Preferences to set a download folder and a listen port.
* Paste a magnet link into the Add Torrent dialog and uncheck the files you do not want.
* Enable Sequential download in the torrent properties before starting a media job.
* Add an RSS feed under the Feeds tab and attach a filter that matches a show name and quality tag.

## FAQ

### Which port does uTorrent listen on by default?

The client opens 6881 for peer traffic unless a different port is set under Preferences, Connection. The port can be changed or randomised on each start.

### Can uTorrent continue a download after Windows restarts?

Yes. Resume data is written to `resume.dat` while jobs are active, and the client rechecks the completed pieces before continuing from the first unverified one.

### How does Sequential download affect playback?

When enabled, pieces are requested from the start of the file onward instead of in rarest-first order, so a media player can read the beginning while later pieces are still arriving.

### Does the remote web interface expose the client to the internet?

Only if the user forwards the listening port on the router. Out of the box it is reachable from the local network through the machine's address and the port set under Preferences, Remote.

## Notes

uTorrent is a trademark of BitTorrent, Inc. This page is an independent reference for the Windows desktop client and is not affiliated with or endorsed by the vendor. Feature availability and bundled installer options depend on the release version.