---
title: "Brettspiele und KI: Schach von Deep Blue bis heute"
description: "Ein Überblick über Schachregeln und Komplexität sowie die Ansätze von Deep Blue, AlphaZero und Stockfish – mit Einordnung der berichteten Zahlen und Vergleiche."
slug: "ai-chess"
date: "2026-09-24T19:44:38+09:00"
image: "eyecatch.jpg"
draft: false
categories: ["ai", "gaming"]
tags: ["Chess", "Deep Blue", "Artificial Intelligence"]
---

# Brettspiele und KI: Schach von Deep Blue bis heute

Brettspiele werden in der KI-Forschung seit Langem genutzt, um Suche und Entscheidungsfindung zu untersuchen. Schach ist ein deterministisches Nullsummenspiel für zwei Personen mit vollständiger Information und war ein wichtiges Thema in der Geschichte der KI. Dieser Beitrag erläutert Grundregeln und strategische Spielphasen und vergleicht anhand von Primärquellen die unterschiedlichen Ansätze von Deep Blue, AlphaZero und Stockfish.

## 1. Schachregeln und Spielstruktur

Schach wird auf einem Brett mit 8 × 8 Feldern gespielt. Beide Seiten beginnen mit 16 Figuren; Weiß zieht zuerst. Ziel ist es, den gegnerischen König mattzusetzen: Er steht im Angriff und es gibt keinen legalen Zug, der die Bedrohung beseitigt.

### Figuren und Zugregeln
Es gibt sechs Figurenarten mit unterschiedlichen Zugregeln:
- **König**: Zieht ein Feld in jede Richtung, darf aber kein von einer gegnerischen Figur angegriffenes Feld betreten.
- **Dame**: Zieht beliebig weit waagerecht, senkrecht oder diagonal, sofern der Weg frei ist.
- **Turm**: Zieht beliebig weit waagerecht oder senkrecht auf freiem Weg.
- **Läufer**: Zieht beliebig weit diagonal auf freiem Weg.
- **Springer**: Zieht zwei Felder waagerecht oder senkrecht und dann ein Feld im rechten Winkel. Er kann andere Figuren überspringen.
- **Bauer**: Zieht ein Feld vorwärts oder, wenn erlaubt, vom Ausgangsfeld zwei Felder. Er schlägt ein Feld diagonal nach vorn. Sonderregeln sind en passant und die Umwandlung auf der letzten Reihe in Dame, Turm, Läufer oder Springer.

### Die drei Spielphasen

```mermaid
flowchart TD
    Opening["Eröffnung (Phase 1)\nFiguren entwickeln, Zentrum umkämpfen, König sichern"] --> Middlegame["Mittelspiel (Phase 2)\nTaktik, positionelle Pläne und Bauernvorstöße"]
    Middlegame --> Endgame["Endspiel (Phase 3)\nUmwandlung, aktive Könige und genaues Berechnen"]
```

1. **Eröffnung**: Die Figuren werden entwickelt, zentrale Felder wie d4, e4, d5 und e5 umkämpft und der König häufig durch die Rochade gesichert. Über Jahrhunderte ist eine umfangreiche Eröffnungstheorie entstanden.
2. **Mittelspiel**: Die entwickelten Figuren treten gegeneinander an. Stellungspläne zu Bauernstruktur, Vorposten und schwachen Feldern verbinden sich mit Taktiken wie Kombinationen und Opfern.
3. **Endspiel**: Viele Figuren sind abgetauscht. Bauern und aktive Könige werden besonders wichtig; eine Umwandlung kann die Partie entscheiden.

### Spielbaumkomplexität: Shannons Schätzung

