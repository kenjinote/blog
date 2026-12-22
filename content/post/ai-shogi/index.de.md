---
title: "Brettspiele und KI: Shogi-Regeln, strategische Muster und die Evolution der künstlichen Intelligenz"
date: "2026-09-24T19:44:38+09:00"
lastmod: 2026-12-22T00:00:00+09:00
image: "eyecatch.jpg"
categories: ["ai", "gaming"]
tags: ["Shogi", "Board Games", "Artificial Intelligence"]
slug: "ai-shogi"
---

# Brettspiele und KI: Shogi-Regeln, strategische Muster und die Evolution der künstlichen Intelligenz

Shogi ist ein traditionelles japanisches Brettspiel, dessen Tiefe und Komplexität seit Langem viele Menschen fasziniert. Auch in der Informatik, insbesondere in der Forschung zur künstlichen Intelligenz (KI), dient Shogi seit vielen Jahren als wichtiger Maßstab. Nachdem KI das Schach bezwungen hatte, wurde Shogi zur nächsten großen Herausforderung.

Dieser Artikel erklärt die Grundregeln und strategischen Muster von Shogi, die Entwicklung der Shogi-KI und ihren heutigen Einfluss auf das Spiel von Profis und Amateuren.

## 1. Grundregeln und inhärente Komplexität: Warum Shogi Brute-Force trotzt

Shogi ist ein deterministisches Nullsummenspiel mit vollständiger Information für zwei Kontrahenten auf einem 9x9-Gitter. Jeder Spieler beginnt mit 20 Figuren. Das elementare Spielziel entspricht dem des westlichen Schachs: das Mattsetzen (*Tsumi*) des gegnerischen Königs (*Osho* oder *Gyokuso*).

Ein Merkmal, das Shogi von schachähnlichen Spielen wie Schach und Xiangqi unterscheidet, ist die Regel für geschlagene Figuren. Eine geschlagene Figur kann als eigene Figur wieder auf das Brett gesetzt werden. Dadurch wächst die Zahl der verfügbaren Möglichkeiten im Verlauf der Partie stark an.

Zwei Maße zur Beschreibung der Spielkomplexität sind die Zustandsraum-Komplexität und die Spielbaum-Komplexität. Für Shogi werden folgende Werte geschätzt:

$$
\text{Zustandsraum-Komplexität} \approx 10^{71}
$$
$$
\text{Spielbaum-Komplexität} \approx 10^{226}
$$

Zum Vergleich: Für Schach werden etwa $10^{47}$ Zustände und eine Spielbaum-Komplexität von $10^{123}$ geschätzt. Durch die Wiedereinsetzungsregel bleiben auch im Endspiel viele Möglichkeiten erhalten, sodass sich die Zahl der möglichen Stellungen nicht so schnell verringert wie bei Spielen, in denen geschlagene Figuren ausscheiden.

```mermaid
flowchart TD
    A["Ausgangsstellung (9x9-Brett, 40 Figuren)"] --> B["Eröffnung (Mobilisierung und Burgenbau)"]
    B --> C["Mittelspiel (Zusammenstoß und Stellungsgefühl)"]
    C --> D["Endspiel (Geschwindigkeitskalkulation und Matt)"]
    D --> E["Matt (Tsumi)"]
    C -. "Remis durch Stellungswiederholung (Sennichite)" .-> A
```

## 2. Spielverlauf und strategische Denkmuster

Eine Shogi-Partie gliedert sich in drei prägnante Phasen: die Eröffnung (*Joban*), das Mittelspiel (*Chuban*) und das Endspiel (*Shuban*). Jede Phase erfordert ein völlig eigenes strategisches Repertoire:

### 1. Eröffnung: Aufbau und Wahl des Spielstils
In der Eröffnung werden Figuren aus ihrer Ausgangsstellung bewegt, eine Verteidigungsburg um den König aufgebaut und eine Angriffsformation vorbereitet. Die Eröffnungsstile werden grob in statischen und schwenkenden Turm unterteilt:

