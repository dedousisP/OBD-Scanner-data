# OBD Scanner: downloads and data updates

Car diagnostics for ELM327 OBD-II adapters, for **Windows** and **Android**.

## Download

Open **[Releases](../../releases)** and pick the newest `v…` release:

| File | For |
|---|---|
| `OBDScanner-<version>-setup.msi` | Windows 10/11 installer. Windows may say "Windows protected your PC" because the installer isn't code-signed yet: click **More info → Run anyway**. |
| `OBDScanner-<version>-portable.zip` | Windows without installing: unzip and run `OBD Scanner.exe`. |
| `OBDScanner-<version>.apk` | Android 8 or newer. Allow "install unknown apps" for your browser or file manager. |

## Data updates

Releases tagged `data-…` contain **data packs** (`.obdpack`): newer fault-code descriptions, car profiles and manufacturer data. The apps find them with **Settings → Data updates → Check for updates**, or you can download a pack and use **Import from file…**.

Packs are signed. The apps refuse any pack that wasn't signed by the publisher or was changed. Packs hold data only, never programs.

## Crash reports

If the app closes unexpectedly, it asks at the next start whether to send a report. If you agree, it opens a pre-filled issue here, which you check and submit yourself. Reports contain the app and system versions and the error, never car data.

## Safety

The app reads and explains; anything that changes the car (clearing codes, tests, coding) needs your confirmation, and coding is backed up first. It never flashes or remaps engine software and never bypasses emissions or immobiliser systems. Use it at your own risk.
