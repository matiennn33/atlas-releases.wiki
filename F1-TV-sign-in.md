# F1 TV sign-in

## Why ATLAS asks for it

Formula 1 serves its live timing feed only to a signed-in F1 TV subscriber, and asks for the same sign-in to download a past session from its archive. ATLAS uses **your own** F1 TV subscription, on your computer. It does not sell, share or proxy access.

You need it for:

- following a session **live** on the [[Pitwall]];
- **downloading** a session you do not have on your computer yet (by hand, or with *Download new sessions automatically*);
- the onboard camera and broadcast windows.

You do not need it for anything already on your computer: replays, [[Analyze]], results, standings and the rest work without it.

## Signing in

1. Open **Settings ▸ Live timing ▸ F1 TV account**.
2. Choose **Sign in to F1 TV**. A formula1.com window opens; sign in there as you would on the website.
3. The window closes and the account row reads **Signed in**, with the plan and the date the current token is valid until.

Your password is typed into formula1.com's own page, never into ATLAS.

## Staying signed in

F1 TV's sign-in token lasts about four days. Since version 0.1.8 ATLAS keeps your formula1.com session on your computer and, when the token has less than a day left, fetches a new one in the background. In practice you sign in once and live timing keeps working from weekend to weekend.

If formula1.com wants your password again (after a password change, or when its own session ends), the account row reads **Sign-in expired**. Choose **Sign in again** on the same row.

## Signing out

**Settings ▸ Live timing ▸ F1 TV account ▸ Sign out** asks for confirmation, then deletes both the token and the formula1.com session from your computer.

## What ATLAS does with it

The token and session are stored on your computer only and sent only to Formula 1's own servers. They never reach the app's interface code, and ATLAS has no servers to send them to. See [[Data and privacy]].
