---
title: "Generate a .gitignore with the dotnet Command"
slug: "dotnetCommandで.gitignoreを生成する"
date: 2022-09-13T00:25:12+09:00
tags: ["dotnet","git"]
draft: false
image: "img_1.webp"
categories: ["tools-development-environment"]
description: "Create a project .gitignore from the .NET SDK, install the current LTS SDK, preview the generated file, and avoid overwriting an existing .gitignore by accident."
---
## Install the .NET SDK

`dotnet new gitignore` is a template included with the .NET SDK. As of December 12, 2026, .NET 10 is the supported LTS release. .NET 6 support ended on November 12, 2024, so do not use it for a new setup.

On Windows, install the .NET 10 SDK with WinGet. Open the terminal as an administrator if you are installing it system-wide.

```powershell
winget install Microsoft.DotNet.SDK.10
```

Check which SDKs are installed with:

```sh
dotnet --list-sdks
```

## Generate .gitignore

In a terminal, go to your repository root and run:

```sh
dotnet new gitignore
```

The command creates `.gitignore`. Review the file before committing it. The template ships with the SDK, so its rules can change between SDK versions. This excerpt was generated with .NET SDK 10.0.401:

```gitignore
# dotenv files
.env

# Build results
[Bb]in/
[Oo]bj/
.vs/
```

If `.gitignore` already exists, the command stops with exit code 73 and preserves the file. To replace it intentionally, review or back up the current file first, then use `--force`. Use `--dry-run` to preview the operation.

Adding a tracked file to `.gitignore` does not remove it from Git’s index.

## References

- [Install .NET on Windows](https://learn.microsoft.com/en-us/dotnet/core/install/windows)
- [.NET support policy](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core)
- [Default templates for dotnet new](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-new-sdk-templates)

Information checked: December 12, 2026.
