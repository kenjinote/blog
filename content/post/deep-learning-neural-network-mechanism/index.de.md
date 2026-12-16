---
title: "Wie Deep Learning funktioniert: Lernen und Repräsentationen neuronaler Netze"
description: "Einführung in das Lernen neuronaler Netze, wichtige Architekturen und ihren Rechenbedarf – vom Perzeptron bis zu Transformers."
date: 2026-10-02T02:39:59+09:00
lastmod: "2026-12-02T00:00:00+09:00"
slug: "deep-learning-neural-network-mechanism"
categories: ["technology", "ai"]
tags: ["tech", "deep-learning", "ai", "machine-learning"]
image: "eyecatch.jpg"
---

## Einleitung: Die mechanistische Interpretation von Intelligenz

Das menschliche Gehirn enthält schätzungsweise etwa 86 Milliarden Neuronen. Künstliche neuronale Netze übernehmen zwar einige Bezeichnungen und Ideen aus der Biologie, simulieren aber weder die elektrischen Signale noch den Lernprozess des Gehirns originalgetreu. Beim modernen Deep Learning werden vielmehr parametrisierte Funktionen für datengestützte Aufgaben optimiert, sodass sie nützliche Repräsentationen von Eingaben zu Ausgaben lernen.

Dieser Artikel erklärt, wie neuronale Netze aus Daten Repräsentationen lernen – vom Perzeptron bis zu Transformer-Modellen – und beleuchtet den historischen, mathematischen, technischen und wirtschaftlichen Kontext.

## Kapitel 1: Historischer Hintergrund und die Anfänge der neuronalen Netze

### Die Geburt und die Grenzen des Perzeptrons

Die Geschichte der künstlichen neuronalen Netze reicht bis zum "Perzeptron" zurück, das 1957 von Frank Rosenblatt vorgeschlagen wurde. Das Perzeptron war ein sehr einfacher linearer Klassifikator, der mehrere Eingaben gewichtete und nur feuerte (Ausgabe 1), wenn die Summe einen bestimmten Schwellenwert überschritt. Es war das erste mathematische Modell, das das Verhalten biologischer Neuronen nachahmte, und man erwartete damals, dass es "selbst lernen und schließlich gehen, sprechen und sich selbst reproduzieren würde".

Ein einschichtiges Perzeptron kann jedoch Probleme, die nicht linear trennbar sind, etwa XOR (exklusives Oder), nicht darstellen. Minsky und Papert analysierten solche Grenzen 1969 mathematisch in ihrem Buch *Perceptrons*. Die Stagnation der Forschung an neuronalen Netzen allein diesem Buch zuzuschreiben, wäre eine Vereinfachung; auch Finanzierung, Rechenkapazität und weitere Faktoren spielten eine Rolle.

### Der Durchbruch durch Backpropagation und Multilayering

Ein wichtiges Verfahren zum Trainieren mehrschichtiger Netze ist die Backpropagation. Sie verwendet die Kettenregel, um Fehlergradienten rückwärts zu berechnen. Verwandte Ideen gab es bereits früher, doch Rumelhart, Hinton, Williams und andere zeigten in den 1980er Jahren ihre Wirksamkeit beim Lernen und trugen zu ihrer Verbreitung bei. Netze mit verborgenen Schichten können komplexere nichtlineare Funktionen darstellen als einschichtige Modelle. Praktisches Deep Learning erforderte außerdem Fortschritte bei Daten, Rechenressourcen, Initialisierung und Optimierung.

Dadurch gewannen die Netze an nichtlinearer Ausdruckskraft, und komplexe Mustererkennung wurde möglich. Jedoch wurde die Realisierung von wahrhaftigem "Deep" Learning durch Hürden wie die damalige Rechenleistung von Computern und das Problem des verschwindenden Gradienten (ein Phänomen, bei dem das Lernsignal abnimmt, wenn die Schichten tiefer werden) behindert, und man musste auf weitere Jahrzehnte und die Weiterentwicklung der Hardware warten.

## Kapitel 2: Die mathematischen und physikalischen Grundlagen von Deep Learning

### Aktivierungsfunktionen und die Einführung von Nichtlinearität

Nichtlinearität ist wichtig, damit neuronale Netze komplexe Zusammenhänge darstellen können. Viele Aufgaben mit Bildern, Audio oder Sprache lassen sich nur schwer mit einer einzigen linearen Transformation klassifizieren oder vorhersagen. Aktivierungsfunktionen zwischen den Schichten verleihen dem Netz nichtlineare Ausdruckskraft.

In der Vergangenheit waren Sigmoid- und tanh-Funktionen vorherrschend, aber sie hatten den Nachteil, dass sie das Problem des verschwindenden Gradienten leicht verursachen konnten. Im modernen Deep Learning werden hauptsächlich ReLU (Rectified Linear Unit) und seine Derivate verwendet.

$$ f(x) = \max(0, x) $$

