---
title: "¿Se puede creer por buenas razones y acertar por casualidad sin 'saber'?：El problema de Gettier y la definición del conocimiento"
slug: "gettier-problem-epistemology-justified-true-belief-epistemic-luck"
date: 2026-10-14T01:00:00+09:00
image: "eyecatch.jpg"
math: true
draft: false
tags: ["Filosofía", "Epistemología", "Problema de Gettier", "Creencia verdadera justificada", "Suerte epistémica", "Filosofía contemporánea", "Epistemología de la IA"]
categories: ["Filosofía"]
description: "¿Cómo puede una creencia estar justificada y ser verdadera sin constituir conocimiento? En 1963, Edmund Gettier cuestionó en un artículo de tres páginas la suficiencia del análisis de la creencia verdadera justificada (JTB). Del seguimiento de la verdad de Nozick a las alucinaciones de la IA actual."
---

## Introducción: El artículo de tres páginas que cuestionó una definición del conocimiento

En la vida cotidiana empleamos el verbo «saber» con absoluta ligereza y certeza:
- «Sé que está lloviendo» (porque veo el agua caer en la calle);
- «Sé que la Tierra gira alrededor del Sol» (gracias a la evidencia astronómica acumulada);
- «Sé que $2 + 3 = 5$» (en virtud de las leyes de la aritmética elemental).

Sin embargo, desde el rigor filosófico: <strong>¿qué significa exactamente que un sujeto 'sepa' una proposición? ¿Cuáles son las condiciones necesarias y suficientes del conocimiento?</strong>

En el *Teeteto*, Platón examina la propuesta de que el conocimiento sea juicio verdadero acompañado de una explicación; el *Menón* trata de cómo las opiniones verdaderas pueden estabilizarse como conocimiento al quedar “atadas” por una explicación. Son antecedentes importantes, pero no equivalen a una fórmula JTB moderna aceptada durante 2.300 años. El análisis JTB se articuló en debates de mediados del siglo XX sobre las condiciones necesarias y suficientes del conocimiento; en 1963, Gettier cuestionó su suficiencia.
Un sujeto $S$ sabe que $P$ si y solo si:
1. <strong>Creencia</strong>: $S$ cree firmemente que $P$ ($B_S(P)$);
2. <strong>Verdad</strong>: $P$ es objetivamente verdadera ($P = \text{Verdadero}$);
3. <strong>Justificación</strong>: $S$ posee razones racionales y pruebas suficientes para creer que $P$ ($J_S(P)$).

```mermaid
flowchart TD
    subgraph JTB ["Definición clásica del conocimiento (JTB)"]
        direction LR
        J["Justificación (J)<br/>Evidencia racional suficiente"] --- T["Verdad (T)<br/>Realidad objetiva comprobable"]
        T --- B["Creencia (B)<br/>Convicción mental del sujeto"]
    end
    JTB ==>|Intersección de las tres| K["Conocimiento (K)<br/>S sabe que P"]
end
```

En los debates sobre la definición del conocimiento, el análisis JTB se convirtió en un tema destacado a mediados del siglo XX: una conjetura afortunada carece de justificación y una creencia falsa carece de verdad.

Pero en <strong>junio de 1963</strong>, un artículo de <strong>apenas tres páginas</strong> publicado por el filósofo estadounidense <strong>Edmund L. Gettier (1927–2021)</strong> en la revista *Analysis* cuestionó la suficiencia de este análisis: *«Is Justified True Belief Knowledge?»*. Gettier presentó contraejemplos en los que se cumplen las tres condiciones, pero que ponen en duda que el sujeto tenga conocimiento.

---

## 1. Los contraejemplos originales de Gettier

### Caso 1: Smith, Jones y las diez monedas
Smith y Jones aspiran al mismo puesto laboral. El presidente de la compañía asegura a Smith que Jones obtendrá el trabajo. Diez minutos antes, Smith había contado las diez monedas que estaban en el bolsillo de Jones. Smith infiere lógicamente:
> *(e) El hombre que obtendrá el trabajo tiene diez monedas en el bolsillo.*

