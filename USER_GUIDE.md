# User guide

Playlist Ferry has two areas: download settings in the sidebar and the current source in the main window. Settings are applied when a download or retry begins.

## Supported sources

Playlist Ferry accepts public HTTPS links for:

- Spotify playlists at `open.spotify.com/playlist/...`.
- YouTube playlists.
- YouTube videos, Shorts, and Live links.
- YouTube `watch` links that also contain a `list` parameter. These resolve as the complete playlist, not only the selected video.

Private playlists, account libraries, local Spotify links, channels, search pages, and non-HTTPS links are not supported. A playlist can contain at most 1,000 items.

### How Spotify sources work

Spotify supplies the playlist order, title, artist, album, date, and artwork metadata. spotDL searches YouTube for matching audio. The audio does not come from Spotify, and an automatic match may not always be the version you expect.

### How YouTube sources work

Playlist Ferry downloads the exact linked video or each item in the linked playlist. It does not perform a second search. Unavailable, private, age-restricted, or region-restricted videos may fail.

## Sidebar options

### Save Location

**Choose Folder…** selects the destination for audio, artwork, and generated playlists. A destination is required before **Download** or **Re-download** is enabled.

Playlist Ferry does not currently remember this folder after relaunch. Existing playlist and artwork files receive a number when necessary; spotDL controls audio duplicate handling.

### Audio preset

| Preset | Output | Best for |
| --- | --- | --- |
| Apple Universal | AAC/M4A, 128 kbps, stereo, 44.1 kHz | Recommended default for iPhone, iPad, and AAC-capable iPods |
| iPhone & iPad High Quality | AAC/M4A, 256 kbps, stereo, 44.1 kHz | Modern devices when larger files are acceptable |
| iPod Legacy AAC | AAC/M4A, 128 kbps, stereo, 44.1 kHz | Conservative AAC compatibility |
| Older iPod MP3 | MP3, 128 kbps, stereo, 44.1 kHz | Early or MP3-focused devices and players |

Converting a lossy YouTube source to a higher bitrate does not restore missing detail. The high-quality preset makes larger files but cannot improve the source beyond its original quality.

### Concurrent downloads

Choose from 1 to 8 tracks. The default is 3.

- Lower values use less bandwidth, processing power, memory, and temporary disk space.
- Higher values may finish faster, but can increase rate limiting or contention.
- If downloads are unstable, reduce the value to 1 or 2.

### Create Apple Music playlist

When enabled, Playlist Ferry writes an ordered UTF-8 extended M3U file with the `.m3u8` extension. Each entry uses an absolute macOS path so Music can find the downloaded file during import.

Turn this off if you only want audio files. A playlist is created only when at least one track succeeds.

### Updates

**Check for Updates** contacts this repository's latest GitHub Release. A quiet check also runs when the app opens. An available update is never installed without your choice.

## Previewing a source

Paste a URL into **Spotify or YouTube URL**, then choose **Preview**. Preview loads metadata and the ordered track list without downloading audio.

Keyboard controls:

- Return in the URL field previews the link.
- Command-Return previews the link.
- Command-D starts a ready download.
- Escape cancels the active operation.

The preview must match the current URL before the app enables a full download. This prevents a changed URL from downloading a stale track list.

## YouTube artwork choices

Playlist Ferry asks about artwork before previewing a YouTube source.

- For a single video, **Include Thumbnail** embeds that video's thumbnail in the audio file.
- For a playlist, **Include Track + Playlist Artwork** embeds each video's own thumbnail and saves the playlist thumbnail as a separate JPEG.
- **Skip Artwork** leaves YouTube artwork unset.

Spotify artwork behavior is controlled by spotDL and is not changed by this prompt. A saved playlist JPEG is limited to 10 MiB and must contain valid JPEG data.

## Track states

| State | Meaning |
| --- | --- |
| Ready | The track is waiting to start. |
| Downloading | Matching, download, conversion, or tagging is active. |
| Saved | The output audio file was written. |
| Failed | That track could not be completed; the reason appears in its row. |

Failures are isolated. The queue continues unless you cancel it or the worker encounters a job-level error.

## Manual YouTube repair

The direct-link field appears only after an automatic track fails. The replacement must be one public YouTube video, Shorts, or Live URL. Playlist URLs are rejected because one failed row must map to exactly one video. A successful retry updates the existing `.m3u8` file when the app still knows its path.

## Canceling and time limits

**Cancel** stops the Python worker and its media subprocess group. Preview operations have a two-minute deadline. Download and retry operations have a four-hour deadline. These limits prevent a stalled external tool from leaving the app busy forever.

Canceling does not delete audio files that were already completed.

## Output files

Depending on the selected options and results, the destination can contain:

- `.m4a` or `.mp3` audio with supported metadata and embedded artwork.
- One `.m3u8` Apple Music playlist.
- One playlist-level artwork JPEG for an accepted YouTube playlist artwork prompt.

Filenames are derived from metadata and cleaned for macOS. The exact audio filename is produced by spotDL's configured `{artists} - {title}` pattern.

## Updating safely

The updater selects `arm64` or `x86_64` to match the running app, downloads the corresponding ZIP and checksum sidecar, and validates:

1. Both asset URLs use HTTPS on `github.com`.
2. The ZIP matches its published SHA-256 value.
3. The extracted bundle identifier is `dev.greggers.playlist-ferry`.
4. macOS accepts the bundle's code-signature integrity.
5. The executable contains the expected architecture.

The updater moves the installed app to a temporary backup before replacement. It restores that backup if final validation fails. The app must be running from a writable `.app` location.

## Known limits

- Public sources only; there is no Spotify or YouTube account login.
- Match quality depends on third-party metadata and availability.
- No interrupted-job resume yet.
- No Developer ID notarization yet.
- The destination is not persisted between launches.
- The app does not add audio directly to an Apple Music library; it creates files and an importable playlist.
