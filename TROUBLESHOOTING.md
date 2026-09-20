# Troubleshooting

Start with the exact message shown in Playlist Ferry. Error text is intentionally bounded, but it usually names the missing component or failed stage.

## The app will not open

If macOS says it cannot verify the developer, confirm that the app came from the project's [release page](https://github.com/ThatOneGuyGreggers/playlist-ferry/releases/latest). Then open **System Settings → Privacy & Security**, choose **Open Anyway** beside the Playlist Ferry message, and confirm **Open**.

If macOS reports that the app is damaged, download the ZIP again and verify its matching `.sha256` file. Do not bypass the warning for a copy from another source.

## “The app runtime is missing”

You may be running a development test bundle without its expected local environment, or the portable app was copied incompletely.

- For a release: reinstall the complete `.app` from the architecture-specific release ZIP.
- For development: finish steps 1–3 in [Build and release](BUILDING), including `macos-app/.venv` and local media tools.

## “The file ‘python’ doesn’t exist”

The app cannot execute the selected Python runtime. Release builds should contain `Contents/Resources/python/bin/python3`. Reinstall the release ZIP. Developers should recreate `macos-app/.venv` and rebuild the local test app.

## A required component is missing

Messages naming `yt_dlp`, FFmpeg, FFprobe, or Deno indicate an incomplete runtime.

- Release users should reinstall from the official ZIP.
- Source users should reinstall Python requirements and local media tools.
- Do not copy only the main executable out of the `.app`; the Resources directory is required.

## A URL is rejected

Check that the link:

- Begins with `https://`.
- Is a public Spotify playlist or supported YouTube video/playlist.
- Does not contain embedded credentials or a custom port.
- Is no longer than 2,048 characters.

For YouTube, use the normal video, Shorts, Live, or playlist URL rather than a channel, search, or Studio link.

## Preview fails or times out

- Confirm the source opens in a browser without signing in.
- Check the network connection and try again.
- A private, removed, restricted, or unusually large playlist may not resolve.
- Service-side changes can temporarily break extraction even when the URL is valid.

Preview stops after two minutes. A playlist may contain at most 1,000 items.

## A Spotify track matched the wrong audio

Spotify supplies metadata; spotDL finds audio on YouTube. Automatic matching is not guaranteed.

Let the track fail when possible, then use the revealed **Direct YouTube URL** field and **Re-download**. If an incorrect track was saved successfully, remove that output file and retry the job or use a corrected direct link after a failure.

## A YouTube thumbnail is missing

Confirm you accepted the artwork prompt before previewing. Track thumbnails are embedded in their respective audio files; playlist artwork is a separate JPEG created only for a YouTube playlist when **Include Track + Playlist Artwork** was chosen and at least one track succeeded.

Some unavailable videos do not expose usable artwork. Playlist artwork must resolve as a valid JPEG no larger than 10 MiB.

## Apple Music creates an empty playlist

Use a playlist produced by a current release. Entries should be absolute macOS paths.

Before import:

1. Confirm the audio files still exist at the paths written in the `.m3u8` file.
2. Keep the playlist and tracks in their original destination while importing.
3. In Music, choose **File → Import** and select the `.m3u8` file.

Moving files before import breaks those absolute paths. Playlist Ferry does not control how Music consolidates files after import.

## A manual retry does not update the playlist

The app updates the playlist only when the original full download created one and the same app session still knows that playlist path. The file must still exist in the selected destination and have the `.m3u8` extension.

## Downloads are slow or unstable

- Reduce concurrent downloads to 1 or 2.
- Make sure the destination has enough free space.
- Avoid network filtering that blocks Spotify, YouTube, or their media hosts.
- Retry later if a service is rate limiting requests.

One source may also be slow because media must be downloaded, converted, tagged, and written before it is marked **Saved**.

## Update problems

### “The downloaded app does not support this Mac”

Versions 2.0.1 and 2.0.2 contained an architecture-output parsing bug. Install 2.0.3 or later manually once. Later versions use corrected validation.

If the message appears in a later version, confirm that the release contains the expected `arm64` or `x86_64` ZIP and checksum sidecar.

### The update location is not writable

Move Playlist Ferry to **Applications** in your user context or another folder you can modify, reopen it from there, and try again. The updater does not request administrator credentials.

### Checksum, identity, or signature validation fails

The updater intentionally stops. Do not force installation. Download the release manually, compare its published checksum, and report the exact error if the official asset still fails.

## Reporting a useful issue

Open an issue in the [GitHub repository](https://github.com/ThatOneGuyGreggers/playlist-ferry/issues) and include:

- Playlist Ferry version.
- macOS version and Intel or Apple Silicon.
- Source type without sharing private links or credentials.
- Exact error message.
- Whether preview, full download, one-track retry, Apple Music import, or update failed.
- Steps that reproduce the problem.

Do not post authentication tokens, cookies, private playlist links, or personal filesystem paths you do not want public.
