---
title: "Por qué mezclar muestras permite encontrar positivos en menos pruebas: Matemáticas del Group Testing y la búsqueda combinatoria"
description: "Un recorrido matemático riguroso por el Group Testing y la búsqueda combinatoria: desde el pooling en dos etapas de Robert Dorfman (1943) y la cota inferior de la teoría de la información de Shannon, hasta el problema de las 12 monedas, las matrices disyuntas de Kautz-Singleton, los diseños de Reed-Solomon y el Compressed Sensing."
slug: "group-testing-combinatorial-search-dorfman-pooling-disjunct-matrices-information-theory"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Matemáticas e Informática"
tags:
  - "Combinatorics"
  - "Information Theory"
  - "Group Testing"
  - "Algorithms"
  - "Mathematics"
math: true
draft: false
---

Supongamos que en una población de $1.000$ personas se oculta exactamente un individuo infectado (positivo). ¿Cuántas pruebas diagnósticas se necesitan para identificar a esa persona con un $100\,\%$ de certeza?

El sentido común sugiere analizar a las $1.000$ personas una por una, realizando $1.000$ pruebas. Sin embargo, las matemáticas y la teoría de la información revelan algo extraordinario. Si podemos mezclar (*poolear*) muestras biológicas de modo que un solo ensayo responda a la pregunta binaria *«¿Hay al menos una muestra positiva en esta mezcla?»*, entonces <strong>la búsqueda adaptativa por bipartición requiere tan solo $10$ pruebas</strong>. Y lo que es aún más sorprendente: <strong>incluso si fijamos de antemano todo el esquema de mezclas y ejecutamos todas las pruebas simultáneamente en una única tanda paralela (prueba de grupo no adaptativa), bastan unas pocas docenas de pruebas</strong> para identificar al individuo positivo sin necesidad de repetir ningún análisis.

Lo que parece un truco de magia es en realidad una rama fundamental de la matemática discreta, la estadística, la teoría de códigos y la teoría de la información conocida como <strong>Group Testing (pruebas grupales)</strong> y <strong>búsqueda combinatoria (Combinatorial Search)</strong>. En este artículo exploramos toda su estructura matemática: desde el artículo histórico de Robert Dorfman en 1943 y las cotas inferiores de entropía de Claude Shannon, pasando por el clásico problema de las 12 monedas y la búsqueda binaria generalizada de Hwang, hasta las <strong>matrices $d$-disyuntas (códigos superpuestos)</strong> de Kautz y Singleton sobre cuerpos finitos (Reed-Solomon), el <strong>sensado comprimido (Compressed Sensing)</strong> y el cribado genómico masivo (P-BEST).

---

## 1. El avance de 1943: El agrupamiento en dos etapas de Robert Dorfman

### 1.1 La Segunda Guerra Mundial y el cuello de botella de la prueba de Wassermann

La historia matemática del Group Testing nació en diciembre de 1943, cuando el estadístico <strong>Robert Dorfman</strong> publicó en *The Annals of Mathematical Statistics* su célebre artículo de seis páginas *"The Detection of Defective Members of Large Populations"*.

Durante la Segunda Guerra Mundial, el Ejército de los Estados Unidos necesitaba detectar la sífilis en millones de reclutas mediante la prueba serológica de Wassermann. Como la prevalencia $p$ era muy baja (típicamente $p \approx 0{,}01$ a $p \approx 0{,}001$), analizar a cada soldado individualmente desperdiciaba más del $99\,\%$ de los reactivos en confirmar resultados negativos.

Dorfman propuso un <strong>algoritmo de agrupamiento en dos etapas (Two-Stage Pooling)</strong>: dividir a los $N$ individuos en grupos disjuntos (pools) de tamaño $k$.

### 1.2 El algoritmo de dos etapas de Dorfman

Supongamos que cada persona da positivo de manera independiente con probabilidad $p$ y negativo con $q=1-p$. En la primera etapa se analiza una mezcla con $k$ muestras. Si el pool es negativo, las $k$ personas quedan descartadas con una sola prueba. Si es positivo, se analizan por separado las $k$ muestras originales: el coste total de ese pool es $1+k$ pruebas.

