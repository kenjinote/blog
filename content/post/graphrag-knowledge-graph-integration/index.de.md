---
slug: graphrag-knowledge-graph-integration
title: "Die Evolution von RAG: GraphRAG und die Integration von Wissensgraphen"
description: 'Eine Technologie, die über die Grenzen der einfachen Vektorsuche hinausgeht. Ein tiefer Einblick in Extraktionsmethoden für semantische Verbindungen mittels Wissensgraphen und die Architektur von GraphRAG.'
categories: ["technology", "software-development"]
tags: ["tech", "ai", "rag", "knowledge-graph", "llm"]
image: eyecatch.jpg
date: 2026-09-27T13:47:00+09:00
---

# Die Evolution von RAG: GraphRAG und die Integration von Wissensgraphen

Mit dem Aufstieg von Large Language Models (LLMs) hat der Bereich der Verarbeitung natürlicher Sprache einen dramatischen Fortschritt gemacht. Dennoch haben LLMs für sich allein genommen noch Herausforderungen, wie etwa "die Unfähigkeit, mit den neuesten Informationen umzugehen, die nicht in den Trainingsdaten enthalten sind" und "die Möglichkeit, Halluzinationen zu verursachen". Eine weithin übernommene Lösung für diese Probleme ist **RAG (Retrieval-Augmented Generation)**.

Herkömmliches RAG stützt sich hauptsächlich auf die "Vektorsuche", bei der Dokumente in Chunks unterteilt, in Vektoren umgewandelt und auf Ähnlichkeit gesucht werden. Bei komplexen Kontexten oder dem Ableiten von Informationen über mehrere Dokumente hinweg stößt die einfache Vektorsuche jedoch an ihre Grenzen. Daher gewinnt **GraphRAG**, welches **Wissensgraphen (Knowledge Graphs)** mit RAG integriert, derzeit stark an Aufmerksamkeit.

In diesem Artikel werden wir im Detail auf die Herausforderungen des herkömmlichen, auf Vektorsuche basierenden RAG eingehen, Methoden zur Extraktion semantischer Verbindungen mithilfe von Wissensgraphen untersuchen und uns tiefgehend mit der Architektur von GraphRAG und Best Practices für seine Implementierung befassen.

---

## 1. Die Grenzen des herkömmlichen, auf Vektorsuche basierenden RAG

### Der Mechanismus und die Vorteile der Vektorsuche

Herkömmliches RAG arbeitet hauptsächlich nach folgendem Ablauf:

1. **Dokumenten-Indizierung**: Unstrukturierte Daten wie unternehmensinterne PDFs, Textdateien und Unternehmens-Wikis werden eingelesen und in Textblöcke (Chunks) einer bestimmten Größe aufgeteilt.
2. **Generierung von Embeddings**: Jeder aufgeteilte Chunk wird mithilfe eines Embedding-Modells in einen Punkt in einem mehrdimensionalen Vektorraum umgewandelt.
3. **Speicherung in einer Vektordatenbank**: Die generierten Vektoren werden zusammen mit dem Originaltext in einer Vektordatenbank (z. B. Pinecone, Milvus, Qdrant) gespeichert.
4. **Suche und Generierung**: Wenn ein Benutzer eine Frage eingibt, wird die Frage ebenfalls vektorisiert. Dann wird die Kosinus-Ähnlichkeit mit den Vektoren in der Datenbank berechnet, um die ähnlichsten Chunks abzurufen. Die abgerufenen Chunks werden als Kontext in den LLM-Prompt eingebettet, um eine Antwort zu generieren.

Dieser Ansatz ist einfach, aber leistungsstark und eignet sich sehr gut, um bestimmte Fakten oder Informationen in einem einzelnen Dokument zu finden.

### Herausforderungen und Grenzen

In realen Produktionsumgebungen beginnt das einfache, auf Vektorsuche basierende RAG jedoch, einige grundlegende Grenzen zu offenbaren.

#### 1. Die Schwierigkeit der "Multi-Hop-Schlussfolgerung", um mehrere Informationen zu integrieren

Stellen wir uns vor, die Frage eines Benutzers ist komplex, wie etwa: "Wie groß ist die Bevölkerung der Stadt, in der sich die Universität befindet, an der der CEO von Unternehmen A seinen Abschluss gemacht hat?" Um diese Frage zu beantworten, sind die folgenden Schritte erforderlich:
- Herausfinden, dass der CEO von Unternehmen A "Taro Yamada" ist.
- Herausfinden, dass die Universität, an der "Taro Yamada" seinen Abschluss gemacht hat, die "Universität Tokio" ist.
- Herausfinden, dass sich die "Universität Tokio" in der Stadt "Tokio" befindet.
- Die Einwohnerzahl von "Tokio" herausfinden.

