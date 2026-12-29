---
title: "¿Más escaños en total pero un escaño menos para tu estado? Las paradojas matemáticas del reparto justo"
description: "Desde el primer veto presidencial de George Washington en 1792 hasta el teorema de imposibilidad de Balinski-Young (1982), pasando por las paradojas de Alabama, de la población y de los nuevos estados, y los métodos de divisores (Jefferson/D'Hondt, Adams, Webster/Sainte-Laguë, Huntington-Hill)."
slug: "apportionment-paradoxes-alabama-paradox-hamilton-jefferson-fair-representation"
date: "2026-10-14T02:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Matemáticas"
tags:
  - "Reparto de escaños"
  - "Teoría de la elección social"
  - "Matemáticas discretas"
  - "Paradoja"
  - "Matemáticas"
math: true
draft: false
---

«Reparta de forma justa los escaños enteros de un parlamento entre los estados (o partidos políticos) en proporción a su población».

Ante esta tarea, casi cualquier persona recurre a la aritmética elemental de proporciones y redondeo: se divide la población nacional total entre el número total de escaños para obtener el «divisor estándar» (habitantes por escaño) y luego se divide la población de cada estado entre dicho divisor. Como aparecen números decimales como $7{,}73$ o $1{,}36$ escaños, primero se asigna a cada estado su parte entera ($7$ y $1$) y después se reparten los escaños sobrantes uno a uno a los estados con los mayores restos decimales ($,73$, $,36$, etc.). ¿Acaso podría existir un método más natural, transparente e indiscutiblemente justo?

Sin embargo, en 1880, Charles W. Seaton, oficial mayor de la Oficina del Censo de los Estados Unidos, descubrió una pesadilla matemática al calcular el reparto de la Cámara de Representantes con este mismo método (el <strong>método de Hamilton</strong> o <strong>método del resto mayor / Hare-Niemeyer</strong>): cuando el tamaño total de la Cámara se <strong>incrementó en un solo escaño</strong> de $299$ a $300$ escaños —sin que cambiara la población de ningún estado—, ¡el estado de <strong>Alabama vio reducida su asignación de $8$ escaños a $7$ escaños</strong>!

Hacer más grande el pastel total redujo la porción de un participante: esta <strong>paradoja de Alabama</strong> fue seguida por el descubrimiento de la <strong>paradoja de la población</strong> (un estado con rápido crecimiento demográfico pierde un escaño frente a otro de crecimiento más lento) y la <strong>paradoja de los nuevos estados</strong> (la admisión de un nuevo estado con sus escaños justos altera los escaños entre estados antiguos no relacionados). En 1982, <strong>Michel Balinski</strong> y <strong>H. Peyton Young</strong> demostraron el célebre <strong>teorema de imposibilidad de Balinski-Young</strong>: <strong>es matemáticamente imposible que un método de reparto cumpla simultáneamente la regla de la cuota y la monotonía poblacional (una población de crecimiento relativo más rápido no pierde un escaño frente a otra que crece más despacio)</strong>.

---

## 1. La crisis constitucional de 1792: Hamilton contra Jefferson y el primer veto presidencial

El Artículo I, Sección 2 de la Constitución de EE. UU. de 1787 establecía que los representantes se repartirían entre los estados «según sus respectivos números», sin exceder de uno por cada $30.000$ habitantes. Tras el primer censo de 1790 ($P = 3.615.920$ habitantes en $15$ estados), el Congreso aprobó una ley con $H = 120$ escaños (divisor estándar $D = P/H = 30.132{,}67$).

