---
title: "Das Wunder der Physik: Wie LEDs leuchten und die Entwicklung der blauen LED"
description: "Die physikalischen Grundlagen der Lichterzeugung durch LEDs und die mit dem Nobelpreis gewürdigte Entwicklung der blauen LED."
slug: "physics-led-mechanism"
date: "2026-09-23T02:00:00+09:00"
image: eyecatch.jpg
categories:
    - "science"
    - "physics"
tags:
    - "physics"
    - "led"
    - "semiconductor"
    - "nobel-prize"
---

## Einleitung

LEDs (Leuchtdioden) sind aus dem modernen Alltag nicht mehr wegzudenken. Sie leuchten in Ampeln und Lampen und finden sich in den Displays von Smartphones und Fernsehern. Noch vor wenigen Jahrzehnten waren Glühlampen und Leuchtstoffröhren die vorherrschenden Lichtquellen. Mit den LEDs kam es zu einem tiefgreifenden Wandel. Wie kann ein so kleiner Halbleiterchip so hell und effizient leuchten?

Dieser Artikel erklärt den physikalischen Mechanismus, durch den LEDs Licht erzeugen. Außerdem geht es um die bemerkenswerte Entwicklung der blauen LED, die noch als im 20. Jahrhundert unmöglich galt, und um die japanischen Forschenden, die dazu beitrugen.

## 1. Was ist eine LED? Der entscheidende Unterschied zu Glühlampen und Leuchtstoffröhren

Zunächst sehen wir uns an, worin sich eine LED (Light Emitting Diode, Leuchtdiode) von herkömmlichen Leuchtmitteln unterscheidet.

### So funktioniert eine Glühlampe: Wärmestrahlung

Bei der von Edison praktisch nutzbar gemachten Glühlampe fließt Strom durch einen Glühfaden, beispielsweise aus Wolfram. Durch Joulesche Wärme wird er auf etwa 3.000 Grad erhitzt und gibt Licht ab. Dieses physikalische Phänomen heißt Wärmestrahlung (Schwarzkörperstrahlung). Das Licht wirkt warm, doch mehr als 90 Prozent der eingesetzten elektrischen Energie gehen als Wärme verloren. Daher ist die Energieeffizienz sehr gering.

### So funktioniert eine Leuchtstoffröhre: Entladung und Fluoreszenz

Eine Leuchtstoffröhre enthält Quecksilberdampf in einem Glasrohr. Eine hohe Spannung zwischen den Elektroden löst eine elektrische Entladung aus. Dadurch werden Quecksilberatome angeregt und senden ultraviolette Strahlung aus. Ein Leuchtstoff an der Innenseite des Rohrs absorbiert diese Strahlung und wandelt sie in sichtbares Licht um. Es handelt sich also um einen zweistufigen Prozess. Leuchtstoffröhren sind effizienter als Glühlampen, verwenden aber giftiges Quecksilber, brauchen mitunter Zeit zum Einschalten und haben eine vergleichsweise kurze Lebensdauer.

### So funktioniert eine LED: Elektrolumineszenz

Eine LED nutzt den Effekt der Elektrolumineszenz (EL). Sie erzeugt kaum Wärme und wandelt elektrische Energie direkt in Lichtenergie um. Es gibt keinen Glühfaden, der durchbrennen kann, und kein Quecksilber. So erreichen LEDs eine sehr hohe Energieeffizienz und eine lange Lebensdauer, üblicherweise etwa 40.000 Stunden.

## 2. Das Herz der LED: Halbleiterphysik

Um den Mechanismus der Lichterzeugung zu verstehen, braucht man Grundkenntnisse über Halbleiter, wie sie in der Quantenmechanik und Festkörperphysik behandelt werden.

### Was ist ein Halbleiter?

Je nachdem, wie gut elektrischer Strom fließt, unterscheidet man Leiter wie Metalle, Isolatoren wie Glas und Gummi sowie Halbleiter mit Eigenschaften zwischen beiden. Zu den typischen Halbleitermaterialien gehören Silizium (Si) und Germanium (Ge). Am absoluten Nullpunkt (-273,15 °C) leiten diese Stoffe keinen Strom. Bei Raumtemperatur oder wenn Licht auf sie fällt, leiten sie eine kleine Menge Strom.

### Bändermodell und Bandlücke

Nach der quantenmechanischen Bandtheorie bilden die Energiezustände, die Elektronen in einem Kristall einnehmen können, Energiebänder. Das mit Elektronen gefüllte Band heißt Valenzband. Das Band, in dem sich Elektronen frei bewegen und Strom leiten können, heißt Leitungsband.

Für Halbleiter ist der Energieabstand zwischen Valenz- und Leitungsband entscheidend. Er heißt Bandlücke oder verbotene Zone; Elektronen können sich in diesem Energiebereich nicht aufhalten. Damit ein Elektron vom Valenzband ins Leitungsband springt, muss ihm von außen mindestens die Energie der Bandlücke zugeführt werden.

