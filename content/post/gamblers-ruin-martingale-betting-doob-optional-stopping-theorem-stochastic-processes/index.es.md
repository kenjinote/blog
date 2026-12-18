---
title: "Por qué «doblar la apuesta hasta ganar» siempre fracasa: la ruina del jugador y la matemática de las martingalas"
description: "Análisis matemático riguroso de la falacia de la martingala clásica, el problema de la ruina del jugador de Huygens y Pascal mediante ecuaciones en diferencias, y la teoría moderna de martingalas y el teorema de parada opcional de Paul Lévy y Joseph Leo Doob."
slug: "gamblers-ruin-martingale-betting-doob-optional-stopping-theorem-stochastic-processes"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Matemáticas"
tags:
  - "Probability Theory"
  - "Stochastic Processes"
  - "Martingales"
  - "Mathematical Finance"
  - "Mathematics"
math: true
draft: false
---

## Introducción: El seductor mito del casino del siglo XVIII sobre un «sistema infalible»

En 1754, en los salones de juego venecianos, el aventurero y escritor <strong>Giacomo Casanova</strong> probó en el juego de cartas *Faro* un sistema de apuestas que consistía en doblar la apuesta después de cada derrota. Empeñó los diamantes de su amante y, tras una racha adversa, perdió 5.000 cequíes en una tarde. Más de un siglo después, en 1891, el estafador y jugador británico <strong>Charles Wells</strong> —inmortalizado en la canción *«El hombre que quebró la banca de Montecarlo»*— agotó doce veces las reservas de una mesa de ruleta en once horas y se marchó con un millón de francos. Cuando volvió para repetir la hazaña, otra racha adversa acabó con su fortuna; murió sin dinero en París en 1922.

¿Por qué algunos jugadores y especuladores se sienten atraídos por la <strong>estrategia Martingala de doblar la apuesta</strong>? Las ganancias frecuentes a corto plazo pueden confundirse con una ventaja fiable.

La razón está en una identidad aritmética sencilla y seductora. Consideremos un juego binario con pago par ($1:1$), como apostar al rojo o negro en la ruleta o lanzar una moneda. En cada ronda independiente se gana con probabilidad $p \in (0,1)$ y se pierde con probabilidad $q = 1-p$. Se sigue este algoritmo:

1. En la ronda $1$, apostar $b_1 = \$1$. Si se gana, se obtiene $+\$1$ y termina el ciclo.
2. Si se pierde, doblar la apuesta: $b_2 = \$2$ en la ronda $2$.
3. Si se sigue perdiendo, continuar doblando: $b_3 = \$4$, $b_4 = \$8$, y así sucesivamente hasta $b_k = 2^{k-1}$ en la ronda $k$.
4. <strong>Terminar el ciclo en la primera victoria (por ejemplo, en la ronda $k \ge 1$)</strong> y volver a apostar $\$1$ en el ciclo siguiente.

Supongamos que se pierden las primeras $k-1$ rondas y se gana la ronda $k$. La pérdida acumulada de las primeras $k-1$ apuestas es la suma de una progresión geométrica finita de razón $2$:

$$L_{k-1} = \sum_{j=0}^{k-2} 2^j = 2^{k-1} - 1$$

La apuesta ganadora de la ronda $k$, $b_k = \$2^{k-1}$, produce una ganancia de $+2^{k-1}$. Por tanto, la <strong>ganancia neta $\Delta W$ de todo el ciclo</strong> cuando llega la primera victoria es:

$$\Delta W = 2^{k-1} - \sum_{j=0}^{k-2} 2^j = 2^{k-1} - (2^{k-1} - 1) = +\$1$$

Tanto si se gana en la primera ronda ($k=1$), después de diez derrotas consecutivas ($k=11$), como después de cien ($k=101$), <strong>una sola victoria recupera las pérdidas anteriores y deja una ganancia neta de exactamente $+\$1$</strong>.

Además, la probabilidad de perder para siempre y no ganar nunca es cero: como cada ronda se pierde de forma independiente con probabilidad $q < 1$, la probabilidad de perder $k$ veces seguidas es $q^k$, y

$$\lim_{k \to \infty} \mathbb{P}(\text{perder las primeras } k \text{ rondas}) = \lim_{k \to \infty} q^k = 0$$

Así, el tiempo de parada $\tau = \inf\{k \ge 1 : \text{se gana en la ronda } k\}$ es finito con probabilidad $1$ ($\mathbb{P}(\tau < \infty)=1$, casi seguramente).

Aquí está la paradoja que ha acompañado a la teoría de la probabilidad durante siglos: <strong>si cada ronda tiene esperanza nula o negativa, ¿cómo puede fracasar una estrategia que parece ganar $+\$1$ con probabilidad $1$?</strong>

En este artículo la analizamos desde tres niveles matemáticos: los límites de capital finito y de mesa, que destruyen la ilusión de una ganancia segura; el problema de la ruina del jugador de Huygens y Pascal; y la teoría moderna de martingalas y el teorema de parada opcional, que explican el aparente salto de $\mathbb{E}[W_\tau]$ frente a la pérdida de integrabilidad uniforme.

---

## Capítulo 1: Anatomía matemática de la trampa Martingala: capital finito, límites de mesa y la apisonadora de Taleb

### 1.1 El crecimiento exponencial del capital necesario y los límites de mesa

La afirmación seductora de que la Martingala produce $+\$1$ con probabilidad $1$ oculta dos hipótesis de infinitud:

1. <strong>Capital infinito ($B = \infty$)</strong>: el jugador dispone de dinero y crédito ilimitados para seguir doblando después de cualquier racha de derrotas.
2. <strong>Sin límite de mesa ($M_{\max} = \infty$)</strong>: el casino acepta apuestas de tamaño arbitrario $\$2^{k-1}$.

En la práctica, el jugador tiene capital finito y la mesa puede imponer una apuesta máxima. Para ilustrarlo, supongamos una ruleta con una apuesta mínima de $\$1$ y máxima de $\$1.000$. En este ejemplo, el límite de mesa restringe cuántas duplicaciones pueden hacerse; no implica que los casinos fijen sus límites específicamente para impedir la Martingala.

Supongamos que el jugador tiene capital total (o margen permitido por la mesa) para hacer como máximo <strong>$K$ apuestas consecutivas</strong> en un ciclo. Para colocar la apuesta $K$, de importe $b_K = 2^{K-1}$, después de perder las $K-1$ anteriores, necesita un <strong>capital acumulado total $B_K$</strong> de:

$$B_K = \sum_{j=0}^{K-1} 2^j = 2^K - 1$$

La tabla muestra cómo crecen la apuesta $b_k = 2^{k-1}$ y el capital total comprometido $B_k = 2^k - 1$ a medida que se prolonga la racha de derrotas. Compara una <strong>moneda justa ($p=q=0,5$)</strong> con la <strong>ruleta europea ($p=18/37 \approx 0,4865$, $q=19/37 \approx 0,5135$ por el único cero verde)</strong>:

| Racha de derrotas $k$ | Apuesta de la ronda $k$: $b_k=2^{k-1}$ | Capital acumulado necesario: $B_k=2^k-1$ | Ganancia neta si se gana | Probabilidad $q^k$ (moneda justa $q=0,5$) | Probabilidad $q^k$ (ruleta europea $q=19/37$) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| $k=1$ | $\$1$ | $\$1$ | $+\$1$ | $50,000\%$ | $51,351\%$ |
| $k=3$ | $\$4$ | $\$7$ | $+\$1$ | $12,500\%$ | $13,541\%$ |
| $k=5$ | $\$16$ | $\$31$ | $+\$1$ | $3,125\%$ | $3,571\%$ |
| $k=10$ | $\$512$ | $\$1.023$ | $+\$1$ | $0,0977\%$ (1 entre 1.024) | $0,1275\%$ (1 entre 784) |
| $k=15$ | $\$16.384$ | $\$32.767$ | $+\$1$ | $0,00305\%$ (1 entre 32.768) | $0,004553\%$ (1 entre 21.965) |
| $k=20$ | $\$524.288$ | $\$1.048.575$ | $+\$1$ | $0,000095\%$ (1 entre 1,05 millones) | $0,000163\%$ (1 entre 615.124) |
| $k=30$ | $\$536.870.912$ | $\$1.073.741.823$ | $+\$1$ | $9,31 \times 10^{-10}$ | $2,07 \times 10^{-9}$ |

