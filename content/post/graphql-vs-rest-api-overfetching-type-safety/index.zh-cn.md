---
title: "GraphQL vs REST API（消除过度获取与类型安全）"
description: "REST API 的局限性，以及 GraphQL 带来的灵活数据获取和类型安全的前端开发。"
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

在现代 Web 开发中，连接后端与前端的 API 架构的选择，对应用程序的性能、开发效率以及可维护性有着巨大的影响。历史上作为标准被采用的 **REST API** ，凭借其简单直观的设计原则得到了广泛普及，但随着前端的高度化和复杂化，各种问题也逐渐显现出来。本文将详细且彻底地从架构、数据获取、类型安全的角度，解说 REST API 所面临的局限性，以及为解决这些问题而出现的 **GraphQL** 的创新性方法。

## 1. REST API 的架构风格原则及其局限性

**REST** （Representational State Transfer）是 Roy Fielding 在 2000 年提出的架构风格。它最大化地利用了 HTTP 协议的基本功能，进行面向资源的设计。

### REST 的主要设计原则

在设计 REST API 时，满足以下约束被认为是理想的（RESTful API）。

1. **客户端-服务器分离** （Client-Server）: 将与用户界面相关的关注点和与数据存储相关的关注点分离开来，使它们能够相互独立地发展。
2. **无状态** （Stateless）: 服务器不保存客户端的会话状态，每个请求都必须包含能够独立完成处理的所有信息。
3. **可缓存** （Cacheable）: 为了提高网络效率，必须明确表明来自服务器的响应是否可缓存。
4. **统一接口** （Uniform Interface）: 基于资源的标识（URI）、通过表现形式操作资源、自描述消息、HATEOAS（Hypermedia as the Engine of Application State）等原则，提供整体一致的接口。
5. **分层系统** （Layered System）: 客户端无需关心它是直接连接到服务器，还是通过中间的代理或负载均衡器进行通信。

凭借这些原则，REST 在 Web 规模上建立了一个非常坚固的基础。然而，在现代多样化的设备和复杂的 UI 需求下，它正面临着如下所述的挑战。

REST 还包含可选的 Code-on-Demand 约束：服务器可以发送可执行代码来扩展客户端功能。

## 2. 过度获取与获取不足问题

过度获取和获取不足并非 REST 必然存在的问题；它们出现的可能性取决于 API 设计，包括端点返回的数据表示形式以及相关数据的提供方式。REST API 也可以支持字段选择或嵌入相关数据。

### 过度获取（Overfetching）

过度获取是指从服务器发送了超出客户端所需的数据的现象。

