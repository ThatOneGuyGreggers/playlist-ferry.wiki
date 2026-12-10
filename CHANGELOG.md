# Changelog

## 2026-12-10

- Updated the FAQ failure-isolation description to match the independent item/source queue in 2.1.0. LLM: Model not disclosed.

- Preserved the quick-start installation anchor used by the Home and FAQ pages after updating the 2.1.0 guide. LLM: Model not disclosed.

- Prepared 2.1.0 with MP4/MKV video downloads, H.264 copy and H.265 conversion with software fallback, inline transfer/encoding progress, individual and global pause/resume, Finder actions, and a multi-link queue with per-source settings snapshots. Updated the release version/build and native Intel/Apple Silicon validation workflow. LLM: Model not disclosed.
- Replaced the four-hour download limit with an inactivity watchdog, isolated item processes, protected paused output files, retained ordered audio playlist exports and repairs, and updated ytmusicapi after live search checks. Expanded protocol, queue, updater, and media-preset regression coverage. LLM: Model not disclosed.
- Rewrote the user guide and quick start for the queue and video workflows; updated troubleshooting, architecture, dependency/build guidance, and known limits so the documentation matches 2.1.0. LLM: Model not disclosed.

## 2026-09-19

- Reorganized the Wiki into a polished reader-first knowledge base with quick-start and detailed usage instructions, troubleshooting, FAQ, architecture, security/privacy, primary dependency references, an AI usage disclosure, modern build/release guidance, grouped navigation, and clear labels on historical material. LLM: GPT-5 (Codex).
- Prepared release 2.0.4 with the unused-code cleanup and an incremented version/build number to provide the first in-app update target for the corrected updater in 2.0.3. LLM: GPT-5 (Codex).
- Removed unused updater release-page state and action, unused native protocol fields, and an unused YouTube artwork-helper argument after a codebase-wide reference audit; retained compatibility and packaging paths with active callers. LLM: GPT-5 (Codex).
- Fixed the in-app updater's architecture validation for 2.0.3: `lipo -archs` terminates its output with a newline, which the original literal-space parser retained and then incorrectly rejected. Architecture tokens now split on all whitespace, with regressions for single-architecture and universal output. LLM: GPT-5 (Codex).
- Prepared release 2.0.2 as a maintenance build specifically to verify the complete in-app update path from 2.0.1, with incremented semantic and bundle versions and unchanged application functionality. LLM: GPT-5 (Codex).
- Prepared release 2.0.1 with YouTube track and playlist artwork, complete YouTube playlist-link resolution, corrected Apple Music playlist paths, and user-controlled in-app GitHub release updates for Intel and Apple Silicon. LLM: GPT-5 (Codex).
- Added automatic launch-time and manual GitHub release checks with semantic-version comparison, architecture-specific downloads, SHA-256 and app-bundle validation, user-controlled installation, restart, and rollback if replacement fails. LLM: GPT-5 (Codex).
- Expanded YouTube playlist artwork handling so accepting the prompt keeps each track's individual embedded thumbnail and also saves the playlist-level thumbnail as a separate, bounded JPEG beside the downloads. Completion events and UI feedback now report the saved artwork. LLM: GPT-5 (Codex).
- Fixed YouTube playlist artwork extraction: flat yt-dlp playlist entries expose a `thumbnails` array rather than the singular `thumbnail` field, and signed `.jpg` URLs can return WebP bytes that conflict with spotDL's JPEG tag. Playlist Ferry now resolves artwork and uses the stable query-free JPEG endpoint. Added regression coverage for playlist, direct-video, and canonical thumbnail metadata. LLM: GPT-5 (Codex).
- Added a YouTube-only prompt that lets the user include or skip video thumbnails as embedded audio artwork, carried the choice through the native worker protocol, and added validation and regression coverage without changing Spotify artwork behavior. LLM: GPT-5 (Codex).
- Verified the supplied 260-video YouTube playlist against the live worker and made `watch` links containing a `list` parameter canonicalize to the full playlist before extraction. Added the supplied URL as a regression fixture. LLM: GPT-5 (Codex).
- Fixed Apple Music playlist exports to reference downloaded tracks by absolute macOS path, including tracks replaced through manual repair, so importing an `.m3u8` does not create an empty playlist when relative entries are unresolved. Added regression coverage for paths containing spaces. LLM: GPT-5 (Codex).
- Added current empty-state and populated-preview screenshots to the repository README and documented every app setting, source control, toolbar action, track status, keyboard shortcut, and conditional manual-repair control. LLM: GPT-5 (Codex).
- Verified the Wiki build guide against the current packaging scripts and CI workflow; corrected the local test-app prerequisite order, documented FFmpeg/FFprobe/Deno requirements, made native architecture selection explicit, and clarified generated release checksums. LLM: GPT-5 (Codex).
- Moved the complete Get Started section, source setup, local test-app, and portable-release instructions from the repository documentation into a dedicated Wiki page and linked it from the READMEs and Wiki navigation. LLM: GPT-5 (Codex).