Para llegar a la apuesta $K=10$ ($\$512$), hacen falta $\$1.023$ de capital. En la ruleta europea, la probabilidad de perder diez veces seguidas en un ciclo es $q^{10}=(19/37)^{10} \approx 0,1275\%$, aproximadamente una vez cada 784 ciclos. A 50 tiradas por hora, el tiempo esperado hasta que aparezca por primera vez una racha de diez derrotas consecutivas es $\mathbb{E}[T_{10}] = \frac{1-q^{10}}{(1-q)q^{10}} \approx 1.610$ tiradas, o unas 32 horas. Es una esperanza, no un intervalo regular. Para resistir 20 derrotas seguidas, hay que arriesgar más de <strong>un millón de dólares</strong> con la esperanza de ganar un solo dólar.

### 1.2 Valor esperado exacto de un ciclo con capacidad finita $K$

Calculemos el cambio esperado exacto de riqueza $\mathbb{E}[\Delta W]$ en un ciclo Martingala cuando el capital del jugador (o el límite de mesa) permite como máximo $K$ apuestas consecutivas ($B=2^K-1$ unidades).

En un ciclo solo hay dos resultados mutuamente excluyentes:

1. <strong>Éxito: se gana al menos una vez en las primeras $K$ rondas.</strong> Es el complemento de perder las $K$ rondas, así que ocurre con probabilidad $1-q^K$ y deja una ganancia neta de $+\$1$.
2. <strong>Quiebra catastrófica: se pierden las $K$ rondas.</strong> Ocurre con probabilidad $q^K$; el jugador pierde todo el capital comprometido, $-\$(2^K-1)$, y ya no puede doblar la apuesta.

Al ponderar cada resultado por su probabilidad se obtiene el valor esperado exacto de un ciclo:

$$\mathbb{E}[\Delta W] = (+1) \cdot (1-q^K) + \left(-(2^K-1)\right) \cdot q^K$$

Al desarrollar los términos, $-q^K$ y $+q^K$ se cancelan:

$$\mathbb{E}[\Delta W] = 1-q^K-2^K q^K+q^K = 1-(2q)^K \le 0 \quad \left(\text{si }q \ge \frac{1}{2}\right)$$

Esta fórmula aclara el resultado en los distintos regímenes:

#### Régimen 1: juego justo ($p=q=1/2$)

Si $q=1/2$, entonces $2q=1$ y

$$\mathbb{E}[\Delta W] = 1-1^K = 0$$

Tanto si $K=3$ (capital de $\$7$) como si $K=30$ (capital de unos $\$1.070$ millones), <strong>el valor esperado del ciclo Martingala en un juego justo es exactamente cero</strong>. La pequeña probabilidad $q^K=2^{-K}$ de sufrir una pérdida catastrófica queda compensada por su magnitud exponencial $-(2^K-1)$.

#### Régimen 2: juego desfavorable para el jugador ($p<1/2 \iff q>1/2$)

Si la casa tiene ventaja ($q>1/2$), entonces $2q>1$ y

$$\mathbb{E}[\Delta W] = 1-(2q)^K < 0$$

Como $(2q)^K$ crece exponencialmente, cuanto mayor sea el capital $K$ que el jugador lleva para «hacer más seguro el sistema», <strong>más negativo resulta el beneficio esperado por ciclo</strong>.

¿Por qué disponer de más capital empeora el valor esperado por ciclo? Calculemos la <strong>acción total esperada (el total de dólares apostados), $\mathbb{E}[S_K]$</strong>. Se llega a la ronda $j$ ($1 \le j \le K$) si se perdieron las primeras $j-1$ rondas, con probabilidad $q^{j-1}$; entonces se apuesta $2^{j-1}$. Por tanto:

$$\mathbb{E}[S_K] = \sum_{j=1}^K 2^{j-1}q^{j-1} = \sum_{j=0}^{K-1}(2q)^j = \frac{(2q)^K-1}{2q-1}$$

Por cada dólar apostado, la ventaja de la casa implica un retorno esperado neto de $p-q=-(2q-1)$. Así, el beneficio esperado es ese retorno por la acción total esperada:

$$\mathbb{E}[\Delta W] = -(2q-1)\cdot\mathbb{E}[S_K] = -(2q-1)\cdot\frac{(2q)^K-1}{2q-1} = 1-(2q)^K$$

En la ruleta europea ($q=19/37$, por lo que $2q=38/37 \approx 1,02703$):

- Una apuesta fija de $\$1$ ($K=1$) tiene esperanza $\mathbb{E}[\Delta W]=1-38/37=-\$0,0270$ (−2,7 centavos).
- Un ciclo de 10 pasos ($K=10$, capital necesario $\$1.023$) tiene esperanza $1-(38/37)^{10} \approx -\$0,3056$ por ciclo, más de <strong>11 veces peor</strong> que una apuesta fija.
- Un ciclo de 20 pasos ($K=20$, capital necesario $\$1.048.575$) tiene esperanza $1-(38/37)^{20} \approx -\$0,7046$ por ciclo.

### 1.3 Capital comprometido esperado infinito y la transformación asimétrica de la «apisonadora» de Taleb

Supongamos ahora que, en un juego justo ($p=q=1/2$), un jugador hipotético dispone de crédito ilimitado ($K=\infty$). ¿Cuál es el <strong>importe esperado de la apuesta ganadora final $b_\tau=2^{\tau-1}$</strong> necesaria para completar el ciclo?

El tiempo de parada $\tau$ sigue una distribución geométrica, $\mathbb{P}(\tau=k)=(1/2)^k$ para $k=1,2,\dots$. La apuesta máxima esperada del ciclo es:

$$\mathbb{E}[b_\tau] = \sum_{k=1}^{\infty} 2^{k-1}\mathbb{P}(\tau=k) = \sum_{k=1}^{\infty} 2^{k-1}\left(\frac{1}{2}\right)^k = \sum_{k=1}^{\infty}\frac{1}{2} = \frac{1}{2}+\frac{1}{2}+\frac{1}{2}+\cdots = +\infty$$

Por tanto, incluso en un universo ideal sin límites, obtener $+\$1$ con la Martingala exige un <strong>capital comprometido esperado infinito</strong>, el dual exacto de la <strong>paradoja de San Petersburgo</strong> de Daniel Bernoulli (1738).

```mermaid
flowchart TD
    Start["Inicio del ciclo Martingala<br/>Apuesta inicial b₁ = $1, capital total B = 2^K - 1"] --> Round["Jugar ronda k<br/>Apuesta actual b_k = 2^(k-1)"]
    Round -->|"Victoria (probabilidad p)"| Win["Recuperar las pérdidas anteriores (2^(k-1) - 1)<br/>Asegurar ganancia neta ΔW = +$1 (prob.: 1 - q^K)"]
    Round -->|"Derrota (probabilidad q = 1 - p)"| Check{"¿La racha k alcanzó<br/>el límite K?"}
    Check -->|"No (k < K)<br/>Capital y límite de mesa disponibles"| Double["Doblar apuesta<br/>k ← k + 1, b_(k+1) = 2^k"]
    Double --> Round
    Check -->|"Sí (k = K)<br/>Capital agotado o límite de mesa alcanzado"| Ruin["Quiebra catastrófica de cola izquierda<br/>Pérdida total ΔW = -(2^K - 1) (prob.: q^K)"]
    Win --> Expect["Esperanza exacta del ciclo:<br/>E[ΔW] = (+1)(1 - q^K) - (2^K - 1)q^K = 1 - (2q)^K ≤ 0"]
    Ruin --> Expect
```

Desde la estadística matemática y las finanzas cuantitativas, la estrategia Martingala no altera el primer momento (la deriva) de un juego justo: transforma radicalmente su <strong>asimetría (tercer momento central)</strong>. Concentra aproximadamente el $99,9\%$ de la probabilidad ($1-q^K$) en una pequeña ganancia de $+\$1$ y desplaza el riesgo acumulado a una pérdida catastrófica de cola izquierda, $-\$(2^K-1)$, que ocurre con probabilidad $q^K \approx 0,1\%$.

