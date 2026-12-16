---
title: "dotnet कमांड से .gitignore बनाना"
slug: "dotnetकमांडで.gitignoreを生成する"
date: 2022-09-13T00:25:12+09:00
tags: ["dotnet","git"]
draft: false
image: "img_1.webp"
categories: ["tools-development-environment"]
description: "मौजूदा LTS .NET SDK स्थापित करके प्रोजेक्ट के लिए .gitignore बनाने का तरीका, साथ ही मौजूदा फ़ाइल को गलती से ओवरराइट करने और SDK टेम्पलेट बदलने की जानकारी।"
---
## .NET SDK स्थापित करें

`dotnet new gitignore` .NET SDK में शामिल टेम्पलेट है। 12 दिसंबर 2026 तक, .NET 10 समर्थित LTS संस्करण है। .NET 6 का समर्थन 12 नवंबर 2024 को समाप्त हो गया था, इसलिए नई स्थापना में उसका उपयोग न करें।

Windows पर WinGet से .NET 10 SDK स्थापित करें। यदि इसे पूरे सिस्टम के लिए स्थापित कर रहे हैं, तो टर्मिनल व्यवस्थापक के रूप में खोलें।

```powershell
winget install Microsoft.DotNet.SDK.10
```

स्थापित SDK देखने के लिए:

```sh
dotnet --list-sdks
```

## .gitignore बनाएँ

टर्मिनल में रिपॉज़िटरी के रूट पर जाएँ और चलाएँ:

```sh
dotnet new gitignore
```

यह `.gitignore` फ़ाइल बनाता है। कमिट करने से पहले इसकी सामग्री जाँचें। टेम्पलेट SDK के साथ आता है, इसलिए नियम SDK संस्करण के अनुसार बदल सकते हैं। नीचे .NET SDK 10.0.401 से बनाई गई फ़ाइल का अंश है:

```gitignore
# dotenv files
.env

# Build results
[Bb]in/
[Oo]bj/
.vs/
```

यदि `.gitignore` पहले से मौजूद है, तो कमांड exit code 73 के साथ रुकती है और पुरानी फ़ाइल को सुरक्षित रखती है। उसे जानबूझकर बदलने के लिए पहले जाँचें या बैकअप लें, फिर `--force` इस्तेमाल करें। काम का सार पहले देखने के लिए `--dry-run` चलाएँ।

Git द्वारा पहले से ट्रैक की गई फ़ाइल को `.gitignore` में जोड़ने से वह Git इंडेक्स से नहीं हटती।

## संदर्भ

- [Windows पर .NET स्थापित करें](https://learn.microsoft.com/en-us/dotnet/core/install/windows)
- [.NET समर्थन नीति](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core)
- [dotnet new के डिफ़ॉल्ट टेम्पलेट](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnet-new-sdk-templates)

जानकारी जाँचने की तारीख: 12 दिसंबर 2026।
