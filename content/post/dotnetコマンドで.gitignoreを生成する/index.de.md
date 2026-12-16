---
title: "Eine .gitignore-Datei mit dem dotnet-Befehl erstellen"
slug: "dotnetBefehlで.gitignoreを生成する"
date: 2022-09-13T00:25:12+09:00
tags: ["dotnet","git"]
draft: false
image: "img_1.webp"
categories: ["tools-development-environment"]
description: "So erstellen Sie mit dem .NET SDK eine .gitignore-Datei, installieren das aktuelle LTS-SDK und vermeiden das versehentliche Überschreiben einer vorhandenen Datei."
---
## Das .NET SDK installieren

`dotnet new gitignore` ist eine Vorlage im .NET SDK. Am 12. Dezember 2026 ist .NET 10 die unterstützte LTS-Version. Der Support für .NET 6 endete am 12. November 2024; verwenden Sie diese Version daher nicht für eine neue Einrichtung.

Unter Windows lässt sich das .NET 10 SDK mit WinGet installieren. Starten Sie das Terminal mit Administratorrechten, wenn Sie es systemweit installieren.

```powershell
winget install Microsoft.DotNet.SDK.10
```

Mit diesem Befehl sehen Sie die installierten SDK-Versionen:

```sh
dotnet --list-sdks
```

## .gitignore erstellen

Wechseln Sie im Terminal zum Stammverzeichnis Ihres Repositorys und führen Sie diesen Befehl aus:

```sh
dotnet new gitignore
```

Der Befehl erstellt eine Datei namens `.gitignore`. Prüfen Sie die Datei, bevor Sie sie committen. Die Vorlage wird mit dem SDK ausgeliefert; ihre Regeln können sich daher zwischen SDK-Versionen ändern. Dieser Ausschnitt stammt aus .NET SDK 10.0.401:

```gitignore
# dotenv files
.env

# Build results
[Bb]in/
[Oo]bj/
.vs/
```

Wenn bereits eine `.gitignore` vorhanden ist, bricht der Befehl mit Exitcode 73 ab und lässt die Datei unverändert. Prüfen oder sichern Sie die vorhandene Datei, bevor Sie sie bewusst mit `--force` ersetzen. Mit `--dry-run` können Sie den Vorgang vorab anzeigen lassen.

Eine bereits von Git erfasste Datei wird nicht allein dadurch aus dem Index entfernt, dass sie in `.gitignore` eingetragen wird.

## Quellen

- [.NET unter Windows installieren](https://learn.microsoft.com/de-de/dotnet/core/install/windows)
- [.NET-Support-Richtlinie](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core)
- [Vorinstallierte Vorlagen für dotnet new](https://learn.microsoft.com/de-de/dotnet/core/tools/dotnet-new-sdk-templates)

Stand der Informationen: 12. Dezember 2026.