El operador de opciones y filósofo <strong>Nassim Nicholas Taleb</strong> describió este perfil de rentabilidad como <strong>«recoger centavos frente a una apisonadora»</strong>. Una sucesión de pequeñas ganancias puede hacer que el rendimiento y el índice de Sharpe parezcan atractivos hasta que una pérdida grande y poco frecuente borra los beneficios acumulados. Barings y LTCM ilustran la exposición apalancada a pérdidas extremas, pero no son sistemas Martingala de casino: la investigación del gobierno británico documentó las posiciones no autorizadas de Nick Leeson en futuros y opciones de Barings, incluida la gran posición larga en futuros del Nikkei que construyó después del terremoto de Kobe; el grupo de trabajo del Presidente de EE. UU. relacionó la casi quiebra de LTCM con el apalancamiento excesivo. La comparación se limita al apalancamiento y al riesgo de pérdidas de cola, no a afirmar que esos episodios siguieran este modelo de apuestas.

---

## Capítulo 2: El problema de la ruina del jugador de Huygens y Pascal (1657): cadenas de Markov absorbentes y ecuaciones en diferencias exactas

### 2.1 Origen histórico y formulación como paseo aleatorio absorbente

Después de ver por qué doblar las apuestas puede llevar rápidamente a la ruina, surge una pregunta natural: ¿qué ocurre si el jugador apuesta una unidad fija ($b_t=\$1$) en cada ronda hasta alcanzar una fortuna objetivo $N$ o quedarse sin dinero en $0$?

Este es el clásico <strong>problema de la ruina del jugador</strong>, uno de los pilares de la teoría de la probabilidad. <strong>Blaise Pascal</strong> se lo planteó a Pierre de Fermat; en 1656 llegó al matemático y físico neerlandés <strong>Christiaan Huygens</strong> y apareció como el quinto problema de su tratado de 1657 *De ratiociniis in ludo aleae* (*Sobre el razonamiento en los juegos de azar*). Más tarde, <strong>Jacob Bernoulli</strong> desarrolló una solución general en *Ars Conjectandi* (1713), y <strong>Abraham de Moivre</strong> en *The Doctrine of Chances* (1718).

Formulemos el problema como una <strong>cadena de Markov absorbente</strong> en tiempo discreto, es decir, un paseo aleatorio unidimensional entre dos barreras absorbentes:

- El jugador empieza en el instante $t=0$ con capital inicial $X_0=k$ unidades, donde $k \in \{1,2,\dots,N-1\}$.
- La banca dispone de $N-k$ unidades; por tanto, la riqueza total del sistema cerrado es $N$.
- En cada paso discreto $t=1,2,\dots$, el jugador apuesta una unidad y gana $+1$ con probabilidad $p$ o pierde $-1$ con probabilidad $q=1-p$:

$$X_t = X_{t-1} + \xi_t, \qquad \mathbb{P}(\xi_t = +1) = p, \quad \mathbb{P}(\xi_t = -1) = q = 1-p$$

- El juego continúa hasta el tiempo de parada aleatorio $\tau = \inf\{t \ge 0 : X_t \in \{0,N\}\}$, cuando la riqueza alcanza una de las dos <strong>barreras absorbentes</strong>:
  - <strong>$X_\tau=0$</strong>: ruina del jugador, que se queda sin dinero.
  - <strong>$X_\tau=N$</strong>: se alcanza la meta y la banca pierde todo su capital.

Buscamos la expresión exacta de la <strong>probabilidad de victoria</strong> desde el capital $k$:

$$P_k = \mathbb{P}(X_\tau = N \mid X_0 = k) \qquad (0 \le k \le N)$$

y también la <strong>probabilidad de ruina</strong>, que es su complementaria: $R_k = \mathbb{P}(X_\tau=0 \mid X_0=k)=1-P_k$.

### 2.2 Construcción y solución de la ecuación lineal en diferencias de segundo orden

Mediante el <strong>análisis del primer paso</strong> —condicionando por el resultado de la primera apuesta $\xi_1$, según la ley de la probabilidad total y la propiedad de Markov—, desde el estado $k$ ($1 \le k \le N-1$) se pasa a:

1. El estado $k+1$ con probabilidad $p$; desde allí, la probabilidad de llegar finalmente a $N$ es $P_{k+1}$.
2. El estado $k-1$ con probabilidad $q$; desde allí, esa probabilidad es $P_{k-1}$.

Por tanto, la sucesión $\{P_k\}_{k=0}^N$ satisface la <strong>ecuación lineal homogénea en diferencias de segundo orden</strong>:

$$P_k = p P_{k+1} + q P_{k-1} \qquad (1 \le k \le N-1)$$

con las dos <strong>condiciones de frontera absorbentes</strong>:

$$P_0 = 0, \qquad P_N = 1$$

Resolvamos este problema de contorno desde los primeros principios usando diferencias progresivas telescópicas. Como $p+q=1$, podemos escribir $P_k=(p+q)P_k$:

$$(p+q)P_k = pP_{k+1} + qP_{k-1}$$

Agrupando los términos con $p$ y $q$:

$$p(P_{k+1}-P_k) = q(P_k-P_{k-1}) \implies P_{k+1}-P_k = \left(\frac{q}{p}\right)(P_k-P_{k-1})$$

La diferencia progresiva $\Delta_k=P_{k+1}-P_k$ forma una progresión geométrica de razón $r=q/p$. Aplicando la relación de manera inductiva y usando la condición inferior $P_0=0$:

$$P_{j+1}-P_j = \left(\frac{q}{p}\right)^j(P_1-P_0) = \left(\frac{q}{p}\right)^jP_1$$

Al sumar desde $j=0$ hasta $j=k-1$, los términos intermedios se cancelan:

$$P_k-P_0 = \sum_{j=0}^{k-1}(P_{j+1}-P_j) = P_1\sum_{j=0}^{k-1}\left(\frac{q}{p}\right)^j$$

Como $P_0=0$, la suma geométrica da dos casos, según $q/p=1$ o $q/p\ne 1$:

#### Caso A: juego justo ($p=q=1/2 \iff q/p=1$)

Cada término de la suma vale $1$:

$$P_k = P_1\sum_{j=0}^{k-1}1^j = kP_1$$

La condición superior $P_N=1$ da $1=NP_1$, es decir, $P_1=1/N$. Al sustituirlo:

$$P_k = \frac{k}{N}, \qquad R_k = 1-P_k = \frac{N-k}{N}$$

#### Caso B: juego sesgado ($p\ne q \iff q/p\ne 1$)

Si $q/p\ne 1$, sumamos la progresión geométrica finita:

$$P_k = P_1\frac{1-(q/p)^k}{1-(q/p)}$$

La condición superior $P_N=1$ determina $P_1$:

$$1=P_N=P_1\frac{1-(q/p)^N}{1-(q/p)} \implies P_1=\frac{1-(q/p)}{1-(q/p)^N}$$

Al sustituir $P_1$ en $P_k$, se cancela el factor $1-(q/p)$ y se obtiene la fórmula exponencial:

$$P_k = \frac{1-(q/p)^k}{1-(q/p)^N}$$

En conjunto, la solución exacta del problema de la ruina del jugador es:

$$P_k = \begin{cases} \dfrac{k}{N} & \text{si } p=q=\dfrac{1}{2} \;\text{(juego justo)} \\[12pt] \dfrac{1-(q/p)^k}{1-(q/p)^N} & \text{si } p\ne q \;\text{(juego sesgado)} \end{cases}$$

---

## Capítulo 3: Tres consecuencias sorprendentes de la fórmula de la ruina del jugador

### 3.1 Consecuencia 1: frente a una banca infinita ($N \to \infty$), incluso un juego totalmente justo conduce a la ruina

Supongamos que un jugador con capital inicial finito $k$ juega frente a un casino (o mercado financiero) cuyo capital es efectivamente infinito ($N \to \infty$). Equivalentemente, el jugador sigue jugando indefinidamente sin fijar una meta superior para retirarse.

