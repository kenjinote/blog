---
title: "Por que «dobrar a aposta até ganhar» sempre falha: a ruína do jogador e a matemática dos martingales"
description: "Uma análise matemática rigorosa da armadilha do sistema Martingale, do problema da ruína do jogador de Huygens e Pascal via equações de diferenças finitas, e da teoria moderna dos martingales e do teorema da parada opcional de Paul Lévy e Joseph Leo Doob."
slug: "gamblers-ruin-martingale-betting-doob-optional-stopping-theorem-stochastic-processes"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Matemática"
tags:
  - "Probability Theory"
  - "Stochastic Processes"
  - "Martingales"
  - "Mathematical Finance"
  - "Mathematics"
math: true
draft: false
---

## Introdução: O sedutor mito dos cassinos do século XVIII

Em 1754, nos salões de Veneza, <strong>Giacomo Casanova</strong> usou um sistema de apostas dobradas no jogo de *Faro*. Depois de algumas vitórias, uma sequência de derrotas consumiu 5.000 zecchini em poucas horas. Em 1891, <strong>Charles Wells</strong> esgotou 12 vezes a reserva de fichas da banca de roleta de Monte Carlo; voltou no ano seguinte em busca de outra grande vitória, perdeu sua fortuna durante uma sequência de derrotas, acabou preso por fraude e morreu sem dinheiro em Paris, em 1922.

Em um jogo binário com pagamento $1:1$, probabilidade de vitória $p \in (0, 1)$ e de derrota $q = 1 - p$, você aposta $\$1$ na rodada $1$; se perder, aposta $\$2, \$4, \$8, \dots, \$2^{k-1}$. Na primeira vez em que vence na rodada $k$, seu lucro líquido é:

$$\Delta W = 2^{k-1} - \sum_{j=0}^{k-2} 2^j = 2^{k-1} - (2^{k-1} - 1) = +\$1$$

Como a probabilidade de perder para sempre é $\lim_{k \to \infty} q^k = 0$, parece uma máquina garantida de $+\$1$ com probabilidade $1$! Por que essa estratégia entra em colapso?

---

## 1. A armadilha da banca finita e o «rolo compressor» de Taleb

### 1.1 Capital necessário e limites da mesa

A promessa de ganhar um dólar com probabilidade 1 pressupõe uma banca ilimitada ($B=\infty$) e apostas sem limite ($b_k\to\infty$). Na realidade, o capital é finito e algumas mesas impõem aposta máxima. Para suportar até $K$ derrotas consecutivas, é necessário:

$$B_K=\sum_{j=0}^{K-1}2^j=2^K-1$$

| Derrotas $k$ | Aposta $b_k=2^{k-1}$ | Banca $B_k=2^k-1$ | Lucro ao vencer | $q^k$ (moeda justa $q=0,5$) | $q^k$ (roleta $q=19/37$) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| $1$ | $\$1$ | $\$1$ | $+\$1$ | $50,000\%$ | $51,351\%$ |
| $3$ | $\$4$ | $\$7$ | $+\$1$ | $12,500\%$ | $13,541\%$ |
| $5$ | $\$16$ | $\$31$ | $+\$1$ | $3,125\%$ | $3,571\%$ |
| $10$ | $\$512$ | $\$1.023$ | $+\$1$ | $0,0977\%$ | $0,1275\%$ (cerca de 1 em 784) |
| $15$ | $\$16.384$ | $\$32.767$ | $+\$1$ | $0,00305\%$ | $0,004553\%$ (cerca de 1 em 21.965) |
| $20$ | $\$524.288$ | $\$1.048.575$ | $+\$1$ | $0,000095\%$ | $0,000163\%$ (cerca de 1 em 615.124) |
| $30$ | $\$536.870.912$ | $\$1.073.741.823$ | $+\$1$ | $9,31\times10^{-10}$ | $2,07\times10^{-9}$ |

Na roleta europeia, a probabilidade de dez derrotas consecutivas é $q^{10}=(19/37)^{10}\approx0,1275\%$. Com 50 giros por hora, o tempo médio de espera até a primeira sequência de dez derrotas é:

$$\mathbb{E}[T_{10}]=\frac{1-q^{10}}{(1-q)q^{10}}\approx1.610\text{ giros}\approx32\text{ horas}$$

É um valor médio, não um intervalo regular. Para resistir a vinte derrotas, mais de um milhão de dólares fica exposto ao risco para ganhar um dólar.

