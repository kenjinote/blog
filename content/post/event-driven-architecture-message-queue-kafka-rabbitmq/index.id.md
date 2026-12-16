---
title: "Arsitektur Event-Driven dan Message Queue (Kafka, RabbitMQ)"
description: "Desain event-driven yang mengurangi tingkat ketergantungan antar sistem melalui komunikasi asinkron, dan peran message broker."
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

# 1. Pengantar ke Arsitektur Event-Driven

Sistem perangkat lunak modern memiliki skala dan kompleksitas yang belum pernah ada sebelumnya. Di tengah tren [arsitektur microservices](/id/p/microservices-architecture-bff-api-gateway/), cara merancang komunikasi antar layanan menjadi elemen yang sangat krusial yang menentukan performa, ketersediaan, dan skalabilitas seluruh sistem. Dalam konteks ini, **Arsitektur Event-Driven** (Event-Driven Architecture: EDA) telah mengukuhkan posisinya sebagai paradigma yang kuat untuk menurunkan tingkat ketergantungan antar sistem dan mewujudkan skalabilitas yang tinggi.

# 2. Tantangan Komunikasi Sinkron (REST / gRPC)

Pendekatan paling intuitif untuk komunikasi antar layanan dalam [sistem terdistribusi](/id/p/cap-theorem-distributed-systems-tradeoff/) adalah komunikasi sinkron menggunakan REST API dengan HTTP request/response, atau gRPC sebagai opsi RPC lainnya. Namun, komunikasi sinkron memiliki beberapa tantangan yang mendasar.

## 2.1 Ketergantungan Erat dan Kegagalan Beruntun (Cascade Failure)
Dalam komunikasi sinkron, pemanggil (klien) dan yang dipanggil (server) terikat kuat secara waktu. Klien harus menunggu sampai server memberikan respons, dan jika server mengalami kegagalan atau respons melambat karena beban tinggi, dampaknya akan meluas ke klien. Jika hal ini terjadi secara berantai, ada risiko menyebabkan **kegagalan beruntun** yang membuat seluruh sistem down.

## 2.2 Akumulasi Latensi
Dalam pemrosesan transaksi yang memanggil beberapa layanan secara berurutan, latensi dari setiap pemanggilan akan ditambahkan. Misalnya, dalam pemrosesan pesanan, jika kita memanggil tiga layanan: "Cek Stok", "Proses Pembayaran", dan "Atur Pengiriman" secara sinkron, total waktu respons dari setiap layanan akan menjadi waktu tunggu pengguna.

## 2.3 Keterbatasan Skalabilitas
Jika terjadi lonjakan lalu lintas sementara (burst traffic), komunikasi sinkron sulit untuk meratakan lalu lintas, dan kita perlu segera meningkatkan skala (scale out) sumber daya layanan yang menerima request secara langsung. Jika penulisan ke database menjadi bottleneck, skalabilitas seluruh sistem akan dibatasi.

# 3. Dasar-dasar Arsitektur Event-Driven (EDA)

Untuk mengatasi tantangan-tantangan ini, muncullah **Arsitektur Event-Driven**. Dalam EDA, perubahan status sistem direpresentasikan sebagai "event" (kejadian) dan dipertukarkan secara asinkron antar komponen.

## 3.1 Model Publisher-Subscriber (Pub/Sub)

Inti dari EDA adalah **model publisher-subscriber** (Pub/Sub). Dalam model ini, terdapat "message broker" yang bertindak sebagai perantara pesan antara pihak yang menghasilkan event (publisher) dan pihak yang mengonsumsi event (subscriber). Publisher hanya perlu mengirim event ke broker, tanpa perlu tahu siapa yang akan menerimanya. Demikian pula, subscriber hanya perlu menerima event yang diinginkan dari broker, tanpa perlu tahu siapa yang menerbitkannya.

```mermaid
flowchart LR
    P1["Publisher A"] --> B["Message Broker"]
    P2["Publisher B"] --> B
    B --> S1["Subscriber X"]
    B --> S2["Subscriber Y"]
    B --> S3["Subscriber Z"]
```

Broker atau antrean dapat menampung pesan sementara untuk meredam lonjakan trafik, sesuai batas kapasitas dan kontrol aliran. Antrean yang penuh dan kegagalan sistem hilir tetap perlu ditangani.

