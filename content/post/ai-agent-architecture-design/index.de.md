---
title: "Die Tiefen des KI-Agenten-Architekturdesigns: Vom Prompting bis zum autonomen Multi-Agenten-System"
description: "Ein umfassender Leitfaden zum Aufbau von KI-Systemen der nächsten Generation: Die Evolution von KI-Agenten, das ReAct-Muster, Plan-and-Solve, Speichermechanismen, Reflexion und Multi-Agenten-Systeme."
date: 2026-09-25T23:13:32+09:00
slug: ai-agent-architecture-design
categories: ["technology", "software-development"]
tags: ["tech", "ai", "agent", "architecture", "design"]
image: eyecatch.jpg
---

# Die Tiefen des KI-Agenten-Architekturdesigns: Vom Prompting bis zum autonomen Multi-Agenten-System

LLM-basierte Agenten sind ein aktives Forschungs- und Entwicklungsfeld. Systeme kombinieren Werkzeugnutzung, Zustand, Planung und Bewertung, doch der Autonomiegrad hängt von Aufgabe und Berechtigungen ab; menschliche Freigaben können vorgesehen sein.

Dieser Artikel stellt verbreitete Entwurfsmuster vor. Sie sind Optionen und keine Architektur, die für jede Aufgabe passt.

## 1. Vom Prompting zu agentischen Systemen

Frühe LLM-Anwendungen erzeugten mit Zero-Shot- oder Few-Shot-Prompts meist Text zu einer einzelnen Eingabe. Ein einfaches Setup ohne Werkzeugaufrufe oder Zustand kann mehrstufige Abläufe nicht eigenständig fortsetzen.

*   **Verlust des Kontexts und mangelndes langfristiges Schlussfolgern**: Da die Interaktion mit einer einzigen Eingabe und Ausgabe abgeschlossen war, war es bei komplexen, mehrstufigen Aufgaben schwierig, basierend auf früheren Schritten kohärent zu schlussfolgern.
* **Unzureichende Faktenprüfung**: Ohne Abgleich mit externen Quellen kann ein Modell falsche Inhalte überzeugend formulieren. Suche, Tools, Prüfungen und menschliche Kontrolle können das Risiko senken, aber Fehler nicht vollständig ausschließen.
*   **Fehlende Handlungsfähigkeit**: Es gab keine Möglichkeit, aktiv mit der digitalen Welt (APIs, Dateisysteme, Datenbanken) zu interagieren.

Das Konzept des "Agenten" entstand, um diese Probleme zu lösen. Agenten behandeln das LLM nicht nur als "Textgenerator", sondern als das "Gehirn (Inferenz-Engine) des Systems".

### Grundlegende Bausteine der Agentenarchitektur

Ein typischer autonomer KI-Agent besteht aus den folgenden Kernkomponenten:

1.  **Profil / Persona**: Definiert die Rolle, den Zweck und die Einschränkungen des Agenten.
2.  **Planungsmodul (Planning Module)**: Zerlegt Aufgaben in Teilaufgaben und formuliert Ausführungsschritte.
3.  **Speichersystem (Memory System)**: Verwaltet das Kurzzeitgedächtnis (im Kontextfenster) und das Langzeitgedächtnis (in externen Datenbanken) und sammelt Erfahrungen.
4.  **Werkzeuge / Aktionen (Tools / Actions)**: Schnittstellen zur Interaktion mit der Umgebung, wie API-Aufrufe, Codeausführung und Websuchen.
5.  **Reflexionsmodul (Reflection Module)**: Ein Mechanismus zur Selbstreflexion, der die Ausführungsergebnisse bewertet und den Plan bei Bedarf anpasst.

Die Kunst des Architekturdesigns liegt darin, wie diese Komponenten integriert und koordiniert werden.

## 2. Integration von Schlussfolgern und Handeln: Grundlagen und Praxis des ReAct-Musters

