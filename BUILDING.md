# Build and release Playlist Ferry

This guide covers source development, a local test app, portable release packages, signing, and validation. End users should follow [Quick start](QUICK_START) instead.

## Requirements

- macOS 13 or later.
- Xcode or Xcode Command Line Tools.
- Git.
- Python 3.10–3.14 for source development.
- Homebrew (or equivalent native installations) with FFmpeg and Deno for local downloads.
- Internet access for dependency installation and portable-release preparation.
- [`uv`](https://docs.astral.sh/uv/getting-started/installation/) for portable-release preparation.

Run commands from the repository root unless a section changes directories.

## 1. Get the source

Clone the repository and its pinned spotDL submodule:

```sh
git clone --recurse-submodules https://github.com/ThatOneGuyGreggers/playlist-ferry.git
cd playlist-ferry
```

For an existing clone:

```sh
git submodule update --init --recursive
```

Confirm the submodule is present before continuing:

```sh
test -f spotify-downloader/spotdl/__init__.py
```

## 2. Create the development environment

```sh
cd macos-app
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
cd ..
```

This installs the checked-out spotDL source and its dependencies into `macos-app/.venv`. The local app packager intentionally stops if this environment is missing.

## 3. Install local media tools

Preview does not need media conversion tools. Source downloads and local test-app downloads require FFmpeg, FFprobe, and Deno:

```sh
brew install ffmpeg deno
```

The app checks `/usr/local/bin` on Intel and `/opt/homebrew/bin` on Apple Silicon. Portable releases use bundled tools instead of these Homebrew copies.

## 4. Run from source

```sh
swift run --package-path macos-app PlaylistFerry
```

Run from the repository root so the app can find `macos-app/.venv`, the worker, and the spotDL checkout.

## 5. Build a local test app

Set Xcode explicitly if the active developer directory points only to Command Line Tools:

```sh
export DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer
```

Build with isolated module caches:

```sh
swift build --package-path macos-app \
  --scratch-path /tmp/playlist-ferry-build -j 1 \
  -Xswiftc -module-cache-path \
  -Xswiftc /tmp/playlist-ferry-modules
```

Package the native executable:

```sh
macos-app/scripts/package-test-app.sh \
  /tmp/playlist-ferry-build/$(uname -m)-apple-macosx/debug/PlaylistFerry
open 'macos-app/dist/Playlist Ferry.app'
```

The local app is ad hoc signed and uses the repository's `.venv`. It copies prepared media tools when available, otherwise discovers locally installed tools. It is useful for interactive testing but is not portable, notarized, or suitable as a release asset.

If workspace metadata invalidates the local signature, clear it and sign again:

```sh
xattr -cr 'macos-app/dist/Playlist Ferry.app'
codesign --force --deep --sign - 'macos-app/dist/Playlist Ferry.app'
codesign --verify --deep --strict 'macos-app/dist/Playlist Ferry.app'
```

## 6. Run local regression checks

Worker protocol suite:

```sh
macos-app/.venv/bin/python -I -B macos-app/worker/test_worker.py
```

Native worker lifecycle suite:

```sh
swiftc -parse-as-library \
  macos-app/Swift/WorkerManager.swift \
  macos-app/Tests/WorkerManagerTests.swift \
  -module-cache-path /tmp/playlist-ferry-modules \
  -o /tmp/PlaylistFerryWorkerTests
/tmp/PlaylistFerryWorkerTests
```

Queue scheduler suite:

```sh
swiftc -parse-as-library \
  macos-app/Swift/WorkerManager.swift \
  macos-app/Swift/DownloadQueue.swift \
  macos-app/Tests/DownloadQueueTests.swift \
  -module-cache-path /tmp/playlist-ferry-modules \
  -o /tmp/PlaylistFerryQueueTests
/tmp/PlaylistFerryQueueTests
```

Updater suite:

```sh
swiftc -parse-as-library \
  macos-app/Swift/UpdateManager.swift \
  macos-app/Tests/UpdateManagerTests.swift \
  -module-cache-path /tmp/playlist-ferry-modules \
  -o /tmp/PlaylistFerryUpdateTests
/tmp/PlaylistFerryUpdateTests
```

The extracted portable-release checker runs all four audio presets and five video presets against local media, including HEVC conversion and the snapshot-based item protocol. It also runs the queue scheduler tests. CMake 3.25 or later is required to build Kvazaar.

## 7. Prepare a portable runtime

Build on the target's native architecture. Cross-compilation is not the supported release path.

```sh
swift build -c release --package-path macos-app \
  --scratch-path /tmp/playlist-ferry-build -j 2
python3 macos-app/scripts/prepare-release.py
```

Preparation installs isolated Python 3.13.15 with hash-locked packages, downloads checksum-verified Deno, and builds FFmpeg 9.0.1, LAME 3.100, Kvazaar 2.3.2, and build-time pkgconf 2.5.1 from pinned, verified source archives. FFmpeg includes MKV output, H.264 decoding, hardware HEVC encoding, and a software HEVC fallback. It retains licenses, sources, and rebuild instructions used by the distribution pipeline.

## 8. Package a portable release

Intel example:

```sh
python3 macos-app/scripts/package-release.py \
  --binary /tmp/playlist-ferry-build/x86_64-apple-macosx/release/PlaylistFerry \
  --runtime macos-app/.release-work/python/cpython-3.13.15-macos-x86_64-none \
  --tools macos-app/.release-work/tools \
  --arch x86_64
```

Apple Silicon uses `arm64` for the Swift binary and `--arch`, and `aarch64` in the standalone Python directory name.

The version and bundle build are defined in `macos-app/scripts/package-release.py`. Update those values, `package-test-app.sh`, the workflow artifact names, documentation, updater regression case, and changelog together before a release.

The packager writes architecture-specific ZIP and `.sha256` files under `macos-app/dist/release-candidate`.

## 9. Validate the extracted candidate

Use the exact filename produced for the current version:

```sh
python3 macos-app/scripts/check-release.py \
  macos-app/dist/release-candidate/Playlist-Ferry-<version>-macos-<arch>.zip
```

The checker extracts the ZIP and verifies:

- Bundle and nested signatures.
- Requested Mach-O architecture.
- macOS 13 deployment target.
- Absence of external absolute libraries and escaping symlinks.
- Bundled Python and dependency imports.
- Worker protocol regressions.
- Native process lifecycle, multi-link queue scheduler, and updater regressions.
- Four generated-audio preset conversions and metadata/artwork output.
- Five video presets, resolution/codec selection, HEVC audio preservation, and the queued-item download protocol.

GitHub Actions' manually dispatched **Release checks** workflow performs the same native work on Intel and Apple Silicon runners.

## 10. Signing and notarization

Default packages are ad hoc signed. For Developer ID signing, pass:

```sh
--identity 'Developer ID Application: Name (TEAMID)'
```

This enables hardened runtime signing and scoped executable-memory entitlements for Python and Deno. To submit to Apple, also pass an existing keychain profile:

```sh
--notary-profile profile-name
```

The packaging gate requires Apple's **Accepted** status, ticket stapling and validation, and a successful Gatekeeper assessment. A signing identity alone is not notarization. See Apple's [notarization documentation](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution).

## Release checklist

1. Confirm the worktree contains only intended changes.
2. Update semantic version, bundle build, workflow filenames, README, and Wiki changelog.
3. Run the local build and all regression suites.
4. Push the release-preparation commit.
5. Dispatch **Release checks** on `main`.
6. Require both native jobs to pass their extracted-candidate checks.
7. Download both artifacts and verify each ZIP with its `.sha256` sidecar.
8. Publish the tag and release notes with both ZIPs and both checksums.
9. Confirm GitHub's `/releases/latest` API returns the new tag and exact asset names expected by the updater.
10. Test a real update from the prior version and perform a short manual smoke test on each available architecture.

## Manual acceptance checks

Automated checks do not prove the complete user experience. Before calling a release stable, test:

- First launch on a clean supported Mac.
- Spotify and YouTube preview.
- At least one real download in AAC and MP3.
- Track and playlist artwork.
- Apple Music import.
- Failed-track manual repair.
- Cancellation during an active download.
- In-app update, restart, and reported version.

Record what was actually tested. A successful sample does not guarantee that every match or external source will work.
