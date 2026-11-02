# Data and privacy

**No ATLAS account. No analytics. No telemetry about you.** Everything ATLAS shows is computed and stored on your own computer. ATLAS has no servers of its own.

## Where your data lives

| | Folder | Open it from |
|---|---|---|
| App | `%LOCALAPPDATA%\Programs\ATLAS\` | |
| Sessions, layouts, transcripts | `%APPDATA%\ATLAS Telemetry\atlas_data\` | *File ▸ Open Data Folder*, or **Settings ▸ Engine ▸ Data folder** |
| Logs | `%APPDATA%\ATLAS Telemetry\logs\` | *File ▸ Open Logs Folder* |

Uninstalling leaves the data folder in place, so a reinstall finds your library again. Delete the folder by hand to remove everything.

## What ATLAS connects to

From your computer, and only to:

| Source | For |
|---|---|
| Formula 1 live timing and its archive | Live sessions and session downloads, read through [FastF1](https://github.com/theOehrly/Fast-F1) for every session since 2018 |
| formula1.com | Your [[F1 TV sign-in]] |
| [Jolpica](https://github.com/jolpica/jolpica-f1) | Results and standings back to 1950 |
| [Open-Meteo](https://open-meteo.com) | Weather at the circuit |
| FIA documents site | Stewards' decisions and technical bulletins |
| This repository | Checking for a new version at start-up ([[Updating]]) |

## What stays on your computer

- **Your F1 TV sign-in.** The token and the formula1.com session are stored locally and sent only to Formula 1. Signing out deletes both.
- **Team radio transcripts and Listen captions.** Written by a speech model running on your computer; no audio leaves it.
- **Share cards.** Drawn locally; nothing is uploaded ([[Sharing]]).

The full policy: [atlasf1.app/privacy](https://atlasf1.app/privacy).
