# HeyTimer

HeyTimer is a time tracker for macOS and Windows by [HeyLabs, Inc.](https://heylabsai.com) It lives in the menu bar or the system tray, keeps time per project, and can track your Claude Code sessions by itself.

This repository holds the downloads and the release notes. It has no source code.

## Download

| System | File |
| --- | --- |
| macOS, Apple silicon (macOS 11 or later) | [HeyTimer-osx-arm64-Portable.zip](https://github.com/heykidsai/heytimer-releases/releases/latest/download/HeyTimer-osx-arm64-Portable.zip) |
| Windows, 64-bit | [HeyTimer-win-x64-Setup.exe](https://github.com/heykidsai/heytimer-releases/releases/latest/download/HeyTimer-win-x64-Setup.exe) |

These links always lead to the newest version. What changed in each version is on the [releases page](https://github.com/heykidsai/heytimer-releases/releases).

## Install

### macOS

1. Open the downloaded zip; it unpacks to `HeyTimer.app`.
2. Move `HeyTimer.app` into the **Applications** folder. If an earlier HeyTimer is there, replace it; your projects and recorded time are kept.
3. Open HeyTimer. The app is not notarized by Apple yet, so macOS stops the first start: open **System Settings → Privacy & Security**, scroll down to the message about HeyTimer and choose **Open Anyway**. This is needed once.

### Windows

1. Run `HeyTimer-win-x64-Setup.exe`. It installs HeyTimer for your user account, without administrator rights, and starts it.
2. The installer is not signed yet, so Windows may show "Windows protected your PC": choose **More info**, then **Run anyway**.

`HeyTimer-win-x64-Portable.zip` is the same app without an installer, for running from a folder of your choice.

## Updates

From version 1.11.0 HeyTimer updates itself. It looks for a new version when it starts and every six hours and downloads it; **Settings** then shows **Restart to Update**, and without it the version is installed the next time the app starts. Timers that run keep running across the restart.

**Settings → Automatic Updates** turns the app's own checks off. **Check for Updates** works either way.

A version before 1.11.0 does not update itself: install the newest version once by hand, as above.

## The other files of a release

A release also lists files that the app uses to update itself. You do not need to download them:

* `HeyTimer-<version>-<system>-full.nupkg` and `-delta.nupkg`: the update packages.
* `releases.<system>.json`: the list of packages the app reads.
* **Source code (zip / tar.gz)**: GitHub adds these to every release. They hold this page only.

© 2026 HeyLabs, Inc. All rights reserved.
