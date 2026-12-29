---
title: 'Analyse von ChatGPT dots (OpenAI dots): Autonome KI-Agenten im Dauereinsatz und die Zukunft der Arbeit'
description: 'Umfassende Architekturanalyse von OpenAI dots, vorgestellt auf dem DevDay 2026. GPT-6 Astra, dedizierte Cloud-PCs, Headless-Browser-Sandboxen, Proactive Research, Slack- und Teams-Integration sowie 5 Enterprise-Use-Cases.'
date: "2026-10-05T22:00:00+09:00"
image: "eyecatch.jpg"
categories: ["technology", "artificial-intelligence"]
tags: ["OpenAI", "ChatGPT", "ChatGPT dots", "AI Agent", "GPT-6", "Always-on Agent", "DevDay 2026", "Autonomous Agents"]
slug: "chatgpt-dots-openai-always-on-agents"
---

## Einleitung: Von der KI im Dialog zum autonomen digitalen Kollegen

Am 29. September 2026 stellte OpenAI auf dem DevDay 2026 in San Francisco ChatGPT dots vor. Seit dem Start von ChatGPT Ende 2022 war generative KI vor allem dialogorientiert: Menschen geben einen Prompt ein und erhalten eine Antwort. Dieses Modell bindet Nutzer an den Bildschirm; wird der Browser geschlossen, endet die Arbeit. Die Quelle beschreibt dots dagegen als ständig aktive Agenten mit eigenen virtuellen Cloud-Computern und Browsern, die Unternehmensziele auch dann weiterverfolgen, wenn Nutzer schlafen, unterwegs oder in Besprechungen sind. Dieser Text übersetzt die Aussagen der japanischen Quelle; die Produktangaben werden nicht unabhängig bestätigt.

---

## 1. Der Paradigmenwechsel: Vom Chat zum dauerhaft aktiven Agenten

### 1.1 Drei strukturelle Grenzen dialogorientierter KI

Die Quelle nennt drei Grenzen herkömmlicher Chat-Systeme: **Passivität**, weil das Modell ohne Prompt nicht weiterarbeitet; **Kontextverlust**, weil Hypothesen und Projektverläufe zwischen Sitzungen verloren gehen oder zusammengefasst werden; und **Bindung an menschliche Arbeitszeit**, weil längere Recherchen die wiederholte Anwesenheit eines Menschen erfordern. Als Beispiel nennt sie die Recherche zu mehr als 100 Wettbewerbern.

Mit dots verschiebe sich die Interaktion von einzelnen Mikro-Prompts zu **Goal Delegation**: Der Nutzer formuliert ein Ziel, Einschränkungen und Eskalationswege; der Agent plant und bearbeitet die einzelnen Schritte.

```mermaid
flowchart LR
  U1["Mensch"] -->|"Prompt"| AI1["LLM"]
  AI1 -->|"Antwort"| U1
  U1 -.->|"am Bildschirm gebunden"| AI1
  U2["Mensch"] -->|"Ziel delegieren"| DOT["ChatGPT dot"]
  subgraph Cloud["Dedizierte Cloud-Umgebung, rund um die Uhr"]
    DOT --> B["Headless Browser"]
    DOT --> C["Cloud Computer"]
    DOT --> A["App-APIs"]
  end
  DOT -->|"Freigabe oder Erkenntnis"| U2
```

### 1.2 Vom Chatbot zum persönlichen Kollegen: Architektur der Delegation

Die Quelle beschreibt dots nicht bloß als Software, sondern als **Personal Coworker**. Wie bei einer delegierten Aufgabe im Team werden ein Ziel, Leitplanken und ein Eskalationsweg vorgegeben. Beispiele sind die wöchentliche Analyse eines Wettbewerbers oder die regelmäßige Prüfung offener Repository-Issues samt Entwurf eines Pull Requests. Der Agent zerlegt das Ziel in Teilschritte, plant deren Reihenfolge und führt sie aus.

### 1.3 Dauerbetrieb als historische Parallele

