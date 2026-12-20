# Screenshot Scheduler

A small Windows tool that takes full-screen screenshots automatically, at regular intervals or at set times of day, and saves them to a folder you choose. It runs quietly from the system tray.

## Features

- **Two ways to schedule:** every N seconds/minutes/hours, or at specific times every day (up to 50).
- **Choose what to capture:** the full display extent, one window, one display, or an area you draw.
- **Global keyboard shortcuts** for Start/Stop, Take screenshot now, and Copy latest. They work even while the program is minimized.
- **Copy latest** puts the newest screenshot on the clipboard, ready to paste into a document, chat or email.
- **Tray icon** with quick actions. Minimize or close to the tray.
- **Keep screen awake** while running, so unattended captures don't repeat a frozen frame.
- **Run at sign-in** and **start capturing automatically**, so it can carry on after a reboot.
- Light and dark mode. Settings are saved automatically.

## Download

1. Open the [**Releases**](../../releases/latest) page.
2. Under **Assets**, download `ScreenshotScheduler.exe`.
3. Put it in a folder of your choice and run it. No installation is needed.

The program saves its settings in `screenshot_scheduler.ini` next to the `.exe`, so keep the two together if you move it.

### Windows SmartScreen warning

Screenshot Scheduler is free, and code-signing certificates cost money every year, so the `.exe` is not signed. Because of this, Windows may show **"Windows protected your PC"** the first time you run it. To continue:

1. Click **More info**.
2. Click **Run anyway**.

Only do this for a copy downloaded from this repository's Releases page.

## Updates

New versions are published on the [Releases](../../releases) page. Download the new `.exe` and replace the old one; your settings file is kept.

## Requirements

- Windows 10 or Windows 11

## License

Screenshot Scheduler is freeware and closed source. Use is governed by the [End User License Agreement](LICENSE.txt).

Copyright (c) 2026 PfX89. All rights reserved.
