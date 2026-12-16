---
title: "Gerd Faltings und die Mordell-Vermutung"
description: "Ein Überblick über Faltings’ Laufbahn, seinen Beweis der Mordell-Vermutung und seine Beiträge zur arithmetischen Geometrie und p-adischen Hodge-Theorie."
slug: "faltings"
date: "2026-09-20T20:40:00+09:00"
image: "eyecatch-v2.png"
categories: ["mathematics", "biography"]
tags:
  - "Gerd Faltings"
  - "Zahlentheorie"
  - "Mordell-Vermutung"
  - "Fields-Medaille"
  - "Algebraische Geometrie"
  - "p-adische Hodge-Theorie"
---

## 1. Einleitung

Gerd Faltings zählt zu den führenden Mathematikern der arithmetischen Geometrie. Sein Beweis der Mordell-Vermutung aus dem Jahr 1983 ist heute als Satz von Faltings bekannt. Dieser Artikel skizziert seinen Werdegang, die Grundideen des Beweises und seine Beiträge zur Arakelov-Geometrie und p-adischen Hodge-Theorie.

## 2. Frühes Leben und Karriere

Faltings wurde 1954 in Gelsenkirchen geboren. Ab 1972 studierte er Mathematik an der Universität Münster. Nach einer Unterbrechung durch den Wehrdienst promovierte er 1978 bei Hans-Joachim Nastold in kommutativer Algebra. Anschließend forschte er ein Jahr als Stipendiat an der Harvard University, kehrte nach Münster zurück und habilitierte sich 1981. 1982 wurde er ordentlicher Professor an der Universität Wuppertal. Siehe die [offizielle Abelpreis-Biografie](https://abelprize.no/biography/2026-abel-prize-recipient-biography-gerd-faltings).

## 3. Beweis der Mordell-Vermutung

Faltings bewies 1983 die Mordell-Vermutung. Das Ergebnis besagt, dass eine glatte projektive algebraische Kurve vom Geschlecht mindestens 2 über einem Zahlkörper nur endlich viele rationale Punkte besitzt.

Die Aussage der Vermutung lautet wie folgt:

> Eine glatte projektive algebraische Kurve über einem Zahlkörper $K$ vom Geschlecht $g \ge 2$ hat nur endlich viele rationale Punkte über $K$.

Das Problem wurde zu einer zentralen Frage der arithmetischen Geometrie, weil es die Geometrie einer Kurve mit der Arithmetik ihrer rationalen Punkte verbindet. Es blieb 61 Jahre lang offen, bis Faltings es 1983 bewies.

Faltings’ Beweis stützte sich auf algebraische Geometrie, darunter die mit Grothendieck und anderen verbundene Schematheorie und étale Kohomologie. Außerdem nutzte er die zuvor von Suren Arakelov entwickelte Arakelov-Geometrie.

Faltings’ Arbeit von 1983 beweist mehrere Endlichkeitssätze für abelsche Varietäten. Der Satz über Tate-Homomorphismen ist einer davon. Für den Weg zur Mordell-Vermutung sind der Endlichkeitssatz von Shafarevich und Parshins Reduktion entscheidend. [Originalarbeit von 1983](https://link.springer.com/article/10.1007/BF01388432)
```mermaid
graph TD
    A["Arbeit 1983"] --> B["Shafarevich-Endlichkeit (abelsche Varietäten)"]
    A --> D["Satz über Tate-Homomorphismen"]
    B --> C["Kurvenendlichkeit (Torelli)"]
    C -->|"Parshins Reduktion"| E["Mordell-Vermutung"]
    F["Arakelov-Geometrie"] --> B
```

In Symbolen: Ist $C$ eine glatte projektive Kurve über einem Zahlkörper $K$ mit $g(C) \ge 2$, dann ist $C(K)$ endlich.
$$ |C(K)| < \infty \quad \text{für } g(C) \ge 2 $$

Faltings erhielt 1986 beim Internationalen Mathematikerkongress in Berkeley die Fields-Medaille.

2026 verlieh ihm die Norwegische Akademie der Wissenschaften und der Literatur den Abelpreis. Ausgezeichnet wurde er für die Einführung wirkungsvoller Methoden in der arithmetischen Geometrie und die Lösung der langjährigen diophantischen Vermutungen von Mordell und Lang. Siehe die [offizielle Bekanntgabe des Abelpreises](https://abelprize.no/article/2026/gerd-faltings-awarded-2026-abel-prize).

## 4. Arakelov-Geometrie und Faltings-Höhe

Die in den 1970er-Jahren von Suren Arakelov eingeführte Arakelov-Geometrie bezieht analytische Daten an den unendlichen Stellen in die Geometrie über dem Ganzheitsring eines Zahlkörpers ein. Dadurch lässt sich Schnittheorie auf arithmetische Objekte anwenden.

Faltings wandte die Arakelov-Geometrie auf abelsche Varietäten an und verwendete in Endlichkeitsargumenten die heute als Faltings-Höhe bezeichnete arithmetische Invariante. Einschlägige Ergebnisse stehen in seiner [Originalarbeit von 1983](https://link.springer.com/article/10.1007/BF01388432).

## 5. Beiträge zur p-adischen Hodge-Theorie

Aufbauend auf früheren Arbeiten von Fontaine und anderen entwickelte Faltings Vergleichsresultate zwischen p-adischer étaler Kohomologie und de-Rham-Kohomologie. In seiner Arbeit von 1988 bewies er mithilfe der fast Mathematik einen p-adischen Vergleichssatz für glatte eigentliche Varietäten.

Für eine glatte eigentliche Varietät $X$ über einer endlichen Erweiterung $K/\mathbb{Q}_p$ hat der Vergleichsisomorphismus die Form

$$
H^i_{\mathrm{et}}(X_{\overline K}, \mathbb{Q}_p) \otimes_{\mathbb{Q}_p} B_{\mathrm{dR}} \cong H^i_{\mathrm{dR}}(X/K) \otimes_K B_{\mathrm{dR}}.
$$

Dabei ist $B_{\mathrm{dR}}$ ein p-adischer Periodenring; der Isomorphismus ist mit der Galoiswirkung verträglich. Die Voraussetzungen und den Satz erläutert [Faltings’ Arbeit von 1988](https://doi.org/10.1090/S0894-0347-1988-0924705-1).

Dieser Vergleichsrahmen und die Ideen der fast Mathematik beeinflussten die weitere Entwicklung der arithmetischen Geometrie. Zu späteren Entwicklungen gehört Scholzes Theorie der perfektenoidischen Räume.

## 6. Weitere Laufbahn und fortgesetzte Forschung

1985 wurde Faltings Professor an der Princeton University. 1994 kehrte er nach Deutschland zurück und wechselte an das Max-Planck-Institut für Mathematik in Bonn. Dort wurde er 1995 Direktor. Seit seiner Ernennung zum emeritierten Direktor im Jahr 2023 setzt er seine Forschung in der arithmetischen Geometrie fort. Siehe die [offizielle Abelpreis-Biografie](https://abelprize.no/biography/2026-abel-prize-recipient-biography-gerd-faltings).

## 7. Fazit

Faltings bewies die Mordell-Vermutung und trug zur Entwicklung der arithmetischen Geometrie und der p-adischen Hodge-Theorie bei. Sein Ergebnis von 1983 ist heute als Satz von Faltings bekannt. Der Abelpreis 2026 würdigte seine Beiträge zur arithmetischen Geometrie sowie die Lösung der Mordell- und der Lang-Vermutung.
