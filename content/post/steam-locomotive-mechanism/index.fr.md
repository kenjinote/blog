---
title: "Comment fonctionnent les locomotives à vapeur : Symbole de la révolution industrielle"
description: "Comment la chaudière, les cylindres, les roues motrices et la distribution d’une locomotive à vapeur fonctionnent ensemble."
slug: steam-locomotive-mechanism
categories: ["technology", "history"]
tags: ["tech", "history", "steam-engine", "locomotive"]
date: 2026-10-01T21:47:14+09:00
image: eyecatch.jpg
---

Une locomotive à vapeur transforme l’énergie chimique du combustible en chaleur et en pression de vapeur, puis utilise pistons et bielles pour faire tourner les roues. Cet article résume une chaudière à tubes de fumée et une machine alternative typiques ; la conception varie selon les locomotives et les époques.

## 1. Échange de chaleur dans la chaudière : La naissance de l'énergie
Le combustible brûle dans le foyer et les gaz chauds traversent les tubes de la chaudière pour chauffer l’eau. Sur les locomotives équipées d’un surchauffeur, la vapeur saturée est chauffée davantage ; toutes n’en ont pas.
```mermaid
graph TD
    A["Charbon et Air"] -- "Combustion" --> B["Foyer (Chaleur)"]
    B -- "Gaz de combustion" --> C["Tubes à fumée"]
    C -- "Échange de chaleur" --> D["De l'eau à la vapeur"]
    D -- "Surchauffe" --> E["Vapeur surchauffée à haute pression"]
```

## 2. Cylindre et piston : De la pression au mouvement alternatif
Le régulateur et la distribution envoient la vapeur alternativement de chaque côté du cylindre. La vapeur d’échappement passe par le tuyau et la tuyère jusqu’à la boîte à fumée et la cheminée. Ce jet y abaisse la pression et aspire l’air à travers la grille, le foyer et les tubes, ce qui favorise la combustion. La locomotive doit toujours être alimentée en combustible et en eau : elle n’est pas un système entièrement « autonome ».

## 3. Mécanisme de manivelle : Du mouvement alternatif au mouvement rotatif
La tige de piston et la crosse transmettent le mouvement à la bielle motrice, qui fait tourner le maneton d’une roue motrice. Les bielles d’accouplement relient plusieurs roues. Sur les locomotives à plusieurs cylindres, les manivelles sont souvent décalées pour réduire les irrégularités et l’effet des points morts. L’effort de traction est aussi limité par l’adhérence entre roue et rail.

## 4. Distribution Walschaerts : contrôler le flux de vapeur
La distribution Walschaerts (aussi appelée Heusinger en Grande-Bretagne) associe notamment contre-maneton, bielle d’excentrique et secteur d’expansion pour régler admission, échappement et coupure de la vapeur. L’inverseur permet de régler la coupure et le sens de marche. Une coupure plus longue peut être utilisée au démarrage ou sous forte charge, une plus courte en marche ; le réglage dépend de la locomotive et des conditions et ne garantit pas un rendement précis.

## Pour aller plus loin

- [Thermal Engineering Laboratory: The Walschaert System (vapeur et distribution)](https://mech.sliet.ac.in/files/2025/03/Thermal-Engineering-Lab-PCME-211.pdf)
- [Locomotive Engine Running and Management: Draft Appliances (tirage par vapeur d’échappement)](https://www.catskillarchive.com/rrextra/chapt23.Html)
