---
title: "Windows 發展史：從 MS-DOS 到 NT 架構"
description: "Windows 從命令列環境演進為以 NT 為基礎的現代作業系統"
slug: "history-of-windows"
date: "2026-09-23T02:00:00+09:00"
image: "eyecatch.jpg"
categories:
    - "technology"
    - "computer-science"
tags:
    - "windows"
    - "microsoft"
    - "os"
    - "history"
---

Windows 在個人電腦發展史上扮演重要角色。如今世界各地的人們使用它處理辦公工作、玩 PC 遊戲及開發軟體。本文回顧 Windows 從命令列到圖形介面，再到現代版本所依賴的 NT 架構的演進。

## 1. 初期：MS-DOS 與 Windows 的誕生

要了解 Windows，得先從 MS-DOS 談起。1980 年代初期，人們通常透過鍵盤輸入命令，以字元介面（CUI）操作個人電腦。IBM 請 Microsoft 為 IBM PC 提供作業系統。Microsoft 取得 Seattle Computer Products 開發的 86-DOS 授權，並與 IBM 合作將其調整為 PC DOS 1.0。之後 Microsoft 取得該作業系統的權利，並以 MS-DOS 之名授權給 IBM 相容 PC 製造商。隨著這類電腦普及，MS-DOS 成為廣泛使用的 PC 作業系統。

Apple Lisa（1983 年）與 Macintosh（1984 年）展現了在個人電腦上使用滑鼠與圖形介面的可能性。不過，Microsoft 早在 1983 年就已宣布 Windows，因此圖形介面的競爭早於 Macintosh 上市。

### Windows 1.0（1985 年）

Windows 1.0 於 1985 年推出，是執行於 MS-DOS 之上的圖形作業環境。視窗無法重疊，只能並排排列。它提供滑鼠操作介面，並能有限度地同時執行既有 MS-DOS 程式，但與後續 Windows 版本相比，功能仍有限。

### Windows 2.0（1987 年）與 Windows 3.0（1990 年）

Windows 2.0 允許視窗重疊顯示，改善了圖形介面的使用體驗。Windows 版 Excel 於 1987 年推出，Windows 版 Word 則於 1989 年問世。這些應用程式促進了 Windows 在商務工作中的使用。

1990 年推出的 Windows 3.0 支援 VGA 繪圖，並提供更成熟的介面。Computer History Museum 將其稱為第一個取得商業成功的 Windows 版本。它的普及有助於 Windows 圖形環境在 PC 上擴展。

### Windows 3.1（1992 年）

Windows 3.1 新增了 TrueType 字型支援。在日本，DOS/V 的出現與 Windows 的普及，也是轉向共通平台這股更大趨勢的一部分。採用自有規格的 NEC PC-9800 系列曾在日本市場占有重要地位，當地市場也開始出現變化。

## 2. 革命：Windows 95 與網際網路時代揭幕

1995 年是科技產業最令人振奮的年份之一，而 Windows 95 正是當年的焦點。

### 全新的使用者介面

Windows 95 以至今仍熟悉的「開始」按鈕、工作列和桌面，取代 Program Manager 與 File Manager。即使是初學者，也更容易啟動應用程式與管理檔案。

### 隨插即用與邁向 32 位元

Windows 95 擴大了對隨插即用（PnP）的支援。這項機制旨在辨識相容裝置、設定資源，並自動載入可用的驅動程式。這讓安裝受支援的周邊設備更方便，但仍需要相容硬體與適用的驅動程式。Windows 95 也加強了 32 位元支援，並為 32 位元應用程式提供先佔式多工。它仍保留對 16 位元應用程式的相容性，因此並非所有程式都以相同方式執行。

### 連上網際網路

Internet Explorer 1 隨 Windows 95 第一個 OEM 版本提供，後續的 OSR1 則搭載 Internet Explorer 2。瀏覽器隨系統提供，也促進了 PC 網頁使用環境的擴展。

```mermaid
graph TD
    DOS["MS-DOS"] --> W95["Windows 95（9x 核心）"]
    W95 --> W98["Windows 98"]
    W98 --> WME["Windows Me（最後一版 9x）"]
    VMS["VMS 作業系統概念"] --> NT["Windows NT（NT 核心）"]
    NT --> W2K["Windows 2000"]
    W2K --> WXP["Windows XP（以 NT 為基礎的整合）"]
```

## 3. 9x 系列的終結與 NT 的崛起

Windows 95 大獲成功後，Microsoft 同時開發兩個產品系列：面向消費者的 9x 系列，以及面向企業的 NT 系列。

### Windows 98（1998 年）與 Windows Me（2000 年）

Windows 98 延續 Windows 95，擴大 USB 支援並加強網際網路整合，例如加入 Active Desktop。Windows Me（Millennium Edition）則增添系統還原與改良版媒體播放器等家庭使用者功能。

9x 系列延續了對既有軟體的相容性，包括 MS-DOS 與 16 位元 Windows 程式碼。Windows 95 比 Windows 3.1 穩定，但 16 位元應用程式仍共用同一個位址空間並採用合作式多工；32 位元應用程式則有各自的位址空間，並採用先佔式排程。應用程式或驅動程式的錯誤可能影響整個系統，因此穩定性仍是挑戰。