## 2026-09-18

- Prepared Playlist Ferry 2.0.0 with public YouTube playlist, video, Shorts, and Live URL support; exact linked-video downloads; Apple Music-compatible `.m3u8` export; 1–8 concurrent downloads; and per-track manual YouTube repair that updates the existing playlist in source order. LLM: GPT-5 (Codex).
- Hardened the 2.0.0 worker with strict source and manual-match URL validation, bounded concurrency, unique YouTube row IDs, atomic playlist repair, destination-scoped playlist writes, isolated track failures, and regression coverage for the new protocol paths. LLM: GPT-5 (Codex).
- Fixed local debug runtime discovery, virtual-environment Python symlink launches, Homebrew media-tool discovery, metadata-free app signing, and dependency audits for Python, spotDL, yt-dlp, FFmpeg, FFprobe, and Node. LLM: GPT-5 (Codex).
- Updated repository and release metadata for 2.0.0, expanded the worker suite to 15 checks and the native process suite to six checks, and prepared Intel and Apple Silicon release-candidate workflow names. LLM: GPT-5 (Codex).

## 2026-09-15

- Published Playlist Ferry 1.0.0 as the latest GitHub release with verified ad hoc signed Intel and Apple Silicon ZIPs, SHA-256 sidecars, architecture guidance, first-launch instructions, validation evidence, and spotDL/eonist references. LLM: Model not disclosed.
- Promoted the validated portable build to version 1.0.0 for ad hoc signed GitHub distribution at the owner's request. Updated Intel and Apple Silicon artifact names and documented checksum verification plus the macOS Privacy & Security “Open Anyway” flow. Developer ID signing and notarization remain available as a future optional upgrade. LLM: Model not disclosed.
- Confirmed the corrected Apple Silicon GitHub job passes all extracted candidate checks and uploads an artifact. The corrected Intel and Apple Silicon jobs both pass. Verified a real MP3 sample download with the final source-built FFmpeg: 128 kbps, stereo 44.1 kHz, correct title/artist/album and artwork, and intact app signature after download. Updated the code review to distinguish historical prototype findings from current candidate validation. LLM: Model not disclosed.
- Completed the full local native preparation and signed/extracted ZIP packaging pipeline. Fixed the Apple Silicon audit to inspect one architecture explicitly after universal library headers were misidentified as external dependencies. Added bounded process-group cleanup and reusable SDK caching to repeated native test compilation. LLM: Model not disclosed.
- Implemented optional Developer ID hardened-runtime signing and keychain-profile notarization. The packaging gate requires Apple's explicit Accepted status, stapling, ticket validation, and Gatekeeper assessment. No signing identity is installed on this Mac, so Apple submission remains untested and no stable release has been published. LLM: Model not disclosed.
- Verified a real first-track download from the user-supplied 69-track Spotify playlist using extracted bundled Python and media tools with an isolated home and PATH. Confirmed AAC stereo 44.1 kHz audio, title/artist/album metadata, and embedded artwork; this is a sample download, not a guarantee for every track. LLM: Model not disclosed.
- Fixed MP3 metadata embedding when Spotify supplies no ISRC, and tested all four presets with generated local audio and artwork. Added native regressions for child-process pipe cleanup and rejecting downloads without a matching preview; reset retry progress when starting a new download. LLM: Model not disclosed.
- Added a pinned native standalone Python runtime, hash-locked Python dependencies, checksum-verified Deno, and audio-only FFmpeg 9.0.1/LAME 3.100 built from corresponding source archives retained with notices and rebuild inputs. Upstream spotDL remains unchanged. LLM: Model not disclosed.
- Added relocatable candidate ZIP packaging with nested signing, extraction/signature checks, architecture checks, external dependency and symlink checks, and a macOS deployment-target audit. Added repeatable protocol/native/audio checks and manually dispatched Intel/Apple Silicon GitHub builds. Stable 1.0.0 publication awaits validated distribution signing, notarization, and clean-Mac testing. LLM: Model not disclosed.
- Audited 1.0 readiness and confirmed the packaged app still depended on the development environment; began a pinned standalone Python runtime and bundled media tools. No Developer ID signing identity is available on this Mac. LLM: Model not disclosed.
- Fixed worker stdout isolation, strict Spotify URL validation, bounded responses and retries, stale-event ownership, operation deadlines, and cancellation of media subprocesses. Eight Python checks and three native Swift regressions pass; the supplied 69-track playlist previews outside the checkout. LLM: Model not disclosed.

## 2026-09-14

- Updated the relocated Python environment so spotDL and pip work from `Desktop/Playlist Ferry`; cleared Finder metadata and restored the moved test app's ad hoc signature. Verified the renamed Swift build, all five worker tests, and strict app signature checks. LLM: Model not disclosed.

