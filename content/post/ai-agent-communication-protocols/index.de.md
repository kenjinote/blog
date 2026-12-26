---
title: "Geschichte der Kommunikationsprotokolle zwischen KI-Agenten"
description: "Von KQML und FIPA-ACL zu A2A und MCP: Geschichte und aktuelle Standards der Agentenkommunikation."
date: 2026-09-27T13:55:36+09:00
slug: ai-agent-communication-protocols
categories:
  - technology
  - software-development
tags:
  - tech
  - ai
  - agent
  - protocol
  - architecture
image: eyecatch.jpg
---

# Geschichte der Kommunikationsprotokolle zwischen KI-Agenten

**Multi-Agent-Systeme (MAS)**, in denen Softwareagenten gemeinsam Aufgaben lösen, gab es bereits vor großen Sprachmodellen (LLMs). LLMs haben einigen Agentenentwürfen natürliche Sprachgenerierung und flexible Werkzeugnutzung hinzugefügt, aber strukturierte Nachrichten, APIs und ereignisbasierte Kommunikation nicht ersetzt. Systeme kombinieren diese Mechanismen je nach Bedarf.

Dieser Artikel zeichnet Agentenkommunikation von KQML und FIPA-ACL bis zu heutigen LLM-Systemen nach und unterscheidet zwischen Framework-spezifischen Nachrichten und den aktuellen offenen Protokollen A2A und MCP.

## 1. Die Anfänge der Agentenkommunikation: Wissensaustausch und Absichtsübermittlung

In den 1990er Jahren, als das agentenorientierte Software-Engineering intensiv erforscht wurde, suchte man nach Standard-Kommunikationsmethoden, mit denen mehrere Agenten Wissen miteinander teilen und koordinierte Aktionen ausführen konnten.

### KQML (Knowledge Query and Manipulation Language)

KQML ist eine Sprache und ein Protokoll für den Informationsaustausch zwischen wissensbasierten Softwaresystemen. Es entstand im Rahmen der von DARPA unterstützten Knowledge Sharing Effort.
### FIPA-ACL (Foundation for Intelligent Physical Agents - Agent Communication Language)

**FIPA-ACL** ist eine von FIPA standardisierte Agentenkommunikationssprache. Ihre Kommunikationsakte orientieren sich an der Sprechakttheorie und machen die beabsichtigte kommunikative Handlung ausdrücklich.

Die Struktur einer FIPA-ACL-Nachricht besteht hauptsächlich aus den folgenden Elementen:

- **Performative**: Die Kommunikationsabsicht wie `inform`, `request`, `propose`, `cfp` (Call for Proposal).
- **Sender / Receiver**: Die Identifikatoren von Sender und Empfänger.
- **Content**: Der spezifische Inhalt der Nachricht.
- **Language / Ontology**: Die Sprache (z. B. KIF, SL), die zur Beschreibung des Inhalts (Content) verwendet wird, und die referenzierte Ontologie.
- **Protocol**: Das laufende Dialogprotokoll (z. B. Contract Net Protocol).

```mermaid
graph TD
    A["Agent A (Initiator)"] -- "cfp (Call for Proposal)" --> B["Agent B (Participant)"]
    A -- "cfp" --> C["Agent C (Participant)"]
    B -- "propose" --> A
    C -- "refuse" --> A
    A -- "accept-proposal" --> B
```

Das obige ist ein Beispiel für das berühmte **Contract Net Protocol (CNP)**. Es definierte klar einen kooperativen Prozess, bei dem der Agent, der eine Aufgabe delegieren möchte (Initiator), Vorschläge von anderen Agenten (Participants) anfordert (cfp) und die Aufgabe dem Agenten zuweist, der den besten Vorschlag gemacht hat (accept-proposal).

## 2. Der Übergang in die moderne Ära: Microservices und REST/gRPC

Von den späten 2000er bis zu den 2010er Jahren wandelte sich die Softwarearchitektur zusammen mit der Entwicklung des Web von der SOA (Service-orientierte Architektur) zur **Microservice-Architektur**.
In dieser Zeit stützte sich die Kommunikation zwischen Agenten zunehmend auf standardmäßige Web-Technologien (HTTP/REST, WebSockets, Message Queues, später gRPC) anstatt auf proprietäre Protokolle (wie FIPA-ACL).

JSON-basierte APIs wurden für die Integration von Diensten verbreitet. Ihre Verträge werden häufig durch API-Schemata festgelegt; gemeinsame Sprechakte oder Ontologien können fehlen. Ob Absicht und Bedeutung ausdrücklich beschrieben sind, hängt jedoch vom jeweiligen Entwurf ab.
## 3. LLM-Agenten und Kommunikation zwischen Frameworks

LLM-basierte Agenten können natürliche Dialoge führen und Werkzeuge verwenden. Die Kommunikation hat sich jedoch nicht einseitig von JSON oder APIs zu Prompts verlagert. Systeme kombinieren häufig strukturierte Aufgabendaten, Zustand, Werkzeugargumente und Ereignisse mit Inhalten in natürlicher Sprache.

### AutoGen: historisches Beispiel und Nachfolger

Microsofts **AutoGen** war eines der Frameworks für Anwendungen mit Gesprächen zwischen mehreren Agenten. Das Repository wurde im November 2026 archiviert und wird nicht mehr gewartet. Microsoft empfiehlt für neue Projekte das Microsoft Agent Framework und bietet bestehenden AutoGen-Nutzern einen Migrationsleitfaden. Das folgende Diagramm zeigt einen historischen Gesprächsablauf und kein allgemeines Agentenkommunikationsprotokoll.

