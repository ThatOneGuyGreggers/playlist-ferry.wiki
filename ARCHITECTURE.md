# Architecture

Playlist Ferry separates the native interface from the download engine. This keeps macOS UI and process management in Swift while reusing spotDL's Python download pipeline.

```mermaid
flowchart LR
    U[User] --> S[SwiftUI app]
    S -->|one JSON request on stdin| W[Python worker]
    W -->|newline-delimited JSON events on stdout| S
    W --> M[spotDL and yt-dlp]
    M --> P[Spotify metadata]
    M --> Y[YouTube media]
    W --> F[FFmpeg and FFprobe]
    W --> D[Deno JavaScript runtime]
    W --> O[Audio, M3U8, artwork]
    S --> G[GitHub Releases updater]
```

## Native app

The SwiftUI target owns:

- Source input, settings, track list, and user feedback.
- Folder selection and keyboard controls.
- Launching and canceling the worker process.
- Bounded protocol and diagnostic buffers.
- Per-operation deadlines and stale-process protection.
- GitHub release checks, download validation, replacement, rollback, and restart.

The app sends one request to one worker process. This avoids shared mutable state between jobs. Cancellation terminates the worker's process group so FFmpeg and Deno children do not remain behind.

## Worker protocol

The worker reads one UTF-8 JSON object followed by a newline. Requests use protocol `version: 1` and one action:

- `preview` loads source metadata and track rows.
- `download` processes the previewed list with bounded concurrency.
- `retry_track` replaces one failed row with a direct YouTube video.

Worker stdout is reserved for newline-delimited JSON events. Diagnostics go to stderr so third-party progress output cannot corrupt the protocol. Event types are `playlist`, `track_started`, `track_complete`, `track_failed`, `complete`, and `error`.

Important bounds include a 16 KiB request, 4 MiB event/line buffer, 1,000 tracks, 1–8 concurrent downloads, a two-minute preview deadline, and a four-hour download deadline.

## Media pipeline

For Spotify sources, spotDL resolves metadata and searches for matching YouTube audio. For YouTube sources, yt-dlp resolves the exact video entries. FFmpeg converts audio to the selected preset, FFprobe supports media inspection, and spotDL writes supported tags and artwork.

Full-download successes are collected in source order before an Apple Music playlist is written. A one-track retry atomically replaces or inserts that position in the existing playlist.

## Portable release layout

Each release app contains:

- Native `PlaylistFerry` executable.
- Python worker script.
- Standalone Python runtime and hash-locked packages.
- FFmpeg, FFprobe, and Deno executables.
- License notices, dependency lock data, tool manifest, and rebuild sources/instructions where required.

Intel and Apple Silicon releases are built and tested separately on matching GitHub-hosted macOS runners.

## Update design

The updater reads the repository's latest release metadata, compares numeric semantic versions, and selects an architecture-specific ZIP. It verifies the published SHA-256 sidecar, bundle identifier, signature integrity, and executable architecture. Replacement occurs only after validation. The previous app remains as a temporary backup until the installed replacement passes signature verification.

See [Security and privacy](SECURITY_AND_PRIVACY) for the trust limitations of ad hoc signing.
