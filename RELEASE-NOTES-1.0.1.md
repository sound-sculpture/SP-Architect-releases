# SP Architect 1.0.1 — desktop maintenance rebuild (corrected license & attribution)

Desktop **1.0.1** for macOS, Windows and Linux. **No functional change** from 1.0.0: same modules, projects, exports and MK2 USB behaviour. This rebuild only updates the About screen and license/credits.

- About now shows **GPL-3.0-or-later**, the source link, and credits **SparkyMK2 (TuscanPL)** — the SP-404 MK2 USB implementation is based on SparkyMK2 (GPL-3.0-or-later).
- Source code: https://github.com/sound-sculpture/SP-Architect-App — tag `v1.0.1`.
- License: GPL-3.0-or-later (`LICENSE` + `NOTICE`).

## Downloads

| Platform | File |
|---|---|
| macOS 11+ (universal) | `SP-Architect-macOS-universal.dmg` — Developer ID signed, notarised and stapled; Gatekeeper accepted. |
| Windows 10/11 x64 | `SP-Architect-Windows-x64-portable.zip` — portable; unsigned. |
| Linux x64 | `SP-Architect-Linux-x86_64-1.0.1.AppImage` / `.deb` / `.tar.gz` — CI-tested (deb + AppImage smoke). |

## SHA-256

```
d72508dfa893de52d756df9fa6574bba1148a86e12ac7cf01c5f06036a95bedb  SP-Architect-macOS-universal.dmg
038dcde34ba1b5a96569bac52dd4e9d164b76ac4ded389262252c414dd5b72c1  SP-Architect-Windows-x64-portable.zip
5e337c8dd3a72d35b16a1f04d5fd199f861e8f4c0dbd4a056ed6e54c4bb67545  SP-Architect-Linux-x86_64-1.0.1.AppImage
6779d3a8d9b807ec888b60bc3750c480a9d55f38893ff610317ae964ffc814ef  SP-Architect-Linux-x86_64-1.0.1.deb
5797c01c910c5eb51460387311b102496dffe86556f915ed1c88fbce51505f81  SP-Architect-Linux-x86_64-1.0.1.tar.gz
```

## Validation

- macOS: universal `x86_64 arm64`; smoke `window-ready` + `smoke-ok`; Developer ID signature; notarisation Accepted; stapled; Gatekeeper accepted.
- Linux: GitHub Actions Ubuntu 22.04 build; `.deb` installed and udev rule checked; `xvfb` smoke tests for `.deb` and AppImage (`smoke-ok`).
- Windows: ZIP built, exe icon patched, x64 PE and corrected payload verified (not executed on Windows here).
- Regression tests from the shared code: `mk2-regressions.cjs` 36/36, `mk2-selection.test.ts` 5/5, `tsc --noEmit` OK.
