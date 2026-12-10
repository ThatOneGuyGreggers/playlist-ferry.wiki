# Playlist Ferry knowledge base

Playlist Ferry is a macOS app for queuing public Spotify playlists and YouTube links for audio or video downloads. It includes per-item pause/resume, inline progress, H.264 and H.265 video options, Finder actions, and ordered audio playlists that Music can import.

The source code and issue tracker live in the [Playlist Ferry repository](https://github.com/ThatOneGuyGreggers/playlist-ferry).

If you are here to use the app, start with the [quick start](QUICK_START). The [user guide](USER_GUIDE) explains every control and the [troubleshooting guide](TROUBLESHOOTING) covers common errors.

## Start here

| I want to… | Read… |
| --- | --- |
| Install the app and download my first playlist | [Quick start](QUICK_START) |
| Understand every option and workflow | [User guide](USER_GUIDE) |
| Fix a launch, download, playlist, artwork, or update problem | [Troubleshooting](TROUBLESHOOTING) |
| Learn what the app can and cannot do | [FAQ](FAQ) |
| Build or package the project | [Build and release guide](BUILDING) |
| Understand the code and trust model | [Architecture](ARCHITECTURE) and [Security and privacy](SECURITY_AND_PRIVACY) |
| Review third-party technology and source material | [Dependencies and references](DEPENDENCIES_AND_REFERENCES) |
| Understand how AI was used on the project | [AI usage disclosure](AI_DISCLOSURE) |

## Current release

Version 2.1.0 supports macOS 13 or later on Intel and Apple Silicon. Release ZIPs contain the Python runtime, FFmpeg, FFprobe, Deno, the Python worker, and pinned Python packages. Users do not need Homebrew or a separate Python installation.

Download releases from the [GitHub Releases page](https://github.com/ThatOneGuyGreggers/playlist-ferry/releases/latest). Builds are currently ad hoc signed rather than Apple-notarized; read [Installing Playlist Ferry](QUICK_START#install-playlist-ferry) before the first launch.

## A plain-language note about sources

For a Spotify playlist, Spotify provides the track list and metadata. The audio is matched from YouTube through spotDL; it is not downloaded from Spotify. For a YouTube link, Playlist Ferry downloads the exact video or playlist items in that link. Match quality, availability, regional restrictions, and service changes can affect results.

Only download material you are allowed to save. Playlist Ferry does not bypass account access, private playlists, paywalls, or digital-rights controls.

## Project status

Audio/video downloads, multi-link queuing, individual/global pause, artwork, Apple Music export, manual repair, and in-app updates are implemented. The queue is in memory, while matching partial files normally resume on retry. Persistent job history, Developer ID signing, Apple notarization, and clean-Mac acceptance testing remain areas for future work. See the [development plan](MACOS_APP_PLAN) for the longer-term direction and the [changelog](CHANGELOG) for completed work.
