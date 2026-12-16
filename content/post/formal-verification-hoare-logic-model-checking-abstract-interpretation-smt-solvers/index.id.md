---
title: "Bagaimana membuktikan bahwa program memenuhi sifat yang ditentukan tanpa menjalankannya? Verifikasi Formal dan Model Checking"
description: "Dari maksim abadi Dijkstra dan teorema ketakterputusan Rice hingga logika Floyd-Hoare, solver SMT Z3, logika temporal dan Model Checking (TLA+), bencana roket Ariane 5, interpretasi abstrak (koneksi Galois), serta pembukti teorema interaktif (Coq, Lean 4, CompCert, seL4)."
slug: "formal-verification-hoare-logic-model-checking-abstract-interpretation-smt-solvers"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Ilmu Komputer"
tags:
  - "Formal Verification"
  - "Software Engineering"
  - "Programming Languages"
  - "Logic"
  - "Computer Science"
math: true
draft: false
---

## 1. Batas pengujian dan ketakterputusan: mengapa 1.000.000 tes yang lolos saja tidak membuktikan kebenaran program

### 1.1 Maksim Abadi Dijkstra dan Ledakan Kombinatorial Ruang Input

Dalam *Notes on Structured Programming* yang terbit pada 1970, peraih Turing Award <strong>Edsger W. Dijkstra</strong> menulis kalimat terkenalnya tentang pengujian. [Sumber asli (EWD 268)](https://www.cs.utexas.edu/~EWD/transcriptions/EWD02xx/EWD268.html)

> <strong>"Program testing can be used to show the presence of bugs, but never to show their absence!"</strong>
> (Pengujian program dapat digunakan untuk menunjukkan <strong>keberadaan</strong> bug, tetapi tidak pernah bisa menunjukkan <strong>ketiadaannya</strong>!)

Bayangkan sebuah fungsi murni sederhana `f(x, y)` yang menerima dua bilangan bulat bertanda 64-bit (`int64_t`). Jumlah total pasangan input yang mungkin adalah:

Pengujian terbatas dapat membuktikan suatu properti pada domain masukan yang terbatas jika semua kasus di dalamnya diperiksa. Namun, lolosnya sampel yang tidak menyeluruh umumnya tidak membuktikan kebenaran program untuk semua masukan.
$$N_{\text{inputs}} = 2^{64} \times 2^{64} = 2^{128} \approx 3,4028 \times 10^{38}$$

Bahkan jika sebuah superkomputer mengeksekusi <strong>satu miliar ($10^9$) kasus uji per detik</strong>, waktu yang dibutuhkan untuk menguji seluruh kombinasi input adalah sekitar <strong>$1,08 \times 10^{22}$ tahun</strong> — 780 miliar kali usia alam semesta! Dengan memori heap dinamis, paket jaringan, dan penjadwalan multithread non-deterministik (interleaving), ruang eksekusi dapat tak berbatas atau tak hingga, bergantung pada model dan asumsinya.

Pada tahun 2006, <strong>Joshua Bloch</strong> (Google) mengungkap bug yang bersembunyi selama <strong>9 tahun</strong> di pustaka standar Java (`java.util.Arrays.binarySearch`), yaitu <strong>bug integer overflow pada pencarian biner (binary search)</strong>:

```java
public static int binarySearch(int[] a, int key) {
    int low = 0;
    int high = a.length - 1;
    while (low <= high) {
        int mid = (low + high) / 2; // ★ BUG FATAL: overflow menjadi negatif saat low + high >= 2^31!
        int midVal = a[mid];
        if (midVal < key) low = mid + 1;
        else if (midVal > key) high = mid - 1;
        else return mid;
    }
    return -(low + 1);
}
```

Ketika ukuran array sangat besar sehingga `low + high` melampaui batas maksimum integer 32-bit ($2^{31} - 1 = 2.147.483.647$), penjumlahan tersebut meluap (overflow) menjadi bilangan negatif dan langsung memicu `ArrayIndexOutOfBoundsException`. [[laporan asli Bloch tahun 2006]](https://research.google/blog/extra-extra-read-all-about-it-nearly-all-binary-searches-and-mergesorts-are-broken/)

### 1.2 Masalah Pemberhentian Turing (1936) dan Teorema Rice (1953)

Mengapa penganalisis umum tidak dapat memutuskan, untuk setiap program $P$ dan masukan, apakah program tersebut berhenti? Masalah Pemberhentian meniadakan pemutus yang selalu berhenti dan tepat untuk semua program dan masukan. Teorema Rice memperluas batas ini ke properti ekstensional nontrivial dari fungsi parsial yang dihitung program:

$$\text{Teorema (Rice, 1953): Setiap properti ekstensional non-trivial } \mathcal{S} \text{ dari fungsi komputabel parsial tidak dapat diputuskan.}$$

([Stanford Encyclopedia of Philosophy: Recursive Functions, §3.2](https://plato.stanford.edu/archives/sum2025/entries/recursive-functions/index.html#Undecidability))

Teorema Rice berlaku untuk properti ekstensional nontrivial dari fungsi parsial yang dihitung program; teorema ini tidak langsung memutuskan peristiwa seperti pembagian dengan nol. Ketakterputusan suatu peristiwa tertentu memerlukan pemodelan formal dan reduksi tersendiri. Penganalisis umum tidak dapat memutuskan semua pertanyaan pemberhentian dan properti tersebut untuk setiap program Turing-complete. Alat praktis membatasi program, model, atau properti yang didukung, atau membiarkan sebagian kasus belum terselesaikan.

### 1.3 Hal yang Dapat Dibuktikan Verifikasi Formal di Tengah Ketakberputusan

Verifikasi formal tidak menghapus batas ketakberputusan. Metode ini membuktikan sifat yang dirumuskan secara jelas di dalam model dan asumsi tertentu. Jika analisis yang sound menunjukkan bahwa over-approximation tidak beririsan dengan keadaan berbahaya yang dimodelkan, kesimpulannya hanya berlaku untuk sifat dan model tersebut; itu bukan bukti bahwa program bebas dari semua bug. Beberapa metode memerlukan invariant yang disusun manusia, dan alat dapat mengembalikan peringatan, `unknown`, atau timeout alih-alih bukti:

$$\mathcal{R}_{\text{approx}} \cap \mathcal{B} = \emptyset \implies \mathcal{R}_{\text{exact}} \cap \mathcal{B} = \emptyset$$

```mermaid
flowchart TD
    A["Pertanyaan umum tentang keterjangkauan dan keselamatan program arbitrer (sebagian tak dapat diputuskan melalui reduksi dari masalah penghentian)"] --> B["4 Pilar Utama Verifikasi Formal"]
    B --> C["Pilar 1: Verifikasi Deduktif (Logika Floyd-Hoare & SMT)"]
    B --> D["Pilar 2: Model Checking (Logika Temporal & TLA+)"]
    B --> E["Pilar 3: Interpretasi Abstrak (Koneksi Galois & Astrée)"]
    B --> F["Pilar 4: Pembuktian Teorema Interaktif (Coq / Lean 4 / Isabelle)"]
    C --> C1["Berikan invarian loop I; Z3 mencoba membuktikan VC secara otomatis dalam teori yang didukung"]
    D --> D1["Modelkan sistem sebagai struktur Kripke berhingga M; jelajahi ruang keadaan secara simbolik via BDD/SAT/IC3"]
    E --> E1["Over-approximation otomatis R_exact ⊆ γ(a#) membuktikan γ(a#) ∩ Bad = ∅"]
    F --> F1["Isomorfisme Curry-Howard: pemeriksaan bukti formal memakai kernel atau aturan inferensi tepercaya, bergantung pada sistem"]
```

---

## 2. Pilar 1: Verifikasi Deduktif — Logika Floyd-Hoare, Prasyarat Terlemah, dan Solver SMT

### 2.1 Tripel Hoare, Invarian Loop, dan Fungsi Ranking

Pada tahun 1969, <strong>C. A. R. Hoare</strong> merumuskan <strong>Logika Floyd-Hoare</strong> dengan unit dasar <strong>Tripel Hoare</strong>:

$$\{P\}\; C \;\{Q\}$$

- <strong>Kebenaran Parsial (Partial Correctness)</strong>: Jika prasyarat $P$ berlaku sebelum perintah $C$ dan <strong>jika $C$ berhenti</strong>, maka pascasyarat $Q$ pasti berlaku setelahnya.
- <strong>Kebenaran Total (Total Correctness)</strong>: Di bawah prasyarat $P$, <strong>$C$ dijamin berhenti</strong> dalam langkah berhingga dan memenuhi $Q$.

Aturan inferensi utamanya mencakup aksioma penugasan $\{\,Q[E/x]\,\}\; x := E \;\{\,Q\,\}$ (dengan substitusi yang menghindari variable capture) dan aturan perulangan `while` dengan <strong>invarian loop</strong> $I$ serta <strong>fungsi ranking (varian)</strong> $V \in \mathbb{N}$ yang menurun secara ketat pada setiap iterasi:

$$\frac{\{I \land B \land V = v_0\}\; S \;\{I \land V < v_0\} \qquad (I \land B) \implies V \ge 0}{[I]\; \text{while } B \text{ do } S \;[I \land \neg B]}$$

Melalui kalkulus <strong>Prasyarat Terlemah (Weakest Precondition, $\text{wp}(C, Q)$, Dijkstra 1975)</strong>, pembuktian program direduksi menjadi rumus matematika murni yang disebut <strong>Kondisi Verifikasi (VCs)</strong>: $P \implies \text{wp}(C, Q)$.

<strong>Aturan wp secara ringkas.</strong> [sumber asli EWD 472 (1975)](https://www.cs.utexas.edu/~EWD/transcriptions/EWD04xx/EWD472.html) Perhitungan bergerak mundur dari kondisi akhir yang diinginkan $Q$:

$$\begin{aligned}
\text{wp}(\text{skip},Q)&=Q\\
\text{wp}(x:=E,Q)&=Q[E/x]\\
\text{wp}(C_1;C_2,Q)&=\text{wp}(C_1,\text{wp}(C_2,Q))\\
\text{wp}(\text{if }B\text{ then }C_1\text{ else }C_2,Q)&=(B\implies\text{wp}(C_1,Q))\land(\neg B\implies\text{wp}(C_2,Q))
\end{aligned}$$

Untuk loop, diperlukan invarian dan bukti inisialisasi, pemeliharaan, serta kondisi saat keluar; ini hanya membuktikan kebenaran parsial. Kebenaran total juga memerlukan ukuran yang menurun pada setiap iterasi menurut urutan well-founded. Dalam contoh Dafny berikut, `decreases high - low` menjalankan peran tersebut. Kewajiban bukti ini tidak membuat verifikasi semua program menjadi otomatis sepenuhnya.
### Kalkulus weakest precondition

Kalkulus weakest precondition (wp) mengubah postkondisi $Q$ menjadi predikat paling lemah pada keadaan awal yang menjamin perintah $C$ berakhir dengan memenuhi $Q$. Contohnya: $\mathrm{wp}(\mathrm{skip},Q)=Q$, $\mathrm{wp}(x:=E,Q)=Q[E/x]$, dan $\mathrm{wp}(C_1;C_2,Q)=\mathrm{wp}(C_1,\mathrm{wp}(C_2,Q))$; pada percabangan, kewajiban tiap cabang yang dikondisikan oleh penjaganya digabungkan dengan konjungsi. Untuk loop, kondisi verifikasi mencakup inisialisasi dan pelestarian invarian serta kondisi keluar. Kebenaran total juga memerlukan ukuran yang menurun dalam urutan well-founded. Kewajiban ini menata pembuktian, tetapi tidak mengotomatiskan verifikasi lengkap semua program. [Dijkstra, EWD 472](https://www.cs.utexas.edu/~EWD/transcriptions/EWD04xx/EWD472.html)

### 2.2 Contoh: Menyusun Spesifikasi Binary Search dan Menelaah Kewajiban Buktinya di Dafny

Catatan: tipe `int` di Dafny adalah bilangan bulat matematis tanpa batas, jadi contoh ini saja tidak membuktikan bahwa integer mesin berlebar tetap bebas overflow. Untuk itu, modelkan `bv32` atau batas rentang secara eksplisit. Pembuktian hanya berlaku untuk spesifikasi dan asumsi yang ditulis. Contoh ini bersifat ilustratif; kode ditinjau secara statis, tetapi tidak dijalankan dengan Dafny.

```dafny
method BinarySearch(a: array<int>, key: int) returns (index: int)
  requires forall i, j :: 0 <= i < j < a.Length ==> a[i] <= a[j]
  ensures 0 <= index ==> index < a.Length && a[index] == key
  ensures index < 0 ==> forall k :: 0 <= k < a.Length ==> a[k] != key
{
  var low := 0;
  var high := a.Length;
  while low < high
    invariant 0 <= low <= high <= a.Length
    invariant forall i :: 0 <= i < a.Length && !(low <= i < high) ==> a[i] != key
    decreases high - low
  {
    var mid := low + (high - low) / 2; // Dafny int adalah bilangan matematis; modelkan overflow mesin secara terpisah.
    if a[mid] < key { low := mid + 1; }
    else if key < a[mid] { high := mid; }
    else { return mid; }
  }
  return -1;
}
```

---

### Solver SMT dan Eksekusi Simbolik

Solver SMT memperluas pencarian Boolean SAT dengan teori latar yang didukung, seperti aritmetika linear, kesetaraan dengan fungsi tak terinterpretasi, bit-vector berukuran tetap, dan array. Pada arsitektur seperti DPLL(T)/CDCL(T), mesin SAT bekerja bersama solver untuk teori-teori tersebut. Jika negasi kondisi verifikasi tidak terpenuhi (`unsat`), kondisi itu terbukti dalam teori dan asumsi yang dikodekan; `sat` menghasilkan model penyangkal. Solver juga dapat menjawab `unknown` atau mencapai batas waktu.

Dalam **eksekusi simbolik**, alat memakai masukan simbolik. Pada setiap percabangan, alat menambahkan kondisi cabang atau negasinya ke kondisi jalur, lalu meminta solver SMT memeriksa apakah jalur itu mungkin. Proses ini dapat menghasilkan masukan uji konkret untuk jalur yang dijelajahi. Namun, jumlah jalur dapat meningkat cepat, sehingga semua jalur tidak dijamin terjelajahi. [Dokumentasi Z3](https://z3prover.github.io/papers/programmingz3), [ikhtisar KLEE](https://github.com/klee/klee/blob/master/docs/overview)

## 3. Pilar 2: Model Checking dan Logika Temporal — Eksplorasi Menyeluruh Sistem Terdistribusi

### 3.1 Struktur Kripke dan Logika Temporal LTL / CTL

Pada tahun 1981, <strong>Clarke</strong>, <strong>Emerson</strong>, dan <strong>Sifakis</strong> (Turing Award 2007) menciptakan <strong>Model Checking</strong>, sementara <strong>Leslie Lamport</strong> (Turing Award 2013) mengembangkan <strong>TLA+</strong>. Sistem konkuren dimodelkan sebagai <strong>Struktur Kripke</strong> $M = (S, S_0, R, L)$ dan dispesifikasikan menggunakan <strong>LTL</strong> atau <strong>CTL</strong>:

1. <strong>Keselamatan (Safety — "Hal buruk tidak pernah terjadi")</strong>: Mutual exclusion:
   $$\text{LTL}: \quad \mathbf{G}\, \neg (\text{crit}_1 \land \text{crit}_2) \qquad \text{CTL}: \quad \mathbf{AG}\, \neg (\text{crit}_1 \land \text{crit}_2)$$
2. <strong>Kehidupan (Liveness — "Hal baik pada akhirnya pasti terjadi")</strong>: Bebas kelaparan (Starvation Freedom):
   $$\text{LTL}: \quad \mathbf{G}\, (\text{req}_1 \implies \mathbf{F}\, \text{crit}_1) \qquad \text{CTL}: \quad \mathbf{AG}\, (\text{req}_1 \implies \mathbf{AF}\, \text{crit}_1)$$

Rumus ini menyatakan persyaratan kemajuan, tetapi tidak dengan sendirinya menjamin implementasi benar-benar maju. Jika kemajuan bergantung pada penjadwalan, nyatakan asumsi keadilan untuk aksi terkait; tanpanya, model dapat mengizinkan proses yang selalu dapat dijalankan untuk ditunda tanpa batas.

### 3.2 Automata Büchi, BDD, IC3, dan Kesuksesan TLA+ di AWS

Dalam pendekatan teori-otomata yang dijelaskan oleh <a href="https://spinroot.com/spin/Man/ltl.html">dokumentasi SPIN</a>, dibuat automaton Büchi untuk negasi properti LTL, lalu dibentuk hasil kali sinkronnya dengan model sistem dan dicari siklus penerima yang dapat dicapai. Siklus tersebut mewakili jejak penyangkal tak hingga di dalam model. Ini menjelaskan pendekatan yang dicontohkan SPIN, bukan berarti TLC memakai prosedur yang sama.


Pemeriksaan model simbolik dapat merepresentasikan himpunan state dan transisi, misalnya dengan BDD, lalu menghitung keterjangkauan tanpa mencacah setiap state satu per satu. Ukuran representasinya sangat bergantung pada struktur model dan urutan variabel: BDD dapat ringkas pada sebagian masalah, tetapi juga dapat membesar drastis. Karena itu tidak ada batas jumlah state atau jaminan kinerja yang berlaku umum.

Untuk algoritme replikasi dan toleransi kegagalan DynamoDB, [makalah AWS](https://lamport.azurewebsites.net/tla/formal-methods-amazon.pdf) melaporkan bug yang dapat menyebabkan kehilangan data; jejak kontra-contoh terpendek yang menunjukkan bug itu terdiri dari 35 langkah tingkat tinggi. Ini adalah jejak dalam model beserta asumsi-asumsinya; hal ini tidak berarti semua perilaku produksi telah dimodelkan atau pengujian tidak mungkin menemukan bug tersebut.

---

### Pertumbuhan Ruang Keadaan: BDD, BMC, k-Induksi, dan IC3/PDR

Jumlah keadaan yang mungkin dapat meningkat cepat seiring bertambahnya proses dan variabel. **Binary Decision Diagram (BDD)** merepresentasikan himpunan keadaan sebagai fungsi Boolean. Representasinya dapat ringkas, tetapi ukurannya sangat bergantung pada struktur model dan urutan variabel, serta dapat membesar drastis.

**Bounded Model Checking (BMC)** membuka relasi transisi hingga batas $k$ dan meminta SAT memeriksa apakah ada jalur menuju keadaan buruk dalam batas tersebut. `sat` menghasilkan jalur penyangkal; `unsat` hanya meniadakan jalur yang dikodekan hingga $k$. Pembuktian keamanan tanpa batas memerlukan batas kelengkapan atau argumen pembuktian lain. **k-induksi** menggabungkan kasus dasar untuk $k$ langkah awal dengan langkah induksi atas sembarang urutan $k$ keadaan aman; terkadang diperlukan invarian yang lebih kuat.

**IC3/PDR** berfokus pada properti keamanan dan memakai kueri SAT untuk mempelajari klausa induktif secara bertahap. Hasilnya dapat berupa invarian induktif atau jalur penyangkal. Metode-metode ini saling melengkapi dan tidak secara umum menghilangkan ledakan ruang keadaan. [Makalah BDD](https://people.eecs.berkeley.edu/~russell/classes/cs289/f04/readings/Bryant%3A1986.pdf), [makalah BMC](https://ix.cs.uoregon.edu/~michal/Classes/04u/fsv/readings/Biere-BMC.pdf), [induksi dengan SAT](https://www.di.ens.fr/~pouzet/cours/mpri/bib/sheeran-FMCAD00.pdf), [IC3/PDR](https://theory.stanford.edu/~arbrad/papers/IC3.pdf)

## 4. Pilar 3: Interpretasi Abstrak dan Pelajaran dari Bencana Roket Ariane 5

### 4.1 4 Juni 1996: Kegagalan Ariane 5 Flight 501

Menurut laporan komisi penyelidikan, informasi panduan dan sikap hilang sekitar 37 detik setelah mesin utama dinyalakan (sekitar 30 detik setelah lepas landas), lalu wahana pecah akibat gaya aerodinamis pada H0+39 detik. Empat satelit Cluster juga hilang. SRI siaga gagal pada H0+36,7 detik; sekitar 50 milidetik kemudian SRI aktif gagal karena alasan yang sama. Komputer di wahana salah membaca informasi diagnostik dari SRI aktif sebagai data penerbangan, lalu memerintahkan defleksi nosel yang besar.

Urutan kejadian dan temuan teknis dijelaskan dalam <a href="https://esamultimedia.esa.int/docs/esa-x-1819eng.pdf">laporan asli Dewan Penyelidikan Ariane 501 (PDF bahasa Inggris)</a>. Menurut laporan itu, modul penyelarasan Ada warisan Ariane 4 tetap aktif sekitar 40 detik setelah lepas landas karena persyaratan lama. Saat nilai BH yang terkait dengan kecepatan horizontal diubah dari floating point 64-bit menjadi integer bertanda 16-bit, nilainya melampaui rentang representasi. Konversi tersebut tidak dilindungi dari Operand Error; kesalahan itu memicu pengecualian perangkat lunak yang menghentikan SRI.


### 4.2 Interpretasi Abstrak (1977) dan Hasil Astrée yang Terdokumentasi pada Airbus A340

Diciptakan pada tahun 1977 oleh <strong>Patrick Cousot</strong> dan <strong>Radhia Cousot</strong>, <strong>Interpretasi Abstrak</strong> menghubungkan kekisi konkret $(\mathcal{C}, \subseteq) = (\mathcal{P}(\Sigma), \subseteq)$ dengan domain abstrak $(\mathcal{A}, \sqsubseteq^\#)$ (interval $[a,b]$, oktagon $\pm x \pm y \le c$, polihedra konveks) melalui <strong>Koneksi Galois (Galois Connection)</strong>:

$$(\mathcal{C}, \subseteq) \underset{\alpha}{\overset{\gamma}{\leftrightarrows}} (\mathcal{A}, \sqsubseteq^\#) \quad \text{di mana} \quad \alpha(S) \sqsubseteq^\# a^\# \iff S \subseteq \gamma(a^\#)$$

Untuk menyatakan keterjangkauan, misalkan $S_0$ adalah himpunan keadaan awal dan $\operatorname{Post}(S)$ adalah himpunan penerus $S$ dalam satu langkah. Definisikan $F(S)=S_0 \cup \operatorname{Post}(S)$; titik tetap terkecilnya adalah himpunan semua keadaan yang dapat dicapai. Jika transformasi abstrak bersifat sound dan $a^{\#}$ mencakup keadaan awal serta memenuhi $F^{\#}(a^{\#}) \sqsubseteq^{\#} a^{\#}$, maka $a^{\#}$ mencakup semua keadaan yang dapat dicapai. Widening dapat membantu menghitung post-fixpoint sound tersebut dalam waktu terbatas, tetapi hasilnya belum tentu titik tetap abstrak terkecil; ketepatannya bergantung pada domain dan konfigurasi analisis.

Misalkan $\mathcal{B}$ adalah himpunan keadaan bermasalah yang ditetapkan dalam model. Jika $\gamma(a^{\#}) \cap \mathcal{B} = \emptyset$, analisis menunjukkan bahwa keadaan tersebut tidak dapat dicapai menurut semantik dan asumsi model. Ini tidak menyingkirkan kesalahan di luar model.

$$S_0 \subseteq \gamma(a^{\#}), \qquad F^{\#}(a^{\#}) \sqsubseteq^{\#} a^{\#} \quad\Longrightarrow\quad \mathcal{R}_{\text{exact}} = \operatorname{lfp} F \subseteq \gamma(a^{\#})$$

```mermaid
flowchart TD
    subgraph Concrete["Domain Konkret C = P(Σ)"]
        S["Himpunan Keadaan Konkret S"] -->|"Transisi satu langkah Post"| FS["Keadaan penerus Post(S)"]
        LFP_C["Keadaan terjangkau R_exact = lfp F; F(X)=S₀ ∪ Post(X)"]
    end
    subgraph Abstract["Domain Abstrak A (Interval / Oktagon / polihedra cembung)"]
        A_elem["Keadaan Abstrak a#"] -->|"Transisi Abstrak satu langkah Post#"| FA["Keadaan Abstrak Berikutnya Post#(a#)"]
        LFP_A["Post-fixpoint abstrak yang sound a# dengan S₀ ⊆ γ(a#) (dapat dihitung dengan Widening ∇)"]
    end
    S -->|"Abstraksi α(S)"| A_elem
    FA -->|"Konkretisasi γ(Post#(a#)) ⊇ Post(γ(a#))"| FS
    LFP_A -->|"Over-approximation sound: R_exact ⊆ γ(a#)"| LFP_C
```

Penganalisis statis <strong>Astrée</strong> dirancang untuk membuktikan ketiadaan kesalahan runtime tertentu pada program C yang didukung. Menurut catatan proyek, pada November 2003 Astrée menganalisis secara otomatis perangkat lunak kendali penerbangan Fly-by-Wire utama Airbus A340, sebanyak 132.000 baris kode C, dan membuktikan ketiadaan kesalahan runtime. Analisis memerlukan 1 jam 20 menit pada PC 32-bit 2,8 GHz dengan memori 300 MB. Ini merupakan hasil tanpa alarm palsu pertama yang terdokumentasi untuk perangkat lunak reaktif yang kritis bagi keselamatan. Kesimpulannya terbatas pada kesalahan runtime, program, dan asumsi model yang dianalisis; ini tidak membuktikan ketiadaan semua jenis cacat. Sejak 2004, Astrée juga diperluas untuk menganalisis kode kendali penerbangan listrik seri A380. [Ikhtisar proyek Astrée](https://www.astree.ens.fr/)

---

### 4.3 Domain abstrak numerik: interval, oktagon, dan polihedra cembung

Domain numerik berbeda dalam hubungan antarkomponen yang dapat dipertahankannya. **Domain interval** mencatat batas bawah dan atas setiap variabel secara terpisah; domain ini sederhana, tetapi biasanya kehilangan hubungan seperti $x=y$. **Domain oktagon** merepresentasikan kendala berbentuk $\pm x_i \pm x_j \le c$. Karena itu, setelah `y := x`, domain ini dapat mempertahankan $x=y$ dan menyimpulkan $z=0$ dari `z := x - y`. **Politop cembung** dapat menyatakan pertidaksamaan linear umum dan hubungan yang lebih kaya.

| Domain | Bentuk kendala | Pertukaran utama |
| :--- | :--- | :--- |
| Interval | $l_i \le x_i \le u_i$ | Biaya rendah; kehilangan hubungan antarkomponen |
| Oktagon | $\pm x_i \pm x_j \le c$ | Mempertahankan hubungan berpasangan; penutupan DBM standar berbiaya $O(n^3)$ untuk kendala rasional/riil; penanganan bilangan bulat berpresisi tinggi dapat mencapai $O(n^4)$ dalam kasus terburuk |
| Politop cembung | Pertidaksamaan linear umum | Ekspresif; biaya terburuk dapat tumbuh eksponensial bergantung pada dimensi, representasi, dan operasi |

Analisis statis umumnya memakai overaproksimasi aman atas keadaan yang dapat dicapai, sehingga dapat menghasilkan alarm palsu. Kesimpulannya terbatas pada properti, model, dan asumsi yang dianalisis. [Makalah domain oktagon](https://mine.perso.lip6.fr/publi/article-mine-HOSC06.pdf), [tentang biaya polihedra cembung](https://doi.org/10.1016/j.entcs.2018.03.004)

Analisis loop mengiterasi keadaan abstrak untuk mendekati titik tetap. <strong>Operator widening (∇)</strong> mempercepat konvergensi dengan mengekstrapolasi rantai yang terus meningkat, sehingga tercapai post-fixpoint yang sound dalam jumlah langkah terbatas. Narrowing dapat memperbaiki presisi, tetapi hasilnya bergantung pada operator dan urutan iterasi, dan umumnya bukan titik tetap abstrak terkecil. [Makalah asli Cousot dan Cousot (1977)](https://www.di.ens.fr/~cousot/COUSOTpapers/publications.www/CousotCousot-POPL-77-ACM-p238--252-1977.pdf)

Biayanya juga berbeda: penutupan standar Difference Bound Matrix (DBM) untuk domain oktagon memerlukan waktu $O(n^3)$ untuk kendala rasional/riil; penanganan bilangan bulat berpresisi tinggi dapat mencapai $O(n^4)$ dalam kasus terburuk; operasi pada polihedra cembung memiliki kompleksitas eksponensial dalam kasus terburuk terhadap dimensinya. Biaya praktis bergantung pada representasi dan operasinya.

## 5. Pilar 4: Pembukti Teorema Interaktif (Coq / Lean 4 / Isabelle) dan Perbandingan Lengkap

Prinsip Curry-Howard berlaku langsung pada sistem tipe dependen seperti Coq/Rocq dan Lean 4: proposisi berpadanan dengan tipe, sedangkan bukti berpadanan dengan term. Isabelle/HOL menggunakan arsitektur inferensi bergaya LCF. Contoh CompCert dan seL4 berikut menunjukkan sifat yang telah dibuktikan dalam spesifikasi formal.

Bahasa inti Coq/Rocq adalah <strong>Calculus of Inductive Constructions (CIC)</strong>, sedangkan kernel Lean 4 memeriksa varian <strong>Calculus of Constructions</strong> yang dilengkapi tipe induktif. Keduanya berlandaskan teori tipe dependen (<a href="https://rocq-prover.org/doc/V9.3.0/refman/language/cic.html">referensi Rocq</a>; <a href="https://lean-lang.org/doc/reference/latest/Elaboration-and-Compilation/#the-kernel">referensi kernel Lean</a>).
1. <strong>CompCert (Xavier Leroy, INRIA)</strong>: Kompiler C yang diverifikasi di Coq. Dalam pengujian Csmith (PLDI 2011), tidak ditemukan kesalahan kode yang keliru pada middle-end CompCert yang diverifikasi, sedangkan kesalahan ditemukan di GCC dan LLVM. Ini adalah hasil pengujian yang terbatas pada bagian yang diuji, bukan jaminan umum bahwa tidak ada cacat. Dalam tiga tahun, studi ini melaporkan lebih dari 325 bug compiler yang sebelumnya belum diketahui kepada para pengembang. [Studi Csmith (PLDI 2011)](https://www.flux.utah.edu/paper/yang-pldi11/)
2. <strong>seL4 (Gerwin Klein et al.)</strong>: Pembuktian awal menunjukkan bahwa implementasi C yang diverifikasi mengikuti spesifikasi abstraknya. Saat itu pembuktian mencakup sekitar 7.500 baris C dan mengasumsikan compiler, assembly, kode boot, serta perangkat keras benar. Pembuktian biner dan keamanan kemudian ditambahkan untuk konfigurasi dan platform tertentu; hasil itu tidak berlaku otomatis bagi setiap build seL4. [Dokumentasi CompCert](https://compcert.org/doc/), [makalah seL4 tahun 2009](https://sel4.systems/Research/pdfs/sel4-formal-verification-os-kernel.pdf), [cakupan verifikasi](https://sel4.org/Verification/proofs.html), [statistik pembuktian](https://trustworthy.systems/projects/OLD/l4.verified/numbers)

| Paradigma Verifikasi | Fondasi Matematika | Alat & Bahasa | Otomatisasi | Aplikasi Industri Utama | Kekuatan & Kompromi |
| :--- | :--- | :--- | :--- | :--- | :--- |
| <strong>1. Verifikasi Deduktif</strong> | Logika Hoare, kalkulus $\text{wp}$, SMT | <strong>Dafny</strong>, <strong>Frama-C</strong>, <strong><a href="https://docs.adacore.com/spark2014-docs/html/ug/en/introduction.html">SPARK Ada</a></strong>, <strong>Verus</strong>, <strong>Z3</strong> | Semi-otomatis (Invarian + SMT) | Kriptografi, kontrol lalu lintas udara, <a href="https://www.amazon.science/publications/formally-verified-cloud-scale-authorization">AWS AuthV2 (diverifikasi dengan Dafny)</a> dan <a href="https://www.amazon.science/blog/how-we-built-cedar-with-automated-reasoning-and-differential-testing">Cedar</a> (model Dafny dibuktikan; implementasi Rust diuji secara diferensial) | Dapat membuktikan properti fungsional yang dispesifikasikan relatif terhadap spesifikasi formal; hasilnya bergantung pada spesifikasi dan asumsi, serta sering memerlukan invarian loop. |
| <strong>2. Model Checking</strong> | Struktur Kripke, LTL/CTL, Büchi, BDD | <strong>TLA+ (TLC)</strong>, <strong>SPIN</strong>, <strong>NuSMV</strong>, <strong>CBMC</strong> | Eksplorasi dilakukan otomatis setelah model berhingga dan properti yang diperiksa ditentukan (<a href="https://spinroot.com/spin/Man/Manual.html">manual SPIN</a>) | <strong>AWS S3 & DynamoDB</strong>, Paxos/Raft, desain CPU | Dapat menghasilkan jejak contoh penyangkal konkret di dalam model yang dianalisis; keberlakuannya pada implementasi bergantung pada kesesuaian model, dan ledakan ruang keadaan tetap menjadi batas. |
| <strong>3. Interpretasi Abstrak</strong> | Kisi lengkap, koneksi Galois, dan aproksimasi titik tetap | <strong>Astrée</strong>, <strong>Polyspace</strong>, <strong>Infer</strong> | Otomatis untuk properti yang didukung; asumsi dan alarm perlu ditinjau | Analisis Astrée pada kendali penerbangan Airbus A340; kemudian diperluas ke A380 | Menganalisis program besar untuk properti keselamatan tertentu; aproksimasi dapat menghasilkan alarm palsu. |
| <strong>4. Pembuktian Teorema Interaktif</strong> | Coq/Rocq dan Lean 4: korespondensi Curry-Howard / teori tipe dependen<br>Isabelle/HOL: logika orde lebih tinggi (HOL) / inferensi bergaya LCF | <strong>Coq (Rocq)</strong>, <strong>Lean 4</strong>, <strong>Isabelle/HOL</strong>, <strong>Agda</strong>, <strong>F&#42;</strong> | Coq/Rocq dan Lean memeriksa proof term dengan kernel kecil; Isabelle/HOL memakai aturan inferensi tepercaya bergaya LCF | CompCert, properti seL4 yang diverifikasi, dan <a href="https://project-everest.github.io/record/">lapisan record TLS 1.3 (Project Everest)</a> | Menjamin properti yang dispesifikasikan dengan asumsi tertentu; biaya pembuktian tinggi. |

Model bahasa besar dapat mengusulkan kode, invarian, dan strategi pembuktian, tetapi hasilnya bisa keliru. Alat verifikasi hanya memeriksa properti yang diformalkan berdasarkan asumsi yang dinyatakan; bantuan AI tidak menggantikan peninjauan spesifikasi, asumsi, dan dasar kepercayaan.

Verifikasi kebenaran fungsional awal seL4 memerlukan sekitar 20 tahun-orang untuk pembuktian; proyek tersebut melaporkan sekitar 25 tahun-orang untuk keseluruhan desain, dokumentasi, implementasi, dan verifikasi. Angka ini khusus untuk proyek tersebut, bukan perkiraan umum. [Statistik verifikasi seL4](https://trustworthy.systems/projects/OLD/l4.verified/numbers)

Pembuktian awal kebenaran fungsional seL4 memerlukan sekitar 20 tahun-orang; angka ini mencakup riset serta pengembangan kerangka kerja, alat pembuktian, otomasi, dan pustaka. Tim seL4 melaporkan sekitar 25 tahun-orang untuk keseluruhan proyek, termasuk desain, dokumentasi, implementasi, dan verifikasi. Ini adalah angka historis proyek tersebut, bukan estimasi umum. [Makalah asli seL4 tahun 2009](https://trustworthy.systems/publications/nicta_full_text/3783.pdf), [statistik pembuktian](https://trustworthy.systems/projects/OLD/l4.verified/numbers)
