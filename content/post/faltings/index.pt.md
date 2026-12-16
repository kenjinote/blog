---
title: "Gerd Faltings e a Conjectura de Mordell"
description: "Uma visão geral da trajetória de Faltings, de sua demonstração da Conjectura de Mordell e de suas contribuições à geometria aritmética e à teoria de Hodge p-ádica."
slug: "faltings"
date: "2026-09-20T20:40:00+09:00"
image: "eyecatch-v2.png"
categories: ["mathematics", "biography"]
tags:
  - "Gerd Faltings"
  - "Teoria dos Números"
  - "Conjectura de Mordell"
  - "Medalha Fields"
  - "Geometria Algébrica"
  - "Teoria de Hodge p-ádica"
---

## 1. Introdução

Gerd Faltings é um dos principais matemáticos da geometria aritmética. Sua demonstração da Conjectura de Mordell, em 1983, é hoje conhecida como Teorema de Faltings. Este artigo apresenta sua trajetória, as ideias centrais da demonstração e suas contribuições à geometria de Arakelov e à teoria de Hodge p-ádica.

## 2. Início de Vida e Carreira

Faltings nasceu em 1954, em Gelsenkirchen, na Alemanha. Estudou matemática na Universidade de Münster a partir de 1972 e, após uma interrupção para cumprir o serviço militar obrigatório, obteve em 1978 o doutorado em álgebra comutativa sob orientação de Hans-Joachim Nastold. Depois, passou um ano como pesquisador em Harvard, voltou a Münster e concluiu a habilitação em 1981. Em 1982, tornou-se professor titular da Universidade de Wuppertal. Consulte a [biografia oficial do Prêmio Abel](https://abelprize.no/biography/2026-abel-prize-recipient-biography-gerd-faltings).

## 3. Demonstração da Conjectura de Mordell

Em 1983, Faltings demonstrou a Conjectura de Mordell: uma curva algébrica lisa e projetiva de gênero pelo menos 2 sobre um corpo de números possui apenas um número finito de pontos racionais.

O enunciado da conjectura é o seguinte:

> Uma curva algébrica lisa e projetiva sobre um corpo de números $K$ e de gênero $g \ge 2$ tem apenas um número finito de pontos racionais sobre $K$.

O problema tornou-se central na geometria aritmética por relacionar a geometria de uma curva à aritmética de seus pontos racionais. Permaneceu em aberto por 61 anos, até ser demonstrado por Faltings em 1983.

A demonstração de Faltings baseou-se em ferramentas da geometria algébrica, como a teoria dos esquemas e a cohomologia étale, associadas a Grothendieck e a outros matemáticos. Também utilizou a geometria de Arakelov, desenvolvida anteriormente por Suren Arakelov.

O artigo de Faltings de 1983 demonstra vários resultados de finitude para variedades abelianas, entre eles o teorema dos homomorfismos de Tate. O caminho até a Conjectura de Mordell utiliza o teorema de finitude de Shafarevich e a redução de Parshin. [artigo original de 1983](https://link.springer.com/article/10.1007/BF01388432)
```mermaid
graph TD
    A["Artigo de 1983"] --> B["Finitude de Shafarevich (variedades abelianas)"]
    A --> D["Teorema dos homomorfismos de Tate"]
    B --> C["Finitude das curvas (Torelli)"]
    C -->|"Redução de Parshin"| E["Conjectura de Mordell"]
    F["Geometria de Arakelov"] --> B
```

Em notação matemática, se $C$ é uma curva projetiva lisa sobre um corpo de números $K$ e $g(C) \ge 2$, então $C(K)$ é finito.
$$ |C(K)| < \infty \quad \text{para } g(C) \ge 2 $$

Faltings recebeu a Medalha Fields no Congresso Internacional de Matemáticos realizado em Berkeley em 1986.

Em 2026, a Academia Norueguesa de Ciências e Letras concedeu a Faltings o Prêmio Abel por introduzir ferramentas poderosas na geometria aritmética e resolver as antigas conjecturas diofantinas de Mordell e Lang. Consulte o [anúncio oficial do Prêmio Abel](https://abelprize.no/article/2026/gerd-faltings-awarded-2026-abel-prize).

## 4. Geometria de Arakelov e Altura de Faltings

A geometria de Arakelov, introduzida por Suren Arakelov na década de 1970, incorpora dados analíticos dos lugares infinitos à geometria sobre o anel dos inteiros de um corpo numérico. Isso permite aplicar a teoria da interseção a objetos aritméticos.

Faltings aplicou essa geometria às variedades abelianas e usou, em argumentos de finitude, o invariante aritmético hoje chamado altura de Faltings. Resultados relacionados aparecem em seu [artigo original de 1983](https://link.springer.com/article/10.1007/BF01388432).

## 5. Contribuições para a teoria de Hodge p-ádica

Com base nos trabalhos anteriores de Fontaine e de outros pesquisadores, Faltings desenvolveu resultados de comparação entre a cohomologia étale p-ádica e a cohomologia de de Rham. Em seu artigo de 1988, usou a matemática «quase» para provar um teorema de comparação p-ádica para variedades lisas e próprias.

Para uma variedade lisa e própria $X$ sobre uma extensão finita $K/\mathbb{Q}_p$, o isomorfismo de comparação tem a forma

$$
H^i_{\mathrm{et}}(X_{\overline K}, \mathbb{Q}_p) \otimes_{\mathbb{Q}_p} B_{\mathrm{dR}} \cong H^i_{\mathrm{dR}}(X/K) \otimes_K B_{\mathrm{dR}}.
$$

Aqui, $B_{\mathrm{dR}}$ é um anel de períodos p-ádico, e o isomorfismo é compatível com a ação de Galois. Consulte o [artigo de Faltings de 1988](https://doi.org/10.1090/S0894-0347-1988-0924705-1) para o teorema e suas hipóteses.

Essa estrutura de comparação e as ideias da matemática «quase» influenciaram trabalhos posteriores em geometria aritmética, incluindo a teoria dos espaços perfectoid de Scholze.

## 6. Carreira posterior e continuidade da pesquisa

Faltings tornou-se professor da Universidade de Princeton em 1985 e voltou à Alemanha em 1994 para trabalhar no Instituto Max Planck de Matemática, em Bonn. Em 1995, tornou-se diretor do instituto. Desde que passou a diretor emérito em 2023, continua pesquisando geometria aritmética. Consulte a [biografia oficial do Prêmio Abel](https://abelprize.no/biography/2026-abel-prize-recipient-biography-gerd-faltings).

## 7. Conclusão

Faltings provou a Conjectura de Mordell e contribuiu para o desenvolvimento da geometria aritmética e da teoria de Hodge p-ádica. Seu resultado de 1983 é hoje conhecido como Teorema de Faltings. O Prêmio Abel de 2026 reconheceu suas contribuições à geometria aritmética e a resolução das conjecturas de Mordell e Lang.
