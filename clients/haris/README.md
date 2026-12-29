# Haris

- **Client code:** `pos-865vmwhx`
- **Channel:** stable

## Updates

| Version | Date | Client code | Changes | Download |
|---|---|---|---|---|
| 0.10.15 | 2026-12-29 | `pos-865vmwhx` | Update now downloads in the background and no longer stops when the browser drops the request; scheduled updates run in the background; live download status (MB, speed, time left, attempt, stall reason) and clear phase labels | [StandalonePOS-0.10.15-win-x64.zip](https://github.com/HarisMughal46/POS-Updates/releases/download/v0.10.15/StandalonePOS-0.10.15-win-x64.zip) · [Offline update bundle](https://github.com/HarisMughal46/POS-Updates/releases/download/v0.10.15/StandalonePOS-0.10.15-update.zip) |
| 0.10.14 | 2026-12-29 | `pos-865vmwhx` | Cancel button for an in-progress update download; partial download kept and resumed with Update now | [StandalonePOS-0.10.14-win-x64.zip](https://github.com/HarisMughal46/POS-Updates/releases/download/v0.10.14/StandalonePOS-0.10.14-win-x64.zip) · [Offline update bundle](https://github.com/HarisMughal46/POS-Updates/releases/download/v0.10.14/StandalonePOS-0.10.14-update.zip) |
| 0.10.13 | 2026-12-29 | `pos-865vmwhx` | Automatic retry and resume for stalled update downloads; stuck update reset; updater hosting and full restore fixes; automatic configuration loading and preserved web.config settings; optional separate IIS folder app-iis; updates managed from Run.bat only | [StandalonePOS-0.10.13-win-x64.zip](https://github.com/HarisMughal46/POS-Updates/releases/download/v0.10.13/StandalonePOS-0.10.13-win-x64.zip) · [Offline update bundle](https://github.com/HarisMughal46/POS-Updates/releases/download/v0.10.13/StandalonePOS-0.10.13-update.zip) |
| 0.10.12 | 2026-12-29 | `pos-865vmwhx` | Fixes updates being silently undone by startup recovery; verifies the installed version after every update; updates shown to Administrators only | [StandalonePOS-0.10.12-win-x64.zip](https://github.com/HarisMughal46/POS-Updates/releases/download/v0.10.12/StandalonePOS-0.10.12-win-x64.zip) · [Offline update bundle](https://github.com/HarisMughal46/POS-Updates/releases/download/v0.10.12/StandalonePOS-0.10.12-update.zip) |

## Files in this folder

- [manifest.json](manifest.json): signed 0.10.15 update manifest (zip link, size, SHA-256, targets).
- [manifest.sig](manifest.sig): signature of `manifest.json`.
- [channel-stable-index.json](channel-stable-index.json) / [channel-stable-index.sig](channel-stable-index.sig): copy of the signed stable channel index that points to 0.10.15.
- Release page: [v0.10.15](https://github.com/HarisMughal46/POS-Updates/releases/tag/v0.10.15)
- Offline USB bundle: [StandalonePOS-0.10.15-update.zip](https://github.com/HarisMughal46/POS-Updates/releases/download/v0.10.15/StandalonePOS-0.10.15-update.zip)

Zip SHA-256: `1c0af4fee552bea78adf56f6637f215f0d45a9ec7104cb9e7f80e47e8a96907d`