## 3.2 Pola Event Sourcing

Sebagai pola desain penting yang berkaitan dengan EDA, terdapat **Event Sourcing**. Pada aplikasi berbasis CRUD tradisional, database hanya menyimpan "status saat ini" dari data. Sebaliknya, pada event sourcing, semua operasi yang mengubah status sistem disimpan sebagai "urutan event" yang tidak dapat diubah (immutable).

Jika status saat ini diperlukan, sistem dapat merekonstruksinya dengan memutar ulang event yang tersedia secara berurutan. Ini membantu menyediakan jejak audit dan membangun model baca baru. Kemampuan merekonstruksi status pada waktu lampau bergantung pada ketersediaan semua event yang diperlukan. Pola ini juga dapat digunakan bersama CQRS (Command Query Responsibility Segregation), yang memisahkan model baca dan model tulis.

# 4. Message Queue dan Streaming: RabbitMQ dan Kafka

Sebagai middleware untuk mewujudkan pengiriman event asinkron, secara historis telah berkembang dua hal: message queue dan platform event streaming. Di sini, kita akan membandingkan **RabbitMQ** dan **Apache Kafka**, yang merupakan perwakilan dari masing-masing kategori, dan mendalami perbedaan arsitekturnya.

## 4.1 RabbitMQ: Message Queue yang Tradisional dan Kuat

RabbitMQ adalah message broker yang sangat teruji, dirancang berdasarkan AMQP (Advanced Message Queuing Protocol).

### 4.1.1 Fleksibilitas Routing (Exchange dan Queue)
Fitur terbesar RabbitMQ adalah fungsi routing pesannya yang sangat kaya. Publisher tidak mengirim pesan langsung ke antrean (queue), melainkan ke komponen yang disebut **Exchange**. Exchange akan mendistribusikan pesan ke antrean yang tepat sesuai dengan aturan (binding) yang telah ditentukan sebelumnya.

- **Direct Exchange** : Meneruskan pesan jika routing key pesan benar-benar cocok dengan binding key antrean.
- **Topic Exchange** : Meneruskan pesan menggunakan pencocokan pola fleksibel dengan wildcard.
- **Fanout Exchange** : Menyiarkan (broadcast) tanpa syarat ke semua antrean yang terikat.

### 4.1.2 Siklus Hidup Pesan dan Manajemen Status
Dengan manual ACK, consumer mengirim ACK ke broker setelah memproses pesan; setelah itu broker dapat menghapus pesan dari antrean. Jika koneksi terputus sebelum ACK, pesan dapat dikirim ulang dan diproses lebih dari sekali. Durabilitas juga bergantung pada pengaturan queue dan pesan serta publisher confirm.

## 4.2 Apache Kafka: Event Streaming Terdistribusi

Kafka awalnya dikembangkan di LinkedIn dan dirancang untuk memproses data log skala besar dengan kecepatan dan throughput sangat tinggi. Kafka memiliki paradigma arsitektur yang sama sekali berbeda dengan RabbitMQ.

### 4.2.1 Struktur Terdistribusi melalui Topic dan Partition
Dalam Kafka, pesan (event) diklasifikasikan ke dalam kategori logis yang disebut **Topic**. Kemudian, untuk mencapai skalabilitas, satu topik dibagi secara fisik menjadi beberapa **Partition**. Setiap partisi disimpan ke dalam disk secara permanen sebagai file log append-only yang berurutan dan immutable (Commit Log).

```mermaid
flowchart TD
    subgraph "Kafka Cluster"
        subgraph "Topic: user-events"
            P0["Partition 0"]
            P1["Partition 1"]
            P2["Partition 2"]
        end
    end
    
    subgraph "Consumer Group A"
        C1["Consumer 1"]
        C2["Consumer 2"]
    end
    
    P0 --> C1
    P1 --> C1
    P2 --> C2
```

