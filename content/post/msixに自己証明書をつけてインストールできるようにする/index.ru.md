---
title: 'Обязательно для разработчиков приложений для Windows! Как добавить самоподписанный сертификат к MSIX и установить локально'
slug: "msixにСамозаверенный сертификатをつけてУстановкаできるようにする"
date: 2025-08-30T04:18:04+09:00
lastmod: "2026-12-15"
tags: ["msix", "самоподписанный сертификат", "установка"]
draft: false
image: "img.webp"
categories: ["it-technology"]
description: 'Инструкция по созданию, добавлению в доверенные и использованию самоподписанного сертификата для подписи MSIX при локальной разработке и тестировании с PowerShell и SignTool.'
---

# Установка MSIX с использованием самоподписанного сертификата

Для установки пакета MSIX требуется действительная подпись. Для разработки и тестирования можно использовать самоподписанный сертификат, но его имя Publisher должно совпадать с манифестом, а каждое тестовое устройство должно ему доверять. Самоподпись не предназначена для публичного распространения.
---

## 1. Создание самоподписанного сертификата

Создайте сертификат для разработки и тестирования. `CN=MyPublisher` — пример: замените его точным значением атрибута `Identity Publisher` в `AppxManifest.xml`. Команда создаёт сертификат для подписи кода в хранилище сертификатов текущего пользователя. Самоподписанные сертификаты предназначены только для разработки и тестирования.

```powershell
$cert = New-SelfSignedCertificate -Type Custom -Subject "CN=MyPublisher" `
  -KeyUsage DigitalSignature `
  -TextExtension @("2.5.29.37={text}1.3.6.1.5.5.7.3.3", "2.5.29.19={text}") `
  -CertStoreLocation "Cert:\CurrentUser\My" `
  -FriendlyName "MyApp Development Signing"
```

## 2. Экспорт открытого сертификата (.cer)

Экспортируйте открытую часть сертификата подписи в файл `.cer`. Он не содержит закрытый ключ.

```powershell
Export-Certificate -Cert $cert -FilePath .\devcert.cer
```

## 3. Добавление доверия сертификату на тестовых устройствах

На каждом тестовом устройстве откройте PowerShell от имени администратора и импортируйте открытый сертификат в хранилище `TrustedPeople` локального компьютера. Не помещайте самоподписанный сертификат подписи в доверенные корневые центры сертификации: сертификат, не являющийся корневым ЦС, неоправданно расширит доверие устройства.

```powershell
Import-Certificate -FilePath .\devcert.cer `
  -CertStoreLocation "Cert:\LocalMachine\TrustedPeople"
```

## 4. Подписание и проверка MSIX

Используйте `SignTool` из Windows SDK, указав отпечаток сертификата из хранилища, а затем проверьте подпись. `/fd SHA256` должен соответствовать методу хеширования пакета; для MSIX обычно применяется SHA256. Имя субъекта сертификата также должно совпадать с Publisher пакета.

```powershell
# Keep this PowerShell session open from step 1.
signtool sign /fd SHA256 /sha1 $cert.Thumbprint .\MyApp.msix
signtool verify /pa /v .\MyApp.msix
```

## 5. Локальная установка MSIX

После добавления сертификата в доверенные дважды щёлкните файл `.msix` в Проводнике или выполните команду ниже. В Windows 10 версии 2004 и новее и Windows 11 подписанные пакеты MSIX вне Store обычно устанавливаются без отдельного включения боковой загрузки. В более старых версиях Windows 10 и на управляемых устройствах могут потребоваться изменения параметров или политики. `Add-AppxPackage` устанавливает приложение для текущего пользователя.

```powershell
Add-AppxPackage -Path .\MyApp.msix
```

## 6. Заключение

Используйте самоподписанные сертификаты только на управляемых устройствах разработки и тестирования и передавайте тестировщикам только открытый файл `.cer`. Не распространяйте закрытый ключ или PFX. Для публичного распространения используйте подпись Microsoft Store, Azure Artifact Signing или другой способ, которому доверяют целевые устройства.

## 7. Источники

- [Microsoft Learn: Sign your MSIX package](https://learn.microsoft.com/en-us/windows/msix/package/sign-msix-package-guide)
- [Microsoft Learn: MSIX troubleshooting guide](https://learn.microsoft.com/en-us/windows/msix/msix-troubleshooting-guide)
- [Microsoft Learn: Sign an app package using SignTool](https://learn.microsoft.com/en-us/windows/msix/package/sign-app-package-using-signtool)
- [Microsoft Learn: Code signing options for Windows app developers](https://learn.microsoft.com/windows/apps/package-and-deploy/code-signing-options)
- [Microsoft Learn: MSIX on Windows 10 and Windows 11](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/msix-windows10-windows11)
- [Microsoft Learn: Add-AppxPackage](https://learn.microsoft.com/en-us/powershell/module/appx/add-appxpackage?view=windows-11)

---
