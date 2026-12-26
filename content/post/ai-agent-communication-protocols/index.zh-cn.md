---
title: "AI智能体间通信协议发展史"
description: "从 KQML、FIPA-ACL 到 A2A、MCP：梳理智能体通信的历史与现行标准。"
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

# AI智能体间通信协议发展史

多个软件智能体协作解决任务的**多智能体系统（MAS）**早于大型语言模型（LLM）就已存在。LLM 为部分智能体设计加入了自然语言生成和灵活使用工具的能力，但没有取代结构化消息、API 或基于事件的通信。系统会按需组合这些机制。

本文从 KQML 和 FIPA-ACL 梳理到当前的 LLM 系统，并区分框架专用消息与现有开放协议 A2A、MCP。

## 1. 智能体通信的黎明期：知识共享与意图传递

20世纪90年代，随着面向智能体的软件工程研究的兴起，人们探索了多种标准的通信方法，以便多个智能体能够相互共享知识并采取协作行动。

### KQML (Knowledge Query and Manipulation Language)

KQML 是知识型软件之间交换信息的语言和协议，起源于 DARPA 支持的 Knowledge Sharing Effort。
### FIPA-ACL (Foundation for Intelligent Physical Agents - Agent Communication Language)

**FIPA-ACL** 是由 FIPA 标准化的智能体通信语言。其消息行为借鉴言语行为理论（Speech Act Theory），明确表达预期的交际行为。

FIPA-ACL消息的结构主要由以下要素组成：

- **Performative**: 通信的意图，如`inform`, `request`, `propose`, `cfp` (Call for Proposal)等。
- **Sender / Receiver**: 发送者和接收者的标识符。
- **Content**: 消息的具体内容。
- **Language / Ontology**: 描述Content所使用的语言（例如：KIF, SL）以及引用的本体（Ontology）。
- **Protocol**: 正在进行的对话协议（例如：Contract Net Protocol）。

```mermaid
graph TD
    A["Agent A (Initiator)"] -- "cfp (Call for Proposal)" --> B["Agent B (Participant)"]
    A -- "cfp" --> C["Agent C (Participant)"]
    B -- "propose" --> A
    C -- "refuse" --> A
    A -- "accept-proposal" --> B
```

上图是著名的**契约网协议 (Contract Net Protocol, CNP)**示例。该协议明确定义了一个协作过程：希望委派任务的智能体（Initiator）向其他智能体（Participants）征求提案（cfp），然后将任务分配给提出最佳提案的智能体（accept-proposal）。

## 2. 迈向现代的转折期：微服务与REST/gRPC

从2000年代后期到2010年代，随着Web的发展，软件架构从SOA（面向服务的架构）过渡到了**微服务架构**。
在这个时代，智能体之间的通信不再依赖像FIPA-ACL这样专门的协议，而是转向依赖标准的Web技术（HTTP/REST、WebSockets、消息队列以及后来的gRPC）。

基于 JSON 的 API 广泛用于服务集成。它们的契约通常由 API 架构定义；系统可能不采用共享的言语行为或本体，但意图和含义是否明确取决于具体设计。
## 3. LLM 智能体与框架间通信

基于 LLM 的智能体可以使用自然语言对话和工具，但通信方式并没有从 JSON 或 API 单向转向提示词。实际系统常把结构化的任务数据、状态、工具参数和事件，与自然语言内容结合起来。

### AutoGen：历史示例及其后继框架

Microsoft 的 **AutoGen** 曾是支持多智能体对话应用的框架之一。其代码库于 2026 年 11 月归档，不再维护。Microsoft 建议新项目使用 Microsoft Agent Framework，并为现有 AutoGen 用户提供迁移指南。下图展示的是一种历史对话循环，并非通用的智能体通信协议。

```mermaid
graph LR
    UserProxy["User Proxy Agent"] -- "任务指令（自然语言）" --> Assistant["Assistant Agent (LLM)"]
    Assistant -- "Python 代码提议" --> UserProxy
    UserProxy -- "代码执行结果 / 错误信息" --> Assistant
    Assistant -- "修正后的代码" --> UserProxy
```

消息类型和对话行为取决于框架与应用的设计。角色和提示词可以引导智能体，但仅凭它们无法定义可互操作的协议。

### CrewAI 与任务编排

CrewAI 可将具有角色的智能体与任务组织起来。任务描述和结果格式由应用决定，可以使用自然语言、结构化输出或两者结合。这是框架内部的执行模型，不是不同产品之间的通用协议。

### LangGraph 与有状态工作流

LangGraph 是一种编排框架和运行时，使用共享状态、节点和边定义工作流，可以组合确定性步骤与模型驱动步骤。图内共享状态本身并不是不同框架智能体之间的通信标准。

## 4. 设计挑战与互操作性

智能体通信需要兼顾内容的灵活性，以及软件可验证和路由的数据。

1. **解释与验证**：自然语言消息和模型输出可能存在歧义。可按需结合类型化数据、架构验证、权限检查和人工审核。
2. **历史与上下文管理**：保留完整对话会增加输入规模和成本。摘要与显式状态可能有帮助，但仍需检查重要信息是否丢失或传递错误。
3. **互操作性**：不同框架和服务的消息格式与任务生命周期各不相同。开放的 A2A 协议为智能体间通信提供了共同模型，但实现支持和采用程度不同，仍需验证兼容性。

## 5. A2A 与 MCP 面向不同连接

当前系统会组合结构化元数据与自然语言内容。A2A 和 MCP 标准化的是不同类型的连接。

### A2A：智能体间通信

开放的 **Agent2Agent（A2A）**协议为独立智能体定义通用交互模型，包括能力发现和任务交换。标准的存在不会让各智能体的语义、权限和实现自动兼容，因此仍需集成与验证。

### MCP：AI 应用与外部系统

**MCP（Model Context Protocol）**是连接 AI 应用与外部系统的开放标准。MCP 服务器可以提供工具、资源和提示，供客户端发现和使用。MCP 与面向智能体间通信的 A2A 职责不同，两者可以组合使用。

### 跨组织安全

跨组织通信需要明确身份认证、授权、信任边界、审计和故障处理。签名与篡改检测可以成为设计的一部分，但不能单独证明对方身份、能力或行为安全。

## 结语

从 KQML、FIPA-ACL 到 Web API 和 LLM 系统，智能体通信采用过不同机制；结构化消息与自然语言如今仍并存。A2A 处理智能体间交互，MCP 连接 AI 应用与外部系统。无论采用哪种方式，都需要根据具体需求设计互操作性、认证、授权和验证。

## 6. 参考资料

- [KQML: A Language and Protocol for Knowledge and Information Exchange](https://research.cs.umbc.edu/kqml/papers/kbkshtml/kbks.html)
- [A2A Protocol Specification v1.0](https://a2a-protocol.org/v1.0.0/specification/)
- [Linux Foundation: Agent2Agent Protocol Project](https://www.linuxfoundation.org/press/linux-foundation-launches-the-agent2agent-protocol-project-to-enable-secure-intelligent-communication-between-ai-agents)
- [Model Context Protocol: Introduction](https://modelcontextprotocol.io/docs/getting-started/intro)
- [Microsoft Agent Framework overview](https://learn.microsoft.com/en-us/agent-framework/overview/)
- [Migrate from AutoGen to Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework/migration-guide/from-autogen/)
- [LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview)
