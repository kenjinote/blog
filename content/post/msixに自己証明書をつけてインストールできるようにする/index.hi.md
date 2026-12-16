---
title: 'Windows ऐप डेवलपर्स के लिए! MSIX में स्व-प्रमाणपत्र जोड़कर लोकल इंस्टॉल कैसे करें'
slug: "msixにस्व-प्रमाणपत्रをつけてइंस्टॉलできるようにする"
date: 2025-08-30T04:18:04+09:00
lastmod: "2026-12-15"
tags: ["msix", "स्व-प्रमाण पत्र", "इंस्टालेशन"]
draft: false
image: "img.webp"
categories: ["it-technology"]
description: 'स्थानीय विकास और परीक्षण के लिए MSIX पर स्व-हस्ताक्षरित प्रमाणपत्र बनाने, उस पर भरोसा स्थापित करने और हस्ताक्षर करने के PowerShell तथा SignTool चरण।'
---

# स्व-हस्ताक्षरित प्रमाण पत्र के साथ msix स्थापित करने की अनुमति देना

MSIX पैकेज स्थापित करने के लिए वैध हस्ताक्षर आवश्यक है। विकास और परीक्षण में स्व-हस्ताक्षरित प्रमाणपत्र उपयोग किया जा सकता है, लेकिन उसका Publisher मानिफेस्ट से मेल खाना चाहिए और हर परीक्षण डिवाइस को उस पर भरोसा करना चाहिए। यह सार्वजनिक वितरण के लिए नहीं है।
---

## 1. एक स्व-हस्ताक्षरित प्रमाण पत्र बनाएँ

विकास और परीक्षण के लिए प्रमाणपत्र बनाएँ। `CN=MyPublisher` केवल उदाहरण है; इसे `AppxManifest.xml` के `Identity Publisher` एट्रिब्यूट के ठीक उसी मान से बदलें। यह कमांड वर्तमान उपयोगकर्ता के प्रमाणपत्र स्टोर में कोड-साइनिंग प्रमाणपत्र बनाती है। स्व-हस्ताक्षरित प्रमाणपत्र केवल विकास और परीक्षण के लिए हैं।

```powershell
$cert = New-SelfSignedCertificate -Type Custom -Subject "CN=MyPublisher" `
  -KeyUsage DigitalSignature `
  -TextExtension @("2.5.29.37={text}1.3.6.1.5.5.7.3.3", "2.5.29.19={text}") `
  -CertStoreLocation "Cert:\CurrentUser\My" `
  -FriendlyName "MyApp Development Signing"
```

## 2. सार्वजनिक प्रमाणपत्र (.cer) निर्यात करें

हस्ताक्षर प्रमाणपत्र के सार्वजनिक भाग को `.cer` फ़ाइल के रूप में निर्यात करें। इसमें निजी कुंजी शामिल नहीं होती।

```powershell
Export-Certificate -Cert $cert -FilePath .\devcert.cer
```

## 3. परीक्षण डिवाइस पर प्रमाणपत्र को विश्वसनीय बनाएँ

हर परीक्षण डिवाइस पर PowerShell को व्यवस्थापक के रूप में खोलें और सार्वजनिक प्रमाणपत्र को Local Computer के `TrustedPeople` स्टोर में जोड़ें। स्व-हस्ताक्षरित साइनिंग प्रमाणपत्र को Trusted Root Certification Authorities में न डालें; गैर-रूट प्रमाणपत्र वहाँ रखने से डिवाइस का भरोसा अनावश्यक रूप से बढ़ता है।

```powershell
Import-Certificate -FilePath .\devcert.cer `
  -CertStoreLocation "Cert:\LocalMachine\TrustedPeople"
```

## 4. MSIX पर हस्ताक्षर और सत्यापन करें

Windows SDK के `SignTool` से प्रमाणपत्र स्टोर के thumbprint का उपयोग करके हस्ताक्षर करें और फिर हस्ताक्षर सत्यापित करें। `/fd SHA256` पैकेज की hash विधि से मेल खाना चाहिए; MSIX में सामान्यतः SHA256 होता है। प्रमाणपत्र का नाम पैकेज के Publisher से भी मेल खाना चाहिए।

```powershell
# Keep this PowerShell session open from step 1.
signtool sign /fd SHA256 /sha1 $cert.Thumbprint .\MyApp.msix
signtool verify /pa /v .\MyApp.msix
```

## 5. स्थानीय रूप से MSIX स्थापित करें

प्रमाणपत्र पर भरोसा स्थापित करने के बाद File Explorer में `.msix` पर डबल-क्लिक करें या नीचे दिया कमांड चलाएँ। Windows 10 संस्करण 2004 और बाद के संस्करण तथा Windows 11 में हस्ताक्षरित गैर-Store MSIX सामान्यतः अलग से sideloading सक्षम किए बिना स्थापित हो सकते हैं। पुराने Windows 10 या प्रबंधित डिवाइसों पर सेटिंग या नीति बदलनी पड़ सकती है। `Add-AppxPackage` वर्तमान उपयोगकर्ता के लिए इंस्टॉल करता है।

```powershell
Add-AppxPackage -Path .\MyApp.msix
```

## 6. सारांश

स्व-हस्ताक्षरित प्रमाणपत्र केवल प्रबंधित विकास या परीक्षण डिवाइस पर उपयोग करें और परीक्षकों को केवल सार्वजनिक `.cer` फ़ाइल दें। निजी कुंजी या PFX वितरित न करें। सार्वजनिक वितरण के लिए Microsoft Store signing, Azure Artifact Signing या लक्ष्य डिवाइसों द्वारा विश्वसनीय कोई अन्य हस्ताक्षर विधि उपयोग करें।

## 7. संदर्भ

- [Microsoft Learn: Sign your MSIX package](https://learn.microsoft.com/en-us/windows/msix/package/sign-msix-package-guide)
- [Microsoft Learn: MSIX troubleshooting guide](https://learn.microsoft.com/en-us/windows/msix/msix-troubleshooting-guide)
- [Microsoft Learn: Sign an app package using SignTool](https://learn.microsoft.com/en-us/windows/msix/package/sign-app-package-using-signtool)
- [Microsoft Learn: Code signing options for Windows app developers](https://learn.microsoft.com/windows/apps/package-and-deploy/code-signing-options)
- [Microsoft Learn: MSIX on Windows 10 and Windows 11](https://learn.microsoft.com/en-us/windows/apps/package-and-deploy/msix-windows10-windows11)
- [Microsoft Learn: Add-AppxPackage](https://learn.microsoft.com/en-us/powershell/module/appx/add-appxpackage?view=windows-11)

---
