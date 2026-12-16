---
title: "Diversas provas do teorema de Pitágoras: da geometria e da álgebra a Einstein"
description: "Descubra provas fascinantes do teorema de Pitágoras. Explore a beleza da matemática de Euclides a Einstein através de várias perspectivas."
slug: "diverse-proofs-of-pythagorean-theorem"
date: "2026-09-20T15:15:00+09:00"
image: "eyecatch.jpg"
categories: ["mathematics"]
tags: 
  - "Geometria"
  - "Álgebra"
  - "Prova"
  - "História"
  - "Teorema de Pitágoras"
---

## Introdução

O teorema de Pitágoras relaciona os comprimentos dos lados de um triângulo retângulo. [Registos babilónicos](https://plato.stanford.edu/archives/sum2022/entries/pythagoras/) incluem exemplos de ternos inteiros hoje chamados ternos pitagóricos, mas não sabemos quem formulou ou demonstrou primeiro a relação geral. A proposição I.47 dos *Elementos* de Euclides é uma demonstração sistemática antiga que chegou até nós.

Este artigo apresenta a prova de áreas de Euclides, uma prova por semelhança, a prova do trapézio de James Garfield e uma reconstrução inspirada nas recordações de Einstein. O número de provas conhecidas depende de como se contam as variantes; “centenas” não é um total definitivo.

```mermaid
graph TD
  A["Triângulo retângulo"] -->|"Comprimento da hipotenusa c"| B["c^2"]
  A -->|"Comprimento da base a"| C["a^2"]
  A -->|"Comprimento da altura b"| D["b^2"]
  C -->|"Adicionar"| E["a^2 + b^2"]
  D -->|"Adicionar"| E
  E -->|"Igual a"| B
```

---

## 1. Prova Geométrica baseada nos "Elementos" de [Euclides](https://kenji.blog/pt/p/euclid/)

O antigo matemático grego [Euclides](https://kenji.blog/pt/p/euclid/) forneceu uma prova visual e rigorosa em seu livro "Elementos" (Livro I, Proposição 47), que às vezes é referida como a **prova do moinho de vento**.

### Ideia da Prova

Desenhe três quadrados, cada um usando um dos lados do triângulo retângulo como lado. A prova usa a congruência de triângulos e a equivalência de áreas para mostrar que a área do quadrado maior (aquele na hipotenusa $c$) é igual à soma das áreas dos outros dois quadrados (nos lados $a$ e $b$).

1. Trace, pelo vértice do ângulo reto, uma reta paralela a um lado do quadrado construído sobre a hipotenusa. Essa reta divide o quadrado em dois paralelogramos.
2. Na prova de Euclides, a congruência de triângulos permite mostrar que a área do quadrado pequeno $a^2$ é igual à do paralelogramo correspondente.
3. Do mesmo modo, a área do quadrado médio $b^2$ é igual à do outro paralelogramo.
4. Como resultado, $a^2 + b^2$ corresponde exatamente à área do quadrado grande $c^2$.

Embora este método pareça complexo devido às numerosas linhas auxiliares, é uma prova profundamente bela concluída inteiramente através da geometria pura.

---

## 2. Prova Algébrica Usando Triângulos Semelhantes

A seguir, apresentamos uma prova que utiliza a razão de semelhança dos triângulos. Este método requer cálculo mínimo e apresenta uma progressão lógica altamente elegante.

### Passos da Prova

Em um triângulo retângulo $ABC$, trace uma linha perpendicular $CD$ do vértice do ângulo reto $C$ até a hipotenusa $AB$. Isso divide o grande triângulo original em dois triângulos retângulos menores.

```mermaid
graph LR
  T1["Triângulo grande ABC"] -->|"Semelhante"| T2["Triângulo pequeno ACD"]
  T1 -->|"Semelhante"| T3["Triângulo pequeno CBD"]
```

Neste ponto, todos os três triângulos (o triângulo original e os dois menores divididos) são semelhantes entre si.

- $\triangle ABC \sim \triangle ACD$
- $\triangle ABC \sim \triangle CBD$

Como a razão dos lados correspondentes em triângulos semelhantes é igual, as seguintes relações são válidas:

1. Para $\triangle ABC$ e $\triangle ACD$:
   $$ \frac{c}{b} = \frac{b}{AD} \implies b^2 = c \cdot AD $$

2. Para $\triangle ABC$ e $\triangle CBD$:
   $$ \frac{c}{a} = \frac{a}{DB} \implies a^2 = c \cdot DB $$

Adicione essas duas equações juntas:

$$ a^2 + b^2 = c \cdot DB + c \cdot AD = c \cdot (DB + AD) $$

Aqui, como $DB + AD = c$ (o comprimento total da hipotenusa),

$$ a^2 + b^2 = c \cdot c = c^2 $$

Assim, o teorema está provado. Esta abordagem demonstra brilhantemente a fusão da **álgebra** e da **geometria**.

---

## 3. A Prova do Presidente James A. Garfield

James A. Garfield foi um político que mais tarde se tornou o 20.º presidente dos Estados Unidos. Em 1876, quando era membro do Congresso, foi publicada uma demonstração sua que calcula de duas formas a área de um trapézio. A configuração e os cálculos são apresentados a seguir. Consulte a [explicação da Mathematical Association of America](https://old.maa.org/press/periodicals/convergence/mathematical-treasure-james-a-garfields-proof-of-the-pythagorean-theorem).

Garfield dispõe dois triângulos retângulos congruentes dentro de um trapézio, de modo que delimitem um triângulo retângulo isósceles cujos catetos são as hipotenusas $c$. Os lados paralelos do trapézio têm comprimentos $a$ e $b$, e a sua altura é $a+b$.

Coloque dois triângulos retângulos congruentes (com comprimentos de lado $a, b, c$) em uma linha reta ao longo de um único eixo e conecte seus vértices para formar um trapézio.

A área do trapézio pode ser calculada de duas maneiras diferentes.

**Método 1: Usando a fórmula do trapézio**
Os comprimentos dos dois lados paralelos são $a$ e $b$, e a altura é $a + b$.
$$ \text{Área} = \frac{1}{2} \cdot (a + b) \cdot (a + b) = \frac{1}{2} (a^2 + 2ab + b^2) $$

**Método 2: Como a soma das áreas de três triângulos**
Dentro do trapézio, há os dois triângulos retângulos originais e um triângulo retângulo isósceles com dois lados de comprimento $c$.
$$ \text{Área} = \left( \frac{1}{2} ab \right) + \left( \frac{1}{2} ab \right) + \left( \frac{1}{2} c^2 \right) = ab + \frac{1}{2} c^2 $$

Como essas duas áreas são iguais, podemos estabelecer uma equação:

$$ \frac{1}{2} (a^2 + 2ab + b^2) = ab + \frac{1}{2} c^2 $$

Multiplicando ambos os lados por 2 e expandindo, obtemos:

$$ a^2 + 2ab + b^2 = 2ab + c^2 $$

Subtrair $2ab$ de ambos os lados deriva brilhantemente o **Teorema de [Pitágoras](/pt/p/pythagoras/)**:

$$ a^2 + b^2 = c^2 $$

A prova de Garfield, criada por alguém que era tanto um político quanto um talento matemático, é caracterizada por sua simplicidade e extrema facilidade de compreensão.

---

## 4. Reconstrução da prova de Einstein com semelhança e razões de áreas

### Da semelhança à razão de áreas

Nas suas notas autobiográficas, Einstein recordou que, por volta dos doze anos, descobriu por si próprio uma “prova” do teorema de [Pitágoras](/pt/p/pythagoras/) usando triângulos semelhantes. Contudo, não deixou a prova por escrito. O argumento seguinte é uma reconstrução comum baseada na semelhança e em razões de áreas, não uma cópia comprovada da prova original de Einstein. Consulte [esta apresentação da reconstrução](https://www.newyorker.com/tech/annals-of-technology/einsteins-first-proof-pythagorean-theorem).

Num triângulo retângulo, trace a altura do vértice do ângulo reto até à hipotenusa. O triângulo original fica dividido em dois triângulos retângulos menores, e os três são semelhantes.

Em triângulos semelhantes, a razão entre a área do triângulo e a área do quadrado construído sobre a sua hipotenusa é a mesma. Chamemos $f$ a essa razão positiva. As áreas dos triângulos com hipotenusas $c$, $a$ e $b$ são, portanto, $fc^2$, $fa^2$ e $fb^2$.

A área do triângulo maior é a soma das áreas dos dois menores, logo

$$
fc^2=fa^2+fb^2
$$

Dividindo por $f$, obtemos

$$
c^2=a^2+b^2
$$

O argumento utiliza a mesma razão de áreas para triângulos semelhantes e a aditividade da área; a análise dimensional, por si só, não estabelece essa razão.

---

## Conclusão

O teorema de Pitágoras pode ser demonstrado com ideias diferentes, incluindo áreas de quadrados, triângulos semelhantes e a comparação das áreas de um trapézio. A secção sobre Einstein é uma reconstrução inspirada nas suas recordações, não uma prova original sua que tenha sido preservada. O número de demonstrações depende de como se contam as variantes. Compará-las mostra como a mesma relação pode ser vista sob diferentes perspetivas matemáticas.
