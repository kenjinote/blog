---
title: "시스템 구축의 보안 이야기: 견고한 아키텍처 설계하기"
description: "방어적 프로그래밍과 제로 트러스트를 전제로 한 인프라 설계."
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

현대의 시스템 구축에서 보안은 나중에 추가하는 것이 아니라 설계의 초기 단계부터 통합되어야 하는 핵심적인 요소입니다. 본 기사에서는 방어적 프로그래밍과 '제로 트러스트' 개념을 전제로, VPC를 통한 네트워크 분리, WAF를 통한 엣지 방어, IAM을 통한 최소 권한의 원칙(PoLP), 그리고 KMS를 사용한 데이터 암호화까지, 견고한 아키텍처를 구축하기 위한 베스트 프랙티스를 깊이 있게 파헤칩니다.

## 1. 제로 트러스트 아키텍처의 기본 개념

제로 트러스트는 네트워크 위치만으로 신뢰하지 않습니다. 인증과 인가는 주체, 장치, 자원, 상황을 고려합니다. 지속적인 평가는 구현에 따라 달라집니다.

## 2. 네트워크 분리와 방어의 다층화

### VPC(Virtual Private Cloud)를 통한 논리적 분리

역할별로 서브넷과 경로를 나누고 보안 그룹으로 트래픽을 제한합니다. 공개 ALB는 요청을 받습니다. 공개 NAT는 프라이빗 서브넷의 외부 연결을 제공합니다. DB 접근은 필요한 앱으로 제한합니다.

### WAF(Web Application Firewall)를 통한 엣지 방어

AWS WAF를 ALB나 CloudFront 같은 지원 자원에 연결합니다. 설정된 규칙으로 HTTP(S) 요청을 평가합니다. 비율 기반 규칙은 과도한 요청을 제한합니다. 앱 보안과 DDoS 보호에는 추가 조치가 필요합니다.

## 3. IAM과 최소 권한의 원칙(PoLP)

IAM 역할로 임시 자격 증명을 사용하고 장기 키를 코드에 넣지 않습니다. 필요한 S3 접두사에만 GetObject와 PutObject를 허용합니다. 신뢰 및 권한 정책을 확인합니다.

## 4. 데이터 보호: Data at Rest 및 Data in Transit

데이터의 기밀성과 무결성을 유지하기 위해서는 저장 시(Data at Rest)와 통신 시(Data in Transit) 모두 적절한 암호화를 적용해야 합니다.

### Data at Rest(저장 데이터 암호화)

서비스와 요건에 맞게 저장 데이터를 암호화합니다. 봉투 암호화는 데이터 키로 데이터를 보호하고 KMS 키로 데이터 키를 보호합니다. KMS 키 회전과 데이터 키 교체는 별개입니다.

### Data in Transit(통신 데이터 암호화)

TLS로 트래픽을 보호하고 인증서를 검증합니다. 지원되면 TLS 1.3을 우선하고 필요하면 안전한 TLS 1.2를 사용합니다. VPC 내부도 요건에 따라 암호화합니다.

## 5. 아키텍처의 시각화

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

## 6. 방어적 프로그래밍의 철저

인프라스트럭처의 보안 설정에 더하여, 애플리케이션 코드 자체도 방어적 프로그래밍의 원칙을 따라야 합니다.

1.  **입력 검증**: 외부로부터의 입력(사용자 입력, API 응답, 파일 읽기)은 모두 신뢰할 수 없는 것으로 취급하고, 화이트리스트 방식으로 엄격한 유효성 검사를 수행합니다.
2.  **안전한 기본값**: 시스템의 설정이나 변수의 초기값은 가장 안전한 상태(접근 거부, 기능 비활성화 등)에서 시작하며, 명시적으로 허용된 경우에만 권한을 확대합니다.
3.  **적절한 오류 처리**: 오류 메시지에 스택 트레이스나 내부 구조를 추측할 수 있는 정보(데이터베이스의 스키마 정보 등)를 포함해서는 안 됩니다. 사용자에게는 일반적인 오류 메시지를 반환하고, 상세한 로그는 안전한 중앙 로그 인프라에만 기록합니다.

검증과 함께 매개변수화된 SQL 쿼리와 문맥에 맞는 HTML 인코딩을 사용합니다. 로그에 비밀을 남기지 않습니다.

## 요약

견고한 시스템 아키텍처는 단일 보안 도구를 도입하는 것만으로 완성되는 것이 아닙니다. VPC를 통한 네트워크 제어, WAF를 통한 경계 방어, IAM을 통한 최소 권한의 철저, KMS를 통한 데이터 암호화, 그리고 방어적 프로그래밍과 같은 다층적인 방어(Defense in Depth)를 결합함으로써 비로소 실현됩니다.

[AWS WAF](https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html) · [IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · [KMS](https://docs.aws.amazon.com/kms/latest/developerguide/kms-cryptography.html)
