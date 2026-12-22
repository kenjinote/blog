---
title: "Por que misturar amostras encontra positivos em menos testes: A matemática do Group Testing e da busca combinatória"
description: "Uma exploração matemática rigorosa do Group Testing e da busca combinatória: do pooling em duas etapas de Robert Dorfman (1943) e do limite inferior de Shannon ao problema das 12 moedas, matrizes disjuntas de Kautz-Singleton, códigos de Reed-Solomon e sensoriamento comprimido (Compressed Sensing)."
slug: "group-testing-combinatorial-search-dorfman-pooling-disjunct-matrices-information-theory"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Matemática e Ciência da Computação"
tags:
  - "Combinatorics"
  - "Information Theory"
  - "Group Testing"
  - "Algorithms"
  - "Mathematics"
math: true
draft: false
---

Imagine que exatamente uma pessoa infectada esteja entre $1.000$ pessoas. Quantos testes são necessários para identificar essa pessoa com $100\%$ de certeza?

A resposta intuitiva seria testar cada pessoa separadamente, totalizando $1.000$ testes. Porém, a matemática e a teoria da informação mostram que, se misturarmos amostras para perguntar “esta mistura contém pelo menos uma amostra positiva?”, uma busca adaptativa por divisão binária precisa de apenas $10$ testes. Mesmo que o padrão de mistura seja fixado de antemão e todos os testes sejam feitos ao mesmo tempo, algumas dezenas de testes podem identificar a pessoa positiva.

Esse método está na interseção entre probabilidade, matemática discreta, teoria dos códigos e teoria da informação. A área é conhecida como <strong>Group Testing (testagem em grupo)</strong> e <strong>busca combinatória (Combinatorial Search)</strong>. Este artigo percorre sua estrutura desde o método de Robert Dorfman, em 1943, e os limites de Shannon até o problema das 12 moedas, os algoritmos de Hwang, as matrizes $d$-disjuntas de Kautz-Singleton, construções Reed-Solomon, Compressed Sensing e P-BEST.

---

## 1. A descoberta de 1943: pooling em duas etapas de Robert Dorfman

### 1.1 Segunda Guerra Mundial e o gargalo do teste de Wassermann

A história matemática do Group Testing começa em dezembro de 1943, quando o estatístico americano <strong>Robert Dorfman</strong> publicou na *The Annals of Mathematical Statistics* o artigo de seis páginas *"The Detection of Defective Members of Large Populations"*.

Durante a Segunda Guerra Mundial, o Exército dos Estados Unidos precisava rastrear sífilis em milhões de recrutas com o teste de sangue de Wassermann. Como a prevalência $p$ era baixa (aproximadamente $0{,}01$ a $0{,}001$), mais de $99\%$ dos testes individuais serviam apenas para confirmar resultados negativos.

Dorfman propôs dividir as $N$ pessoas em grupos disjuntos, ou pools, de tamanho $k$.

### 1.2 Algoritmo de Dorfman em duas etapas

Suponha que cada pessoa seja positiva de forma independente com probabilidade $p$ e negativa com $q=1-p$.

1. <strong>Etapa 1 (teste do pool)</strong>: misture as $k$ amostras e teste a mistura uma vez.
   - Se o pool for negativo, um teste confirma que todas as $k$ pessoas são negativas.
   - Se o pool for positivo, há pelo menos uma pessoa positiva e é necessária a segunda etapa.
2. <strong>Etapa 2 (testes individuais)</strong>: teste separadamente as $k$ amostras originais do pool positivo. O total para esse pool será $1+k$ testes.

```mermaid
flowchart TD
    A["Dividir N amostras em pools disjuntos de tamanho k"] --> B["Etapa 1: testar a mistura das k amostras"]
    B --> C{"Resultado do teste do pool?"}
    C -- "Negativo: probabilidade (1 - p)^k" --> D["As k pessoas são confirmadas negativas<br/>(1 teste no total)"]
    C -- "Positivo: probabilidade 1 - (1 - p)^k" --> E["Etapa 2: testar individualmente as k pessoas<br/>(1 + k testes no total)"]
```

