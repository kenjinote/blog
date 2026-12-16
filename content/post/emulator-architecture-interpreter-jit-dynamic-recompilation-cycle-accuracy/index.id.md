---
title: "Mengapa Konsol Game Lama Dapat Direkreasi dengan Perangkat Lunak: Arsitektur Emulator — Interpreter, JIT Dynarec, Fastmem, dan Akurasi Siklus"
description: "Gambaran umum emulasi konsol, mulai dari interpreter dan kompilasi ulang JIT hingga pemetaan memori dan sinkronisasi chip, termasuk kompromi antara akurasi, kompatibilitas, dan kinerja."
slug: "emulator-architecture-interpreter-jit-dynamic-recompilation-cycle-accuracy"
lastmod: "2026-12-12"
date: "2026-10-14T12:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Ilmu Komputer"
tags:
  - "Emulation"
  - "Computer Architecture"
  - "JIT Compilation"
  - "Systems Programming"
  - "Computer Science"
math: true
draft: false
---
## 1. Dari silikon ke model: mesin Turing dan keadaan digital

NES, SNES, PlayStation 2, dan GameCube menggabungkan CPU dengan memori dan chip khusus. Emulator meniru perilaku yang dapat diamati dari sistem tersebut agar perangkat lunak yang dibuat untuknya dapat dijalankan di komputer lain. Tingkat kompatibilitas dan ketepatan waktu bergantung pada implementasi.

### 1.1 Mesin Turing universal dan komputabilitas

