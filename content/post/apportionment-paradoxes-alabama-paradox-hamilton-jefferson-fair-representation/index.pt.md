---
title: "Mais Assentos no Total, Mas Menos um Assento para o Seu Estado? Os Paradoxos Matemáticos da Representação Proporcional"
description: "Do primeiro veto presidencial de George Washington em 1792 ao Teorema da Impossibilidade de Balinski-Young (1982), passando pelos paradoxos do Alabama, da população e dos novos estados, e pelos métodos dos divisores (Jefferson/D'Hondt, Adams, Webster/Sainte-Laguë, Huntington-Hill)."
slug: "apportionment-paradoxes-alabama-paradox-hamilton-jefferson-fair-representation"
date: "2026-10-14T02:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Matemática"
tags:
  - "Repartição de Assentos"
  - "Teoria da Escolha Social"
  - "Matemática Discreta"
  - "Paradoxo"
  - "Matemática"
math: true
draft: false
---

«Distribua de forma justa os assentos inteiros de um parlamento entre os estados (ou partidos políticos) proporcionalmente à sua população.»

Perante esta tarefa, quase toda a gente recorre à aritmética elementar das proporções e arredondamentos: divide-se a população total do país pelo número total de assentos para obter o «divisor padrão» (habitantes por assento) e divide-se a população de cada estado por esse divisor. Como surgem números decimais como $7{,}73$ ou $1{,}36$ assentos, atribui-se primeiro a cada estado a sua parte inteira ($7$ e $1$) e distribuem-se os assentos restantes um a um aos estados com os maiores restos decimais ($,73$, $,36$, etc.). Poderia existir um método mais natural e inquestionavelmente justo?

Contudo, em 1880, Charles W. Seaton, funcionário-chefe do Gabinete do Censo dos Estados Unidos, descobriu um pesadelo matemático ao calcular a distribuição da Câmara dos Representantes com este mesmo método (o <strong>método de Hamilton</strong> ou <strong>método dos maiores restos / Hare-Niemeyer</strong>): quando o tamanho total da Câmara foi <strong>aumentado em apenas um assento</strong>, passando de $299$ para $300$ assentos — sem que a população de nenhum estado mudasse —, o estado do <strong>Alabama viu a sua bancada cair de $8$ assentos para $7$ assentos</strong>!

Aumentar o total de assentos reduziu a parcela de um estado: este <strong>Paradoxo do Alabama</strong> foi seguido pelo <strong>Paradoxo da População</strong> (um estado cuja população cresce mais depressa perde um assento para outro que cresce mais devagar) e pelo <strong>Paradoxo dos Novos Estados</strong> (a entrada de um novo estado, acompanhado pelos seus assentos proporcionais, altera a distribuição entre estados existentes). Em 1982, <strong>Michel Balinski</strong> e <strong>H. Peyton Young</strong> demonstraram o célebre <strong>Teorema da Impossibilidade de Balinski-Young</strong>: em geral, não se pode garantir ao mesmo tempo a Regra da Quota e a monotonia populacional.

---

## 1. A Crise Constitucional de 1792: Hamilton contra Jefferson e o Primeiro Veto Presidencial

O Artigo I, Secção 2 da Constituição dos EUA de 1787 determinava que os representantes fossem repartidos entre os estados «segundo os seus respetivos números», não excedendo um por cada $30.000$ habitantes. Após o primeiro censo de 1790 ($P = 3.615.920$ habitantes em $15$ estados), o Congresso aprovou uma lei fixando a Câmara em $H = 120$ assentos (divisor padrão $D = P/H = 30.132{,}67$).

O Secretário do Tesouro, <strong>Alexander Hamilton</strong>, propôs o <strong>método dos maiores restos (método de Hamilton)</strong>: atribuir primeiro $\lfloor p_i / D \rfloor$ assentos ($112$ no total) e entregar os $R = 8$ assentos restantes aos $8$ estados com maiores partes fracionárias. O Secretário de Estado, <strong>Thomas Jefferson</strong>, e o Presidente <strong>George Washington</strong> (ambos da Virgínia) opuseram-se veementemente: além de prejudicar a Virgínia, os pequenos estados arredondados para cima — como o Delaware ($55.540$ habitantes, $2$ assentos) — ficavam com <strong>um deputado por cada $27.770$ habitantes</strong>, violando o teto constitucional de $30.000$!

