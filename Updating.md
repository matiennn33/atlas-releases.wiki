# Updating

## From inside the app

ATLAS checks this repository's [Releases](https://github.com/matiennn33/atlas-releases/releases) when it starts. When a newer version is out it says **"ATLAS x.y.z is available"** with two choices:

- **Download update**: downloads the new installer in the background.
- **Later**: nothing happens until the next start.

Once the download is done, choose **Restart and install**, or simply quit ATLAS and it installs on the way out.

Nothing downloads without your say-so. Every update is signed with ATLAS's own update key, and the app refuses to install one whose signature does not verify for the announced version.

The in-app updater works from version 0.1.1 onwards. On 0.1.0, install the newest version by hand once.

## By hand

Download the newest [`ATLAS-Setup.exe`](https://github.com/matiennn33/atlas-releases/releases/latest/download/ATLAS-Setup.exe) and run it over the installed version. You do not need to uninstall first: your sessions, layouts and settings stay.

## What changed

Every release has its notes on the [Releases](https://github.com/matiennn33/atlas-releases/releases) page, and the full history is in the [Changelog](https://github.com/matiennn33/atlas-releases/blob/main/CHANGELOG.md). The version you are running is shown in **Settings ▸ Engine ▸ Version**.
