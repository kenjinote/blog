---
title: "O Campeão da Orquestração de Contêineres: Arquitetura do Kubernetes (K8s)"
description: "Por que o Docker sozinho não era suficiente? Exploramos em profundidade a filosofia de design do Kubernetes originada do Borg do Google, a estrutura do Control Plane e Worker Node, e a importância dos Pods."
date: 2026-09-27T19:06:00+09:00
slug: container-orchestration-kubernetes-k8s
categories: ["software-development", "cloud"]
tags: ["tech", "kubernetes", "docker", "cloud-native", "infrastructure"]
image: eyecatch.jpg
---

## Introdução: Por que apenas "contêineres" não são suficientes?

Os contêineres empacotam um aplicativo e suas dependências em uma imagem, o que pode facilitar a reprodução do ambiente de execução. Eles não eliminam diferenças como o kernel do host ou serviços externos, nem garantem comportamento idêntico entre desenvolvimento e produção.

No entanto, à medida que os sistemas crescem e arquiteturas de microsserviços são adotadas, surge a necessidade de operar e gerenciar centenas ou até milhares de contêineres. É aqui que enfrentamos os seguintes desafios no gerenciamento de clusters:

- **Agendamento (Scheduling)**: Em qual host (servidor) cada contêiner deve ser colocado? Como monitorar a disponibilidade de recursos (CPU, memória)?
- **Auto-recuperação (Self-healing)**: Quando um contêiner ou host falha, os contêineres podem ser reiniciados automaticamente em outro host?
- **Escalonamento (Scaling)**: É possível aumentar ou diminuir instantaneamente o número de contêineres em resposta às flutuações de tráfego?
- **Descoberta de Serviço e Balanceamento de Carga (Service Discovery e Load Balancing)**: Como distribuir o tráfego adequadamente para um grupo de contêineres cujos endereços IP mudam dinamicamente?
- **Gerenciamento de Segredos e Configurações**: Como passar informações confidenciais, como senhas e chaves de API, além de arquivos de configuração específicos do ambiente, de forma segura e flexível para os contêineres?

É difícil atender a esses requisitos avançados em vários hosts apenas com o Docker (ou `docker-compose` em um único host). Foi aí que surgiu o conceito de "orquestração de contêineres", sendo o **Kubernetes (K8s)** o seu padrão de fato.

---

## A Origem do Kubernetes: O Sistema Interno do Google, "Borg"

Kubernetes foi influenciado pela experiência com o Borg, o gerenciador de clusters interno do Google, e lançado como projeto de código aberto em 2014. Não é o Borg tornado público nem uma simples reimplementação. A cifra frequentemente repetida de “bilhões de contêineres por semana” foi omitida porque o escopo e o método de contagem não são claros.

A experiência operacional com Borg e Omega faz parte do contexto que levou ao Kubernetes. No Kubernetes, os usuários declaram o estado desejado por meio de objetos da API, e os controladores ajustam continuamente o estado observado para aproximá-lo desse objetivo.

### A Filosofia de Design da API Declarativa (Desired State)

O gerenciamento tradicional de infraestrutura (como scripts shell) era uma abordagem **Imperativa**, que dizia: "Faça A, depois faça B, depois faça C". Em contraste, o Kubernetes adota uma abordagem **Declarativa**.

Os administradores definem "qual estado eles desejam no final (Desired State = Estado Desejado)" como um arquivo de manifesto no formato YAML e o enviam ao Kubernetes. Por exemplo, eles simplesmente declaram: "Quero que 3 contêineres deste servidor web estejam sempre em execução".

Internamente, o Kubernetes monitora continuamente o estado atual (Current State) e, se ele diferir do estado desejado (Desired State), ele age de forma autônoma para reconciliá-los. Esse é o "Loop de Reconciliação". Se um contêiner parar devido a uma falha no nó, o Kubernetes tomará automaticamente a decisão: "Atualmente existem 2, mas o desejado são 3. Portanto, iniciarei um novo".

---

## A Visão Geral da Arquitetura do Kubernetes

O Kubernetes é composto principalmente por duas grandes partes: o **Control Plane** e o **Worker Node**.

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

### Control Plane: O Cérebro do Cluster

O Control Plane reúne componentes que expõem e armazenam o estado da API do cluster e coordenam workloads por meio de loops de controle. Um cluster pequeno ou de aprendizado pode ter um único nó de Control Plane; uma configuração de alta disponibilidade pode distribuir esses componentes por vários nós.

#### 1. kube-apiserver
Esse componente disponibiliza a API do Kubernetes. kubectl e os componentes do cluster usam solicitações à API para ler e alterar objetos. O API Server autentica, autoriza e valida as solicitações e persiste os dados da API no etcd.

