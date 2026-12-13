<p align="center">
<a href="README.md"><img src="https://img.shields.io/badge/English-27272a?style=for-the-badge&labelColor=09090b" alt="English"></a> <a href="README.ru.md"><img src="https://img.shields.io/badge/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-18181b?style=for-the-badge&labelColor=09090b" alt="Русский"></a>
</p>

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=09090b&height=124&text=Voima&fontColor=f4f4f5&fontSize=44&desc=AvaToch&descAlignY=80&descColor=71717a" alt="Voima">

# Voima

Mix clips into a ME6S microphone and hear the mix in your headphones.

<a href="https://github.com/AvaToch/Voima/releases/latest"><img src="https://img.shields.io/badge/Download-18181b?style=for-the-badge&labelColor=09090b" alt="Download"></a> <a href="https://github.com/AvaToch/Voima/releases"><img src="https://img.shields.io/badge/Windows%20x64-27272a?style=for-the-badge&labelColor=09090b" alt="Windows x64"></a>

## Architecture

A Tauri and React panel controls a Rust engine, SQLite library and native Windows audio processing object (APO). FFmpeg decodes media.

## Requirements and limitations

Windows 11 x64, WebView2, headphones and ME6S at 48 kHz. This build targets one specific endpoint ID. Even another ME6S can have a different ID. Avoid connecting the APO if your input does not match.

## Quick Start & User Guide

1. From the same release download [Voima-Setup-x64.exe](https://github.com/AvaToch/Voima/releases/latest/download/Voima-Setup-x64.exe) and [SHA256SUMS.txt](https://github.com/AvaToch/Voima/releases/latest/download/SHA256SUMS.txt). Compare the PowerShell hash with the matching filename. Stop if it differs.

   ```powershell
   Get-FileHash .\Voima-Setup-x64.exe -Algorithm SHA256
   ```

2. Install and open Voima. Choose your WASAPI output in Settings. Import a short clip as a copy or keep a link to the original file. Test local playback first.

3. Keep ME6S selected in the game. If the APO is inactive, close calls, click Connect and approve UAC. Windows Audio will restart. Monitoring defaults to 75% and has a separate volume control.

4. Ctrl+F7 starts or finishes recording. Ctrl+F8 plays the last take once. Ctrl+F9 loops it. Alt+Esc stops playback and monitoring but leaves recording active. Reassign it in Settings to restore the Windows shortcut.

5. Export the library to ZIP and exit from the tray. Run the installer again for rollback. To uninstall, first run `.\Voima.SetupHelper.exe remove` in an elevated PowerShell from the app folder, then choose Remove in setup. Rollback leaves the APO and library intact. Restore a ZIP only into an empty library.

## Feedback & Bug Reports

Include the app version, Windows build, steps, expected result and actual result. Remove keys, personal paths and private data from screenshots and logs.

[ambroztimur@gmail.com](mailto:ambroztimur@gmail.com) · [GitHub Issues](https://github.com/AvaToch/Voima/issues) · [Telegram @avatoch](https://t.me/avatoch)

Copyright (c) 2026 AvaToch - [All Rights Reserved](LICENSE)