Die Quelle vergleicht dauerhaft verfügbare Agenten mit Wasser- und Dampfmaschinen der Industrialisierung: Entscheidend sei nicht allein die Ersetzung menschlicher Muskelkraft, sondern der kontinuierliche Betrieb. Im Wissensalltag könnten Algorithmen Informationen auch während menschlicher Abwesenheit sammeln, ordnen und analysieren. Das ist eine historische Analogie und Zukunftsthese des Artikels.

---

## 2. Grundlagen von ChatGPT dots und der grundlegende Perspektivwechsel

### 2.1 Was sind dots? Vereinzelte Informationspunkte verbinden

Der Name **dots** steht laut Quelle für die vielen voneinander getrennten Informationspunkte im Arbeitsalltag: Slack-Nachrichten, Jira-Tickets, Notion-Dokumente, GitHub-Pull-Requests, Tabellen und Webnachrichten. Ein persönlicher Agent soll diese Punkte zu zusammenhängenden Informationen und Aufgaben verbinden. Im Unterschied zu einem GPT-Store-Dialogtemplate habe ein dot eine eigene Rechenumgebung, ein Dateisystem und eine dauerhafte Identität.

### 2.2 Grundlegende Unterschiede zu ChatGPT Plus

| Merkmal | ChatGPT Plus / GPTs laut Quelle | ChatGPT dots laut Quelle |
| :--- | :--- | :--- |
| Arbeitsweise | Dialog und einzelne Sitzungen | Dauerhafte Hintergrundausführung |
| Auftrag | Prompt | Ziel oder Mission |
| Umgebung | Temporäre gemeinsame Umgebung | Eigener Cloud-PC und Browser |
| Externe Aktivierung | Bei einer Anfrage | Geplante Abfragen und Ereignisse |
| Oberfläche | ChatGPT Web/App | ChatGPT, Slack und Microsoft Teams |
| Gedächtnis | Gesprächskontext mit Begrenzung | Dauerhaftes episodisches Gedächtnis und Wissensgraph |
| Menschliche Beteiligung | Bei jedem Schritt | Vor allem bei Ausnahmen und wichtigen Entscheidungen |

### 2.3 DevDay 2026 und das beschriebene Agenten-Ökosystem

Die japanische Quelle stellt dots als Teil eines größeren OpenAI-Ökosystems dar und nennt **GPT-6.1 Sol** für schnelle Teilaufgaben, **ChatGPT Space** zur gemeinsamen Arbeit an Dokumenten und Code, die **Agents API** für Entwickler sowie die **Decisions API** als Filter und Routing-Schicht, die tausende Ereignisse pro Sekunde verarbeiten soll. Diese Produkt- und Leistungsangaben sind hier nicht faktisch verifiziert.

---

## 3. Technischer Aufbau und Systemarchitektur

```mermaid
flowchart TD
  UI["ChatGPT / Slack / Teams"] <--> R["Decisions API und Router"]
  R <--> S["Zustandsmaschine und Scheduler"]
  S <--> G["Custom Rules"]
  G <--> A["GPT-6 Astra"]
  A <--> W["GPT-6.1 Sol"]
  A <--> M["Gedächtnis und Vektorspeicher"]
  A <--> VM["Cloud Computer"]
  VM <--> B["Browser"]
  VM <--> F["Dateisystem"]
  VM <--> X["Integrationen und Security"]
```

### 3.1 GPT-6 Astra: Langfristiges Planen und Selbstkorrektur

Die Quelle bezeichnet **GPT-6 Astra** als Kernmodell und nennt drei Fähigkeiten: langfristige Planung über Dutzende bis Hunderte Schritte hinweg, Selbstkorrektur bei fehlgeschlagenen Seitenaufrufen, API-Fehlern oder unerwarteten Datenformaten sowie multimodale Erkennung. Dabei soll das Modell neben dem DOM auch gerenderte Screenshots auswerten und Schaltflächen oder Pop-ups visuell erkennen. Diese Fähigkeiten werden als Angaben der Quelle wiedergegeben.

### 3.2 Dedizierter Cloud Computer und Headless Browser

