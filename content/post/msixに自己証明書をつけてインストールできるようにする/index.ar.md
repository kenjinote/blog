---
title: 'أمر لا بد منه لمطوري تطبيقات Windows! كيفية إضافة شهادة ذاتية التوقيع إلى MSIX وتثبيته محلياً'
slug: "msixにشهادة موقعة ذاتياをつけてتثبيتできるようにする"
date: 2025-08-30T04:18:04+09:00
lastmod: "2026-12-15"
tags: ["msix", "شهادة ذاتية", "تثبيت"]
draft: false
image: "img.webp"
categories: ["it-technology"]
description: 'خطوات باستخدام PowerShell وSignTool لإنشاء شهادة ذاتية التوقيع وإضافتها إلى الموثوق بها واستخدامها لتوقيع MSIX للتطوير والاختبار المحليين.'
---

# تثبيت MSIX باستخدام شهادة ذاتية التوقيع

يتطلب تثبيت حزمة MSIX توقيعًا صالحًا. يمكن استخدام شهادة ذاتية التوقيع للتطوير والاختبار، لكن يجب أن تطابق قيمة Publisher في بيان الحزمة وأن تثق بها كل أجهزة الاختبار. لا يصلح التوقيع الذاتي للتوزيع العام.
---

## 1. إنشاء شهادة ذاتية التوقيع

أنشئ شهادة للتطوير والاختبار. القيمة `CN=MyPublisher` مثال؛ استبدلها بالقيمة المطابقة تمامًا لخاصية `Identity Publisher` في `AppxManifest.xml`. ينشئ الأمر شهادة لتوقيع التعليمات البرمجية في مخزن شهادات المستخدم الحالي. تُستخدم الشهادات ذاتية التوقيع للتطوير والاختبار فقط.

```powershell
$cert = New-SelfSignedCertificate -Type Custom -Subject "CN=MyPublisher" `
  -KeyUsage DigitalSignature `
  -TextExtension @("2.5.29.37={text}1.3.6.1.5.5.7.3.3", "2.5.29.19={text}") `
  -CertStoreLocation "Cert:\CurrentUser\My" `
  -FriendlyName "MyApp Development Signing"
```

## 2. تصدير الشهادة العامة (.cer)

صدّر الجزء العام من شهادة التوقيع إلى ملف `.cer`؛ فهذا الملف لا يتضمن المفتاح الخاص.

```powershell
Export-Certificate -Cert $cert -FilePath .\devcert.cer
```

## 3. تثبيت الثقة بالشهادة على أجهزة الاختبار

على كل جهاز اختبار، افتح PowerShell بصلاحيات المسؤول واستورد الشهادة العامة إلى مخزن `TrustedPeople` للكمبيوتر المحلي. لا تضع شهادة توقيع ذاتية التوقيع في مراجع التصديق الجذرية الموثوقة؛ فإضافة شهادة غير جذرية هناك توسّع نطاق الثقة على الجهاز بلا حاجة.

```powershell
Import-Certificate -FilePath .\devcert.cer `
  -CertStoreLocation "Cert:\LocalMachine\TrustedPeople"
```

## 4. توقيع MSIX والتحقق منه

استخدم `SignTool` من Windows SDK مع بصمة الشهادة الموجودة في المخزن، ثم تحقّق من التوقيع. يجب أن يطابق `/fd SHA256` طريقة تجزئة الحزمة؛ ويشيع SHA256 في حزم MSIX. كما يجب أن يطابق اسم موضوع الشهادة قيمة Publisher في الحزمة.

```powershell
# Keep this PowerShell session open from step 1.
signtool sign /fd SHA256 /sha1 $cert.Thumbprint .\MyApp.msix
signtool verify /pa /v .\MyApp.msix
```

## 5. تثبيت MSIX محليًا

بعد إضافة الشهادة إلى الشهادات الموثوقة، انقر نقرًا مزدوجًا على ملف `.msix` في مستكشف الملفات أو نفّذ الأمر أدناه. في Windows 10 الإصدار 2004 وما بعده وWindows 11، يمكن عادة تثبيت حزم MSIX الموقعة من خارج Store دون تمكين التحميل الجانبي بشكل منفصل. قد تتطلب الإصدارات الأقدم أو الأجهزة المُدارة تغيير إعداد أو سياسة. يثبّت `Add-AppxPackage` التطبيق للمستخدم الحالي.

```powershell
Add-AppxPackage -Path .\MyApp.msix
```

## 6. الخلاصة

استخدم الشهادات ذاتية التوقيع على أجهزة تطوير أو اختبار مُدارة فقط، وسلّم المختبرين الملف العام `.cer` دون غيره. لا توزّع المفتاح الخاص أو ملف PFX. للتوزيع العام، استخدم توقيع Microsoft Store أو Azure Artifact Signing أو طريقة توقيع تثق بها الأجهزة المستهدفة.

## 7. المراجع

- [Microsoft Learn: Sign your MSIX package](https://learn.microsoft.com/en-us/windows/msix/package/sign-msix-package-guide)
- [Microsoft Learn: MSIX troubleshooting guide](https://learn.microsoft.com/en-us/windows/msix/msix-troubleshooting-guide)
- [Microsoft Learn: Sign an app package using SignTool](https://learn.microsoft.com/en-us/windows/msix/package/sign-app-package-using-signtool)
- [Microsoft Learn: Code signing options for Windows app developers](https://learn.microsoft.com/windows/apps/package-and-deploy/code-signing-options)
- [Microsoft Learn: MSIX on Windows 10 and Windows 11](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/msix-windows10-windows11)
- [Microsoft Learn: Add-AppxPackage](https://learn.microsoft.com/en-us/powershell/module/appx/add-appxpackage?view=windows-11)

---
