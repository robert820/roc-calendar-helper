<div align="center">

<a href="https://blog.dei3c.com" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="得翼科技 | 民国年份切换工具" height="70" />
</a>

<br /><br />

[繁體中文](../../README.md) · **简体中文** · [English](README_en.md)

# 民国年份切换工具

### 检查 Windows 能否显示民国年，缺什么补什么，一键切换或还原 · `v1.0.0`

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011%20(x64)-4F46E5?style=flat-square&logo=windows)](#-兼容性与验证范围)
[![License](https://img.shields.io/badge/License-Freeware-4F46E5?style=flat-square)](../../LICENSE)
[![Download](https://img.shields.io/badge/Download-GitHub%20Releases-4F46E5?style=flat-square&logo=github)](https://github.com/robert820/roc-calendar-helper/releases)

</div>

---

## 📖 软件简介

Windows 的“中华民国历”需要系统内包含台湾地区数据；缺少数据时，控制面板看不到民国年，任务栏日期也无法显示民国年。本工具全程采用 **100% 纯原生 Win32 API（零外部 `.exe`）**：

1. **诊断**：只读检查 6 项（台湾地区扩展包、系统代码页、台湾地区码映射、系统是否提供民国历、用户区域、当前历法与短日期），每项均附通俗说明。
2. **4 层自动适配补装**：缺少台湾地区包时，依次自动接力「同目录离线 `.cab` → 原生 `DismAddCapability`（FOD）→ 官方 `14393.0`／`17134.1` `.cab` 双备份下载（SHA-256＋微软签名校验）→ 手动选择本地 `.cab`」。
3. **切换／还原**：一键切换为民国历（短日期可选 `yyy/M/d` 或 `gg yyy/M/d`），切换前自动备份原设置，随时可一键还原为公历。

## ⬇️ 下载与使用

1. 前往 [GitHub Releases](https://github.com/robert820/roc-calendar-helper/releases) 下载 `roc_calendar_helper_x64.exe`（单一 64 位绿色免安装程序）。
2. 运行后按界面唯一主按钮提示操作即可（仅“补装台湾地区包”需要管理员权限，切换历法无需管理员）。

## 🖼️ 操作界面

| 浅色模式 | 深色模式 |
|---|---|
| ![主界面（浅色）](../../images/main-light.png) | ![主界面（深色）](../../images/main-dark.png) |

**Windows 10 切换民国历后任务栏右下角效果**：

![Windows 10 任务栏民国年特写](../../images/win10-taskbar.png)

## 💻 兼容性与验证范围

仅提供 **64 位（x64）** 版本。

| 系统版本 | 支持状态 | 说明 |
|---|---|---|
| **Windows 10（64 位，build ≥ 14393 / 1607–22H2＋LTSC）** | 支持（19044 已实机验证） | 完整支持诊断、4 层自动适配补装、民国历切换与还原 |
| **Windows 11（64 位，build ≥ 22000）** | 支持（26300／28000 已实机验证） | 完整支持诊断、4 层自动适配补装、民国历切换与还原 |

<details>
<summary>查看详细测试与验证记录</summary>

- **已实机验证**：
  - VM Windows 10（build 19044）：缺组件诊断、UAC 提权补装 `14393.0`、切换民国历后任务栏显示 `中華民國 115/12/4` 与还原公历。
  - 本机 Windows 11（build 26300）：6 项诊断、界面 100%／150%／200% DPI 浅深色、`DismApi.dll` 加载与导出解析。
  - VM Windows 11（build 28000）：`DismApi.dll` 补装 `14393.0` 与恢复正常。
  - 官方 `14393.0`（`Microsoft Corporation`）与 `17134.1`（`Microsoft Windows`）下载、SHA-256 与 Authenticode 签名验证。
- **尚未实机验证**：
  - 新版 `DismGetCapabilities` FFI 实机降级流程与 `17134.1` 实机安装。
  - Windows 10 1607–1909 与其他 Windows 11 build（如 22621）实机补装。
  - Windows 11 繁中实机切换民国历、以及长期 Windows Update 交互。

</details>

## 🔒 隐私与数据位置

- **不联网上传任何个人数据**：仅于“检查更新”连接 GitHub Releases，以及“补装”连接 Microsoft 官方网址（严格校验 SHA-256 与微软 Authenticode 签名）。
- **本地存储**：所有偏好设置与原始历法备份均仅储存在本地电脑，不会上传任何个人数据；切换前会自动备份原本的日期格式，随时可一键还原。

## ❓ 常见问题

1. **切换民国历会影响电脑上其他用户账号吗？**
   不会。切换与还原仅写入当前登录用户的设置（HKCU），不影响其他账号。
2. **补装台湾地区包后没有立刻出现民国历怎么办？**
   补装完成后请重新启动本工具再次诊断；部分系统需重启电脑后才会生效。

## 💬 问题反馈与支持

- **问题反馈**：若遇到任何问题或异常，欢迎至 [GitHub Issues](https://github.com/robert820/roc-calendar-helper/issues) 提交反馈。
- 🌐 **得翼科技官方网站**：[https://blog.dei3c.com](https://blog.dei3c.com)

## 📄 许可协议

本软件为免费软件（Freeware），许可协议见 [LICENSE](../../LICENSE)，第三方组件声明见 [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)。

<a href="https://slint.dev"><picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.png">
  <img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.png" alt="Made with Slint" width="160">
</picture></a>
