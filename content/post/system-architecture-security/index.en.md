---
title: "System Architecture Security: Designing Robust Architectures"
description: "Infrastructure design based on defensive programming and zero trust."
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

In modern system construction, security is not something to be added as an afterthought, but a core element that should be built in from the initial design phase. In this article, based on the concepts of defensive programming and "Zero Trust", we will dive deep into best practices for building robust architectures, from network separation using VPCs, edge defense with WAFs, the Principle of Least Privilege (PoLP) with IAM, to data encryption using KMS.

## 1. Basic Concepts of Zero Trust Architecture

Zero trust grants no implicit trust based solely on network location. Authentication and authorization use information about the subject, device, requested resource and context. Continuous evaluation depends on the implementation.

## 2. Network Separation and Defense in Depth

### Logical Separation with VPC (Virtual Private Cloud)

Separate subnets and routes by role and restrict traffic with security groups and other controls. An internet-facing ALB accepts client requests. A public NAT gateway can provide outbound access for private subnets. Restrict database access to the applications that need it.

### Edge Defense with WAF (Web Application Firewall)

Associate AWS WAF with a supported resource such as an ALB or CloudFront. It evaluates HTTP(S) requests against configured rules. Rate-based rules help limit excessive requests. Application security and DDoS protection also need separate attention.

## 3. IAM and the Principle of Least Privilege (PoLP)

Use temporary credentials through IAM roles for workloads and keep long-term keys out of code. For example, allow GetObject and PutObject only for a required S3 prefix. Review both the role trust policy and permissions policy.

## 4. Data Protection: Data at Rest and Data in Transit

To maintain the confidentiality and integrity of data, appropriate encryption must be applied both when stored (Data at Rest) and when transmitted (Data in Transit).

### Data at Rest (Encryption of Stored Data)

Configure encryption at rest to suit the service and requirements. Envelope encryption protects data with a data key and protects that key with a KMS key. Rotating a KMS key and replacing existing data keys are separate operations.

### Data in Transit (Encryption of Transmitted Data)

Protect traffic with TLS and validate certificates. Prefer TLS 1.3 where supported, with secure TLS 1.2 when needed. Encrypt traffic inside the VPC according to requirements.

## 5. Architectural Visualization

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

## 6. Enforcing Defensive Programming

In addition to infrastructure security configurations, the application code itself must follow the principles of defensive programming.

1.  **Input Validation**: Treat all external input (user input, API responses, file reads) as untrustworthy and perform strict validation using a allowlist approach.
2.  **Secure Defaults**: System configurations and variable initialization should start from the most secure state (access denied, features disabled, etc.) and broaden permissions only when explicitly permitted.
3.  **Appropriate Error Handling**: Error messages must not include information that could allow guessing of stack traces or internal structures (such as database schema information). Return generic error messages to the user and log detailed logs only to a secure central logging infrastructure.

Alongside validation, use parameterized SQL queries and context-appropriate HTML output encoding. Keep secrets out of logs.

## Conclusion

A robust system architecture is not completed simply by introducing a single security tool. It is only realized by combining Defense in Depth, such as network control via VPC, perimeter defense via WAF, strict enforcement of least privilege via IAM, data encryption via KMS, and defensive programming.

[AWS WAF](https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html) · [IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · [KMS](https://docs.aws.amazon.com/kms/latest/developerguide/kms-cryptography.html)
