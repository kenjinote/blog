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

## Introducción: El seductor mito de los casinos del siglo XVIII

En 1754, en los salones de Venecia, <strong>Giacomo Casanova</strong> intentó vencer al juego de cartas *Faro* utilizando la estrategia de doblar la apuesta tras cada derrota (<strong>sistema Martingala</strong>). Tras empeñar los diamantes de su amante, una racha adversa le hizo perder 5.000 cequíes en una sola tarde. En 1891, <strong>Charles Wells</strong> («el hombre que quebró la banca en Montecarlo») vivió un espejismo similar en la ruleta antes de perder toda su fortuna y morir en la indigencia en París en 1922.

En un juego binario con pago $1:1$, probabilidad de éxito $p \in (0, 1)$ y de fracaso $q = 1 - p$, el jugador apuesta $\$1$ en la ronda $1$ y duplica la apuesta tras cada pérdida: $\$2, \$4, \dots, \$2^{k-1}$. En el instante en que logra su primera victoria en la ronda $k$, su beneficio neto es:

$$\Delta W = 2^{k-1} - \sum_{j=0}^{k-2} 2^j = 2^{k-1} - (2^{k-1} - 1) = +\$1$$

Como la probabilidad de perder para siempre es $\lim_{k \to \infty} q^k = 0$, ¡parece una máquina garantizada de ganar $+\$1$ con probabilidad $1$! ¿Por qué colapsa en la realidad?

---

## 1. La trampa del capital finito y la «apisonadora» de Taleb

Todo jugador real posee un capital finito $B$ (o se enfrenta al límite de mesa del casino) que soporta a lo sumo $K$ derrotas consecutivas, requiriendo un capital acumulado de:

$$B_K = \sum_{j=0}^{K-1} 2^j = 2^K - 1$$

En un solo ciclo existen únicamente dos resultados posibles: ganar $+\$1$ con probabilidad $1 - q^K$, o sufrir una ruina catastrófica de $-\$(2^K - 1)$ con probabilidad $q^K$. El valor esperado exacto $\mathbb{E}[\Delta W]$ es:

$$\mathbb{E}[\Delta W] = 1 \cdot (1 - q^K) - (2^K - 1) q^K = 1 - (2q)^K \le 0 \quad \left(\text{para } q \ge \frac{1}{2}\right)$$

- <strong>Juego justo ($p = q = 1/2$)</strong>: $2q = 1 \implies \mathbb{E}[\Delta W] = 0$ para cualquier $K$, mientras que la apuesta máxima esperada sin límite es infinita: $\mathbb{E}[2^{\tau-1}] = \sum_{k=1}^\infty 2^{k-1}(1/2)^k = \infty$.
- <strong>Juego con ventaja de la casa ($q > 1/2$)</strong>: $2q > 1 \implies \mathbb{E}[\Delta W] = 1 - (2q)^K < 0$, empeorando exponencialmente cuanto mayor sea tu capital $K$.

```mermaid
flowchart TD
    Start["Inicio del ciclo Martingala<br/>Apuesta b₁ = $1, Capital B = 2^K - 1"] --> Round["Ronda k: Apuesta b_k = 2^(k-1)"]
    Round -->|"Victoria (Probabilidad p)"| Win["¡Pérdidas previas (2^(k-1) - 1) recuperadas!<br/>Beneficio neto ΔW = +$1 (Prob: 1 - q^K)"]
    Round -->|"Derrota (Probabilidad q)"| Check{"¿Se alcanzó el límite k = K?<br/>(Capital o límite de mesa agotado)"}
    Check -->|"No (k < K)"| Double["Doblar apuesta: b_(k+1) = 2^k"]
    Double --> Round
    Check -->|"Sí (k = K)"| Ruin["¡Ruina catastrófica de cola!<br/>Pérdida total ΔW = -(2^K - 1) (Prob: q^K)"]
    Win --> Expect["Esperanza exacta del ciclo:<br/>E[ΔW] = 1 - (2q)^K ≤ 0"]
    Ruin --> Expect
```

Esto transforma un paseo aleatorio suave en lo que <strong>Nassim Nicholas Taleb</strong> denomina <strong>«recoger centavos frente a una apisonadora»</strong> (asimetría negativa extrema / riesgo de cola).

| Racha de derrotas $k$ | Apuesta $b_k = 2^{k-1}$ | Capital requerido $B_k = 2^k - 1$ | Beneficio al ganar | Probabilidad $q^k$ (Moneda $q=0.5$) | Probabilidad $q^k$ (Ruleta $q=19/37$) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| $k = 1$ | $\$1$ | $\$1$ | $+\$1$ | $50,000\%$ | $51,351\%$ |
| $k = 5$ | $\$16$ | $\$31$ | $+\$1$ | $3,125\%$ | $3,570\%$ |
| $k = 10$ | $\$512$ | $\$1.023$ | $+\$1$ | $0,098\%$ ($1$ en $1.024$) | $0,128\%$ ($1$ en $784$) |
| $k = 20$ | $\$524.288$ | $\$1.048.575$ | $+\$1$ | $0,000095\%$ | $0,000163\%$ |

---

## 2. El problema de la ruina del jugador de Huygens y Pascal (1657)

Si un jugador empieza con $k$ unidades frente a un casino con $N - k$ unidades (barreras absorbentes en $0$ y $N$), apostando $1$ unidad por turno, la probabilidad de alcanzar $N$ antes de arruinarse en $0$, $P_k = \mathbb{P}(X_\tau = N \mid X_0 = k)$, satisface la ecuación en diferencias lineal de segundo orden:

$$P_k = p P_{k+1} + q P_{k-1}, \qquad P_0 = 0, \quad P_N = 1$$