Jefferson propôs como alternativa o <strong>método de Jefferson</strong>: escolher um divisor comum $x$ (por exemplo, $x = 33.000$) e arredondar sempre para baixo ($a_i = \lfloor p_i / x \rfloor$), ajustando $x$ até que a soma seja $H$. O método é conhecido também como método D'Hondt, em homenagem ao jurista Victor D'Hondt. Em <strong>5 de abril de 1792</strong>, George Washington exerceu o <strong>primeiro veto presidencial da história dos Estados Unidos</strong> contra a lei de Hamilton — desencadeado por uma disputa sobre <strong>algoritmos matemáticos de arredondamento</strong>!

---

## 2. Formulação Matemática e a Regra da Quota (Quota Rule)

Sejam $s \ge 2$ estados com vetor populacional $\mathbf{p} = (p_1, \dots, p_s)$, população total $P = \sum_{i=1}^s p_i$ e um parlamento de $H \in \mathbb{Z}_{>0}$ assentos. O <strong>divisor padrão $D$</strong> e a <strong>quota exata $q_i$</strong> do estado $i$ são:

$$D = \frac{P}{H}, \qquad q_i = \frac{p_i}{D} = H \cdot \frac{p_i}{P}, \qquad \sum_{i=1}^s q_i = H$$

Ao arredondar o número real $q_i$ para um inteiro $a_i \in \mathbb{Z}_{\ge 0}$ ($\sum_{i=1}^s a_i = H$), o axioma mínimo de justiça exige que cada estado receba a sua <strong>quota inferior $\lfloor q_i \rfloor$</strong> ou a sua <strong>quota superior $\lceil q_i \rceil$</strong>. Esta é a <strong>Regra da Quota (Quota Rule)</strong>:

$$\lfloor q_i \rfloor \le a_i \le \lceil q_i \rceil \quad (\forall i \in \{1, 2, \dots, s\})$$

O <strong>método de Hamilton (maiores restos / Hare-Niemeyer)</strong> decompõe $q_i = \lfloor q_i \rfloor + r_i$ com $r_i \in [0, 1)$, atribui $\lfloor q_i \rfloor$ assentos e distribui os $R = H - \sum \lfloor q_i \rfloor = \sum r_i$ assentos sobrantes aos $R$ estados com maiores restos $r_i$:

$$q_i = \lfloor q_i \rfloor + r_i \quad (0 \le r_i < 1), \qquad R = H - \sum_{i=1}^s \lfloor q_i \rfloor = \sum_{i=1}^s r_i \in \{0, 1, \dots, s-1\}$$

$$a_i = \begin{cases} \lfloor q_i \rfloor + 1 & (r_i \text{ está entre os } R \text{ maiores restos}) \\ \lfloor q_i \rfloor & (\text{caso contrário}) \end{cases}$$

Por construção, o método de Hamilton <strong>cumpre a Regra da Quota em $100\%$ dos casos</strong>.

---

## 3. Algoritmo do Método de Hamilton (Maiores Restos / Hare-Niemeyer)

O método de Hamilton também é conhecido como método dos maiores restos ou método Hare-Niemeyer, nome adotado quando Thomas Hare e Horst Niemeyer redescobriram o procedimento no contexto da representação proporcional europeia. O algoritmo tem três etapas:

1. Calcular a quota exata $q_i=H(p_i/P)$ de cada estado e separá-la em parte inteira e resto: $q_i=\lfloor q_i\rfloor+r_i$, com $0\le r_i<1$.
2. Atribuir primeiro as quotas inferiores e calcular os assentos restantes:

$$R=H-\sum_{i=1}^s\lfloor q_i\rfloor=\sum_{i=1}^s r_i, \qquad 0\le R\le s-1$$

3. Selecionar os $R$ maiores restos e acrescentar um assento a cada estado selecionado:

$$a_i=\begin{cases}\lfloor q_i\rfloor+1 & (r_i \text{ está entre os } R \text{ maiores restos})\\\lfloor q_i\rfloor & (\text{caso contrário})\end{cases}$$

