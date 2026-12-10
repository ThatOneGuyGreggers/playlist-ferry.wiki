# Architecture

Playlist Ferry 2.1.0 keeps native UI, scheduling, and process control in Swift and media extraction/conversion in isolated Python workers.

```mermaid
flowchart LR
    U[User and links] --> S[SwiftUI settings and previews]
    S --> Q[DownloadQueue coordinator]
    Q --> P[Sequential source preview workers]
    P --> Q
    Q --> W1[Item worker process group]
    Q --> W2[Item worker process group]
    W1 --> M[spotDL and yt-dlp]
    W2 --> M
    M --> E[Spotify metadata and YouTube media]
    W1 --> F[FFmpeg and FFprobe]
    W2 --> F
    Q --> O[Ordered M3U8 and requested playlist artwork]
    S --> G[GitHub Releases updater]
```

## Native responsibilities

`ContentView` owns source input, settings, folder selection, previews, queue rows, and user feedback. `DownloadQueue` snapshots settings for each source, loads link metadata in arrival order, schedules independent items, manages individual/global pause and cancel, and finalizes per-source audio exports.

`WorkerManager` provides the reusable transport: one JSON request to one Python process, bounded stdout/stderr handling, terminal-event checks, stale-process protection, deadlines, and process-group lifecycle. Every item worker owns its conversion children. Pausing one worker group leaves others active. A paused item releases an active scheduling slot, while retaining a live process and its partial-file ownership.

The queue protects identical output targets from concurrent writes, including paused owners. Failures are isolated by source/item. Jobs retain UUID identity separately from upstream song/video IDs, so duplicate source links do not share UI state. Resumed items obey the global concurrency limit.

## Worker protocol

Requests use protocol `version: 1`:

- `preview` resolves a public source and returns metadata and track snapshots.
- `download_item` receives a validated Song snapshot and downloads one queued item without resolving the whole playlist again. It accepts an optional direct manual YouTube URL.
- `download` and `retry_track` retain the earlier full-source/manual-repair library interfaces.

Stdout contains newline-delimited JSON; diagnostics use stderr. Events include `playlist`, `track_started`, `track_progress`, `track_complete`, `track_failed`, `complete`, and `error`. Progress carries the stage, optional fractional completion, byte/speed/ETA estimates, and current file path. Same-stage updates are throttled per item; event emission is synchronized across threads.

Bounds include a 16 KiB request, 4 MiB event/line, 1,000 items per source, 100 source groups, 10,000 visible queue rows, 1–8 active item workers, and 16 live active/paused item workers. Preview has a two-minute deadline. Item downloads have a 15-minute inactivity watchdog; activity renews it, and pause suspends it.

## Media and exports

Spotify supplies metadata and spotDL matches YouTube audio. YouTube links resolve exact media. Audio uses the existing AAC/MP3 presets and supported metadata/artwork. Video supports compatible H.264/AAC MP4 or best-available MKV. Optional HEVC MP4 conversion tries VideoToolbox and then bundled Kvazaar, copies audio, verifies output, and atomically replaces the retained source. Deno supports yt-dlp's JavaScript extraction.

The native coordinator collects successful audio item paths in source order, writes an absolute-path UTF-8 M3U8 when the group finishes, and updates the same file after repairs. Completed records survive Clear Finished while a failed sibling still needs repair. Requested playlist artwork is fetched with HTTPS, a bounded size, and JPEG validation. Existing export names are preserved by choosing an unused filename for each new source group.

## Session and pause model

Individual pause/resume sends `SIGSTOP`/`SIGCONT` to that worker group, including FFmpeg. Global pause holds current/waiting items and future additions; Resume All schedules paused items subject to slot/file ownership constraints. Cancel and application termination continue suspended groups before terminating them. The queue is in memory, not persisted across restart. Matching partial files normally resume on retry, but an expired source URL can require fresh extraction.

## Portable release layout

Each app contains the native executable, worker, standalone Python and hash-locked packages, FFmpeg/FFprobe/Deno, licenses, tool metadata, and retained media-tool source archives and rebuild instructions. CMake builds the software HEVC library and isolated pkgconf supports build-time discovery. Native Intel and Apple Silicon release checks run on matching GitHub-hosted macOS runners.

## Updates

The updater reads latest-release metadata, compares semantic versions, selects the matching architecture ZIP, and verifies HTTPS URLs, SHA-256, bundle identity, signature integrity, and executable architecture. The previous app is backed up and restored if replacement validation fails. Finish or cancel the queue before installing; restart clears the in-memory session. See [Security and privacy](SECURITY_AND_PRIVACY) for ad hoc signing limitations.