```mermaid
graph LR
    UserProxy["User Proxy Agent"] -- "Aufgabenanweisung (natürliche Sprache)" --> Assistant["Assistant Agent (LLM)"]
    Assistant -- "Python-Codevorschlag" --> UserProxy
    UserProxy -- "Ausführungsergebnis / Fehlermeldung" --> Assistant
    Assistant -- "Korrigierter Code" --> UserProxy
```

Nachrichtentypen und Gesprächsverhalten hängen vom Framework und von der Anwendung ab. Rollen und Prompts können einen Agenten steuern, definieren aber allein kein interoperables Protokoll.

### CrewAI und Aufgabenorchestrierung

CrewAI ermöglicht es, Agenten mit Rollen und Aufgaben zu organisieren. Aufgabenbeschreibungen und Ergebnisformate legt die Anwendung fest; sie kann natürliche Sprache, strukturierte Ausgaben oder beides verwenden. Das ist ein Ausführungsmodell innerhalb des Frameworks und kein gemeinsames Protokoll verschiedener Produkte.

### LangGraph und zustandsbehaftete Workflows

LangGraph ist ein Orchestrierungsframework und eine Laufzeitumgebung für Workflows mit gemeinsamem Zustand, Knoten und Kanten. Es kann deterministische und modellgesteuerte Schritte kombinieren. Der innerhalb eines Graphen geteilte Zustand ist für sich genommen kein Kommunikationsstandard zwischen Agenten aus unterschiedlichen Frameworks.

## 4. Entwurfsfragen und Interoperabilität

Agentenkommunikation muss flexible Inhalte mit Daten verbinden, die Software prüfen und weiterleiten kann.

1. **Interpretation und Prüfung**: Nachrichten in natürlicher Sprache und Modellausgaben können mehrdeutig sein. Bei Bedarf lassen sich typisierte Daten, Schema-Prüfungen, Berechtigungskontrollen und menschliche Prüfung kombinieren.
2. **Verlauf und Kontextverwaltung**: Das Speichern des gesamten Gesprächs kann Eingabegröße und Kosten erhöhen. Zusammenfassungen und expliziter Zustand helfen, dennoch muss geprüft werden, ob wichtige Informationen verloren gehen oder falsch übernommen werden.
3. **Interoperabilität**: Frameworks und Dienste unterscheiden sich bei Nachrichtenformaten und Aufgabenlebenszyklen. Das offene A2A-Protokoll bietet ein gemeinsames Modell für die Kommunikation zwischen Agenten; Unterstützung und Verbreitung unterscheiden sich jedoch, daher muss die Kompatibilität geprüft werden.

## 5. A2A und MCP regeln unterschiedliche Verbindungen

Aktuelle Systeme kombinieren strukturierte Metadaten mit Inhalten in natürlicher Sprache. A2A und MCP standardisieren unterschiedliche Teile dieser Kommunikation.

### A2A: Kommunikation zwischen Agenten

Das offene **Agent2Agent (A2A)**-Protokoll definiert ein gemeinsames Interaktionsmodell für unabhängige Agenten, einschließlich Auffinden von Fähigkeiten und Austausch von Aufgaben. Ein Standard macht Bedeutungen, Berechtigungen und Implementierungen nicht automatisch kompatibel; Integration und Prüfung bleiben nötig.

### MCP: KI-Anwendungen und externe Systeme

**MCP (Model Context Protocol)** ist ein offener Standard zur Verbindung von KI-Anwendungen mit externen Systemen. MCP-Server können Werkzeuge, Ressourcen und Prompts bereitstellen, die Clients entdecken und verwenden. MCP erfüllt eine andere Aufgabe als A2A, das die Kommunikation zwischen Agenten behandelt; beide Protokolle lassen sich gemeinsam einsetzen.

### Sicherheit über Organisationsgrenzen hinweg

Bei organisationsübergreifender Agentenkommunikation müssen Authentifizierung, Autorisierung, Vertrauensgrenzen, Audits und Fehlerbehandlung klar festgelegt sein. Signaturen und Manipulationserkennung können Teil des Entwurfs sein, beweisen für sich allein aber weder Identität noch Fähigkeiten oder sicheres Verhalten eines Agenten.

## Fazit

Agentenkommunikation nutzte unterschiedliche Mechanismen in KQML und FIPA-ACL, bei Web-APIs und in LLM-basierten Systemen. Strukturierte Nachrichten und natürliche Sprache bestehen weiterhin nebeneinander. A2A behandelt die Interaktion zwischen Agenten, MCP verbindet KI-Anwendungen mit externen Systemen. Interoperabilität, Authentifizierung, Autorisierung und Prüfung müssen an die Anforderungen des jeweiligen Systems angepasst werden.

## 6. Quellen

- [KQML: A Language and Protocol for Knowledge and Information Exchange](https://research.cs.umbc.edu/kqml/papers/kbkshtml/kbks.html)
- [A2A Protocol Specification v1.0](https://a2a-protocol.org/v1.0.0/specification/)
- [Linux Foundation: Agent2Agent Protocol Project](https://www.linuxfoundation.org/press/linux-foundation-launches-the-agent2agent-protocol-project-to-enable-secure-intelligent-communication-between-ai-agents)
- [Model Context Protocol: Introduction](https://modelcontextprotocol.io/docs/getting-started/intro)
- [Microsoft Agent Framework overview](https://learn.microsoft.com/en-us/agent-framework/overview/)
- [Migrate from AutoGen to Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework/migration-guide/from-autogen/)
- [LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview)
