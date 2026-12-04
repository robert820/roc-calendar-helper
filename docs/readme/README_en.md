<div align="center">

<img src="../../images/app-icon.png" alt="ROC Calendar Helper" height="80" />

<br /><br />

[繁體中文](../../README.md) · [简体中文](README_zh-CN.md) · **English**

# ROC Calendar Helper

### Checks whether Windows can show Minguo (ROC) years, installs what is missing, and switches or restores in one click
> **In development**: this is v1.0.0. See "Compatibility and verification" below for what has and has not been verified.

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20(x64)-blue?style=flat-square&logo=windows)](#-compatibility-and-verification)
[![License](https://img.shields.io/badge/License-Freeware-informational?style=flat-square)](../../LICENSE)
[![Download](https://img.shields.io/badge/Download-GitHub%20Releases-blue?style=flat-square&logo=github)](https://github.com/robert820/roc-calendar-helper/releases)

</div>

---

## 📖 About

Windows needs Taiwan region data to offer the "Republic of China" (Minguo) calendar. Without it, Control Panel and the taskbar date cannot show ROC years. This tool does three things:

1. **Diagnose**: six read-only checks (Taiwan region package, system code page, Taiwan locale mapping, whether Windows offers the ROC calendar, user locale, current calendar and short date), each with a plain explanation.
2. **Install**: on Windows 10 / 11 with the Taiwan region package missing, it downloads the official Microsoft `.cab`, verifies it, and installs it (administrator approval required).
3. **Switch / restore**: switches the current user to the ROC calendar (short date `yyy/M/d` or `gg yyy/M/d`) after backing up the previous settings, and restores Gregorian at any time.

## 🖼️ Screenshots

| Light | Dark |
|---|---|
| ![Main window, light](../../images/main-light.png) | ![Main window, dark](../../images/main-dark.png) |

Windows 10 taskbar date after switching (Windows 10 virtual machine, `gg yyy/M/d`):

![Windows 10 taskbar](../../images/win10-taskbar.png)

> The era text shown by `gg` is chosen by Windows and depends on the installed Taiwan region package version (both "台灣" and "中華民國" were observed). The preview in the app reads the era from your system.

## ⬇️ Download and use

Download `roc_calendar_helper_x64.exe` (portable, single file) from [GitHub Releases](https://github.com/robert820/roc-calendar-helper/releases). Use the single primary button:

- Everything fine → "Switch to ROC calendar"; already ROC → "Restore Gregorian".
- Windows 10 / 11 missing the Taiwan region package → "Install Taiwan region package" (official download) or "Choose local .cab"; a **restart is required** afterwards.

The backup is stored at `%LOCALAPPDATA%\deitech_RocCalendarHelper\backup.json`; UI preferences at `HKCU\Software\deitech_RocCalendarHelper`.

## ✅ Compatibility and verification

**64-bit Windows 10 / 11 only. No 32-bit build; Windows 7 / 8 are not supported.**

| Item | Status |
|---|---|
| Six diagnostics (Windows 10 22H2 build 19044, Windows 11) | Tested |
| Switch / restore (Windows 10 22H2): read-back correct, taskbar shows ROC year, restore returns to Gregorian | Tested |
| Windows 10 missing the Taiwan package: official download (size, SHA-256, Microsoft signature), install via `DismApi.dll` (exit code 0), diagnostics normal after reboot | Tested (elevated environment, no UAC dialog) |
| Windows 11 build 28000 (en-US VM, Taiwan data missing): install via `DismApi.dll` (exit code 0) turns diagnostics 1 and 4 from missing to normal; still normal after reboot and a forced ROC switch works (the post-reboot step was verified with a `dism.exe` install) | Tested (elevated environment, no UAC dialog); that system has no installable `Language.LocaleData~~~zh-TW` item, so Windows 11 uses the same official `.cab` |
| Other Windows 11 builds; long-term interaction with Windows Update / language settings after install | **Not verified** |
| The UAC prompt interaction itself | **Not verified** |
| Fallback to `dism.exe` when `DismApi.dll` is unavailable | **Not verified** |
| Switching the ROC calendar on Windows 11 with a zh-TW locale | **Not verified** |
| Install on other Windows 10 builds (19041–19043, 19045) | **Not verified** (allowed by the program; only 19044 was tested) |

## 🔒 Privacy

No personal data is uploaded. Only two connections exist: "Check for updates" reads this repository's GitHub Releases, and the install step downloads one `.cab` from a Microsoft URL (fixed size and hash, Microsoft signature verified).

## ❓ FAQ

**Does it affect other users?** No. Only the current user's regional settings change.

**What does restore return to?** The values saved before switching; if no backup exists, standard Gregorian (`yyyy/M/d`).

**Is a restart needed after install?** Yes; restart as prompted, then check again. Windows 11 install was tested on build 28000 only; evaluate other builds yourself.

## 💬 Feedback

Please open an [Issue](https://github.com/robert820/roc-calendar-helper/issues) with your Windows build number and a screenshot.

## 📄 License

Proprietary freeware, see [LICENSE](../../LICENSE). Third-party components: [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md).

© 2026 得翼科技 DEI Tech