1. <strong>Etapa 1 (Prueba de grupo)</strong>: Mezclar las $k$ muestras del grupo y realizar $1$ sola prueba sobre la mezcla.
   - <strong>Si el grupo resulta Negativo</strong> (probabilidad $(1 - p)^k$): ¡los $k$ individuos quedan descartados simultáneamente consumiendo <strong>$1$ sola prueba</strong>!
   - <strong>Si el grupo resulta Positivo</strong> (probabilidad $1 - (1 - p)^k$): al menos uno de los $k$ miembros es positivo; se pasa a la Etapa 2.
2. <strong>Etapa 2 (Reanálisis individual)</strong>: Analizar individualmente las $k$ muestras originales del grupo positivo (consumiendo $1 + k$ pruebas en total para ese grupo).

```mermaid
flowchart TD
    A["Dividir N muestras en grupos disjuntos (pools) de tamaño k"] --> B["Etapa 1: Realizar 1 prueba sobre la mezcla de k muestras"]
    B --> C{"¿Resultado de la prueba grupal?"}
    C -- "Negativo: probabilidad (1 - p)^k" --> D["¡Los k individuos quedan confirmados como negativos!<br/>(Pruebas consumidas en total: 1)"]
    C -- "Positivo: probabilidad 1 - (1 - p)^k" --> E["Etapa 2: Analizar individualmente a los k miembros<br/>(Pruebas consumidas en total: 1 + k)"]
```

### 1.3 Número esperado de pruebas y tamaño óptimo del grupo $k^*$

La probabilidad de que las $k$ personas de un pool sean negativas es $(1-p)^k$. Por tanto, el número esperado de pruebas para procesar un pool es:

$$\mathbb{E}[T_{\text{pool}}] = 1\cdot(1-p)^k+(1+k)\left[1-(1-p)^k\right]=1+k\left[1-(1-p)^k\right]$$

Al dividir entre $k$ se obtiene el número esperado de pruebas por persona:

$$f(k)=\frac{\mathbb{E}[T]}{N}=\frac{1}{k}+1-(1-p)^k$$

Para $p\ll1$ y $kp\ll1$, la aproximación de Taylor $(1-p)^k\approx1-kp$ da:

$$f(k)\approx\frac{1}{k}+kp$$

El primer término es el coste inicial del pool por persona; el segundo aproxima el coste de las pruebas individuales que se activan cuando un pool da positivo. Al derivar respecto de $k$ y hacer cero la derivada:

$$\frac{d}{dk}\left(\frac{1}{k}+kp\right)=-\frac{1}{k^2}+p=0\implies k^*\approx\frac{1}{\sqrt{p}}$$

Al sustituir este valor se obtiene:

$$\frac{\mathbb{E}[T]_{\min}}{N}\approx2\sqrt{p}$$

> [!TIP]
> <strong>La ley de la raíz cuadrada de Dorfman y la mejora de Finucan</strong>: Si se conserva el término de segundo orden, $(1-p)^k\approx1-kp+\frac{k(k-1)}{2}p^2$, la aproximación de Finucan (1964) para el óptimo entero es $k^*\approx1/\sqrt{p}+1/2$.

### 1.4 Ejemplos numéricos de la reducción de pruebas

Veamos con números concretos el impacto de esta ley:
- <strong>Cuando la prevalencia es $p = 0{,}01$ ($1\,\%$)</strong>: el tamaño óptimo de grupo es $k^* \approx \frac{1}{\sqrt{0{,}01}} = 10$ (óptimo entero exacto: $k^* = 11$), y el número esperado de pruebas por persona cae a $\frac{\mathbb{E}[T]}{N} \approx 0{,}20$ (exacto: $0{,}1956$). ¡Cribamos a $1.000$ personas con solo <strong>$196$ pruebas en lugar de $1.000$, logrando un ahorro del $80{,}4\,\%$</strong>!
- <strong>Cuando la prevalencia es $p = 0{,}0001$ ($0{,}01\,\%$)</strong>: el tamaño óptimo aproximado es $k^*\approx100$ (el óptimo entero exacto es $101$) y el coste baja a $0{,}02$ pruebas por persona, ¡<strong>reduciendo el número de pruebas en un $98\,\%$</strong>!