- Renamed the repository, application, and project folder to Playlist Ferry; updated project references and included the generated icon in test app bundles. LLM: Model not disclosed.

- Proposed Playlist Ferry as the app name and generated mint-and-teal icon artwork, saved as PNG and native macOS ICNS assets. LLM: Model not disclosed.

- Corrected the changelog and code review dates to September 14, 2026, as requested. LLM: Model not disclosed.

- Moved project documentation to the GitHub Wiki, added page navigation, and updated README links while keeping upstream spotDL documentation intact. LLM: Model not disclosed.

- Prepared the project Markdown documentation for GitHub Wiki migration, with page navigation and updated README links. Upload awaits working Wiki Git authentication. LLM: Model not disclosed.

- Preserved the MIT license selected in the GitHub repository and updated the README to distinguish the app license from upstream notices. LLM: GPT-5.6 Sol (Codex).

- Added the GitHub destination to the clone instructions and prepared the source for upload to the private repository. LLM: GPT-5.6 Sol (Codex).

- Prepared GitHub publication with a project README, explicit spotDL and eonist HIG references, a pinned upstream submodule, and exclusions for local environments and build output. LLM: GPT-5.6 Sol (Codex).

- Updated the test-app packaging script to clear Finder metadata before code signing, preventing local launches from leaving a bundle that fails strict signature verification. LLM: GPT-5 (Codex).
- Confirmed the repaired worker uses spotDL 4.5.2 from the cloned checkout, loads current public Spotify playlist metadata, and reports actionable failures in the native interface. LLM: GPT-5 (Codex).
- Recorded the latest UI, audio-preset, runtime, playlist-preview, testing, and packaging work in this changelog so the current prototype state is documented. LLM: GPT-5 (Codex).

- Fixed public playlist preview by installing the checkout's dependencies in `macos-app/.venv` and making the packaged test app prefer that known runtime instead of an unrelated system spotDL installation. LLM: GPT-5 (Codex).
- Replaced the generic worker-log failure with bounded dependency, connection, and upstream error details in the UI, then verified a 50-track public Spotify playlist loads through the worker. LLM: GPT-5 (Codex).

- Redesigned the SwiftUI interface around the referenced Apple HIG principles with a standard settings sidebar, focused playlist detail view, system controls and symbols, clear loading and track states, keyboard shortcuts, and accessibility labels. LLM: GPT-5 (Codex).
- Added UI design guidance that records how clarity, deference, depth, navigation, interaction, feedback, and accessibility apply to this app. LLM: GPT-5 (Codex).

- Added Apple Universal, iPhone/iPad high-quality, iPod legacy AAC, and older-iPod MP3 output presets with explicit format, bitrate, stereo, and 44.1 kHz settings so users can target Apple device compatibility without entering FFmpeg arguments. LLM: GPT-5 (Codex).
- Rebuilt and validated the ad hoc signed x86_64 test app after adding Apple output controls, and expanded worker tests to reject unknown presets. LLM: GPT-5 (Codex).

- Built and launched an x86_64 macOS debug app, fixed unsupported macOS 13 window modifiers, and added a repeatable local bundle script so the native shell can be tested in Finder. LLM: GPT-5 (Codex).
- Documented that the test bundle still lacks packaged Python, Python packages, FFmpeg, and Deno so its current limits are clear. LLM: GPT-5 (Codex).

- Replaced Gemma-4's mock playlist display with a SwiftUI view connected to a one-request Python worker; added playlist preview, destination selection, MP3/M4A download, track status, and cancellation to establish a working end-to-end development slice. LLM: GPT-5 (Codex).
- Added a Swift package manifest, worker setup requirements, and prototype run instructions so the app can be built and its remaining packaging work is explicit. LLM: GPT-5 (Codex).
- Added worker protocol tests for invalid requests and marked prototype progress in the plan to keep implementation status clear. LLM: GPT-5 (Codex).

- Cloned spotDL and wrote the native macOS app plan to define the first implementation milestones. LLM: GPT-5 (Codex).
- Added the supplied coding guidelines to the workspace and linked them from `AGENTS.md` and the app plan so future work follows them. LLM: GPT-5 (Codex).
- Required dated changelog entries that record meaningful changes, their reason, and the LLM used. LLM: GPT-5 (Codex).
- Created the macOS app directory structure, including a Swift target directory and a Python worker directory. LLM: gemma-4-12b-it-qat
- Initialized a Python worker script to handle communication with the Swift frontend via a newline-delimited JSON protocol over stdin/stdout. LLM: gemma-4-12b-it-qat
- Created a basic SwiftUI project structure with a `ContentView` and a `WorkerManager` to handle worker communication. LLM: gemma-4-12b-it-qat
- Defined a `requirements.txt` for the Python worker dependencies. LLM: gemma-4-12b-it-qat
