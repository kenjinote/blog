---
title: "Como funcionam as locomotivas a vapor: Símbolo da Revolução Industrial"
description: "Como a caldeira, os cilindros, as rodas motrizes e a distribuição trabalham em conjunto numa locomotiva a vapor."
slug: steam-locomotive-mechanism
categories: ["technology", "history"]
tags: ["tech", "history", "steam-engine", "locomotive"]
date: 2026-10-01T21:47:14+09:00
image: eyecatch.jpg
---

Uma locomotiva a vapor transforma a energia química do combustível em calor e pressão do vapor e usa pistões e bielas para girar as rodas. Este artigo resume uma caldeira flamotubular e uma máquina alternativa típicas; o projeto varia conforme a locomotiva e a época.

## 1. Troca de calor na caldeira: O nascimento da energia
O combustível queima na fornalha e os gases quentes passam pelos tubos da caldeira, aquecendo a água. Nas locomotivas com superaquecedor, o vapor saturado é aquecido novamente; nem todas têm superaquecedor.
```mermaid
graph TD
    A["Carvão e Ar"] -- "Combustão" --> B["Fornalha (Calor)"]
    B -- "Gases de Combustão" --> C["Tubos de Fogo"]
    C -- "Troca de Calor" --> D["Água para Vapor"]
    D -- "Superaquecimento" --> E["Vapor Superaquecido de Alta Pressão"]
```

## 2. Cilindro e pistão: Da pressão ao movimento alternativo
O regulador e a distribuição admitem vapor alternadamente em cada lado do cilindro. O vapor de escape passa pelo tubo e pelo bocal de exaustão até a caixa de fumaça e a chaminé. Esse jato reduz a pressão ali e puxa ar pela grelha, fornalha e tubos, ajudando a combustão. A locomotiva ainda precisa de combustível e água, portanto não é um sistema totalmente autossuficiente.

## 3. Mecanismo de manivela: Do movimento alternativo ao rotativo
A haste do pistão e a cruzeta transmitem o movimento à biela motriz, que gira o pino de manivela de uma roda motriz. Bielas de acoplamento ligam várias rodas. Em locomotivas de vários cilindros, as manivelas costumam ter fases deslocadas para reduzir irregularidades e pontos mortos. A força de tração também é limitada pela aderência entre roda e trilho.

## 4. Distribuição Walschaerts: controle do fluxo de vapor
A distribuição Walschaerts (também chamada Heusinger na Grã-Bretanha) combina contramanivela, biela excêntrica e setor de expansão para controlar admissão, escape e corte do vapor. A alavanca de reversão ajusta o corte e o sentido da marcha. Pode-se usar corte mais longo na partida ou sob carga pesada e mais curto durante a marcha; o ajuste depende da locomotiva e das condições, sem garantir eficiência específica.

## Para saber mais

- [Thermal Engineering Laboratory: The Walschaert System (fluxo de vapor e distribuição)](https://mech.sliet.ac.in/files/2025/03/Thermal-Engineering-Lab-PCME-211.pdf)
- [Locomotive Engine Running and Management: Draft Appliances (tiragem pelo vapor de escape)](https://www.catskillarchive.com/rrextra/chapt23.Html)
