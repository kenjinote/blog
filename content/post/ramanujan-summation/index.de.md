---
title: "Ramanujan-Summation und die regularisierte Bedeutung von 1+2+3+…=-1/12"
description: "Die gewöhnliche Summe der positiven ganzen Zahlen divergiert, während die analytische Fortsetzung ζ(-1)=-1/12 ergibt. Dieser Artikel unterscheidet Ramanujan-Summation und Zetaregularisierung und erklärt Abels Summation, den Casimir-Effekt und die bosonische Stringtheorie."
slug: "ramanujan-summation"
date: "2026-09-14T13:20:38+09:00"
image: "eyecatch.jpg"
categories: ["mathematics", "physics"]
tags:
  - "Unendliche Reihen"
  - "Analytische Fortsetzung"
  - "Ramanujan"
  - "Zetafunktion"
  - "Quantenmechanik"
---

## 1. Einleitung: Die ungewöhnliche Idee der unendlichen Summation

Bei der gewöhnlichen Addition wachsen die Teilsummen immer weiter, wenn positive Zahlen hinzugefügt werden. Die Reihe $1+2+3+4+\dots$ divergiert daher im gewöhnlichen Sinn gegen $+\infty$.

Für manche divergenten Reihen kann jedoch eine Summationsmethode oder Regularisierung einen endlichen Wert festlegen. Eine bekannte Kurzschreibweise lautet:

$$
1+2+3+4+\dots=-\frac{1}{12}.
$$