### 1.3 Número esperado de testes e tamanho ótimo do pool $k^*$

A probabilidade de todas as $k$ pessoas serem negativas é $(1-p)^k$. Assim, o número esperado de testes por pool é:

$$\mathbb{E}[T_{\text{pool}}]=1\cdot(1-p)^k+(1+k)\left[1-(1-p)^k\right]=1+k\left[1-(1-p)^k\right]$$

Dividindo por $k$, obtemos o número esperado de testes por pessoa:

$$f(k)=\frac{\mathbb{E}[T]}{N}=\frac{1}{k}+1-(1-p)^k$$

Para $p\ll1$ e $kp\ll1$, a aproximação de Taylor $(1-p)^k\approx1-kp$ resulta em:

$$f(k)\approx\frac{1}{k}+kp$$

O primeiro termo é o custo do teste inicial do pool por pessoa; o segundo aproxima o custo dos testes individuais adicionais. Tratando $k$ como variável contínua e igualando a derivada a zero:

$$\frac{d}{dk}\left(\frac{1}{k}+kp\right)=-\frac{1}{k^2}+p=0\implies k^*\approx\frac{1}{\sqrt{p}}$$

Nesse tamanho ótimo, o custo mínimo esperado por pessoa é:

$$\frac{\mathbb{E}[T]_{\min}}{N}\approx2\sqrt{p}$$

> [!TIP]
> <strong>A lei da raiz quadrada de Dorfman e o refinamento de Finucan</strong>: Incluindo o termo de segunda ordem $(1-p)^k\approx1-kp+\frac{k(k-1)}{2}p^2$, a aproximação de Finucan (1964) para o ótimo inteiro é $k^*\approx1/\sqrt{p}+1/2$.

### 1.4 Exemplos numéricos da redução de testes

- Para $p=0{,}01$ ($1\%$), o tamanho ótimo aproximado é $10$ e o ótimo inteiro exato é $11$. O custo esperado é $0{,}1956$ teste por pessoa, ou cerca de $196$ testes para $1.000$ pessoas: redução de $80{,}4\%$.
- Para $p=0{,}0001$ ($0{,}01\%$), o tamanho aproximado é $100$ (ótimo inteiro exato $101$); o custo é cerca de $0{,}02$ teste por pessoa, uma redução de $98\%$.

| Prevalência $p$ | Proporção positiva | Tamanho assintótico $1/\sqrt{p}$ | Ótimo exato $k^*$ | Testes esperados/pessoa | Testes por $1.000$ pessoas | Redução |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| $0{,}10$ | $1$ em $10$ | $3{,}16$ | $4$ | $0{,}5939$ | $594$ | $40{,}6\%$ |
| $0{,}05$ | $1$ em $20$ | $4{,}47$ | $5$ | $0{,}4262$ | $426$ | $57{,}4\%$ |
| $0{,}01$ | $1$ em $100$ | $10{,}0$ | $11$ | $0{,}1956$ | $196$ | <strong>$80{,}4\%$</strong> |
| $0{,}001$ | $1$ em $1.000$ | $31{,}6$ | $32$ | $0{,}0628$ | $63$ | <strong>$93{,}7\%$</strong> |
| $0{,}0001$ | $1$ em $10.000$ | $100{,}0$ | $101$ | $0{,}01995$ | $20$ | <strong>$98{,}0\%$</strong> |

Em 1957, Andrew Sterrett aperfeiçoou a segunda etapa: em um pool positivo, teste as amostras individualmente até encontrar a primeira positiva; depois, reúna as amostras ainda não testadas em um minipool. Se ele for negativo, basta mais um teste. Para prevalências baixas, o custo assintótico cai de $2\sqrt{p}$ para aproximadamente $\sqrt{2p}\approx1{,}414\sqrt{p}$ testes por pessoa.

---

## 2. Limites inferiores da teoria da informação

Até que ponto qualquer algoritmo pode reduzir o número de testes? A combinatória e a teoria da informação impõem limites fundamentais.

### 2.1 Limite combinatório de contagem

