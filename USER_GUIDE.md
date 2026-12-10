# User guide — Playlist Ferry 2.1.0

Use the sidebar to choose output settings, then add public Spotify or YouTube links to the download queue. You can keep adding links while downloads run. Each added source keeps the format, folder, artwork, and playlist settings selected when you added it.

## Supported sources

- Public HTTPS Spotify playlist links at `open.spotify.com/playlist/...` supply track metadata; spotDL matches their audio on YouTube. Audio is not downloaded from Spotify. Automatic matches can differ from the version you intended.
- Public YouTube playlists, videos, Shorts, and Live links download their exact linked items. A `watch` link containing both `v` and `list` resolves the complete playlist.
- Private sources, account libraries, channels, search pages, and non-HTTPS links are not supported. Availability and regional/account restrictions can cause individual failures. Video output requires a YouTube source.

Each source can contain up to 1,000 items. The queue supports up to 100 source groups and 10,000 visible items. Use Clear Finished when you no longer need completed rows.

## Choose a folder and format

**Choose Folder…** selects where new sources will save media, artwork, and playlists. Changing this folder affects subsequently added links; existing queue items keep their captured destination. The folder is not remembered after relaunch.

### Audio

Leave **Download YouTube video** off for Spotify or YouTube audio.

| Audio preset | Output | Intended use |
| --- | --- | --- |
| Apple Universal | AAC/M4A, 128 kbps, stereo, 44.1 kHz | Default for iPhone, iPad, and AAC-capable iPods |
| iPhone & iPad High Quality | AAC/M4A, 256 kbps, stereo, 44.1 kHz | Larger files for modern devices |
| iPod Legacy AAC | AAC/M4A, 128 kbps, stereo, 44.1 kHz | Conservative AAC compatibility |
| Older iPod MP3 | MP3, 128 kbps, stereo, 44.1 kHz | Older and MP3-focused players |

A higher output bitrate cannot restore detail missing from the source.

**Create Apple Music playlist** writes an ordered UTF-8 `.m3u8` for each completed audio source that has successful items. Entries use absolute macOS paths. Failures leave gaps; successful repairs update that source's existing playlist in its original order. Separate groups choose unused export filenames.

**YouTube artwork** selects video thumbnails, video plus playlist artwork, or none for newly queued YouTube audio. The artwork prompt when previewing YouTube audio also updates this choice. Spotify artwork remains controlled by spotDL. Requested playlist JPEGs are limited to 5 MiB. Video downloads skip artwork and Apple Music exports.

### Video

Enable **Download YouTube video** and use a YouTube link.

| Video preset | Behavior |
| --- | --- |
| MP4 · Up to 720p | Compatible video/audio up to 720p; uses the advanced codec choice |
| MP4 · Up to 1080p | Compatible video/audio up to 1080p; uses the advanced codec choice |
| MKV · Best available | Copies the best available video and audio, including higher resolutions; playback may require VLC or another compatible player |

Under **Advanced video options**, MP4 offers:

- **H.264 · Copy source:** selects H.264 video and AAC audio and merges them without video re-encoding. This is the default for broad playback compatibility.
- **H.265 / HEVC · Convert:** downloads the compatible source first, then converts video to HEVC while copying AAC audio. It tries hardware encoding and falls back to bundled software encoding when needed. The MP4 uses the Apple-compatible `hvc1` tag.

HEVC adds encoding time and can change quality and file size. It does **not** reduce the source data downloaded, and a smaller output is not guaranteed. Failed conversion keeps the downloaded source for retry. MKV preserves source codecs instead of applying this conversion choice.

Resolution depends on the available compatible source formats. Changing a preset or codec creates a separate output and does not reuse a different preset's partial file.

## Add links while downloads run

### Add directly

1. Choose the destination and output settings.
2. Paste one or more public links into **Spotify or YouTube links**. Separate multiple links with whitespace.
3. Choose **Add to Queue**.

Accepted input clears, sources load in arrival order, and their items are scheduled automatically. Existing downloads continue. If an input is rejected immediately, it and the remaining links stay in the input for correction. An unavailable source is reported in the list and does not block later sources.

### Preview first

For a single link, choose **Preview** or press Return/Command-Return. Preview loads metadata without downloading media. Review the source and choose **Add Preview to Queue** (Command-D). Once the queue is visible, the preview appears in a collapsible section so you can inspect another source while current downloads continue.

