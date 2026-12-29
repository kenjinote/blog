---
title: "gRPC與Protocol Buffers：高效的微服務間通訊"
description: "介紹gRPC如何使用Protocol Buffers與HTTP/2，以及實際優勢與取捨。"
slug: "grpc-and-protocol-buffers"
categories: ["technology", "software-development"]
tags: ["tech", "grpc", "protocol-buffers", "microservices", "network"]
date: 2026-09-27T13:47:26+09:00
image: "eyecatch.jpg"
---

在現代的系統開發中，採用微服務架構已成為標準的選擇。雖然各服務能獨立擴展、使用不同語言或技術堆疊進行開發是一大優勢，但服務間的通訊（行程間通訊）對系統效能與可靠性的影響，卻變得前所未有地巨大。

HTTP API與JSON廣泛用於微服務間通訊。依據用途，**gRPC**與**Protocol Buffers (Protobuf)**可讓具型別的API定義與串流傳輸更容易使用。哪種方案較合適，取決於用戶端類型、維運需求與實測效能。

本文將詳細解說為何gRPC與Protocol Buffers如此強大、其運作機制與優勢、與JSON/REST的比較，以及實際導入時會面臨的挑戰。

## 1. REST與JSON的極限

為了理解gRPC的優勢，首先必須釐清傳統的REST + JSON方法所面臨的問題。

### JSON的解析成本與資料大小

JSON (JavaScript Object Notation) 是一種基於文字的格式，擁有易於人類閱讀的極大優勢。然而，這對電腦來說卻未必有效率。

1. **資料大小容易膨脹**：JSON每次都會將欄位名稱作為字串傳送。例如在 `{"user_id": 12345, "status": "active"}` 這樣的資料中，鍵名與括號等中介資料（metadata）所佔用的位元組數量，往往比實際的承載資料（payload，即12345與active）還要多。
2. **序列化與反序列化的負載**：將字串轉換為數值或物件的處理（解析處理），會顯著消耗CPU資源。特別是在微服務間有大量訊息往來的環境中，這些解析成本積少成多，將導致巨大的延遲與CPU使用率的攀升。

### HTTP/1.1的瓶頸

傳統的REST API主要在HTTP/1.1上運作。HTTP/1.1存在著以下結構性的限制。

- **並行限制**：在HTTP/1.1持續連線中，回應必須依請求順序傳回。同時處理多個請求時常使用多條連線；HTTP/2則會多工處理串流。
- **標頭表示方式**：HTTP/1.1標頭採文字格式。HTTP/2使用HPACK壓縮標頭；也可能在HTTP/1.1訊息之外使用其他壓縮方式。
- **通訊模型**：常見的HTTP API由客戶端發起請求並接收回應。若要持續接收伺服器事件或雙向通訊，也可使用Server-Sent Events與WebSocket。

## 2. 什麼是Protocol Buffers (Protobuf)？

由Google開發的**Protocol Buffers**（簡稱Protobuf）是一種可擴充、與語言及平台無關的結構化資料序列化機制。其二進位格式可能比JSON等文字格式更小，但大小與速度差異取決於資料、實作、壓縮方式和工作負載。

### 二進位序列化的威力

Protobuf會將資料編碼為二進位格式。它不會像JSON那樣將欄位名稱當作字串傳送，而是使用預先定義好的整數「標籤（欄位編號）」來識別資料。

```protobuf
// user.proto
syntax = "proto3";

package user;

message UserRequest {
  int32 user_id = 1;
  string include_details = 2;
}

message UserResponse {
  int32 user_id = 1;
  string name = 2;
  bool is_active = 3;
}
```

此 `.proto` 檔案中的綱要用來將資料編碼為二進位序列。Protobuf同樣需要編碼與解碼，並非不解析資料就能直接映射到結構體。與JSON相比的大小與速度差異不能一概而論，應以預計使用的資料和實作進行基準測試。

### 綱要驅動開發 (Schema-Driven Development)

Protobuf會將API規格（綱要）明確定義在 `.proto` 檔案中，作為工具可讀取的介面描述；但僅靠該檔案無法保證文件與實作始終一致。
透過protoc與適當的外掛程式，可以產生C++、Java、Python、Go、Ruby、C#等語言的程式碼。生成的程式碼有助於使用符合綱要的型別與API，但不會自動驗證執行階段的輸入。
從這份 `.proto` 檔案出發，可使用protoc編譯器自動生成C++、Java、Python、Go、Ruby、C#等多種語言的資料存取類別。這解決了API開發中「文件與實作脫節」這個永恆的難題。

## 3. gRPC的架構與HTTP/2

**gRPC** 是一個高效能的開源RPC (Remote Procedure Call) 框架，它正是使用Protocol Buffers作為介面定義語言 (IDL) 以及底層的訊息交換格式。

```mermaid
graph TD
    A["用戶端應用程式（C++）"] -- "gRPC 存根" --> B["HTTP/2 傳輸"]
    B -- "二進位串流" --> C["HTTP/2 傳輸"]
    C -- "gRPC 伺服器" --> D["伺服器應用程式（Go）"]
```