Suponha que exatamente $d$ entre $N$ amostras sejam positivas, ou seja, que o conjunto desconhecido $S\subset[N]$ tenha tamanho $d$. Há $\binom{N}{d}$ conjuntos possíveis. Cada teste pergunta se um subconjunto $Q$ contém ao menos um positivo e retorna apenas um bit. Assim, $T$ testes geram no máximo $2^T$ sequências de resultados. Para identificar o conjunto sem erro, é necessário:

$$2^T\ge\binom{N}{d}\implies T\ge\log_2\binom{N}{d}$$

Se houver no máximo $d$ positivos, existem $\sum_{i=0}^{d}\binom{N}{i}$ estados possíveis. Para $d\ll N$, a escala assintótica é:

$$T\ge\log_2\binom{N}{d}=d\log_2\frac{N}{d}+O(d)$$

### 2.2 Limite de entropia de Shannon no modelo probabilístico

Se cada pessoa for positiva de forma independente com probabilidade $p$, o vetor de estado $\mathbf{X}=(X_1,\ldots,X_N)$ contém variáveis Bernoulli independentes. Sua entropia total é:

$$H(\mathbf{X})=\sum_{i=1}^{N}H(X_i)=N H_2(p),\qquad H_2(p)=-p\log_2p-(1-p)\log_2(1-p)$$

Um teste binário fornece no máximo um bit de informação. Portanto, uma reconstrução sem erro deve satisfazer:

$$\mathbb{E}[T]\ge N H_2(p)\implies\frac{\mathbb{E}[T]}{N}\ge H_2(p)$$

Para $p\ll1$, a expansão da entropia é:

$$H_2(p)\approx p\log_2\frac{1}{p}+\frac{p}{\ln2}$$

Substituindo $d=Np$, o termo principal volta a ser $d\log_2(N/d)$. Se uma pequena probabilidade de erro for tolerada, a desigualdade de Fano fornece um limite próximo.

> [!IMPORTANT]
> <strong>Diferença entre Dorfman e o limite de informação</strong>: Para $N=1.000$ e um positivo ($d=1$, $p=0{,}001$), os testes individuais exigem $1.000$ exames. O método de Dorfman precisa de aproximadamente $2\sqrt{Nd}\approx63$, enquanto o limite de contagem exige apenas $\lceil\log_2\binom{1000}{1}\rceil=10$. Mais etapas adaptativas ou um projeto não adaptativo melhor podem reduzir essa diferença.

---

## 3. Group Testing adaptativo e projetos não adaptativos

### 3.1 Busca binária e divisão generalizada de Hwang

No <strong>Group Testing adaptativo</strong>, cada pool é escolhido conforme os resultados anteriores. Se houver exatamente um positivo entre $N$ pessoas, a busca binária reduz os candidatos à metade a cada teste e requer $\lceil\log_2N\rceil$ testes; para $N=1.000$, são $10$.

Com $d>1$ positivos, repetir buscas independentes custaria cerca de $d\log_2N$. O algoritmo de divisão generalizada de Frank K. Hwang (1972) escolhe, entre os $n$ candidatos ainda não classificados, um pool de tamanho $2^\alpha$, onde $\alpha=\left\lfloor\log_2\frac{n-d+1}{d}\right\rfloor$. O tamanho é da ordem de $n/d$. Um pool negativo é descartado com um teste; em um pool positivo, a busca binária localiza um positivo. O total satisfaz:

$$T\le d\log_2\frac{N}{d}+O(d)$$

Isso atinge a escala do limite combinatório. No modelo probabilístico, o algoritmo recursivo de Sobel e Groll (1959), baseado em programação dinâmica, também se aproxima do limite de entropia $NH_2(p)$.

### 3.2 O problema das 12 moedas: informação ternária

Entre $12$ moedas visualmente iguais, uma é falsa e pode ser mais pesada ou mais leve. Há $24$ hipóteses. Uma balança de dois pratos tem três resultados: esquerda mais pesada $(-1)$, equilíbrio $(0)$ ou direita mais pesada $(+1)$. Três pesagens distinguem no máximo:

$$3^T=3^3=27\ge24$$

