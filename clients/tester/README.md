# Tester

- **Client code:** `pos-rr3t2kv8`
- **Channel:** stable

## Updates

| Version | Date | Client code | Changes | Download |
|---|---|---|---|---|
| 0.10.16 | 2026-12-31 | `pos-rr3t2kv8` | Multi-branch (branches, HQ as main branch, interbranch transfers, branch reports and comparison, branch sync and sync status); Barcode/QR (EAN-13, EAN-8, UPC-A, Code 39, ITF-14, QR, DataMatrix, Label Templates, label printing from Products and GRN, QR scan at POS, optional receipt QR); fixes | [StandalonePOS-0.10.16-win-x64.zip](https://github.com/HarisMughal46/POS-Updates/releases/download/v0.10.16/StandalonePOS-0.10.16-win-x64.zip) · [Offline update bundle](https://github.com/HarisMughal46/POS-Updates/releases/download/v0.10.16/StandalonePOS-0.10.16-update.zip) |
| 0.10.15 | 2026-12-29 | `pos-rr3t2kv8` | Update now downloads in the background and no longer stops when the browser drops the request; scheduled updates run in the background; live download status (MB, speed, time left, attempt, stall reason) and clear phase labels | [StandalonePOS-0.10.15-win-x64.zip](https://github.com/HarisMughal46/POS-Updates/releases/download/v0.10.15/StandalonePOS-0.10.15-win-x64.zip) · [Offline update bundle](https://github.com/HarisMughal46/POS-Updates/releases/download/v0.10.15/StandalonePOS-0.10.15-update.zip) |
| 0.10.14 | 2026-12-29 | `pos-rr3t2kv8` | Cancel button for an in-progress update download; partial download kept and resumed with Update now | [StandalonePOS-0.10.14-win-x64.zip](https://github.com/HarisMughal46/POS-Updates/releases/download/v0.10.14/StandalonePOS-0.10.14-win-x64.zip) · [Offline update bundle](https://github.com/HarisMughal46/POS-Updates/releases/download/v0.10.14/StandalonePOS-0.10.14-update.zip) |
| 0.10.13 | 2026-12-29 | `pos-rr3t2kv8` | Automatic retry and resume for stalled update downloads; stuck update reset; updater hosting and full restore fixes; automatic configuration loading and preserved web.config settings; optional separate IIS folder app-iis; updates managed from Run.bat only | [StandalonePOS-0.10.13-win-x64.zip](https://github.com/HarisMughal46/POS-Updates/releases/download/v0.10.13/StandalonePOS-0.10.13-win-x64.zip) · [Offline update bundle](https://github.com/HarisMughal46/POS-Updates/releases/download/v0.10.13/StandalonePOS-0.10.13-update.zip) |
| 0.10.12 | 2026-12-29 | `pos-rr3t2kv8` | Fixes updates being silently undone by startup recovery; verifies the installed version after every update; updates shown to Administrators only | [StandalonePOS-0.10.12-win-x64.zip](https://github.com/HarisMughal46/POS-Updates/releases/download/v0.10.12/StandalonePOS-0.10.12-win-x64.zip) · [Offline update bundle](https://github.com/HarisMughal46/POS-Updates/releases/download/v0.10.12/StandalonePOS-0.10.12-update.zip) |
| 0.10.11 | 2026-12-28 | `pos-rr3t2kv8` | Permanent Run.bat vs IIS hosting detection fix; safe wwwroot folder copy; automatic cleanup of lingering API processes; partial-failure restore safety | [StandalonePOS-0.10.11-win-x64.zip](https://github.com/HarisMughal46/POS-Updates/releases/download/v0.10.11/StandalonePOS-0.10.11-win-x64.zip) · [Offline update bundle](https://github.com/HarisMughal46/POS-Updates/releases/download/v0.10.11/StandalonePOS-0.10.11-update.zip) |
| 0.10.10 | 2026-12-28 | `pos-rr3t2kv8` | IIS update fix: files are swapped inside the app folder instead of moving it; health check fix after swap; old Update Failed message clears automatically; update screens, banner and offline page in English only | [StandalonePOS-0.10.10-win-x64.zip](https://github.com/HarisMughal46/POS-Updates/releases/download/v0.10.10/StandalonePOS-0.10.10-win-x64.zip) · [Offline update bundle](https://github.com/HarisMughal46/POS-Updates/releases/download/v0.10.10/StandalonePOS-0.10.10-update.zip) |
| 0.10.9 | 2026-12-28 | `pos-rr3t2kv8` | Windows PowerShell 5.1 signature verification and updater script syntax fix; IIS detached updater, file-lock retries and port detection; Update.bat pauses on errors; animated update loader with elapsed timer and 2-minute timeout fallback | [StandalonePOS-0.10.9-win-x64.zip](https://github.com/HarisMughal46/POS-Updates/releases/download/v0.10.9/StandalonePOS-0.10.9-win-x64.zip) · [Offline update bundle](https://github.com/HarisMughal46/POS-Updates/releases/download/v0.10.9/StandalonePOS-0.10.9-update.zip) |
| 0.10.8 | 2026-12-28 | `pos-rr3t2kv8` | SAP-style Tax Groups Setup with Pakistan defaults; 7 POS default reports (Selection Criteria + Register Book); 5 default Price Lists with auto-populated products and SAP grid; searchable Code + Name dropdown; Disassembly Relationship Map; Global Keyboard Quick Search; SuperAdmin editable role permissions | [StandalonePOS-0.10.8-win-x64.zip](https://github.com/HarisMughal46/POS-Updates/releases/download/v0.10.8/StandalonePOS-0.10.8-win-x64.zip) |

## Files in this folder

- [manifest.json](manifest.json): signed 0.10.16 update manifest (zip link, size, SHA-256, targets).
- [manifest.sig](manifest.sig): signature of `manifest.json`.
- [channel-stable-index.json](channel-stable-index.json) / [channel-stable-index.sig](channel-stable-index.sig): copy of the signed stable channel index that points to 0.10.16.
- Release page: [v0.10.16](https://github.com/HarisMughal46/POS-Updates/releases/tag/v0.10.16)
- Offline USB bundle: [StandalonePOS-0.10.16-update.zip](https://github.com/HarisMughal46/POS-Updates/releases/download/v0.10.16/StandalonePOS-0.10.16-update.zip)

Zip SHA-256: `d97db110ab20f2df9ba4d11d66bd428cd0f86835a260446a16266af872ed7030`