¿Qué ocurre en un <strong>juego totalmente justo ($p=q=1/2$)</strong>, sin ventaja de la casa? Tomando el límite en la fórmula $P_k=k/N$:

$$\lim_{N \to \infty}P_k = \lim_{N \to \infty}\frac{k}{N}=0 \implies \lim_{N \to \infty}R_k = \lim_{N \to \infty}\left(1-\frac{k}{N}\right)=1 \quad (\text{ruina segura})$$

Incluso si el juego es completamente justo, un jugador con capital finito que juega indefinidamente contra una banca infinita acabará arruinado con probabilidad $1$.

¿Por qué una moneda justa conduce a la bancarrota? Según el conocido teorema de George Pólya de 1921, un paseo aleatorio simple, simétrico y unidimensional sobre $\mathbb{Z}$ es <strong>recurrente</strong> (más precisamente, <strong>nulo recurrente</strong>): sus trayectorias oscilan sin cota ($\limsup_{t\to\infty}X_t=+\infty$ y $\liminf_{t\to\infty}X_t=-\infty$ casi seguramente). El jugador tiene una barrera absorbente en $X=0$, mientras que la banca no tiene barrera superior ($N=\infty$). Las excursiones hacia abajo acabarán tocando $0$ con probabilidad $1$; en ese instante el jugador queda eliminado para siempre. La causa es la <strong>asimetría entre el capital finito del jugador y el capital infinito de la banca</strong>, no solo la ventaja de la casa.

*(¿Y si el jugador tiene una ventaja real, con $p>1/2$ y por tanto $q/p<1$, como quien cuenta cartas en el blackjack? Puesto que $(q/p)^N \to 0$ cuando $N\to\infty$):*

$$\lim_{N \to \infty}P_k = 1-\left(\frac{q}{p}\right)^k \implies \lim_{N \to \infty}R_k = \left(\frac{q}{p}\right)^k$$

*Así, con ventaja positiva hay una probabilidad estrictamente positiva de sobrevivir para siempre; aun así, queda una probabilidad no nula de ruina, $(q/p)^k$, si el capital inicial $k$ es pequeño en relación con la apuesta unitaria.*

### 3.2 Consecuencia 2: el muro exponencial de la ventaja de la casa — probabilidad de hasta 99,997 % de no duplicar $\$100$

Consideremos un casino real con una pequeña ventaja de la casa ($p<1/2 \iff q/p>1$). Supongamos que se entra con <strong>$k=\$100$</strong> y una meta moderada: <strong>duplicar el dinero hasta $N=\$200$ y retirarse</strong>.

Comparemos dos estrategias:

1. <strong>Juego audaz (apostar los $\$100$ de una vez)</strong>: se apuesta todo al rojo en una sola tirada. La probabilidad de alcanzar $\$200$ es $p$:
   - <strong>Ruleta europea</strong> (18 casillas rojas, 18 negras y un cero verde; $p=18/37$): $P_{\text{bold}}=18/37 \approx 48,65\%$.
   - <strong>Ruleta americana</strong> (18 rojas, 18 negras y dos ceros verdes, `0` y `00`; $p=18/38=9/19$): $P_{\text{bold}}=18/38 \approx 47,37\%$.
2. <strong>Juego prudente (apuestas de $\$1$ para pasar de $k=100$ a $N=200$)</strong>: si apostar $\$100$ de una vez parece demasiado arriesgado, se apuesta $\$1$ por ronda. Al sustituir $k=100$, $N=2k=200$ en la fórmula y factorizar $1-(q/p)^{200}=[1-(q/p)^{100}][1+(q/p)^{100}]$:

$$P_{100} = \frac{1-(q/p)^{100}}{1-(q/p)^{200}} = \frac{1}{1+(q/p)^{100}}$$

Sustituyamos las probabilidades reales de la ruleta:

- <strong>Ruleta europea</strong> ($p=18/37$, $q=19/37$, por tanto $q/p=19/18 \approx 1,055556$): aunque $19/18$ apenas supera $1$, su potencia 100 es $(19/18)^{100} \approx 222,900$. Así,

  $$P_{100}=\frac{1}{1+222,900} \approx 0,004466 \quad (\mathbf{0,447\%}\text{ de probabilidad de éxito})$$

  La probabilidad de arruinarse antes de alcanzar $\$200$ es <strong>$99,553\%$</strong>. Con apuestas de $\$0,50$ ($k=200$, $N=400$), $(19/18)^{200} \approx 49.684,3$ y $P_{200} \approx 0,00201\%$, es decir, la probabilidad de ruina es <strong>$99,998\%$</strong>.
- <strong>Ruleta americana</strong> ($p=18/38$, $q=20/38$, por tanto $q/p=20/18=10/9 \approx 1,111111$): para duplicar $\$100$ hasta $\$200$ con apuestas de $\$1$, $(10/9)^{100} \approx 37.648,62$ y

  $$P_{100}=\frac{1}{1+37.648,62} \approx 0,00002656 \quad (\mathbf{0,00266\%}\text{ de probabilidad de éxito})$$

  La probabilidad de perder los $\$100$ es <strong>$99,9973\%$</strong> (solo una persona de cada 37.650 alcanza la meta).

| Juego y estrategia | Probabilidad de ganar $p$ | Razón $q/p$ | Capital inicial $k$ / meta $N$ | Probabilidad de éxito $P_k$ | Probabilidad de ruina $R_k=1-P_k$ |
| :--- | :--- | :--- | :--- | :--- | :--- |
| <strong>Moneda justa</strong> (unidades de $\$1$) | $0,5000$ | $1,0000$ | $k=100, N=200$ | <strong>$50,000\%$</strong> | $50,000\%$ |
| <strong>Ruleta europea (juego audaz: todo a $\$100$)</strong> | $18/37 \approx 0,4865$ | $19/18 \approx 1,0556$ | $k=1, N=2$ | <strong>$48,649\%$</strong> | $51,351\%$ |
| <strong>Ruleta europea (apuestas de $\$5$)</strong> | $18/37 \approx 0,4865$ | $19/18 \approx 1,0556$ | $k=20, N=40$ | <strong>$25,325\%$</strong> | $74,675\%$ |
| <strong>Ruleta europea (apuestas de $\$1$)</strong> | $18/37 \approx 0,4865$ | $19/18 \approx 1,0556$ | $k=100, N=200$ | <strong>$0,447\%$</strong> | <strong>$99,553\%$</strong> |
| <strong>Ruleta europea (apuestas de $\$0,50$)</strong> | $18/37 \approx 0,4865$ | $19/18 \approx 1,0556$ | $k=200, N=400$ | <strong>$0,00201\%$</strong> | <strong>$99,998\%$</strong> |
| <strong>Ruleta americana (apuestas de $\$1$)</strong> | $18/38 \approx 0,4737$ | $10/9 \approx 1,1111$ | $k=100, N=200$ | <strong>$0,0027\%$</strong> | <strong>$99,997\%$</strong> |

### 3.3 Consecuencia 3: el teorema de Dubins y Savage (1965) — por qué el juego audaz es óptimo en juegos desfavorables

¿Por qué pasar de una sola apuesta audaz, con un 48,65 % de probabilidad de duplicar el dinero, a apuestas de $\$1$ puede elevar tanto la probabilidad de ruina?

La comparación se basa directamente en la fórmula de probabilidad de ruina del jugador; la ley de los grandes números, por sí sola, no demuestra qué estrategia es óptima. Con apuestas independientes de pago par y probabilidad de ganar $p<1/2$, las apuestas pequeñas requieren más rondas para alcanzar la meta, y la tasa de victorias observada se concentra cerca de $p$ a lo largo de muchas rondas. La variabilidad no desaparece. En este modelo, la fórmula exacta del capítulo 2 muestra que la probabilidad de alcanzar la meta con apuestas fijas puede ser mucho menor que con una sola apuesta audaz.

En su monografía de 1965 *How to Gamble If You Must: Inequalities for Stochastic Processes*, <strong>Lester Dubins</strong> y <strong>Leonard J. Savage</strong> demostraron la optimalidad del <strong>juego audaz (*Bold Play*)</strong> en el modelo clásico desfavorable de rojo y negro: apuestas independientes e idénticamente distribuidas, de pago par, que continúan sin límite de rondas ni de tamaño de apuesta hasta alcanzar la meta o la ruina. En cada turno, el juego audaz apuesta $\min(X_t,N-X_t)$. Este resultado no debe trasladarse sin cambios a modelos con horizonte temporal finito o límites impuestos por la casa.

