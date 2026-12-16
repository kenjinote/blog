---
title: "コンテナオーケストレーションの覇者：Kubernetes（K8s）のアーキテクチャ"
description: "なぜDocker単体では不十分だったのか。GoogleのBorgを起源とするKubernetesの設計思想、Control PlaneとWorker Nodeの構造、そしてPodの重要性まで深く解説します。"
date: 2026-09-27T19:06:00+09:00
slug: container-orchestration-kubernetes-k8s
categories: ["software-development", "cloud"]
tags: ["tech", "kubernetes", "docker", "cloud-native", "infrastructure"]
image: eyecatch.jpg
---

## はじめに：なぜ「コンテナ」だけでは不十分なのか？

コンテナはアプリケーションと依存関係をイメージにまとめ、環境間で実行条件を揃えやすくします。ただし、OSカーネルや外部サービスなどの差をなくすものではなく、開発環境と本番環境での同一動作を保証するものでもありません。

しかし、システムが成長し、マイクロサービスアーキテクチャが採用されるようになると、数百、数千のコンテナを運用・管理する必要が出てきます。ここで直面するのが、以下のようなクラスタ管理の課題です。

- **スケジューリング**: どのホスト（サーバー）にどのコンテナを配置すべきか？リソース（CPU、メモリ）の空き状況をどう把握するのか？
- **自己修復（Self-healing）**: コンテナやホストがダウンした際、自動的に別のホストでコンテナを再起動できるか？
- **スケーリング**: トラフィックの増減に応じて、瞬時にコンテナの数を増減させることができるか？
- **サービスディスカバリとロードバランシング**: 動的にIPアドレスが変わるコンテナ群に対し、どうやってトラフィックを適切に分散させるのか？
- **シークレットと構成管理**: パスワードやAPIキーなどの機密情報、環境ごとの設定ファイルを安全かつ柔軟にコンテナに渡すには？

Docker単体（あるいは単一ホスト上のdocker-compose）では、これら複数ホストにまたがる高度な要件を満たすことは困難です。そこで登場したのが、「コンテナオーケストレーション」という概念であり、そのデファクトスタンダードとなったのが **Kubernetes（K8s）** です。

---

## Kubernetesの起源：Googleの内部システム「Borg」

KubernetesはGoogleの社内クラスタ管理システムBorgで得た知見に影響を受けて、2014年に公開されたオープンソースのプロジェクトです。Borgをそのまま公開したものでも、単純な再実装でもありません。Googleによる「週に数十億コンテナを起動」という数字は対象や数え方が明確でないため、ここでは記載しません。

BorgやOmegaの運用経験はKubernetesの開発背景の一つです。Kubernetesでは、利用者が望む状態をAPIオブジェクトとして宣言し、コントローラーが現在の状態との差を継続的に調整します。

### 宣言的API（Desired State）の設計思想

従来のインフラ管理（シェルスクリプトなど）は、「Aをして、次にBをして、Cをして」という**命令的（Imperative）**なアプローチでした。一方、Kubernetesは**宣言的（Declarative）**なアプローチを採用しています。

管理者は、「最終的にどのような状態になっていてほしいか（Desired State = 望ましい状態）」をYAML形式のマニフェストファイルとして定義し、Kubernetesに提出します。例えば、「このWebサーバーのコンテナを常に3つ稼働させておいてほしい」と宣言するだけです。

Kubernetesの内部では、現在の状態（Current State）を監視し続け、それが望ましい状態（Desired State）と異なる場合、自律的に両者を一致させるためのアクションを起こします。これが「調整ループ」です。仮にノード障害で1つのコンテナが停止しても、Kubernetesが「現在は2つ、望ましいのは3つ。だから新しく1つ起動する」という判断を自動的に下します。

---

## Kubernetesアーキテクチャの全体像

Kubernetesは大きく分けて **Control Plane（コントロールプレーン）** と **Worker Node（ワーカーノード）** の2つの主要部分から構成されます。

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

### Control Plane：クラスタの頭脳

Control Planeは、クラスタのAPI状態を保持し、制御ループを通じてワークロードの状態を調整するコンポーネント群です。学習用や小規模な構成では単一の制御ノードを使う場合があり、高可用性構成では複数ノードに分散できます。

#### 1. kube-apiserver
Kubernetes APIを公開するコンポーネントです。kubectlや各コンポーネントはこのAPIを通じてクラスタのオブジェクトを読み書きします。API Serverは認証・認可・リクエスト検証を行い、永続データをetcdに保存します。

