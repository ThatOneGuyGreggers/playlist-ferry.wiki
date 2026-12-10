# Frequently asked questions

## Does Playlist Ferry download music from Spotify?

No. Spotify provides playlist and track metadata. spotDL matches those tracks to audio available from YouTube. A YouTube input downloads the exact linked video or playlist item.

## Do I need Spotify or YouTube credentials?

No account login is built into the app. It supports public sources only.

## Do I need Python, Homebrew, or FFmpeg?

Not for an official release ZIP. The app bundles its runtime and media tools. Developers running from source need the setup described in [Build and release](BUILDING).

## Which download should I choose?

Choose `arm64` for an Apple Silicon Mac and `x86_64` for an Intel Mac. See [Quick start](QUICK_START#install-playlist-ferry).

## Why is macOS asking me to approve the app?

Current releases are ad hoc signed, not Developer ID signed and notarized. macOS therefore cannot establish a verified developer identity. Download only from this repository and follow the first-launch steps in [Quick start](QUICK_START).

## Why offer 256 kbps if YouTube may be lower quality?

It is a device-oriented output option, not a promise of improved source quality. Transcoding cannot restore information that is absent from the source.

## Can one failed track stop my playlist?

Ordinarily, no. Item and source failures are isolated, and unaffected queue entries continue. A failed source can be added again; a failed or canceled item has Retry Download. Cancel All stops the queue deliberately.

## Can I choose a different YouTube match?

Yes, after a track fails. Paste one direct YouTube video into that row and choose **Re-download**.

## Does Playlist Ferry add files directly to Apple Music?

No. It creates audio files and, when enabled, an `.m3u8` playlist. Import that playlist through Music's **File → Import** command.

## Does the app collect analytics?

No telemetry or analytics service is implemented. The app contacts media services needed for the requested source and GitHub for update checks. See [Security and privacy](SECURITY_AND_PRIVACY).

## Was AI used to build the project?

Yes. AI tools contributed code, tests, documentation, diagnosis, and release work under human direction. The app itself does not contain an AI model. See the full [AI usage disclosure](AI_DISCLOSURE).

## Is downloading permitted?

That depends on the material, your rights, local law, and the applicable service terms. Playlist Ferry does not grant rights to content. Use it only for material you are authorized to save.


## Can I download video files?

Yes. YouTube sources support MP4 up to 720p/1080p, H.264 copying or H.265/HEVC conversion, and best-available MKV. Spotify sources support audio matching. HEVC conversion does not reduce network traffic and may change quality or file size.

## Can I pause one item and add more links?

Yes. Right-click a queue row for Pause Download or Resume Download. Pausing frees a slot for another waiting item. Add to Queue accepts more links while existing downloads run; each link keeps its captured format and destination. Pause All and Resume All control the whole queue.

## Does the queue survive restart?

No. It is in memory. Keep the app open to retain queued links and suspended jobs. Matching partial files normally resume when the same source, preset, and destination are queued again, but very long pauses can require a retry because source URLs expire.