In einer Arbeit von 1950 schätzte Claude Shannon mit einer durchschnittlichen Zahl möglicher Züge die Zahl der Varianten im Spielbaum ab der Anfangsstellung auf etwa $10^{120}$. Das ist eine Schätzung und keine Zählung tatsächlich gespielter Partien. Die Arbeit nennt außerdem eine vereinfachte Schätzung von etwa $10^{43}$ möglichen Figurenanordnungen. Eine vollständige Schachstellung enthält weitere Informationen, etwa wer am Zug ist sowie Rochade- und En-passant-Rechte.

Diese Schätzungen veranschaulichen, warum eine vollständige Suche praktisch nicht durchführbar ist. Sie beweisen nicht mathematisch, dass Schach unlösbar wäre.

## 2. Strategische Muster und menschliches Urteilsvermögen

Wie gehen Menschen mit der großen Zahl möglicher Züge um? Erfahrung und Mustererkennung helfen, relevante Pläne und Kandidatenzüge zu finden, ohne jede legale Fortsetzung zu untersuchen.

Schachstrategie verbindet zwei Dimensionen:
- **Taktik**: Kurze, erzwungene Zugfolgen, die Material gewinnen oder zum Matt führen können. Häufige Motive sind Fesselung, Gabel, Spieß, Abzug und Ablenkung.
- **Positionsspiel**: Langfristige Pläne zu Bauernstruktur, Vorposten, offenen Linien, Läuferpaar und Königssicherheit.

Über einen großen Teil der Geschichte der Schach-KI versuchte die Forschung, Suche mit einer Bewertung positioneller Merkmale zu verbinden.

## 3. Deep Blue: Suche und Spezialhardware

Frühe Schachprogramme nutzten den **Minimax-Algorithmus** und **Alpha-Beta-Pruning** – eine Optimierung, die Zweige überspringt, die das Ergebnis nicht beeinflussen können – zusammen mit einer **Bewertungsfunktion** für Stellungen. Diese Verfahren gehören zur Familie der [Suchalgorithmen](/p/search-algorithms-linear-binary-hash-table-principles/).

### Deep Blues Aufbau

1997 besiegte IBMs Deep Blue den amtierenden Weltmeister Garri Kasparow in einem Wettkampf über sechs Partien mit 3,5 zu 2,5. Es war der erste Computer, der einen amtierenden Weltmeister in einem Wettkampf unter üblichen Turnierbedingungen besiegte.

Deep Blue kombinierte einen Parallelcomputer mit speziellen Schachchips und durchsuchte im Durchschnitt etwa 200 Millionen Stellungen pro Sekunde. Dazu kamen eine von Menschen entworfene Bewertungsfunktion, eine Eröffnungsdatenbank und Endspieldatenbanken. Das System verband umfangreiche Suche mit spezialisierter Bewertung und gespeichertem Schachwissen.

### Was das Ergebnis zeigte – und was nicht

Der Wettkampf zeigte die Leistungsfähigkeit eines Computers in einer bestimmten Spielumgebung. Deep Blue lernte seine Spielstrategie nicht durch Selbstpartien, sondern kombinierte Suche, menschlich entworfene Bewertung und Spezialhardware. Ein Schachsieg ist nicht mit allgemeiner Intelligenz gleichzusetzen.

## 4. AlphaZeros anderer Ansatz

Nach Deep Blue wurde weiter erforscht, wie neuronale Netze und bestärkendes Lernen mit Suche kombiniert werden können. AlphaZero ist ein Beispiel dafür.

Die AlphaZero-Arbeit von 2017 berichtete in einer Auswertung über 100 Partien gegen Stockfish von 28 Siegen, 72 Remis und keiner Niederlage für AlphaZero. Beide Programme hatten eine Minute pro Zug. AlphaZero lief auf einem Rechner mit vier TPUs; Stockfish verwendete 64 Threads und einen 1-GB-Hash. Der Vergleich gilt für die konkreten Versuchsbedingungen der Arbeit und lässt sich nicht unverändert auf andere Hardware oder Bedenkzeiten übertragen.

### Funktionsweise von AlphaZero

