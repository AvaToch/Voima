<p align="center">
<a href="README.md"><img src="https://img.shields.io/badge/English-27272a?style=for-the-badge&labelColor=09090b" alt="English"></a> <a href="README.ru.md"><img src="https://img.shields.io/badge/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-18181b?style=for-the-badge&labelColor=09090b" alt="Русский"></a>
</p>

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=09090b&height=124&text=Voima&fontColor=f4f4f5&fontSize=44&desc=AvaToch&descAlignY=80&descColor=71717a" alt="Voima">

# Voima

Mix clips into your selected microphone and hear the mix in your headphones.

<a href="https://github.com/AvaToch/Voima/releases/latest"><img src="https://img.shields.io/badge/Download-18181b?style=for-the-badge&labelColor=09090b" alt="Download"></a> <a href="https://github.com/AvaToch/Voima/releases"><img src="https://img.shields.io/badge/Windows%20x64-27272a?style=for-the-badge&labelColor=09090b" alt="Windows x64"></a>

## Architecture

A Tauri and React panel controls a Rust engine, SQLite library and native Windows audio processing object (APO). FFmpeg decodes media.

## Requirements and limitations

Windows 11 x64, WebView2, headphones and an active microphone that supports Windows audio effects.

> **Set the default format to 48,000 Hz (48 kHz).** In Windows, open Settings → System → Sound → More sound settings → Recording. Select the same microphone you use in Voima. Go to Properties → Advanced → Default Format, choose a **48,000 Hz** option and click Apply. Voima requires this sample rate for the APO to work correctly and keep the mix in sync.

## Download

[Installer](https://github.com/AvaToch/Voima/releases/latest/download/Voima-Setup-x64.exe) · [Portable EXE](https://github.com/AvaToch/Voima/releases/latest/download/Voima-Portable-x64.exe) · [SHA-256](https://github.com/AvaToch/Voima/releases/latest/download/SHA256SUMS.txt)

The portable launcher extracts the app and its dependencies next to the EXE. Use a writable folder. The library stays in %LOCALAPPDATA%\Voima. Both editions require administrator approval to connect the APO. Close calls and recordings first. Windows Audio, AudioEndpointBuilder and dependent services will restart.

Midnight is the default carbon and silver theme. Violet, Ocean, Emerald and Light support custom accents. Use Mic preview with headphones to check the input before recording.

## Quick Start & User Guide

1. Download either EXE and SHA256SUMS.txt from the same release. Compare the PowerShell hash with the matching filename. Stop if it differs.

   ```powershell
   Get-FileHash .\Voima-*.exe -Algorithm SHA256
   ```

2. Install Voima or run the portable EXE. Choose your WASAPI output in Settings. Import a short clip as a copy or keep a link to the original file. Test local playback first.

3. Select the same microphone in Voima and in your game. If the APO is inactive, close calls, click Connect and approve UAC. Windows Audio will restart. Monitoring defaults to 75% and has a separate volume control.

4. Ctrl+F7 starts or finishes recording. Ctrl+F8 plays the last take once. Ctrl+F9 loops it. Alt+Esc stops playback and monitoring but leaves recording active. Reassign it in Settings to restore the Windows shortcut.

5. Export the library to ZIP and exit from the tray. Run the installer again for rollback. To uninstall, first run `.\Voima.SetupHelper.exe remove` in an elevated PowerShell from the app folder, then choose Remove in setup. Rollback leaves the APO and library intact. Restore a ZIP only into an empty library.

## Feedback & Bug Reports

Include the app version, Windows build, steps, expected result and actual result. Remove keys, personal paths and private data from screenshots and logs.

[ambroztimur@gmail.com](mailto:ambroztimur@gmail.com) · [GitHub Issues](https://github.com/AvaToch/Voima/issues) · [Telegram @avatoch](https://t.me/avatoch)

Copyright (c) 2026 AvaToch - [All Rights Reserved](LICENSE)
