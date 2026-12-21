---
title: "GraphQL vs REST API（消除過度獲取與確保型別安全）"
description: "REST API 的極限，以及 GraphQL 所帶來的靈活資料獲取與型別安全的前端開發。"
slug: "graphql-vs-rest-api-overfetching-type-safety"
date: "2026-09-22T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
    - "backend"
    - "frontend"
tags:
    - "graphql"
    - "rest-api"
    - "api-design"
    - "typescript"

---

現代的 Web 開發中，連接後端與前端的 API 架構選擇，對應用程式的效能、開發效率以及可維護性有著深遠的影響。歷史上作為標準被採用的 **REST API**，憑藉著簡單直觀的設計原則而廣泛普及，但隨著前端的高度化與複雜化，各種課題也逐漸浮現。本文將從架構、資料獲取以及型別安全的角度，詳細且透徹地解說 REST API 所面臨的極限，以及為了解決這些問題而登場的 **GraphQL** 創新方法。

## 1. REST API 的架構風格原則與其極限

**REST** （Representational State Transfer）是由 Roy Fielding 在 2000 年提出的架構風格。它最大限度地發揮 HTTP 協定的基本功能，進行資源導向的設計。

### REST 的主要設計原則

設計 REST API 時，理想情況下需要滿足以下約束（RESTful API）。

1. **客戶端-伺服器分離** （Client-Server）：將使用者介面相關的關注點與資料儲存相關的關注點分離，使其能夠相互獨立地發展。
2. **無狀態** （Stateless）：伺服器不保留客戶端的工作階段狀態，每個請求必須包含完成處理所需的所有資訊，且獨立執行。
3. **可快取** （Cacheable）：為了提高網路效率，伺服器的回應必須明確指出是否可被快取。
4. **統一介面** （Uniform Interface）：基於資源識別（URI）、透過表現形式操作資源、自描述訊息、HATEOAS（Hypermedia as the Engine of Application State）等原則，提供整體一致的介面。
5. **分層系統** （Layered System）：客戶端無需意識到是直接連接到伺服器，還是透過中間代理或負載平衡器進行通訊。

憑藉這些原則，REST 在 Web 規模上建立了一個非常堅固的基礎。然而，在現代多樣化的設備與複雜的 UI 需求下，正面臨著以下將要敘述的課題。

REST 也包含可選的 Code-on-Demand 限制：伺服器可傳送可執行程式碼來擴充客戶端功能。

## 2. 過度獲取與獲取不足問題

過度獲取與獲取不足並非 REST 必然會有的問題；發生機率取決於 API 設計，包括端點回傳的資料表示方式，以及相關資料的提供方式。REST API 也能支援欄位選擇或內嵌相關資料。

### 過度獲取（Overfetching）

過度獲取是指伺服器發送了多於客戶端所需資料的現象。

