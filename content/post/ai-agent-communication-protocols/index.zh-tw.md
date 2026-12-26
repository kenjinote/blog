---
title: "AI 代理間的通訊協定史"
description: "從 KQML、FIPA-ACL 到 A2A、MCP：整理代理通訊的歷史與現行標準。"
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

# AI 代理間的通訊協定史

多個軟體代理合作解決任務的**多代理系統（MAS）**早在大型語言模型（LLM）出現前就已存在。LLM 為部分代理設計加入自然語言生成與彈性使用工具的能力，但沒有取代結構化訊息、API 或事件式通訊。系統會依需求組合這些機制。

本文從 KQML 與 FIPA-ACL 梳理至現代 LLM 系統，並區分框架專屬訊息與目前的開放協定 A2A、MCP。

## 1. 代理通訊的黎明期：知識共享與意圖傳達

1990 年代，在代理導向軟體工程研究盛行的背景下，人們開始探索能讓多個代理相互共享知識並採取協同行動的標準通訊方法。

### KQML (Knowledge Query and Manipulation Language)

KQML 是知識型軟體之間交換資訊的語言與協定，源自 DARPA 支援的 Knowledge Sharing Effort。
### FIPA-ACL (Foundation for Intelligent Physical Agents - Agent Communication Language)

**FIPA-ACL** 是由 FIPA 標準化的代理通訊語言。其訊息行為以言語行為理論（Speech Act Theory）為基礎，明確表達預期的溝通行為。

FIPA-ACL 訊息的結構主要由以下元素組成：

- **Performative**: `inform`、`request`、`propose`、`cfp` (Call for Proposal) 等通訊的意圖。
- **Sender / Receiver**: 發送者與接收者的識別碼。
- **Content**: 訊息的具體內容。
- **Language / Ontology**: 描述 Content 所使用的語言（例：KIF、SL）以及參考的本體論（Ontology）。
- **Protocol**: 進行中的對話協定（例：Contract Net Protocol）。

```mermaid
graph TD
    A["Agent A (Initiator)"] -- "cfp (Call for Proposal)" --> B["Agent B (Participant)"]
    A -- "cfp" --> C["Agent C (Participant)"]
    B -- "propose" --> A
    C -- "refuse" --> A
    A -- "accept-proposal" --> B
```

上述是著名的**合約網路協定 (Contract Net Protocol, CNP)** 範例。明確定義了這樣的協同過程：希望委派任務的代理（Initiator）向其他代理（Participants）徵求提案（cfp），並將任務分配給提出最佳提案的代理（accept-proposal）。

## 2. 邁向現代的轉型期：微服務與 REST/gRPC

從 2000 年代後半到 2010 年代，隨著 Web 的進化，軟體架構也從 SOA（服務導向架構）轉型為**微服務架構**。
在這個時代，代理間的通訊不再依賴專有的協定（如 FIPA-ACL），而是開始仰賴標準的 Web 技術（HTTP/REST、WebSockets、訊息佇列，以及後來的 gRPC）。

以 JSON 為基礎的 API 廣泛用於服務整合。其契約常由 API 結構描述定義；系統可能沒有共用的言語行為或本體，但意圖與意義是否明確仍取決於各自的設計。
## 3. LLM 代理與框架間通訊

以 LLM 為基礎的代理可以使用自然語言對話與工具，但通訊並未從 JSON 或 API 單向轉向提示詞。實際系統常把結構化的任務資料、狀態、工具參數與事件，和自然語言內容結合使用。

### AutoGen：歷史案例與後繼框架

Microsoft 的 **AutoGen** 曾是支援多代理對話應用的框架之一。其儲存庫於 2026 年 11 月封存，現已停止維護。Microsoft 建議新專案使用 Microsoft Agent Framework，並提供現有 AutoGen 使用者的遷移指南。下圖是歷史對話循環的示例，並非通用的代理通訊協定。

```mermaid
graph LR
    UserProxy["User Proxy Agent"] -- "任務指示（自然語言）" --> Assistant["Assistant Agent (LLM)"]
    Assistant -- "Python 程式碼提案" --> UserProxy
    UserProxy -- "執行結果 / 錯誤訊息" --> Assistant
    Assistant -- "修正後的程式碼" --> UserProxy
```

訊息類型與對話行為取決於框架和應用程式的設計。角色和提示詞可以引導代理，但本身並不能定義可互通的協定。

### CrewAI 與任務編排

CrewAI 可依角色和任務組織代理。任務描述與結果格式由應用程式決定，可使用自然語言、結構化輸出或兩者並用。這是框架內的執行模型，不是不同產品共用的通訊協定。

### LangGraph 與有狀態工作流程

LangGraph 是一種編排框架與執行環境，透過共享狀態、節點和邊來定義工作流程，並可結合確定性步驟與模型驅動步驟。圖內共享的狀態本身並不是不同框架代理間的通訊標準。

## 4. 設計挑戰與互通性

代理通訊需要兼顧內容的彈性，以及軟體可驗證與路由的資料。

1. **解讀與驗證**：自然語言訊息和模型輸出可能有歧義。必要時可結合具型別資料、結構驗證、權限檢查與人工審核。
2. **歷史記錄與上下文管理**：保留完整對話可能增加輸入量與成本。摘要和明確狀態有幫助，但仍需確認重要資訊沒有遺失或錯誤傳遞。
3. **互通性**：不同框架和服務的訊息格式與任務生命週期各異。開放的 A2A 協定為代理間通訊提供共同模型，但實作支援與採用情況不同，仍需驗證相容性。

## 5. A2A 與 MCP 處理不同連線

目前的系統會結合結構化中繼資料與自然語言內容。A2A 與 MCP 標準化的是不同類型的通訊。

### A2A：代理間通訊

開放的 **Agent2Agent（A2A）**協定為獨立代理定義共同互動模型，包括能力探索與任務交換。標準的存在不會讓代理的語意、權限或實作自動相容，因此仍需整合與驗證。

### MCP：AI 應用程式與外部系統

**MCP（Model Context Protocol）**是連接 AI 應用程式與外部系統的開放標準。MCP 伺服器可提供工具、資源和提示，讓用戶端探索與使用。MCP 與著重代理間通訊的 A2A 職責不同，兩者可以搭配使用。

### 跨組織安全

跨組織代理通訊需要明確規劃驗證、授權、信任邊界、稽核與故障處理。簽章和竄改偵測可以納入設計，但不能單獨證明代理身分、能力或行為安全。

## 結語

代理通訊在 KQML、FIPA-ACL、Web API 與 LLM 系統中採用過不同機制；結構化訊息與自然語言至今仍並存。A2A 處理代理間互動，MCP 則連接 AI 應用程式與外部系統。各系統仍需依自身需求設計互通性、驗證、授權與檢查機制。

## 6. 參考資料

- [KQML: A Language and Protocol for Knowledge and Information Exchange](https://research.cs.umbc.edu/kqml/papers/kbkshtml/kbks.html)
- [A2A Protocol Specification v1.0](https://a2a-protocol.org/v1.0.0/specification/)
- [Linux Foundation: Agent2Agent Protocol Project](https://www.linuxfoundation.org/press/linux-foundation-launches-the-agent2agent-protocol-project-to-enable-secure-intelligent-communication-between-ai-agents)
- [Model Context Protocol: Introduction](https://modelcontextprotocol.io/docs/getting-started/intro)
- [Microsoft Agent Framework overview](https://learn.microsoft.com/en-us/agent-framework/overview/)
- [Migrate from AutoGen to Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework/migration-guide/from-autogen/)
- [LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview)
