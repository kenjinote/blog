---
title: "Teoría de Galois (Galois Theory) - Por qué no hay fórmula para resolver ecuaciones de grado 5 o superior y el nacimiento de la teoría de grupos"
description: "¿Qué es la Teoría de Galois? ¿Por qué no existe una fórmula general para ecuaciones de grado 5 o superior? Explicaremos los fundamentos de la teoría de grupos dejada por Évariste Galois y la belleza de la simetría en matemáticas."
slug: "galois-theory"
date: "2026-09-14T13:04:13+09:00"
image: "eyecatch.jpg"
categories: ["mathematics", "algebra"]
tags:
  - "Teoría de Galois"
  - "Teoría de grupos"
  - "Simetría"
  - "Historia"
---

# 1. Introducción: ¿Qué es la Teoría de [Galois](https://kenji.blog/es/p/galois/)?

Una de las teorías más dramáticas y profundas en la historia de las matemáticas es la **Teoría de [Galois](https://kenji.blog/es/p/galois/)** ([Galois Theory](https://kenji.blog/es/p/galois-theory/)).
Esta teoría fue desarrollada a principios del siglo XIX por el joven matemático francés [Évariste Galois](https://kenji.blog/es/p/galois/).
La Teoría de [Galois](https://kenji.blog/es/p/galois/) resolvió brillantemente el antiguo enigma de "¿por qué no existe una fórmula general para ecuaciones de grado 5 o superior?" utilizando un concepto completamente nuevo llamado **grupo** (Group).

En este artículo, explicaremos de la manera más profunda y comprensible posible las ideas básicas de la Teoría de [Galois](https://kenji.blog/es/p/galois/), su contexto histórico y el impacto que ha tenido en las matemáticas modernas. Abramos la puerta del álgebra y experimentemos la belleza de la simetría.

## 1.1 ¿Qué es una fórmula para resolver una ecuación?

La ecuación cuadrática $ax^2 + bx + c = 0$ que aprendemos en la escuela secundaria tiene la siguiente fórmula de resolución:

$$
x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
$$

Suponiendo $a \ne 0$, esta fórmula expresa las soluciones de la ecuación cuadrática aplicando un número finito de veces a los coeficientes $a, b, c$ las operaciones aritméticas (suma, resta, multiplicación y división) y la extracción de raíces.
Matemáticos italianos del siglo XVI (Cardano, Tartaglia, Ferrari, etc.) descubrieron que las ecuaciones de tercer y cuarto grado también tienen fórmulas de resolución utilizando las cuatro operaciones aritméticas y extracción de raíces, aunque de forma más compleja. Estos fueron grandes avances en la historia de las matemáticas.

La ecuación general de quinto grado tiene la forma $ax^5 + bx^4 + cx^3 + dx^2 + ex + f = 0$. La afirmación se refiere a que no existe una fórmula por radicales para la ecuación general de quinto grado con coeficientes arbitrarios; algunas ecuaciones concretas de quinto grado sí se pueden resolver por radicales. [Lagrange](https://kenji.blog/es/p/lagrange/) estudió las permutaciones de las raíces, y Ruffini publicó un primer intento de demostrar la imposibilidad de una solución general, aunque su demostración no fue aceptada ampliamente como concluyente. En 1824, [Abel](https://kenji.blog/es/p/abel/) demostró que no existe una fórmula por radicales para la ecuación general de quinto grado. Este resultado se conoce como teorema de [Abel](https://kenji.blog/es/p/abel/)-Ruffini. Aún no proporcionaba un criterio para decidir si una ecuación concreta es resoluble por radicales. ([Ruffini](https://mathshistory.st-andrews.ac.uk/Biographies/Ruffini/); [[Abel](https://kenji.blog/es/p/abel/)](https://mathshistory.st-andrews.ac.uk/Biographies/[Abel](https://kenji.blog/es/p/abel/)/))

# 2. La simetría y el nacimiento de la teoría de grupos

El mayor logro de [Galois](https://kenji.blog/es/p/galois/) fue no tratar las soluciones de una ecuación simplemente como "números", sino centrarse en la **simetría** (Symmetry) entre las soluciones. Describió la estructura inherente de la ecuación utilizando un nuevo concepto llamado "grupo".

## 2.1 Permutaciones de soluciones y el grupo de [Galois](https://kenji.blog/es/p/galois/)

Consideremos la operación de intercambiar las soluciones de una ecuación (permutación).
Si, incluso después de intercambiar las soluciones, las ecuaciones relacionales (como polinomios con coeficientes racionales) que se cumplen entre las soluciones se mantienen, se puede decir que la permutación "conserva la simetría de la ecuación".
[Galois](https://kenji.blog/es/p/galois/) descubrió que la colección de estas permutaciones que conservan la simetría tiene una estructura matemática llamada **grupo**. A este grupo se le llama el **grupo de Galois** ([Galois](https://kenji.blog/es/p/galois/) Group) de esa ecuación.

```mermaid
graph TD
    A["Ecuación"] -->|"Encontrar soluciones"| B["Conjunto de soluciones"]
    B -->|"Operación de permutación"| C["Colección de simetrías"]
    C -->|"Estructuración"| D["Grupo de Galois"]
    D -->|"Análisis de propiedades"| E["Determinar existencia de fórmula"]
```

## 2.2 Fundamentos de la teoría de grupos y grupos solubles

Ahora, introduzcamos los conceptos básicos de la teoría de grupos.
Un grupo $G$ es un conjunto con una operación binaria interna (por ejemplo, la multiplicación o la composición de aplicaciones) que es asociativa, tiene elemento neutro y para la cual cada elemento tiene inverso:

1. **Ley asociativa**: Para cualesquiera $a, b, c \in G$, se cumple $(a \cdot b) \cdot c = a \cdot (b \cdot c)$.
2. **Existencia del elemento neutro**: Existe un elemento $e \in G$ tal que, para cualquier $a \in G$, se cumple $a \cdot e = e \cdot a = a$.
3. **Existencia del elemento inverso**: Para cualquier $a \in G$, existe un $a^{-1} \in G$ tal que $a \cdot a^{-1} = a^{-1} \cdot a = e$.

Para un polinomio sobre un campo de característica cero, poder resolverlo por radicales equivale a que el grupo de Galois de su campo de descomposición sea soluble. Un grupo $G$ es soluble si existe una serie subnormal $\{e\}=G_0 \triangleleft G_1 \triangleleft \cdots \triangleleft G_m=G$, donde cada $G_i$ es un subgrupo normal de $G_{i+1}$ y cada grupo cociente $G_{i+1}/G_i$ es abeliano. Estos grupos cociente no tienen por qué ser cíclicos.

# 3. ¿Por qué las ecuaciones de quinto grado son irresolubles?

Usando la Teoría de [Galois](https://kenji.blog/es/p/galois/), resulta sorprendentemente claro por qué no hay fórmulas para ecuaciones de grado 5 o superior.

## 3.1 Extensión de campos y la correspondencia de [Galois](https://kenji.blog/es/p/galois/)

Para estudiar un campo que contenga todas las raíces de una ecuación, construimos extensiones a partir de un campo base, como el campo de los racionales $\mathbb{Q}$. El campo más pequeño que contiene todas las raíces de un polinomio se llama su campo de descomposición.

En una extensión de Galois finita $L/K$, existe una correspondencia que invierte las inclusiones entre los campos intermedios $K \subseteq M \subseteq L$ y los subgrupos del grupo de Galois $\mathrm{Gal}(L/K)$ (**correspondencia de Galois**). Al campo intermedio $M$ le corresponde el subgrupo $\mathrm{Gal}(L/M)$. Para aplicar este teorema, la extensión debe ser una extensión de Galois finita.

```mermaid
graph LR
    subgraph "Extensión de campos"
        E["Campo de extensión E"]
        M["Campo intermedio M"]
        K["Campo base K"]
        E --- M
        M --- K
    end
    subgraph "Grupo de Galois"
        I["Grupo trivial {e}"]
        H["Subgrupo H"]
        G["Grupo de Galois G"]
        I --- H
        H --- G
    end
    E -.->|"Correspondencia"| I
    M -.->|"Correspondencia"| H
    K -.->|"Correspondencia"| G
```

## 3.2 Insolubilidad del grupo alternante de grado 5

El grupo de Galois del polinomio general de grado $n$ con coeficientes independientes es el **grupo simétrico** $S_n$, formado por todas las permutaciones de sus $n$ raíces. El grupo de Galois de un polinomio particular puede ser un subgrupo propio de $S_n$; no siempre es $S_n$.
Para $n=2, 3, 4$, se sabe que el grupo simétrico $S_n$ es un grupo soluble. Esto corresponde al hecho de que existen fórmulas para las ecuaciones de segundo, tercer y cuarto grado.

Sin embargo, para $n \ge 5$, la estructura del grupo simétrico $S_n$ cambia enormemente. El **grupo alternante** $A_5$ (grupo compuesto solo por permutaciones pares) contenido en $S_5$ es un "grupo simple" que no tiene subgrupos normales distintos del trivial, y también es no abeliano (no conmutativo).
Tales grupos simples no abelianos no son grupos solubles.
Por lo tanto, el grupo de [Galois](https://kenji.blog/es/p/galois/) $S_5$ de una ecuación general de quinto grado no es un grupo soluble y, como resultado, se demuestra que "no existe una fórmula general por radicales".

$$
\text{El grupo de [Galois](https://kenji.blog/es/p/galois/) } S_5 \text{ de una ecuación general de quinto grado no es un grupo soluble}
$$

Esto no significa simplemente que "la fórmula aún no se ha encontrado", sino que muestra el hecho decisivo de que "tal fórmula no puede existir matemáticamente".

# 4. La vida de [Évariste Galois](https://kenji.blog/es/p/galois/)

Aunque la belleza de la Teoría de [Galois](https://kenji.blog/es/p/galois/) brilla en la historia de las matemáticas, la dramática vida del propio [Galois](https://kenji.blog/es/p/galois/) también sigue cautivando a muchas personas.

Galois nació cerca de París en 1811. Desarrolló sus trabajos sobre ecuaciones y presentó memorias a la Academia de Ciencias de Francia en 1829. [Cauchy](https://kenji.blog/es/p/cauchy/) le aconsejó revisar y volver a presentar su trabajo. Una memoria revisada que presentó al premio de la Academia en 1830 no apareció entre los papeles de Fourier después de su muerte, aunque él debía encargarse de examinarla. Sobre otra memoria presentada en 1831, Poisson dijo que la exposición no era lo bastante clara ni completa para juzgar el rigor de la demostración, y animó a Galois a publicar una versión más desarrollada. Galois también suspendió dos veces el examen de ingreso a la École Polytechnique, pero no se puede atribuir esos fracasos simplemente a enfrentamientos con los examinadores. La [biografía de MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Galois/) resume estas presentaciones.

Además, se dedicó fervientemente al activismo político como un entusiasta republicano. Fue expulsado de la escuela e incluso encarcelado por sus palabras y acciones radicales contra la monarquía. A pesar de ser un genio matemático, su pasión siempre estuvo dirigida también hacia la política y la revolución social.

El 29 de mayo de 1832, Galois escribió a su amigo Auguste Chevalier una carta en la que resumía resultados matemáticos. La carta sí contiene una frase que significa «no tengo tiempo», pero no es una anotación al margen sobre un presentimiento de muerte: aparece en un pasaje sobre otra línea de investigación, donde Galois dice que le falta tiempo y que sus ideas aún no están desarrolladas. Puede consultarse [el texto de la carta](https://fr.wikisource.org/wiki/%C5%92uvres_math%C3%A9matiques/6). Hay versiones distintas sobre las circunstancias del duelo y los documentos conservados no permiten afirmar un motivo concreto.

Galois recibió un disparo en el abdomen en el duelo del 30 de mayo y murió al día siguiente, el 31 de mayo, a los 20 años. Después de su muerte, Joseph [Liouville](https://kenji.blog/es/p/liouville/) estudió y editó sus escritos, que publicó en una revista matemática en 1846. Así, el trabajo de Galois llegó a ser conocido por más matemáticos. La [biografía de MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Galois/) también recoge esta historia editorial.

# 5. El impacto de la Teoría de [Galois](https://kenji.blog/es/p/galois/) en las matemáticas modernas

Las semillas abstractas de "grupo" y "extensión de campos" sembradas por [Galois](https://kenji.blog/es/p/galois/) transformaron radicalmente las matemáticas posteriores.
La Teoría de Galois contribuyó de forma importante al desarrollo del **álgebra abstracta** moderna mediante conceptos como los grupos y las extensiones de campos. Se estableció el estilo de encontrar estructuras no solo en los números, sino en colecciones de todos los objetos, como polinomios, matrices y funciones, y estudiarlas.

Además, la idea de capturar la simetría como un grupo juega un papel fundamental no solo en matemáticas, sino en una amplia gama de campos como la física, la química y la informática.
Por ejemplo, el modelo estándar de la física de partículas se basa en la teoría de los grupos continuos llamados grupos de Lie. La criptografía relacionada con la seguridad de las comunicaciones y los códigos de corrección de errores (como los códigos Reed-Solomon utilizados en CD, DVD y códigos QR) emplean las matemáticas de los campos finitos. Estos temas se relacionan con la teoría de campos finitos, pero no es preciso describirlos todos como aplicaciones directas de la propia Teoría de Galois.

# 6. Conclusión y perspectivas

La Teoría de [Galois](https://kenji.blog/es/p/galois/) nos enseña que detrás de ecuaciones que a simple vista parecen ser solo una compleja lista de fórmulas, se esconde una hermosa estructura geométrica llamada simetría.
La teoría nacida para mostrar un resultado "negativo" de que las ecuaciones de quinto grado no pueden resolverse, terminó siendo una luz inmensa que iluminó todas las matemáticas modernas y abrió un mundo matemático completamente nuevo; se podría decir que esta es la mayor paradoja y un milagro en la historia de la ciencia.

El viaje para explorar la belleza de la simetría oculta en las ecuaciones comenzó con [Galois](https://kenji.blog/es/p/galois/) y continúa hoy en las matemáticas de vanguardia (como el Programa de Langlands). La inspiración dejada por [Galois](https://kenji.blog/es/p/galois/) en su corta vida continúa dándonos una inspiración infinita incluso hoy, casi 200 años después.
