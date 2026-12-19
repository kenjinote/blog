---
title: "Si todo está determinado por las leyes de la física, ¿tienen los humanos «libre albedrío»? Determinismo, compatibilismo y responsabilidad moral"
description: "Un análisis exhaustivo del libre albedrío y la responsabilidad moral en la metafísica analítica y la neurofilosofía: el demonio de Laplace y el determinismo causal, el Argumento de la Consecuencia de Peter van Inwagen, el indeterminismo cuántico y el Argumento de la Suerte, el Argumento Básico de Galen Strawson, David Hume y los casos de Harry Frankfurt, las actitudes reactivas de P.F. Strawson y el potencial de preparación de Benjamin Libet."
slug: "free-will-determinism-compatibilism-consequence-argument-frankfurt-cases-philosophy"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Filosofía"
tags:
  - "Free Will"
  - "Metaphysics"
  - "Ethics"
  - "Philosophy of Action"
  - "Philosophy"
math: true
draft: false
---

## 1. Introducción: El trilema clásico del determinismo causal, el libre albedrío y la responsabilidad moral

Cuando decides ahora desplazarte por esta página o tomar tu taza de café, quizá experimentes el <strong>sentido de agencia (Sense of Agency)</strong>: la impresión de que cómo actúas depende de ti y de que había alternativas. Esta experiencia interviene en los debates sobre el elogio, el reproche y la responsabilidad moral, y algunas justificaciones filosóficas del castigo apelan a ella. Sin embargo, afirmar que toda condena presupone la capacidad metafísica de haber actuado de otro modo es una postura filosófica, no una descripción general de todos los sistemas jurídicos.

