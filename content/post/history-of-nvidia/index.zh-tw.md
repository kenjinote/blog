---
title: "NVIDIA的歷史：從3D圖形到AI核心"
description: "從遊戲顯示卡製造商成長為推動現代AI革命的企業：NVIDIA的發展歷程。"
slug: "history-of-nvidia"
date: "2026-09-23T01:00:00+09:00"
image: "eyecatch.jpg"
categories:
    - "technology"
    - "business"
tags:
    - "nvidia"
    - "gpu"
    - "ai"
    - "history"
    - "jensen-huang"
---

在今日的科技業，幾乎每天都能聽到NVIDIA這個名字。近年來，隨著ChatGPT等生成式AI迅速普及，NVIDIA成為支撐AI運算基礎設施的關鍵企業，並躋身全球最具價值的科技公司之列。

然而，NVIDIA並非從一開始就是AI公司。它最初設計的晶片，是為了更快速地繪製PC遊戲中的3D畫面。一家遊戲圖形晶片製造商如何成為全球AI基礎設施的核心供應商？本文將回顧NVIDIA自1993年創立至今，充滿波折與創新的歷程。

## 1. 從丹尼餐廳起步與3D圖形的黎明（1993—1999年）

NVIDIA的故事始於1993年，加州聖荷西一家丹尼餐廳的卡座。當時任職於LSI Logic、出生於台灣的工程師黃仁勳（Jensen Huang），與Sun Microsystems工程師克里斯·馬拉科夫斯基和柯蒂斯·普里姆相信，圖形技術將引領下一代運算，於是共同創立了公司。

當時PC正從文字介面轉向圖形使用者介面（GUI），3D遊戲仍是小眾市場。NVIDIA的第一項產品多媒體晶片NV1採用專有技術標準，無法相容於Microsoft推動的業界標準DirectX，因此在商業上遭遇重大挫敗。

面臨破產風險與裁員壓力，NVIDIA改變了方向：優先確保DirectX相容性，並採用快速開發策略，目標是每六個月推出一款新晶片，開發週期約為競爭對手的一半。這項策略奏效了。1997年推出的RIVA 128憑藉出色效能大受歡迎。

1999年，NVIDIA推出GeForce 256。公司將其定義為全球第一款「GPU」（圖形處理器）。過去由CPU透過軟體執行的變換與光源處理（T&L）等複雜圖形運算，改由專用硬體負責。這款晶片改變了PC遊戲，也使NVIDIA躍居業界領先地位。

## 2. 一場大膽押注：CUDA與通用GPU運算（2006年）

2000年代初期，NVIDIA在顯示卡市場與ATI（後來被AMD收購）激烈競爭，並持續成長。但執行長黃仁勳的目光早已超越遊戲畫質的提升。

GPU能同時運作數千個小型運算核心，並行處理大量資料。這種架構除了繪製像素，是否也能用於科學運算、氣象模擬、金融建模等工作？這個構想催生了CUDA（Compute Unified Device Architecture），一個讓GPU用於通用運算（GPGPU）的軟體開發平台。

CUDA於2006年發表時，華爾街分析師與投資人強烈批評這項決定。支援CUDA需要更大的晶片面積與更高的製造成本，壓縮了利潤；但一開始幾乎沒有開發者為這個平台撰寫程式。NVIDIA股價多年表現疲弱，批評者質疑公司為何要巨額投資在幾乎無人使用的軟體上。

儘管如此，黃仁勳仍相信GPU的平行運算能力終將改變運算產業。NVIDIA持續投入CUDA，並支持大學等教育機構。這份耐心成為公司歷史上影響最深遠的押注之一。

## 3. 深度學習的突破：ImageNet與AlexNet（2012年）

CUDA的潛力在2012年震撼了世界。在評比影像辨識準確度的國際競賽ImageNet（ILSVRC）中，由多倫多大學傑佛瑞·辛頓教授領導的團隊所開發的AI模型AlexNet，以明顯差距奪冠。

AlexNet的突破不只在於採用受人腦神經網路啟發的深度學習，也在於訓練方式：團隊使用兩張NVIDIA GeForce GTX 580遊戲GPU，花了數天處理模型的大量參數。

