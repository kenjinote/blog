---
title: "Como projetar um baralho onde cada par de cartas compartilha exatamente um símbolo? O mundo da geometria finita"
description: "Uma exploração matemática de Dobble e dos planos projetivos finitos: o plano de Fano, corpos finitos, designs combinatórios, a inexistência provada nas ordens 6 e 10 e a questão aberta da ordem 12."
slug: "finite-projective-planes-fano-plane-combinatorial-design-dobble-mathematics"
date: "2026-10-14T12:00:00+09:00"
lastmod: "2026-12-15"
image: "eyecatch.jpg"
categories:
  - "Matemática"
tags:
  - "Finite Geometry"
  - "Projective Geometry"
  - "Combinatorics"
  - "Discrete Mathematics"
  - "Mathematics"
math: true
draft: false
---

Se você já abriu a pequena lata redonda do famoso jogo de festa <strong>Dobble</strong> (vendido na América do Norte como <strong>Spot It!</strong>), conhece sua regra de simplicidade enganosa: cada carta circular exibe <strong>oito símbolos distintos</strong>. Quando duas cartas quaisquer são viradas na mesa, os jogadores disputam quem encontra e grita primeiro o símbolo em comum.

Quem joga por alguns minutos logo nota uma propriedade matemática quase mágica: <strong>não importa quais duas cartas você escolha em todo o baralho, elas sempre compartilham um símbolo em comum — e nunca mais de um!</strong>

Escondida nessa lata está uma bela conexão entre a <strong>geometria projetiva finita</strong>, os <strong>corpos finitos ($\mathbb{F}_q$)</strong> e os <strong>designs combinatórios</strong>. A construção de planos completos leva ao problema dos 36 oficiais de Euler, ao teorema de Bruck-Ryser-Chowla, à prova de que não existe plano projetivo de ordem 10 e à questão ainda aberta da ordem 12.

---

## Capítulo 1: Três mistérios matemáticos dentro da lata de Dobble

A construção completa do plano projetivo de ordem 7, apresentada adiante, usa 57 símbolos. A regra de correspondência entre cada par de cartas, por si só, não determina esse número. A quantidade de cartas candidatas com 8 símbolos que podem ser formadas a partir dos 57 é:

$$\binom{57}{8} = \frac{57 \times 56 \times 55 \times 54 \times 53 \times 52 \times 51 \times 50}{8!} = 1.652.411.475$$

Há mais de <strong>1,65 bilhão de cartas candidatas</strong>. Escolher entre elas uma família grande de cartas mutuamente compatíveis é um problema combinatório; a construção algébrica fornece diretamente a estrutura completa. Isso levanta três mistérios:
1. <strong>O plano projetivo completo de ordem 7</strong>: ele contém <strong>57 cartas e 57 símbolos</strong>. As fontes consultadas não explicam por que a lata comercial traz 55 cartas.
2. <strong>A receita algébrica</strong>: Como gerar todas as 57 cartas de uma só vez, sem tentativa e erro, usando álgebra?
3. <strong>A existência de planos projetivos completos</strong>: por que há planos de ordens $2,3,4,5,7$, enquanto se provou que não há planos projetivos de ordens $6$ e $10$? Esses resultados tratam de planos projetivos completos, não de qualquer coleção de cartas em que cada par compartilha exatamente um símbolo.

---

## Capítulo 2: Da geometria euclidiana à geometria projetiva — Pontos no infinito e dualidade

### 2.1 Eliminar a exceção das paralelas

No plano euclidiano clássico ($\mathbb{R}^2$), dois pontos distintos determinam uma única reta, mas duas retas distintas se cruzam em um único ponto <em>exceto quando são paralelas</em>. Nos séculos XVII e XIX, <strong>Girard Desargues (1639)</strong> e <strong>Jean-Victor Poncelet (1822)</strong> eliminaram essa exceção inspirando-se no ponto de fuga da pintura renascentista:
1. Para cada feixe de retas paralelas de inclinação $m$, adiciona-se um <strong>ponto no infinito $P_\infty(m)$</strong> pelo qual passam todas as retas de inclinação $m$.
2. Todos os pontos no infinito $\{P_\infty(m)\}$ são reunidos sobre uma única reta nova, a <strong>reta no infinito $\ell_\infty$</strong> (o horizonte).

