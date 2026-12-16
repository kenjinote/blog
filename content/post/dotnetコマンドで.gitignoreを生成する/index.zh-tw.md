---
title: "使用 dotnet 命令產生 .gitignore"
slug: "dotnet指令で.gitignoreを生成する"
date: 2022-09-13T00:25:12+09:00
tags: ["dotnet","git"]
draft: false
image: "img_1.webp"
categories: ["tools-development-environment"]
description: "說明如何安裝受支援的 .NET LTS SDK 並為專案產生 .gitignore，也介紹如何避免意外覆寫既有檔案，以及 SDK 版本造成的範本差異。"
---
## 安裝 .NET SDK

`dotnet new gitignore` 是 .NET SDK 內建的範本。截至2026年12月12日，.NET 10 是仍受支援的 LTS 版本。.NET 6 已於2024年11月12日結束支援，因此新安裝時請勿選用。

在 Windows 上可使用 WinGet 安裝 .NET 10 SDK。若要為整個系統安裝，請以系統管理員身分開啟終端機。

```powershell
winget install Microsoft.DotNet.SDK.10
```

使用下列指令查看已安裝的 SDK：

```sh
dotnet --list-sdks
```

## 產生 .gitignore

在終端機中切換至儲存庫根目錄，然後執行：

```sh
dotnet new gitignore
```

此指令會建立 `.gitignore` 檔案。提交前請檢查內容。範本隨 SDK 發佈，因此規則可能隨 SDK 版本而變。以下是使用 .NET SDK 10.0.401 產生的檔案片段：

```gitignore
# dotenv files
.env

# Build results
[Bb]in/
[Oo]bj/
.vs/
```

若 `.gitignore` 已存在，指令會以結束代碼73停止，並保留原檔案。若要刻意取代，請先檢查或備份，再使用 `--force`。可先用 `--dry-run` 查看操作摘要。

將 Git 已追蹤的檔案加入 `.gitignore`，不會將它從 Git 索引中移除。

## 參考資料

- [在 Windows 上安裝 .NET](https://learn.microsoft.com/zh-tw/dotnet/core/install/windows)
- [.NET 支援原則](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core)
- [dotnet new 的預設範本](https://learn.microsoft.com/zh-tw/dotnet/core/tools/dotnet-new-sdk-templates)

資訊核對日期：2026年12月12日。
