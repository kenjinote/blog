---
title: "إنشاء ملف .gitignore باستخدام أمر dotnet"
slug: "dotnetأمرで.gitignoreを生成する"
date: 2022-09-13T00:25:12+09:00
tags: ["dotnet","git"]
draft: false
image: "img_1.webp"
categories: ["tools-development-environment"]
description: "طريقة تثبيت إصدار LTS مدعوم من .NET SDK وإنشاء ملف .gitignore للمشروع، مع تجنب استبدال ملف موجود دون قصد."
---
## تثبيت .NET SDK

الأمر `dotnet new gitignore` هو قالب مضمّن في .NET SDK. حتى 12 ديسمبر 2026، الإصدار .NET 10 هو إصدار LTS المدعوم. انتهى دعم .NET 6 في 12 نوفمبر 2024، لذلك لا تستخدمه عند إعداد تثبيت جديد.

على Windows، ثبّت .NET 10 SDK باستخدام WinGet. افتح الطرفية بصلاحيات المسؤول إذا كنت تثبته على مستوى النظام.

```powershell
winget install Microsoft.DotNet.SDK.10
```

تحقق من حزم SDK المثبتة عبر:

```sh
dotnet --list-sdks
```

## إنشاء .gitignore

انتقل في الطرفية إلى جذر مستودعك وشغّل:

```sh
dotnet new gitignore
```

ينشئ الأمر ملف `.gitignore`. راجع محتواه قبل إيداعه. يأتي القالب مع SDK، لذا قد تتغير قواعده باختلاف إصدار SDK. المقتطف التالي من ملف أنشأه .NET SDK 10.0.401:

```gitignore
# dotenv files
.env

# Build results
[Bb]in/
[Oo]bj/
.vs/
```

إذا كان ملف `.gitignore` موجودًا مسبقًا، يتوقف الأمر برمز خروج 73 ويحافظ على الملف. لاستبداله عمدًا، راجع الملف أو احتفظ بنسخة منه أولًا، ثم استخدم `--force`. ويمكنك معاينة ملخص العملية باستخدام `--dry-run`.

إضافة ملف يتتبعه Git بالفعل إلى `.gitignore` لا تزيله من فهرس Git.

## المراجع

- [تثبيت .NET على Windows](https://learn.microsoft.com/en-us/dotnet/core/install/windows)
- [سياسة دعم .NET](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core)
- [القوالب الافتراضية لأمر dotnet new](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-new-sdk-templates)

تاريخ التحقق من المعلومات: 12 ديسمبر 2026.
