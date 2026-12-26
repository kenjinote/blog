---
title: "Brettspiele und KI: Othello-Regeln, Strategie und die schwache Lösung von 2023"
description: "Ein Überblick über Othello-Regeln, Strategie und den Beweis von 2023, dass perfektes Spiel von der Anfangsstellung aus zum Remis führt."
slug: "ai-othello"
date: "2026-09-24T19:44:38+09:00"
image: "eyecatch.jpg"
categories: ["ai", "gaming"]
tags: ["Othello", "Reversi", "Artificial Intelligence"]
---

# Brettspiele und KI: Othello-Regeln, Strategie und die schwache Lösung von 2023

Othello, auch Reversi genannt, ist ein Brettspiel für zwei Personen mit schwarzen und weißen Spielsteinen auf einem 8 × 8-Brett. Wird ein gegnerischer Steinzug eingeschlossen, werden die Steine dazwischen umgedreht. Die Regeln sind einfach, doch die Wahl legaler Züge und die Berechnung des Endspiels verlangen strategisches Denken.

Dieser Beitrag stellt Regeln, Schätzungen zur Größe des Spiels, suchbasierte Othello-KI und einige strategische Begriffe vor. Zum Schluss geht es um die 2023 von Hiroki Takizawa veröffentlichte schwache Lösung: Bei perfektem Spiel beider Seiten ist der spieltheoretische Wert der Anfangsstellung ein Remis.

## 1. Othello-Regeln und Spielbaumkomplexität

Schwarz beginnt, danach ziehen die Seiten abwechselnd. Ein Zug muss einen Stein so setzen, dass zwischen ihm und einem eigenen Stein in einer geraden Linie mindestens ein gegnerischer Stein ohne leeres Feld dazwischen liegt. Die eingeschlossenen gegnerischen Steine werden umgedreht. Ein Zug ist nur erlaubt, wenn dabei mindestens ein gegnerischer Stein umgedreht wird. Hat ein Spieler keinen legalen Zug, muss er passen. Das Spiel endet, wenn das Brett voll ist oder keiner der Spieler einen legalen Zug hat. Wer am Ende mehr Steine besitzt, gewinnt.

```mermaid
flowchart LR
    Start["Schwarz am Zug"] --> Move["Stein setzen"]
    Move --> Flip["Eingeschlossene Steine umdrehen"]
    Flip --> Check{Legalzug vorhanden?}
    Check -- Ja --> Next["Gegner am Zug"]
    Check -- Nein --> Pass["Passen"]
    Pass --> Next
```

Schätzungen zur Zahl möglicher Brettanordnungen und Spielverläufe beschreiben die Größenordnung eines Spiels. Sie sind nicht unbedingt exakte Zählungen erreichbarer Stellungen oder tatsächlich gespielter Partien.

In seiner Dissertation von 1994 schätzte L. V. Allis Othellos Zustandsraumkomplexität auf etwa $10^{28}$ und die Spielbaumkomplexität auf etwa $10^{58}$.

$$
\text{Spielbaumkomplexität} \approx 10^{58}
$$

Alle möglichen Zweige in dieser Größenordnung aufzuzählen, ist praktisch nicht machbar. Praktische Programme nutzen Suchbeschneidung und Stellungsbewertung. Die Komplexitätsschätzungen allein messen nicht die Leistung einer bestimmten Suchmethode.

## 2. Othello-KI und ihre technische Entwicklung

Die Forschung an Othello-Programmen reicht bis in die 1970er Jahre zurück. Frühe Programme stützten sich vor allem auf den **Minimax-Algorithmus** und **Alpha-Beta-Pruning**, beides Teil der Familie der [Suchalgorithmen](/p/search-algorithms-linear-binary-hash-table-principles/).

### Minimax und Alpha-Beta-Pruning

Minimax sucht mehrere Züge voraus und nimmt an, dass beide Seiten jeweils den eigenen Ausgang maximieren. Alpha-Beta-Pruning überspringt Zweige, die die endgültige Entscheidung nicht beeinflussen können, und verringert so den Suchaufwand.

### Entwicklung von Bewertungsfunktionen

Eine **Bewertungsfunktion** weist einer Stellung einen Zahlenwert zu, der den Vorteil einer Seite schätzt. Frühe Programme verwendeten Heuristiken wie die Steinanzahl und den Wert bestimmter Felder, etwa der Ecken.

In den 1990er Jahren wurden Verfahren des maschinellen Lernens eingesetzt, um Bewertungsparameter automatisch anzupassen. 1997 besiegte Logistello, ein von Michael Buro entwickeltes Programm, den damaligen Weltmeister Takeshi Murakami in einem Match über sechs Partien mit 6:0. Das Ergebnis zeigte, dass führende Othello-Programme menschliche Spieler in Matches übertroffen hatten.

## 3. Strategische Muster in Othello

Othello-Strategie dreht sich nicht nur um die Anzahl der Steine. Der Wert von Ecken, die Zahl legaler Züge und die Verteilung leerer Felder hängen von der Stellung und der Spielphase ab.

### 1. Ecken und stabile Steine

