---
title: "AI 에이전트 간의 통신 프로토콜 역사"
description: "KQML·FIPA-ACL부터 A2A·MCP까지, 에이전트 통신의 역사와 현재 표준을 정리합니다."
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

# AI 에이전트 간의 통신 프로토콜 역사

여러 소프트웨어 에이전트가 협력해 작업을 해결하는 **멀티 에이전트 시스템(MAS)**은 대규모 언어 모델(LLM)보다 먼저 연구되고 구현되었습니다. LLM은 일부 에이전트 설계에 자연어 생성과 유연한 도구 사용을 더했지만, 구조화 메시지나 API, 이벤트 기반 통신을 대체하지는 않았습니다. 시스템은 필요에 따라 이 방식을 조합합니다.

이 글은 KQML과 FIPA-ACL부터 현재의 LLM 시스템까지 에이전트 통신을 살펴보고, 프레임워크별 메시징과 현재의 개방형 A2A·MCP 프로토콜을 구분합니다.

## 1. 에이전트 통신의 여명기: 지식의 공유와 의도의 전달

1990년대, 에이전트 지향 소프트웨어 공학이 활발히 연구되는 가운데 여러 에이전트가 서로 지식을 공유하고 협력 행동을 취하기 위한 표준적인 통신 기법이 모색되었습니다.

### KQML (Knowledge Query and Manipulation Language)

KQML은 지식 기반 소프트웨어 간 정보 교환을 위한 언어이자 프로토콜로, DARPA의 지원을 받은 Knowledge Sharing Effort에서 개발되었습니다.
### FIPA-ACL (Foundation for Intelligent Physical Agents - Agent Communication Language)

**FIPA-ACL**은 FIPA가 표준화한 에이전트 통신 언어입니다. 메시지 행위는 화행 이론(Speech Act Theory)에 기반하며 의도한 의사소통 행위를 명시합니다.

FIPA-ACL 메시지의 구조는 주로 다음 요소로 구성됩니다.

- **Performative**: `inform`, `request`, `propose`, `cfp` (Call for Proposal) 등 통신의 의도.
- **Sender / Receiver**: 송신자와 수신자의 식별자.
- **Content**: 메시지의 구체적인 내용.
- **Language / Ontology**: Content를 기술하는 언어(예: KIF, SL) 및 참조하는 온톨로지.
- **Protocol**: 진행 중인 대화 프로토콜(예: Contract Net Protocol).

```mermaid
graph TD
    A["Agent A (Initiator)"] -- "cfp (Call for Proposal)" --> B["Agent B (Participant)"]
    A -- "cfp" --> C["Agent C (Participant)"]
    B -- "propose" --> A
    C -- "refuse" --> A
    A -- "accept-proposal" --> B
```

위는 유명한 **Contract Net Protocol (CNP)**의 예입니다. 작업을 위임하고 싶은 에이전트(Initiator)가 다른 에이전트(Participants)에게 제안을 요청(cfp)하고, 최적의 제안을 한 에이전트에게 작업을 할당(accept-proposal)한다는 협력 프로세스가 명확하게 정의되어 있었습니다.

## 2. 현대로의 전환기: 마이크로서비스와 REST/gRPC

JSON 기반 API가 서비스 통합에 널리 쓰이게 되었습니다. 계약은 대개 API 스키마로 정의됩니다. 공통 화행이나 온톨로지가 없을 수 있지만, 의도와 의미가 명시되는지는 각 API 설계에 달려 있습니다.
## 3. LLM 에이전트와 프레임워크 간 통신

LLM 기반 에이전트는 자연어 대화와 도구를 사용할 수 있지만, 통신 방식이 JSON이나 API에서 프롬프트로 한 방향으로 바뀐 것은 아닙니다. 실제 시스템은 작업 데이터, 상태, 도구 인수, 이벤트에는 구조화된 형식을 사용하고 내용이나 설명에는 자연어를 함께 사용합니다.

### 과거 사례 AutoGen과 후속 프레임워크

Microsoft의 **AutoGen**은 여러 에이전트의 대화를 다루던 프레임워크 중 하나입니다. 저장소는 2026년 11월 보관 처리되어 더 이상 유지보수되지 않습니다. Microsoft는 새 프로젝트에 Microsoft Agent Framework를 안내하고 기존 AutoGen 사용자를 위한 마이그레이션 가이드를 제공합니다. 아래 그림은 과거 대화 루프의 예이며 보편적인 에이전트 통신 프로토콜을 뜻하지 않습니다.

```mermaid
graph LR
    UserProxy["User Proxy Agent"] -- "작업 지시 (자연어)" --> Assistant["Assistant Agent (LLM)"]
    Assistant -- "Python 코드 제안" --> UserProxy
    UserProxy -- "코드 실행 결과 / 오류 메시지" --> Assistant
    Assistant -- "수정된 코드" --> UserProxy
```