### 1.2 Valor esperado exato de um ciclo com banca finita

Um ciclo tem dois resultados: lucro de um dólar com probabilidade $1-q^K$ ou perda de toda a banca com probabilidade $q^K$. Portanto:

$$\mathbb{E}[\Delta W]=(1-q^K)-(2^K-1)q^K=1-(2q)^K\le0\quad(q\ge1/2)$$

No jogo justo, a esperança é zero para qualquer $K$ finito. Se $q>1/2$, ela fica negativa e piora à medida que $K$ cresce. O total esperado apostado por ciclo é:

$$\mathbb{E}[S_K]=\sum_{j=0}^{K-1}(2q)^j=\frac{(2q)^K-1}{2q-1}$$

Cada dólar apostado tem retorno esperado $p-q=-(2q-1)$, o que reproduz $\mathbb{E}[\Delta W]=1-(2q)^K$. Na roleta europeia, a esperança por ciclo é aproximadamente $-0,0270$, $-0,3056$ e $-0,7047$ dólar para $K=1,10,20$.

```mermaid
flowchart TD
    Start["Início do ciclo: aposta b₁ = 1 dólar, banca B = 2^K - 1"] --> Round["Rodada k: aposta b_k = 2^(k-1)"]
    Round -->|"Vitória com probabilidade p"| Win["Recupera perdas anteriores; lucro líquido +1 dólar"]
    Round -->|"Derrota com probabilidade q"| Check{"k chegou a K?"}
    Check -->|"Não"| Double["Dobrar aposta: b_(k+1) = 2^k"]
    Double --> Round
    Check -->|"Sim"| Ruin["Perda total: -(2^K - 1)"]
    Win --> Expect["Esperança exata: 1 - (2q)^K"]
    Ruin --> Expect
```

### 1.3 Capital esperado infinito e risco de cauda

No jogo justo sem limite, a probabilidade de a primeira vitória ocorrer na rodada $k$ é $2^{-k}$. A última aposta necessária para ganhar um dólar tem esperança infinita:

$$\mathbb{E}[b_\tau]=\sum_{k=1}^{\infty}2^{k-1}\mathbb{P}(\tau=k)=\sum_{k=1}^{\infty}\frac12=+\infty$$

A estratégia não melhora o valor esperado; transforma a distribuição em muitos ganhos pequenos e uma perda catastrófica rara. Nassim Nicholas Taleb descreve esse perfil como «apanhar moedas à frente de um rolo compressor».

Barings e LTCM ilustram exposição alavancada a perdas extremas, mas não eram sistemas de martingale de cassino. A investigação britânica registrou as posições não autorizadas de Nick Leeson em futuros e opções, incluindo uma grande posição comprada em futuros do Nikkei após o terremoto de Kobe. O grupo de trabalho do Presidente dos EUA relacionou a quase falência da LTCM à alavancagem excessiva. A analogia limita-se ao risco de cauda sob alavancagem, não à identidade com o modelo de apostas deste artigo.

## 2. O problema da ruína do jogador de Huygens e Pascal (1657)

### 2.1 Contexto histórico e passeio aleatório absorvente

O problema da ruína do jogador é uma das primeiras grandes questões da teoria das probabilidades. A correspondência de 1654 entre Blaise Pascal e Pierre de Fermat ajudou a fundar a área. Em 1656, Pascal enviou a Christiaan Huygens, por intermédio do amigo Carcavi, uma questão sobre as chances de dois jogadores que disputam pontos até que um deles perca todo o capital. Huygens incluiu o problema entre cinco questões abertas ao final do tratado de 1657 *De ratiociniis in ludo aleae*. Jacob Bernoulli (*Ars Conjectandi*, 1713) e Abraham de Moivre (*The Doctrine of Chances*, 1711/1718) desenvolveram posteriormente soluções gerais.

O jogador começa com $X_0=k$ unidades e o cassino com $N-k$; o capital total permanece igual a $N$. Os incrementos são independentes e identicamente distribuídos:

$$X_t=X_{t-1}+\xi_t,\qquad \mathbb{P}(\xi_t=+1)=p,\quad\mathbb{P}(\xi_t=-1)=q=1-p$$

O jogo termina quando o capital atinge uma das barreiras absorventes, $0$ ou $N$:

$$\tau=\inf\{t\ge0:X_t\in\{0,N\}\}$$

A probabilidade de alcançar o objetivo antes da ruína e seu complemento são:

