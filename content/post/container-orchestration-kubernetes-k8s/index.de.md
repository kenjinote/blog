---
title: "Der Meister der Container-Orchestrierung: Kubernetes (K8s) Architektur"
description: "Warum Docker allein nicht ausreichte. Eine tiefe Erklärung der Designphilosophie von Kubernetes, die auf Googles Borg basiert, der Struktur von Control Plane und Worker Node sowie der Bedeutung von Pods."
date: 2026-09-27T19:06:00+09:00
slug: container-orchestration-kubernetes-k8s
categories: ["software-development", "cloud"]
tags: ["tech", "kubernetes", "docker", "cloud-native", "infrastructure"]
image: eyecatch.jpg
---

## Einführung: Warum sind 'Container' allein nicht genug?

Container verpacken eine Anwendung und ihre Abhängigkeiten in einem Image und können dadurch reproduzierbare Laufzeitumgebungen erleichtern. Unterschiede wie Host-Kernel oder externe Dienste werden dadurch nicht beseitigt; identisches Verhalten in Entwicklung und Produktion ist nicht garantiert.

Wenn jedoch ein System wächst und eine Microservices-Architektur übernommen wird, wird es notwendig, Hunderte oder Tausende von Containern zu betreiben und zu verwalten. Hierbei stößt man auf folgende Herausforderungen bei der Cluster-Verwaltung:

- **Scheduling (Planung)**: Auf welchem Host (Server) soll welcher Container platziert werden? Wie behält man den Überblick über die Verfügbarkeit von Ressourcen (CPU, Speicher)?
- **Self-healing (Selbstheilung)**: Wenn ein Container oder Host ausfällt, kann der Container automatisch auf einem anderen Host neu gestartet werden?
- **Scaling (Skalierung)**: Kann die Anzahl der Container je nach Verkehrszunahme oder -abnahme sofort erhöht oder verringert werden?
- **Service Discovery und Load Balancing**: Wie wird der Datenverkehr bei einer Gruppe von Containern mit sich dynamisch ändernden IP-Adressen angemessen verteilt?
- **Secrets- und Konfigurationsmanagement**: Wie können vertrauliche Informationen wie Passwörter und API-Schlüssel sowie umgebungsspezifische Konfigurationsdateien sicher und flexibel an Container übergeben werden?

Mit Docker allein (oder docker-compose auf einem einzelnen Host) ist es schwierig, diese fortschrittlichen Anforderungen über mehrere Hosts hinweg zu erfüllen. Hier kam das Konzept der 'Container-Orchestrierung' ins Spiel, und ihr De-facto-Standard wurde **Kubernetes (K8s)**.

---

## Die Ursprünge von Kubernetes: Googles internes System 'Borg'

Kubernetes wurde durch Erfahrungen mit Borg, Googles internem Cluster-Manager, beeinflusst und 2014 als Open-Source-Projekt veröffentlicht. Es ist weder eine Veröffentlichung von Borg noch eine einfache Neuimplementierung. Die oft wiederholte Zahl von „Milliarden Containern pro Woche“ hat keinen klaren Umfang oder Zählmaßstab und wird deshalb hier weggelassen.

Die Betriebserfahrung mit Borg und Omega gehört zum Hintergrund von Kubernetes. In Kubernetes deklarieren Nutzer den gewünschten Zustand über API-Objekte; Controller gleichen den beobachteten Zustand fortlaufend daran an.

### Designphilosophie der deklarativen API (Desired State)

Die traditionelle Infrastrukturverwaltung (wie Shell-Skripte) war ein **imperativer** Ansatz: 'Mache A, dann mache B, dann C'. Kubernetes hingegen verfolgt einen **deklarativen** Ansatz.

Der Administrator definiert, 'wie der endgültige Zustand sein soll (Desired State = gewünschter Zustand)', als Manifestdatei im YAML-Format und übermittelt sie an Kubernetes. Zum Beispiel erklärt man einfach: 'Ich möchte, dass immer drei Container dieses Webservers laufen.'

Intern überwacht Kubernetes kontinuierlich den aktuellen Zustand (Current State). Wenn dieser vom gewünschten Zustand (Desired State) abweicht, ergreift es autonom Maßnahmen, um beide in Einklang zu bringen. Dies ist die 'Abstimmungsschleife'. Selbst wenn ein Container aufgrund eines Node-Ausfalls stoppt, entscheidet Kubernetes automatisch: 'Derzeit sind es zwei, gewünscht sind drei. Also starte ich einen neuen.'

---

## Das Gesamtbild der Kubernetes-Architektur

Kubernetes besteht hauptsächlich aus zwei Hauptkomponenten: der **Control Plane** und dem **Worker Node**.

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

### Control Plane: Das Gehirn des Clusters

Die Control Plane umfasst Komponenten, die den API-Zustand des Clusters bereitstellen und speichern sowie Workloads über Regelkreise koordinieren. Lern- und kleine Cluster können einen einzelnen Control-Plane-Node verwenden; für hohe Verfügbarkeit lassen sich die Komponenten auf mehrere Nodes verteilen.

#### 1. kube-apiserver
Diese Komponente stellt die Kubernetes-API bereit. kubectl und Cluster-Komponenten verwenden API-Anfragen, um Clusterobjekte zu lesen und zu ändern. Der API-Server übernimmt Authentifizierung, Autorisierung und Anfragenprüfung und speichert API-Daten dauerhaft in etcd.