### 2.2 Os três axiomas e o princípio da dualidade

Surge assim um <strong>plano projetivo $(\mathcal{P}, \mathcal{L}, \mathcal{I})$</strong> governado por três axiomas:
- <strong>Axioma P1</strong>: Por quaisquer dois pontos distintos $P \neq Q$ passa <strong>uma única</strong> reta $\ell$.
- <strong>Axioma P2</strong>: Quaisquer duas retas distintas $\ell_1 \neq \ell_2$ se interceptam em <strong>um único</strong> ponto $P$.
- <strong>Axioma P3 (Não degenerescência)</strong>: Existem pelo menos <strong>quatro pontos em posição geral</strong> (nenhum trio deles colinear).

Trocar as palavras «Ponto» e «Reta» preserva todos os axiomas (<strong>Princípio da Dualidade</strong>), fornecendo o dicionário exato para o Dobble:

| Conceito de geometria projetiva | Interpretação A (Dicionário padrão) | Interpretação B (Dicionário dual) |
| :--- | :--- | :--- |
| <strong>Ponto $P \in \mathcal{P}$</strong> | <strong>Um símbolo (ícone)</strong> | <strong>Uma carta</strong> |
| <strong>Reta $\ell \in \mathcal{L}$</strong> | <strong>Uma carta (subconjunto de símbolos)</strong> | <strong>Um símbolo (conjunto de cartas onde aparece)</strong> |
| <strong>Incidência $(P, \ell) \in \mathcal{I}$</strong> | O símbolo $P$ está impresso na carta $\ell$ | A carta $P$ exibe o símbolo $\ell$ |
| <strong>Significado do Axioma P1</strong> | Cada par de símbolos aparece em uma única carta | <strong>Quaisquer duas cartas compartilham um único símbolo</strong> |
| <strong>Significado do Axioma P1</strong> | Cada par de símbolos aparece em uma única carta | <strong>Quaisquer duas cartas compartilham um único símbolo</strong> |
| <strong>Significado do Axioma P2</strong> | <strong>Quaisquer duas cartas compartilham um único símbolo</strong> | Quaisquer dois símbolos aparecem juntos em uma única carta |

```mermaid
flowchart TD
    subgraph Affine["1. Plano euclidiano / afim clássico"]
        A1["2 pontos distintos determinam 1 única reta"]
        A2["Retas paralelas nunca se cruzam (Exceção)"]
    end
    subgraph Completion["2. Completação projetiva (Desargues 1639 & Poncelet 1822)"]
        B1["Adicionar um ponto no infinito P_inf(m) para cada inclinação m"]
        B2["Unir todos os pontos no infinito em uma reta no infinito l_inf"]
    end
    subgraph Projective["3. Axiomas do plano projetivo (P, L, I)"]
        C1["Axioma P1: 2 pontos distintos pertencem a 1 única reta"]
        C2["Axioma P2: 2 retas distintas se cruzam em 1 único ponto"]
        C3["Axioma P3: Existem 4 pontos sem 3 colineares"]
    end
    subgraph Dobble["4. Tradução dual para o jogo Dobble (Spot It!)"]
        D1["Ponto P  <--->  Símbolo"]
        D2["Reta l  <--->  Carta (conjunto de símbolos)"]
        D3["Qualquer par de cartas se intercepta em um único símbolo comum!"]
    end
    Affine --> Completion --> Projective --> Dobble
```

---

## Capítulo 3: O teorema de contagem de ordem $n$ e o plano de Fano $PG(2, 2)$

### 3.1 Derivação de $N=n^2+n+1$

Fixando um ponto $P_0$, as $n+1$ retas que passam por ele repartem todos os demais pontos em grupos de $n$. Assim, $|\mathcal{P}|=1+(n+1)n=n^2+n+1$. Pela dualidade, o mesmo vale para as retas.

> <strong>Teorema 3.1 (Teorema de contagem para planos projetivos finitos)</strong>:
> Em qualquer plano projetivo finito $(\mathcal{P}, \mathcal{L}, \mathcal{I})$, existe um inteiro $n \ge 2$ (a <strong>ordem</strong> do plano) tal que cada reta contém exatamente $k = n + 1$ pontos, cada ponto pertence a exatamente $r = n + 1$ retas, e o número total de pontos e de retas é:
> $$|\mathcal{P}| = |\mathcal{L}| = N = n^2 + n + 1$$

