---
title: "¿Cómo diseñar una baraja donde cada par de cartas comparta exactamente un símbolo? El mundo de la geometría finita"
description: "Un recorrido matemático por Dobble y los planos proyectivos finitos: el plano de Fano, los cuerpos de Galois, los diseños combinatorios, la inexistencia demostrada en los órdenes 6 y 10 y la pregunta abierta sobre el orden 12."
slug: "finite-projective-planes-fano-plane-combinatorial-design-dobble-mathematics"
date: "2026-10-14T12:00:00+09:00"
lastmod: "2026-12-15"
image: "eyecatch.jpg"
categories:
  - "Matemáticas"
tags:
  - "Finite Geometry"
  - "Projective Geometry"
  - "Combinatorics"
  - "Discrete Mathematics"
  - "Mathematics"
math: true
draft: false
---

Si alguna vez has abierto la pequeña lata circular del famoso juego de mesa <strong>Dobble</strong> (llamado <strong>Spot It!</strong> en Norteamérica), ya conoces su mecánica engañosamente sencilla: cada carta redonda muestra <strong>ocho símbolos distintos</strong>. Al voltear dos cartas cualesquiera sobre la mesa, los jugadores compiten por encontrar y nombrar primero el símbolo repetido.

Cualquiera que juegue unos minutos percibe de inmediato una propiedad matemática casi mágica: <strong>no importa qué dos cartas elijas de toda la baraja, siempre comparten un símbolo en común, y nunca comparten más de uno</strong>.

Oculta dentro de esta lata de juguete se encuentra una de las joyas de la matemática pura moderna: la intersección entre la <strong>geometría proyectiva finita</strong>, los <strong>cuerpos finitos de Galois ($\mathbb{F}_q$)</strong> y la <strong>teoría del diseño combinatorio</strong>. Al preguntar cómo construir diseños completos para otros tamaños de carta, aparecen el problema de los 36 oficiales de Euler, el teorema de Bruck-Ryser-Chowla, la prueba de inexistencia del plano proyectivo de orden 10 y la pregunta aún abierta sobre el orden 12.

---

## Capítulo 1: Tres misterios matemáticos dentro de la lata de Dobble

La construcción completa del plano proyectivo de orden 7 que veremos más adelante usa 57 símbolos. La regla de coincidencia por parejas, por sí sola, no fija ese número. El total de cartas candidatas de 8 símbolos que pueden formarse con esos 57 es:

$$\binom{57}{8} = \frac{57 \times 56 \times 55 \times 54 \times 53 \times 52 \times 51 \times 50}{8!} = 1.652.411.475$$

Hay más de <strong>1.650 millones de cartas candidatas</strong>. Elegir entre ellas una familia grande en la que cada pareja comparta un símbolo es un problema combinatorio; la construcción algebraica proporciona directamente la estructura completa. Esto plantea tres grandes misterios:
1. <strong>El plano proyectivo completo de orden 7</strong>: contiene <strong>57 cartas y 57 símbolos</strong>. Las fuentes consultadas no aclaran por qué la lata comercial trae 55 cartas.
2. <strong>El plano algebraico</strong>: ¿Cómo escribir las 57 cartas de un solo trazo, sin prueba y error, mediante álgebra?
3. <strong>La existencia de planos proyectivos completos</strong>: ¿Por qué existen planos de órdenes $2,3,4,5,7$, mientras que se ha demostrado que no existen planos proyectivos de órdenes $6$ y $10$? Estos resultados se refieren a planos proyectivos completos, no a cualquier colección de cartas en la que cada pareja comparte exactamente un símbolo.

---

## Capítulo 2: De la geometría euclidiana a la geometría proyectiva — Puntos en el infinito y dualidad

### 2.1 Eliminar la excepción de las paralelas

En el plano euclidiano clásico ($\mathbb{R}^2$), dos puntos distintos determinan una única recta, pero dos rectas distintas se cortan en un único punto <em>salvo cuando son paralelas</em>. En los siglos XVII y XIX, <strong>Girard Desargues (1639)</strong> y <strong>Jean-Victor Poncelet (1822)</strong> eliminaron esa excepción inspirándose en el punto de fuga de la perspectiva renacentista:
1. A cada haz de rectas paralelas con pendiente $m$ se le añade un <strong>punto en el infinito $P_\infty(m)$</strong> por el que pasan todas las rectas de pendiente $m$.
2. Todos los puntos en el infinito $\{P_\infty(m)\}$ se agrupan sobre una única recta nueva, la <strong>recta en el infinito $\ell_\infty$</strong> (el horizonte).



