# Build Playlist Ferry

## Get the source

Clone the repository with its pinned spotDL dependency:

```sh
git clone --recurse-submodules https://github.com/ThatOneGuyGreggers/playlist-ferry.git
cd playlist-ferry
```

For an existing clone, initialize or update the dependency:

```sh
git submodule update --init --recursive
```

Run the remaining commands from the repository root unless a section says otherwise.

## Run from source

Install Xcode or the Swift Command Line Tools and Python 3.10–3.14, then create the development environment:

```sh
cd macos-app
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
cd ..
swift run --package-path macos-app PlaylistFerry
```

The Swift target uses `macos-app/.venv/bin/python` when run from the repository root, then falls back to `/usr/bin/python3`. FFmpeg and Deno are required for source downloads; portable releases bundle both.

## Create a local test app

On a Mac with the Swift Command Line Tools installed:

```sh
swift build --package-path macos-app --scratch-path /tmp/playlist-ferry-build -j 1 \
  -Xswiftc -module-cache-path -Xswiftc /tmp/playlist-ferry-modules
macos-app/scripts/package-test-app.sh \
  /tmp/playlist-ferry-build/x86_64-apple-macosx/debug/PlaylistFerry
open 'macos-app/dist/Playlist Ferry.app'
```

Replace `x86_64` with `arm64` when building natively on Apple Silicon. The resulting app is ad hoc signed for local testing. It includes the Swift UI, worker script, and spotDL source, but uses `macos-app/.venv` and locally installed FFmpeg and Deno. It is not a portable installer or a notarized release.

Worker failures appear in the app with bounded, actionable details. Full Python diagnostics are written to stderr rather than the JSON protocol.

## Create a portable release

Build on a native Intel or Apple Silicon Mac with the Command Line Tools and `uv` installed. The preparation script installs isolated Python 3.13.15, hash-locked dependencies, the pinned spotDL source, and checksum-verified Deno. It compiles audio-only FFmpeg 9.0.1 and LAME 3.100 from verified source archives and retains their sources, build instructions, and license notices.

```sh
swift build -c release --package-path macos-app --scratch-path /tmp/playlist-ferry-build -j 2
python3 macos-app/scripts/prepare-release.py
```

Pass the native release binary, the runtime directory printed by preparation, and `macos-app/.release-work/tools` to the packager. This Intel example produces and checks a 2.0.0 candidate:

```sh
python3 macos-app/scripts/package-release.py \
  --binary /tmp/playlist-ferry-build/x86_64-apple-macosx/release/PlaylistFerry \
  --runtime macos-app/.release-work/python/cpython-3.13.15-macos-x86_64-none \
  --tools macos-app/.release-work/tools
python3 macos-app/scripts/check-release.py \
  macos-app/dist/release-candidate/Playlist-Ferry-2.0.0-macos-x86_64.zip
```

For Apple Silicon, use `arm64` for the Swift binary and ZIP names and `aarch64` for the Python directory. The packager checks architecture, external dependencies, symlinks, and extracted ZIP signatures. The release check runs the worker protocol suite, native process-lifecycle tests, and all four audio presets with generated audio and artwork before rechecking the signature. The manually dispatched GitHub Actions workflow performs the same work on native Intel and Apple Silicon runners and uploads candidate artifacts.

## Signing and first launch

Version 2.0.0 is ad hoc signed and is not notarized. On first launch, macOS may block it. Open **System Settings → Privacy & Security**, find the blocked Playlist Ferry message, choose **Open Anyway**, then confirm **Open**. Install only a ZIP from this repository and verify its SHA-256 checksum.

For distribution signing, pass `--identity "Developer ID Application: …"` to `package-release.py` to enable the hardened runtime and scoped Python/Deno executable-memory entitlements. Add `--notary-profile <existing-keychain-profile>` to submit to Apple, staple and validate the ticket, and require a successful Gatekeeper assessment before producing the final ZIP. This path requires a Developer ID certificate and Apple account credentials. Passing an identity alone does not complete notarization.

## Validation scope

Public playlist preview and a first-track download have been checked with a real playlist. Matching still depends on Spotify and YouTube availability, so one successful download does not guarantee that every track will be available or matched correctly.