| Prevalencia $p$ | Tasa de positivos | Óptimo asintótico $1/\sqrt{p}$ | Óptimo exacto $k^*$ | Pruebas esperadas / persona $\mathbb{E}[T]/N$ | Pruebas por cada $1.000$ personas | Reducción |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| $p = 0{,}10$ | $1$ de cada $10$ | $3{,}16$ | $4$ | $0{,}5939$ | $594$ pruebas | $40{,}6\,\%$ |
| $p = 0{,}05$ | $1$ de cada $20$ | $4{,}47$ | $5$ | $0{,}4262$ | $426$ pruebas | $57{,}4\,\%$ |
| $p = 0{,}01$ | $1$ de cada $100$ | $10{,}0$ | $11$ | $0{,}1956$ | $196$ pruebas | <strong>$80{,}4\,\%$</strong> |
| $p = 0{,}001$ | $1$ de cada $1.000$ | $31{,}6$ | $32$ | $0{,}0628$ | $63$ pruebas | <strong>$93{,}7\,\%$</strong> |
| $p = 0{,}0001$ | $1$ de cada $10.000$ | $100{,}0$ | $101$ | $0{,}01995$ | $20$ pruebas | <strong>$98{,}0\,\%$</strong> |


En 1957, Andrew Sterrett mejoró la segunda etapa: dentro de un pool positivo se analizan muestras individuales hasta hallar el primer positivo; después se mezclan las muestras aún no analizadas. Si ese minipool es negativo, basta una prueba adicional. Para prevalencias pequeñas, el coste asintótico por persona baja de $2\sqrt{p}$ a aproximadamente $\sqrt{2p}\approx1{,}414\sqrt{p}$.

---

## 2. Cotas inferiores de la teoría de la información: ¿cuántas pruebas son necesarias como mínimo?

El método de Dorfman reduce el número esperado de pruebas cuando la prevalencia es baja. ¿Hasta dónde pueden reducirlo los algoritmos con más etapas o diseños de mezcla más elaborados? La combinatoria y la teoría de la información fijan límites que ningún método puede superar.

### 2.1 Cota combinatoria de conteo

Supongamos que entre $N$ muestras hay exactamente $d$ positivas, de modo que el conjunto desconocido $S\subset[N]$ tiene tamaño $d$. Hay $\binom{N}{d}$ conjuntos posibles. Cada prueba pregunta si un subconjunto $Q\subset[N]$ contiene al menos un positivo y devuelve un solo bit. Por tanto, después de $T$ pruebas hay como máximo $2^T$ secuencias de resultados. Para identificar sin error todos los conjuntos posibles es necesario que:

$$2^T\ge\binom{N}{d}\implies T\ge\log_2\binom{N}{d}$$

Si hay como máximo $d$ positivos, el número de estados posibles es $\sum_{i=0}^{d}\binom{N}{i}$. Para $d\ll N$, las cotas usuales de los coeficientes binomiales dan la escala asintótica:

$$T\ge\log_2\binom{N}{d}=d\log_2\frac{N}{d}+O(d)$$

### 2.2 Cota de entropía de Shannon en el modelo probabilístico

Supongamos ahora que cada persona es positiva de manera independiente con probabilidad $p$. El vector de estados $\mathbf{X}=(X_1,\ldots,X_N)$ contiene variables Bernoulli independientes y su entropía total es:

$$H(\mathbf{X})=\sum_{i=1}^{N}H(X_i)=N H_2(p),\qquad H_2(p)=-p\log_2p-(1-p)\log_2(1-p)$$

Una prueba binaria aporta como máximo un bit. Por tanto, una reconstrucción sin error debe satisfacer:

$$\mathbb{E}[T]\ge N H_2(p)\implies\frac{\mathbb{E}[T]}{N}\ge H_2(p)$$