Pesar $6$ moedas contra $6$ na primeira tentativa não funciona: o equilíbrio é impossível e cada inclinação deixa $12$ hipóteses, enquanto duas pesagens só distinguem $3^2=9$ casos. Em vez disso, pese $\{1,2,3,4\}$ contra $\{5,6,7,8\}$ e deixe $\{9,10,11,12\}$ fora. Cada resultado deixa oito hipóteses.

1. **Primeira pesagem: $\{1,2,3,4\}$ contra $\{5,6,7,8\}$.**
   - **Equilíbrio:** As moedas $1$ a $8$ são verdadeiras; a falsa está entre $9$ e $12$. Na segunda pesagem, compare as verdadeiras $1,2,3$ com $9,10,11$. Se houver equilíbrio, a moeda $12$ é falsa; compare-a com uma verdadeira na terceira pesagem para saber se é mais pesada ou leve. Se houver inclinação, sua direção indica se uma das moedas $9,10,11$ é pesada ou leve; compare $9$ e $10$ na terceira pesagem. Se empatarem, é a moeda $11$.
   - **O lado esquerdo desce:** As possibilidades são $1H,2H,3H,4H,5L,6L,7L,8L$; $H$ indica mais pesada e $L$, mais leve. As moedas $9$ a $12$ são verdadeiras.
2. **Segunda pesagem após inclinação à esquerda: $\{1,2,5\}$ contra $\{3,6,9\}$**, sendo $9$ verdadeira e deixando $4,7,8$ fora.
   - **O lado esquerdo desce:** Restam $1H,2H,6L$. Compare $1$ com $2$ na terceira pesagem: a mais pesada é falsa; se houver equilíbrio, $6$ é falsa e mais leve.
   - **O lado direito desce:** Restam $3H,5L$. Compare a moeda $3$ com a verdadeira $9$.
   - **Equilíbrio:** Restam $4H,7L,8L$. Compare $7$ com $8$: a mais leve é falsa; se houver equilíbrio, $4$ é falsa e mais pesada.

Uma inclinação à direita na primeira pesagem é resolvida de forma simétrica.

> [!NOTE]
> O limite de contagem não prova, por si só, que $13$ moedas possam ser resolvidas em três pesagens, embora $2\cdot13=26\le27$. Sem uma moeda verdadeira de referência, a primeira pesagem precisa colocar $k$ moedas em cada lado. Para que uma inclinação deixe no máximo nove hipóteses, $2k\le9$, logo $k\le4$. Assim, pelo menos $13-2k\ge5$ moedas ficam fora; se houver equilíbrio, restam pelo menos $2(13-2k)\ge10$ hipóteses, mais do que as duas pesagens restantes podem distinguir.

### 3.3 Por que a adaptação é difícil em laboratórios de PCR

Uma rodada de RT-PCR dura cerca de duas a três horas. Em dez etapas adaptativas, cada nova mistura precisa esperar o resultado anterior, e o diagnóstico pode levar aproximadamente $30$ horas. Abrir e transferir as amostras repetidamente também aumenta o trabalho e o risco de contaminação. Projetos não adaptativos definem os pools antes e executam todos os testes em paralelo numa única rodada.

---

## 4. Group Testing não adaptativo e matrizes $d$-disjuntas

### 4.1 Matriz de pools $\mathbf{M}$ e superposição OR booleana

William H. Kautz e Richard C. Singleton (1964) formalizaram o teste não adaptativo com uma matriz binária $T\times N$. $M_{i,j}=1$ significa que a amostra $j$ está no pool $i$, e $x_j=1$ indica uma amostra positiva. O resultado do pool $i$ é:

$$y_i=\bigvee_{j=1}^{N}(M_{i,j}\land x_j)=\bigvee_{j\in S}M_{i,j}\qquad(i=1,2,\ldots,T)$$

Em forma vetorial, o resultado é a superposição OR das colunas do conjunto positivo $S$, com $|S|\le d$:

$$\mathbf{y}=\mathbf{M}\odot\mathbf{x}=\bigvee_{j\in S}\mathbf{M}_{*,j}$$

### 4.2 Matrizes $d$-separáveis e $d$-disjuntas

