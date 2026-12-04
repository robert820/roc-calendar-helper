<div align="center">

<img src="images/app-icon.png" alt="民國年份設定與修復工具" height="80" />

<br /><br />

**繁體中文** · [简体中文](docs/readme/README_zh-CN.md) · [English](docs/readme/README_en.md)

# 民國年份設定與修復工具

### 檢查 Windows 能不能顯示民國年，缺什麼就補什麼，一鍵切換或還原
> **開發中**：目前為 v1.0.0，功能範圍與已驗證項目見下方「相容性與驗證範圍」。

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20(x64)-blue?style=flat-square&logo=windows)](#-相容性與驗證範圍)
[![License](https://img.shields.io/badge/License-Freeware-informational?style=flat-square)](LICENSE)
[![Download](https://img.shields.io/badge/Download-GitHub%20Releases-blue?style=flat-square&logo=github)](https://github.com/robert820/roc-calendar-helper/releases)

</div>

---

## 📖 軟體簡介

Windows 的「中華民國曆」需要系統內有台灣地區資料；資料缺少時，控制台看不到民國年，工作列日期也無法顯示民國年。本工具做三件事：

1. **診斷**：唯讀檢查 6 項（台灣地區擴充套件、系統字碼頁、台灣地區碼映射、系統是否提供民國曆、使用者語系、目前曆法與短日期），每項都說明原因。
2. **補裝**：在 Windows 10／11 缺少台灣地區套件時，下載 Microsoft 官方 `.cab`、驗證後安裝（需要系統管理員授權）。
3. **切換／還原**：把目前使用者的曆法切成民國曆（短日期可選 `yyy/M/d` 或 `gg yyy/M/d`），並先備份原設定；隨時可還原為西曆。

## 🖼️ 操作畫面

| 淺色 | 深色 |
|---|---|
| ![主畫面（淺色）](images/main-light.png) | ![主畫面（深色）](images/main-dark.png) |

切換為民國曆後，Windows 10 工作列右下角的日期顯示（Windows 10 虛擬機實測，`gg yyy/M/d` 格式）：

![Windows 10 工作列](images/win10-taskbar.png)

> `gg` 顯示的年號文字由 Windows 決定，會隨已安裝的台灣地區套件版本而不同（實測有「台灣」與「中華民國」兩種），本工具的預覽會讀取本機實際年號。

## ⬇️ 下載與使用說明

從 [GitHub Releases](https://github.com/robert820/roc-calendar-helper/releases) 下載 `roc_calendar_helper_x64.exe`（免安裝、單一檔案）。開啟後依畫面上唯一的主要按鈕操作：

- 一切正常 → 「切換為民國曆」；已是民國曆 → 「還原為西曆」。
- Windows 10／11 缺少台灣地區套件 → 「補裝台灣地區套件」（官方下載）或「選擇本機 .cab」，補裝後**需要重新開機**。

備份檔放在 `%LOCALAPPDATA%\deitech_RocCalendarHelper\backup.json`；介面偏好存在 `HKCU\Software\deitech_RocCalendarHelper`。

## ✅ 相容性與驗證範圍

**僅支援 64 位元 Windows 10／11，不提供 32 位元版，也不支援 Windows 7／8。**

| 項目 | 狀態 |
|---|---|
| 6 項診斷（Windows 10 22H2 build 19044、Windows 11） | 已實測 |
| 切換／還原曆法（Windows 10 22H2）：讀回正確、工作列顯示民國年、還原後回到西曆 | 已實測 |
| 缺少台灣地區套件的 Windows 10：官方下載（大小、SHA-256、Microsoft 簽章驗證）、`DismApi.dll` 安裝（exit code 0）、重開機後診斷恢復正常 | 已實測（以已提權環境執行，未經 UAC 對話） |
| Windows 11 build 28000（en-US VM，缺台灣資料）：補裝（`DismApi.dll`，exit code 0）後診斷項目 1、4 由缺少變正常；重開機後仍正常、強制切換民國曆生效（重開機後那一步以 `dism.exe` 補裝驗證） | 已實測（已提權環境，未經 UAC 對話）；系統沒有 `Language.LocaleData~~~zh-TW` 可補裝項目，故 Windows 11 也使用同一份官方 `.cab` |
| 其他 Windows 11 build、補裝後與 Windows Update／語言設定的長期互動 | **未驗證** |
| UAC 確認視窗的互動本身 | **未驗證** |
| 找不到 `DismApi.dll` 時退回 `dism.exe` 的路徑 | **未驗證** |
| Windows 11 在 zh-TW 語系下實際切換民國曆 | **未驗證** |
| 其他 Windows 10 build（19041–19043、19045）的補裝 | **未驗證**（程式允許 19041–19045，實測只做 19044） |

## 🔒 隱私

不上傳任何個人資料。只有兩種連線：「檢查更新」讀取本倉庫的 GitHub Releases，「補裝」從 Microsoft 官方網址下載一個 `.cab`（固定大小與雜湊，並驗證 Microsoft 簽章）。

## ❓ 常見問題

**切換會不會影響其他使用者？** 不會，只改目前使用者的地區設定。

**還原後會回到什麼？** 回到切換前的備份值；找不到備份時回到標準西曆（`yyyy/M/d`）。

**補裝後要重新開機嗎？** 要，依畫面提示重新開機後再檢查。Windows 11 的補裝只在 build 28000 測過，其他 build 請自行評估。

## 💬 問題回報

請到 [Issues](https://github.com/robert820/roc-calendar-helper/issues) 回報，並附上 Windows 版本（build 號）與程式畫面。

## 📄 授權

專有免費軟體授權，見 [LICENSE](LICENSE)；第三方元件見 [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)。

© 2026 得翼科技 DEI Tech