ReLU ist einfach zu berechnen, und für positive Eingaben bleibt ihr Gradient erhalten. Das kann die Optimierung tiefer Netze im Vergleich zu sigmoidbasierten Funktionen erleichtern. ReLU beseitigt jedoch weder verschwindende Gradienten noch andere Trainingsprobleme.

### Verlustfunktion und Gradientenabstieg: Die Erkundung der Energielandschaft

Das Training eines Modells ist im Wesentlichen ein Optimierungsproblem, um die Parameter (Gewichte und Bias) zu finden, die die "Verlustfunktion" (Loss Function) minimieren. Aus einer physikalischen Perspektive betrachtet, kann man dies mit dem Prozess vergleichen, bei dem ein Ball in einer weiten, hochdimensionalen "Energielandschaft" (Energy Landscape) in das tiefste Tal (die optimale Lösung) rollt.

Zu den verbreiteten Verfahren gehören Gradientenabstieg sowie stochastische und Mini-Batch-Varianten. Adaptive Optimierer wie Adam und RMSprop werden ebenfalls häufig eingesetzt. Die Energielandschaft ist eine anschauliche Analogie, doch das tatsächliche Training ist nicht einfach ein rollender Ball und garantiert im Allgemeinen kein globales Optimum.

### Datenrepräsentationen und die Mannigfaltigkeitshypothese (Manifold Hypothesis)

Eine mögliche Erklärung dafür, wie Deep Learning hochdimensionale Daten wie Bilder oder Sprache verarbeitet, ist die Mannigfaltigkeitshypothese. Sie besagt, dass sich zumindest manche realen Beobachtungen nicht gleichmäßig im gesamten hochdimensionalen Raum verteilen, sondern sich nahe niedrigerdimensionalen Strukturen konzentrieren. Sie ist kein für alle Daten gültiger Satz; ihre Anwendbarkeit hängt vom Gebiet und Datensatz ab.

Durch das Stapeln von Schichten transformiert ein neuronales Netz Repräsentationen und kann Merkmale lernen, die sich für einen nachfolgenden Klassifikator eignen. Das Bild eines schrittweisen "Entwirrens" der Mannigfaltigkeit ist eine nützliche Vorstellung, garantiert aber weder ein solches Verhalten in jeder Schicht noch eine stets linear separierbare Endrepräsentation.

## Kapitel 3: Die Evolution von Architekturen und wie die Welt wahrgenommen wird

Deep Learning hat spezialisierte Architekturen entwickelt, die an die Eigenschaften der zu verarbeitenden Daten angepasst sind.

### CNN (Convolutional Neural Networks): Räumliche Wahrnehmung

Das CNN hat in der Bilderkennung eine Revolution herbeigeführt. Dieses Modell, inspiriert von den lokalen rezeptiven Feldern im visuellen Kortex von Lebewesen, extrahiert Merkmale aus Bildern durch das Wiederholen von "Faltungsschichten" (Convolutional Layer) und "Pooling-Schichten" (Pooling Layer).

```mermaid
graph TD
    A["Eingabebild (Pixel)"] -->|"Faltung"| B["Erkennung von Kanten/Konturen (Low-Level-Merkmale)"]
    B -->|"Faltung + Pooling"| C["Erkennung von Texturen/Teilen (Mid-Level-Merkmale)"]
    C -->|"Faltung + Pooling"| D["Erkennung des gesamten Objekts (High-Level-Merkmale)"]
    D -->|"Vollständig verbundene Schicht"| E["Klassifizierung (z.B.: Katze)"]
```

Faltungen sind translationsäquivariant: Eine Verschiebung der Eingabe verschiebt auch die Merkmalskarte. Pooling, Strides und Datenerweiterung können die Robustheit gegenüber Positionsänderungen erhöhen, doch CNNs garantieren im Allgemeinen nicht, ein Objekt an jeder Position identisch zu erkennen. AlexNets deutliche Senkung der Fehlerrate bei der ImageNet Large Scale Visual Recognition Challenge 2012 trug dazu bei, die Aufmerksamkeit auf tiefe CNNs zu lenken.

### RNN und LSTM: Zeitliche Wahrnehmung

Das RNN (Recurrent Neural Network) wurde für sequenzielle Daten wie Audio oder Text entwickelt, bei denen die Reihenfolge wichtig ist. Es speichert frühere Informationen in einem internen Zustand, doch über lange Sequenzen können Gradienten oder Informationen schwer erhalten bleiben. LSTM (Long Short-Term Memory) wurde entwickelt, um dieses Problem abzumildern. Zellzustand und Gates (Forget-, Input- und Output-Gate) steuern, wie Informationen behalten und aktualisiert werden. LSTM beseitigt langfristige Abhängigkeiten nicht vollständig, hat sich aber unter anderem für maschinelle Übersetzung und Spracherkennung bewährt.

### Transformer: Self-Attention und Kontextbeziehungen