### 2.2 Tres axiomas y el principio de dualidad

Surge así un <strong>plano proyectivo $(\mathcal{P}, \mathcal{L}, \mathcal{I})$</strong> definido por tres axiomas:
- <strong>Axioma P1</strong>: Por cada dos puntos distintos $P \neq Q$ pasa <strong>una única</strong> recta $\ell$.
- <strong>Axioma P2</strong>: Cada dos rectas distintas $\ell_1 \neq \ell_2$ se cortan en <strong>un único</strong> punto $P$.
- <strong>Axioma P3 (No degeneración)</strong>: Existen al menos <strong>cuatro puntos en posición general</strong> (ningún trío de ellos colineal).

Al intercambiar las palabras «Punto» y «Recta», los axiomas P1 y P2 se transforman uno en otro (<strong>Principio de Dualidad</strong>), lo que nos da el diccionario exacto hacia el juego Dobble:

| Concepto de geometría proyectiva | Interpretación A (Diccionario estándar) | Interpretación B (Diccionario dual) |
| :--- | :--- | :--- |
| <strong>Punto $P \in \mathcal{P}$</strong> | <strong>Un símbolo (icono)</strong> | <strong>Una carta</strong> |
| <strong>Recta $\ell \in \mathcal{L}$</strong> | <strong>Una carta (subconjunto de símbolos)</strong> | <strong>Un símbolo (conjunto de cartas donde aparece)</strong> |
| <strong>Incidencia $(P, \ell) \in \mathcal{I}$</strong> | El símbolo $P$ está impreso en la carta $\ell$ | La carta $P$ muestra el símbolo $\ell$ |
| <strong>Significado del Axioma P1</strong> | Cada par de símbolos aparece en una única carta | <strong>Cada par de cartas contiene un único símbolo común</strong> |
| <strong>Significado del Axioma P2</strong> | <strong>Cualquier par de cartas comparte un único símbolo</strong> | Cualquier par de símbolos coincide en una única carta |

```mermaid
flowchart TD
    subgraph Affine["1. Plano euclidiano / afín clásico"]
        A1["2 puntos distintos determinan 1 única recta"]
        A2["Las rectas paralelas nunca se cortan (Excepción)"]
    end
    subgraph Completion["2. Completación proyectiva (Desargues 1639 & Poncelet 1822)"]
        B1["Añadir un punto en el infinito P_inf(m) para cada pendiente m"]
        B2["Unir todos los puntos en el infinito en una recta en el infinito l_inf"]
    end
    subgraph Projective["3. Axiomas del plano proyectivo (P, L, I)"]
        C1["Axioma P1: 2 puntos distintos yacen en 1 única recta"]
        C2["Axioma P2: 2 rectas distintas se cortan en 1 único punto"]
        C3["Axioma P3: Existen 4 puntos sin 3 colineales"]
    end
    subgraph Dobble["4. Traducción dual al juego Dobble (Spot It!)"]
        D1["Punto P  <--->  Símbolo"]
        D2["Recta l  <--->  Carta (conjunto de símbolos)"]
        D3["¡Cualquier par de cartas se corta en un único símbolo común!"]
    end
    Affine --> Completion --> Projective --> Dobble
```

---

## Capítulo 3: El teorema de conteo de orden $n$ y el plano de Fano $PG(2, 2)$

### 3.1 Derivación de $N = n^2+n+1$

Un plano proyectivo finito tiene un número finito de puntos y rectas. Sus axiomas implican que los puntos por recta y las rectas por punto son constantes.

> <strong>Teorema 3.1 (Teorema de conteo para planos proyectivos finitos)</strong>:
> En todo plano proyectivo finito $(\mathcal{P}, \mathcal{L}, \mathcal{I})$ existe un entero $n \ge 2$ (el <strong>orden</strong> del plano) tal que cada recta contiene exactamente $k = n + 1$ puntos, por cada punto pasan exactamente $r = n + 1$ rectas, y el número total de puntos y de rectas es:
> $$|\mathcal{P}| = |\mathcal{L}| = N = n^2 + n + 1$$

