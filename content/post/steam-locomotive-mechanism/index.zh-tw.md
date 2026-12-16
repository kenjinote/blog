---
title: "蒸汽機車的工作原理：將熱能轉化為運動的工業革命象徵"
description: "介紹蒸汽機車的鍋爐、汽缸、動輪和配汽機構如何協同運作。"
slug: steam-locomotive-mechanism
categories: ["technology", "history"]
tags: ["tech", "history", "steam-engine", "locomotive"]
date: 2026-10-01T21:47:14+09:00
image: eyecatch.jpg
---

蒸汽機車將燃料的化學能轉化為蒸汽的熱能與壓力，再透過活塞和連桿帶動車輪旋轉。本文簡要介紹常見的火管鍋爐與往復式蒸汽機；不同機車和時代的設計會有所差異。

## 1. 鍋爐中的熱交換：能量的誕生
燃料在火箱中燃燒，高溫氣體通過鍋爐煙管加熱周圍的水。裝有過熱器的機車會進一步加熱飽和蒸汽；並非所有機車都有過熱器。
```mermaid
graph TD
    A["煤和空氣"] -- "燃燒" --> B["火箱 (熱量)"]
    B -- "燃燒氣體" --> C["煙管"]
    C -- "熱交換" --> D["水變成蒸汽"]
    D -- "過熱" --> E["高壓過熱蒸汽"]
```

## 2. 汽缸和活塞：從壓力到往復運動
調節閥和配汽機構交替向汽缸兩側供汽，使活塞往復運動。排汽經排汽管和噴口進入煙箱，再由煙囪排出。蒸汽噴流降低煙箱壓力，使空氣通過爐排、火箱和鍋爐煙管，幫助燃燒。機車仍需補充燃料與水，因此整台機車並非完全「自給自足」。

## 3. 曲柄機構：從往復運動到旋轉運動
活塞桿和十字頭將運動傳給主連桿，再帶動動輪曲柄銷旋轉。聯動桿連接多個動輪。多缸機車通常錯開曲柄相位，以減少轉動不均和死點的影響。傳至鋼軌的牽引力也受車輪與鋼軌之間黏著力的限制。

## 4. 華爾夏特斯式配汽機構：控制蒸汽流動
華爾夏特斯式配汽機構（英國也稱 Heusinger 式）由回程曲柄、偏心桿和膨脹連桿等部件組成，用來控制進汽、排汽和截汽時機。司機可透過反向桿調整截汽並選擇前進或倒退。起步或重載時可採用較長的進汽時間，行駛中則可縮短；合適設定取決於機車和運行條件，不能保證固定效率。

## 延伸閱讀

- [Thermal Engineering Laboratory: The Walschaert System（蒸汽流動與配汽機構）](https://mech.sliet.ac.in/files/2025/03/Thermal-Engineering-Lab-PCME-211.pdf)
- [Locomotive Engine Running and Management: Draft Appliances（排汽蒸汽產生的引風）](https://www.catskillarchive.com/rrextra/chapt23.Html)
