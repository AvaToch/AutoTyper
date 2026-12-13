<div align="center">

**English** | [Русский](./README.ru.md)

<img src="./assets/hero.svg" width="900" alt="AutoTyper - Line-by-line text automation for Windows">

<br>

[**Download EXE**](https://github.com/AvaToch/AutoTyper/releases/latest/download/AutoTyper.exe) · [**Latest Release**](https://github.com/AvaToch/AutoTyper/releases/latest) · [**All Releases**](https://github.com/AvaToch/AutoTyper/releases) · [**Report a Bug**](https://github.com/AvaToch/AutoTyper/issues)

`Windows 11 x64` `Python` `WebView2` `Win32 API` `Unicode`

</div>

---

# AutoTyper

Send prepared text to a selected Windows window one line at a time.

AutoTyper combines a WebView2 editor with native Windows input methods, configurable timing and keyboard shortcuts.

## 01 / Download & Releases

| Distribution | Description |
|---|---|
| [**AutoTyper.exe**](https://github.com/AvaToch/AutoTyper/releases/latest/download/AutoTyper.exe) | Portable Windows x64 executable |
| [**SHA256SUMS.txt**](https://github.com/AvaToch/AutoTyper/releases/latest/download/SHA256SUMS.txt) | Release integrity checksums |
| [**Latest Release**](https://github.com/AvaToch/AutoTyper/releases/latest) | Downloads and release notes |
| [All Releases](https://github.com/AvaToch/AutoTyper/releases) | Previous versions |

> [!IMPORTANT]
> Download the executable and checksum file from the same release.

Verify the executable in PowerShell:

```powershell
Get-FileHash .\AutoTyper.exe -Algorithm SHA256
```

Compare the result with the matching entry in `SHA256SUMS.txt`. Stop if the hashes differ.

## 02 / Features

| Feature | Description |
|---|---|
| Target selection | Choose the Windows window that receives text |
| Line-by-line input | Process prepared text one line at a time |
| Paste mode | Insert text through the Windows clipboard |
| Type mode | Send individual Unicode characters |
| Countdown | Configure a delay before input begins |
| Timing controls | Adjust line and character delays |
| Repetitions | Configure repeated execution |
| Automatic Enter | Optionally submit each line |
| Keyboard shortcuts | Start, stop or interrupt active input |

## 03 / Architecture

```text
AutoTyper
├── WebView2
│   └── Text Editor & Settings
├── Python Controller
│   ├── Target Selection
│   ├── Timing & Repetitions
│   └── Keyboard Shortcuts
└── Win32 Input
    ├── Clipboard Paste
    └── Unicode Character Input
```

| Component | Responsibility |
|---|---|
| Python | Application logic and input scheduling |
| WebView2 | Text editor and configuration interface |
| Win32 API | Native Windows integration |
| Win32 Clipboard | Clipboard-based text insertion |
| Unicode Input | Individual character input |

### Input methods

| Mode | Behavior |
|---|---|
| **Paste** | Writes the current line to the Windows clipboard and sends `Ctrl+V` |
| **Type** | Sends individual Unicode characters using the configured timing |

> [!NOTE]
> If writing to the clipboard fails, AutoTyper cancels the current paste before sending `Ctrl+V`. This prevents accidentally pasting previous clipboard content through that operation.

## 04 / Requirements & Limitations

| Requirement | Details |
|---|---|
| Operating system | Windows 11 x64 |
| Runtime | Microsoft Edge WebView2 |
| Target application | A compatible window that accepts the selected input method |

Some applications may reject synthetic input or clipboard operations.

> [!WARNING]
> Clipboard history and saved application data can retain text. Never include passwords, API keys or private information in prepared scripts.

> [!CAUTION]
> Confirm the target window and keyboard focus before starting. Automatic Enter can submit text immediately.

## 05 / Quick Start & User Guide

### First run

1. Download and verify `AutoTyper.exe`.
2. Save it in a dedicated folder.
3. Open Windows Notepad.
4. Launch AutoTyper.
5. Select Notepad as the target window.
6. Add two sample lines.

```text
Hello from AutoTyper.
This is a second sample line.
```

7. Disable automatic Enter.
8. Set the repetition count to one.
9. Select an input method.
10. Confirm the target window and start the job.

### Input configuration

| Setting | Purpose |
|---|---|
| Countdown | Time before the first line is sent |
| Line delay | Pause between lines |
| Character delay | Pause between individual characters in Type mode |
| Repetitions | Number of execution cycles |
| Automatic Enter | Submit a line after entering it |

### Keyboard shortcuts

| Shortcut | Action |
|---|---|
| <kbd>F6</kbd> | Start or stop the job by default |
| <kbd>Esc</kbd> | Interrupt active typing |

> [!TIP]
> Check the target window after the first run before enabling automatic Enter or multiple repetitions.

### Settings and saved text

Application data is stored in:

```text
%APPDATA%\AutoTyper\data.json
```

To reset the application:

1. Stop the active job.
2. Close AutoTyper.
3. Back up `data.json`.
4. Rename the original file.
5. Restart the application.

This resets settings and saved text.

### Uninstall

Stop any active job, close AutoTyper and delete the portable executable.

Remove the application data folder separately if you no longer need its contents.

## 06 / Feedback & Bug Reports

Please include:

- AutoTyper version
- Windows version and build
- Target application
- Selected input method
- Timing configuration
- Steps to reproduce
- Expected and actual results

> [!CAUTION]
> Remove sensitive text, credentials, personal paths and private information before sharing logs or screenshots.

| Contact | Link |
|---|---|
| GitHub Issues | [Open an issue](https://github.com/AvaToch/AutoTyper/issues) |
| Email | [ambroztimur@gmail.com](mailto:ambroztimur@gmail.com) |
| Telegram | [@avatoch](https://t.me/avatoch) |

---

<div align="center">

[**AvaToch**](https://github.com/AvaToch) · [Website](https://avatoch.github.io/) · [Releases](https://github.com/AvaToch/AutoTyper/releases)

Copyright (c) 2026 AvaToch - All Rights Reserved

[License](./LICENSE)

</div>