<strong>Demostración</strong>: Fijado un punto de referencia $P_0$, todo otro punto $Q \neq P_0$ pertenece (por P1 y P2) a una y solo una de las $n + 1$ rectas que pasan por $P_0$. Como cada una de esas $n + 1$ rectas contiene otros $n$ puntos además de $P_0$, el total es $|\mathcal{P}| = 1 + (n + 1)n = n^2 + n + 1$. Por tanto, un plano proyectivo de orden $7$ contiene 57 puntos y 57 rectas. Este recuento corresponde a la estructura completa del plano, no establece un máximo para cualquier baraja que solo cumpla la regla de coincidencia.

### 3.2 La geometría finita más pequeña: el plano de Fano $PG(2, 2)$ ($n = 2$)

Para $n = 2$ ($k = 3$ símbolos por carta, $N = 7$ cartas), el geómetra italiano <strong>Gino Fano (1892)</strong> descubrió el <strong>plano de Fano $PG(2, 2)$</strong>. Sus 7 puntos corresponden a los 7 vectores binarios no nulos de $\mathbb{F}_2^3 \setminus \{\mathbf{0}\}$ (donde tres puntos forman una recta si y solo si su suma XOR bit a bit es $u \oplus v \oplus w = \mathbf{0}$) o a los desplazamientos cíclicos del <strong>conjunto de diferencias perfecto $\{1, 2, 4\} \pmod 7$</strong>:

#### Método A: vectores no nulos de $\mathbb{F}_2^3$

Se toman los siete elementos no nulos de $\mathbb{F}_2^3$. Dados dos puntos distintos $u,v$, el tercero de su recta es $w=u\oplus v$.

#### Método B: conjunto cíclico de diferencias $\{1,2,4\} \pmod 7$

Las diferencias entre elementos distintos de $\{1,2,4\}$ son los seis residuos no nulos módulo 7, cada uno una vez; sus desplazamientos producen las siete cartas.

| Carta | Desplazamiento $\ell_i = \{1+i, 2+i, 4+i\} \pmod 7$ | Los 3 símbolos de la carta | Función geométrica en el diagrama de Fano |
| :---: | :---: | :---: | :--- |
| <strong>Carta $\ell_0$</strong> | $+0$ | $\{1, 2, 4\}$ | Lado exterior 1 del triángulo equilátero |
| <strong>Carta $\ell_1$</strong> | $+1$ | $\{2, 3, 5\}$ | Lado exterior 2 del triángulo equilátero |
| <strong>Carta $\ell_2$</strong> | $+2$ | $\{3, 4, 6\}$ | Lado exterior 3 del triángulo equilátero |
| <strong>Carta $\ell_3$</strong> | $+3$ | $\{4, 5, 0\}$ | Mediana 1 (vértice a punto medio opuesto) |
| <strong>Carta $\ell_4$</strong> | $+4$ | $\{5, 6, 1\}$ | Mediana 2 (vértice a punto medio opuesto) |
| <strong>Carta $\ell_5$</strong> | $+5$ | $\{6, 0, 2\}$ | Mediana 3 (vértice a punto medio opuesto) |
| <strong>Carta $\ell_6$</strong> | $+6$ | $\{0, 1, 3\}$ | <strong>¡El círculo inscrito que pasa por los 3 puntos medios!</strong> |

---

## Capítulo 4: Coordenadas homogéneas sobre cuerpos de Galois $\mathbb{F}_q$ y la baraja de 57 cartas ($n = 7$)

### 4.1 Cuerpos finitos y potencias primas

Un <strong>cuerpo finito (cuerpo de Galois) $\mathbb{F}_q$</strong> de $q$ elementos existe <strong>si y solo si $q = p^r$ es una potencia de un número primo $p$</strong>. Si $q=p^r$ con $r>1$, el cuerpo no es el anillo de residuos módulo $q$; puede construirse como un cociente de polinomios irreducibles.

### 4.2 Construcción de $PG(2,q)$ con coordenadas homogéneas

En el espacio vectorial $\mathbb{F}_q^3 \setminus \{\mathbf{0}\}$, las clases de equivalencia por múltiplos escalares $[x : y : z] \sim [\lambda x : \lambda y : \lambda z]$ ($\lambda \in \mathbb{F}_q^\times$) forman $\frac{q^3-1}{q-1} = q^2 + q + 1$ puntos proyectivos, y las ecuaciones lineales $ax + by + cz = 0$ definen las $q^2 + q + 1$ rectas del <strong>plano desarguesiano $PG(2, q)$</strong>. Dos subespacios de dimensión 2 de $\mathbb{F}_q^3$ se cortan en dimensión 1; por ello, dos rectas distintas comparten un único punto proyectivo.

