---
title: "イベント駆動アーキテクチャとメッセージキュー（Kafka, RabbitMQ）"
description: "非同期通信によってシステム間の結合度を下げるイベント駆動型設計と、メッセージブローカーの役割。"
slug: "event-driven-architecture-message-queue-kafka-rabbitmq"
date: "2026-09-22T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
    - "architecture"
    - "backend"
tags:
    - "event-driven"
    - "message-queue"
    - "kafka"
    - "rabbitmq"
    - "async"
---

# 1. はじめに：なぜ今、イベント駆動アーキテクチャなのか？

近年、システム開発の現場では、巨大で複雑なモノリス（一枚岩）システムから、独立した小さなサービスの集合体である「マイクロサービスアーキテクチャ」への移行が進んでいます。マイクロサービス化によって各開発チームは独立してデプロイでき、スケールアウトも容易になるなど多くのメリットを享受できます。

しかし、サービスを分割すると新たに「サービス間通信」という複雑な問題に直面します。REST APIやgRPCのような「同期通信（Synchronous Communication）」は直感的で実装しやすい反面、呼び出し先の応答を待つ必要があるため、一時的なスパイクによる遅延や障害がシステム全体に波及する「カスケード障害」を引き起こすリスクがあります。

この課題への対応策の一つが「**イベント駆動アーキテクチャ（Event-Driven Architecture: EDA）**」です。コンポーネント間でイベントを非同期にやり取りすると、直接呼び出しへの依存を減らせます。ただし、障害の伝播や待ち時間をなくすわけではなく、再試行、重複処理、遅延、監視といった設計も必要です。

本記事では、イベント駆動アーキテクチャの基本概念から、それを支えるメッセージブローカーの代表格である「**RabbitMQ**」と「**Apache Kafka**」の詳細なアーキテクチャ、比較、そして実運用で直面する高度な設計パターン（Saga、Outboxなど）までを徹底的に解説します。

# 2. イベント駆動アーキテクチャ（EDA）の基礎

イベント駆動アーキテクチャの中心にあるのは「イベント」という概念です。イベントとは、「システム内で過去に発生した意味のある事実」を指します。（例：「ユーザーが登録された」「注文が確定した」「在庫が減少した」など）

## 2.1 パブリッシュ・サブスクライブ（Pub/Sub）モデル
イベント駆動アーキテクチャの最も一般的な実装形態が、**Pub/Subモデル**です。
- **パブリッシャー（Publisher / Producer）**: イベントを生成し、メッセージブローカーに送信（パブリッシュ）します。
- **サブスクライバー（Subscriber / Consumer）**: ブローカーから特定のイベントを受信（サブスクライブ）して処理を行います。

このモデルの利点は、<strong>送信者が受信者を直接呼び出さずに済む</strong>ことです。パブリッシャーはブローカーなどの配信先へイベントを送りますが、配信先の設定や受信者の登録は依然として必要です。サブスクライバー停止中にイベントを保持できるか、復旧後に再処理できるかは、ブローカーの種類と保持・確認応答などの設定によります。

## 2.2 メッセージキューとメッセージブローカーの役割
これらの中継を担うのがメッセージブローカー（またはメッセージキュー）です。これにより以下のメリットが得られます。
1. **非同期化（Asynchronous Processing）**: 重い処理をバックグラウンドへ移し、受付と処理完了を分けられます。ユーザーへの応答時間を短くできる場合がありますが、結果の確定は後になることがあります。
2. **疎結合（Decoupling）**: サービス同士の依存関係が断ち切られ、それぞれを独立して開発・デプロイ・スケール可能になります。
3. **トラフィックの平準化（バッファリング）**: 突然のアクセス集中時に、保持容量や流量制御の範囲でキューがメッセージを一時保存し、後続のワーカーが処理できる場合があります。容量超過や下流障害への対策は別途必要です。

## 2.3 イベントソーシング

関連する設計パターンに**イベントソーシング（Event Sourcing）**があります。通常のCRUDでは主に現在の状態を保存しますが、イベントソーシングでは状態変更を表すイベントの列を保存し、その再生によって状態を再構築します。監査や過去状態の確認に役立つ一方、イベントのスキーマ変更、再生コスト、保持ポリシーなどの設計が必要です。読み取りモデルと書き込みモデルを分けるCQRSと組み合わせることはありますが、両者は別のパターンで、常に併用する必要はありません。

