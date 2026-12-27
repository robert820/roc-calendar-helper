<div align="center">

<a href="https://blog.dei3c.com/" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="得翼科技 | 民國年／農曆轉換與工作列小幫手 (ROC Calendar Helper)" width="300" />
</a>

<h1>民國年／農曆轉換與工作列小幫手 (ROC Calendar Helper)</h1>

<p>提供 Windows 工作列民國年與農曆日期顯示、國定假日查詢與年份轉換</p>

<p>
  <strong>繁體中文</strong> ·
  <a href="docs/readme/README_zh-CN.md">简体中文</a> ·
  <a href="docs/readme/README_en.md">English</a>
</p>

<p>
  <a href="https://github.com/robert820/roc-calendar-helper/releases/latest"><img src="https://img.shields.io/github/v/release/robert820/roc-calendar-helper?style=flat-square&label=Release" alt="Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows-0078D4?style=flat-square" alt="Platform" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Freeware-4C1?style=flat-square" alt="License" /></a>
</p>

</div>

> [!NOTE]
> 本軟體為閉源免費軟體（Freeware），授權條款請見 [LICENSE](LICENSE)。

| 淺色模式 | 深色模式 |
| :---: | :---: |
| <img src="images/main-light.png" alt="淺色模式" width="400" /> | <img src="images/main-dark.png" alt="深色模式" width="400" /> |

<p align="center"><img src="images/win10-taskbar.png" alt="Windows 10 工作列實機顯示" width="640" /></p>

## 主要功能

- **6 項唯讀診斷**：檢查台灣地區擴充套件、系統字碼頁、台灣地區碼映射、民國曆支援、使用者語系與目前曆法，每項皆附白話說明。
- **4 層自動適配補裝**：依序嘗試同目錄離線 .cab、原生 DismAddCapability（FOD）、官方 .cab 雙備援下載（SHA-256 與微軟 Authenticode 簽章驗證）、手動選取本機 .cab。
- **一鍵切換民國曆與還原**：支援 yyy/M/d 或 gg yyy/M/d 短日期格式，切換前自動備份原設定至本機 JSON，可隨時還原西曆。
- **純原生 Win32 API、零遙測**：不呼叫外部 .exe，所有設定與備份僅存本機，不上傳任何個人資料。

## 下載與驗證

前往 [GitHub Releases](https://github.com/robert820/roc-calendar-helper/releases/latest) 下載最新版本與查看更新紀錄。

| 檔案 | 大小 | VirusTotal |
| --- | --- | --- |
| `RocCalendarHelper-v1.0.0.exe` | `5.35 MB` | [VirusTotal](https://www.virustotal.com/gui/file/702270f97952df6d1e32dc4677499d21e8a63ac9b4fc37229179ab708216e091) |

<details><summary><strong>SHA-256 雜湊值與驗證指令</strong></summary>

`702270f97952df6d1e32dc4677499d21e8a63ac9b4fc37229179ab708216e091`

```powershell
certutil -hashfile RocCalendarHelper-v1.0.0.exe SHA256
```

</details>

## 系統需求

| 作業系統 | 支援狀態 | 說明 |
| --- | --- | --- |
| Windows 11 / 10 (64-bit) | 完整支援 | 現行 `RocCalendarHelper-v1.0.0.exe` 為 **64 位元（`x64` / `0x8664`）** 執行檔，僅支援 64 位元 Windows 10／11，支援工作列與高 DPI 顯示 |

## 支援與官方專頁

- DEI 3C 官方部落格（介紹、教學與更新）：[blog.dei3c.com](https://blog.dei3c.com/2026/12/windows-roc-calendar-helper.html)
- 下載與更新紀錄：[GitHub Releases](https://github.com/robert820/roc-calendar-helper/releases/latest)
- 問題回報與建議：[GitHub Issues](https://github.com/robert820/roc-calendar-helper/issues)

## 授權與第三方聲明

- 授權條款：[LICENSE](LICENSE)
- 第三方元件授權聲明：[THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)

<a href="https://slint.dev/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.svg"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.svg" alt="Made with Slint" width="140"></picture></a>
