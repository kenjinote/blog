---
title: "¿Cómo repartir un pastel de forma 'justa'? La matemática del reparto libre de envidia"
date: 2026-10-14T01:00:00+09:00
draft: false
slug: "fair-division-cake-cutting-envy-free-proportionality-mathematics"
tags:
  - Matemáticas
  - Teoría de juegos
  - Toma de decisiones
  - Algoritmos
  - Economía
categories:
  - Matemáticas
image: "eyecatch.jpg"
math: true
---

Cuando dos hermanos dividen un pastel, los herederos reparten una finca o los compañeros de piso distribuyen dormitorios y alquiler, emerge la cuestión de la <strong>justicia (equidad)</strong>.

La sabiduría popular enseña el protocolo: *«Uno corta, el otro elige (Cut and Choose)»*. Quien corta busca la igualdad perfecta para protegerse, y quien elige toma su porción favorita.

Pero ¿cómo proceder con <strong>tres o más personas</strong>?
¿Y qué sucede si el pastel tiene chocolate en un lado y fresas en el otro, con comensales de preferencias muy asimétricas? Un corte geométricamente simétrico enfurecerá a quien detesta las fresas.

¿Es posible diseñar un procedimiento matemático que garantice que todos queden satisfechos y <strong>nadie envidie la porción de otro</strong>?

Este es el desafío de la <strong>teoría de la división justa (Fair Division)</strong> o <strong>problema del corte de pastel (Cake-Cutting Problem)</strong>. Planteado formalmente por Hugo Steinhaus en los años 40, este campo combina teoría de la medida, topología (lema de Sperner), algoritmos y diseño de mecanismos. En 2016, Haris Aziz y Simon Mackenzie lograron un hito al publicar el primer algoritmo finito acotado libre de envidia para cualquier número $n$ de comensales.

---

## 1. Fundamentos en teoría de la medida

En el modelo clásico, el pastel es el intervalo unidad $X=[0,1]$. En general, $X$ puede ser cualquier subconjunto compacto y medible del espacio euclídeo $d$-dimensional $\mathbb{R}^d$. Cada porción es un subconjunto medible $A\in\mathcal{B}(X)$, donde $\mathcal{B}(X)$ es la $\sigma$-álgebra de Borel relativa a $X$. Cada comensal $i$ tiene una medida de valor no negativa, normalizada ($V_i(X)=1$ y $V_i(\emptyset)=0$), no atómica y σ-aditiva $V_i: \mathcal{B}(X) \to [0, 1]$. Para una sucesión numerable de conjuntos medibles disjuntos dos a dos, se cumple:
$$
V_i\left(\bigcup_{k=1}^{\infty} A_k\right) = \sum_{k=1}^{\infty} V_i(A_k)
$$
La no atomicidad implica divisibilidad: para cualquier porción medible $A$ con $V_i(A)>0$ y cualquier $\alpha\in[0,1]$, existe $B\subseteq A$ tal que $V_i(B)=\alpha V_i(A)$. Si $V_i$ es absolutamente continua respecto de la medida de Lebesgue en $X$, existe una densidad integrable y no negativa $v_i:X\to\mathbb{R}_{\ge0}$ tal que

$$
V_i(A)=\int_A v_i(x)\,dx,\qquad \int_X v_i(x)\,dx=1.
$$

Lo crucial es que <strong>cada individuo tiene sus propios gustos</strong>.

---

## 2. Los cuatro criterios de equidad