# 3. RabbitMQ：伝統的で柔軟なメッセージブローカー

**RabbitMQ**は、AMQP (Advanced Message Queuing Protocol) などに対応したオープンソースのメッセージブローカーです。ExchangeやQueueを使ったルーティング、確認応答などを提供します。再配信や永続性などの挙動は、キュー種別、メッセージ設定、確認応答、障害条件などに左右されます。

## 3.1 RabbitMQのコアコンポーネント
- **Producer**: メッセージを送信するアプリケーション。
- **Exchange**: Producerからメッセージを受け取り、ルール（バインディング）に従って適切なQueueにルーティングする「郵便局」のような役割。
- **Queue**: メッセージが格納されるバッファ（キュー）。
- **Consumer**: Queueからメッセージを取り出して処理するアプリケーション。

## 3.2 柔軟なルーティング機構（Exchange Types）
RabbitMQの最大の強みは、Exchangeによる非常に柔軟なメッセージのルーティング機能です。
- **Direct Exchange**: メッセージの「ルーティングキー」とQueueの「バインディングキー」が完全一致した場合にメッセージを送ります。
- **Topic Exchange**: ワイルドカード（`*`や`#`）を用いて、パターンマッチングによる柔軟なルーティングを行います。（例: `user.created.*`）
- **Fanout Exchange**: バインドされているすべてのQueueに、無条件でメッセージをブロードキャスト（一斉送信）します。

## 3.3 メッセージの状態管理とACK
手動ACKを使う場合、Consumerは処理後に「処理完了（ACK: Acknowledgement）」をブローカーへ送信し、ACK後にメッセージは削除対象になります。ACK前に接続が切れたメッセージは再配信されることがあります。そのため同じ処理が複数回実行される可能性があり、Publisher Confirmsや耐久性のあるQueueなども含めた構成が必要です。

**適したユースケース**:
- 重い処理をバックグラウンドワーカーに任せるタスクキュー（例：画像のサムネイル生成、PDFレポート作成）。
- 複雑なルーティング条件が必要なメッセージング。
- 再配信を許容し、冪等性などで重複に対処しながら、メッセージ単位の確認応答やルーティングを利用したいシステム。

# 4. Apache Kafka：分散イベントストリーミングプラットフォーム

**Apache Kafka**は、LinkedInで開発が始まった分散型のイベントストリーミングプラットフォームです。メッセージをTopicのPartitionに追記し、Consumer Groupは各Partitionの読み取り位置（Offset）を管理・コミットします。OffsetはKafkaにも保存できます。これをRabbitMQとの単純な「賢い／愚かな」二分法に還元するのは適切ではありません。

## 4.1 Kafkaのコアコンポーネントとアーキテクチャ
- **Topic**: メッセージを分類するカテゴリ。RabbitMQのQueueに似ていますが、データは消費されてもすぐには消えません。
- **Partition**: Topicを物理的に分割したもの。Partitionを利用することでデータを複数サーバーに分散し、高いスケーラビリティと並列処理を実現します。
- **Offset**: 各Partition内のメッセージにつけられる連番。Consumerは自分がどこまで読み進めたか（オフセット）を記録しながら処理を進めます。
- **Consumer Group**: 複数のConsumerが協力して1つのTopicを処理するためのグループ。1つのPartitionは、同じグループ内の1つのConsumerによってのみ読み取られます。

## 4.2 永続化（Commit Log）とリプレイ性
Kafkaの本質は「分散型の追記専用ログ（Commit Log）」です。送られてきたメッセージは順序を保ったままディスクに永続化されます。RabbitMQのように「読まれたら消える」のではなく、設定された保持期間（Retention Period：例えば7日間など）が経過するまでディスクに残ります。

設定された保持期間またはサイズの範囲内で、過去のデータを読み直す「リプレイ」が可能です。保持期限を過ぎたデータやコンパクションで整理されたデータは、必ずしも残っていません。リプレイ可能な範囲を前提に、再処理や新しいコンシューマーの初期化を設計します。

## 4.3 Kafkaの性能に関わる仕組み

Kafkaは追記型ログの順次I/O、OSのページキャッシュ、Producerのバッチ処理、圧縮などを活用できます。Linux環境では`sendfile`などのゼロコピー最適化が使われる場合もあります。利用できる最適化や実測性能は、OS、設定、メッセージサイズ、レプリケーションなどに左右されます。

