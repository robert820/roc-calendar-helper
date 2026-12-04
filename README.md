<div align="center">

<a href="https://blog.dei3c.com" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="得翼科技 | 民國年份切換工具" height="70" />
</a>

<br /><br />

**繁體中文** · [简体中文](docs/readme/README_zh-CN.md) · [English](docs/readme/README_en.md)

# 民國年份切換工具

### 檢查 Windows 能不能顯示民國年，缺什麼就補什麼，一鍵切換或還原 · `v1.0.0`

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20(x64)-4F46E5?style=flat-square&logo=windows)](#-相容性與驗證範圍)
[![License](https://img.shields.io/badge/License-Freeware-4F46E5?style=flat-square)](LICENSE)
[![Download](https://img.shields.io/badge/Download-GitHub%20Releases-4F46E5?style=flat-square&logo=github)](https://github.com/robert820/roc-calendar-helper/releases)

</div>

---

## 📖 軟體簡介

Windows 的「中華民國曆」需要系統內有台灣地區資料；資料缺少時，控制台看不到民國年，工作列日期也無法顯示民國年。本工具全程採用 **100% 純原生 Win32 API（零外部 `.exe`）**：

1. **診斷**：唯讀檢查 6 項（台灣地區擴充套件、系統字碼頁、台灣地區碼映射、系統是否提供民國曆、使用者語系、目前曆法與短日期），每項皆附白話說明。
2. **4 層自動適配補裝**：缺少台灣地區套件時，依序自動接力「同目錄離線 `.cab` → 原生 `DismAddCapability`（FOD）→ 官方 `14393.0`／`17134.1` `.cab` 雙備援下載（SHA-256＋微軟簽章驗證）→ 手動選取本機 `.cab`」。
3. **切換／還原**：一鍵切換為民國曆（短日期可選 `yyy/M/d` 或 `gg yyy/M/d`），切換前自動備份原設定，隨時可一鍵還原為西曆。

## ⬇️ 下載與使用

1. 前往 [GitHub Releases](https://github.com/robert820/roc-calendar-helper/releases) 下載 `roc_calendar_helper_x64.exe`（單一 64 位元免安裝執行檔）。
2. 執行後依畫面唯一主按鈕指示操作即可（僅「補裝台灣地區套件」需要系統管理員權限，切換曆法不需管理員）。

## 🖼️ 操作畫面

| 淺色模式 | 深色模式 |
|---|---|
| ![主畫面（淺色）](images/main-light.png) | ![主畫面（深色）](images/main-dark.png) |

**Windows 10 切換民國曆後工作列右下角效果**：

![Windows 10 工作列民國年特寫](images/win10-taskbar.png)

## 💻 相容性與驗證範圍

僅提供 **64 位元（x64）** 版本。

| 系統版本 | 支援狀態 | 說明 |
|---|---|---|
| **Windows 10（64 位元，build ≥ 14393 / 1607–22H2＋LTSC）** | 支援（19044 已實機驗證） | 完整支援診斷、4 層自動適配補裝、民國曆切換與還原 |
| **Windows 11（64 位元，build ≥ 22000）** | 支援（26300／28000 已實機驗證） | 完整支援診斷、4 層自動適配補裝、民國曆切換與還原 |

<details>
<summary>檢視詳細測試與驗證紀錄</summary>

- **已實機驗證**：
  - VM Windows 10（build 19044）：缺套件診斷、UAC 提權補裝 `14393.0`、切換民國曆後工作列顯示 `中華民國 115/12/4` 與還原西曆。
  - 本機 Windows 11（build 26300）：6 項診斷、介面 100%／150%／200% DPI 淺深色、`DismApi.dll` 載入與匯出解析。
  - VM Windows 11（build 28000）：`DismApi.dll` 補裝 `14393.0` 與恢復正常。
  - 官方 `14393.0`（`Microsoft Corporation`）與 `17134.1`（`Microsoft Windows`）下載、SHA-256 與 Authenticode 簽章驗證。
- **尚未實機驗證**：
  - 新版 `DismGetCapabilities` FFI 實機降級流程與 `17134.1` 實機安裝。
  - Windows 10 1607–1909 與其他 Windows 11 build（如 22621）實機補裝。
  - Windows 11 繁中實機切換民國曆、以及長期 Windows Update 互動。

</details>

## 🔒 隱私與資料位置

- **不連網上傳任何個人資料**：僅於「檢查更新」連線 GitHub Releases，以及「補裝」連線 Microsoft 官方網址（嚴格驗證 SHA-256 與微軟 Authenticode 簽章）。
- **本機儲存**：所有偏好設定與原始曆法備份皆僅儲存在本機電腦，不會上傳任何個人資料；切換前會自動備份原本的日期格式，隨時可一鍵還原。

## ❓ 常見問題

1. **切換民國曆會影響電腦上其他使用者帳號嗎？**
   不會。切換與還原僅寫入目前登入使用者的設定（HKCU），不影響其他帳號。
2. **補裝台灣地區套件後沒有立刻出現民國曆怎麼辦？**
   補裝完成後請重新啟動本工具再次診斷；部分系統需重新開機後才會生效。

## 💬 問題反饋與支援

- 🐛 **問題回報**：若遇到任何問題或異常，歡迎至 [GitHub Issues](https://github.com/robert820/roc-calendar-helper/issues) 提交回報。
- 🌐 **得翼科技官方網站**：[https://blog.dei3c.com](https://blog.dei3c.com)

## 📄 授權條款

本軟體為免費軟體（Freeware），授權條款請見 [LICENSE](LICENSE)，第三方元件聲明請見 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

<a href="https://slint.dev"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.png">
  <img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.png" alt="Made with Slint" width="160">
</picture></a>
