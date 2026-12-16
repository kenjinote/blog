---
title: "容器编排的霸主：Kubernetes (K8s) 架构"
description: "为什么只有Docker是不够的。深入探讨源于Google Borg的Kubernetes设计理念，控制平面（Control Plane）和工作节点（Worker Node）的结构，以及Pod的重要性。"
date: 2026-09-27T19:06:00+09:00
slug: container-orchestration-kubernetes-k8s
categories: ["software-development", "cloud"]
tags: ["tech", "kubernetes", "docker", "cloud-native", "infrastructure"]
image: eyecatch.jpg
---

## 引言：为什么仅仅依靠“容器”是不够的？

容器将应用及其依赖打包成镜像，有助于复现运行环境。但它们无法消除主机内核或外部服务等差异，也不能保证开发和生产环境中的行为完全相同。

然而，随着系统的发展并开始采用微服务架构，就需要运营和管理成百上千的容器。此时面临的是如下所示的集群管理挑战：

- **调度 (Scheduling)**：应该将哪个容器部署到哪个主机（服务器）上？如何掌握资源（CPU、内存）的空闲状况？
- **自我修复 (Self-healing)**：当容器或主机宕机时，能否自动在另一台主机上重启容器？
- **弹性伸缩 (Scaling)**：能否根据流量的增减，瞬间增加或减少容器的数量？
- **服务发现和负载均衡 (Service Discovery and Load Balancing)**：对于IP地址动态变化的容器群，如何将流量适当地进行分配？
- **密钥与配置管理 (Secret and Configuration Management)**：如何安全且灵活地将密码、API密钥等机密信息以及各环境的配置文件传递给容器？

仅靠Docker（或单机上的docker-compose），很难满足这些跨越多台主机的高级需求。因此，“容器编排”这一概念应运而生，而成为其事实标准的便是 **Kubernetes (K8s)**。

---

## Kubernetes的起源：Google内部系统“Borg”

Kubernetes借鉴了Google内部集群管理系统Borg的实践经验，并于2014年以开源项目形式发布。它既不是公开版Borg，也不是对Borg的简单重写。常见的“每周启动数十亿个容器”说法没有清晰的统计范围和口径，因此本文不采用这一数字。

Borg和Omega的运维经验构成了Kubernetes发展背景的一部分。在Kubernetes中，用户通过API对象声明期望状态，控制器则持续调整观测到的状态，使其逐步接近期望状态。

### 声明式API (Desired State) 的设计理念

传统的底层基础设施管理（如Shell脚本）是一种“先做A，接着做B，最后做C”的**命令式 (Imperative)**方法。相反，Kubernetes采用了**声明式 (Declarative)**方法。

管理员将“最终希望达到什么样的状态 (Desired State = 期望状态)”定义为YAML格式的清单文件，并将其提交给Kubernetes。例如，只需声明“我希望始终保持运行3个此Web服务器的容器”即可。

在Kubernetes内部，它会持续监控当前状态 (Current State)，如果当前状态与期望状态 (Desired State) 不同，它会自主采取行动使两者一致。这就是“协调循环”。假设由于节点故障导致一个容器停止运行，Kubernetes会自动做出判断：“现在有2个，期望是3个。所以需要新启动1个。”

---

## Kubernetes架构全貌

Kubernetes主要由两个核心部分构成：**控制平面 (Control Plane)** 和 **工作节点 (Worker Node)**。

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

### 控制平面 (Control Plane)：集群的大脑

Control Plane由提供和保存集群API状态、并通过控制循环协调工作负载的组件组成。学习或小型集群可以使用单个Control Plane节点；高可用部署则可将这些组件分布到多个节点。

#### 1. kube-apiserver
该组件提供Kubernetes API。kubectl和集群组件通过API请求读取和更改集群对象。API Server负责身份验证、授权和请求校验，并将API数据持久化到etcd。

#### 2. etcd
用于保存Kubernetes API持久化数据的一致性、高可用键值存储。Secret数据默认不会在etcd中加密；应启用静态数据加密、使用最小权限RBAC，并保护etcd备份。

