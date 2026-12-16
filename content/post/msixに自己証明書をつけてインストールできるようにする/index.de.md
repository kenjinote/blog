---
title: 'Ein Muss für Windows-App-Entwickler! Wie man MSIX mit einem selbstsignierten Zertifikat für die lokale Installation versieht'
slug: "msixにSelbstsigniertes ZertifikatをつけてInstallationできるようにする"
date: 2025-08-30T04:18:04+09:00
lastmod: "2026-12-15"
tags: ["msix", "Selbstsigniertes Zertifikat", "Installation"]
draft: false
image: "img.webp"
categories: ["it-technology"]
description: 'Diese Anleitung zeigt mit PowerShell und SignTool, wie Sie für lokale Entwicklung und Tests ein selbstsigniertes Zertifikat erstellen, vertrauen und zum Signieren eines MSIX verwenden.'
---

# Zulassen der msix-Installation mit einem selbstsignierten Zertifikat

Ein MSIX-Paket benötigt zum Installieren eine gültige Signatur. Für Entwicklung und Tests kann ein selbstsigniertes Zertifikat verwendet werden; sein Publisher-Name muss jedoch mit dem Manifest übereinstimmen und jedes Testgerät muss ihm vertrauen. Selbstsignierung ist nicht für die öffentliche Verteilung gedacht.
---

## 1. Ein selbstsigniertes Zertifikat erstellen

Erstellen Sie ein Zertifikat für Entwicklung und Tests. `CN=MyPublisher` ist ein Platzhalter: Ersetzen Sie ihn durch den exakten Wert des Attributs `Identity Publisher` in `AppxManifest.xml`. Der Befehl erstellt ein Code-Signing-Zertifikat im Zertifikatsspeicher des aktuellen Benutzers. Selbstsignierte Zertifikate sind für Entwicklung und Tests gedacht.

```powershell
$cert = New-SelfSignedCertificate -Type Custom -Subject "CN=MyPublisher" `
  -KeyUsage DigitalSignature `
  -TextExtension @("2.5.29.37={text}1.3.6.1.5.5.7.3.3", "2.5.29.19={text}") `
  -CertStoreLocation "Cert:\CurrentUser\My" `
  -FriendlyName "MyApp Development Signing"
```

## 2. Öffentliches Zertifikat (.cer) exportieren

Exportieren Sie den öffentlichen Teil des Signaturzertifikats als `.cer`-Datei. Sie enthält keinen privaten Schlüssel.

```powershell
Export-Certificate -Cert $cert -FilePath .\devcert.cer
```

## 3. Zertifikat auf Testgeräten vertrauen

Öffnen Sie auf jedem Testgerät PowerShell als Administrator und importieren Sie das öffentliche Zertifikat in den Speicher `TrustedPeople` des lokalen Computers. Importieren Sie ein selbstsigniertes Signaturzertifikat nicht in „Vertrauenswürdige Stammzertifizierungsstellen“. Ein Nicht-Stammzertifikat dort würde das Gerätevertrauen unnötig erweitern.

```powershell
Import-Certificate -FilePath .\devcert.cer `
  -CertStoreLocation "Cert:\LocalMachine\TrustedPeople"
```

## 4. MSIX signieren und prüfen

Signieren Sie mit `SignTool` aus dem Windows SDK und dem Fingerabdruck des Zertifikatspeichers; prüfen Sie danach die Signatur. `/fd SHA256` muss zum Hashverfahren des Pakets passen; bei MSIX ist SHA256 üblich. Auch der Zertifikatsname muss mit dem Publisher des Pakets übereinstimmen.

```powershell
# Keep this PowerShell session open from step 1.
signtool sign /fd SHA256 /sha1 $cert.Thumbprint .\MyApp.msix
signtool verify /pa /v .\MyApp.msix
```

## 5. MSIX lokal installieren

Nachdem Sie dem Zertifikat vertraut haben, doppelklicken Sie im Explorer auf die `.msix`-Datei oder führen Sie den folgenden Befehl aus. Signierte MSIX-Pakete außerhalb des Stores lassen sich unter Windows 10 ab Version 2004 und Windows 11 in der Regel ohne separate Aktivierung des Sideloadings installieren. Bei älteren Windows-10-Versionen oder verwalteten Geräten können Einstellungen oder Richtlinien erforderlich sein. `Add-AppxPackage` installiert für den aktuellen Benutzer.

```powershell
Add-AppxPackage -Path .\MyApp.msix
```

## 6. Zusammenfassung

Verwenden Sie selbstsignierte Zertifikate nur auf verwalteten Entwicklungs- und Testgeräten und geben Sie Testern nur die öffentliche `.cer`-Datei. Verteilen Sie niemals den privaten Schlüssel oder die PFX-Datei. Für eine öffentliche Verteilung verwenden Sie die Signierung im Microsoft Store, Azure Artifact Signing oder ein anderes von den Zielgeräten anerkanntes Signaturverfahren.

## 7. Quellen

- [Microsoft Learn: Sign your MSIX package](https://learn.microsoft.com/en-us/windows/msix/package/sign-msix-package-guide)
- [Microsoft Learn: MSIX troubleshooting guide](https://learn.microsoft.com/en-us/windows/msix/msix-troubleshooting-guide)
- [Microsoft Learn: Sign an app package using SignTool](https://learn.microsoft.com/en-us/windows/msix/package/sign-app-package-using-signtool)
- [Microsoft Learn: Code signing options for Windows app developers](https://learn.microsoft.com/windows/apps/package-and-deploy/code-signing-options)
- [Microsoft Learn: MSIX on Windows 10 and Windows 11](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/msix-windows10-windows11)
- [Microsoft Learn: Add-AppxPackage](https://learn.microsoft.com/en-us/powershell/module/appx/add-appxpackage?view=windows-11)

---
