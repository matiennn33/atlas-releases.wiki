# Installation

## Requirements

| | |
|---|---|
| **System** | Windows 10 or 11, 64-bit. There is no macOS, Linux, phone or tablet version. |
| **Disk** | About 1 GB installed, plus the sessions you download (a race weekend with telemetry is a few hundred MB). |
| **Live timing and new sessions** | Your own active **F1 TV** subscription, signed in inside the app. Sessions already on your computer replay and analyse without it. See [[F1 TV sign-in]]. |
| **Network** | Only to Formula 1's live timing and archive, the Jolpica results archive, Open-Meteo weather and the FIA documents site. ATLAS has no servers of its own. |

## Install

1. **[Download `ATLAS-Setup.exe`](https://github.com/matiennn33/atlas-releases/releases/latest/download/ATLAS-Setup.exe)** (about 300 MB). The link always points at the newest release.
2. Run it. It installs for your Windows user only, needs no administrator rights, and adds ATLAS to the Start menu and the desktop.
3. Open ATLAS. The home page already shows the next race weekend; choose a weekend and a session to start.

### "Windows protected your PC"

The installer is not yet signed with a paid publisher certificate, so **Windows SmartScreen** may stop it the first time. Choose **More info**, then **Run anyway**. The message means only that the publisher is not yet known to Microsoft. If you want to be sure the file is the one published here, check its hash first (below).

## Verify the download

Every release lists the SHA-256 of its installer in its notes. In PowerShell, from the folder you downloaded to:

```powershell
Get-FileHash .\ATLAS-Setup.exe -Algorithm SHA256
```

The hash printed must match the one in the [release notes](https://github.com/matiennn33/atlas-releases/releases/latest). If it does not, delete the file and download it again.

## Where it goes

| | |
|---|---|
| App | `%LOCALAPPDATA%\Programs\ATLAS\` |
| Sessions, layouts, transcripts | `%APPDATA%\ATLAS Telemetry\atlas_data\` |
| Logs | `%APPDATA%\ATLAS Telemetry\logs\` |

More in [[Data and privacy]].

## Uninstall

Remove ATLAS from **Windows Settings ▸ Apps ▸ Installed apps**. Uninstalling removes the app and leaves your data folder in place, so a reinstall finds your sessions and layouts again. To remove everything, also delete `%APPDATA%\ATLAS Telemetry\` afterwards.
