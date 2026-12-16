---
title: "Penguasa Orkestrasi Kontainer: Arsitektur Kubernetes (K8s)"
description: "Mengapa Docker saja tidak cukup. Penjelasan mendalam tentang filosofi desain Kubernetes yang berasal dari Borg milik Google, struktur Control Plane dan Worker Node, serta pentingnya Pod."
date: 2026-09-27T19:06:00+09:00
slug: container-orchestration-kubernetes-k8s
categories: ["software-development", "cloud"]
tags: ["tech", "kubernetes", "docker", "cloud-native", "infrastructure"]
image: eyecatch.jpg
---

## Pengantar: Mengapa "Kontainer" Saja Tidak Cukup?

Kontainer mengemas aplikasi dan dependensinya ke dalam image sehingga lingkungan eksekusi lebih mudah direproduksi. Kontainer tidak menghapus perbedaan seperti kernel host atau layanan eksternal, dan tidak menjamin perilaku yang identik di lingkungan pengembangan dan produksi.

Namun, seiring dengan berkembangnya sistem dan diadopsinya arsitektur microservices, muncul kebutuhan untuk mengoperasikan dan mengelola ratusan bahkan ribuan kontainer. Di sinilah kita menghadapi tantangan manajemen klaster berikut:

- **Penjadwalan (Scheduling)**: Di host (server) mana kontainer harus ditempatkan? Bagaimana cara mengetahui ketersediaan sumber daya (CPU, memori)?
- **Pemulihan Otomatis (Self-healing)**: Saat kontainer atau host mati, dapatkah kontainer secara otomatis dimulai ulang di host lain?
- **Penskalaan (Scaling)**: Dapatkah jumlah kontainer ditambah atau dikurangi secara instan sesuai dengan fluktuasi lalu lintas (traffic)?
- **Penemuan Layanan (Service Discovery) dan Penyeimbangan Beban (Load Balancing)**: Bagaimana cara mendistribusikan lalu lintas secara tepat ke sekelompok kontainer yang alamat IP-nya berubah secara dinamis?
- **Manajemen Rahasia (Secrets) dan Konfigurasi**: Bagaimana cara menyampaikan informasi rahasia seperti kata sandi atau kunci API, serta file konfigurasi untuk setiap lingkungan secara aman dan fleksibel ke kontainer?

Sulit untuk memenuhi persyaratan tingkat lanjut yang mencakup banyak host ini hanya dengan Docker (atau docker-compose di host tunggal). Oleh karena itu, muncul konsep "orkestrasi kontainer", dan yang menjadi standar de facto adalah **Kubernetes (K8s)**.

---

## Asal Usul Kubernetes: Sistem Internal Google "Borg"

Kubernetes dipengaruhi pengalaman dari Borg, pengelola klaster internal Google, lalu dirilis sebagai proyek sumber terbuka pada 2014. Kubernetes bukan Borg yang dibuka ke publik maupun implementasi ulang sederhana. Angka yang sering diulang, “miliaran kontainer per minggu”, tidak disertai cakupan dan cara penghitungan yang jelas, sehingga tidak dicantumkan di sini.

Pengalaman operasional dengan Borg dan Omega merupakan bagian dari latar belakang Kubernetes. Di Kubernetes, pengguna menyatakan keadaan yang diinginkan melalui objek API, lalu controller terus menyelaraskan keadaan yang diamati agar mendekati keadaan tersebut.

### Filosofi Desain API Deklaratif (Desired State)

Manajemen infrastruktur tradisional (seperti shell script) menggunakan pendekatan **Imperatif (Imperative)** yaitu "lakukan A, lalu B, lalu C". Sebaliknya, Kubernetes mengadopsi pendekatan **Deklaratif (Declarative)**.

Administrator cukup mendefinisikan "keadaan akhir seperti apa yang diinginkan (Desired State)" dalam file manifes berformat YAML dan mengirimkannya ke Kubernetes. Contohnya, Anda hanya perlu mendeklarasikan "Tolong pastikan ada 3 kontainer server web ini yang selalu berjalan".

Di dalam Kubernetes, ia terus memantau keadaan saat ini (Current State), dan jika berbeda dari keadaan yang diinginkan (Desired State), ia akan secara otonom mengambil tindakan untuk menyelaraskan keduanya. Inilah yang disebut "Putaran Rekonsiliasi (Reconciliation Loop)". Meskipun satu kontainer berhenti karena kegagalan node, Kubernetes secara otomatis akan membuat keputusan: "Saat ini ada 2, yang diinginkan adalah 3. Jadi, jalankan 1 yang baru".

---

## Gambaran Umum Arsitektur Kubernetes

Kubernetes secara garis besar terdiri dari dua bagian utama: **Control Plane** dan **Worker Node**.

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

### Control Plane: Otak dari Klaster

Control Plane terdiri dari komponen yang menyediakan dan menyimpan status API klaster serta mengoordinasikan workload melalui control loop. Klaster kecil atau untuk belajar dapat memakai satu node Control Plane; konfigurasi high availability dapat membagi komponen tersebut ke beberapa node.

#### 1. kube-apiserver
Komponen ini menyediakan Kubernetes API. kubectl dan komponen klaster menggunakan permintaan API untuk membaca dan mengubah objek klaster. API Server melakukan autentikasi, otorisasi, dan validasi permintaan, lalu menyimpan data API secara persisten di etcd.