### 4.3 Construcción completa de orden 7

Para Dobble ($q = 7$, aritmética módulo $7$ en $\mathbb{F}_7 = \{0,\dots,6\}$), la construcción queda así.

#### Los 57 símbolos

Las coordenadas se dividen en 49 puntos ordinarios $P_{x,y}=[x:y:1]$ y ocho puntos en el infinito $I_m=[1:m:0]$ ($m=0,\dots,6$) e $I_\infty=[0:1:0]$.

#### Las 57 cartas

Las cartas se descomponen en:
1. <strong>49 cartas de rectas afines $L_{m,b}$</strong>: los 7 puntos $\{(x, mx+b \bmod 7)\}$ junto con el punto en el infinito $I_m$.
2. <strong>7 cartas verticales $V_c$</strong>: los 7 puntos $\{(c, y)\}$ junto con el punto en el infinito vertical $I_\infty$.
3. <strong>1 carta de horizonte $L_\infty$</strong>: los 8 puntos en el infinito $\{I_0, \dots, I_6, I_\infty\}$.

Alternativamente, por el <strong>teorema de Singer (1938)</strong>, basta tomar el conjunto de diferencias $D = \{0, 1, 3, 13, 32, 36, 43, 52\} \pmod{57}$ y desplazarlo cíclicamente $D + i \pmod{57}$ ($i = 0, \dots, 56$) para generar las 57 cartas al instante.

### 4.4 ¿Por qué la caja comercial tiene 55 cartas?

La construcción completa tiene 57 cartas. Al retirar cualesquiera dos rectas, las cartas restantes conservan la propiedad de que cada pareja comparte exactamente un punto, pero dejan de cubrir todos los pares de puntos y la frecuencia de cada símbolo deja de ser uniforme. Esto muestra que una baraja de 55 cartas puede obtenerse de la estructura completa; no prueba que el producto comercial se fabricara así. Las fuentes consultadas no explican la diferencia.

---

## Capítulo 5: Los 36 oficiales de Euler, Bruck-Ryser-Chowla y las fronteras de $n = 10$ y $n = 12$

El capítulo estudia la existencia de planos proyectivos completos, distinta de la existencia de cualquier colección de cartas con una intersección por pareja.

### 5.1 Diseños BIBD y desigualdad de Fisher

Un plano proyectivo de orden $n$ es un diseño por bloques simétrico $(n^2+n+1, n+1, 1)$-BIBD (que satura la desigualdad de Fisher $b \ge v$) y, por el <strong>teorema de equivalencia de R. C. Bose (1938)</strong>, existe si y solo si existen <strong>$n - 1$ cuadrados latinos mutuamente ortogonales (MOLS) de orden $n$</strong>.

Para un BIBD con $v$ puntos, $b$ bloques, $r$ bloques por punto, $k$ puntos por bloque y parámetro de pareja $\lambda$, el doble conteo da $vr=bk$ y $r(k-1)=\lambda(v-1)$. Su matriz de incidencia satisface $MM^\top=(r-\lambda)I+\lambda J$. En un diseño no trivial esta matriz tiene rango $v$; como mide $v\times b$, se deduce $b\ge v$. Un plano proyectivo alcanza la igualdad: $v=b=n^2+n+1$, $k=r=n+1$, $\lambda=1$.

### 5.2 Cuadrados latinos y los 36 oficiales de Euler

Un plano de orden 6 requeriría cinco MOLS de orden 6. El problema de Euler pregunta si existen siquiera dos cuadrados latinos ortogonales de ese orden; Gaston Tarry demostró en 1900 que no. Por tanto, no existe el plano proyectivo de orden 6. Esto no descarta cualquier baraja de 43 cartas con siete símbolos por carta.

### 5.3 El teorema de Bruck-Ryser-Chowla

- <strong>Teorema de Bruck-Ryser-Chowla (1949)</strong>: Si existe un plano proyectivo finito de orden $n$ con $n \equiv 1 \text{ o } 2 \pmod 4$, entonces $n$ debe poder expresarse como la <strong>suma de dos cuadrados enteros</strong>:
  $$n = a^2 + b^2 \quad (a, b \in \mathbb{Z})$$
  ¡Esto descarta de golpe $n = 6, 14, 21, 22, 30, \dots$!

Por ejemplo, 6 y 14 son congruentes con 2 módulo 4, pero no son suma de dos cuadrados; 21 es congruente con 1 módulo 4 y tampoco lo es. En cambio, $10=1^2+3^2$, así que el criterio no resuelve el orden 10.