Preview must match the current input before Add Preview to Queue is enabled. Audio artwork choices apply when that source is added. Every queued row shows its source, captured format, and destination folder; hover over the folder label to see its full path.

### Concurrent downloads

Choose 1–8 active items across all sources; the default is 3. The limit includes conversion. Lower values reduce network, CPU, memory, and temporary-space use. Raising it can help independent items finish sooner, but it does not create multiple connections for a single progressive video stream.

Pausing one item frees an active slot. A resumed item waits as **Queued to resume** if the limit is full. Paused processes retain memory; the app caps live active/paused item workers at 16 and shows a capacity notice when needed. Identical output targets are serialized so another job cannot overwrite an owner's partial files, even while that owner is paused.

## Inline progress and item controls

| State | Meaning |
| --- | --- |
| Ready | Previewed item, not yet queued |
| Queued | Waiting for an active slot |
| Queued to resume | Existing paused worker waiting for a slot |
| Downloading | Matching, transferring, merging, converting, or tagging |
| Paused | This item is suspended |
| Saved | The output file was written |
| Failed | This item failed; its row shows the reason |
| Canceled | This item was stopped and can be retried |

Rows show the current stage, a percentage when known, and an activity bar otherwise. Video transfers also show available byte counts, speed, and estimated time remaining. Video and audio streams have separate percentages; the percentage can reset when the next stream begins. Merging is indeterminate, and HEVC encoding has its own progress. ETA is an estimate for the current transfer, not the whole job. After 30 seconds without a download update, a notice explains that the source may be slow or retrying.

Right-click a queue row:

- **Pause Download / Resume Download** affects only that item, including its conversion children. Other items continue. A queued item can be paused before it starts.
- **Cancel Download** stops that item and retains already written media/partial files.
- **Retry Download** retries a failed or canceled item using its captured settings.
- **Show in Finder** reveals its current partial or saved file, or opens its destination folder when no file is available yet.

A failed row also accepts a **Direct YouTube URL** followed by **Re-download** for a manual replacement. Use a public single-video, Shorts, or Live URL, not a playlist. This retries only that item. Other queue entries continue.

## Whole-queue controls

- **Pause All** holds the queue's items and future links. An already loading metadata preview may finish, but its new items wait.
- **Resume All** schedules all paused items, including those paused individually, subject to concurrency and output-file protection. Resuming one row schedules only that row and releases the global queue hold; other paused rows remain paused.
- **Cancel All** stops active, paused, and waiting items and pending source loads.
- **Clear Finished** removes saved/canceled rows. Failures remain available for repair, and completed playlist records remain available if a failed sibling is repaired later.
- **Show Playlist / Show Artwork** reveals a source's saved export in Finder.

The queue is kept **in memory**. Keep the app open to retain queued links and paused workers. Quit, an update, or a restart stops the session; it does not persist the queue. A long pause can outlast a source connection or signed URL and require Retry Download. Retrying the same source, preset, and destination normally resumes matching partial files.

## Canceling and time limits

**Cancel Preview** stops the standalone preview. Escape cancels a loading preview first, or Cancel All when no standalone preview is loading.

Preview has a two-minute deadline. Downloads use a **15-minute inactivity timeout**, not a four-hour total cutoff. Progress can continue beyond four hours. Paused item watchdogs are suspended, and resume resets their activity clock. Completed files remain after cancellation.

## Output and Apple Music import

The destination may contain `.m4a`/`.mp3` audio, `.mp4`/`.mkv` video, `.m3u8` playlists, requested playlist JPEGs, and temporary/partial files for active or interrupted jobs. Video filenames include the source position, video ID, and preset; spotDL produces audio names from artist/title metadata.

To import audio into Music, wait for the source's playlist export, choose **File → Import** in Music, and select the `.m3u8`. Keep media files in their original locations until after import. Playlist Ferry does not add media directly to the Music library. Video output does not create an Apple Music playlist.

## Updating

Choose **Check for Updates** in the sidebar, or use the launch-time prompt. Finish or cancel your queue before updating because restart clears it. Installation requires your choice and a writable `.app` location.

The updater selects the matching architecture and checks HTTPS GitHub asset URLs, SHA-256, bundle identity, code-signature integrity, and executable architecture. It backs up the old app and restores it if final replacement validation fails. Builds remain ad hoc signed rather than Developer ID notarized; see [Quick start](QUICK_START) for first-launch approval.

For slow transfers, missing components, HEVC failures, or other errors, see [Troubleshooting](TROUBLESHOOTING).
