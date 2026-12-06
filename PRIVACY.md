# Privacy policy: Smoogi's Music Player for Windows

Last updated: 6 December 2026

**In short:** the program has no accounts, no analytics, no crash reporting, no advertising and no trackers, and the developer receives nothing from it. Playing music and managing your library work fully offline. The program uses the internet only for features you start yourself, and then it sends only what is listed below.

## What the program stores, and where

Everything the program learns or you create is stored on your PC, in `%APPDATA%\io.github.smoogi\Smoogi Music Player`: the list of your songs and what it read from them (titles, artists, albums, covers, lengths), your playlists, favorites, play history and counts, your edits to song details, covers, lyrics you added, your settings, and the keys you pasted for optional sources. The Online page keeps its history, saved lists and waiting downloads there too. The window's size and place are kept in the current user's registry (`HKEY_CURRENT_USER\Software\Smoogi`).

The program files are in `%LOCALAPPDATA%\Programs\Smoogi's Music Player`. Nothing the program learns is stored there.

Your music files are only read, with one exception: if you choose to delete a song, the program asks you first. Edits to song details are kept in the program's own storage; they are not written into your audio files. It scans only the folders you choose.

## What stays when you remove the program

Removing it (Windows Settings > Apps) deletes the program files, the Start Menu shortcut and the list entry. It keeps your data in `%APPDATA%\io.github.smoogi`, so that a later install finds your library again; delete that folder yourself if you want it gone. It does not touch your music files, backup files you saved, exported playlists, or songs you downloaded with the Online page.

## When the program uses the internet

Only when you start it: by pressing a button, or by starting a batch lookup. The one exception is the optional **Check once a day** in Settings > App updates, which is off until you switch it on. Nothing is sent at start-up, and the program makes no requests while it is closed.

| What you start | Where the request goes | What is sent |
|---|---|---|
| Search online / Batch lookup | musicbrainz.org, and coverartarchive.org for covers (which may forward the picture request to archive.org) | the title, artist and album of the song(s) you look up; for covers, the id of the matched release |
| Ask other sources, or Test, on a source you switched on | query.wikidata.org, ws.audioscrobbler.com (Last.fm), api.discogs.com (Discogs), www.theaudiodb.com (TheAudioDB) | the artist and title of the song (for Wikidata, the MusicBrainz ids of the match); for Last.fm and Discogs the key you pasted, and for TheAudioDB your key if you pasted one, otherwise its public test key |
| Find lyrics online (Misc), after you switched it on, then Search | lrclib.net | the title and artist of the song as shown on that page, the album if you typed one, and the program's name and version |
| Check for updates, or Check once a day if you switched it on (at most once every 24 hours, only while the program is open) | api.github.com | a request for the newest release of this page; nothing about you |
| Install and restart (Settings > App updates) | github.com (the release's files) | a request for the setup file and its checksum; nothing about you |
| The Online page, after you turned it on in Settings and pasted a link | the site the link points to, and the sites it uses for sound and pictures, through yt-dlp, a program you supply yourself, and through the program's own player | the link you pasted and what any web page request carries |
| Support the program, Privacy policy | ko-fi.com or github.com, in your browser | nothing from the program: it only opens the page, and that site's own policy applies there |

Like any web request, these reach the service together with technical information such as your IP address and the program's name in the request header, and the service may log them under its own privacy policy. The program does not collect or store those addresses, and the developer does not receive or see these requests.

Keys you paste for Last.fm, Discogs or TheAudioDB are stored as plain text in the program's storage in your user folder. They are not included in Backup & Restore files.

## Backups

**Backup & Restore** writes a file where you choose. The file is yours and the program does not upload it anywhere. It holds your playlists, favorites, play history, edits and settings, and cover pictures if you include them; it does not hold your music files or your pasted keys.

## Children

The program has no accounts, no social features and collects no data, so it collects no data from children either.

## Changes and contact

If this changes, the new text is published here with a new date. Questions or problems: open an issue at https://github.com/Smoogi/smoogi-music-player-windows/issues (the Issues tab of this page). Please do not post personal information or keys there.