## 4.3 Kafkaの性能に関わる仕組みと測定
Kafkaは追記型ログの順次I/O、OSのページキャッシュ、Producerのバッチ処理、圧縮などを活用できます。Linux環境では`sendfile`などのゼロコピー最適化が使われる場合もあります。利用できる最適化や実測性能は、OS、設定、メッセージサイズ、レプリケーションなどに左右されます。達成できるスループットはハードウェア、耐久性要件、負荷パターンにも依存するため、製品名だけから毎秒の件数を断定できません。実際のワークロードで計測してください。

**適したユースケース**:
- 大規模なWebサイトのアクセスログやユーザー行動のトラッキング（ログアグリゲーション）。
- リアルタイムなストリームデータ処理。
- 過去のイベント履歴が重要となるイベントソーシングのイベントストア。

# 5. RabbitMQ vs Kafka の比較まとめ

どちらを選ぶべきかは、システムの要件によって明確に分かれます。

| 比較項目 | RabbitMQ | Apache Kafka |
| :--- | :--- | :--- |
| **アーキテクチャ** | メッセージキュー（スマートブローカー） | イベントストリーミング（ダムブローカー） |
| **データの永続性** | 消費・ACK完了後に削除 | 設定期間中ディスクに保持（リプレイ可能） |
| **ルーティング** | Exchangeを通じた柔軟なルーティング | トピックベースのシンプルなPub/Sub |
| **スループット** | キュー種別、永続性、確認応答、Consumer数などに依存 | バッチ、Partition数、レプリケーション、メッセージサイズなどに依存 |
| **順序** | キュー、Consumer並列度、再配信などに依存 | Partition内で順序を保つ。異なるPartition間の全順序はない |
| **主な得意領域** | タスクキュー、確実な非同期ジョブ、複雑な配付 | ビッグデータパイプライン、ストリーム処理、イベントリプレイ |

メール送信などの個別ジョブをルーティングし、処理結果をACKで管理したい場合は**RabbitMQ**が候補になります。複数のコンシューマーが同じイベント列を独立して読み、保持範囲内で再読込したい場合は**Kafka**が候補になります。どちらが適切かは、順序、保持、再配信、運用、流量などの要件で判断します。

## 5.1 RabbitMQの実装例（Node.js / amqplib）

以下は、耐久性のあるQueueへ永続メッセージを送る基本例です。Publisher Confirmsでブローカーからの確認を待ちます。本番環境では、接続エラーや再試行、戻り値によるバックプレッシャー、Consumer側の冪等性も設計してください。

### Publisher（publisher.js）

```javascript
const amqp = require('amqplib');

async function send() {
    const connection = await amqp.connect('amqp://localhost');
    const channel = await connection.createConfirmChannel();
    const queue = 'task_queue';

    await channel.assertQueue(queue, { durable: true });
    const msg = 'Hello RabbitMQ!';

    channel.sendToQueue(queue, Buffer.from(msg), { persistent: true });
    await channel.waitForConfirms();
    console.log(" [x] Sent '%s'", msg);

    await channel.close();
    await connection.close();
}
send();
```

### Consumer（consumer.js） — RabbitMQ

```javascript
const amqp = require('amqplib');

async function receive() {
    const connection = await amqp.connect('amqp://localhost');
    const channel = await connection.createChannel();
    const queue = 'task_queue';

    await channel.assertQueue(queue, { durable: true });
    channel.prefetch(1);

    console.log(" [*] Waiting for messages in %s.", queue);
    channel.consume(queue, (msg) => {
        if (msg === null) return;
        console.log(" [x] Received '%s'", msg.content.toString());
        setTimeout(() => {
            console.log(" [x] Done");
            channel.ack(msg);
        }, 1000);
    }, { noAck: false });
}
receive();
```

## 5.2 Kafkaの実装例（Node.js / kafkajs）

以下は、KafkaJSでメッセージを送受信する最小例です。Consumerの読み取り位置はConsumer Groupのコミット設定に従います。本番環境ではエラー処理、切断処理、再試行、重複処理も追加してください。

### Producer（producer.js）

```javascript
const { Kafka } = require('kafkajs');

const kafka = new Kafka({
  clientId: 'my-app',
  brokers: ['localhost:9092']
});

const producer = kafka.producer();

async function run() {
  await producer.connect();
  await producer.send({
    topic: 'test-topic',
    messages: [
      { value: 'Hello Kafka!' },
    ],
  });
  console.log("Message sent to Kafka");
  await producer.disconnect();
}
run();
```

