---
title: 'Was ist das Geburtstagsparadoxon? Warum die Wahrscheinlichkeit, dass 2 unter 23 Personen am selben Tag Geburtstag haben, 50% übersteigt'
slug: "バースデイParadoxonとは"
date: 2024-04-02T01:20:50+09:00
tags: ["Mathematik", "Paradoxon"]
draft: false
math: true
image: "img.webp"
categories: ["math-cryptography-quantum"]
description: 'Wenn 23 Personen zusammenkommen, liegt die Wahrscheinlichkeit, dass zwei am selben Tag Geburtstag haben, bei über 50 %!? Wir erklären das intuitive und rätselhafte Phänomen des „Geburtstagsparadoxons“ leicht verständlich mit mathematischen Gründen und Formeln. Erleben Sie die Wunder der Wahrscheinlichkeit.'
---

## Kennen Sie das Geburtstagsparadoxon?

Ich werde Ihnen eine etwas seltsame Geschichte erzählen.
Wie viele Personen müssen Ihrer Meinung nach zusammenkommen, damit "die Wahrscheinlichkeit, dass Personen am selben Tag Geburtstag haben", hoch ist?

Ein Jahr hat zum Beispiel 365 Tage. Wenn man Ihnen also sagt: "Wenn 23 Personen zusammenkommen, liegt die Wahrscheinlichkeit, dass jemand denselben Geburtstag hat, bei über 50 %"... dann scheint das irgendwie gegen die Intuition zu verstoßen.

Aber es sind **tatsächlich über 50 %.** 


Die ausführliche Herleitung finden Sie hier: [Geburtstagsparadoxon: ausführliche Erklärung](/de/p/birthday-paradox/)
---

## Warum passiert das?

Dieses Phänomen wird als "[Geburtstagsparadoxon](/de/p/birthday-paradox/)" bezeichnet.
Der Name lautet "Paradoxon", aber es gibt einen fundierten mathematischen Grund.

Wenn die Anzahl der Personen "n" ist, wird **die Wahrscheinlichkeit, dass niemand denselben Geburtstag hat** , durch die folgende Formel berechnet:

Die Rechnung setzt unabhängige Geburtstage voraus, die gleichmäßig auf 365 Tage verteilt sind; der Schalttag wird ignoriert. Tatsächliche Geburten verteilen sich nicht vollkommen gleichmäßig auf die Kalendertage.

1 ≤ n ≤ 365:

```text
P(niemand hat am selben Tag Geburtstag) = 365/365 × 364/365 × 363/365 × ... × (365 - n + 1)/365
```

Für n > 365 beträgt die Wahrscheinlichkeit einer Übereinstimmung 1.

Indem man dies von 1 abzieht, erhält man "die Wahrscheinlichkeit, denselben Geburtstag wie jemand anderes zu haben".

---

## Wenn wir uns die Ergebnisse ansehen...

| Anzahl der Personen | Wahrscheinlichkeit, denselben Geburtstag zu haben |
| ------------------- | ------------------------------------------------- |
| 10 Personen         | Etwa 11,7%                                        |
| 20 Personen         | Etwa 41,1%                                        |
| 23 Personen         | **Etwa 50,7% (Hierauf achten!)** |
| 30 Personen         | Etwa 70,6%                                        |
| 70 Personen         | **Erstaunliche 99,9%!** |

Das heißt, bei nur **23 Personen** besteht eine Wahrscheinlichkeit von mehr als der Hälfte, dass jemand denselben Geburtstag hat.
Dies lässt sich durchaus auch auf Schulklassen oder Besprechungen am Arbeitsplatz übertragen.

---

Gesucht ist eine Übereinstimmung zwischen irgendeinem Paar in der Gruppe, nicht mit einer vorher festgelegten Person. Bei 23 Personen gibt es 253 mögliche Paare. Bei mehr als 365 Personen ist eine Übereinstimmung nach dem Schubfachprinzip sicher.

## Zusammenfassung: Die Diskrepanz zwischen Intuition und Mathematik ist faszinierend

Das "[Geburtstagsparadoxon](/de/p/birthday-paradox/)" ist ein interessantes Beispiel dafür, wie unsere Intuition und die tatsächliche mathematische Wahrscheinlichkeit voneinander abweichen.
Solche Dinge zu wissen, kann eine nette Unterhaltung oder ein Quiz auflockern!

---

## Referenz-Links

- [Columbia University: The birthday problem (uniform 365-day model and 23-person calculation)](https://www.cs.columbia.edu/~gtchuang/discrete/lectures/Lecture17.pdf)
- [Wolfram MathWorld: Birthday Problem (general formula and assumptions)](https://mathworld.wolfram.com/BirthdayProblem.html)