$$P_k=\mathbb{P}(X_\tau=N\mid X_0=k),\qquad R_k=\mathbb{P}(X_\tau=0\mid X_0=k)=1-P_k$$

### 2.2 Equação de diferenças e solução exata

Condicionando o primeiro passo e usando a propriedade de Markov, para $1\le k\le N-1$:

$$P_k=pP_{k+1}+qP_{k-1},\qquad P_0=0,\quad P_N=1$$

Como $p+q=1$, as diferenças adjacentes satisfazem:

$$p(P_{k+1}-P_k)=q(P_k-P_{k-1})$$

Definindo $\Delta_k=P_{k+1}-P_k$, temos $\Delta_k=(q/p)\Delta_{k-1}$ e, portanto:

$$P_{j+1}-P_j=(q/p)^jP_1$$

A soma telescópica de $j=0$ até $k-1$ fornece:

$$P_k-P_0=P_1\sum_{j=0}^{k-1}(q/p)^j$$

Se $p=q=1/2$, a razão é 1 e $P_k=kP_1$. De $P_N=1$ segue $P_1=1/N$, logo $P_k=k/N$ e $R_k=(N-k)/N$.

Se $p\ne q$, somando a progressão geométrica e aplicando $P_N=1$:

$$P_k=\frac{1-(q/p)^k}{1-(q/p)^N},\qquad R_k=1-P_k$$

Quando $q/p\to1$, a expressão converge para $k/N$.

## 3. Três consequências da fórmula da ruína do jogador

### 3.1 Ruína certa contra um cassino com capital infinito

No jogo justo, $P_k=k/N$. Para um jogador com capital finito $k$ contra uma banca sem limite superior:

$$\lim_{N\to\infty}P_k=0,\qquad \lim_{N\to\infty}R_k=1$$

O passeio aleatório simples e simétrico em $\mathbb{Z}$ é recorrente (mais precisamente, nulo recorrente) e oscila sem limite. Como o jogador tem uma barreira absorvente em $0$, mas não há um limite superior finito, ele atingirá a ruína com probabilidade 1. A assimetria entre o capital pessoal finito e o capital ilimitado do cassino é suficiente, mesmo sem vantagem da casa.

Se o jogador tiver vantagem real ($p>1/2$, isto é, $q/p<1$), o limite da fórmula enviesada é:

$$\lim_{N\to\infty}P_k=1-(q/p)^k,\qquad \lim_{N\to\infty}R_k=(q/p)^k<1$$

Uma vantagem positiva reduz o risco, mas não o elimina quando o capital inicial é pequeno.

### 3.2 A parede exponencial da vantagem da casa

Um jogador começa com 100 dólares e pretende chegar a 200. Com *Bold Play*, aposta tudo em um giro: a chance de sucesso é $18/37\approx48,65\%$ na roleta europeia e $18/38\approx47,37\%$ na americana.

Com apostas fixas de 1 dólar e $k=100,N=200$, a chance de sucesso é:

$$P_{100}=\frac{1-(q/p)^{100}}{1-(q/p)^{200}}=\frac{1}{1+(q/p)^{100}}$$

Na roleta europeia, $q/p=19/18$ e $(19/18)^{100}\approx222,900$:

$$P_{100}=\frac{1}{1+222,900}\approx0,004466\quad(0,447\%\text{ de sucesso; }99,553\%\text{ de ruína})$$

Com apostas de 0,50 dólar ($k=200,N=400$), o risco de ruína é cerca de $99,998\%$. Na roleta americana, $q/p=10/9$ e $(10/9)^{100}\approx37.648,62$; a chance de sucesso é cerca de $0,00266\%$ e a de ruína, $99,9973\%$.

| Jogo e estratégia | Chance de vitória $p$ | Razão $q/p$ | Inicial $k$ / meta $N$ | Sucesso $P_k$ | Ruína $R_k$ |
| :--- | :--- | :--- | :--- | :--- | :--- |
| <strong>Moeda justa</strong> (aposta de 1 dólar) | $0,5000$ | $1,0000$ | $100/200$ | $50,000\%$ | $50,000\%$ |
| <strong>Roleta europeia, aposta total</strong> | $18/37\approx0,4865$ | $19/18\approx1,0556$ | $1/2$ | $48,649\%$ | $51,351\%$ |
| <strong>Roleta europeia, aposta de 5 dólares</strong> | $18/37\approx0,4865$ | $19/18\approx1,0556$ | $20/40$ | $25,325\%$ | $74,675\%$ |
| <strong>Roleta europeia, aposta de 1 dólar</strong> | $18/37\approx0,4865$ | $19/18\approx1,0556$ | $100/200$ | $0,447\%$ | $99,553\%$ |
| <strong>Roleta europeia, aposta de 0,50 dólar</strong> | $18/37\approx0,4865$ | $19/18\approx1,0556$ | $200/400$ | $0,00201\%$ | $99,998\%$ |
| <strong>Roleta americana, aposta de 1 dólar</strong> | $18/38\approx0,4737$ | $10/9\approx1,1111$ | $100/200$ | $0,00266\%$ | $99,9973\%$ |

