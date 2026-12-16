---
title: "Mempertimbangkan Kembali Design Pattern: Apakah GoF Kuno? Praktik Terbaik Modern"
description: "Pola desain GoF diusulkan pada tahun 1994. Apakah itu masih berlaku dalam bahasa pemrograman modern saat ini? Kami mempertimbangkan praktik terbaik desain modern secara mendalam, menggabungkan pengaruh pemrograman fungsional dan paradigma baru."
slug: "design-patterns-modern-practices"
date: "2026-09-21T02:58:36+09:00"
image: "eyecatch.jpg"
categories:
  - "architecture"
  - "programming"
tags:
  - "design-patterns"
  - "gof"
  - "functional-programming"
  - "modern-languages"
---

## 1. Pendahuluan: Kutukan dan Pembebasan GoF

Pada tahun 1994, sebuah buku monumental dalam sejarah rekayasa perangkat lunak, "Design Patterns: Elements of Reusable [Object-Oriented](https://kenji.blog/id/p/oop-vs-fp-vs-dop/) Software" (umumnya dikenal sebagai buku **GoF**), diterbitkan. Buku ini mengkatalogkan praktik terbaik untuk desain berorientasi objek menggunakan bahasa-bahasa pada masa itu seperti C++ dan Smalltalk ke dalam 23 pola, memberikan kosakata umum bagi para pengembang di seluruh dunia.

Namun, saat ini kita semakin sering mendengar argumen bahwa **"Pola GoF sudah kuno"**. Latar belakangnya meliputi evolusi bahasa pemrograman, penyebaran paradigma pemrograman fungsional (FP), dan kebangkitan sistem terdistribusi *cloud-native*.

Dalam artikel ini, kita akan menggali lebih dalam tentang posisi pola GoF dalam pengembangan perangkat lunak modern, dan apa saja praktik terbaik modern saat ini, beserta contoh kode dan diagram.

## 2. Apa Itu Design Pattern? Mengapa Mereka Diciptakan?

*Design pattern* atau pola desain adalah **"solusi umum untuk masalah yang sering terjadi dalam konteks tertentu"**. Sebagian besar masalah yang coba diselesaikan oleh GoF sebenarnya adalah *workaround* (solusi sementara) untuk mengimbangi "kurangnya fitur bahasa pada saat itu".

Dengan fungsi kelas satu, Strategy sederhana sering dapat diteruskan sebagai fungsi. Command tetap dapat berupa objek bila perlu menyimpan state, dimasukkan ke antrean atau diserialisasi, maupun mendukung undo. Banyaknya boilerplate bergantung pada bahasa dan kebutuhan; tidak ada rumus kompleksitas umum seperti O(C × I) untuk pola GoF.

## 3. Evaluasi Ulang Modern dari Pola GoF dan Alternatifnya