AlphaZero erhielt die Spielregeln, aber kein spezifisches menschliches Schachwissen. Durch bestärkendes Lernen aus Selbstpartien lernte es eine Zugpolitik und eine Stellungsbewertung.

1. **Lernen durch Selbstpartien**: Das System lernte aus vielen Partien gegen sich selbst und aktualisierte Politik- und Wertschätzungen anhand der Ergebnisse.
2. **Neuronale Netze und Suche**: Das Netz schätzte den Wert einer Stellung und eine Politik aussichtsreicher Züge, die die Suche leitete. Unter den Bedingungen der Arbeit durchsuchte AlphaZero etwa 80.000 Stellungen pro Sekunde, Stockfish etwa 70 Millionen. Das sind experimentelle Suchraten und bedeuten nicht, dass das System wie ein Mensch denkt.
3. **Monte-Carlo-Baumsuche (MCTS)**: Sie kombiniert Politik- und Wertschätzungen und priorisiert aussichtsreiche Zweige. Ergebnisse hängen unter anderem von Netz, Hardware und Suchzeit ab.

AlphaZeros Partien enthielten Züge, die Figurenaktivität und positionelle Faktoren betonten. Das zog die Aufmerksamkeit von Forschenden und Schachspielenden auf sich. Einzelne Züge sind als Ergebnis von Lernen und Suche zu verstehen, nicht als Beleg für menschliche Intuition oder eine allgemeingültige strategische Regel.

## 5. Moderne Engines und Stockfish

AlphaZeros Ergebnisse machten suchbasierte Engines nicht überflüssig. Stockfish kombiniert weiterhin Alpha-Beta-Suche mit neuronaler Stellungsbewertung.

Stockfish 12 führte 2020 die NNUE-Bewertung ein und verband sie mit Alpha-Beta-Suche. Im September 2026 kündigte Stockfish 19 das Netz SFNNv16 und Änderungen an den Trainingsmethoden an. Stockfish gehört weiterhin zu den stärksten Engines; die Rangfolge hängt jedoch von Wettbewerbsbedingungen und Hardware ab. Auch die pauschale Behauptung, NNUE sei reinem Deep Learning immer überlegen, ist nicht gerechtfertigt.

## 6. Fazit: Menschen und Schach-Engines

Die Schach-KI entwickelte sich über unterschiedliche Ansätze: von Suche mit menschlich entworfenen Bewertungsfunktionen bis zu Systemen, die Lernen aus Selbstpartien, neuronale Netze und Suche verbinden.

Engines werden zur Analyse von Partien und zum Studium von Eröffnungen eingesetzt. Ihre Analyse kann die Forschung unterstützen, ersetzt menschliches Können oder Verständnis aber nicht automatisch. Kandidatenzüge sollten mit Blick auf Bedenkzeit, Einstellungen und Bewertung der Engine eingeordnet werden.

Suche, bestärkendes Lernen und neuronale Netze aus der Spiele-KI haben Anwendungen in anderen Bereichen. Schachergebnisse lassen sich jedoch nicht unmittelbar auf Wirkstoffentwicklung oder Wettervorhersage übertragen; jedes Fachgebiet benötigt eigene Daten, Ziele und Prüfmethoden.

## 7. Quellen

- [FIDE Laws of Chess](https://handbook.fide.com/chapter/E012023)
- [Claude Shannon, „Programming a Computer for Playing Chess“ (1950)](https://people.math.harvard.edu/~knill/various/queengambit/shannon_chess.pdf)
- [IBM: Deep Blue](https://www.ibm.com/history/deep-blue)
- [Silver et al., „Mastering Chess and Shogi by Self-Play with a General Reinforcement Learning Algorithm“](https://arxiv.org/abs/1712.01815)
- [Stockfish 12: Einführung von NNUE](https://stockfishchess.org/blog/2020/stockfish-12/)
- [Veröffentlichung von Stockfish 19](https://stockfishchess.org/blog/2026/stockfish-19/)
