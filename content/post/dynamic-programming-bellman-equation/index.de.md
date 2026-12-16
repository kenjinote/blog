---
title: "Dynamische Programmierung und die Bellman-Gleichung"
slug: dynamic-programming-bellman-equation
description: "Einführung in Teilprobleme, die Rekurrenz des 0-1-Rucksackproblems und Bellman-Gleichungen. Kapazitäts- und Übergangsbedingungen werden explizit gemacht; Wertiteration und Q-Lernen werden unterschieden."
categories: ["computer-science", "algorithms"]
tags: ["tech", "algorithm", "dynamic-programming", "math", "computer-science"]
image: "eyecatch.jpg"
date: "2026-09-27T14:05:08+09:00"
---

## Die Idee der dynamischen Programmierung

Dynamische Programmierung (DP) beschreibt ein Problem über Zustände und Teilprobleme, speichert berechnete Werte und verwendet sie erneut. Das kann schneller als Brute Force sein, ist aber nicht automatisch für jedes Problem effizient. Die Laufzeit hängt von der Zustandszahl, den Übergängen je Zustand und den Größen der Eingabewerte ab.

Optimale Teilstruktur und überlappende Teilprobleme sind typische Hinweise, dass DP nützlich sein kann. Sie sind eher Diagnosemerkmale als eine zwingende Checkliste für jede DP-Formulierung. Naive Fibonacci-Rekursion braucht exponentielle Zeit; Memoisierung oder Iteration benötigt $O(n)$.

## Geschichte und Name

Richard Bellman untersuchte mehrstufige Entscheidungsprobleme und entwickelte dynamische Programmierung Anfang der 1950er Jahre. In seiner späteren Autobiografie erinnerte er sich, dass er den Namen „dynamic programming“ in einem mathematisch skeptischen Umfeld wählte. Das ist eine Anekdote aus seiner Rückschau, nicht die unabhängig bestätigte Gewissheit jedes Details. „Programming“ meint hier Planung und Optimierung, nicht Programmieren von Code.

## Memoisierung und Tabellierung

Top-down-Memoisierung beginnt beim gesuchten Zustand, löst rekursiv dessen Abhängigkeiten und speichert jedes Ergebnis. Dadurch können unerreichbare Zustände entfallen; Rekursionstiefe und Cachegröße bleiben aber wichtig.

Bottom-up-Tabellierung füllt die Tabelle in einer Reihenfolge, in der Abhängigkeiten bereits berechnet sind. Das vermeidet rekursive Aufrufe und macht die nötigen Zustände sichtbar. Speicher lässt sich manchmal reduzieren, wenn jeder Schritt nur wenige frühere Werte benötigt. Für die Rekonstruktion eines Pfads oder einer Auswahl muss die Tabelle jedoch oft erhalten bleiben.

## Beispiel: 0-1-Rucksackproblem

Gegeben sind Gegenstände mit Gewicht $w_i$ und Wert $v_i$. Der Gesamtwert soll bei Kapazität $W$ maximiert werden; jeder Gegenstand darf höchstens einmal gewählt werden. Für ganzzahlige Kapazitäten sei $D_i(c)$ der beste Wert aus den ersten $i$ Gegenständen bei Kapazität höchstens $c$. Der Basisfall lautet $D_0(c)=0$.

Passt Gegenstand $i$ nicht hinein, kann er nicht gewählt werden. Andernfalls vergleichen wir Weglassen und Einpacken:

$$
D_i(c)=\begin{cases}
D_{i-1}(c), & c<w_i,\\
\max\{D_{i-1}(c),\ v_i+D_{i-1}(c-w_i)\}, & c\ge w_i.
\end{cases}
$$

Die Bedingung verhindert negative Kapazitäten und die erneute Verwendung eines Gegenstands. Die vollständige Tabelle benötigt $O(nW)$ Zeit und Speicher. Weil die Laufzeit vom Zahlenwert $W$ und nicht nur seiner Bitlänge abhängt, ist dies pseudopolynomielle Zeit.

## Bellman-Gleichungen

Eine Bellman-Gleichung zerlegt den optimalen Wert in sofortige Belohnung und den optimalen Wert des Folgezustands. Für ein rabattiertes unendliches Problem mit deterministischem Übergang $f(s,a)$ gilt unter passenden Beschränktheitsannahmen zum Beispiel:

$$
V^*(s)=\max_{a\in A(s)}\{r(s,a)+\gamma V^*(f(s,a))\},\qquad 0\le\gamma<1.
$$

$A(s)$ bezeichnet mögliche Aktionen, $r$ die unmittelbare Belohnung und $\gamma$ den Diskontfaktor. Probleme mit endlichem Horizont und Endzuständen brauchen außerdem explizite Randwerte und oft einen Zeitindex.

Bei stochastischen Übergängen eines Markov-Entscheidungsprozesses (MDP) wird über Folgezustände gemittelt:

$$
V^*(s)=\max_{a\in A(s)}\sum_{s'}P(s'\mid s,a)\bigl[r(s,a,s')+\gamma V^*(s')\bigr].
$$

Die Bellman-Erwartungsgleichung für eine feste Strategie $\pi$ bildet statt des Maximums den Erwartungswert über Aktionen gemäß $\pi(a\mid s)$. Beide Gleichungen beantworten unterschiedliche Fragen.

## Wertiteration und Q-Lernen

Für ein endliches rabattiertes MDP mit bekanntem Modell wendet die Wertiteration wiederholt den Bellman-Optimalitätsoperator an. Q-Lernen ist modellfreies Lernen: Es aktualisiert Aktionswerte anhand beobachteter Übergänge $(s,a,r,s')$, ohne das Übergangsmodell explizit zu kennen. Eine übliche Aktualisierung lautet:

$$
Q(s,a)\leftarrow Q(s,a)+\alpha\bigl[r+\gamma\max_{a'}Q(s',a')-Q(s,a)\bigr].
$$

Beide Verfahren hängen mit Bellman-Optimalität zusammen, sind aber nicht derselbe Rechenschritt. Für Konvergenz sind etwa ausreichende Exploration und passende Lernraten wichtig; große Anwendungen benötigen oft Funktionsapproximation.

## Fazit

DP definiert Zustände, Randfälle und Übergänge und verwendet benötigte Teilprobleme erneut. Bellman-Gleichungen formulieren mehrstufige Entscheidungen rekursiv über eine Wertfunktion. Zur Gleichung gehören Annahmen über Aktionen, Übergänge, Zeithorizont, Belohnungen und Diskontierung.

## References

- [https://pubsonline.informs.org/doi/10.1287/opre.50.1.48.17791](https://pubsonline.informs.org/doi/10.1287/opre.50.1.48.17791)
- [https://www.cs.umd.edu/class/spring2025/cmsc451-0101/Lects/cmsc451-spring25-lects.pdf](https://www.cs.umd.edu/class/spring2025/cmsc451-0101/Lects/cmsc451-spring25-lects.pdf)
- [https://ocw.mit.edu/courses/6-231-dynamic-programming-and-stochastic-control-fall-2015/pages/lecture-notes/](https://ocw.mit.edu/courses/6-231-dynamic-programming-and-stochastic-control-fall-2015/pages/lecture-notes/)