例如，假设有一个仅列表显示用户的“名称”和“图标图像”的画面。当通过 REST API 请求 `/users` 端点时，通常会返回包含该画面完全用不到的大量数据的 JSON，如[电子邮件地址](https://kenji.blog/zh-cn/p/c-language-pointers-memory-management-stack-heap/)、创建时间、详细的个人资料信息等。在移动网络等带宽有限的环境中，这种无效的数据传输是性能下降的直接原因。

### 获取不足（Underfetching）与多个请求

另一方面，获取不足是指仅从一个端点的响应中无法获得构建 UI 所需的足够数据，需要额外请求的现象。

例如，假设在某个博客文章的详情页面上需要显示“文章正文”、“作者信息”以及“对文章的评论列表”。在使用 REST API 时，经常需要向多个端点发送请求，如下所示。

1. 通过 `/posts/1` 获取文章数据
2. 使用获取到的 `author_id` ，通过 `/users/{author_id}` 获取作者信息
3. 为了获取文章的评论，向 `/posts/1/comments` 发送请求

上面的示例说明了获取不足以及需要发送多个请求，但它本身并不是 N+1 模式。N+1 通常指先用一次操作获取包含 N 个项目的列表，然后为每个项目分别获取一次相关数据。
## 3. GraphQL 是什么？它的创新方法

**GraphQL** 是一种面向 API 的查询语言，由 Facebook（现 Meta）在 2012 年开发，并于 2015 年开源，同时也是用于执行该语言的服务器端运行时。

### GraphQL 的核心概念

1. **单一端点** : 与 REST 为每个资源准备多个 URL（端点）不同，GraphQL 通常仅使用 `/graphql` 这样一个单一的端点。
2. **声明式数据获取** : 客户端准确地以查询的方式描述需要怎样的数据结构，并向服务器发起请求。服务器则返回与请求结构完全一致的 JSON。
3. **强类型（模式驱动）** : API 的规范通过 GraphQL 模式定义语言（SDL，Schema Definition Language）进行严格的类型定义。

GraphQL 允许客户端选择响应字段和结构，并在一次操作中请求相关数据。因此，对于某些页面，它可以减少 API 响应中的多余字段以及客户端额外的往返请求。但这并不保证后端工作量或数据库访问次数会减少：解析器和数据源的设计仍可能产生 N+1 查询或高成本处理。
## 4. 架构比较（REST vs GraphQL）

下图展示了在获取前述的“文章”、“作者”、“评论”时，REST 与 GraphQL 在请求流程上的差异。

```mermaid
sequenceDiagram
    participant C as "客户端"
    participant R as "REST API (多个端点)"
    participant G as "GraphQL API (单一端点)"
    participant DB as "数据库"

    Note over C, R: "在使用 REST API 的情况下"
    C->>R: "GET /posts/1"
    R->>DB: "获取帖子"
    DB-->>R: "帖子数据"
    R-->>C: "响应 (帖子)"
    C->>R: "GET /users/123 (作者)"
    R->>DB: "获取用户"
    DB-->>R: "用户数据"
    R-->>C: "响应 (作者)"
    C->>R: "GET /posts/1/comments"
    R->>DB: "获取评论"
    DB-->>R: "评论数据"
    R-->>C: "响应 (评论)"

    Note over C, G: "在使用 GraphQL 的情况下"
    C->>G: "POST /graphql (查询帖子、作者、评论)"
    G->>DB: "解析帖子"
    G->>DB: "解析作者"
    G->>DB: "解析评论"
    DB-->>G: "聚合所有数据"
    G-->>C: "响应 (完全符合请求的数据)"
```

此图统计的是客户端到 API 的请求。一次 GraphQL 请求并不代表只调用一次解析器或数据库。根据实现方式，它可能触发多个下游调用；如果没有批处理或其他优化，也可能出现 N+1 查询。
## 5. 模式驱动开发与数据结构的比较

GraphQL 最大的特点之一就是 **模式驱动开发** （Schema-Driven Development）。前端和后端工程师首先共同商定并定义 GraphQL 模式（SDL）。该模式即成为“契约”，双方可以并行推进开发。

### GraphQL 模式定义 (SDL) 示例

```graphql
# type 定义了一个对象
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

# 查询的入口点
type Query {
  post(id: ID!): Post
  user(id: ID!): User
}
```

（ `!` 表示必需且非 null）

### 请求与响应的比较

**在使用 REST API 的情况下（需要合成多个 JSON）**

`/posts/1` 的响应:
```json
{
  "id": "1",
  "title": "GraphQL的引入",
  "content": "GraphQL非常出色...",
  "author_id": "123"
}
```
此时，明明只想知道 `author` 的名字，但在 REST 中只能得到 `author_id` ，需要另外获取用户详情，或者要求后端勉强拼接出专用的端点（例如: `/posts/1?include=author`）来应对。

**在使用 GraphQL 的情况下**

客户端发送的查询:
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

来自服务器的响应:
```json
{
  "data": {
    "post": {
      "id": "1",
      "title": "GraphQL的引入",
      "content": "GraphQL非常出色...",
      "author": {
        "name": "山田 太郎"
      },
      "comments": [
        {
          "body": "非常有参考价值！",
          "author": {
            "name": "佐藤 花子"
          }
        }
      ]
    }
  }
}
```
就像这样，1 次请求就会返回与要求的结构完全一致的 JSON。其中绝不会包含无用的字段（如 email 等）。

## 6. 解析器的实现与后端的作用

GraphQL 服务器会解析来自客户端的查询，并执行对应于模式中各个字段的被称为 **解析器** （Resolver）的函数来收集数据。

让我们看看在 Node.js（如 Apollo Server 等）中实现解析器的例子。

```typescript
const resolvers = {
  Query: {
    // 针对 post 查询的解析器
    post: async (parent, args, context) => {
      return await context.db.Post.findById(args.id);
    },
  },
  Post: {
    // Post 对象的 author 字段的解析器
    author: async (parent, args, context) => {
      // parent 中包含父级的 Post 数据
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

GraphQL 执行会调用所选字段对应的解析器，但调用顺序不固定为源码顺序。query 的同级字段可以并行执行，而 mutation 的顶层字段会串行执行。

## 7. 后端的 N+1 问题及其解决方案（DataLoader）

上述解析器的实现中，潜藏着严重的性能缺陷。那就是后端侧的 **N+1 问题** 。

例如，假设执行了一个获取 10 篇文章列表并分别获取每篇 `author` 的查询。
1. 执行 1 次获取 10 篇文章的查询（ `SELECT * FROM posts LIMIT 10` ）
2. 对每篇文章都会调用 `Post.author` 解析器。
3. 结果，获取作者的查询会执行 10 次（ `SELECT * FROM users WHERE id = ?` × 10 ）

如果数量达到 100 件、1000 件，就会对数据库造成巨大的负担。解决这个问题的，是 Facebook 开发的名为 **DataLoader** 的模式（库）。

### 通过 DataLoader 进行批处理与缓存



DataLoader 会把 dispatch 前收集到的 load 调用交给批处理函数。是否只执行一次数据库查询以及获取哪些数据，取决于该函数的实现。

```typescript
import DataLoader from 'dataloader';

// 实例化 DataLoader。定义批处理函数。
const userLoader = new DataLoader(async (userIds) => {
  // 传入如 [1, 2, 3] 这样的 ID 数组
  // 通过 1 次 IN 查询批量获取
  const users = await db.User.find({ id: { $in: userIds } });

  // 必须返回与 userIds 顺序对应的数组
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
      // 指定 id 进行加载，但在底层会被批处理
      return context.loaders.userLoader.load(parent.author_id);
    }
  }
};
```

批量处理作者 ID 后，相关查询可能合并成一次 `IN` 查询，但实际数据库工作取决于批处理函数和数据源。DataLoader 是缓解 N+1 的常见方式，并非 GraphQL 必需组件；JOIN 或批量 API 也可能更合适。

## 8. 使用 GraphQL Code Generator 进行编译时类型检查

GraphQL 的类型系统（模式）为前端开发带来了绝大的优势。通过使用像 **GraphQL Code Generator** 这样的工具，可以根据模式自动生成 TypeScript 的类型定义以及用于数据获取的自定义 Hooks（在 React 中）。

在 REST API 中，也可以从 Swagger（OpenAPI）生成类型，但在 GraphQL 中，甚至能够生成客户端“在查询中指定的形式”的类型定义，这一点具有压倒性的优势。

1. 读入 **模式文件** 和 **客户端编写的查询字符串（.graphql 文件）** 。
2. GraphQL Code Gen 会生成与该查询的响应完全一致的 TypeScript 类型（Interface）。

```typescript
// 自动生成的 Hooks 的使用示例 (Apollo Client)
import { useGetPostDetailsQuery } from '../generated/graphql';

