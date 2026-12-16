---
title: "컨테이너 오케스트레이션의 패자: Kubernetes(K8s)의 아키텍처"
description: "왜 Docker 단독으로는 불충분했을까. Google의 Borg를 기원으로 하는 Kubernetes의 설계 사상, Control Plane과 Worker Node의 구조, 그리고 Pod의 중요성까지 깊이 있게 해설합니다."
date: 2026-09-27T19:06:00+09:00
slug: container-orchestration-kubernetes-k8s
categories: ["software-development", "cloud"]
tags: ["tech", "kubernetes", "docker", "cloud-native", "infrastructure"]
image: eyecatch.jpg
---

## 시작하며: 왜 '컨테이너'만으로는 불충분한가?

컨테이너는 애플리케이션과 의존성을 하나의 이미지로 묶어 실행 환경을 재현하기 쉽게 합니다. 하지만 호스트 커널이나 외부 서비스의 차이를 없애지는 않으며, 개발 환경과 운영 환경에서 동일하게 동작한다고 보장하지도 않습니다.

그러나 시스템이 성장하고 마이크로서비스 아키텍처가 도입되면서, 수백 수천 개의 컨테이너를 운영하고 관리할 필요가 생깁니다. 여기서 직면하게 되는 것이 다음과 같은 클러스터 관리의 과제입니다.

- **스케줄링**: 어떤 호스트(서버)에 어떤 컨테이너를 배치해야 할까? 리소스(CPU, 메모리)의 여유 상황을 어떻게 파악할 것인가?
- **자가 치유(Self-healing)**: 컨테이너나 호스트가 다운되었을 때, 자동으로 다른 호스트에서 컨테이너를 재시작할 수 있을까?
- **스케일링**: 트래픽의 증감에 따라 순식간에 컨테이너의 수를 늘리거나 줄일 수 있을까?
- **서비스 디스커버리와 로드 밸런싱**: 동적으로 IP 주소가 변경되는 컨테이너 그룹에 대해, 어떻게 트래픽을 적절하게 분산시킬 것인가?
- **시크릿 및 구성 관리**: 비밀번호나 API 키 같은 기밀 정보, 환경별 설정 파일을 안전하고 유연하게 컨테이너에 전달하려면?

Docker 단독(또는 단일 호스트 상의 docker-compose)으로는 이러한 여러 호스트에 걸친 고도화된 요구사항을 충족하기 어렵습니다. 그래서 등장한 것이 '컨테이너 오케스트레이션'이라는 개념이며, 그 사실상의 표준(De facto standard)이 된 것이 바로 **Kubernetes(K8s)** 입니다.

---

## Kubernetes의 기원: Google의 내부 시스템 'Borg'

Kubernetes는 Google 내부 클러스터 관리 시스템 Borg의 운영 경험에서 영향을 받아 2014년 오픈소스 프로젝트로 공개됐습니다. Borg 자체를 공개한 것도, 단순히 다시 구현한 것도 아닙니다. 범위와 집계 방식이 분명하지 않은 “매주 수십억 개 컨테이너 실행”이라는 수치는 여기서 제외했습니다.

Borg와 Omega의 운영 경험은 Kubernetes가 만들어진 배경 중 하나입니다. Kubernetes에서 사용자는 API 객체로 원하는 상태를 선언하고, 컨트롤러는 관측된 상태를 그 상태에 가깝게 지속적으로 조정합니다.

### 선언적 API(Desired State)의 설계 사상

기존의 인프라 관리(쉘 스크립트 등)는 'A를 하고, 다음으로 B를 하고, C를 해라'라는 **명령적(Imperative)** 인 접근 방식이었습니다. 반면, Kubernetes는 **선언적(Declarative)** 인 접근 방식을 채택하고 있습니다.

관리자는 '최종적으로 어떤 상태가 되었으면 좋겠는지(Desired State = 바라는 상태)'를 YAML 형식의 매니페스트 파일로 정의하여 Kubernetes에 제출합니다. 예를 들어, '이 웹 서버 컨테이너를 항상 3개 가동해 두었으면 좋겠다'고 선언하기만 하면 됩니다.

