# Changelog

All notable changes to Edge Voice are listed here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.2.3] - 2026-12-16

### Security

- Speech engine 0.4.1 uses filelock 4.3.2 on every supported platform to fix security advisories affecting 4.2.1. After updating the plugin, open **Settings → Edge Voice → Advanced → Speech engine** and follow the setup steps to update your engine. Your downloaded voices and dictation models carry over.
- The tools that build the engine release's docopt wheel now use pip 26.2.2, which fixes CVE-2025-8869, CVE-2026-1703, CVE-2026-3219, CVE-2026-6357, CVE-2026-8643 and CVE-2026-13346. The `wheel` package (CVE-2026-24049) is no longer used, because setuptools builds the wheel itself. These tools only run on the release builder; they are not part of what you install.

## [0.2.2] - 2026-11-08

### Changed

- The highlight colour is now **Purple** by default for new installs. If you already use Edge Voice, your colour stays as it is (Amber unless you picked another); change it under Settings → Highlight colour.
- New demo videos, GIFs and screenshots in the README and docs: dark theme, Purple, and dictation started with Left ⌘ and stopped by itself or with a single tap.

### Fixed

- **Stop after silence** no longer stops dictation while you're still talking. It used to count time since the text last changed, so on a slower computer, where the live text can lag for several seconds, it could cut you off mid-sentence. It now waits until the microphone is also quiet, and the green **Done** signal does too.
- The green **Done** signal no longer flashes on and off on a slower computer while the last words are still being recognized: it waits until the recognizer has caught up with everything you said.

## [0.2.1] - 2026-11-06

### Added

- Dictation shows when your text is done: once everything you said has been recognized and nothing changes for a second, the microphone gets a pulsing green ring and the status bar turns green with **Done · stops in 4 s**, counting down to the automatic stop (**Done · tap to stop** when that's off). Speaking again goes straight back to **Dictating**. With Reduce motion, the ring and bars stay still.

### Changed

- Dictation listens straight away: the microphone opens as soon as you press it, and what you say while the recognizer is still loading is kept and written in once it's ready (the engine still confirms it can dictate first, so an older engine never asks for the microphone).
- When dictation stops, the cursor waits one space after the dictated words, ready for you to type or dictate on.
- **Stop after silence** now defaults to 6 seconds (was 10). If you had 0.2.0's default of 10, it becomes 6; any other value you chose is kept.

### Fixed

- Settings: Get another voice no longer shows a tall empty gap above its controls, and no row's text is squeezed beside its buttons at narrow widths (0.2.0's layout fix stretched some rows).

## [0.2.0] - 2026-11-06

### Added

- **English dictation (speech-to-text)** into Markdown notes, on your own computer, with Moonshine's Tiny, Small or Medium streaming models. Click the microphone in the player, or double-tap **Left ⌘** (Mac) / **Left Ctrl** (Windows, Linux) to start and tap once to stop. Live text appears as you speak and is revised as the recognizer catches up; it stops rather than overwrite anything you type. Optional start/stop sounds, lowercase output and an inactivity timeout. Reading aloud and dictation run one at a time.
- Dictation is on for new installs. **If you're updating, it stays off** until you turn it on under Settings → Edge Voice → English dictation, so nothing new appears in your player or shortcuts; your reading settings and voices are kept.
- Dictation needs **speech engine 0.4.0** and one English model, downloaded with a command the settings show (`edge-voice-engine models get <tiny|small|medium>`). Model files are pinned by revision, size and SHA-256 and checked again before each use. Edge Voice still installs and downloads nothing itself; engine 0.3.0 keeps reading aloud.
- Edge Voice tells you once when a newer recommended engine is available, with manual update steps. The check is local; nothing is looked up online.
- Matching shortcut pickers for reading and dictation, with conflict checks. One short tap of a mode's key now stops it (double-tap still starts); the player's pause/resume is unchanged.

### Fixed

- Settings rows keep their descriptions readable: when buttons don't fit beside the text (for example Storage → Downloaded voices), they move onto their own line instead of squeezing the text into a narrow column.
- Get another voice keeps its instructions and download command full width when a voice is selected.

## [0.1.5] - 2026-11-05

### Added

- Settings → Advanced → **Free voice memory when idle**: after 5, 10 or 30 minutes or an hour stopped or paused, the voice engine is unloaded to give its memory back (about 800 MB with a Kokoro voice). The status bar shows "Unloading voice", then "Reloading voice" on the next play, resume or skip (about 2–3 seconds). Off by default.

## [0.1.4] - 2026-11-04

### Fixed

- In Reading view and other rendered text, a sentence whose first word also appears a few words earlier in the paragraph ("…your own computer. Your notes…") was highlighted from the earlier word, and its word highlight ran ahead.
- Hyphenated words are said properly: "text-to-speech", "step-by-step" and "chain-of-thought" were run together.
- "us" was said as the letters "U S".
- "read" is said "red" after "has", "have", "had", "been", "was", "were", "be", "well" and "widely" ("it was read aloud"); elsewhere it stays "reed".

### Changed

- New demo: why reading along helps, and a research paper read aloud.

## [0.1.3] - 2026-11-03

### Changed