Mesin Turing universal dapat menyimulasikan perhitungan mesin lain berdasarkan deskripsi mesin dan masukan. Alan Turing membahas model ini dalam makalah 1936 [“On Computable Numbers, with an Application to the Entscheidungsproblem”](https://cs.stanford.edu/people/trevisan/cs172-07/turing36.pdf). Secara skematis:

$$U(\langle M \rangle, x) = M(x)$$

Ini adalah hasil teoretis tentang komputabilitas, bukan bukti bahwa emulator tertentu mereproduksi seluruh perilaku perangkat keras atau selalu memenuhi batas waktu nyata.

### 1.2 Rangkaian digital sebagai sistem keadaan

Model digital abstrak dapat menggambarkan logika sinkron melalui keadaan, masukan, aturan transisi, dan keluaran. Jika $S_t$ adalah keadaan pada langkah $t$ dan $I_t$ adalah masukan, kita dapat menulis:

$$S_{t+1} = \delta(S_t, I_t)$$
$$O_t = \lambda(S_t, I_t)$$

Model ini menjelaskan logika diskret. Model tersebut tidak dengan sendirinya mencakup tegangan listrik, penundaan fisik, atau semua detail pewaktuan chip.

### 1.3 Ketepatan waktu nyata

Sebagai perkiraan, frekuensi master NTSC SNES sekitar $21.477272\,\text{MHz}$. Perhitungan sederhana dengan 262 baris dan 1364 siklus master per baris menghasilkan sekitar 60,1 bingkai per detik, atau 16,64 ms per bingkai. Mode video, baris tambahan, DMA, dan domain clock independen membuat jadwal nyata lebih rumit. Emulator juga harus memperhitungkan penjadwalan, audio, dan buffering di komputer host.

---

## 2. Dasar emulasi CPU: interpreter dan kompilasi JIT

### 2.1 Interpreter switch

Interpreter sederhana mengambil instruksi tamu, mendekode opcode, lalu menjalankan handler yang sesuai di dalam loop `while` dan `switch`. Contoh C berikut hanya ilustrasi; sebagian besar instruksi dan sinkronisasi bus dihilangkan.

```c
void cpu_run_timeslice(CPUState *cpu) {
    while (cpu->cycles_remaining > 0) {
        uint8_t opcode = bus_read8(cpu, cpu->pc++);
        switch (opcode) {
        case 0xA9: /* LDA #imm */
            cpu->a = bus_read8(cpu, cpu->pc++);
            cpu->flag_z = (cpu->a == 0);
            cpu->flag_n = (cpu->a & 0x80) != 0;
            cpu->cycles_remaining -= 2;
            break;
        case 0x4C: /* JMP abs */
            cpu->pc = bus_read16(cpu, cpu->pc);
            cpu->cycles_remaining -= 3;
            break;
        default:
            cpu_raise_illegal_opcode(cpu, opcode);
            return;
        }
    }
}
```

Biaya interpreter ditentukan compiler, host, instruksi tamu, dan cara akses memori. Karena itu, tidak ada satu angka biaya atau penalti cabang yang berlaku untuk semua emulator.

### 2.2 Threaded code

Pada compiler yang mendukungnya, direct threaded code dapat memakai alamat label dan `goto` tak langsung untuk memilih handler. Teknik ini mengubah bentuk dispatch, tetapi tetap bergantung pada compiler dan arsitektur, serta tidak menghapus biaya decode dan sinkronisasi.

### 2.3 JIT dan blok dasar

Dynamic binary translation (DBT/JIT) menerjemahkan blok dasar kode tamu menjadi kode host saat program berjalan. Banyak sistem menggunakan representasi antara, tetapi arsitektur tahap, strategi cache, serta optimasinya berbeda-beda.

```mermaid
flowchart TD
    G["Instruksi tamu"] --> D["Dekode dan bentuk blok"]
    D --> I["Representasi antara, jika dipakai"]
    I --> O["Optimasi yang aman untuk sistem"]
    O --> N["Emisi kode host dan cache"]
    N --> X["Eksekusi; invalidasi saat kode berubah"]
```

Contoh flag aritmetika: implementasi harus menghasilkan flag yang sama dengan CPU tamu. Jika flag tertentu tidak dibaca sebelum ditimpa, compiler dapat menghapus perhitungan tersebut bila analisis dan semantik instruksi menjaminnya. Penghematan bergantung pada kode dan desain JIT; persentase tetap tidak dapat diasumsikan.

```nasm
; Skema konseptual: hasil dan flag tamu harus tetap sesuai
add eax, ecx
; hitung atau tunda flag tamu sesuai kebutuhan berikutnya
```

### 2.4 Cache kode dan instruksi yang berubah

JIT dapat menyimpan nilai sementara di register host atau menghubungkan blok hasil kompilasi. Perilaku ini bergantung pada backend dan kebijakan runtime. Kode tamu yang menulis ke halaman berisi kode dapat memerlukan invalidasi cache; mekanisme yang dipakai berbeda-beda. Perangkat keras tamu dan host juga dapat memiliki aturan konsistensi cache yang berbeda.

### 2.5 Perbandingan pendekatan

| Aspek | Interpreter | Threaded interpreter | JIT/DBT |
|---|---|---|---|
| Dispatch | Loop dan pemilih opcode | Dispatch melalui label, jika didukung | Kode host untuk blok yang diterjemahkan |
| Portabilitas | Dapat memakai C standar | Bergantung ekstensi compiler | Membutuhkan backend atau runtime yang sesuai |
| Optimasi lintas instruksi | Biasanya terbatas | Bergantung implementasi | Dapat dilakukan pada blok atau cakupan yang lebih luas |
| Ketepatan waktu | Kontrol granular mungkin lebih mudah | Bergantung desain | Batas blok dapat memengaruhi granularitas sinkronisasi |

---

## 3. Bus memori, MMIO, dan Fastmem

### 3.1 Peta memori dan perangkat

CPU konsol dapat membaca RAM serta register perangkat yang dipetakan ke alamat memori (MMIO). Bus mengarahkan akses ke komponen yang tepat; sebuah alamat tidak selalu menunjuk ke byte RAM biasa. Contoh skematis:

```c
uint8_t bus_read8(CPUState *cpu, uint32_t address) {
    if (is_ram(address)) return ram_read(address);
    if (is_mmio(address)) return device_read(address);
    return handle_unmapped_read(address);
}
```

Detail seperti alamat cermin, ukuran akses, efek samping register, dan waktu akses bergantung pada konsol.

### 3.3 Semantik perangkat

Pembacaan atau penulisan MMIO dapat menghapus flag, memulai DMA, atau mengubah keadaan perangkat; itu bukan akses byte biasa. Emulator perlu mengikuti dokumentasi dan hasil pengujian saat menangani efek tersebut.

### 3.2 Fastmem

Fastmem adalah keluarga teknik yang menggunakan pemetaan alamat host untuk mengurangi pemeriksaan perangkat lunak pada akses tertentu. Penerapan dapat memetakan sebagian RAM, memakai tabel, atau memakai mekanisme proteksi dan penanganan fault. Tidak semua emulator memesan ruang virtual sebesar 4 GB, dan halaman MMIO tidak selalu ditangani dengan cara yang sama.

```nasm
; Skema saja: aman hanya jika pemetaan dan pemeriksaan alamat telah disiapkan
mov eax, dword ptr [rbx + rdi]
```

Akses cepat tetap melibatkan translasi alamat dan cache prosesor. Jika akses memicu fault, handler perlu mengidentifikasi instruksi dan operasi, lalu menjalankan semantik perangkat yang benar. Desain ini memiliki batasan platform dan keamanan memori.

---

## 4. Sinkronisasi chip dan ketepatan siklus

### 4.1 Domain clock SNES

SNES memiliki CPU utama, PPU, subsistem audio, DMA, dan komponen lain dengan hubungan clock tertentu. Emulator dapat menyelaraskan komponen pada instruksi, event, scanline, atau granularitas yang lebih halus. Pilihan tersebut merupakan kompromi implementasi.

### 4.2 Efek raster

Game dapat mengubah register video ketika frame sedang dirender. Jika model emulator memperbarui layar dalam potongan besar, perubahan di tengah baris mungkin perlu dimodelkan secara khusus agar keluaran sesuai perangkat. Waktu dan detail efek bergantung pada register dan game.

```mermaid
flowchart LR
    A["CPU menulis register video"] --> B["Sinkronkan perangkat terkait"]
    B --> C["Terapkan perubahan pada titik model yang sesuai"]
    C --> D["Render sisa keluaran"]
```

### 4.3 Event dan coroutine

Sebagian emulator memakai event, scheduler, atau coroutine untuk mengoordinasikan perangkat. `libco` merupakan salah satu pustaka coroutine yang digunakan proyek tertentu; implementasi lain memiliki desain berbeda. Panggilan seperti `co_switch()` bukan ukuran biaya tetap untuk semua platform.

### 4.4 Penjadwalan dan perpindahan konteks

Scheduler menentukan kapan CPU tamu dan perangkat lain berjalan. Ukuran potongan waktu yang dipilih memengaruhi respons terhadap event; tidak ada satu granularitas yang cocok untuk semua konsol dan game. Coroutine adalah salah satu cara mengatur alur, bukan jaminan akurasi dengan sendirinya.

Near menjelaskan kompromi akurasi dan kinerja dalam tulisan [Ars Technica tahun 2011](https://arstechnica.com/gaming/2011/08/accuracy-takes-power-one-mans-3ghz-quest-to-build-a-perfect-snes-emulator/). Angka yang dilaporkan di sana menggambarkan perangkat lunak dan beban kerja pada masa itu, bukan syarat universal.

---

## 5. Perilaku numerik dan Run-Ahead

### 5.1 Floating point PlayStation 2

Emotion Engine dan vector unit PlayStation 2 memiliki perilaku numerik yang perlu diteliti ketika kompatibilitas akurat dibutuhkan. Perilaku kasus khusus dan implementasi emulasi dapat berbeda antarunit serta versi perangkat lunak. Jangan mengasumsikan bahwa semua nilai khusus IEEE 754 diperlakukan sama tanpa merujuk spesifikasi dan pengujian.

### 5.2 Run-Ahead

Run-Ahead menjalankan simulasi ke depan dan memakai state save untuk mengurangi sebagian latensi permainan, jika game, emulator, dan konfigurasi memungkinkan. Ini dapat menambah beban CPU dan tidak selalu memperbaiki latensi; hasilnya tergantung buffering game dan sistem.

Secara sederhana, prediksi untuk dua langkah dapat ditulis:

$$S'_{T-1} = \delta(S_{T-2}, I_{\text{new}}), \quad S'_T = \delta(S'_{T-1}, I_{\text{new}})$$

Persamaan ini hanya skema. Implementasi nyata perlu menyimpan dan memulihkan state, serta menangani efek samping.

---

## 6. FPGA dan pelestarian digital

### 6.1 Emulasi perangkat lunak dan FPGA

Emulator perangkat lunak memodelkan perilaku sistem dengan kode yang dijalankan CPU host. FPGA dapat dikonfigurasi untuk merealisasikan logika digital paralel, tetapi kesetiaan hasil bergantung pada desain inti, dokumentasi, dan pengujian. FPGA bukan jaminan otomatis bahwa setiap perilaku perangkat asli telah direproduksi.

### 6.2 Kode sebagai dokumentasi teknis

Kode emulator, pengujian, rekaman perilaku, dan dokumentasi perangkat keras dapat membantu pelestarian sistem digital. Semuanya perlu dipelihara dan dibandingkan dengan bukti yang tersedia; kode saja tidak menjamin pelestarian lengkap.

### 6.3 Referensi teknis

- [Makalah Alan Turing (1936)](https://cs.stanford.edu/people/trevisan/cs172-07/turing36.pdf)
- [Dolphin Emulator](https://dolphin-emu.org/)
- [Dokumentasi konfigurasi PCSX2](https://pcsx2.net/docs/)
- [Near tentang akurasi emulasi SNES](https://arstechnica.com/gaming/2011/08/accuracy-takes-power-one-mans-3ghz-quest-to-build-a-perfect-snes-emulator/)
- [libco](https://github.com/ares-emulator/libco)
- [RetroArch: Latensi dan Run-Ahead](https://docs.libretro.com/guides/runahead/)