深度學習訓練需要平行重複大量矩陣運算，次數可達數百萬甚至數億。CPU擅長循序處理，卻不適合這類工作；專為平行處理設計的GPU則十分合適。這項成果顯示，使用市售NVIDIA GPU訓練AI模型，比起仰賴超級電腦花上數月，能以更短時間和更低成本完成。

這個轉折有時被稱為「AI大爆發」。此後，世界各地的研究人員開始競相購買NVIDIA GPU。NVIDIA也迅速掌握趨勢，將投資與研發重心從圖形轉向AI硬體與軟體。

## 4. 成為AI核心：資料中心優勢與生態系護城河

AI研究從大學實驗室走向大型科技公司的競賽。Google、Amazon、Microsoft、[Meta](/zh-tw/p/history-of-meta-facebook/)（原[Facebook](/zh-tw/p/history-of-meta-facebook/)）等公司開始在自家資料中心部署數以萬計的NVIDIA GPU，用於雲端服務與內部AI研發。

NVIDIA長期投入CUDA的優勢逐漸顯現。公司銷售的不只是晶片，還免費提供針對深度學習最佳化的cuDNN等軟體函式庫，並使CUDA成為AI開發的事實標準。

TensorFlow和PyTorch等主流AI框架都支援CUDA。圍繞NVIDIA GPU與CUDA形成的強大生態系，也構成很高的進入門檻。對許多開發者而言，缺少這個組合便很難開發尖端AI。

在硬體方面，NVIDIA陸續推出搭載Tensor核心、專為AI運算設計的Volta、Ampere和Hopper架構。2020年發表的A100與2022年發表的H100，成為全球資料中心AI基礎設施的代表性產品。

## 5. ChatGPT帶來的衝擊與市值躍升（2022年至今）

2022年11月，OpenAI向大眾推出ChatGPT，AI由此進入生成式AI的新階段。它能產生自然流暢的文字、撰寫程式碼並進行推理，引起各行各業廣泛關注。

ChatGPT等服務背後的大型[語言模型](/zh-tw/p/large-language-models-llm-transformer-prompt-engineering/)（[LLM](/zh-tw/p/large-language-models-llm-transformer-prompt-engineering/)）在訓練和推論時也使用NVIDIA GPU。Microsoft為OpenAI建置的超級電腦配備了數萬張NVIDIA GPU。生成式AI熱潮讓取得NVIDIA晶片成為科技企業乃至國家層級的競爭與策略議題。Elon Musk曾形容GPU「比毒品還難買到」，道出當時激烈的搶購情況。

隨後，NVIDIA資料中心業務的營收與獲利以大型企業罕見的速度成長。季度營收年增數倍，市值在2023年突破1兆美元。2024年，NVIDIA超越Apple和Microsoft，曾短暫成為全球市值最高的上市公司。

## 6. 超越硬體，成為平台企業

今日的NVIDIA早已不只是GPU製造商。它設計伺服器CPU Grace，提供收購Mellanox後取得的InfiniBand網路技術，也銷售DGX等完整系統，成為能整合資料中心級軟硬體的運算企業。

NVIDIA也拓展到其他領域：可在虛擬空間模擬真實環境的數位孿生平台Omniverse；供汽車業者打造自動駕駛系統的NVIDIA DRIVE；以及用於藥物研發和氣候建模的專用AI系統。

黃仁勳在多場主題演講中將生成式AI稱為新一波工業革命，並把NVIDIA描述為提供「AI工廠」的企業。就像電力曾驅動工廠，如今資料中心產生的「智慧」正成為新的動力來源。

## 結語：遠見與信念的成果

NVIDIA的歷史始於丹尼餐廳卡座裡，為了在3D圖形這個小眾市場生存而展開的奮鬥。它今日的成功並非偶然。

黃仁勳比許多人更早相信平行運算的潛力，即使遭到股東批評，仍長期大力投資CUDA生態系。深度學習興起時，NVIDIA迅速理解其重要性，並將公司方向轉向AI。遠見、堅持與執行速度共同促成NVIDIA從遊戲晶片供應商成長為全球[AI核心](/zh-tw/p/technology-deep-learning/)。

AI改變社會與商業的過程，將部分仰賴GPU的運算能力及NVIDIA打造的軟體平台。全世界都在關注這家科技企業接下來將描繪怎樣的未來。
