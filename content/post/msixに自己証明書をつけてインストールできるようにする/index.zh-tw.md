---
title: 'Windows 應用程式開發者必看！為 MSIX 附加自我簽署憑證並進行本機安裝的方法'
slug: "msixに自我簽署憑證をつけて安裝できるようにする"
date: 2025-08-30T04:18:04+09:00
lastmod: "2026-12-15"
tags: ["msix", "自簽憑證", "安裝"]
draft: false
image: "img.webp"
categories: ["it-technology"]
description: '說明如何使用PowerShell與SignTool建立、信任並使用自簽憑證，為本機開發與測試簽署MSIX。'
---

# 為 msix 加上自簽憑證以便安裝

安裝MSIX套件需要有效簽章。開發與測試時可以使用自簽憑證，但其Publisher名稱必須與資訊清單一致，而且每台測試裝置都必須信任該憑證。自簽不適用於公開發佈。
---

## 1. 建立自簽憑證

建立開發與測試用憑證。`CN=MyPublisher`只是範例，請替換成`AppxManifest.xml`中`Identity Publisher`屬性的完全相同值。此命令會在目前使用者的憑證存放區建立程式碼簽署憑證。自簽憑證僅用於開發與測試。

```powershell
$cert = New-SelfSignedCertificate -Type Custom -Subject "CN=MyPublisher" `
  -KeyUsage DigitalSignature `
  -TextExtension @("2.5.29.37={text}1.3.6.1.5.5.7.3.3", "2.5.29.19={text}") `
  -CertStoreLocation "Cert:\CurrentUser\My" `
  -FriendlyName "MyApp Development Signing"
```

## 2. 匯出公開憑證（.cer）

將簽署憑證的公開部分匯出為`.cer`檔案。該檔案不含私密金鑰。

```powershell
Export-Certificate -Cert $cert -FilePath .\devcert.cer
```

## 3. 在測試裝置上信任憑證

在每台測試裝置上，以系統管理員身分開啟PowerShell，並將公開憑證匯入本機電腦的`TrustedPeople`存放區。不要將自簽簽署憑證放入「受信任的根憑證授權單位」；把非根憑證放在那裡會不必要地擴大裝置的信任範圍。

```powershell
Import-Certificate -FilePath .\devcert.cer `
  -CertStoreLocation "Cert:\LocalMachine\TrustedPeople"
```

## 4. 簽署並驗證MSIX

使用Windows SDK中的`SignTool`指定憑證存放區中的指紋進行簽署，然後驗證簽章。`/fd SHA256`必須符合套件的雜湊方法；MSIX通常使用SHA256。憑證主體名稱也必須與套件的Publisher一致。

```powershell
# Keep this PowerShell session open from step 1.
signtool sign /fd SHA256 /sha1 $cert.Thumbprint .\MyApp.msix
signtool verify /pa /v .\MyApp.msix
```

## 5. 在本機安裝MSIX

信任憑證後，可以在檔案總管中按兩下`.msix`檔案，或執行下列命令。在Windows 10 2004版及更新版本與Windows 11上，已簽署的非Store MSIX通常不必另外啟用側載即可安裝。較舊的Windows 10或受管理裝置可能需要調整設定或原則。`Add-AppxPackage`會為目前使用者安裝應用程式。

```powershell
Add-AppxPackage -Path .\MyApp.msix
```

## 6. 總結

自簽憑證僅用於受管理的開發或測試裝置，並且只提供公開`.cer`檔案給測試者。請勿散布私密金鑰或PFX。公開發佈時，請使用Microsoft Store簽署、Azure Artifact Signing，或目標裝置信任的其他簽署方式。

## 7. 參考資料

- [Microsoft Learn: Sign your MSIX package](https://learn.microsoft.com/en-us/windows/msix/package/sign-msix-package-guide)
- [Microsoft Learn: MSIX troubleshooting guide](https://learn.microsoft.com/en-us/windows/msix/msix-troubleshooting-guide)
- [Microsoft Learn: Sign an app package using SignTool](https://learn.microsoft.com/en-us/windows/msix/package/sign-app-package-using-signtool)
- [Microsoft Learn: Code signing options for Windows app developers](https://learn.microsoft.com/windows/apps/package-and-deploy/code-signing-options)
- [Microsoft Learn: MSIX on Windows 10 and Windows 11](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/msix-windows10-windows11)
- [Microsoft Learn: Add-AppxPackage](https://learn.microsoft.com/en-us/powershell/module/appx/add-appxpackage?view=windows-11)

---