Eines der wichtigsten Paradigmen, das die Grundlage von KI-Agenten bildet, ist das "ReAct (Reasoning and Acting)"-Muster. Dieser Ansatz, der von Forschern der Princeton University und von Google Research vorgeschlagen wurde, ermöglicht es Agenten, komplexe Aufgaben zu lösen, indem sie zwischen "Denken (Thought)" und "Handeln (Action)" abwechseln.

### Der ReAct-Wirkungsmechanismus

Die ReAct-Schleife verläuft typischerweise im folgenden Zyklus:

1.  **Thought (Gedanke)**: Das LLM analysiert in natürlicher Sprache die aktuelle Situation und leitet ab, was als Nächstes zu tun ist.
2.  **Action (Aktion)**: Basierend auf der Schlussfolgerung wählt das LLM ein verfügbares Werkzeug (z. B. Websuche, Taschenrechner, API) aus und führt es mit den angegebenen Argumenten aus.
3.  **Observation (Beobachtung)**: Das Modell erhält das Ausführungsergebnis des Werkzeugs vom System.

```mermaid
graph TD
    A["Task Input"] --> B["Thought: Analyze situation"]
    B --> C["Action: Select Tool & Execute"]
    C --> D["Observation: Get Tool Result"]
    D --> E{"Is Task Complete?"}
    E -- "No" --> B
    E -- "Yes" --> F["Final Answer"]
```

### Vorteile und Grenzen von ReAct

**Vorteile:**
*   **Ablauf prüfen**: Aufzeichnungen von Thought, Action und Observation helfen, den Ablauf zu untersuchen. Sie garantieren jedoch weder eine getreue Erklärung interner Schlussfolgerungen noch vollständige Transparenz.
*   **Anpassungsfähigkeit an die Umgebung**: Da der nächste Gedanke auf den Ergebnissen der Aktion (Beobachtung) basiert, kann das System flexibel auf unerwartete Fehler oder dynamische Umgebungsänderungen reagieren.

**Grenzen:**
*   **Erhöhter Token-Verbrauch**: Bei jedem Durchlauf der Schleife muss die bisherige Historie (Gedanke, Aktion, Beobachtung) in den Kontext aufgenommen werden, was das Kontextfenster schnell erschöpft.
*   **Kurzsichtige Schleifen**: Es besteht das Risiko, sich in "Endlosschleifen" zu verfangen, in denen der Agent das Gesamtziel aus den Augen verliert und dieselbe Aktion wiederholt, weil er sich zu sehr auf die unmittelbare Aufgabe konzentriert.

Um diese "kurzsichtige Schleife" zu überwinden, wurde der "Plan-and-Solve"-Ansatz eingeführt, der im nächsten Abschnitt erläutert wird.

## 3. Die Gesamtperspektive einnehmen: Der Plan-and-Solve-Ansatz

ReAct bestimmt den nächsten Schritt anhand der Handlungsergebnisse; Plan-and-Solve plant Teilschritte im Voraus. Das kann bei abhängigen mehrstufigen Aufgaben helfen, verursacht aber Planungsaufwand und erfordert bei Änderungen oft eine Aktualisierung.

### Der Plan-and-Solve-Prozess

Diese Architektur teilt das System im Wesentlichen in einen "Planer (Planner)" und einen "Ausführer (Executor)" auf.

1.  **Planning (Planungsphase)**:
    *   Der Planer nimmt die Anfrage des Benutzers entgegen und zerlegt sie in mehrere unabhängige oder voneinander abhängige Teilaufgaben.
    *   Die Ausführungsreihenfolge der Aufgaben kann auch in Form eines DAG (Directed Acyclic Graph) bestimmt werden.
2.  **Solving/Executing (Ausführungsphase)**:
    *   Der Executor bearbeitet jede Teilaufgabe nacheinander (oder parallel).
    *   Der Executor selbst fungiert hier oft als kleiner ReAct-Agent.