#### 2. etcd
Kubernetes APIの永続データを保存する、一貫性と高可用性を備えたキーバリューストアです。Secretのデータは既定ではetcd内で暗号化されないため、保存時暗号化を有効にし、RBACでアクセスを最小限にするなどの対策が必要です。etcdのバックアップも保護してください。

#### 3. kube-scheduler
kube-schedulerは、まだノードが割り当てられていないPodを監視します。リソース要求や制約を使って配置可能なノードを絞り込み、優先度を評価して候補を選びます。常に数学的な意味で「最適」なノードを保証するわけではありません。

#### 4. kube-controller-manager
kube-controller-managerは複数のコントローラーを実行します。例としてNode Controller、ReplicaSet Controller、ServiceとPodの対応を管理するEndpointSlice Controllerがあります。コントローラーはAPI Serverを介して現在の状態を望ましい状態へ近づけます。

### Worker Node：ワークロードの実行環境

Worker Nodeは、実際にアプリケーションのコンテナ（Pod）が稼働するサーバーです。

#### 1. kubelet
各ノードでPodの仕様と実際のコンテナ状態を調整するエージェントです。CRI経由でランタイムを操作し、ノードとPodの状態をAPI Serverへ報告します。Probeも実行し、Livenessの失敗は再起動、Readinessの失敗はServiceの転送先からの除外につながります。

#### 2. kube-proxy
kube-proxyは各ノードでServiceの仮想IPへの通信を適切なエンドポイントへ転送するルールを管理します。iptables、nftablesなどを利用できます。全クラスタで必須ではなく、同等の機能を提供するネットワーク実装が置き換える場合があります。IPVSモードはKubernetes 1.35で非推奨になりました。

#### 3. Container Runtime
kubeletはCRI（Container Runtime Interface）を介してcontainerdやCRI-Oなどのランタイムと通信し、Podのコンテナを実行します。Kubernetes組み込みのdockershimは1.24で削除されました。Docker Engineをランタイムに使う構成では、CRI互換アダプターのcri-dockerdが選択肢になります。

---

## Kubernetesの最小単位：「Pod」の重要性

Kubernetesでは、コンテナを直接デプロイすることはありません。代わりに **Pod（ポッド）** という概念を使用します。PodはKubernetesにおける最小のデプロイメント単位です。

なぜコンテナを直接扱わずにPodという概念を導入したのでしょうか？
それは、「強く結びついた複数のプロセスを同一環境で動かすため」です。

一つのPod内には、一つ以上のコンテナを含めることができます。同一Pod内のコンテナ群は、以下のものを共有します：
- **Network Namespace**: 同じIPアドレスとポート空間（localhostで相互通信可能）
- **Storage Volumes**: Pod内のコンテナは、Pod仕様で定義されたVolumeを各自にマウントすればデータを共有できます。Volumeが自動的に全コンテナへマウントされるわけではありません。

### サイドカーパターン（Sidecar Pattern）

Podの概念がもたらした最大の恩恵が、**サイドカーパターン**などのコンテナデザインパターンの実現です。
メインのアプリケーションコンテナに変更を加えることなく、補助的な役割（ログの転送、トラフィックの暗号化やプロキシ、データの同期など）を行う「サイドカーコンテナ」を同じPod内に添えることができます。

Service Meshのサイドカーモードでは、EnvoyなどのプロキシをPodに追加し、アプリケーションコードを変更せずに通信制御や相互TLSを実現できます。これはすべてのService Meshで必須の方式ではなく、サイドカーを使わない構成もあります。

---

## 公式ドキュメント

- [Kubernetes アーキテクチャ](https://kubernetes.io/docs/concepts/architecture/)
- [コントローラー](https://kubernetes.io/docs/concepts/architecture/controller/)
- [Pod](https://kubernetes.io/docs/concepts/workloads/pods/)
- [コンテナランタイム](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [Secret のセキュリティ](https://kubernetes.io/docs/concepts/security/secrets-good-practices/)
- [Service とプロキシ](https://kubernetes.io/docs/reference/networking/virtual-ips/)
- [Borg と Kubernetes の関係](https://kubernetes.io/blog/2015/04/borg-predecessor-to-kubernetes/)

## まとめ：インフラの抽象化とエコシステム


Kubernetesはコンテナ化されたワークロードを宣言的に管理するプラットフォームです。共通APIにより異なる環境間の移行を助けますが、ストレージ、ネットワーク、ID管理などの差異がなくなるわけではありません。実際の可搬性はクラウド固有機能や運用設計にも左右されます。
Helm、Argo CDやFlux、Prometheusなど周辺ツールも発展しています。柔軟性と引き換えに学習・運用コストがあるため、規模と要件に合うかを検討して導入します。
