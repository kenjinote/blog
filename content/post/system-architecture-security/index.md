---
title: "システム構築のセキュリティの話：堅牢なアーキテクチャを設計する"
description: "防御的プログラミングとゼロトラストを前提としたインフラ設計。"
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

現代のシステム構築において、セキュリティは後から追加するものではなく、設計の初期段階から組み込まれるべき中核的な要素です。本記事では、防御的プログラミングと「ゼロトラスト」の概念を前提とし、VPCによるネットワーク分離、WAFによるエッジ防御、IAMによる最小権限の原則（PoLP）、そしてKMSを用いたデータの暗号化まで、堅牢なアーキテクチャを構築するためのベストプラクティスを深掘りします。

## 1. ゼロトラストアーキテクチャの基本概念

ゼロトラストではネットワークの場所だけで暗黙の信頼を与えません。主体と端末の情報、要求する資源、状況に基づいて認証・認可を判断します。継続的な評価の方法はシステムによって異なります。

## 2. ネットワーク分離と防御の多層化

### VPC（Virtual Private Cloud）による論理的分離

VPC 内では役割に応じてサブネットと経路を分け、セキュリティグループなどで通信を制限します。公開 ALB はインターネットからの要求を受けます。パブリック NAT ゲートウェイはプライベートサブネットからの外向き通信に使えます。DB の許可元は必要なアプリケーションに絞ります。

### WAF（Web Application Firewall）によるエッジ防御

AWS WAF は ALB や CloudFront などの対応リソースに関連付け、設定したルールで HTTP(S) 要求を評価します。レートベースのルールは過剰な要求の抑制に役立ちます。アプリケーション側の対策や DDoS 対策も別途必要です。

## 3. IAMと最小権限の原則（PoLP）

ワークロードには IAM ロールによる一時的な認証情報を使い、長期キーをコードに埋め込みません。例えば S3 の特定プレフィックスに必要な場合だけ GetObject と PutObject を許可します。ロールの信頼ポリシーと権限ポリシーを確認します。

## 4. データの保護：Data at Rest と Data in Transit

データの機密性と完全性を保つためには、保存時（Data at Rest）と通信時（Data in Transit）の両方で適切な暗号化を施す必要があります。

### Data at Rest（保存データの暗号化）

保存時の暗号化はサービスと要件に合わせて設定します。エンベロープ暗号化ではデータキーでデータを暗号化し、そのキーを KMS キーで保護します。KMS キーのローテーションと既存データキーの交換は別の操作です。

### Data in Transit（通信データの暗号化）

通信は TLS で保護し、証明書を検証します。対応する環境では TLS 1.3 を優先し、必要に応じて安全な TLS 1.2 を使います。VPC 内の通信も要件に応じて暗号化します。

## 5. アーキテクチャの視覚化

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

## 6. 防御的プログラミングの徹底

インフラストラクチャのセキュリティ設定に加えて、アプリケーションコード自体も防御的プログラミングの原則に従う必要があります。

1.  **入力の検証**: 外部からの入力（ユーザー入力、APIレスポンス、ファイル読み込み）はすべて信頼できないものとして扱い、ホワイトリスト形式で厳密なバリデーションを行います。
2.  **安全なデフォルト値**: システムの設定や変数の初期値は、最も安全な状態（アクセス拒否、機能無効など）から開始し、明示的に許可された場合のみ権限を広げます。
3.  **適切なエラーハンドリング**: エラーメッセージにスタックトレースや内部構造を推測できる情報（データベースのスキーマ情報など）を含めてはなりません。ユーザーには一般的なエラーメッセージを返し、詳細なログはセキュアな中央ログ基盤にのみ記録します。

入力検証に加え、SQL ではパラメーター化クエリ、HTML では文脈に応じた出力エスケープを使います。ログに秘密情報を残しません。

## まとめ

堅牢なシステムアーキテクチャは、単一のセキュリティツールを導入するだけで完成するものではありません。VPCによるネットワーク制御、WAFによる境界防御、IAMによる最小権限の徹底、KMSによるデータ暗号化、そして防御的プログラミングといった多層的な防御（Defense in Depth）を組み合わせることで、初めて実現されます。

[AWS WAF](https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html) · [IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · [KMS](https://docs.aws.amazon.com/kms/latest/developerguide/kms-cryptography.html)
