---








title: 'Windows 앱 개발자 필독! MSIX에 자체 인증서를 추가하여 로컬 설치하는 방법'
slug: "msixに자체 서명 인증서をつけて설치できるようにする"
date: 2025-08-30T04:18:04+09:00
lastmod: "2026-12-15"
tags: ["msix", "자체 서명 인증서", "설치"]
draft: false
image: "img.webp"
categories: ["it-technology"]
description: '로컬 개발 및 테스트를 위해 자체 서명 인증서를 만들고 신뢰를 설정한 뒤 MSIX에 서명하는 PowerShell 및 SignTool 절차를 안내합니다.'
---









# msix에 자체 서명 인증서를 추가하여 설치할 수 있게 만들기

MSIX 패키지를 설치하려면 유효한 서명이 필요합니다. 개발과 테스트에는 자체 서명 인증서를 사용할 수 있지만 Publisher 이름이 매니페스트와 일치해야 하며 각 테스트 장치가 해당 인증서를 신뢰해야 합니다. 자체 서명은 공개 배포용이 아닙니다.
---

## 1. 자체 서명 인증서 생성하기

개발 및 테스트용 인증서를 만듭니다. `CN=MyPublisher`는 예시이므로 `AppxManifest.xml`의 `Identity Publisher` 속성과 정확히 같은 값으로 바꾸세요. 이 명령은 현재 사용자 인증서 저장소에 코드 서명 인증서를 만듭니다. 자체 서명 인증서는 개발과 테스트에만 사용하세요.

```powershell
$cert = New-SelfSignedCertificate -Type Custom -Subject "CN=MyPublisher" `
  -KeyUsage DigitalSignature `
  -TextExtension @("2.5.29.37={text}1.3.6.1.5.5.7.3.3", "2.5.29.19={text}") `
  -CertStoreLocation "Cert:\CurrentUser\My" `
  -FriendlyName "MyApp Development Signing"
```

## 2. 공개 인증서(.cer) 내보내기

서명 인증서의 공개 부분을 `.cer` 파일로 내보냅니다. 이 파일에는 개인 키가 들어 있지 않습니다.

```powershell
Export-Certificate -Cert $cert -FilePath .\devcert.cer
```

## 3. 테스트 장치에서 인증서 신뢰 설정

각 테스트 장치에서 PowerShell을 관리자 권한으로 열고 공개 인증서를 로컬 컴퓨터의 `TrustedPeople` 저장소에 가져옵니다. 자체 서명 인증서를 신뢰할 수 있는 루트 인증 기관에 넣지 마세요. 루트가 아닌 인증서를 그곳에 넣으면 장치의 신뢰 범위가 불필요하게 넓어집니다.

```powershell
Import-Certificate -FilePath .\devcert.cer `
  -CertStoreLocation "Cert:\LocalMachine\TrustedPeople"
```

## 4. MSIX 서명 및 검증

Windows SDK의 `SignTool`에서 인증서 저장소의 지문을 지정해 서명한 다음 서명을 확인합니다. `/fd SHA256`은 패키지 해시 방식과 일치해야 하며 MSIX에서는 보통 SHA256을 사용합니다. 인증서 주체 이름도 패키지의 Publisher와 일치해야 합니다.

```powershell
# Keep this PowerShell session open from step 1.
signtool sign /fd SHA256 /sha1 $cert.Thumbprint .\MyApp.msix
signtool verify /pa /v .\MyApp.msix
```

## 5. MSIX 로컬 설치

인증서를 신뢰하도록 등록한 후 파일 탐색기에서 `.msix`를 두 번 클릭하거나 아래 명령을 실행합니다. Windows 10 버전 2004 이상과 Windows 11에서는 서명된 비Store MSIX를 별도의 사이드로딩 설정 없이 설치할 수 있는 경우가 일반적입니다. 이전 Windows 10이나 관리 장치에서는 설정 또는 정책 변경이 필요할 수 있습니다. `Add-AppxPackage`는 현재 사용자에게 설치합니다.

```powershell
Add-AppxPackage -Path .\MyApp.msix
```

## 6. 요약

자체 서명 인증서는 관리되는 개발·테스트 장치에서만 사용하고, 테스터에게는 공개 `.cer` 파일만 전달하세요. 개인 키나 PFX를 배포하지 마세요. 공개 배포에는 Microsoft Store 서명, Azure Artifact Signing 또는 대상 장치가 신뢰하는 다른 서명 방식을 사용하세요.

## 7. 참고 자료

- [Microsoft Learn: Sign your MSIX package](https://learn.microsoft.com/en-us/windows/msix/package/sign-msix-package-guide)
- [Microsoft Learn: MSIX troubleshooting guide](https://learn.microsoft.com/en-us/windows/msix/msix-troubleshooting-guide)
- [Microsoft Learn: Sign an app package using SignTool](https://learn.microsoft.com/en-us/windows/msix/package/sign-app-package-using-signtool)
- [Microsoft Learn: Code signing options for Windows app developers](https://learn.microsoft.com/windows/apps/package-and-deploy/code-signing-options)
- [Microsoft Learn: MSIX on Windows 10 and Windows 11](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/msix-windows10-windows11)
- [Microsoft Learn: Add-AppxPackage](https://learn.microsoft.com/en-us/powershell/module/appx/add-appxpackage?view=windows-11)

---
