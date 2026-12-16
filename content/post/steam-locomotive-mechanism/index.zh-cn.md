---
title: "蒸汽机车的工作原理：将热能转化为运动的工业革命象征"
description: "介绍蒸汽机车的锅炉、汽缸、动轮和配汽机构如何协同工作。"
slug: steam-locomotive-mechanism
categories: ["technology", "history"]
tags: ["tech", "history", "steam-engine", "locomotive"]
date: 2026-10-01T21:47:14+09:00
image: eyecatch.jpg
---

蒸汽机车把燃料的化学能转化为蒸汽的热量和压力，再通过活塞和连杆带动车轮旋转。本文简要介绍常见的火管锅炉和往复式蒸汽机；不同机车和时代的设计会有所不同。

## 1. 锅炉中的热交换：能量的诞生
燃料在火箱中燃烧，高温气体通过锅炉烟管加热周围的水。装有过热器的机车会进一步加热饱和蒸汽；并非所有机车都有过热器。
```mermaid
graph TD
    A["煤和空气"] -- "燃烧" --> B["火箱 (热量)"]
    B -- "燃烧气体" --> C["烟管"]
    C -- "热交换" --> D["水变成蒸汽"]
    D -- "过热" --> E["高压过热蒸汽"]
```

## 2. 汽缸和活塞：从压力到往复运动
调节阀和配汽机构交替向汽缸两侧供汽，使活塞往复运动。排汽经排汽管和喷口进入烟箱，再由烟囱排出。蒸汽喷流降低烟箱压力，使空气通过炉排、火箱和锅炉烟管，帮助燃烧。机车仍需补充燃料和水，因此整台机车并非完全“自给自足”。

## 3. 曲柄机构：从往复运动到旋转运动
活塞杆和十字头把运动传给主连杆，再带动动轮曲柄销旋转。联动杆连接多个动轮。多缸机车通常错开曲柄相位，以减小转动不均和死点的影响。传到钢轨上的牵引力还受车轮与钢轨之间黏着力的限制。

## 4. 华尔夏特斯式配汽机构：控制蒸汽流动
华尔夏特斯式配汽机构（英国也称 Heusinger 式）由回程曲柄、偏心杆和膨胀连杆等部件组成，用于控制进汽、排汽和截汽时刻。司机可通过反向杆调节截汽并选择前进或倒退。起步或重载时可采用较长的进汽时间，行驶中则可缩短；具体设置取决于机车和运行条件，不能保证固定效率。

## 延伸阅读

- [Thermal Engineering Laboratory: The Walschaert System（蒸汽流动与配汽机构）](https://mech.sliet.ac.in/files/2025/03/Thermal-Engineering-Lab-PCME-211.pdf)
- [Locomotive Engine Running and Management: Draft Appliances（排汽蒸汽产生的引风）](https://www.catskillarchive.com/rrextra/chapt23.Html)
