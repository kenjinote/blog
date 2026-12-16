---
title: "Diagonalisasi dan Bentuk Normal Jordan: Metode Utama Klasifikasi Matriks Kompleks"
description: "Penjelasan rinci mengenai diagonalisasi dalam aljabar linear dan bentuk normal Jordan untuk matriks yang tidak dapat didiagonalisasi, beserta definisi dan aplikasinya."
slug: "diagonalization-and-jordan-normal-form"
date: "2026-09-20T14:50:00+09:00"
image: "eyecatch.jpg"
categories: ["mathematics"]
tags: ["linear-algebra", "matrix", "eigenvalue", "jordan-normal-form"]
---

## Pengantar

Dalam mempelajari aljabar linear, hambatan utama adalah **diagonalisasi** dan **bentuk normal Jordan**. Matriks adalah alat kuat untuk transformasi, namun sering kali sifat-sifatnya sulit dibaca secara langsung. Artikel ini menjelaskan diagonalisasi untuk menyederhanakan matriks dan bentuk Jordan untuk matriks yang tidak bisa didiagonalisasi.

## Matriks sebagai Transformasi

Matriks $n \times n$ mewakili transformasi linear yang bergantung pada "basis". Dengan basis baru yang tepat, representasi matriks menjadi lebih sederhana.

```mermaid
graph TD
    A["Matriks $A$ di basis asli"] -->|"Matriks transformasi $P$"| B["Matriks $B = P^{-1}AP$ di basis baru"]
    B -->|"Eksekusi perhitungan"| C["Hasil di basis baru"]
    C -->|"Transformasi invers $P$"| D["Hasil di basis asli"]
```

## Konsep Diagonalisasi

### Definisi Matematika

Matriks $A$ dapat didiagonalisasi jika ada matriks $P$ sedemikian rupa sehingga:

$$
P^{-1} A P = D
$$

Di mana elemen diagonal $D$ adalah **nilai eigen** $\lambda_i$, dan kolom $P$ adalah **vektor eigen** $\mathbf{v}_i$.

Syarat perlu dan cukupnya adalah $A$ memiliki $n$ vektor eigen yang bebas linear pada medan yang digunakan.

## Contoh Perhitungan

### Matriks 3x3

$$
A = \begin{pmatrix}
4 & -1 & 6 \\
2 & 1 & 6 \\
2 & -1 & 8
\end{pmatrix}
$$

**Langkah 1: Nilai eigen**
Persamaan karakteristiknya:

$$
\det\begin{pmatrix}4-\lambda&-1&6\\2&1-\lambda&6\\2&-1&8-\lambda\end{pmatrix}=-(\lambda-2)^2(\lambda-9)=0
$$

Maka nilai eigennya adalah $\lambda=2$ (multiplikitas aljabar 2) dan $\lambda=9$.

**Langkah 2: Vektor eigen**
Untuk $\lambda = 2$:
$$
\mathbf{v}_1 = \begin{pmatrix} 1 \\ 2 \\ 0 \end{pmatrix}, \quad \mathbf{v}_2 = \begin{pmatrix} -3 \\ 0 \\ 1 \end{pmatrix}
$$
Untuk $\lambda = 9$:
$$
\mathbf{v}_3 = \begin{pmatrix} 1 \\ 1 \\ 1 \end{pmatrix}
$$

**Langkah 3: Diagonalisasi**
$$
P^{-1} A P = \begin{pmatrix}
2 & 0 & 0 \\
0 & 2 & 0 \\
0 & 0 & 9
\end{pmatrix}
$$

## Mengapa Ada Matriks yang Tidak Dapat Didiagonalisasi?

Multiplikitas aljabar adalah pengulangan nilai eigen sebagai akar polinomial karakteristik; multiplikitas geometri adalah dimensi ruang eigen terkait. Hubungannya:
$$
1 \leq \text{Multiplisitas geometrik} \leq \text{Multiplisitas aljabar}
$$
Jika geometrik lebih kecil, matriks kekurangan vektor eigen dan disebut matriks cacat (defective).

### Contoh matriks yang tidak dapat didiagonalisasi

$$
B=\begin{pmatrix}1&1\\0&1\end{pmatrix}
$$