```mermaid
graph TD
    A["User Request"] --> B["Planner Agent"]
    B --> C["Subtask 1"]
    B --> D["Subtask 2"]
    B --> E["Subtask 3"]
    C --> F["Executor Agent"]
    D --> F
    E --> F
    F --> G["Synthesizer Agent"]
    G --> H["Final Output"]
```

### Die Bedeutung der dynamischen Planänderung (Replanning)

In der realen Welt laufen Aufgaben oft nicht wie im Voraus geplant ab. Zum Beispiel kann das Ergebnis einer Websuche in Teilaufgabe 1 dazu führen, dass die in Teilaufgabe 2 geplante Verarbeitung unnötig wird oder ein völlig neuer Ansatz erforderlich ist.

Daher beinhalten fortschrittliche Plan-and-Solve-Architekturen einen Mechanismus zur **dynamischen Anpassung des verbleibenden Plans (Replanning)**, bei dem die Ergebnisse am Ende jeder Teilaufgabe bewertet werden. Dies ermöglicht Flexibilität, ohne das Gesamtziel aus den Augen zu verlieren.

## 4. Die Vergangenheit als Stärke nutzen: Integration von Kurzzeit- und Langzeitgedächtnis

Agentengedächtnis hält Gesprächs- oder Aufgabeninformationen zur späteren Nutzung fest. Passende Informationen können helfen, veraltete Daten oder falsche Abrufe aber schaden; daher müssen Speicherung, Aktualisierung, Löschung und Quellen festgelegt werden.

Gesprächszustand und dauerhaft gespeicherte Informationen getrennt zu behandeln, ist ein mögliches Modell. Art und Speichertechnik hängen von der Anwendung ab.

### Kurzzeitgedächtnis (Short-term Memory)

Das Kurzzeitgedächtnis sind die Informationen, die **im Kontextfenster des LLMs** gehalten werden. Dies umfasst den aktuellen Gesprächsverlauf, die Historie der jüngsten ReAct-Schleifen und den Kontext der aktuellen Aufgabe.

*   **Herausforderung**: Kontextfenster haben modellabhängige Grenzen. Lange Verläufe und viele Tool-Ergebnisse können Eingabelimits und Kosten beeinflussen.
*   **Lösung**: Es bedarf Strategien für das Kontextmanagement, wie das Zusammenfassen und Beibehalten alter Informationen (Summary Buffer Memory) oder das Entfernen weniger wichtiger Historien.

### Langzeitgedächtnis (Long-term Memory) und Vektordatenbanken

Langzeitgedächtnis speichert Informationen über Gespräche hinweg. Vektorsuche ist eine Möglichkeit, semantisch ähnliche Inhalte abzurufen; strukturierter Speicher, Volltextsuche und Schlüssel-Wert-Speicher sind weitere Optionen und können kombiniert werden.

1.  **Speichern von Erinnerungen**: Wenn ein Agent eine Aufgabe abschließt, extrahiert er gewonnene Erkenntnisse, erfolgreiche Code-Snippets oder Benutzerpräferenzen als Text, wandelt sie mithilfe eines Embedding-Modells in hochdimensionale Vektoren um und speichert sie in der Vektordatenbank.
2.  **Abrufen von Erinnerungen (RAG: Retrieval-Augmented Generation)**: Wenn eine neue Aufgabe in Angriff genommen wird, wird die aktuelle Situation oder Abfrage vektorisiert und eine Ähnlichkeitssuche in der Vektordatenbank durchgeführt.
3.  **Nutzen von Erinnerungen**: Die abgerufenen, hochgradig relevanten vergangenen Erinnerungen werden dem LLM als Kontext präsentiert, um genauere Schlussfolgerungen zu fördern.

### Design des Memory-Routers

In fortschrittlichen Systemen ist ein "Memory-Router-Modul" implementiert, das entscheidet, welche Informationen als Erinnerung gespeichert werden und wann gesucht werden soll. Es gibt Architekturen, bei denen der Agent nicht nur explizit "Wissensabfrage-Tools" aufruft, sondern das System auch implizit relevante Informationen in den Prompt injiziert.

