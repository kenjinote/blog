---
title: "¿Cómo demostrar que un programa cumple propiedades especificadas sin ejecutarlo? Ciencia de la verificación formal y el model checking"
description: "Desde la máxima de Dijkstra y el teorema de Rice hasta la lógica de Floyd-Hoare, los solucionadores SMT Z3, el Model Checking temporal (TLA+), el desastre del cohete Ariane 5, la interpretación abstracta (conexiones de Galois) y los asistentes de pruebas (Coq, Lean 4, CompCert, seL4)."
slug: "formal-verification-hoare-logic-model-checking-abstract-interpretation-smt-solvers"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Ciencias de la Computación"
tags:
  - "Formal Verification"
  - "Software Engineering"
  - "Programming Languages"
  - "Logic"
  - "Computer Science"
math: true
draft: false
---

## 1. Límites de las pruebas e indecidibilidad: por qué 1.000.000 de pruebas superadas no bastan para demostrar la corrección

### 1.1 La máxima inmortal de Dijkstra y la explosión combinatoria

En sus *Notes on Structured Programming*, publicadas en 1970, el ganador del Premio Turing <strong>Edsger W. Dijkstra</strong> escribió su conocida frase sobre las pruebas. [Fuente original (EWD 268)](https://www.cs.utexas.edu/~EWD/transcriptions/EWD02xx/EWD268.html)

> <strong>"Program testing can be used to show the presence of bugs, but never to show their absence!"</strong>
> (¡Las pruebas de programas pueden usarse para mostrar la presencia de errores, pero nunca para mostrar su ausencia!)

Consideremos una función pura elemental `f(x, y)` que recibe dos enteros con signo de 64 bits (`int64_t`). El número total de entradas posibles es:

Las pruebas finitas pueden demostrar una propiedad para un dominio de entrada finito si se comprueban todos sus casos. Superar una muestra no exhaustiva no demuestra, en general, la corrección para todas las entradas.
$$N_{\text{inputs}} = 2^{64} \times 2^{64} = 2^{128} \approx 3,4028 \times 10^{38}$$

Incluso con una supercomputadora capaz de ejecutar <strong>mil millones ($10^9$) de pruebas por segundo</strong>, probar todas las combinaciones llevaría <strong>$1,08 \times 10^{22}$ años</strong>, ¡unas 780 mil millones de veces la edad del universo! Si añadimos memoria dinámica, red e intercalaciones (interleavings) no deterministas de hilos concurrentes, el espacio de ejecuciones puede ser no acotado o infinito, según el modelo y sus supuestos.

En 2006, <strong>Joshua Bloch</strong> (Google) reveló un error que permaneció oculto durante <strong>9 años</strong> en la biblioteca estándar de Java (`java.util.Arrays.binarySearch`): el famoso <strong>bug de desbordamiento de enteros en la búsqueda binaria</strong>:

```java
public static int binarySearch(int[] a, int key) {
    int low = 0;
    int high = a.length - 1;
    while (low <= high) {
        int mid = (low + high) / 2; // ★ BUG FATAL: ¡desbordamiento negativo cuando low + high >= 2^31!
        int midVal = a[mid];
        if (midVal < key) low = mid + 1;
        else if (midVal > key) high = mid - 1;
        else return mid;
    }
    return -(low + 1);
}
```

Cuando `low + high` supera el máximo de un entero con signo de 32 bits ($2^{31} - 1 = 2.147.483.647$), la suma se desborda hacia un valor negativo en complemento a dos y lanza `ArrayIndexOutOfBoundsException`. [[informe original de Bloch (2006)]](https://research.google/blog/extra-extra-read-all-about-it-nearly-all-binary-searches-and-mergesorts-are-broken/)

### 1.2 El problema de la parada de Turing (1936) y el teorema de Rice (1953)

¿Por qué un analizador general no puede decidir, para cada programa $P$ y cada entrada, si el programa termina? El problema de la parada descarta un decisor correcto que siempre termine para todos los programas y entradas. El teorema de Rice amplía el límite a las propiedades extensionales no triviales de las funciones parciales calculadas por los programas:

$$\text{Teorema (Rice, 1953): Toda propiedad extensional no trivial } \mathcal{S} \text{ de las funciones parcialmente computables es indecidible.}$$

([Stanford Encyclopedia of Philosophy: Recursive Functions, §3.2](https://plato.stanford.edu/archives/sum2025/entries/recursive-functions/index.html#Undecidability))

El teorema de Rice se aplica a propiedades extensionales no triviales de la función parcial calculada por un programa; no decide directamente eventos como la división por cero. Demostrar la indecidibilidad de un evento concreto requiere una formalización y una reducción propias. Ningún analizador general puede decidir todas las preguntas de parada y estas propiedades para cualquier programa de Turing. Las herramientas prácticas limitan los programas, modelos o propiedades admitidos, o dejan casos sin resolver.

### 1.3 Qué puede demostrar la verificación formal pese a la indecidibilidad

La verificación formal no elimina los límites de la indecidibilidad: demuestra propiedades especificadas dentro de un modelo y unos supuestos explícitos. Si un análisis sólido muestra que una sobreaproximación de estados no intersecta los estados peligrosos modelados, solo establece esa propiedad para ese modelo; no demuestra que el programa esté libre de todo error. Algunos métodos necesitan invariantes aportados por personas, y las herramientas pueden devolver alarmas, `unknown` o un tiempo de espera agotado en vez de una prueba:

$$\mathcal{R}_{\text{approx}} \cap \mathcal{B} = \emptyset \implies \mathcal{R}_{\text{exact}} \cap \mathcal{B} = \emptyset$$

```mermaid
flowchart TD
    A["Preguntas generales de alcanzabilidad y seguridad para programas arbitrarios (algunas son indecidibles por reducción desde la parada)"] --> B["Los 4 Pilares de la Verificación Formal"]
    B --> C["Pilar 1: Verificación Deductiva (Lógica de Hoare y SMT)"]
    B --> D["Pilar 2: Model Checking (Lógica Temporal y TLA+)"]
    B --> E["Pilar 3: Interpretación Abstracta (Conexiones de Galois y Astrée)"]
    B --> F["Pilar 4: Demostradores Interactivos (Coq / Lean 4 / Isabelle)"]
    C --> C1["Proporcionar invariantes de bucle I; Z3 intenta demostrar las VCs automáticamente en teorías compatibles"]
    D --> D1["Modelo de Kripke finito M; exploración simbólica del espacio de estados mediante BDDs/SAT/IC3"]
    E --> E1["Sobreaproximación automática R_exact ⊆ γ(a#) probando γ(a#) ∩ Bad = ∅"]
    F --> F1["Isomorfismo de Curry-Howard: cada sistema comprueba las pruebas con núcleos o reglas de inferencia de confianza"]
```

---

## 2. Pilar 1: Verificación deductiva — Lógica de Floyd-Hoare, precondición más débil y solucionadores SMT

### 2.1 La terna de Hoare, invariantes de bucle y funciones de rango

En 1969, <strong>C. A. R. Hoare</strong> formuló la <strong>lógica de Floyd-Hoare</strong> basada en la <strong>terna de Hoare</strong>:

$$\{P\}\; C \;\{Q\}$$

- <strong>Corrección parcial</strong>: Si la precondición $P$ se cumple antes de ejecutar $C$ y <strong>si $C$ termina</strong>, entonces la postcondición $Q$ se cumple al finalizar.
- <strong>Corrección total</strong>: Bajo $P$, <strong>$C$ termina garantizadamente</strong> y cumple $Q$.

Las reglas fundamentales incluyen el axioma de asignación $\{\,Q[E/x]\,\}\; x := E \;\{\,Q\,\}$ (con una sustitución que evita que las variables libres de $E$ queden capturadas por variables ligadas) y la regla del bucle `while` con un <strong>invariante de bucle</strong> $I$ y una <strong>función de rango (variante)</strong> $V \in \mathbb{N}$ estrictamente decreciente:

$$\frac{\{I \land B \land V = v_0\}\; S \;\{I \land V < v_0\} \qquad (I \land B) \implies V \ge 0}{[I]\; \text{while } B \text{ do } S \;[I \land \neg B]}$$

Mediante el cálculo de la <strong>precondición más débil (Weakest Precondition, $\text{wp}(C, Q)$, Dijkstra 1975)</strong>, la verificación se transforma en <strong>condiciones de verificación (VCs)</strong> puramente matemáticas: $P \implies \text{wp}(C, Q)$.

<strong>Reglas de wp, en breve.</strong> [texto original EWD 472 (1975)](https://www.cs.utexas.edu/~EWD/transcriptions/EWD04xx/EWD472.html) El cálculo trabaja hacia atrás desde la condición final deseada $Q$:

$$\begin{aligned}
\text{wp}(\text{skip},Q)&=Q\\
\text{wp}(x:=E,Q)&=Q[E/x]\\
\text{wp}(C_1;C_2,Q)&=\text{wp}(C_1,\text{wp}(C_2,Q))\\
\text{wp}(\text{if }B\text{ then }C_1\text{ else }C_2,Q)&=(B\implies\text{wp}(C_1,Q))\land(\neg B\implies\text{wp}(C_2,Q))
\end{aligned}$$

Para razonar sobre bucles se necesita un invariante y verificar su inicialización, conservación y la condición al salir; esto prueba solo corrección parcial. La corrección total requiere además una medida que disminuya en cada iteración según un orden bien fundado. En el ejemplo siguiente de Dafny, `decreases high - low` cumple esa función. Así se obtienen obligaciones de prueba, pero no una verificación totalmente automática de cualquier programa.
### Cálculo de la precondición más débil

El cálculo de la precondición más débil (wp) transforma una postcondición $Q$ en el predicado más débil sobre el estado inicial que garantiza que el comando $C$ termina y satisface $Q$. Por ejemplo: $\mathrm{wp}(\mathrm{skip},Q)=Q$, $\mathrm{wp}(x:=E,Q)=Q[E/x]$ y $\mathrm{wp}(C_1;C_2,Q)=\mathrm{wp}(C_1,\mathrm{wp}(C_2,Q))$; para una bifurcación se conjugan las obligaciones de cada rama, condicionadas por su guarda. En los bucles, las condiciones de verificación cubren la inicialización y preservación del invariante y la condición de salida. La corrección total requiere además una medida que disminuya en un orden bien fundado. Estas obligaciones organizan la prueba, pero no automatizan por completo la verificación de programas arbitrarios. [Dijkstra, EWD 472](https://www.cs.utexas.edu/~EWD/transcriptions/EWD04xx/EWD472.html)

### 2.2 Ejemplo: especificar la búsqueda binaria y examinar sus obligaciones de prueba en Dafny

Nota: el tipo `int` de Dafny representa enteros matemáticos sin límite, así que este ejemplo por sí solo no demuestra la ausencia de desbordamientos de enteros de ancho fijo. Para ello hay que modelar, por ejemplo, `bv32` o restricciones explícitas de rango. La prueba solo cubre la especificación y los supuestos escritos. El ejemplo es ilustrativo: se revisó estáticamente, pero no se ejecutó con Dafny.

```dafny
method BinarySearch(a: array<int>, key: int) returns (index: int)
  requires forall i, j :: 0 <= i < j < a.Length ==> a[i] <= a[j]
  ensures 0 <= index ==> index < a.Length && a[index] == key
  ensures index < 0 ==> forall k :: 0 <= k < a.Length ==> a[k] != key
{
  var low := 0;
  var high := a.Length;
  while low < high
    invariant 0 <= low <= high <= a.Length
    invariant forall i :: 0 <= i < a.Length && !(low <= i < high) ==> a[i] != key
    decreases high - low
  {
    var mid := low + (high - low) / 2; // Dafny int son enteros matemáticos; modela aparte el desbordamiento de máquina.
    if a[mid] < key { low := mid + 1; }
    else if key < a[mid] { high := mid; }
    else { return mid; }
  }
  return -1;
}
```

---

### Solucionadores SMT y ejecución simbólica

Un solucionador SMT amplía la búsqueda booleana SAT con teorías de fondo compatibles, como aritmética lineal, igualdad con funciones no interpretadas, vectores de bits de tamaño fijo y arreglos. En arquitecturas como DPLL(T)/CDCL(T), el núcleo SAT coopera con solucionadores para esas teorías. Si la negación de una condición de verificación es insatisfacible (`unsat`), la condición queda demostrada dentro de la teoría y los supuestos codificados; `sat` produce un modelo contrario. El solucionador también puede responder `unknown` o agotar el tiempo.

En la **ejecución simbólica**, la herramienta usa entradas simbólicas. En cada bifurcación añade la condición o su negación a la condición de ruta y consulta al solucionador SMT si esa ruta es satisfacible. Así puede obtener entradas de prueba concretas para rutas exploradas. Sin embargo, el número de rutas puede crecer rápidamente, por lo que no se garantiza recorrerlas todas. [Documentación de Z3](https://z3prover.github.io/papers/programmingz3), [visión general de KLEE](https://github.com/klee/klee/blob/master/docs/overview)

## 3. Pilar 2: Model Checking y lógica temporal — Exploración exhaustiva de sistemas concurrentes

### 3.1 Estructuras de Kripke y lógica temporal LTL / CTL

En 1981, <strong>Clarke</strong>, <strong>Emerson</strong> y <strong>Sifakis</strong> (Premio Turing 2007) crearon el <strong>Model Checking</strong>, mientras <strong>Leslie Lamport</strong> (Premio Turing 2013) desarrolló <strong>TLA+</strong>. El sistema se modela como una <strong>estructura de Kripke</strong> $M = (S, S_0, R, L)$ y sus propiedades se especifican en <strong>LTL</strong> o <strong>CTL</strong>:

1. <strong>Seguridad (Safety — «Nada malo ocurre jamás»)</strong>: Exclusión mutua:
   $$\text{LTL}: \quad \mathbf{G}\, \neg (\text{crit}_1 \land \text{crit}_2) \qquad \text{CTL}: \quad \mathbf{AG}\, \neg (\text{crit}_1 \land \text{crit}_2)$$
2. <strong>Vivacidad (Liveness — «Algo bueno acaba ocurriendo siempre»)</strong>: Ausencia de inanición:
   $$\text{LTL}: \quad \mathbf{G}\, (\text{req}_1 \implies \mathbf{F}\, \text{crit}_1) \qquad \text{CTL}: \quad \mathbf{AG}\, (\text{req}_1 \implies \mathbf{AF}\, \text{crit}_1)$$

Esta fórmula expresa un requisito de progreso, pero por sí sola no garantiza que la implementación avance. Si el progreso depende de la planificación, hay que indicar las hipótesis de equidad para las acciones pertinentes; sin ellas, el modelo puede permitir que un proceso habilitado se posponga indefinidamente.

### 3.2 Autómatas de Büchi, BDDs, IC3 y el éxito de TLA+ en AWS

En el enfoque automata-teórico que ilustran las <a href="https://spinroot.com/spin/Man/ltl.html">guías de SPIN</a>, se construye un autómata de Büchi para la negación de la propiedad LTL, se forma su producto síncrono con el modelo del sistema y se busca un ciclo de aceptación alcanzable. Ese ciclo representa una traza infinita de contraejemplo dentro del modelo. Es el enfoque ilustrado por SPIN; no implica que TLC siga el mismo procedimiento.


La verificación simbólica puede representar conjuntos de estados y transiciones mediante BDD y calcular la alcanzabilidad sin enumerar cada estado por separado. El tamaño de esa representación depende mucho de la estructura del modelo y del orden de las variables: las BDD pueden ser compactas, pero también crecer mucho. No existe un límite general de estados ni una garantía de rendimiento.

Para el algoritmo de replicación y tolerancia a fallos de DynamoDB, el [artículo de AWS](https://lamport.azurewebsites.net/tla/formal-methods-amazon.pdf) informa de un error que podía causar pérdida de datos; la traza de contraejemplo más corta tenía 35 pasos de alto nivel. Se trata de una traza del modelo y bajo sus supuestos; no implica que se modelara todo el comportamiento de producción ni que las pruebas no pudieran encontrar el error.

---

### Crecimiento del espacio de estados: BDD, BMC, k-inducción e IC3/PDR

El número de estados posibles puede crecer rápidamente con la cantidad de procesos y variables. Los **diagramas de decisión binaria (BDD)** representan conjuntos de estados mediante funciones booleanas. La representación puede ser compacta, pero su tamaño depende mucho de la estructura del modelo y del orden de las variables, y también puede crecer de forma explosiva.

La **verificación acotada de modelos (BMC)** despliega la relación de transición hasta el límite $k$ y pregunta a SAT si un camino llega a un estado erróneo dentro de ese límite. `sat` produce un contraejemplo; `unsat` solo descarta los caminos codificados hasta $k$. Para demostrar seguridad sin límite se necesita un umbral de completitud u otra prueba. La **k-inducción** combina un caso base para los primeros $k$ pasos con un paso inductivo sobre secuencias de $k$ estados seguros; a veces hacen falta invariantes más fuertes.

**IC3/PDR** se centra en propiedades de seguridad y usa consultas SAT para aprender condiciones inductivas de forma incremental. Puede obtener un invariante inductivo o un contraejemplo. Son métodos complementarios y ninguno elimina en general la explosión del espacio de estados. [Artículo sobre BDD](https://people.eecs.berkeley.edu/~russell/classes/cs289/f04/readings/Bryant%3A1986.pdf), [artículo sobre BMC](https://ix.cs.uoregon.edu/~michal/Classes/04u/fsv/readings/Biere-BMC.pdf), [inducción con SAT](https://www.di.ens.fr/~pouzet/cours/mpri/bib/sheeran-FMCAD00.pdf), [IC3/PDR](https://theory.stanford.edu/~arbrad/papers/IC3.pdf)

## 4. Pilar 3: Interpretación abstracta y la lección del desastre del cohete Ariane 5

### 4.1 4 de junio de 1996: El fallo del Ariane 5 Flight 501

Según la comisión investigadora, la nave perdió la información de guiado y actitud unos 37 segundos después del encendido del motor principal (unos 30 segundos tras el despegue) y se desintegró por fuerzas aerodinámicas en H0+39. También se perdieron los cuatro satélites Cluster. El SRI de reserva falló en H0+36,7 segundos; unos 50 milisegundos después, falló por la misma causa el SRI activo. El ordenador de a bordo interpretó como datos de vuelo la información de diagnóstico que este transmitió y ordenó grandes movimientos de las toberas.

La secuencia y las conclusiones técnicas constan en el <a href="https://esamultimedia.esa.int/docs/esa-x-1819eng.pdf">informe original de la comisión investigadora de Ariane 501 (PDF en inglés)</a>. Según el informe, un módulo Ada de alineación heredado del Ariane 4 siguió activo unos 40 segundos después del despegue por un requisito anterior. Al convertir BH, un valor relacionado con la velocidad horizontal, de coma flotante de 64 bits a entero con signo de 16 bits, se superó el rango representable. Como la conversión no estaba protegida frente a un Operand Error, este provocó una excepción de software que detuvo el SRI.


### 4.2 Interpretación abstracta (1977) y un resultado documentado de Astrée en el Airbus A340

Creada en 1977 por <strong>Patrick Cousot</strong> y <strong>Radhia Cousot</strong>, la <strong>interpretación abstracta</strong> conecta el retículo concreto $(\mathcal{C}, \subseteq) = (\mathcal{P}(\Sigma), \subseteq)$ con un dominio abstracto $(\mathcal{A}, \sqsubseteq^\#)$ (intervalos $[a,b]$, octágonos $\pm x \pm y \le c$, poliedros convexos) mediante una <strong>conexión de Galois</strong>:

$$(\mathcal{C}, \subseteq) \underset{\alpha}{\overset{\gamma}{\leftrightarrows}} (\mathcal{A}, \sqsubseteq^\#) \quad \text{tal que} \quad \alpha(S) \sqsubseteq^\# a^\# \iff S \subseteq \gamma(a^\#)$$

Para describir la alcanzabilidad, sea $S_0$ el conjunto de estados iniciales y $\operatorname{Post}(S)$ el conjunto de estados sucesores en un paso. Definimos $F(S)=S_0 \cup \operatorname{Post}(S)$; su menor punto fijo es el conjunto de estados alcanzables. Si la transformación abstracta es sólida y $a^{\#}$ incluye los estados iniciales y cumple $F^{\#}(a^{\#}) \sqsubseteq^{\#} a^{\#}$, entonces contiene todos los estados alcanzables. Widening puede ayudar a calcular en tiempo finito un punto fijo posterior sólido de este tipo, pero no tiene por qué ser el menor punto fijo abstracto. La precisión depende del dominio y de la configuración del análisis.

Sea $\mathcal{B}$ el conjunto de estados erróneos definido en el modelo. Si $\gamma(a^{\#}) \cap \mathcal{B} = \emptyset$, el análisis demuestra que esos estados no son alcanzables según la semántica y los supuestos del modelo. Esto no descarta errores ajenos a él.

$$S_0 \subseteq \gamma(a^{\#}), \qquad F^{\#}(a^{\#}) \sqsubseteq^{\#} a^{\#} \quad\Longrightarrow\quad \mathcal{R}_{\text{exact}} = \operatorname{lfp} F \subseteq \gamma(a^{\#})$$

```mermaid
flowchart TD
    subgraph Concrete["Dominio Concreto C = P(Σ)"]
        S["Conjunto de estados concretos S"] -->|"Transición de un paso Post"| FS["Estados sucesores Post(S)"]
        LFP_C["Estados alcanzables R_exact = lfp F; F(X)=S₀ ∪ Post(X)"]
    end
    subgraph Abstract["Dominio Abstracto A (Intervalos / Octágonos / poliedros convexos)"]
        A_elem["Estado abstracto a#"] -->|"Transición abstracta de un paso Post#"| FA["Siguiente estado abstracto Post#(a#)"]
        LFP_A["Postpunto fijo abstracto sólido a# con S₀ ⊆ γ(a#) (puede calcularse con Widening ∇)"]
    end
    S -->|"Abstracción α(S)"| A_elem
    FA -->|"Concretización γ(Post#(a#)) ⊇ Post(γ(a#))"| FS
    LFP_A -->|"Sobreaproximación sólida: R_exact ⊆ γ(a#)"| LFP_C
```

El analizador estático <strong>Astrée</strong> está diseñado para demostrar la ausencia de errores de ejecución especificados en programas C compatibles. Según el registro del proyecto, en noviembre de 2003 Astrée analizó automáticamente el software primario de control de vuelo Fly-by-Wire del Airbus A340, con 132.000 líneas de C, y demostró la ausencia de errores de ejecución. El análisis duró 1 hora y 20 minutos en un PC de 32 bits a 2,8 GHz con 300 MB de memoria. Fue el primer resultado documentado sin falsas alarmas para software reactivo crítico para la seguridad. La conclusión se limita a los errores de ejecución analizados, al programa y a sus supuestos; no demuestra que el software carezca de cualquier tipo de defecto. Desde 2004, Astrée se amplió para analizar códigos de control eléctrico de vuelo de la serie A380. [Descripción del proyecto Astrée](https://www.astree.ens.fr/)

---

### 4.3 Dominios numéricos abstractos: intervalos, octágonos y poliedros convexos

Los dominios numéricos se distinguen por las relaciones que conservan entre variables. El **dominio de intervalos** sigue por separado los límites inferior y superior de cada variable; es sencillo, pero normalmente pierde relaciones como $x=y$. El **dominio de octágonos** representa restricciones de la forma $\pm x_i \pm x_j \le c$. Así, después de `y := x`, puede conservar $x=y$ y deducir $z=0$ al analizar `z := x - y`. Los **poliedros convexos** representan desigualdades lineales generales y, por tanto, relaciones más expresivas.

| Dominio | Forma de las restricciones | Principal contrapartida |
| :--- | :--- | :--- |
| Intervalos | $l_i \le x_i \le u_i$ | Bajo coste; pierde relaciones entre variables |
| Octágonos | $\pm x_i \pm x_j \le c$ | Conserva relaciones entre pares; el cierre estándar de DBM cuesta $O(n^3)$ para restricciones racionales/reales; el tratamiento entero de alta precisión puede llegar a $O(n^4)$ en el peor caso |
| Poliedros convexos | Desigualdades lineales generales | Gran expresividad; en el peor caso el coste puede crecer exponencialmente según la dimensión, la representación y la operación |

El análisis estático suele aproximar por exceso los estados alcanzables y puede generar falsas alarmas. Sus conclusiones se limitan a la propiedad, el modelo y los supuestos analizados. [Artículo sobre el dominio de octágonos](https://mine.perso.lip6.fr/publi/article-mine-HOSC06.pdf), [sobre el coste de los poliedros convexos](https://doi.org/10.1016/j.entcs.2018.03.004)

En el análisis de bucles se iteran estados abstractos para aproximar un punto fijo. El <strong>operador widening (∇)</strong> acelera la convergencia extrapolando las secuencias crecientes y permite alcanzar en un número finito de pasos un postpunto fijo seguro. El narrowing puede mejorar la precisión, pero el resultado depende de los operadores y del orden de iteración, y en general no es el menor punto fijo abstracto. [Artículo original de Cousot y Cousot (1977)](https://www.di.ens.fr/~cousot/COUSOTpapers/publications.www/CousotCousot-POPL-77-ACM-p238--252-1977.pdf)

También difieren los costes: el cierre estándar de una matriz de cotas diferenciales (DBM) para octágonos cuesta $O(n^3)$ con restricciones racionales/reales; el tratamiento entero de alta precisión puede llegar a $O(n^4)$ en el peor caso; las operaciones con poliedros convexos presentan complejidad exponencial en el peor caso respecto de la dimensión. El coste práctico depende de la representación y de la operación.

## 5. Pilar 4: Demostradores interactivos de teoremas (Coq / Lean 4 / Isabelle) y comparativa global

El principio de Curry-Howard se aplica directamente a sistemas de tipos dependientes como Coq/Rocq y Lean 4: las proposiciones corresponden a tipos y las pruebas a términos. Isabelle/HOL, en cambio, sigue una arquitectura de inferencia de estilo LCF. Los casos de CompCert y seL4 que siguen muestran propiedades demostradas dentro de especificaciones formalizadas.

El lenguaje central de Coq/Rocq es el <strong>Calculus of Inductive Constructions (CIC)</strong>; el kernel de Lean 4 comprueba una variante del <strong>Calculus of Constructions</strong> con tipos inductivos. Ambos se basan en la teoría de tipos dependientes (<a href="https://rocq-prover.org/doc/V9.3.0/refman/language/cic.html">referencia de Rocq</a>; <a href="https://lean-lang.org/doc/reference/latest/Elaboration-and-Compilation/#the-kernel">referencia del kernel de Lean</a>).
1. <strong>CompCert (Xavier Leroy, INRIA)</strong>: Compilador de C verificado en Coq. En las pruebas de Csmith (PLDI 2011) no se encontró ningún error de código incorrecto en el middle-end verificado de CompCert, mientras que sí se hallaron errores en GCC y LLVM. Es un resultado de pruebas limitado a la parte examinada, no una garantía general de ausencia de defectos. Durante tres años, el estudio notificó a los desarrolladores más de 325 errores de compilador que antes no se conocían. [Estudio Csmith (PLDI 2011)](https://www.flux.utah.edu/paper/yang-pldi11/)
2. <strong>seL4 (Gerwin Klein et al.)</strong>: La prueba original mostró que la implementación C verificada sigue la especificación abstracta. En aquel momento cubría unas 7.500 líneas de C y suponía correctos el compilador, el ensamblador, el código de arranque y el hardware. Los trabajos posteriores añadieron pruebas de binario y seguridad para configuraciones y plataformas concretas; no se aplican automáticamente a todas las compilaciones de seL4. [Documentación de CompCert](https://compcert.org/doc/), [artículo de seL4 de 2009](https://sel4.systems/Research/pdfs/sel4-formal-verification-os-kernel.pdf), [alcance de la verificación](https://sel4.org/Verification/proofs.html), [estadísticas de las pruebas](https://trustworthy.systems/projects/OLD/l4.verified/numbers)

| Paradigma de verificación | Base matemática | Herramientas y lenguajes | Automatización | Casos industriales clave | Fortaleza y compromiso |
| :--- | :--- | :--- | :--- | :--- | :--- |
| <strong>1. Verificación deductiva</strong> | Lógica de Hoare, cálculo $\text{wp}$, SMT | <strong>Dafny</strong>, <strong>Frama-C</strong>, <strong><a href="https://docs.adacore.com/spark2014-docs/html/ug/en/introduction.html">SPARK Ada</a></strong>, <strong>Verus</strong>, <strong>Z3</strong> | Semiautomática (Invariantes + SMT) | Criptografía, control aéreo, <a href="https://www.amazon.science/publications/formally-verified-cloud-scale-authorization">AWS AuthV2 (verificado con Dafny)</a> y <a href="https://www.amazon.science/blog/how-we-built-cedar-with-automated-reasoning-and-differential-testing">Cedar</a> (modelo Dafny probado formalmente; implementación Rust sometida a pruebas diferenciales) | Puede demostrar propiedades funcionales especificadas con respecto a una especificación formal; el resultado depende de esa especificación y sus supuestos, y suele requerir invariantes de bucle. |
| <strong>2. Model Checking</strong> | Estructuras de Kripke, LTL/CTL, Büchi, BDDs | <strong>TLA+ (TLC)</strong>, <strong>SPIN</strong>, <strong>NuSMV</strong>, <strong>CBMC</strong> | La exploración se automatiza una vez especificados el modelo finito y la propiedad que se va a comprobar (<a href="https://spinroot.com/spin/Man/Manual.html">manual de SPIN</a>) | <strong>AWS S3 y DynamoDB</strong>, Paxos/Raft, CPUs | Puede generar trazas de contraejemplo concretas en el modelo analizado; que se den en una implementación depende de la correspondencia con el modelo, y la explosión de estados sigue siendo un límite. |
| <strong>3. Interpretación abstracta</strong> | Retículos completos, conexiones de Galois y aproximación de puntos fijos | <strong>Astrée</strong>, <strong>Polyspace</strong>, <strong>Infer</strong> | Automática para propiedades admitidas; hay que revisar supuestos y alarmas | Análisis de Astrée del control de vuelo del Airbus A340; análisis posteriores del A380 | Analiza programas grandes para propiedades de seguridad concretas; la aproximación puede generar falsas alarmas. |
| <strong>4. Prueba interactiva de teoremas</strong> | Coq/Rocq y Lean 4: Curry-Howard / teoría de tipos dependientes<br>Isabelle/HOL: lógica de orden superior (HOL) / inferencia de estilo LCF | <strong>Coq (Rocq)</strong>, <strong>Lean 4</strong>, <strong>Isabelle/HOL</strong>, <strong>Agda</strong>, <strong>F&#42;</strong> | Coq/Rocq y Lean comprueban términos con núcleos pequeños; Isabelle/HOL usa reglas de inferencia de confianza al estilo LCF | CompCert, propiedades verificadas de seL4 y la <a href="https://project-everest.github.io/record/">capa de registros TLS 1.3 (Project Everest)</a> | Garantiza propiedades especificadas bajo supuestos; requiere un alto esfuerzo de prueba. |

Los modelos de lenguaje pueden proponer código, invariantes y estrategias de prueba, pero sus resultados pueden contener errores. Las herramientas de verificación comprueban solo la propiedad formalizada bajo los supuestos indicados; la ayuda de IA no sustituye la revisión de la especificación, los supuestos y la base de confianza.

La verificación inicial de corrección funcional de seL4 requirió unos 20 años-persona de trabajo de prueba; el proyecto cifra en unos 25 años-persona el total de diseño, documentación, implementación y verificación. Son datos de ese proyecto, no una estimación general del esfuerzo. [Estadísticas de verificación de seL4](https://trustworthy.systems/projects/OLD/l4.verified/numbers)

La prueba inicial de corrección funcional de seL4 requirió unas 20 personas-año; esta cifra incluye investigación y el desarrollo de marcos, herramientas de prueba, automatización y bibliotecas. El equipo de seL4 informó de unas 25 personas-año para el proyecto completo, incluido el diseño, la documentación, la implementación y la verificación. Son cifras históricas del proyecto, no una estimación general. [Artículo original de seL4 de 2009](https://trustworthy.systems/publications/nicta_full_text/3783.pdf), [estadísticas de la prueba](https://trustworthy.systems/projects/OLD/l4.verified/numbers)
