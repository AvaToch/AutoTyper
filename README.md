<p align="center">
<a href="README.md"><img src="https://img.shields.io/badge/English-27272a?style=for-the-badge&labelColor=09090b" alt="English"></a> <a href="README.ru.md"><img src="https://img.shields.io/badge/%D0%A0%D1%83%D1%81%D1%81%D0%BA%D0%B8%D0%B9-18181b?style=for-the-badge&labelColor=09090b" alt="Русский"></a>
</p>

<img width="100%" src="https://capsule-render.vercel.app/api?type=rect&color=09090b&height=124&text=AutoTyper&fontColor=f4f4f5&fontSize=44&desc=AvaToch&descAlignY=80&descColor=71717a" alt="AutoTyper">

# AutoTyper

Send prepared text to a selected Windows window one line at a time.

<a href="https://github.com/AvaToch/AutoTyper/releases/latest"><img src="https://img.shields.io/badge/Download-18181b?style=for-the-badge&labelColor=09090b" alt="Download"></a> <a href="https://github.com/AvaToch/AutoTyper/releases"><img src="https://img.shields.io/badge/Windows%20x64-27272a?style=for-the-badge&labelColor=09090b" alt="Windows x64"></a>

## Architecture

A Python controller connects a WebView2 editor to Win32 clipboard and Unicode input. If writing the clipboard fails, the current paste is cancelled before Ctrl+V.

## Requirements and limitations

Windows 11 x64 and WebView2. Some apps block synthetic input. Clipboard history and saved text can retain data. Keep passwords and private material out of scripts.

## Quick Start & User Guide

1. From the same release download [AutoTyper.exe](https://github.com/AvaToch/AutoTyper/releases/latest/download/AutoTyper.exe) and [SHA256SUMS.txt](https://github.com/AvaToch/AutoTyper/releases/latest/download/SHA256SUMS.txt). Compare the PowerShell hash with the matching filename. Stop if it differs.

   ```powershell
   Get-FileHash .\AutoTyper.exe -Algorithm SHA256
   ```

2. Save the portable EXE in its own folder. Open Notepad, launch AutoTyper and select the target. Add two test lines. Disable automatic Enter and set one repetition for the first run.

3. Choose Paste for Ctrl+V or Type for individual Unicode characters. Adjust countdown, line delay and character delay. Confirm focus before starting.

4. F6 starts or stops the job by default. Esc stops active typing. Check the target after a test run before enabling Enter or repeats.

5. Stop the job and close the app. Back up `%APPDATA%\AutoTyper\data.json` before renaming it to reset settings and text. Delete the portable EXE to uninstall.

## Feedback & Bug Reports

Include the app version, Windows build, steps, expected result and actual result. Remove keys, personal paths and private data from screenshots and logs.

[ambroztimur@gmail.com](mailto:ambroztimur@gmail.com) · [GitHub Issues](https://github.com/AvaToch/AutoTyper/issues) · [Telegram @avatoch](https://t.me/avatoch)

Copyright (c) 2026 AvaToch - [All Rights Reserved](LICENSE)
