---








title: '¡Imprescindible para desarrolladores de Windows! Cómo instalar MSIX localmente añadiendo un certificado autofirmado'
slug: "msixにCertificado autofirmadoをつけてInstalaciónできるようにする"
date: 2025-08-30T04:18:04+09:00
lastmod: "2026-12-15"
tags: ["msix", "certificado autofirmado", "instalación"]
draft: false
image: "img.webp"
categories: ["it-technology"]
description: 'Pasos con PowerShell y SignTool para crear, confiar y usar un certificado autofirmado al firmar un MSIX para desarrollo y pruebas locales.'
---









# Habilitar la instalación de msix con un certificado autofirmado

Para instalar un paquete MSIX se necesita una firma válida. En desarrollo y pruebas se puede usar un certificado autofirmado, pero su Publisher debe coincidir con el manifiesto y cada dispositivo de prueba debe confiar en él. La autofirma no es para distribución pública.
---

## 1. Crear un certificado autofirmado

Crea un certificado para desarrollo y pruebas. `CN=MyPublisher` es un marcador: sustitúyelo por el valor exacto del atributo `Identity Publisher` de `AppxManifest.xml`. El comando crea un certificado de firma de código en el almacén del usuario actual. Los certificados autofirmados son para desarrollo y pruebas.

```powershell
$cert = New-SelfSignedCertificate -Type Custom -Subject "CN=MyPublisher" `
  -KeyUsage DigitalSignature `
  -TextExtension @("2.5.29.37={text}1.3.6.1.5.5.7.3.3", "2.5.29.19={text}") `
  -CertStoreLocation "Cert:\CurrentUser\My" `
  -FriendlyName "MyApp Development Signing"
```

## 2. Exportar el certificado público (.cer)

Exporta la parte pública del certificado de firma como un archivo `.cer`. No contiene la clave privada.

```powershell
Export-Certificate -Cert $cert -FilePath .\devcert.cer
```

## 3. Confiar en el certificado en dispositivos de prueba

En cada dispositivo de prueba, abre PowerShell como administrador e importa el certificado público al almacén `TrustedPeople` del equipo local. No coloques un certificado de firma autofirmado en «Entidades de certificación raíz de confianza»: un certificado que no sea una CA raíz ampliaría innecesariamente la confianza del dispositivo.

```powershell
Import-Certificate -FilePath .\devcert.cer `
  -CertStoreLocation "Cert:\LocalMachine\TrustedPeople"
```

## 4. Firmar y verificar el MSIX

Usa `SignTool`, incluido en Windows SDK, con la huella del certificado del almacén y, después, verifica la firma. `/fd SHA256` debe coincidir con el método hash del paquete; SHA256 es habitual en MSIX. El nombre del certificado también debe coincidir con Publisher del paquete.

```powershell
# Keep this PowerShell session open from step 1.
signtool sign /fd SHA256 /sha1 $cert.Thumbprint .\MyApp.msix
signtool verify /pa /v .\MyApp.msix
```

## 5. Instalar MSIX localmente

Después de confiar en el certificado, haz doble clic en el archivo `.msix` en el Explorador o ejecuta el comando siguiente. En Windows 10 versión 2004 y posteriores y en Windows 11, los paquetes MSIX firmados que no proceden de Store normalmente se instalan sin habilitar el sideloading por separado. Las versiones anteriores de Windows 10 o los dispositivos administrados pueden requerir cambios de configuración o directiva. `Add-AppxPackage` instala la aplicación para el usuario actual.

```powershell
Add-AppxPackage -Path .\MyApp.msix
```

## 6. Resumen

Usa certificados autofirmados solo en dispositivos de desarrollo o prueba administrados y entrega a los probadores únicamente el archivo público `.cer`. No distribuyas la clave privada ni el PFX. Para la distribución pública, utiliza la firma de Microsoft Store, Azure Artifact Signing u otro método de firma de confianza en los dispositivos de destino.

## 7. Referencias

- [Microsoft Learn: Sign your MSIX package](https://learn.microsoft.com/en-us/windows/msix/package/sign-msix-package-guide)
- [Microsoft Learn: MSIX troubleshooting guide](https://learn.microsoft.com/en-us/windows/msix/msix-troubleshooting-guide)
- [Microsoft Learn: Sign an app package using SignTool](https://learn.microsoft.com/en-us/windows/msix/package/sign-app-package-using-signtool)
- [Microsoft Learn: Code signing options for Windows app developers](https://learn.microsoft.com/windows/apps/package-and-deploy/code-signing-options)
- [Microsoft Learn: MSIX on Windows 10 and Windows 11](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/msix-windows10-windows11)
- [Microsoft Learn: Add-AppxPackage](https://learn.microsoft.com/en-us/powershell/module/appx/add-appxpackage?view=windows-11)

---