const PostPage = ({ postId }: { postId: string }) => {
  const { data, loading, error } = useGetPostDetailsQuery({
    variables: { id: postId }
  });

  if (loading) return <p>Loading...</p>;
  if (error) return <p>Error</p>;

  // data 的类型会严格按照查询中指定的进行推断！
  // post 存在时 title 为 string；data 或 post 本身可能缺失或为 null。
  // 如果试图访问未包含在查询中的字段（如 email 等），则会引发 TS 编译错误
  return (
    <div>
      <h1>{data?.post?.title}</h1>
      <p>Author: {data?.post?.author.name}</p>
    </div>
  );
};
```

生成类型依据 schema 和 operation 文档提供编译时帮助，但不会在运行时验证响应。可空值、网络或服务器错误，以及与 schema 不同步的生成文件仍可能带来问题，因此仅靠类型生成无法几乎消除运行时错误。

## 9. 高级的缓存策略: Apollo Client 与 Relay

GraphQL 本身不要求使用 HTTP；传输行为取决于服务器和客户端实现。GraphQL-over-HTTP 草案要求服务器支持 POST，并允许可选支持 GET 等方法；GET 不得执行 mutation。单一端点和常用 POST 可能让常规 HTTP 缓存更难使用，具体取决于传输与部署。

取而代之的是，在 GraphQL 生态系统中，具备强大 **客户端侧缓存** （规范化缓存）的客户端库得到了进化。代表性的就是 **Apollo Client** 和 **Relay** 。

### 什么是规范化缓存 (Normalized Cache)

Apollo Client 等智能的 GraphQL 客户端，不会将作为响应接收到的 [JSON 树结构](https://kenji.blog/zh-cn/p/tree-graph-data-structures-search-dfs-bfs-dijkstra/)原封不动地保存，而是将其作为扁平化的记录存储来进行保存。
每个对象都会以 `__typename` （类型名）和 `id` （唯一标识符）的组合（例如: `Post:1` ）作为键进行保存（规范化）。

这种机制带来了令人惊叹的好处。
例如，假设有一个“帖子列表”的查询和一个“帖子详情”的查询。
1. 用户打开“帖子详情”画面，编辑了帖子标题（Mutation）。
2. 服务器返回包含了新标题的响应（ `id` 和 `title` ）。
3. Apollo Client 会自动更新存储内 `Post:1` 的数据。
4. 随后，在“帖子列表”画面中显示的相同的 `Post:1` 的信息也 **会被自动重新渲染，并同步为最新状态** 。

如果 mutation 响应返回了可识别的已修改对象，Apollo 可以更新相同缓存 ID 对应的字段，并通知读取这些数据的查询。不过，列表成员、排序和删除不一定会自动更新；可能需要显式更新缓存或重新获取数据。

### Relay：Fragment 与组件级数据依赖

Relay fragment 声明各组件的数据依赖，Relay Compiler 会生成包含这些 fragment 的操作和产物。这有助于跟踪依赖并发现未使用的字段选择，但不保证删除组件后所有多余字段都会自动移除；仍需维护和检查 fragment 与操作。

## 10. 应该采用 GraphQL 吗？（权衡与结论）

到目前为止，我们已经阐述了 GraphQL 的强大优势，但它绝不是“永远优于 REST 的银弹”。

**GraphQL 的缺点 / 引入的门槛**
* **学习成本** : 后端和前端都要求进行范式转换，存在学习曲线的障碍。
* **复杂的后端实现** : 必须在服务器侧进行防御性实现，例如用于避免 N+1 问题的 DataLoader 设计、对复杂查询（递归且深层嵌套的请求）的性能调优、基于查询复杂度（Complexity）的速率限制等。
* **对简单的 API 而言过于繁重** : 如果数据更新、获取的需求简单，且 UI 复杂度低，对于小规模应用程序来说，REST 的简单性会更有优势。

### 总结

REST API 依然是非常优秀的架构，在公开 API 和服务间通信（[微服务](https://kenji.blog/zh-cn/p/microservices-architecture-bff-api-gateway/)）等场景中，将继续作为强大的选项。

GraphQL 可以让客户端选择响应字段并在一次操作中请求相关数据，其生态也提供类型生成和规范化缓存。这些功能不会自动减少网络请求或后端工作、避免运行时错误，也不保证所有视图始终一致；效果取决于 API 和客户端设计。

仔细评估开发团队的技能栈、产品的复杂性以及未来的扩展性，选择最合适的 API 架构，这无疑将是现代软件开发中最重要的决策之一。