### 5.4 La inexistencia en orden 10 y la pregunta abierta del orden 12

- <strong>Orden $n = 10$</strong>: Como $10 = 1^2 + 3^2$, Bruck-Ryser-Chowla no descarta este caso. La búsqueda de Lam, Thiel y Swiercz de 1989 concluyó que no existía un plano proyectivo de orden 10. La parte computacional examinó configuraciones de peso 19 del código binario; los pesos anteriores se habían descartado en 1973, 1983 y 1986. El trabajo SAT de 2021 aportó certificados verificables por terceros y también señaló discrepancias entre algunos recuentos de la búsqueda de 1989 y la verificación independiente de 2011. Sus autores aclararon que el argumento completo no era una prueba totalmente formal, pues algunos resultados teóricos de apoyo y algunos scripts aún no estaban formalmente verificados. La prueba se refiere a planos proyectivos, no a cualquier baraja de 111 cartas.
- <strong>Orden $n = 12$</strong>: Como $12 \equiv 0 \pmod 4$, no se aplica la condición necesaria de Bruck-Ryser-Chowla. La existencia de un plano proyectivo de orden 12 sigue siendo una pregunta abierta. Esto no demuestra que sean imposibles las barajas arbitrarias de 157 cartas y 13 símbolos por carta.

La búsqueda de Lam, Thiel y Swiercz de 1989 descartó el orden 10 mediante restricciones de teoría de códigos y cómputo. Bright y colaboradores publicaron en 2021 certificados SAT verificables por terceros y señalaron discrepancias en algunos recuentos previos. Los autores aclaran que ciertos resultados teóricos y scripts no estaban formalmente verificados, por lo que no presentan el trabajo completo como una prueba formal de extremo a extremo.

Para $n=12$, no existe un cuerpo de 12 elementos y tampoco se aplica la condición de Bruck-Ryser-Chowla ($12\equiv 0 \pmod 4$); la existencia del plano sigue abierta. Estos resultados se refieren a planos completos, no a cualquier baraja de 157 cartas.

```mermaid
flowchart TD
    Start["Pregunta: ¿Existe un plano proyectivo finito de orden n?<br/>(k = n + 1 puntos por recta; N = n^2 + n + 1 puntos y rectas)"]
    CheckPP{"¿Es el orden n una potencia prima?<br/>n = p^r (p primo, r >= 1)"}
    ConstructGF["[EXISTE — SÍ]<br/>¡Construir PG(2, q) con coordenadas homogéneas sobre el cuerpo de Galois F_q!<br/>Ejemplos: n=2 (7 cartas), n=3 (13), n=4 (21), n=5 (31),<br/>n=7 (Dobble: 57 cartas), n=8 (73), n=9 (91)"]
    CheckBRC{"¿Se cumple n ≡ 1 o 2 (mod 4)?"}
    CheckSumSq{"¿Es n suma de dos cuadrados?<br/>n = a^2 + b^2"}
    RejectBRC["[NO EXISTE PLANO PROYECTIVO]<br/>Descartado por Bruck-Ryser-Chowla.<br/>Ejemplos: n=6 (también por Tarry), n=14, 21, 22, 30..."]
    Case10{"¿Es n = 10?<br/>(10 = 1^2 + 3^2)"}
    Reject10["[NO EXISTE PLANO PROYECTIVO]<br/>Lam, Thiel y Swiercz (1989); certificado SAT posterior (2021).<br/>No se refiere a cualquier baraja de 111 cartas."]
    OpenProblem["[PROBLEMA ABIERTO SIN RESOLVER]<br/>¡Frontera de la conjetura de la potencia prima (PPC)!<br/>Menor orden abierto: n = 12 (13 símbolos, 157 cartas),<br/>seguido de n = 15, 18, 20, 24, 26..."]

    Start --> CheckPP
    CheckPP -- "Sí" --> ConstructGF
    CheckPP -- "No (n = 6, 10, 12, 14...)" --> CheckBRC
    CheckBRC -- "Sí" --> CheckSumSq
    CheckSumSq -- "No" --> RejectBRC
    CheckSumSq -- "Sí (n = 10, 18, 26...)" --> Case10
    Case10 -- "Sí" --> Reject10
    Case10 -- "No" --> OpenProblem
    CheckBRC -- "No (n ≡ 0, 3 mod 4)" --> OpenProblem
```

### 5.5 Situación conocida para órdenes de 2 a 14