Nilai eigen $\lambda=1$ memiliki multiplikitas aljabar 2. Persamaan $(B-I)\mathbf{x}=\mathbf{0}$ memberi $x_2=0$, sehingga vektor eigen hanya kelipatan $(1,0)^T$ dan multiplikitas geometri adalah 1.

## Bentuk Normal Jordan

Di atas bilangan kompleks (atau bila polinomial karakteristik terurai menjadi faktor linear pada medan dasar), **Bentuk Normal Jordan** memberi bentuk standar yang serupa bagi matriks, termasuk yang tidak dapat didiagonalisasi.

### Blok Jordan
$$
J_k(\lambda) = \begin{pmatrix}
\lambda & 1 & 0 & \cdots & 0 \\
0 & \lambda & 1 & \cdots & 0 \\
\vdots & \vdots & \ddots & \ddots & 1 \\
0 & 0 & \cdots & 0 & \lambda
\end{pmatrix}
$$

### Vektor Eigen yang Diperumum (Generalized Eigenvectors)
$$
(A - \lambda I)^k \mathbf{v} = \mathbf{0} \quad \text{dan} \quad (A - \lambda I)^{k-1} \mathbf{v} \neq \mathbf{0}
$$

Vektor dalam rantai Jordan juga memenuhi:

$$
(A-\lambda I)\mathbf{v}_k=\mathbf{v}_{k-1},\quad (A-\lambda I)\mathbf{v}_{k-1}=\mathbf{v}_{k-2},\quad \dots,\quad (A-\lambda I)\mathbf{v}_2=\mathbf{v}_1
$$

Di sini $\mathbf{v}_1$ adalah vektor eigen biasa.

## Contoh penurunan Bentuk Normal Jordan

Untuk $B$, ambil $\mathbf{v}_1=(1,0)^T$. Vektor eigen umum $\mathbf{v}_2$ diperoleh dari $(B-I)\mathbf{v}_2=\mathbf{v}_1$:

$$
\begin{pmatrix}0&1\\0&0\end{pmatrix}\begin{pmatrix}x\\y\end{pmatrix}=\begin{pmatrix}1\\0\end{pmatrix}
$$

Diperoleh $y=1$, sedangkan $x$ bebas. Dengan memilih $x=0$, $\mathbf{v}_2=(0,1)^T$. Untuk $P=(\mathbf{v}_1\ \mathbf{v}_2)=I$, berlaku $P^{-1}BP=B$, jadi $B$ sudah merupakan satu blok Jordan.

## Aplikasi: Persamaan Diferensial Linear dan Eksponensial Matriks

Solusi $\frac{d\mathbf{x}}{dt}=A\mathbf{x}$ adalah $\mathbf{x}(t)=e^{At}\mathbf{x}(0)$. Eksponensial matriks didefinisikan dengan deret Taylor:

$$
e^{At}=I+At+\frac{1}{2!}(At)^2+\frac{1}{3!}(At)^3+\cdots
$$

Jika $A=PDP^{-1}$ dapat didiagonalisasi, maka:
$$
e^{At} = P e^{Dt} P^{-1}
$$

Untuk blok Jordan $J_k(\lambda)$:

$$
e^{J_k(\lambda)t}=e^{\lambda t}\begin{pmatrix}
1&t&\frac{t^2}{2!}&\cdots&\frac{t^{k-1}}{(k-1)!}\\
0&1&t&\cdots&\frac{t^{k-2}}{(k-2)!}\\
\vdots&\vdots&\ddots&\ddots&\vdots\\
0&0&\cdots&1&t\\
0&0&\cdots&0&1
\end{pmatrix}
$$

Ini menjelaskan munculnya suku secular seperti $te^{\lambda t}$ dan $t^2e^{\lambda t}$ pada solusi, misalnya pada resonansi dan redaman kritis.

## Teorema Cayley-Hamilton dan Polinomial Minimal

Setiap matriks persegi $n\times n$ memenuhi polinomial karakteristiknya $p(\lambda)=\det(\lambda I-A)$, yakni $p(A)=0$ (matriks nol). Ini adalah **Teorema Cayley-Hamilton**.

**Polinomial minimal** $m(\lambda)$ adalah polinomial monik berderajat terkecil dengan $m(A)=0$. Jika polinomial karakteristik terurai atas faktor linear pada medan dasar, $A$ dapat didiagonalisasi jika dan hanya jika $m$ merupakan hasil kali faktor linear yang berbeda. Pada bentuk Jordan, eksponen $(\lambda-\lambda_i)$ sama dengan ukuran blok Jordan terbesar untuk nilai eigen $\lambda_i$.