#### 2. etcd
Um armazenamento chave-valor consistente e altamente disponível para dados persistentes da API Kubernetes. Por padrão, dados de Secret não são criptografados no etcd; habilite a criptografia em repouso, aplique RBAC com privilégio mínimo e proteja os backups do etcd.

#### 3. kube-scheduler
kube-scheduler observa os Pods que ainda não têm um nó atribuído. Ele filtra os nós com base nos recursos solicitados e nas restrições de posicionamento, avalia os candidatos viáveis e escolhe um. Não garante um nó “ótimo” em sentido matemático.

#### 4. kube-controller-manager
kube-controller-manager executa vários controladores. Entre eles estão Node Controller, ReplicaSet Controller e EndpointSlice Controller, que mantém atualizados os dados de endpoints de Services e Pods. Os controladores usam o API Server para aproximar o estado observado do estado desejado.

### Worker Node: O Ambiente de Execução da Carga de Trabalho

Os Worker Nodes são os servidores onde os contêineres da aplicação (Pods) são executados.

#### 1. kubelet
Agente em cada nó, ele concilia as especificações dos Pods com os contêineres que realmente estão em execução. Usa CRI para se comunicar com o runtime e informa o estado do nó e dos Pods ao API Server. Também executa probes: uma falha de liveness pode reiniciar um contêiner; uma falha de readiness o remove do tráfego do Service.

#### 2. kube-proxy
kube-proxy gerencia regras em cada nó para encaminhar o tráfego dos IPs virtuais de Services aos endpoints apropriados; pode usar iptables ou nftables. Não é obrigatório em todos os clusters: uma implementação de rede equivalente pode substituí-lo. O modo IPVS foi descontinuado no Kubernetes 1.35.

#### 3. Container Runtime
O kubelet usa a Container Runtime Interface (CRI) para se comunicar com runtimes como containerd ou CRI-O e executar os contêineres dos Pods. O dockershim integrado ao Kubernetes foi removido na v1.24. Para usar Docker Engine como runtime, uma opção é o adaptador compatível com CRI cri-dockerd.

---

## A Unidade Mínima do Kubernetes: A Importância do "Pod"

No Kubernetes, os contêineres não são implantados diretamente. Em vez disso, é utilizado o conceito de **Pod**. O Pod é a menor unidade de implantação no Kubernetes.

Por que não lidar diretamente com contêineres e introduzir o conceito de Pod?
Isso acontece "para executar vários processos fortemente acoplados no mesmo ambiente".

Dentro de um Pod, é possível incluir um ou mais contêineres. O grupo de contêineres no mesmo Pod compartilha o seguinte:
- **Network Namespace**: O mesmo endereço IP e espaço de portas (podem se comunicar via `localhost`).
- **Volumes de armazenamento (Storage Volumes)**: contêineres de um Pod podem compartilhar dados se um Volume for definido na especificação do Pod e montado em cada contêiner que precise dele. Os volumes não são montados automaticamente em todos os contêineres.

### Padrão Sidecar (Sidecar Pattern)

O maior benefício trazido pelo conceito de Pod é a realização de padrões de design de contêineres, como o **Padrão Sidecar**.
Um "contêiner sidecar", que desempenha uma função auxiliar (como encaminhamento de logs, criptografia ou proxy de tráfego, sincronização de dados, etc.), pode ser adicionado no mesmo Pod sem fazer alterações no contêiner da aplicação principal.

No modo sidecar de um service mesh, um proxy como o Envoy pode ser adicionado aos Pods para gerenciar o tráfego ou fornecer TLS mútuo sem alterar o código da aplicação. Sidecars não são necessários em todos os service meshes; também existem arquiteturas sem sidecar.

---

## Documentação oficial

- [Arquitetura do Kubernetes](https://kubernetes.io/docs/concepts/architecture/)
- [Controladores](https://kubernetes.io/docs/concepts/architecture/controller/)
- [Pods](https://kubernetes.io/docs/concepts/workloads/pods/)
- [Runtimes de contêiner](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [Boas práticas para Secrets](https://kubernetes.io/docs/concepts/security/secrets-good-practices/)
- [Services e proxies](https://kubernetes.io/docs/reference/networking/virtual-ips/)
- [Borg e Kubernetes](https://kubernetes.io/blog/2015/04/borg-predecessor-to-kubernetes/)

## Conclusão: Abstração de Infraestrutura e Ecossistema


Kubernetes é uma plataforma para gerenciar workloads em contêineres de forma declarativa. Sua API comum pode facilitar a movimentação entre ambientes, mas não elimina diferenças de armazenamento, rede, identidade ou operação. A portabilidade também depende de recursos específicos do provedor e do desenho do sistema.
Ferramentas como Helm, Argo CD ou Flux e Prometheus formam um ecossistema amplo. Kubernetes também traz custos de aprendizado e operação; avalie se ele atende à escala e às necessidades do workload.