Para $p\ll1$, la expansión de la entropía es:

$$H_2(p)\approx p\log_2\frac{1}{p}+\frac{p}{\ln2}$$

Al sustituir $d=Np$, el término principal vuelve a ser $d\log_2(N/d)$. Si se permite una probabilidad de error pequeña, la desigualdad de Fano da una cota cercana.

> [!IMPORTANT]
> <strong>Brecha entre Dorfman y el límite de información</strong>: Con $N=1.000$ y un positivo ($d=1$, $p=0{,}001$), las pruebas individuales requieren $1.000$ ensayos. El método de Dorfman necesita aproximadamente $2\sqrt{Nd}\approx63$, mientras que la cota de conteo solo exige $\lceil\log_2\binom{1000}{1}\rceil=10$. Más etapas adaptativas o diseños no adaptativos más sofisticados pueden cerrar parte de esa brecha.
---

## 3. Group Testing adaptativo frente a diseños no adaptativos

### 3.1 Búsqueda binaria y división generalizada de Hwang

En el <strong>Group Testing adaptativo</strong>, cada pool se elige según los resultados anteriores. Si hay exactamente un positivo entre $N$ personas, la bipartición reduce a la mitad los candidatos en cada prueba y requiere $\lceil\log_2N\rceil$ pruebas; para $N=1.000$, son $10$.

Cuando hay $d>1$ positivos, repetir la búsqueda de manera independiente costaría del orden de $d\log_2N$. El algoritmo de división generalizada de Frank K. Hwang (1972) elige entre los $n$ candidatos aún no clasificados un pool de tamaño $2^\alpha$, con $\alpha=\left\lfloor\log_2\frac{n-d+1}{d}\right\rfloor$.

Así el tamaño del pool es del orden de $n/d$. Si el pool es negativo, sus muestras se descartan con una prueba. Si es positivo, se localiza dentro de él un positivo mediante búsqueda binaria y se continúa con los candidatos restantes. El total está acotado por:

$$T\le d\log_2\frac{N}{d}+O(d)$$

Esta cota alcanza la escala de la cota combinatoria. En el modelo probabilístico, el algoritmo recursivo de Sobel y Groll (1959), basado en programación dinámica, también se aproxima a la cota de entropía $NH_2(p)$.

### 3.2 El problema de las 12 monedas: información ternaria

Hay $12$ monedas visualmente iguales; una es falsa y puede ser más pesada o más ligera. Existen $24$ hipótesis. Una balanza de dos platillos tiene tres resultados: izquierda más pesada $(-1)$, equilibrio $(0)$ o derecha más pesada $(+1)$. Tres pesadas pueden distinguir hasta:

$$3^T=3^3=27\ge24$$

Pesar seis monedas contra seis no sirve: el equilibrio sería imposible y cada uno de los dos resultados restantes dejaría $12$ hipótesis, más de las $3^2=9$ que pueden resolverse en dos pesadas. En cambio, se pesan $\{1,2,3,4\}$ contra $\{5,6,7,8\}$ y se dejan $\{9,10,11,12\}$ fuera. Los tres resultados iniciales corresponden a ocho hipótesis cada uno.

1. **Primera pesada: $\{1,2,3,4\}$ contra $\{5,6,7,8\}$.**
   - **Equilibrio:** Las monedas $1$ a $8$ son auténticas y la falsa está entre $9$ y $12$. En la segunda pesada se comparan las auténticas $1,2,3$ con $9,10,11$. Si hay equilibrio, la moneda $12$ es falsa; se compara con una auténtica en la tercera pesada para saber si pesa más o menos. Si hay inclinación, la dirección indica si una de $9,10,11$ es más pesada o más ligera; se comparan $9$ y $10$ en la última pesada. Si no se inclina, la falsa es $11$.
   - **Baja el lado izquierdo:** Las únicas posibilidades son $1H,2H,3H,4H,5L,6L,7L,8L$; $H$ significa pesada y $L$, ligera. Las monedas $9$ a $12$ son auténticas.
