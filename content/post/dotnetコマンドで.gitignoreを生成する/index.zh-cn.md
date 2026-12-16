---
title: "使用 dotnet 命令生成 .gitignore"
slug: "dotnet命令で.gitignoreを生成する"
date: 2022-09-13T00:25:12+09:00
tags: ["dotnet","git"]
draft: false
image: "img_1.webp"
categories: ["tools-development-environment"]
description: "介绍如何安装受支持的 .NET LTS SDK 并为项目生成 .gitignore，同时说明如何避免意外覆盖已有文件以及 SDK 版本造成的模板差异。"
---
## 安装 .NET SDK

`dotnet new gitignore` 是 .NET SDK 自带的模板。截至2026年12月12日，.NET 10 是仍受支持的 LTS 版本。.NET 6 已于2024年11月12日结束支持，因此新安装时请勿选择它。

在 Windows 上可使用 WinGet 安装 .NET 10 SDK。如果要为整个系统安装，请以管理员身份打开终端。

```powershell
winget install Microsoft.DotNet.SDK.10
```

使用以下命令查看已安装的 SDK：

```sh
dotnet --list-sdks
```

## 生成 .gitignore

在终端中切换到仓库根目录，然后运行：

```sh
dotnet new gitignore
```

命令会创建 `.gitignore` 文件。提交前请检查文件内容。模板随 SDK 发布，因此规则可能随 SDK 版本变化。下面是使用 .NET SDK 10.0.401 生成的文件片段：

```gitignore
# dotenv files
.env

# Build results
[Bb]in/
[Oo]bj/
.vs/
```

如果 `.gitignore` 已存在，命令会以退出代码73停止，并保留原文件。如需有意替换，请先检查或备份，再使用 `--force`。可以先用 `--dry-run` 查看操作摘要。

将已被 Git 跟踪的文件加入 `.gitignore`，不会把它从 Git 索引中移除。

## 参考资料

- [在 Windows 上安装 .NET](https://learn.microsoft.com/zh-cn/dotnet/core/install/windows)
- [.NET 支持策略](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core)
- [dotnet new 的默认模板](https://learn.microsoft.com/zh-cn/dotnet/core/tools/dotnet-new-sdk-templates)

信息核对日期：2026年12月12日。