Sin embargo, al observar al ser humano desde la perspectiva de las ciencias naturales, esta intuición choca frontalmente con la arquitectura causal del universo físico. La contracción de tus fibras musculares es producida por potenciales de acción neuronales desencadenados por la liberación de neurotransmisores en la corteza prefrontal y los ganglios basales, procesos regidos estrictamente por las ecuaciones de la electrodinámica, la termodinámica y la mecánica cuántica. Ya en 1674, <strong>Se estima que un cerebro humano promedio contiene alrededor de $10^{26}$ átomos ([estimación de la cantidad de átomos en un cerebro humano promedio](https://pmc.ncbi.nlm.nih.gov/articles/PMC8017709/)). Baruch Spinoza</strong> (Carta 58) comparó la ilusión humana del libre albedrío con una <strong>piedra lanzada al aire</strong> que de repente adquiriera conciencia: al ser consciente de su propio movimiento pero ignorante de la fuerza externa que la arrojó, la piedra creería volar por su propio libre albedrío. (Texto primario: [carta 58 de Spinoza, en inglés](https://www.earlymoderntexts.com/assets/pdfs/spinoza1661part3.pdf).)

### El demonio de Laplace y la formalización modal del determinismo

En 1814, en su *Ensayo filosófico sobre las probabilidades*, <strong>Pierre-Simon Laplace</strong> formuló el célebre experimento mental del <strong>demonio de Laplace</strong>: una inteligencia que en un instante dado conociera todas las fuerzas que animan la naturaleza y las posiciones de todos los seres que la componen abarcaría en una sola fórmula los movimientos de los mayores cuerpos del universo y los del átomo más ligero; nada sería incierto para ella, y tanto el futuro como el pasado estarían presentes ante sus ojos.

En la metafísica analítica contemporánea, el <strong>determinismo causal</strong> se define rigurosamente mediante la lógica modal. Sea $P_0$ una proposición verdadera que describe el estado microfísico completo del universo en un instante $t_0$ del pasado remoto (por ejemplo, hace mil millones de años), sea $L$ la conjunción de todas las leyes fundamentales verdaderas de la naturaleza, y sea $P$ una proposición verdadera que describe una acción humana en un instante futuro $t$ (ej.: *«Levantarás la mano derecha en el instante $t$»*). El determinismo afirma:

$$\Box \bigl( (P_0 \land L) \to P \bigr)$$

donde $\Box$ denota la necesidad metafísica (*«verdadero en todos los mundos posibles»*). En todo mundo posible que comparta exactamente el mismo pasado remoto $P_0$ y las mismas leyes naturales $L$ que el mundo actual, ocurre inexorablemente la misma acción $P$. Para la definición habitual y su formulación como implicación, véase la entrada de la Stanford Encyclopedia of Philosophy sobre el [determinismo causal](https://plato.stanford.edu/entries/determinism-causal/).

### Principales posturas en el debate sobre el libre albedrío

Esta formulación plantea el trilema clásico del libre albedrío: las tres tesis siguientes parecen plausibles, pero no pueden ser verdaderas a la vez.
1. <strong>Tesis del determinismo causal</strong>: Todos los acontecimientos, incluidas las decisiones y los movimientos corporales humanos, están causados por el estado pasado $P_0$ y las leyes de la naturaleza $L$.
2. <strong>Tesis incompatibilista</strong>: Si todos los acontecimientos están determinados por el pasado y las leyes, las personas carecen tanto de la capacidad de actuar de otro modo como de ser el origen último de sus acciones; por tanto, no tienen libre albedrío.
3. <strong>Tesis de la responsabilidad moral</strong>: Las personas tienen libre albedrío en al menos algunas acciones y, por ello, son moralmente responsables de ellas y merecen elogio o reproche, y quizá castigo.
Según qué tesis se acepte o se rechace, el debate se divide en dos grandes corrientes —incompatibilismo y compatibilismo— y varias posiciones filosóficas.

```mermaid
flowchart TD
    Q1["Pregunta 1: ¿Son compatibles el determinismo causal y el libre albedrío?"]
    Q1 -->|"No (Incompatibilismo)"| Q2["Pregunta 2: ¿Existe el libre albedrío (es falso el determinismo)?"]
    Q1 -->|"Sí (Compatibilismo)"| COMP["Determinismo suave / Compatibilismo<br/>Hobbes, Hume, Frankfurt, Strawson, Fischer, Dennett"]

    Q2 -->|"Sí, existe el libre albedrío y el determinismo es falso"| LIB["Libertarianismo metafísico<br/>Chisholm, Kane, O'Connor"]
    Q2 -->|"No, el libre albedrío y la responsabilidad última son imposibles"| HARD["Incompatibilismo duro (si el determinismo es verdadero: determinismo duro)<br/>Pereboom, Galen Strawson"]

    LIB --> LIB1["Libertarianismo causal de eventos<br/>(Robert Kane: Acciones Autoformadoras / SFA)"]
    LIB --> LIB2["Libertarianismo causal del agente<br/>(Chisholm y O'Connor: Causalidad sustancial del Yo)"]

    COMP --> COMP1["Compatibilismo clásico (Ausencia de coacción externa)<br/>Hobbes, Locke, Hume"]
    COMP --> COMP2["Compatibilismo de secuencia actual y jerárquico<br/>Frankfurt (Voliciones de 2.º orden) y Fischer (Sensibilidad a razones)"]
    COMP --> COMP3["Compatibilismo interpersonal de actitudes reactivas<br/>P.F. Strawson (Gratitud, resentimiento, comunidad moral)"]
```

| Posición filosófica | ¿Compatible con el determinismo? | ¿Existe el libre albedrío? | ¿Existe responsabilidad moral última? | Condición central de la libertad | Filósofos representativos |
| :--- | :---: | :---: | :---: | :--- | :--- |
| <strong>Escepticismo incompatibilista</strong><br/>(Hard Incompatibilism) | No | No | No (El castigo retributivo es injustificado) | Niega que el indeterminismo por sí solo aporte el control necesario para el libre albedrío o la responsabilidad última; la autocausalidad es una línea argumental, no la definición de la postura. | Baruch Derk Pereboom, Galen Strawson |
| <strong>Libertarianismo</strong><br/>(Libertarianism) | No | Sí | Sí | Posibilidad indeterminista de actuar de otro modo y origen último | Roderick Chisholm, Robert Kane, Timothy O'Connor |
| <strong>Compatibilismo clásico</strong><br/>(Classical Compatibilism) | Sí | Sí | Sí | Ausencia de restricción o coacción física externa; actuar según los propios deseos | Thomas Hobbes, John Locke, David Hume |
| <strong>Compatibilismo contemporáneo</strong> | Sí | Sí | Sí (Basada en la *secuencia causal actual*) | Armonía entre deseos de 1.er orden y voliciones de 2.º orden (Frankfurt); sensibilidad a razones (Fischer) | Harry Frankfurt, P.F. Strawson, John Martin Fischer, Daniel Dennett |

Spinoza es un escéptico histórico del libre albedrío y un fuerte necesarista, pero su postura se aparta de manera importante de la estructura del debate moderno. Por eso no se lo presenta aquí como un representante directo del incompatibilismo duro contemporáneo ([Stanford Encyclopedia of Philosophy, «Free Will»](https://plato.stanford.edu/entries/freewill/)).

Nota terminológica: el <strong>semicompatibilismo</strong> de Fischer es la tesis más acotada de que la responsabilidad moral puede ser compatible con el determinismo. No exige que la capacidad de actuar de otro modo —ni el libre albedrío entendido en ese sentido— sea compatible con el determinismo; por tanto, no resuelve por sí solo la columna «¿Existe el libre albedrío?» de la tabla. Véase la entrada de la Stanford Encyclopedia of Philosophy sobre el <a href="https://plato.stanford.edu/entries/compatibilism/">compatibilismo</a>.

Conviene distinguir el determinismo duro del incompatibilismo duro: el determinista duro acepta que el determinismo es verdadero e incompatible con el libre albedrío; el incompatibilista duro niega el libre albedrío pertinente o la responsabilidad última tanto si el determinismo es verdadero como si es falso. Son posturas relacionadas y parcialmente solapadas, pero no sinónimas. (Véanse las entradas de la Stanford Encyclopedia sobre [los argumentos a favor del incompatibilismo](https://plato.stanford.edu/entries/incompatibilism-arguments/) y [el compatibilismo](https://plato.stanford.edu/entries/compatibilism/).)


---

## 2. El argumento maestro de Peter van Inwagen: El Argumento de la Consecuencia

En *An Essay on Free Will* (1983), <strong>Peter van Inwagen</strong> formuló <strong>el Argumento de la Consecuencia (The Consequence Argument)</strong>:

> *«Si el determinismo es verdadero, entonces nuestros actos son las consecuencias de las leyes de la naturaleza y de los acontecimientos en el pasado remoto. Pero no depende de nosotros (not up to us) lo que ocurrió antes de que naciéramos, y tampoco depende de nosotros cuáles sean las leyes de la naturaleza. Por lo tanto, las consecuencias de estas cosas (incluidos nuestros actos presentes) tampoco dependen de nosotros.»*

### El operador modal $\mathcal{N}$ y las reglas de inferencia $\alpha$ y $\beta$

Van Inwagen introduce el operador modal agencial $\mathcal{N} p$:

$$\mathcal{N} p \iff \text{«La proposición } p \text{ es verdadera, y ningún agente humano tiene, ni ha tenido jamás, elección alguna acerca de si } p \text{ es verdadera.»}$$

Este operador se rige por dos reglas de inferencia:
1. <strong>Regla $\alpha$ (De la necesidad lógica a la impotencia)</strong>: $\Box p \vdash \mathcal{N} p$. Nadie tiene elección sobre verdades lógica o metafísicamente necesarias.
2. <strong>Regla $\beta$ (Transferencia de la impotencia / Transfer of Powerlessness)</strong>: $\mathcal{N} p,\; \mathcal{N}(p \to q) \vdash \mathcal{N} q$. Si nadie tiene elección sobre $p$ ni sobre el condicional $(p \to q)$, entonces nadie tiene elección sobre $q$.

### Derivación formal en siete pasos

$$\begin{aligned}
1.\quad &\Box \bigl( (P_0 \land L) \to P \bigr) &&\text{[Premisa 1: Definición del determinismo causal]} \\
2.\quad &\Box \bigl( P_0 \to (L \to P) \bigr) &&\text{[De (1) por exportación proposicional]} \\
3.\quad &\mathcal{N} \bigl( P_0 \to (L \to P) \bigr) &&\text{[De (2) aplicando la Regla } \alpha\text{]} \\
4.\quad &\mathcal{N} P_0 &&\text{[Premisa 2: Principio de la fijeza del pasado remoto]} \\
5.\quad &\mathcal{N} (L \to P) &&\text{[De (3) y (4) aplicando la Regla } \beta\text{]} \\
6.\quad &\mathcal{N} L &&\text{[Premisa 3: Principio de la fijeza de las leyes de la naturaleza]} \\
7.\quad &\mathcal{N} P &&\text{[De (5) y (6) aplicando la Regla } \beta \text{ — Q.E.D.]}
\end{aligned}$$

### Respuestas compatibilistas: Los «milagros locales» de David Lewis y el contraejemplo a la Regla $\beta$

1. <strong>David Lewis (*«Are We Free to Break the Laws?»*, 1981)</strong>: Lewis distingue entre la capacidad en <strong>sentido fuerte</strong> (causar mediante la propia acción una violación de las leyes físicas, lo cual es imposible: $\mathcal{N}_{\text{strong}} L$) y la capacidad en <strong>sentido débil contrafáctico</strong>: *si* yo hubiera decidido no levantar la mano ($\neg P$), en el mundo posible más cercano al actual habría ocurrido un diminuto <strong>milagro local de divergencia</strong> en las sinapsis de mi cerebro justo antes de la decisión, haciendo que $L$ fuera falsa en ese mundo contrafáctico ($\neg \mathcal{N}_{\text{weak}} L$).
2. <strong>McKay y Johnson (1996) contra la Regla $\beta$</strong>: Las reglas $\alpha$ y $\beta$ implican lógicamente la <strong>Aglomeración</strong> ($\mathcal{N} p, \mathcal{N} q \vdash \mathcal{N}(p \land q)$). Pero si eliges libremente *no* lanzar una moneda justa, tanto $\mathcal{N} p$ (*«La moneda no cae en cara»*) como $\mathcal{N} q$ (*«La moneda no cae en cruz»*) son verdaderas (pues ni siquiera lanzándola podrías garantizar cara o cruz), ¡pero $\mathcal{N}(p \land q)$ (*«La moneda no cae ni en cara ni en cruz»*) es <strong>falsa</strong>, ya que bastaba con lanzar la moneda para garantizar que cayera en una de las dos!


**Estado del debate:** En las presentaciones habituales, la regla $\alpha$ suele considerarse plausible, aunque también ha recibido objeciones. La regla $\beta$ es el paso central en disputa. El contraejemplo de McKay y Johnson cuestiona la combinación original del operador $\mathcal{N}$ con la regla $\beta$; no refuta todas las versiones del Argumento de la Consecuencia. Van Inwagen propuso una reparación con $\mathcal{N}^*$, y Finch y Warfield plantearon una regla distinta, $\beta_2$. Véase el [artículo de la Stanford Encyclopedia of Philosophy](https://plato.stanford.edu/entries/incompatibilism-arguments/) para el debate y sus respuestas.
---

## 3. ¿Puede el indeterminismo cuántico salvar el libre albedrío? El argumento de la suerte y el argumento básico de Strawson

Si el determinismo de la física clásica amenaza el libre albedrío, podría parecer que la mecánica cuántica del siglo XX ofrece una salida. Para evaluar esa idea hay que distinguir las ecuaciones de sus interpretaciones. La evolución unitaria de un estado según la ecuación de Schrödinger es determinista; en las formulaciones de colapso habituales, en cambio, se aplica la regla de Born para asignar probabilidades a los resultados de una medición. Que la teoría describa un mundo determinista depende de cómo se interprete el colapso y de qué interpretación de la teoría se adopte. La indeterminación de una teoría física, por sí sola, no demuestra ni refuta el libre albedrío.

El siguiente modelo es un experimento mental que supone que una indeterminación cuántica afecta a una acción; no es una explicación demostrada de cómo se producen las elecciones en el cerebro.

$$|\psi\rangle = c_1 |\text{Se activa ($A$)}\rangle + c_2 |\text{No se activa ($B$)}\rangle \quad \bigl(|c_1|^2 + |c_2|^2 = 1\bigr)$$

En este modelo, $P(A)=|c_1|^2$ y $P(B)=|c_2|^2$ son las probabilidades supuestas para los resultados de la medición; sus valores dependen del estado y no se han establecido para decisiones neuronales. El teorema de Bell restringe las teorías de variables ocultas locales que cumplen sus supuestos, y el teorema de Kochen–Specker restringe los modelos de variables ocultas no contextuales. Ninguno descarta todas las teorías de variables ocultas ni todas las interpretaciones deterministas ([teorema de Bell](https://plato.stanford.edu/entries/bell-theorem/), [teorema de Kochen–Specker](https://plato.stanford.edu/entries/kochen-specker/), [determinismo causal y teoría cuántica](https://plato.stanford.edu/entries/determinism-causal/)).

¿Demuestra esto que tenemos libre albedrío? No. Que un resultado no esté determinado de antemano y que el agente controle ese resultado son afirmaciones distintas. Si las elecciones indeterministas aún pueden estar guiadas por razones y por la agencia es una cuestión debatida.

### El argumento de la suerte (The Luck / Mind Argument): el azar no es libertad

En la literatura filosófica hay objeciones relacionadas que reciben nombres como argumento de la suerte, argumento de la mente y argumento del rebobinado; el uso de estos términos varía según el autor. Supongamos, como hipótesis y no como resultado de una medición cerebral, que te enfrentas a una elección moral entre denunciar un fraude ($A$) y aceptar un soborno ($B$), con probabilidades del 50 % para cada opción. Si una variación probabilística que tus razones y esfuerzos no explican decidiera el resultado, ¿podrías decir que controlaste racionalmente la elección?

Esta preocupación es importante, pero no demuestra que toda elección indeterminista carezca de razones o de control del agente. Hay respuestas libertarias que destacan la capacidad de responder a razones, el esfuerzo de la voluntad o la causalidad del agente; su éxito sigue en discusión ([SEP sobre teorías incompatibilistas](https://plato.stanford.edu/entries/incompatibilism-theories/)).

Peter van Inwagen (2000), con el argumento del rebobinado (*Rollback Argument*), y Alfred Mele (2006), con el problema de la suerte entre mundos (*Cross-world Luck*), formularon experimentos mentales que agudizan la pregunta:

* Supongamos que Alicia decide en el momento $t$ si mentir ($A$) o decir la verdad ($B$) de manera indeterminista y que, en el caso real, dice la verdad ($B$).
* Un dios omnipotente rebobina el universo hasta $t-\Delta t$, un milisegundo antes de la decisión, y repite el escenario 1.000 veces desde las mismas condiciones iniciales.
* Si la elección es realmente indeterminista, el experimento podría producir resultados diferentes; aun con probabilidades iguales, 1.000 repeticiones no tienen por qué dar exactamente 500 resultados de cada tipo.
* El argumento pregunta si las diferencias entre mundos con condiciones previas idénticas o muy similares pueden explicarse por las razones y el control de Alicia. Esto plantea el problema de la suerte entre mundos, pero no afirma que las copias sean literalmente idénticas hasta el último detalle físico ni que no haya respuestas libertarias.

### Respuestas libertarias: acciones autoformadoras y causalidad del agente

Ante la disyuntiva «si hay determinismo, la elección es necesaria; si hay indeterminismo, es azar», los libertarios contemporáneos ofrecen dos modelos principales.

#### 1. Libertarismo causal por eventos: las acciones autoformadoras de Robert Kane

En *The Significance of Free Will* (1996), <strong>Robert Kane</strong> sostiene que cierta indeterminación puede intervenir en algunas elecciones que forman el carácter. Las llama <strong>acciones autoformadoras</strong> (*Self-Forming Actions*, SFA). Su ejemplo central es un conflicto entre motivos, como el deber moral y el interés personal: el esfuerzo de la voluntad contribuye causalmente a la elección sin determinarla. No se trata de una teoría neurocientífica demostrada según la cual procesos cuánticos o el «caos» neuronal produzcan esas elecciones.

Una respuesta de Kane al argumento de la suerte es que el agente se esfuerza por realizar una de las opciones y que, si lo logra, ese esfuerzo puede sostener cierto control. En 2024 revisó su explicación anterior de dos esfuerzos simultáneos y propuso esfuerzos sucesivos a medida que avanza la deliberación. Sigue discutido si esto responde al argumento de la suerte o explica la libertad del propio esfuerzo ([SEP sobre Kane y el incompatibilismo](https://plato.stanford.edu/entries/incompatibilism-theories/)).

#### 2. Libertarismo causal del agente: Chisholm, Taylor y O’Connor

Roderick Chisholm, Richard Taylor y Timothy O’Connor sostienen que reducir toda causalidad a eventos —un evento $E_1$ causa otro evento $E_2$— no resuelve el problema de la suerte. La <strong>causalidad del agente</strong> propone, además de esa relación entre eventos, una relación irreducible en la que el agente racional como sustancia, $S$, inicia una acción $A$ sin que un evento previo la determine: $S \xrightarrow{\text{agent-causes}} A$. La idea tiene antecedentes en Aristóteles, Tomás de Aquino y Thomas Reid.

Chisholm describió al agente que actúa libremente como un «primer motor inmóvil» que causa ciertos acontecimientos sin que algo o alguien cause que los cause. Esta postura afronta objeciones: si el agente inicia una descarga neuronal sin eventos físicos previos, ¿entra en conflicto con la conservación de la energía o con el cierre causal del ámbito físico? Y, si no la determina ningún evento previo, ¿qué explica que la acción ocurra en el instante $t_1$ y no en $t_2$?

### El argumento básico de Galen Strawson (The Basic Argument): responsabilidad última y *causa sui*

El filósofo británico <strong>Galen Strawson</strong> (hijo de P. F. Strawson) presentó en 1994 el argumento básico en *The Impossibility of Moral Responsibility*. Sostiene que la responsabilidad moral última sería imposible tanto si el determinismo es verdadero como si es falso. La conclusión depende de las premisas del argumento y ha recibido críticas y respuestas.

1. Cuando realizas una acción intencional $A$, actúas como lo haces por tu constitución mental y caracterológica del momento, que llamaremos $M_1$: tus creencias, deseos, valores, temperamento y hábitos de deliberación.
2. Para ser verdaderamente responsable en último término de $A$, tendrías que ser responsable en último término de la constitución $M_1$ de la que surgió la acción.
3. Para ser responsable de ser $M_1$, tendrías que haberte creado intencionalmente así en el pasado.
4. Pero para elegir racionalmente convertirte en $M_1$, ya tendrías que haber tenido una constitución anterior $M_0$ con principios y preferencias que orientaran esa elección.
5. Ser responsable de $M_0$ exigiría otra elección basada en $M_{-1}$, y así sucesivamente, en un regreso infinito: $A \leftarrow M_1 \leftarrow M_0 \leftarrow M_{-1} \leftarrow M_{-2} \leftarrow \cdots$.
6. Strawson sostiene que la reflexión sobre cómo llegamos a ser quienes somos remite a condiciones no elegidas, como la herencia y las experiencias tempranas. Las acciones autoformadoras posteriores pueden cambiar el carácter, pero sus esfuerzos y orientación también parten de condiciones previas. Hace falta un argumento adicional para concluir que no existe ninguna forma de responsabilidad.
7. **Conclusión:** nada puede ser *causa sui*, la causa última de sí mismo desde la nada. Si se aceptan las premisas, el argumento apunta a la imposibilidad de la responsabilidad moral última; tanto las premisas como la conclusión son objeto de controversia. No descarta por sí solo toda forma de responsabilidad, por ejemplo la orientada al futuro ([SEP sobre el escepticismo acerca de la responsabilidad moral](https://plato.stanford.edu/entries/skepticism-moral-responsibility/)).

En *Más allá del bien y del mal* (§ 21), Friedrich Nietzsche se burla de la idea de *causa sui* como una contradicción extrema: sería como el barón de Münchhausen intentando sacarse a sí mismo del pantano tirándose del pelo. Si se exige una autocreación última para fundamentar la responsabilidad, el argumento conduce a una forma de escepticismo sobre esa responsabilidad; esta conclusión también es discutida.

Para una exposición más amplia de las teorías libertarias y el argumento de la suerte, véase la entrada de la [Stanford Encyclopedia of Philosophy sobre el libre albedrío](https://plato.stanford.edu/entries/freewill/).

**Alcance de esta sección:** el ejemplo cuántico-neuronal es hipotético, no una explicación establecida de cómo se producen las decisiones en el cerebro. El argumento de la suerte plantea una dificultad importante para el control en elecciones indeterministas, pero su conclusión es discutida y existen respuestas libertarias. El argumento básico de Strawson se dirige a la responsabilidad moral «última» y no resuelve todos los sentidos de responsabilidad.

---

## 4. La revolución compatibilista: De Hume a los casos de Harry Frankfurt

Hobbes y Hume distinguen la libertad de la coacción externa; para Hume, la necesidad causal no excluye actuar según la propia voluntad. Hume relaciona la atribución de una acción con sus conexiones regulares con los motivos y el carácter. La interpretación de cómo su doctrina de la necesidad fundamenta la responsabilidad sigue debatida; no es una tesis general aceptada de que el determinismo baste por sí solo. Véase <a href="https://plato.stanford.edu/entries/hume-freewill/">SEP: Hume on Free Will</a>.

Las posturas de Hobbes y Hume no son idénticas. El ejemplo de John Locke del hombre encerrado en una habitación sin saber que la puerta está cerrada también se volvió relevante para el debate posterior sobre las posibilidades alternativas. En la primera mitad del siglo XX, G. E. Moore y A. J. Ayer propusieron análisis condicionales: decir que un agente $S$ podría haber hecho algo distinto de $A$ equivaldría, de forma simplificada, a decir que, si hubiera elegido otra acción, habría podido realizarla. No se trata de una definición única aceptada por todos.

Estos análisis recibieron objeciones: alguien puede cumplir el condicional «si hubiera elegido otra cosa, podría haberla hecho» y, aun así, ser incapaz de formar esa elección debido a una compulsión. Los ejemplos de Austin y Lehrer muestran que un condicional sencillo no siempre capta la capacidad de actuar. Además, la ausencia de obstáculos externos quizá no baste para explicar cómo las compulsiones internas afectan a la formación y al control de los deseos. Véase <a href="https://plato.stanford.edu/entries/compatibilism/">SEP: Compatibilism</a>.

### El desafío de Harry Frankfurt al Principio de Posibilidades Alternativas (PAP, 1969)

En 1969, en su artículo *«Alternate Possibilities and Moral Responsibility»*, <strong>Harry Frankfurt</strong> cuestionó el <strong>Principio de Posibilidades Alternativas (PAP: $\text{Resp}(S,A) \implies \Diamond \neg A$)</strong> mediante el caso de <strong>Black y Jones</strong>:

La siguiente es una variante esquemática para ilustrar el argumento, no una reconstrucción literal del caso original de Frankfurt. El neurochip y los signos neurológicos son supuestos de este experimento mental.

El PAP tuvo un apoyo histórico amplio, aunque nunca universal. Hasta aproximadamente mediados del siglo XX, ambos lados del debate sobre el libre albedrío y el determinismo solían darlo por sentado. Los incompatibilistas sostenían que la responsabilidad requiere alternativas reales y que el determinismo las excluye; los compatibilistas clásicos defendían que las alternativas podían entenderse en sentido condicional. Frankfurt planteó que la responsabilidad quizá subsista aunque el agente no pueda actuar de otro modo, si el caso lo demuestra (<a href="https://plato.stanford.edu/entries/alternative-possibilities/">SEP: historia y debate del PAP</a>).

* El neurocirujano <strong>Black</strong> quiere que <strong>Jones</strong> vote por el candidato $X$ e implanta en secreto un chip en su cerebro.
* <strong>Protocolo contrafáctico</strong>: Si Jones muestra el signo neurológico previo $T$ de que va a votar por $Y$, el chip se activa de inmediato y fuerza electrónicamente a Jones a votar por $X$. Si Jones muestra el signo $\neg T$ y decide por sí mismo votar por $X$, el chip permanece <strong>completamente inactivo (dormant)</strong>.
* <strong>Secuencia actual</strong>: Jones delibera por su cuenta y vota voluntariamente por $X$; ¡el chip de Black nunca se activa!

```mermaid
flowchart TD
    START["Jones delibera en la cabina de votación<br/>(El chip inactivo de Black está implantado en su cerebro)"]
    START -->|"Secuencia causal actual:<br/>Jones muestra el signo voluntario ¬T"| ACT["El chip permanece 100% inactivo (Cero interferencia)"]
    START -.->|"Secuencia contrafáctica:<br/>Si Jones hubiera mostrado el signo T hacia el candidato Y"| CF["El chip se activa de inmediato y fuerza el voto por X"]

    ACT --> VOTE_ACT["Jones vota por X por sus propias razones y tras deliberar"]
    CF -.-> VOTE_CF["Jones es forzado por el chip a votar por X"]

    VOTE_ACT --> RESP["Conclusión que Frankfurt propone: podría haber responsabilidad aunque no existan alternativas.<br/>Que el caso logre refutar el PAP sigue en debate."]
```

El caso plantea dos preguntas. <strong>¿Podría Jones haber votado por alguien distinto de $X$?</strong> Según el supuesto, si fuera a elegir $Y$, Black intervendría y lo obligaría a votar por $X$; sigue en debate si estos casos eliminan todas las alternativas relevantes. <strong>¿Es Jones moralmente responsable de votar por $X$?</strong> La respuesta propuesta por Frankfurt es que sí: el chip no intervino y Jones actuó por sus propios motivos y tras deliberar. Se discuten tanto esta intuición como el éxito del caso para excluir alternativas.

Los casos de Frankfurt dirigen la atención a cómo se produce realmente una acción, pero por sí solos no resuelven el debate sobre el determinismo ni establecen una teoría general de la responsabilidad basada únicamente en la secuencia causal efectiva.

### La defensa del dilema y sus respuestas

La <strong>defensa del dilema</strong>, asociada con Robert Kane, David Widerker y Carl Ginet, pregunta si un caso de Frankfurt puede asegurar a la vez que Jones es responsable y que carece de alternativas:

* Si el signo previo determina causalmente la elección de Jones, los incompatibilistas pueden rechazar que sea responsable; dar por supuesta su responsabilidad sería presuponer precisamente lo que está en discusión.
* Si el signo no determina la elección, parece que Jones conserva una alternativa robusta. Esta es la segunda parte del dilema y no depende de afirmar que el dispositivo no tendría tiempo de intervenir en el último instante.

Los <strong>casos de bloqueo</strong> de Mele y Robb y los <strong>casos de amortiguación</strong> de Hunt intentan cerrar las alternativas sin recurrir a un signo previo causalmente suficiente. Una objeción es que el propio bloqueo podría volver causalmente determinada la elección y reabrir la primera parte del dilema.

El <strong>caso de evasión fiscal</strong> de Derk Pereboom propone una respuesta de tipo amortiguador. Joe tiene libertad libertaria y se plantea reclamar una deducción fiscal ilegal. Una razón moral fuerte podría hacerle cambiar de opinión, pero no está determinado que aparezca y su aparición tampoco garantizaría que pagara los impuestos. El dispositivo de Black intervendría si detectara una razón moral de intensidad especificada. En la secuencia efectiva no aparece tal razón, Joe evade impuestos y el dispositivo permanece inactivo. El caso pretende mostrar que podría haber responsabilidad aunque el dispositivo hubiera impedido la alternativa; sigue discutido si realmente excluye las alternativas sin determinar causalmente su ausencia y si sustenta el juicio de responsabilidad.

El <strong>semicompatibilismo de John Martin Fischer</strong> trata de la compatibilidad de la responsabilidad moral con el determinismo, no de la compatibilidad de toda forma de libertad. Fischer distingue el <strong>control regulativo</strong> —la capacidad de actuar de otro modo— del <strong>control de guía</strong>, ejercido mediante el mecanismo del agente sensible a razones. Esta distinción dirige la atención al proceso efectivo de la acción, pero no resuelve por sí sola todas las objeciones a los casos de Frankfurt. Véase <a href="https://plato.stanford.edu/entries/alternative-possibilities/">SEP: posibilidades alternativas, dilema y respuestas</a>.


<strong>Matiz:</strong> Los casos de Frankfurt se propusieron como contraejemplos al PAP, pero sigue siendo controvertido si realmente excluyen las alternativas y si, en esas condiciones, persiste la responsabilidad. Por sí solos no demuestran que el PAP sea falso ni que la responsabilidad dependa únicamente de la secuencia causal efectiva. La <a href="https://plato.stanford.edu/entries/alternative-possibilities/">Stanford Encyclopedia of Philosophy</a> resume las objeciones y respuestas.

---

## 5. Voliciones jerárquicas, sensibilidad a razones, actitudes reactivas y neurociencia

1. <strong>La teoría jerárquica de la voluntad de Frankfurt (1971)</strong>:
   Frankfurt distingue los deseos de primer orden de las voliciones de segundo orden, mediante las cuales una persona quiere que cierto deseo sea su voluntad efectiva. Su armonía puede explicar la libertad de la voluntad dentro de este modelo, pero por sí sola no resuelve la responsabilidad moral ni la posibilidad de actuar de otro modo. La teoría sigue siendo objeto de debate.
2. <strong>La sensibilidad moderada a las razones de Fischer y Ravizza (1998)</strong>:
   En su propuesta de control de guía, el mecanismo que efectivamente opera debe mostrar un patrón regular de reconocimiento de razones y poder responder, en al menos algunos casos pertinentes, a una razón suficiente mediante otra acción. También se requiere una condición histórica de apropiación del mecanismo. Son condiciones propuestas para la responsabilidad; su alcance y suficiencia siguen discutidos ([SEP: Moral Responsibility](https://plato.stanford.edu/entries/moral-responsibility/)).
3. <strong>Las actitudes reactivas de P.F. Strawson (*«Freedom and Resentment»*, 1962)</strong>:
   Strawson analiza cómo nuestras prácticas de reproche y reconocimiento se relacionan con las actitudes reactivas propias de las relaciones interpersonales. Subraya lo arraigadas que están en la vida social, pero no demuestra sin más que abandonarlas sea psicológicamente imposible ni decide con ello si el determinismo es verdadero. Conviene distinguir esta descripción de la cuestión práctica de si sería deseable abandonarlas.
4. <strong>Dennett sobre determinismo y fatalismo</strong>:
   Dennett sostiene que el determinismo no vuelve causalmente ineficaces la deliberación y la elección: razonar, aprender y anticipar pueden formar parte de la cadena causal que modifica lo que ocurre. Es un argumento compatibilista a favor de cierta concepción de la libertad, no una prueba indiscutida de que el determinismo sea compatible con toda noción de libertad o responsabilidad ([SEP: Compatibilism](https://plato.stanford.edu/entries/compatibilism/)).
5. <strong>El experimento de Libet y el modelo de Schurger (2012)</strong>:
   En los promedios de Libet (1985)](https://www.cambridge.org/core/journals/behavioral-and-brain-sciences/article/abs/div-classtitleunconscious-cerebral-initiative-and-the-role-of-conscious-will-in-voluntary-actiondiv/D215D2A77F1140CD0D8DA6AB93DA5499), el potencial de preparación precedió unos 350 ms al momento W, que los participantes informaban subjetivamente. La tarea era un movimiento simple; ese intervalo no demuestra por sí solo que una elección concreta estuviera fijada antes de la conciencia. Un estudio fMRI de 2008 encontró información predictiva débil, apenas superior al azar, para elecciones arbitrarias entre botones izquierdo y derecho, no que cada decisión individual estuviera decidida segundos antes ([Soon et al.](https://doi.org/10.1038/nn.2112)).
   En el pequeño estudio de Maoz et al. (2019), la amplitud del RP en la condición de elegir deliberadamente una organización benéfica no se distinguió estadísticamente de cero, mientras que sí apareció en la condición arbitraria. Esto muestra una diferencia entre tareas; no prueba que el RP falte en todas las decisiones significativas ([estudio](https://elifesciences.org/articles/39787)). Schurger et al. propusieron un modelo de acumulador estocástico en el que promediar ensayos alineados con el movimiento puede producir una señal previa. Es una explicación alternativa influyente, pero no demuestra que el RP sea solo ruido ni que la intención consciente coincida siempre con el cruce del umbral ([Schurger et al.](https://pubmed.ncbi.nlm.nih.gov/22869750/)).
---

## 6. Conclusión: Justicia penal y autonomía humana

Lo que se concluye del debate sobre el libre albedrío depende de qué entendamos por libertad y responsabilidad. El argumento de la consecuencia pregunta si, siendo verdadero el determinismo, podemos actuar de otro modo; los argumentos de la suerte plantean dificultades para ciertas teorías indeterministas de la elección; y el argumento básico de Galen Strawson se dirige a la responsabilidad moral última. Son argumentos distintos y discutidos; no establecen que toda noción de libertad o responsabilidad sea imposible ([SEP: Free Will](https://plato.stanford.edu/entries/freewill/); [SEP: Skepticism About Moral Responsibility](https://plato.stanford.edu/entries/skepticism-moral-responsibility/)).

Escépticos de la responsabilidad como Derk Pereboom y Gregg Caruso sostienen que el castigo retributivo no puede justificarse solo afirmando que los infractores merecen sufrir. El modelo de salud pública y cuarentena de Caruso es una propuesta normativa alternativa que contempla la protección social, la rehabilitación y cambios en las condiciones sociales pertinentes. La analogía con la cuarentena sirve para debatir intervenciones protectoras; no equipara a las personas con agentes patógenos. El alcance y las garantías del modelo siguen en discusión ([Caruso, *Rejecting Retributivism*, cap. 6](https://www.cambridge.org/core/books/rejecting-retributivism/public-healthquarantine-model-i/0A8BD1B267B9B5A8616D21ED33418600); [SEP: responsabilidad moral](https://plato.stanford.edu/entries/moral-responsibility/)).

Los compatibilistas ofrecen distintas explicaciones de cómo podrían existir libertad y responsabilidad aunque el determinismo fuera verdadero. Las teorías de Frankfurt, Fischer y Ravizza y Strawson son propuestas diferentes y ninguna ha zanjado el debate. La deliberación puede formar parte de la cadena causal de una acción; sigue abierto si eso satisface las condiciones necesarias para la libertad o la responsabilidad. Explicar la acción humana dentro del orden físico y decidir cómo tratar a las personas y cómo debe responder la sociedad son cuestiones relacionadas, pero distintas.