## SVD vs Diagonalisasi

Diagonalization $A=PDP^{-1}$ hanya berlaku untuk matriks persegi dan berguna menghitung pangkat atau eksponensial matriks. [SVD](/id/p/singular-value-decomposition/) $A=U\Sigma V^*$ berlaku untuk matriks $m\times n$ apa pun. Di atas bilangan kompleks, $U,V$ unitary dan $\Sigma$ berbentuk persegi panjang dengan nilai singular nonnegatif pada diagonal; untuk matriks real, faktornya ortogonal dan $V^*=V^T$. SVD memfaktorkan transformasi menjadi perubahan basis unitary (ortogonal untuk kasus real) dan penskalaan, berguna untuk kompresi data serta pseudoinvers.

```mermaid
graph LR
    A["Matriks sembarang $A$"] -->|"SVD"| B["$U \Sigma V^*$"]
    B -->|"Unitary untuk kompleks; ortogonal untuk real"| C["Kompresi data"]
    D["Matriks persegi $A$"] -->|"Diagonalisasi"| E["$P D P^{-1}$"]
    E -->|"Sangat cocok untuk iterasi"| F["Sistem Dinamis"]
```

## Aplikasi pada Sistem Dinamis dan [Rantai Markov](https://kenji.blog/id/p/markov-chain/)

Untuk sistem diskret $\mathbf{x}_{k+1}=A\mathbf{x}_k$, keadaan setelah $k$ langkah adalah $\mathbf{x}_k=A^k\mathbf{x}_0$. Jika $A=PDP^{-1}$ dapat didiagonalisasi, maka:

$$
A^k=PD^kP^{-1}
$$

$D^k$ diperoleh dengan memangkatkan setiap nilai eigen pada diagonal. Magnitudo nilai eigen dan multiplikitas nilai eigen pada lingkaran satuan membantu menganalisis perilaku jangka panjang. Pada proses stokastik seperti PageRank, analisis nilai eigen dan iterasi berguna, tetapi implementasinya tidak selalu memerlukan diagonalisasi matriks.

## Makna Diagonalisasi dalam Mekanika Kuantum

Observable fisik dalam mekanika kuantum direpresentasikan oleh matriks Hermitian. Matriks ini memiliki nilai eigen real dan dapat didiagonalisasi dengan matriks unitary. Diagonalisasi Hamiltonian menemukan keadaan eigen energi sistem.

## Keterkontrolan dan Keteramatan dalam Teori Kontrol Modern

Sistem linear time-invariant (LTI) dapat ditulis dalam ruang-keadaan:

$$
\frac{d\mathbf{x}}{dt}=A\mathbf{x}+B\mathbf{u}
$$
$$
\mathbf{y}=C\mathbf{x}+D\mathbf{u}
$$

Jika $A$ dapat didiagonalisasi, perubahan basis menyatakan sistem sebagai mode independen. Untuk sistem cacat dalam bentuk Jordan, kopling tetap ada di dalam setiap rantai Jordan. Representasi mode membantu menganalisis masukan mana yang memengaruhi suatu mode (**keterkontrolan**) dan mode mana yang dapat diamati pada keluaran (**keteramatan**).

## Komputasi Numerik dan Pemrograman

Contoh Python ini menghitung nilai eigen dan dekomposisi Schur kompleks untuk matriks real:

```python
import numpy as np
from scipy.linalg import schur, eigvals

# Matriks real 4x4
A = np.array([[5, 4, 2, 1],
              [0, 1, -1, -1],
              [-1, -1, 3, 0],
              [1, 1, -1, 2]])

# Nilai eigen
eigenvalues = eigvals(A)
print("Nilai eigen:", eigenvalues)

# Pada bentuk Schur kompleks, Z unitary dan T segitiga atas.
# Komputasi numerik sering memilih Schur daripada menghitung bentuk Jordan.
T, Z = schur(A, output='complex')
print("Matriks T:")
print(np.round(T, 4))
```

## Kesimpulan
Diagonalisasi adalah metode untuk menyederhanakan sistem, dan Jordan melengkapinya untuk segala kasus. Menguasainya sangat esensial bagi ilmu data dan fisika.
