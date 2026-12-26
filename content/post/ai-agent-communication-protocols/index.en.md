---
title: "History of Communication Protocols Between AI Agents"
description: "From KQML and FIPA-ACL to A2A and MCP: the history and current standards of agent communication."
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

# History of Communication Protocols Between AI Agents

**Multi-agent systems (MAS)**, in which software agents cooperate to solve tasks, predate large language models (LLMs). LLMs have added natural-language generation and flexible tool use to some agent designs, but they have not replaced structured messages, APIs, or event-based communication. Systems combine these mechanisms according to their needs.

This article traces agent communication from KQML and FIPA-ACL to current LLM-based systems, and distinguishes framework-specific messaging from today’s open A2A and MCP protocols.

## 1. The Dawn of Agent Communication: Knowledge Sharing and Intent Transmission

In the 1990s, while agent-oriented software engineering was being actively researched, standard communication methods were explored to enable multiple agents to share knowledge with each other and take cooperative actions.

### KQML (Knowledge Query and Manipulation Language)

KQML is a language and protocol for information exchange among knowledge-based software agents, developed through the DARPA-supported Knowledge Sharing Effort. The most significant feature of KQML is that it separates the content of a message (payload) from the "intent" (Performative) of the message.
For example, by attaching a tag indicating an intent such as `ask-if` (question), `tell` (notification), or `subscribe` (subscription) to a message, an agent could interpret what kind of action the other party is requesting.

### FIPA-ACL (Foundation for Intelligent Physical Agents - Agent Communication Language)

**FIPA-ACL** is an agent communication language standardized by FIPA. Its message acts draw on Speech Act Theory and make the intended communicative act explicit.

The structure of a FIPA-ACL message mainly consists of the following elements:

- **Performative**: The intent of the communication, such as `inform`, `request`, `propose`, `cfp` (Call for Proposal).
- **Sender / Receiver**: Identifiers for the sender and receiver.
- **Content**: The specific content of the message.
- **Language / Ontology**: The language used to describe the Content (e.g., KIF, SL) and the referenced ontology.
- **Protocol**: The interaction protocol in progress (e.g., Contract Net Protocol).

```mermaid
graph TD
    A["Agent A (Initiator)"] -- "cfp (Call for Proposal)" --> B["Agent B (Participant)"]
    A -- "cfp" --> C["Agent C (Participant)"]
    B -- "propose" --> A
    C -- "refuse" --> A
    A -- "accept-proposal" --> B
```

The above is an example of the famous **Contract Net Protocol (CNP)**. The cooperative process was clearly defined where an agent wanting to delegate a task (Initiator) asks other agents (Participants) for proposals (cfp), and assigns the task to the agent that made the optimal proposal (accept-proposal).

## 2. Transition to the Modern Era: Microservices and REST/gRPC

From the late 2000s to the 2010s, along with the evolution of the Web, software architecture transitioned from SOA (Service-Oriented Architecture) to **Microservices Architecture**.
During this era, communication between agents came to rely on standard web technologies (HTTP/REST, WebSockets, message queues, and later gRPC) rather than proprietary protocols (such as FIPA-ACL).

JSON-based APIs became common for service integration. Their contracts are often defined by API schemas; shared speech acts or ontologies may be absent, but whether intent and meaning are explicit depends on each design.

## 3. LLM Agents and Communication Across Frameworks

LLM-based agents can use natural-language dialogue and tools, but communication has not moved in one direction from JSON or APIs to prompts. Systems commonly combine structured task data, state, tool arguments, and events with natural-language content.

### AutoGen: a Historical Example and Its Successor

Microsoft’s **AutoGen** was one framework for applications built around conversations between multiple agents. Its repository was archived in November 2026 and is no longer maintained. Microsoft directs new projects to the Microsoft Agent Framework and provides a migration guide for existing AutoGen users. The diagram below illustrates a historical conversational loop; it is not a universal agent communication protocol.

```mermaid
graph LR
    UserProxy["User Proxy Agent"] -- "Task instruction (natural language)" --> Assistant["Assistant Agent (LLM)"]
    Assistant -- "Python code proposal" --> UserProxy
    UserProxy -- "Code execution result / Error message" --> Assistant
    Assistant -- "Corrected code" --> UserProxy
```

Message types and conversation behavior depend on the framework and application. Roles and prompts can guide an agent, but they do not by themselves define an interoperable protocol.

### CrewAI and Task Orchestration

CrewAI lets developers organize agents with roles and tasks. Task descriptions and result formats are application choices: a workflow may use natural-language content, structured outputs, or both. This is a framework execution model, not a shared protocol across unrelated products.

### LangGraph and Stateful Workflows

LangGraph is an orchestration framework and runtime for workflows defined with shared state, nodes, and edges. It can combine deterministic steps with model-driven steps. State shared inside a graph is not, by itself, a communication standard between agents built on different frameworks.

## 4. Design Challenges and Interoperability

Agent communication needs to balance flexible content with data that software can validate and route.

1. **Interpretation and validation**: Natural-language messages and model outputs can be ambiguous. Typed data, schema validation, permission checks, and human review can be combined where needed.
2. **History and context management**: Keeping an entire conversation can increase input size and cost. Summaries and explicit state can help, but systems still need to check for lost or incorrectly carried-over information.
3. **Interoperability**: Frameworks and services differ in message formats and task lifecycles. The open A2A protocol now provides a common model for agent-to-agent communication, but implementation support and adoption vary, so compatibility still needs to be verified.

## 5. A2A and MCP Address Different Connections

Structured metadata and natural-language content are used together in current systems. A2A and MCP standardize different parts of that work.

### A2A: Agent-to-Agent Communication

The open **Agent2Agent (A2A)** protocol defines a common interaction model for independent agents, including discovery and task exchange. A published standard does not make agents’ meanings, permissions, or implementations automatically compatible; those still require careful integration and validation.

### MCP: AI Applications and External Systems

**MCP (Model Context Protocol)** is an open standard for connecting AI applications to external systems. MCP servers can expose tools, resources, and prompts for clients to discover and use. MCP serves a different role from A2A, which focuses on communication between agents; the protocols can be used together.

### Security Across Organizations

Cross-organization agent communication requires clear authentication, authorization, trust boundaries, auditing, and failure handling. Signatures and tamper detection can contribute to a design, but they do not by themselves prove an agent’s identity, capability, or safe behavior.

## Conclusion

Agent communication has used different mechanisms across KQML and FIPA-ACL, Web APIs, and LLM-based systems. Structured messages and natural language continue to coexist. A2A addresses agent-to-agent interaction, while MCP connects AI applications with external systems. Each design still needs explicit decisions about interoperability, authentication, authorization, and validation.

## 6. References

- [KQML: A Language and Protocol for Knowledge and Information Exchange](https://research.cs.umbc.edu/kqml/papers/kbkshtml/kbks.html)
- [A2A Protocol Specification v1.0](https://a2a-protocol.org/v1.0.0/specification/)
- [Linux Foundation: Agent2Agent Protocol Project](https://www.linuxfoundation.org/press/linux-foundation-launches-the-agent2agent-protocol-project-to-enable-secure-intelligent-communication-between-ai-agents)
- [Model Context Protocol: Introduction](https://modelcontextprotocol.io/docs/getting-started/intro)
- [Microsoft Agent Framework overview](https://learn.microsoft.com/en-us/agent-framework/overview/)
- [Migrate from AutoGen to Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework/migration-guide/from-autogen/)
- [LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview)
