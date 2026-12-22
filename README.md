# HeyTimer

HeyTimer is a time tracker for macOS, Windows and Linux by [HeyLabs, Inc.](https://heylabsai.com) It lives in the menu bar or the system tray, keeps time per project, and can track your Claude Code, Codex, Cursor (Grok Build), Antigravity and GitHub Copilot sessions by itself.

This repository holds the downloads and the release notes. It has no source code.

## Download

| System | File |
| --- | --- |
| macOS, Apple silicon (macOS 11 or later) | [HeyTimer-osx-arm64-Portable.zip](https://github.com/heykidsai/heytimer-releases/releases/latest/download/HeyTimer-osx-arm64-Portable.zip) |
| Windows, 64-bit | [HeyTimer-win-x64-Setup.exe](https://github.com/heykidsai/heytimer-releases/releases/latest/download/HeyTimer-win-x64-Setup.exe) |
| Linux, 64-bit Intel and AMD (x64) | [HeyTimer-linux-x64.AppImage](https://github.com/heykidsai/heytimer-releases/releases/latest/download/HeyTimer-linux-x64.AppImage) |

These links always lead to the newest version. What changed in each version is on the [releases page](https://github.com/heykidsai/heytimer-releases/releases).

## Install

### macOS

1. Open the downloaded zip; it unpacks to `HeyTimer.app`.
2. Move `HeyTimer.app` into the **Applications** folder. If an earlier HeyTimer is there, replace it; your projects and recorded time are kept.
3. Open HeyTimer. The app is signed and notarized by Apple; macOS asks once whether to open an app downloaded from the internet.

### Windows

1. Run `HeyTimer-win-x64-Setup.exe`. It installs HeyTimer for your user account, without administrator rights, and starts it.
2. From version 1.25.0 the installer and the app are signed by HeyLabs, Inc. Windows may still show "Windows protected your PC" for a while, until enough people have installed a version signed this way: choose **More info**, check that the publisher is **HeyLabs, Inc.**, then **Run anyway**.

`HeyTimer-win-x64-Portable.zip` is the same app without an installer, for running from a folder of your choice.

### Linux

1. Put `HeyTimer-linux-x64.AppImage` where it can stay, such as a folder of your own; HeyTimer replaces this file when it updates.
2. Allow it to run: in the file's properties, or with `chmod +x HeyTimer-linux-x64.AppImage`.
3. Open it. HeyTimer adds itself to the menu of applications at its first start. If you move the file later, open it once from its new place.

On a desktop that shows no tray icons (GNOME without its AppIndicator extension) closing the window minimizes it instead.

## Updates

From version 1.11.0 HeyTimer updates itself. It looks for a new version when it starts and every six hours and downloads it; **Settings → About** then shows **Restart to Update**, and without it the version is installed the next time the app starts. Timers that run keep running across the restart.

**Automatic Updates**, in the same card under **Check for Updates**, turns the app's own checks off. **Check for Updates** works either way.

A copy one version behind downloads a small update of about a megabyte; a copy further behind downloads the newest full version at once.

A version before 1.11.0 does not update itself: install the newest version once by hand, as above.

## Uninstall

From version 1.24.0 an uninstall stops the running timers, keeps one last copy of your data, and takes HeyTimer's hooks out of the coding assistants; everything else in their settings stays as it was.

* **Windows**: remove HeyTimer under **Settings → Apps**, like any other app. The uninstaller does the rest by itself.
* **macOS**: use **Settings → Data and backup → Uninstall…** in HeyTimer. It does the same and moves the app to the Trash. macOS tells an app nothing when it is dragged to the Trash, so dragging it there leaves the hooks in place.
* **Linux**: use **Settings → Data and backup → Uninstall…** in HeyTimer. It does the same and moves the AppImage to the Trash.

Your projects and recorded time stay on the machine either way: installing HeyTimer again finds them as they were left.

## The other files of a release

A release also lists files that the app uses to update itself. You do not need to download them:

* `HeyTimer-<version>-<system>-full.nupkg` and `-delta.nupkg`: the update packages.
* `releases.<system>.json`: the list of packages the app reads.
* **Source code (zip / tar.gz)**: GitHub adds these to every release. They hold this page only.

© 2026 HeyLabs, Inc. All rights reserved.
