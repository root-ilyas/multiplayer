<p align="center">
  <img src="docs/icon.png" width="120" alt="MultiPlayer icon">
</p>

<h1 align="center">MultiPlayer</h1>

<p align="center">
  A fast video and music player for Android, with YouTube Music built in,<br>
  live audio visualizers, a 300% volume boost and Listen together with friends.
</p>

<p align="center">
  <a href="https://github.com/root-ilyas/multiplayer/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/root-ilyas/multiplayer?label=release&color=2dc9b8"></a>
  <a href="https://github.com/root-ilyas/multiplayer/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/root-ilyas/multiplayer/total?color=2dc9b8"></a>
  <img alt="Android 8.0+" src="https://img.shields.io/badge/Android-8.0%2B-3ddc84">
  <a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/license-proprietary-lightgrey"></a>
</p>

<p align="center">
  <a href="https://github.com/root-ilyas/multiplayer/releases/latest"><b>⬇ Download the latest APK</b></a>
  &nbsp;·&nbsp;
  <a href="https://root-ilyas.vercel.app/mywork/mobile/multi-player">Product page</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/root-ilyas/multiplayer/releases">All versions &amp; release notes</a>
</p>

---

## Screenshots

<p align="center">
  <img src="docs/screenshots/01-now-playing.png" width="24%" alt="Now playing with the fluid visualizer">
  <img src="docs/screenshots/02-online-music.png" width="24%" alt="Online music">
  <img src="docs/screenshots/03-video-player.png" width="24%" alt="Video player">
  <img src="docs/screenshots/04-listen-together.png" width="24%" alt="Listen together">
</p>
<p align="center">
  <img src="docs/screenshots/05-visualizers.png" width="24%" alt="Visualizer styles">
  <img src="docs/screenshots/06-offline-mode.png" width="24%" alt="Offline mode">
  <img src="docs/screenshots/07-library.png" width="24%" alt="Music library">
  <img src="docs/screenshots/08-settings.png" width="24%" alt="Settings">
</p>

## Install

1. Open the [latest release](https://github.com/root-ilyas/multiplayer/releases/latest) on your phone and download **`MultiPlayer-<version>.apk`**.
2. Open the file. Android asks to allow installs from your browser or file manager; allow it once.
3. Tap **Install**.

MultiPlayer needs **Android 8.0 (API 26) or newer**. Updates arrive inside the app (see [Updates](#updates)). What changed in each version is written in that version's release notes.

> This repository is the download and support page for MultiPlayer. The app's source code is not published here.

## What it does

### Video
- Library of the videos on your phone with search, folders, sorting and *Continue watching*.
- Gesture player: swipe for brightness, volume and seeking, double tap to skip, hold for fast playback, pinch to fill the screen.
- Volume boost up to 300% in the video player.
- Offline automatic subtitles (on-device speech recognition with Vosk). Nothing is uploaded.

### Music
- Library built from your files: songs, albums, artists, folders, playlists, podcasts and audiobooks that remember where you stopped.
- Background playback with lock-screen and notification controls, queue, shuffle, repeat, speed, sleep timer, favorites, lyrics.
- **Volume boost for music** from 100% to 300%, with a soft limiter, for quiet recordings.
- **10 live audio visualizers** that react to the music you are playing (fluid blob, bars, circle bars, crossing waves, pulse lines, neon ring, dot rings, hills, LED equalizer, dot matrix). Tap the visualizer to switch.

### Online music
- Search and play from YouTube Music, with a home feed, *Listen again*, history, autoplay suggestions and optional sign-in.
- Download songs (audio or video, in any listed quality) with title, artist, cover and timed lyrics.
- **Offline mode:** with no internet, the online page shows **OFFLINE MODE** and the songs saved on the device, ready to play. You choose how much space the saved-songs cache may use.

### Listen together
- Everyone plays the same song in step. One phone hosts and controls playback.
- **Same Wi-Fi or hotspot:** join with a 4-digit code.
- **Over the internet:** join from anywhere with an 8-character code. Online songs are shared; files stored on the host's phone stay on the local network.

### Updates
MultiPlayer looks for new versions in this repository's [Releases](https://github.com/root-ilyas/multiplayer/releases). A normal update shows a prompt you can close, with *Later* and *Don't show again*. A major update downloads itself and asks you to install it. You can check any time in **Settings → About → Check for updates**. Android will ask once for permission to install updates from MultiPlayer.

## Privacy

- No account is needed. Your files and listening stay on your phone.
- MultiPlayer sends a small **anonymous usage ping** (a random install id, app version, Android version, device type and model, language) so the developer can see roughly how many people use the app. It never includes your IP address, location, accounts, files or what you listen to. You can switch it off in **Settings → About → Share anonymous usage stats**.
- Details: [PRIVACY.md](PRIVACY.md).

## Permissions

| Permission | Why |
|---|---|
| Photos, videos, music and audio (media) | Find and play your own files |
| Internet and network state | Online music, updates, Listen together, offline detection |
| Wi-Fi state and multicast | Find nearby hosts for Listen together on the same Wi-Fi |
| Notifications | Media controls and download progress |
| Foreground service (media playback), wake lock | Keep music playing with the screen off |
| Display over other apps | Optional floating lyrics |
| Install unknown apps | Only to install MultiPlayer updates you approve |

## FAQ

**"App not installed" when updating or installing.** The new APK was signed with a different key than the one on your phone. Uninstall the old version once, then install again.

**Is it on the Play Store?** Not at the moment. Download it from the Releases page.

**Does it play DRM or paid content?** No. It plays files you own and public online streams.

**A song will not play online.** Streams are fetched live from YouTube Music and can fail when the service changes. Update the app, and open an issue with the song and the version if it keeps happening.

## Disclaimer

MultiPlayer is an independent project. It is not affiliated with, endorsed by or sponsored by Google, YouTube or YouTube Music. Online playback uses publicly reachable streams; you are responsible for using it in line with the terms of the services you access and with the laws where you live. MultiPlayer contains no copyrighted media.

## Credits

Built with Kotlin, Jetpack Compose and AndroidX Media3, with open-source components credited in [NOTICE.md](NOTICE.md).

## License

MultiPlayer is free to download and use for personal, non-commercial purposes under the terms in [LICENSE](LICENSE). It is not open source: you may not copy, modify, redistribute or resell it.
Copyright © 2026 Muhammad Ilyas ([@root-ilyas](https://github.com/root-ilyas)). All rights reserved.

## Support

Found a bug or have an idea? [Open an issue](https://github.com/root-ilyas/multiplayer/issues/new/choose) and include the app version from **Settings → About**. For security problems use *Security → Report a vulnerability* instead (see [SECURITY.md](SECURITY.md)).
