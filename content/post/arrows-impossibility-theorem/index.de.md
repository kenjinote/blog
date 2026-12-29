---
title: "Arrows Unmöglichkeitssatz: Warum es mathematisch keine perfekte Demokratie (Wahl) gibt"
date: "2026-09-24T19:44:38+09:00"
image: "eyecatch.jpg"
description: "Kann es ein Wahlsystem geben, das für alle fair ist? Anhand von Kenneth Arrows Unmöglichkeitssatz erklären wir die mathematischen Grenzen demokratischer Entscheidungsregeln und zeigen, wie sich die Bedingungen mit Beispielen und Formeln verstehen lassen."
categories: ["mathematics", "economics"]
tags:
  - "Entscheidungstheorie"
  - "Arrows Unmöglichkeitssatz"
  - "Wahlen"
  - "Mathematik"
slug: "arrows-impossibility-theorem"
---

# Einleitung: Kann es eine „perfekte Wahl“ geben?

Wenn eine Gesellschaft eine Entscheidung treffen muss, nutzt sie häufig Wahlen oder Mehrheitsentscheidungen. Spiegeln Mehrheitsentscheidungen den Willen der Bevölkerung immer zuverlässig wider? Könnte eine andere Regel ein Wahlsystem schaffen, mit dem alle zufrieden sind?

Die mathematische Antwort auf diese Frage lautet: **Nein.**