### 3.3 Quando *Bold Play* é ótima?

A comparação decorre diretamente da fórmula da ruína do jogador; a lei dos grandes números, sozinha, não prova que uma estratégia é ótima. Em apostas independentes com pagamento igual e $p<1/2$, a frequência observada de vitórias se concentra perto de $p$ com muitas rodadas, mas as flutuações não desaparecem.

Dubins e Savage provaram a otimalidade de *Bold Play* no modelo clássico de jogo vermelho-preto desfavorável: rodadas independentes, pagamentos iguais, horizonte ilimitado e sem limite de aposta imposto pela casa. Apostar $\min(X_t,N-X_t)$ em cada rodada maximiza a probabilidade de atingir a meta. O resultado não se aplica automaticamente a horizontes finitos ou limites de mesa; trata da probabilidade de alcançar a meta no modelo idealizado, não das práticas de cassinos reais.

## 4. A teoria moderna dos martingales de Paul Lévy e Joseph Doob

### 4.1 Do sistema de apostas ao processo estocástico

Como analisar apostas dinâmicas $H_t$ que dependem dos resultados anteriores, como uma progressão de Fibonacci ou o método Labouchère? A teoria dos martingales fornece uma estrutura geral. Sob condições adequadas de integrabilidade, uma estratégia previsível e limitada não aumenta a riqueza esperada em um instante fixo num jogo justo; num jogo desfavorável, apostas não negativas também não a aumentam.

A história do termo é mais sutil que a anedota frequentemente repetida. Jean Ville usou “martingale” para processos de capital de apostas em seu livro de 1939. Em um artigo de 1940, Doob chamou uma condição relacionada de “propriedade E”; mais tarde adotou o termo de Ville ao desenvolver a teoria sistematicamente. Portanto, não é correto dizer que Ville e Doob criaram o nome para anunciar que sistemas de dobramento não vencem. Aqui, “sistema de apostas Martingale” designa a estratégia histórica, e “martingale” o processo estocástico.

### 4.2 Filtrações e classes de martingales

Seja $(\Omega,\mathcal{F},\mathbb{P})$ um espaço de probabilidade com uma filtração discreta:

$$\mathcal{F}_0\subseteq\mathcal{F}_1\subseteq\mathcal{F}_2\subseteq\cdots\subseteq\mathcal{F}$$

$\mathcal{F}_t$ representa as informações observáveis até o instante $t$. Um processo $M_t$ é adaptado se seu valor é mensurável em relação a $\mathcal{F}_t$. Para processos adaptados e integráveis:

- <strong>Martingale</strong>: $\mathbb{E}[M_{t+1}\mid\mathcal{F}_t]=M_t$;
- <strong>Submartingale</strong>: $\mathbb{E}[M_{t+1}\mid\mathcal{F}_t]\ge M_t$;
- <strong>Supermartingale</strong>: $\mathbb{E}[M_{t+1}\mid\mathcal{F}_t]\le M_t$.

A propriedade da torre implica $\mathbb{E}[M_t\mid\mathcal{F}_s]=M_s$ para $s<t$ e, portanto:

$$\mathbb{E}[M_t]=\mathbb{E}[M_0]\qquad(\forall t\ge0)$$

### 4.3 Apostas previsíveis e transformação de martingale

A aposta $H_k$ deve ser definida antes da rodada $k$ e ser mensurável em relação a $\mathcal{F}_{k-1}$. Essa sequência é chamada previsível. A riqueza, partindo de $W_0$, é:

$$W_n=W_0+(H\cdot M)_n=W_0+\sum_{k=1}^{n}H_k(M_k-M_{k-1})$$