- **Statischer Turm**: Der Turm bleibt auf der rechten Seite des Bretts nahe seiner Ausgangsposition. Beispiele sind Yagura, Läufertausch und Doppelter Flügelangriff.
- **Schwenkender Turm**: Der Turm wird auf die linke Seite oder in die Mitte des Bretts gezogen. Beispiele sind der Vierte-Linie-Turm, der Dritte-Linie-Turm und der Zentrale Turm.

Auch Burgen wie Mino und Anaguma sind wichtig. Eine zur Eröffnung des Gegners passende Verteidigung aufzubauen, ist ein zentraler Teil der Eröffnung.

### 2. Mittelspiel: Schlagabtausch und Gesamtüberblick
Im Mittelspiel prallen die Figuren auf Grundlage der von beiden Seiten aufgebauten Formationen aufeinander. Hier sind Gesamtüberblick und die Fähigkeit gefragt, Varianten vorauszuberechnen:

- **Tesuji**: Ein taktischer Zug, der in einer bestimmten Stellung wirksam ist. Beispiele sind ein Bauernschlag und der Kreuzturm; es gibt zahlreiche Muster.
- **Material und Figurenaktivität**: Für die Stellung ist nicht nur wichtig, wer mehr wertvolle Figuren besitzt, sondern auch, wie wirksam die Figuren auf dem Brett eingesetzt werden und ob einige inaktiv sind.

Die Spieler müssen entscheiden, wann sie einen Kampf beginnen und wie sie auf den Angriff des Gegners reagieren.

### 3. Endspiel: Geschwindigkeitskalkulation und Tsumi (Matt)
Das Endspiel ist ein Wettlauf darum, den gegnerischen König mattzusetzen und den eigenen König zu schützen. Dabei ist die relative Geschwindigkeit entscheidend.

- **Geschwindigkeitsberechnung**: Verglichen wird, wie viele Züge bis zum Matt des eigenen Königs oder zu seiner Flucht verbleiben und wie viele Züge bis zum Matt des gegnerischen Königs nötig sind. Gesucht wird eine Variante, die den Gegner auch nur einen Zug früher besiegt.
- **Tsumi und hisshi**: *Tsumi* ist Matt: Der König kann dem Matt nicht entkommen. *Hisshi* ist eine Stellung, in der keine Verteidigung ein späteres Matt verhindern kann. Um solche Stellungen zu erkennen, muss man Varianten genau vorausberechnen.

## 3. Die technologische Evolution der Shogi-KI

Die Geschichte der Shogi-KI spiegelt den Fortschritt der Informatik wider. Nachdem das Schachprogramm Deep Blue 1997 den menschlichen Weltmeister besiegt hatte, wandten sich viele Forschende der Entwicklung von Shogi-KI zu.

### Frühe Programme und manuell angepasste Bewertungsfunktionen
Frühe Shogi-Programme nutzten eine Bewertungsfunktion, um eine Stellung einzuschätzen, und einen [Suchalgorithmus](/p/search-algorithms-linear-binary-hash-table-principles/), um mögliche Folgepositionen zu untersuchen. Dazu gehörten Minimax und Alpha-Beta-Pruning.

Entwickler und professionelle Spieler passten die Parameter der Bewertungsfunktionen manuell an. Dadurch war es jedoch schwierig, komplexe Stellungen genau zu bewerten.

### Bonanza und maschinelles Lernen
Eine wichtige Veränderung brachte **Bonanza**, das 2005 veröffentlicht wurde. Anhand vieler professioneller Spielaufzeichnungen und mit maschinellem Lernen optimierte es automatisch die Gewichte der Bewertungsfunktion. Dieser Ansatz wurde als Bonanza-Methode bekannt.

Dadurch verbesserte sich die Stellungsbewertung des Programms erheblich. Es konnte natürliche, menschenähnliche und schließlich stärkere Züge als Menschen finden. Dieser Ansatz wurde in späterer Shogi-Software üblich und steigerte deren Spielstärke deutlich.

