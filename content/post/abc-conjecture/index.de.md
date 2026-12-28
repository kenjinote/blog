---
title: "Die abc-Vermutung und IUT: ein beanspruchter Beweis und eine offene Debatte"
date: "2026-09-14T13:00:00+09:00"
lastmod: 2026-12-28
slug: "abc-conjecture"
image: "eyecatch.jpg"
categories: ["mathematics", "science"]
tags: ["ABC Conjecture", "Number Theory", "IUT Theory", "Shinichi Mochizuki"]
draft: false
description: "Ein Überblick über die abc-Vermutung, Mochizukis behaupteten Beweis mit IUT, die Veröffentlichung in PRIMS und die weiterhin ungelöste mathematische Kontroverse."
---

## Aussage der abc-Vermutung

Seien $a,b,c$ paarweise teilerfremde positive ganze Zahlen mit $a+b=c$. Das **Radikal** einer positiven ganzen Zahl $n$ ist das Produkt ihrer verschiedenen Primteiler:

$$\operatorname{rad}(n)=\prod_{p\mid n}p$$

Zum Beispiel gilt $\operatorname{rad}(2^3\cdot3^2)=6$. Das Radikal ignoriert die Exponenten der Primfaktoren und kann daher deutlich kleiner als die Zahl selbst sein.

Die abc-Vermutung besagt: Für jedes $\varepsilon>0$ gibt es eine Konstante $K_\varepsilon$, sodass für jedes solche Tripel

$$c\le K_\varepsilon\operatorname{rad}(abc)^{1+\varepsilon}$$

gilt. Die Konstante darf von $\varepsilon$ abhängen. Joseph Oesterlé und David Masser formulierten die Vermutung 1985. Sie beschreibt eine starke Einschränkung zwischen Addition und Primfaktorzerlegung; sie ist keine einfache Regel, nach der kleine Primfaktoren von $a$ und $b$ zwangsläufig einen großen Primfaktor von $c$ erzeugen.

## Mochizukis behaupteter Beweis mit IUT

2012 veröffentlichte Shinichi Mochizuki von der Universität Kyoto Arbeiten zur inter-universellen Teichmüller-Theorie (IUT) als neuem Rahmen für Probleme der diophantischen Geometrie, darunter die abc-Vermutung. IUT ist eine hoch technische Theorie über arithmetische Objekte wie elliptische Kurven über Zahlkörpern und verbindet Ideen aus der Teichmüller-Theorie, der Hodge-Arakelov-Theorie und der anabelschen Geometrie. Begriffe wie Hodge-Theater und Log-Theta-Gitter dienen dazu, arithmetische Daten zwischen Strukturen zu vergleichen. Eine bloße Beschreibung als „Addition und Multiplikation in getrennte Universen legen“ wäre irreführend.

Mochizuki behauptet, dass die abc-Vermutung aus IUT folgt. Die vier Arbeiten durchliefen ein langes Begutachtungsverfahren und erschienen 2021 in einer Sonderausgabe von *Publications of the Research Institute for Mathematical Sciences* (PRIMS). Die Veröffentlichung ist ein wichtiger Fakt, beweist aber für sich allein weder einen Konsens in der Mathematik noch das Ende der Debatte.

## Was umstritten bleibt

Peter Scholze und Jakob Stix argumentierten 2018 in einem Bericht, dass ein entscheidender Schritt – der Übergang von Satz 3.11 zu Korollar 3.12 in IUT III, der auf dem Weg zur abc-Ungleichung verwendet wird – eine Lücke enthalte. Mochizuki weist die Kritik als Missverständnis der Theorie zurück und erläuterte seine Position erneut in einem Bericht vom Oktober 2025. Dieser Abschnitt fasst die erklärten Positionen der Autoren zusammen; er ist keine unabhängige Prüfung des IUT-Beweises.

Der IUT-Streit betrifft Mochizukis Beweisbehauptung und die Einwände von Scholze und Stix. Die im Dezember 2026 veröffentlichte Formalisierung von abc ist eine separate Entwicklung; der nächste Abschnitt erläutert den Umfang ihrer Prüfung und ihr Verhältnis zu den ursprünglichen Dateien.

