---
title: "基改作物與基因編輯科學全書：分子生物學原理、安全性評估、生態影響、國際法規與未來糧食安全"
slug: "genetically-modified-crops-biotechnology-agriculture-safety-future"
date: "2026-10-04T00:00:00+09:00"
lastmod: "2026-10-04T00:00:00+09:00"
author: "Kenji"
description: "深入解析基因改造作物（GMO）與CRISPR-Cas9基因編輯技術的學術白皮書。剖析農桿菌T-DNA轉染、Bt晶體蛋白殺蟲機理、草甘膦抗性生化路徑、實質等同性食品安全審查、生態基因流動、各國監管法規與2050年糧食危機策略。"
categories: ["biotechnology", "agriculture-science"]
tags: ["gmo", "genetic-engineering", "genome-editing", "crispr-cas9", "food-safety", "sustainable-agriculture", "biosecurity"]
draft: false
eyecatch: "eyecatch.jpg"
image: eyecatch.jpg
---
## 引言：理解植物生物技術的背景

數千年來，人們透過選拔、雜交與農業實務不斷改變作物。馴化改變了植物性狀與遺傳變異的頻率，但並非現代意義下有意重寫基因組；不同作物與環境中的過程和結果也各不相同。

重組DNA技術以及後來的基因組編輯，提供了研究和開發性狀的不同方法。編輯結果取決於目標、工具、細胞修復過程與植株選拔。採用標的導向的方法，不代表每項改變都完全精確或沒有非預期影響。

這些技術涉及生物機制、個別產品的安全性、環境影響、經濟與法規等問題。公眾看法也不能只用知識程度來解釋。本文將結合證據、適用脈絡與限制進行討論，不把所有產品的效益或風險一概而論。

```mermaid
flowchart TD
    BIO["概覽"]
    BIO --> M1["分子機制"]
    BIO --> M2["產品安全與環境"]
    BIO --> M3["經濟與法規"]
    BIO --> M4["農業與氣候"]
    M1 & M2 & M3 & M4 --> S["證據、脈絡與限制"]
```

---

## 第1章：植物育種與重組DNA技術

### 1.1 馴化、雜交與誘變

