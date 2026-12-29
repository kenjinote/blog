---
title: "Teoría de subastas y teoría de juegos: El mecanismo de Vickrey, las subastas de espectro y la economía publicitaria digital"
slug: "auction-theory-game-theory-vickrey-mechanism-design-guide"
date: 2026-10-13T03:00:00+09:00
lastmod: 2026-10-13T03:00:00+09:00
author: "Kenji"
description: "Estudio matemático y económico de la teoría de subastas y el diseño de mecanismos. Los cuatro formatos estándar, la demostración de la estrategia dominante de decir la verdad en la subasta de segundo precio de Vickrey, el teorema de equivalencia de ingresos, la maldición del ganador, las subastas de espectro de la FCC y el mecanismo GSP de Google."
categories:
  - "Economía"
  - "Matemáticas"
  - "Teoría de juegos"
  - "Ciencias de la computación"
tags:
  - "Teoría de subastas"
  - "Teoría de juegos"
  - "Diseño de mecanismos"
  - "Subasta de Vickrey"
  - "Subasta de espectro"
  - "Equilibrio de Nash"
math: true
image: "eyecatch.jpg"
draft: false
---
En los apenas 100 milisegundos que transcurren entre una búsqueda en Google y la aparición de sus resultados, miles de servidores coordinan millones de subastas en tiempo real. La economía de la publicidad digital se apoya en algoritmos matemáticos de teoría de juegos y diseño de mecanismos.

La telefonía móvil 4G y 5G también depende de reglas cuidadosamente diseñadas para asignar el espectro radioeléctrico, un recurso público escaso, a operadores capaces de utilizarlo. Paul Milgrom y Robert Wilson recibieron el Premio Nobel de Economía de 2020 por sus contribuciones a la teoría de subastas y al diseño de esos mercados.

¿Por qué las subastas pasaron de ser una forma de vender objetos a convertirse en infraestructura de la economía digital y la política pública? La teoría de subastas y el diseño de mecanismos estudian cómo asignar recursos cuando la información es desigual y los participantes actúan estratégicamente.

```mermaid
timeline
    title Evolución de la teoría de subastas y el diseño de mecanismos
    1961 : William Vickrey publica un trabajo pionero sobre la subasta de segundo precio
    Años 1970 : Robert Wilson formaliza las subastas de valor común y la maldición del ganador
    1981 : Roger Myerson publica su trabajo sobre diseño óptimo de subastas
    1994 : La FCC inicia las subastas de espectro diseñadas por Milgrom y Wilson
    1996 : William Vickrey recibe el Premio Nobel de Economía
    2002 : Google incorpora GSP a los anuncios de búsqueda de AdWords
    2020 : Paul Milgrom y Robert Wilson reciben el Nobel por sus avances en teoría de subastas
```

---

## 1. Los cuatro formatos básicos y la estructura de información

Una subasta determina el precio y la asignación de un bien cuyo precio no está fijado de antemano, a partir de las ofertas estratégicas de los compradores.

### 1.1 Reglas de los cuatro formatos básicos
```mermaid
flowchart TD
    Auction[Cuatro formatos clásicos] --> Open[Subastas abiertas]
    Open --> English[Inglesa: el precio sube]
    Open --> Dutch[Holandesa: el precio baja]
    Auction --> Sealed[Ofertas cerradas]
    Sealed --> First[Primer precio: el ganador paga su oferta]
    Sealed --> Second[Segundo precio / Vickrey: paga la segunda oferta]
```

1. **Subasta inglesa (ascendente)**: el subastador aumenta el precio y los participantes se retiran al superar su valoración. Gana quien permanece hasta el final y paga el precio de salida del penúltimo participante.
2. **Subasta holandesa (descendente)**: el precio parte de un nivel elevado y baja continuamente; gana quien lo acepta primero.
3. **Primer precio en sobre cerrado (FPSB)**: cada participante presenta una oferta secreta; gana la más alta y el ganador paga su propia oferta.
4. **Segundo precio en sobre cerrado (SPSB o subasta de Vickrey)**: gana la oferta más alta, pero el ganador paga la segunda oferta más alta.

### 1.2 Equivalencia estratégica
- **Subasta holandesa ≡ primer precio en sobre cerrado**: en ambas el participante debe elegir de antemano cuándo detenerse o qué oferta presentar.
- **Subasta inglesa ≈ segundo precio en sobre cerrado** en el modelo de valores privados: la puja puede continuar hasta la valoración propia y el precio final se aproxima a la oferta del segundo participante.