### Denou-sen und Siege der KI
In den 2010er Jahren näherte sich die Spielstärke der KI der von Spitzenspielern an. In den offiziellen Denou-sen-Partien zwischen Profis und Computerprogrammen besiegte KI wiederholt Profispieler. 2017 verlor der damalige Meijin Amahiko Sato gegen das Shogi-Programm Ponanza. Damit wurde deutlich, dass KI die Menschen in der Spielstärke übertroffen hatte.

### AlphaZero und Deep Learning
Eine weitere Neuerung war [**AlphaZero**](https://doi.org/10.1126/science.aar6404), entwickelt von Google DeepMind. Anders als frühere Shogi-KI, die aus menschlichen Partien lernte, erhielt AlphaZero die Spielregeln und spielte wiederholt mithilfe bestärkenden Lernens gegen sich selbst. Innerhalb weniger Stunden wurde es stark genug, um *elmo*, ein führendes Shogi-Programm, zu besiegen.

Heute nutzen Programme wie **Suisho** und **dlshogi** Deep-Learning-Bewertungsfunktionen und werden als Open-Source-Software entwickelt. Auf gewöhnlichen Heimcomputern können sie deutlich stärker analysieren als frühere Meijin-Titelträger.

## 4. Der Paradigmenwechsel im modernen Shogi

Da KI den Menschen in der Spielstärke überlegen ist, hat sich die Rolle professioneller Spieler vom Versuch, KI zu besiegen, hin zur gemeinsamen Weiterentwicklung verändert. Die Shogi-KI hat einen großen Wandel in der Shogi-Welt ausgelöst.

### 1. Neudefinition der Eröffnungstheorie
KI-Bewertungen haben gezeigt, dass Züge, die früher als nachteilig oder außerhalb der etablierten Theorie galten, wirksam sein können. KI bevorzugt mitunter eine weniger stark befestigte Königsstellung, hält das Gleichgewicht und sucht Gegenangriffe, statt lediglich eine Burg fertigzustellen. Ältere Stile wurden neu bewertet, und neue, von KI geprägte Eröffnungen sind in menschlichen Partien beliebt geworden.

### 2. Die KI als unverzichtbares Forschungs- und Trainingswerkzeug
Vom Nachwuchs in der Shoreikai, der Ausbildungsstätte für Profis, bis zu führenden Titelträgern nutzen Shogi-Spieler KI heute regelmäßig für ihr tägliches Training. Nach einer Partie analysieren sie mit KI Fehler und übersehene gute Züge und bereiten sich auf den nächsten Gegner vor. Ob ein Spieler Züge findet, die mit den KI-Bewertungen übereinstimmen, gilt ebenfalls als eines der Maßstäbe für Spielstärke.

### 3. Renaissance der menschlichen Dramatik
Paradoxerweise hat die KI, die nach perfekten Zügen sucht, die Faszination menschlichen Spiels neu ins Blickfeld gerückt. Zeitdruck, psychologische Duelle in schwierigen Momenten und intuitive Züge, die eine KI vielleicht nicht findet, sorgen in Partien zwischen Menschen für Dramatik. Wenn die KI einen vermeintlich besten Zug vorschlägt, können Zuschauer stärker darauf achten, wie ein Mensch denkt und entscheidet.

## 5. Fazit: Shogi und die Zukunft kombinatorischer Intelligenz

Die Beziehung zwischen Shogi und KI ist sowohl eine Geschichte technischer Herausforderungen als auch ein Modell für das Zusammenleben von Menschen und Maschinen. KI ist ein leistungsstarkes Werkzeug zur Erforschung des Spiels, hat Shogis Faszination aber nicht geschmälert. Als neuer Lehrer und Partner beschleunigt KI die Entwicklung der Shogi-Welt.

Die Entwicklung der Shogi-KI kann künftig auch zur Lösung komplexer realer Probleme in Medizin, Finanzwesen und autonomem Fahren beitragen. Die in der begrenzten Welt des Spielbretts entwickelte Intelligenz könnte eines Tages unsere Gesellschaft insgesamt verbessern.