Se $H_k$ é previsível e limitado, a transformação continua sendo um martingale quando $M$ é um martingale, e $\mathbb{E}[W_n]=W_0$. Se $M$ é supermartingale e $H_k\ge0$, a transformação também é supermartingale sob as mesmas condições de integrabilidade, logo $\mathbb{E}[W_n]\le W_0$. Isso vale para instantes fixos; apostas ilimitadas e tempos de parada arbitrários exigem condições adicionais.

## 5. O teorema da parada opcional de Doob

No dobramento ideal em jogo justo, $\mathbb{E}[W_n]=0$ em todo instante fixo $n$. Porém, se o jogador para no primeiro lucro líquido de um dólar, $\tau=\inf\{n\ge1:W_n=1\}$, então $\tau$ é finito quase certamente e $W_\tau=1$. Não há contradição: parar em um tempo aleatório requer hipóteses adicionais.

### 5.1 Tempo de parada e condições suficientes

$\tau$ é um tempo de parada se $\{\tau\le t\}\in\mathcal{F}_t$ para todo $t$; é possível decidir se o jogo já terminou usando apenas as informações disponíveis até aquele instante.

Seja $M_t$ um martingale e $\tau<\infty$ quase certamente. Para cada $t$ fixo, $t\wedge\tau$ é limitado e $\mathbb{E}[M_{t\wedge\tau}]=\mathbb{E}[M_0]$. A integrabilidade uniforme (UI) da família parada, junto com a convergência quase certa para $M_\tau$, implica convergência em $L^1$ e, portanto, $\mathbb{E}[M_\tau]=\mathbb{E}[M_0]$. A igualdade das esperanças, por si só, não prova UI. Condições suficientes usuais são:

1. $\tau\le C$ quase certamente para alguma constante finita $C$;
2. $|M_{t\wedge\tau}|\le K$ quase certamente para alguma constante finita $K$;
3. $\mathbb{E}[\tau]<\infty$ e, para todo $t$, existe $c<\infty$ tal que:

$$\mathbf{1}_{\{\tau>t\}}\,\mathbb{E}[|M_{t+1}-M_t|\mid\mathcal{F}_t]\le c\quad\text{quase certamente}$$

Se nenhuma dessas condições suficientes for verificada, isso não prova, por si só, que as esperanças sejam diferentes; é preciso verificar a UI ou outro critério.

### 5.2 Por que o dobramento ilimitado falha nos critérios

Uma sequência de derrotas pode durar arbitrariamente, então $\tau$ não é limitado. Depois de $t$ derrotas, a dívida é $W_t=-(2^t-1)$, e o processo parado não é limitado. Embora $\mathbb{E}[\tau]=2$, a aposta ativa seguinte vale $2^t$ e não pode ser limitada por uma constante finita; a condição 3 não se aplica.

Em todo horizonte truncado $t$, ainda vale:

$$\mathbb{E}[W_{t\wedge\tau}]=1-2^{-t}-1+2^{-t}=0$$

Mas $W_{t\wedge\tau}\to W_\tau=1$ quase certamente. A probabilidade $2^{-t}$ ainda carrega uma dívida de aproximadamente $2^t$, cuja contribuição esperada não desaparece. Não se pode trocar limite e esperança, e a família parada não é UI. Uma banca finita ou limite de mesa muda o modelo.

```mermaid
flowchart TD
    Start["Martingale M_t e tempo de parada τ finito quase certamente"] --> Check{"Verificar condições suficientes"}
    Check -->|"Tempo de parada limitado"| Yes["UI e conservação da esperança seguem"]
    Check -->|"Processo parado limitado"| Yes
    Check -->|"E[τ] finita e incrementos ativos limitados"| Yes
    Check -->|"Nenhuma condição comprovada"| Unknown["Isso não decide a igualdade; verificar UI ou outro critério"]
    Check -->|"Cálculo da cauda do dobramento"| Example["Não UI: esperança truncada 0, esperança terminal 1"]
```

## 6. Ruína do jogador e duração esperada via martingales e identidade de Wald

Considere o processo $X_t$ em $\{0,1,\ldots,N\}$, com $X_0=k$ e $\tau=\inf\{t\ge0:X_t\in\{0,N\}\}$.

### 6.1 Probabilidade de ruína no jogo justo

Quando $p=q=1/2$, $X_t$ é um martingale e $0\le X_{t\wedge\tau}\le N$. A parada opcional dá $\mathbb{E}[X_\tau]=k$. Como $X_\tau=N$ com probabilidade $P_k$ e zero caso contrário:

$$NP_k=k\qquad\Longrightarrow\qquad P_k=\frac{k}{N}$$