### 1.3 Estructura de información: valores privados y comunes
- **Valores privados independientes (IPV)**: la valoración $v_i$ depende de las preferencias personales del participante y no cambia al conocer las valoraciones de otros.
- **Valor común**: el bien tiene un valor objetivo desconocido $V$, pero cada participante solo observa una señal imperfecta $s_i$. La información de los rivales puede modificar su propia estimación.

---

## 2. Vickrey: la verdad como estrategia dominante

En 1961, William Vickrey mostró que, en una subasta de segundo precio, presentar la valoración verdadera $b_i=v_i$ es una **estrategia débilmente dominante**.

```mermaid
flowchart TD
    Truth[Presentar la valoración real b_i = v_i] --> Over[Sobrepujar: se puede ganar pagando más que el valor propio]
    Truth --> Under[Subpujar: se puede perder una oportunidad rentable]
    Over --> Best[Decir la verdad es débilmente dominante]
    Under --> Best
```

### 2.1 Demostración matemática de la compatibilidad de incentivos
Sea $B_{-i}$ la oferta más alta de los demás participantes. La utilidad del participante $i$ es:
$$
\pi_i = \begin{cases} v_i-B_{-i} & b_i>B_{-i} \\ 0 & b_i<B_{-i} \end{cases}
$$

#### Caso 1: sobrepujar la valoración verdadera
Si $b_i>v_i$, el resultado solo cambia cuando $v_i<B_{-i}<b_i$. En ese caso el participante gana, pero paga más que el valor que atribuye al bien: $v_i-B_{-i}<0$.

#### Caso 2: subpujar la valoración verdadera
Si $b_i<v_i$, cuando $B_{-i}<b_i$ gana igual y paga lo mismo que con una oferta veraz. Pero si $b_i<B_{-i}<v_i$, pierde una oportunidad que le habría dado un excedente positivo.

#### Conclusión
Ninguna desviación mejora la utilidad frente a cualquier oferta rival; mentir puede causar una pérdida o hacer perder un excedente. La regla separa quién gana, decidido por la propia oferta, de cuánto paga, determinado por la oferta rival.

### 2.2 La revolución del diseño de mecanismos
En una subasta de primer precio, ofertar el valor verdadero deja un excedente de cero si se gana, $v_i-v_i=0$. Por eso, los participantes reducen sus ofertas para conservar margen y tratan de adivinar las ofertas rivales. La regla de Vickrey elimina esa carga al desligar el pago de la oferta propia.

### 2.3 Extensión a varios bienes: el mecanismo VCG
Edward Clarke (1971) y Theodore Groves (1973) extendieron la idea a la asignación de varios bienes y a la provisión de bienes públicos. El mecanismo **Vickrey–Clarke–Groves (VCG)** elige una asignación que maximiza el excedente total declarado.

```mermaid
flowchart TD
    Allocation[Elegir la asignación x* que maximiza el excedente total] --> Payment[Calcular el pago de i con la regla de Clarke]
    Payment --> Externality[Máximo excedente de los demás sin i menos su excedente real con i]
    Externality --> Incentive[i paga la externalidad que impone a los demás]
```

Sea $N$ el conjunto de participantes, $X$ el de asignaciones posibles y $v_i(x)$ la valoración de $i$ para la asignación $x$:
$$
x^* = \arg\max_{x \in X} \sum_{j \in N} v_j(x)
$$
El pago de $i$ es:
$$
P_i = \max_{x \in X} \sum_{j \ne i} v_j(x) - \sum_{j \ne i} v_j(x^*)
$$
La primera parte es el excedente máximo que obtendrían los demás sin $i$; la segunda, el que obtienen con $i$. Así, el participante paga la reducción del excedente ajeno que provoca su presencia.
$$
\pi_i = v_i(x^*) - P_i = \left(v_i(x^*) + \sum_{j \ne i} v_j(x^*)\right) - \max_{x \in X} \sum_{j \ne i} v_j(x)
$$
Maximizar la utilidad propia coincide con maximizar el excedente social total, lo que elimina el incentivo a declarar una valoración falsa.

#### La regla de Clarke–pivot
Las fórmulas anteriores definen la asignación eficiente y el pago externo de cada participante.

#### Por qué VCG no se usa en todos los casos
1. **Vulnerabilidad a la colusión**: dos participantes pueden coordinar ofertas falsas para repartirse los bienes sin pagar.
2. **Riesgo de ingresos bajos para el vendedor**: según el contexto, los ingresos pueden ser nulos o incluso negativos.
3. **Complejidad computacional**: buscar la asignación óptima entre miles de bienes y combinaciones puede ser intratable (NP-difícil).

