# SP Architect

![SP Architect — SP-404 MK2 pad grid with per-pad tempo, bus and mute groups](screenshots/05-mk2-set.png)

**Beat-set and live-set manager, sample librarian for the iconic Roland SP-303, SP-404 (OG), SP-404SX / A, SP-404MK2 and SP-555.**

[**Website**](https://sound-sculpture.github.io/SP-Architect-releases/) ·
[**Download the latest build**](https://github.com/sound-sculpture/SP-Architect-releases/releases/latest) ·
[**Report a bug**](https://github.com/sound-sculpture/SP-Architect-releases/issues)

SP Architect lets you build a set on your computer, edit every pad parameter, convert audio to each machine's proprietary format, and write it to a card folder, a ZIP or a project file. No account, no cloud, no telemetry: everything runs locally.

## Install

- **macOS 11+** — open the DMG, drag *SP Architect* to **Applications**, launch it. Signed and notarised: no warning.
- **Windows 10/11 x64** — unzip anywhere, run `SP Architect.exe`. Unsigned: click **More info → Run anyway** the first time.
- **iPhone + iPad** — TestFlight public beta: [testflight.apple.com/join/wR1hwmby](https://testflight.apple.com/join/wR1hwmby) (build `1.0.0 (76)`).
- **Linux x64** — AppImage, `.deb` or `.tar.gz` from the [1.0.1 release](https://github.com/sound-sculpture/SP-Architect-releases/releases/tag/v1.0.1). The `.deb` installs the SP-404 MK2 udev rule.
- **Android 7.0+** — signed APK from the [Android 1.0.0-v14 release](https://github.com/sound-sculpture/SP-Architect-releases/releases/tag/v1.0.0-android-v14); sideload it (not on Google Play). The SP-404 MK2 USB link needs a USB OTG cable.

> Roland and Boss are trademarks of their respective owners. SP Architect is **not affiliated with or endorsed by Roland or Boss**. Always back up your cards before writing anything, and use the app at your own risk.

## Downloads

> GitHub adds *Source code (zip/tar.gz)* archives to every release. They only
> contain the documentation of this repository. Source code for the desktop
> and Android applications is published under GPL-3.0-or-later at
> [sound-sculpture/SP-Architect-App](https://github.com/sound-sculpture/SP-Architect-App).

Binaries are published in the [Releases](https://github.com/sound-sculpture/SP-Architect-releases/releases) tab.

**Latest: [1.0.1](https://github.com/sound-sculpture/SP-Architect-releases/releases/tag/v1.0.1)** — maintenance rebuild of desktop 1.0.0 (same features; corrected About/licence/credits).

- **macOS 11+** — `SP-Architect-macOS-universal.dmg` (universal, notarised and stapled).
- **Windows 10/11 x64** — `SP-Architect-Windows-x64-portable.zip` (portable, unsigned: SmartScreen warns, click *More info → Run anyway*).
- **Linux x64** — `SP-Architect-Linux-x86_64-1.0.1.AppImage`, `.deb` (installs the SP-404 MK2 udev rule) or `.tar.gz` (portable folder). Unsigned; AppImage runs with `--no-sandbox`.
- **iPhone + iPad** — TestFlight public beta: [testflight.apple.com/join/wR1hwmby](https://testflight.apple.com/join/wR1hwmby) (build `1.0.0 (76)`, universal, iOS / iPadOS 15+).

**Android: [1.0.0-v14](https://github.com/sound-sculpture/SP-Architect-releases/releases/tag/v1.0.0-android-v14)** (Android 7.0+; MK2 USB link over OTG)

- `SP-Architect-Android-1.0.0-v14.apk` — signed APK (5.2 MB). Sideload it outside Google Play; accept Android's USB access prompt for the MK2.
- Known Android limitation: "Open a card" selects the card's files because Android's document picker has no folder mode; flat SP-303 cards work, nested OG / SX-A / SP-555 / MK2 card folders cannot be chosen as a folder from this button. SP-202 / SP-505 are not in the target selector.

Previous desktop builds (beta.9 and earlier) stay available in the
[Releases](https://github.com/sound-sculpture/SP-Architect-releases/releases)
tab for rollback.

**Linux: [1.0.1](https://github.com/sound-sculpture/SP-Architect-releases/releases/tag/v1.0.1)** (Linux x86_64 only)

- `SP-Architect-Linux-x86_64-1.0.1.AppImage` — `chmod +x`, then run. Unsigned; runs with `--no-sandbox`.
- `SP-Architect-Linux-x86_64-1.0.1.deb` — recommended for the SP-404 MK2 USB link (udev rule included): `sudo apt install ./…deb`.
- `SP-Architect-Linux-x86_64-1.0.1.tar.gz` — portable folder.
- `99-sp-architect.rules` — udev rule to install manually with the AppImage.

Known Linux limitations: SP-555 MIDI uses the macOS-only native bridge (Web MIDI depends on the distribution/ALSA), the app is unsigned, and hardware USB/MIDI still needs tester validation.

Source code (desktop + Android, GPL-3.0-or-later): [sound-sculpture/SP-Architect-App](https://github.com/sound-sculpture/SP-Architect-App).

## Screenshots

Real captures from the app, each module on a real card or project.

| | |
|---|---|
| ![SP-404 MK2](screenshots/05-mk2-set.png) | **SP-404MK2** — a live set loaded from a project: pad names, levels, tempo per pad, bus, mute and link groups. |
| ![SP-404 OG](screenshots/01-sp404og-set.png) | **SP-404 OG** — a CompactFlash card read from disk, waveforms and gate/loop flags restored. |
| ![SP-303](screenshots/02-sp303-set.png) | **SP-303** — an original card opened, samples and pad layout rebuilt. |
| ![SP-404SX/A](screenshots/03-sp404sxa-set.png) | **SP-404SX / A** — a full set from a card, 10 banks, storage gauge. |
| ![SP-555](screenshots/04-sp555-set.png) | **SP-555** — a real CompactFlash card: 95 of 128 pads, 1 GB used. |
| ![Pad Options](screenshots/06-pad-options.png) | **Pad Options** — waveform, level, pan, pitch, bus, mute group, envelope and the audio tools, in one panel. |
| ![New project](screenshots/07-welcome.png) | **Start** — set name, module, then open a card, create a set or begin from a blank project. |
| ![Chop](screenshots/08-chop.png) | **Chop (MK2)** — slices, keyboard audition and destination pads, in one window. |
| ![MAP](screenshots/10-map.png) | **MAP** — all ten MK2 banks on one screen: filled pads bright, empty pads dimmed. |
| ![Patterns](screenshots/11-mk2-patterns.png) | **Patterns** — the MK2 project: grid, notes per pad, MIDI export, Bounce, MULTIPAD — also editable locally on iPhone/iPad. |
| ![Screens](screenshots/12-mk2-screens.png) | **Screens** — six 128 × 64 images, pixel drawing, image import, send to the machine. |
| ![Storage](screenshots/13-mk2-storage.png) | **USB storage** — the machine's 16 projects with name, sample count and size; rename, delete, copy. |

*The pattern and screen editors now also work locally on iPhone/iPad; captures
from those devices are coming.*

## Overview (PDF)

Same content as this page, made to read or share offline:

- [SP-Architect-1.0.0-FR.pdf](SP-Architect-1.0.0-FR.pdf) — français, 19 pages
- [SP-Architect-1.0.0-EN.pdf](SP-Architect-1.0.0-EN.pdf) — English, 19 pages

## What it does

Common to every module — **SP-303, SP-404 (OG), SP-404SX / A, SP-404MK2 and SP-555**:

- **decode and import the machine's own cards**: open a real SD, CompactFlash or SmartMedia card (or a copy of it) and rebuild the set — samples, names, pad parameters, banks;
- prepare and organise a set, bank by bank, with notes, tempo and levels;
- edit every pad parameter of the machine (volume, pan, pitch, loop/gate, filter, AHR, routing…);
- drop **many files at once** — they fill the free pads in order;
- import WAV/AIFF/MP3/FLAC, resample and convert to the machine's own format;
- **drag a pad out** to the Finder, the desktop or a DAW track and get the WAV back;
- detect a sample's **BPM and key**, then follow the project tempo per pad;
- export to a card folder, a ZIP, or a self-contained project file.

### SP-404MK2 only

- **LOCAL / LIVE** link over USB: LOCAL keeps the app independent, LIVE mirrors the machine project;
- **Chop**: cut a sample into slices (time, level or transients), audition each one, create the pads in one go;
- pattern editor: read, edit, write and export patterns (MIDI, Bounce, MULTIPAD);
- screen editor: startup animation and screen saver, with a library of sets.

## Part by part

### 1. Set preparation (every module)

The pad grid is the workspace: one bank at a time, every pad showing the sample
name, level, pan, playback flags (gate/loop/reverse), and for the MK2 its bus,
mute group and tempo. Drag a pad to move it, drop files straight onto a pad,
or drop many files at once to spread them over the free pads of a bank.

A project file keeps the whole set together (pads, parameters, notes, tempo)
so a set can be prepared offline, duplicated for a variation, or archived.

### 2. Audio conversion (every module)

Import WAV, AIFF, MP3 or FLAC. Each module gets its own converter, so what you
drop is resampled, converted and named the way the machine expects — not just
copied as a WAV with a different extension.

### 3. Card reading (every module)

Open a real card (SD, CompactFlash, SmartMedia) or a card image already copied
to disk. The app reads the card structure and rebuilds the project: samples,
names, pad parameters, banks. Nothing is written back until you ask for it.

### 4. Export (every module)

- **Card folder** — the exact tree the machine expects, ready to copy.
- **ZIP** — the same tree in one archive, for backups and sharing presets.
- **Project file** — the app's own format, to reopen the set later.

Every write is a deliberate action, with a progress indicator; a card is never
modified in the background.

### 5. SP-303 and SP-404 (OG)

The two machines no other tool covers. Card structures (`SMPINFO0`,
`WVCINFO0`) are read and written, and samples are converted to the original
formats. Pad parameters can be edited once the card is open.

### 6. SP-404SX / A

Samples plus `PAD_INFO.BIN` are supported, with the SX/A conversion. Patterns
are **not** implemented yet — this is stated up front in the app and in the
release notes.

### 7. SP-404MK2

- **LOCAL / LIVE over USB** — LOCAL keeps the app independent; LIVE mirrors the
  machine project, with explicit refresh and verification after every write.
- **Patterns** — read, edit on a piano-roll style grid, write back, and export
  (MIDI file, Bounce to a pad, MULTIPAD to a bank, with pitch/sync/volume/pan).
- **Screens** — startup animation and screen saver, editable and stored in a
  library, exported as BMP or written to the machine.
- **Storage** — browse the MK2 storage, import from it, export to it.

### 8. SP-555

Card reading and writing, sample conversion (64-window format), and the same
set preparation as the other modules.

## Status

- macOS, Windows and Linux: **1.0.1** (maintenance rebuild of 1.0.0; corrected About/licence/credits).
- iPhone and iPad: **TestFlight public beta** — editor/librarian, plus MK2 patterns and screens edited locally (no machine, no USB link: iOS does not expose the serial port).
- Linux x64: **1.0.1** (AppImage / `.deb` / `.tar.gz`); hardware USB/MIDI validation still in progress.
- Android: **1.0.0-v14** — signed APK (Android 7.0+), MK2 USB link over OTG; validated on a Nothing Phone (1) + SP-404MKII.

Known limits:

- SP-404MK2 USB link is unavailable on iPhone/iPad by design (iOS has no CDC-ACM access); on Android it requires a USB OTG cable;
- SP-404SX / A patterns are not implemented (samples and `PAD_INFO.BIN` are);
- Windows builds are not code-signed;
- Linux builds are unsigned, and SP-555 MIDI depends on the distribution's Web MIDI / ALSA setup.

## Credits

Thanks to the beta testers: **Owae.ga (thank you A LOT)**, Vinyl Sim Collective, 97Specials, Annawak, Flanders, Jesus Crise, Just Charly Brown, Mayaewk, Tohaj, Tsy and Zenover.

The SP-404 MK2 USB protocol implementation is based on [TuscanPL/SparkyMK2](https://github.com/TuscanPL/SparkyMK2) (GPL-3.0-or-later); other format notes and acknowledgements are in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## Privacy

No data is collected. See [PRIVACY.md](PRIVACY.md).

## License

Desktop (macOS, Windows, Linux) and Android are free software under the **GNU
GPL v3.0 or later** — see [LICENSE.md](LICENSE.md) and the source repository
[sound-sculpture/SP-Architect-App](https://github.com/sound-sculpture/SP-Architect-App).
The iOS/App Store app is maintained separately.
