---
title: "系统构建的安全讨论：设计坚固的架构"
description: "基于防御性编程和零信任前提的基础设施设计。"
date: 2026-10-01T21:58:09+09:00
slug: system-architecture-security
categories:
  - technology
  - security
tags:
  - tech
  - security
  - architecture
  - software-development
image: eyecatch.jpg
---

在现代的系统构建中，安全性不是事后追加的东西，而是应该从设计的初期阶段就融入的核心要素。本文将以防御性编程和“零信任”的概念为前提，深入探讨构建坚固架构的最佳实践，包括通过VPC进行的网络隔离、通过WAF进行的边缘防御、通过IAM实施的最小权限原则（PoLP），以及使用KMS进行的数据加密。

## 1. 零信任架构的基本概念

零信任不会仅因网络位置而授予信任。身份验证和授权考虑主体、设备、资源与上下文。持续评估取决于具体实现。

## 2. 网络隔离与防御的多层化

### 通过 VPC（Virtual Private Cloud）进行逻辑隔离

按角色划分子网和路由，用安全组限制流量。公开 ALB 接收请求。公共 NAT 可为私有子网提供出站连接。数据库仅允许必要的应用访问。

### 通过 WAF（Web Application Firewall）进行边缘防御

将 AWS WAF 关联到 ALB 或 CloudFront 等支持的资源。它按配置规则评估 HTTP(S) 请求。基于速率的规则有助于限制过量请求。应用安全和 DDoS 防护还需其他措施。

## 3. IAM 与最小权限原则（PoLP）

工作负载通过 IAM 角色使用临时凭证，避免在代码中保存长期密钥。仅对所需 S3 前缀允许 GetObject 和 PutObject。检查信任策略和权限策略。

## 4. 数据的保护：Data at Rest 与 Data in Transit

为了保持数据的机密性和完整性，必须在保存时（Data at Rest）和传输时（Data in Transit）都实施适当的加密。

### Data at Rest（保存数据的加密）

根据服务和要求配置静态加密。信封加密用数据密钥保护数据，再用 KMS 密钥保护数据密钥。轮换 KMS 密钥与更换已有数据密钥是不同操作。

### Data in Transit（传输数据的加密）

用 TLS 保护通信并验证证书。支持时优先使用 TLS 1.3，必要时使用安全的 TLS 1.2。按要求加密 VPC 内部流量。

## 5. 架构的可视化

```mermaid
flowchart TD
    Client["Client"]
    WAF["AWS WAF"]
    subgraph VPC["VPC"]
        ALB["Application Load Balancer"]
        App["Application / private subnet"]
        DB["Database / restricted subnet"]
        ALB -->|Route| App
        App -->|TLS| DB
    end
    Client -->|HTTPS| ALB
    WAF -.->|Web ACL association| ALB
    App -->|Temporary credentials| STS["AWS STS / IAM role"]
    App -->|Key operations| KMS["AWS KMS"]
```

## 6. 彻底贯彻防御性编程

除了基础设施的安全设置外，应用程序代码本身也必须遵循防御性编程的原则。

1.  **输入验证**: 将所有来自外部的输入（用户输入、API响应、文件读取）都视为不可信，并以白名单形式进行严格的验证。
2.  **安全的默认值**: 系统的设置和变量的初始值应从最安全的状态（拒绝访问、功能禁用等）开始，仅在明确被允许的情况下才扩大权限。
3.  **适当的错误处理**: 错误信息中绝不能包含能够推测出堆栈跟踪或内部结构的信息（如数据库的模式信息等）。只向用户返回一般的错误信息，详细的日志仅记录在安全的中央日志基础设施中。

验证之外，使用参数化 SQL 查询和适合上下文的 HTML 输出编码。日志中不要记录秘密。

## 总结

坚固的系统架构并不是仅仅通过引入单一的安全工具就能完成的。只有通过将基于VPC的网络控制、基于WAF的边界防御、基于IAM的最小权限贯彻、基于KMS的数据加密，以及防御性编程等多层防御（Defense in Depth）结合起来，才能得以实现。

[AWS WAF](https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html) · [IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · [KMS](https://docs.aws.amazon.com/kms/latest/developerguide/kms-cryptography.html)
