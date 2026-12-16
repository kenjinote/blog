---
title: "Diofanto: O Pai da Álgebra e o Seu Grande Legado"
description: "Uma explicação detalhada da vida do antigo matemático grego Diofanto, a sua obra-prima 'Arithmetica', as equações diofantinas e o mistério escondido no seu epitáfio."
slug: "diophantus"
date: 2026-09-20T18:40:00+09:00
image: "eyecatch.jpg"
categories: ["mathematics", "biography"]
tags:
  - "Diofanto"
  - "Álgebra"
  - "Matemática Grega"
  - "História da Matemática"
---

## 1. Introdução

Por vezes chamado de pai da álgebra, Diofanto foi um matemático da Antiguidade ativo em Alexandria. A sua *Arithmetica* influenciou a matemática posterior no mundo islâmico e na Europa renascentista. A famosa nota marginal de Fermat nesta obra dizia respeito a uma afirmação que viria a ser conhecida como o Último Teorema de Fermat.

Este artigo apresenta o contexto de Diofanto, a *Arithmetica* e as equações que receberam o seu nome. Analisa também um poema matemático posterior, muitas vezes chamado o seu “epitáfio”. A solução do enigma dá 84, mas esse número não é prova histórica da idade real de Diofanto.

## 2. A Vida de [Diofanto](https://kenji.blog/pt/p/diophantus/) e o Contexto Histórico

### 2.1

Não se conservam fontes contemporâneas que estabeleçam as datas de nascimento ou morte de Diofanto. É geralmente situado em Alexandria no século III d.C., mas a cronologia é incerta: “200–284” é uma conjectura, não uma vida documentada. As referências a Hipsicles e Téon permitem apenas uma datação ampla. [MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Diophantus/) resume esta incerteza.

### 2.2 A Cultura Helenística e Alexandria

Alexandria foi um importante centro de estudos durante os períodos helenístico e romano. No entanto, não há provas de que Diofanto tenha usado a Grande Biblioteca, nem se sabe que estudiosos ou textos consultou. A influência babilónica é uma hipótese debatida, não um facto estabelecido sobre a sua formação.

```mermaid
timeline
    title "Cronologia Histórica Relacionada com Diofanto"
    "Século III a.C." : "Euclides escreve 'Os Elementos'"
    "Século III d.C." : "Diofanto está ativo em Alexandria" : "Escreve a sua obra principal 'Arithmetica'"
    "Final do século IV d.C." : "Hipátia escreve um comentário sobre 'Arithmetica'"
    "Século VII d.C." : "Conquista islâmica de Alexandria"
    "Século IX d.C." : "Traduções para o árabe progridem"
    "Século XVII d.C." : "Fermat lê a tradução latina de 'Arithmetica'"
    "1993–1995" : "Wiles anuncia, corrige e publica a demonstração com Taylor"
```

## 3. O Impacto da Sua Obra-prima *Arithmetica*

