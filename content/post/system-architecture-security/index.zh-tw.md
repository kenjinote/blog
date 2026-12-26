---
title: "系統架構的安全探討：設計堅固的架構"
description: "以防禦性程式設計與零信任為前提的基礎設施設計。"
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

現代的系統建構中，安全性不應該是事後追加的東西，而是應該從設計的初期階段就納入的核心元素。本篇文章將以防禦性程式設計與「零信任（Zero Trust）」概念為前提，深入探討如何透過 VPC 進行網路隔離、使用 WAF 進行邊緣防禦、實施 IAM 的最小權限原則（PoLP），以及利用 KMS 進行資料加密，藉此建構出堅固架構的最佳實踐。

## 1. 零信任架構的基本概念

零信任不會僅因網路位置而授予信任。驗證和授權考量主體、裝置、資源與情境。持續評估取決於實作。

## 2. 網路隔離與多層次防禦

### 透過 VPC（Virtual Private Cloud）進行邏輯隔離

依角色劃分子網和路由，以安全群組限制流量。公開 ALB 接收請求。公用 NAT 可為私有子網提供對外連線。資料庫僅允許必要的應用程式存取。

### 透過 WAF（Web Application Firewall）進行邊緣防禦

將 AWS WAF 關聯至 ALB 或 CloudFront 等支援的資源。它依設定規則評估 HTTP(S) 請求。速率型規則有助限制過量請求。應用程式安全與 DDoS 防護仍需其他措施。

## 3. IAM 與最小權限原則（PoLP）

工作負載透過 IAM 角色使用暫時憑證，避免在程式碼中放置長期金鑰。僅對所需 S3 前綴允許 GetObject 和 PutObject。檢查信任與權限政策。

## 4. 資料保護：Data at Rest 與 Data in Transit

為了保持資料的機密性與完整性，必須在儲存時（Data at Rest）與傳輸時（Data in Transit）兩方面都實施適當的加密。

### Data at Rest（儲存資料的加密）

依服務與需求設定靜態加密。信封加密用資料金鑰保護資料，再用 KMS 金鑰保護資料金鑰。輪替 KMS 金鑰與更換既有資料金鑰是不同操作。

### Data in Transit（傳輸資料的加密）

以 TLS 保護通訊並驗證憑證。支援時優先使用 TLS 1.3，必要時使用安全的 TLS 1.2。依需求加密 VPC 內部流量。

## 5. 架構視覺化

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

## 6. 貫徹防禦性程式設計

除了基礎設施的安全設定外，應用程式碼本身也必須遵循防禦性程式設計的原則。

1.  **輸入驗證**: 必須將所有來自外部的輸入（使用者輸入、API 回應、檔案讀取）視為不可信，並透過白名單（Whitelist）形式進行嚴格的驗證。
2.  **安全的預設值**: 系統的設定與變數的初始值，應從最安全的狀態（拒絕存取、停用功能等）開始，僅在明確被允許的情況下才擴大權限。
3.  **適當的錯誤處理**: 錯誤訊息中絕不能包含可以推測出堆疊追蹤（Stack Trace）或內部結構的資訊（例如資料庫的綱要資訊等）。應向使用者回傳一般的錯誤訊息，並將詳細日誌僅記錄在安全的中央日誌基礎設施中。

除驗證外，使用參數化 SQL 查詢和適合情境的 HTML 輸出編碼。日誌不應記錄秘密。

## 總結

堅固的系統架構並非單靠導入單一的安全工具就能完成。只有結合透過 VPC 進行的網路控制、透過 WAF 進行的邊界防禦、透過 IAM 貫徹的最小權限原則、透過 KMS 進行的資料加密，以及防禦性程式設計等多層次防禦（Defense in Depth），才能真正實現。

[AWS WAF](https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html) · [IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · [KMS](https://docs.aws.amazon.com/kms/latest/developerguide/kms-cryptography.html)