Jeder dot soll in einer isolierten Linux-Umgebung mit dauerhaftem Dateisystem und Python- sowie Node.js-Umgebung laufen. Ein eigener Headless-Browser und gespeicherte Anmeldesitzungen ermöglichen dem Agenten, Webseiten zu bedienen, Dateien zu verarbeiten und Aufgaben unabhängig vom Computer des Nutzers fortzusetzen.

### 3.3 Funktionsweise von Proactive Research

**Proactive Research** bezeichnet in der Quelle das kontinuierliche Beobachten von APIs, Repositories und Dokumenten. Eine Decisions API soll relevante Änderungen von Hintergrundrauschen trennen; wichtige Erkenntnisse werden anschließend analysiert und gegebenenfalls weitergeleitet. Die Quelle nennt zudem eine Anbindung an mehr als 4.000 Apps.

### 3.4 Synchronisation über Slack, Teams und ChatGPT

Der gleiche Agent soll über ChatGPT, Slack und Microsoft Teams erreichbar sein und dabei denselben Aufgaben- und Gedächtniskontext verwenden. So könnten Nutzer den Agenten in den bereits genutzten Kommunikationskanälen ansprechen und Ergebnisse dort erhalten.

---

## 4. Preise, Tarife und Hürden bei der Einführung

### 4.1 Tarifvergleich laut japanischer Quelle

| Tarif | Genannter Preis | dots-Zugang laut Quelle | Genannte Merkmale |
| :--- | :--- | :--- | :--- |
| Free | kostenlos | nein | kein dot |
| ChatGPT Plus | 20 US-Dollar/Monat | nein | Chat und GPTs |
| ChatGPT Pro | 100–500 US-Dollar/Monat | ja | ein dot, Proactive Research |
| Business Premium | Vertragspreis | ja | Team-dots und Admin-Konsole |
| Enterprise | individueller Vertrag | Beta | ZDR, Audit-Logs und SLA |

Die Quelle nennt für die EU, den EWR, das Vereinigte Königreich und die Schweiz Einschränkungen bei privaten Pro-Konten. Diese Tabelle ist eine Übersetzung der japanischen Aussagen, keine aktuelle Tarifauskunft.

### 4.2 Warum Plus für 20 US-Dollar pro Monat ausgeschlossen sein soll

Als Begründung führt der Artikel laufende Kosten für dedizierte virtuelle Maschinen sowie den Tokenverbrauch von Hintergrundrecherche und wiederholten Browseraktionen an. Bei einem festen Plus-Preis von 20 US-Dollar sei dies laut Quelle nicht wirtschaftlich; deshalb sei der Zugang auf Pro und Geschäftstarife begrenzt. Dies ist die im Ausgangstext angeführte Erklärung.

### 4.3 Startvorteile und mögliche nutzungsabhängige Abrechnung

Die Quelle nennt einen enthaltenen ersten dot für berechtigte Pro- und Business-Premium-Kunden, eine 30-tägige Kulanzfrist ohne Anrechnung des Hintergrundverbrauchs auf das übliche Limit sowie mögliche spätere Gebühren für mehrere gleichzeitig laufende dots. Als denkbare Modelle erwähnt sie verbrauchsabhängige Kosten für Tokens und Rechenzeit oder zusätzliche Plätze.

### 4.4 Einschränkungen in Europa, Großbritannien und der Schweiz

Der japanische Artikel führt mögliche Rechtsfragen zu EU AI Act und DSGVO als Erklärung für die beschriebene Einschränkung privater Konten im EWR, Vereinigten Königreich und in der Schweiz an und stellt dies einer schrittweisen Einführung für Unternehmen gegenüber. Die Übersetzung übernimmt diese Begründung nicht als bestätigte Rechtsauskunft. Die genannten Verfügbarkeits- und Rechtsbehauptungen müssen am Original separat überprüft werden.

---

## 5. Fünf praktische Einsatzszenarien

```mermaid
sequenceDiagram
  actor H as Mensch
  participant D as dot
  participant J as Jira/Linear
  participant G as GitHub
  participant S as Slack
  H->>D: Ziel für Sprintüberwachung festlegen
  loop Regelmäßige Kontrolle
    D->>J: Tickets und Fristen prüfen
    D->>G: PRs und CI prüfen
  end
  D->>S: Kontext zum Blocker melden
  D-->>H: Zusammenfassung und Handlungsvorschlag
```

