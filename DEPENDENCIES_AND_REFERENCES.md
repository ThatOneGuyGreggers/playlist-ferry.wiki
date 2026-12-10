# Dependencies and source references

Playlist Ferry combines native Apple frameworks with open-source media tools. These projects retain their own licenses, trademarks, release cycles, and security policies. Inclusion here is attribution, not endorsement by either side.

## Apple frameworks

| Technology | Role | Primary source |
| --- | --- | --- |
| Swift and Swift Package Manager | Language and native build system | [Swift documentation](https://www.swift.org/documentation/) |
| SwiftUI | Native macOS interface and state-driven views | [Apple SwiftUI documentation](https://developer.apple.com/documentation/swiftui) |
| Foundation `Process` | Starts and supervises the Python worker and system validation tools | [Apple Process documentation](https://developer.apple.com/documentation/foundation/process) |
| CryptoKit | Streams SHA-256 verification of update ZIPs | [Apple CryptoKit documentation](https://developer.apple.com/documentation/cryptokit) |
| Human Interface Guidelines | Primary interface design guidance | [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines) |
| Music for macOS | Imports the generated `.m3u8` playlist | [Apple Music import guide](https://support.apple.com/guide/music/import-items-already-on-your-computer-mus3081/mac) |

The project also records how these principles are applied in [UI design guidance](UI_DESIGN). A community [HIG summary by eonist](https://gist.github.com/eonist/f4ba31012815731284d867232f6c70e4) informed the original design notes, while Apple's current guidance remains authoritative.

## Download and media stack

| Project | Role | Source and documentation |
| --- | --- | --- |
| spotDL | Spotify metadata, YouTube matching, downloads, tagging, and artwork | [Source](https://github.com/spotdl/spotify-downloader) · [Documentation](https://spotdl.readthedocs.io/en/latest/) |
| yt-dlp | YouTube playlist/video extraction and media retrieval beneath the Python stack | [Official repository and README](https://github.com/yt-dlp/yt-dlp) |
| FFmpeg and FFprobe | Audio/video conversion, stream merging, and media inspection | [FFmpeg documentation](https://ffmpeg.org/documentation.html) |
| Kvazaar | Bundled software HEVC encoder fallback | [Official repository](https://github.com/ultravideo/kvazaar) |
| pkgconf | Build-time library discovery for the isolated media-tool build | [Project](https://www.pkgconf.org/) |
| Deno | JavaScript runtime used by yt-dlp's YouTube extraction support | [Deno runtime documentation](https://docs.deno.com/runtime/) |
| python-build-standalone | Relocatable CPython runtime used in portable builds | [Official repository](https://github.com/astral-sh/python-build-standalone) |

The repository pins the spotDL submodule to commit `cd4a4203f5b12bd6dbbdf22d7674807858d35e05` and uses hash-locked Python dependencies for release preparation. Tool manifests in `macos-app/tools-arm64.json` and `macos-app/tools-x86_64.json` record the Deno URLs and checksums; `scripts/build-media-tools.py` pins FFmpeg, LAME, Kvazaar, and pkgconf source URLs and hashes.

## Release tooling

GitHub Actions builds native Intel and Apple Silicon candidates. Swift Package Manager builds the native executable. `uv` prepares the isolated Python environment. macOS tools including `codesign`, `ditto`, `lipo`, `otool`, `install_name_tool`, `notarytool`, and `stapler` support packaging and validation.

## Licenses and notices

Playlist Ferry's original source is distributed under the repository's MIT license. Third-party components keep their own licenses and notices. Portable app bundles include:

- Playlist Ferry license.
- spotDL MIT license.
- Python dependency lock data and installed license material.
- Tool manifest.
- FFmpeg, Deno, and related notices.
- FFmpeg/LAME/Kvazaar/pkgconf corresponding sources and build instructions used by this distribution pipeline.

Maintainers must review dependency licenses whenever versions, build options, or bundled components change. FFmpeg licensing can depend on compilation options; the existence of a notice file is not, by itself, a complete compliance review.

## External-service behavior

Spotify, YouTube, GitHub, and Apple Music are external services or applications. Their interfaces and terms can change independently of this project. Playlist Ferry is not an official client or release of Spotify, YouTube, spotDL, yt-dlp, Apple, or GitHub.

Users and maintainers should consult the current [Spotify terms](https://www.spotify.com/legal/end-user-agreement/), [YouTube terms](https://www.youtube.com/static?template=terms), and [GitHub terms](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service). Linking to these terms does not interpret them or determine whether a particular use is lawful.