<strong>Demonstração</strong>: Fixando um ponto de referência $P_0$, qualquer outro ponto $Q \neq P_0$ pertence (por P1 e P2) a uma e apenas uma das $n + 1$ retas que passam por $P_0$. Como cada uma dessas $n + 1$ retas contém $n$ outros pontos além de $P_0$, temos $|\mathcal{P}| = 1 + (n + 1)n = n^2 + n + 1$. Assim, um plano projetivo de ordem 7 contém 57 pontos e 57 retas. Essa contagem descreve o plano completo e não estabelece um máximo para qualquer baralho que apenas satisfaça a regra de correspondência.

### 3.2 A menor geometria finita: o plano de Fano $PG(2, 2)$ ($n = 2$)

Para $n = 2$ ($k = 3$ símbolos por carta, $N = 7$ cartas), o geômetra italiano <strong>Gino Fano (1892)</strong> descobriu o <strong>plano de Fano $PG(2, 2)$</strong>. Seus 7 pontos correspondem aos 7 vetores binários não nulos de $\mathbb{F}_2^3 \setminus \{\mathbf{0}\}$ (onde três pontos formam uma reta se e somente se sua soma XOR bit a bit for $u \oplus v \oplus w = \mathbf{0}$) ou aos deslocamentos cíclicos do <strong>conjunto de diferenças perfeito $\{1, 2, 4\} \pmod 7$</strong>:

#### Método A: vetores não nulos de $\mathbb{F}_2^3$

Os sete vetores não nulos representam os pontos. Para dois pontos distintos $u,v$, o terceiro ponto da reta é $w=u\oplus v$.

#### Método B: conjunto cíclico de diferenças $\{1,2,4\} \pmod 7$

As diferenças entre seus elementos percorrem uma vez cada resíduo não nulo módulo 7; os deslocamentos cíclicos formam as sete cartas.

| Carta | Deslocamento $\ell_i = \{1+i, 2+i, 4+i\} \pmod 7$ | Os 3 símbolos na carta | Papel geométrico no diagrama de Fano |
| :---: | :---: | :---: | :--- |
| <strong>Carta $\ell_0$</strong> | $+0$ | $\{1, 2, 4\}$ | Lado externo 1 do triângulo equilátero |
| <strong>Carta $\ell_1$</strong> | $+1$ | $\{2, 3, 5\}$ | Lado externo 2 do triângulo equilátero |
| <strong>Carta $\ell_2$</strong> | $+2$ | $\{3, 4, 6\}$ | Lado externo 3 do triângulo equilátero |
| <strong>Carta $\ell_3$</strong> | $+3$ | $\{4, 5, 0\}$ | Mediana 1 (vértice ao ponto médio oposto) |
| <strong>Carta $\ell_4$</strong> | $+4$ | $\{5, 6, 1\}$ | Mediana 2 (vértice ao ponto médio oposto) |
| <strong>Carta $\ell_5$</strong> | $+5$ | $\{6, 0, 2\}$ | Mediana 3 (vértice ao ponto médio oposto) |
| <strong>Carta $\ell_6$</strong> | $+6$ | $\{0, 1, 3\}$ | <strong>O círculo inscrito passando pelos 3 pontos médios!</strong> |

---

## Capítulo 4: Coordenadas homogêneas sobre corpos de Galois $\mathbb{F}_q$ e o baralho de 57 cartas ($n = 7$)

### 4.1 Corpos finitos e potências primas

Um <strong>corpo finito (corpo de Galois) $\mathbb{F}_q$</strong> com $q$ elementos existe <strong>se e somente se $q = p^r$ for uma potência de primo</strong>; se $q=p^r$ com $r>1$, o corpo não é o anel de resíduos módulo $q$ e pode ser construído como quociente por um polinômio irredutível.

### 4.2 Construção de $PG(2,q)$ por coordenadas homogêneas