---

## Capítulo 4: Paul Lévy y Joseph Leo Doob y la teoría moderna de las martingalas

### 4.1 Del sistema de apuestas del siglo XVIII al proceso estocástico del siglo XX

Hasta ahora hemos analizado las apuestas que se duplican (capítulo 1) y las apuestas constantes (capítulos 2 y 3). ¿Qué ocurre si el jugador sigue una regla de apuestas compleja y dependiente de la trayectoria $H_t$, como la progresión de Fibonacci, el sistema de cancelación de Labouchère, el sistema de D'Alembert o una red neuronal que ajusta las cantidades según los últimos 50 resultados?

La teoría moderna de las <strong>martingalas</strong>, desarrollada mediante los trabajos de <strong>Jean Ville</strong>, <strong>Paul Lévy</strong> y <strong>Joseph Leo Doob</strong>, ofrece un marco preciso para analizar esta pregunta. Bajo condiciones adecuadas de integrabilidad, muestra que una estrategia de apuestas predecible y acotada no puede aumentar la riqueza esperada en un instante fijo, ni en un juego justo ni en uno desfavorable para el jugador.

La historia del término es más matizada que la anécdota habitual. Ville empleó «martingala» para procesos de capital de apuestas en su libro de 1939. Doob llamó «propiedad E» a una condición relacionada en su artículo de 1940 y más tarde adoptó el término de Ville al desarrollar sistemáticamente la teoría. Por ello, no es correcto afirmar que Ville y Doob acuñaran el nombre específicamente para anunciar que los sistemas de apuestas dobladas no pueden vencer a un juego justo. Aquí, «sistema de apuestas Martingala» designa la estrategia histórica de apuestas; «martingala» designa el proceso estocástico.

### 4.2 Filtraciones, martingalas, submartingalas y supermartingalas

Sea $(\Omega, \mathcal{F}, \mathbb{P})$ un espacio de probabilidad provisto de una <strong>filtración</strong> en tiempo discreto $\{\mathcal{F}_t\}_{t \ge 0}$:

$$\mathcal{F}_0 \subseteq \mathcal{F}_1 \subseteq \mathcal{F}_2 \subseteq \cdots \subseteq \mathcal{F}_t \subseteq \cdots \subseteq \mathcal{F}$$

donde cada sub-$\sigma$-álgebra $\mathcal{F}_t$ representa toda la información histórica observable hasta el instante $t$. Un proceso estocástico $\{M_t\}_{t \ge 0}$ es <strong>adaptado</strong> a $\{\mathcal{F}_t\}$ si $M_t$ es medible respecto de $\mathcal{F}_t$ para cada $t \ge 0$ (es decir, su valor se conoce en el instante $t$).

> <strong>Definición (martingala, submartingala y supermartingala)</strong>:
> Un proceso real adaptado en tiempo discreto $\{M_t\}_{t \ge 0}$ sobre $(\Omega, \mathcal{F}, \{\mathcal{F}_t\}, \mathbb{P})$, integrable ($\mathbb{E}[|M_t|] < \infty$ para todo $t \ge 0$), se llama:
> - <strong>Martingala</strong> (*juego justo*) si para todo $t \ge 0$:
>
>   $$\mathbb{E}[M_{t+1} \mid \mathcal{F}_t] = M_t \quad \text{casi seguramente}$$
>
> - <strong>Submartingala</strong> (*juego favorable*, esperanza no decreciente) si para todo $t \ge 0$:
>
>   $$\mathbb{E}[M_{t+1} \mid \mathcal{F}_t] \ge M_t \quad \text{casi seguramente}$$
>
> - <strong>Supermartingala</strong> (*juego desfavorable o de casino*, esperanza no creciente) si para todo $t \ge 0$:
>
>   $$\mathbb{E}[M_{t+1} \mid \mathcal{F}_t] \le M_t \quad \text{casi seguramente}$$

La nomenclatura «sub/super» también refleja la analogía con las funciones subarmónicas y superarmónicas de la teoría del potencial: para una función subarmónica, su valor interior no supera el promedio de sus valores en la frontera; para una superarmónica, la desigualdad se invierte.

Por la <strong>propiedad de torre</strong> de la esperanza condicional ($\mathbb{E}[\mathbb{E}[M_t \mid \mathcal{F}_t] \mid \mathcal{F}_s] = \mathbb{E}[M_t \mid \mathcal{F}_s]$ para $s < t$), toda martingala satisface $\mathbb{E}[M_t \mid \mathcal{F}_s] = M_s$ y, por tanto, conserva la esperanza no condicionada en todos los instantes deterministas $t \ge 0$:

$$\mathbb{E}[M_t] = \mathbb{E}[M_0] \qquad (\forall t \ge 0)$$

### 4.3 Integral estocástica discreta (transformada de martingala) e imposibilidad de los sistemas de apuestas

Supongamos que $\{M_t\}_{t \ge 0}$ representa la ganancia acumulada de un juego con apuesta unitaria y que el jugador varía dinámicamente su apuesta $H_k$ en la ronda $k$. Como no puede conocer el futuro, la apuesta $H_k$ de esa ronda debe depender únicamente de la información observada hasta la ronda $k-1$:

$$H_k\text{ es medible respecto de }\mathcal{F}_{k-1} \qquad (\forall k \ge 1)$$

Una sucesión $\{H_k\}_{k \ge 1}$ con esta propiedad se denomina <strong>proceso predecible</strong> (o previsible). La riqueza $W_n$ del jugador en el instante $n$, a partir de una riqueza inicial $W_0$, viene dada por la <strong>transformada de martingala (integral estocástica discreta)</strong>:

$$W_n = W_0 + (H \cdot M)_n = W_0 + \sum_{k=1}^n H_k (M_k - M_{k-1})$$

> <strong>Teorema (conservación de la equidad con estrategias predecibles)</strong>:
> Sea $\{H_k\}_{k \ge 1}$ un proceso predecible y acotado ($H_k$ es medible respecto de $\mathcal{F}_{k-1}$).
> 1. Si $\{M_t\}$ es una martingala, el proceso de riqueza transformado $W_n = W_0 + (H \cdot M)_n$ también es una <strong>martingala</strong>, por lo que $\mathbb{E}[W_n] = W_0$ para todo $n \ge 0$.
> 2. Si $\{M_t\}$ es una supermartingala (juego de casino desfavorable) y el jugador solo puede hacer apuestas no negativas ($H_k \ge 0$), entonces $W_n$ también es una <strong>supermartingala</strong>, y $\mathbb{E}[W_n] \le W_0$ para todo $n \ge 0$.

<strong>Demostración</strong>: Como $H_n$ es medible respecto de $\mathcal{F}_{n-1}$, podemos sacarlo de la esperanza condicional dada $\mathcal{F}_{n-1}$:

$$\mathbb{E}[W_n - W_{n-1} \mid \mathcal{F}_{n-1}] = \mathbb{E}[H_n (M_n - M_{n-1}) \mid \mathcal{F}_{n-1}] = H_n \mathbb{E}[M_n - M_{n-1} \mid \mathcal{F}_{n-1}]$$

Si $\{M_t\}$ es una martingala, $\mathbb{E}[M_n - M_{n-1} \mid \mathcal{F}_{n-1}] = 0$, así que $\mathbb{E}[W_n \mid \mathcal{F}_{n-1}] = W_{n-1}$. Si $\{M_t\}$ es una supermartingala y $H_n \ge 0$, el producto es $\le 0$ y se obtiene $\mathbb{E}[W_n \mid \mathcal{F}_{n-1}] \le W_{n-1}$. $\blacksquare$

Esta demostración muestra que, bajo las condiciones indicadas, una estrategia predecible acotada no puede mejorar la riqueza esperada en un instante fijo. No establece una conclusión incondicional para apuestas no acotadas ni para tiempos de parada arbitrarios; esos casos requieren comprobar por separado las condiciones de integrabilidad y de parada.

---

