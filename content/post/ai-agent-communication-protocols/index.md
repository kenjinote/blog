---
title: "AIエージェント間の通信プロトコル史"
description: "KQML・FIPA-ACLからA2A・MCPまで、エージェント間通信の歴史と現在の規格を整理します。"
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

# AIエージェント間の通信プロトコル史

複数のソフトウェアエージェントが連携して課題を解く**マルチエージェントシステム（MAS）**は、LLMより前から研究・実装されてきました。LLMはエージェントの設計に自然言語処理や生成を取り入れましたが、通信の仕組みが一律に置き換わったわけではありません。実際のシステムでは、構造化メッセージ、API、イベント、自然言語を目的に応じて組み合わせます。

本記事では、KQMLやFIPA-ACLなどの初期のエージェント通信方式から、LLMエージェントのメッセージ交換、現在のA2AとMCPまでを整理します。歴史上の例と、現在利用できる相互運用の規格を区別して説明します。

## 1. エージェント通信の黎明期：知識の共有と意図の伝達

1990年代、エージェント指向ソフトウェア工学が盛んに研究される中、複数のエージェントが相互に知識を共有し、協調行動をとるための標準的な通信手法が模索されました。

### KQML (Knowledge Query and Manipulation Language)

KQMLは、DARPA支援のKnowledge Sharing Effortで検討された、知識ベースのソフトウェア間の情報交換を支援する言語およびプロトコルです。KQMLの最大の特徴は、メッセージの内容（ペイロード）と、そのメッセージの「意図」（Performative）を分離したことです。
例えば、`ask-if`（質問）、`tell`（通知）、`subscribe`（購読）といった意図を示すタグをメッセージに付与することで、エージェントは相手がどのようなアクションを求めているのかを解釈できました。

### FIPA-ACL (Foundation for Intelligent Physical Agents - Agent Communication Language)

**FIPA-ACL**は、FIPAが標準化したエージェント通信言語です。通信行為の意味を明示する設計で、発話行為理論（Speech Act Theory）に基づいています。

FIPA-ACLメッセージの構造は、主に以下の要素で構成されます。

- **Performative**: `inform`, `request`, `propose`, `cfp` (Call for Proposal) などの通信の意図。
- **Sender / Receiver**: 送信者と受信者の識別子。
- **Content**: メッセージの具体的な内容。
- **Language / Ontology**: Contentを記述する言語（例: KIF, SL）および参照するオントロジー。
- **Protocol**: 進行中の対話プロトコル（例: Contract Net Protocol）。

```mermaid
graph TD
    A["Agent A (Initiator)"] -- "cfp (Call for Proposal)" --> B["Agent B (Participant)"]
    A -- "cfp" --> C["Agent C (Participant)"]
    B -- "propose" --> A
    C -- "refuse" --> A
    A -- "accept-proposal" --> B
```

上記は、有名な**Contract Net Protocol (CNP)**の例です。タスクを委譲したいエージェント（Initiator）が、他のエージェント（Participants）に提案を求め（cfp）、最適な提案をしたエージェントにタスクを割り当てる（accept-proposal）という協調プロセスが明確に定義されていました。

## 2. 現代への転換期：マイクロサービスとREST/gRPC

2000年代後半から2010年代にかけて、Webの進化とともにソフトウェアアーキテクチャはSOA（サービス指向アーキテクチャ）から**マイクロサービスアーキテクチャ**へと移行しました。
この時代、エージェント間の通信は、独自のプロトコル（FIPA-ACLなど）よりも、標準的なWeb技術（HTTP/REST, WebSockets, メッセージキュー、のちにgRPC）に依存するようになりました。

JSON形式でのJSONなどの形式を使うAPIが広く利用され、サービス間の契約は各APIのスキーマで定義されることが多くなりました。FIPA-ACLのような共通の発話行為やオントロジーが使われない場合もありますが、意図や意味が必ず失われるわけではなく、APIの設計に左右されます。

## 3. LLMの台頭と自然言語によるエージェント通信

2020年代にLLMを使うエージェントが広まり、自然言語での対話やツール利用を組み込むシステムが増えました。ただし、エージェント間通信がJSONやAPIから自然言語へ一方向に移ったわけではありません。多くの構成では、タスクや状態、ツール引数に構造化データを使い、説明や内容に自然言語を使います。

### AutoGenの歴史的な対話例と後継フレームワーク

Microsoftの**AutoGen**は、複数エージェントの対話を扱ったフレームワークの一つでした。リポジトリは2026年11月にアーカイブされ、現在は保守されていません。Microsoftは新規開発にMicrosoft Agent Frameworkを案内し、既存AutoGen利用者向けの移行ガイドを公開しています。次の図はAutoGenで見られた会話ループの例であり、全エージェントに共通する通信仕様ではありません。

