---
title: 'O que é o Paradoxo do Aniversário? Por que a probabilidade de duas pessoas fazerem aniversário no mesmo dia entre 23 pessoas ultrapassa 50%'
slug: "バースデイParadoxoとは"
date: 2024-04-02T01:20:50+09:00
tags: ["Matemática", "Paradoxo"]
draft: false
math: true
image: "img.webp"
categories: ["math-cryptography-quantum"]
description: 'Se 23 pessoas se reunirem, a probabilidade de duas fazerem aniversário no mesmo dia é superior a 50%!? Explicaremos o ''Paradoxo do Aniversário'', um fenômeno estranho e contra-intuitivo, usando razões e fórmulas matemáticas fáceis de entender. Vamos experimentar a maravilha das probabilidades.'
---

## Você conhece o Paradoxo do Aniversário?

Vou contar uma história um pouco intrigante.
Para a "probabilidade de haver pessoas com o mesmo aniversário" ser alta, quantas pessoas você acha que precisam se reunir?

Por exemplo, um ano tem 365 dias, então quando dizem que "se 23 pessoas se reunirem, a probabilidade de alguém compartilhar o aniversário é superior a 50%"... de alguma forma, parece ir contra a intuição.

Mas isso **realmente é mais de 50%.** 


Leia a explicação completa: [Paradoxo do aniversário: explicação completa](/pt/p/birthday-paradox/)
---

## Por que isso acontece?

Esse fenômeno é chamado de "[Paradoxo do Aniversário](/pt/p/birthday-paradox/)".
O nome diz "paradoxo" (contra-senso), mas há uma razão matemática sólida.

Quando o número de pessoas é "n", **a probabilidade de ninguém compartilhar o aniversário** é calculada pela seguinte fórmula:

Este cálculo supõe que os aniversários são independentes e que cada um dos 365 dias tem a mesma probabilidade; o dia bissexto é ignorado. Na realidade, os nascimentos não se distribuem de forma perfeitamente uniforme.

1 ≤ n ≤ 365:

```text
P(ninguém compartilha) = 365/365 × 364/365 × 363/365 × ... × (365 - n + 1)/365
```

Para n > 365, a probabilidade de coincidência é 1.

Subtraindo isso de 1, obtemos a "probabilidade de compartilhar com alguém".

---

## Observando os resultados...

| Número de Pessoas | Probabilidade de haver pessoas com o mesmo aniversário |
| ----------------- | ------------------------------------------------------ |
| 10 pessoas        | Cerca de 11,7%                                         |
| 20 pessoas        | Cerca de 41,1%                                         |
| 23 pessoas        | **Cerca de 50,7% (Preste atenção aqui!)** |
| 30 pessoas        | Cerca de 70,6%                                         |
| 70 pessoas        | **Incríveis 99,9%!** |

Em outras palavras, com apenas **23 pessoas** , há mais de 50% de chance de alguém compartilhar o aniversário.
Isso se aplica facilmente a uma sala de aula ou a uma reunião de trabalho.

---

O evento é uma coincidência entre qualquer par do grupo, e não com uma pessoa específica. Entre 23 pessoas há 253 pares possíveis. Com mais de 365 pessoas, uma coincidência é garantida pelo princípio das gavetas.

## Resumo: A diferença entre a intuição e a matemática é fascinante

O "[Paradoxo do Aniversário](/pt/p/birthday-paradox/)" é um exemplo interessante de como nossa intuição e a probabilidade matemática real divergem.
Saber sobre coisas assim pode animar pequenas conversas e quizzes!

---

## Links de Referência

- [Columbia University: The birthday problem (uniform 365-day model and 23-person calculation)](https://www.cs.columbia.edu/~gtchuang/discrete/lectures/Lecture17.pdf)
- [Wolfram MathWorld: Birthday Problem (general formula and assumptions)](https://mathworld.wolfram.com/BirthdayProblem.html)
