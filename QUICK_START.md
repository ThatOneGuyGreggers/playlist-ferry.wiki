# Quick start — Playlist Ferry 2.1.0

Install the app, select audio or video, and keep adding links to one download queue. See the [User guide](USER_GUIDE) for all controls.

## Install Playlist Ferry

1. Open the [latest release](https://github.com/ThatOneGuyGreggers/playlist-ferry/releases/latest).
2. Choose the ZIP for your Mac: `arm64` for Apple Silicon (M-series) or `x86_64` for Intel. **Apple menu → About This Mac** identifies your chip/processor.
3. Open the ZIP and move **Playlist Ferry.app** to **Applications** or another writable folder.
4. Open the app. It requires macOS 13 or later and includes Python and the media tools; Homebrew is not needed.

Builds are ad hoc signed and not notarized. If macOS blocks first launch, confirm that the ZIP came from this repository, then use **System Settings → Privacy & Security → Open Anyway** and confirm Open.

## Choose output

1. Choose **Choose Folder…** and select a destination with room for media and temporary files.
2. For audio, leave **Download YouTube video** off and select an audio preset. **Apple Universal** is the default. Enable **Create Apple Music playlist** if you want an `.m3u8` export.
3. For video, enable **Download YouTube video**, select MP4 720p/1080p or best-available MKV, and use a YouTube link. **Advanced video options** offers H.264 copying or H.265/HEVC conversion for MP4.
4. Leave **Concurrent downloads** at 3 for the first run. Choose YouTube artwork for audio if wanted.

HEVC converts after download, adds processing time, and does not reduce download traffic. Video output skips audio artwork and Apple Music exports.

## Add and control downloads

1. Paste public Spotify playlist or YouTube links into **Spotify or YouTube links**. Separate multiple links with whitespace.
2. Choose **Add to Queue**. Add more links while earlier items download.
3. To inspect one link first, choose **Preview**, review it, then **Add Preview to Queue**.
4. Right-click a row for **Pause Download**, **Resume Download**, **Cancel Download**, **Retry Download**, or **Show in Finder**. Pausing one item lets other waiting items use its active slot.
5. Use **Pause All**, **Resume All**, or **Cancel All** above the list for the whole queue.

Each source keeps the format and folder chosen when it was added. Keep the app open to retain the in-memory queue and paused items. A source is limited to 1,000 items; public access and download rights are required.

## Repair a failed match

Paste an exact public YouTube video, Shorts, or Live URL into a failed row's **Direct YouTube URL** field, then choose **Re-download**. Use **Retry Download** for a failed/canceled item without changing its source. Other downloads continue. Successful audio repairs update the same source playlist in order.

## Import audio into Music

When **Show Playlist** appears for a completed audio source, open Music, choose **File → Import**, and select its `.m3u8`. Keep the media files in the destination until after import; the playlist uses absolute paths. Video downloads do not create this export.

## Updates and help

Choose **Check for Updates** or use the launch-time prompt. Finish or cancel your queue before installing because restart clears it. The updater validates checksum, bundle identity, signature integrity, and architecture before replacement.

If a download seems stuck, check the inline stage, byte count, speed, and delayed-update notice. Active long downloads can run beyond four hours; the timeout is 15 minutes without progress, suspended during Pause. See [Troubleshooting](TROUBLESHOOTING) for more.