Das bedeutet nicht, dass die gewöhnliche Summe der positiven ganzen Zahlen negativ ist. Die Schreibweise steht verkürzt für einen regularisierten Wert, etwa den Wert der analytisch fortgesetzten Zetafunktion. Auch der indische Mathematiker [Srinivasa Ramanujan](https://kenji.blog/de/p/ramanujan/) untersuchte eine Summationsmethode für divergente Reihen. Ramanujan-Summation und Zetaregularisierung haben jedoch unterschiedliche Definitionen und dürfen nicht gleichgesetzt werden.

Dieser Artikel unterscheidet gewöhnliche Summen von regularisierten Werten, führt Abels Summation und die analytische Fortsetzung der Zetafunktion ein und erklärt, wie verwandte Regularisierungsmethoden in Diskussionen über den Casimir-Effekt und die bosonische Stringtheorie vorkommen.

---

## 2. Divergente Reihen und verschiedene Summationsmethoden

### Die Grandi-Reihe

Betrachten wir zunächst die Grandi-Reihe:

$$
1-1+1-1+\dots
$$

Ihre gewöhnlichen Teilsummen wechseln zwischen $1$ und $0$ und besitzen daher keinen Grenzwert. Die Reihe divergiert im gewöhnlichen Sinn; es ist nicht zulässig, ihre Glieder einfach umzuklammern, um $0$ oder $1$ zu erhalten.

Die Abelsche Summation ist eine andere Methode. Für $0<x<1$ konvergiert die Potenzreihe. Anschließend betrachten wir den Grenzwert für $x\to1^-$:

$$
\lim_{x\to1^-}(1-x+x^2-x^3+\dots)
=\lim_{x\to1^-}\frac{1}{1+x}=\frac{1}{2}.
$$

Damit ist $1/2$ die Abelsche Summe der Grandi-Reihe, nicht ihre gewöhnliche Summe.

### Eine weitere Reihe: die alternierende Reihe

Nun betrachten wir

$$
1-2+3-4+5-\dots.
$$

Auch diese Reihe konvergiert im gewöhnlichen Sinn nicht. Für $0<x<1$ gilt für die nach Abel regularisierte Potenzreihe

$$
1-2x+3x^2-4x^3+\dots=\frac{1}{(1+x)^2}.
$$

Der Grenzwert für $x\to1^-$ ist $1/4$. Das ist die Abelsche Summe der alternierenden Reihe, nicht ihre gewöhnliche Summe.

### Hinführung zur Ramanujan-Summation

Die gewöhnlichen Teilsummen der positiven ganzen Zahlen wachsen unbegrenzt:

$$
1+2+3+4+\dots=+\infty\quad (\text{gewöhnliche Summe}).
$$

Die Argumente zur Abelschen Summe und die üblichen Rechenregeln für endliche Summen lassen sich nicht ohne Begründung auf divergente Reihen übertragen. Wenn man beispielsweise $1-2+3-4+\dots$ gliedweise von $1+2+3+\dots$ abzieht, ist damit keine endliche gewöhnliche Summe bewiesen.

Es gibt Summations- und Regularisierungsmethoden, die divergenten Reihen endliche Werte zuordnen. Der bekannte Wert $-1/12$ ist der durch analytische Fortsetzung erhaltene Wert $\zeta(-1)$ und tritt auch in anderen Regularisierungskontexten auf; er ist nicht die gewöhnliche Summe. Die jeweilige Methode und ihre Definition müssen angegeben werden ([Bietenholz, „From Ramanujan to renormalization“](https://arxiv.org/abs/2102.09371)).

---

## 3. Analytische Fortsetzung und die [Riemann](https://kenji.blog/de/p/riemann/)sche Zetafunktion

Die algebraischen Umformungen, die manchmal für divergente Reihen gezeigt werden, können wie Tricks wirken. Rechenregeln dürfen auf divergente Reihen nicht ohne Prüfung ihrer Gültigkeit angewendet werden.

Die analytische Fortsetzung bietet eine präzise Methode, eine Funktion über den Bereich hinaus zu erweitern, in dem ihre ursprüngliche Reihe konvergiert.

### Die [Riemann](https://kenji.blog/de/p/riemann/)sche Zetafunktion

Für komplexe Zahlen $s$ mit $\operatorname{Re}(s)>1$ ist die Riemannsche Zetafunktion durch die konvergente Reihe definiert:

$$
\zeta(s)=\sum_{n=1}^{\infty}\frac{1}{n^s}
=1^{-s}+2^{-s}+3^{-s}+4^{-s}+\dots.
$$

Für $s=2$ erhält man das Basler Problem mit $\zeta(2)=\pi^2/6$.

### Erweiterung durch analytische Fortsetzung

Bei $s=-1$ konvergiert die ursprüngliche Reihe $\sum_{n=1}^{\infty}n^{-s}$ nicht. Die analytisch fortgesetzte Zetafunktion besitzt dort jedoch einen Wert:

$$
\zeta(-1)=-\frac{B_2}{2}=-\frac{1}{12},
$$

wobei $B_2=1/6$ die zweite Bernoulli-Zahl ist. Somit ist $-1/12$ der durch analytische Fortsetzung erhaltene Wert, also der zetaregularisierte Wert. Die Schreibweise $1+2+3+\dots=-1/12$ lässt diese Regularisierung aus; sie besagt nicht, dass die gewöhnliche Summe negativ ist. Auch der Zusammenhang mit Ramanujan-Summation hängt von der genau verwendeten Summationsmethode ab ([Bietenholz, „Ramanujan summation and the Casimir effect“](https://arxiv.org/abs/2201.00076)).

---

## 4. Anwendungen in der Physik: Casimir-Effekt und bosonische Stringtheorie

Der Wert $-1/12$ kommt auch bei der Regularisierung divergenter Modensummen in der Physik vor. Allein erklärt er jedoch keine experimentell gemessene Kraft.

### Der Casimir-Effekt

Die zulässigen Frequenzen eines Quantenfeldes hängen von seinen Randbedingungen ab. Beim Casimir-Effekt verändert die Anordnung leitender Platten die Moden des elektromagnetischen Feldes und erzeugt dadurch eine Kraft zwischen den Platten.

Die Nullpunktsenergie $\frac{1}{2}\sum\hbar\omega$ divergiert für jede Anordnung. Zur Berechnung der physikalischen Kraft vergleicht man die Konfiguration mit einer Referenz, in der die Platten unendlich weit voneinander entfernt sind, und regularisiert die Differenz bei Bedarf. Für ideale parallele leitende Platten lauten die Energie pro Fläche und der Druck:

$$
\frac{E}{A}=-\frac{\pi^2\hbar c}{720a^3},\qquad
P=-\frac{\pi^2\hbar c}{240a^4}.
$$

Die Rechnung umfasst das vollständige Modenspektrum. Sie entsteht nicht dadurch, dass man einfach $1+2+3+\dots$ durch $-1/12$ ersetzt ([Casimir, 1948](https://web.mit.edu/kardar/www/research/seminars/Casimir/Casimir1948.pdf), [Bietenholz, 2022](https://arxiv.org/abs/2201.00076)).

Die Zetaregularisierung ist eine der Methoden, mit denen solche Modensummen behandelt werden. Regularisierung ist ein Rechenverfahren; sie macht aus einer divergenten gewöhnlichen Summe keine konvergente Reihe.

### Bosonische Stringtheorie

Die bosonische Stringtheorie ist eine eigenständige Stringtheorie und keine frühe Version der Superstringtheorie. Bei der üblichen Lichtkegel-Quantisierung eines bosonischen Strings in flacher Raumzeit gibt es $D-2$ physikalische transversale Moden. Die Zetaregularisierung ihrer Nullpunktsenergie ergibt den offenen String-Intercept $a$:

$$
a=-\frac{D-2}{2}\sum_{n=1}^{\infty}n
\;\overset{\zeta\text{-Regularisierung}}{=}\;
\frac{D-2}{24}.
$$

Damit das Standardspektrum des offenen Strings die Lorentz-Symmetrie bewahrt, muss $a=1$ gelten. Daraus folgt die kritische Dimension $D=26$. Dieses Ergebnis entsteht durch die Regularisierung der Oszillator-Nullpunktsenergie und eine Konsistenzbedingung der Quantentheorie; es bedeutet nicht, dass die gewöhnliche Summe $-1/12$ ist.

Die kritische Dimension der Superstringtheorie ist $10$ und folgt aus Konsistenzbedingungen einer Theorie mit Fermionen. Sie ergibt sich nicht durch direkte Anwendung der obigen Rechnung für den bosonischen String ([Krishnan, „An Invitation to String Theory“](https://arxiv.org/abs/hep-th/0603102)).

---

## 5. Zusammenfassung

Die Kurzschreibweise $1+2+3+4+\dots=-1/12$ kann irreführen, wenn man die gewöhnliche Summe nicht von einem regularisierten Wert unterscheidet. Die gewöhnlichen Teilsummen divergieren gegen $+\infty$; $-1/12$ ist ein Wert, der zu einer ausdrücklich angegebenen Regularisierungs- oder Summationsmethode gehört, etwa zur analytischen Fortsetzung der Zetafunktion.

Analytische Fortsetzung und Regularisierung sind mathematische Werkzeuge, um Funktionen zu erweitern oder divergente Modensummen zu behandeln. Bei ihrer Anwendung muss angegeben werden, wie sie definiert sind und welche Bedingungen in der physikalischen Rechnung gelten.

Ramanujan-Summation ist ein Beispiel für die feinen Unterschiede zwischen Summationsmethoden und für mathematische Werkzeuge, die in der Physik verwendet werden.

```mermaid
graph LR
    A1["Gewöhnliche Summe divergiert"] -->|"Summationsmethode angeben"| A2["Regularisierter Wert (Methode genannt)"]
    A3["Riemannsche Zetafunktion"] -->|"Analytische Fortsetzung"| A2
    A2 -->|"Zetaregularisierung"| B1["Casimir-Effekt-Berechnung"]
    A2 -->|"Zetaregularisierung und Konsistenzbedingung"| B2["Bosonischer String (D=26)"]
    B1 --> C["Differenz zwischen Konfigurationen"]
```