A maior conquista de [Diofanto](https://kenji.blog/pt/p/diophantus/) é o seu livro *Arithmetica*, que dizem ter consistido em 13 volumes. Infelizmente, apenas seis deles sobrevivem em grego hoje em dia, e mais quatro foram descobertos em tradução árabe.

### 3.1

Diofanto usava abreviaturas para a incógnita e as suas potências; por isso, o seu método é frequentemente descrito como álgebra sincopada. A equação abaixo é apenas um exemplo moderno de polinómio, não uma equação preservada de Diofanto.

$$
3x^3 - 2x^2 + 5x - 1 = 0
$$


### 3.2

*Arithmetica* reúne problemas de equações determinadas e indeterminadas. A contagem varia conforme o agrupamento dos textos; cerca de 130 problemas indeterminados é uma estimativa comum, não o total de problemas da obra. Diofanto procurava sobretudo soluções racionais positivas. O tratamento das respostas negativas, do zero e dos irracionais deve ser entendido no contexto antigo, sem o confundir com a matemática moderna. Consulte [MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Diophantus/).

Como exemplo moderno, a equação $4x+20=4$ tem a solução $x=-4$. Não há fonte que indique que Diofanto tenha proposto este problema; serve apenas para mostrar que uma solução negativa fica fora das soluções racionais positivas que ele procurava sobretudo.

## 4. Equações Diofantinas

Hoje, o termo "equação diofantina" refere-se a uma **equação polinomial com coeficientes inteiros para a qual se procuram apenas soluções inteiras**. Embora o próprio [Diofanto](https://kenji.blog/pt/p/diophantus/) também procurasse soluções racionais, isso desenvolveu-se num ramo importante da "teoria dos números" na matemática posterior.

### 4.1 Equações Diofantinas Lineares

A equação diofantina mais simples é uma equação linear com duas variáveis (equação diofantina linear).

$$
ax + by = c \quad (a, b, c \text{ são números inteiros})
$$

Supõe-se que $a$ e $b$ não são ambos nulos. Uma condição necessária e suficiente para que esta equação tenha uma solução inteira $(x, y)$ é que o máximo divisor comum de $a$ e $b$, $\gcd(a, b)$, divida $c$ (Identidade de Bézout).

**Exemplo:**
Considere a equação $4x + 6y = 8$.
Como $\gcd(4, 6) = 2$ e $2$ divide $8$, existem soluções inteiras.
Uma solução é $x = 2, y = 0$ ($4(2) + 6(0) = 8$).
Além disso, a solução geral pode ser expressa como $x = 2 + 3k, y = -2k$ (onde $k$ é qualquer número inteiro).

### 4.2 Triplos Pitagóricos e Equações Diofantinas Não Lineares

A equação familiar do teorema de [Pitágoras](/pt/p/pythagoras/) também é um tipo de equação diofantina.

$$
x^2 + y^2 = z^2
$$

Um conjunto de números inteiros positivos $(x, y, z)$ que satisfaz esta equação é chamado de **triplo pitagórico**. Exemplos famosos incluem $(3, 4, 5)$ e $(5, 12, 13)$. No Livro II, Problema 8 de *Arithmetica*, [Diofanto](https://kenji.blog/pt/p/diophantus/) aborda o problema de dividir um número quadrado dado na soma de dois quadrados (por exemplo, encontrar números racionais $x, y$ tais que $16 = x^2 + y^2$).

Na margem ao lado deste problema, [Pierre de Fermat](https://kenji.blog/pt/p/fermat/), juiz e matemático amador francês do século XVII, deixou a seguinte nota:

> "É impossível separar um cubo em dois cubos, ou uma quarta potência em duas quartas potências, ou em geral, qualquer potência maior que a segunda, em duas potências iguais. Descobri uma demonstração verdadeiramente maravilhosa disto, mas esta margem é demasiado estreita para a conter."

**[Último Teorema de Fermat](https://kenji.blog/pt/p/fermats-last-theorem/)**: para $n>2$, a equação $x^n+y^n=z^n$ não tem soluções inteiras positivas. Andrew Wiles anunciou uma demonstração em 1993; depois de se detetar uma lacuna, corrigiu-a com Richard Taylor. A versão final foi publicada em 1995. Passaram mais de 350 anos entre a nota de Fermat e a publicação da demonstração.

```mermaid
graph TD
    A["Equações Diofantinas"] --> B["Equações Lineares (ax + by = c)"]
    A --> C["Equações Não Lineares"]
    C --> D["Triplos Pitagóricos (x^2 + y^2 = z^2)"]
    C --> E["Equação de Pell (x^2 - ny^2 = 1)"]
    D -.->|"Generalização por Fermat"| F["Último Teorema de Fermat (x^n + y^n = z^n, n>=3)"]
    B --> G["Resolução via Algoritmo de Euclides"]
```

## 5.

O chamado “epitáfio de Diofanto” não comprova a localização do seu túmulo nem a duração da sua vida. É um poema matemático posterior, incluído na *Antologia Grega* 14.126 e tradicionalmente associado a Metrodoro. A principal compilação da *Antologia* é atribuída a Constantino Céfalas, por volta de 900. O poema propõe um enigma sobre uma vida; não é um relato autobiográfico. [Um estudo académico](https://www.cambridge.org/core/books/poetry-and-number-in-graecoroman-antiquity/arithmetical-poems-in-ap-14/7E6F138C7C2FA3AFCF9C61F2428F2D3B) analisa-o como obra poética posterior.

### 5.1 O Conteúdo do Epitáfio

> Aqui jaz [Diofanto](https://kenji.blog/pt/p/diophantus/). Os números dizem a duração da sua vida.
> Durante $\frac{1}{6}$ da sua vida foi um menino.
> Depois de mais $\frac{1}{12}$, a sua barba começou a crescer.
> Depois de mais $\frac{1}{7}$, casou-se.
> Cinco anos após o casamento, nasceu o seu filho.
> Mas, infelizmente, o filho morreu com metade da idade do pai.
> Quatro anos após a morte do filho, ele também exalou o seu último suspiro de tristeza.

### 5.2 Solução via Equação

No poema, seja $x$ a idade total. As etapas escrevem-se assim:

$$
\frac{x}{6}+\frac{x}{12}+\frac{x}{7}+5+\frac{x}{2}+4=x
$$

O mínimo múltiplo comum de 6, 12, 7 e 2 é 84. Multiplicando por 84 e simplificando:

$$
14x+7x+12x+420+42x+336=84x \\
75x+756=84x \\
756=9x \\
x=84
$$

Assim, no enredo do poema, Diofanto vive 84 anos. Segundo as condições apresentadas, casa-se aos 33 anos, o filho nasce cinco anos depois e vive 42 anos, e Diofanto morre quatro anos depois do filho. O resultado não é prova biográfica sobre o Diofanto histórico.

## 6.

As obras de Diofanto foram preservadas e estudadas nos mundos bizantino e islâmico. A *Suda*, uma fonte posterior, associa Hipátia a um comentário à *Arithmetica*, mas essa atribuição é discutida e o comentário não foi preservado.

Quatro livros da *Arithmetica* (IV–VII) sobreviveram numa tradução árabe medieval atribuída a Qusta ibn Luqa. A transmissão dessa tradução levanta questões que continuam a ser estudadas. Consulte este [estudo crítico moderno](https://api.pageplace.de/preview/DT0400.9781351694971_A43413058/preview-9781351694971_A43413058.pdf#page=27).

## 7. Conclusão

Diofanto foi um importante matemático da Antiguidade, cujo trabalho com problemas de números racionais influenciou a história posterior da álgebra e da teoria dos números. A resposta “84” vem de um poema posterior e não estabelece quanto tempo viveu.
