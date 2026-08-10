# Materia Core — releases

Public release feed for **Materia Core**, the Materia realm's desktop client manager for a
WoW 3.3.5a install (patches, mods, addons, config repair, game launch). The source lives in
a private repository; this repo carries the release artifacts and small live-served content:

- `Materia-Core-Setup-X.Y.Z.exe` — Windows NSIS installer
- `*.exe.blockmap` — differential-download map used by the auto-updater
- `latest.yml` — the [electron-updater](https://www.electron.build/auto-update) feed the
  installed app polls (on launch and every 4 hours)
- `SHA256SUMS.txt` — checksums for verifying hand-downloaded installers, with
  `SHA256SUMS.txt.sig` an RSA-SHA256 signature by the release key
  (`materia-release-key.pub`, committed in this repo and as
  `build/materia-release-key.pub` in the source repo)
- `Materia-Core-Setup-Stub.exe` — the seed stub bundled into prepared client folders as
  `Materia Core Setup.exe` (installs the app silently, then hands off)
- `catalog.json` and `weakauras/` — content the installed app fetches live (e.g. the
  Materia-fixed WeakAuras import strings)

Install once from the [latest release](https://github.com/materia-ops/materia-core-releases/releases/latest);
the app keeps itself updated after that. The build is unsigned, so SmartScreen will warn on
first install ("More info" → "Run anyway") — subsequent auto-updates are applied in-app and
verified against the sha512 in `latest.yml`.

Manual verification of a hand-downloaded installer:

```sh
sha256sum -c SHA256SUMS.txt --ignore-missing
openssl dgst -sha256 -verify materia-release-key.pub -signature SHA256SUMS.txt.sig SHA256SUMS.txt
```

(SHA-256 of the key file:
`e7246c9cf5c343687cb43bc8e3340d196ead3e36f35045dc21bc9a03d4979c96`.)

Every file the app itself downloads (game patches, mods, tools) comes from the public
Reforged downloads page and open GitHub repos — see the app's About/README. Nothing here
touches or bypasses Reforged's Premium Patch Manager.