### 6.2 Jogo enviesado e martingale exponencial

Para $p\ne q$, $M_t=(q/p)^{X_t}$ é um martingale, pois:

$$\mathbb{E}[M_{t+1}\mid\mathcal{F}_t]=M_t\left(p\frac qp+q\frac pq\right)=M_t$$

Para $N$ finito, o martingale parado é limitado. Assim:

$$P_k(q/p)^N+(1-P_k)=(q/p)^k\qquad\Longrightarrow\qquad P_k=\frac{1-(q/p)^k}{1-(q/p)^N}$$

### 6.3 Duração esperada

No jogo justo, $M_t=X_t^2-t$ é um martingale. Aplicando a parada opcional em $t\wedge\tau$ e usando convergência limitada e monótona:

$$\mathbb{E}[\tau]=\mathbb{E}[X_\tau^2]-k^2=N^2P_k-k^2=k(N-k)$$

Para $k=100,N=200$, o jogo dura em média 10.000 rodadas. Quando $N\to\infty$, a ruína é certa, mas o tempo esperado até ela é infinito; por isso a condição 3 não se aplica.

Para $p\ne q$, $X_t-(p-q)t$ é um martingale. Se $\mathbb{E}[\tau]<\infty$ e os incrementos são limitados, a identidade de Wald fornece:

$$\mathbb{E}[X_\tau]-k=(p-q)\mathbb{E}[\tau],\qquad \mathbb{E}[\tau]=\frac{NP_k-k}{p-q}=\frac{k-NP_k}{q-p}$$

Contra uma banca infinita com $q>p$, a duração esperada tende a $k/(q-p)$.

## 7. Síntese e perspectivas para as finanças matemáticas

| Estratégia e modelo | Dinâmica | Probabilidade de atingir a meta | Probabilidade de ruína | Lucro líquido esperado | Duração esperada | Condições da parada opcional |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| <strong>Dobramento ilimitado</strong> | $p=q=1/2$, aposta $2^{t-1}$ | $1$ | $0$ | $+1$ (paradoxo aparente) | $2$ rodadas | Nenhuma das três condições; cauda não UI |
| <strong>Dobramento com banca finita</strong> | no máximo $K$ derrotas | $1-q^K$ | $q^K$ | $1-(2q)^K\le0$ | $(1-q^K)/p$ | Condições 1 e 2 satisfeitas |
| <strong>Aposta fixa justa</strong> | $p=q=1/2$ | $k/N$ | $1-k/N$ | $0$ | $k(N-k)$ | Condição 2 para $N$ finito; no limite, duração infinita e condição 3 não satisfeita |
| <strong>Aposta fixa desfavorável</strong> | $p<q$ | $\frac{1-(q/p)^k}{1-(q/p)^N}$ | $1-P_k$ | $(p-q)\mathbb{E}[\tau]<0$ | $\frac{k-NP_k}{q-p}$ | Condições 2 e 3 para $N$ finito; no limite, 2 não se aplica e 3 continua válida |

### 7.1 Teorema fundamental de apreçamento de ativos e critério de Kelly

Sob hipóteses padrão de mercado de semimartingales e restrições adequadas de negociação, o primeiro teorema fundamental de apreçamento de ativos relaciona a ausência de “No Free Lunch with Vanishing Risk” (NFLVR) à existência de uma medida $\mathbb{Q}$ equivalente a $\mathbb{P}$ sob a qual os preços descontados são martingales locais. Condições adicionais de integrabilidade são necessárias para que sejam martingales verdadeiros. Modelos como Black–Scholes usam expectativas neutras ao risco dentro das hipóteses escolhidas; uma taxa alta de vitórias não prova arbitragem nem baixo risco.

Se há uma vantagem real ($p>1/2$) em um jogo independente com pagamento igual, o critério de Kelly recomenda apostar a fração $f^*=p-q$ do capital atual $X_t$. No modelo ideal, $X_t=X_0\prod_{i=1}^{t}(1+f^*\xi_i)$ permanece positivo em todo instante finito. Isso não garante ausência de ruína prática com custos, limites ou aposta mínima. A taxa de crescimento logarítmico é:

$$g(f)=p\log(1+f)+q\log(1-f)$$

Ela é maximizada em $f=f^*=p-q$. Se ciclos independentes com uma probabilidade fixa positiva de perda catastrófica forem repetidos indefinidamente, a ruína se torna certa. O resultado de Kelly vale apenas sob as hipóteses idealizadas do modelo.
