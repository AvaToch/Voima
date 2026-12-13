<div align="center">

**English** | [Русский](./README.ru.md)

<img src="./assets/hero.svg" width="900" alt="Voima - Native Audio Panel and Soundpad for Windows 11">

<br>

[**Download Installer**](https://github.com/AvaToch/Voima/releases/latest/download/Voima-Setup-x64.exe) · [**Portable EXE**](https://github.com/AvaToch/Voima/releases/latest/download/Voima-Portable-x64.exe) · [**Latest Release**](https://github.com/AvaToch/Voima/releases/latest) · [**Report a Bug**](https://github.com/AvaToch/Voima/issues)

`Windows 11 x64` `Rust` `Tauri 2` `React` `C++20` `WASAPI` `Windows APO`

</div>

---

# Voima

A native audio panel and soundpad for Windows 11.

Mix audio clips into your selected microphone, manage your sound library, record audio and monitor the resulting mix through headphones.

> [!IMPORTANT]
> **Your microphone must be configured to 48,000 Hz (48 kHz).**
>
> This sample rate is required for correct APO operation and synchronized audio mixing.
>
> See [Microphone Configuration](#04--microphone-configuration).

## 01 / Download & Releases

| Distribution | Description |
|---|---|
| [**Installer**](https://github.com/AvaToch/Voima/releases/latest/download/Voima-Setup-x64.exe) | Standard Windows x64 installation |
| [**Portable EXE**](https://github.com/AvaToch/Voima/releases/latest/download/Voima-Portable-x64.exe) | Portable launcher with application dependencies |
| [**SHA256SUMS.txt**](https://github.com/AvaToch/Voima/releases/latest/download/SHA256SUMS.txt) | SHA-256 checksums |
| [**Latest Release**](https://github.com/AvaToch/Voima/releases/latest) | Downloads and release notes |
| [All Releases](https://github.com/AvaToch/Voima/releases) | Previous versions |

### Installer or Portable?

| | Installer | Portable |
|---|---|---|
| Standard installation | Yes | No |
| Application dependencies | Installed with the application | Extracted next to the launcher |
| Writable application folder | Managed by setup | Required |
| APO connection | Administrator approval | Administrator approval |
| Library location | `%LOCALAPPDATA%\Voima` | `%LOCALAPPDATA%\Voima` |

> [!NOTE]
> The portable edition extracts the application and its dependencies next to the executable. Choose a writable folder.

### Verify your download

Download your preferred executable and `SHA256SUMS.txt` from the same release.

```powershell
Get-FileHash .\Voima-*.exe -Algorithm SHA256
```

Compare each result with the matching filename in `SHA256SUMS.txt`. Do not proceed if a hash differs.

## 02 / Features

| Feature | Description |
|---|---|
| Soundpad | Play audio clips through the selected microphone |
| Audio monitoring | Listen to the resulting mix using headphones |
| Microphone preview | Check microphone input before recording |
| Recording | Capture audio and replay the last take |
| Loop playback | Repeat the most recent recording |
| Sound library | Organize imported audio clips |
| Import options | Copy media or reference the original file |
| Library backup | Export and restore ZIP archives |
| Appearance | Five themes and configurable accents |

## 03 / Architecture

```text
Voima
├── Desktop Interface
│   ├── Tauri 2
│   └── TypeScript / React
├── Rust Audio Engine
│   ├── WASAPI
│   ├── Recording
│   └── Monitoring
├── Native Audio Processing
│   └── C++20 Windows APO
└── Media Library
    ├── SQLite / FTS5
    └── FFmpeg
```

| Component | Responsibility |
|---|---|
| Tauri 2 | Desktop application shell |
| TypeScript / React | Audio panel and user interface |
| Rust | Application logic and audio engine |
| C++20 | Native Windows audio processing |
| WASAPI | Windows audio device integration |
| Windows APO | Microphone audio processing and mixing |
| SQLite FTS5 | Sound library storage and search |
| FFmpeg | Media decoding |

### Windows Audio Processing Object

Voima uses a native **user-mode Windows Audio Processing Object (APO)** to integrate audio processing with the Windows audio pipeline.

The APO is a user-mode audio component, not a kernel-mode driver.

> [!WARNING]
> Connecting the APO requires administrator approval in both the installer and portable editions.
>
> Windows Audio, AudioEndpointBuilder and dependent services will restart during the connection process.
>
> Finish calls and recordings before proceeding.

## 04 / Microphone Configuration

### Required sample rate: 48,000 Hz

Configure the microphone that you intend to use with Voima.

1. Open Windows **Settings**.
2. Navigate to **System > Sound**.
3. Open **More sound settings**.
4. Select the **Recording** tab.
5. Select your microphone.
6. Open **Properties**.
7. Select **Advanced**.
8. Find **Default Format**.
9. Choose an option with **48,000 Hz (48 kHz)**.
10. Click **Apply**.

```text
Windows Settings
└── System
    └── Sound
        └── More sound settings
            └── Recording
                └── Microphone
                    └── Properties
                        └── Advanced
                            └── Default Format
                                └── 48,000 Hz
```

> [!IMPORTANT]
> Select the same microphone in Windows, Voima and the destination application or game.
>
> The required sample rate keeps the APO and audio mix synchronized.

## 05 / Requirements & Limitations

| Requirement | Details |
|---|---|
| Operating system | Windows 11 x64 |
| Runtime | Microsoft Edge WebView2 |
| Input | Active microphone |
| Sample rate | **48,000 Hz (48 kHz)** |
| Audio effects | Microphone support for Windows audio effects |
| Output | Headphones recommended for monitoring |
| Permissions | Administrator approval for APO connection |

> [!CAUTION]
> Use headphones when monitoring your microphone to reduce the risk of acoustic feedback.

The availability of audio effects depends on the selected microphone and its audio driver.

## 06 / Quick Start & User Guide

### Initial setup

1. Download and verify the installer or portable executable.
2. Install Voima or launch the portable edition.
3. Configure your microphone to 48 kHz.
4. Open **Settings**.
5. Select your WASAPI output device.
6. Select your microphone.
7. Import a short audio clip.
8. Test local playback first.

### Importing audio

| Method | Behavior |
|---|---|
| **Copy** | Import a copy of the media into the library |
| **Link** | Keep a reference to the original media file |

When using linked files, keep the originals available at their existing paths.

### Connecting the microphone

1. Select the same microphone in Voima and the destination application.
2. Check the APO connection status.
3. If the APO is inactive, finish calls and recordings.
4. Click **Connect**.
5. Approve the Windows UAC prompt.
6. Wait for the audio services to restart.
7. Check the result using **Mic preview**.

### Monitoring

Monitoring has its own volume control.

| Parameter | Default |
|---|---|
| Monitoring volume | `75%` |
| Required microphone sample rate | `48 kHz` |

Use headphones to check the input and resulting mix before recording or joining a call.

### Keyboard shortcuts

| Shortcut | Action |
|---|---|
| <kbd>Ctrl</kbd> + <kbd>F7</kbd> | Start or finish recording |
| <kbd>Ctrl</kbd> + <kbd>F8</kbd> | Play the last recording once |
| <kbd>Ctrl</kbd> + <kbd>F9</kbd> | Loop the last recording |
| <kbd>Alt</kbd> + <kbd>Esc</kbd> | Stop playback and monitoring |

> [!NOTE]
> `Alt+Esc` does not stop an active recording.
>
> Reassign this shortcut in Settings if you want to restore the original Windows shortcut.

## 07 / Appearance

Voima includes five interface themes.

| Theme | Description |
|---|---|
| **Midnight** | Default carbon and silver appearance |
| Violet | Alternative theme |
| Ocean | Alternative theme |
| Emerald | Alternative theme |
| Light | Light interface |

Custom accent options are available in the appearance settings.

## 08 / Library, Backup & Recovery

### Library location

```text
%LOCALAPPDATA%\Voima
```

### Backup

1. Export the sound library to a ZIP archive.
2. Store the archive in a safe location.
3. Exit Voima through the system tray.

> [!IMPORTANT]
> Restore a ZIP backup only into an empty library.

### Rollback

Run the installer again to use its rollback option.

Rollback preserves the APO connection and existing library.

### Uninstall

Before removing Voima, disconnect the registered APO.

1. Export your library if needed.
2. Close Voima through the system tray.
3. Open an elevated PowerShell window in the application folder.
4. Run:

```powershell
.\Voima.SetupHelper.exe remove
```

5. Open the installer.
6. Select **Remove**.

## 09 / Feedback & Bug Reports

Please include:

- Voima version and distribution type
- Windows version and build
- Microphone and output device models
- Configured microphone sample rate
- APO connection status
- Steps to reproduce
- Expected and actual results

> [!CAUTION]
> Remove credentials, personal paths and private information from screenshots and logs. Do not attach private recordings without permission.

| Contact | Link |
|---|---|
| GitHub Issues | [Open an issue](https://github.com/AvaToch/Voima/issues) |
| Email | [ambroztimur@gmail.com](mailto:ambroztimur@gmail.com) |
| Telegram | [@avatoch](https://t.me/avatoch) |

---

<div align="center">

[**AvaToch**](https://github.com/AvaToch) · [Website](https://avatoch.github.io/) · [Releases](https://github.com/AvaToch/Voima/releases)

Copyright (c) 2026 AvaToch - All Rights Reserved

[License](./LICENSE)

</div>