2. **Segunda pesada tras una inclinación a la izquierda: $\{1,2,5\}$ contra $\{3,6,9\}$**, con la moneda auténtica $9$ y dejando $4,7,8$ fuera.
   - **Baja el lado izquierdo:** Quedan $1H,2H,6L$. Se comparan $1$ y $2$ en la tercera pesada: la más pesada es falsa; si hay equilibrio, la falsa es la moneda $6$ ligera.
   - **Baja el lado derecho:** Quedan $3H,5L$. Se compara la moneda $3$ con la auténtica $9$.
   - **Equilibrio:** Quedan $4H,7L,8L$. Se comparan $7$ y $8$: la más ligera es falsa; si hay equilibrio, la moneda $4$ es más pesada.

Una inclinación a la derecha en la primera pesada se resuelve de forma simétrica.

> [!NOTE]
> La cota de conteo por sí sola no garantiza que $13$ monedas puedan resolverse en tres pesadas, aunque haya $2\cdot13=26\le27$ hipótesis. Sin una moneda auténtica de referencia, la primera pesada debe poner el mismo número $k$ a cada lado. Para que una inclinación deje como máximo nueve hipótesis, $2k\le9$, así que $k\le4$. Pero entonces quedan al menos $13-2k\ge5$ monedas fuera, es decir, al menos $2(13-2k)\ge10$ hipótesis si hay equilibrio: demasiadas para las dos pesadas restantes.

### 3.3 Por qué los laboratorios de PCR tienen dificultades con la adaptación

Una ronda de RT-PCR dura aproximadamente entre dos y tres horas. Con diez etapas adaptativas, cada mezcla nueva debe esperar el resultado anterior y el proceso puede superar las $30$ horas. Abrir y transferir repetidamente las muestras también aumenta el trabajo y el riesgo de contaminación. Los diseños no adaptativos fijan los pools de antemano y ejecutan las pruebas en paralelo en una sola ronda.
---

## 4. Group Testing no adaptativo y matrices $d$-disyuntas

### 4.1 La matriz de pools $\mathbf{M}$ y la superposición OR booleana

William H. Kautz y Richard C. Singleton (1964) formalizaron el diseño no adaptativo mediante una matriz binaria $T\times N$, donde $M_{i,j}=1$ indica que la muestra $j$ participa en el pool $i$. Sea $x_j=1$ si la muestra $j$ es positiva y $x_j=0$ en caso contrario. El resultado del pool $i$ es la operación OR de las muestras que contiene:

$$y_i=\bigvee_{j=1}^{N}(M_{i,j}\land x_j)=\bigvee_{j\in S}M_{i,j}\qquad(i=1,2,\ldots,T)$$

En forma vectorial, el resultado es la superposición OR de las columnas correspondientes al conjunto positivo $S$, donde $|S|\le d$:

$$\mathbf{y}=\mathbf{M}\odot\mathbf{x}=\bigvee_{j\in S}\mathbf{M}_{*,j}$$

### 4.2 Matrices $d$-separables y $d$-disyuntas

El soporte de una columna $\mathbf{M}_{*,j}$ es el conjunto de filas en las que dicha columna vale $1$. Una matriz es <strong>$d$-separable</strong> si dos conjuntos distintos de hasta $d$ columnas siempre producen superposiciones OR distintas:

$$\bigcup_{j\in S_1}\operatorname{supp}(\mathbf{M}_{*,j})\ne\bigcup_{j\in S_2}\operatorname{supp}(\mathbf{M}_{*,j})\qquad(S_1\ne S_2,\ |S_1|,|S_2|\le d)$$

Esto garantiza que el conjunto positivo se puede identificar de forma única, aunque una búsqueda directa entre todas las combinaciones puede costar hasta $O(N^d)$.

Una matriz es <strong>$d$-disyunta (d-Disjunct Matrix)</strong> si el soporte de cualquier columna negativa $j_0\notin S$ no está contenido en la unión de los soportes de hasta $d$ columnas positivas:

$$\operatorname{supp}(\mathbf{M}_{*,j_0})\not\subseteq\bigcup_{j\in S}\operatorname{supp}(\mathbf{M}_{*,j})\qquad(|S|\le d,\ j_0\notin S)$$