## Eine neue Ankündigung im Dezember 2026

Die am 7. Dezember veröffentlichten 41 Lean-Dateien enthielten nur Theoremaussagen; die Beweise waren durch `sorry` ersetzt. Luke Sernau veröffentlichte später eine lesbare Lean-Fassung mit Beweisen. Michael Rubinstein von der University of Waterloo berichtet, die Beweise der Aussagen 1–6 – darunter abc über den rationalen Zahlen und Zahlkörpern – unabhängig kompiliert und mit Lean sowie sechs Kernels geprüft zu haben. Die Aussagen in Sernaus Fassung sind den Dateien vom 7. Dezember ähnlich, aber nicht immer identisch; ein Lean-Satz verbindet beide Fassungen nicht. Formale Verifikation prüft einen Beweis gegen die kodierte Aussage und ihre Definitionen; handgeschriebene Definitionen müssen weiterhin mit den gemeinten klassischen Aussagen verglichen werden. Dies ist eine bedeutende Formalisierung, deren Umfang und Verhältnis zu den Standardformulierungen klar benannt werden sollten. [Sernaus Fassung](https://github.com/lsernau/abc-lean) · [Rubinsteins Darstellung](https://math.uwaterloo.ca/~mrubinst/alpoge_41_statements/)

Das öffentliche Repository legt Lean 4.36.0 fest. Der neueste aufgeführte Commit baut mit 4.36.0, schlägt laut Status aber mit 4.37.1 und 4.38.0-rc2 fehl. Das ist ein Status zur Toolchain-Kompatibilität und kein Beleg dafür, dass der Beweis mathematisch falsch ist ([Build-Status](https://reservoir.lean-lang.org/@lsernau/Arithmetic)).

## Zusammenhang mit Fermats letztem Satz

Aus der abc-Vermutung würde Fermats letzter Satz folgen: Für $n\ge3$ gibt es keine positiven ganzzahligen Lösungen von $x^n+y^n=z^n$. Das ist eine bedingte Folgerung und bedeutet nicht, dass Fermats Satz noch unbewiesen wäre; Andrew Wiles und andere haben ihn bereits bewiesen.

Angenommen, es gäbe eine paarweise teilerfremde Lösung $x,y,z$. Dann wäre für jede positive ganze Zahl $k$ auch $(x^{nk},y^{nk},z^{nk})$ ein paarweise teilerfremdes Tripel positiver ganzer Zahlen, das dieselbe Additionsgleichung erfüllt. Sein Radikal bliebe gleich, $\operatorname{rad}(x^{nk}y^{nk}z^{nk})=\operatorname{rad}(xyz)$, während $z^{nk}$ unbegrenzt wüchse. Damit gäbe es unendlich viele Tripel, die für jedes feste $\varepsilon>0$ die abc-Schranke verletzen – ein Widerspruch.

[Archiv der Lean-Aussagen (Levent Alpöge)](https://alpo.ge/statements_only.tar.gz); [Unabhängige Beschreibung (Michael O. Rubinstein, University of Waterloo)](https://www.math.uwaterloo.ca/~mrubinst/alpoge_41_statements/)

## Quellen

- [Standardformulierung von abc (Jordan S. Ellenberg)](https://arxiv.org/abs/math/9909098)
- [PRIMS-Sonderausgabe zu IUT von 2021](https://ems.press/journals/prims/issues/1507)
- [Bericht von Scholze und Stix (2018)](https://www.math.uni-bonn.de/people/scholze/WhyABCisStillaConjecture.pdf)
- [IUT-Bericht von Mochizuki (Oktober 2025)](https://www.kurims.kyoto-u.ac.jp/~motizuki/IUT-report-2025-10.pdf)
- [Überblick über IUT (Mochizuki, 2012)](https://www.kurims.kyoto-u.ac.jp/~motizuki/Panoramic%20Overview%20of%20Inter-universal%20Teichmuller%20Theory.pdf)

Dies ist eine kurze Einführung in die Vermutung und die öffentlich ausgetragene Kontroverse, keine Rekonstruktion oder Bewertung des IUT-Beweises.
