---
title: "容器編排的霸主：Kubernetes (K8s) 的架構"
description: "為什麼只有 Docker 是不夠的？深入解析源自 Google Borg 的 Kubernetes 設計理念、Control Plane 與 Worker Node 的結構，以及 Pod 的重要性。"
date: 2026-09-27T19:06:00+09:00
slug: container-orchestration-kubernetes-k8s
categories: ["software-development", "cloud"]
tags: ["tech", "kubernetes", "docker", "cloud-native", "infrastructure"]
image: eyecatch.jpg
---

## 前言：為什麼只有「容器」是不夠的？

容器會將應用程式及其相依項目封裝成映像檔，有助於重現執行環境。但容器無法消除主機核心或外部服務等差異，也不保證開發與正式環境中的行為完全相同。

然而，隨著系統成長並開始採用微服務架構，我們需要維運和管理數百、數千個容器。此時我們面臨的叢集管理挑戰如下：

- **排程 (Scheduling)**: 應該將哪個容器部署在哪台主機 (伺服器) 上？如何掌握資源 (CPU、記憶體) 的可用狀況？
- **自我修復 (Self-healing)**: 當容器或主機發生故障時，能否自動在另一台主機上重新啟動容器？
- **擴展 (Scaling)**: 能否根據流量的增減，瞬間增加或減少容器的數量？
- **服務發現與負載平衡 (Service Discovery and Load Balancing)**: 面對 IP 位址動態變化的容器群，如何適當地分配流量？
- **機密與設定管理 (Secrets and Configuration Management)**: 如何安全且靈活地將密碼或 API 金鑰等機密資訊，以及不同環境的設定檔傳遞給容器？

僅靠 Docker 本身 (或是單一主機上的 docker-compose)，很難滿足這些橫跨多台主機的高階需求。因此出現了「容器編排 (Container Orchestration)」的概念，而 **Kubernetes (K8s)** 便成為了該領域的業界標準。

---

## Kubernetes 的起源：Google 內部系統「Borg」

Kubernetes受到 Google 內部叢集管理系統 Borg 的實務經驗影響，並於 2014 年以開源專案形式發布。它不是公開版 Borg，也不是對 Borg 的簡單重寫。常見的「每週啟動數十億個容器」說法缺乏明確的統計範圍與口徑，因此本文不採用此數字。

Borg 與 Omega 的維運經驗是 Kubernetes 發展背景的一部分。在 Kubernetes 中，使用者透過 API 物件宣告期望狀態，控制器則持續調整觀測到的狀態，使其逐步接近期望狀態。

### 宣告式 API (Desired State) 的設計理念

傳統的基礎設施管理 (如 Shell Script) 是「先做 A，再做 B，接著做 C」的**指令式 (Imperative)** 方法。而 Kubernetes 則採用了**宣告式 (Declarative)** 的方法。

管理員將「最終希望達到什麼樣的狀態 (Desired State = 期望狀態)」定義為 YAML 格式的 Manifest 檔案，並提交給 Kubernetes。舉例來說，只需宣告「我希望隨時有 3 個這個 Web 伺服器的容器正在執行」即可。

在 Kubernetes 內部會持續監控當前狀態 (Current State)，如果它與期望狀態 (Desired State) 不同，就會自主採取行動讓兩者一致。這就是「協調迴圈」。假設因為節點故障導致 1 個容器停止運作，Kubernetes 就會自動做出判斷：「現在有 2 個，期望是 3 個。因此要再啟動 1 個新的」。

---

## Kubernetes 架構全貌

Kubernetes 大致可分為 **Control Plane (控制平面)** 與 **Worker Node (工作節點)** 兩個主要部分。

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

### Control Plane：叢集的大腦

Control Plane 由提供及儲存叢集 API 狀態，並透過控制迴圈協調工作負載的元件組成。學習或小型叢集可以使用單一 Control Plane 節點；高可用部署則可將這些元件分散到多個節點。

#### 1. kube-apiserver
此元件提供 Kubernetes API。kubectl 與叢集元件透過 API 請求讀取及變更叢集物件。API Server 負責身分驗證、授權與請求驗證，並將 API 資料持久化至 etcd。

#### 2. etcd
用來保存 Kubernetes API 持久資料的一致性、高可用鍵值儲存系統。Secret 資料預設不會在 etcd 中加密；請啟用靜態資料加密、採用最小權限 RBAC，並保護 etcd 備份。