Mediante la suma telescópica de $P_{j+1} - P_j = (q/p)^j P_1$, obtenemos las soluciones exactas:

$$P_k = \begin{cases} \dfrac{k}{N} & \text{si } p = q = \dfrac{1}{2} \;\text{(Juego justo)} \\[10pt] \dfrac{1 - (q/p)^k}{1 - (q/p)^N} & \text{si } p \ne q \;\text{(Juego sesgado)} \end{cases}$$

### Consecuencias devastadoras:
1. <strong>Ruina del 100% frente a un casino infinitamente rico ($N \to \infty$)</strong>:
   Incluso en un <strong>juego 100% justo ($p = 1/2$)</strong>, la probabilidad de ruina eventual es $\lim_{N \to \infty} (1 - k/N) = 1$ (<strong>ruina segura al 100%</strong>).
2. <strong>El muro exponencial en la ruleta</strong>:
   Intentar duplicar $k = \$100$ a $N = \$200$ mediante apuestas de $\$1$ da $P_{100} = \frac{1}{1 + (q/p)^{100}}$. En la ruleta europea ($p = 18/37$), el éxito es de solo $0,447\%$ ($99,553\%$ de ruina; con apuestas de $\$0,50$ es del <strong>$99,998\%$</strong>), y en la ruleta americana ($p = 18/38, q/p = 10/9$), ¡fracasa con una probabilidad del <strong>$99,997\%$</strong>! En el modelo clásico de ruina del jugador con horizonte ilimitado y sin límites de mesa, el teorema de <strong>Dubins y Savage (1965)</strong> establece que el juego audaz (*Bold Play*) maximiza la probabilidad de alcanzar la meta cuando $p < 1/2$; no es una conclusión general para partidas con límites prácticos.

---

## 3. Teoría de martingalas de Lévy y Doob y el Teorema de Parada Opcional

Dada una filtración $\{\mathcal{F}_t\}_{t \ge 0}$, un proceso adaptado integrable $\{M_t\}_{t \ge 0}$ ($\mathbb{E}[|M_t|] < \infty$) es una <strong>Martingala</strong> si $\mathbb{E}[M_{t+1} \mid \mathcal{F}_t] = M_t$, una <strong>Submartingala</strong> si $\ge M_t$, y una <strong>Supermartingala</strong> si $\le M_t$. La <strong>integral estocástica discreta (transformada de martingala)</strong> $(H \cdot M)_n = \sum_{k=1}^n H_k (M_k - M_{k-1})$ conserva el carácter de martingala cuando $M$ es una martingala y $H$ es predecible y acotada (es decir, $H_k$ es medible respecto de $\mathcal{F}_{k-1}$). Por tanto, en un juego justo la esperanza del capital en cualquier instante fijo sigue siendo la inicial; esta conclusión requiere esas condiciones y no cubre sin más estrategias no acotadas ni tiempos de parada arbitrarios.

El <strong>Teorema de Parada Opcional de Doob (OST)</strong> garantiza que, para una martingala $M_t$ y un tiempo de parada finito casi seguramente $\tau$, se conserva la esperanza, $\mathbb{E}[M_\tau] = \mathbb{E}[M_0]$, si se cumple <strong>al menos una</strong> de estas tres condiciones suficientes:
1. $\tau$ está acotado casi seguramente ($\tau \le C < \infty$), O
2. $|M_{t \wedge \tau}| \le K < \infty$ está uniformemente acotado (capital finito), O
3. $\mathbb{E}[\tau] < \infty$ y existe $c < \infty$ tal que $\mathbf{1}_{\{\tau > t\}}\,\mathbb{E}[|M_{t+1} - M_t| \mid \mathcal{F}_t] \le c$ casi seguramente para todo $t$.

Estas condiciones son suficientes, pero no necesarias: si ninguna se cumple, el teorema por sí solo no permite concluir si las esperanzas son iguales. Una formulación general usa la integrabilidad uniforme del proceso detenido $\{M_{t \wedge \tau}\}$ como criterio suficiente para pasar al límite.

```mermaid
flowchart TD
    Start["Martingala {M_t} y tiempo de parada τ (P(τ < ∞) = 1)"] --> CheckUI{"Teorema de Parada Opcional de Doob (OST)<br/>Verificación de las 3 condiciones de integrabilidad uniforme"}
    CheckUI -->|"1. τ ≤ C c.s. (Tiempo acotado)"| Valid["¡Integrabilidad uniforme satisfecha!<br/>Se conserva E[M_τ] = E[M_0]"]
    CheckUI -->|"2. |M_(t∧τ)| ≤ K c.s. (Capital finito / Límite)"| Valid
    CheckUI -->|"3. E[τ] < ∞ y 1_{τ>t} E[|ΔM| | F_t] ≤ c"| Valid
    CheckUI -->|"Ninguna condición verificada"| Unknown["Estas condiciones no bastan para concluir si E[M_τ] = E[M_0]"]
```

En el juego justo ($p = 1/2$), aplicando el Teorema de Parada Opcional a la martingala cuadrática $M_t = X_t^2 - t$ obtenemos la <strong>duración esperada hasta la ruina</strong>:

$$\mathbb{E}[X_\tau^2 - \tau] = k^2 \implies \mathbb{E}[\tau] = k(N - k)$$

Cuando $N \to \infty$, $\mathbb{E}[\tau] = \infty$: ¡la ruina ocurre con probabilidad $1$, pero el tiempo esperado hasta arruinarse es infinito! Para $p \ne q$, la identidad de Wald arroja $\mathbb{E}[\tau] = \frac{k - N P_k}{q - p}$.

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