### Anwendungsfall 1: Projektmanagement und Fortschrittskontrolle

Ein dot soll Linear, GitHub und den Slack-Kanal `#dev-sprint` überwachen: Aufgaben mit weniger als 48 Stunden bis zum Sprintende, wiederholt fehlschlagende CI-Läufe und festgefahrene Diskussionen erkennen sowie täglich um 09:00 Uhr priorisierte Blocker melden. Im Beispiel der Quelle blockiert PR **#342** wegen eines Speicherfehlers seit **18 Stunden**; dadurch kann Aufgabe **#104** nicht beginnen. Der Agent erstellt einen Änderungsvorschlag für `jest.config.js` im Branch `fix/ci-memory-leak` und wartet mit dem Merge auf menschliche Freigabe.

### Anwendungsfall 2: Wettbewerbs-, Markt- und IR-Beobachtung

Der Agent beobachtet fünf globale Wettbewerber, Webseiten, Patentanmeldungen, SEC-Unterlagen (10-K/10-Q) und internationale Tech-Medien. Neue Produkte, Personalwechsel, Preisänderungen und KI-bezogene Schutzrechtsanmeldungen sollen zusammengefasst und mit der eigenen Roadmap verglichen werden. DOM-Diffs helfen laut Beispiel, belanglose Designänderungen herauszufiltern.

### Anwendungsfall 3: Softwareentwicklung, Issue-Triage und PR-Entwürfe

Bei einem High-Severity-Sentry-Fehler im Repository `backend-core` soll der dot den Stacktrace analysieren, einen minimalen Reproduktionsfall und Tests in Python oder TypeScript erstellen und einen Pull-Request-Entwurf vorbereiten. Externe Pushes benötigen zuvor eine menschliche Freigabe.

### Anwendungsfall 4: Geschäftsreisen und komplexe Logistik

Für eine Konferenz in Las Vegas soll der Agent Kalender und Reiserichtlinien berücksichtigen, Flugpreise und Hotelverfügbarkeit verfolgen und zwei Reiseoptionen vorschlagen. Er kann einen vorläufigen Kalendereintrag erstellen; die verbindliche Buchung und Zahlung erfolgen laut Szenario erst nach Freigabe.

### Anwendungsfall 5: Kundenstimmen und Support

Der Agent bündelt Zendesk-Tickets, App-Store-Bewertungen und Produktnennungen auf X. Er gruppiert ähnliche Meldungen, unterscheidet Fehlerberichte von Wünschen und Bedienungsfragen und eskaliert Häufungen oder einen starken Rückgang der Stimmung. Freitags soll eine Prioritätenmatrix für Verbesserungswünsche entstehen.

---

## 6. Human-in-the-Loop, Sicherheit und Governance

Die Quelle stellt unerwünschte autonome Aktionen und Sicherheitsverletzungen als zentrale Sorgen von CIOs und CISOs dar.

```mermaid
flowchart TD
  T["Ereignis"] --> R["Risikoprüfung"] --> C{{"Custom Rules"}}
  C -->|"Niedrig"| A["Allow"]
  C -->|"Freigabe nötig"| H["Requires Approval"]
  C -->|"Verboten"| B["Block und Audit"]
  A --> X["Sandbox-Ausführung"]
  H --> U{{"Mensch"}}
  U -->|"Ja"| X
  U -->|"Nein / ändern"| P["Anhalten und neu planen"]
```

### 6.1 Drei Berechtigungsstufen mit Custom Rules

**Allow** umfasst laut Quelle risikoarme Leseaufgaben, interne Suche, Scratch-Code und Entwürfe. **Requires Approval** gilt für externe E-Mails, öffentliche Slack-Beiträge, Pushes in geschützte Branches, Cloud-Änderungen und Zahlungen. **Block** soll unter anderem Klartextausgabe von Passwörtern, Datenübertragung an nicht erlaubte Domains und das Löschen geschützter Verzeichnisse verhindern. Aussagen über die Unüberwindbarkeit dieser Sperren wurden nicht unabhängig überprüft.