## 5. Der Weg zur Selbstentwicklung: Der Mechanismus der Reflexion (Reflection)

Es ist schwierig, einen Prompt beim ersten Versuch erfolgreich zu gestalten, und auch Agenten können bei ihren anfänglichen Aktionen scheitern. Ein wirklich autonomer Agent verfügt über die Fähigkeit, aus Fehlern zu lernen und seinen Ansatz zu korrigieren – den Mechanismus der "Reflexion (Reflection)".

### Grundlegendes Muster der Reflexion

Reflexion wird durch den Aufbau einer Schleife aus "Aktion" -> "Bewertung" -> "Verbesserung" realisiert.

1.  **Actor (Akteur)**: Generiert anfängliche Lösungen oder Code.
2.  **Evaluator (Bewerter)**: Bewertet die Ausgabe des Actors. Dies kann logische Überprüfungen durch andere LLM-Prompts, Syntaxprüfungen durch Compiler oder die Ausführung von Unit-Tests umfassen.
3.  **Critique (Kritik)**: Gibt die vom Evaluator gefundenen Probleme und Verbesserungspunkte als Feedback in natürlicher Sprache ("Kritik") zurück.
4.  **Refinement (Verfeinerung)**: Der Actor nimmt die ursprünglichen Anweisungen sowie die Critique entgegen und generiert eine neue, verbesserte Lösung.

```mermaid
graph TD
    A["Task"] --> B["Actor Agent"]
    B --> C["Output"]
    C --> D["Evaluator"]
    D --> E{"Passes Criteria?"}
    E -- "Yes" --> F["Final Result"]
    E -- "No" --> G["Critique / Error Log"]
    G --> B
```

### Self-Refine und Reflexion

Zwei repräsentative Methoden sind:

*   **Self-Refine**: Ein einzelnes LLM übernimmt sowohl die Rolle des Actors als auch des Evaluators, führt "Selbstkritik" an der eigenen Ausgabe durch und iteriert Verbesserungen.
*   **Reflexion**: Eine fortschrittliche Architektur, bei der der Agent Feedback aus der Umgebung (z. B. Spielstände, API-Fehlermeldungen) erhält, Lektionen ("Warum bin ich gescheitert?", Episodic Memory) verbalisiert und sie für den nächsten Versuch nutzt.

Reflection-Ansätze zeigten Verbesserungen bei bestimmten Aufgaben und Benchmarks, garantieren aber weder allgemein weniger Halluzinationen noch höhere Erfolgsraten. Auch Kritik kann falsch sein; Ergebnisse sollten geprüft und Wiederholungen sowie Laufzeit begrenzt werden.

## 6. Die nächste Grenze: Aufbau und Praxis von Multi-Agenten-Systemen

Bei komplexen Aufgaben kann es schwierig sein, alle Verantwortung einem Agenten zu übertragen. Mehrere spezialisierte Agenten sind eine mögliche Aufteilung, erhöhen aber Koordinations-, Kommunikations- und Prüfaufwand und sind nicht automatisch besser als ein Agent oder ein gewöhnlicher Workflow.

### Koordination durch Aufgabenteilung

In einem Multi-Agenten-System werden die Rollen wie in einem Softwareentwicklungsteam verteilt.

*   **Product Manager Agent**: Verantwortlich für die Anforderungsdefinition und die Aufgabenzerlegung.
*   **Researcher Agent**: Verantwortlich für die Suche und Zusammenfassung notwendiger Informationen.
*   **Coder Agent**: Verantwortlich für die eigentliche Code-Implementierung.
*   **QA/Reviewer Agent**: Verantwortlich für Qualitätsprüfungen des Codes und Tests.

Dadurch kann sich jeder Agent auf seinen Fachbereich (System-Prompt und Werkzeuge) konzentrieren, was die Gesamtqualität verbessert.

### Repräsentative Frameworks: LangGraph und Microsoft Agent Framework

Auch Frameworks zum Aufbau von Multi-Agenten entwickeln sich rasant.