### 4.2.2 Offset dan "Dumb Broker, Smart Consumer"
Kafka mempertahankan record setelah dibaca consumer, sesuai kebijakan retensinya, alih-alih langsung menghapusnya. Consumer melacak posisi bacanya dalam partisi melalui **offset** dan dapat melakukan commit offset tersebut ke Kafka. Dalam model "Dumb Broker, Smart Consumer" ini, broker menerapkan kebijakan retensi tanpa menghapus setiap record berdasarkan posisi baca consumer. Throughput aktual bergantung pada ukuran pesan, konfigurasi, perangkat keras, replikasi, persyaratan durabilitas, dan pola beban; tidak ada angka tetap yang berlaku untuk semua sistem.

Consumer group dapat melakukan commit offset ke Kafka. Record yang tetap tersedia bergantung pada pengaturan retensi berdasarkan waktu atau ukuran serta kompaksi; jadi tidak semua pesan asli selalu dipertahankan.

## 4.3 Perbandingan RabbitMQ dan Kafka serta Use Case

- **Use case yang cocok untuk RabbitMQ** :
  Ketika diperlukan routing yang kompleks, job queue yang membutuhkan pemrosesan pasti dan manajemen ACK untuk setiap pesan (contoh: tugas pengiriman email, pemrosesan gambar berat, manajemen tugas dalam alur pemesanan, dll).
- **Use case yang cocok untuk Kafka** :
  Sistem yang perlu memproses data dalam jumlah besar dengan throughput tinggi dan memutar ulang (replay) event di kemudian hari, seperti agregasi log, pelacakan perilaku pengguna, pemrosesan aliran (stream processing), dan event store untuk event sourcing.

# 5. Contoh Implementasi: Kode RabbitMQ dan Kafka

Mari kita lihat contoh implementasi kode sederhana menggunakan masing-masing middleware.

## 5.1 Contoh Implementasi RabbitMQ (Node.js / amqplib)

### Publisher (publisher.js)
```javascript
const amqp = require('amqplib');

async function send() {
    const connection = await amqp.connect('amqp://localhost');
    const channel = await connection.createConfirmChannel();
    const queue = 'task_queue';
    
    await channel.assertQueue(queue, { durable: true });
    const msg = 'Halo RabbitMQ!';
    
    channel.sendToQueue(queue, Buffer.from(msg), { persistent: true });
    await channel.waitForConfirms();
    console.log(" [x] Sent '%s'", msg);
    
    await channel.close();
    await connection.close();
}
send();
```

### Consumer (consumer.js) — RabbitMQ
```javascript
const amqp = require('amqplib');

async function receive() {
    const connection = await amqp.connect('amqp://localhost');
    const channel = await connection.createChannel();
    const queue = 'task_queue';
    
    await channel.assertQueue(queue, { durable: true });
    channel.prefetch(1); // Proses satu per satu
    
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

## 5.2 Contoh Implementasi Kafka (Node.js / kafkajs)

### Producer (producer.js)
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
      { value: 'Halo Kafka!' },
    ],
  });
  console.log("Message sent to Kafka");
  await producer.disconnect();
}
run();
```

### Consumer (consumer.js)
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

# 6. Penutup

Arsitektur Event-Driven dapat mengurangi keterikatan langsung antar komponen, tetapi menambah pekerjaan dalam menangani kegagalan asinkron, duplikasi, dan observabilitas. RabbitMQ menyediakan routing fleksibel dan acknowledgment per pesan; Kafka menyediakan log event terdistribusi yang dapat dibaca ulang sesuai pengaturan retensinya. Pilihan bergantung pada kebutuhan sistem dan karakteristik [sistem terdistribusi](/id/p/cap-theorem-distributed-systems-tradeoff/).

# 7. Pola Desain Lanjutan dan Operasional dalam Arsitektur Event-Driven

Ketika menerapkan arsitektur event-driven dalam sistem perusahaan nyata, tantangan baru akan muncul. Ini mencakup konsistensi data, penanganan error, dan kemampuan observasi sistem (observability). Di sini, kita akan membahas pola-pola lanjutan untuk menyelesaikan tantangan-tantangan ini.

## 7.1 Transaksi Terdistribusi dengan Pola Saga

Two-Phase Commit (2PC) dan Saga memiliki pertimbangan yang berbeda. 2PC sinkron lintas layanan dapat memengaruhi ketersediaan dan performa, bergantung pada sistemnya; Saga adalah salah satu opsi untuk mengoordinasikan alur kerja asinkron.

