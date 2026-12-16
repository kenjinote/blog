---
title: "The Champion of Container Orchestration: Kubernetes (K8s) Architecture"
description: "Why was Docker alone insufficient? An in-depth explanation of Kubernetes' design philosophy originating from Google's Borg, the structure of the Control Plane and Worker Nodes, and the importance of Pods."
date: 2026-09-27T19:06:00+09:00
slug: container-orchestration-kubernetes-k8s
categories: ["software-development", "cloud"]
tags: ["tech", "kubernetes", "docker", "cloud-native", "infrastructure"]
image: eyecatch.jpg
---

## Introduction: Why are "Containers" alone insufficient?

Containers package an application and its dependencies into an image, which can make execution environments easier to reproduce. They do not remove differences such as host kernels or external services, and they do not guarantee identical behavior in development and production.

However, as systems grow and microservices architectures are adopted, it becomes necessary to operate and manage hundreds or thousands of containers. At this point, we face cluster management challenges such as the following:

- **Scheduling**: Which host (server) should a container be placed on? How do we keep track of available resources (CPU, memory)?
- **Self-healing**: If a container or host goes down, can the container be automatically restarted on another host?
- **Scaling**: Can the number of containers be instantaneously scaled up or down according to traffic fluctuations?
- **Service Discovery and Load Balancing**: How do we properly distribute traffic across a group of containers with dynamically changing IP addresses?
- **Secret and Configuration Management**: How do we safely and flexibly pass sensitive information like passwords and API keys, or environment-specific configuration files, to containers?

Docker alone (or docker-compose on a single host) struggles to meet these advanced requirements spanning multiple hosts. This is where the concept of "Container Orchestration" emerged, and its de facto standard has become **Kubernetes (K8s)**.

---

## The Origins of Kubernetes: Google's Internal System "Borg"

Kubernetes was influenced by experience from Borg, Google’s internal cluster manager, and released as an open-source project in 2014. It is neither Borg made public nor a simple reimplementation. The often-repeated figure of Google launching “billions of containers per week” lacks a clear scope and counting method, so it is omitted here.

Operational experience with Borg and Omega formed part of Kubernetes’ background. In Kubernetes, users declare desired state through API objects, and controllers continually reconcile observed state toward it.

### The Design Philosophy of the Declarative API (Desired State)

Traditional infrastructure management (such as shell scripts) was an **Imperative** approach: "Do A, then B, then C." In contrast, Kubernetes adopts a **Declarative** approach.

Administrators define "what the final state should look like (Desired State)" as a manifest file in YAML format and submit it to Kubernetes. For example, they simply declare, "I want three containers of this web server to be running at all times."

Internally, Kubernetes continuously monitors the current state (Current State), and if it differs from the desired state (Desired State), it autonomously takes action to reconcile the two. This is the "Reconciliation Loop." Even if one container stops due to a node failure, Kubernetes automatically makes the judgment: "There are currently two, but the desired number is three. Therefore, I will start a new one."

---

## Overall Architecture of Kubernetes

Kubernetes is broadly composed of two main parts: the **Control Plane** and **Worker Nodes**.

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

### Control Plane: The Brain of the Cluster

The Control Plane consists of components that expose and store cluster API state and coordinate workloads through control loops. A learning or small cluster may use one control-plane node; high-availability deployments can distribute these components across multiple nodes.

#### 1. kube-apiserver
This component exposes the Kubernetes API. kubectl and cluster components use API requests to read and change cluster objects. The API server performs authentication, authorization, and request validation, then persists API data in etcd.

#### 2. etcd
A consistent, highly available key-value store for persistent Kubernetes API data. Secret data is not encrypted in etcd by default; enable encryption at rest, use least-privilege RBAC, and protect etcd backups.

#### 3. kube-scheduler
kube-scheduler watches for Pods that have not yet been assigned to a node. It filters nodes using resource requests and placement constraints, scores feasible candidates, and selects one. It does not guarantee a mathematically “optimal” node.

#### 4. kube-controller-manager
kube-controller-manager runs several controllers. Examples include the Node Controller, ReplicaSet Controller, and EndpointSlice Controller, which keeps Service and Pod endpoint data aligned. Controllers use the API server to move observed state toward desired state.

### Worker Node: The Execution Environment for Workloads

A Worker Node is a server where application containers (Pods) actually run.

#### 1. kubelet
An agent on each node that reconciles Pod specifications with the containers actually running there. It uses CRI to work with the runtime and reports node and Pod status to the API server. It also runs probes: a failed liveness probe can restart a container, while a failed readiness probe removes it from Service traffic.

#### 2. kube-proxy
kube-proxy manages rules on each node to direct traffic for Service virtual IPs to the appropriate endpoints; it can use iptables or nftables. It is not required in every cluster: a network implementation that provides equivalent functionality can replace it. IPVS mode was deprecated in Kubernetes 1.35.

#### 3. Container Runtime
The kubelet uses the Container Runtime Interface (CRI) to communicate with a runtime such as containerd or CRI-O and run Pod containers. Kubernetes’ built-in dockershim was removed in v1.24. A CRI-compatible adapter, cri-dockerd, is an option when using Docker Engine as the runtime.

---

## The Minimum Unit of Kubernetes: The Importance of "Pods"

In Kubernetes, you do not deploy containers directly. Instead, the concept of a **Pod** is used. A Pod is the smallest deployment unit in Kubernetes.

Why introduce the concept of a Pod without dealing with containers directly?
It is "to run multiple tightly coupled processes in the same environment."

One or more containers can be included within a single Pod. The group of containers within the same Pod share the following:
- **Network Namespace**: The same IP address and port space (can communicate with each other via localhost).
- **Storage Volumes**: Containers in a Pod can share data when the Pod spec defines a Volume and mounts it into each container that needs it. Volumes are not automatically mounted into every container.

### Sidecar Pattern

The greatest benefit brought by the concept of the Pod is the realization of container design patterns such as the **Sidecar Pattern**.
Without making any changes to the main application container, a "sidecar container" that performs auxiliary roles (log forwarding, traffic encryption and proxying, data synchronization, etc.) can be attached within the same Pod.

In a sidecar-based service mesh mode, a proxy such as Envoy can be added to Pods to provide traffic management or mutual TLS without changing application code. Sidecars are not required by every service mesh; sidecarless designs also exist.

---

## Official documentation

- [Kubernetes architecture](https://kubernetes.io/docs/concepts/architecture/)
- [Controllers](https://kubernetes.io/docs/concepts/architecture/controller/)
- [Pods](https://kubernetes.io/docs/concepts/workloads/pods/)
- [Container runtimes](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [Secret good practices](https://kubernetes.io/docs/concepts/security/secrets-good-practices/)
- [Services and proxies](https://kubernetes.io/docs/reference/networking/virtual-ips/)
- [Borg and Kubernetes](https://kubernetes.io/blog/2015/04/borg-predecessor-to-kubernetes/)

## Conclusion: Infrastructure Abstraction and Ecosystem


Kubernetes is a platform for declaratively managing containerized workloads. Its common API can help workloads move across environments, but it does not erase differences in storage, networking, identity, or operations. Portability depends on provider-specific features and system design.
Tools such as Helm, Argo CD or Flux, and Prometheus form part of a broad ecosystem. Kubernetes also brings learning and operational costs, so evaluate it against the scale and needs of the workload.