Sin que Smith lo supiera, él mismo —y no Jones— obtuvo el puesto. Y sin que Smith lo supiera, él mismo llevaba <strong>exactamente diez monedas</strong> en su pantalón.
La proposición *(e)* es verdadera, creída y plenamente justificada. ¿Pero lo sabía Smith? <strong>¡No!</strong> Fue un acierto por pura coincidencia cósmica.

---

### Caso 2: El Ford y Brown en Barcelona

Smith tiene pruebas sólidas para creer $(f)$, que Jones posee un Ford: por lo que Smith recuerda, Jones siempre había tenido un Ford y acababa de ofrecerle llevarlo en uno. Sin embargo, Smith no sabe dónde está su amigo Brown. A partir de su creencia justificada en $(f)$, Smith infiere:
> <strong>$(h)$ Jones posee un Ford o Brown está en Barcelona.</strong>

La inferencia de $(f)$ a $(h)$ es válida, así que Smith está justificado al creer $(h)$. Pero Jones no es dueño del coche que conduce en ese momento: es un vehículo alquilado. Por pura coincidencia, Brown sí está en Barcelona, sin que Smith lo sepa. Así, $(h)$ es verdadera, Smith la cree y está justificado al creerla; aun así, no sabe que sea verdadera. Su verdad depende de la ubicación desconocida de Brown, no de las pruebas de Smith sobre la propiedad del coche.

---
## 2. Una interpretación influyente: la suerte epistémica (Epistemic Luck)

El caso clásico de las diez monedas suele explicarse como una combinación de <strong>mala y buena suerte</strong>:
1. <strong>Mala suerte inicial</strong>: la premisa de la que parte la justificación es falsa (Jones no es contratado);
2. <strong>Buena suerte compensatoria</strong>: un hecho imprevisto e independiente rescata la proposición y la hace verdadera (Smith tiene diez monedas).
Según este diagnóstico, la verdad de la creencia depende de una coincidencia y queda desconectada de su fundamento justificativo. Según algunos enfoques, esta suerte amenaza el conocimiento, aunque sigue debatiéndose qué tipos de suerte son incompatibles con él.

---

## 3. En busca de la cuarta condición

- <strong>Sin premisas falsas (No False Lemmas)</strong>: Prohíbe basarse en premisas erróneas. Se enfrenta al caso del <strong>reloj parado</strong> (mirar por casualidad a las 8:20 un reloj averiado hace 24 horas).
- <strong>Teoría causal de Goldman</strong>: Exige un vínculo causal adecuado entre el hecho y la creencia. El caso de <strong>Fake Barn Country</strong>, presentado por Goldman en 1976, muestra los límites de su análisis causal anterior.
- <strong>Rastreo de la verdad de Nozick (Truth-Tracking)</strong>: Demanda que la creencia sea sensible a mundos posibles contrafácticos: «si $P$ no fuera verdad, $S$ no creería que $P$».

---

### 3.4 Internalismo y externalismo

El <strong>internalismo</strong> y el <strong>externalismo</strong> son familias de posturas sobre qué factores importan para la justificación y el conocimiento, no dos doctrinas únicas. Algunas versiones internalistas exigen que las razones o pruebas pertinentes sean accesibles al sujeto mediante la reflexión o la razón. Algunas versiones externalistas permiten que cuenten factores como la fiabilidad del proceso que forma una creencia, aunque el sujeto no pueda reconocerlos plenamente mediante la reflexión.

