# Map Collector

A free Windows app for your osu!(stable) beatmap collections.

> **Unofficial fan project.** Not affiliated with or endorsed by osu! or ppy Pty Ltd.

## Features

- **Browse** your maps and collections, with backgrounds, details and a song player.
- **Organize**: create, edit, merge and export collections, and save them back to the game.
- **Download missing maps** from a collection into your Songs folder, with no osu! login.
- **Back up** your collections and local scores, and restore them on another computer.
- **Updates**: the app tells you when a new version is out.

## Install

1. Open [Releases](https://github.com/fentary/MapCollector/releases) and download `MapCollectorSetup.exe` from the newest one.
2. Run it. It adds Map Collector to the Start menu and, if you want, to the desktop. No administrator needed.
3. To remove it, use **Installed apps** in Windows Settings. Your settings and backups in `%LOCALAPPDATA%\MapCollector` are kept.

Needs Windows 10 or 11 (64-bit) with the Microsoft Edge WebView2 Runtime.
The app is not code signed, so Windows SmartScreen may warn you the first time.

## Your files

- Your osu! files are only changed when you press **Save to osu!** or **Restore**, and a copy is kept first.
- Settings are stored in `%LOCALAPPDATA%\MapCollector`.
- The app connects to the internet to check GitHub for updates and, when you ask, to the download mirrors.
  Searching for missing maps sends them their checksums or set numbers.

## Download mirrors

Thanks to the teams behind these community mirrors, who run them independently of this project:
hinai (mirror.hinamizawa.ai), osu.direct, Mino (catboy.best), Nekoha, NeriNyan and Sayobot.

## Build

Releases are built from this source by GitHub Actions (`.github/workflows/release.yml`).
To build on Linux with Mono, put the three WebView2 libraries in `lib/` and run `sh build.sh`.

## License

Copyright (C) 2026 fentary. Map Collector is free software under the [GNU GPL v3.0](LICENSE), with no warranty.
Third-party components keep their own licenses (see `THIRD-PARTY.txt`).

Vibe coded by fentary. Built for our lovely osu! community.