**1. LangGraph (LangChain-Ökosystem)**
LangGraph ist eine Orchestrierungsplattform, die Workflows mit gemeinsamem Zustand, Knoten und Kanten definiert und deterministische mit modellgesteuerten Schritten kombiniert. Sie eignet sich, wenn Zustand und Ablauf explizit gesteuert werden sollen; Produktionsqualität garantiert das Framework allein nicht.

**2. Microsoft Agent Framework (Nachfolger von AutoGen)**
Microsoft Agent Framework ist ein SDK für Agenten und Workflows, das auf Erfahrungen mit AutoGen und Semantic Kernel aufbaut. Das AutoGen-Projekt wurde archiviert und wird nicht mehr gewartet. Bestehende Nutzer sollten den Migrationsleitfaden prüfen; bei neuen Projekten sind aktuelle Dokumentation und Supportstatus zu kontrollieren.

### Topologie der Multi-Agenten-Architektur

Wählen Sie die Architektur nach Abhängigkeiten, Fehlerrisiken, Kommunikationsaufwand, Kosten und menschlichen Prüfpunkten und vergleichen Sie sie mit einem kleinen Testsatz mit einem Einzelagenten oder einem normalen Workflow.

1.  **Sequenziell (Sequential)**: Ein Pipeline-Typ, bei dem Aufgaben der Reihe nach weitergegeben werden (A -> B -> C).
2.  **Hierarchisch (Hierarchical)**: Ein Manager-Agent beaufsichtigt mehrere Worker-Agenten und übernimmt die Anweisungen und die Aggregation der Ergebnisse.
3.  **Diskursiv (Debate/Group Chat)**: Mehrere Experten-Agenten tauschen frei Meinungen aus und bilden einen Konsens.

Der Schlüssel zum Architekturdesign liegt in der Auswahl der optimalen Topologie je nach Art der Zielaufgabe.

## 7. Fazit: Zukunftsaussichten autonomer KI-Agenten

Agentenarchitekturen nutzen Muster für Tools, Planung, Zustandsverwaltung, Bewertung und Zusammenarbeit. Das sind keine zwangsläufigen Entwicklungsstufen oder Universallösungen; wählen und bewerten Sie sie passend zur Aufgabe.

Mit Blick auf die Zukunft wird eine weitere Entwicklung in den folgenden Bereichen erwartet:

*   **Multimodale Agenten**: Die Verbreitung von Agenten, die nicht nur Text, sondern auch Bild und Ton verstehen und direkt mit GUIs interagieren können (z. B. Computer-Use-Agenten).
*   **Edge-KI-Agenten**: Die Entwicklung leichtgewichtiger Agenten, die unabhängig von der Cloud arbeiten und lokal auf Geräten inferenzieren und handeln können.
*   **Mensch-Maschine-Kollaboration (Human-in-the-Loop)**: Die Verfeinerung hybrider Systeme, bei denen Agenten nicht vollständig autonom arbeiten, sondern bei wichtigen Entscheidungen oder in unsicheren Situationen nahtlos menschliche Hilfe anfordern.

Das Design von KI-Agenten-Architekturen geht über bloße Programmierung hinaus; es ist eine hochintelligente und spannende Herausforderung in der Frage, "wie man kognitive Modelle als Systeme implementiert". Wir hoffen, dass die in diesem Artikel erläuterten Muster und Prinzipien den Lesern beim Aufbau von Systemen der nächsten Generation helfen werden.

## 8. Quellen

* [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)
* [Plan-and-Solve Prompting](https://arxiv.org/abs/2305.04091)
* [Self-Refine: Iterative Refinement with Self-Feedback](https://arxiv.org/abs/2303.17651)
* [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366)
* [LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview)
* [Microsoft Agent Framework overview](https://learn.microsoft.com/en-us/agent-framework/overview/agent-framework-overview)
* [AutoGen archive and Microsoft Agent Framework migration guide](https://learn.microsoft.com/en-us/agent-framework/migration-guide/from-autogen)