### Consumer（consumer.js）

```javascript
const { Kafka } = require('kafkajs');

const kafka = new Kafka({
  clientId: 'my-app',
  brokers: ['localhost:9092']
});

const consumer = kafka.consumer({ groupId: 'test-group' });

async function run() {
  await consumer.connect();
  await consumer.subscribe({ topic: 'test-topic', fromBeginning: true });

  await consumer.run({
    eachMessage: async ({ topic, partition, message }) => {
      console.log({
        partition,
        offset: message.offset,
        value: message.value.toString(),
      });
    },
  });
}
run();
```

# 6. イベント駆動設計の高度なパターンと運用プラクティス

イベント駆動アーキテクチャを本格的に導入すると、[分散システム](/p/cap-theorem-distributed-systems-tradeoff/)ならではの特有の問題（整合性の担保、エラー時の復旧など）に直面します。これらを解決するための重要な設計パターンをいくつか紹介します。

## 6.1 トランザクショナル・アウトボックス（Transactional Outbox）パターン
マイクロサービスでは、自身のデータベースを更新し、同時にKafkaなどにイベントをパブリッシュする要件がよくあります。「DB更新」と「イベント発行」の間にプロセスがクラッシュすると、データ不整合が起きます。
Outboxパターンでは、DB更新と同じトランザクション内で「送信予定のイベント」を専用テーブル（Outboxテーブル）に書き込みます。その後、非同期ワーカーやCDC（Change Data Capture）ツールがブローカーへ転送します。転送時の再試行、Publisher Confirms、重複排除などを適切に実装して初めて、必要な配信保証に近づけます。

## 6.2 冪等性（Idempotency）の確保
障害を含む分散システムで、外部副作用まで含めた「Exactly-Once（厳密に1回だけの効果）」を一律に保証するのは困難です。多くの構成では再配信による重複を許容し、必要な層で少なくとも1回の配信を実現したうえで、冪等性などにより重複の影響を抑えます。
そのため、メッセージを受信するコンシューマー側は、**「同じメッセージを複数回受信しても、システムの状態が初回受信時と同じになる性質（冪等性）」**を持つように設計しなければなりません。処理済みのイベントIDをDBに記録しておき、重複していればスキップするなどの実装が必要です。

## 6.3 サーガ（Saga）パターン
複数のマイクロサービスにまたがる業務フローを調整する手法の一つがSagaです。Sagaでは各サービスがローカルトランザクションをコミットし、次のステップを進めます。失敗時には補償処理を実行することがありますが、これは通常、過去の処理を厳密に巻き戻す操作ではなく、新たな業務操作で影響を補うものです。2PCとSagaには異なる整合性・運用上の特性があり、常にSagaが適切とは限りません。

## 6.4 デッドレターキュー（DLQ: Dead Letter Queue）
形式不正などで繰り返し処理に失敗するメッセージを、再試行回数や遅延を設定したうえでDead Letter Queue（DLQ）へ送る設計があります。DLQの利用可否や転送条件はブローカーと構成によって異なります。DLQへの退避後も、アラート、原因調査、修正後の再処理手順が必要です。

## 6.5 分散トレーシングとオブザーバビリティ
イベントが複数のサービスとブローカーを経由して非同期にバケツリレーされるため、「どこでエラーが起きたのか」「なぜ遅いのか」を特定するのが非常に難しくなります。
イベント生成時に`Trace ID`（相関ID）を伝播させ、各コンポーネントのログやトレースで関連付けます。OpenTelemetryなどの分散トレーシングは、ログ、メトリクス、アラートと組み合わせることで、イベントフローの診断に役立ちます。

# 7. おわりに

イベント駆動アーキテクチャ（EDA）とメッセージブローカーは、現代の[分散システム](/p/cap-theorem-distributed-systems-tradeoff/)で疎結合や回復力を実現するための選択肢です。一方で、非同期エラー処理、重複イベント、トレーシングなど、同期通信とは異なる運用上の複雑さも伴います。

RabbitMQのような堅牢で柔軟なメッセージキューを利用して非同期ジョブを処理するのか、あるいはKafkaのようなストリーミングプラットフォームを利用して企業全体のデータパイプラインを構築するのか。技術の特性を深く理解し、解決したいビジネス上の課題に合わせて適切なツールとアーキテクチャパターンを選択することが、成功するシステム設計への第一歩となります。