Di sini, kita akan melihat beberapa pola GoF representatif dan bagaimana mereka telah digantikan dalam bahasa modern (TypeScript, Kotlin, [Rust](https://kenji.blog/id/p/webassembly-wasm-current-future/), dll.).

### 3.1. Pola Strategy: Disingkirkan oleh Fungsi Kelas Pertama

Pola `Strategy` mendefinisikan keluarga algoritma, mengenkapsulasi masing-masing algoritma, dan membuatnya dapat dipertukarkan.

Untuk Strategy sederhana, meneruskan fungsi sering sudah cukup. Kelas dan antarmuka tetap berguna jika strategi memerlukan state, beberapa operasi, atau tipe eksplisit.

```java
// Definisi antarmuka
interface DiscountStrategy {
    double applyDiscount(double price);
}

// Implementasi strategi konkret
class HalfPriceDiscount implements DiscountStrategy {
    public double applyDiscount(double price) {
        return price * 0.5;
    }
}

// Konteks
class ShoppingCart {
    private DiscountStrategy strategy;

    public ShoppingCart(DiscountStrategy strategy) {
        this.strategy = strategy;
    }

    public double calculateTotal(double price) {
        return strategy.applyDiscount(price);
    }
}
```

**Pendekatan Modern (TypeScript / Fungsional)**

Dalam bahasa modern, cukup meneruskan fungsi itu sendiri sebagai argumen (*higher-order functions*). Hierarki antarmuka atau kelas tidak diperlukan.

```typescript
// Alias tipe sudah cukup
type DiscountStrategy = (price: number) => number;

// Strategi hanyalah sebuah fungsi
const halfPriceDiscount: DiscountStrategy = price => price * 0.5;

// Konteks juga merupakan fungsi atau kelas sederhana
class ShoppingCart {
    constructor(private discount: DiscountStrategy) {}

    calculateTotal(price: number): number {
        return this.discount(price);
    }
}

// Contoh penggunaan
const cart = new ShoppingCart(halfPriceDiscount);
```

### 3.2. Pola Observer: Sublimasi ke Pemrograman Reaktif

Pola `Observer`, yang memberitahu objek-objek dependen tentang perubahan status, sangat penting dalam pengembangan GUI modern dan pemrosesan asinkron, namun cara penerapannya telah banyak berkembang. Pustaka dan kerangka kerja seperti Rx (Reactive Extensions), Kotlin Flow, dan Swift Combine kini mengambil peran tersebut.

```mermaid
sequenceDiagram
    participant Subject as "Sumber Data (Flow/Observable)"
    participant Observer1 as "Komponen UI"
    participant Observer2 as "Sistem Logging"
    
    Subject->>Observer1: "Pembaruan status (State A)"
    Subject->>Observer2: "Pembaruan status (State A)"
    Note over Observer1: "Render ulang secara otomatis"
```

Dalam **pendekatan gaya GoF tradisional**, penerapan yang merepotkan diperlukan untuk mendaftarkan Observer ke Subject dan memanggil metode `update()` dalam sebuah perulangan.

Pustaka seperti Kotlin Flow dan API stream pada platform dapat menyediakan mekanisme notifikasi, sehingga aplikasi sering tidak perlu membuatnya sendiri dari awal. Dukungan bergantung pada bahasa dan pustakanya.

```kotlin
import kotlinx.coroutines.*
import kotlinx.coroutines.flow.*

class WeatherStation {
    private val _temperature = MutableStateFlow(0.0)
    val temperature: StateFlow<Double> = _temperature.asStateFlow()

    fun updateTemperature(newTemp: Double) {
        _temperature.value = newTemp
    }
}

fun main() = runBlocking {
    val weatherStation = WeatherStation()
    val observer = launch {
        weatherStation.temperature.collect { temp ->
            println("Temperature updated: $temp")
        }
    }
    weatherStation.updateTemperature(20.0)
    observer.cancelAndJoin()
}
```

Karena *stream* asinkron didukung pada tingkat bahasa, tidak perlu lagi membuat mekanisme notifikasi Anda sendiri.

### 3.3. Pola Visitor: Pencocokan Pola dan Tipe Data Aljabar (ADT)

Pola `Visitor` memisahkan struktur data dari pemrosesan di atasnya, namun memiliki masalah di mana implementasinya sangat kompleks dan berlawanan dengan intuisi (membutuhkan *double dispatch*).

Tipe data aljabar dan pattern matching dapat menggantikan Visitor bila kumpulan variannya tertutup. Keduanya memudahkan pemeriksaan semua varian saat menambah tipe; Visitor sering memudahkan penambahan operasi tanpa mengubah tipe data. Pilih berdasarkan bagian desain yang diperkirakan berkembang.

Pada kumpulan varian yang tertutup, pattern matching dapat menghindari rangkaian double dispatch `accept`/`visit`. Pemeriksaan exhaustiveness membantu jika compiler dapat mengenali semua varian.

```rust
// Tipe data aljabar (Enum dengan varian)
enum Shape {
    Circle { radius: f64 },
    Rectangle { width: f64, height: f64 },
}

// Menggunakan pencocokan pola sebagai pengganti kelas Visitor
fn calculate_area(shape: &Shape) -> f64 {
    match shape {
        Shape::Circle { radius } => std::f64::consts::PI * radius * radius,
        Shape::Rectangle { width, height } => width * height,
    }
}
```

Dengan cara ini, rantai metode `accept` dan `visit` sama sekali tidak diperlukan, sehingga tujuan kode menjadi jelas. Keamanan juga meningkat secara drastis karena kompiler memeriksa kelengkapan (*exhaustiveness* - apakah semua kasus telah ditangani).

### 3.4. Pola Singleton: Pola Anti-Terburuk?

Singleton berbasis kelas dengan titik akses global seperti `getInstance()` dapat menyembunyikan dependensi dan menyulitkan pengujian. Instance bersama tidak otomatis merupakan antipola; risikonya bergantung pada akses dan masa hidup.

Dalam praktik terbaik modern, siklus hidup dikelola menggunakan **Injeksi Dependensi (Dependency Injection: DI)**.

```mermaid
graph TD
    A["Container DI"] -->|"Menyuntikkan sebagai Singleton"| B("Koneksi Basis Data")
    A -->|"Menyuntikkan sebagai Singleton"| C("Logger")
    D["Layanan A"] -->|"Bergantung pada"| B
    E["Layanan B"] -->|"Bergantung pada"| B
```

Kontainer DI seperti Spring, NestJS, dan Dagger/Hilt dapat mengelola instance bersama dengan cakupan Singleton. Ini berbeda dari kelas yang menyediakan titik akses globalnya sendiri. Keamanan akses serentak juga perlu disesuaikan dengan kebutuhan.

## 4. Pola Desain dalam Pemrograman Fungsional

Pemrograman fungsional juga memiliki abstraksi desain yang dapat digunakan kembali. Beberapa, seperti monad, berakar pada teori kategori, tetapi tidak semua pola fungsional berasal darinya. Fokusnya di sini adalah merangkai komputasi dalam program.

### 4.1. Pengendalian Efek Samping dengan [Monad](https://kenji.blog/id/p/functional-programming-concepts-pure-functions-monads/)

`Maybe`/`Option` dapat menyatakan ketiadaan nilai, sedangkan `Either`/`Result` menyatakan keberhasilan atau kegagalan. `bind` merangkai komputasi yang membawa konteks tersebut. Ini bukan pengganti satu-banding-satu untuk Null Object atau penanganan exception, dan tidak membungkus semua efek samping di dalam tipe.

`Maybe` (atau `Option`) menyatakan nilai yang tidak ada; `Either` (atau `Result`) menyatakan salah satu dari dua hasil, biasanya nilai atau error. Sebagai monad, keduanya merangkai komputasi yang memperhitungkan ketiadaan atau kegagalan.

$$
f: A \rightarrow M[B]
$$
$$
g: B \rightarrow M[C]
$$
$$
bind: M[A] \times (A \rightarrow M[B]) \rightarrow M[B]
$$

**Tipe Result di [Rust](https://kenji.blog/id/p/webassembly-wasm-current-future/) (Aplikasi dari [Monad](https://kenji.blog/id/p/functional-programming-concepts-pure-functions-monads/) Either)**

```rust
fn divide(numerator: f64, denominator: f64) -> Result<f64, String> {
    if denominator == 0.0 {
        Err("Cannot divide by zero".to_string())
    } else {
        Ok(numerator / denominator)
    }
}

// Komposisi penanganan kesalahan (flatMap / and_then)
fn main() {
    let result = divide(10.0, 2.0).and_then(|res| divide(res, 2.0));
    println!("{result:?}");
}
```

## 5. Pola GoF yang Bertahan atau Berevolusi di Era Modern

Tidak semua pola GoF telah punah. Pola-pola yang bekerja di batas-batas arsitektur masih sangat penting hingga saat ini.

1. **Facade**: Konsep menyediakan antarmuka sederhana untuk subsistem yang kompleks telah berkembang menjadi [API Gateway](https://kenji.blog/id/p/microservices-architecture-bff-api-gateway/) (BFF: [Backend for Frontend](https://kenji.blog/id/p/microservices-architecture-bff-api-gateway/)) dalam arsitektur layanan mikro.
2. **Adapter**: Berperan penting dalam menjaga *loose coupling* sistem sebagai "port dan adapter" dalam Clean Architecture / Hexagonal Architecture, serta untuk integrasi dengan sistem eksternal.
3. **Decorator**: Decorator GoF membungkus objek untuk menambahkan perilaku. Decorator `@` di Python dan TypeScript adalah fitur bahasa yang membungkus atau mengubah fungsi maupun kelas. Idenya mirip, tetapi mekanismenya berbeda.

## 6. Kesimpulan: Menerima Pergeseran Paradigma

Jawaban atas pertanyaan **"Apakah GoF kuno?"** adalah "YA untuk apa yang telah diserap sebagai fitur bahasa, namun TIDAK sebagai konsep desain abstrak".

Desain yang dulunya membutuhkan puluhan baris hierarki kelas kini dapat diekspresikan dalam beberapa baris fungsi atau enum dalam bahasa modern. Sebagai *software engineer*, kita tidak boleh terpaku pada bentuk GoF (diagram kelas dan detail implementasi), melainkan fokus pada esensi **"masalah apa yang coba mereka selesaikan"**.

Praktik terbaik modern adalah sebagai berikut:

- **Komposisi alih-alih pewarisan**, jika mengurangi keterikatan tanggung jawab
- **Fungsi alih-alih kelas Strategy satu operasi**, bila state atau banyak operasi tidak diperlukan
- **ADT dan pattern matching untuk varian tertutup**; Visitor cocok untuk tipe stabil dengan operasi yang berubah
- **Pengelolaan siklus hidup lewat DI alih-alih kelas Singleton global yang dikelola sendiri**
- **Imutabilitas dan fungsi murni daripada mutasi status**

Pola desain belum mati. Mereka hanya berubah wujud menjadi lebih elegan seiring dengan evolusi bahasa pemrograman.