No espaço vetorial $\mathbb{F}_q^3 \setminus \{\mathbf{0}\}$, as classes de equivalência $[x : y : z] \sim [\lambda x : \lambda y : \lambda z]$ ($\lambda \in \mathbb{F}_q^\times$) formam $\frac{q^3-1}{q-1} = q^2 + q + 1$ pontos projetivos, e as equações lineares $ax + by + cz = 0$ definem as $q^2 + q + 1$ retas do <strong>plano desarguesiano $PG(2, q)$</strong>. Dois subespaços distintos de dimensão 2 em $\mathbb{F}_q^3$ se intersectam em dimensão 1; por isso, duas retas projetivas distintas têm um ponto em comum.

### 4.3 Construção completa de ordem 7

Para o Dobble ($q = 7$, aritmética módulo $7$ em $\mathbb{F}_7 = \{0,\dots,6\}$), a construção se divide assim:

#### Os 57 símbolos

Há 49 pontos afins $P_{x,y}=[x:y:1]$ e oito pontos no infinito $I_m=[1:m:0]$ ($m=0,\dots,6$) e $I_\infty=[0:1:0]$.

#### As 57 cartas

As cartas se dividem em:
1. <strong>49 cartas de retas afins $L_{m,b}$</strong>: os 7 pontos $\{(x, mx+b \bmod 7)\}$ mais o ponto no infinito $I_m$.
2. <strong>7 cartas verticais $V_c$</strong>: os 7 pontos $\{(c, y)\}$ mais o ponto no infinito vertical $I_\infty$.
3. <strong>1 carta de horizonte $L_\infty$</strong>: todos os 8 pontos no infinito $\{I_0, \dots, I_6, I_\infty\}$.

Alternativamente, pelo <strong>teorema de Singer (1938)</strong>, o conjunto de diferenças cíclico $D = \{0, 1, 3, 13, 32, 36, 43, 52\} \pmod{57}$ gera todas as 57 cartas via $D + i \pmod{57}$.

### 4.4 Por que a caixa comercial contém 55 cartas?

A construção completa tem 57 cartas. Remover quaisquer duas retas preserva a interseção de um ponto para cada par de cartas restantes, mas deixa de cobrir todos os pares de pontos e torna desigual a frequência dos símbolos. Isso mostra que se podem obter 55 cartas a partir da estrutura completa; não prova que o produto comercial tenha sido fabricado assim. As fontes consultadas não explicam a diferença.

---

## Capítulo 5: Os 36 oficiais de Euler, Bruck-Ryser-Chowla e as fronteiras de $n = 10$ e $n = 12$

O capítulo trata da existência de planos projetivos completos, diferente da existência de qualquer coleção de cartas na qual cada par compartilha um símbolo.

### 5.1 BIBD e desigualdade de Fisher

Um plano projetivo de ordem $n$ é um design em blocos simétrico $(n^2+n+1, n+1, 1)$-BIBD (igualdade $b = v$ na desigualdade de Fisher) e, pelo <strong>teorema de equivalência de R. C. Bose (1938)</strong>, existe se e somente se existirem <strong>$n - 1$ quadrados latinos mutuamente ortogonais (MOLS) de ordem $n$</strong>.

Para um BIBD com $v$ pontos, $b$ blocos, $r$ blocos por ponto, $k$ pontos por bloco e parâmetro de par $\lambda$, a contagem dupla dá $vr=bk$ e $r(k-1)=\lambda(v-1)$. A matriz de incidência satisfaz $MM^\top=(r-\lambda)I+\lambda J$ e tem posto $v$ em um design não trivial; por isso, $b\ge v$ (desigualdade de Fisher). O plano projetivo atinge a igualdade: $v=b=n^2+n+1$, $r=k=n+1$, $\lambda=1$.

### 5.2 Quadrados latinos e o problema dos 36 oficiais

Um plano projetivo de ordem 6 exigiria cinco MOLS. O problema de Euler pergunta se há sequer dois quadrados latinos ortogonais de ordem 6; Gaston Tarry provou em 1900 que não existem. Portanto, o plano de ordem 6 não existe. Isso não exclui qualquer baralho de 43 cartas com sete símbolos.

### 5.3 Teorema de Bruck-Ryser-Chowla


