---
title: 'Windowsアプリ開発者必見！MSIXに自己証明書をつけてローカルインストールする方法'
slug: "msixに自己証明書をつけてインストールできるようにする"
date: 2025-08-30T04:18:04+09:00
lastmod: "2026-12-15"
tags: ["msix", "自己証明書", "インストール"]
draft: false
image: "img.webp"
categories: ["it-technology"]
description: '開発・テスト端末にMSIXをローカルインストールするため、自己署名証明書を作成し、正しく信頼・署名する手順をPowerShellとSignToolで説明します。'
---

# msixに自己証明書をつけてインストールできるようにする

MSIXパッケージをインストールするには有効な署名が必要です。開発・テストでは自己署名証明書を使えますが、Publisher名をマニフェストと一致させ、各テスト端末で証明書を信頼させる必要があります。自己署名は一般公開用ではありません。

---

## 1. 自己証明書を作成する

開発・テスト用の証明書を作ります。`CN=MyPublisher`は例です。`AppxManifest.xml`の`Identity Publisher`属性と完全一致する値に置き換えてください。コード署名用EKUを持つ証明書を現在のユーザーの証明書ストアに作成します。自己署名証明書は開発・テスト用途に限ってください。

```powershell
$cert = New-SelfSignedCertificate -Type Custom -Subject "CN=MyPublisher" `
  -KeyUsage DigitalSignature `
  -TextExtension @("2.5.29.37={text}1.3.6.1.5.5.7.3.3", "2.5.29.19={text}") `
  -CertStoreLocation "Cert:\CurrentUser\My" `
  -FriendlyName "MyApp Development Signing"
```

## 2. 公開証明書（CER）を書き出す

署名に使う証明書の公開部分を`.cer`として書き出します。このファイルには秘密鍵は含まれません。

```powershell
Export-Certificate -Cert $cert -FilePath .\devcert.cer
```

## 3. テスト端末で証明書を信頼する

インストールする各テスト端末で、管理者としてPowerShellを開き、公開証明書をローカルコンピューターの`TrustedPeople`ストアに登録します。自己署名証明書を「信頼されたルート証明機関」に入れないでください。ルートCAでない証明書をそこへ登録すると、端末の信頼範囲を不必要に広げます。

```powershell
Import-Certificate -FilePath .\devcert.cer `
  -CertStoreLocation "Cert:\LocalMachine\TrustedPeople"
```

## 4. MSIXに署名して検証する

手順1と同じPowerShellセッションで、Windows SDKの`SignTool`に証明書ストア内のサムプリントを渡して署名し、続けて署名を検証します。コマンドが見つからない場合は、Windows KitsのSDKバージョン別フォルダーから`SignTool.exe`をフルパスで実行します。`/fd SHA256`はパッケージのハッシュ方式に合わせます。通常のMSIXではSHA256が使われます。署名者の名前とパッケージのPublisherも一致している必要があります。

```powershell
# Keep this PowerShell session open from step 1.
signtool sign /fd SHA256 /sha1 $cert.Thumbprint .\MyApp.msix
signtool verify /pa /v .\MyApp.msix
```

## 5. ローカルにMSIXをインストールする

証明書を信頼済みにした後、エクスプローラーで`.msix`をダブルクリックするか、次のコマンドを実行します。Windows 10 バージョン2004以降とWindows 11では、署名済みの非Store MSIXは通常そのままインストールできます。古いWindows 10や管理対象端末では、サイドローディングが設定や組織ポリシーで制限されることがあります。`Add-AppxPackage`は現在のユーザーにインストールします。

```powershell
Add-AppxPackage -Path .\MyApp.msix
```

## 6. まとめ

自己署名証明書は管理下の開発・テスト端末でのみ使い、配布先には公開証明書（CER）だけを渡してください。秘密鍵やPFXを配布しないでください。一般向け配布ではMicrosoft Storeの署名、Azure Artifact Signing、または対象端末が信頼する発行元の署名方式を利用します。

## 7. 参考資料

- [Microsoft Learn: Sign your MSIX package](https://learn.microsoft.com/en-us/windows/msix/package/sign-msix-package-guide)
- [Microsoft Learn: MSIX troubleshooting guide](https://learn.microsoft.com/en-us/windows/msix/msix-troubleshooting-guide)
- [Microsoft Learn: Sign an app package using SignTool](https://learn.microsoft.com/en-us/windows/msix/package/sign-app-package-using-signtool)
- [Microsoft Learn: Code signing options for Windows app developers](https://learn.microsoft.com/windows/apps/package-and-deploy/code-signing-options)
- [Microsoft Learn: MSIX on Windows 10 and Windows 11](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/msix-windows10-windows11)
- [Microsoft Learn: Add-AppxPackage](https://learn.microsoft.com/en-us/powershell/module/appx/add-appxpackage?view=windows-11)

---