O suporte de uma coluna é o conjunto de linhas em que ela vale $1$. Uma matriz é <strong>$d$-separável</strong> se dois conjuntos distintos de até $d$ colunas sempre produzem superposições OR diferentes:

$$\bigcup_{j\in S_1}\operatorname{supp}(\mathbf{M}_{*,j})\ne\bigcup_{j\in S_2}\operatorname{supp}(\mathbf{M}_{*,j})\qquad(S_1\ne S_2,\ |S_1|,|S_2|\le d)$$

Isso garante que o conjunto positivo é único, embora uma busca direta possa custar até $O(N^d)$. Uma matriz é <strong>$d$-disjunta</strong> se o suporte de qualquer coluna negativa $j_0\notin S$ não está contido na união dos suportes de até $d$ colunas positivas:

$$\operatorname{supp}(\mathbf{M}_{*,j_0})\not\subseteq\bigcup_{j\in S}\operatorname{supp}(\mathbf{M}_{*,j})\qquad(|S|\le d,\ j_0\notin S)$$

Assim, para cada amostra negativa há pelo menos um <strong>teste testemunha</strong> (linha $i^*$) que a inclui, mas não inclui nenhum positivo: $M_{i^*,j_0}=1$ e $y_{i^*}=0$.

```mermaid
flowchart TD
    subgraph DisjunctPT["Estrutura geométrica de uma matriz d-disjunta"]
        ColS["Superposição OR das d colunas positivas<br/>y = ⋁_{j ∈ S} M_{*, j}"]
        ColJ["Coluna de qualquer amostra negativa j0 ∉ S<br/>M_{*, j0}"]
        Witness["Existe uma linha testemunha i*:<br/>M_{i*, j0} = 1 e y_{i*} = 0 (teste negativo)"]
        ColS --> Witness
        ColJ --> Witness
        Witness --> Result["A amostra negativa não fica oculta por S:<br/>decodificação COMP em O(TN), sem falso positivo"]
    end
```

### 4.3 Decodificação COMP, DD e SCOMP

Com uma matriz $d$-disjunta, <strong>COMP (Combinatorial Orthogonal Matching Pursuit)</strong> recupera os positivos em tempo $O(TN)$: exclua toda amostra presente em algum teste negativo. As restantes são exatamente as positivas, pois cada coluna negativa tem um teste testemunha.

Para projetos probabilísticos sem garantia perfeita de disjunção, há variantes. <strong>DD (Definite Defectives)</strong> primeiro elimina as negativas certas e depois identifica candidatos que são o único candidato restante em algum teste positivo. <strong>SCOMP (Sequential COMP)</strong> acrescenta candidatos de forma gulosa para explicar os testes positivos ainda não cobertos.

### 4.4 Exemplo de matriz 1-disjunta: 9 amostras e 6 testes

Considere $N=9$ amostras e no máximo uma positiva ($d=1$). A matriz $6\times9$ abaixo coloca cada amostra em dois testes:

$$\mathbf{M}=\begin{pmatrix}
1&1&1&0&0&0&0&0&0\\
0&0&0&1&1&1&0&0&0\\
0&0&0&0&0&0&1&1&1\\
1&0&0&1&0&0&1&0&0\\
0&1&0&0&1&0&0&1&0\\
0&0&1&0&0&1&0&0&1
\end{pmatrix}$$

Se apenas a amostra $5$ for positiva, o vetor de resultados será a quinta coluna:

$$\mathbf{y}=\mathbf{M}_{*,5}=(0,1,0,0,1,0)^\top$$

Os pools $2$ e $5$ são positivos. O COMP usa os pools negativos $1,3,4,6$ para eliminar todas as outras amostras; só a amostra $5$ permanece.

---

## 5. Construções de pools: da grade 2D a Reed-Solomon

### 5.1 Pooling em grade e positivos fantasmas

Distribua $N=100$ amostras numa grade $10\times10$ e teste dez pools de linhas e dez de colunas ($T=20$). Com um positivo, a interseção da linha e da coluna positivas o identifica. Com dois positivos em $(2,4)$ e $(6,9)$, as linhas $R_2,R_6$ e colunas $C_4,C_9$ dão positivo; as amostras negativas em $(2,9)$ e $(6,4)$ também parecem candidatas. A grade é 1-disjunta, mas não 2-disjunta.

