<div align="center">

<a href="https://blog.dei3c.com/" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="DEI 3C | ROC Calendar Helper" width="300" />
</a>

<h1>ROC Calendar Helper</h1>

<p>Windows taskbar ROC year and Lunar calendar display with holiday lookup</p>

<p>
  <a href="../../README.md">繁體中文</a> ·
  <a href="README_zh-CN.md">简体中文</a> ·
  <strong>English</strong>
</p>

<p>
  <a href="https://github.com/robert820/roc-calendar-helper/releases/latest"><img src="https://img.shields.io/github/v/release/robert820/roc-calendar-helper?style=flat-square&label=Release" alt="Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows-0078D4?style=flat-square" alt="Platform" />
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/License-Freeware-4C1?style=flat-square" alt="License" /></a>
</p>

</div>

> [!NOTE]
> This software is proprietary freeware. See [LICENSE](../../LICENSE) for terms.

| Light Mode | Dark Mode |
| :---: | :---: |
| <img src="../../images/main-light.png" alt="Light Mode" width="400" /> | <img src="../../images/main-dark.png" alt="Dark Mode" width="400" /> |

<p align="center"><img src="../../images/win10-taskbar.png" alt="Windows 10 Taskbar" width="640" /></p>

## Key Features

- **6 read-only diagnostics**: Checks the Taiwan region capability, system code page, Taiwan region mapping, ROC calendar support, user locale and the current calendar, each with a plain-language explanation.
- **4-layer automatic remediation**: Tries a same-folder offline .cab, native DismAddCapability (FOD), dual-source official .cab download (SHA-256 and Microsoft Authenticode verified), then a manually selected local .cab.
- **One-click ROC calendar switch and restore**: Supports yyy/M/d or gg yyy/M/d short-date formats; the original settings are backed up to a local JSON file first and can be restored at any time.
- **Pure native Win32 API, zero telemetry**: No external .exe is invoked; all settings and backups stay on your PC and nothing personal is uploaded.

## Download & Verification

| File | Size | VirusTotal |
| --- | --- | --- |
| `RocCalendarHelper-v1.0.0.exe` | `5.35 MB` | [VirusTotal](https://www.virustotal.com/gui/file/702270f97952df6d1e32dc4677499d21e8a63ac9b4fc37229179ab708216e091) |

<details><summary><strong>SHA-256 Hash and Verification Command</strong></summary>

`702270f97952df6d1e32dc4677499d21e8a63ac9b4fc37229179ab708216e091`

```powershell
certutil -hashfile RocCalendarHelper-v1.0.0.exe SHA256
```

</details>

## System Requirements

| OS | Support | Notes |
| --- | --- | --- |
| Windows 11 / 10 (64-bit) | Full Support | `RocCalendarHelper-v1.0.0.exe` is a **64-bit (`x64` / `0x8664`)** executable for 64-bit Windows 10/11 only; taskbar & High-DPI supported |

## Support & Official Page

- DEI 3C official blog (overview, guides and updates): [blog.dei3c.com](https://blog.dei3c.com/2026/12/windows-roc-calendar-helper.html)
- Downloads and release notes: [GitHub Releases](https://github.com/robert820/roc-calendar-helper/releases/latest)
- Issues: [GitHub Issues](https://github.com/robert820/roc-calendar-helper/issues)

## License & Third-Party Notices

- License: [LICENSE](../../LICENSE)
- Third-Party Notices: [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)

<a href="https://slint.dev/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.svg"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.svg" alt="Made with Slint" width="140"></picture></a>