#### 2. etcd
Penyimpanan key-value yang konsisten dan sangat tersedia untuk data API Kubernetes yang persisten. Data Secret secara default tidak dienkripsi di etcd; aktifkan enkripsi saat tersimpan, terapkan RBAC dengan hak minimum, dan lindungi cadangan etcd.

#### 3. kube-scheduler
kube-scheduler mengawasi Pod yang belum mendapat node. Komponen ini menyaring node berdasarkan permintaan sumber daya dan batasan penempatan, menilai kandidat yang memenuhi syarat, lalu memilih satu node. kube-scheduler tidak menjamin node yang “optimal” secara matematis.

#### 4. kube-controller-manager
kube-controller-manager menjalankan beberapa controller. Contohnya Node Controller, ReplicaSet Controller, dan EndpointSlice Controller yang memperbarui data endpoint Service dan Pod. Controller menggunakan API Server untuk mendekatkan keadaan yang diamati ke keadaan yang diinginkan.

### Worker Node: Lingkungan Eksekusi Beban Kerja

Worker Node adalah server tempat kontainer aplikasi (Pod) benar-benar berjalan.

#### 1. kubelet
Agen pada setiap node ini menyelaraskan spesifikasi Pod dengan kontainer yang benar-benar berjalan. kubelet menggunakan CRI untuk berkomunikasi dengan runtime dan melaporkan status node serta Pod ke API Server. kubelet juga menjalankan probe: kegagalan liveness dapat memulai ulang kontainer, sedangkan kegagalan readiness mengeluarkannya dari trafik Service.

#### 2. kube-proxy
kube-proxy mengelola aturan di setiap node untuk meneruskan trafik ke IP virtual Service menuju endpoint yang sesuai; komponen ini dapat memakai iptables atau nftables. kube-proxy tidak wajib di setiap klaster: implementasi jaringan dengan fungsi setara dapat menggantikannya. Mode IPVS deprecated sejak Kubernetes 1.35.

#### 3. Container Runtime
kubelet berkomunikasi melalui Container Runtime Interface (CRI) dengan runtime seperti containerd atau CRI-O untuk menjalankan kontainer Pod. dockershim bawaan Kubernetes dihapus pada v1.24. Jika Docker Engine digunakan sebagai runtime, adapter yang kompatibel dengan CRI, cri-dockerd, merupakan salah satu pilihan.

---

## Unit Terkecil Kubernetes: Pentingnya "Pod"

Di Kubernetes, Anda tidak pernah mendeploy kontainer secara langsung. Sebagai gantinya, konsep **Pod** yang digunakan. Pod adalah unit deployment terkecil di Kubernetes.

Mengapa memperkenalkan konsep Pod alih-alih menangani kontainer secara langsung?
Alasannya adalah "untuk menjalankan beberapa proses yang sangat terkait dalam lingkungan yang sama".

Di dalam satu Pod, Anda dapat menyertakan satu atau lebih kontainer. Kelompok kontainer dalam Pod yang sama akan berbagi hal-hal berikut:
- **Network Namespace**: Alamat IP dan ruang port yang sama (dapat berkomunikasi satu sama lain melalui localhost).
- **Storage Volumes**: Kontainer dalam sebuah Pod dapat berbagi data jika Volume didefinisikan dalam spesifikasi Pod dan dipasang ke setiap kontainer yang memerlukannya. Volume tidak otomatis dipasang ke semua kontainer.

### Pola Sidecar (Sidecar Pattern)

Manfaat terbesar yang dibawa oleh konsep Pod adalah realisasi pola desain kontainer seperti **pola sidecar**.
Tanpa perlu memodifikasi kontainer aplikasi utama, "kontainer sidecar" yang menjalankan peran tambahan (seperti penerusan log, enkripsi atau proksi lalu lintas, sinkronisasi data, dll.) dapat dilampirkan dalam Pod yang sama.

Dalam mode sidecar pada service mesh, proxy seperti Envoy dapat ditambahkan ke Pod untuk mengatur trafik atau menyediakan mutual TLS tanpa mengubah kode aplikasi. Sidecar tidak wajib untuk setiap service mesh; ada juga desain tanpa sidecar.

---

## Dokumentasi resmi

- [Arsitektur Kubernetes](https://kubernetes.io/docs/concepts/architecture/)
- [Controller](https://kubernetes.io/docs/concepts/architecture/controller/)
- [Pod](https://kubernetes.io/docs/concepts/workloads/pods/)
- [Runtime kontainer](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [Praktik baik untuk Secret](https://kubernetes.io/docs/concepts/security/secrets-good-practices/)
- [Service dan proxy](https://kubernetes.io/docs/reference/networking/virtual-ips/)
- [Borg dan Kubernetes](https://kubernetes.io/blog/2015/04/borg-predecessor-to-kubernetes/)

## Kesimpulan: Abstraksi Infrastruktur dan Ekosistem


Kubernetes adalah platform untuk mengelola workload berkontainer secara deklaratif. API bersama dapat membantu memindahkan workload antarlingkungan, tetapi tidak menghapus perbedaan penyimpanan, jaringan, identitas, maupun operasi. Portabilitas juga bergantung pada fitur khusus penyedia dan desain sistem.
Alat seperti Helm, Argo CD atau Flux, dan Prometheus membentuk ekosistem yang luas. Kubernetes juga membutuhkan biaya belajar dan operasional, sehingga kesesuaiannya perlu dinilai berdasarkan skala dan kebutuhan workload.
