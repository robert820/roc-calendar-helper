<div align="center">

<a href="https://blog.dei3c.com" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="DEI 3C | ROC Calendar Helper" height="70" />
</a>

<br /><br />

[繁體中文](../../README.md) · [简体中文](README_zh-CN.md) · **English**

# ROC Calendar Helper

### Diagnose Windows ROC (Minguo) calendar support, install missing components, and toggle with one click · `v1.0.0`

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20(x64)-4F46E5?style=flat-square&logo=windows)](#-compatibility--verification)
[![License](https://img.shields.io/badge/License-Freeware-4F46E5?style=flat-square)](../../LICENSE)
[![Download](https://img.shields.io/badge/Download-GitHub%20Releases-4F46E5?style=flat-square&logo=github)](https://github.com/robert820/roc-calendar-helper/releases)

</div>

---

## 📖 Overview

Windows requires the Taiwan locale data package to offer the Republic of China (Minguo) calendar. Built with **100% pure native Win32 APIs (zero external `.exe` calls)**, this tool does three things:

1. **Diagnose**: Read-only check of 6 system items (Taiwan CBS package, system code page, locale mapping, `EnumCalendarInfoExEx` ROC support, user locale, and current calendar/short date) with plain-language explanations.
2. **4-Layer Adaptive Install**: When the Taiwan package is missing, automatically cascades through: `Sidecar offline .cab → Native DismAddCapability (FOD) → Official 14393.0 / 17134.1 .cab download (SHA-256 + Microsoft Authenticode verified) → Manual local .cab`.
3. **Switch / Restore**: One-click switch to the ROC calendar (`yyy/M/d` or `gg yyy/M/d`), backing up your original settings first so you can restore Gregorian anytime.

## ⬇️ Download & Usage

1. Download `roc_calendar_helper_x64.exe` from [GitHub Releases](https://github.com/robert820/roc-calendar-helper/releases) (single portable 64-bit executable).
2. Run and follow the primary action button (Administrator rights are only requested when installing missing system packages; switching calendars requires no elevation).

## 🖼️ Screenshots

| Light Mode | Dark Mode |
|---|---|
| ![Main Light](../../images/main-light.png) | ![Main Dark](../../images/main-dark.png) |

**Windows 10 taskbar after switching to ROC calendar**:

![Windows 10 Taskbar Close-up](../../images/win10-taskbar.png)

## 💻 Compatibility & Verification

**64-bit (x64) only.**

| OS Version | Status | Notes |
|---|---|---|
| **Windows 10 (64-bit, build ≥ 14393 / 1607–22H2 + LTSC)** | Supported (19044 verified) | Full diagnostics, 4-layer adaptive install, ROC switch & restore |
| **Windows 11 (64-bit, build ≥ 22000)** | Supported (26300 / 28000 verified) | Full diagnostics, 4-layer adaptive install, ROC switch & restore |

<details>
<summary>View detailed test & verification records</summary>

- **Verified on real machines / VMs**:
  - VM Windows 10 (build 19044): missing package detection, UAC-elevated `14393.0` install, taskbar displaying `中華民國 115/12/4`, and Gregorian restore.
  - Host Windows 11 (build 26300): 6-item diagnostics, 100%/150%/200% DPI light/dark UI, `DismApi.dll` loading and symbol resolution.
  - VM Windows 11 (build 28000): `DismApi.dll` `14393.0` install and recovery.
  - Official `14393.0` (`Microsoft Corporation`) and `17134.1` (`Microsoft Windows`) download, SHA-256, and Authenticode verification.
- **Not yet verified on VM**:
  - Live `DismGetCapabilities` FFI fallback and `17134.1` live installation.
  - Windows 10 1607–1909 and other Windows 11 builds (e.g., 22621) package installation.
  - Windows 11 zh-TW live ROC calendar switching and long-term Windows Update interaction.

</details>

## 🔒 Privacy & Data Locations

- **Zero telemetry**: Connects only to GitHub Releases (when checking for updates) and Microsoft official download URLs (for package installation, verified by SHA-256 and Microsoft Authenticode).
- **Local storage**: All preferences and original calendar backups are stored strictly on your local PC with zero personal data uploaded; your original date format is automatically backed up before switching and can be restored with one click anytime.

## ❓ FAQ

1. **Does switching to the ROC calendar affect other user accounts on this PC?**
   No. Switching and restoring only modify the current user's settings (HKCU).
2. **What if the ROC calendar does not appear immediately after package installation?**
   Please restart this tool to re-diagnose; some systems require a reboot for the new package to take effect.

## 💬 Feedback & Support

- **Issue Tracker**: If you encounter any issues, please report them on [GitHub Issues](https://github.com/robert820/roc-calendar-helper/issues).
- 🌐 **DEI 3C Official Website**: [https://blog.dei3c.com](https://blog.dei3c.com)

## 📄 License

Freeware. See [LICENSE](../../LICENSE) and [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md).

<a href="https://slint.dev"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.png">
  <img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.png" alt="Made with Slint" width="160">
</picture></a>