1951 bewies der Ökonom Kenneth Arrow mathematisch, dass es keine Entscheidungsregel gibt, die bestimmte vernünftige Bedingungen gleichzeitig erfüllt. Das ist als **[Arrows Unmöglichkeitssatz](https://kenji.blog/de/p/arrows-impossibility-theorem/)** bekannt. Für seine Beiträge zur Theorie der sozialen Wahl, zu denen diese Arbeit zählt, erhielt Arrow 1972 den Nobelpreis für Wirtschaftswissenschaften.

Dieser Artikel erklärt den Satz anhand konkreter Beispiele, mathematischer Formeln und Diagramme.

## 1. Was besagt [Arrows Unmöglichkeitssatz](https://kenji.blog/de/p/arrows-impossibility-theorem/)?

Kurz gesagt: Bei mindestens drei Alternativen muss jede soziale Wohlfahrtsfunktion, die die Rangfolgen aller Personen zusammenfasst und den uneingeschränkten Definitionsbereich, das Pareto-Prinzip sowie die Unabhängigkeit von irrelevanten Alternativen erfüllt, diktatorisch sein.

Mit einem „fairen Wahlsystem“ sind hier Bedingungen gemeint, die wir intuitiv für angemessen halten. Arrow formulierte grundlegende Anforderungen an eine Regel, die individuelle Präferenzen zu einer gesellschaftlichen Rangfolge zusammenfasst, und bewies, dass sie nicht alle zugleich erfüllt werden können, ohne dass die Regel diktatorisch ist.

### Voraussetzungen des Satzes

Wir betrachten folgende Situation:

- Eine Menge von Alternativen $X = \{A, B, C, \dots\}$ mit mindestens drei Alternativen.
- Eine Menge von Wählern $V = \{1, 2, \dots, n\}$ mit mindestens zwei Wählern.
- Jede Person hat eine eigene Präferenzordnung (Rangfolge) der Alternativen.
- Eine **soziale Wohlfahrtsfunktion** $F$ nimmt die Präferenzordnungen aller Personen als Eingabe und gibt eine gesellschaftliche Präferenzordnung aus; sie ist also die Aggregationsregel.

## 2. Vier Bedingungen an ein „faires Wahlsystem“

Arrow betrachtete vier zentrale Bedingungen, die eine ideale soziale Wohlfahrtsfunktion $F$ erfüllen sollte. Sie klingen zunächst wie naheliegende Anforderungen an eine demokratische Entscheidungsregel.

### Bedingung 1: Uneingeschränkter Definitionsbereich

Die Regel muss jede mögliche Kombination individueller Präferenzordnungen verarbeiten können. Sowohl $A > B > C$ als auch $C > A > B$ muss als Eingabe zulässig sein und zu einer gesellschaftlichen Rangfolge führen.

### Bedingung 2: Pareto-Prinzip (Einstimmigkeit)

Wenn alle Personen Alternative A gegenüber Alternative B vorziehen ($A > B$), muss auch die gesellschaftliche Rangfolge $A > B$ ergeben.

### Bedingung 3: Unabhängigkeit von irrelevanten Alternativen (IIA)

Die gesellschaftliche Rangfolge zwischen A und B darf nur davon abhängen, wie jede einzelne Person A und B zueinander einordnet. Wenn sich die individuellen Rangfolgen zwischen zwei Situationen bei A und B nicht ändern, darf eine dritte Alternative C die gesellschaftliche Rangfolge zwischen A und B nicht verändern.

### Bedingung 4: Nicht-Diktatur

Es darf keine einzelne Person geben, deren strikte Präferenz unabhängig von den Präferenzen aller anderen stets die gesellschaftliche Präferenz bestimmt.

---

Arrows Satz beweist: **Eine soziale Wohlfahrtsfunktion kann diese vier Bedingungen nicht gleichzeitig erfüllen.** Werden die ersten drei Bedingungen verlangt, muss die Regel diktatorisch sein und verletzt damit die vierte.

```mermaid
graph TD
    subgraph "Bedingungen an ein faires Wahlsystem"
        C1["Uneingeschränkter Definitionsbereich"]
        C2["Pareto-Prinzip"]
        C3["Unabhängigkeit von irrelevanten Alternativen (IIA)"]
        C4["Nicht-Diktatur"]
    end
    C1 -->|"gleichzeitig erfüllbar?"| X{{"Alle zugleich zu erfüllen ist unmöglich"}}
    C2 -->|"gleichzeitig erfüllbar?"| X
    C3 -->|"gleichzeitig erfüllbar?"| X
    C4 -->|"gleichzeitig erfüllbar?"| X
```

## 3. Beispiele: Warum geraten die Bedingungen in Konflikt?

Das Condorcet-Paradoxon zeigt, dass Mehrheitsentscheidungen einen Kreis bilden können. Ein Beispiel mit der Borda-Zählung veranschaulicht, warum diese Regel die IIA-Bedingung verletzt.

### Condorcet-Paradoxon: eine Falle der Mehrheitsentscheidung

Drei Wähler entscheiden über drei Alternativen (A, B und C). Ihre Präferenzen lauten:

- Wähler X: **A > B > C**
- Wähler Y: **B > C > A**
- Wähler Z: **C > A > B**

Wir vergleichen die Alternativen jeweils paarweise:

1. **A gegen B:** X und Z bevorzugen A, Y bevorzugt B. A gewinnt mit 2 zu 1 ($A > B$).
2. **B gegen C:** X und Y bevorzugen B, Z bevorzugt C. B gewinnt mit 2 zu 1 ($B > C$).
3. **C gegen A:** Y und Z bevorzugen C, X bevorzugt A. C gewinnt mit 2 zu 1 ($C > A$).

Damit gilt gesellschaftlich **$A > B > C > A$**. Die paarweisen Mehrheitsentscheidungen bilden einen Kreis, sodass keine transitive Rangfolge entsteht. Das nennt man das **Condorcet-Paradoxon**.

```mermaid
graph LR
    A(("A")) -->|"gewinnt in der Mehrheit"| B(("B"))
    B -->|"gewinnt in der Mehrheit"| C(("C"))
    C -->|"gewinnt in der Mehrheit"| A
```

### Borda-Zählung und die Verletzung der IIA-Bedingung

Betrachten wir eine Punktewertung: Bei drei Alternativen erhält der erste Platz 3 Punkte, der zweite 2 Punkte und der dritte 1 Punkt.

Fünf Wähler haben folgende Präferenzen:

- 3 Personen: **A > B > C** (A: 3 Punkte, B: 2, C: 1)
- 2 Personen: **B > C > A** (B: 3 Punkte, C: 2, A: 1)

Die Gesamtpunktzahlen sind:

- A: $(3 \times 3) + (1 \times 2) = 11$ Punkte
- B: $(2 \times 3) + (3 \times 2) = 12$ Punkte
- C: $(1 \times 3) + (2 \times 2) = 7$ Punkte

Damit lautet die Rangfolge **$B > A > C$**; B gewinnt.

Nehmen wir nun an, C scheidet aus. Die Rangfolge jeder Person zwischen A und B bleibt unverändert. Nach der IIA-Bedingung müsste daher auch die gesellschaftliche Rangfolge zwischen A und B gleich bleiben.

Mit nur A und B vergeben wir 2 Punkte für den ersten und 1 Punkt für den zweiten Platz:

- 3 Personen: **A > B**
- 2 Personen: **B > A**
- A: $(2 \times 3) + (1 \times 2) = 8$ Punkte
- B: $(1 \times 3) + (2 \times 2) = 7$ Punkte

Jetzt lautet die Rangfolge **$A > B$**. Obwohl die individuellen Rangfolgen zwischen A und B gleich blieben, kehrte sich das gesellschaftliche Ergebnis um. Die Borda-Zählung erfüllt IIA daher nicht.

## 4. Mathematische und logische Formulierung

Sei $V = \{1, 2, \dots, n\}$ die Menge der Wähler und $X$ die Menge der Alternativen mit $|X| \ge 3$. Die Präferenz von Person $i$ sei $\succeq_i$. Ein Präferenzprofil ist $P = (\succeq_1, \succeq_2, \dots, \succeq_n)$. Die soziale Wohlfahrtsfunktion $F$ ordnet dem Profil eine gesellschaftliche Präferenz $\succeq = F(P)$ zu.

Die Bedingungen lassen sich so formulieren:

1. **Uneingeschränkter Definitionsbereich (U):** $F$ ist für jedes mögliche Profil $P$ definiert; jede individuelle Präferenz $\succeq_i$ ist eine vollständige und transitive Relation auf $X$.

2. **Pareto-Prinzip (P):** Wenn jede Person $i \in V$ strikt $x$ gegenüber $y$ bevorzugt, muss die Gesellschaft ebenfalls strikt $x$ gegenüber $y$ bevorzugen:
   $$ \forall x, y \in X,\ (\forall i \in V,\ x \succ_i y) \implies x \succ y $$

3. **Unabhängigkeit von irrelevanten Alternativen (I):** Für zwei Profile $P$ und $P'$ muss die gesellschaftliche Rangfolge zwischen $x$ und $y$ gleich bleiben, wenn alle individuellen Rangfolgen zwischen $x$ und $y$ gleich sind. Dabei wird auch Gleichgültigkeit berücksichtigt:
   $$ \forall x, y \in X,\ (\forall i \in V,\ (x \succeq_i y \iff x \succeq'_i y) \land (y \succeq_i x \iff y \succeq'_i x)) \implies ((x \succeq y \iff x \succeq' y) \land (y \succeq x \iff y \succeq' x)) $$

4. **Nicht-Diktatur (D):** Es gibt keine Person $d \in V$, deren strikte Präferenz für jedes Profil und jedes Paar $x,y$ stets die strikte gesellschaftliche Präferenz bestimmt:
   $$ \neg \exists d \in V\ \text{sodass}\ \forall P,\forall x,y \in X,\ (x \succ_d y \implies x \succ y) $$

**Aussage des Satzes:** Wenn $|X| \ge 3$ und $|V| \ge 2$, muss jede soziale Wohlfahrtsfunktion, die (U), (P) und (I) erfüllt, diktatorisch sein. Es gibt also keine Funktion $F$, die zugleich (U), (P), (I) und (D) erfüllt.

```mermaid
graph TD
    U["U: Uneingeschränkter Definitionsbereich"] --> AND(("UND"))
    P["P: Pareto-Prinzip"] --> AND
    I["I: IIA"] --> AND
    AND --> D["Diktatur folgt"]
    ND["D: Nicht-Diktatur"] --> C{{"Widerspruch"}}
    D -.->|"verletzt"| ND
```

## 5. Schlussfolgerung: Funktioniert Demokratie nicht?

„Wenn es kein perfektes Wahlsystem gibt, ist Demokratie dann voller Fehler und bedeutungslos?“ Der Satz besagt nicht, dass Demokratie gescheitert ist. Er zeigt, dass Regeln Zielkonflikte enthalten und dass wir abwägen müssen, welche Eigenschaften uns wichtig sind.

In der Praxis werden manche Voraussetzungen eingeschränkt oder andere Informationen als bloße Rangfolgen verwendet:

1. **Den uneingeschränkten Definitionsbereich einschränken:** Unter bestimmten Annahmen über Präferenzen, etwa bei eingipfligen Präferenzen auf einer eindimensionalen Skala, kann die Mehrheitsregel einen Condorcet-Sieger liefern. Das ist eine eingeschränkte Situation und keine allgemeine Lösung für alle Präferenzprofile.

2. **IIA lockern:** Borda-Zählung und Stichwahlverfahren erfüllen IIA nicht, werden aber als praktische Wahlregeln eingesetzt. Dabei können strategisches Wählen und andere Nachteile auftreten.

3. **Neben der Rangfolge auch Intensitäten erfassen:** Arrows Satz betrachtet nur die Reihenfolge der Präferenzen. Bewertungswahl (Range Voting) und Zustimmungswahl (Approval Voting) erfassen zusätzlich Bewertungen oder Zustimmung; solche Verfahren werden ebenfalls untersucht.

## Schluss

[Arrows Unmöglichkeitssatz](https://kenji.blog/de/p/arrows-impossibility-theorem/) zeigt mathematisch, dass es keine Regel gibt, die alle genannten Anforderungen zugleich erfüllt. Das bedeutet nicht, dass Demokratie wertlos ist.

Vielmehr sollten wir die Schwächen der jeweiligen Regel verstehen, für den konkreten Zweck eine passende Regel wählen und ihre Folgen offen diskutieren.

Gerade weil es kein perfektes System gibt, müssen wir weiter nachdenken, diskutieren und unsere gesellschaftlichen Verfahren verbessern.
