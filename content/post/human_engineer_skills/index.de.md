---
title: "Die 'menschlichen Ingenieurfähigkeiten', die im Zeitalter der KI-Codegenerierung gefragt sind"
slug: "human-engineer-skills-ai-era"
date: "2026-09-12T12:00:00+09:00"
image: "img/eyecatch.jpg"
math: true
mermaid: true
categories: ["career", "ai", "software-engineering"]
tags: ["Generative AI", "DDD", "Architecture", "Future of Work"]
---

# [Die 'menschlichen Ingenieurfähigkeiten', die im Zeitalter der KI-Codegenerierung gefragt sind](https://kenji.blog/de/p/human_engineer_skills/)

In den letzten Jahren hat sich die Landschaft der Softwareentwicklung durch die rasante Entwicklung generativer KI (Generative AI) und großer Sprachmodelle ([LLM](https://kenji.blog/de/p/large-language-models-llm-transformer-prompt-engineering/)) dramatisch verändert. Die tägliche Nutzung von GitHub Copilot und verschiedenen KI-Programmierassistenten ist zur Normalität geworden. Das Phänomen, dass „KI sofort Code generiert, wenn man Anweisungen in natürlicher Sprache gibt“, ist nicht länger Zukunftsmusik aus Science-Fiction, sondern heutige Realität.

In einer solchen Zeit ist es nur natürlich, dass viele Ingenieure die Sorge hegen, „ihre Arbeit könnte von KI übernommen werden“. Tatsächlich werden „bloße Programmierarbeiten (Typing Code)“ wie die Erstellung von Boilerplates für routinemäßige CRUD-Anwendungen, die Implementierung einfacher Algorithmen oder das Aufrufen von APIs bekannter Bibliotheken schnell zur Standardware (Commodity).

Die Essenz der Softwareentwicklung besteht jedoch nicht darin, „Code einzutippen“. Es geht darum, geschäftliche Herausforderungen durch Technologie zu lösen und skalierbare, wartbare Systeme zu entwickeln. In diesem Artikel werden die „menschlichen Ingenieurfähigkeiten“, deren Wert im Zeitalter der KI-Codegenerierung noch steigt, aus den Perspektiven der technischen Grenzen von LLMs, des Domain-Driven Design (DDD), der Systemarchitektur und des Debuggings verteilter Systeme äußerst detailliert und technisch tiefgehend untersucht.

---

## 1. Die strukturellen Grenzen von [Large Language Models](https://kenji.blog/de/p/large-language-models-llm-transformer-prompt-engineering/) (LLM) verstehen

Um die Fähigkeiten von KI richtig bewerten zu können und herauszufinden, in welchen Bereichen Menschen einen Mehrwert bieten sollten, müssen wir zunächst die strukturellen Grenzen von KI (insbesondere LLMs) aus einer mathematischen und architektonischen Perspektive verstehen.

### 1.1 Die Grenzen von Rechenaufwand und Kontext in der [Transformer](https://kenji.blog/de/p/large-language-models-llm-transformer-prompt-engineering/)-Architektur

Die meisten heutigen LLMs basieren auf der „Transformer“-Architektur, die 2017 von Google vorgestellt wurde. Der Kern des Transformers liegt im „Self-Attention-Mechanismus“. Dieser Mechanismus berechnet, wie stark jedes Token in einer Eingabesequenz mit allen anderen Token in Beziehung steht.

Die Formel für diese Attention-Berechnung lautet wie folgt:

$$ \text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V $$

Hierbei sind $Q$ (Query), $K$ (Key) und $V$ (Value) lineare Transformationen der Eingabesequenz, und $d_k$ ist die Dimension der Keys.
Bei standardmäßiger dichter Self-Attention benötigt die Multiplikation $QK^T$ Rechenaufwand der Ordnung $O(N^2 \cdot d)$. Wird die $N \times N$-Matrix der Attention-Scores vollständig materialisiert, benötigt sie Speicher der Ordnung $O(N^2)$. Der Speicherbedarf hängt von der Implementierung ab; manche Algorithmen speichern diese Matrix nicht vollständig.

$$ \text{Complexity} = O(N^2 \cdot d) $$

[FlashAttention](https://arxiv.org/abs/2205.14135) reduziert durch Kachelung den Datentransfer zwischen GPU-Speicherebenen; der Rechenaufwand dichter Attention bleibt quadratisch zur Sequenzlänge. Sparse Attention kann den Aufwand durch eingeschränkte Interaktionen reduzieren. [Mamba](https://arxiv.org/abs/2312.00752) ist eine eigenständige Architektur mit selektiven State-Space-Modellen und linearer Skalierung mit der Sequenzlänge in der untersuchten Implementierung; ein Vergleich hängt von Aufgabe und Ressourcen ab.

Einige Tests zur Suche und Beantwortung von Fragen in langen Kontexten zeigen, dass die Leistung mancher Modelle von der Position relevanter Informationen abhängt: Sie kann höher sein, wenn Informationen am Anfang oder Ende stehen, und sinken, wenn sie in der Mitte stehen ([Studie Lost in the Middle](https://aclanthology.org/2024.tacl-1.9/)). Das bedeutet nicht, dass jedes Modell bei jeder Aufgabe mittlere Inhalte ignoriert.

### 1.2 Eigenschaften von probabilistischen generativen Modellen und „Halluzinationen“

Autoregressive große Sprachmodelle schätzen auf Grundlage des bisherigen Kontexts eine Wahrscheinlichkeitsverteilung für das nächste Token. Das Decoding-Verfahren bestimmt, ob das wahrscheinlichste Token ausgewählt oder ein Token gezogen wird; daher ist das Token mit der höchsten Wahrscheinlichkeit nicht immer die Ausgabe.

$$ P(w_t | w_{1:t-1}) = \text{softmax}(W \cdot h_t) $$

Modelle lernen Muster und Repräsentationen aus Trainingsdaten, doch das garantiert weder die Richtigkeit jeder Antwort noch eine verlässliche und aktuelle Grundlage. Sie können plausibel wirkenden, aber falschen Text oder Code erzeugen; das wird häufig als Halluzination bezeichnet. Ursachen sind nicht auf Wort-Kookkurrenzen beschränkt, sondern können auch Daten, Kontext, Decoding und Bewertung umfassen.
Beispiele sind Aufrufe nicht vorhandener Bibliotheksfunktionen oder inkompatible Typen. Solche Ausgaben müssen anhand der Dokumentation und durch Tests geprüft werden; sie sind keine zwangsläufige Folge eines einzigen Generierungsmechanismus.

### 1.3 Fehlen von Real-World Grounding

KI erhält physische Einschränkungen sowie geschäfts- und umgebungsspezifische Informationen nicht automatisch. Wie sich etwa eine Verzögerung bei der Zahlungsabwicklung auf Conversions oder ein nächtlicher Batchlauf in einer Legacy-Datenbank auf Transaktionen auswirkt, lässt sich ohne verlässliche Messdaten und Betriebskontext nicht zuverlässig beurteilen.

KI kann sowohl bei der Codegenerierung als auch bei Systementwurfsaufgaben unterstützen. Ihr Nutzen hängt vom verfügbaren Kontext, den Werkzeugen und dem Arbeitsablauf ab. Bei unklaren Anforderungen oder geschäftlichen und betrieblichen Rahmenbedingungen müssen Ingenieurinnen und Ingenieure Anforderungen ermitteln, Vorschläge prüfen und die Verantwortung für Entscheidungen übernehmen.

---

## 2. Menschliche Fähigkeit ①: Extrahieren des „wahren Problems“ aus vagen Anforderungen

Die größte Herausforderung in der Softwareentwicklung besteht nicht im Schreiben von Code selbst.
Frederick Brooks, Autor des Software-Engineering-Klassikers „The Mythical Man-Month“, stellte fest:

> "The hardest single part of building a software system is deciding precisely what to build."
> (Der schwierigste einzelne Teil bei der Konstruktion eines Softwaresystems besteht darin, genau zu entscheiden, was gebaut werden soll.)

Nicht-technische Stakeholder (Management, Vertriebsabteilungen, Kunden) sind oft nicht in der Lage zu artikulieren, was sie wirklich wollen. Äußerst vage und widersprüchliche Anforderungen wie „Ich möchte, dass Sie KI einsetzen, um ein System zu entwickeln, das den Umsatz steigert“ oder „Ich möchte einen Bildschirm, bei dem mit einem Knopfdruck alles automatisch erledigt wird“ gehören zum Alltag.

Wenn man einer KI den Prompt „Schreibe Code für ein System, das den Umsatz steigert“ gibt, wird kein brauchbares System dabei herauskommen. Von Ingenieuren wird folgender Prozess erwartet:

1. **Tiefe Analyse der Domäne**: Durch Dialog das „wahre Geschäftsproblem“ hinter den Worten der Stakeholder herausfinden.
2. **Definition des Anforderungsbereichs (Scope)**: Technische Machbarkeit und Kosten (ROI) abwägen und entscheiden, „was nicht getan wird“.
3. **Formalisierung von Spezifikationen**: Vage Anforderungen in klare, logische Einschränkungen (Prompts oder Architekturdiagramme) umwandeln, die von der KI verstanden werden können.

Die Kommunikation mit Stakeholdern und das Verständnis ihres Kontexts bleiben wichtig. KI-Werkzeuge können Informationen zusammenfassen und Fragen formulieren; das Verständnis der Anforderungen muss dennoch geprüft und Entscheidungen müssen mit den Verantwortlichen abgestimmt werden.

## 3. Menschliche Fähigkeit ②: Domain-Driven Design (DDD) und Modellierung

Domain-Driven Design (DDD) ist ein Ansatz zur Modellierung von Software und kann hilfreich sein, wenn Fachregeln oder Teamgrenzen komplex sind. Klare Grenzen ordnen Anforderungen, die KI-Werkzeuge umsetzen können, garantieren aber keinen korrekten Code.

### 3.1 Definition der allgegenwärtigen Sprache (Ubiquitous Language)

Unterschiedliche Bedeutungen eines Begriffs bei Beteiligten können zu widersprüchlichen Anforderungen führen – unabhängig davon, ob ein Mensch oder ein KI-Werkzeug sie umsetzt. „Nutzer“ kann im Marketing einen Lead und im Support ein vertraglich gebundenes Konto meinen.

In DDD wird eine gemeinsame Sprache innerhalb jedes Bounded Context gemeinsam entwickelt. Ein einziges Vokabular für das gesamte System ist nicht immer sinnvoll, wenn Fachbegriffe je Kontext etwas anderes bedeuten. Begriffe werden dokumentiert und in Modellen, Code und KI-Anweisungen konsistent verwendet.

### 3.2 Entwurf von Kontextgrenzen (Bounded Context)

Ein großes System in einem einzigen Modell abzubilden, kann schwierig werden, wenn sich Fachregeln unterscheiden. DDD teilt Modelle in Bounded Contexts mit klaren Grenzen auf. So kann sich das Konzept „Produkt“ im Katalog in Eigenschaften und Verhalten vom Produkt in der Bestandsverwaltung unterscheiden.

Klare Grenzen und Anforderungen geben einem KI-Werkzeug einen engeren, relevanteren Kontext, garantieren aber keinen korrekten Code. Tests, Design-Reviews und die Prüfung der Geschäftsanforderungen bleiben notwendig.

```mermaid
flowchart TD
    A["Geschäftsanforderungen / Stakeholder-Wünsche"] --> B["Domain-Driven Design (Rolle des Menschen)"]
    B --> C["Definition von Kontextgrenzen"]
    B --> D["Definition der allgegenwärtigen Sprache"]
    C --> E["Prompteingabe an KI / Codegenerierung"]
    D --> E
    E --> F["Code-Review / Überprüfung der Architekturvalidität"]
    F --> G["Systembereitstellung und Betriebsüberwachung"]
    
    style B fill:#f9f,stroke:#333,stroke-width:2px
    style C fill:#f9f,stroke:#333,stroke-width:2px
    style D fill:#f9f,stroke:#333,stroke-width:2px
```

Eine KI-Aufgabe auf einen Bounded Context mit klaren Anforderungen zu begrenzen, kann für bestimmte Arbeiten hilfreich sein. Das Vorgehen sollte zum System und Team passen; Ergebnisse sind zu prüfen, statt dies als allgemeine Regel für jede Softwareentwicklung anzunehmen.

---

Der Entwurf verteilter Systeme erfordert die Betrachtung des Zusammenspiels von Teilausfällen, Partitionen, Wiederholungen und Datenkonsistenz. KI-Werkzeuge können Analyse und Implementierung unterstützen; Ergebnisse müssen jedoch gegen die Systemanforderungen geprüft werden.

### 4.1 CAP-Theorem und Kompromissentscheidungen

Das CAP-Theorem bedeutet nicht, dass ein System jederzeit beliebige zwei von drei Eigenschaften auswählen kann. In der Formalisierung von Gilbert und Lynch kann ein Dienst während einer Netzwerkpartition weder linearisierbare Konsistenz noch Verfügbarkeit zugleich garantieren. Verfügbarkeit bedeutet hier, dass jede Anfrage an einen nicht ausgefallenen Knoten eine Antwort erhält. Partitionstoleranz beschreibt den Betrieb bei verzögerter oder verlorener Kommunikation zwischen Knotengruppen.

- **Consistency (Konsistenz)**: Lese- und Schreibvorgänge entsprechen einer gültigen sequentiellen Ausführung (Linearizierbarkeit)
- **Availability (Verfügbarkeit)**: Anfragen an nicht ausgefallene Knoten erhalten auch während einer Partition eine Antwort
- **Partition Tolerance (Partitionstoleranz)**: Das System hat ein definiertes Verhalten, obwohl Kommunikation zwischen Knoten verzögert wird oder ausfällt

KI kann Optionen vergleichen und Risiken sichtbar machen. Die Entscheidung, welche Risiken akzeptabel sind, erfordert jedoch klare Geschäftskriterien und eine verantwortliche Person. Werkzeuge sollten diese Entscheidung unterstützen, nicht Prüfung und Verantwortung ersetzen.

### 4.2 Asynchrone Kommunikation und [Eventual Consistency](https://kenji.blog/de/p/cap-theorem-distributed-systems-tradeoff/)

In verteilten Systemen sind synchrone Anfrage-Antwort-Kommunikation wie REST und asynchrone Ereignisse über Nachrichtenwarteschlangen mögliche Optionen. Größere Systeme müssen nicht automatisch zu asynchroner Kommunikation wechseln; entscheidend sind Latenz, Fehlerverhalten, Wiederholungen, Reihenfolge und Betriebsaufwand.
Asynchrone Systeme müssen möglicherweise Eventual Consistency zwischen Diensten behandeln. Muster wie Saga und CQRS können bei bestimmten Problemen helfen, erhöhen aber die Komplexität und sollten nur bei konkretem Bedarf eingesetzt werden.

```mermaid
flowchart LR
    Client["Client"] --> API["API Gateway"]
    API --> Order["Bestellservice (Kontext)"]
    Order -. Asynchrones Ereignis (Kafka) .-> Inventory["Bestandsservice"]
    Order -. Asynchrones Ereignis (Kafka) .-> Payment["Zahlungsservice"]
    
    Inventory --> DB1["Bestands-DB"]
    Payment --> DB2["Zahlungs-DB"]
    Order --> DB3["Bestell-DB"]
```

Dies ist ein vereinfachtes Beispiel für eine ereignisgesteuerte Aufteilung. Zustellgarantien, der Umgang mit Duplikaten, Reihenfolge, die Abstimmung zwischen Datenbankänderungen und Ereignisveröffentlichung sowie kompensierende Maßnahmen müssen separat entworfen werden.

---

## 5. Menschliche Fähigkeit ④: Debugging komplexer Systeme und Fehlerbehebung

Mit wachsendem Umfang KI-generierten Codes kann es je nach Entwicklungsprozessen und Systemkomplexität schwieriger werden, jede Änderung vollständig zu verstehen und zu prüfen. Die Untersuchung und Behebung von Störungen gehört zur Softwareentwicklung: Ingenieurinnen und Ingenieure grenzen Ursachen ein, bewerten Auswirkungen und entscheiden über Maßnahmen.

### 5.1 Design der Observability (Beobachtbarkeit)

In einer Microservice-Umgebung kann eine Anfrage mehrere Dienste durchlaufen. Einzelne Logs reichen deshalb nicht immer aus, um Verzögerungen oder Fehler zu verstehen. Korrelationskennungen und verteilte Traces helfen, Ereignisse über Dienste hinweg zu verknüpfen.
Logs, Metriken und Traces werden häufig als drei wichtige Observability-Signale beschrieben, sind aber keine abschließende Liste. OpenTelemetry unterstützt die Erzeugung, Erfassung und den Export von Telemetriedaten; Speicherung und Darstellung übernehmen andere Werkzeuge. Die Instrumentierung sollte zu Betriebsfragen, Datenschutz und Kosten passen.

### 5.2 Umgebungsabhängige Bugs und Chaos Engineering

Statische Analyse allein erkennt solche Laufzeitprobleme möglicherweise nicht; wichtig sind zusätzlich Telemetriedaten aus dem Betrieb sowie reproduzierbare Tests oder Lasttests.

Chaos Engineering legt messbare Kennzahlen für das normale Verhalten fest, führt kontrollierte Störungen wie Ausfälle oder Verzögerungen ein und vergleicht das beobachtete Verhalten mit einer Hypothese, um Schwachstellen aufzudecken. Experimente sollten überwacht und in ihrer Auswirkung begrenzt werden ([Prinzipien](https://principlesofchaos.org/)).

Ein KI-Agent kann mit geeigneten Werkzeugen und begrenzten Berechtigungen bei der Analyse von Telemetriedaten oder bei eingeschränkten Diagnosen helfen. Produktionszugriff sollte auf das nötige Minimum beschränkt, menschlich freigegeben und auditierbar sein.
Kenntnisse auf niedriger Ebene und hypothesengeleitete Untersuchungen können bei manchen Störungen helfen; welche Fachkenntnisse erforderlich sind, hängt jedoch vom System und der Art des Fehlers ab.

---

## 6. Der Beitrag von Ingenieurinnen und Ingenieuren und ihre Zeiteinteilung im KI-Zeitalter

Der Wert von Ingenieurinnen und Ingenieuren und ihre Zeitverteilung im KI-Zeitalter lassen sich nicht durch eine allgemeingültige Formel oder feste Prozentwerte beschreiben. Sie hängen von Rolle, Aufgaben, Werkzeugen und Arbeitsweise der Organisation ab. Wichtig ist die Verbindung von Fachwissen, Anforderungsklärung, Entwurf, Implementierung und Prüfung sowie die Verantwortung für Ergebnisse, zu denen KI-Werkzeuge beitragen.

Wenn wiederkehrende Programmierarbeit weniger Zeit beansprucht, kann mehr Zeit für Anforderungen, Entwurf, Code-Reviews, Sicherheitsprüfungen und Betrieb verfügbar werden. Dafür gibt es jedoch keine allgemeingültigen Anteile; sie müssen je Organisation und Projekt gemessen werden.

## 7. Fazit: Die Welle reiten, anstatt die Evolution abzulehnen

Wie sich KI-gestützte Codegenerierung auswirkt, hängt von Rolle, Werkzeugen und Arbeitsweise ab. Sie kann manche Implementierungsaufgaben beschleunigen, beseitigt aber nicht die Notwendigkeit, Probleme zu verstehen, Anforderungen zu klären, Systeme zu entwerfen, Code zu prüfen und Systeme sicher zu betreiben. KI sollte als Hilfsmittel eingesetzt werden; ihre Wirkung sollte in jedem Team und Projekt gemessen werden, statt eine feste Produktivitätssteigerung anzunehmen.

Fachwissen, Entwurf, Tests, Reviews und Betrieb bleiben praktische Fähigkeiten. Berufliche Weiterentwicklung verbindet diese Fähigkeiten mit neuen Werkzeugen, überprüft deren Ergebnisse und übernimmt Verantwortung dafür.

