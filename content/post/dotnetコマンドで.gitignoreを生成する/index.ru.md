---
title: "Создание .gitignore с помощью команды dotnet"
slug: "dotnetКомандаで.gitignoreを生成する"
date: 2022-09-13T00:25:12+09:00
tags: ["dotnet","git"]
draft: false
image: "img_1.webp"
categories: ["tools-development-environment"]
description: "Как установить поддерживаемый LTS-выпуск .NET SDK и создать .gitignore для проекта, не перезаписав существующий файл случайно."
---
## Установка .NET SDK

`dotnet new gitignore` — шаблон, входящий в состав .NET SDK. По состоянию на 12 декабря 2026 года поддерживается .NET 10 LTS. Поддержка .NET 6 завершилась 12 ноября 2024 года, поэтому не используйте его для новой установки.

В Windows установите .NET 10 SDK с помощью WinGet. Если установка выполняется для всей системы, откройте терминал с правами администратора.

```powershell
winget install Microsoft.DotNet.SDK.10
```

Проверьте установленные SDK командой:

```sh
dotnet --list-sdks
```

## Создание .gitignore

В терминале перейдите в корень репозитория и выполните:

```sh
dotnet new gitignore
```

Команда создаст файл `.gitignore`. Проверьте его перед коммитом. Шаблон поставляется вместе с SDK, поэтому правила могут меняться от версии к версии. Ниже приведён фрагмент файла, созданного в .NET SDK 10.0.401:

```gitignore
# dotenv files
.env

# Build results
[Bb]in/
[Oo]bj/
.vs/
```

Если `.gitignore` уже существует, команда завершится с кодом 73, сохранив прежний файл. Чтобы намеренно заменить его, сначала проверьте или сохраните копию, затем укажите `--force`. Флаг `--dry-run` показывает краткое описание операции до её выполнения.

Добавление уже отслеживаемого Git файла в `.gitignore` не удаляет его из индекса.

## Источники

- [Установка .NET в Windows](https://learn.microsoft.com/ru-ru/dotnet/core/install/windows)
- [Политика поддержки .NET](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core)
- [Встроенные шаблоны dotnet new](https://learn.microsoft.com/ru-ru/dotnet/core/tools/dotnet-new-sdk-templates)

Информация проверена 12 декабря 2026 года.