### 5.2 Polinômios de Kautz-Singleton sobre corpos finitos

Kautz e Singleton (1964) construíram pools por avaliações de polinômios no corpo finito $\mathbb{F}_q$, onde $q$ é uma potência de primo. A cada amostra $j$ atribua um polinômio distinto de grau no máximo $k-1$:

$$P_j(x)=a_{j,0}+a_{j,1}x+\cdots+a_{j,k-1}x^{k-1}\in\mathbb{F}_q[x]$$

Existem $q^k$ polinômios desse tipo, portanto é possível representar até $N=q^k$ amostras. Escolhem-se $w$ pontos de avaliação $x_m$ e um pool para cada valor $y\in\mathbb{F}_q$ em cada ponto. Há $T=wq$ pools; a amostra $j$ entra em $(x_m,y)$ exatamente quando $y=P_j(x_m)$:

$$N=q^k,\qquad T=wq,\qquad M_{(m,y),j}=1\iff y=P_j(x_m)$$

Dois polinômios distintos de grau até $k-1$ coincidem em no máximo $k-1$ pontos. Com pontos de avaliação suficientes, resta pelo menos um pool testemunha para cada amostra negativa:

$$w\ge d(k-1)+1\qquad(w\le q)$$

Por exemplo, $q=11$, $k=2$, $d=2$ e $w=3$ distinguem $121$ amostras com $33$ testes paralelos.

### 5.3 Número de testes e limites dos projetos não adaptativos

Matrizes binárias aleatórias que incluem cada amostra num pool com probabilidade $1/(d+1)$ permitem provar, pela desigualdade da união, a existência de matrizes $d$-disjuntas com:

$$T=O(d^2\log N)$$

Construções explícitas como Kautz-Singleton e Porat-Rothschild alcançam a mesma ordem. Para $d\ge2$, D’yachkov e Rykov (1982), Ruszinkó (1994) e Füredi (1996) provaram o limite inferior assintótico:

$$T=\Omega\left(\frac{d^2}{\log d}\log N\right)$$

Assim, garantias de erro zero no pior caso não adaptativo costumam exigir mais testes que métodos adaptativos. Projetos probabilísticos que aceitam pequena probabilidade de erro podem alcançar $O(d\log N)$.

| Método | Testes $T$ | Etapas | Decodificação | Garantia de erro |
| :--- | :--- | :--- | :--- | :--- |
| Testes individuais | $N$ | $1$ | $O(N)$ | Erro zero |
| Dorfman (1943) | $\mathbb{E}[T]\approx2\sqrt{Nd}$ | $2$ | $O(N)$ | Erro zero |
| Divisão adaptativa de Hwang | $d\log_2(N/d)+O(d)$ | $O(d\log(N/d))$ | $O(d\log N)$ | Erro zero |
| Matriz $d$-disjunta não adaptativa | $O(d^2\log N)$; limite inferior $\Omega((d^2/\log d)\log N)$ | $1$ | $O(TN)$ | Erro zero para $|S|\le d$ |
| NAGT probabilístico (DD/LP) | $O(d\log(N/d))$ | $1$ | $O(TN)$ ou $\mathrm{poly}(N)$ | Alta probabilidade de sucesso |

---

## 6. Ruído, Compressed Sensing e aplicações modernas

| Característica | Group Testing adaptativo | Group Testing não adaptativo ($d$-disjunto) | Compressed Sensing |
| :--- | :--- | :--- | :--- |
| <strong>Estrutura algébrica</strong> | Árvore de decisão em $\{0,1\}$ | Semianel Booleano $(\{0,1\},\lor,\land)$ | Corpo real $(\mathbb{R},+,\times)$ |
| <strong>Condição da matriz</strong> | Divisão adaptativa | $d$-disjunção | RIP ou baixa coerência |
| <strong>Número de testes</strong> | $d\log_2(N/d)+O(d)$ | $O(d^2\log N)$ exato / $O(d\log N)$ probabilístico | $O(d\log(N/d))$ |
| <strong>Decodificadores</strong> | Busca binária sequencial | COMP / DD / SCOMP | OMP / Basis Pursuit ($\ell_1$) |

