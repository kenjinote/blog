---
title: 'A Must-See for Windows App Developers! How to Attach a Self-Signed Certificate to MSIX and Install Locally'
slug: "msixにSelf-Signed CertificateをつけてInstallできるようにする"
date: 2025-08-30T04:18:04+09:00
lastmod: "2026-12-15"
tags: ["msix", "self-signed certificate", "installation"]
draft: false
image: "img.webp"
categories: ["it-technology"]
description: 'Use PowerShell and SignTool to create, trust and sign an MSIX with a self-signed certificate for local development and testing.'
---

# Installing an MSIX with a Self-Signed Certificate

An MSIX package needs a valid signature to install. For development and testing, you can use a self-signed certificate, but its publisher name must match the manifest and each test device must trust it. Self-signing is not for public distribution.

---

## 1. Create a Self-Signed Certificate

Create a certificate for development and testing. `CN=MyPublisher` is a placeholder: replace it with the exact value of the `Identity Publisher` attribute in `AppxManifest.xml`. The command creates a code-signing certificate in the current user’s certificate store. Keep self-signed certificates for development and testing.

```powershell
$cert = New-SelfSignedCertificate -Type Custom -Subject "CN=MyPublisher" `
  -KeyUsage DigitalSignature `
  -TextExtension @("2.5.29.37={text}1.3.6.1.5.5.7.3.3", "2.5.29.19={text}") `
  -CertStoreLocation "Cert:\CurrentUser\My" `
  -FriendlyName "MyApp Development Signing"
```

## 2. Export the public certificate (.cer)

Export the public part of the signing certificate as a `.cer` file. It does not contain the private key.

```powershell
Export-Certificate -Cert $cert -FilePath .\devcert.cer
```

## 3. Trust the certificate on test devices

On each test device, open PowerShell as an administrator and add the public certificate to the Local Computer `TrustedPeople` store. Do not place a self-signed signing certificate in Trusted Root Certification Authorities. Adding a non-root certificate there unnecessarily broadens device trust.

```powershell
Import-Certificate -FilePath .\devcert.cer `
  -CertStoreLocation "Cert:\LocalMachine\TrustedPeople"
```

## 4. Sign and verify the MSIX

In the same PowerShell session as step 1, use `SignTool` from the Windows SDK to sign with the certificate thumbprint in the store, then verify the signature. If the command is not on your PATH, run `SignTool.exe` from the Windows Kits folder for your SDK version. `/fd SHA256` must match the package hash method; SHA256 is typical for MSIX packages. The signing certificate subject must also match the package Publisher.

```powershell
# Keep this PowerShell session open from step 1.
signtool sign /fd SHA256 /sha1 $cert.Thumbprint .\MyApp.msix
signtool verify /pa /v .\MyApp.msix
```

## 5. Install the MSIX locally

After trusting the certificate, double-click the `.msix` in File Explorer or run the command below. Signed non-Store MSIX packages can generally be installed without separately enabling sideloading on Windows 10 version 2004 and later and Windows 11. Older Windows 10 versions or managed devices may require a setting or policy change. `Add-AppxPackage` installs for the current user.

```powershell
Add-AppxPackage -Path .\MyApp.msix
```

## 6. Summary

Use self-signed certificates only on managed development or test devices, and give testers only the public `.cer` file. Never distribute the private key or PFX. For public distribution, use Microsoft Store signing, Azure Artifact Signing, or another signing method trusted by the target devices.

## 7. References

- [Microsoft Learn: Sign your MSIX package](https://learn.microsoft.com/en-us/windows/msix/package/sign-msix-package-guide)
- [Microsoft Learn: MSIX troubleshooting guide](https://learn.microsoft.com/en-us/windows/msix/msix-troubleshooting-guide)
- [Microsoft Learn: Sign an app package using SignTool](https://learn.microsoft.com/en-us/windows/msix/package/sign-app-package-using-signtool)
- [Microsoft Learn: Code signing options for Windows app developers](https://learn.microsoft.com/windows/apps/package-and-deploy/code-signing-options)
- [Microsoft Learn: MSIX on Windows 10 and Windows 11](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/msix-windows10-windows11)
- [Microsoft Learn: Add-AppxPackage](https://learn.microsoft.com/en-us/powershell/module/appx/add-appxpackage?view=windows-11)

---