Kubernetes 내부에서는 현재 상태(Current State)를 계속해서 모니터링하며, 이것이 바라는 상태(Desired State)와 다를 경우 자율적으로 양쪽을 일치시키기 위한 조치를 취합니다. 이것이 '조정 루프'입니다. 만약 노드 장애로 1개의 컨테이너가 정지하더라도, Kubernetes가 '현재는 2개, 바라는 것은 3개. 따라서 새로 1개를 시작한다'는 판단을 자동으로 내립니다.

---

## Kubernetes 아키텍처의 전체 구조

Kubernetes는 크게 **Control Plane(컨트롤 플레인)** 과 **Worker Node(워커 노드)** 의 두 가지 주요 부분으로 구성됩니다.

```mermaid
graph TD
    subgraph Control_Plane ["Control Plane"]
        API["kube-apiserver"]
        ETCD["etcd (API data store)"]
        SCHED["kube-scheduler"]
        CM["kube-controller-manager"]
        API -- "Read/Write API data" --> ETCD
        API -- "Watch" --> SCHED
        API -- "Watch" --> CM
    end

    subgraph Worker_Node_1 ["Worker Node 1"]
        KLET1["kubelet"]
        CRI1["CRI runtime"]
        PROXY1["kube-proxy or network equivalent"]
        POD1["Pod"]
        API -- "Pod spec / status" --> KLET1
        KLET1 -- "CRI" --> CRI1
        CRI1 --> POD1
        API -- "Service / EndpointSlice state" --> PROXY1
    end

    subgraph Worker_Node_2 ["Worker Node 2"]
        KLET2["kubelet"]
        CRI2["CRI runtime"]
        PROXY2["kube-proxy or network equivalent"]
        POD2["Pod"]
        API -- "Pod spec / status" --> KLET2
        KLET2 -- "CRI" --> CRI2
        CRI2 --> POD2
        API -- "Service / EndpointSlice state" --> PROXY2
    end
```

### Control Plane: 클러스터의 두뇌

Control Plane은 클러스터 API 상태를 제공하고 저장하며 제어 루프로 워크로드를 조정하는 구성요소들의 집합입니다. 학습용이나 소규모 클러스터는 단일 Control Plane 노드를 사용할 수 있고, 고가용성 구성은 여러 노드에 구성요소를 분산할 수 있습니다.

#### 1. kube-apiserver
이 구성요소는 Kubernetes API를 제공합니다. kubectl과 클러스터 구성요소는 API 요청으로 클러스터 객체를 읽고 변경합니다. API Server는 요청의 인증, 권한 부여, 검증을 수행하고 API 데이터를 etcd에 영속화합니다.

#### 2. etcd
Kubernetes API의 지속 데이터를 위한 일관성과 고가용성을 갖춘 키-값 저장소입니다. Secret 데이터는 기본적으로 etcd에서 암호화되지 않습니다. 저장 시 암호화를 활성화하고 최소 권한 RBAC를 적용하며 etcd 백업도 보호하세요.

#### 3. kube-scheduler
kube-scheduler는 아직 노드가 지정되지 않은 Pod를 감시합니다. 리소스 요청과 배치 제약으로 노드를 필터링하고 가능한 후보를 평가해 하나를 선택합니다. 수학적 의미의 “최적” 노드를 보장하는 것은 아닙니다.

#### 4. kube-controller-manager
kube-controller-manager는 여러 컨트롤러를 실행합니다. 예를 들면 Node Controller, ReplicaSet Controller, Service와 Pod의 엔드포인트 데이터를 갱신하는 EndpointSlice Controller가 있습니다. 컨트롤러는 API Server를 통해 관측된 상태를 원하는 상태에 가깝게 조정합니다.

### Worker Node: 워크로드의 실행 환경

Worker Node는 실제로 애플리케이션 컨테이너(Pod)가 가동되는 서버입니다.

#### 1. kubelet
각 노드의 에이전트로, Pod 사양과 실제 실행 중인 컨테이너 상태를 맞춥니다. CRI를 사용해 런타임과 통신하고 노드 및 Pod 상태를 API Server에 보고합니다. Probe도 실행합니다. Liveness 실패는 컨테이너 재시작으로 이어질 수 있고, Readiness 실패는 Service 트래픽 대상에서 제외됩니다.