### 6.2 Schwachstellenschutz mit Codex Security Cloud

Die Quelle behauptet, Codex Security Cloud könne vorgeschlagene Änderungen auf SQL-Injection, XSS und unsichere Abhängigkeiten untersuchen und gefundene Probleme automatisch überarbeiten. Diese Produkt- und Funktionsaussage ist in der Übersetzung als Behauptung des Ausgangstexts gekennzeichnet, nicht als verifizierter Befund.

### 6.3 Datenschutz für Unternehmen: Private Intelligence und ZDR

Der Artikel behauptet, **Zero Data Retention (ZDR)** verhindere vertraglich und technisch zu 100 Prozent, dass interne Inhalte für das Modelltraining wiederverwendet werden. Außerdem beschreibt er vertrauliche Verarbeitung mit Trusted Execution Environments und Private Inference als künftige Entwicklung. Vertragsumfang und tatsächliche technische Verfügbarkeit müssen separat geprüft werden.

---

## 7. Wettbewerbsvergleich mit anderen Agentenplattformen

### 7.1 Vergleich von vier Plattformen

| Merkmal | OpenAI dots laut Quelle | Anthropic Computer Use | Google Project Astra / Gemini | Microsoft Copilot Actions |
| :--- | :--- | :--- | :--- | :--- |
| Ansatz | Ständiger Cloud-Agent | GUI-Steuerung am lokalen Gerät | Mobile, räumliche Multimodalität | Automatisierung mit Microsoft 365 |
| Umgebung | Dedizierter Cloud-PC | Rechner des Nutzers | Google Cloud | Microsoft 365 Cloud |
| Betrieb | Rund um die Uhr | Gerät muss laufen | Hintergrundbetrieb | Regeln und geplante Ausführung |
| Oberfläche | ChatGPT, Slack, Teams | API und Entwicklerdesktop | Smartphone, Smart Glasses | Teams, Outlook, Word, Excel |
| Zielgruppe | Wissensarbeit, Entwicklung, PM | Entwicklung und QA | Verbraucher und Außendienst | Große Unternehmen |
| Ökosystem / Sicherheit laut Quelle | 4.000+ Integrationen; Custom Rules und Private Intelligence | Eigene Skripte; Sandbox am Gerät | Google Workspace; dessen Governance | Microsoft Graph, Power Platform und Purview |

### 7.2 Genannte Differenzierungsmerkmale von dots

Der Artikel hebt die Unabhängigkeit vom persönlichen Rechner und die Einbindung in Slack und Teams hervor. Anders als ein lokaler GUI-Agent könne ein Cloud-Agent weiterarbeiten, wenn das Gerät geschlossen ist; die Einbindung in bestehende Arbeitskanäle solle die Nutzung erleichtern. Der Vergleich gibt die Perspektive der japanischen Quelle wieder und ist keine unabhängige Marktanalyse.

---

## 8. Fazit: Organisationen mit menschlichen und KI-Agenten-Teams

### 8.1 Vom einzelnen dot zum persönlichen Team

Die Quelle entwirft das Zukunftsbild, dass eine Person mehrere Agenten für Recherche, Entwicklung und Projektkoordination führt und so Aufgaben eines Teams von fünf bis zehn Personen verteilt. Die menschliche Rolle würde sich von routinemäßiger Ausführung zu Zielsetzung, Ergebnisprüfung und strategischer Verantwortung verschieben. Dies ist eine Prognose des Artikels.

### 8.2 Agent Orchestration als künftige Kompetenz

Als zentrale Fähigkeit nennt der Artikel **Agent Orchestration**: unklare Geschäftsziele in ausführbare Teilziele aufteilen, Autonomie- und Freigabepunkte festlegen und die Ergebnisse kritisch bewerten. In einer Welt kontinuierlich arbeitender Software bleibt die Frage, welche Entscheidungen und Verantwortung Menschen selbst übernehmen sollen.
