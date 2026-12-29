---
title: "gRPC与Protocol Buffers：高效的微服务间通信"
description: "介绍gRPC如何使用Protocol Buffers和HTTP/2，以及实际优势与取舍。"
slug: "grpc-and-protocol-buffers"
categories: ["technology", "software-development"]
tags: ["tech", "grpc", "protocol-buffers", "microservices", "network"]
date: 2026-09-27T13:47:26+09:00
image: "eyecatch.jpg"
---

现代系统开发中，采用微服务架构已经成为了标准的选项。各个服务能够独立扩展，并且可以使用不同的语言和技术栈进行开发，这是其巨大的优势。但另一方面，服务间的通信（进程间通信）对系统的性能和可靠性产生的影响也前所未有地巨大。

HTTP API和JSON广泛用于微服务间通信。根据具体用途，**gRPC**和**Protocol Buffers（Protobuf）**可以让带类型的API定义和流式传输更容易使用。哪种方案更合适，取决于客户端类型、运维要求和实测性能。

本文将详细探讨为什么gRPC和Protocol Buffers如此强大，它们的机制和优势，与JSON/REST的比较，以及实际应用中面临的挑战。

## 1. REST与JSON的局限性

为了理解gRPC的优势，我们必须首先梳理传统REST + JSON方法所面临的问题。

### JSON的解析成本与数据大小
JSON（JavaScript Object Notation）是一种基于文本的格式，其巨大的优势是对人类具有可读性。然而，对计算机来说它不一定高效。

1. **数据大小容易膨胀**: JSON每次都会将字段名作为字符串发送。例如，在像 `{"user_id": 12345, "status": "active"}` 这样的数据中，键名和括号等元数据所占用的字节数，通常会超过实际有效载荷（12345, active）。
2. **序列化与反序列化的负载**: 将字符串转换为数字或对象的过程（解析处理）会显著消耗CPU资源。特别是在微服务间有大量消息飞速传递的环境中，这种解析成本积少成多，会导致巨大的延迟和CPU使用率的增加。

### HTTP/1.1的瓶颈
传统的REST API主要运行在HTTP/1.1上。HTTP/1.1存在以下结构上的局限性：

- **并发限制**：在HTTP/1.1持久连接中，响应必须按请求顺序返回。并发请求通常使用多个连接处理；HTTP/2则对流进行多路复用。
- **标头表示方式**：HTTP/1.1标头是文本格式。HTTP/2使用HPACK压缩标头；也可以在HTTP/1.1消息之外使用其他压缩方式。
- **通信模型**：常见的HTTP API由客户端发起请求并接收响应。持续接收服务器事件或双向通信也可以使用Server-Sent Events和WebSocket。

## 2. Protocol Buffers（Protobuf）是什么？

由Google开发的**Protocol Buffers**（简称Protobuf）是一种可扩展、与语言和平台无关的结构化数据序列化机制。其二进制格式可能比JSON等文本格式更小，但大小和速度差异取决于数据、实现、压缩方式和工作负载。

### 二进制序列化的力量
Protobuf以二进制格式对数据进行编码。它不像JSON那样将字段名作为字符串发送，而是使用预先定义的整数“标签（字段编号）”来识别数据。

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

该 `.proto` 文件中的模式用于将数据编码为二进制序列。Protobuf同样需要编码和解码，并不是不解析数据就能直接映射到结构体。与JSON相比的大小和速度差异不能一概而论，应使用计划采用的数据和实现进行基准测试。

### 模式驱动开发 (Schema-driven Development)
Protobuf将API规范（模式）明确写在 `.proto` 文件中，作为可供工具处理的接口描述；但仅凭该文件并不能保证文档与实现始终一致。
使用protoc和相应插件可以生成C++、Java、Python、Go、Ruby、C#等语言的代码。生成代码便于使用符合模式的类型和API，但不会自动验证运行时输入。

## 3. gRPC架构与HTTP/2

**gRPC**是一个高性能的开源RPC（Remote Procedure Call）框架，它将Protocol Buffers作为接口定义语言（IDL）和底层的消息交换格式。

```mermaid
graph TD
    A["客户端应用（C++）"] -- "gRPC 存根" --> B["HTTP/2 传输"]
    B -- "二进制流" --> C["HTTP/2 传输"]
    C -- "gRPC 服务器" --> D["服务器应用（Go）"]
```

gRPC最大的特点是全面采用**HTTP/2**作为通信协议。

### HTTP/2的通信革命
HTTP/2被设计用于解决HTTP/1.1所面临的诸多挑战。