自農業開始以來，人們便透過選擇改良作物，目標包括產量、口味和收穫便利性。玉米由大芻草馴化而來；轉錄調控因子 *tga1* 的變化對露出原先被堅硬穎殼包裹的籽粒具有重要作用。但玉米馴化並非由單一基因造成，而是多種遺傳變化與持續選擇累積的結果。([Wang等，Nature 2005](https://www.nature.com/articles/nature03863))

雜交育種中，育種者讓親本品系交配，再從後代中選擇所需性狀。F1雜種在某些性狀上可能勝過親本，這種雜種優勢促進了部分作物的生產力提升。透過雜交轉移基因通常受可交配物種和育種材料限制；遠緣雜交及胚胎救援等技術有時可以跨越障礙。目標基因附近的不良區域可能一併轉移（連鎖拖帶），但這並非必然，也沒有固定的清除年限。

誘變育種用輻射或化學物質誘發遺傳變異，再從育種族群中篩選有用變異。它不會預先指定某個突變；篩選以及必要時的雜交和評估都是流程的一部分。這不等於均勻破壞整個基因組，帶有不良變化的植株可以淘汰。FAO/IAEA資料庫記錄了參與國通報正式發布的突變品種。([FAO/IAEA突變品種資料庫](https://nucleus.iaea.org/Sites/Mvd/SitePages/Home.Aspx))

```mermaid
flowchart TD
 WILD["野生植物"] --> SEL["馴化與選擇：收穫和籽粒性狀"]
 SEL --> CROSS["雜交育種：從相容的育種材料中選擇"]
 CROSS --> MUT["誘變育種：從誘導變異中選擇"]
 MUT --> RDNA["重組DNA：導入設計的DNA構築體"]
 RDNA --> EDIT["基因組編輯：改變目標位點；結果取決於方法"]
```

### 1.2 重組DNA工具

重組DNA技術使研究者能在體外連接DNA片段，並建構可在細胞中複製和維持的分子。限制酶辨識並切割特定DNA序列；不同酵素的辨識位置和切割末端各異，也並非都辨識回文序列。DNA連接酶以共價鍵連接DNA末端；所需輔因子依酵素而異，可以是ATP或NAD+。質體和噬菌體可作為載體，將DNA帶入宿主細胞並使其複製或維持。

1973年，Stanley Cohen、Annie Chang、Herbert Boyer和Robert Helling在體外連接來自不同質體的限制酶切片段，再將具功能的重組質體導入大腸桿菌（*E. coli*）。這項實驗顯示，可以組合不同來源的遺傳物質並在細菌中維持；這不代表當時已能依設計精確轉移任意單一基因。([Cohen等，PNAS 1973](https://pmc.ncbi.nlm.nih.gov/articles/PMC427208/))

### 1.3 植物細胞DNA導入方法：農桿菌與粒子轟擊

將DNA導入植物的代表性方法包括農桿菌媒介轉殖與粒子轟擊。可用方法和效率取決於植物種類、品種、組織與實驗流程。

#### ① *Agrobacterium tumefaciens* 媒介轉殖

部分農桿菌菌株會將Ti質體的T-DNA送入植物細胞，並可能引起冠癭病。基因轉殖使用去除致瘤區域的去毒菌株與載體，將目標基因置於T-DNA邊界之間。*vir*基因產物協助形成並運送單股T-DNA。T-DNA進入細胞核後可能隨機整合至植物基因組；整合機制並非單一路徑。([Gelvin 2012](https://pmc.ncbi.nlm.nih.gov/articles/PMC3355731/)、[van Kregten等，2016](https://www.nature.com/articles/nplants2016164))

早期研究多集中於雙子葉植物，但農桿菌媒介水稻轉殖於1994年已有報告。此方法後來用於許多作物，包括單子葉植物。效率仍受品種和實驗條件影響，並非一律高效或低拷貝。([Hiei等，1994](https://onlinelibrary.wiley.com/doi/10.1046/j.1365-313X.1994.6020271.x))

```mermaid
flowchart LR
AGRO["改造後的農桿菌"] --> TDNA["T-DNA形成與移送"]
TDNA --> NUC["進入細胞核並隨機整合"]
NUC --> CALLUS["組織培養與再生"]
CALLUS --> SELECT["篩選並評估轉殖細胞"]
```

#### ② 粒子轟擊（基因槍）

這種物理方法將覆有DNA的金或鎢等微粒加速送入植物組織。Sanford等人於1987年報告早期方法。微粒、設備和條件依流程而異，因此沒有普遍適用的單一粒徑或壓力。整合結果也不一致，可能形成複雜插入結構。此法也廣泛用於質體轉殖，包括葉綠體。([Sanford等，1987](https://doi.org/10.1080/02726358708904533)、[Ye等，1990](https://pubmed.ncbi.nlm.nih.gov/2103474/))

### 1.4 表現盒
表現盒可包含啟動子、編碼序列、轉錄終止／RNA處理區域與篩選標記。密碼子最佳化本身不保證表現量提高；部分設計可於後續移除標記，但並非所有品系都採用此作法。

---

## 第2章：主要基改性狀的生物化學作用機轉

### 2.1 除草劑耐受：嘉磷塞與固殺草

耐除草劑作物可在登記使用條件下耐受特定除草劑，因而簡化雜草管理。效果取決於作物、雜草、藥劑及施用條件；反覆依賴相同作用機制可能選出抗性雜草。

#### ① 嘉磷塞耐受

嘉磷塞抑制EPSPS。此酵素位於莽草酸途徑，植物和許多微生物利用該途徑合成芳香族胺基酸。EPSPS以S3P與PEP為受質。嘉磷塞結合PEP結合位點：相對於PEP為競爭性抑制，相對於S3P為反競爭性抑制。動物沒有莽草酸途徑，須從食物取得芳香族胺基酸。([EPSPS結構研究](https://pmc.ncbi.nlm.nih.gov/articles/PMC2665107/))

Roundup Ready等作物表現來自*Agrobacterium* sp. CP4菌株的CP4-EPSPS。此酵素對嘉磷塞較不敏感且可維持活性，使作物在登記條件下耐受施藥；這不代表完全免疫。([CP4-EPSPS研究](https://pmc.ncbi.nlm.nih.gov/articles/PMC6333898/))

```mermaid
flowchart TD
PEP["磷酸烯醇丙酮酸（PEP）"] & S3P["莽草酸-3-磷酸（S3P）"] --> ENZEPSPS酵素
GLY["嘉磷塞"] -. "結合PEP位點並抑制" .-> ENZ
ENZ -- "受抑制後途徑受阻" --> ARO["芳香族胺基酸合成降低"]
CP4["導入的CP4-EPSPS"] -- "對嘉磷塞較不敏感" --> BYPASS["作物耐受登記條件下的施用"]
```

#### ② 固殺草耐受

固殺草與微生物產生的膦絲菌素（PPT）相關，並抑制植物氮同化所需的麩醯胺合成酶（GS），可能造成氨累積及麩醯胺下降。([EPA的PAT評估](https://archive.epa.gov/scipoly/sap/meetings/web/pdf/pipinertenvironmentalriskassessment11-18-05.pdf#page=2))

導入的*pat*與*bar*基因編碼PAT。PAT利用乙醯輔酶A將PPT進行N-乙醯化，轉成不會抑制GS的產物。*pat*與*Streptomyces viridochromogenes*有關，*bar*與*S. hygroscopicus*有關。([FAO評估](https://www.fao.org/fileadmin/user_upload/gmfp/docs/A1081-GM-AppR-SD1.pdf#page=10))

### 2.2 抗蟲性狀：蘇雲金芽孢桿菌（Bt）Cry晶體蛋白

Bt作物會表現源自土壤細菌蘇力菌（*Bacillus thuringiensis*）的殺蟲Cry蛋白，可控制敏感的目標害蟲。效果取決於作物、害蟲壓力和當地管理方式，可能減少部分化學殺蟲劑的使用；整合害蟲管理、抗性管理和非目標生物影響評估仍不可少。([EPA關於Bt作物與抗性管理](https://www.epa.gov/regulation-biotechnology-under-tsca-and-fifra/insect-resistance-management-bt-plant-incorporated))

對某些Cry蛋白，昆蟲攝入的晶體前驅物會在目標昆蟲中腸溶解或處理，活化蛋白隨後與細胞表面成分互動。一項Cry1Ab研究發現，與類鈣黏蛋白受體結合可促進蛋白水解切割和寡聚體前孔形成。成孔只是代表性作用模型之一；不同Cry蛋白和目標物種的受體及細節會有差異。中腸功能受損可能影響取食和存活，但不能將反應及時間推廣至所有Cry蛋白和昆蟲。([Cry1Ab原始研究](https://pubmed.ncbi.nlm.nih.gov/11904158/))

不能只憑「所有蛋白都會被胃酸立即分解」或「非目標生物完全沒有相關受體」等單一說法證明安全。應針對每種作物和性狀評估導入蛋白的毒性與致敏性、食品組成、表現量、膳食與環境暴露，以及相關非目標影響。([EPA非目標節肢動物風險評估指南](https://www.epa.gov/sites/default/files/2015-09/documents/tier-based-testing.pdf))

```mermaid
flowchart TD
 INGEST["敏感幼蟲取食Bt作物組織"] --> PROCESS["Cry活化因毒素、昆蟲和腸道條件而異"]
 PROCESS --> BIND["活化Cry可能與敏感昆蟲受體結合"]
 BIND --> MODE["代表性途徑：寡聚化並形成膜孔"]
 MODE --> EFFECT["腸道受損可能影響取食和存活"]
 MAMMAL["哺乳動物暴露：按個案評估"]
```

### 2.3 抗病毒病與生物強化
- **Rainbow與SunUp木瓜**表現PRSV外殼蛋白基因，對夏威夷的多個PRSV分離株呈現抗性；序列相依的轉錄後基因沉默參與其中，但不代表對所有病毒株完全免疫。
- **黃金米**旨在讓胚乳產生β-胡蘿蔔素（維生素A原）。早期品系與Golden Rice 2使用的*psy*來源不同，*crtI*來自細菌。食品安全評估本身不能證明它會降低某一族群的維生素A缺乏；效果也取決於攝取量與生物利用率。

參考資料: [Primary PRSV study](https://www.microbiologyresearch.org/content/journal/jgv/10.1099/0022-1317-82-11-2827); [PRSV review](https://pmc.ncbi.nlm.nih.gov/articles/PMC6640413/).

### 2.4 營養強化：黃金米

維生素A缺乏是非洲和東南亞部分地區的公共衛生問題。精米胚乳幾乎不含β-胡蘿蔔素；這種類胡蘿蔔素可作為維生素A原。世界衛生組織估計，每年有25萬至50萬名缺乏維生素A的兒童失明。([世界衛生組織](https://www.who.int/data/nutrition/nlis/info/vitamin-a-deficiency))

黃金米旨在讓稻米胚乳產生β-胡蘿蔔素。早期品系使用水仙的 *psy* 與細菌 *Pantoea ananatis*（舊稱 *Erwinia uredovora*）的 *crtI*。黃金米2使用玉米來源的 *psy* 以增加類胡蘿蔔素。CrtI推動八氫番茄紅素朝番茄紅素轉化；稻米本身的酵素接著可將番茄紅素轉成β-胡蘿蔔素。([早期研究](https://pubmed.ncbi.nlm.nih.gov/11880581/)、[黃金米2研究](https://www.nature.com/articles/nbt1082))

人體會將β-胡蘿蔔素轉成維生素A，但可利用量受加工和飲食影響。加拿大衛生部未評估GR2E能否降低目標族群的缺乏。因此它是潛在營養來源，不是已證實的治療方式，也不保證每份提供固定數量。([GR2E評估](https://www.canada.ca/en/health-canada/services/food-nutrition/genetically-modified-foods-other-novel-foods/approved-products/golden-rice-gr2e.html))

```mermaid
flowchart LR
GGPP["牻牛兒基牻牛兒基二磷酸（GGPP）"] -- "psy" --> PHY["八氫番茄紅素"]
PHY -- "crtI" --> LYCO["番茄紅素"]
LYCO -- "稻米酵素" --> BETA["β-胡蘿蔔素"]
BETA --> VITA["維生素A；可利用量受飲食影響"]
```

### 2.5 抗旱玉米 MON 87460
商業化的 MON 87460（DroughtGard）玉米會表現土壤細菌 *Bacillus subtilis* 來源的 *cspB* 基因。CSPB 是可結合 RNA 的冷休克蛋白，預期能在逆境下協助穩定 RNA、維持細胞功能；但此作物抗旱的詳細機制尚未完全確立。([加拿大食品檢驗局評估](https://inspection.canada.ca/en/plant-varieties/plants-novel-traits/approved-under-review/decision-documents/dd2010-82))

2009至2011年的田間試驗中，水分受限時平均籽粒產量比一般對照高6%。此差異與吐絲期附近葉片生長和耗水較少，以及果穗生長、籽粒數的變化有關。水分充足時沒有一致差異。開花、灌漿等敏感階段缺水時，MON 87460仍可能減產；現有結果不能證明它總能維持光合作用或完全避免乾旱損害。([田間生理與產量研究](https://pubmed.ncbi.nlm.nih.gov/25210866/))

---

## 第3章：傳統基改（GMO）與CRISPR基因編輯的本質差異

## 第3章：標的基因組編輯
### 3.1 定向改變

「傳統GMO」和「基因組編輯」不是兩個整齊劃一、彼此排斥的類別。這裡區分導入DNA的典型轉化方法，與利用目標核酸酶改變選定序列的方法。轉化過程中，DNA插入位置和拷貝數可能無法完全控制，因此要篩選並表徵所得品系。基因組編輯雖瞄準特定區域，修復結果卻不一；目標外變化和目標位置的大幅改變也可能需要評估。([EFSA對基因組編輯植物的評估](https://www.efsa.europa.eu/en/news/existing-guidance-appropriate-assessment-genome-editing-plants))

| 比較項目 | 導入DNA的典型轉化 | 目標基因組編輯範例 |
| :--- | :--- | :--- |
| **改造設計** | 透過導入DNA增加序列或性狀；插入位置可能難以控制，視方法而定。 | 以核酸酶等工具改變選定區域。SDN-1/2/3在修復模板和DNA插入方式上不同。 |
| **外源DNA** | 導入DNA常會留在最終品系；也可能使用有性相容供體進行順式基因轉移。 | 有些方法不使用外源DNA，但遞送方式和後續育種會影響殘留情況。必須檢查最終品系。 |
| **變異性質** | 插入位置、拷貝數和表現量可能因品系而異，應逐一表徵。 | 某些編輯屬於自然變異或傳統育種也可能產生的類型，但具體突變及其生物效應不會因此自動相同。 |
| **檢測與來源** | 已知的導入序列或插入接合處通常可以檢測。 | 僅憑小變異的序列有時無法判斷其產生方式。能否檢測與能否判定來源是不同問題；紀錄和驗證也很重要。 |

定點編輯不代表每種結果都完全可預測，也不代表該方法會自動保證安全。評估應考量最終產品及其預定用途。

### 3.2 ZFN、TALEN與CRISPR-Cas
ZFN和TALEN以蛋白質辨識標的，CRISPR-Cas使用導引RNA。常用SpCas9通常需要NGG等PAM；其他Cas的要求不同。


這些核酸酶會切割選定的DNA位置，接著由細胞修復機制產生改變。每種應用都應評估設計、遞送、效率和非預期變化；專一性並非總能保證。2012年的研究將細菌CRISPR系統中的Cas9展示為可由RNA編程的DNA切割酶。
參考資料: [Jinek et al. (2012)](https://pubmed.ncbi.nlm.nih.gov/22745249/).

### 3.3 SDN類別與監管

SDN分類用來說明目標核酸酶編輯的設計方式，但不一定與各司法管轄區的法律分類一一對應。

| 分類 | 修復模板 | 典型結果 | 說明 |
| :--- | :--- | :--- | :--- |
| **SDN-1** | 無 | 切口修復可能產生小片段插入或缺失。 | 變化大小不一；應確認遞送用DNA是否留在最終品系中。 |
| **SDN-2** | 短模板 | 依模板引導的小幅序列改變。 | 應檢查模板類型和最終序列。 |
| **SDN-3** | 較大的DNA片段 | 在選定位點插入DNA序列。 | 依序列來源和設計，結果可能屬於順式基因或轉基因。 |

監管因司法管轄區、最終產品、殘留DNA和預定用途而異。歐盟於2026年6月17日通過針對目標誘變和順式基因轉移植物的規則；該規則於2026年7月16日生效，並將自2028年7月17日起適用。在此之前，現行GMO規則仍有效，實施細則仍在準備中。([歐盟執委會：法規](https://food.ec.europa.eu/plants/new-genomic-techniques/legislation-plants_en))

日本公布基因組編輯食品的申報資訊，包括高GABA番茄和可食部分增加的真鯛。申報或測得的成分變化本身並不能證明健康效益。([日本厚生勞動省清單](https://www.mhlw.go.jp/stf/seisakunitsuite/bunya/kenkou_iryou/shokuhin/bio/genomed/newpage_00010.html))

### 3.4 鹼基編輯與先導編輯
鹼基編輯通常在不刻意造成雙股斷裂的情況下實現C→T或A→G變化；單股切口、編輯視窗內的鄰近鹼基變化及脫靶效應仍可能發生。先導編輯結合Cas9切口酶、反轉錄酶與pegRNA，可嘗試引入置換、插入或缺失，但效率與副產物會隨生物種類和標的而異。

參考資料: [Komor et al. (2016)](https://www.nature.com/articles/nature17946); [Anzalone et al. (2019)](https://pmc.ncbi.nlm.nih.gov/articles/PMC6907074/); [Plant prime-editing review](https://academic.oup.com/jxb/article/75/17/5344/7609109).

### 3.5 案例與限制
日本公布了高GABA番茄以及生長或可食部分性狀經編輯的魚類申報資訊；成分增加本身不能證明臨床健康效益。2016年，USDA-APHIS認為一項特定申請中描述的抗褐變蘑菇不受該機構當時執行的植物害蟲法規管轄；這不是全球性的安全核准。降低某些過敏原的研究不等於食品沒有過敏原或對所有患者安全；乳糜瀉也不同於一般小麥過敏。

參考資料: [USDA-APHIS response](https://www.aphis.usda.gov/sites/default/files/15-321-01_air_response_signed.pdf#page=1).

## 第4章：全球種植現況與農業經濟效益
ISAAA指出，2024年有31個國家種植超過20種生物技術／基改作物；美國回報的種植面積最大，為7,990萬公頃。此數值屬於特定統計系列，不能直接與定義或作物範圍不同的估算比較。([ISAAA Brief 57](https://isaaa.org/resources/publications/briefs/57/)；[ISAAA 2024年摘要](https://www.isaaa.org/kc/cropbiotechupdate/article/default.asp?ID=21764))

PG Economics估計，1996至2020年農民收入累計增加2,613億美元，其中72%歸因於產量／生產增加，28%歸因於成本降低。同一期間，報告估計農藥有效成分用量比模型中的傳統作物情境少7.486億公斤（7.2%），EIQ低17.3%。這些是依據該報告方法與假設所作的估計，並非所有地區都實測到的普遍效果。免耕並非GM系統專有，土壤與碳的結果也取決於地點與管理方式。([PG Economics報告](https://pgeconomics.co.uk/pdf/Globalimpactbiotechcropsfinalreportoctober2022.pdf)；[經同儕審查的農藥使用分析](https://pmc.ncbi.nlm.nih.gov/articles/PMC9578716/))

種子市場集中度會因作物、國家、年份與市場定義而異。收穫種子能否再次播種，取決於各國法律、品種或專利保護及購買條件，不能概括成適用於所有農民和GM種子的統一禁令。([OECD](https://www.oecd.org/en/publications/concentration-in-seed-markets_9789264308367-en.html)；[UPOV常見問題](https://www.upov.int/en/plant-variety-protection/learn/faqs/))

---

## 第5章：人體健康安全性評估與科學共識
**實質等同性**：逐案評估每種食品，並與適當的傳統對照品比較，同時考量預期與非預期變化。比較本身不等於自動保證沒有風險。
**毒性與致敏性評估**：所需資料和補充試驗取決於具體產品與性狀。致敏性評估綜合多項證據；序列檢索或胃蛋白酶消化試驗都不能單獨預測過敏，也沒有「必須在兩分鐘內完全分解」的通用標準。
**如何解讀證據**：美國國家科學院等機構2016年報告未發現當時上市的基改作物與傳統作物在人類健康風險方面有差異的有力證據，同時承認細微或長期影響難以偵測。WHO強調逐種評估，不能將結論概括至所有基改食品。
- **如何解讀兩項常被引用的研究**：英國皇家學會認為，普斯陶伊的基改馬鈴薯研究在方法上有缺陷，不能據此得出結論；塞拉利尼論文則於2013年因資料無法得出定論、論文結論不可靠而遭撤稿。這不等於認定有造假，也不能據此概括所有基改食品。

---

## 第6章：生態環境與生物安全綜合評估
- **卡塔赫納生物安全議定書**：事先知情同意程序通常適用於擬在進口方環境中刻意釋放的LMO首次刻意跨境移動。直接用作食品／飼料、加工、過境及密閉使用另有規定或例外。
- **非標的生物**：美國評估認為，在所研究條件下，某些Bt玉米事件花粉對帝王蝶族群的風險較低或可忽略。這並非適用於所有事件、昆蟲及地區的普遍結論。
- **基因流動**：雜交取決於作物、可交配近緣種及當地條件。已有油菜逸生植株及雜交紀錄；發生頻率與生態後果應分別評估。隔離要求因地而異。
- **抗性管理**：反覆使用作用機制相近的除草劑可能選擇出抗性雜草。非Bt庇護區在特定假設下可延緩害蟲抗性，但不能保證永久阻止；面積與要求隨性狀、害蟲及地區而異。

## 第7章：監管制度比較

### 4.1 ISAAA採用情況指標

ISAAA的2024年報告與摘要指出，2024年有20多種生物技術／基改作物在31個國家種植。美國申報的面積最大，為7,990萬公頃。這是特定2024年報告系列的數值，不能直接與採用不同定義或作物範圍的估算比較。下文列出的2019年面積與作物占比是歷史資料，不代表目前採用率。([ISAAA Brief 57](https://isaaa.org/resources/publications/briefs/57/)、[2024年按作物與國家彙整](https://www.isaaa.org/kc/cropbiotechupdate/article/default.asp?ID=21764))

### 4.2 主要種植國

ISAAA的2024年摘要將巴西、阿根廷、印度與加拿大列在美國之後，歸為主要種植國。比較種植面積、作物組成和採用比例時，應註明年份與資料系列。單一年度的排名不能證明某種性狀對一國農業不可或缺，也無法解釋其政策動機。把歐洲視為單一模式，會忽略各國、作物及核准用途之間的差異。([ISAAA 2024年摘要](https://www.isaaa.org/kc/cropbiotechupdate/article/default.asp?ID=21764))

### 4.3 農業生產力、經濟效益與免耕評估

PG Economics報告估計，1996至2020年農場收入累計增加2,613億美元，其中72%歸因於產量／生產增加（含南美二期大豆），28%歸因於成本降低。相較於模型中的傳統作物情境，報告也估計有效成分使用量累計少7.486億公斤（7.2%），EIQ降低17.3%。這些是依該報告方法與假設得出的估算，並非普遍實測效果或獨立共識數值。([PG Economics報告](https://pgeconomics.co.uk/pdf/Globalimpactbiotechcropsfinalreportoctober2022.pdf)、[同儕審查的農藥使用分析](https://pmc.ncbi.nlm.nih.gov/articles/PMC9578716/))

除草劑耐受作物可能影響除草與耕作選擇，但採用保育耕作或免耕也取決於作物、地區、農場管理和雜草壓力。免耕並非GM系統專用；土壤碳與溫室氣體結果也受土壤、氣候和管理方式影響。

### 4.4 農企業集中與種子自主權

討論種子與性狀市場集中度時，應說明作物、國家、年份，以及市場是否納入農民留種。OECD於2018年發布的分析主要採用2016年資料，指出集中度因作物和國家而異，GM性狀市場有時比種子市場更集中。該分析並不支持「目前四家公司掌控全球多數種子與農藥」的單一說法。([OECD](https://www.oecd.org/en/publications/concentration-in-seed-markets_9789264308367-en.html))

收成種子能否再次播種，取決於國家法律、品種權或專利範圍、購買契約與作物。UPOV允許會員國在特定條件下自行設置農民留種例外，並非適用所有農民或GM種子的統一規則。美國最高法院曾就未經許可繁殖專利種子的個案作出裁決。種子價格、選擇、地方品種與農民自主權都是重要政策議題，但採用GM作物本身不代表所有農民每年都必須向同一家公司購買種子和農藥。([UPOV常見問題](https://www.upov.int/en/plant-variety-protection/learn/faqs/)、[美國判決](https://www.govinfo.gov/content/pkg/USREPORTS-569/pdf/USREPORTS-569-278.pdf))

### 5.1 實質等同性與逐案評估

Codex指引將重組DNA植物來源食品與適當的傳統對照食品比較，並檢視預期及非預期變化。比較是安全評估的起點；食品相似不會自動代表安全，也不能證明風險為零。毒性、潛在致敏性、營養上重要的成分，以及導入遺傳物質的穩定性等，均須依個別產品資料評估。([Codex植物食品指引](https://www.who.int/docs/default-source/food-safety/food-genetically-modified/cxg-045e.pdf)、[世界衛生組織說明](https://www.who.int/news-room/questions-and-answers/item/FAQ-genetically-modified-foods))

### 5.2 毒性、致敏性與組成評估

所需證據與額外試驗取決於導入性狀、預定食用方式及既有知識。並非所有GM食品都必須接受相同的急性毒性試驗，也沒有仿照藥品的統一試驗流程。

新表現蛋白的潛在致敏性須綜合多項證據評估，包括來源生物、與已知過敏原的相似性，以及消化性和耐熱性等。序列比對與胃蛋白酶消化試驗只是線索，不能單獨判定是否致敏。也沒有要求所有蛋白都須在pH 1.2下兩分鐘內完全分解的通用標準。必要時也會比較營養成分及作物特有的毒性或抗營養化合物。([Codex指引](https://www.who.int/docs/default-source/food-safety/food-genetically-modified/cxg-045e.pdf))

### 5.3 如何解讀科學證據

美國國家科學院等機構的2016年報告未找到可靠證據，顯示當時上市的基改作物與傳統育種作物在人類健康風險上有所不同；報告也承認，細微或長期影響可能難以偵測。世界衛生組織指出，目前上市的GM食品已接受安全評估，但仍應逐一評估各種食品。這些結論不能解讀為對所有作物和性狀的無條件安全保證。([美國國家科學院2016年報告](https://www.nationalacademies.org/news/genetically-engineered-crops-experiences-and-prospects-new-report)、[世界衛生組織](https://www.who.int/news-room/questions-and-answers/item/FAQ-genetically-modified-foods))

### 5.4 普斯陶伊與塞拉利尼研究能說明什麼、不能說明什麼

這兩項研究常出現在GM食品安全討論中，應區分結果與限制：
- **普斯陶伊的GM馬鈴薯研究：**大鼠餵食結果於1999年以研究通訊形式刊於《刺胳針》。英國皇家學會指出設計、執行和分析有多項問題，認為不應據此下結論，也未找到受測馬鈴薯造成不良影響的有力證據。單一動物、產品、基因和轉殖方法的研究不能推論所有GM食品。該審查未證明論文遭撤稿，也未證明蛋白質不足是結果的唯一解釋。([英國皇家學會](https://royalsociety.org/-/media/policy/publications/1999/10092.pdf#page=1)、[PubMed](https://pubmed.ncbi.nlm.nih.gov/10533866/))
- **塞拉利尼的NK603玉米研究：**2012年論文報告，接受NK603玉米和／或Roundup的大鼠出現腫瘤與死亡。期刊於2013年撤稿，編輯認為資料不足以得出結論、論文結論不可靠。EFSA指出，各處理組樣本數太少，無法對長期致癌性或死亡率下結論。這些批評不證明腫瘤由GM玉米造成，也不等同於認定研究造假。([撤稿通知](https://www.prnewswire.com/news-releases/elsevier-announces-article-retraction-from-journal-food-and-chemical-toxicology-233754901.html)、[EFSA評估](https://www.efsa.europa.eu/en/press/news/121128))

### 6.1《卡塔赫納議定書》與生物多樣性

《卡塔赫納議定書》提供國際架構，以處理改性活生物體（LMO）跨境移動對生物多樣性的潛在影響。對於預定有意引入進口締約方環境的LMO，事先知情同意程序通常適用於首次有意跨境移動之前。直接作為食物或飼料、加工、過境或密閉使用的LMO適用不同規定或例外。國內栽培與進口管制取決於作物、用途及國家規範。([第7條](https://www.cbd.int/biosafety/articles.shtml?a=cpb-07)、[常見問題](https://bch.cbd.int/protocol/cpb_faq.shtml))

```mermaid
flowchart TD
BIO["環境風險評估的主要問題"]
BIO --> NT["對非目標生物的影響與實際暴露"]
BIO --> GF["花粉／種子造成的基因流動與雜交可能性"]
BIO --> RES["管理條件下雜草與害蟲抗性的演化"]
NT --> MON["Bt玉米花粉：依性狀與地區評估"]
GF --> ISO["共存措施：依作物與當地條件制定"]
RES --> REF["避難所及其他抗性管理措施"]
```

### 6.2 非目標昆蟲：Bt玉米花粉與帝王蝶

1999年的實驗室研究報告，食用沾有Bt玉米花粉的馬利筋後，帝王蝶幼蟲受到影響，因而促使進一步評估對非目標生物的風險。後續美國研究發現，不同Bt事件的花粉毒素含量與毒性不同，暴露量和時機也因地點而異。美國針對主要商業事件的評估認為，在所研究條件下，族群層級風險低或可忽略。這不表示Bt花粉對所有昆蟲皆無害，也不表示所有作物和地區都沒有風險。([EPA](https://www3.epa.gov/pesticides/chem_search/reg_actions/pip/regofbtcrops.htm)、[美國國家科學院評估](https://www.nationalacademies.org/read/10258/chapter/7))

Bt作物在部分生產系統中可減少廣效殺蟲劑使用。對非目標生物與生物多樣性的影響取決於作物、目標害蟲、地區、棲地和替代防治方式，不能據此斷言所有農場的生物多樣性都會一致改善。

### 6.3 基因流動與雜交

花粉或種子是否造成基因流動及其影響大小，取決於作物生物學、是否有可雜交的野生近緣種、當地生態以及栽培和運輸方式。若當地沒有可雜交的野生近緣種，就不會向這類野生種發生基因流動；但與同種作物非GM品種的花粉雜交、種子混雜仍是不同可能性。大豆須考量區域背景，因為野生近緣種 *Glycine soja* 分布於包含日本在內的東亞部分地區。

油菜（*Brassica napus*）可與其他栽培油菜及部分野生近緣種雜交；運輸時灑落的種子也可能長成逸生植株。基因流動頻率與除草劑耐受性狀建立後的生態影響是不同問題。隔離距離與共存措施因作物、地區、用途和國家規範而異，沒有適用於所有栽培的單一法定距離。([USDA-APHIS油菜評估](https://www.aphis.usda.gov/sites/default/files/17_32101p_dea.pdf#page=74))

### 6.4 抗除草劑雜草與Bt抗性管理

#### ① 抗除草劑雜草

反覆依賴同一種除草劑或有限的作用機制，可能選出抗性雜草。在栽培耐嘉磷塞作物的地區已發現抗嘉磷塞雜草；帕爾默莧中，EPSPS基因拷貝數增加是已確認的抗性機制之一。抗性受雜草管理和選汰壓力影響，並非只由作物性狀決定。只依賴堆疊多種除草劑耐受性狀無法阻止抗性；整合管理可結合不同作用機制藥劑、輪作、覆蓋作物及機械防除。([美國國家科學院2016年報告](https://www.nationalacademies.org/read/23395/chapter/7))

#### ② Bt抗性與避難所

非Bt避難所可提供感受性害蟲，與Bt田中的抗性個體交配，以減緩抗性擴散。簡化的高劑量／避難所模型假設抗性罕見且為隱性、Bt能充分控制異型合子，且避難所的感受性個體會與抗性存活者交配；若這些假設、害蟲或性狀不同，結果也會不同。

避難所面積、位置和作物組成取決於目標害蟲、Bt性狀和當地規範。美國EPA現行要求依作物和性狀而異，例如5%、10%、20%或50%。避難所無法永久保證阻止抗性；仍須妥善設計、遵循規範並監測。([EPA現行要求](https://www.epa.gov/regulation-biotechnology-under-tsca-and-fifra/insect-resistance-management-bt-plant-incorporated)、[EPA文件](https://www.epa.gov/sites/default/files/2018-07/documents/position_paper_07132018.pdf))

### 7.1 美國：各機關依法律權限監管
1986年建立的聯邦協調架構，依產品用途及各機關的法定權限分配監管職責。USDA-APHIS依植物保護法管理可能危害植物健康的部分基因改造生物。FDA主要負責食品與飼料安全；其新品種諮詢屬自願性質，並沒有適用所有新品種的一般性FDA上市前核准。EPA依農藥法規監管植物內生保護物質（PIP），例如某些Bt蛋白。因此，將美國整套制度簡單稱為「產物導向」並不精確。

聯邦法院於2024年12月2日撤銷了USDA的2020年SECURE規則。APHIS於2025年恢復許可及相關程序。因此，不應把已撤銷的規則稱為現行法規，也不應說它概括豁免所有SDN-1作物。

### 7.2 歐盟：現行基改法規與2026年NGT規則
歐盟基改法規（包括指令2001/18/EC）也會考量生物的取得方式。歐盟法院於2018年裁定，較新的誘變技術所得生物通常適用基改法規；傳統上已使用且具有長期安全紀錄的技術則屬例外。

歐盟規則2026/1388於2026年7月16日生效，並將自2028年7月17日起適用。在此之前，範圍內透過定向誘變及順式基因技術取得的植物及其食品、飼料仍適用現行基改法規。新規則為某些NGT植物建立不同類別，並不表示所有SDN-1植物現在都已豁免。

### 7.3 日本：環境、食品與標示分開判斷
依日本《卡塔赫納法》，基因編輯生物是否受管制，部分取決於編輯後是否仍有在生物體外處理的核酸殘留。沒有此類殘留核酸的生物，被歸類為不屬於該法所稱活體改造生物的範圍。農業與環境主管機關會向開發者索取資料，審查後公開；這不代表法律要求所有基因編輯生物一律事前申報。

依日本現行食品衛生程序，開發者須在申報前與消費者廳事前諮詢；經判定須申報的產品必須在上市前申報。屬於重組DNA技術範圍的食品需要安全性審查。標示制度另行處理：被歸為不屬於重組DNA技術的基因編輯食品，不屬於強制基改標示範圍；業者額外提供資訊則屬自願。

法規可能變動，個別產品請查閱主管機關最新說明。來源：[APHIS與SECURE](https://www.aphis.usda.gov/biotechnology/court-vacatur-2020-biotechnology-regulations)、[FDA](https://www.fda.gov/food/food-new-plant-varieties/programs-food-new-plant-varieties)、[EPA](https://www.epa.gov/regulation-biotechnology-under-tsca-and-fifra/overview-plant-incorporated-protectants)、[歐盟執委會](https://food.ec.europa.eu/plants/new-genomic-techniques/legislation-plants_en)、[日本農林水產省](https://www.maff.go.jp/j/syouan/nouan/carta/tetuduki/nbt_tetuzuki.html)及[日本消費者廳](https://www.caa.go.jp/policies/policy/standards_evaluation/bio/genome_edited_food/), [CAA genome-editing food labeling](https://www.caa.go.jp/policies/policy/food_labeling/quality/genome/assets/food_labeling_cms201_240401_03.pdf)。

---

參考資料: [USDA-APHIS regulations](https://www.aphis.usda.gov/web/biotechnology/regulations).

## 第8章：消費者心理、標示與科學傳播

### 8.1 風險認知並非只由機率決定
人們也會考量後果嚴重性、能否自主選擇與控制、熟悉程度、對機構的信任，以及利益與負擔如何分配。風險認知研究描述這些因素，並不能證明有疑慮的人普遍不理性或帶有偏見。討論基改食品時，應把特定作物、性狀與用途的安全證據，和信任、倫理及農業政策問題區分開來。

### 8.2 帶有立場的措辭與「非基改」宣稱
「Frankenfood」等貶抑用語可能將複雜技術簡化成怪物或不自然的聯想。各方都不應無證據地揣測對方動機，或指控機構、企業行為不當。「非基改」宣稱表示產品符合特定標示或驗證標準及其涵蓋原料；單憑該宣稱，不能證明產品比可比較食品更安全。

### 8.3 日本的自願標示
日本自願基改標示規則於2023年4月1日修訂。對大豆、玉米及其加工食品，若將非故意混入控制在5%以下，可以標示已進行適當的區分生產流通管理。「非基改」宣稱還需要分流紀錄及科學查驗，以確認涵蓋的大豆或玉米未含基改作物。5%規則並非一體適用於其他所有作物。

### 8.4 帶著脈絡傳播科學
知識可能影響態度，但不會單獨決定態度；社會和制度脈絡也很重要。溝通應容許提問，並說明證據、限制、不確定性、效益與監管角色，不應假設單向提供資訊就能消除所有疑慮。「反彈效應」不是普遍法則：糾正實驗在一般條件下沒有發現人們更加依賴錯誤資訊；刻意引發對糾正內容的懷疑時，結果則不一致。

來源：[風險認知](https://doi.org/10.1126/science.3563507)、[風險與情感](https://doi.org/10.1111/j.0272-4332.2004.00433.x)、[知識與態度](https://doi.org/10.1177/0963662504042690)、[糾正實驗](https://pmc.ncbi.nlm.nih.gov/articles/PMC10317933/)及[日本基改標示規則](https://www.caa.go.jp/policies/policy/food_labeling/quality/genetically_modified/)。

---

## 第9章：氣候、糧食安全與作物研究

### 9.1 人口與糧食需求預測
聯合國預估2050年世界人口約為97億。FAO於2017年的預測估計，為滿足需求，2050年的食品、飼料和生質燃料產量需比2012年高約50%。數字會隨基準年份與衡量指標而變化，並非普遍適用的最低產量目標。

### 9.2 氣候對作物的影響
IPCC評估指出氣候變遷已影響作物生產，高溫、乾旱等極端事件會增加產量風險。影響取決於作物、地區、生育階段、水土條件與調適措施。單一溫度門檻無法描述所有作物開花期的熱害，也不應把鹽化導致固定比例灌溉土地無法耕作的說法一概推廣。

### 9.3 C4水稻：目標與研究階段
研究者正嘗試將與C4光合作用相關的生化途徑和葉片結構導入水稻等C3作物。C4 Rice計畫提出的增產與節水數據屬於目標或預測，並非完整C4水稻已普遍達成的成果。計畫已報告部分代謝與結構原型；穩定結合相關性狀並在田間驗證農藝效益仍是挑戰。

### 9.4 氮肥與生物固氮
氨生產約占全球終端能源消費的2%，也是礦物氮肥的基礎。氮管理不當也會影響氣候和水質。研究正探索將豆科植物—根瘤菌共生機制應用於穀物，以及使用固氮微生物；這些方式尚未讓穀物不再需要肥料。微生物產品的效果取決於作物、土壤、氣候、管理與試驗設計。

### 9.5 適應乾旱與鹽害
氣孔、根系和離子運輸等性狀正在育種與基因工程研究中探索。耐受性取決於環境和生育階段，也可能與產量或生長存在取捨。單一基因不會自動使作物「耐旱」或適合海水灌溉；仍須評估田間表現與環境影響。

來源：[聯合國人口預測](https://www.un.org/en/desa/world-population-reach-8-billion-15-november-2022)、[FAO](https://www.fao.org/3/i6583e/i6583e.pdf)、[IPCC](https://www.ipcc.ch/report/ar6/wg2/chapter/chapter-5/)、[C4水稻計畫目標](https://c4rice.com/project-goal/)、[計畫動態](https://c4rice.com/our-news/)及[IEA氨技術報告](https://www.iea.org/reports/ammonia-technology-roadmap/executive-summary)。

---

## 第10章：基因組編輯與分子農業研究

### 10.1 野生植物的從頭馴化
研究人員使用CRISPR編輯野生番茄中多個與馴化相關的基因座，嘗試加入栽培性狀，同時保留部分有用的野生特徵。2018年的兩項研究報告了果實大小、數量及植株形態等性狀的變化；在受測材料中，部分編輯後代也保留了抗病性或耐鹽性。這些結果證明了研究概念的可行性，並不代表一個世代內就培育出可與現代番茄相當的商業品種。產量、品質與穩定性仍須透過後續育種及田間試驗評估。

### 10.2 分子農業：在植物中生產蛋白質
分子農業利用植物或植物細胞生產藥用或食品蛋白質。這是一種可能的生產平台，但不一定比現有方法更快或更便宜。蛋白質純化、製造一致性、安全性與效能評估、法規核准及規模化仍是挑戰。

加拿大於2022年核准Covifenz，這是一種利用植物生產的類病毒顆粒製成的COVID-19疫苗；該核准於2023年3月依申請者要求撤銷。能在植物中生產與產品能否持續供應和使用，是兩個不同問題。植物生產的抗體和食品蛋白也需要針對個別產品進行評估。

來源：[野生番茄從頭馴化研究（Zsögön等，2018）](https://www.nature.com/articles/nbt.4272)、[野生番茄基因組編輯研究（Li等，2018）](https://www.nature.com/articles/nbt.4273)及[加拿大衛生部：Covifenz核准狀態](https://covid-vaccine.canada.ca/covifenz/product-details)。
---

## 結語：以科學理性護航人類與地球共生

植物生物技術提供了研究與開發某些性狀的方法，這些性狀可能難以透過其他育種方式達成。然而，最終性狀與效益取決於作物、目標性狀、環境及栽培條件。因此，應依個別產品特性與預定用途評估安全性和環境影響，並在導入後持續關注。糧食安全、氣候與永續發展問題需要結合植物育種、農業實務、公平取得及生態系保護等多種措施。