## Capítulo 5: El teorema de parada opcional de Doob — resolución de la paradoja

### 5.1 El núcleo de la paradoja: ¿por qué $\mathbb{E}[W_n] = 0$ mientras que $\mathbb{E}[W_\tau] = +1$?

Aquí aparece una pregunta matemática fundamental. Por el teorema de la transformada de martingala del capítulo anterior, en un juego justo de cara o cruz ($p = q = 1/2$), el proceso de riqueza $W_n$ de la estrategia Martingala de doblar la apuesta ($H_k = 2^{k-1} \mathbb{I}_{\{\tau \ge k\}}$), con riqueza inicial $W_0 = 0$, es una auténtica martingala. Por tanto, $\mathbb{E}[W_n] = 0$ en cada instante determinista $n \ge 0$.

Sin embargo, en el instante aleatorio de parada $\tau = \inf\{n \ge 1 : W_n = +1\}$ (la primera victoria), se cumple $\mathbb{P}(\tau < \infty) = 1$ y $W_\tau = +1$ casi seguramente. Así pues:

$$\mathbb{E}[W_\tau] = +1 \ne 0 = \mathbb{E}[W_0]$$

¿Cómo puede una martingala cuya esperanza es $0$ en cada instante fijo $n = 1, 2, 3, \dots$ tener de repente esperanza $+1$ al evaluarla en el tiempo aleatorio $\tau$?

La respuesta está en el <strong>teorema de parada opcional de Doob (OST)</strong>, que delimita cuándo las reglas de parada conservan la esperanza y cuándo pueden fallar los esquemas idealizados sin límites.

### 5.2 Tiempos de parada y enunciado preciso del teorema de parada opcional

> <strong>Definición (tiempo de parada)</strong>:
> Una variable aleatoria $\tau : \Omega \to \{0, 1, 2, \dots\} \cup \{\infty\}$ es un <strong>tiempo de parada</strong> respecto de la filtración $\{\mathcal{F}_t\}_{t \ge 0}$ si, para cada instante determinista $t \ge 0$:
>
> $$\{\omega \in \Omega : \tau(\omega) \le t\} \in \mathcal{F}_t$$
>
> Es decir, con la información disponible en el instante $t$ se puede determinar si la regla ya se ha activado; no hace falta conocer el futuro.

> <strong>Teorema (parada opcional de Doob / teorema de muestreo opcional)</strong>:
> Sea $\{M_t\}_{t \ge 0}$ una martingala respecto de $\{\mathcal{F}_t\}_{t \ge 0}$ y sea $\tau$ un tiempo de parada finito casi seguramente ($\mathbb{P}(\tau < \infty) = 1$).
> Para todo instante determinista $t \ge 0$, el tiempo de parada truncado $t \wedge \tau = \min(t, \tau)$ satisface $\mathbb{E}[M_{t \wedge \tau}] = \mathbb{E}[M_0]$.
> Además, en el tiempo terminal $\tau$, la igualdad
>
> $$\mathbb{E}[M_\tau] = \mathbb{E}[M_0]$$
>
> queda garantizada si la familia detenida $\{M_{t \wedge \tau}\}_{t \ge 0}$ es <strong>uniformemente integrable (UI)</strong>. Bajo convergencia casi segura, la integrabilidad uniforme equivale a la convergencia en $L^1$; que las esperanzas sean iguales no basta para demostrar integrabilidad uniforme. En particular, la UI y la conservación de la esperanza se cumplen si se satisface <strong>al menos una</strong> de estas tres condiciones suficientes:
>
> 1. <strong>[Condición 1: tiempo de parada acotado]</strong> $\tau$ está acotado casi seguramente: existe una constante determinista $C < \infty$ tal que $\mathbb{P}(\tau \le C) = 1$.
> 2. <strong>[Condición 2: proceso detenido acotado]</strong> Existe una constante determinista $K < \infty$ tal que $|M_{t \wedge \tau}| \le K$ casi seguramente para todo $t \ge 0$.
> 3. <strong>[Condición 3: tiempo de parada integrable e incrementos condicionales acotados]</strong> La esperanza del tiempo de parada es finita, $\mathbb{E}[\tau] < \infty$, y existe una constante determinista $c < \infty$ tal que, en el evento $\{\tau > t\}$:
>
>    $$\mathbb{E}[\tau] < \infty \quad \text{y} \quad \mathbf{1}_{\{\tau > t\}}\,\mathbb{E}\big[|M_{t+1} - M_t| \;\big|\; \mathcal{F}_t\big] \le c \quad\text{casi seguramente para todo }t \ge 0$$

### 5.3 Por qué la estrategia Martingala sin límites incumple las tres condiciones de Doob

Comprobemos las tres condiciones para la estrategia idealizada de doblar la apuesta sin límites ($W_0 = 0$, $\tau = \inf\{t \ge 1 : W_t = +1\}$):

- <strong>¿Se cumple la condición 1 ($\tau \le C$)? No.</strong> Aunque $\mathbb{P}(\tau < \infty) = 1$, cualquier racha finita de derrotas tiene probabilidad positiva: $\mathbb{P}(\tau > k) = 2^{-k} > 0$. Por ello, $\tau$ no tiene una cota determinista finita. En la práctica, la duración de la vida o el horario de cierre del casino imponen un límite temporal $C < \infty$, con lo que sí se cumple la condición 1.
- <strong>¿Se cumple la condición 2 ($|W_{t \wedge \tau}| \le K$)? No.</strong> Tras $t$ derrotas consecutivas antes de $\tau$, la pérdida acumulada es $W_t = -(2^t - 1)$ y no está acotada inferiormente cuando $t \to \infty$. En la práctica, un capital finito $B = 2^K - 1$ o el límite de la mesa acota $W_{t \wedge \tau} \ge -(2^K - 1)$, y restaura la condición 2 y la igualdad $\mathbb{E}[W_{\tau \wedge K}] = 0$.
- <strong>¿Se cumple la condición 3 ($\mathbb{E}[\tau] < \infty$ e incrementos condicionales acotados)? No.</strong> Curiosamente, el tiempo esperado hasta la primera victoria sí es finito y pequeño:

  $$\mathbb{E}[\tau] = \sum_{k=1}^{\infty} k \left(\frac{1}{2}\right)^k = 2 < \infty$$

  La condición falla por la segunda parte: los incrementos condicionales no están acotados. En el evento $\{\tau > t\}$, la siguiente apuesta es $|W_{t+1} - W_t| = 2^t$, que crece sin límite y no puede quedar por debajo de ninguna constante finita $c$.

Veamos cómo la falta de <strong>integrabilidad uniforme (teorema de convergencia de Vitali)</strong> impide intercambiar el límite $t \to \infty$ con la esperanza. Para cada tiempo finito de truncamiento $t$, el tiempo $t \wedge \tau \le t$ está acotado y se aplica el teorema de parada opcional:

$$\mathbb{E}[W_{t \wedge \tau}] = (+1)\left(1 - \frac{1}{2^t}\right) + \left(-(2^t - 1)\right)\left(\frac{1}{2^t}\right) = 1 - \frac{1}{2^t} - 1 + \frac{1}{2^t} = 0$$

Al comparar el límite fuera y dentro de la esperanza aparece la discrepancia:

$$\lim_{t \to \infty} \mathbb{E}[W_{t \wedge \tau}] = 0 \quad \ne \quad +1 = \mathbb{E}\left[\lim_{t \to \infty} W_{t \wedge \tau}\right] = \mathbb{E}[W_\tau]$$

Una masa de probabilidad $2^{-t}$ que tiende a cero carga con una deuda $-(2^t - 1)$ que crece exponencialmente. Su contribución sigue siendo cercana a $-1$ cuando $t \to \infty$ («masa de probabilidad que escapa al infinito»), por lo que la familia no es uniformemente integrable.

En general, si $X_t$ converge casi seguramente a $X$, la convergencia $\mathbb{E}[|X_t-X|] \to 0$ —que permite intercambiar límite y esperanza— equivale a que la familia $\{X_t\}$ sea uniformemente integrable. En este ejemplo, puede verse el fallo mediante el criterio de colas:

