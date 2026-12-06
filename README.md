# GameAutomation（熱血助手）

A Windows desktop app that schedules and runs repetitive tasks in a browser-based strategy game, across one or several game windows. This repository holds the [release downloads](https://github.com/kley9903/GameAutomation/releases); the source code is private.

[![Latest release](https://img.shields.io/github/v/release/kley9903/GameAutomation)](https://github.com/kley9903/GameAutomation/releases/latest)

**Personal project, Sep 2026–present · C#, .NET 8, WPF, JavaScript · AI-assisted**

[User guide](docs/user-guide.md) · [Changelog](CHANGELOG.md) · [中文說明](#中文說明)

![Home page](docs/images/home.png)

Current development interface, rendered on 7 Dec 2026 with empty, isolated data. The released version may differ slightly.

目前開發介面（2026-12-07），使用空白隔離資料渲染；已發布版本可能略有不同。

## Features

- **Scheduling:** run tasks at set times or on demand, duplicate and enable or disable them, and see today's status on the home page.
- **Game windows:** keep separate logins per window, set 6–60 FPS for each, and assign tasks to one or several windows.
- **Task automation:** combat dispatch, shop purchases, bounty missions, chest opening, warehouse collection and other in-game routines.
- **Challenge mode:** run 過關斬將 across selected windows, choose talents and skill priorities, and stop after clearing the target stage.
- **Data collection:** gather supported in-game lists and export them to Excel.
- **Batch code redemption:** paste codes, remove duplicates and redeem them window by window.
- **Desktop experience:** Traditional Chinese, Simplified Chinese and English; light and dark themes; system tray; operation log.

## How it works

The WPF app schedules tasks and manages the game windows. For most features it connects to a local Microsoft Edge window over the Chrome DevTools Protocol and runs JavaScript on the game page. Updates use Velopack: the app verifies the publisher signature (ECDSA) on the release catalog and the SHA-256 of the package.

## Install

Requirements: 64-bit Windows 10 or 11, Microsoft Edge, and an activation code. The .NET runtime is included.

1. Download `GameAutomation-win-Portable.zip` from the [latest release](https://github.com/kley9903/GameAutomation/releases/latest).
2. Extract the whole archive and keep its files together.
3. Run `GameAutomation.exe` and enter the activation code.

The executable has no Windows code-signing certificate, so Windows may show a warning. `SHA256.txt` in each release lists the file hashes:

```powershell
Get-FileHash .\GameAutomation-win-Portable.zip -Algorithm SHA256
```

The `.nupkg` and `.json` files are for the in-app updater; you do not need to open them.

## Update

The app checks for updates hourly while it is open. You can also check from **Settings → About**. After you confirm, it stops running tasks, installs the update and restarts. Settings, schedules and activation data in `user-data` are kept. Enabled schedules resume after the restart; repeating battle runs have to be started again by hand.

See the [changelog](CHANGELOG.md) for a summary and the [release notes](https://github.com/kley9903/GameAutomation/releases) (Chinese) for every version.

## How it was built

The code was written mainly by AI coding tools (Codex and Claude Code). I set the requirements, made the technical decisions, integrated the work, and tested and accepted the releases.

This is an unofficial personal tool, not affiliated with or endorsed by the game's developer or publisher.

## 中文說明

在 Windows 上為一款瀏覽器策略遊戲排程及執行重複操作的桌面工具，可管理多個遊戲視窗。本倉庫只放發行檔，原始碼不公開。

**功能：** 定時任務、多視窗管理、出兵、商店、治安、開箱、倉庫、過關斬將（多視窗、天賦與秘笈優先順序、達標停止）、資料收集與 Excel 匯出、批次兌換碼；介面支援繁體中文、简体中文及 English。

**安裝：** 在[最新版本](https://github.com/kley9903/GameAutomation/releases/latest)下載 `GameAutomation-win-Portable.zip`，完整解壓後執行 `GameAutomation.exe`，輸入啟用碼。需要 64 位元 Windows 10／11 及 Microsoft Edge；程式未附 Windows 程式碼簽章，系統可能會顯示警告。

**更新：** 程式開啟時每小時檢查一次，也可到「設定 → 關於」按「檢查更新」。確認後會停止任務、安裝並重新啟動，`user-data` 內的設定、排程和啟用資料會保留。已啟用的排程會自動恢復，推關與虎牢循環要手動啟動。

詳細步驟見[使用說明](docs/user-guide.md#使用說明)，版本摘要見[更新摘要](CHANGELOG.md)。

**AI 協作：** 程式碼主要由 AI 工具（Codex、Claude Code）撰寫；作者負責需求、技術判斷、整合及測試驗收。

本工具為非官方個人作品，與遊戲開發商及發行商無關。