### P- und N-Halbleiter

Reine, intrinsische Halbleiter leiten Strom nur schlecht. Durch die Zugabe kleiner Mengen von Fremdatomen, das sogenannte Dotieren, lassen sich ihre elektrischen Eigenschaften verändern.

- **N-Halbleiter (negativ)**: Gibt man Phosphor oder Arsen (Gruppe 15) zu Silizium (Gruppe 14), bleibt ein Elektron übrig. Dieses freie Elektron trägt negative Ladung und dient als Ladungsträger.
- **P-Halbleiter (positiv)**: Gibt man Bor oder Gallium (Gruppe 13) zu Silizium, fehlt ein Elektron. Es entsteht ein leerer Platz, ein sogenanntes „Loch“. Dieses Loch verhält sich wie ein positiv geladenes Teilchen und dient als Ladungsträger.

## 3. Der Moment der Lichtentstehung: PN-Übergang und Rekombination

Eine LED enthält einen PN-Übergang, der entsteht, wenn ein P-Halbleiter und ein N-Halbleiter miteinander verbunden werden. An diesem Übergang wird Licht erzeugt.

### Was geschieht bei Stromfluss? (Durchlasspolung)

An die P-Seite wird eine positive, an die N-Seite eine negative Spannung angelegt. Das nennt man Durchlasspolung. Elektronen im N-Halbleiter werden vom negativen Anschluss abgestoßen und bewegen sich zum Übergang, der Grenze zwischen P- und N-Bereich. Auch die Löcher im P-Halbleiter werden vom positiven Anschluss abgestoßen und bewegen sich zum Übergang.

```mermaid
graph LR
    Electron["Elektron (N-Halbleiter)"] --> Junction["PN-Übergang (Rekombination)"]
    Hole["Loch (P-Halbleiter)"] --> Junction
    Junction --> Photon["Photon (Lichtemission)"]
```

### Rekombination und Energieabgabe

Am Übergang trifft ein energiereiches Elektron, das sich im Leitungsband bewegt, auf ein Loch – einen energieärmeren freien Platz im Valenzband. Das Elektron fällt in das Loch. Diesen Vorgang nennt man Rekombination.

Beim Übergang von einem höheren in einen niedrigeren Energiezustand wird überschüssige Energie frei. Die Energiedifferenz verlässt das Material als Licht (Photon). Das ist der grundlegende Mechanismus, durch den eine LED leuchtet.

### Die Gleichung, die die Lichtfarbe bestimmt

Die Farbe beziehungsweise Wellenlänge des von einer LED ausgestrahlten Lichts hängt von der Bandlückenenergie ($E_g$) des Halbleiters ab. Sie lässt sich mit dieser wichtigen Gleichung aus Einsteins Lichtquantenhypothese und Plancks Gesetz beschreiben:

$$
E = h \nu = \frac{hc}{\lambda}
$$

Dabei gilt:

- $E$: Bandlückenenergie, angegeben in eV oder Joule (J)
- $h$: Planck-Konstante ($6.626 \times 10^{-34} \text{ J}\cdot\text{s}$)
- $\nu$: Frequenz des Lichts
- $c$: Lichtgeschwindigkeit ($3 \times 10^8 \text{ m/s}$)
- $\lambda$: Wellenlänge des Lichts, die seine Farbe bestimmt

Umgestellt ergibt sich $\lambda = \frac{hc}{E}$. Ein Halbleitermaterial mit größerer Bandlücke (größerem $E$) erzeugt Licht mit kürzerer Wellenlänge, etwa blau oder violett. Bei kleinerer Bandlücke (kleinerem $E$) ist die Wellenlänge größer, etwa bei rotem oder infrarotem Licht.

## 4. Die Hürde des 20. Jahrhunderts: Warum war eine blaue LED so schwer zu entwickeln?

Die Geschichte der LEDs reicht weiter zurück, als man vielleicht denkt: In den 1960er-Jahren wurden nacheinander rote und grüne LEDs erfunden. Sie ließen sich mit Materialien wie GaAsP (Galliumarsenidphosphid) vergleichsweise problemlos entwickeln.

Eine blaue LED war jedoch unverzichtbar, um die drei Grundfarben des Lichts (Rot, Grün und Blau) zu weißem Licht zu mischen oder Vollfarbdisplays herzustellen. Blaues Licht hat eine kurze Wellenlänge und eine hohe Energie. Deshalb musste ein Halbleitermaterial mit einer sehr großen Bandlücke von etwa 2,6 eV oder mehr gefunden werden.

### Drei mögliche Materialien

Damals galten drei Materialien als Kandidaten für blaue Lichtemission:

1. Zinkselenid (ZnSe)
2. Siliziumkarbid (SiC)
3. **Galliumnitrid (GaN)**

