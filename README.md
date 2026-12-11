# Yonto Player

Yonto Player is the library player for the videos you own, on Android TV and Google TV, Android phones and tablets, Windows, the Mac and Linux: your [Jellyfin](https://jellyfin.org), [Plex](https://www.plex.tv) or [Emby](https://emby.media) server, and the video files on a NAS (SMB or WebDAV), a USB drive or a folder.
The iPhone, iPad and Apple TV apps and Google Play are coming soon.
Bought once, with no account, and apart from a small demo library of open films and how-to clips, it provides no content: you bring your own.

This repository holds the releases and takes bug reports and feature requests.
The apps' source is not here; the plugin SDK and the CLI are, under MIT, in [yonto-app/yonto-player-plugins](https://github.com/yonto-app/yonto-player-plugins), and the self-hosted Sync server is in [yonto-app/yonto-player-sync-server](https://github.com/yonto-app/yonto-player-sync-server).

- **Your files as a library, no server needed.** Point it at a NAS share, a USB drive or a folder and it turns your videos into Films and Series with posters and descriptions — from your own `poster.jpg` and `.nfo` files first, then looked up online for free, with **Wrong title?** to fix a match. Nothing in your folders is renamed or moved.
- **Set up from your phone.** The TV shows a QR code, and you type the server address and password on your phone instead of with the remote. What you type is encrypted on your phone, the relay only passes it on, and nothing is saved until you confirm on the TV.
- **Made for the remote.** Back returns you to the card you left, Continue playing and your launcher's Watch Next row pick up where you stopped, and one Search spans every source you have.
- **Plays the formats other players give up on.** MKV, AVI, WMV, RMVB and the main film of a Blu-ray or DVD ISO; decodes AC3, E-AC-3, DTS and TrueHD audio on devices that lack them; and plays Dolby Vision profile 5 in the right colours instead of green and purple on Android devices without a Dolby Vision decoder, Windows and Linux.
- **Cast from Android phones and tablets.** Cast to Chromecast, AirPlay receivers and DLNA TVs from one app, with on-the-fly repackaging and audio conversion free.
- **No account, no ads, no analytics in the apps.** Your history and settings stay on the device unless you turn on end-to-end encrypted Sync (Pro).

Free with one source of your own. Pro is one payment, no subscription, for up to five devices (TVs, phones, tablets and computers together), lifting the source limit and adding cloud drives (OneDrive, Dropbox, Box), watch profiles, offline downloads on Android phones and tablets, Sync (beta), subtitle search with your own key, cast video re-encode and plugins. Try Pro free for 7 days in the Android and Windows apps, once per device, with no payment details: see [pricing](https://player.yonto.app/pricing/).

## Download

Each [release](https://github.com/yonto-app/yonto-player-releases/releases) carries the Android APKs, Windows MSI, Mac disk image and Linux AppImage (or for a platform-specific release, that platform's file); take each from the newest release that has it:

- `Yonto-AndroidTV-vX.Y.Z.apk` for Android TV and Google TV, Android 8.0 or later.
- `Yonto-Phone-vX.Y.Z.apk` for Android phones and tablets.
- `Yonto-Windows-x64-vX.Y.Z.msi` for Windows 10 and 11 on a 64-bit PC (preview). Installs for your Windows account alone, with no administrator, and updates itself.
- `Yonto-Mac-arm64-vX.Y.Z.dmg` for a Mac with Apple silicon (M1 or later) and macOS 13 or later (preview). Drag it to Applications.
- `Yonto-Linux-x64-vX.Y.Z.AppImage` for 64-bit x86 Linux (preview). Updates itself from each release.

To link to Yonto Player, use these addresses, each of which always downloads the newest release: [Android TV](https://player.yonto.app/download/latest/Yonto-AndroidTV.apk), [Android phone and tablet](https://player.yonto.app/download/latest/Yonto-Phone.apk), [Windows](https://player.yonto.app/download/latest/Yonto-Windows-x64.msi), [Mac](https://player.yonto.app/download/latest/Yonto-Mac-arm64.dmg) and [Linux](https://player.yonto.app/download/latest/Yonto-Linux-x64.AppImage).

On a TV, the quickest way is the Downloader app: enter code **`9188303`** or type `player.yonto.app/tv` to fetch the latest TV APK ([Install on Android TV](https://player.yonto.app/docs/install-on-android-tv/)).
On Windows, [Yonto Player in the Microsoft Store](https://apps.microsoft.com/detail/9NXTKB7ZMTSM?mode=direct) installs with nothing to confirm and updates automatically; the MSI is unsigned, so SmartScreen may say "Windows protected your PC" — choose **More info**, then **Run anyway** ([Install on Windows](https://player.yonto.app/docs/install-on-windows/)).
On a Mac, [Install on a Mac](https://player.yonto.app/docs/install-on-mac/) covers the first open; on Linux, [Install on Linux](https://player.yonto.app/docs/install-on-linux/) covers making the AppImage executable.
Then [Getting started](https://player.yonto.app/docs/getting-started/) takes you through the demo library and your first source.

## Help and community

- [Website & Docs](https://player.yonto.app/docs/) and [Troubleshooting](https://player.yonto.app/docs/troubleshooting/).
- [Report a problem or ask for a feature](https://github.com/yonto-app/yonto-player-releases/issues/new/choose).
- [Discord](https://discord.gg/zeb8QBbTAT) · [Telegram (中文)](https://t.me/yontoplayer_chat) · [Support](https://player.yonto.app/support/) (`support@yonto.app`).

Jellyfin, Plex, Emby, Dolby, DTS, Chromecast and AirPlay are trademarks of their owners; Yonto Player is not affiliated with or endorsed by them.