Assim, cada estado recebe a sua quota inferior ou esta mais um assento, pelo que o método cumpre sempre a Regra da Quota. Em 1850, o Congresso dos EUA adotou-o oficialmente como <strong>método de Vinton</strong>, em homenagem ao deputado Samuel Vinton. Parecia que a Regra da Quota resolveria definitivamente o problema, mas as paradoxos revelaram as limitações estruturais do método.

---

## 4. Anatomia Completa dos Três Grandes Paradoxos de Repartição

Entre 1880 e 1907, os dados reais do censo norte-americano revelaram três paradoxos devastadores no método de Hamilton:

```mermaid
flowchart TD
    H["Método de Hamilton (Maiores Restos / Hare-Niemeyer)<br/>Garante a 100% a Regra da Quota ⌊q_i⌋ ≤ a_i ≤ ⌈q_i⌉"]
    P1["1. Paradoxo do Alabama (1880)<br/>Aumenta o total de assentos H, mas um estado perde um assento<br/>(Violação da Monotonia da Câmara)"]
    P2["2. Paradoxo da População (1900)<br/>Um estado que cresce mais rápido perde um assento para outro mais lento<br/>(Violação da Monotonia Populacional)"]
    P3["3. Paradoxo dos Novos Estados (1907)<br/>A entrada de um novo estado com os seus assentos justos inverte assentos entre estados existentes<br/>(Violação da Consistência)"]
    CAUSE["Causa matemática: A quota exata q_i = H·(p_i/P) avança a uma velocidade proporcional<br/>ao peso p_i/P do estado, fazendo os restos r_i dos grandes estados ultrapassarem os pequenos"]

    H --> P1
    H --> P2
    H --> P3
    P1 --> CAUSE
    P2 --> CAUSE
    P3 --> CAUSE
```

### 4.1 O Paradoxo do Alabama (1880) e Prova Numérica com 3 Estados ($H = 10 \to 11$)

Após o censo de 1880, Charles W. Seaton, funcionário-chefe do Gabinete do Censo dos EUA, calculou a distribuição para tamanhos da Câmara entre $275$ e $350$. A comparação entre $H=299$ e $H=300$ revelou o paradoxo:

| Estado | Quota exata ($H=299$) | Assentos ($H=299$) | Quota exata ($H=300$) | Assentos ($H=300$) | Variação |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Alabama | $7{,}646$ (resto $0{,}646$) | $8$ | $7{,}671$ (resto $0{,}671$) | $7$ | $-1$ |
| Texas | $9{,}640$ (resto $0{,}640$) | $9$ | $9{,}672$ (resto $0{,}672$) | $10$ | $+1$ |
| Illinois | $18{,}640$ (resto $0{,}640$) | $18$ | $18{,}702$ (resto $0{,}702$) | $19$ | $+1$ |

Com $H=299$, o Alabama obteve o assento residual: seu resto $0{,}646$ superava ligeiramente os do Texas e de Illinois. Ao acrescentar um assento, as quotas avançaram à velocidade das proporções populacionais. Texas e Illinois ultrapassaram o resto do Alabama; este perdeu um assento apesar de a Câmara ter crescido.

Vejamos também um modelo exato de $3$ estados ($P = 1000$):