La distinción no nació únicamente del problema de Gettier y cada familia incluye distintas versiones. [Panorama de las distinciones entre internalismo y externalismo](https://academic.oup.com/edited-volume/28233/chapter-abstract/213291819)

### 3.5 El enfoque Knowledge First de Timothy Williamson

En *Knowledge and Its Limits* (2000), Timothy Williamson propone un punto de partida explicativo alternativo: el conocimiento no se analiza como una combinación de creencia, verdad y justificación; el propio conocimiento se considera fundamental en epistemología. Además, el conocimiento es fáctico: si alguien sabe una proposición, esta debe ser verdadera. La creencia y la justificación se entienden desde ese punto de partida. Knowledge First es una alternativa influyente, no una solución universalmente aceptada al problema de Gettier. [La exposición de Williamson sobre Knowledge First](https://academic.oup.com/book/12538/chapter-abstract/162294855)

### 3.6 La propuesta anti-suerte de Duncan Pritchard

Duncan Pritchard defiende una perspectiva anti-suerte según la cual el conocimiento requiere <strong>seguridad epistémica (safety)</strong>. En términos aproximados, en situaciones posibles cercanas donde una persona forma la misma creencia de manera similar, esa creencia no resultaría fácilmente falsa. Esto difiere de la condición de <strong>sensibilidad</strong> de Nozick, que pregunta si la persona dejaría de creer $P$ en caso de que $P$ fuera falsa.

Pritchard defiende la seguridad como condición <strong>necesaria, pero no suficiente</strong> para el conocimiento. Por tanto, no la presenta como una definición completa; además, sigue en discusión qué situaciones posibles cuentan como cercanas. Es una propuesta teórica, no una definición consensuada. [Defensa de Pritchard de una postura anti-suerte modesta](https://www.cambridge.org/core/books/abs/sensitivity-principle-in-epistemology/in-defence-of-modest-antiluck-epistemology/4BADF2C07E0A6B97E41C6C64F4952466)

## 4. Epistemología de las virtudes y el dilema de la IA

- <strong>El modelo AAA de Ernest Sosa</strong>: En el modelo de Sosa, el conocimiento se representa mediante un disparo de arco: certero (Accurate), diestro (Adroit) y oportuno (Apt), donde el éxito se atribuye a la competencia y virtud del agente, no a una ráfaga de viento favorable. Es una respuesta desde la epistemología de las virtudes, no una solución universalmente aceptada. Aplicado a las creencias: Accurate significa que la creencia es verdadera; Adroit, que manifiesta una competencia cognitiva; y Apt, que es verdadera gracias a esa competencia. Sosa distingue el conocimiento animal (creencia apta) del conocimiento reflexivo, que requiere reconocer y poder defender adecuadamente esa aptitud. [ensayo de Sosa](https://media.philosophy.ox.ac.uk/assets/pdf_file/0018/909/A_VIRTUE_EPISTEMOLOGY.pdf)
- <strong>Modelos masivos de lenguaje (LLM)</strong>: La comparación con Gettier es una analogía, no un diagnóstico general de los modelos de lenguaje: una respuesta correcta por sí sola no demuestra que el sistema tenga conocimiento ni que su fundamento sea fiable.

### La explicación genealógica de Edward Craig

En *Knowledge and the State of Nature* (1990), Edward Craig pregunta qué función social podría cumplir el concepto de conocimiento, en lugar de partir de la búsqueda de condiciones necesarias y suficientes. Mediante un experimento mental sobre un estado de naturaleza hipotético, examina cómo las personas podrían depender de otras para obtener información. Según su hipótesis, el concepto de «conocimiento» ayuda a identificar y recomendar <strong>informantes fiables</strong>. Acertar por casualidad no garantiza que alguien ofrezca información fiable en otros casos. Es una explicación filosófica de una posible función del concepto, no una historia demostrada de su origen real. [Descripción del libro por OUP](https://academic.oup.com/book/2660)

## 5. El problema de Gettier en la era de la IA: ¿pueden saber los modelos de lenguaje?

Comparar las respuestas de un modelo de lenguaje con los casos de Gettier es una analogía, no una conclusión sobre si los modelos tienen creencias, justificación o conocimiento. Una respuesta correcta por sí sola no demuestra que sus fundamentos sean fiables.

Algunos experimentos muestran que las explicaciones paso a paso pueden omitir factores que influyeron en la respuesta o justificarla a posteriori; su fidelidad varía según la tarea y las condiciones ([Turpin et al., 2023](https://arxiv.org/abs/2305.04388); [Lanham et al., 2023](https://arxiv.org/abs/2307.13702)). Por eso conviene comprobar las fuentes y las pruebas, evaluar cómo cambian las respuestas al reformular la pregunta y, en usos de alto riesgo, recurrir a verificaciones independientes y supervisión humana. Estos resultados se limitan a tareas y modelos concretos y no resuelven si las máquinas pueden saber.

## Conclusión

Los contraejemplos de Gettier muestran que la creencia verdadera justificada no basta para el conocimiento. Qué condiciones adicionales requiere una explicación del conocimiento sigue siendo objeto de debate; no existe una solución universalmente aceptada.