例如，假設有一個僅列表顯示使用者的「名字」與「頭像圖片」的畫面。當使用 REST API 呼叫 `/users` 端點時，通常會返回包含[電子郵件地址](https://kenji.blog/zh-tw/p/c-language-pointers-memory-management-stack-heap/)、建立時間、詳細個人資料等在該畫面中完全用不到的大量資料的 JSON。在行動網路等頻寬受限的環境中，這種無謂的資料傳輸會成為效能下降的直接原因。

### 獲取不足（Underfetching）與多個請求

另一方面，獲取不足是指僅靠來自一個端點的回應，無法獲得構建 UI 足夠的資料，從而需要發送額外請求的現象。

例如，在某個部落格文章的詳細頁面中，需要顯示「文章正文」、「作者資訊」與「文章留言列表」。在 REST API 中，通常必須像下面這樣向多個端點發送請求：

1. 透過 `/posts/1` 取得文章資料
2. 使用取得的 `author_id` 透過 `/users/{author_id}` 取得作者資訊
3. 為了取得文章的留言，向 `/posts/1/comments` 發送請求

上述例子說明了獲取不足與多次請求的情況，本身並不是 N+1 模式。N+1 通常指先以一次操作取得包含 N 個項目的清單，再為每個項目各自取得一次相關資料。
## 3. GraphQL 是什麼？其創新的方法

**GraphQL** 是由 Facebook（現為 Meta）於 2012 年開發，並在 2015 年開源的針對 API 的查詢語言，以及用於執行它的伺服器端執行環境。

### GraphQL 的核心概念

1. **單一端點** ：不同於 REST 為每個資源準備多個 URL（端點），GraphQL 通常僅使用 `/graphql` 這一個單一端點。
2. **宣告式資料獲取** ：客戶端準確地以查詢的形式描述需要什麼樣的資料結構，並向伺服器發出請求。伺服器則返回與請求結構完全一致的 JSON。
3. **強型別（結構描述驅動）** ：API 的規格由 GraphQL Schema Definition Language (SDL) 嚴格定義了型別。

GraphQL 讓客戶端選擇回應欄位與結構，並在一次操作中要求相關資料。因此，對某些畫面而言，它可以減少 API 回應中的多餘欄位，以及客戶端額外的往返請求。但這不保證後端工作量或資料庫存取次數會減少：解析器與資料來源的設計仍可能造成 N+1 查詢或高成本處理。
## 4. 架構比較（REST vs GraphQL）

下圖展示了前述獲取「文章」、「作者」、「留言」時，REST 與 GraphQL 請求流程的差異。

```mermaid
sequenceDiagram
    participant C as "Client"
    participant R as "REST API (Multiple Endpoints)"
    participant G as "GraphQL API (Single Endpoint)"
    participant DB as "Database"

    Note over C, R: "在 REST API 的情況下"
    C->>R: "GET /posts/1"
    R->>DB: "Fetch Post"
    DB-->>R: "Post Data"
    R-->>C: "Response (Post)"
    C->>R: "GET /users/123 (Author)"
    R->>DB: "Fetch User"
    DB-->>R: "User Data"
    R-->>C: "Response (Author)"
    C->>R: "GET /posts/1/comments"
    R->>DB: "Fetch Comments"
    DB-->>R: "Comments Data"
    R-->>C: "Response (Comments)"

    Note over C, G: "在 GraphQL 的情況下"
    C->>G: "POST /graphql (Query for Post, Author, Comments)"
    G->>DB: "Resolve Post"
    G->>DB: "Resolve Author"
    G->>DB: "Resolve Comments"
    DB-->>G: "All Data Aggregated"
    G-->>C: "Response (Exactly Requested Data)"
```

此圖計算的是客戶端到 API 的請求。一次 GraphQL 請求不代表只會呼叫一次解析器或資料庫。依實作方式而定，它可能觸發多個下游呼叫；若沒有批次處理或其他最佳化，也可能出現 N+1 查詢。
## 5. 結構描述驅動開發與資料結構的比較

GraphQL 最大的特點之一是 **結構描述驅動開發** （Schema-Driven Development）。前端與後端工程師首先會商議並定義 GraphQL 結構描述 (SDL)。這個結構描述成為了「契約」，雙方就可以並行推進開發工作。

### GraphQL 結構描述定義 (SDL) 的範例

```graphql
# type 用於定義物件
type User {
  id: ID!
  name: String!
  email: String!
  avatarUrl: String
  posts: [Post!]!
}

type Comment {
  id: ID!
  body: String!
  author: User!
}

type Post {
  id: ID!
  title: String!
  content: String!
  author: User!
  comments: [Comment!]!
}

# 查詢的入口點
type Query {
  post(id: ID!): Post
  user(id: ID!): User
}
```

（ `!` 表示必須・不可為 null）

### 請求與回應的比較

**在 REST API 的情況下（需要合成多個 JSON）**

`/posts/1` 的回應：
```json
{
  "id": "1",
  "title": "GraphQL的導入",
  "content": "GraphQL非常棒...",
  "author_id": "123"
}
```
此時，實際上只想知道 `author` 的名字，但在 REST 中只能取得 `author_id`，需要另外查詢使用者詳情，或者在後端準備一個強制結合的專用端點（例如：`/posts/1?include=author`）等應對方式。

**在 GraphQL 的情況下**

客戶端發送的查詢：
```graphql
query GetPostDetails($id: ID!) {
  post(id: $id) {
    id
    title
    content
    author {
      name
    }
    comments {
      body
      author {
        name
      }
    }
  }
}
```

來自伺服器的回應：
```json
{
  "data": {
    "post": {
      "id": "1",
      "title": "GraphQL的導入",
      "content": "GraphQL非常棒...",
      "author": {
        "name": "山田 太郎"
      },
      "comments": [
        {
          "body": "非常有參考價值！",
          "author": {
            "name": "佐藤 花子"
          }
        }
      ]
    }
  }
}
```
像這樣，與請求結構完全一致的 JSON 會在 1 次請求中返回。完全不會包含無用的欄位（如 email 等）。

## 6. 解析器的實作與後端的角色

GraphQL 伺服器會解析來自客戶端的查詢，並執行對應結構描述中各個欄位的稱為 **解析器** （Resolver）的函式來收集資料。

讓我們來看看在 Node.js（如 Apollo Server）中解析器的實作範例。

```typescript
const resolvers = {
  Query: {
    // 對 post 查詢的解析器
    post: async (parent, args, context) => {
      return await context.db.Post.findById(args.id);
    },
  },
  Post: {
    // Post 物件的 author 欄位的解析器
    author: async (parent, args, context) => {
      // parent 中包含父層的 Post 資料
      return await context.db.User.findById(parent.author_id);
    },
    comments: async (parent, args, context) => {
      return await context.db.Comment.find({ postId: parent.id });
    }
  },
  Comment: {
    author: async (parent, args, context) => {
      return await context.db.User.findById(parent.author_id);
    }
  }
};
```

GraphQL 執行時會呼叫所選欄位的解析器，但順序不一定依照原始文字。query 的同層欄位可以平行執行，而 mutation 的最上層欄位會依序執行。

## 7. 後端的 N+1 問題與其解決方案（DataLoader）

前述的解析器實作中，潛藏著重大的效能缺陷。那就是後端側的 **N+1 問題**。

例如，假設執行了一個取得 10 篇文章列表，並獲取各自 `author` 的查詢。
1. 取得 10 篇文章的查詢執行 1 次（ `SELECT * FROM posts LIMIT 10` ）
2. 對每一篇文章呼叫 `Post.author` 解析器。
3. 結果，查詢作者的查詢執行了 10 次（ `SELECT * FROM users WHERE id = ?` × 10 ）

如果這是 100 篇、1000 篇，就會對資料庫造成巨大的負擔。解決這個問題的就是 Facebook 開發的稱為 **DataLoader** 的模式（函式庫）。

### 透過 DataLoader 進行批次處理與快取



DataLoader 會把 dispatch 前收集到的 load 呼叫交給批次函式。是否只執行一次資料庫查詢以及取得哪些資料，取決於函式的實作。

```typescript
import DataLoader from 'dataloader';

// DataLoader 的實例化。定義批次函式。
const userLoader = new DataLoader(async (userIds) => {
  // 會傳入如 [1, 2, 3] 的 ID 陣列
  // 透過 1 次 IN 查詢統一取得
  const users = await db.User.find({ id: { $in: userIds } });

  // 必須返回與 userIds 順序對應的陣列
  const userMap = users.reduce((acc, user) => {
    acc[user.id] = user;
    return acc;
  }, {});
  return userIds.map(id => userMap[id] || null);
});

// 在解析器中的使用
const resolvers = {
  Post: {
    author: (parent, args, context) => {
      // 指定 id 進行載入，但在背後會被批次化
      return context.loaders.userLoader.load(parent.author_id);
    }
  }
};
```

批次處理作者 ID 後，相關查詢可能合併為一次 `IN` 查詢，但實際資料庫工作取決於批次函式與資料來源。DataLoader 是緩解 N+1 的常見作法，並非 GraphQL 必要功能；JOIN 或批次 API 也可能更適合。

## 8. 使用 GraphQL Code Generator 進行編譯時型別檢查

GraphQL 的型別系統（結構描述），為前端開發帶來了極大的好處。透過使用如 **GraphQL Code Generator** 這樣的工具，可以從結構描述自動產生 TypeScript 的型別定義以及用於資料獲取的自訂 Hooks（在 React 的情況下）。

在 REST API 中，也可以從 Swagger（OpenAPI）產生型別，但在 GraphQL 的情況下，甚至能產生客戶端「在查詢中指定的形狀」的型別定義，這一點擁有壓倒性的優勢。

1. 讀取 **結構描述檔案** 與 **客戶端撰寫的查詢字串（.graphql 檔案）**。
2. GraphQL Code Gen 會產生與該查詢回應完全一致的 TypeScript 型別（Interface）。

```typescript
// 自動產生的 Hooks 使用範例 (Apollo Client)
import { useGetPostDetailsQuery } from '../generated/graphql';

const PostPage = ({ postId }: { postId: string }) => {
  const { data, loading, error } = useGetPostDetailsQuery({
    variables: { id: postId }
  });

  if (loading) return <p>Loading...</p>;
  if (error) return <p>Error</p>;

  // data 的型別會嚴格地推斷為查詢中所指定的樣子！
  // post 存在時 title 為 string；data 或 post 本身可能不存在或為 null。
  // 如果嘗試存取未包含在查詢中的欄位（如 email 等），就會產生 TS 編譯錯誤
  return (
    <div>
      <h1>{data?.post?.title}</h1>
      <p>Author: {data?.post?.author.name}</p>
    </div>
  );
};
```

產生的型別根據 schema 與 operation 文件提供編譯時期協助，但不會在執行時驗證回應。可為 null 的值、網路或伺服器錯誤，以及與 schema 不同步的產生檔案仍可能造成問題，因此單靠型別產生無法幾乎消除執行時錯誤。

## 9. 進階的快取策略：Apollo Client 與 Relay

GraphQL 本身不要求使用 HTTP；傳輸行為取決於伺服器與客戶端實作。GraphQL-over-HTTP 草案要求伺服器支援 POST，並允許選擇性支援 GET 等方法；GET 不得執行 mutation。單一端點與常見 POST 用法可能讓一般 HTTP 快取較難使用，實際情況取決於傳輸與部署。

取而代之的是，在 GraphQL 生態系統中，具備強大 **客戶端快取** （正規化快取）的客戶端函式庫得到了進化。代表性的是 **Apollo Client** 與 **Relay**。

### 正規化快取 (Normalized Cache) 是什麼

像 Apollo Client 這樣聰明的 GraphQL 客戶端，並不會將作為回應接收到的 [JSON 樹狀結構](https://kenji.blog/zh-tw/p/tree-graph-data-structures-search-dfs-bfs-dijkstra/)原封不動地儲存，而是將其儲存為扁平的記錄儲存庫。
每個物件會以 `__typename` （型別名稱）與 `id` （唯一識別碼）的組合（例如：`Post:1`）作為鍵值被儲存（正規化）。

這個機制帶來了驚人的好處。
例如，假設有一個「文章列表」的查詢，與一個「文章詳情」的查詢。
1. 使用者打開「文章詳情」畫面，編輯了文章標題（Mutation）。
2. 從伺服器返回包含了新標題的回應（ `id` 與 `title` ）。
3. Apollo Client 會自動更新儲存庫內的 `Post:1` 資料。
4. 於是，「文章列表」畫面中顯示的相同 `Post:1` 的資訊，也 **會自動重新渲染，並同步為最新狀態**。

若 mutation 回應包含可識別的已修改物件，Apollo 可以更新相同快取 ID 的欄位，並通知讀取該資料的查詢。不過，清單成員、排序與刪除不一定會自動更新；可能需要明確更新快取或重新擷取資料。

### Relay：Fragment 與元件層級的資料相依性

Relay fragment 宣告各元件的資料相依性，Relay Compiler 會產生包含這些 fragment 的操作與產物。這有助於追蹤相依性並找出未使用的欄位選取，但不保證刪除元件後所有多餘欄位都會自動移除；仍需維護並檢查 fragment 與操作。

## 10. 應該採用 GraphQL 嗎？（權衡與結論）

到此為止敘述了 GraphQL 強大的優點，但它絕不是「永遠優於 REST 的萬靈丹」。

**GraphQL 的缺點 / 導入的門檻**
* **學習成本** ：後端與前端都要求典範轉移，存在著學習曲線的障礙。
* **複雜的後端實作** ：必須進行伺服器端的防禦性實作，例如迴避 N+1 問題的 DataLoader 設計、針對複雜查詢（遞迴且深層結構的請求）的效能調校、基於查詢複雜度（Complexity）的速率限制等。
* **對於簡單的 API 而言過於沉重** ：如果資料的更新與獲取需求簡單，且 UI 複雜度較低的小型應用程式，REST 的簡單性會更勝一籌。

### 總結

REST API 依然是個出色的架構，在公開 API 與服務間通訊（[微服務](https://kenji.blog/zh-tw/p/microservices-architecture-bff-api-gateway/)）等領域，將持續作為強而有力的選項。

GraphQL 可以讓客戶端選擇回應欄位，並在一次操作中要求相關資料；其生態系也提供型別產生與正規化快取。這些功能不會自動減少網路請求或後端工作、避免執行時錯誤，也不保證所有畫面始終一致；效果取決於 API 與客戶端設計。

謹慎評估開發團隊的技能組合、產品的複雜度以及未來的規模擴展，並選擇最適合的 API 架構，將是現代軟體開發中最重要決策之一。