Ein Stein auf einem Eckfeld kann später nicht mehr umgedreht werden. Ein solcher Stein heißt **stabiler Stein**. Eine Ecke zu erobern ist oft wertvoll; zugleich müssen der nötige Zugverlauf und die übrige Stellung berücksichtigt werden.

### 2. Mobilität

**Mobilität** bezeichnet die Zahl legaler Züge in einer Stellung. Im Mittelspiel ist es oft sinnvoll, die eigenen Möglichkeiten zu erhalten und die des Gegners einzuschränken. Die Zugzahl allein entscheidet jedoch nicht, wer besser steht; auch Endspielberechnung und stabile Steine spielen eine Rolle.

### 3. Gefährliche Felder: X- und C-Felder

Das diagonal neben einer Ecke liegende Feld heißt **X-Feld**; das an eine Ecke angrenzende Feld am Rand heißt **C-Feld**. Ein Zug dorthin kann dem Gegner die Ecke überlassen und sollte daher sorgfältig bewertet werden. Das Risiko hängt von der Stellung ab; verboten sind diese Züge nicht grundsätzlich.

### 4. Parität

Im Endspiel berücksichtigt **Parität** die gerade oder ungerade Zahl leerer Felder in getrennten Regionen sowie die Zugfolge. Der letzte Zug in einer Region kann vorteilhaft sein. Parität allein garantiert aber weder den letzten Zug noch den Sieg. Auch legale Züge, Verbindungen zwischen Regionen und Steinwechsel müssen berechnet werden.

## 4. Das Ergebnis von 2023: Othellos schwache Lösung

Über viele Jahre fragten Forschende, ob perfektes Spiel von der Anfangsstellung aus zu einem Sieg für Schwarz, einem Sieg für Weiß oder zu einem Remis führen würde.

2023 berichtete Hiroki Takizawas Arbeit eine **schwache Lösung** für Othello auf einem 8 × 8-Brett. Sie zeigte, dass der spieltheoretische Wert der Anfangsstellung bei perfektem Spiel Remis ist. Die Arbeit gibt einen optimalen Spielverlauf und eine Strategie an, die bei Abweichungen des Gegners mindestens ein Remis sichert. Das Ergebnis lautet Remis; eine bestimmte Schlussverteilung von 32:32 wird nicht behauptet.

### Wie der Beweis berechnet wurde

Der Beweis zählte nicht alle $10^{58}$ möglichen Spielverläufe auf. Der Autor verbesserte die Konfiguration der Alpha-Beta-Suche, löste mit dem Programm Edax Stellungen mit 36 leeren Feldern und kombinierte diese Ergebnisse, um den Wert der Anfangsstellung zu beweisen. Die Berechnung lief auf einem Computercluster. Laut Arbeit war die Zahl der benötigten Stellungen dank der Suchkonfiguration geringer als zuvor geschätzt.

### Kategorien gelöster Spiele

Spiel-Lösungen werden häufig in diese Kategorien eingeteilt:
- **Ultraschwach gelöst**: Der spieltheoretische Wert der Anfangsstellung ist bekannt, aber es wurde keine Strategie gezeigt, die ihn erreicht.
- **Schwach gelöst**: Für beide Seiten sind Strategien angegeben, die den spieltheoretischen Wert von der Anfangsstellung aus erreichen.
- **Stark gelöst**: Wert und optimale Züge sind für jede erreichbare Stellung bekannt.

Die Arbeit berichtet eine schwache Lösung, keine starke Lösung aller erreichbaren Stellungen. Der Autor behauptet nicht, dass das Programm jeden Fehler des Gegners in einen Sieg umwandelt. Die Arbeit ordnet das Ergebnis unter die großen Spiel-Lösungsprojekte nach der schwachen Lösung von Dame im Jahr 2007 ein.

## 5. KI und die Zukunft von Brettspielen

Dass perfektes Spiel von der Anfangsstellung aus zu einem Remis führt, nimmt Othello nicht seinen Reiz. Menschen und Programme machen weiterhin Fehler, deshalb bleiben tatsächliche Partien und Wettbewerbe bedeutsam.

Das Ergebnis zeigt, wie Suchalgorithmen und Rechenressourcen kombiniert werden können, um den Wert einer Anfangsstellung und eine Strategie zu beweisen. [Suchalgorithmen](/p/search-algorithms-linear-binary-hash-table-principles/) werden auch außerhalb von Spielen genutzt. Die Methoden der Othello-Lösung übertragen sich jedoch nicht automatisch auf Wirkstoffforschung, Logistik oder Quantencomputer; jedes Problem braucht ein eigenes Modell und eine eigene Validierung.

Mobilität und Parität helfen bei der Stellungsanalyse, erklären aber für sich allein keine perfekte Zugfolge. Für die schwache Lösung waren explizite Suche und ein Beweis erforderlich.

## 6. Quellen

- [Hiroki Takizawa, „Othello is Solved“ (2023)](https://arxiv.org/abs/2310.19387)
- [L. V. Allis, „Searching for Solutions in Games and Artificial Intelligence“ (1994)](https://doi.org/10.26481/dis.19940923la)
- [Michael Buro, „The Othello Match of the Year: Takeshi Murakami vs. Logistello“ (1997)](https://doi.org/10.3233/ICG-1997-20311)
