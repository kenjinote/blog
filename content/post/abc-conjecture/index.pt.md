---
title: "A Conjectura ABC e a IUT: uma prova reivindicada e um debate em aberto"
date: "2026-09-14T13:00:00+09:00"
lastmod: 2026-12-28
slug: "abc-conjecture"
image: "eyecatch.jpg"
categories: ["mathematics", "science"]
tags: ["ABC Conjecture", "Number Theory", "IUT Theory", "Shinichi Mochizuki"]
draft: false
description: "Uma introdução à conjectura ABC, à prova que Shinichi Mochizuki afirma obter com a IUT, à publicação na PRIMS e ao debate matemático ainda sem resolução."
---

## O que afirma a conjectura ABC

Sejam $a,b,c$ inteiros positivos coprimos dois a dois e tais que $a+b=c$. O **radical** de um inteiro positivo $n$ é o produto de seus divisores primos distintos:

$$\operatorname{rad}(n)=\prod_{p\mid n}p$$

Por exemplo, $\operatorname{rad}(2^3\cdot3^2)=6$. O radical ignora os expoentes dos fatores primos e, por isso, pode ser muito menor do que o próprio inteiro.

A conjectura ABC afirma que, para todo $\varepsilon>0$, existe uma constante $K_\varepsilon$ tal que todo triplo desse tipo satisfaz

$$c\le K_\varepsilon\operatorname{rad}(abc)^{1+\varepsilon}$$

A constante pode depender de $\varepsilon$. Joseph Oesterlé e David Masser formularam a conjectura em 1985. Ela expressa uma forte restrição entre a adição e a fatoração em primos; não é a regra simples de que fatores primos pequenos de $a$ e $b$ necessariamente forcem um fator primo grande em $c$.

## A prova reivindicada por Mochizuki via IUT

Em 2012, Shinichi Mochizuki, da Universidade de Kyoto, publicou trabalhos que apresentam a teoria de Teichmüller interuniversal (IUT) como um novo arcabouço para problemas de geometria diofantina, incluindo a conjectura ABC. A IUT é uma teoria muito técnica sobre objetos aritméticos, como curvas elípticas sobre corpos de números, e reúne ideias relacionadas à teoria de Teichmüller, à teoria de Hodge–Arakelov e à geometria anabeliana. Conceitos como teatros de Hodge e a rede log-teta são usados para comparar dados aritméticos entre estruturas. Resumi-la como “separar a adição e a multiplicação em universos distintos” seria enganoso.

Mochizuki afirma que a conjectura ABC decorre da IUT. Os quatro artigos passaram por um longo processo de avaliação e foram publicados em uma edição especial de 2021 de *Publications of the Research Institute for Mathematical Sciences* (PRIMS). A publicação é um fato importante, mas não estabelece por si só consenso matemático nem encerra a controvérsia.

## O que continua em disputa

Em um relatório de 2018, Peter Scholze e Jakob Stix argumentaram que existe uma lacuna em uma etapa central — a passagem do Teorema 3.11 ao Corolário 3.12 de IUT III, usada no caminho até a desigualdade ABC. Mochizuki rejeita a crítica por considerá-la baseada em uma interpretação equivocada da teoria e voltou a expor sua posição em um relatório de outubro de 2025. Este trecho resume as posições declaradas pelos autores; não verifica de forma independente a prova da IUT.

A controvérsia sobre IUT diz respeito à alegação de prova de Mochizuki e às objeções de Scholze e Stix. A formalização de ABC publicada em dezembro de 2026 é um desenvolvimento separado; a seção seguinte esclarece o alcance das verificações e sua relação com os arquivos originais.

## Um novo anúncio em dezembro de 2026

Os 41 arquivos Lean publicados em 7 de dezembro continham apenas enunciados de teoremas; as provas foram substituídas por `sorry`. Mais tarde, Luke Sernau publicou uma versão legível em Lean que inclui provas. Michael Rubinstein, da University of Waterloo, relata ter compilado e verificado independentemente as provas dos enunciados 1–6, incluindo abc sobre os racionais e corpos numéricos, com Lean e seis kernels. Os enunciados da versão de Sernau são semelhantes, mas nem sempre idênticos aos arquivos de 7 de dezembro, e nenhum teorema Lean conecta as duas versões. A verificação formal confere a prova em relação ao enunciado e às definições codificadas; definições escritas manualmente ainda precisam ser comparadas com as conjecturas clássicas pretendidas. É um avanço formal importante, cujo escopo e relação com as formulações padrão devem ser explicitados. [Versão de Sernau](https://github.com/lsernau/abc-lean) · [Relato de Rubinstein](https://math.uwaterloo.ca/~mrubinst/alpoge_41_statements/)

O repositório público fixa o Lean 4.36.0. O commit mais recente listado compila nessa versão, mas consta como falha no Lean 4.37.1 e no 4.38.0-rc2. Esse é um estado de compatibilidade da ferramenta, não uma evidência de que a prova seja matematicamente falsa ([estado do build](https://reservoir.lean-lang.org/@lsernau/Arithmetic)).

## Relação com o Último Teorema de Fermat

Se for verdadeira, a conjectura ABC implica o Último Teorema de Fermat: não há soluções inteiras positivas para $x^n+y^n=z^n$ quando $n\ge3$. Trata-se de uma consequência condicional, não de afirmar que o teorema de Fermat continua sem prova; Andrew Wiles e outros já o demonstraram.

Suponha que existisse uma solução $x,y,z$ coprima dois a dois. Para todo inteiro positivo $k$, $(x^{nk},y^{nk},z^{nk})$ também seria um trio de inteiros positivos, coprimos dois a dois, que satisfaz a mesma equação de soma. Seu radical permaneceria constante, $\operatorname{rad}(x^{nk}y^{nk}z^{nk})=\operatorname{rad}(xyz)$, enquanto $z^{nk}$ cresceria sem limite. Assim, haveria infinitos triplos que violariam a cota ABC para qualquer $\varepsilon>0$ fixo, uma contradição.

[Arquivo de enunciados Lean (Levent Alpöge)](https://alpo.ge/statements_only.tar.gz); [Análise independente (Michael O. Rubinstein, Universidade de Waterloo)](https://www.math.uwaterloo.ca/~mrubinst/alpoge_41_statements/)

## Referências

- [Formulação padrão de ABC (Jordan S. Ellenberg)](https://arxiv.org/abs/math/9909098)
- [Edição especial da PRIMS sobre IUT, 2021](https://ems.press/journals/prims/issues/1507)
- [Relatório de Scholze e Stix (2018)](https://www.math.uni-bonn.de/people/scholze/WhyABCisStillaConjecture.pdf)
- [Relatório de IUT de Mochizuki (outubro de 2025)](https://www.kurims.kyoto-u.ac.jp/~motizuki/IUT-report-2025-10.pdf)
- [Panorama da IUT (Mochizuki, 2012)](https://www.kurims.kyoto-u.ac.jp/~motizuki/Panoramic%20Overview%20of%20Inter-universal%20Teichmuller%20Theory.pdf)

Esta é uma breve introdução à conjectura e à controvérsia pública; não reconstrói nem avalia a prova da IUT.