| Criterio | Definición matemática | Significado | Nota |
| :---: | :---: | :---: | :---: |
| <strong>Proporcionalidad (PROP)</strong> | $\forall i, \quad V_i(X_i) \ge \frac{1}{n}$ | Cada quien recibe al menos $1/n$ del valor según su propio juicio | Los procedimientos clásicos se remontan a los trabajos de la década de 1940 ([Steinhaus, 1948](https://www.jstor.org/stable/1914289)). |
| <strong>Ausencia de envidia (EF)</strong> | $\forall i, j, \quad V_i(X_i) \ge V_i(X_j)$ | Nadie prefiere la porción de otro comensal a la suya | Construir una asignación completa sin envidia es un reto central y técnicamente difícil de la teoría moderna. |
| <strong>Equidad (EQ)</strong> | $\forall i, j, \quad V_i(X_i) = V_j(X_j)$ | Utilidades subjetivas numéricamente idénticas | Requiere escalas de utilidad comparables entre personas. |
| <strong>Eficiencia de Pareto (PE)</strong> | No existe redistribución que mejore a alguien sin perjudicar a otro | Cualquier mejora factible para alguien empeora a otra persona | Criterio estándar en economía y optimización. |

Para $n \ge 3$, la proporcionalidad no elimina la envidia: alguien puede recibir $35\%$ ($> 33.3\%$), pero si otro recibe $50\%$, surgirá una envidia corrosiva. La <strong>ausencia de envidia (Envy-Freeness)</strong> es un criterio exigente de comparación por pares.



### Supuestos y relaciones entre criterios

Suponemos que las porciones medibles dividen todo el pastel y que las valoraciones están normalizadas de modo que $V_i(X)=1$. Con dos personas ($n=2$), la proporcionalidad evita la envidia, pues el valor que se atribuye a la porción ajena no puede superar $1/2$. A la inversa, la ausencia de envidia implica proporcionalidad para cualquier $n$: de $V_i(X_i) \ge V_i(X_j)$ para todo $j$ se obtiene $nV_i(X_i) \ge \sum_j V_i(X_j)=1$ y, por tanto, $V_i(X_i) \ge 1/n$. La implicación inversa no vale, en general, con tres o más personas.

La equidad numérica (Equitability) compara utilidades subjetivas de personas distintas y presupone escalas comparables entre ellas. La eficiencia de Pareto significa que no existe una reasignación factible que mejore a alguien sin empeorar a otra persona; no equivale simplemente a que no quede ningún recurso sin usar.

---
## 3. División entre dos personas: «cortar y elegir»

Aquí usamos el intervalo unidimensional clásico $[0,1]$, un caso particular del modelo de medidas más general de la sección 1.

La primera persona divide la tarta en dos partes que considera de igual valor. La segunda elige la que prefiere y la primera recibe la restante.

### 3.1 Por qué la regla evita la envidia

Quien corta considera equivalentes las dos partes, así que no prefiere una a la otra. Quien elige se queda con la que valora más. Por eso, según las valoraciones de cada persona, ninguna envidia el lote de la otra. Quien elige recibe al menos la mitad según su propia valoración y, si las preferencias difieren, puede asignar a su parte más de la mitad. Esos porcentajes usan escalas subjetivas distintas y no se pueden sumar como un excedente social común.

---

## 4. El protocolo Selfridge-Conway para 3 personas (1960)

1. <strong>Etapa 1 (Corte y recorte)</strong>:
   - $P_1$ corta el pastel en tres partes iguales a sus ojos ($A, B, C$).
   - Si $P_2$ considera que hay una porción estrictamente mayor que las demás, recorta un sobrante $T$ de esa porción hasta igualarla con la segunda mayor ($A'$). Si hay empate por el primer puesto, no recorta nada y se omite la segunda etapa.
   - Elección: primero $P_3$, luego $P_2$ (obligado a tomar $A'$ si $P_3$ no lo hizo), y finalmente $P_1$.
   - $P_1$ obtiene una porción intacta de $1/3$, por lo que nadie es envidiado en esta fase.
2. <strong>Etapa 2 (Reparto del sobrante $T$)</strong>:
   - Quien recibió $A'$ es $T_{\text{in}}$, el otro de $\{P_2, P_3\}$ es $T_{\text{out}}$.
   - $T_{\text{out}}$ divide $T$ en tres partes iguales.
   - Elección: $T_{\text{in}} \to P_1 \to T_{\text{out}}$.
   - $P_1$ no envidia a $T_{\text{in}}$ porque $A' \cup T$ solo valía $1/3$ en su escala original.

$$
V_1(A' \cup T) = V_1(A) = \frac{1}{3}
$$

### Comprobación final: de las garantías por etapa a la asignación completa
En la primera etapa, ni $T_{\text{in}}$ ni $T_{\text{out}}$ envidian la porción principal de otra persona. En la segunda, $T_{\text{in}}$ elige su recorte favorito y $T_{\text{out}}$ recibe una de tres partes iguales según su propia valoración; por tanto, ninguno envidia el recorte de otra persona. Así, ninguno envidia los lotes completos de los demás. $P_1$ tampoco envidia a $T_{\text{out}}$: valora su porción principal al menos tanto como la de $T_{\text{out}}$ y elige un recorte antes que él. Respecto de $T_{\text{in}}$, la ecuación anterior limita el valor de $A'$ más el recorte recibido a $1/3$ según la valoración de $P_1$, mientras que $P_1$ ya tiene una porción principal intacta que vale $1/3$. Por ello, tampoco envidia a $T_{\text{in}}$, y queda demostrada la ausencia de envidia entre los lotes finales.



Para ver el procedimiento paso a paso, consulta la [guía de la Universidad Internacional de Florida](https://faculty.fiu.edu/~rosentha/MGF1107/SelfCon.htm).

---

## 5. Generalización a cualquier número de personas: del avance de 2016 a las cotas de consultas de 2026

Con más de tres participantes, la complejidad de las consultas pasa a ser una cuestión central: ¿puede acotarse de antemano, mediante una función que dependa solo de $n$, el número de consultas Robertson-Webb necesarias para obtener un reparto sin envidia?

### 5.1 El modelo de consultas de Robertson-Webb

En el siguiente modelo de consultas de Robertson-Webb, usamos el intervalo unidimensional clásico $[0,1]$, un caso particular del modelo de medidas de la sección 1.

En el modelo de Robertson-Webb, el algoritmo puede hacer dos tipos de consultas a cada participante:

1. La consulta de evaluación $\text{Eval}_i(x,y)$ pregunta a la persona $i$ cuánto valora el intervalo $[x,y]$.
2. La consulta de corte $\text{Cut}_i(x,\alpha)$ pide un punto $y$ tal que la persona $i$ valore el intervalo $[x,y]$ en $\alpha$.

El número de consultas se usa para medir el coste de un protocolo.

### 5.2 El protocolo de Brams y Taylor

En 1995, Steven Brams y Alan Taylor presentaron el primer protocolo que garantiza una división sin envidia para cualquier número de participantes en un número finito de pasos. Sin embargo, ese número no tiene una cota fijada de antemano que dependa solo de $n$: puede depender de las valoraciones concretas.

### 5.3 El resultado de Aziz y Mackenzie (2016) y las mejoras posteriores

En 2016, Haris Aziz y Simon Mackenzie resolvieron la pregunta de si podía existir una cota previa de consultas que dependiera únicamente de $n$. Demostraron que existe un protocolo acotado para cualquier número de participantes. La cota que obtuvieron es enorme:

$$
O\left(n^{n^{n^{n^{n^{n}}}}}\right)
$$

No es una cota práctica para repartir una tarta. El avance teórico consistió en demostrar por primera vez que el número de consultas queda limitado por una función finita de $n$ ([artículo original](https://arxiv.org/abs/1604.03655)).


La versión publicada el 1 de diciembre de 2026 (v13) también ofrece garantías parciales sin ejecutar todo el protocolo: con un máximo de $n^3(n^2)^n$ consultas, encuentra una asignación parcial proporcional y sin envidia en la que cada persona recibe al menos $1/n$ del valor total de la tarta. Con el mismo límite de consultas, puede encontrar una asignación parcial sin envidia de porciones conexas que da a cada persona al menos $1/(3n)$ del valor total.


### 5.4 Frontera de 2026: un preprint informa de $\Theta(n^3)$ consultas deterministas

La cota en torre de 2016 se mejoró posteriormente a $n^{8n^2(1+o(1))}$ con Sokolov (2023), a $n^{O(1)}2^n$ con Ye y Bai (2026), y a $O(n^6\log n)$ con Aziz (noviembre de 2026) ([Sokolov](https://arxiv.org/abs/2306.03854), [Ye–Bai](https://arxiv.org/abs/2609.05191v2), [Aziz](https://arxiv.org/abs/2611.30002v1)). Un preprint colaborativo publicado en diciembre de 2026 informa de una cota superior $O(n^3)$ y otra inferior coincidente $\Omega(n^3)$ para las consultas deterministas de Robertson–Webb necesarias para una asignación completa y exactamente libre de envidia; por tanto, afirma una complejidad de consultas determinista $\Theta(n^3)$ ([preprint](https://hexagonmath.org/pdf/2612.00180v2)).

Este trabajo muy reciente es un preprint, no un artículo revisado por pares. Sus colaboradores declaran que GPT-6.2 Astra desarrolló la mayoría de las demostraciones y que la verificación formal integral de la cota superior sigue en curso. Estas cotas se refieren al número de consultas, no al tiempo de ejecución real.


---

## 6. Topología y armonía de alquileres: Lema de Sperner

En 1999, Francis Su demostró el teorema de «Rental Harmony» mediante el <strong>lema de Sperner</strong>. La asignación de habitaciones y alquileres sin envidia existe bajo condiciones moderadas: cada persona encuentra una habitación aceptable con cualquier reparto del alquiler, cada persona prefiere una habitación gratuita (con alquiler cero) a cualquier habitación de pago y sus conjuntos de preferencias son cerrados. La garantía no se extiende a preferencias sin restricciones ([artículo de Su](https://math.hmc.edu/su/wp-content/uploads/sites/10/2019/06/Rental-harmony.pdf)).

Con $n$ habitaciones y un alquiler total $R$, el conjunto de precios posibles forma el simplex

$$
\Delta=\{(p_1,\ldots,p_n): p_i\ge0,\ p_1+\cdots+p_n=R\}.
$$

En una subdivisión baricéntrica suficientemente fina, se asigna una persona como responsable de cada vértice, de modo que cada simplex pequeño incluya las etiquetas de todas las personas. En cada vértice se pregunta a esa persona qué habitación elige con esos precios y se etiqueta el vértice con esa habitación. La condición sobre las habitaciones gratuitas restringe las etiquetas de la frontera.

Esta no es la rotulación ordinaria de Sperner del ejemplo de reparto de tarta. Su aplica un argumento de Sperner dual, también llamado lema de Scarf, que produce un simplex pequeño con todas las etiquetas de habitación. Al refinar la malla, la compacidad permite tomar una subsucesión convergente; la clausura de los conjuntos de preferencias garantiza que, en el vector de alquileres límite, las personas puedan elegir habitaciones distintas.

Francis Su y Elisha Peterson desarrollaron Fair Division Calculator, un applet de Java para dividir bienes, cargas o alquileres sin envidia. La página de proyectos de Su explica que El applet original ya no funciona en los navegadores actuales; la página enlaza una versión interactiva posterior de The New York Times y un artículo relacionado ([página de proyectos de Su](https://math.hmc.edu/su/projects/)).

---

## 7. Reparto de tareas desagradables

No todo lo que se reparte es deseable. También hay que distribuir tareas pesadas, como limpiar una casa desordenada, asumir la carga de un vertedero o repartir las deudas de una empresa común. El estudio de cómo repartir estas cargas de forma justa se denomina «división de tareas» (Chore Division). Puede modelarse con un coste $C_i(A)\ge0$ o con una utilidad no positiva $V_i(A)=-C_i(A)\le0$.

Si el conjunto total de tareas se reparte como $X=\bigsqcup_{i=1}^n X_i$, la proporcionalidad exige $C_i(X_i)\le C_i(X)/n$ y la ausencia de envidia exige $C_i(X_i)\le C_i(X_j)$ para todo $i,j$.

### 7.1 «Cortar y elegir» aplicado a las tareas

Estas garantías suponen que el coste de cada persona es aditivo para grupos de tareas disjuntos y que quien divide puede repartir las tareas en dos grupos que, según su propia valoración, tengan exactamente la mitad del coste total.

La primera persona divide la lista de tareas en dos partes que, según su propia valoración, tienen el mismo coste. La segunda elige la parte menos pesada y la primera se queda con la otra. Quien divide asume exactamente la mitad del coste que estima; quien elige asume como máximo la mitad de su propio coste total. Si sus preferencias son distintas, puede considerar que la parte elegida representa mucho menos de la mitad de la carga.

---


[estudio de IJCAI sobre división justa de tareas](https://ijcai.org/proceedings/2018/9)

## 8. Bienes indivisibles y cuestiones actuales

Los coches, las viviendas o las obras de arte no siempre pueden dividirse en partes de igual valor. Por eso, la ausencia estricta de envidia puede ser imposible con bienes indivisibles: si solo hay un anillo valioso, quien no lo recibe puede envidiar el lote de la otra persona.

### 8.1 EF1 y EFX

EF1 significa que, para cada par de personas $i,j$, se puede quitar como máximo un objeto del lote de $j$ para que $i$ valore su propio lote al menos tanto como el resto. En EFX, esto debe cumplirse al quitar, uno por uno, cada objeto que $i$ valore positivamente. La definición estándar de EFX no comprueba los objetos que valen cero para $i$; incluirlos corresponde a la variante más fuerte EFX₀. Para valoraciones aditivas no negativas, la existencia de una asignación completa EFX sigue abierta en general a partir de cuatro personas. Sí está demostrada para tres personas con valoraciones aditivas ([Chaudhury et al.](https://arxiv.org/abs/2002.05119)).

Para valoraciones aditivas existen algoritmos de tiempo seudopolinómico que encuentran asignaciones EF1 y Pareto-óptimas; cuando los valores están acotados, también hay algoritmos polinómicos ([Barman et al.](https://arxiv.org/abs/1707.04731)).

Un preprint de 2026 demuestra que existe una asignación completa EFX₀ (la variante fuerte, que también considera bienes de valor cero) para cuatro agentes con valoraciones aditivas no negativas y hasta nueve bienes. Es un caso especial con un número acotado de bienes y no resuelve el problema general para cualquier cantidad de bienes ([artículo](https://arxiv.org/abs/2608.08590)).

Un preprint de noviembre de 2026 demuestra que, con valoraciones aditivas no negativas, existe una asignación completa α-EFX para cualquier número finito de agentes y bienes, con α≈0,647799, y ofrece un algoritmo de tiempo fuertemente polinómico. La definición α-EFX del artículo también comprueba la eliminación de bienes que valen cero para quien compara. Es una garantía aproximada; no demuestra que exista una asignación EFX exacta. El artículo indica que el teorema de existencia se verificó formalmente con Lean 4.24 y que GPT-6.2 Astra se utilizó para desarrollar la demostración ([preprint](https://arxiv.org/abs/2611.41829)).

### 8.2 Bienestar de Nash máximo

Con valoraciones aditivas no negativas, el bienestar de Nash máximo elige una asignación que maximiza el producto de las utilidades:

$$
\arg\max_{(X_1,\ldots,X_n)} \prod_{i=1}^n V_i(X_i)
$$

Si ninguna asignación puede dar utilidad positiva a todas las personas, la definición habitual de MNW primero maximiza cuántas personas reciben utilidad positiva y después el producto de sus utilidades. La fórmula de maximización del producto por sí sola no expresa esta regla para el caso límite.

Caragiannis y sus coautores (2016) demostraron que toda asignación que maximiza este producto es EF1 y óptima de Pareto ([artículo original](https://eprints.gla.ac.uk/123283/)). Sin embargo, maximizarlo exactamente con bienes indivisibles es NP-difícil; también se estudian algoritmos de aproximación ([estudio de complejidad](https://epubs.siam.org/doi/10.1137/15M1053682)).

---

## 9. Conclusión: qué garantizan los teoremas de división justa

Los teoremas de división justa garantizan, bajo modelos de valoración y supuestos explícitos, asignaciones que cumplen criterios definidos, como la proporcionalidad o la ausencia de envidia. No son «algoritmos de paz» universales capaces de eliminar cualquier desacuerdo.

Cuando las preferencias difieren, un protocolo hace explícitos el modelo de valoración y el objetivo de equidad. El método disponible y sus garantías dependen de condiciones como la divisibilidad de los bienes, el carácter aditivo de las valoraciones y el número de participantes.