- <strong>Teorema de Bruck-Ryser-Chowla (1949)</strong>: Se um plano projetivo finito de ordem $n$ existe e $n \equiv 1 \text{ ou } 2 \pmod 4$, então $n$ deve ser a <strong>soma de dois quadrados inteiros</strong>:
  $$n = a^2 + b^2 \quad (a, b \in \mathbb{Z})$$
  Isso elimina imediatamente $n = 6, 14, 21, 22, 30, \dots$! Por exemplo, 6 e 14 são congruentes a 2 módulo 4, mas não são soma de dois quadrados; 21 é congruente a 1 módulo 4 e também não é. Já $10=1^2+3^2$, portanto o critério não resolve a ordem 10.
### 5.4 Inexistência na ordem 10 e questão aberta da ordem 12

- <strong>Ordem $n = 10$</strong>: Como $10 = 1^2 + 3^2$, Bruck-Ryser-Chowla não exclui esse caso. A busca de Lam, Thiel e Swiercz publicada em 1989 concluiu que não existia plano projetivo de ordem 10. A parte computacional examinou configurações de peso 19 do código binário; os pesos anteriores foram excluídos em 1973, 1983 e 1986. O trabalho baseado em SAT de 2021 forneceu certificados verificáveis por terceiros e também apontou divergências em algumas contagens entre a busca de 1989 e a verificação independente de 2011. Os autores esclareceram que o argumento completo não era uma prova totalmente formal, pois alguns resultados teóricos de apoio e scripts ainda não tinham verificação formal. A prova trata de planos projetivos, não de qualquer baralho de 111 cartas.
- <strong>Ordem $n = 12$</strong>: Como 12 não é potência de primo, o corpo $\mathbb{F}_{12}$ não existe; além disso, $12 \equiv 0 \pmod 4$, então a condição necessária de Bruck-Ryser-Chowla não se aplica. A existência de um plano projetivo de ordem 12 continua em aberto. Isso não demonstra que baralhos arbitrários de 157 cartas e 13 símbolos por carta sejam impossíveis.

### 5.5 Situação conhecida para ordens de 2 a 14

```mermaid
flowchart TD
    Start["Pergunta: Existe um plano projetivo finito de ordem n?<br/>(k = n + 1 pontos por reta; N = n^2 + n + 1 pontos e retas)"]
    CheckPP{"A ordem n é uma potência de primo?<br/>n = p^r (p primo, r >= 1)"}
    ConstructGF["[EXISTE — SIM]<br/>Construir PG(2, q) via coordenadas homogêneas sobre o corpo de Galois F_q!<br/>Exemplos: n=2 (7 cartas), n=3 (13), n=4 (21), n=5 (31),<br/>n=7 (Dobble: 57 cartas), n=8 (73), n=9 (91)"]
    CheckBRC{"Vale n ≡ 1 ou 2 (mod 4)?"}
    CheckSumSq{"n é soma de dois quadrados?<br/>n = a^2 + b^2"}
    RejectBRC["[NÃO EXISTE PLANO PROJETIVO]<br/>Excluído por Bruck-Ryser-Chowla.<br/>Exemplos: n=6 (também por Tarry), n=14, 21, 22, 30..."]
    Case10{"Vale n = 10?<br/>(10 = 1^2 + 3^2)"}
    Reject10["[NÃO EXISTE PLANO PROJETIVO]<br/>Lam, Thiel e Swiercz (1989); certificado SAT publicado em 2021.<br/>Não se refere a qualquer baralho de 111 cartas."]
    OpenProblem["[PROBLEMA ABERTO SEM SOLUÇÃO]<br/>Fronteira da conjectura da potência prima (PPC)!<br/>Menor ordem aberta: n = 12 (13 símbolos, 157 cartas),<br/>seguida por n = 15, 18, 20, 24, 26..."]

    Start --> CheckPP
    CheckPP -- "Sim" --> ConstructGF
    CheckPP -- "Não (n = 6, 10, 12, 14...)" --> CheckBRC
    CheckBRC -- "Sim" --> CheckSumSq
    CheckSumSq -- "Não" --> RejectBRC
    CheckSumSq -- "Sim (n = 10, 18, 26...)" --> Case10
    Case10 -- "Sim" --> Reject10
    Case10 -- "Não" --> OpenProblem
    CheckBRC -- "Não (n ≡ 0, 3 mod 4)" --> OpenProblem
```