메시지 유형과 대화 동작은 프레임워크와 애플리케이션의 설계에 따라 달라집니다. 역할과 프롬프트만으로 서로 다른 시스템이 함께 쓸 수 있는 프로토콜이 정해지는 것은 아닙니다.

### CrewAI와 작업 오케스트레이션

CrewAI에서는 역할을 가진 에이전트와 작업을 조합해 처리를 구성합니다. 작업 설명과 결과 형식은 애플리케이션에 따라 자연어, 구조화된 출력 또는 둘의 조합으로 정할 수 있습니다. 이는 CrewAI 내부의 실행 모델이며 서로 다른 제품을 잇는 공통 프로토콜은 아닙니다.

### LangGraph와 상태 기반 워크플로

LangGraph는 공유 상태, 노드, 엣지로 워크플로를 정의하는 오케스트레이션 프레임워크이자 런타임입니다. 결정적 단계와 모델 주도 단계를 함께 구성할 수 있습니다. 그래프 안에서 공유하는 상태를 서로 다른 프레임워크의 에이전트 간 통신 표준과 혼동하면 안 됩니다.

## 4. 설계 과제와 상호운용성

에이전트 통신에서는 유연한 내용과 소프트웨어가 검증하고 전달할 수 있는 데이터를 함께 고려해야 합니다.

1. **해석과 검증**: 자연어 메시지와 모델 출력은 모호할 수 있습니다. 필요한 경우 타입이 있는 데이터, 스키마 검증, 권한 검사, 사람의 확인을 조합합니다.
2. **대화 기록과 컨텍스트 관리**: 대화 전체를 계속 유지하면 입력량과 비용이 커집니다. 요약과 명시적 상태가 도움이 될 수 있지만, 중요한 정보가 빠지거나 잘못 이어지지 않았는지 확인해야 합니다.
3. **상호운용성**: 프레임워크와 서비스마다 메시지 형식과 작업 수명주기가 다릅니다. 에이전트 간 통신을 위한 오픈 프로토콜 A2A가 공개되었지만, 채택과 구현 지원에는 차이가 있어 실제 호환성을 확인해야 합니다.

## 5. A2A와 MCP가 다루는 연결

현재 시스템은 구조화된 메타데이터와 자연어 내용을 함께 사용합니다. A2A와 MCP는 서로 다른 연결 방식을 표준화합니다.

### A2A: 에이전트 간 통신

오픈 **Agent2Agent(A2A)** 프로토콜은 독립된 에이전트 간 공통 상호작용 모델을 정하고, 능력 탐색과 작업 교환을 지원합니다. 표준이 있다는 사실만으로 에이전트의 의미, 권한, 구현이 자동으로 호환되는 것은 아니므로 통합과 검증이 필요합니다.

### MCP: AI 애플리케이션과 외부 시스템

**MCP(Model Context Protocol)**는 AI 애플리케이션을 외부 시스템에 연결하는 오픈 표준입니다. MCP 서버는 도구, 리소스, 프롬프트를 공개하고 클라이언트 앱이 이를 탐색하고 사용할 수 있습니다. MCP는 에이전트 간 통신을 다루는 A2A와 역할이 다르며 두 프로토콜은 함께 사용할 수 있습니다.

### 조직 간 보안

조직을 넘는 에이전트 통신에서는 인증, 권한, 신뢰 경계, 감사, 실패 처리를 명확히 해야 합니다. 서명과 변조 탐지는 설계의 일부가 될 수 있지만, 그것만으로 상대의 신원, 능력, 안전한 동작을 증명하지는 못합니다.

## 결론

에이전트 통신은 KQML과 FIPA-ACL, 웹 API, LLM 기반 시스템에서 서로 다른 방식을 사용해 왔으며 지금도 구조화된 메시지와 자연어가 함께 쓰입니다. A2A는 에이전트 간 상호작용을, MCP는 AI 애플리케이션과 외부 시스템의 연결을 다룹니다. 어느 방식을 쓰더라도 상호운용성, 인증, 권한, 검증을 구체적인 요구에 맞춰 설계해야 합니다.

## 6. 참고 자료

- [KQML: A Language and Protocol for Knowledge and Information Exchange](https://research.cs.umbc.edu/kqml/papers/kbkshtml/kbks.html)
- [A2A Protocol Specification v1.0](https://a2a-protocol.org/v1.0.0/specification/)
- [Linux Foundation: Agent2Agent Protocol Project](https://www.linuxfoundation.org/press/linux-foundation-launches-the-agent2agent-protocol-project-to-enable-secure-intelligent-communication-between-ai-agents)
- [Model Context Protocol: Introduction](https://modelcontextprotocol.io/docs/getting-started/intro)
- [Microsoft Agent Framework overview](https://learn.microsoft.com/en-us/agent-framework/overview/)
- [Migrate from AutoGen to Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework/migration-guide/from-autogen/)
- [LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview)