En otras palabras, para cada muestra negativa $j_0$ existe al menos una <strong>prueba testigo</strong> (fila $i^*$) en la que participa $j_0$, pero no participa ningún positivo: $M_{i^*,j_0}=1$ y $y_{i^*}=0$.

```mermaid
flowchart TD
    subgraph DisjunctES["Estructura geométrica de una matriz d-disyunta"]
        ColS["Superposición OR de las d columnas positivas<br/>y = ⋁_{j ∈ S} M_{*, j}"]
        ColJ["Columna de cualquier individuo negativo j0 ∉ S<br/>M_{*, j0}"]
        Witness["Existe una fila testigo garantizada i*:<br/>M_{i*, j0} = 1 Y y_{i*} = 0 (¡La prueba i* da Negativo!)"]
        ColS --> Witness
        ColJ --> Witness
        Witness --> Result["El individuo negativo j0 nunca queda oculto por S:<br/>¡Decodificación COMP en tiempo O(TN) sin falsos positivos!"]
    end
```

### 4.3 Decodificación COMP, DD y SCOMP

Con una matriz $d$-disyunta, <strong>COMP (Combinatorial Orthogonal Matching Pursuit)</strong> recupera los positivos en tiempo $O(TN)$. Se eliminan como negativos todos los elementos que aparecen en alguna prueba negativa; las muestras restantes son exactamente las positivas, porque cada columna negativa tiene una fila testigo.

Si se usan diseños probabilísticos que no garantizan disyunción perfecta, pueden emplearse variantes. <strong>DD (Definite Defectives)</strong> descarta primero los negativos seguros y luego identifica como positivos los candidatos que son el único candidato restante en alguna prueba positiva. <strong>SCOMP (Sequential COMP)</strong> añade de forma voraz candidatos positivos para explicar las pruebas positivas que aún no se han cubierto.

### 4.4 Ejemplo de matriz 1-disyunta: 9 muestras y 6 pruebas

Consideremos $N=9$ muestras y como máximo un positivo ($d=1$). Esta matriz $6\times9$ asigna cada muestra a dos pruebas:

$$\mathbf{M}=\begin{pmatrix}
1&1&1&0&0&0&0&0&0\\
0&0&0&1&1&1&0&0&0\\
0&0&0&0&0&0&1&1&1\\
1&0&0&1&0&0&1&0&0\\
0&1&0&0&1&0&0&1&0\\
0&0&1&0&0&1&0&0&1
\end{pmatrix}$$

Si solo la muestra $5$ es positiva, el resultado coincide con la quinta columna:

$$\mathbf{y}=\mathbf{M}_{*,5}=(0,1,0,0,1,0)^\top$$

Las pruebas $2$ y $5$ dan positivo. COMP elimina mediante las pruebas negativas $1,3,4,6$ todas las otras muestras, y solo queda la muestra $5$.
---

## 5. Construcciones de pools: de la cuadrícula 2D a Reed-Solomon

### 5.1 Agrupamiento en cuadrícula y positivos fantasma

Coloquemos $N=100$ muestras en una cuadrícula de $10\times10$ y hagamos diez pools por fila y diez por columna, para un total de $T=20$ pruebas. Si hay un solo positivo, la intersección de la fila y la columna positivas lo identifica. Pero si los positivos están, por ejemplo, en $(2,4)$ y $(6,9)$, dan positivo las filas $R_2,R_6$ y las columnas $C_4,C_9$. También aparecen como candidatos los cruces $(2,9)$ y $(6,4)$, aunque esas muestras sean negativas: son <strong>positivos fantasma</strong>. La cuadrícula es 1-disyunta, pero no 2-disyunta.

### 5.2 Polinomios de Kautz-Singleton sobre cuerpos finitos

Kautz y Singleton (1964) diseñaron pools con evaluaciones de polinomios sobre el cuerpo finito $\mathbb{F}_q$, donde $q$ es una potencia prima. A cada muestra $j$ se le asigna un polinomio distinto de grado como máximo $k-1$:

