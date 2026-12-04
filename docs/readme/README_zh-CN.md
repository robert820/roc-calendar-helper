<div align="center">

<img src="../../images/app-icon.png" alt="民国年份设置与修复工具" height="80" />

<br /><br />

[繁體中文](../../README.md) · **简体中文** · [English](README_en.md)

# 民国年份设置与修复工具

### 检查 Windows 能否显示民国年，缺什么补什么，一键切换或还原
> **开发中**：当前为 v1.0.0，功能范围与已验证项目见下方“兼容性与验证范围”。

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20(x64)-blue?style=flat-square&logo=windows)](#-兼容性与验证范围)
[![License](https://img.shields.io/badge/License-Freeware-informational?style=flat-square)](../../LICENSE)
[![Download](https://img.shields.io/badge/Download-GitHub%20Releases-blue?style=flat-square&logo=github)](https://github.com/robert820/roc-calendar-helper/releases)

</div>

---

## 📖 软件简介

Windows 的“中华民国历”需要系统内有台湾地区数据；数据缺失时，控制面板看不到民国年，任务栏日期也无法显示民国年。本工具做三件事：

1. **诊断**：只读检查 6 项（台湾地区扩展包、系统代码页、台湾地区码映射、系统是否提供民国历、用户区域、当前历法与短日期），每项都说明原因。
2. **补装**：在 Windows 10／11 缺少台湾地区包时，下载 Microsoft 官方 `.cab`、验证后安装（需要系统管理员授权）。
3. **切换／还原**：把当前用户的历法切为民国历（短日期可选 `yyy/M/d` 或 `gg yyy/M/d`），并先备份原设置；随时可还原为西历。

## 🖼️ 操作画面

| 浅色 | 深色 |
|---|---|
| ![主界面（浅色）](../../images/main-light.png) | ![主界面（深色）](../../images/main-dark.png) |

切换为民国历后，Windows 10 任务栏右下角的日期显示（Windows 10 虚拟机实测，`gg yyy/M/d` 格式）：

![Windows 10 任务栏](../../images/win10-taskbar.png)

> `gg` 显示的年号文字由 Windows 决定，会随已安装的台湾地区包版本而不同（实测有“台灣”与“中華民國”两种），本工具的预览会读取本机实际年号。

## ⬇️ 下载与使用说明

从 [GitHub Releases](https://github.com/robert820/roc-calendar-helper/releases) 下载 `roc_calendar_helper_x64.exe`（免安装、单一文件）。按界面上唯一的主要按钮操作：

- 一切正常 → “切换为民国历”；已是民国历 → “还原为西历”。
- Windows 10／11 缺少台湾地区包 → “补装台湾地区包”（官方下载）或“选择本地 .cab”，补装后**需要重启**。

备份文件位于 `%LOCALAPPDATA%\deitech_RocCalendarHelper\backup.json`；界面偏好保存在 `HKCU\Software\deitech_RocCalendarHelper`。

## ✅ 兼容性与验证范围

**仅支持 64 位 Windows 10／11，不提供 32 位版本，也不支持 Windows 7／8。**

| 项目 | 状态 |
|---|---|
| 6 项诊断（Windows 10 22H2 build 19044、Windows 11） | 已实测 |
| 切换／还原历法（Windows 10 22H2）：读回正确、任务栏显示民国年、还原后回到西历 | 已实测 |
| 缺少台湾地区包的 Windows 10：官方下载（大小、SHA-256、Microsoft 签名验证）、`DismApi.dll` 安装（exit code 0）、重启后诊断恢复正常 | 已实测（在已提权环境执行，未经 UAC 对话框） |
| Windows 11 build 28000（en-US 虚拟机，缺台湾数据）：补装（`DismApi.dll`，exit code 0）后诊断项目 1、4 由缺少变正常；重启后仍正常、强制切换民国历生效（重启后那一步以 `dism.exe` 补装验证） | 已实测（已提权环境，未经 UAC 对话框）；该系统没有 `Language.LocaleData~~~zh-TW` 可补装项，故 Windows 11 也使用同一份官方 `.cab` |
| 其他 Windows 11 build、补装后与 Windows Update／语言设置的长期交互 | **未验证** |
| UAC 确认窗口的交互本身 | **未验证** |
| 找不到 `DismApi.dll` 时退回 `dism.exe` 的路径 | **未验证** |
| Windows 11 在 zh-TW 区域下实际切换民国历 | **未验证** |
| 其他 Windows 10 build（19041–19043、19045）的补装 | **未验证**（程序允许 19041–19045，实测仅 19044） |

## 🔒 隐私

不上传任何个人数据。只有两种联网：“检查更新”读取本仓库的 GitHub Releases，“补装”从 Microsoft 官方网址下载一个 `.cab`（固定大小与哈希，并验证 Microsoft 签名）。

## ❓ 常见问题

**会影响其他用户吗？** 不会，只改当前用户的区域设置。

**还原后会回到什么？** 回到切换前的备份值；找不到备份时回到标准西历（`yyyy/M/d`）。

**补装后需要重启吗？** 需要，按提示重启后再检查。Windows 11 的补装只在 build 28000 测过，其他 build 请自行评估。

## 💬 问题反馈

请到 [Issues](https://github.com/robert820/roc-calendar-helper/issues) 反馈，并附上 Windows 版本（build 号）与程序画面。

## 📄 授权

专有免费软件授权，见 [LICENSE](../../LICENSE)；第三方组件见 [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)。

© 2026 得翼科技 DEI Tech