$$\lim_{M \to \infty} \sup_{t \ge 0} \mathbb{E}\big[|W_{t \wedge \tau}| \cdot \mathbb{I}_{\{|W_{t \wedge \tau}| \ge M\}}\big] = 0$$

Ese criterio no se satisface: la contribución de la cola en el evento $\{\tau > t\}$ es

$$\mathbb{E}\big[|W_{t \wedge \tau}| \cdot \mathbb{I}_{\{\tau > t\}}\big] = (2^t - 1) \cdot \frac{1}{2^t} = 1 - \frac{1}{2^t} \xrightarrow{t \to \infty} 1 \ne 0$$

La pérdida de integrabilidad uniforme explica por qué la estrategia parece generar $+1$ aunque la riqueza esperada siga siendo cero en cada instante fijo.

```mermaid
flowchart TD
    Start["Martingala {M_t} y tiempo de parada τ (P(τ < ∞) = 1)"] --> CheckUI{"Teorema de Parada Opcional de Doob (OST)<br/>Comprobar las 3 condiciones suficientes de integrabilidad uniforme (UI)"}
    CheckUI -->|"Condición 1: τ ≤ C c.s.<br/>(Horizonte temporal / número máximo de rondas)"| Valid["¡Se cumple la integrabilidad uniforme!<br/>lim E[M_(t∧τ)] = E[M_τ] = E[M_0]<br/>(La esperanza se conserva)"]
    CheckUI -->|"Condición 2: |M_(t∧τ)| ≤ K c.s.<br/>(Capital finito o límite de mesa)"| Valid
    CheckUI -->|"Condición 3: E[τ] < ∞ y 1_{τ>t} E[|ΔM_t| | F_t] ≤ c"| Valid
    CheckUI -->|"No se cumple ninguna de estas condiciones suficientes"| Unknown["Por sí solas, estas condiciones no determinan si las esperanzas son iguales;<br/>hay que comprobar la UI u otro criterio de parada opcional"]
    CheckUI -->|"Cálculo de la cola para este ejemplo"| Invalid["Esta familia no es uniformemente integrable"]
    Invalid --> CaseA["Patología A: apuestas Martingala sin límites<br/>E[τ] = 2 < ∞, pero |ΔW_t| = 2^t → ∞<br/>En la práctica: el capital finito impone la condición 2"]
    Invalid --> CaseB["Patología B: apuesta fija frente a una banca infinita (N → ∞)<br/>|ΔX_t| = 1 ≤ c, pero E[τ] = ∞<br/>En la práctica: una duración limitada impone la condición 1"]
```

---

## Capítulo 6: Ruina del jugador y duración esperada mediante martingalas y la identidad de Wald

Con el teorema de parada opcional de Doob podemos derivar tanto las probabilidades de ruina del jugador $P_k$ como la <strong>duración esperada del juego $\mathbb{E}[\tau]$</strong>. Para ello, construimos tres martingalas clásicas en el intervalo absorbente $\{0, 1, \dots, N\}$, con $\tau = \inf\{t \ge 0 : X_t \in \{0, N\}\}$.

### 6.1 Primera martingala $M_t^{(1)} = X_t$: demostración breve de la ruina en el juego justo

En un juego justo ($p = q = 1/2$) que comienza en $X_0 = k$, $X_t$ es una martingala y $|X_{t \wedge \tau}| \le N$ está acotado uniformemente (se cumple la <strong>condición 2</strong>). Por el teorema de parada opcional de Doob:

$$\mathbb{E}[X_\tau] = \mathbb{E}[X_0] = k$$

Como $X_\tau \in \{0, N\}$, con $\mathbb{P}(X_\tau = N) = P_k$ y $\mathbb{P}(X_\tau = 0) = 1 - P_k$:

$$\mathbb{E}[X_\tau] = N P_k + 0 (1 - P_k) = k \implies P_k = \frac{k}{N}$$

### 6.2 Segunda martingala $M_t^{(2)} = (q/p)^{X_t}$: martingala exponencial de De Moivre para juegos sesgados

Cuando $p \ne q$, definimos la <strong>martingala exponencial de De Moivre</strong> $M_t = (q/p)^{X_t}$. Su esperanza condicional se calcula así:

$$\mathbb{E}[M_{t+1} \mid \mathcal{F}_t] = p \left(\frac{q}{p}\right)^{X_t + 1} + q \left(\frac{q}{p}\right)^{X_t - 1} = \left(\frac{q}{p}\right)^{X_t} \left(p \cdot \frac{q}{p} + q \cdot \frac{p}{q}\right) = M_t (q + p) = M_t$$

Por tanto, $M_t = (q/p)^{X_t}$ es una martingala. Como $0 \le X_{t \wedge \tau} \le N$, $M_{t \wedge \tau}$ queda acotada por $\max(1, (q/p)^N)$ (se cumple la <strong>condición 2</strong>). Al aplicar el teorema de parada opcional de Doob ($\mathbb{E}[M_\tau] = \mathbb{E}[M_0]$) se obtiene directamente:

$$P_k \left(\frac{q}{p}\right)^N + (1 - P_k) \left(\frac{q}{p}\right)^0 = \left(\frac{q}{p}\right)^k \implies P_k = \frac{1 - (q/p)^k}{1 - (q/p)^N}$$

### 6.3 Tercera martingala $M_t^{(3)} = X_t^2 - t$ e identidad de Wald: duración esperada hasta la ruina $\mathbb{E}[\tau]$

¿Cuántos pasos dura en promedio la partida antes de que una de las partes llegue a la ruina?

#### (1) Juego justo ($p = q = 1/2$): martingala cuadrática $M_t = X_t^2 - t$

En un paseo aleatorio simple y justo, cada incremento $\xi_{t+1} \in \{+1, -1\}$ tiene esperanza condicional $\mathbb{E}[\xi_{t+1} \mid \mathcal{F}_t] = 0$ y varianza condicional $\mathbb{E}[\xi_{t+1}^2 \mid \mathcal{F}_t] = 1$. Consideremos el proceso cuadrático compensado:

$$M_t = X_t^2 - t$$

Al calcular su esperanza condicional dada $\mathcal{F}_t$:

$$\mathbb{E}[X_{t+1}^2 - (t + 1) \mid \mathcal{F}_t] = \mathbb{E}\big[X_t^2 + 2 X_t \xi_{t+1} + \xi_{t+1}^2 - t - 1 \;\big|\; \mathcal{F}_t\big] = X_t^2 + 0 + 1 - t - 1 = X_t^2 - t = M_t$$

Por tanto, $M_t = X_t^2 - t$ es una martingala. Aplicamos el teorema de parada opcional al tiempo acotado $t \wedge \tau$ y obtenemos $\mathbb{E}[X_{t \wedge \tau}^2 - (t \wedge \tau)] = \mathbb{E}[X_0^2] = k^2$. Cuando $t \to \infty$, $t \wedge \tau$ crece hasta $\tau$ y se aplica el teorema de convergencia monótona; además, $X_{t \wedge \tau}^2 \le N^2$ permite aplicar convergencia acotada:

$$\mathbb{E}[\tau] = \mathbb{E}[X_\tau^2] - k^2 = N^2 P_k + 0^2 (1 - P_k) - k^2 = N^2 \left(\frac{k}{N}\right) - k^2 = k(N - k)$$

La fórmula $\mathbb{E}[\tau] = k(N - k)$ revela tres aspectos importantes:

