# Turntable

A record player for your Android phone. One record and one tonearm: drop the needle anywhere
on the album, drag the arm to move through it, and lift it to pause. It plays music saved on the
phone, Spotify albums through the Spotify app, Jellyfin and Subsonic servers, and albums opened
from NFC tags.

This repository holds the signed app only. Each release has one APK, signed with the same key,
so every update installs over the last one.

## Install with Obtainium (updates come by themselves)

1. Install [Obtainium](https://github.com/ImranR98/Obtainium/releases) and open it.
2. Tap **Add app**, paste `https://github.com/am4kat/Turntable-Releases` and tap **Add**.
3. Tap **Install**. Android asks once to let Obtainium install apps; allow it.

Obtainium checks for new versions and offers each update. To install by hand instead, download
the APK from the latest release on this page and open it.

Play Protect may say it doesn't recognise the app, since it isn't from the Play Store. Choose
**More details > Install anyway**.

## Spotify

Spotify needs Premium to play whole albums, and each person uses their own Spotify developer
app (it's free):

1. At developer.spotify.com/dashboard, create an app and tick both **Web API** and **Android**.
2. Enter the redirect URI `app.turntable://spotify-callback`, the package `app.turntable` and
   this SHA-1: `97:68:8B:F3:A8:E5:6E:45:65:90:1E:54:DC:4A:B2:FD:3C:EF:A5:95`.
3. In Turntable, open Settings > Music > Add a source > Spotify, paste the app's Client ID and sign in.

## Checking the signature

Every APK here is signed with the key whose SHA-256 is
`B6:D1:F4:94:3E:3A:37:C5:F6:29:BE:31:8E:4B:EF:7A:FC:70:37:D2:2B:A6:6A:E4:32:9E:1C:35:0E:DA:BC:31`.
