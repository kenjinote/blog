---
title: "Vielfältige Beweise des Satzes des Pythagoras: Von Geometrie und Algebra bis zu Einstein"
description: "Entdecken Sie faszinierende Beweise des Satzes des Pythagoras. Erforschen Sie die Schönheit der Mathematik von Euklid bis Einstein aus verschiedenen Perspektiven."
slug: "diverse-proofs-of-pythagorean-theorem"
date: "2026-09-20T15:15:00+09:00"
image: "eyecatch.jpg"
categories: ["mathematics"]
tags: 
  - "Geometrie"
  - "Algebra"
  - "Beweis"
  - "Geschichte"
  - "Satz des Pythagoras"
---

## Einleitung

Der Satz des Pythagoras verknüpft die Seitenlängen eines rechtwinkligen Dreiecks. [Babylonische Aufzeichnungen](https://plato.stanford.edu/archives/sum2022/entries/pythagoras/) enthalten Beispiele ganzzahliger Zahlentripel, die heute pythagoreische Tripel heißen. Wer die allgemeine Beziehung zuerst formulierte oder bewies, ist jedoch nicht bekannt. Euklids *Elemente* I.47 enthält einen der systematischen antiken Beweise, die erhalten geblieben sind.

Dieser Artikel stellt Euklids Flächenbeweis, einen Ähnlichkeitsbeweis, James Garfields Trapezbeweis und eine Rekonstruktion eines von Einsteins Erinnerungen angeregten Beweises vor. Die Zahl bekannter Beweise hängt davon ab, wie Varianten gezählt werden; „Hunderte“ ist keine abschließende genaue Gesamtzahl.

```mermaid
graph TD
  A["Rechtwinkliges Dreieck"] -->|"Hypotenusenlänge c"| B["c^2"]
  A -->|"Grundlinienlänge a"| C["a^2"]
  A -->|"Höhenlänge b"| D["b^2"]
  C -->|"Addieren"| E["a^2 + b^2"]
  D -->|"Addieren"| E
  E -->|"Entspricht"| B
```

---

## 1. Geometrischer Beweis basierend auf [Euklid](https://kenji.blog/de/p/euclid/)s "Elementen"

Der antike griechische Mathematiker [Euklid](https://kenji.blog/de/p/euclid/) lieferte in seinem Buch "Elemente" (Buch I, Proposition 47) einen visuellen und strengen Beweis, der manchmal auch als **Windmühlenbeweis** bezeichnet wird.

### Beweisidee

Zeichnen Sie drei Quadrate, die jeweils eine der Seiten des rechtwinkligen Dreiecks als Seite haben. Der Beweis nutzt die Kongruenz von Dreiecken und die Äquivalenz von Flächen, um zu zeigen, dass die Fläche des größten Quadrats (das an der Hypotenuse $c$) gleich der Summe der Flächen der beiden anderen Quadrate (an den Seiten $a$ und $b$) ist.

1. Ziehen Sie durch den Scheitelpunkt des rechten Winkels eine Parallele zu einer Seite des Quadrats auf der Hypotenuse. Dadurch wird dieses Quadrat in zwei Parallelogramme geteilt.
2. In Euklids Beweis zeigen kongruente Dreiecke, dass die Fläche des kleinen Quadrats $a^2$ gleich der Fläche des zugehörigen Parallelogramms ist.
3. Ebenso ist die Fläche des mittleren Quadrats $b^2$ gleich der Fläche des anderen Parallelogramms.
4. Als Ergebnis entspricht $a^2 + b^2$ genau der Fläche des großen Quadrats $c^2$.

Obwohl diese Methode aufgrund der vielen Hilfslinien komplex aussieht, ist sie ein zutiefst schöner Beweis, der vollständig durch reine Geometrie erbracht wird.

---

## 2. Algebraischer Beweis mit ähnlichen Dreiecken

Als Nächstes stellen wir einen Beweis vor, der das Ähnlichkeitsverhältnis von Dreiecken nutzt. Diese Methode erfordert nur minimale Berechnungen und zeichnet sich durch einen sehr eleganten logischen Aufbau aus.

### Beweisschritte

Ziehen Sie in einem rechtwinkligen Dreieck $ABC$ eine senkrechte Linie $CD$ vom rechtwinkligen Scheitelpunkt $C$ zur Hypotenuse $AB$. Dadurch wird das ursprüngliche große Dreieck in zwei kleinere rechtwinklige Dreiecke geteilt.

```mermaid
graph LR
  T1["Großes Dreieck ABC"] -->|"Ähnlich"| T2["Kleines Dreieck ACD"]
  T1 -->|"Ähnlich"| T3["Kleines Dreieck CBD"]
```

Zu diesem Zeitpunkt sind alle drei Dreiecke (das ursprüngliche Dreieck und die beiden geteilten kleineren) einander ähnlich.

- $\triangle ABC \sim \triangle ACD$
- $\triangle ABC \sim \triangle CBD$

Da das Verhältnis entsprechender Seiten in ähnlichen Dreiecken gleich ist, gelten die folgenden Beziehungen:

1. Für $\triangle ABC$ und $\triangle ACD$:
   $$ \frac{c}{b} = \frac{b}{AD} \implies b^2 = c \cdot AD $$

2. Für $\triangle ABC$ und $\triangle CBD$:
   $$ \frac{c}{a} = \frac{a}{DB} \implies a^2 = c \cdot DB $$

Addieren Sie diese beiden Gleichungen:

$$ a^2 + b^2 = c \cdot DB + c \cdot AD = c \cdot (DB + AD) $$

Da hier $DB + AD = c$ (die Gesamtlänge der Hypotenuse), gilt:

$$ a^2 + b^2 = c \cdot c = c^2 $$

Damit ist der Satz bewiesen. Dieser Ansatz demonstriert auf brillante Weise die Verschmelzung von **Algebra** und **Geometrie**.

---

## 3. Der Beweis von Präsident James A. Garfield

James A. Garfield war Politiker und wurde später der 20. Präsident der Vereinigten Staaten. 1876, während seiner Zeit als Abgeordneter, wurde ein Beweis von ihm veröffentlicht, der die Fläche eines Trapezes auf zwei Arten berechnet. Die folgende Darstellung zeigt die Anordnung und die Rechnung. Siehe die [Erläuterung der Mathematical Association of America](https://old.maa.org/press/periodicals/convergence/mathematical-treasure-james-a-garfields-proof-of-the-pythagorean-theorem).

Garfield ordnet zwei kongruente rechtwinklige Dreiecke in einem Trapez so an, dass sie ein rechtwinklig-gleichschenkliges Dreieck einschließen, dessen Katheten die Hypotenusen $c$ sind. Die parallelen Seiten des Trapezes haben die Längen $a$ und $b$, seine Höhe beträgt $a+b$.

Legen Sie zwei kongruente rechtwinklige Dreiecke (mit den Seitenlängen $a, b, c$) in einer geraden Linie auf eine Achse und verbinden Sie ihre Eckpunkte zu einem Trapez.

Die Fläche des Trapezes kann auf zwei verschiedene Arten berechnet werden.

**Methode 1: Verwendung der Trapezformel**
Die Längen der beiden parallelen Seiten sind $a$ und $b$, und die Höhe ist $a + b$.
$$ \text{Fläche} = \frac{1}{2} \cdot (a + b) \cdot (a + b) = \frac{1}{2} (a^2 + 2ab + b^2) $$

**Methode 2: Als Summe der Flächen von drei Dreiecken**
Innerhalb des Trapezes befinden sich die beiden ursprünglichen rechtwinkligen Dreiecke und ein gleichschenkliges rechtwinkliges Dreieck mit zwei Seiten der Länge $c$.
$$ \text{Fläche} = \left( \frac{1}{2} ab \right) + \left( \frac{1}{2} ab \right) + \left( \frac{1}{2} c^2 \right) = ab + \frac{1}{2} c^2 $$

Da diese beiden Flächen gleich sind, können wir eine Gleichung aufstellen:

$$ \frac{1}{2} (a^2 + 2ab + b^2) = ab + \frac{1}{2} c^2 $$

Multipliziert man beide Seiten mit 2 und multipliziert aus, erhält man:

$$ a^2 + 2ab + b^2 = 2ab + c^2 $$

Zieht man von beiden Seiten $2ab$ ab, lässt sich der **Satz des [Pythagoras](https://kenji.blog/de/p/pythagoras/)** auf brillante Weise ableiten:

$$ a^2 + b^2 = c^2 $$

Garfields Beweis, der von jemandem stammt, der sowohl Politiker als auch mathematisches Talent war, zeichnet sich durch seine Einfachheit und extreme Verständlichkeit aus.

---

## 4. Einsteins Beweis, rekonstruiert mit Ähnlichkeit und Flächenverhältnissen

### Von der Ähnlichkeit zum Flächenverhältnis

Einstein erinnerte sich in autobiografischen Aufzeichnungen, dass er im Alter von etwa zwölf Jahren mithilfe ähnlicher Dreiecke selbst einen „Beweis“ des Satzes von [Pythagoras](https://kenji.blog/de/p/pythagoras/) gefunden habe. Den Beweis selbst hinterließ er jedoch nicht schriftlich. Der folgende Text zeigt eine verbreitete Rekonstruktion mit Ähnlichkeit und Flächenverhältnissen, nicht ein gesichertes Original von Einstein. Siehe diese [Darstellung der Rekonstruktion](https://www.newyorker.com/tech/annals-of-technology/einsteins-first-proof-pythagorean-theorem).

Fällt man vom rechten Eckpunkt eines rechtwinkligen Dreiecks das Lot auf die Hypotenuse, zerfällt das Ausgangsdreieck in zwei kleinere rechtwinklige Dreiecke. Alle drei Dreiecke sind zueinander ähnlich.

Bei ähnlichen Dreiecken ist das Verhältnis zwischen der Dreiecksfläche und der Fläche des Quadrats über seiner Hypotenuse gleich. Bezeichnen wir dieses positive Verhältnis mit $f$, so sind die Flächen der Dreiecke mit Hypotenusen $c$, $a$ und $b$ gleich $fc^2$, $fa^2$ und $fb^2$.

Die Fläche des großen Dreiecks ist die Summe der Flächen der beiden kleinen Dreiecke. Daher gilt:

$$
fc^2=fa^2+fb^2
$$

Division durch $f$ ergibt:

$$
c^2=a^2+b^2
$$

Der Schluss verwendet das gemeinsame Flächenverhältnis ähnlicher Dreiecke und die Additivität der Fläche; eine Dimensionsanalyse allein wäre dafür nicht ausreichend.

---

## Fazit

Der Satz des Pythagoras lässt sich mit unterschiedlichen Ideen beweisen, etwa mit Quadratflächen, ähnlichen Dreiecken und dem Flächenvergleich eines Trapezes. Der Abschnitt zu Einstein ist eine von seinen Erinnerungen angeregte Rekonstruktion, kein erhaltenes Original seines Beweises. Die Zahl der Beweise hängt davon ab, wie Varianten gezählt werden. Der Vergleich zeigt, wie dieselbe Beziehung aus verschiedenen mathematischen Blickwinkeln sichtbar wird.