### Windows NT 的發展

1993 年推出的 Windows NT（New Technology）採取不同於 9x 系列的設計。Microsoft 聘請參與 DEC VMS 開發的 David Cutler，領導新型、可移植作業系統的開發。Windows NT 便由這項工作發展而來。

NT 被設計為 32 位元作業系統，具備記憶體保護、安全功能與多處理器支援，同時考量在不同硬體平台上的可攜性。初期較高的硬體需求限制了它在家用 PC 上的使用。Windows NT 4.0 採用近似 Windows 95 的介面。2000 年 2 月，Microsoft 在全球推出 Windows 2000 Professional、Server 與 Advanced Server，涵蓋企業 PC 與伺服器用途。

## 4. Windows XP 與轉向 NT 平台

2001 年，Microsoft 發表 Windows XP，提供家用的 Home Edition 與商用的 Professional。Microsoft 當時將它描述為把 Windows 2000 的基礎帶到家用 PC 的產品。

Windows XP 作為消費者產品接替了 Windows Me；但它的技術基礎與 Windows 2000 一樣來自 NT 系列，並未繼承 Me 的核心。Home Edition 與 Professional 都以 NT 為基礎，讓家用 PC 也能使用 NT 平台。

Windows XP 採用「Luna」介面，強化多媒體功能，並支援數位相機與無線網路。Microsoft 對 Windows XP 的延伸支援於 2014 年 4 月 8 日結束。

## 5. 安全與現代化：從 Vista 到 Windows 7

在 Windows XP 的生命週期中，Microsoft 持續進行安全改進。Microsoft 將 2004 年推出的 Service Pack 2 稱為提升 Windows 預設安全等級的重要措施。之後，Windows Vista 又加入 UAC 等安全功能。

### Windows Vista (2006–2007)

Windows Vista 於 2006 年 11 月 30 日透過大量授權提供給企業客戶，並於 2007 年 1 月 30 日向一般消費者推出。

Windows Vista 導入使用者帳戶控制（UAC）等安全改進，並採用半透明的 Aero 介面。有些使用者覺得 UAC 提示過於打擾；在當時部分 PC 上，較高的硬體需求也會造成執行緩慢，因而受到批評。不過，籠統地稱 Vista 為商業失敗並不準確：Microsoft 表示，推出一年多後，已安裝的 Vista 授權超過 1.4 億份。

### Windows 7（2009 年）

Windows 7 調整了工作列與部分使用體驗。Microsoft 將更快的啟動、恢復與關機速度，以及更完善的電源管理列為主要改進。Microsoft 表示，截至 2010 年 7 月，Windows 7 授權銷量已超過 1.75 億份；公司也在 2011 年提到企業採用有所增加。

## 6. 觸控介面的探索：從 Windows 8 到 Windows 10

2010 年代，Apple iPad 等平板電腦與智慧型手機興起，觸控操作成為新的運算趨勢。

### Windows 8（2012 年）與 Windows 8.1（2013 年）

Windows 8 試圖拉近平板電腦與 PC 的使用體驗。它移除了「開始」按鈕，並凸顯當時稱為 Modern UI 的全螢幕動態磚介面。有些傳統 PC 使用者覺得這項改變令人困惑。Windows 8.1 恢復了「開始」按鈕並調整使用體驗，但融合式設計仍要求使用者適應新的互動方式。

### Windows 10（2015 年）

Windows 10 保留傳統桌面並恢復開始功能表，也支援觸控功能，並將虛擬桌面納入系統內建功能。

Microsoft 表示 Windows 10 將以服務形式持續更新。最初計畫每年提供兩次功能更新，但後來更新週期有所改變。Windows 10 Home 與 Pro 已於 2025 年 10 月 14 日終止支援；長期服務版本等部分版本則依各自週期提供支援。

WSL 於 2016 年隨 Windows 10 Anniversary Update 加入，讓 Linux 命令列工具能在 Windows 上執行。後來推出的 WSL 2 使用 Linux 核心。功能與實作方式會因版本而異，開發者可搭配使用 Windows 與 Linux 工具。請參閱 [WSL 設定指南](/zh-tw/p/wsl2-ultimate-development-setup-guide/)。

## 7. 當代：Windows 11 與 AI

Windows 11 於 2021 年 10 月 5 日開始公開提供。Microsoft 調整了開始功能表、工作列等多個介面部分；開始按鈕移至中央，並採用圓角設計。

Microsoft 持續為 Windows 11 加入 AI 相關功能。系統提供 Copilot 應用程式，Copilot+ PC 則提供在裝置本機執行的 AI 功能。功能可用性會因版本、裝置、地區與更新狀況而異。
## 結語

Windows 最初是執行於 MS-DOS 上的圖形環境，經過三十多年發展，成為全球廣泛使用的平台。

轉向 NT 架構後，Windows 大幅改善了 9x 系列常見的不穩定問題，也整合了消費者版與企業版產品線。Windows 持續隨雲端服務、AI，以及與 Linux 的整合而發展。

Windows 的發展反映了 PC 使用方式的變化：系統在維持相容性的同時，持續調整設計並增添功能。開始按鈕等日常介面元素，也體現了工程師為回應當時需求所做的設計與實作。
