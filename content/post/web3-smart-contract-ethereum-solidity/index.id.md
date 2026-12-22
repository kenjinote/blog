---
title: "Struktur Smart Contract dan EVM (Ethereum Virtual Machine)"
description: "Bagaimana komputer terdesentralisasi bekerja, di mana 'kode adalah hukum'."
date: 2026-09-27T23:49:43+09:00
slug: "web3-smart-contract-ethereum-solidity"
categories: ["software-development", "blockchain"]
tags: ["tech", "blockchain", "ethereum", "smart-contract", "web3"]
image: "eyecatch.jpg"
---

# Struktur Smart Contract dan EVM (Ethereum Virtual Machine): Bagaimana Komputer Terdesentralisasi Bekerja, di Mana 'Kode Adalah Hukum'

Menelusuri sejarah teknologi blockchain, sementara Bitcoin memantapkan konsep "mata uang digital terdesentralisasi", Ethereum membuka jalan sebagai "komputer terdesentralisasi". Inti dari revolusi ini adalah "Smart Contract" dan fondasi untuk menjalankannya, yaitu "EVM (Ethereum Virtual Machine)".

Artikel ini akan membahas secara mendalam dari sudut pandang teknis bagaimana smart contract beroperasi, arsitektur yang dimiliki oleh EVM, dan mengapa sistem tersebut dirancang sedemikian rupa.

## 1. Mengapa Ethereum Dibutuhkan: Keterbatasan Script Bitcoin

Konsep smart contract itu sendiri telah diusulkan oleh kriptografer Nick Szabo pada tahun 1990-an, tetapi teknologi blockchain-lah yang mengimplementasikannya secara praktis. Bitcoin juga dilengkapi dengan bahasa skrip (Bitcoin Script) untuk memverifikasi keabsahan transaksi. Namun, skrip Bitcoin secara sengaja dirancang agar "Turing Incomplete" (Turing tidak lengkap).


