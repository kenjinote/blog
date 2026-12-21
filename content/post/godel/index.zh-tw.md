---
title: "庫爾特·哥德爾：不完備性定理與天才數學家的軌跡"
description: "詳細解讀20世紀最偉大的邏輯學家庫爾特·哥德爾的一生，以及震撼數學基礎的不完備性定理。"
slug: "godel"
date: "2026-09-20T20:20:00+09:00"
image: "eyecatch.jpg"
categories: ["mathematics", "biography"]
tags: ["庫爾特·哥德爾", "不完備性定理", "數學", "邏輯學", "歷史"]
---

# 1. 引言：哥德爾的生平與研究

[庫爾特·哥德爾](https://kenji.blog/zh-tw/p/godel/)是20世紀重要的邏輯學家之一。他在1931年發表的**[哥德爾不完備性定理](/zh-tw/p/godels-incompleteness-theorems/)**，揭示了能夠表達算術的形式系統在可證明內容上的重要限制，對數理邏輯和數學基礎研究產生深遠影響。這並不表示數學或科學中的真理因此失效。

哥德爾的研究也涉及哲學、計算機科學和宇宙學。本文介紹他的生平與數學研究、他與阿爾伯特·愛因斯坦的交往，以及他晚年的一些經歷。

# 2. 數學基礎問題與希爾伯特計畫

要理解哥德爾工作的背景，需要了解當時有關數學基礎的討論。19世紀末，[喬治·康托爾](https://kenji.blog/zh-tw/p/cantor/)創立的無窮集合論為數學帶來新的觀點和有力工具。但人們也發現，一些不受限制的集合構造會導致矛盾，例如[羅素悖論](/zh-tw/p/russells-paradox/)。

這說明不受限制地構造集合會帶來問題，並不表示整個數學基礎都只依賴直覺。羅素後來在1908年的型別論論文中，將這個悖論列為型別論試圖解決的矛盾之一：[Mathematical Logic as Based on the Theory of Types](https://www.jstor.org/stable/2369948)。

大衛·[希爾伯特](https://kenji.blog/zh-tw/p/hilbert/)提出將數學形式化，並以有限方法證明形式系統一致性的計畫。完備性和可判定性也是基礎研究中的核心問題。因此，把希爾伯特計畫簡單概括為「從一個系統的公理證明所有真命題」並不準確。

# 3. 早年生活與維也納學派的哲學

[庫爾特·哥德爾](https://kenji.blog/zh-tw/p/godel/)於1906年4月28日出生在布爾諾（德語舊稱 Brünn，今屬捷克共和國），當時該地屬於奧匈帝國的摩拉維亞。童年時他因好奇心強而被稱為「為什麼先生（Herr Warum）」。他六歲時從風濕熱中康復；八歲讀過一本醫學書後，認定自己的心臟虛弱，對健康的擔憂伴隨了他一生。

1924年，哥德爾懷著學習物理的打算進入維也納大學。聽過數論學者菲利普·富特文格勒的課程後，他轉向數學。作為學生，他參加了後來發展為維也納學派的團體會議，並於1926年正式加入。該學派由哲學家莫里茨·石里克主持，魯道夫·卡爾納普等人也參與其中。

維也納學派討論語言、意義、邏輯關係和數學基礎，並參與了邏輯實證主義的形成。哥德爾不贊同學派的反形而上學立場，後來支持數學柏拉圖主義：數學對象客觀存在，數學家是發現它們，而非創造它們。

各資料對入學年份的記載不同：IAS在2006年的介紹寫作1923年，維也納大學和《史丹佛哲學百科全書》則記為1924年。本文採用後兩者。

資料來源: [IAS人物介紹](https://www.ias.edu/kurt-g%C3%B6del-life-work-and-legacy), [維也納大學人物介紹](https://geschichte.univie.ac.at/en/persons/kurt-godel), [維也納學派展覽](https://online-ausstellungen.wienbibliothek.at/wiener-kreis/en/biografien/kurt-goedel-2/), [《史丹佛哲學百科全書》](https://plato.stanford.edu/entries/goedel/).

# 4. 一階謂詞邏輯的完備性定理

哥德爾在1929年的博士論文中證明了一階邏輯完備性定理。他於1930年以 Die Vollständigkeit der Axiome des logischen Funktionenkalküls 為題發表了這項結果。一階邏輯中的量詞約束個體變項，而不對謂詞變項進行量化。

哥德爾證明一階邏輯中每個邏輯有效公式都有有限的形式證明。這是邏輯本身的語義完備性，而不是算術理論的完備性。1931年的不完備性定理針對能表達足夠算術、並符合相關一致性與有效公理化條件的形式理論。這些理論的不完備性與一階邏輯的語義完備性並不矛盾。

資料來源: Gödel, [Die Vollständigkeit der Axiome des logischen Funktionenkalküls (1930)](https://link.springer.com/article/10.1007/BF01696781); Gödel, [Über formal unentscheidbare Sätze der Principia Mathematica und verwandter Systeme I (1931)](https://link.springer.com/article/10.1007/BF01700692); [SEP: Gödel, The Completeness Theorem](https://plato.stanford.edu/entries/goedel/#2.1); [SEP: Gödel Incompleteness Theorems](https://plato.stanford.edu/entries/goedel-incompleteness/).

# 5. [第一不完備性定理](https://kenji.blog/zh-tw/p/godels-incompleteness-theorems/)的衝擊與哥德爾數

1931年，哥德爾發表了〈論《數學原理》及相關系統中的形式不可判定命題〉。該論文證明了第一不完備性定理。

包含羅瑟改進的現代表述指出：任何包含足夠算術、可有效公理化且一致的形式理論，都有一個該理論既不能證明也不能反駁的句子。哥德爾在1931年的論證中假設了ω-一致性，以證明他構造的哥德爾句子的獨立性。1936年，羅瑟透過構造另一個句子證明，只需一致性也能得到獨立性。詳情參見[史丹佛哲學百科全書](https://plato.stanford.edu/entries/goedel-incompleteness/)。

構造哥德爾句子 $G_T$ 時使用的形式化關係常簡寫為：

$$ G_T \iff \neg \text{Prov}_T( \lceil G_T \rceil ) $$

其中，$\text{Prov}_T$ 是理論 $T$ 中可證明性的算術化述詞，$\lceil G_T \rceil$ 是 $G_T$ 的哥德爾數。該式是算術化構造的簡寫。更準確地說，對角線引理給出一個句子，其與可證明性述詞的關係可以在理論內部形式化。

```mermaid
flowchart TD
    A["包含足夠算術的理論 T（ω-一致）"] -->|"透過對角化構造"| B["哥德爾句 G_T"]
    B -->|"在1931年證明的假設下"| C["G_T及其否定都無法在T中證明"]
    C -->|"1936年羅瑟的改進"| D["另一個獨立句子只需一致性"]
```

哥德爾數化把符號、公式和證明編碼為自然數。哥德爾在編碼中使用了質因數分解，因此可將可證明性等元數學關係視為自然數的算術性質來處理。

資料來源：Gödel, [Über formal unentscheidbare Sätze der Principia Mathematica und verwandter Systeme I (1931)](https://link.springer.com/article/10.1007/BF01700692); Rosser, [Extensions of Some Theorems of Gödel and Church (1936)](https://doi.org/10.2307/2269028); [史丹佛哲學百科全書：Gödel’s Incompleteness Theorems](https://plato.stanford.edu/entries/goedel-incompleteness/).

# 6. [第二不完備性定理](https://kenji.blog/zh-tw/p/godels-incompleteness-theorems/)與希爾伯特之夢的終結

第二不完備性定理指出：包含足夠算術的一致形式化理論 $F$，不能證明表達其自身一致性的標準句子 $\mathrm{Con}(F)$，前提是算術化的可證明性述詞滿足該定理所需的推導條件。

$$ F \nvdash \mathrm{Con}(F) $$

這是元理論陳述，意思是「$F$ 不能證明 $\mathrm{Con}(F)$」。結論取決於可證明性述詞與一致性句子的形式化方式，因此必須滿足相應的推導條件。只說「若理論證明自身一致性，它就會矛盾」會遺漏這些條件。

這對希爾伯特的算術一致性計畫構成重要限制，但並不排除在更強的外部理論中證明 $F$ 的一致性。

資料來源：[史丹佛哲學百科全書：Gödel’s Incompleteness Theorems，第3.2節](https://plato.stanford.edu/entries/goedel-incompleteness/#3.2)。

# 7. 對[連續統假設](https://kenji.blog/zh-tw/p/continuum-hypothesis/)與可構成集 (L) 的貢獻

**不完備性定理**之後，哥德爾繼續研究集合論。連續統假設（CH）是希爾伯特第一問題，主張可數無窮的基數 $\aleph_0$ 與實數集的基數 $2^{\aleph_0}$ 之間不存在其他基數。這等價於 $2^{\aleph_0}=\aleph_1$。

可構成宇宙 $L$ 按序數階段逐步構造：後繼階段收集可在前一階段上定義的子集，極限階段則取此前各階段的聯集。

哥德爾利用可構成宇宙 $L$ 證明：如果 ZF 一致，那麼加入選擇公理（AC）和廣義連續統假設（GCH）後得到的體系也一致。這是相對一致性結果，並沒有證明 CH 本身。

1963年，保羅·科恩用力迫法證明：如果 ZFC 一致，那麼加入 CH 的否定後得到的體系也一致。結合哥德爾和科恩的結果，在假設 ZFC 一致的前提下，CH 獨立於 ZFC。

第一手資料: Gödel (1938), [The Consistency of the Axiom of Choice and of the Generalized Continuum-Hypothesis](https://pmc.ncbi.nlm.nih.gov/articles/PMC1077160/); Gödel (1940), [The Consistency of the Continuum Hypothesis](https://press.princeton.edu/books/paperback/9780691079271/consistency-of-the-continuum-hypothesis); Cohen (1963), [The Independence of the Continuum Hypothesis](https://pmc.ncbi.nlm.nih.gov/articles/PMC221287/).

# 8. 流亡美國與愛因斯坦的友誼

1938年德奧合併後，納粹德國併吞了奧地利。由於擔心遭到徵召，哥德爾申請了美國簽證。他和妻子阿黛爾於1939年底啟程，搭乘西伯利亞鐵路並轉乘船隻，於1940年3月4日抵達舊金山。兩人定居普林斯頓，哥德爾則繼續在高等研究院（IAS）工作。

在普林斯頓，哥德爾與阿爾伯特・愛因斯坦成為好友。兩人經常一起步行往返研究院，並以德語討論相對論與哲學。那句常被歸於愛因斯坦、說他前往研究院的唯一理由是能和哥德爾一起步行回家的名言，在此沒有可靠的一手資料支持，因此不予引用。

資料來源：[高等研究院傳記](https://www.ias.edu/kurt-g%C3%B6del-life-work-and-legacy)；[史丹佛哲學百科全書](https://plato.stanford.edu/entries/goedel/)。

# 9. 哥德爾度規：旋轉宇宙與閉合類時曲線

哥德爾與愛因斯坦都在高等研究院任職期間，哥德爾開始研究廣義相對論。1949年，他的論文“An Example of a New Type of Cosmological Solutions of Einstein’s Field Equations of Gravitation”發表於紀念愛因斯坦70歲生日的《Reviews of Modern Physics》特刊，提出了一個描述旋轉宇宙的精確解。

哥德爾受到與愛因斯坦交往的啟發，深入研究廣義相對論。1949年，在愛因斯坦70歲生日之際，哥德爾將愛因斯坦場方程的一個精確解作為禮物送給他；這個解後來稱為「哥德爾度規」或「哥德爾宇宙」。該模型具有整體旋轉和負宇宙學常數，並包含閉合類時曲線。在這個特定解中，類時路徑可以返回自身的過去；這不表示能在現實宇宙中實施時間旅行。

哥德爾把這個解連結到關於時間客觀流逝的哲學討論。但閉合類時曲線本身不能證明時間只是主觀幻覺；這屬於哲學詮釋，而非該解單獨推出的物理結論。

```mermaid
flowchart LR
    A["愛因斯坦場方程"] -->|"建構包含旋轉的解"| B["哥德爾旋轉宇宙解"]
    B -->|"該解所定義的時空"| C["存在閉合類時曲線"]
    C -->|"在此解的時空中"| D["類時路徑可能返回較早的事件"]
    D -->|"結論的適用範圍"| E["僅憑此解不能證明我們的宇宙存在此現象，也不能證明時間旅行可實現"]
```

資料來源: Gödel, [An Example of a New Type of Cosmological Solutions of Einstein’s Field Equations of Gravitation (1949)](https://journals.aps.org/rmp/abstract/10.1103/RevModPhys.21.447); Ellis and Hájek, [Contributions of K. Gödel to Relativity and Cosmology](https://doi.org/10.1017/9781316716939.004).

# 10. 哲學與上帝存在的本體論證明

哥德爾捍衛數學柏拉圖主義，認為數學真理具有客觀性，不依賴人的定義或建構。

他借鑑與安瑟倫、萊布尼茲等人相關的論證，運用關於「正屬性」的公理，在高階模態邏輯中形式化了一種本體論論證。其形式結論是：在所採用的前提與模態原則下，符合「類神者」定義的存在者必然存在。

這個結論取決於所用的公理與模態假設。可能性前提以及「正屬性」的定義是否可接受，是與形式推導不同的問題。哥德爾本人沒有發表這套論證；約1970年的手稿和丹娜・史考特整理的另一個版本後來受到研究並出版。

一項2025年的形式化研究指出，1970年手稿中呈現的哥德爾公理與定義依原樣形式化時會產生矛盾；該研究將修訂後的體系與史考特的另一版本分別討論。

資料來源：[哥德爾與史考特論證版本研究（2025）](https://link.springer.com/article/10.1007/s00605-025-02078-x)；[史丹佛哲學百科全書](https://plato.stanford.edu/entries/ontological-arguments/#Gode)。

# 11. 對[圖靈](/zh-tw/p/turing/)與計算機科學的遺產

哥德爾不完備定理是計算理論發展史上的重要背景之一。不過，圖靈並非直接套用哥德爾邏輯來發明圖靈機。他提出了自己的計算模型，並在1936年的論文中證明，判定問題不存在通用解法。圖靈明確區分了這項結果與哥德爾關於形式系統中獨立命題的結果。大致同時，阿隆佐・邱奇也借助λ演算得到相關的不可判定性結果。另見[停機問題](/zh-tw/p/halting-problem/)與[λ演算](/zh-tw/p/lambda-calculus-functional-programming/)。

羅傑・彭羅斯後來提出將不完備性與人類思考是否可計算連結起來的論證。其前提存在爭議，包括被建模形式系統的無矛盾性，以及人類能否辨認其哥德爾命題為真的假設。僅憑不完備定理，不能證明人類思考不可計算，也不能據此為人工智慧能力設定某個具體上限。

資料來源：[圖靈（1936），*On Computable Numbers*](https://www.cs.virginia.edu/~robins/Turing_Paper_1936.pdf)、[邱奇（1936），*An Unsolvable Problem of Elementary Number Theory*](https://ics.uci.edu/~lopes/teaching/inf212W12/readings/church.pdf)及[史丹佛哲學百科全書](https://plato.stanford.edu/entries/goedel-incompleteness/)。

# 12. 晚年與逝世

十二指腸潰瘍造成嚴重出血後，哥德爾一直嚴格控制飲食，體重明顯下降。晚年他深信有人要毒害自己，因此妻子阿黛爾會先試吃他的食物。阿黛爾住院後，哥德爾拒絕進食，[MacTutor傳記](https://mathshistory.st-andrews.ac.uk/Biographies/Godel/)對此有所記述。[高等研究院（Institute for Advanced Study）的傳記](https://www.ias.edu/kurt-g%C3%B6del-life-work-and-legacy)指出，他的消化系統疾病，尤其是拒絕進食，最終導致他的死亡，並記載他於1978年1月14日在普林斯頓去世。另據[《史丹佛哲學百科全書》](https://plato.stanford.edu/entries/goedel/)，死亡證明記載的死因是「因人格障礙導致的飢餓與衰竭」。這裡轉述的是死亡證明上的記載，並將其與事件的傳記敘述區分開來。

# 13. 結論：永恆的真理探索者

哥德爾的研究闡明了能表達足夠算術的形式系統在可證明內容上的限制，並對邏輯學與數學基礎產生長遠影響。他的完備性定理、集合論中的相對一致性結果、廣義相對論研究，以及對數學哲學的貢獻，至今仍在不同領域受到討論。

理解這些成果時，必須將各定理的前提與由此延伸的哲學詮釋區分開來。哥德爾的工作仍是思考數學證明之力量與限制的重要起點。