1. <strong>La duración crece cuadráticamente</strong>: si se empieza con $k = \$100$ y se intenta llegar a $N = \$200$ con apuestas justas de $\$1$, la partida dura en promedio $\mathbb{E}[\tau] = 100 \times (200 - 100) = 10{,}000$ rondas.
2. <strong>Persistencia asimétrica</strong>: incluso empezando con solo $k = \$1$ frente a un casino con $N - k = \$999{,}999$, la duración esperada es $\mathbb{E}[\tau] = 1 \times 999{,}999 \approx 1{,}000{,}000$ rondas.
3. <strong>Por qué $\mathbb{E}[\tau] = \infty$ frente a un casino infinito ($N \to \infty$)</strong>: al tomar el límite en $\mathbb{E}[\tau] = k(N - k)$:

   $$\lim_{N \to \infty} \mathbb{E}[\tau] = \lim_{N \to \infty} k(N - k) = +\infty$$

   Este es uno de los resultados contraintuitivos más conocidos de los procesos estocásticos: frente a una banca infinita en un juego justo ($p = 1/2$), <strong>la ruina ocurre con certeza ($\mathbb{P}(\tau_0 < \infty) = 1$), pero el tiempo esperado hasta la ruina es infinito ($\mathbb{E}[\tau_0] = +\infty$)</strong>. Por el principio de reflexión, el tiempo de primera llegada a $0$, $\tau_0$, tiene una cola de potencia pesada, $\mathbb{P}(\tau_0 > t) \sim \sqrt{\frac{2}{\pi}}\,k\,t^{-1/2}$, cuya suma diverge. Esta duración esperada infinita explica precisamente por qué las apuestas fijas frente a una banca infinita incumplen la <strong>condición 3</strong> del teorema de parada opcional de Doob.

#### (2) Juego sesgado ($p \ne q$): identidad primera de Wald

Cuando $p \ne q$, cada paso tiene deriva $\mu = p - q \ne 0$, por lo que $M_t = X_t - (p - q)t$ es una martingala. Al aplicar el teorema de parada opcional se obtiene esta aplicación de la <strong>primera identidad de Wald</strong>, $\mathbb{E}[X_\tau - X_0] = (p - q)\mathbb{E}[\tau]$. Con tiempo de parada de esperanza finita e incrementos acotados, la relación se deduce del teorema aplicado a la martingala ajustada por la deriva:

$$\mathbb{E}[X_\tau] - k = (p - q) \mathbb{E}[\tau] \implies \mathbb{E}[\tau] = \frac{N P_k - k}{p - q} = \frac{1}{q - p} \left( k - N \frac{1 - (q/p)^k}{1 - (q/p)^N} \right)$$

Frente a un casino de riqueza infinita ($N \to \infty$, de modo que $P_k \to 0$) con ventaja de la casa $q > p$, el tiempo esperado hasta la bancarrota es finito:

$$\lim_{N \to \infty} \mathbb{E}[\tau] = \frac{k}{q - p} < \infty$$

---

## Capítulo 7: Síntesis y perspectivas para las finanzas matemáticas — del teorema fundamental de valoración de activos al criterio de Kelly

Resumamos en una tabla comparativa las propiedades de cuatro regímenes canónicos de la riqueza estocástica:

| Estrategia y régimen del juego | Dinámica por paso | Probabilidad de alcanzar la meta $P_k$ | Probabilidad de ruina $R_k$ | Beneficio neto esperado $\mathbb{E}[\Delta W]$ | Duración esperada $\mathbb{E}[\tau]$ | Teorema de parada opcional de Doob (integrabilidad uniforme) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| <strong>1. Doblar la apuesta Martingala sin límites</strong> (idealización $B = \infty$) | $p = q = 1/2$<br/>Apuesta $b_t = 2^{t-1}$ | $1$ ($100\%$) | $0$ ($0\%$) | $+1$ (paradoja aparente) | $\mathbb{E}[\tau] = \frac{1}{p} = 2$ | <strong>No se cumple ninguna de las 3 condiciones suficientes</strong> (la contribución de la cola no desaparece y la familia detenida no es UI) |
| <strong>2. Doblar la apuesta Martingala en la práctica</strong> (capital finito $B = 2^K - 1$) | Cualesquiera $p,q$<br/>Máximo $K$ derrotas | $1 - q^K$ | $q^K$ | $1 - (2q)^K \le 0$<br/>($0$ si el juego es justo; negativo y empeora con $K$ si $q > 1/2$) | $\dfrac{1 - q^K}{p}$ | <strong>Cumple las condiciones 1 y 2</strong> (la acotación restaura la conservación de la esperanza) |
| <strong>3. Ruina del jugador: apuestas fijas en un juego justo</strong> | $p = q = 1/2$<br/>Apuesta $b_t = 1$ | $\dfrac{k}{N}$<br/>($0$ cuando $N \to \infty$) | $1 - \dfrac{k}{N}$<br/>(<strong>$100\%$</strong> cuando $N \to \infty$) | $0$ | $k(N - k)$<br/>(<strong>$\infty$</strong> cuando $N \to \infty$) | <strong>Cumple la condición 2</strong> si $N$ es finito; <strong>incumple la condición 3</strong> ($\mathbb{E}[\tau] = \infty$) cuando $N \to \infty$ |
| <strong>4. Ruina del jugador: apuestas fijas en un juego sesgado</strong> | $p < q$<br/>Apuesta $b_t = 1$ | $\dfrac{1 - (q/p)^k}{1 - (q/p)^N}$<br/>(decrece exponencialmente) | $1 - P_k$<br/>(<strong>$99,55\%$–$99,997\%$</strong> en la ruleta con $k=100, N=200$) | $(p - q)\mathbb{E}[\tau] < 0$ | $\dfrac{k - N P_k}{q - p}$<br/>($\dfrac{k}{q - p}$ cuando $N \to \infty$) | Es una supermartingala; <strong>para $N$ finito cumple las condiciones 2 y 3.</strong> Cuando $N \to \infty$, deja de cumplirse la condición 2, mientras que la condición 3 se mantiene si $p < q$. |

### 7.1 El teorema fundamental de valoración de activos (FTAP) y el criterio de Kelly

El marco de martingalas de Joseph Doob ocupa un lugar central en las <strong>finanzas cuantitativas</strong> modernas. Bajo los supuestos estándar de un mercado semimartingala y restricciones de negociación adecuadas, el <strong>primer teorema fundamental de valoración de activos (FTAP)</strong> —desarrollado en trabajos de Harrison y Kreps (1979), y de Delbaen y Schachermayer (1994)— establece que la ausencia de <strong>almuerzos gratis con riesgo que tiende a cero (No Free Lunch with Vanishing Risk, NFLVR)</strong> equivale a la existencia de una medida de probabilidad $\mathbb{Q}$ equivalente a $\mathbb{P}$ bajo la cual los precios descontados de los activos son martingalas locales. Con condiciones adicionales de integrabilidad, son martingalas verdaderas.

La valoración de Black–Scholes y la de derivados modernos emplean esperanzas de pagos descontados bajo una medida neutral al riesgo, de acuerdo con los supuestos del modelo elegido. Algunas estrategias de promediar a la baja y de vender opciones pueden generar ganancias pequeñas frecuentes, pero también pérdidas grandes y poco frecuentes. Una tasa de aciertos alta no demuestra por sí sola que exista arbitraje ni que el riesgo sea bajo: importan el modelo, la integrabilidad, la admisibilidad de las estrategias y las restricciones de capital, así como la diferencia entre una martingala local y una martingala verdadera.

¿Qué ocurre si se tiene una ventaja real en un juego independiente de pago par con probabilidad de ganar $p > 1/2$? ¿Cómo conviene dimensionar las apuestas para maximizar el crecimiento a largo plazo en este modelo idealizado?

En 1956, el físico de Bell Labs <strong>John L. Kelly Jr.</strong>, basándose en la teoría de la información de Claude Shannon, obtuvo la fracción óptima para este modelo de pago par: <strong>apostar en cada ronda una fracción fija $f^* = p - q$ del capital actual $X_t$</strong> (reducir la apuesta después de las pérdidas y aumentarla después de las ganancias). La riqueza evoluciona según $X_t = X_0 \prod_{i=1}^t (1 + f^* \xi_i)$ y permanece positiva en cada instante finito; por tanto, en este modelo la probabilidad de alcanzar exactamente cero es <strong>nula</strong>. Esto no garantiza que se evite la ruina en la práctica, donde hay costes, límites o apuestas mínimas. La fracción maximiza la tasa asintótica de crecimiento logarítmico $g(f) = p \log(1 + f) + q \log(1 - f)$.

Si, con capital finito, se repite indefinidamente una estrategia cuyos ciclos independientes tienen una probabilidad positiva fija de pérdida catastrófica, la ruina acaba siendo segura. En cambio, en el modelo idealizado de Kelly las apuestas proporcionales maximizan el crecimiento logarítmico a largo plazo; los resultados reales siguen dependiendo de los supuestos y las restricciones del mercado.