### 6.1 Diluição e Group Testing com ruído

Em pools grandes, a diluição do RNA viral pode levar um sinal positivo abaixo do limite de detecção e causar falso negativo. Em RT-PCR, uma diluição por fator $k$ eleva aproximadamente o Ct em $\log_2k$. Se até $e$ resultados puderem estar errados, uma matriz $(d,2e)$-disjunta precisa fornecer pelo menos $2e+1$ testes testemunha para cada amostra negativa. O NCOMP classifica de modo robusto pelo número de testes negativos; propagação de crenças e programação linear também são usadas em modelos probabilísticos de erro.

### 6.2 Relação com Compressed Sensing

Group Testing recupera um vetor binário esparso a partir de medições OR booleanas; Compressed Sensing reconstrói um vetor real esparso a partir de medições lineares:

$$\mathbf{y}=\mathbf{M}\odot\mathbf{x}=\bigvee_{j\in S}\mathbf{M}_{*,j}$$

$$\mathbf{y}=\mathbf{\Phi}\mathbf{x}+\mathbf{e}$$

Group Testing usa condições como $d$-disjunção; Compressed Sensing usa a propriedade RIP ou baixa coerência. OMP, Basis Pursuit e LASSO substituem a otimização $\ell_0$ por uma otimização $\ell_1$ (no caso sem ruído):

$$\min_{\mathbf{x}\in\mathbb{R}^N}\|\mathbf{x}\|_1\quad\text{sujeito a}\quad\mathbf{\Phi}\mathbf{x}=\mathbf{y}$$

Se as medições de PCR quantificarem o total de RNA nos pools, o modelo pode se tornar um canal aditivo ou Compressed Sensing não negativo, com $O(d\log(N/d))$ medições sob hipóteses adequadas.

### 6.3 Canais de acesso múltiplo e monitoramento de redes

Em Wi-Fi, redes móveis e RFID, muitos dispositivos compartilham um canal, mas poucos transmitem num dado instante. Se nenhum dispositivo consultado estiver ativo, o canal fica silencioso; se um ou mais estiverem ativos, há sinal ou colisão. Isso equivale a um teste de grupo dos dispositivos ativos. Árvores de resolução de colisões dividem candidatos de forma adaptativa; Count-Min Sketch ajuda a identificar fluxos pesados ou incomuns.

### 6.4 Bibliotecas genômicas e P-BEST

Projetos combinatórios de teste são usados para encontrar sequências específicas em bibliotecas de DNA. Durante a pandemia de COVID-19, o P-BEST (Shental et al., *Science Advances*, 2020) usou uma matriz de pooling do tipo Reed-Solomon para analisar $384$ amostras em $48$ reações PCR paralelas; cada amostra foi distribuída por seis pools. O texto japonês informa que até quatro ou cinco positivos podiam ser identificados numa rodada e que a capacidade aumentava oito vezes. Esses números não foram verificados aqui de forma independente no estudo primário.

---

## 7. Conclusão: sobreposição e separação como princípio matemático

1. O pooling de Dorfman em duas etapas reduz a expectativa de testes por pessoa para cerca de $2\sqrt{p}$ quando a prevalência é baixa.
2. A contagem combinatória e a entropia de Shannon exigem pelo menos a ordem de $d\log_2(N/d)$ testes.
3. A divisão generalizada de Hwang se aproxima dessa escala com testes adaptativos.
4. Matrizes $d$-disjuntas permitem testes paralelos e decodificação COMP em $O(TN)$, embora garantias de erro zero no pior caso possam exigir mais testes.
5. As mesmas ideias aparecem em Compressed Sensing, resolução de colisões e rastreamento genômico de alto rendimento.

Group Testing mistura amostras segundo um padrão calculado e separa os elementos positivos a partir dos resultados lógicos. Assim, é possível obter mais informação com um número limitado de medições.
