---
title: "Soma de Ramanujan e o significado regularizado de 1+2+3+…=-1/12"
description: "A soma usual dos inteiros positivos diverge, enquanto a continuação analítica fornece ζ(-1)=-1/12. Este artigo distingue a soma de Ramanujan da regularização zeta e explica a soma de Abel, o efeito Casimir e a teoria das cordas bosônicas."
slug: "ramanujan-summation"
date: "2026-09-14T13:20:38+09:00"
image: "eyecatch.jpg"
categories: ["mathematics", "physics"]
tags:
  - "Séries infinitas"
  - "Continuação analítica"
  - "Ramanujan"
  - "Função zeta"
  - "Mecânica quântica"
---

## 1. Introdução: A ideia estranha de somar infinitos termos

Na adição usual, as somas parciais crescem sem limite quando adicionamos números positivos. Portanto, a série $1+2+3+4+\dots$ diverge para $+\infty$ no sentido usual.

No entanto, alguns métodos de soma ou regularização atribuem um valor finito a certas séries divergentes. Uma abreviação conhecida é

$$
1+2+3+4+\dots=-\frac{1}{12}.
$$

Isso não significa que a soma usual dos inteiros positivos seja negativa. A expressão é uma forma abreviada de indicar um valor regularizado, como o obtido pela continuação analítica da função zeta. O matemático indiano [Srinivasa Ramanujan](https://kenji.blog/pt/p/ramanujan/) também estudou um método de soma para séries divergentes, mas a soma de Ramanujan e a regularização zeta têm definições diferentes e não devem ser confundidas.

Este artigo distingue somas usuais de valores regularizados, apresenta a soma de Abel e a continuação analítica da função zeta, e explica como métodos de regularização relacionados aparecem em discussões sobre o efeito Casimir e a teoria das cordas bosônicas.

---

## 2. Séries divergentes e diferentes métodos de soma

### A série de Grandi

Vamos começar pela série de Grandi:

$$
1-1+1-1+\dots
$$

Suas somas parciais usuais alternam entre $1$ e $0$ e, portanto, não têm limite. A série diverge no sentido usual, e não é válido reagrupar seus termos para obter $0$ ou $1$.

A soma de Abel é um método diferente. Para $0<x<1$, a série de potências converge; depois, calculamos o limite quando $x\to1^-$:

$$
\lim_{x\to1^-}(1-x+x^2-x^3+\dots)
=\lim_{x\to1^-}\frac{1}{1+x}=\frac{1}{2}.
$$

Assim, $1/2$ é a soma de Abel da série de Grandi, não sua soma usual.

### Outra série: a série alternada

Agora, consideremos

$$
1-2+3-4+5-\dots.
$$

Essa série também não converge no sentido usual. Para $0<x<1$, a série de potências regularizada pelo método de Abel é

$$
1-2x+3x^2-4x^3+\dots=\frac{1}{(1+x)^2}.
$$

O limite quando $x\to1^-$ é $1/4$. Esse é o valor de Abel da série alternada, não sua soma usual.

### Rumo à soma de Ramanujan

As somas parciais usuais dos inteiros positivos crescem sem limite:

$$
1+2+3+4+\dots=+\infty\quad (\text{soma usual}).
$$

Os argumentos anteriores sobre a soma de Abel e as regras algébricas habituais para somas finitas não podem ser aplicados sem justificativa a séries divergentes. Por exemplo, subtrair termo a termo $1-2+3-4+\dots$ de $1+2+3+\dots$ não demonstra a existência de uma soma usual finita.

Há métodos de soma e regularização que associam valores finitos a séries divergentes. O conhecido valor $-1/12$ é o valor $\zeta(-1)$ obtido pela continuação analítica da função zeta e aparece também em outros contextos de regularização; não é a soma usual. É preciso informar qual método está sendo usado e como é definido ([Bietenholz, “From Ramanujan to renormalization”](https://arxiv.org/abs/2102.09371)).

---

## 3. Continuação analítica e a função zeta de [Riemann](https://kenji.blog/pt/p/riemann/)

As manipulações algébricas às vezes apresentadas para séries divergentes podem parecer truques. Não se devem aplicar operações aritméticas a uma série divergente sem verificar se são válidas.

A continuação analítica oferece um método preciso para estender uma função além da região em que sua série original converge.

### A função zeta de [Riemann](https://kenji.blog/pt/p/riemann/)

Para números complexos $s$ com $\operatorname{Re}(s)>1$, a função zeta de Riemann é definida pela série convergente

$$
\zeta(s)=\sum_{n=1}^{\infty}\frac{1}{n^s}
=1^{-s}+2^{-s}+3^{-s}+4^{-s}+\dots.
$$

Para $s=2$, temos o problema de Basileia, com $\zeta(2)=\pi^2/6$.

### Extensão pela continuação analítica

Em $s=-1$, a série original $\sum_{n=1}^{\infty}n^{-s}$ não converge, mas a função zeta continuada analiticamente tem um valor nesse ponto:

$$
\zeta(-1)=-\frac{B_2}{2}=-\frac{1}{12},
$$

em que $B_2=1/6$ é o segundo número de Bernoulli. Portanto, $-1/12$ é o valor obtido pela continuação analítica, ou seja, o valor regularizado pela função zeta. Escrever $1+2+3+\dots=-1/12$ é uma abreviação que omite essa regularização; não quer dizer que a soma usual seja negativa. A relação com a soma de Ramanujan também depende do método de soma específico ([Bietenholz, “Ramanujan summation and the Casimir effect”](https://arxiv.org/abs/2201.00076)).

---

## 4. Aplicações na física: o efeito Casimir e a teoria das cordas bosônicas

O valor $-1/12$ também aparece nas discussões sobre regularização de somas divergentes de modos na física. Ele não explica, por si só, uma força medida experimentalmente.

### O efeito Casimir

As frequências permitidas de um campo quântico dependem de suas condições de contorno. No efeito Casimir, a disposição das placas condutoras altera os modos do campo eletromagnético e produz uma força entre as placas.

A energia de ponto zero $\frac{1}{2}\sum\hbar\omega$ diverge para cada configuração. Para calcular a força física, comparamos a configuração com uma referência em que as placas estão infinitamente afastadas e, quando necessário, regularizamos a diferença. Para placas condutoras ideais e paralelas, a energia por unidade de área e a pressão são

$$
\frac{E}{A}=-\frac{\pi^2\hbar c}{720a^3},\qquad
P=-\frac{\pi^2\hbar c}{240a^4}.
$$

O cálculo envolve o espectro completo de modos; não se obtém simplesmente substituindo $1+2+3+\dots$ por $-1/12$ ([Casimir, 1948](https://web.mit.edu/kardar/www/research/seminars/Casimir/Casimir1948.pdf), [Bietenholz, 2022](https://arxiv.org/abs/2201.00076)).

A regularização da função zeta é um dos métodos usados para tratar esse tipo de soma de modos. A regularização é uma ferramenta de cálculo; ela não transforma uma soma usual divergente em uma série convergente.

### Teoria das cordas bosônicas

A teoria das cordas bosônicas é uma teoria distinta, não uma versão inicial da teoria das supercordas. Na quantização padrão no cone de luz de uma corda bosônica em um espaço-tempo plano, existem $D-2$ modos transversais físicos. A regularização zeta de sua energia de ponto zero fornece o intercepto $a$ da corda aberta:

$$
a=-\frac{D-2}{2}\sum_{n=1}^{\infty}n
\;\overset{\text{regularização zeta}}{=}\;
\frac{D-2}{24}.
$$

Para que o espectro padrão da corda aberta preserve a simetria de Lorentz, é necessário que $a=1$. Daí resulta a dimensão crítica $D=26$. Esse resultado decorre da regularização da energia de ponto zero dos osciladores e da imposição de uma condição de consistência à teoria quântica; não significa que a soma usual seja $-1/12$.

A dimensão crítica da teoria das supercordas é $10$ e é obtida de condições de consistência em uma teoria que inclui férmions. Ela não resulta da aplicação direta do cálculo da corda bosônica acima ([Krishnan, “An Invitation to String Theory”](https://arxiv.org/abs/hep-th/0603102)).

---

## 5. Conclusão

A forma abreviada $1+2+3+4+\dots=-1/12$ pode induzir ao erro se não distinguirmos a soma usual de um valor regularizado. As somas parciais usuais divergem para $+\infty$; $-1/12$ é um valor associado a um método de soma ou regularização explicitamente indicado, como a continuação analítica da função zeta.

A continuação analítica e a regularização são ferramentas matemáticas para estender funções ou tratar somas divergentes de modos. Ao usá-las, é preciso informar como são definidas e quais condições se aplicam no cálculo físico.

A soma de Ramanujan é um exemplo das diferenças sutis entre métodos de soma e das ferramentas matemáticas usadas na física.

```mermaid
graph LR
    A1["A soma usual diverge"] -->|"Especificar o método de soma"| A2["Valor regularizado (método indicado)"]
    A3["Função zeta de Riemann"] -->|"Continuação analítica"| A2
    A2 -->|"Regularização zeta"| B1["Cálculo do efeito Casimir"]
    A2 -->|"Regularização zeta e condição de consistência"| B2["Corda bosônica (D=26)"]
    B1 --> C["Diferença entre configurações"]
```