#### 3. kube-scheduler
kube-scheduler 會監看尚未指派節點的 Pod。它根據資源需求與排程限制篩選節點，評估可行候選者後選出一個節點；這不代表它保證找到數學意義上的「最佳」節點。

#### 4. kube-controller-manager
kube-controller-manager 會執行多個控制器，例如 Node Controller、ReplicaSet Controller，以及維護 Service 與 Pod 端點資料的 EndpointSlice Controller。控制器透過 API Server 讓觀測到的狀態逐漸接近期望狀態。

### Worker Node：工作負載的執行環境

Worker Node 是實際執行應用程式容器 (Pod) 的伺服器。

#### 1. kubelet
每個節點上的代理程式會協調 Pod 規格與實際執行的容器。它透過 CRI 與執行環境通訊，並向 API Server 回報節點和 Pod 狀態。它也會執行探測：liveness 探測失敗可能使容器重新啟動；readiness 探測失敗則會讓它退出 Service 流量轉送目標。

#### 2. kube-proxy
kube-proxy 在每個節點管理規則，將送往 Service 虛擬 IP 的流量轉送至適當端點；它可以使用 iptables 或 nftables。並非每個叢集都必須執行 kube-proxy，提供等效功能的網路實作可以取代它。IPVS 模式已在 Kubernetes 1.35 中棄用。

#### 3. Container Runtime
kubelet 透過 Container Runtime Interface（CRI）與 containerd 或 CRI-O 等執行環境通訊，以執行 Pod 中的容器。Kubernetes 內建的 dockershim 已於 v1.24 移除。若要使用 Docker Engine 作為執行環境，可選擇相容 CRI 的介接器 cri-dockerd。

---

## Kubernetes 的最小單位：「Pod」的重要性

在 Kubernetes 中，我們不會直接部署容器。取而代之的是使用 **Pod** 這個概念。Pod 是 Kubernetes 中最小的部署單位。

為什麼不直接處理容器，而是要引入 Pod 的概念呢？
這是因為「為了讓緊密關聯的多個處理程序能在同一個環境下運作」。

在一個 Pod 內，可以包含一個以上的容器。同一個 Pod 內的容器群會共享以下資源：
- **Network Namespace**: 相同的 IP 位址與連接埠空間 (可透過 localhost 互相通訊)
- **Storage Volumes**：若在 Pod 規格中定義 Volume，並將它掛載到每個需要的容器，Pod 內的容器便能共享資料。Volume 不會自動掛載到所有容器。

### 邊車模式 (Sidecar Pattern)

Pod 概念帶來的最大好處，就是實現了**邊車模式 (Sidecar Pattern)** 等容器設計模式。
我們可以在不修改主要應用程式容器的情況下，將執行輔助任務 (如日誌傳輸、流量加密與代理、資料同步等) 的「邊車容器」附加在同一個 Pod 中。

在 Service Mesh 的 sidecar 模式中，可以將 Envoy 等 Proxy 加入 Pod，在不修改應用程式碼的情況下管理流量或提供雙向 TLS。並非所有 Service Mesh 都必須使用 sidecar，也有不使用 sidecar 的設計。

---

## 官方文件

- [Kubernetes 架構](https://kubernetes.io/docs/concepts/architecture/)
- [控制器](https://kubernetes.io/docs/concepts/architecture/controller/)
- [Pod](https://kubernetes.io/docs/concepts/workloads/pods/)
- [容器執行環境](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [Secret 安全最佳實務](https://kubernetes.io/docs/concepts/security/secrets-good-practices/)
- [Service 與 Proxy](https://kubernetes.io/docs/reference/networking/virtual-ips/)
- [Borg 與 Kubernetes](https://kubernetes.io/blog/2015/04/borg-predecessor-to-kubernetes/)

## 總結：基礎設施的抽象化與生態系


Kubernetes 是以宣告方式管理容器化工作負載的平台。共用 API 有助於在不同環境間移動工作負載，但無法消除儲存、網路、身分識別或維運上的差異。可攜性也取決於雲端供應商專屬功能與系統設計。
Helm、Argo CD 或 Flux、Prometheus 等工具形成了廣泛的生態系。Kubernetes 也有學習與維運成本，應依工作負載規模和需求評估是否適用。