gRPC最大的特徵在於，它全面採用了**HTTP/2**作為通訊協定。

### 基於HTTP/2的通訊革命

HTTP/2的設計旨在解決HTTP/1.1所面臨的許多問題。

1. **多工處理 (Multiplexing)**：多個請求與回應串流可透過單一 TCP 連線同時傳送與接收。這有助於避免 HTTP/1.1 等待前一個回應時的應用層阻塞，並降低建立連線的成本；但無法消除 TCP 層的隊頭阻塞，封包遺失仍可能延遲共用該連線的多個串流。
2. **二進位分幀 (Binary Framing)**：與HTTP/1.1基於文字的協定不同，HTTP/2會將所有資料分割成二進位幀 (frame) 來傳送。這與Protobuf的二進位資料非常契合。
3. **標頭壓縮 (HPACK)**：高效率地壓縮冗長的HTTP標頭，以節省網路頻寬。

### 4種通訊模型

gRPC活用了HTTP/2的串流功能，提供了不侷限於單純請求與回應的4種通訊模型。

1. **Unary RPC (單一RPC)**：客戶端發送一個請求，伺服器回傳一個回應。這是最接近一般REST API的形式。
2. **Server Streaming RPC (伺服器串流RPC)**：客戶端發送一個請求，伺服器回傳一個資料流（多個回應）。適用於需分批回傳大量資料的情況。
3. **Client Streaming RPC (客戶端串流RPC)**：客戶端發送一個資料流，伺服器回傳一個回應。適合用於大容量檔案上傳等場景。
4. **Bidirectional Streaming RPC (雙向串流RPC)**：客戶端與伺服器雙方皆使用獨立的串流來傳送與接收資料。非常適合聊天應用程式或即時連線遊戲等複雜的雙向即時通訊。

## 4. 在微服務環境中gRPC的優勢

在微服務架構中，採用gRPC所能獲得的具體優勢如下：

### 壓倒性的效能

在某些工作負載中，二進位序列化與HTTP/2多工處理可減少資料量或連線數。應在目標環境測量延遲，並考量RPC數量、訊息大小、網路狀況與實作方式。

### 跨越語言隔閡的協同合作

在現代系統中，機器學習元件用Python編寫、高流量的API Gateway用Go編寫、而遺留的後端則用Java編寫，這類「多語言 (Polyglot)」環境並不罕見。
只要使用gRPC與Protobuf，僅需共享 `.proto` 檔案，即可自動生成針對各語言最佳化的通訊程式碼。開發者無需再撰寫低階的網路處理或JSON解析程式碼，能夠更專注於商業邏輯的實作。

### 堅固的型別安全性與向下相容性

生成程式碼與靜態型別有助於在開發期間找出部分型別或欄位名稱錯誤。接收資料仍需在執行階段驗證，JSON API也能加入綱要驗證。
Protobuf欄位編號有助於進行相容性變更，但不會自動保證相容。變更欄位型別等操作可能中斷通訊。刪除欄位後，應將其編號與名稱標記為 `reserved`，並依照Protobuf相容性指南避免重複使用。

## 5. 導入gRPC的挑戰與對策

雖然gRPC非常強大，但在導入時仍會面臨一些門檻。

### 與瀏覽器的相容性

瀏覽器的標準Web API在直接呼叫原生gRPC時有所限制。gRPC-Web讓瀏覽器能呼叫gRPC服務；其官方實作不支援用戶端串流RPC與雙向串流RPC，伺服器串流則需要文字模式。
- **gRPC-Web**：讓瀏覽器呼叫gRPC服務的方式，通常會透過Envoy等代理通訊。
- **gRPC-Gateway**：根據 `.proto` 檔案中的HTTP註解產生代理，並將HTTP/JSON請求轉換為gRPC。

### 對人類的可讀性

JSON可以輕易地透過 `curl` 指令來敲打並檢視內容，但身為二進位的Protobuf卻無法直接閱讀。
在開發時的除錯過程中，必須使用如 `grpcurl` 這類專用的CLI工具，或是使用如Postman等支援gRPC的API客戶端。此外，在進行封包擷取時，也需要將 `.proto` 檔案匯入Wireshark進行分析等額外處理。

## 總結

如果具型別的API、程式碼產生或HTTP/2串流符合需求，gRPC與Protocol Buffers可作為服務間通訊的選項。基於HTTP的JSON也適用於部分公開API與瀏覽器用戶端。請根據需求與維運條件選擇，並以具代表性的工作負載測量效能。

## 參考資料

- [gRPC：核心概念、架構與生命週期](https://grpc.io/docs/what-is-grpc/core-concepts/)
- [Protocol Buffers：Proto最佳實務](https://protobuf.dev/best-practices/dos-donts/)
- [gRPC-Web README](https://github.com/grpc/grpc-web)
- [gRPC-Gateway：簡介](https://grpc-ecosystem.github.io/grpc-gateway/docs/tutorials/introduction/)
- [RFC 9113：HTTP/2](https://www.rfc-editor.org/rfc/rfc9113.html)