#### 2. etcd
Ein konsistenter, hochverfügbarer Key-Value-Store für persistente Kubernetes-API-Daten. Secret-Daten sind in etcd standardmäßig nicht verschlüsselt. Aktivieren Sie daher die Verschlüsselung ruhender Daten, verwenden Sie RBAC nach dem Minimalprinzip und schützen Sie etcd-Backups.

#### 3. kube-scheduler
Der kube-scheduler beobachtet Pods ohne zugewiesenen Node. Anhand von Ressourcenanforderungen und Platzierungsvorgaben filtert er Nodes, bewertet geeignete Kandidaten und wählt einen aus. Er garantiert keinen mathematisch „optimalen“ Node.

#### 4. kube-controller-manager
Der kube-controller-manager führt mehrere Controller aus. Dazu gehören etwa der Node Controller, der ReplicaSet Controller und der EndpointSlice Controller, der die Endpunktdaten von Services und Pods aktuell hält. Controller nutzen den API-Server, um den beobachteten Zustand dem gewünschten Zustand anzunähern.

### Worker Node: Die Ausführungsumgebung der Workloads

Der Worker Node ist der Server, auf dem die Anwendungscontainer (Pods) tatsächlich laufen.

#### 1. kubelet
Ein Agent auf jedem Node, der Pod-Spezifikationen mit den tatsächlich laufenden Containern abgleicht. Er nutzt CRI für die Laufzeitumgebung und meldet Node- und Pod-Status an den API-Server. Er führt auch Probes aus: Eine fehlgeschlagene Liveness-Probe kann einen Container neu starten; eine fehlgeschlagene Readiness-Probe nimmt ihn aus dem Service-Verkehr.

#### 2. kube-proxy
kube-proxy verwaltet auf jedem Node Regeln, die Datenverkehr an virtuelle Service-IP-Adressen zu den passenden Endpunkten leiten; dafür kann es iptables oder nftables verwenden. Es ist nicht in jedem Cluster erforderlich: Eine Netzwerklösung mit gleichwertiger Funktion kann es ersetzen. Der IPVS-Modus wurde in Kubernetes 1.35 als veraltet eingestuft.

#### 3. Container Runtime
Der kubelet kommuniziert über die Container Runtime Interface (CRI) mit einer Laufzeitumgebung wie containerd oder CRI-O und führt damit Pod-Container aus. Das integrierte dockershim wurde mit Kubernetes v1.24 entfernt. Für Docker Engine als Laufzeitumgebung ist der CRI-kompatible Adapter cri-dockerd eine Option.

---

## Die kleinste Kubernetes-Einheit: Die Bedeutung des 'Pod'

In Kubernetes werden Container nie direkt bereitgestellt. Stattdessen wird das Konzept eines **Pod** verwendet. Ein Pod ist die kleinste Bereitstellungseinheit in Kubernetes.

Warum wurde das Konzept eines Pods eingeführt, anstatt Container direkt zu verwalten?
Der Grund ist: 'Um mehrere eng miteinander verbundene Prozesse in derselben Umgebung auszuführen.'

Ein Pod kann einen oder mehrere Container enthalten. Container innerhalb desselben Pods teilen sich Folgendes:
- **Network Namespace**: Gleiche IP-Adresse und Portraum (gegenseitige Kommunikation über localhost möglich)
- **Storage Volumes**: Container in einem Pod können Daten gemeinsam nutzen, wenn ein Volume in der Pod-Spezifikation definiert und in jeden benötigten Container eingebunden wird. Volumes werden nicht automatisch in jeden Container eingebunden.

### Das Sidecar-Muster (Sidecar Pattern)

Der größte Vorteil, den das Pod-Konzept mit sich brachte, ist die Realisierung von Container-Entwurfsmustern wie dem **Sidecar-Muster**.
Ein 'Sidecar-Container', der eine unterstützende Rolle spielt (z.B. Protokollweiterleitung, Verschlüsselung und Proxying von Datenverkehr, Datensynchronisation), kann im selben Pod platziert werden, ohne den Hauptanwendungscontainer zu verändern.

Im Sidecar-Modus eines Service Mesh kann ein Proxy wie Envoy zu Pods hinzugefügt werden, um den Verkehr zu steuern oder gegenseitiges TLS bereitzustellen, ohne den Anwendungscode zu ändern. Sidecars sind nicht für jedes Service Mesh erforderlich; es gibt auch Sidecar-freie Ansätze.

---

## Offizielle Dokumentation

- [Kubernetes-Architektur](https://kubernetes.io/docs/concepts/architecture/)
- [Controller](https://kubernetes.io/docs/concepts/architecture/controller/)
- [Pods](https://kubernetes.io/docs/concepts/workloads/pods/)
- [Container-Laufzeitumgebungen](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [Best Practices für Secrets](https://kubernetes.io/docs/concepts/security/secrets-good-practices/)
- [Services und Proxys](https://kubernetes.io/docs/reference/networking/virtual-ips/)
- [Borg und Kubernetes](https://kubernetes.io/blog/2015/04/borg-predecessor-to-kubernetes/)

## Fazit: Abstraktion der Infrastruktur und das Ökosystem


Kubernetes ist eine Plattform zur deklarativen Verwaltung containerisierter Workloads. Eine gemeinsame API kann den Wechsel zwischen Umgebungen erleichtern, beseitigt aber keine Unterschiede bei Speicher, Netzwerk, Identität oder Betrieb. Die Portabilität hängt auch von anbieterspezifischen Funktionen und dem Systemdesign ab.
Werkzeuge wie Helm, Argo CD oder Flux und Prometheus bilden ein umfangreiches Ökosystem. Kubernetes verursacht zugleich Lern- und Betriebskosten und sollte zu Umfang und Anforderungen der Workloads passen.