---

## 3. Teorema de equivalencia de ingresos

### 3.1 Enunciado matemático
Myerson formalizó el teorema de equivalencia de ingresos. Con $n$ participantes neutrales al riesgo, valoraciones independientes e idénticamente distribuidas en $[\underline{v},\bar{v}]$, si el bien se asigna siempre a quien más lo valora y el tipo de valoración mínima obtiene utilidad esperada cero, los formatos estándar generan el mismo ingreso esperado para el vendedor y la misma utilidad esperada para cada participante.

```mermaid
flowchart LR
    English[Inglesa] --- RET[Ingreso esperado equivalente]
    Dutch[Holandesa] --- RET
    First[Primer precio] --- RET
    Second[Segundo precio / Vickrey] --- RET
```

### 3.2 Intuición: reducir la oferta
En el primer precio, el ganador paga su propia oferta y por eso la reduce. En el segundo precio paga la oferta del rival mejor situado. Bajo las hipótesis del teorema, ambos efectos se compensan en expectativa.

### 3.3 Derivación del equilibrio simétrico de Nash en primer precio
#### Modelo
Supongamos que hay $n$ participantes, con valoraciones independientes distribuidas uniformemente en $[0,1]$, y que todos siguen la misma estrategia creciente y diferenciable $b(v)$. Si un participante con valoración $v$ oferta como si tuviera valoración $r$, gana cuando los otros $n-1$ valores son menores que $r$, con probabilidad $r^{n-1}$. Su utilidad esperada es:
$$
E[\pi(r;v)] = (v-b(r))r^{n-1}
$$
En equilibrio, $r=v$ maximiza esta utilidad:
$$
\left.\frac{\partial E[\pi(r;v)]}{\partial r}\right|_{r=v}=0
$$
Al derivar y simplificar:
$$
(n-1)v\,v^{n-2}-b'(v)v^{n-1}-(n-1)b(v)v^{n-2}=0
$$
$$
vb'(v)+(n-1)b(v)=(n-1)v
$$
Multiplicando por el factor integrante $v^{n-2}$ e integrando con $b(0)=0$:
$$
\frac{d}{dv}[v^{n-1}b(v)]=(n-1)v^{n-1}
$$
$$
v^{n-1}b(v)=\int_0^v(n-1)t^{n-1}dt=\frac{n-1}{n}v^n
$$
Por tanto, la estrategia de equilibrio es:
$$
b(v)=\frac{n-1}{n}v
$$
#### Interpretación económica
Con dos participantes, cada uno oferta la mitad de su valoración; al crecer $n$, la oferta se aproxima al valor verdadero.

---

## 4. Valor común y maldición del ganador

### 4.1 Gana quien más sobrestimó el bien
En una subasta de valor común, varias empresas estiman, por ejemplo, las reservas de un yacimiento petrolífero. Cada señal puede escribirse $X_i=V+\epsilon_i$, con error medio cero. Si todos ofertan ingenuamente según su señal, es probable que gane quien cometió el mayor error positivo:
$$
\max_j X_j=V+\max_j\epsilon_j>V
$$
El ganador puede haber sido simplemente quien más sobrestimó el valor real y terminar pagando demasiado.

```mermaid
flowchart TD
    Estimates[Empresas reciben estimaciones ruidosas del yacimiento] --> Highest[Gana la estimación más alta]
    Highest --> Error[Es más probable que incluya el mayor error positivo]
    Error --> Curse[El ganador puede pagar más que el valor real]
```

### 4.2 Defensa estratégica: corregir la señal al ganar
Ganar implica que las señales de los rivales fueron menores. Un participante racional debe tener en cuenta lo que revela ese hecho:
$$
E[V\mid s_i=\max_j s_j] \ll E[V\mid s_i]
$$
Por ello, reduce su oferta para compensar el sesgo de selección adversa. Milgrom y Wilson mostraron que, en estos entornos, la subasta inglesa puede revelar información cuando los rivales abandonan y reducir la incertidumbre.

### 4.3 El caso de Nueva Zelanda: la subasta de frecuencias de 1990
Nueva Zelanda utilizó una subasta de segundo precio para vender licencias de espectro, pero no estableció un precio de reserva suficiente:
- Un estudiante universitario ganó una licencia local de televisión por 1 dólar neozelandés al no haber ofertas rivales.
- En otra licencia, la oferta ganadora fue de 100.000 dólares neozelandeses, pero la segunda oferta fue de solo 6; el ganador pagó 6.

Los ingresos quedaron muy por debajo de las previsiones y la venta fue criticada como una liquidación de un activo público. La reserva y la competencia son elementos esenciales del diseño.

