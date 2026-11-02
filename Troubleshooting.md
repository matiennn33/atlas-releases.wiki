# Troubleshooting

## Windows SmartScreen stops the installer

The installer is not yet signed with a paid publisher certificate. Choose **More info**, then **Run anyway**. To be sure the file is genuine, [check its SHA-256](Installation#verify-the-download) against the release notes.

## Live timing asks me to sign in

Open **Settings ▸ Live timing ▸ F1 TV account**.

- **Not signed in**: choose **Sign in to F1 TV**.
- **Sign-in expired**: formula1.com wants your password again. Choose **Sign in again**.

Since 0.1.8 ATLAS renews the sign-in in the background, so this should be rare. If it asks every weekend, make sure you are on the [latest version](Updating). More in [[F1 TV sign-in]].

## A session will not download

- Check you are signed in to F1 TV: Formula 1 asks for it to download sessions.
- A session's data appears in Formula 1's archive some time after it ends. If the session has just finished, try again later.
- If Analyze shows an error, it says why. Choose **Download again** to fetch the full session afresh.

## The timing is ahead of the TV

Set the broadcast delay in seconds in **TV delay** in the Pitwall transport. See [[Pitwall]].

## The update failed to download

Download the newest [`ATLAS-Setup.exe`](https://github.com/matiennn33/atlas-releases/releases/latest/download/ATLAS-Setup.exe) and run it over the installed version. Your sessions and layouts stay. See [[Updating]].

## Shortcuts act while I am doing something else

Turn off **Settings ▸ Keyboard ▸ Single-key shortcuts**. Ctrl+K and Esc keep working. See [[Keyboard shortcuts]].

## Notifications do not arrive

Reminders and *Session is in* work only while ATLAS is running. Turn on **Settings ▸ Notifications ▸ Keep ATLAS in the tray** so closing the window keeps it running, and use **Test notification** to see where they appear. Check also that Windows' own notification settings allow ATLAS.

## Reporting a bug

[Open an issue](https://github.com/matiennn33/atlas-releases/issues) with:

1. what you did;
2. what you expected, and what happened instead;
3. your ATLAS version (**Settings ▸ Engine ▸ Version**);
4. if you can, the latest log from *File ▸ Open Logs Folder*.

Logs are plain text: read through one before attaching it if you want to see what it holds.
