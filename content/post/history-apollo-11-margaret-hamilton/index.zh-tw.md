---
title: "引領人類登月的程式碼：瑪格麗特·漢密爾頓與阿波羅11號的軟體工程"
date: "2026-09-24T19:44:38+09:00"
description: "1969年，阿波羅11號成功完成了人類首次登月。在其背後，是瑪格麗特·漢密爾頓及其團隊開發的強大軟體。我們將深入解析她為現代軟體工程奠定基礎的功績，以及阿波羅導航電腦（AGC）原始碼概覽。"
slug: "history-apollo-11-margaret-hamilton"
categories: ["history"]
tags: ["apollo", "margaret-hamilton", "software-engineering"]
image: "eyecatch.jpg"
---

## 1. 前言：登月這項史無前例的挑戰

1969年7月20日（美國東部夏令時間），阿波羅11號登月艙在靜海著陸，指令長尼爾·阿姆斯壯踏出了月面第一步。[NASA 任務紀錄](https://nssdc.gsfc.nasa.gov/planetary/lunar/apollo11info.html)記載了著陸與艙外活動。

阿波羅導航電腦（AGC）負責引導登月艙與指令艙，並採用當時相對新興的積體電路技術。瑪格麗特·漢密爾頓在MIT儀器實驗室領導飛行軟體開發；這項工作由包括她及同事在內的更大團隊完成。[MIT](https://news.mit.edu/2026/margaret-hamilton-computing-pioneer-dies-1007) [電腦歷史博物館](https://computerhistory.org/profile/margaret-hamilton/?key=margaret-hamilton) [NASA 電腦史](https://www.nasa.gov/wp-content/uploads/static/history/computers/Ch2-5.html)

本文介紹AGC、飛行軟體，以及漢密爾頓和同事們的工作。漢密爾頓推動軟體開發獲得工程工作的認可，阿波羅團隊則在實務中建立了相關方法。[IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering)

***

## 2. 阿波羅導航電腦（AGC）是什麼

阿波羅的導引、導航與控制系統會利用感測器等資料計算太空船的位置與速度，並在需要時向推進系統傳送控制訊號。地面站透過無線電傳送指令與資料，同時接收太空船遙測資訊。為了在太空船上進行即時處理及時間敏感的控制，指令艙和登月艙各裝有一部AGC。[NASA《阿波羅新聞參考資料》](https://www.nasa.gov/wp-content/uploads/static/history/alsj/LM08_Guidance-Navigation-Control_ppGN1-48.pdf#page=41)

### 硬體限制與獨特的架構

AGC 是最早大量採用積體電路（IC）的電腦之一。以現代的標準來看，其規格簡陋得令人吃驚。

- **時脈頻率**: 1.024 MHz（主振盪器頻率：2.048 MHz）
- **RAM (Erasable Memory)**: 2,048字組（每個16位元字組含15個資料位元及1個奇同位元；總計約4 KiB）
- **ROM (Fixed Memory)**: 36,864字組（約72 KB）
- **重量**: 約32公斤
[AGC 規格與 NASA 電腦史](https://www.nasa.gov/wp-content/uploads/static/history/computers/Ch2-5.html)

在這樣有限的資源下，它必須同時處理即時的軌道計算、推進器控制、顯示器繪圖以及來自太空人的輸入。

### 磁芯繩記憶體：物理編織的程式碼

Raytheon 的熟練作業人員以手工穿引導線。AGC 計畫參與者後來回憶，有些工程師稱這些女作業人員為「Little Old Ladies」。 [MIT AGC conference recording](https://infinite.mit.edu/video/apollo-guidance-computer-project-mit-conference-series-part-3-11302001/)

固定記憶體中的軟體必須在任務前數月交付，以便製造及測試磁芯繩。封裝後的模組不易修改，需要重新配線；但在製造完成前發現的錯誤，仍可在工廠修正。因此，修改困難促使團隊提早驗證軟體，卻不代表軟體字面上必須或能夠達到絕對完美。[NASA 太空運算史資料](https://ntrs.nasa.gov/api/citations/19880069935/downloads/19880069935_Optimized.pdf#page=47)
***

## 3. 瑪格麗特·漢密爾頓與軟體工程

漢密爾頓在厄爾漢姆學院研讀數學，並於 1958 年取得學士學位。之後，她在 MIT 與愛德華·洛倫茲合作開發天氣預報軟體，並於 1961 年起參與林肯實驗室的 SAGE 計畫。她於 1965 年以程式設計師身分加入阿波羅計畫，後來領導載人任務的飛行軟體團隊。[MIT](https://news.mit.edu/2026/margaret-hamilton-computing-pioneer-dies-1007)與[Computer History Museum](https://computerhistory.org/profile/margaret-hamilton/?key=margaret-hamilton)。

### 漢密爾頓與軟體工程的認可

在阿波羅計畫初期，軟體開發尚未獲得與硬體工程同等的專業認可。漢密爾頓後來回憶，她的團隊為即時飛行軟體發展了方法與工具。這段經歷促使她主張應將軟體開發視為工程工作並給予相應認可。[IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering)。

漢密爾頓主張軟體開發應作為工程學科獲得認可。她解釋自己開始使用「軟體工程」一詞，是為了將這項工作與硬體工程區分，並爭取應有的認可。阿波羅飛行軟體的方法與工具由更大的團隊共同開發。[IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering)。

一張廣為人知的照片中，漢密爾頓站在一疊阿波羅軟體列印稿旁邊。這張照片呈現了飛行軟體開發所涉及的大量文件工作。

***

## 4. 阿波羅11號原始碼概覽

指令艙程式 Comanche 055 與登月艙程式 Luminary 099 的原始碼由 Virtual AGC 與 MIT Museum 參與數位化，並發布於 GitHub。這些轉錄內容呈現了當時工程師的工作方法與實務解決方案。[阿波羅 11 號 AGC 原始碼儲存庫](https://github.com/chrislgarry/Apollo-11)。

### AGC 組合語言與 Interpreter

AGC 除了組合語言，也使用由 MIT 開發的高階解譯語言。Interpreter 透過基本子程式呼叫鏈執行其指令，因此可以精簡描述向量與矩陣等運算。相較直接以機器碼實作，這種方式較省儲存空間，但執行時間較長。[NASA 電腦史](https://www.nasa.gov/wp-content/uploads/static/history/computers/Ch2-6.html)

### Executive 與 Waitlist 排程

AGC 的 Executive 和 Waitlist 分別協調不同類型的工作。Executive 依預先指定的優先級管理最多七個等待中的 job，並執行優先級最高者。Waitlist 管理近期最多六個依時間排定的 task；到達指定時間時，task 會中斷緊急程度較低的 job。[AGC Executive/Waitlist 技術備忘錄](https://www.ibiblio.org/apollo/Documents/dg_memo_88.pdf#page=3)

### 錯誤處理與重啟機制（BAILOUT功能）

發生過載時，重新啟動處理會重新初始化電腦，並從執行流程中預先設定的重新啟動點恢復選定程式。如此一來，必要工作得以繼續，而造成過載的工作不會再次啟動。

來源：[NASA Apollo 11 Lunar Surface Journal, Program Alarms](https://history.nasa.gov/wp-content/uploads/static/history/alsj/a11/a11.1201-pa.html)。

## 5. 阿波羅11號程式警報：1202與1201

最後下降期間，AGC先顯示1202程式警報，之後又出現1201。兩者都表示Executive無法配置所需的記憶體區域。

### 警報原因

會合雷達的模式開關設定錯誤，使AGC反覆排程處理實際上不存在的雷達資料的job。可用的core set用盡後觸發1202警報。之後，一項要求無法取得所需的VAC區域，觸發1201。這些警報不是CPU使用率讀數。

### 重新啟動處理與機組回應

每次警報發生後，AGC都會重新啟動並初始化，再從預先指定的重新啟動點恢復選定程式。造成問題的雷達job不會再次啟動。負責準備警報代碼表的傑克·葛曼辨識出1202並建議繼續下降；史蒂夫·貝爾斯給出「Go」指令。 [NASA Apollo 11 Lunar Surface Journal, Program Alarms](https://history.nasa.gov/wp-content/uploads/static/history/alsj/a11/a11.1201-pa.html).

```mermaid
sequenceDiagram
    participant R as "會合雷達"
    participant A as "AGC"
    participant E as "Executive"
    participant S as "重新啟動處理"
    participant D as "導引與機組顯示"

    R->>A: "開關設定錯誤使雷達資料job反覆排程"
    A->>E: "job要求占用core set直到沒有空位"
    E->>A: "沒有可用core set：觸發1202"
    E->>A: "後續VAC要求沒有空間：觸發1201"
    A->>S: "AGC重新啟動並初始化"
    S->>D: "恢復選定程式，不再啟動致因雷達job"
    D->>A: "恢復導引與機組顯示"
```

## 6. 對現代軟體開發的影響

阿波羅11號的程式碼留給我們的，不僅僅是登月這個事實。

### 非同步處理與失效安全設計的先驅

NASA 在 2003 年的公告中，將漢密爾頓團隊採用的非同步軟體、優先順序排程、端對端測試，以及人在決策流程中的參與，稱為現代可靠軟體設計的基礎。這些例子說明如何在資源受限時管理工作，但不能證明它們與每種現代系統都有直接傳承關係。[NASA 公告](https://history.nasa.gov/wp-content/uploads/static/history/alsj/a11/a11Hamilton.html)。

### 開源與社群的反響

這些程式碼早已在網路上公開，克里斯·蓋瑞的 GitHub 儲存庫於 2016 年受到更多關注。檔案中有一些幽默的名稱與註解，例如 BURN_BABY_BURN，以及一段莎士比亞引文。[Virtual AGC 常見問題](https://www.ibiblio.org/apollo/faq.html)與[Apollo 11 程式碼儲存庫](https://github.com/chrislgarry/Apollo-11)。

***

## 7. 結語：漢密爾頓的工作與傳承

漢密爾頓領導了阿波羅機載飛行軟體開發團隊，並推動軟體開發獲得工程工作的認可。許多工程師與研究人員都為阿波羅的方法及軟體工程的發展作出了貢獻。[IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering)

2016年，巴拉克·歐巴馬總統授予她總統自由勳章，這是美國最高的平民榮譽。[白宮公告](https://obamawhitehouse.archives.gov/the-press-office/2016/11/16/president-obama-names-recipients-presidential-medal-freedom/)

阿波羅11號AGC有36,864個固定記憶字組和2,048個可擦除記憶字組。在這些資源限制下設計並測試飛行軟體的歷史，呈現漢密爾頓、同事及許多其他參與者如何合作支援即時運作。[NASA的AGC規格](https://ntrs.nasa.gov/api/citations/19700015154/downloads/19700015154.pdf?attachment=true#page=29)
