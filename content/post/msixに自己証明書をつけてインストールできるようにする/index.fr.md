---
title: 'Incontournable pour les développeurs d''applications Windows ! Comment attacher un certificat auto-signé à MSIX et l''installer localement'
slug: "msixにCertificat auto-signéをつけてInstallationできるようにする"
date: 2025-08-30T04:18:04+09:00
lastmod: "2026-12-15"
tags: ["msix", "Certificat auto-signé", "Installation"]
draft: false
image: "img.webp"
categories: ["it-technology"]
description: 'Étapes avec PowerShell et SignTool pour créer, approuver et utiliser un certificat auto-signé afin de signer un MSIX pour le développement et les tests locaux.'
---

# Permettre l'installation de msix avec un certificat auto-signé

Un package MSIX doit porter une signature valide pour être installé. En développement et en test, un certificat auto-signé convient, mais son Publisher doit correspondre au manifeste et chaque appareil de test doit lui faire confiance. L’auto-signature ne convient pas à la distribution publique.
---

## 1. Créer un certificat auto-signé

Créez un certificat de développement et de test. `CN=MyPublisher` est un exemple : remplacez-le par la valeur exacte de l’attribut `Identity Publisher` dans `AppxManifest.xml`. La commande crée un certificat de signature de code dans le magasin de certificats de l’utilisateur actuel. Les certificats auto-signés sont réservés au développement et aux tests.

```powershell
$cert = New-SelfSignedCertificate -Type Custom -Subject "CN=MyPublisher" `
  -KeyUsage DigitalSignature `
  -TextExtension @("2.5.29.37={text}1.3.6.1.5.5.7.3.3", "2.5.29.19={text}") `
  -CertStoreLocation "Cert:\CurrentUser\My" `
  -FriendlyName "MyApp Development Signing"
```

## 2. Exporter le certificat public (.cer)

Exportez la partie publique du certificat de signature dans un fichier `.cer`. Il ne contient pas la clé privée.

```powershell
Export-Certificate -Cert $cert -FilePath .\devcert.cer
```

## 3. Faire confiance au certificat sur les appareils de test

Sur chaque appareil de test, ouvrez PowerShell en tant qu’administrateur et importez le certificat public dans le magasin `TrustedPeople` de l’ordinateur local. Ne placez pas un certificat de signature auto-signé dans les autorités racines de confiance : un certificat qui n’est pas une autorité racine élargirait inutilement la confiance de l’appareil.

```powershell
Import-Certificate -FilePath .\devcert.cer `
  -CertStoreLocation "Cert:\LocalMachine\TrustedPeople"
```

## 4. Signer et vérifier le MSIX

Avec `SignTool` du Windows SDK, signez à l’aide de l’empreinte du certificat stocké, puis vérifiez la signature. `/fd SHA256` doit correspondre à la méthode de hachage du package ; SHA256 est courant pour MSIX. Le sujet du certificat doit aussi correspondre au Publisher du package.

```powershell
# Keep this PowerShell session open from step 1.
signtool sign /fd SHA256 /sha1 $cert.Thumbprint .\MyApp.msix
signtool verify /pa /v .\MyApp.msix
```

## 5. Installer le MSIX localement

Après avoir approuvé le certificat, double-cliquez sur le fichier `.msix` dans l’Explorateur ou exécutez la commande ci-dessous. Sous Windows 10 version 2004 et ultérieure ainsi que Windows 11, les packages MSIX signés hors Store peuvent généralement être installés sans activer séparément le sideloading. Les anciennes versions de Windows 10 ou les appareils gérés peuvent nécessiter un réglage ou une stratégie. `Add-AppxPackage` installe l’application pour l’utilisateur actuel.

```powershell
Add-AppxPackage -Path .\MyApp.msix
```

## 6. Résumé

Utilisez les certificats auto-signés uniquement sur des appareils de développement ou de test administrés et ne remettez aux testeurs que le fichier public `.cer`. Ne distribuez jamais la clé privée ni le PFX. Pour une distribution publique, utilisez la signature du Microsoft Store, Azure Artifact Signing ou une autre méthode reconnue par les appareils cibles.

## 7. Références

- [Microsoft Learn: Sign your MSIX package](https://learn.microsoft.com/en-us/windows/msix/package/sign-msix-package-guide)
- [Microsoft Learn: MSIX troubleshooting guide](https://learn.microsoft.com/en-us/windows/msix/msix-troubleshooting-guide)
- [Microsoft Learn: Sign an app package using SignTool](https://learn.microsoft.com/en-us/windows/msix/package/sign-app-package-using-signtool)
- [Microsoft Learn: Code signing options for Windows app developers](https://learn.microsoft.com/windows/apps/package-and-deploy/code-signing-options)
- [Microsoft Learn: MSIX on Windows 10 and Windows 11](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/msix-windows10-windows11)
- [Microsoft Learn: Add-AppxPackage](https://learn.microsoft.com/en-us/powershell/module/appx/add-appxpackage?view=windows-11)

---
