---
title: 'Atenção desenvolvedores de aplicativos Windows! Como anexar um auto-certificado ao MSIX e instalar localmente'
slug: "msixにCertificado AutoassinadoをつけてInstalaçãoできるようにする"
date: 2025-08-30T04:18:04+09:00
lastmod: "2026-12-15"
tags: ["msix", "Certificado Autoassinado", "Instalação"]
draft: false
image: "img.webp"
categories: ["it-technology"]
description: 'Etapas com PowerShell e SignTool para criar, confiar e usar um certificado autoassinado ao assinar um MSIX para desenvolvimento e testes locais.'
---

# Tornar possível instalar o msix com um certificado autoassinado

Um pacote MSIX precisa de uma assinatura válida para ser instalado. Em desenvolvimento e testes, é possível usar um certificado autoassinado, mas o Publisher deve corresponder ao manifesto e cada dispositivo de teste precisa confiar nele. A assinatura com certificado autoassinado não é para distribuição pública.
---

## 1. Criar um certificado autoassinado

Crie um certificado para desenvolvimento e testes. `CN=MyPublisher` é um exemplo: substitua-o pelo valor exato do atributo `Identity Publisher` em `AppxManifest.xml`. O comando cria um certificado de assinatura de código no repositório de certificados do usuário atual. Certificados autoassinados são apenas para desenvolvimento e testes.

```powershell
$cert = New-SelfSignedCertificate -Type Custom -Subject "CN=MyPublisher" `
  -KeyUsage DigitalSignature `
  -TextExtension @("2.5.29.37={text}1.3.6.1.5.5.7.3.3", "2.5.29.19={text}") `
  -CertStoreLocation "Cert:\CurrentUser\My" `
  -FriendlyName "MyApp Development Signing"
```

## 2. Exportar o certificado público (.cer)

Exporte a parte pública do certificado de assinatura como arquivo `.cer`. Ele não contém a chave privada.

```powershell
Export-Certificate -Cert $cert -FilePath .\devcert.cer
```

## 3. Confiar no certificado nos dispositivos de teste

Em cada dispositivo de teste, abra o PowerShell como administrador e importe o certificado público no repositório `TrustedPeople` do computador local. Não coloque um certificado de assinatura autoassinado em Autoridades de Certificação Raiz Confiáveis; um certificado que não seja uma CA raiz ampliaria desnecessariamente a confiança do dispositivo.

```powershell
Import-Certificate -FilePath .\devcert.cer `
  -CertStoreLocation "Cert:\LocalMachine\TrustedPeople"
```

## 4. Assinar e verificar o MSIX

Use o `SignTool` do Windows SDK com a impressão digital do certificado no repositório e depois verifique a assinatura. `/fd SHA256` deve corresponder ao método de hash do pacote; SHA256 é comum em MSIX. O nome do certificado também deve corresponder ao Publisher do pacote.

```powershell
# Keep this PowerShell session open from step 1.
signtool sign /fd SHA256 /sha1 $cert.Thumbprint .\MyApp.msix
signtool verify /pa /v .\MyApp.msix
```

## 5. Instalar o MSIX localmente

Depois de confiar no certificado, clique duas vezes no arquivo `.msix` no Explorador de Arquivos ou execute o comando abaixo. No Windows 10 versão 2004 ou posterior e no Windows 11, pacotes MSIX assinados que não vêm da Store geralmente podem ser instalados sem habilitar o sideloading separadamente. Versões anteriores do Windows 10 ou dispositivos gerenciados podem exigir alteração de configuração ou política. `Add-AppxPackage` instala para o usuário atual.

```powershell
Add-AppxPackage -Path .\MyApp.msix
```

## 6. Resumo

Use certificados autoassinados somente em dispositivos de desenvolvimento ou teste gerenciados e entregue aos testadores apenas o arquivo público `.cer`. Não distribua a chave privada nem o PFX. Para distribuição pública, use a assinatura da Microsoft Store, Azure Artifact Signing ou outro método confiável pelos dispositivos de destino.

## 7. Referências

- [Microsoft Learn: Sign your MSIX package](https://learn.microsoft.com/en-us/windows/msix/package/sign-msix-package-guide)
- [Microsoft Learn: MSIX troubleshooting guide](https://learn.microsoft.com/en-us/windows/msix/msix-troubleshooting-guide)
- [Microsoft Learn: Sign an app package using SignTool](https://learn.microsoft.com/en-us/windows/msix/package/sign-app-package-using-signtool)
- [Microsoft Learn: Code signing options for Windows app developers](https://learn.microsoft.com/windows/apps/package-and-deploy/code-signing-options)
- [Microsoft Learn: MSIX on Windows 10 and Windows 11](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/msix-windows10-windows11)
- [Microsoft Learn: Add-AppxPackage](https://learn.microsoft.com/en-us/powershell/module/appx/add-appxpackage?view=windows-11)

---