Viele Großunternehmen und Forschungseinrichtungen investierten enorme Summen in Zinkselenid, dessen Kristallwachstum vergleichsweise einfach schien. Galliumnitrid hatte zwar die ideale Bandlücke von 3,4 eV, doch hochwertige Kristalle waren außerordentlich schwer herzustellen. Die Schwierigkeiten waren so groß, dass eine blaue LED im 20. Jahrhundert für unmöglich gehalten wurde. GaN hat einen sehr hohen Schmelzpunkt, und es gab kein geeignetes Substrat für sein Wachstum. So entstanden nur minderwertige Kristalle mit stark rissigen Oberflächen.

## 5. Der Durchhaltewillen japanischer Forschender und der Durchbruch

Japanische Forschende nahmen sich der scheinbar unlösbaren Aufgabe an, Galliumnitrid-Kristalle zu züchten. Ihre eigenen Ansätze und ihre Ausdauer veränderten die Geschichte.

### Isamu Akasaki und Hiroshi Amano: die Tieftemperatur-Pufferschicht

Professor Isamu Akasaki von der Universität Nagoya und Hiroshi Amano, damals Doktorand, setzten ihre aufwendige GaN-Forschung fort. 1986 entwickelten sie einen bahnbrechenden Ansatz: Sie ließen GaN nicht direkt auf einem Saphirsubstrat wachsen, sondern legten eine dünne „Pufferschicht“ aus Aluminiumnitrid (AlN) dazwischen. Diese Tieftemperatur-Pufferschicht verringerte die Spannung durch die Gitterfehlanpassung. So gelang ihnen erstmals die Herstellung hochwertiger GaN-Kristalle.

1989 dotierten sie GaN mit Magnesium und bestrahlten es mit einem Elektronenstrahl. Damit gelang ihnen das weltweit erste P-GaN. Zugleich schufen sie die Grundlage für eine blau leuchtende LED mit PN-Übergang.

### Shuji Nakamura: das Zwei-Strom-MOCVD-Verfahren und InGaN

Shuji Nakamura, damals Forscher bei Nichia Corporation, begann unabhängig mit der GaN-Forschung. 1990 entwickelte er selbst eine neuartige Anlage für das „Zwei-Strom-MOCVD-Verfahren“ (metallorganische chemische Gasphasenabscheidung). Dabei wurden die Ausgangsgase von oben und von der Seite auf das Substrat geleitet. So etablierte er ein Verfahren zur Herstellung hochwertiger GaN-Kristalle in großen Mengen.

Nakamura entwickelte außerdem eine Doppelheterostruktur mit InGaN (Indiumgalliumnitrid), bei der Indium (In) in die lichtemittierende Schicht eingebracht wird. 1993 gelang ihm die Vermarktung einer äußerst hellen, praktisch einsetzbaren blauen LED, die weltweit für Aufsehen sorgte.

### Nobelpreis für Physik 2014

Für die Erfindung effizienter blauer Leuchtdioden, die helles und energiesparendes weißes Licht ermöglichten, erhielten Isamu Akasaki, Hiroshi Amano und Shuji Nakamura gemeinsam den Nobelpreis für Physik 2014. In diesem Moment erhellte eine in Japan entwickelte Technologie – von der Grundlagenforschung bis zur praktischen Anwendung – die Welt.

## 6. Die Zukunft, die LEDs eröffnen

Mit der blauen LED waren die drei Grundfarben Rot, Grün und Blau vollständig. Durch ihre Kombination wurde weißes LED-Licht möglich. Damit erhielt die Menschheit nach Tausenden von Jahren erstmals eine völlig neue Lichtquelle.

Heute erzeugt man weißes Licht meist, indem blaues LED-Licht auf einen gelben Leuchtstoff trifft. Diese Methode ist weit verbreitet, von Deckenleuchten zu Hause bis zur Hintergrundbeleuchtung von Smartphones. LEDs benötigen für dieselbe Helligkeit etwa ein Zehntel der elektrischen Energie einer Glühlampe. Damit tragen sie erheblich zur Senkung der weltweiten Kohlendioxidemissionen und zur Lösung von Energieproblemen bei.

UV-LEDs, die ultraviolettes Licht abgeben, werden zunehmend zur Sterilisation und in der Medizin eingesetzt. Infrarot-LEDs finden unter anderem in Sensoren für autonomes Fahren (LiDAR) Anwendung.

## Fazit

LEDs leuchten, weil Elektronen und Löcher rekombinieren und ihre Energiedifferenz als Photonen abgeben – ein besonders elegantes Phänomen der Quantenmechanik. Die Leidenschaft und technische Leistung der japanischen Forschenden, die diese physikalischen Gesetze nutzten und die einst für unmöglich gehaltene blaue LED entwickelten, sind ein wahres modernes Wunder.

Hinter dem Licht, das jeden Abend einen Raum erhellt, wenn wir den Schalter betätigen, stehen die Gesetze des Universums (die Physik) und eine lange Geschichte menschlicher Forschung. Wenn Sie das nächste Mal eine helle LED sehen, denken Sie an den Tanz der Elektronen und Photonen in dieser mikroskopischen Welt.