Während die Vektorsuche Textfragmente finden kann, die semantisch ähnlich dem Begriff "CEO von Unternehmen A" sind, ist es extrem schwierig, Fakten, die über mehrere Dokumente verstreut sind, wie oben in einer Kette (Multi-Hop-Schlussfolgerung) zu verfolgen. Das liegt daran, dass Embeddings lediglich die "semantische Nähe" des Textes als Ganzes darstellen und keine spezifischen logischen Beziehungen zwischen Entitäten bewahren.

#### 2. Der Mangel an globalem Verständnis (Global Understanding)

Bei umfassenden Fragen (Global Queries) über eine große Menge von Dokumenten, etwa "Was sind die Hauptthemen in diesem Datensatz?", kann eine einfache Vektorsuche mit Top-k-Abruf relevante Informationen übersehen. Sie liefert zunächst lokal ähnliche Textstellen, aus denen sich das Gesamtbild nur schwer zusammensetzen lässt. Das bedeutet nicht, dass Vektorsuche grundsätzlich für solche Fragen ungeeignet ist. Microsoft GraphRAG Global Search nutzt dafür einen anderen Ansatz, der Zusammenfassungen von Communities aggregiert ([Dokumentation zu Global Search](https://microsoft.github.io/graphrag/query/global_search/)).

#### 3. Das Dilemma der Chunk-Größe und der Fragmentierung des Kontexts

Bei der Aufteilung von Text in Chunks müssen Größe und Grenzen passend gewählt werden. Zu kleine Chunks können nötigen Kontext abtrennen; zu große Chunks können irrelevante Informationen einbringen und Ergebnisse ungenauer machen. Überlappende Chunks, hierarchische Ansätze und semantische Grenzen können diese Auswirkungen verringern. Welche Methode geeignet ist, hängt von den Dokumenten und den Fragen ab.

---

## 2. Was ist ein Wissensgraph (Knowledge Graph)?

### Grundkonzept des Wissensgraphen

Ein Wissensgraph repräsentiert Entitäten der realen Welt (Menschen, Orte, Organisationen, Konzepte usw.) und die Beziehungen zwischen ihnen als Netzwerkstruktur (Graph).

Wissensgraphen bestehen im Wesentlichen aus "Knoten (Nodes)" und "Kanten (Edges)".
- **Knoten (Node)**: Repräsentiert eine Entität. (z. B. "Steve Jobs", "Apple")
- **Kante (Edge)**: Repräsentiert die Beziehung zwischen Entitäten. (z. B. "gründete", "ist CEO von")

Diese Elemente werden üblicherweise als Triplett von **Subjekt-Prädikat-Objekt (Subject-Predicate-Object)** dargestellt.
(Beispiel: `Steve Jobs (Subject) -- gründete (Predicate) --> Apple (Object)`)

```mermaid
graph LR
    A["Steve Jobs"] -- "gründete" --> B["Apple"]
    B -- "Hauptsitz" --> C["Cupertino"]
    A -- "war CEO von" --> B
```

### Warum benötigt RAG einen Wissensgraphen?

Während die Vektorsuche die "Entfernung im semantischen Raum" misst, modelliert ein Wissensgraph "klare Beziehungen zwischen Fakten". Die Integration von Wissensgraphen in RAG bietet folgende Vorteile:

1. **Explizite Beziehungen nutzen**: Im Graphen extrahierte Beziehungen können als Suchkontext bereitgestellt werden und die Nachverfolgung von Belegen erleichtern. Extraktion oder Graph können jedoch fehlerhaft sein; korrekte Antworten oder weniger Halluzinationen sind nicht garantiert.
2. **Mehrstufiger Abruf**: Sind die benötigten Entitäten und Beziehungen im Graphen enthalten, lassen sich Informationen über mehrere Knoten hinweg abrufen. Die Richtigkeit der abschließenden Schlussfolgerung und Antwort muss separat geprüft werden.
3. **Globale Informationen zusammenfassen**: Microsoft GraphRAG Global Search kann hierarchische Community-Zusammenfassungen aus dem Graphen zusammenführen, um Fragen zu Mustern in einer Dokumentensammlung zu bearbeiten ([Studie zu Microsoft GraphRAG](https://www.microsoft.com/en-us/research/publication/from-local-to-global-a-graph-rag-approach-to-query-focused-summarization/)).

---

## 3. Architektur und Verarbeitungsablauf von GraphRAG

GraphRAG (Graph Retrieval-Augmented Generation) bezeichnet Ansätze, die aus unstrukturiertem Text einen Graphindex erstellen und ihn für Suche und Generierung verwenden. Im Folgenden dient die Microsoft-Implementierung als Beispiel; Extraktion und Suchverfahren unterscheiden sich je nach Implementierung ([GraphRAG-Übersicht](https://microsoft.github.io/graphrag/index/overview/)).

### Phase 1: Indexierungsphase (Indexing Phase)

Der Aufbau eines Graphindex aus unstrukturiertem Text kann eine rechenintensive Phase sein. Aufwand und Kosten hängen unter anderem von Datenmenge und Konfiguration ab.

#### 1.1 Text-Chunking (Text Chunking)
Ähnlich wie beim herkömmlichen RAG werden die Eingabedokumente zunächst in Text-Chunks geeigneter Größe unterteilt.

#### 1.2 Extraktion von Entitäten und Beziehungen (Entity & Relationship Extraction)
Dies ist der Kern von GraphRAG. Ein LLM wird verwendet, um Entitäten (Knoten) und Beziehungen (Kanten) aus jedem Chunk zu extrahieren.
Dem LLM wird ein Prompt wie der folgende gegeben:
"Extrahieren Sie aus dem folgenden Text alle Personen, Organisationen, Orte und Konzepte, identifizieren Sie die Beziehungen zwischen ihnen und geben Sie sie im Format (Source Node, Relationship, Target Node, Description) aus."

Dieser Prozess überführt Informationen aus dem Text in strukturierte Daten. Die Extraktion kann Fehler oder Auslassungen enthalten und benötigt daher je nach Einsatz eine Qualitätsprüfung.

#### 1.3 Graphenkonstruktion und Entitätsauflösung (Graph Construction & Entity Resolution)
Die extrahierten Tripel können zu einem Graphen zusammengeführt werden. Dabei ist die "Entity Resolution (Entitätsauflösung)" wichtig: Namen wie "Apple Inc.", "Apple" und "das Unternehmen" können dieselbe Entität bezeichnen, doch eine automatische Zusammenführung ist nicht immer korrekt und sollte bei Bedarf überprüft werden.

#### 1.4 Community-Erkennung und -Zusammenfassung (Community Detection & Summarization)
Auf den konstruierten Wissensgraphen können Algorithmen wie Leiden oder Louvain angewendet werden, um Gruppen von Knoten (Communities) zu erkennen. Diese Gruppen können Themen oder Schwerpunkte in den Daten sichtbar machen, sind aber von Graph und Einstellungen abhängig.
Ein LLM kann Zusammenfassungen für Communities generieren. In der Microsoft-Implementierung entstehen durch eine hierarchische Organisation Zusammenfassungen unterschiedlicher Granularität. Die Zusammenfassungen sind modellgenerierte Ausgaben und können Fehler enthalten.

```mermaid
graph TD
    A["Raw Documents"] --> B["Chunking"]
    B --> C["LLM Extraction (Entities, Relations, Claims)"]
    C --> D["Knowledge Graph Construction"]
    D --> E["Community Detection (Hierarchical)"]
    E --> F["Community Summarization via LLM"]
    F --> G["Graph Index Ready"]
```

### Phase 2: Abfragephase (Query Phase)

Nachdem der Index erstellt wurde, ist dies die Phase, in der Antworten auf Benutzerfragen generiert werden. Die Microsoft-Implementierung bietet unterschiedliche Suchstrategien (Local Search / Global Search); andere GraphRAG-Implementierungen können davon abweichen.

#### 2.1 Lokale Suche (Local Search)
Geeignet für detaillierte Fragen zu bestimmten Entitäten oder Fakten. (z. B. "Welche Rolle spielte Herr △△ im 〇〇-Vorfall?")

1. **Entitätsidentifikation**: Die Implementierung kann wichtige Entitäten aus der Benutzerfrage ableiten.
2. **Knotenabruf**: Im Graphindex werden Knoten gesucht, die mit diesen Entitäten verbunden sind.
3. **Kontextsammlung**: Je nach Implementierung werden Beziehungen, zugehörige Text-Chunks und Community-Zusammenfassungen gesammelt.
4. **Antwortgenerierung**: Der gesammelte Kontext kann dem LLM zur Antwortgenerierung übergeben werden. Die Antwort muss anhand der Quellen geprüft werden.

#### 2.2 Globale Suche (Global Search)
Geeignet für breite, zusammenfassende Fragen, die sich über den gesamten Datensatz erstrecken. (z. B. "Fassen Sie die Hauptthemen und Konflikte dieses Datensatzes zusammen.")

1. **Community-Zusammenfassungen verarbeiten**: Bei Microsoft GraphRAG Global Search bewertet ein LLM Community-Zusammenfassungen hinsichtlich ihrer Relevanz; die Verarbeitung kann parallel erfolgen.
2. **Zwischenantworten generieren**: Aus relevanten Zusammenfassungen werden Zwischenantworten erstellt.
3. **Antwort zusammenführen**: Zwischenantworten werden zu einer abschließenden Antwort zusammengeführt. Das Verfahren ähnelt MapReduce, garantiert aber weder Vollständigkeit noch Richtigkeit.

---

## 4. Fortgeschrittene Techniken und Herausforderungen bei der GraphRAG-Implementierung

Um GraphRAG in einer Produktionsumgebung erfolgreich einzusetzen, müssen einige technische Hürden überwunden werden.

### Verbesserung der Extraktionsgenauigkeit und Kostenoptimierung

Bei der Indexierung kann die LLM-gestützte Extraktion je nach Datenmenge und Konfiguration viele Tokens und entsprechende API-Kosten verursachen.
- **Modellauswahl**: Kleinere oder auf bestimmte Aufgaben zugeschnittene Modelle können Kosten oder Laufzeit senken. Auswahl und Qualität sollten anhand von Aufgaben, Sprachen und Betriebsbedingungen geprüft werden; ein Modell ist nicht immer optimal.
- **Schema definieren**: Vorgegebene Entitäts- und Beziehungstypen können die Ausgabe vereinheitlichen. Ein Schema allein garantiert keine korrekte Extraktion.

### Hybrider Ansatz (Vector + Graph)

Vektor- und Graphsuche können kombiniert werden. Ob eine **Hybridsuche** geeignet ist, hängt von Fragetyp, Daten, Kosten und Latenzanforderungen ab.

1. Für eine Benutzerfrage ruft die herkömmliche Vektorsuche relevante Chunks ab.
2. Gleichzeitig ruft die lokale Suche von GraphRAG relevante Graphen-Substrukturen ab.
3. Beide Kontexte werden integriert und dem LLM präsentiert.

Vektorsuche kann semantisch relevante Texte finden; Graphsuche kann im Index dargestellte Entitäten und Beziehungen verfolgen. Die Kombination kann die Suche ergänzen, doch die Qualität hängt vom Index und der Konfiguration beider Verfahren ab.

### Auswahl einer Property-Graph-Datenbank

Die Datenbank zum Speichern und Abfragen eines Wissensgraphen sollte nach Datenmodell, Abfragesprache, Umfang, Integration mit Vektorsuche und Betriebsanforderungen ausgewählt werden. Mögliche Optionen sind Neo4j, NebulaGraph, ArangoDB oder PostgreSQL-Konfigurationen mit Apache AGE beziehungsweise pgvector. Funktionen und unterstützte Versionen sollten vor der Einführung geprüft werden.

---

## 5. Zusammenfassung und zukünftige Perspektiven

Herkömmliches vektorgestütztes RAG kann bei der Suche über mehrere Dokumente und bei Zusammenfassungen eines gesamten Datensatzes an Grenzen stoßen. GraphRAG nutzt Graphindizes oder Community-Zusammenfassungen und kann bei solchen Fragen helfen; korrekte Antworten oder eine Verringerung von Halluzinationen sind jedoch nicht garantiert.

Herausforderungen sind unter anderem Indexierungskosten, Qualität der Entitätsextraktion und laufende Wartung. Ob GraphRAG geeignet ist und sich weiter verbreitet, hängt vom Anwendungsfall und den Betriebsanforderungen ab; es wird nicht zwangsläufig zur Standardarchitektur für alle RAG-Systeme.

Von der einfachen "Textsuche" zur "Erkundung von Wissensnetzwerken". Die neuen Möglichkeiten für RAG, die durch GraphRAG eröffnet werden, lassen auch weiterhin Großes erwarten.