1. **多路复用 (Multiplexing)**：多个请求和响应流可以通过单个 TCP 连接同时发送和接收。它有助于避免 HTTP/1.1 等待前一个响应时的应用层阻塞，并降低建立连接的开销；但它不能消除 TCP 层的队头阻塞，丢包仍可能拖慢共享该连接的多个流。
2. **二进制分帧 (Binary Framing)**: 与HTTP/1.1基于文本的协议不同，HTTP/2将所有数据分割成二进制帧进行发送。这与Protobuf的二进制数据非常契合。
3. **标头压缩 (HPACK)**: 有效地压缩冗余的HTTP标头，节省网络带宽。

### 4种通信模型
gRPC利用HTTP/2的流式传输功能，提供了不仅限于简单请求-响应的4种通信模型。

1. **一元 RPC (Unary RPC)**: 客户端发送一个请求，服务器返回一个响应。最接近于一般REST API的形式。
2. **服务器流式 RPC (Server Streaming RPC)**: 客户端发送一个请求，服务器返回一个数据流（多个响应）。在逐步返回大量数据等情况下非常有效。
3. **客户端流式 RPC (Client Streaming RPC)**: 客户端发送一个数据流，服务器返回一个响应。适用于大容量文件上传等场景。
4. **双向流式 RPC (Bidirectional Streaming RPC)**: 客户端和服务器双方使用独立的流发送和接收数据。最适合聊天应用或实时在线游戏等复杂的双向实时通信。

## 4. 微服务环境中gRPC的优势

在微服务架构中，采用gRPC可以带来以下具体优势：

### 压倒性的性能
对于某些工作负载，二进制序列化和HTTP/2多路复用可以减少数据量或连接数。应在目标环境中测量延迟，并考虑RPC数量、消息大小、网络状况和实现方式。

### 跨越语言壁垒的协作
在现代系统中，“多语言（Polyglot）”环境并不罕见，例如机器学习组件用Python编写，高流量API网关用Go编写，而传统的后端系统用Java编写。
只要使用gRPC和Protobuf，只需共享 `.proto` 文件，即可自动生成针对各种语言优化的通信代码。开发人员不再需要编写底层的网络处理或JSON解析代码，可以专注于业务逻辑的实现。

### 坚固的类型安全与向后兼容性
生成代码和静态类型有助于在开发时发现一部分类型或字段名错误。接收的数据仍需在运行时验证，JSON API也可以增加模式验证。
Protobuf字段编号有助于进行兼容性变更，但不会自动保证兼容。更改字段类型等操作可能破坏通信。删除字段后，应将其编号和名称标记为 `reserved`，并遵循Protobuf兼容性指南，避免重新使用。

## 5. 引入gRPC的挑战与对策

虽然gRPC非常强大，但在引入时也存在一些障碍。

### 与浏览器的兼容性
浏览器的标准Web API在直接调用原生gRPC时存在限制。gRPC-Web允许浏览器调用gRPC服务；其官方实现不支持客户端流式RPC和双向流式RPC，服务器流式传输则需要文本模式。
- **gRPC-Web**：让浏览器调用gRPC服务的一种方式，通常通过Envoy等代理通信。
- **gRPC-Gateway**：根据 `.proto` 文件中的HTTP注解生成代理，并将HTTP/JSON请求转换为gRPC。

### 对人类的可读性
虽然可以通过 `curl` 命令轻松地敲击并查看JSON的内容，但作为二进制的Protobuf原样是无法阅读的。
在开发调试时，需要使用像 `grpcurl` 这样的专用CLI工具，或Postman等支持gRPC的API客户端。此外，在进行抓包时，也需要采取诸如让Wireshark读取 `.proto` 文件进行解析等措施。

## 总结

如果带类型的API、代码生成或HTTP/2流式传输符合需求，gRPC和Protocol Buffers可作为服务间通信的选择。基于HTTP的JSON也适用于一些公共API和浏览器客户端。请根据需求和运维条件选择，并用有代表性的工作负载测量性能。

## 参考资料

- [gRPC：核心概念、架构与生命周期](https://grpc.io/docs/what-is-grpc/core-concepts/)
- [Protocol Buffers：Proto最佳实践](https://protobuf.dev/best-practices/dos-donts/)
- [gRPC-Web README](https://github.com/grpc/grpc-web)
- [gRPC-Gateway：简介](https://grpc-ecosystem.github.io/grpc-gateway/docs/tutorials/introduction/)
- [RFC 9113：HTTP/2](https://www.rfc-editor.org/rfc/rfc9113.html)
