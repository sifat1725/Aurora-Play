# Licensing

The Android app source is distributed under GNU GPL version 3 (see `android/LICENSE` in the source archive). The Windows and Android projects are included in the [source archive](Aurora-Play-Source.zip). Extract it to find the source paths and notice files listed below. Third-party components retain their respective licenses.

## Android preview

- Aurora Play Android source and build scripts are in `android/`. The signed APK corresponds to the Android source archive at the release tag. The build uses [the upstream yt-dlp 2026.11.23 zipapp and source](https://github.com/yt-dlp/yt-dlp/releases/tag/2026.11.23) and [yt-dlp EJS](https://github.com/yt-dlp/ejs).
- The Android runtime wrapper, native package build recipes, and notices are available at [youtubedl-android 0.18.1](https://github.com/yausername/youtubedl-android/tree/864791ae478e5e32194722337286790829c0a689). The wrapper supplies Python and QuickJS. See the Android app notices in `android/app/src/main/assets/notices.txt`.
- `org.videolan.android:libvlc-all:3.7.2` is the upstream Android LibVLC package. VideoLAN publishes its [component metadata, binary, and Java source archive](https://repo.maven.apache.org/maven2/org/videolan/android/libvlc-all/3.7.2/), [native bindings and build scripts](https://code.videolan.org/videolan/libvlcjni), and [VLC for Android 3.7.2 source](https://github.com/videolan/vlc-android/tree/e5740f713d995f6c8e7d92e64134abc3a3b6987d). The playback engine is developed in the [VLC source repository](https://code.videolan.org/videolan/vlc).
- Media3 1.8.0 and the other AndroidX dependencies retain their upstream terms. Google Cast uses Google Play services. See the pinned Android dependencies in `android/app/build.gradle` and [Media3 source](https://github.com/androidx/media/tree/1.8.0).

## Windows preview

The Windows preview ZIP contains Aurora Play and its self-contained .NET runtime with the .NET license and third-party notices. The setup script fetches the separate, pinned libmpv, yt-dlp, and Deno files directly from their upstream release pages. See [Windows component versions, links, and checksums](WINDOWS-SETUP.md) and the full dependency notices in `windows/THIRD-PARTY.md`.

## iOS preview

The iOS preview source and build instructions are in the [iOS source archive](Aurora-Play-iOS-Source.zip). The IPA links [MobileVLCKit 3.7.5](https://download.videolan.org/cocoapods/prod/MobileVLCKit-3.7.5-a213fd11-6de05adc.tar.xz) and includes its license. Extract the iOS source archive and open its README for links to the corresponding VLCKit and VLC sources and instructions to relink the app with a compatible rebuilt framework. YouTube playback loads the official player on demand and is subject to [YouTube’s terms](https://www.youtube.com/t/terms) and [Google’s privacy policy](https://policies.google.com/privacy).