---

## 5. Subastas de espectro de la FCC y SMRA

### 5.1 Diseño de la subasta ascendente simultánea multirronda
En 1994, la FCC adoptó el mecanismo **SMRA** diseñado por Milgrom y Wilson. Las licencias de regiones vecinas son complementarias: una operadora puede valorar mucho más varias zonas contiguas que una licencia aislada.

```mermaid
flowchart TD
    Parallel[Ofrecer simultáneamente muchas licencias complementarias] --> Round[Subastas por rondas con reglas de actividad]
    Round --> Info[Publicar ofertas para facilitar el descubrimiento de precios]
    Info --> Package[Los participantes reúnen paquetes regionales]
    Package --> Stop{¿Hay nuevas ofertas?}
    Stop -- Sí --> Round
    Stop -- No --> End[Cerrar todas las licencias simultáneamente]
```

La simultaneidad evita que los participantes tengan que adivinar el precio de licencias que se venderán después. Las rondas y la publicación de ofertas ayudan a observar valoraciones rivales y a reducir el riesgo de la maldición del ganador.

---

## 6. GSP y la economía de la publicidad digital

### 6.1 Cómo funciona GSP
En cada búsqueda, una subasta de varias posiciones decide qué anuncios aparecen. Google popularizó la **subasta generalizada de segundo precio (GSP)**. El ranking combina la oferta por clic con la calidad del anuncio:
$$
\text{Ad Rank}_i=b_i\times q_i
$$

```mermaid
flowchart TD
    Query[Consulta de búsqueda] --> Eligible[Seleccionar anunciantes y ofertas admisibles]
    Eligible --> Rank[Calcular ranking con oferta y calidad]
    Rank --> Slots[Asignar posiciones según el ranking]
    Slots --> Price[Calcular el coste por clic frente al siguiente anuncio]
```

### 6.2 Por qué GSP se extendió
Los anunciantes indican su disposición máxima a pagar por clic. Las posiciones, con diferentes volúmenes esperados de clics, se asignan por ranking y el precio depende del competidor siguiente:
$$
p_i=\frac{\text{Ad Rank}_{i+1}}{q_i}+\$0.01=\frac{b_{i+1}q_{i+1}}{q_i}+\$0.01
$$
A diferencia de VCG, GSP no garantiza que declarar la valoración verdadera sea una estrategia dominante. Sin embargo, se han estudiado equilibrios de Nash localmente libres de envidia que hacen estable la asignación de posiciones.

### 6.3 Header bidding y el regreso al primer precio
A finales de la década de 2010, el mercado de publicidad digital pasó de GSP al primer precio. En el sistema antiguo de cascada, un servidor consultaba compradores en secuencia y podía impedir que el espacio se vendiera al anunciante que más lo valoraba.

**Header bidding** permite que el navegador solicite ofertas simultáneas a varias redes, aumentando la transparencia y la competencia. En 2019, Google también migró sus principales espacios publicitarios a subastas de primer precio.

```mermaid
flowchart TD
    Waterfall[Consultas secuenciales del sistema antiguo] --> Problem[El comprador con mayor valoración puede quedar fuera]
    Problem --> Header[Header bidding: ofertas simultáneas desde el navegador]
    Header --> Competition[Competencia más transparente]
    Competition --> First[Transición a subastas de primer precio]
```

---

## 7. Lecciones actuales y fronteras del diseño de mecanismos
La eficiencia de los mercados competitivos no es accidental: puede ser el resultado de reglas matemáticamente diseñadas.

| Concepto | Aplicación | Principio estratégico |
| :--- | :--- | :--- |
| **Precio de Vickrey** | Puja automática de eBay y mercados publicitarios | Separar pago y oferta reduce el incentivo a manipular la puja. |
| **Equivalencia de ingresos** | Contratación pública y defensa | Importan la información y las barreras de entrada, no solo el formato. |
| **Maldición del ganador** | Adquisiciones y concesiones de recursos | Descontar las estimaciones en entornos de valor común. |
| **SMRA** | Electricidad mayorista y frecuencias 5G | Asignar juntos los activos complementarios. |
| **GSP ponderado por calidad** | Publicidad programática | Combinar oferta y calidad puede alinear plataforma y experiencia del usuario. |

### Conclusión
Desde las ofertas escritas en papel hasta las subastas algorítmicas que operan en milisegundos, la teoría de subastas une la formalización matemática con el diseño de instituciones reales. Las reglas bien diseñadas pueden encauzar el interés individual hacia una asignación más eficiente de los recursos.
