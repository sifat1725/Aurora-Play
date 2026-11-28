# Windows preview setup

Aurora Play 0.2.3 targets Windows 11 x64. Extract the preview ZIP into a folder you can write to. Open PowerShell in that folder and run `./Get-Playback-Components.ps1` to fetch the pinned playback and YouTube components from their publishers. The script checks the SHA-256 hashes before putting each component in place. After the script finishes, open `Player.exe`.

## Manual setup

| Component | Where it goes | SHA-256 of the downloaded file |
| --- | --- | --- |
| [libmpv v0.42.0 for Windows x64, LGPL](https://github.com/mpv-player/mpv/releases/download/v0.42.0/libmpv-v0.42.0-x86_64-w64-mingw32-lgpl.zip) | Extract `libmpv-2.dll` next to `Player.exe`. | `8e5f77430efc53ef175804ba6618527e3af0448a0dcabf04d3cc72659d1a6fce` |
| [yt-dlp 2026.11.23](https://github.com/yt-dlp/yt-dlp/releases/download/2026.11.23/yt-dlp.exe) | Put `yt-dlp.exe` in the `YouTube` folder next to `Player.exe`. | `622ed48023cac1daa52a3bf3a6ac38f03514de214b5f0fa069389fd0f6d17e5c` |
| [Deno 2.9.8 for Windows x64](https://github.com/denoland/deno/releases/download/v2.9.8/deno-x86_64-pc-windows-msvc.zip) | Extract `deno.exe` into the same `YouTube` folder. | `cba84b26e0df5ae7f74fc66b86a95b866872a86292ebd84fa1e959927edd93bf` |

The two files in `YouTube` are for opening YouTube links. Local files and direct HTTPS streams use libmpv. The preview’s `Player.exe` is unsigned.
