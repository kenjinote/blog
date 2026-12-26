---
title: "História dos Protocolos de Comunicação entre Agentes de IA"
description: "De KQML e FIPA-ACL a A2A e MCP: história e padrões atuais de comunicação entre agentes."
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

# História dos Protocolos de Comunicação entre Agentes de IA

Os **sistemas multiagentes (SMA)**, nos quais agentes de software colaboram para resolver tarefas, já existiam antes dos grandes modelos de linguagem (LLMs). Os LLMs acrescentaram geração em linguagem natural e uso flexível de ferramentas a alguns projetos de agentes, mas não substituíram mensagens estruturadas, APIs nem comunicação baseada em eventos. Cada sistema combina esses mecanismos conforme suas necessidades.

Este artigo acompanha a comunicação entre agentes desde KQML e FIPA-ACL até os sistemas atuais baseados em LLMs, distinguindo mensagens específicas de frameworks dos protocolos abertos A2A e MCP.

## 1. O Alvorecer da Comunicação de Agentes: Compartilhamento de Conhecimento e Comunicação de Intenções

Durante a década de 1990, com a engenharia de software orientada a agentes sendo ativamente pesquisada, buscava-se métodos padrão de comunicação para que múltiplos agentes pudessem compartilhar conhecimento mutuamente e tomar ações coordenadas.

### KQML (Knowledge Query and Manipulation Language)

KQML é uma linguagem e um protocolo para troca de informações entre softwares baseados em conhecimento, desenvolvido no âmbito da Knowledge Sharing Effort, iniciativa apoiada pela DARPA.
### FIPA-ACL (Foundation for Intelligent Physical Agents - Agent Communication Language)

**FIPA-ACL** é uma linguagem de comunicação entre agentes padronizada pela FIPA. Seus atos de mensagem baseiam-se na Speech Act Theory e explicitam o ato comunicativo pretendido.

A estrutura de uma mensagem FIPA-ACL consiste principalmente nos seguintes elementos:

- **Performative**: A intenção da comunicação, como `inform`, `request`, `propose`, `cfp` (Call for Proposal), etc.
- **Sender / Receiver**: Os identificadores do remetente e do destinatário.
- **Content**: O conteúdo específico da mensagem.
- **Language / Ontology**: A linguagem para descrever o Content (ex: KIF, SL) e a ontologia referenciada.
- **Protocol**: O protocolo de diálogo em andamento (ex: Contract Net Protocol).

```mermaid
graph TD
    A["Agent A (Initiator)"] -- "cfp (Call for Proposal)" --> B["Agent B (Participant)"]
    A -- "cfp" --> C["Agent C (Participant)"]
    B -- "propose" --> A
    C -- "refuse" --> A
    A -- "accept-proposal" --> B
```

O diagrama acima é um exemplo do famoso **Contract Net Protocol (CNP)**. Nele, o processo colaborativo era claramente definido: o agente que deseja delegar uma tarefa (Initiator) pede propostas a outros agentes (Participants) usando o `cfp`, e então atribui a tarefa ao agente que fez a melhor proposta (accept-proposal).

## 2. Ponto de Virada para a Era Moderna: Microsserviços e REST/gRPC

Do final dos anos 2000 até a década de 2010, com a evolução da Web, a arquitetura de software fez a transição da SOA (Arquitetura Orientada a Serviços) para a **arquitetura de microsserviços**.
Nesta era, a comunicação entre agentes passou a depender mais de tecnologias Web padrão (HTTP/REST, WebSockets, filas de mensagens, e depois gRPC) do que de protocolos proprietários (como FIPA-ACL).

APIs baseadas em JSON tornaram-se comuns na integração de serviços. Seus contratos costumam ser definidos por esquemas de API; atos de fala ou ontologias compartilhados podem estar ausentes, mas a explicitação da intenção e do significado depende de cada projeto.
## 3. Agentes LLM e Comunicação entre Frameworks

Agentes baseados em LLM podem usar diálogo em linguagem natural e ferramentas, mas a comunicação não migrou em uma única direção de JSON ou APIs para prompts. Sistemas costumam combinar dados estruturados de tarefas, estado, argumentos de ferramentas e eventos com conteúdo em linguagem natural.

### AutoGen: exemplo histórico e sucessor

O **AutoGen**, da Microsoft, foi um dos frameworks para aplicações com conversas entre vários agentes. Seu repositório foi arquivado em novembro de 2026 e não recebe mais manutenção. A Microsoft recomenda o Microsoft Agent Framework para novos projetos e oferece um guia de migração para usuários atuais do AutoGen. O diagrama abaixo mostra um ciclo de conversa histórico, não um protocolo universal de comunicação entre agentes.