Und dann, im Jahr 2017, veränderte sich die Welt mit dem von Google-Forschern veröffentlichten Paper "Attention Is All You Need". Es war das Erscheinen des Transformer-Modells.

Transformer nutzen Self-Attention, um Beziehungen zwischen Positionen einer Sequenz direkt zu berechnen. Der Encoder des ursprünglichen Papers kann über Positionen hinweg parallel rechnen und weitreichende Abhängigkeiten über kurze Pfade darstellen. Ein autoregressiver Decoder maskiert hingegen zukünftige Positionen und erzeugt Tokens nacheinander. Bei standardmäßiger Self-Attention wachsen Rechen- und Speicherbedarf zudem deutlich mit der Sequenzlänge, weshalb lange Eingaben zusätzliche Verfahren erfordern. Das bedeutet nicht, dass ein Modell den Kontext so vollständig wie ein Mensch versteht.

Viele große Sprachmodelle einschließlich der GPT-Serie und manche Bildgenerierungssysteme verwenden Transformer. Nicht jedes hochmoderne KI-System basiert auf dieser Architektur; je nach Aufgabe kommen auch andere Strukturen zum Einsatz.

## Kapitel 4: Die wirtschaftlichen und physikalischen Grundlagen von Deep Learning

### Skalierungsgesetze (Scaling Laws)

Skalierungsgesetze beschreiben Beziehungen, die unter bestimmten Bedingungen und innerhalb untersuchter Bereiche zwischen Modellgröße, Daten, Trainingsaufwand und Verlust annähernd einem Potenzgesetz folgen. Sie bedeuten nicht, dass die Leistung exponentiell wächst, und unterliegen Einschränkungen wie Datenqualität, Trainingsverfahren, Inferenzkosten und verfügbarer Rechenleistung. Spätere Arbeiten untersuchten auch, wie ein festes Rechenbudget zwischen Modellgröße und Trainingsdaten aufzuteilen ist. Skalierung ist eine wichtige Forschungsrichtung, ersetzt aber keine Verbesserungen an Algorithmen oder Daten.

### Computerarchitektur und die Physik der Energie

Deep Learning profitierte von Hardware für parallele Berechnungen wie GPUs und TPUs sowie von Fortschritten bei Speicher, Netzwerken und effizienten Zahlenformaten. Das Training und der Betrieb großer Modelle können viel Rechenleistung und Strom erfordern; Effizienz ist daher ebenfalls wichtig. Quantencomputer und neuromorphe Chips sind Forschungsgebiete, aber keine etablierten praktischen Ersatzlösungen für allgemeines Deep Learning, und ein Wechsel zu ihnen ist nicht zwingend.

## Fazit: KI und unsere Zukunft

Neuronale Netze, die mit dem einfachen mathematischen Modell des Perzeptrons begannen, haben sich zu Systemen entwickelt, die Sprache und Bilder verarbeiten und in vielen Bereichen, auch in der Forschung, eingesetzt werden. Das belegt nicht, dass sie im selben Sinn wie Menschen verstehen oder erschaffen. Deep Learning ist eine technische Grundlage, in der Daten, Mathematik, Software, Rechenhardware und wirtschaftliche Ressourcen zusammenwirken.

Zu verstehen, wie ein KI-System Eingaben verarbeitet, um Vorhersagen oder Ausgaben zu erzeugen, hilft dabei, seine Fähigkeiten und Grenzen einzuschätzen. Es ist auch ein Ausgangspunkt, um Gemeinsamkeiten und Unterschiede zwischen solchen Systemen und menschlicher Intelligenz sorgfältig zu betrachten.

## Literatur

- Azevedo et al., [Equal numbers of neuronal and nonneuronal cells make the human brain an isometrically scaled-up primate brain](https://doi.org/10.1371/journal.pbio.1000047) (2009)
- Rumelhart, Hinton und Williams, [Learning representations by back-propagating errors](https://doi.org/10.1038/323533a0) (1986)
- Glorot, Bordes und Bengio, [Deep Sparse Rectifier Neural Networks](https://proceedings.mlr.press/v15/glorot11a.html) (2011)
- Bengio, Courville und Vincent, [Representation Learning: A Review and New Perspectives](https://arxiv.org/abs/1206.5538) (2013)
- Hochreiter und Schmidhuber, [Long Short-Term Memory](https://doi.org/10.1162/neco.1997.9.8.1735) (1997)
- Krizhevsky, Sutskever und Hinton, [ImageNet Classification with Deep Convolutional Neural Networks](https://proceedings.neurips.cc/paper/2012/hash/c399862d3b9d6b76c8436e924a68c-Abstract.html) (2012)
- Vaswani et al., [Attention Is All You Need](https://arxiv.org/abs/1706.03762) (2017)
- Kaplan et al., [Scaling Laws for Neural Language Models](https://arxiv.org/abs/2001.08361) (2020)
- Hoffmann et al., [Training Compute-Optimal Large Language Models](https://arxiv.org/abs/2203.15556) (2022)
