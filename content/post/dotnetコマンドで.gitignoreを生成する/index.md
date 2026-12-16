---
title: "dotnetコマンドで.gitignoreを生成する"
slug: "dotnetコマンドで.gitignoreを生成する"
date: 2022-09-13T00:25:12+09:00
tags: ["dotnet","git"]
draft: false
image: "img_1.webp"
categories: ["tools-development-environment"]
description: "現行の.NET SDKからプロジェクト用の.gitignoreを作成する方法を解説。LTS版の導入、既存ファイルを保護する動作、SDKによるテンプレート差も紹介します。"
---
## .NET SDKをインストールする

`dotnet new gitignore`は.NET SDKに含まれるテンプレートです。2026年12月12日時点では.NET 10がサポート中のLTS版です。.NET 6のサポートは2024年11月12日に終了しているため、新規セットアップには使わないでください。

WindowsではWinGetを使って.NET 10 SDKをインストールできます。システム全体にインストールする場合は、管理者権限でターミナルを起動します。

```powershell
winget install Microsoft.DotNet.SDK.10
```

インストール済みSDKは次のコマンドで確認できます。

```sh
dotnet --list-sdks
```

## .gitignoreを生成する

ターミナルでリポジトリのルートに移動し、次を実行します。

```sh
dotnet new gitignore
```

`.gitignore`が作成されます。必要に応じて内容を確認してからコミットしてください。テンプレートはSDKに含まれるため、生成されるルールはSDKのバージョンによって変わります。以下は.NET SDK 10.0.401で生成したファイルの抜粋です。

```gitignore
# dotenv files
.env

# Build results
[Bb]in/
[Oo]bj/
.vs/
```

`.gitignore`がすでにある場合、コマンドは既存ファイルを上書きせず、終了コード73で中止します。意図して置き換える場合だけ、既存の内容を確認・バックアップしたうえで`--force`を指定してください。上書き内容を事前確認するには`--dry-run`を使えます。

なお、すでにGitで追跡されているファイルは、`.gitignore`に追加しただけでは追跡対象から外れません。

## 参考資料

- [Windowsに.NETをインストールする](https://learn.microsoft.com/ja-jp/dotnet/core/install/windows)
- [.NETのサポートポリシー](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core)
- [dotnet newの既定テンプレート](https://learn.microsoft.com/ja-jp/dotnet/core/tools/dotnet-new-sdk-templates)

情報確認日：2026年12月12日。