```mermaid
graph LR
    UserProxy["User Proxy Agent"] -- "Instrução da tarefa (linguagem natural)" --> Assistant["Assistant Agent (LLM)"]
    Assistant -- "Proposta de código Python" --> UserProxy
    UserProxy -- "Resultado da execução / mensagem de erro" --> Assistant
    Assistant -- "Código corrigido" --> UserProxy
```

Os tipos de mensagem e o comportamento das conversas dependem do framework e da aplicação. Papéis e prompts orientam um agente, mas não definem por si só um protocolo interoperável.

### CrewAI e Orquestração de Tarefas

CrewAI permite organizar agentes com papéis e tarefas. As descrições das tarefas e os formatos dos resultados são definidos pela aplicação, que pode usar linguagem natural, saídas estruturadas ou ambas. Esse é um modelo de execução do framework, não um protocolo compartilhado por produtos distintos.

### LangGraph e Fluxos com Estado

LangGraph é um framework e runtime de orquestração para fluxos definidos com estado compartilhado, nós e arestas. Ele permite combinar etapas determinísticas com etapas conduzidas por modelos. O estado compartilhado dentro de um grafo não é, por si só, um padrão de comunicação entre agentes de frameworks diferentes.

## 4. Desafios de Projeto e Interoperabilidade

A comunicação entre agentes precisa equilibrar conteúdo flexível com dados que o software consiga validar e encaminhar.

1. **Interpretação e validação**: mensagens em linguagem natural e saídas de modelos podem ser ambíguas. Quando necessário, combine dados tipados, validação de esquema, verificações de permissão e revisão humana.
2. **Histórico e contexto**: manter toda a conversa pode aumentar o tamanho da entrada e o custo. Resumos e estado explícito ajudam, mas é preciso verificar se informações importantes não foram perdidas ou transferidas incorretamente.
3. **Interoperabilidade**: frameworks e serviços diferem nos formatos de mensagem e no ciclo de vida das tarefas. O protocolo aberto A2A já oferece um modelo comum para comunicação entre agentes, mas o suporte e a adoção variam; a compatibilidade precisa ser verificada.

## 5. A2A e MCP Atendem a Conexões Diferentes

Sistemas atuais combinam metadados estruturados e conteúdo em linguagem natural. A2A e MCP padronizam partes diferentes dessa comunicação.

### A2A: Comunicação entre Agentes

O protocolo aberto **Agent2Agent (A2A)** define um modelo comum de interação entre agentes independentes, incluindo descoberta e troca de tarefas. A existência de um padrão não torna automaticamente compatíveis os significados, permissões e implementações dos agentes; integração e validação continuam necessárias.

### MCP: Aplicações de IA e Sistemas Externos

**MCP (Model Context Protocol)** é um padrão aberto para conectar aplicações de IA a sistemas externos. Servidores MCP podem oferecer ferramentas, recursos e prompts para que clientes descubram e utilizem. MCP tem um papel diferente do A2A, voltado à comunicação entre agentes; os dois podem ser usados em conjunto.

### Segurança entre Organizações

A comunicação entre organizações exige decisões claras sobre autenticação, autorização, limites de confiança, auditoria e tratamento de falhas. Assinaturas e detecção de adulteração podem fazer parte do projeto, mas não provam por si só a identidade, capacidade ou segurança do comportamento de um agente.

## Conclusão

A comunicação entre agentes assumiu formas diferentes em KQML e FIPA-ACL, nas APIs Web e nos sistemas baseados em LLM. Mensagens estruturadas e linguagem natural continuam coexistindo. A2A trata da interação entre agentes; MCP conecta aplicações de IA a sistemas externos. Cada projeto precisa definir interoperabilidade, autenticação, autorização e validação de acordo com seus requisitos.

## 6. Referências

- [KQML: A Language and Protocol for Knowledge and Information Exchange](https://research.cs.umbc.edu/kqml/papers/kbkshtml/kbks.html)
- [A2A Protocol Specification v1.0](https://a2a-protocol.org/v1.0.0/specification/)
- [Linux Foundation: Agent2Agent Protocol Project](https://www.linuxfoundation.org/press/linux-foundation-launches-the-agent2agent-protocol-project-to-enable-secure-intelligent-communication-between-ai-agents)
- [Model Context Protocol: Introduction](https://modelcontextprotocol.io/docs/getting-started/intro)
- [Microsoft Agent Framework overview](https://learn.microsoft.com/en-us/agent-framework/overview/)
- [Migrate from AutoGen to Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework/migration-guide/from-autogen/)
- [LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview)
