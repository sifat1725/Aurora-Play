# Aurora Play

Aurora Play is a video player for Windows, Android, iPhone, and iPad with a clean interface for local files, your playback queue, and online videos.

## Why I made it

Aurora Play started with my own idea for a player I’d enjoy using. I came into it without a programming background, and I vibe-coded the whole app with AI. It’s a fun DIY project that grew out of tinkering with the features I wanted in a media player.

## Downloads

| Platform | Package | Getting started |
| --- | --- | --- |
| Windows 11, x64 | `Aurora-Play-0.2.3-Windows-x64-Preview.zip` | Extract the ZIP, add the pinned playback components, then open `Player.exe`. See [Windows setup](WINDOWS-SETUP.md). |
| Android 11 or newer | `Aurora-Play-1.0.0-Android.apk` | Install the signed APK on your device. |
| iOS and iPadOS 17 or newer | `Aurora-Play-1.1.0-iOS-unsigned.ipa` | Import the unsigned IPA in AltStore Classic or sign it with your own provisioning setup. |

Get the packages from [GitHub Releases](https://github.com/sifat1725/Aurora-Play/releases).

## What it does

- **Windows** plays local media, direct HTTPS links, and supported YouTube videos. It has hardware decoding with software fallback, a playback queue, M3U playlists, resume positions, audio and subtitle tracks, and a quality menu for YouTube. Press **F11** for fullscreen and **Z** to switch between Fit and Fill. Tap **Space** or click the picture to play or pause. Hold either for temporary **2×** speed.
- **Android** has a searchable local video library, recently played items, saved playlists, M3U import and export, and streaming settings. Playback includes adaptive HLS and DASH, resolution choices for supported online videos, audio and subtitle tracks, picture-in-picture, background playback on the primary engine, and touch-to-hold **2×** speed. Google Cast is included for compatible media and receivers.
- **iOS and iPadOS** have Home, Playlists, and Settings, a searchable library from Files and Photos, and recent playback with resume. The fullscreen player uses VideoLAN libVLC for local files and direct HTTPS streams, including adaptive HLS and DASH. Controls include Fit and Fill, rotation, audio and subtitle selection, and a control lock. Audio can continue in the background and play through a system audio route. YouTube uses its official embedded player with a handoff when YouTube requires verification or limits embedding.

These are preview builds. The Windows executable is unsigned. Online playback varies by link, region, and connection. I verified Android playback with local MP4 and AVI files, HLS, YouTube, and Dailymotion on an Android 15 emulator. The Vimeo sample did not resolve on that emulator, and Cast still needs physical receiver testing.

## Source and build notes

- [Windows and Android source archive](Aurora-Play-Source.zip) with build instructions and validation results.
- [iOS source archive](Aurora-Play-iOS-Source.zip) with build instructions.
- [Licensing and third-party source references](LICENSING.md)

If something fails, include your platform, app version, the type of file or link, and what happened in a [GitHub issue](https://github.com/sifat1725/Aurora-Play/issues). The app is a personal project, so reports with clear steps are especially helpful.
