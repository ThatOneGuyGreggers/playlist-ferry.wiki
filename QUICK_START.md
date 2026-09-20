# Quick start

This guide takes you from a downloaded ZIP to an Apple Music playlist. For explanations of every control, see the [user guide](USER_GUIDE).

## Before you begin

You need:

- A Mac running macOS 13 or later.
- A public Spotify playlist, public YouTube playlist, or public YouTube video link.
- Enough free space for downloaded audio and temporary conversion files.
- Permission to save the material you choose.

## Install Playlist Ferry

1. Open the [latest release](https://github.com/ThatOneGuyGreggers/playlist-ferry/releases/latest).
2. Download the ZIP for your Mac:
   - `arm64` for Apple Silicon Macs with an M-series chip.
   - `x86_64` for Intel Macs.
3. Open the ZIP and move **Playlist Ferry.app** to **Applications** or another folder you can write to.
4. Open the app.

To identify your Mac, choose **Apple menu → About This Mac**. A Mac whose chip is named Apple M1, M2, M3, M4, or later uses `arm64`. A Mac whose processor is identified as Intel uses `x86_64`.

Playlist Ferry is currently ad hoc signed and not notarized. If macOS blocks the first launch, open **System Settings → Privacy & Security**, find the Playlist Ferry message, choose **Open Anyway**, and confirm **Open**. Only approve a copy downloaded from this project's release page.

## Download a playlist or video

1. Choose **Choose Folder…** and select where the audio should be saved.
2. Select an audio preset. **Apple Universal** is the safest default.
3. Leave **Concurrent downloads** at 3 for the first run.
4. Leave **Create Apple Music playlist** on if you want an `.m3u8` file.
5. Paste a supported Spotify or YouTube URL.
6. Choose **Preview**.
7. For YouTube, choose whether to include artwork when prompted.
8. Review the track list, then choose **Download**.

The app shows progress for each track. One failed track does not stop the remaining tracks.

## Repair a failed match

When a track fails, its row reveals a **Direct YouTube URL** field.

1. Find the exact public YouTube video you want.
2. Paste its video, Shorts, or Live URL into the failed row.
3. Choose **Re-download**.

Only that track is processed again. If the original download created an Apple Music playlist, a successful repair updates the same playlist file in source order.

## Import into Apple Music

1. Wait for Playlist Ferry to report that the download is finished.
2. Open the Music app on the same Mac.
3. Choose **File → Import**.
4. Select the generated `.m3u8` file in your destination folder.

The playlist entries use absolute paths. Keep the audio files where they were created until after importing. Apple documents file import in [Import music from a computer](https://support.apple.com/guide/music/import-items-already-on-your-computer-mus3081/mac).

## Check for updates

Playlist Ferry checks GitHub Releases when it opens. You can also choose **Check for Updates** in the sidebar. If a newer compatible release is available, choose **Download and Install**. The app verifies the checksum, bundle identity, code-signature integrity, and executable architecture before replacing itself.

If anything goes wrong, start with [Troubleshooting](TROUBLESHOOTING).