| Estado | População $p_i$ | Quota $q_i$ ($H=10$) | Piso $\lfloor q_i \rfloor$ e resto $r_i$ ($H=10$) | <strong>Assentos $a_i$ ($H=10$)</strong> | Quota $q_i'$ ($H=11$) | Piso $\lfloor q_i' \rfloor$ e resto $r_i'$ ($H=11$) | <strong>Assentos $a_i'$ ($H=11$)</strong> |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| <strong>Estado A</strong> | $433$ | $4{,}330$ | $4$ ($r_A = 0{,}330$: 2.º) | <strong>$4$ assentos</strong> | $4{,}763$ | $4$ ($r_A' = \mathbf{0{,}763}$: 1.º) | <strong>$5$ assentos</strong> ($+1$) |
| <strong>Estado B</strong> | $431$ | $4{,}310$ | $4$ ($r_B = 0{,}310$: 3.º) | <strong>$4$ assentos</strong> | $4{,}741$ | $4$ ($r_B' = \mathbf{0{,}741}$: 2.º) | <strong>$5$ assentos</strong> ($+1$) |
| <strong>Estado C</strong> | $136$ | $1{,}360$ | $1$ ($r_C = \mathbf{0{,}360}$: 1.º) | <strong>$2$ assentos</strong> | $1{,}496$ | $1$ ($r_C' = 0{,}496$: 3.º) | <strong>$1$ assento</strong> (<strong>$-1$</strong>) |
| <strong>Total</strong> | <strong>$1000$</strong> | <strong>$10{,}000$</strong> | Soma pisos $= 9$ ($R=1$) | <strong>$10$ assentos</strong> | <strong>$11{,}000$</strong> | Soma pisos $= 9$ ($R'=2$) | <strong>$11$ assentos</strong> |

Quando $H$ sobe de $10$ para $11$, os grandes estados A e B avançam $+0{,}433$ e $+0{,}431$ contra apenas $+0{,}136$ do pequeno Estado C: os seus restos ($0{,}763$ e $0{,}741$) ultrapassam $r_C' = 0{,}496$, e o Estado C cai de <strong>$2$ assentos para $1$ assento</strong> (violação da <strong>Monotonia da Câmara</strong>).

### 4.2 O Paradoxo da População (1900)

Entre 1890 e 1900, a Virgínia cresceu cerca de $12{,}0\%$, contra $5{,}0\%$ no Maine. Ainda assim, na distribuição da Câmara com $H=386$, a Virgínia perdeu um assento (de $10$ para $9$), enquanto o Maine ganhou um (de $3$ para $4$).

No modelo de três estados, com $H=10$ e população total constante em $1000$, os estados começam com populações $(427,435,138)$ e quotas $(4{,}270,4{,}350,1{,}380)$. A distribuição inicial é $(4,4,2)$, pois o resto de C, $0{,}380$, é o maior. Depois, as populações passam a $(385,465,150)$: A cai $9{,}84\%$, B cresce $6{,}90\%$ e C cresce $8{,}70\%$.

| Estado | População inicial | Quota inicial (resto) | Assentos iniciais | Crescimento | População posterior | Quota posterior (resto) | Assentos posteriores | Variação |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| A | $427$ | $4{,}270$ ($0{,}270$) | $4$ | $-9{,}84\%$ | $385$ | $3{,}850$ ($0{,}850$) | $4$ | $0$ |
| B | $435$ | $4{,}350$ ($0{,}350$) | $4$ | $+6{,}90\%$ | $465$ | $4{,}650$ ($0{,}650$) | $5$ | $+1$ |
| C | $138$ | $1{,}380$ ($0{,}380$) | $2$ | $+8{,}70\%$ | $150$ | $1{,}500$ ($0{,}500$) | $1$ | $-1$ |
| Total | $1000$ | $10{,}000$ (1 assento residual) | $10$ | — | $1000$ | $10{,}000$ (2 assentos residuais) | $10$ | — |

As novas quotas têm restos $(0{,}850,0{,}650,0{,}500)$, e a distribuição torna-se $(4,5,1)$. Embora C cresça mais depressa do que B, perde um assento para B: a razão populacional entre C e B melhora, mas a quota absoluta de B aumenta mais.

### 4.3 O Paradoxo dos Novos Estados (1907)

Em 1907, Oklahoma entrou na União com cinco assentos, elevando a Câmara de $386$ para $391$. Na recalculação, Nova Iorque perdeu um assento para o Maine, embora as populações dos estados existentes não tivessem mudado.

Considere dois estados com $P=1000$, $H=10$, $p_A=842$ e $p_B=158$. As quotas são $8{,}420$ e $1{,}580$, resultando em $(8,2)$. Acrescenta-se C, com população $165$ e dois assentos, logo $P'=1165$ e $H'=12$:

| Estado | População | Quota inicial | Assentos iniciais | Quota após a entrada de C | Resto novo | Assentos novos |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| A | $842$ | $8{,}420$ | $8$ | $8{,}673$ | $0{,}673$ | $9$ |
| B | $158$ | $1{,}580$ | $2$ | $1{,}627$ | $0{,}627$ | $1$ |
| C (novo) | $165$ | — | — | $1{,}700$ | $0{,}700$ | $2$ |
| Total | $1000 \to 1165$ | $10 \to 12$ | $10$ | $12{,}000$ | $2$ assentos residuais | $12$ |

O divisor padrão cai de $100$ para $1165/12 \approx 97{,}083$, multiplicando as quotas dos estados antigos por cerca de $1{,}03004$. A quota de A aumenta $0{,}253$, contra $0{,}047$ para B. O resto de A ultrapassa o de B, que perde um assento para A apesar de não ter havido mudança populacional entre os estados antigos. É o Paradoxo dos Novos Estados, uma violação da consistência.

---

## 5. Teoria Unificada dos Métodos dos Divisores (Maiores Médias) e Funções Marco $d(n)$

Os <strong>métodos dos divisores</strong> dividem cada população $p_i$ por um divisor comum ajustável $x > 0$ e arredondam o quociente $q = p_i / x$ através de uma <strong>função marco (Signpost Function) $d(n) \in [n, n+1]$</strong>:

$$[q]_d = n \iff d(n-1) < q < d(n), \qquad a_i = \left[\frac{p_i}{x}\right]_d, \qquad \sum_{i=1}^s a_i = H$$

Define-se $d(-1)=0$. Quando $q=d(n)$ coincide com a fronteira, o resultado pode ser $n$ ou $n+1$, conforme a regra de desempate adotada.

Isolando $x$ em $d(a_i - 1) \le p_i / x \le d(a_i)$, obtém-se a <strong>equivalência exata com o método das maiores médias (valores de prioridade)</strong>:

$$\frac{p_i}{d(a_i)} < x < \frac{p_i}{d(a_i - 1)}$$

O valor de prioridade para o estado $i$ receber o assento $(n+1)$ é:

$$\text{Priority}(i, n) = \frac{p_i}{d(n)}$$

Atribuir os $H$ assentos equivale exatamente a entregá-los aos $H$ maiores <strong>valores de prioridade $\text{Priority}(i, n) = \frac{p_i}{d(n)}$</strong>. Como a ordenação global não muda quando $H$ aumenta e a razão de prioridades verifica:

$$\frac{p_i'}{p_j'} \ge \frac{p_i}{p_j} \implies \frac{p_i' / d(n)}{p_j' / d(m)} = \frac{p_i'}{p_j'} \cdot \frac{d(m)}{d(n)} \ge \frac{p_i}{p_j} \cdot \frac{d(m)}{d(n)} = \frac{p_i / d(n)}{p_j / d(m)}$$

<strong>todos os métodos dos divisores são totalmente imunes aos três paradoxos!</strong>

### Comparação dos Cinco Métodos dos Divisores Históricos

| Nome do Método (Designação Eleitoral) | Autores e Ano | Função Marco $d(n)$ | Sucessão de Divisores $d(0), d(1), d(2), \dots$ | Assentos Mín. | Viés de Dimensão e Critério de Otimização | Risco face à Regra da Quota |
| :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| <strong>1. Método de Jefferson</strong> (<strong>D'Hondt</strong>) | Jefferson (1792)<br/>D'Hondt (1878) | $n + 1$ (Piso $\lfloor q \rfloor$) | $1, 2, 3, 4, \dots$ | $0$ assentos | <strong>Favorece fortemente grandes estados/partidos</strong> | Viola a <strong>quota superior</strong> ($a_i > \lceil q_i \rceil$) |
| <strong>2. Método de Webster</strong> (<strong>Sainte-Laguë</strong>) | Webster (1832)<br/>Sainte-Laguë (1910) | $n + 0{,}5$ (Média Aritmética) | $0{,}5, \; 1{,}5, \; 2{,}5, \dots$ (ou $1, 3, 5, \dots$) | $0$ assentos | <strong>Totalmente neutro (sem viés de dimensão)</strong> | Pode violar (raramente) as quotas superior e inferior |
| <strong>3. Huntington-Hill</strong> (<strong>Proporções Iguais</strong>) | Hill (1911)<br/>Huntington (1921) | $\sqrt{n(n+1)}$ (Média Geométrica) | $0, \sqrt{2}, \sqrt{6}, \sqrt{12}, \dots$ | $1$ assento | Minimiza a desigualdade relativa $T_{ij}$; <strong>Câmara dos EUA desde 1941</strong> | Pode violar as quotas superior e inferior |
| <strong>4. Método de Dean</strong> (<strong>Média Harmónica</strong>) | J. Dean (1832) | $\frac{2n(n+1)}{2n+1}$ (Média Harmónica) | $0, \frac{4}{3}, \frac{12}{5}, \frac{24}{7}, \dots$ | $1$ assento | Minimiza a diferença absoluta de habitantes por assento $p_i/a_i$ | Pode violar as quotas superior e inferior |
| <strong>5. Método de Adams</strong> (<strong>Menores Divisores</strong>) | J. Q. Adams (1832) | $n$ (Teto $\lceil q \rceil$) | $0, 1, 2, 3, \dots$ | $1$ assento | <strong>Favorece fortemente pequenos estados</strong> | Viola a <strong>quota inferior</strong> ($a_i < \lfloor q_i \rfloor$) |

Pela desigualdade clássica entre as médias aritmética, geométrica e harmónica (AM-GM-HM):

$$T_{ij} = \frac{a_i / p_i}{a_j / p_j} - 1, \qquad d(n) = \sqrt{n(n+1)}$$

$$n < \underbrace{\frac{2n(n+1)}{2n+1}}_{\text{Dean (HM)}} < \underbrace{\sqrt{n(n+1)}}_{\text{Huntington-Hill (GM)}} < \underbrace{n + 0.5}_{\text{Webster (AM)}} < n + 1$$

---

## 6. O Teorema da Impossibilidade de Balinski-Young (1982)

### 6.1 Até o método de Webster viola a Regra da Quota

Mesmo o <strong>método de Webster / Sainte-Laguë ($d(n) = n + 0{,}5$, arredondamento padrão ao inteiro mais próximo)</strong> viola tanto a quota inferior como a quota superior:
1. <strong>Violação da quota inferior ($H = 10, P = 1000$)</strong>: Seja um grande Estado A ($p_A = 832 \implies q_A = 8{,}320$, quota inferior <strong>$8$ assentos</strong>) e três pequenos estados B, C, D ($p_i = 56 \implies q_i = 0{,}560$). Com o divisor $x = 111$, os três pequenos estados obtêm $56/111 \approx 0{,}5045 > 0{,}5$ e sobem para $1$ assento cada ($3$ no total), enquanto o Estado A obtém $832/111 \approx 7{,}4955 < 7{,}5$ e é arredondado para baixo para <strong>$7$ assentos</strong> — violando a sua quota inferior de $8$ assentos!
2. <strong>Violação da quota superior ($H = 10, P = 1000$)</strong>: Seja um grande Estado A ($p_A = 795 \implies q_A = 7{,}950$, quota superior <strong>$8$ assentos</strong>) e cinco pequenos estados B–F ($p_i = 41 \implies q_i = 0{,}410$). Com $x = 83$, os cinco pequenos estados obtêm $41/83 \approx 0{,}4940 < 0{,}5$ ($0$ assentos), enquanto o Estado A obtém $795/83 \approx 9{,}5783 > 9{,}5$ e recebe todos os <strong>$10$ assentos</strong> — ultrapassando em $2$ assentos a sua quota superior!

### 6.2 Enunciado e ideia da prova

Em 1982, Balinski e Young provaram o seu resultado definitivo:
- <strong>Teorema 1 (Caracterização dos métodos dos divisores)</strong>: Um método de repartição anónimo, homogéneo, consistente e definido para todos os problemas de repartição satisfaz a <strong>monotonia populacional</strong> se e só se for um <strong>método dos divisores</strong>.
- <strong>Teorema 2 (Teorema da Impossibilidade de Balinski-Young, 1982)</strong>: Para $s \ge 4$ estados e $H \ge 7$ assentos, <strong>não existe nenhum método de repartição que satisfaça simultaneamente a monotonia populacional e a Regra da Quota ($\lfloor q_i \rfloor \le a_i \le \lceil q_i \rceil$)</strong>.

Ao ajustar o divisor comum $x$, todas as quotas exatas são multiplicadas pelo mesmo fator $\lambda = D/x$ ($p_i/x = \lambda q_i$), pelo que o desvio absoluto $\Delta q_A = |1 - \lambda| q_A$ de um estado grande cresce proporcionalmente ao seu tamanho $q_A$, cruzando inevitavelmente fronteiras inteiras.

O argumento combina as duas conclusões. Se se exige monotonia populacional sob as hipóteses do Teorema 1, restam os métodos dos divisores. Para conservar $H$, várias unidades pequenas perto de um marco podem obrigar o divisor comum $x$ a subir acima do divisor padrão $D=P/H$. Todas as quotas ajustadas passam a ser $p_i/x = q_i(D/x)$: a redução é proporcional, mas a perda absoluta $\Delta q_i = q_i(1-D/x)$ é maior para um estado cuja quota é grande. Assim, uma unidade grande pode cair abaixo da quota inferior mesmo quando as pequenas ainda conservam os seus assentos. Na situação oposta, o divisor pode cair abaixo de $D$ e a quota de uma unidade grande ultrapassar a quota superior. É essa incompatibilidade entre preservar razões e limitar desvios inteiros que impede satisfazer ambas as exigências em todos os casos.

```mermaid
flowchart TD
    GOAL["Requisitos para uma repartição ideal"]
    AXIOM1["Monotonia populacional<br/>Crescer mais não deve custar assentos"]
    AXIOM2["Regra da Quota<br/>⌊q_i⌋ ≤ a_i ≤ ⌈q_i⌉"]
    THM1["Caracterização: sob anonimato, homogeneidade e consistência,<br/>a monotonia populacional implica um método dos divisores"]
    THM2["Limite estrutural: o divisor comum pode deslocar a quota<br/>de estados grandes para além do intervalo permitido"]
    IMPOSS["Balinski–Young (1982): para s ≥ 4 e H ≥ 7,<br/>não se podem garantir os dois requisitos em todos os casos"]
    GOAL --> AXIOM1
    GOAL --> AXIOM2
    AXIOM1 --> THM1 --> THM2
    AXIOM2 --> THM2 --> IMPOSS
```

O resultado de Balinski e Young também separa monotonia populacional de monotonia da Câmara. Em 1975, eles construíram um método de quota que satisfaz a Regra da Quota e evita o Paradoxo do Alabama, mas que ainda pode apresentar o Paradoxo da População. Evitar um tipo de paradoxo não elimina os demais.

---

## 7. Em diálogo com o Teorema da Impossibilidade de Arrow

O Teorema da Impossibilidade de Balinski–Young (1982) é frequentemente comparado ao Teorema da Impossibilidade de Arrow (1951), da teoria da escolha social:

- <strong>Arrow, agregação de preferências</strong>: com três ou mais alternativas, não existe uma regra de ordenação coletiva que satisfaça simultaneamente condições como eficiência de Pareto, independência de alternativas irrelevantes e não ditadura.
- <strong>Balinski–Young, repartição proporcional</strong>: não se pode satisfazer simultaneamente a Regra da Quota e a monotonia populacional em todos os problemas de repartição do âmbito do teorema.

Esses resultados não tornam a justiça matemática inútil. Mostram que diferentes critérios de justiça entram em conflito e que o desenho institucional precisa explicitar quais compromissos aceita.

1. <strong>Priorizar a Regra da Quota (Hamilton / maiores restos)</strong>: é uma escolha atraente quando o total de assentos está fixado e importa manter cada estado dentro da sua quota inferior e superior.
2. <strong>Priorizar a monotonia e evitar os paradoxos (métodos dos divisores)</strong>: é útil quando populações ou o total de assentos mudam. Os métodos dos divisores evitam os paradoxos discutidos, embora o Teorema de Balinski–Young mostre que eles não garantem a Regra da Quota em todos os casos. Entre eles, Jefferson/D'Hondt tende a favorecer estados ou partidos maiores; Webster/Sainte-Laguë procura neutralidade em relação ao tamanho; Huntington–Hill minimiza uma medida de desigualdade relativa e é usado na Câmara dos Representantes dos EUA; Adams protege a representação dos menores.

O mesmo tipo de problema aparece sempre que proporções contínuas precisam ser convertidas em unidades inteiras com uma soma fixa: distribuição de recursos computacionais, pessoal entre departamentos, contribuições ou direitos de voto. Por trás de uma divisão e de um arredondamento há escolhas matemáticas e políticas sobre o que significa repartir de forma justa.
