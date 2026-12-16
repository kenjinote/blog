---
title: "Hipótese do Contínuo: a pergunta de Cantor e sua independência de ZFC"
description: "Aprofundamento na história, no contexto matemático e nas provas de independência de Gödel e Cohen sobre a Hipótese do Contínuo (CH), proposta por Georg Cantor."
slug: "continuum-hypothesis"
date: "2026-09-14T13:00:00+09:00"
image: "eyecatch.jpg"
categories: ["mathematics", "set-theory"]
tags: ["Hipótese do Contínuo", "Cantor", "Infinito", "Matemática"]
---

## 1. Introdução: Medindo o tamanho do infinito

No mundo da matemática, o conceito de "infinito" tem sido objeto de debate filosófico desde os tempos antigos. No entanto, até o final do século XIX, quando [Georg Cantor](https://kenji.blog/pt/p/cantor/) apareceu, não havia um método matemático rigoroso para comparar o tamanho do infinito. Cantor fundou a teoria dos conjuntos e provou que existem **tamanhos diferentes** (cardinalidade) mesmo no infinito.

Considerando o conjunto dos números naturais $\mathbb{N}$ e o conjunto dos números reais $\mathbb{R}$, o argumento da [diagonalização](/pt/p/diagonalization-and-jordan-normal-form/) de Cantor mostrou que o conjunto dos números reais é "verdadeiramente maior" que o conjunto dos números naturais. A cardinalidade dos números naturais é denotada como $\aleph_0$ (Aleph-zero) e a cardinalidade dos números reais como $\mathfrak{c}$ (cardinalidade do contínuo) ou $2^{\aleph_0}$. De acordo com o teorema de Cantor, $\aleph_0 < 2^{\aleph_0}$.

Neste ponto, Cantor teve uma pergunta natural: "Existe um conjunto cuja cardinalidade está localizada no **meio** entre a cardinalidade dos números naturais e a cardinalidade dos números reais?"
Este é o início da **Hipótese do Contínuo** ([Continuum Hypothesis](https://kenji.blog/pt/p/continuum-hypothesis/), CH), que mais tarde abalaria os fundamentos da matemática.

## 2. Definição rigorosa da Hipótese do Contínuo (CH)

A Hipótese do Contínuo é formulada da seguinte maneira:

> **Hipótese do Contínuo (CH)**
> Não existe nenhum conjunto com uma cardinalidade maior que a cardinalidade dos números naturais $\aleph_0$ e menor que a cardinalidade dos números reais $2^{\aleph_0}$.
> Ou seja, $\aleph_1 = 2^{\aleph_0}$.

Aqui, $\aleph_1$ refere-se à próxima maior cardinalidade infinita após $\aleph_0$. Se a CH for verdadeira, o tamanho do conjunto dos números reais é o próximo infinito maior depois do conjunto dos números naturais.

### Representação de fórmulas matemáticas usando KaTeX

Matematicamente, para qualquer conjunto infinito $S$, a cardinalidade de seu conjunto das partes $\mathcal{P}(S)$ é estritamente maior que a cardinalidade do conjunto original (Teorema de Cantor).
$$ |S| < |\mathcal{P}(S)| $$
Portanto, para o conjunto dos números naturais $\mathbb{N}$,
$$ |\mathbb{N}| < |\mathcal{P}(\mathbb{N})| = |\mathbb{R}| $$
é válido. A CH é a afirmação de que não existem outras cardinalidades entre essas duas.

## 3. O primeiro problema de Hilbert

No Congresso Internacional de Matemáticos realizado em Paris em 1900, [David Hilbert](https://kenji.blog/pt/p/hilbert/) apresentou 23 problemas matemáticos. O **primeiro problema** tratava da Hipótese do Contínuo e do teorema da boa ordenação (na formulação da época, o problema de bem ordenar os números reais). Portanto, não é preciso resumir todo o primeiro problema como 'provar a Hipótese do Contínuo'.

## 4. Axiomatização da teoria dos conjuntos: ZFC

Os **axiomas de ZFC** são uma formalização importante da teoria dos conjuntos, desenvolvida com base nos trabalhos de Ernst Zermelo, Adolf Fraenkel e outros. ZFC é a teoria dos conjuntos de Zermelo-Fraenkel com o axioma da escolha. É amplamente usada na matemática, embora existam outras abordagens fundacionais.

Uma lista comum distingue os esquemas de Separação e Substituição; a contagem total depende de como os axiomas são agrupados:
1. Axioma da extensionalidade
2. Axioma do conjunto vazio
3. Axioma do par
4. Axioma da união
5. Axioma do conjunto das partes
6. Esquema da Separação (selecionar subconjuntos definíveis)
7. Esquema da Substituição (formar a imagem de um conjunto por uma função definível)
8. Axioma do infinito
9. Axioma da regularidade ou fundação
10. Axioma da escolha

## 5. [Kurt Gödel](https://kenji.blog/pt/p/godel/) e o universo construtível

Em 1940, [Kurt Gödel](https://kenji.blog/pt/p/godel/) mostrou que **se ZFC é consistente, então ZFC acrescida de CH também é consistente**. Esse é um resultado de consistência relativa; não prova a consistência de ZFC por si só.

Gödel estudou o universo construtível $L$. Nele, os axiomas de ZFC e CH são satisfeitos. Assim, se ZFC é consistente, acrescentar CH não gera contradição. Esse resultado, por si só, não mostra que ZFC não possa refutar CH.

```mermaid
graph TD
    ZFC["ZFC axioms"]
    L["Constructible Universe (L)"]
    CH["Continuum Hypothesis (CH)"]
    ZFC -->|"Con(ZFC) implies Con(ZFC + CH)"| CH
    L -->|"satisfies"| CH
```

## 6. Paul Cohen e o forcing

Em 1963, Paul Cohen usou o **forcing** para mostrar que **se ZFC é consistente, então ZFC acrescida da negação de CH também é consistente**.

Uma extensão por forcing é construída usando um filtro $G$ genérico sobre um modelo-base $M$, produzindo $M[G]$. Sob hipóteses adequadas, obtém-se um modelo de ZFC em que CH é falsa. Fazer o contínuo ter cardinalidade $\aleph_2$ é um exemplo desse tipo de construção.

```mermaid
graph TD
    M["Ground Model (ZFC)"]
    G["Generic Filter"]
    MG["Generic Extension M[G]"]
    M -->|"forcing"| MG
    G -->|"generic over M"| MG
    MG -->|"satisfies"| NOT_CH["Not CH"]
```

## 7. Conclusão: independência

Em conjunto, os resultados de Gödel e Cohen mostram que, supondo que ZFC seja consistente, ZFC não prova nem CH nem sua negação. Nesse sentido, CH é **independente** de ZFC.

Isso significa que ZFC, por si só, não determina a cardinalidade do contínuo. O assunto se relaciona a questões fundacionais levantadas pelos teoremas da incompletude de Gödel, mas a independência de CH não é simplesmente um caso desses teoremas.

### Perspectivas da teoria dos conjuntos atual

Pesquisadores continuam estudando se axiomas adicionais, como os de grandes cardinais ou os axiomas de forcing, podem orientar a questão de CH. Em estruturas como a lógica Ω de W. Hugh Woodin, foram propostos argumentos para considerar CH falsa sob certos axiomas fortes. Outros defendem que seria preferível que CH fosse verdadeira; não há uma conclusão definitiva compartilhada.

## 8. Exploração detalhada do contexto matemático

Para aprofundar nossa compreensão da hipótese do contínuo, vamos dar uma olhada mais de perto nos conceitos de números ordinais (Ordinal numbers) e números cardinais (Cardinal numbers).

### Números ordinais e conjuntos bem ordenados
Os números ordinais são conceitos que abstraem a "ordem" dos conjuntos. O conjunto dos números naturais $\mathbb{N}$ é bem ordenado pela relação de ordem de grandeza usual. Esse tipo geral de ordem é chamado de $\omega$ (ômega). Depois de $\omega$, continua infinitamente com $\omega+1, \omega+2, \dots$ e, além disso, continua com $\omega+\omega, \omega \times \omega, \omega^{\omega}$. Todos estes são enumeráveis (da mesma cardinalidade que os números naturais).

Considerando o conjunto de todos os números ordinais enumeráveis, ele próprio se torna um conjunto bem ordenado e seu tipo de ordem não é mais enumerável. Este é chamado de primeiro número ordinal não enumerável e denotado por $\omega_1$. A cardinalidade de $\omega_1$ é $\aleph_1$.

### Números de Aleph (Aleph Numbers)
Cantor nomeou as cardinalidades infinitas em ordem crescente como $\aleph_0, \aleph_1, \aleph_2, \dots$
- $\aleph_0$ : Cardinalidade dos números naturais $\mathbb{N}$
- $\aleph_1$ : Cardinalidade de $\omega_1$ (cardinalidade do conjunto de todos os números ordinais enumeráveis)
- $\dots$

A CH é a afirmação de que $2^{\aleph_0} = \aleph_1$. Se a CH for falsa, ela pode se tornar uma cardinalidade maior, como $2^{\aleph_0} = \aleph_2$ ou $2^{\aleph_0} = \aleph_{\omega+1}$ (no entanto, de acordo com o Teorema de König, existem restrições como $2^{\aleph_0} \neq \aleph_{\omega}$).

### O mecanismo do Forcing de Cohen
O Forcing é uma técnica muito difícil, mas sua ideia central é a seguinte.
Para um modelo básico $M$, considere um conjunto de condições (Poset) $P$ que se aproxima de um novo subconjunto "pouco a pouco". Encontre um filtro $G$ (chamado de filtro genérico, uma coisa especial que não pertence a $M$) que coleta condições não contraditórias dentro de $P$ e crie um novo modelo $M[G]$ adicionando $G$ a $M$.

Cohen construiu um forcing que adiciona um grande número (por exemplo, $\aleph_2$) de funções dos números naturais para $\{0, 1\}$ (correspondente a números reais). Como resultado, o número de números reais dentro de $M[G]$ tornou-se $\aleph_2$ ou mais, tornando a CH falsa.

## 9. Implicações filosóficas

A independência de CH também se relaciona à filosofia da matemática, cujas posições são variadas.
- **Uma visão platônica** considera que os objetos matemáticos existem independentemente da notação humana e que CH tem um valor de verdade objetivo. Mesmo entre platonistas há divergências sobre quais axiomas aceitar.
- **Uma ênfase formalista** é o estudo de sistemas formais e suas provas. A consistência relativa de ZFC+CH e ZFC+¬CH permite comparar sistemas com axiomas diferentes. Reduzir o formalismo à ideia de que 'a matemática é apenas um jogo' é simplificar demais.

## 10. Resumo

Gödel e Cohen mostraram, supondo que ZFC seja consistente, que acrescentar CH ou sua negação a ZFC é consistente. Essa é a independência de CH em relação a ZFC. Pesquisas posteriores, incluindo o forcing, abriram novas formas de estudar modelos da teoria dos conjuntos e axiomas adicionais.

A Hipótese do Contínuo continua sendo um exemplo importante no estudo dos cardinais infinitos e dos fundamentos da matemática.

## Apêndice: Reflexões sobre o infinito

A pesquisa matemática sobre o infinito continua desde Cantor. Os resultados de independência permitem estudar diferentes universos da teoria dos conjuntos variando os axiomas. Questões filosóficas sobre objetos matemáticos se relacionam com outras áreas, mas essas conexões não determinam CH por si só.



### Referências

- David Hilbert, [Mathematical Problems](https://www.ams.org/bull/1902-08-10/S0002-9904-1902-00923-3/S0002-9904-1902-00923-3.pdf), *Bulletin of the American Mathematical Society*, 1902.
- Kurt Gödel, [The Consistency of the Continuum Hypothesis](https://press.princeton.edu/books/paperback/9780691079271/consistency-of-the-continuum-hypothesis), Princeton University Press.
- Paul J. Cohen, [The independence of the continuum hypothesis](https://pmc.ncbi.nlm.nih.gov/articles/PMC221287/), *Proceedings of the National Academy of Sciences*, 1963.