#### 2. kube-proxy
kube-proxy는 각 노드에서 Service 가상 IP 트래픽을 적절한 엔드포인트로 전달하는 규칙을 관리하며 iptables 또는 nftables를 사용할 수 있습니다. 모든 클러스터에 필수는 아니며, 동등한 기능을 제공하는 네트워크 구현이 대체할 수 있습니다. IPVS 모드는 Kubernetes 1.35에서 deprecated됐습니다.

#### 3. Container Runtime
kubelet은 Container Runtime Interface(CRI)를 통해 containerd나 CRI-O 같은 런타임과 통신해 Pod 컨테이너를 실행합니다. Kubernetes에 내장된 dockershim은 v1.24에서 제거됐습니다. Docker Engine을 런타임으로 쓰려면 CRI 호환 어댑터인 cri-dockerd를 선택할 수 있습니다.

---

## Kubernetes의 최소 단위: 'Pod'의 중요성

Kubernetes에서는 컨테이너를 직접 배포하는 일이 없습니다. 대신 **Pod(파드)** 라는 개념을 사용합니다. Pod는 Kubernetes에 있어 최소 배포 단위입니다.

왜 컨테이너를 직접 다루지 않고 Pod라는 개념을 도입했을까요?
그것은 '강하게 결합된 여러 프로세스를 동일한 환경에서 실행하기 위해서'입니다.

하나의 Pod 안에는 하나 이상의 컨테이너를 포함할 수 있습니다. 동일한 Pod 내의 컨테이너들은 다음을 공유합니다:
- **Network Namespace**: 같은 IP 주소와 포트 공간(localhost로 상호 통신 가능)
- **Storage Volumes**: Pod 사양에 Volume을 정의하고 필요한 각 컨테이너에 마운트하면 Pod 안의 컨테이너끼리 데이터를 공유할 수 있습니다. Volume이 모든 컨테이너에 자동으로 마운트되는 것은 아닙니다.

### 사이드카 패턴(Sidecar Pattern)

Pod 개념이 가져다준 가장 큰 혜택이 **사이드카 패턴** 등의 컨테이너 디자인 패턴의 실현입니다.
메인 애플리케이션 컨테이너에 변경을 가하지 않고, 보조적인 역할(로그 전송, 트래픽 암호화나 프록시, 데이터 동기화 등)을 수행하는 '사이드카 컨테이너'를 같은 Pod 내에 추가할 수 있습니다.

Service mesh의 sidecar 모드에서는 Envoy 같은 프록시를 Pod에 추가해 애플리케이션 코드를 바꾸지 않고 트래픽 제어나 상호 TLS를 제공할 수 있습니다. 모든 Service mesh가 sidecar를 요구하는 것은 아니며 sidecar 없는 설계도 있습니다.

---

## 공식 문서

- [Kubernetes 아키텍처](https://kubernetes.io/docs/concepts/architecture/)
- [컨트롤러](https://kubernetes.io/docs/concepts/architecture/controller/)
- [Pod](https://kubernetes.io/docs/concepts/workloads/pods/)
- [컨테이너 런타임](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [Secret 보안 권장사항](https://kubernetes.io/docs/concepts/security/secrets-good-practices/)
- [Service와 프록시](https://kubernetes.io/docs/reference/networking/virtual-ips/)
- [Borg와 Kubernetes](https://kubernetes.io/blog/2015/04/borg-predecessor-to-kubernetes/)

## 요약: 인프라의 추상화와 에코시스템


Kubernetes는 컨테이너화된 워크로드를 선언적으로 관리하는 플랫폼입니다. 공통 API는 환경 간 이동에 도움을 줄 수 있지만 스토리지, 네트워크, ID, 운영의 차이를 없애지는 않습니다. 이식성은 클라우드별 기능과 시스템 설계에도 좌우됩니다.
Helm, Argo CD나 Flux, Prometheus 등의 도구가 넓은 생태계를 이룹니다. Kubernetes에는 학습 및 운영 비용도 따르므로 워크로드의 규모와 요구사항에 맞는지 살펴야 합니다.
