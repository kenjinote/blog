---
title: 'Windows开发者必看！为MSIX添加自签名证书以进行本地安装的方法'
slug: "msixに自签名证书をつけて安装できるようにする"
date: 2025-08-30T04:18:04+09:00
lastmod: "2026-12-15"
tags: ["msix", "自签名证书", "安装"]
draft: false
image: "img.webp"
categories: ["it-technology"]
description: '介绍如何使用PowerShell和SignTool创建、信任并使用自签名证书，为本地开发和测试签署MSIX。'
---

# 使用自签名证书实现 MSIX 的安装

安装MSIX软件包需要有效签名。开发和测试时可以使用自签名证书，但其Publisher名称必须与清单一致，并且每台测试设备都必须信任该证书。自签名不适用于公开分发。
---

## 1. 创建自签名证书

创建开发和测试用证书。`CN=MyPublisher`只是示例，请将其替换为`AppxManifest.xml`中`Identity Publisher`属性的完全相同值。此命令会在当前用户的证书存储中创建代码签名证书。自签名证书仅用于开发和测试。

```powershell
$cert = New-SelfSignedCertificate -Type Custom -Subject "CN=MyPublisher" `
  -KeyUsage DigitalSignature `
  -TextExtension @("2.5.29.37={text}1.3.6.1.5.5.7.3.3", "2.5.29.19={text}") `
  -CertStoreLocation "Cert:\CurrentUser\My" `
  -FriendlyName "MyApp Development Signing"
```

## 2. 导出公有证书（.cer）

将签名证书的公有部分导出为`.cer`文件。该文件不包含私钥。

```powershell
Export-Certificate -Cert $cert -FilePath .\devcert.cer
```

## 3. 在测试设备上信任证书

在每台测试设备上，以管理员身份打开PowerShell，并将公有证书导入本地计算机的`TrustedPeople`存储。不要将自签名签名证书放入“受信任的根证书颁发机构”；把非根证书放在那里会不必要地扩大设备的信任范围。

```powershell
Import-Certificate -FilePath .\devcert.cer `
  -CertStoreLocation "Cert:\LocalMachine\TrustedPeople"
```

## 4. 签名并验证MSIX

使用Windows SDK中的`SignTool`指定证书存储中的指纹进行签名，然后验证签名。`/fd SHA256`必须与软件包哈希方法一致；MSIX通常使用SHA256。证书主题名称还必须与软件包Publisher一致。

```powershell
# Keep this PowerShell session open from step 1.
signtool sign /fd SHA256 /sha1 $cert.Thumbprint .\MyApp.msix
signtool verify /pa /v .\MyApp.msix
```

## 5. 在本地安装MSIX

信任证书后，可以在文件资源管理器中双击`.msix`文件，或运行以下命令。在Windows 10版本2004及更高版本和Windows 11上，已签名的非Store MSIX通常无需单独启用旁加载即可安装。较旧的Windows 10或受管理设备可能需要调整设置或策略。`Add-AppxPackage`会为当前用户安装应用。

```powershell
Add-AppxPackage -Path .\MyApp.msix
```

## 6. 总结

自签名证书仅用于受管理的开发或测试设备，并且只向测试者提供公有`.cer`文件。不要分发私钥或PFX。面向公众分发时，请使用Microsoft Store签名、Azure Artifact Signing，或目标设备信任的其他签名方式。

## 7. 参考资料

- [Microsoft Learn: Sign your MSIX package](https://learn.microsoft.com/en-us/windows/msix/package/sign-msix-package-guide)
- [Microsoft Learn: MSIX troubleshooting guide](https://learn.microsoft.com/en-us/windows/msix/msix-troubleshooting-guide)
- [Microsoft Learn: Sign an app package using SignTool](https://learn.microsoft.com/en-us/windows/msix/package/sign-app-package-using-signtool)
- [Microsoft Learn: Code signing options for Windows app developers](https://learn.microsoft.com/windows/apps/package-and-deploy/code-signing-options)
- [Microsoft Learn: MSIX on Windows 10 and Windows 11](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/msix-windows10-windows11)
- [Microsoft Learn: Add-AppxPackage](https://learn.microsoft.com/en-us/powershell/module/appx/add-appxpackage?view=windows-11)

---