| Ordem $n$ | Símbolos por carta $k = n+1$ | Cartas e símbolos $N = n^2+n+1$ | Existe? | Construção matemática ou prova de inexistência |
| :---: | :---: | :---: | :---: | :--- |
| <strong>$n = 2$</strong> | $3$ | <strong>$7$</strong> | <strong>Sim (único)</strong> | Primo $2$: menor plano projetivo <strong>plano de Fano $PG(2, 2)$</strong> |
| <strong>$n = 3, 4, 5$</strong> | $4, 5, 6$ | <strong>$13, 21, 31$</strong> | <strong>Sim (único)</strong> | Potências primas $3, 2^2, 5$: $PG(2, q)$ sobre $\mathbb{F}_q$ |
| <strong>$n = 6$</strong> | $7$ | $43$ | <strong>Não existe plano</strong> | $6 \equiv 2 \pmod 4$, $6 \neq a^2+b^2$. <strong>36 oficiais de Euler / Tarry (1900) / Bruck-Ryser (1949)</strong> |
| <strong>$n = 7$</strong> | <strong>$8$</strong> | <strong>$57$</strong> | <strong>Sim (único)</strong> | Primo $7$: $PG(2, 7)$ sobre $\mathbb{F}_7$. <strong>Dobble comercial (55 cartas na lata)</strong> |
| <strong>$n = 8, 9$</strong> | $9, 10$ | <strong>$73, 91$</strong> | <strong>Sim ($1$ e $4$ tipos)</strong> | Potências primas $2^3, 3^2$: para $n=9$ existem $PG(2,9)$ e três planos não desarguesianos: Hall, seu dual e Hughes |
| <strong>$n = 10$</strong> | $11$ | $111$ | <strong>Não existe plano</strong> | $10 = 1^2+3^2$, mas excluído por Lam et al. (1989) e certificado por SAT em 2021. |
| <strong>$n = 11, 13$</strong> | $12, 14$ | <strong>$133, 183$</strong> | <strong>Sim</strong> | Primos $11, 13$: $PG(2, 11)$ e $PG(2, 13)$ |
| <strong>$n = 12$</strong> | $13$ | $157$ | <strong>[Problema aberto]</strong> | $12 \equiv 0 \pmod 4$: Bruck-Ryser-Chowla inaplicável. <strong>Menor ordem em aberto!</strong> |
| <strong>$n = 14$</strong> | $15$ | $211$ | <strong>Não (impossível)</strong> | $14 \equiv 2 \pmod 4$ e $14 \neq a^2+b^2$. <strong>Descartado por Bruck-Ryser-Chowla</strong> |

As afirmações de inexistência acima referem-se a planos projetivos completos, não a toda coleção de cartas em que cada par compartilha exatamente um símbolo.

## Conclusão: a geometria na caixa de um jogo

A regra de correspondência do Dobble conecta um jogo simples à geometria projetiva finita e à combinatória. A construção de ordem 7 dá um plano completo com 57 cartas, enquanto a caixa comercial tem 55; não se deve presumir que o produto seja apenas esse plano com duas cartas removidas. As fórmulas de contagem, as construções sobre corpos finitos e os teoremas de inexistência mostram como um jogo leva a questões profundas da matemática discreta.

## Referências

- J.-C. Canonne, M. Fratu, L. Vermeiren, and E. Cartignies, “Spot It! Mathematics through computer vision”, *J3eA* 21:2028 (2022), [DOI](https://doi.org/10.1051/j3ea/20222028).
- C. W. H. Lam, L. Thiel e S. Swiercz, “The non-existence of finite projective planes of order 10”, *Canadian Journal of Mathematics* (1989), [DOI](https://doi.org/10.4153/CJM-1989-049-4).
- A. Bright et al., “A SAT-Based Resolution of Lam’s Problem”, *AAAI* (2021), [artigo](https://cdn.aaai.org/ojs/16483/16483-13-19977-1-2-20210518.pdf) e [certificado](https://zenodo.org/records/4310317).
- D. Betten, “The problem of Euler/Tarry revisited”, Beiträge zur Algebra und Geometrie / Contributions to Algebra and Geometry 62, 815–821 (2021), [DOI](https://doi.org/10.1007/s13366-020-00547-y).
- Universidade de Chicago, [notas sobre planos projetivos finitos](https://people.cs.uchicago.edu/~laci/DMmaxi.pdf).
