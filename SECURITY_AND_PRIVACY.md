# Security and privacy

This page explains what Playlist Ferry accesses, what it stores, and where its current trust model has limits.

## Data the app handles

Playlist Ferry processes:

- The public Spotify or YouTube URL you enter.
- Public metadata returned for that source.
- Your chosen destination path.
- A manual YouTube replacement URL when you provide one.
- Downloaded media, tags, artwork, and playlist files.

The app has no account login, telemetry SDK, advertising SDK, or analytics endpoint. It does not ask for Spotify cookies, YouTube cookies, passwords, or API tokens.

## Network connections

The worker contacts Spotify- and YouTube-related services through spotDL and yt-dlp to resolve metadata and media. Exact downstream hosts can change as those projects and services evolve. The updater contacts GitHub's API and release downloads for this repository.

Development and release-building scripts also download pinned runtimes and source archives. Those build-time downloads do not occur during normal use of a portable release.

## Files and temporary data

Output is written to the folder you choose. The updater uses a uniquely named temporary directory for downloads and extraction. During installation it creates a uniquely named backup beside the installed app, restores it on replacement failure, and removes it after a successful restart handoff.

Playlist Ferry does not currently persist a job history or destination bookmark. Completed media remains in the destination after cancellation.

## Input and resource limits

The app validates HTTPS source hosts and source shapes, rejects credentials and custom ports, limits URLs and requests, bounds worker output, caps sources at 1,000 items, bounds the queue at 100 source groups and 10,000 visible items, and restricts active concurrency to 1–8. At most 16 item workers may remain active/paused. Identical output targets are serialized, including paused file owners. These controls reduce accidental resource exhaustion and malformed-input risk; they are not a substitute for operating-system isolation.

## Release verification

Release packaging audits native architectures, external library paths, escaping symlinks, minimum macOS versions, nested code signatures, extracted ZIP integrity, bundled Python imports, worker behavior, item/queue lifecycle, and audio/video presets.

The in-app updater verifies SHA-256, bundle identity, signature integrity, and architecture before replacement. The checksum and ZIP are published through the same GitHub release account, so this protects well against corruption and mismatched files but is not an independent signature authority.

## Ad hoc signing limitation

Current releases are ad hoc signed and not notarized. Ad hoc signing lets macOS detect changes to the signed bundle, but it does not prove a Developer ID identity and does not carry an Apple notarization ticket. This is why macOS may require manual approval on first launch.

The packaging code supports Developer ID signing and notarization parameters, but that distribution path has not been completed with project credentials. Apple's primary reference is [Notarizing macOS software before distribution](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution).

## Responsible use

Playlist Ferry is a tool, not a content license. Users are responsible for copyright, contractual terms, and local law. The app does not bypass private-source authentication or digital-rights controls.

## Reporting a security concern

Avoid publishing credentials, private URLs, or sensitive paths in a public issue. Use the repository owner's available private contact channel for a vulnerability that would put users at immediate risk; otherwise open a narrowly described [GitHub issue](https://github.com/ThatOneGuyGreggers/playlist-ferry/issues) without exploit secrets.