$$P_j(x)=a_{j,0}+a_{j,1}x+\cdots+a_{j,k-1}x^{k-1}\in\mathbb{F}_q[x]$$

Hay $q^k$ polinomios de este tipo, así que se pueden representar hasta $N=q^k$ muestras. Se eligen $w$ puntos de evaluación $x_m$; para cada punto se crea un pool por cada valor $y\in\mathbb{F}_q$. Así hay $T=wq$ pools, y la muestra $j$ se incluye en $(x_m,y)$ exactamente cuando $y=P_j(x_m)$:

$$N=q^k,\qquad T=wq,\qquad M_{(m,y),j}=1\iff y=P_j(x_m)$$

Dos polinomios distintos de grado como máximo $k-1$ coinciden en no más de $k-1$ puntos. Por ello, una muestra negativa comparte con cada una de las $d$ muestras positivas como máximo $k-1$ pools. Si se eligen suficientes puntos de evaluación, queda al menos un pool testigo:

$$w\ge d(k-1)+1\qquad(w\le q)$$

Por ejemplo, con $q=11$, $k=2$ y $d=2$, bastan $w=3$ puntos de evaluación: se distinguen $121$ muestras mediante $33$ pruebas paralelas.

### 5.3 Número de pruebas y cotas para diseños no adaptativos

Las matrices binarias aleatorias que incluyen cada muestra en un pool con probabilidad $1/(d+1)$ permiten demostrar, mediante una cota de unión, la existencia de matrices $d$-disyuntas con:

$$T=O(d^2\log N)$$

Construcciones explícitas como Kautz-Singleton y Porat-Rothschild alcanzan el mismo orden. Para matrices $d$-disyuntas, D’yachkov y Rykov (1982), Ruszinkó (1994) y Füredi (1996) demostraron, para $d\ge2$, la cota inferior asintótica:

$$T=\Omega\left(\frac{d^2}{\log d}\log N\right)$$

Por tanto, las garantías de error cero en el peor caso no adaptativo suelen requerir más pruebas que los métodos adaptativos. Los diseños probabilísticos que toleran una pequeña probabilidad de error pueden alcanzar $O(d\log N)$.

| Método | Pruebas $T$ | Etapas | Decodificación | Garantía de error |
| :--- | :--- | :--- | :--- | :--- |
| Pruebas individuales | $N$ | $1$ | $O(N)$ | Error cero |
| Método de Dorfman (1943) | $\mathbb{E}[T]\approx2\sqrt{Nd}$ | $2$ | $O(N)$ | Error cero |
| División adaptativa de Hwang | $d\log_2(N/d)+O(d)$ | $O(d\log(N/d))$ | $O(d\log N)$ | Error cero |
| Matriz no adaptativa $d$-disyunta | $O(d^2\log N)$; cota inferior $\Omega((d^2/\log d)\log N)$ | $1$ | $O(TN)$ | Error cero para $|S|\le d$ |
| NAGT probabilístico (DD/LP) | $O(d\log(N/d))$ | $1$ | $O(TN)$ o $\mathrm{poly}(N)$ | Alta probabilidad de éxito |

---

## 6. Ruido, Compressed Sensing y aplicaciones modernas

| Característica | Group Testing adaptativo (Hwang) | Group Testing no adaptativo ($d$-disyunto) | Compressed Sensing |
| :--- | :--- | :--- | :--- |
| <strong>Estructura algebraica</strong> | Árbol de decisión sobre $\{0,1\}$ | Semianillo booleano $(\{0,1\},\lor,\land)$ | Cuerpo real $(\mathbb{R},+,\times)$ |
| <strong>Condición de la matriz</strong> | División adaptativa | $d$-disyunción | Restricted Isometry Property (RIP) o baja coherencia |
| <strong>Número de pruebas</strong> | $d\log_2(N/d)+O(d)$ | $O(d^2\log N)$ exacto / $O(d\log N)$ probabilístico | $O(d\log(N/d))$ |
| <strong>Decodificadores</strong> | Búsqueda binaria secuencial | COMP / DD / SCOMP | OMP / Basis Pursuit ($\ell_1$) |