Ketidaklengkapan Turing berarti Bitcoin Script tidak mendukung loop umum atau lompatan seperti `goto`, sehingga eksekusinya lebih mudah diperkirakan. Namun, Bitcoin Script memiliki opcode kondisional seperti `OP_IF`. Hal ini membantu membatasi eksekusi saat node memvalidasi transaksi dan mengurangi risiko DoS akibat loop tak terbatas. Batasan tersebut juga menyulitkan pembuatan kontrak keuangan kompleks dan aplikasi terdesentralisasi, sehingga mendorong kebutuhan platform yang lebih terprogram seperti Ethereum ([Bitcoin Developer Guide](https://developer.bitcoin.org/devguide/transactions.html)).

## 2. Apa Itu EVM (Ethereum Virtual Machine)?

EVM adalah jantung dari jaringan Ethereum, dan sering disebut sebagai "komputer terdesentralisasi global". Ribuan node yang tersebar di seluruh dunia berbagi state (keadaan) yang sama persis dan menjalankan kode yang sama.

EVM adalah sebuah "mesin virtual" yang tidak bergantung pada perangkat keras atau sistem operasi tertentu. Meskipun mirip dengan JVM (Java Virtual Machine) di Java, EVM berbeda dalam hal sinkronisasi dan operasinya di seluruh node di seluruh dunia. Pengembang menulis smart contract dalam bahasa tingkat tinggi seperti Solidity atau Vyper, dan "bytecode" yang dihasilkan setelah kompilasi dijalankan pada EVM.

### Model Eksekusi Mesin Stack (Stack Machine)

Fitur utama dari arsitektur EVM adalah bahwa ia merupakan "Stack Machine" (Mesin Stack). Berbeda dengan mesin register (seperti arsitektur CPU umum x86 atau ARM), EVM menggunakan struktur data yang disebut "stack" (LIFO: Last-In-First-Out) untuk melakukan operasi perhitungan.

Misalnya, ketika menghitung "2 + 3", kode assembly EVM (opcode) akan terlihat seperti ini:

1. `PUSH1 0x02` (Mendorong 2 ke dalam stack)
2. `PUSH1 0x03` (Mendorong 3 ke dalam stack)
3. `ADD` (Mengambil dua nilai dari stack, menjumlahkannya, dan menaruh hasilnya, yaitu 5, kembali ke dalam stack)

Keuntungan dari mesin stack adalah opcodenya sederhana, sehingga memudahkan untuk menjaga implementasi mesin virtual tetap ringan dan aman. Karena node Ethereum diharuskan dapat beroperasi bahkan pada perangkat keras dengan spesifikasi rendah, keringanan ini sangat penting. Kedalaman stack dibatasi maksimal 1024, dan ukuran data yang ditangani utamanya adalah word length 256-bit (32 byte). Ini dirancang untuk melakukan perhitungan hash kriptografi (Keccak-256) dan tanda tangan (secp256k1) secara efisien.

## 3. Gas: Membatasi Eksekusi Transaksi dengan Anggaran Terbatas

Gas membatasi komputasi setiap transaksi dengan anggaran terbatas. Eksekusi, termasuk loop tak terbatas, berhenti saat anggaran habis; ini tidak menyelesaikan Halting Problem secara teoretis.

Gas adalah "bahan bakar" yang dikonsumsi saat melakukan komputasi atau menyimpan data pada EVM. Saat pengguna menjalankan smart contract (menerbitkan transaksi), mereka harus membayar ETH (Ether) sebagai biaya untuk mengeksekusi transaksi tersebut.

- Biaya Gas sebuah opcode bergantung pada operasi dan perubahan state. `ADD` berbiaya 3 Gas; biaya `SSTORE` berubah sesuai nilai slot penyimpanan dan aturan protokol, sehingga tidak selalu 20.000 Gas ([EIP-2200](https://eips.ethereum.org/EIPS/eip-2200)).
- Dalam transaksi EIP-1559, pengirim menetapkan `Gas Limit`, `maxFeePerGas`, dan `maxPriorityFeePerGas`. Transaksi lama menggunakan `gasPrice` ([EIP-1559](https://eips.ethereum.org/EIPS/eip-1559)).
- EVM menghabiskan Gas saat menjalankan instruksi; biaya dihitung dari Gas yang benar-benar digunakan. Batas yang tidak terpakai tidak dikenai biaya.
- Saat Gas habis, eksekusi berhenti dan perubahan state transaksi dibatalkan, tetapi biaya Gas yang telah digunakan tetap dibayar. Pada EIP-1559, biaya dasar dibakar dan biaya prioritas dibayarkan kepada validator. Gas Limit membatasi sumber daya tiap transaksi, bukan menyelesaikan Halting Problem secara teoretis.

Dengan demikian, transaksi yang berisi loop tak terbatas berhenti saat anggaran Gas terbatasnya habis. Gas membatasi sumber daya tiap transaksi, bukan menyelesaikan Halting Problem.

## 4. Model World State: Manajemen State Menggunakan Patricia Trie

Jika Bitcoin menggunakan model UTXO (Unspent Transaction Output), Ethereum mengadopsi "model state berbasis akun".

Ada dua jenis akun dalam dunia Ethereum:
1. **EOA (Externally Owned Account)**: Akun umum yang dikelola oleh manusia menggunakan kunci privat (private key).
2. **Contract Account**: Akun tempat kode dan data smart contract disimpan. Tidak memiliki kunci privat, dan hanya dikontrol oleh kode.

State keseluruhan jaringan Ethereum (saldo semua akun dan data smart contract) dikelola sebagai "World State". Untuk mengelola struktur data yang sangat besar ini secara efisien, aman, dan membuatnya tidak dapat dirusak, Ethereum menggunakan struktur data yang disebut "Modified Merkle Patricia Trie".

```mermaid
graph TD
    A["World State (Keseluruhan State)"] -- "Root Hash" --> B["State Root (Dicatat di block header)"]
    A -- "Informasi Akun" --> C["Account A (EOA)"]
    A -- "Informasi Akun" --> D["Account B (Contract)"]
    D -- "State Kontrak" --> E["Storage Trie"]
    E -- "Variabel 1" --> F["Value X"]
    E -- "Variabel 2" --> G["Value Y"]
```

Keuntungan dari struktur ini adalah memudahkan pembuatan "bukti kriptografi" (cryptographic proof) untuk state tertentu. Bahkan jika hanya sebagian kecil dari state (misalnya, satu variabel dari sebuah kontrak) yang diubah, Root Hash akan berubah secara berantai, sehingga ketidaksesuaian atau gangguan pada state dapat langsung terdeteksi di seluruh jaringan. Hal ini memungkinkan node untuk menyinkronkan dan memverifikasi sejumlah besar data secara efisien.

## 5. Siklus Hidup Kode Solidity: Dari Deployment Hingga Eksekusi

Terakhir, mari kita lihat siklus hidup bagaimana kode yang ditulis dalam Solidity oleh pengembang berfungsi sebagai "hukum" di Ethereum.

### 1. Kompilasi
Kode sumber Solidity yang ditulis oleh pengembang diubah oleh kompiler (`solc`) menjadi "bytecode" yang dapat dipahami oleh EVM dan "ABI (Application Binary Interface)" yang mendefinisikan antarmuka kontrak.

### 2. Deployment (Creation Transaction)
Bytecode dikirim dalam transaksi pembuatan tanpa tujuan (`to`). Kode pada alamat yang telah di-deploy biasanya tidak dapat diubah, tetapi proxy dapat mengarahkan panggilan ke implementasi yang dapat diperbarui. Sejak Dencun, `SELFDESTRUCT` mentransfer ETH tetapi biasanya tidak menghapus kode atau storage, kecuali kontrak dibuat dalam transaksi yang sama ([EIP-6780](https://eips.ethereum.org/EIPS/eip-6780)).

### 3. Eksekusi (Message Call)
Pengguna (EOA) atau smart contract lainnya menjalankan kontrak dengan mengirimkan transaksi yang berisi data pemanggilan fungsi (pemilih fungsi dan argumen). EVM memuat bytecode kontrak dari World State, menggunakan data yang ditentukan sebagai input untuk mengoperasikan mesin stack, dan memperbarui state.

### Makna Sesungguhnya dari "Kode Adalah Hukum (Code is Law)"

Kontrak berjalan menurut aturan EVM, tetapi proxy atau hak admin dapat mengizinkan upgrade atau penghentian sementara. Karena itu, sensor, downtime, atau campur tangan pihak ketiga tidak selalu mustahil. DeFi dan DAO perlu memeriksa hak tersebut serta risiko operasional.

Namun, ini juga berarti kenyataan pahit bahwa "bug juga akan menjadi hukum". Jika terdapat kerentanan dalam kode, dana dapat terkuras (Insiden The DAO adalah contoh tipikalnya). Oleh karena itu, dalam pengembangan smart contract, tingkat audit keamanan dan desain fail-safe (sistem aman saat gagal) yang diperlukan sangat jauh berbeda dimensinya dibandingkan dengan pengembangan Web tradisional.

## Kesimpulan

Kemunculan Ethereum dan EVM membawa "programabilitas" ke blockchain, yang sebelumnya hanya sekadar jaringan pembayaran, dan membuka paradigma baru yang disebut Web3.
Meskipun menerobos keterbatasan skrip Bitcoin yang Turing Incomplete, visi besar komputer terdesentralisasi terwujud dengan menggabungkan insentif ekonomi menggunakan Gas, manajemen state yang kuat melalui Patricia Trie, dan mesin stack (EVM) yang sederhana dan kokoh.

Pemahaman mendalam tentang arsitektur smart contract merupakan langkah pertama untuk mengetahui potensi dan keterbatasan sistem terdesentralisasi di era Web3, serta untuk membangun DApps yang lebih aman dan inovatif.