```mermaid
graph LR
    UserProxy["User Proxy Agent"] -- "タスクの指示 (自然言語)" --> Assistant["Assistant Agent (LLM)"]
    Assistant -- "Pythonコードの提案" --> UserProxy
    UserProxy -- "コードの実行結果 / エラーメッセージ" --> Assistant
    Assistant -- "修正されたコード" --> UserProxy
```

エージェントの会話形式やメッセージ型は、フレームワークとアプリケーションの設計によって異なります。役割やプロンプトだけで相互運用可能な通信プロトコルが定まるわけではありません。Microsoft Agent FrameworkはエージェントとワークフローのSDKで、AutoGenの移行先として案内されています。

### CrewAIとロールベースの協調

**CrewAI**は、エージェントに明確な「役割（Role）」「目標（Goal）」「バックストーリー（Backstory）」を与え、チームとして機能させるフレームワークです。
CrewAIでは、役割を持つエージェントとタスクを組み合わせて処理を構成できます。タスクの説明や結果の形式はアプリケーションに応じて設計され、自然言語と構造化出力のどちらも使えます。これはCrewAI内の実行モデルであり、異なる製品間の共通プロトコルを意味しません。

### LangGraphによるステートフルな制御

**LangGraph**は、共有状態、ノード、エッジを使ってワークフローを定義するオーケストレーションのフレームワーク兼ランタイムです。決定的な処理とLLM駆動の処理を同じグラフに組み込めます。グラフ内の状態共有を、別フレームワークのエージェント間で使える通信規格と混同しないことが重要です。

## 4. 現代のMASが抱える通信の課題

LLMを使う通信では、自然言語の柔軟さと機械が検証しやすい形式の両方を考慮する必要があります。主な設計課題には次があります。

1. **解釈と検証**: 自然言語や生成結果には曖昧さがあり、受信側が意図を取り違えることがあります。型付きデータ、スキーマ検証、権限チェック、人間の確認などを必要に応じて組み合わせます。
2. **履歴とコンテキストの管理**: 会話履歴をすべて保持すると、モデルの入力上限や処理費用に影響します。要約や状態管理を使う設計でも、重要な情報の欠落や誤った引き継ぎを確認する必要があります。
3. **相互運用性**: フレームワークやサービスごとにメッセージ形式やライフサイクルが異なるため、連携には変換や合意が要ります。現在はエージェント間通信のオープン規格A2Aが公開されていますが、採用状況や実装差は個別に確認する必要があります。

## 5. 新たな標準プロトコルに向けた展望

エージェント間通信の標準化は、将来の構想だけではありません。A2AとMCPは対象が異なるオープン規格として公開されています。

### 構造化データと自然言語のハイブリッド

実際の通信では、送信者、タスク状態、形式などを構造化して、本文に自然言語やファイルを含める設計が使われています。A2Aは独立したエージェント間で能力の発見やタスクのやり取りを行うための共通モデルとプロトコルを定めます。規格の存在だけで、異なるエージェントの意味や権限が自動的に一致するわけではありません。

### MCP: AIアプリケーションと外部システム

**MCP (Model Context Protocol)**は、AIアプリケーションを外部システムに接続するオープン規格です。サーバーはツール、リソース、プロンプトを公開でき、クライアント側のAIアプリがそれらを利用します。MCPはエージェント同士のタスク通信を定めるA2Aとは役割が異なり、両者は組み合わせて使えます。

### 分散型エージェントネットワーク

組織をまたぐエージェント通信では、認証、権限、信頼境界、監査、障害時の扱いが重要です。署名や改ざん検知は設計の一部になり得ますが、それだけで相手の能力や行動の安全性を保証するものではありません。

## おわりに

エージェント通信は、KQMLやFIPA-ACL、Web API、LLMエージェントの各時代で異なる形を取り、現在も構造化メッセージと自然言語を組み合わせています。A2Aはエージェント間、MCPはAIアプリケーションと外部システム間の接続を扱います。どの方式を採用する場合も、相互運用性、認証、権限、検証を具体的なシステム要件に合わせて設計する必要があります。

## 6. 参考資料

- [KQML: A Language and Protocol for Knowledge and Information Exchange](https://research.cs.umbc.edu/kqml/papers/kbkshtml/kbks.html)
- [A2A Protocol Specification v1.0](https://a2a-protocol.org/v1.0.0/specification/)
- [Linux Foundation: Agent2Agent Protocol Project](https://www.linuxfoundation.org/press/linux-foundation-launches-the-agent2agent-protocol-project-to-enable-secure-intelligent-communication-between-ai-agents)
- [Model Context Protocol: Introduction](https://modelcontextprotocol.io/docs/getting-started/intro)
- [Microsoft Agent Framework overview](https://learn.microsoft.com/en-us/agent-framework/overview/)
- [Migrate from AutoGen to Microsoft Agent Framework](https://learn.microsoft.com/en-us/agent-framework/migration-guide/from-autogen/)
- [LangGraph overview](https://docs.langchain.com/oss/python/langgraph/overview)