#### 3. kube-scheduler
kube-scheduler会监视尚未分配节点的Pod。它根据资源请求和调度约束筛选节点，对可行候选项进行评分并选出一个节点；这并不意味着它保证找到数学意义上的“最优”节点。

#### 4. kube-controller-manager
kube-controller-manager运行多个控制器，例如Node Controller、ReplicaSet Controller，以及维护Service与Pod端点数据的EndpointSlice Controller。控制器通过API Server让观测到的状态逐步接近期望状态。

### 工作节点 (Worker Node)：工作负载的执行环境

工作节点是实际运行应用程序容器 (Pod) 的服务器。

#### 1. kubelet
每个节点上的代理会协调Pod规范与实际运行的容器。它通过CRI与运行时通信，并向API Server报告节点和Pod状态。它也会执行探针：liveness探针失败可能导致容器重启；readiness探针失败则会使其退出Service流量转发目标。

#### 2. kube-proxy
kube-proxy在每个节点管理规则，将发往Service虚拟IP的流量转发到相应端点；它可以使用iptables或nftables。并非每个集群都必须运行kube-proxy，提供等效功能的网络实现可以替代它。IPVS模式已在Kubernetes 1.35中弃用。

#### 3. Container Runtime
kubelet通过Container Runtime Interface（CRI）与containerd或CRI-O等运行时通信，以运行Pod中的容器。Kubernetes内置的dockershim已在v1.24中移除。若要使用Docker Engine作为运行时，可选择兼容CRI的适配器cri-dockerd。

---

## Kubernetes的最小单位：“Pod”的重要性

在Kubernetes中，不会直接部署容器，而是使用**Pod**这一概念。Pod是Kubernetes中最小的部署单位。

为什么不直接操作容器，而是引入了Pod这一概念呢？
这是因为“为了将紧密耦合的多个进程在同一个环境中运行”。

一个Pod内可以包含一个或多个容器。同一个Pod内的容器群共享以下内容：
- **网络命名空间 (Network Namespace)**：相同的IP地址和端口空间（可以通过localhost相互通信）
- **存储卷（Storage Volumes）**：如果在Pod规范中定义Volume，并将它挂载到每个需要它的容器，Pod内的容器就可以共享数据。Volume不会自动挂载到所有容器。

### Sidecar 模式 (Sidecar Pattern)

Pod概念带来的最大好处之一，就是实现了**Sidecar模式**等容器设计模式。
在不修改主要应用程序容器的情况下，可以将执行辅助作用（如日志转发、流量加密及代理、数据同步等）的“Sidecar容器”附加到同一个Pod中。

在Service Mesh的sidecar模式中，可以向Pod加入Envoy等代理，在不修改应用代码的情况下管理流量或提供双向TLS。并非所有Service Mesh都必须使用sidecar，也存在无sidecar的设计。

---

## 官方文档

- [Kubernetes 架构](https://kubernetes.io/docs/concepts/architecture/)
- [控制器](https://kubernetes.io/docs/concepts/architecture/controller/)
- [Pod](https://kubernetes.io/docs/concepts/workloads/pods/)
- [容器运行时](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [Secret 最佳实践](https://kubernetes.io/docs/concepts/security/secrets-good-practices/)
- [Service 与代理](https://kubernetes.io/docs/reference/networking/virtual-ips/)
- [Borg 与 Kubernetes](https://kubernetes.io/blog/2015/04/borg-predecessor-to-kubernetes/)

## 总结：基础设施的抽象与生态系统


Kubernetes是以声明方式管理容器化工作负载的平台。统一API有助于在不同环境间迁移工作负载，但无法消除存储、网络、身份和运维方面的差异。可移植性还取决于云厂商专属功能和系统设计。
Helm、Argo CD或Flux、Prometheus等工具构成了广泛的生态。Kubernetes也带来学习和运维成本，应结合工作负载的规模与需求判断是否适用。
