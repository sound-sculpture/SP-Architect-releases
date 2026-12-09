# SP Architect 1.0.0 — desktop final

Build `B875o4-A` · 9 December 2026

Desktop **live-set manager and librarian** for the Roland **SP-303**, **SP-404 (OG)**,
**SP-404SX / A**, **SP-404MK2** and **SP-555** — plus the **iPad** editor on TestFlight.

This is the first stable desktop release. The iPhone/iPad TestFlight beta remains on
build 59; the Mac App Store build 8 is not submitted yet.

---

## Français

### Téléchargements

| Plateforme | Fichier | Notes |
|---|---|---|
| macOS 11+ (Apple Silicon + Intel) | `SP-Architect-macOS-universal.dmg` | Signé Developer ID, **notarié et agrafé** : aucun avertissement au lancement. |
| Windows 10/11 x64 | `SP-Architect-Windows-x64-portable.zip` | Portable, sans installateur. Non signé : SmartScreen affiche un avertissement → *Informations complémentaires → Exécuter quand même*. |

SHA-256 :

```
bfe7e8253d5fab5049796bd22eef69ae9f43aba6b0fe95aa9a6eeec45b3977b2  SP-Architect-macOS-universal.dmg
8311d77bd762030baf576e3390444481357f354ea3c97b203df1266f3d6be27e  SP-Architect-Windows-x64-portable.zip
```

### Ce qui change depuis la bêta.9

- **macOS universel** : un seul DMG pour Apple Silicon et Intel, signé, notarié et agrafé.
- **Icône macOS** : l'application utilise enfin l'icône SP Architect, plus celle d'Electron.
- **Windows — correction ZIP et `.spa`** : l'écriture de fichiers volumineux
  repartait à l'offset 0 à chaque bloc de 4 Mo ; l'archive ZIP ou `.spa` produite
  était tronquée, sans répertoire central. Les blocs utilisent maintenant la
  position absolue du fichier. L'export ZIP et la sauvegarde/restauration `.spa`
  sont validés sur carte SX.
- **À propos** : la version affichée est **1.0.0**.
- **Icône Windows** : l'icône SP Architect est injectée dans `SP Architect.exe`
  et dans la fenêtre (plus l'icône Electron).

### Validé sur machine

- Imports : SP-303, SP-404 OG, SP-404 SX/A, SP-555, MK2 (dossier et `.spa`).
- Exports ZIP et Write carte / Open Card.
- Projets `.spa` volumineux (2,7 Go) : ouverture et sauvegarde.
- SP-404 MK2 en USB : liste des projets, LIVE, envoi d'un pad, patterns et écriture carte.
- macOS : Gatekeeper `accepted / Notarized Developer ID`.
- Windows : lancement, icône, ZIP, `.spa`, carte, MK2 USB.

### Limites connues

- SP-404 SX/A : samples et réglages gérés, **patterns pas encore**.
- Windows : l'exécutable n'est pas signé ; SmartScreen prévient au premier lancement.
- iPhone/iPad : pas de lien USB MK2 (iOS n'expose pas le port série).
- Les très grosses cartes et les combinaisons inhabituelles restent à surveiller.

Les versions précédentes (bêta.9, etc.) restent disponibles dans
[Releases](https://github.com/sound-sculpture/SP-Architect-releases/releases)
pour revenir en arrière.

---

## English

### Downloads

| Platform | File | Notes |
|---|---|---|
| macOS 11+ (Apple Silicon + Intel) | `SP-Architect-macOS-universal.dmg` | Developer ID signed, **notarised and stapled**: it opens without any warning. |
| Windows 10/11 x64 | `SP-Architect-Windows-x64-portable.zip` | Portable, no installer. Unsigned: SmartScreen warns → *More info → Run anyway*. |

SHA-256:

```
bfe7e8253d5fab5049796bd22eef69ae9f43aba6b0fe95aa9a6eeec45b3977b2  SP-Architect-macOS-universal.dmg
8311d77bd762030baf576e3390444481357f354ea3c97b203df1266f3d6be27e  SP-Architect-Windows-x64-portable.zip
```

### Changes since beta.9

- **Universal macOS app**: one DMG for Apple Silicon and Intel, signed, notarised
  and stapled.
- **macOS icon**: the app now ships the SP Architect icon instead of Electron's.
- **Windows ZIP and `.spa` fix**: large multi-chunk writes restarted at offset 0
  for every 4 MB block, producing a truncated archive without a central
  directory. Chunks now use the file's absolute position. ZIP export and `.spa`
  save/restore are validated on an SX card.
- **About**: displays version **1.0.0**.
- **Windows icon**: the SP Architect icon is embedded in `SP Architect.exe` and
  used by the window.

### Tested on hardware

- Imports: SP-303, SP-404 OG, SP-404 SX/A, SP-555, MK2 (folder and `.spa`).
- ZIP exports and Write card / Open Card.
- Large `.spa` projects (2.7 GB): open and save.
- SP-404 MK2 over USB: project list, LIVE, single-pad send, patterns and card write.
- macOS: Gatekeeper `accepted / Notarized Developer ID`.
- Windows: launch, icon, ZIP, `.spa`, card, MK2 USB.

### Known limits

- SP-404 SX/A: samples and settings are supported, **patterns are not**.
- Windows: the executable is not code-signed; SmartScreen warns on first launch.
- iPhone/iPad: no MK2 USB link (iOS does not expose the serial port).
- Very large cards and unusual combinations still need watching.

Previous versions (beta.9 and earlier) remain available in
[Releases](https://github.com/sound-sculpture/SP-Architect-releases/releases)
for rollback.