- Edge Voice's settings show up in Obsidian's settings search (Obsidian's setting definitions, 1.13+). Storage and Advanced are now sections with headings instead of folded away, so search can reach every row.
- Renamed the engine connection's internal `request` method, which Obsidian's scan counted as network requests. The plugin makes no network requests.

### Fixed

- Settings: the custom double-tap key box stayed visible while the shortcut was off.

## [0.1.2] - 2026-11-03

### Changed

- The plugin reads and deletes no files itself. Settings → Storage lists downloads as the speech engine reports them, and each has a **Copy remove command** button instead of Delete: you run `edge-voice-engine storage remove <ID>`, as with setup. Needs engine 0.3.0; the setup steps install it.
- The speech engine is found by starting it, not by checking for its files.
- Plugin releases no longer carry `SHA256SUMS`; their signed attestations do that job.
- The plugin's description says text-to-speech (TTS), and the README has an "Is it safe?" section.

### Added

- Engine 0.3.0: `edge-voice-engine storage` lists downloads with their sizes, and `storage remove <ID>` (or `--all`) removes them, only inside the engine's own folders.

### Removed

- Settings → Storage no longer lists what the setup from before engine releases left in `~/.edge-voice`.

## [0.1.1] - 2026-11-02

### Fixed

- PDFs: lines set with ligatures ("fi", "fl", as in most typeset papers) are highlighted again; they were skipped. Highlight boxes on one line are joined, without seams where italics start.
- Settings: after the setup steps find the engine, only the engine and voice rows refresh, instead of the whole page.
- With Reduce motion turned on, the player bar's glow and the status bar's animation stay still, without forcing styles.

### Security

- Releases carry GitHub artifact attestations (signed build provenance): check a download with `gh attestation verify main.js --repo tattorba87/obsidian-edge-voice`. The README explains, in a line each, why the plugin starts a program, reads files outside the vault and writes to the clipboard.
- Development tools: moment is pinned to its fixed version. Neither it nor the remaining development-only advisory (minimatch, in ESLint) is in `main.js`.

## [0.1.0] - 2026-11-02

### Added

- Reads notes and PDFs aloud with on-device voices (Moonshine: Kokoro and Piper), highlighting the sentence and the word being spoken.
- Never downloads or installs anything itself. Without its speech engine, it shows the setup steps for your computer: install uv, then three commands, each explained, with a Copy button, and _Check again_. Every package is installed hash-checked from the engine release; voices are fetched with `edge-voice-engine voices get`. macOS (Apple Silicon and Intel, 13.4 or later), Windows (x64 and ARM) and Linux.
- Choosing a voice is easy: _Get another voice_ lists every voice by name, accent and engine, recommended ones first, with the download size and links to hear them; copy its command, run it, then _Check again_. British English voices work too. `edge-voice-engine voices list` shows the same as a table, `voices get` takes several voices at once, and the README lists them all.
- On Apple silicon (macOS 14 or later), a faster engine that runs Kokoro voices on the GPU with MLX, included in the setup steps there and used automatically, with the standard engine as fallback.
- Highlighting in Source mode, Live Preview (including rendered callouts and math) and Reading view, and over PDF pages.
- Right-click _Start text-to-speech here_ in the editor, Reading view and PDFs.
- Reading follows its page: switching pages pauses it, and so does hiding Obsidian behind other apps. Each has its own setting; in the background it can also pause as soon as you switch apps, or keep reading.
- Player bar with skip, speed and volume, which can be minimized or turned off; animated status-bar indicator.
- Double-tap shortcut to start, pause and resume, with a chime that can be turned off, a choice of three keys or one custom key.
- Text normalization for technical writing: units, percentages, prices, ranges, version numbers and addresses, acronyms, model names, ordinals, decades and citations.
- PDFs skip margin stamps, page numbers, running headers and footers, and footnotes.
- Seven highlight colour themes.
- Storage settings to see and delete downloaded voices, and what an earlier setup left behind.
- The speech engine starts isolated: Python and linker settings in your environment (`PYTHONPATH`, `DYLD_*`/`LD_*`) can't change what runs. It never downloads: a voice that isn't on your computer gets a notice with the command that fetches it.
- The speech engine and its connection check what passes between them: voice IDs, text length, speed, audio and reply size; a stuck engine is restarted instead of blocking reading, and settings of the wrong type fall back to their defaults.

[Unreleased]: https://github.com/tattorba87/obsidian-edge-voice/compare/0.2.3...HEAD
[0.2.3]: https://github.com/tattorba87/obsidian-edge-voice/compare/0.2.2...0.2.3
[0.2.2]: https://github.com/tattorba87/obsidian-edge-voice/compare/0.2.1...0.2.2
[0.2.1]: https://github.com/tattorba87/obsidian-edge-voice/compare/0.2.0...0.2.1
[0.2.0]: https://github.com/tattorba87/obsidian-edge-voice/compare/0.1.5...0.2.0
[0.1.5]: https://github.com/tattorba87/obsidian-edge-voice/compare/0.1.4...0.1.5
[0.1.4]: https://github.com/tattorba87/obsidian-edge-voice/compare/0.1.3...0.1.4
[0.1.3]: https://github.com/tattorba87/obsidian-edge-voice/compare/0.1.2...0.1.3
[0.1.2]: https://github.com/tattorba87/obsidian-edge-voice/compare/0.1.1...0.1.2
[0.1.1]: https://github.com/tattorba87/obsidian-edge-voice/compare/0.1.0...0.1.1
[0.1.0]: https://github.com/tattorba87/obsidian-edge-voice/releases/tag/0.1.0
