# Smoogi's Music Player for Windows

A music player for Windows that works fully offline. It plays the music files on your PC, from the folders you choose, and keeps everything it learns about them on your PC: no account, no cloud, no ads, no tracking.

[**Download the latest setup**](https://github.com/Smoogi/smoogi-music-player-windows/releases/latest) (`smoogi-music-player-windows-setup.exe`; the `.sha256` file is only a checksum, you do not run it).

## Highlights

- **Plays your files:** gapless playback, equalizer, fades, a sleep timer, and lyrics from `.lrc` files.
- **Smart Shuffle:** favorites, new songs, forgotten songs and a cooldown, each adjustable.
- **Queue tabs, playlists and smart playlists** that fill themselves from rules; M3U import and export.
- **Your folders only:** the app scans only what you choose; fast search, also in Japanese.
- **Edit details and covers** without touching your files; optional online lookup for single songs or 100 at a time; give a genre to a whole band at once.
- **Statistics** on how your library divides over genres, artists and albums.
- **Four looks:** Material, Cyberpunk, Frutiger Aero and PC-94, with your own wallpaper.
- **Online page** (off until you turn it on): paste a link, play only its sound or download it, with your own copy of yt-dlp. For personal use.
- **Backup and restore** of playlists, favorites, play counts and edits.

## Install and update

1. Download `smoogi-music-player-windows-setup.exe` from the newest release and open it. It installs for your user only (no administrator rights) and starts the program.
2. Windows may say "Windows protected your PC", because the setup is not signed. Choose **More info**, then **Run anyway**, if you trust where you got it.
3. Choose your music folder(s).

Needs 64-bit Windows 10 or newer.

**Updating:** in the program, **Settings > App updates > Check for updates**; when there is a newer version, **Install and restart** downloads the setup, checks it against its checksum and installs it. Or download the newer setup yourself and open it. Your library, playlists and settings are kept; they are not in the install folder. Save a profile first (Settings > Backup & Restore) to be safe.

**Removing:** Windows Settings > Apps > Smoogi's Music Player. Your library and settings stay in `%APPDATA%\io.github.smoogi` until you delete that folder.

## Privacy

- No account, no analytics, no ads, no trackers. The program looks nothing up on its own.
- The internet is used only for things you start: an online lookup, a lyrics search, checking for updates (and the optional once-a-day check, off by default), and the Online page.
- Your music files are only read.

Full details in the **[privacy policy](PRIVACY.md)**, also in the program under Settings > About.

## Problems and ideas

Open an issue on this page (the Issues tab) with what you did, what you expected and what happened, and the version under Settings > App updates. Song titles are not needed.