| Orden $n$ | Símbolos por carta $k = n+1$ | Cartas y símbolos $N = n^2+n+1$ | ¿Existe? | Construcción matemática o prueba de inexistencia |
| :---: | :---: | :---: | :---: | :--- |
| <strong>$n = 2$</strong> | $3$ | <strong>$7$</strong> | <strong>Sí (único)</strong> | Primo $2$: menor plano proyectivo <strong>plano de Fano $PG(2, 2)$</strong> |
| <strong>$n = 3, 4, 5$</strong> | $4, 5, 6$ | <strong>$13, 21, 31$</strong> | <strong>Sí (único)</strong> | Potencias primas $3, 2^2, 5$: $PG(2, q)$ sobre $\mathbb{F}_q$ |
| <strong>$n = 6$</strong> | $7$ | $43$ | <strong>No existe plano</strong> | $6 \equiv 2 \pmod 4$, $6 \neq a^2+b^2$. <strong>36 oficiales de Euler / Tarry (1900) / Bruck-Ryser (1949)</strong> |
| <strong>$n = 7$</strong> | <strong>$8$</strong> | <strong>$57$</strong> | <strong>Sí (único)</strong> | Primo $7$: $PG(2, 7)$ sobre $\mathbb{F}_7$. <strong>Dobble comercial (55 cartas en la lata)</strong> |
| <strong>$n = 8, 9$</strong> | $9, 10$ | <strong>$73, 91$</strong> | <strong>Sí ($1$ y $4$ tipos)</strong> | Potencias primas $2^3, 3^2$: para $n=9$ existen $PG(2,9)$ y 3 planos no desarguesianos |
| <strong>$n = 10$</strong> | $11$ | $111$ | <strong>No existe plano</strong> | $10 = 1^2+3^2$; aun así, Lam et al. (1989) lo descartaron; certificado SAT publicado en 2021. |
| <strong>$n = 11, 13$</strong> | $12, 14$ | <strong>$133, 183$</strong> | <strong>Sí</strong> | Primos $11, 13$: $PG(2, 11)$ y $PG(2, 13)$ |
| <strong>$n = 12$</strong> | $13$ | $157$ | <strong>[Problema abierto]</strong> | $12 \equiv 0 \pmod 4$: Bruck-Ryser-Chowla no aplicable. <strong>¡Menor orden sin resolver!</strong> |
| <strong>$n = 14$</strong> | $15$ | $211$ | <strong>No (imposible)</strong> | $14 \equiv 2 \pmod 4$ y $14 \neq a^2+b^2$. <strong>Descartado por Bruck-Ryser-Chowla</strong> |

Las afirmaciones de inexistencia de esta tabla se refieren a planos proyectivos completos. No implican que sean imposibles todas las colecciones arbitrarias de cartas con exactamente un símbolo común por pareja.

## Conclusión: geometría universal en una caja de juego

La regla de coincidencia de Dobble conecta un juego sencillo con la geometría proyectiva finita y la combinatoria. La construcción de orden 7 produce una estructura completa de 57 cartas; la edición comercial de 55 cartas no debe identificarse automáticamente con ella. Los teoremas de conteo, las construcciones con cuerpos finitos y los resultados de inexistencia muestran cómo un rompecabezas de cartas conduce a preguntas profundas de matemáticas discretas.

## Referencias

- J.-C. Canonne, M. Fratu, L. Vermeiren, and E. Cartignies, “Spot It! Mathematics through computer vision”, *J3eA* 21:2028 (2022), [DOI](https://doi.org/10.1051/j3ea/20222028).
- C. W. H. Lam, L. Thiel y S. Swiercz, «The non-existence of finite projective planes of order 10», *Canadian Journal of Mathematics* (1989), [DOI](https://doi.org/10.4153/CJM-1989-049-4).
- A. Bright et al., «A SAT-Based Resolution of Lam’s Problem», *AAAI* (2021), [artículo](https://cdn.aaai.org/ojs/16483/16483-13-19977-1-2-20210518.pdf) y [certificado](https://zenodo.org/records/4310317).
- D. Betten, “The problem of Euler/Tarry revisited”, Beiträge zur Algebra und Geometrie / Contributions to Algebra and Geometry 62, 815–821 (2021), [DOI](https://doi.org/10.1007/s13366-020-00547-y).
- Universidad de Chicago, [apuntes sobre planos proyectivos finitos](https://people.cs.uchicago.edu/~laci/DMmaxi.pdf).