### 6.1 Dilución y Group Testing con ruido

En pools grandes, la dilución del ARN viral puede llevar una señal positiva por debajo del límite de detección y producir falsos negativos. En RT-PCR, al diluir por un factor $k$, el Ct aumenta aproximadamente $\log_2 k$. Si pueden fallar hasta $e$ resultados, una matriz $(d,2e)$-disyunta debe proporcionar al menos $2e+1$ pruebas testigo por cada muestra negativa. NCOMP usa el número de pruebas negativas para clasificar de forma robusta; la propagación de creencias y la programación lineal también se emplean con modelos probabilísticos de error.

### 6.2 Relación con Compressed Sensing

El Group Testing recupera un vector binario disperso a partir de mediciones OR booleanas, mientras que Compressed Sensing reconstruye un vector disperso real a partir de mediciones lineales:

$$\mathbf{y}=\mathbf{M}\odot\mathbf{x}=\bigvee_{j\in S}\mathbf{M}_{*,j}$$

$$\mathbf{y}=\mathbf{\Phi}\mathbf{x}+\mathbf{e}$$

Para el Group Testing se usan propiedades como la $d$-disyunción; para Compressed Sensing, la propiedad RIP o la baja coherencia. Entre los decodificadores están OMP y Basis Pursuit o LASSO, que aproximan la optimización $\ell_0$ con una optimización $\ell_1$ (en el caso sin ruido):

$$\min_{\mathbf{x}\in\mathbb{R}^N}\|\mathbf{x}\|_1\quad\text{sujeto a}\quad\mathbf{\Phi}\mathbf{x}=\mathbf{y}$$

Si las mediciones de PCR cuantifican la concentración total de ARN en los pools, el modelo puede pasar de OR booleano a sumas lineales no negativas, es decir, a Group Testing cuantitativo o Compressed Sensing no negativo.

### 6.3 Canales de acceso múltiple y supervisión de redes

En Wi-Fi, redes móviles y RFID, muchos dispositivos comparten un canal, aunque solo unos pocos estén activos. Si ninguno de los dispositivos consultados transmite, el canal queda inactivo; si transmite uno o más, se detecta señal o colisión. Esto se puede formular como una prueba grupal de los elementos activos. Los algoritmos de árbol dividen adaptativamente el grupo tras una colisión. Count-Min Sketch y los filtros Bloom también se utilizan para detectar tráfico pesado o inusual en redes.

### 6.4 Bibliotecas genómicas y P-BEST

Los diseños combinatorios se han usado para localizar secuencias concretas en bibliotecas de ADN. Durante la pandemia de COVID-19, P-BEST (Shental et al., *Science Advances*, 2020) empleó una matriz de agrupamiento de tipo Reed-Solomon para analizar $384$ muestras en $48$ reacciones PCR paralelas; cada muestra se distribuyó en seis pools. El texto japonés indica que se podían identificar hasta cuatro o cinco positivos en una ronda y multiplicar por ocho la capacidad. Estas cifras no se han verificado aquí de forma independiente frente al estudio primario.

---

## 7. Conclusión: superponer y separar como principio matemático

1. El pooling de dos etapas de Dorfman reduce, con prevalencia baja, las pruebas esperadas por persona a aproximadamente $2\sqrt{p}$.
2. La cota combinatoria y la entropía de Shannon exigen un mínimo del orden de $d\log_2(N/d)$ pruebas.
3. La búsqueda generalizada de Hwang se aproxima a esa escala mediante pruebas adaptativas.
4. Las matrices $d$-disyuntas permiten pruebas paralelas y decodificación COMP en $O(TN)$, aunque las garantías de error cero en el peor caso pueden requerir más pruebas.
5. Estas ideas también aparecen en Compressed Sensing, la resolución de colisiones y el cribado genómico de alto rendimiento.

El Group Testing combina muestras según un patrón calculado y separa los positivos individuales a partir de resultados lógicos, extrayendo más información de un número limitado de mediciones.