Dalam pola Saga, transaksi terdistribusi direpresentasikan sebagai serangkaian transaksi lokal. Setiap layanan mengeksekusi transaksi lokal dan, setelah selesai, menerbitkan event untuk memicu langkah berikutnya. Jika suatu langkah gagal, sistem menerbitkan event untuk mengeksekusi "Transaksi Kompensasi (Compensating [Transaction](https://kenji.blog/id/p/rdbms-transaction-acid-isolation-level-lock/))" guna membatalkan transaksi yang telah selesai.

Ada dua jenis Saga: "Orchestration" di mana kontroler pusat menginstruksikan langkah-langkah, dan "Choreography" di mana setiap layanan beroperasi secara otonom dengan berlangganan event. Dalam EDA yang menggunakan event bus seperti Kafka, Saga berbasis Choreography dapat diimplementasikan dengan sangat alami.

Kompensasi tidak selalu mengembalikan keadaan persis seperti semula; kompensasi adalah tindakan bisnis baru untuk mengimbangi dampak langkah sebelumnya.

## 7.2 Pola Outbox dan Idempotensi

Ketika sebuah layanan memperbarui databasenya dan menerbitkan event ke Kafka atau RabbitMQ, kegagalan di antara kedua tindakan tersebut dapat menyebabkan ketidakkonsistenan. Misalnya, proses dapat berhenti setelah database diperbarui tetapi sebelum event diterbitkan.

Solusi untuk ini adalah **Pola Transactional Outbox**. Layanan menulis rekaman event yang harus dikirim ke tabel "Outbox" (kotak keluar) di dalam transaksi database yang sama dengan pembaruan data aslinya. Kemudian, proses latar belakang terpisah (misal: alat CDC seperti Debezium) akan memantau tabel Outbox dan memastikan event dikirim ke message broker secara pasti (At-Least-Once Delivery).

Sejalan dengan ini, sangat penting bagi consumer yang menerima event untuk dirancang sedemikian rupa sehingga hasilnya tetap sama meskipun menerima event yang sama berkali-kali, yang disebut memiliki sifat **Idempotensi (Idempotency)**.

Jaminan pengiriman yang diinginkan bergantung pada penanganan retry, konfirmasi publisher, dan duplikasi yang benar; event yang sama dapat diterima lebih dari sekali.

## 7.3 Arsitektur Detail Kafka: Rahasia Performa

Beberapa pilihan desain Kafka dapat membantu mencapai throughput tinggi pada workload dan konfigurasi yang sesuai.

### 7.3.1 Teknologi Zero-Copy dan Page Cache
Dalam kondisi yang sesuai, Kafka dapat memanfaatkan optimisasi "zero-copy" di tingkat OS (system call `sendfile` di Linux) untuk menghindari beberapa penyalinan melalui user space saat mengirim data dari disk ke jaringan. Kafka juga menggunakan page cache OS. Manfaat aktualnya bergantung pada OS, filesystem, konfigurasi, dan workload.

### 7.3.2 Pemrosesan Batch Pesan dan Kompresi
Producer Kafka dapat mengirim record dalam batch sesuai konfigurasinya. Kompresi seperti LZ4 atau Snappy dapat mengurangi lalu lintas jaringan dan kebutuhan penyimpanan; dampaknya bergantung pada workload dan pengaturan.

## 7.4 Dead Letter Queue (DLQ)

Pesan yang berulang kali gagal diproses dapat dialihkan ke DLQ setelah jumlah percobaan ulang dan jeda dikonfigurasi. Ketentuannya bergantung pada broker dan konfigurasinya. Alert, investigasi, dan prosedur pemrosesan ulang yang aman tetap diperlukan.


## 7.5 Memastikan Kemampuan Observasi (Observability)

Pada sistem dengan [pemrosesan asinkron](/id/p/event-driven-architecture-async/) yang berantai, **distributed tracing** (seperti OpenTelemetry atau Jaeger) membantu melacak antrean dan layanan saat terjadi kegagalan. Teruskan trace context bersama pesan dan kaitkan dengan log serta metrik agar satu alur kerja dapat ditelusuri di beberapa layanan. Satu trace dapat mencakup banyak pesan; `traceId` bukan pengganti ID event bisnis.
