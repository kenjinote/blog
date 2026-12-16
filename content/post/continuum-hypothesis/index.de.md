---
title: "Die Kontinuumshypothese: Cantors Frage und ihre Unabhängigkeit von ZFC"
description: "Ein tiefer Einblick in die Geschichte, die mathematischen Hintergründe der von Georg Cantor aufgestellten Kontinuumshypothese (CH) sowie den Beweis ihrer Unabhängigkeit durch Gödel und Cohen."
slug: "continuum-hypothesis"
date: "2026-09-14T13:00:00+09:00"
image: "eyecatch.jpg"
categories: ["mathematics", "set-theory"]
tags: ["Kontinuumshypothese", "Cantor", "Unendlichkeit", "Mathematik"]
---

## 1. Einleitung: Die Messung der Unendlichkeit

In der Welt der Mathematik ist das Konzept der „Unendlichkeit“ seit langem Gegenstand philosophischer Debatten. Bis zum Auftreten von [Georg Cantor](https://kenji.blog/de/p/cantor/) Ende des 19. Jahrhunderts gab es jedoch keine strengen mathematischen Methoden, um die Größen von Unendlichkeiten zu vergleichen. Cantor begründete die Mengenlehre und bewies, dass es auch bei der Unendlichkeit **unterschiedliche Größen** (Mächtigkeiten, Kardinalitäten) gibt.

Betrachtet man die Menge der natürlichen Zahlen $\mathbb{N}$ und die Menge der reellen Zahlen $\mathbb{R}$, zeigte Cantors Diagonalargument, dass die Menge der reellen Zahlen „echt größer“ ist als die Menge der natürlichen Zahlen. Die Mächtigkeit der natürlichen Zahlen wird mit $\aleph_0$ (Aleph-null) und die der reellen Zahlen mit $\mathfrak{c}$ (Mächtigkeit des Kontinuums) oder $2^{\aleph_0}$ bezeichnet. Nach dem Satz von Cantor gilt $\aleph_0 < 2^{\aleph_0}$.

Hier stellte sich Cantor eine natürliche Frage: „Gibt es eine Menge mit einer Mächtigkeit, die genau in der **Mitte** zwischen der Mächtigkeit der natürlichen Zahlen und der Mächtigkeit der reellen Zahlen liegt?“
Dies ist der Ursprung der **Kontinuumshypothese** ([Continuum Hypothesis](https://kenji.blog/de/p/continuum-hypothesis/), CH), die später die Grundlagen der Mathematik erschüttern sollte.

## 2. Strenge Definition der Kontinuumshypothese (CH)

Die Kontinuumshypothese wird wie folgt formuliert:

> **Kontinuumshypothese (CH)**
> Es gibt keine Menge, deren Mächtigkeit streng zwischen der der natürlichen Zahlen $\aleph_0$ und der der reellen Zahlen $2^{\aleph_0}$ liegt.
> Das heißt, $\aleph_1 = 2^{\aleph_0}$.

Hier bezeichnet $\aleph_1$ die nächstgrößere unendliche Mächtigkeit nach $\aleph_0$. Wäre die CH wahr, so wäre die Größe der Menge der reellen Zahlen die nächstgrößere Unendlichkeit nach der Menge der natürlichen Zahlen.

### Darstellung von Formeln mit KaTeX

Mathematisch gesehen ist für jede unendliche Menge $S$ die Mächtigkeit ihrer Potenzmenge $\mathcal{P}(S)$ echt größer als die Mächtigkeit der ursprünglichen Menge (Satz von Cantor).
$$ |S| < |\mathcal{P}(S)| $$
Daher gilt für die Menge der natürlichen Zahlen $\mathbb{N}$:
$$ |\mathbb{N}| < |\mathcal{P}(\mathbb{N})| = |\mathbb{R}| $$
Die CH behauptet, dass es zwischen diesen beiden keine weitere Mächtigkeit gibt.

## 3. Hilberts erstes Problem

Auf dem Internationalen Mathematikerkongress in Paris 1900 stellte [David Hilbert](https://kenji.blog/de/p/hilbert/) 23 mathematische Probleme vor. Sein **erstes Problem** betraf die Kontinuumshypothese und den Wohlordnungssatz (in der damaligen Formulierung das Problem, die reellen Zahlen wohlzuordnen). Es ist daher ungenau, das gesamte erste Problem einfach als „Beweis der Kontinuumshypothese“ zu bezeichnen.

## 4. Axiomatisierung der Mengenlehre: ZFC

Die **ZFC-Axiome** bilden eine wichtige Formalisierung der Mengenlehre, die auf den Arbeiten von Ernst Zermelo, Adolf Fraenkel und anderen beruht. ZFC bezeichnet die Zermelo-Fraenkel-Mengenlehre mit dem Auswahlaxiom. Sie wird in der Mathematik breit verwendet; daneben gibt es weitere Grundlagenansätze.

Eine verbreitete Auflistung führt die Schemata der Aussonderung und Ersetzung getrennt auf. Die Gesamtzahl hängt davon ab, wie Axiome gruppiert werden:
1. Extensionalitätsaxiom
2. Leermengenaxiom
3. Paarmengenaxiom
4. Vereinigungsaxiom
5. Potenzmengenaxiom
6. Aussonderungsschema (definierbare Teilmengen auswählen)
7. Ersetzungsschema (das Bild einer Menge unter einer definierbaren Funktion bilden)
8. Unendlichkeitsaxiom
9. Fundierungsaxiom
10. Auswahlaxiom

## 5. [Kurt Gödel](https://kenji.blog/de/p/godel/) und das konstruktible Universum

1940 zeigte [Kurt Gödel](https://kenji.blog/de/p/godel/): **Wenn ZFC widerspruchsfrei ist, dann ist auch ZFC zusammen mit CH widerspruchsfrei.** Dies ist ein Resultat über relative Widerspruchsfreiheit und kein Beweis für die Widerspruchsfreiheit von ZFC selbst.

Gödel untersuchte das konstruktible Universum $L$. In ihm gelten die ZFC-Axiome und CH. Wenn ZFC widerspruchsfrei ist, entsteht durch das Hinzufügen von CH also kein Widerspruch. Für sich allein zeigt dieses Ergebnis nicht, dass ZFC CH nicht widerlegen kann.

```mermaid
graph TD
    ZFC["ZFC axioms"]
    L["Constructible Universe (L)"]
    CH["Continuum Hypothesis (CH)"]
    ZFC -->|"Con(ZFC) implies Con(ZFC + CH)"| CH
    L -->|"satisfies"| CH
```

## 6. Paul Cohen und Forcing

1963 verwendete Paul Cohen **Forcing**, um zu zeigen: **Wenn ZFC widerspruchsfrei ist, dann ist auch ZFC zusammen mit der Negation von CH widerspruchsfrei.**

Bei einer Forcing-Erweiterung wird ausgehend von einem Grundmodell $M$ mithilfe eines über $M$ generischen Filters $G$ ein Modell $M[G]$ konstruiert. Unter geeigneten Voraussetzungen erhält man so ein ZFC-Modell, in dem CH falsch ist. Das Kontinuum auf die Mächtigkeit $\aleph_2$ zu bringen, ist ein Beispiel für eine solche Konstruktion.

```mermaid
graph TD
    M["Ground Model (ZFC)"]
    G["Generic Filter"]
    MG["Generic Extension M[G]"]
    M -->|"forcing"| MG
    G -->|"generic over M"| MG
    MG -->|"satisfies"| NOT_CH["Not CH"]
```

## 7. Fazit: Eine „Unabhängigkeit“, die weder beweisbar noch widerlegbar ist

Zusammen zeigen die Ergebnisse von Gödel und Cohen unter der Annahme, dass ZFC widerspruchsfrei ist, dass ZFC weder CH noch dessen Negation beweist. In diesem Sinn ist CH **unabhängig** von ZFC.

Das bedeutet, dass ZFC allein die Mächtigkeit des Kontinuums nicht festlegt. Das Thema hängt mit Grundlagenfragen zusammen, die durch Gödels Unvollständigkeitssätze aufgeworfen werden; die Unabhängigkeit von CH ist aber nicht einfach mit einem direkten Beispiel dieser Sätze gleichzusetzen.

### Perspektiven der modernen Mengenlehre

Auch nachdem sich die Kontinuumshypothese als unabhängig herausstellte, dachten Mathematiker weiter darüber nach. Heute wird versucht, durch Hinzufügen neuer Axiome (wie den Axiomen großer Kardinalzahlen oder Forcing-Axiomen) zu ZFC den Wahrheitsgehalt der Kontinuumshypothese zu bestimmen.

Beispielsweise wird durch Forschungen von W. Hugh Woodin zur $\Omega$-Logik vorgeschlagen, dass bei der Annahme bestimmter starker Axiome die Annahme, die CH sei „falsch“, natürlicher erscheint. Andererseits gibt es auch Perspektiven, die argumentieren, dass es wünschenswert wäre, wenn die CH „wahr“ wäre; ein endgültiges Ergebnis steht jedoch noch aus.

## 8. Vertiefung der mathematischen Hintergründe

Um die Kontinuumshypothese besser zu verstehen, betrachten wir die Konzepte der Ordinalzahlen (Ordinal numbers) und Kardinalzahlen (Cardinal numbers) genauer.

### Ordinalzahlen und wohlgeordnete Mengen
Ordinalzahlen sind eine Abstraktion der „Anordnung“ von Mengen. Die Menge der natürlichen Zahlen $\mathbb{N}$ ist durch die übliche Größenrelation wohlgeordnet. Den Ordnungstyp dieser gesamten Anordnung nennt man $\omega$ (Omega). Nach $\omega$ folgen unendlich weiter $\omega+1, \omega+2, \dots$ und dann $\omega+\omega, \omega \times \omega, \omega^{\omega}$ usw. All diese sind abzählbar (haben dieselbe Mächtigkeit wie die natürlichen Zahlen).

Betrachtet man die Menge aller abzählbaren Ordinalzahlen, so ist diese selbst eine wohlgeordnete Menge, und ihr Ordnungstyp ist nicht mehr abzählbar. Dies nennt man die erste überabzählbare Ordinalzahl und bezeichnet sie mit $\omega_1$. Die Mächtigkeit von $\omega_1$ ist $\aleph_1$.

### Aleph-Zahlen (Aleph Numbers)
Cantor benannte die unendlichen Mächtigkeiten in aufsteigender Reihenfolge $\aleph_0, \aleph_1, \aleph_2, \dots$.
- $\aleph_0$ : Die Mächtigkeit der natürlichen Zahlen $\mathbb{N}$
- $\aleph_1$ : Die Mächtigkeit von $\omega_1$ (die Mächtigkeit der Menge aller abzählbaren Ordinalzahlen)
- $\dots$

Die CH ist die Behauptung, dass $2^{\aleph_0} = \aleph_1$. Wenn die CH falsch ist, besteht die Möglichkeit, dass die Mächtigkeit größer ist, wie z. B. $2^{\aleph_0} = \aleph_2$ oder $2^{\aleph_0} = \aleph_{\omega+1}$ (allerdings gibt es durch den Satz von König Einschränkungen, wie z. B. $2^{\aleph_0} \neq \aleph_{\omega}$).

### Wie Cohens Forcing funktioniert
Forcing ist eine extrem schwierige Technik, deren Kernidee jedoch wie folgt aussieht:
Für ein Grundmodell $M$ betrachten wir eine Menge $P$ von Bedingungen (Poset), die eine neue Teilmenge „Schritt für Schritt“ annähern. Wir finden in $P$ einen Filter $G$ aus nicht widersprüchlichen Bedingungen (einen sogenannten generischen Filter, etwas Besonderes, das nicht zu $M$ gehört), fügen $G$ zu $M$ hinzu und erstellen so ein neues Modell $M[G]$.

Cohen konstruierte ein Forcing, das eine riesige Menge (z. B. $\aleph_2$) von neuen Funktionen von den natürlichen Zahlen nach $\{0, 1\}$ (entsprechend den reellen Zahlen) hinzufügt. Das Ergebnis war, dass die Anzahl der reellen Zahlen in $M[G]$ mindestens $\aleph_2$ wurde, wodurch die CH falsch wurde.

## 9. Philosophische Implikationen

Die Unabhängigkeit von CH berührt auch die Philosophie der Mathematik, in der es unterschiedliche Positionen gibt.
- **Eine platonistische Auffassung** nimmt an, dass mathematische Objekte unabhängig von menschlicher Notation existieren und CH einen objektiven Wahrheitswert besitzt. Auch unter Platonisten besteht Uneinigkeit darüber, welche Axiome akzeptiert werden sollten.
- **Ein formalistischer Schwerpunkt** liegt auf der Untersuchung formaler Systeme und ihrer Beweise. Die relative Widerspruchsfreiheit von ZFC+CH und ZFC+¬CH ist ein Beispiel für den Vergleich von Systemen mit unterschiedlichen Axiomen. Formalismus auf die Behauptung zu reduzieren, Mathematik sei „nur ein Spiel“, greift zu kurz.

## 10. Zusammenfassung

Gödel und Cohen zeigten unter der Annahme, dass ZFC widerspruchsfrei ist, dass sowohl das Hinzufügen von CH als auch das Hinzufügen seiner Negation zu ZFC widerspruchsfrei ist. Das ist die Unabhängigkeit von CH gegenüber ZFC. Spätere Arbeiten, darunter das Forcing, eröffneten weitere Wege, Modelle der Mengenlehre und zusätzliche Axiome zu untersuchen.

Die Kontinuumshypothese bleibt ein wichtiges Beispiel für die Untersuchung unendlicher Kardinalitäten und mathematischer Grundlagen.

## Ergänzung: Weitere Überlegungen zur Unendlichkeit

Die Erforschung der Unendlichkeit in der Mathematik wird seit Cantor bis heute aktiv fortgesetzt. Nach dem Beweis der Unabhängigkeit der Kontinuumshypothese haben wir gelernt, dass wir durch die Wahl des Axiomensystems verschiedene „Universen“ beschreiben können. Die Debatte darüber, ob mathematische Objekte tatsächlich in der physischen Welt existieren oder ob sie reine Schöpfungen des menschlichen Geistes sind, hat sich in eine neue Phase entwickelt und überschneidet sich mit der Behandlung der Unendlichkeit in der Informationstheorie und der Quantenmechanik.

\n### Referenzen\n\n- David Hilbert, [Mathematical Problems](https://www.ams.org/bull/1902-08-10/S0002-9904-1902-00923-3/S0002-9904-1902-00923-3.pdf), *Bulletin of the American Mathematical Society*, 1902.\n- Kurt Gödel, [The Consistency of the Continuum Hypothesis](https://press.princeton.edu/books/paperback/9780691079271/consistency-of-the-continuum-hypothesis), Princeton University Press.\n- Paul J. Cohen, [The independence of the continuum hypothesis](https://pmc.ncbi.nlm.nih.gov/articles/PMC221287/), *Proceedings of the National Academy of Sciences*, 1963.\n