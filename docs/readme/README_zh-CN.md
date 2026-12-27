<div align="center">

<a href="https://blog.dei3c.com/" target="_blank" rel="noopener noreferrer">
  <img src="https://github.com/user-attachments/assets/2830eb70-512c-4ddb-87ec-5213a6e465b1" alt="得翼科技 | 民国年／农历转换与任务栏小帮手 (ROC Calendar Helper)" width="300" />
</a>

<h1>民国年／农历转换与任务栏小帮手 (ROC Calendar Helper)</h1>

<p>提供 Windows 任务栏民国年与农历日期显示、法定节假日查询与年份转换</p>

<p>
  <a href="../../README.md">繁體中文</a> ·
  <strong>简体中文</strong> ·
  <a href="README_en.md">English</a>
</p>

<p>
  <a href="https://github.com/robert820/roc-calendar-helper/releases/latest"><img src="https://img.shields.io/github/v/release/robert820/roc-calendar-helper?style=flat-square&label=Release" alt="Release" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows-0078D4?style=flat-square" alt="Platform" />
  <a href="../../LICENSE"><img src="https://img.shields.io/badge/License-Freeware-4C1?style=flat-square" alt="License" /></a>
</p>

</div>

> [!NOTE]
> 本软件为闭源免费软件（Freeware），授权条款请见 [LICENSE](../../LICENSE)。

| 浅色模式 | 深色模式 |
| :---: | :---: |
| <img src="../../images/main-light.png" alt="浅色模式" width="400" /> | <img src="../../images/main-dark.png" alt="深色模式" width="400" /> |

<p align="center"><img src="../../images/win10-taskbar.png" alt="Windows 10 任务栏显示" width="640" /></p>

## 主要功能

- **6 项唯读诊断**：检查台湾地区扩展、系统字码页、台湾地区码映射、民国历支持、用户语系与目前历法，每项皆附白话说明。
- **4 层自动适配补装**：依序尝试同目录脱机 .cab、原生 DismAddCapability（FOD）、官方 .cab 双备援下载（SHA-256 与微软 Authenticode 签章验证）、手动选取本机 .cab。
- **一键切换民国历与还原**：支持 yyy/M/d 或 gg yyy/M/d 短日期格式，切换前自动备份原设置至本机 JSON，可随时还原西历。
- **纯原生 Win32 API、零遥测**：不调用外部 .exe，所有设置与备份仅存本机，不上传任何个人数据。

## 下载与验证

| 文件 | 大小 | VirusTotal |
| --- | --- | --- |
| `RocCalendarHelper-v1.0.0.exe` | `5.35 MB` | [VirusTotal](https://www.virustotal.com/gui/file/702270f97952df6d1e32dc4677499d21e8a63ac9b4fc37229179ab708216e091) |

<details><summary><strong>SHA-256 哈希值与验证指令</strong></summary>

`702270f97952df6d1e32dc4677499d21e8a63ac9b4fc37229179ab708216e091`

```powershell
certutil -hashfile RocCalendarHelper-v1.0.0.exe SHA256
```

</details>

## 系统需求

| 操作系统 | 支持状态 | 说明 |
| --- | --- | --- |
| Windows 11 / 10 (64-bit) | 完整支持 | 当前 `RocCalendarHelper-v1.0.0.exe` 为 **64 位（`x64` / `0x8664`）** 可执行文件，仅支持 64 位 Windows 10／11，支持任务栏与高 DPI 显示 |

## 支持与官方专页

- DEI 3C 官方博客（介绍、教程与更新）：[blog.dei3c.com](https://blog.dei3c.com/2026/12/windows-roc-calendar-helper.html)
- 下载与更新记录：[GitHub Releases](https://github.com/robert820/roc-calendar-helper/releases/latest)
- 问题反馈与建议：[GitHub Issues](https://github.com/robert820/roc-calendar-helper/issues)

## 授权与第三方声明

- 授权条款：[LICENSE](../../LICENSE)
- 第三方组件授权声明：[THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)

<a href="https://slint.dev/"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-dark.svg"><img src="https://raw.githubusercontent.com/slint-ui/slint/master/logo/MadeWithSlint-logo-light.svg" alt="Made with Slint" width="140"></picture></a>