El secretario del Tesoro, <strong>Alexander Hamilton</strong>, propuso el <strong>método del resto mayor (método de Hamilton)</strong>: asignar primero $\lfloor p_i / D \rfloor$ escaños ($112$ en total) y otorgar los $R = 8$ escaños restantes a los $8$ estados con mayores partes fraccionarias. El secretario de Estado, <strong>Thomas Jefferson</strong>, y el presidente <strong>George Washington</strong> (ambos de Virginia) se opusieron rotundamente: además de perjudicar a Virginia, los estados pequeños redondeados hacia arriba —como Delaware ($55.540$ habitantes, $2$ escaños)— obtenían <strong>un representante por cada $27.770$ habitantes</strong>, ¡violando el límite constitucional de $30.000$!

Jefferson propuso como alternativa el <strong>método de Jefferson (conocido en Europa como método D'Hondt)</strong>: elegir un divisor común $x$ (por ejemplo, $x = 33.000$) y truncar siempre a la parte entera inferior ($a_i = \lfloor p_i / x \rfloor$) hasta que la suma sea igual a $H$. El <strong>5 de abril de 1792</strong>, George Washington ejerció el <strong>primer veto presidencial de la historia de Estados Unidos</strong> contra la ley de Hamilton, ¡desencadenado por una disputa sobre <strong>algoritmos matemáticos de redondeo</strong>!

---

## 2. Formulación matemática y la regla de la cuota (Quota Rule)

Sean $s \ge 2$ estados con vector de población $\mathbf{p} = (p_1, \dots, p_s)$, población total $P = \sum_{i=1}^s p_i$ y un parlamento de $H \in \mathbb{Z}_{>0}$ escaños. El <strong>divisor estándar $D$</strong> y la <strong>cuota exacta $q_i$</strong> del estado $i$ son:

$$D = \frac{P}{H}, \qquad q_i = \frac{p_i}{D} = H \cdot \frac{p_i}{P}, \qquad \sum_{i=1}^s q_i = H$$

Al redondear el número real $q_i$ a un entero $a_i \in \mathbb{Z}_{\ge 0}$ ($\sum_{i=1}^s a_i = H$), el axioma mínimo de justicia exige que cada estado reciba su <strong>cuota inferior $\lfloor q_i \rfloor$</strong> o su <strong>cuota superior $\lceil q_i \rceil$</strong>. Esta es la <strong>regla de la cuota (Quota Rule)</strong>:

$$\lfloor q_i \rfloor \le a_i \le \lceil q_i \rceil \quad (\forall i \in \{1, 2, \dots, s\})$$

El <strong>método de Hamilton (resto mayor / Hare-Niemeyer)</strong> descompone $q_i = \lfloor q_i \rfloor + r_i$ con $r_i \in [0, 1)$, asigna $\lfloor q_i \rfloor$ escaños y reparte los $R = H - \sum \lfloor q_i \rfloor = \sum r_i$ escaños sobrantes a los $R$ estados con mayores restos $r_i$:

$$q_i = \lfloor q_i \rfloor + r_i \quad (0 \le r_i < 1), \qquad R = H - \sum_{i=1}^s \lfloor q_i \rfloor = \sum_{i=1}^s r_i \in \{0, 1, \dots, s-1\}$$

$$a_i = \begin{cases} \lfloor q_i \rfloor + 1 & (r_i \text{ está entre los } R \text{ restos mayores}) \\ \lfloor q_i \rfloor & (\text{en caso contrario}) \end{cases}$$

Por construcción, el método de Hamilton <strong>cumple la regla de la cuota el $100\%$ de las veces</strong>.

---

## 3. Algoritmo del método de Hamilton (resto mayor / Hare-Niemeyer)

El método de Hamilton también se conoce como <strong>método del resto mayor</strong> o <strong>método Hare-Niemeyer</strong>, nombre adoptado cuando Thomas Hare y Horst Niemeyer redescubrieron el procedimiento en el contexto de la representación proporcional europea. Sus pasos son:

1. Calcular cada cuota exacta $q_i=H(p_i/P)$ y separarla en su parte entera y su resto: $q_i=\lfloor q_i\rfloor+r_i$, con $0\le r_i<1$.
2. Asignar primero las cuotas inferiores y calcular los escaños restantes:

$$R=H-\sum_{i=1}^s\lfloor q_i\rfloor=\sum_{i=1}^s r_i, \qquad 0\le R\le s-1$$

3. Elegir los $R$ mayores restos y añadir un escaño a cada estado seleccionado:

$$a_i=\begin{cases}\lfloor q_i\rfloor+1 & (r_i \text{ está entre los } R \text{ restos mayores})\\lfloor q_i\rfloor & (\text{en caso contrario})\end{cases}$$

Así, cada estado recibe su cuota inferior o esta más un escaño, por lo que el método siempre cumple la regla de la cuota. En 1850, el Congreso estadounidense lo adoptó oficialmente con el nombre de <strong>método de Vinton</strong>, por el representante Samuel Vinton. Parecía que la regla de la cuota resolvería para siempre el reparto, hasta que aparecieron las paradojas.

---

## 4. Anatomía completa de las tres grandes paradojas de reparto

Entre 1880 y 1907, los datos reales del censo estadounidense revelaron tres paradojas demoledoras en el método de Hamilton:

```mermaid
flowchart TD
    H["Método de Hamilton (Resto mayor / Hare-Niemeyer)<br/>Garantiza al 100% la regla de la cuota ⌊q_i⌋ ≤ a_i ≤ ⌈q_i⌉"]
    P1["1. Paradoja de Alabama (1880)<br/>Aumenta el total de escaños H, pero un estado pierde un escaño<br/>(Violación de la monotonía de la Cámara)"]
    P2["2. Paradoja de la población (1900)<br/>Un estado que crece más rápido pierde un escaño frente a otro más lento<br/>(Violación de la monotonía poblacional)"]
    P3["3. Paradoja de los nuevos estados (1907)<br/>La entrada de un nuevo estado con sus escaños justos invierte escaños entre estados existentes<br/>(Violación de la consistencia)"]
    CAUSE["Causa matemática: La cuota exacta q_i = H·(p_i/P) avanza a una velocidad proporcional<br/>al peso p_i/P del estado, haciendo que los restos r_i de los estados grandes adelanten a los pequeños"]

    H --> P1
    H --> P2
    H --> P3
    P1 --> CAUSE
    P2 --> CAUSE
    P3 --> CAUSE
```

### 4.1 La paradoja de Alabama (1880) y demostración numérica con 3 estados ($H = 10 \to 11$)

En 1880, al pasar de $H = 299$ a $H = 300$, la cuota de Alabama solo subió $+0{,}025$ ($7{,}646 \to 7{,}671$), mientras que Texas ($9{,}640 \to 9{,}672$, $+0{,}032$) e Illinois ($18{,}640 \to 18{,}702$, $+0{,}062$) aumentaron sus restos mucho más rápido y adelantaron simultáneamente a Alabama. Demostrémoslo en un modelo exacto de $3$ estados ($P = 1000$):

| Estado | Cuota exacta con $H=299$ | Escaños con $H=299$ | Cuota exacta con $H=300$ | Escaños con $H=300$ | Cambio |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Alabama | $7{,}646$ (resto $0{,}646$) | $8$ | $7{,}671$ (resto $0{,}671$) | $7$ | $-1$ |
| Texas | $9{,}640$ (resto $0{,}640$) | $9$ | $9{,}672$ (resto $0{,}672$) | $10$ | $+1$ |
| Illinois | $18{,}640$ (resto $0{,}640$) | $18$ | $18{,}702$ (resto $0{,}702$) | $19$ | $+1$ |

| Estado | Población $p_i$ | Cuota $q_i$ ($H=10$) | Piso $\lfloor q_i \rfloor$ y resto $r_i$ ($H=10$) | <strong>Escaños $a_i$ ($H=10$)</strong> | Cuota $q_i'$ ($H=11$) | Piso $\lfloor q_i' \rfloor$ y resto $r_i'$ ($H=11$) | <strong>Escaños $a_i'$ ($H=11$)</strong> |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| <strong>Estado A</strong> | $433$ | $4{,}330$ | $4$ ($r_A = 0{,}330$: 2.º) | <strong>$4$ escaños</strong> | $4{,}763$ | $4$ ($r_A' = \mathbf{0{,}763}$: 1.º) | <strong>$5$ escaños</strong> ($+1$) |
| <strong>Estado B</strong> | $431$ | $4{,}310$ | $4$ ($r_B = 0{,}310$: 3.º) | <strong>$4$ escaños</strong> | $4{,}741$ | $4$ ($r_B' = \mathbf{0{,}741}$: 2.º) | <strong>$5$ escaños</strong> ($+1$) |
| <strong>Estado C</strong> | $136$ | $1{,}360$ | $1$ ($r_C = \mathbf{0{,}360}$: 1.º) | <strong>$2$ escaños</strong> | $1{,}496$ | $1$ ($r_C' = 0{,}496$: 3.º) | <strong>$1$ escaño</strong> (<strong>$-1$</strong>) |
| <strong>Total</strong> | <strong>$1000$</strong> | <strong>$10{,}000$</strong> | Suma pisos $= 9$ ($R=1$) | <strong>$10$ escaños</strong> | <strong>$11{,}000$</strong> | Suma pisos $= 9$ ($R'=2$) | <strong>$11$ escaños</strong> |

Al subir $H$ de $10$ a $11$, los estados grandes A y B avanzan $+0{,}433$ y $+0{,}431$ frente a solo $+0{,}136$ del pequeño Estado C: sus restos ($0{,}763$ y $0{,}741$) superan a $r_C' = 0{,}496$, y el Estado C cae de <strong>$2$ escaños a $1$ escaño</strong> (violación de la <strong>monotonía de la Cámara</strong>).

### 4.2 La paradoja de la población (1900): Virginia y Maine

Entre 1890 y 1900, la población de Virginia pasó de aproximadamente 1,656 millones a 1,854 millones ($+12.0\%$); Maine pasó de 661.000 a 694.000 habitantes ($+5.0\%$). Sin embargo, con $H=386$, Virginia perdió un escaño (de $10$ a $9$) y Maine ganó uno (de $3$ a $4$). El ejemplo de tres estados muestra el mecanismo. Al inicio, $p_A=427$, $p_B=435$ y $p_C=138$; diez años después, A baja a $385$, B sube a $465$ y C a $150$:

| Estado | Población inicial | Cuota inicial (resto) | Escaños iniciales | Crecimiento | Población posterior | Cuota posterior (resto) | Escaños posteriores | Cambio |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| A | $427$ | $4{,}270$ ($0{,}270$) | $4$ | $-9{,}84\%$ | $385$ | $3{,}850$ ($0{,}850$) | $4$ | $0$ |
| B | $435$ | $4{,}350$ ($0{,}350$) | $4$ | $+6{,}90\%$ | $465$ | $4{,}650$ ($0{,}650$) | $5$ | $+1$ |
| C | $138$ | $1{,}380$ ($0{,}380$) | $2$ | $+8{,}70\%$ | $150$ | $1{,}500$ ($0{,}500$) | $1$ | $-1$ |
| Total | $1000$ | $10{,}000$ (restos: $1$ escaño) | $10$ | — | $1000$ | $10{,}000$ (restos: $2$ escaños) | $10$ | — |

Aunque C creció proporcionalmente más que B, la cuota absoluta de B aumentó $0{,}300$, frente a $0{,}120$ de C. Además, al caer la cuota de A de $4{,}270$ a $3{,}850$, su resto saltó a $0{,}850$. A conserva cuatro escaños, B sube a cinco y el estado C, de crecimiento relativo más rápido que B, baja de dos a uno. Es una violación de la <strong>monotonía poblacional</strong>.

### 4.3 La paradoja de los nuevos estados (1907): Oklahoma, Nueva York y Maine

En 1907, Oklahoma ingresó con cinco escaños y el tamaño de la Cámara pasó de $386$ a $391$. Al recalcular el reparto, Nueva York bajó de $38$ a $37$ escaños y Maine subió de $3$ a $4$, aunque la población de los estados existentes no había cambiado.

En un modelo reducido, A y B suman $1000$ habitantes y reciben $10$ escaños. A tiene $842$ habitantes y recibe ocho escaños; B tiene $158$ habitantes y recibe dos. Luego se incorpora C con $165$ habitantes y dos escaños, por lo que el nuevo total es $H'=12$ y $P'=1165$:

| Estado | Población | Cuota antes | Escaños antes | Cuota después | Piso y resto posteriores | Escaños después | Cambio |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| A | $842$ | $8{,}420$ (resto $0{,}420$) | $8$ | $8{,}673$ | $8$ ($0{,}673$, puesto 2) | $9$ | $+1$ |
| B | $158$ | $1{,}580$ (resto $0{,}580$) | $2$ | $1{,}627$ | $1$ ($0{,}627$, puesto 3) | $1$ | $-1$ |
| Nuevo estado C | $165$ | — | — | $1{,}700$ | $1$ ($0{,}700$, puesto 1) | $2$ | se incorporan 2 |
| Total | $1165$ | $10{,}000$ (resta 1) | $10$ | $12{,}000$ (restan 2) | suma de pisos $10$ | $12$ | — |

El divisor estándar baja de $100$ a $1165/12\\approx97{,}083$. Las cuotas se multiplican por $1{,}03004$: A aumenta $0{,}253$ y B solo $0{,}047$. El resto de A ($0{,}673$) supera al de B ($0{,}627$), de modo que A le quita un escaño a B junto con la llegada de C. Esta es la <strong>paradoja de los nuevos estados</strong> y muestra que el método de Hamilton no mantiene la consistencia.

---

## 5. Teoría unificada de los métodos de divisores (promedios mayores) y funciones hito $d(n)$

Los <strong>métodos de divisores</strong> dividen cada población $p_i$ entre un divisor común ajustable $x > 0$ y redondean el cociente $q = p_i / x$ mediante una <strong>función hito (Signpost Function) $d(n) \in [n, n+1]$</strong>:

$$[q]_d = n \iff d(n-1) < q < d(n), \qquad a_i = \left[\frac{p_i}{x}\right]_d, \qquad \sum_{i=1}^s a_i = H$$

Se define $d(-1)=0$. Cuando $q=d(n)$ coincide con el límite, el resultado puede ser $n$ o $n+1$, según la regla de desempate adoptada.

Despejando $x$ de $d(a_i - 1) \le p_i / x \le d(a_i)$ se obtiene la <strong>equivalencia exacta con el método de los promedios mayores (valores de prioridad)</strong>:

$$\frac{p_i}{d(a_i)} \le x \le \frac{p_i}{d(a_i - 1)}$$

La prioridad para asignar el escaño $(n+1)$ al estado $i$ se define como:

$$\text{Priority}(i, n) = \frac{p_i}{d(n)}$$

Asignar los $H$ escaños equivale exactamente a otorgarlos a los $H$ mayores <strong>valores de prioridad $\text{Priority}(i, n) = \frac{p_i}{d(n)}$</strong>. Como el orden global no cambia al incrementar $H$ y la razón de prioridades cumple:

$$\frac{p_i'}{p_j'} \ge \frac{p_i}{p_j} \implies \frac{p_i' / d(n)}{p_j' / d(m)} = \frac{p_i'}{p_j'} \cdot \frac{d(m)}{d(n)} \ge \frac{p_i}{p_j} \cdot \frac{d(m)}{d(n)} = \frac{p_i / d(n)}{p_j / d(m)}$$

<strong>¡todos los métodos de divisores son completamente inmunes a las tres paradojas!</strong>

### Comparación de los cinco métodos de divisores históricos

| Nombre del método (Alias electoral) | Autores y año | Función hito $d(n)$ | Sucesión de divisores $d(0), d(1), d(2), \dots$ | Escaños mín. | Sesgo de tamaño y criterio de optimización | Riesgo frente a la regla de la cuota |
| :--- | :--- | :---: | :---: | :---: | :--- | :--- |
| <strong>1. Método de Jefferson</strong> (<strong>D'Hondt</strong>) | Jefferson (1792)<br/>D'Hondt (1878) | $n + 1$ (Piso $\lfloor q \rfloor$) | $1, 2, 3, 4, \dots$ | $0$ escaños | <strong>Favorece fuertemente a los estados/partidos grandes</strong> | Viola la <strong>cuota superior</strong> ($a_i > \lceil q_i \rceil$) |
| <strong>2. Método de Webster</strong> (<strong>Sainte-Laguë</strong>) | Webster (1832)<br/>Sainte-Laguë (1910) | $n + 0{,}5$ (Media aritmética) | $0{,}5, \; 1{,}5, \; 2{,}5, \dots$ (o $1, 3, 5, \dots$) | $0$ escaños | <strong>Totalmente neutral (sin sesgo de tamaño)</strong> | Puede violar (rara vez) las cuotas superior e inferior |
| <strong>3. Huntington-Hill</strong> (<strong>Proporciones iguales</strong>) | Hill (1911)<br/>Huntington (1921) | $\sqrt{n(n+1)}$ (Media geométrica) | $0, \sqrt{2}, \sqrt{6}, \sqrt{12}, \dots$ | $1$ escaño | Minimiza la desigualdad relativa $T_{ij}$; <strong>Cámara de EE. UU. desde 1941</strong> | Puede violar las cuotas superior e inferior |
| <strong>4. Método de Dean</strong> (<strong>Media armónica</strong>) | J. Dean (1832) | $\frac{2n(n+1)}{2n+1}$ (Media armónica) | $0, \frac{4}{3}, \frac{12}{5}, \frac{24}{7}, \dots$ | $1$ escaño | Minimiza la diferencia absoluta de habitantes por escaño $p_i/a_i$ | Puede violar las cuotas superior e inferior |
| <strong>5. Método de Adams</strong> (<strong>Divisores menores</strong>) | J. Q. Adams (1832) | $n$ (Techo $\lceil q \rceil$) | $0, 1, 2, 3, \dots$ | $1$ escaño | <strong>Favorece fuertemente a los estados pequeños</strong> | Viola la <strong>cuota inferior</strong> ($a_i < \lfloor q_i \rfloor$) |

Los criterios y sesgos de estos métodos se pueden resumir así:

- <strong>Jefferson / D'Hondt:</strong> sus prioridades son $p_i/1,p_i/2,p_i/3,\ldots$; favorece a los estados grandes. En una estimación del reparto de 1832, Nueva York tenía una cuota exacta de $38{,}59$, pero recibió $40$ escaños y excedió su cuota superior. D'Hondt también se utiliza en las elecciones proporcionales nacionales de Japón.
- <strong>Adams:</strong> redondea hacia arriba incluso si la parte fraccionaria es pequeña. Como $d(0)=0$, concede primero un escaño a todo estado con población. Japón adoptó este método para repartir los distritos uninominales por prefectura tras el censo de 2020 y la reforma de 2022; protege a las prefecturas pequeñas, pero puede dejar a las grandes por debajo de su cuota inferior.
- <strong>Webster / Sainte-Laguë:</strong> redondea al entero más cercano y equivale a dividir sucesivamente por $0{,}5, 1{,}5, 2{,}5,\ldots$ (o por los impares $1,3,5,\ldots$). Su umbral simétrico busca neutralidad entre estados grandes y pequeños.
- <strong>Dean:</strong> utiliza la media armónica y busca reducir la diferencia absoluta de habitantes por escaño.
- <strong>Huntington-Hill:</strong> utiliza la media geométrica y busca reducir la desigualdad relativa entre la representación per cápita de dos estados. Es el método oficial de la Cámara de Representantes de EE. UU. desde 1941.

Por la desigualdad clásica entre las medias aritmética, geométrica y armónica (AM-GM-HM):

Si el estado $j$ tiene $n$ escaños y el estado $i$ tiene $m+1$, otorgar el siguiente escaño a $j$ reduce la desigualdad relativa cuando:

$$\frac{p_j}{\sqrt{n(n+1)}} > \frac{p_i}{\sqrt{m(m+1)}}$$

$$T_{ij} = \frac{a_i / p_i}{a_j / p_j} - 1, \qquad d(n) = \sqrt{n(n+1)}$$

$$n < \underbrace{\frac{2n(n+1)}{2n+1}}_{\text{Dean (HM)}} < \underbrace{\sqrt{n(n+1)}}_{\text{Huntington-Hill (GM)}} < \underbrace{n + 0.5}_{\text{Webster (AM)}} < n + 1$$

---

## 6. El teorema de imposibilidad de Balinski-Young (1982)

Hamilton cumple la regla de la cuota, pero puede sufrir paradojas. Los métodos de divisores evitan esas paradojas, pero pueden violar la cuota. ¿Puede una regla intermedia como Webster satisfacer ambas exigencias? Los siguientes ejemplos muestran que ni siquiera el redondeo al entero más cercano garantiza la regla de la cuota.

### 6.1 Contraejemplos de Webster para las cuotas inferior y superior

#### Caso A: violación de la cuota inferior ($4$ estados, $H=10$, $P=1000$)

Hay un estado grande A con $p_A=832$ y cuota exacta $q_A=8{,}320$, cuya cuota inferior es $8$ escaños, y tres estados pequeños B, C y D con $56$ habitantes cada uno y cuota $0{,}560$. Con divisor modificado $x=111$, cada estado pequeño recibe $56/111\approx0{,}5045$ y redondea a $1$ escaño, mientras A recibe $832/111\approx7{,}4955$ y redondea a $7$. El total sigue siendo $10$, pero A queda por debajo de su cuota inferior.

#### Caso B: violación de la cuota superior ($6$ estados, $H=10$, $P=1000$)

A tiene $p_A=795$, cuota exacta $q_A=7{,}950$ y cuota superior de $8$ escaños. Cinco estados pequeños, B a F, tienen $41$ habitantes cada uno y cuota $0{,}410$. Con $x=83$, todos reciben $41/83\approx0{,}4940$ y redondean a cero, mientras A recibe $795/83\approx9{,}5783$ y obtiene los $10$ escaños. Así supera su cuota superior por dos escaños.

### 6.2 Teoremas y estructura de la demostración

```mermaid
flowchart TD
    GOAL["Requisitos de un reparto ideal"]
    MONO["Monotonía poblacional: un crecimiento relativo mayor no pierde escaños"]
    QUOTA["Regla de la cuota: floor(qᵢ) ≤ aᵢ ≤ ceil(qᵢ)"]
    CHAR["Teorema de caracterización: las reglas poblacionalmente monótonas con las condiciones usuales son métodos de divisores"]
    LIMIT["El divisor común puede desplazar cuotas grandes más allá de sus límites"]
    IMPOSS["Si s ≥ 4 y H ≥ 7, la monotonía poblacional y la regla de la cuota son incompatibles"]
    GOAL --> MONO
    GOAL --> QUOTA
    MONO --> CHAR
    CHAR --> LIMIT
    QUOTA --> LIMIT
    LIMIT --> IMPOSS
```

> <strong>Teorema 1 (caracterización de los métodos de divisores):</strong> bajo las condiciones de anonimato, homogeneidad y consistencia, un método de reparto satisface la monotonía poblacional si y solo si es un método de divisores definido por una función hito monótona $d(n)$.

> <strong>Teorema 2 (imposibilidad de Balinski-Young, 1982):</strong> si el número de estados $s\ge4$ y el tamaño de la Cámara $H\ge7$, no existe un método de reparto que satisfaga siempre tanto la monotonía poblacional como la regla de la cuota $\lfloor q_i\rfloor\le a_i\le\lceil q_i\rceil$.

La idea de la demostración es la siguiente:

1. Para impedir la paradoja de la población, la comparación entre los escaños de dos estados no puede depender de la población de un tercero. La prioridad tiene que poder expresarse como $p_i/d(n)$; de ahí surge la estructura de los métodos de divisores.
2. Al ajustar el divisor común, todos los cocientes se escalan por el mismo factor $\lambda=D/x$.
3. Si varios estados pequeños se agrupan cerca de un umbral y redondean a la vez hacia arriba o hacia abajo, el divisor debe variar para que el total siga siendo $H$.
4. El cambio absoluto de una cuota grande es $\Delta q_A=|1-\lambda|q_A$, mayor cuanto mayor sea la cuota. Puede cruzar un entero y violar la cuota inferior o superior.

La incompatibilidad está entre el escalado multiplicativo común, necesario para preservar las comparaciones relativas, y el margen aditivo de un escaño que establece la regla de la cuota. En 1975, Balinski y Young construyeron un <strong>método de cuota</strong> que satisface la regla de la cuota y la monotonía de la Cámara excluyendo de la competición a los estados que alcanzan su cuota superior. Sin embargo, tampoco evita la paradoja de la población.

---

## 7. El eco del teorema de Arrow: elegir qué significa “justicia”

El teorema de imposibilidad de Balinski-Young (1982) dialoga con el <strong>teorema de imposibilidad de Arrow</strong>, demostrado en 1951 por el economista Kenneth Arrow:

- <strong>Arrow (agregación de preferencias):</strong> con tres o más alternativas, no existe una regla ideal de votación o clasificación que satisfaga a la vez el respeto por la unanimidad (eficiencia de Pareto), la independencia de alternativas irrelevantes (IIA) y la no dictadura.
- <strong>Balinski-Young (reparto proporcional):</strong> bajo las condiciones del teorema, ninguna regla de asignación entera puede garantizar simultáneamente la regla de la cuota y la monotonía poblacional.

Estos resultados no significan que la democracia o el reparto justo carezcan de sentido. Enseñan que “justicia” reúne valores que pueden ser matemáticamente incompatibles, y que quienes diseñan las instituciones deben elegir qué injusticias evitar y qué compromisos aceptar.

- Si la prioridad es la <strong>regla de la cuota</strong> y el total de escaños está fijado, Hamilton mantiene cada asignación entre las cuotas inferior y superior.
- Si la prioridad es la <strong>monotonía y evitar paradojas</strong>, se puede usar un método de divisores. Jefferson / D'Hondt ($d(n)=n+1$) favorece a los partidos grandes; Webster / Sainte-Laguë ($d(n)=n+0{,}5$) busca neutralidad de tamaño; Huntington-Hill ($d(n)=\sqrt{n(n+1)}$) reduce las diferencias relativas de representación por persona; Adams ($d(n)=n$) protege la representación mínima de los territorios pequeños.

La misma estructura aparece fuera de las elecciones: al asignar contenedores de servidor en la nube, personal entre departamentos o cuotas y derechos de voto entre países de una organización internacional. Siempre que haya que convertir proporciones continuas en cantidades enteras cuyo total está fijado, pueden surgir estas tensiones.

Detrás de una división y un redondeo hay una geometría discreta profunda, capaz de inquietar a Washington y Jefferson y de ocupar a los matemáticos durante dos siglos. Esa es una de las formas más fascinantes en que las matemáticas iluminan las reglas de la sociedad.
