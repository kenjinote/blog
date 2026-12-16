---
title: "固有値と固有ベクトル：行列による変換で「向きが変わらない」特別なベクトルとその応用"
description: "線形代数における最も重要な概念の一つである固有値と固有ベクトルについて、その幾何学的な意味から具体的な計算方法、そして機械学習や物理学における応用まで詳しく解説します。Pythonによる実装例も交えながら、直感的な理解を目指します。"
slug: "eigenvalues-and-eigenvectors"
date: "2026-09-20T14:40:00+09:00"
image: "eyecatch.jpg"
categories: ["mathematics"]
tags: ["linear-algebra", "eigenvalue", "eigenvector", "math", "machine-learning", "python", "data-science"]
---

## はじめに

線形代数を学ぶ際、多くの人が最初の壁として感じるのが「行列の乗算」や「[行列式](/p/geometric-meaning-of-determinant/)」かもしれません。しかし、それらを乗り越えた先にある **固有値** (Eigenvalue) と **固有ベクトル** (Eigenvector) こそが、線形代数が現代の科学や工学において絶大な威力を発揮する源泉です。

PCAやPageRank、構造物の振動解析、量子力学など、固有値と固有ベクトルは多くの分野で使われます。ただし、各分野で対象となる行列や演算子、解釈は異なります。本記事では、数式を追うだけでなく、その「幾何学的な意味」を直感的に理解することを目標とし、実践的な計算手法から実世界での応用までを網羅的に解説します。

## 行列による線形変換と幾何学的直観

[固有値と固有ベクトル](https://kenji.blog/p/eigenvalues-and-eigenvectors/)を理解するためには、まず「行列とは何か」という視点を変える必要があります。行列は単なる数字の並びではありません。空間における **変換器 (Transformation)** です。

あるベクトル $\mathbf{v}$ に行列 $A$ を掛けるという操作 $A\mathbf{v}$ は、ベクトル $\mathbf{v}$ を別のベクトル $\mathbf{v}'$ に変換することを意味します。

$$ \mathbf{v}' = A\mathbf{v} $$

固有ベクトルはゼロベクトルではなく、変換後も元のベクトルと同じ一次元部分空間上にとどまるベクトルです。実行列でも固有値・固有ベクトルが複素数になる場合があり、そのとき対応する実固有ベクトルは存在しないことがあります。固有値は、向きが保たれる直線上での倍率を表し、負なら向きが反転します。

幾何学的には、空間を引き伸ばしたり回転させたりするような線形変換を行った際、変換の前後で同一線上に留まるベクトルを探す作業に他なりません。

```mermaid
graph LR
    A["入力ベクトル v"] -->|"行列 A による変換"| B["出力ベクトル Av"]
    C["固有ベクトル x"] -->|"行列 A による変換"| D["出力ベクトル Ax = λx"]
    style C stroke:#ff9900,stroke-width:2px
    style D stroke:#ff9900,stroke-width:2px
```

## [固有値と固有ベクトル](https://kenji.blog/p/eigenvalues-and-eigenvectors/)の定義と数学的背景

数学的には、正方行列 $A$ に対して、次の条件を満たすゼロではないベクトル $\mathbf{v}$ と、スカラー $\lambda$ が存在するとき、$\mathbf{v}$ を行列 $A$ の **固有ベクトル**、$\lambda$ を **固有値** と呼びます。

$$ A\mathbf{v} = \lambda \mathbf{v} $$

ここで重要なのは、左辺は「行列とベクトルの積」、右辺は「スカラーとベクトルの積」であるということです。行列による複雑な多次元の変換が、特定の方向（固有ベクトル）に対しては単なる定数倍（1次元の拡縮）に等しくなるという、非常にシンプルな関係に帰着します。

この式を変形してみましょう。単位行列を $I$ とすると、$\mathbf{v} = I\mathbf{v}$ と書けるので、

$$ A\mathbf{v} = \lambda I\mathbf{v} $$
$$ A\mathbf{v} - \lambda I\mathbf{v} = \mathbf{0} $$
$$ (A - \lambda I)\mathbf{v} = \mathbf{0} $$

この方程式を満たす非ゼロのベクトル $\mathbf{v}$ が存在するための必要十分条件は、行列 $(A - \lambda I)$ が逆行列を持たないこと、すなわちその[行列式](/p/geometric-meaning-of-determinant/)がゼロになることです。

$$ \det(A - \lambda I) = 0 $$

これを **特性方程式 (Characteristic Equation)** または **固有方程式** と呼びます。

## 特性方程式と具体的な計算手順

それでは、具体的な $2 \times 2$ 行列を用いて、手計算で[固有値と固有ベクトル](https://kenji.blog/p/eigenvalues-and-eigenvectors/)を求めてみましょう。線形代数の試験などでも頻出のステップです。

例として、次の行列 $A$ を考えます。

$$
A = \begin{pmatrix} 4 & 1 \\ 2 & 3 \end{pmatrix}
$$

### ステップ 1: 固有値の計算

まず、特性方程式 $\det(A - \lambda I) = 0$ を解いて固有値 $\lambda$ を求めます。

$$
A - \lambda I = \begin{pmatrix} 4 & 1 \\ 2 & 3 \end{pmatrix} - \begin{pmatrix} \lambda & 0 \\ 0 & \lambda \end{pmatrix} = \begin{pmatrix} 4-\lambda & 1 \\ 2 & 3-\lambda \end{pmatrix}
$$

[行列式](/p/geometric-meaning-of-determinant/)を計算します。たすき掛けの要領で計算します。

$$
\det(A - \lambda I) = (4-\lambda)(3-\lambda) - (1)(2) = (\lambda^2 - 7\lambda + 12) - 2 = \lambda^2 - 7\lambda + 10
$$

これをゼロと置きます。

$$
\lambda^2 - 7\lambda + 10 = 0
$$

因数分解すると、

$$
(\lambda - 2)(\lambda - 5) = 0
$$

したがって、固有値は $\lambda_1 = 2$ と $\lambda_2 = 5$ になります。

### ステップ 2: 固有ベクトルの計算

それぞれの固有値に対して、固有ベクトルを求めます。$(A - \lambda I)\mathbf{v} = \mathbf{0}$ を解きます。$\mathbf{v} = \begin{pmatrix} x \\ y \end{pmatrix}$ とします。

**ケース 1: 固有値が 2 の場合**

$$
(A - 2I) \begin{pmatrix} x \\ y \end{pmatrix} = \begin{pmatrix} 2 & 1 \\ 2 & 1 \end{pmatrix} \begin{pmatrix} x \\ y \end{pmatrix} = \begin{pmatrix} 0 \\ 0 \end{pmatrix}
$$

これにより $2x + y = 0$ という方程式が得られます。$y = -2x$ ですから、固有ベクトルは定数 $c$ を用いて $\begin{pmatrix} c \\ -2c \end{pmatrix}$ と書けます。最もシンプルな形として $x = 1$ と置くと、

$$
\mathbf{v}_1 = \begin{pmatrix} 1 \\ -2 \end{pmatrix}
$$

となります。

**ケース 2: 固有値が 5 の場合**

$$
(A - 5I) \begin{pmatrix} x \\ y \end{pmatrix} = \begin{pmatrix} -1 & 1 \\ 2 & -2 \end{pmatrix} \begin{pmatrix} x \\ y \end{pmatrix} = \begin{pmatrix} 0 \\ 0 \end{pmatrix}
$$

これにより $-x + y = 0$、つまり $x = y$ となります。先ほどと同様にシンプルな整数比を選ぶと、固有ベクトルの一つは、

$$
\mathbf{v}_2 = \begin{pmatrix} 1 \\ 1 \end{pmatrix}
$$

となります。

これで、行列 $A$ の[固有値と固有ベクトル](https://kenji.blog/p/eigenvalues-and-eigenvectors/)がすべて求まりました。

## Pythonによる[固有値と固有ベクトル](https://kenji.blog/p/eigenvalues-and-eigenvectors/)の計算

現代の実務において、大きな行列の固有値を手計算で求めることはありません。Pythonの数値計算ライブラリであるNumPyを使用すれば、わずか数行で計算が可能です。

```python
import numpy as np

# 行列Aの定義
A = np.array([[4, 1],
              [2, 3]])

# 固有値と固有ベクトルを計算
eigenvalues, eigenvectors = np.linalg.eig(A)

print("固有値 (Eigenvalues):", eigenvalues)
print("固有ベクトル (Eigenvectors):\n", eigenvectors)

# 出力イメージ:
# 固有値 (Eigenvalues): [5. 2.]
# 固有ベクトル (Eigenvectors):
#  [[ 0.70710678 -0.4472136 ]
#   [ 0.70710678  0.89442719]]
```

NumPyの `np.linalg.eig` は、固有値と、対応する正規化済み固有ベクトルを列に並べた行列を返します。出力順序は保証されないため、固有値と同じ添字の列を組にして確認します。固有ベクトルは任意の非ゼロ定数倍も同じ固有空間を表すため、表示された符号やスケールが手計算と異なることがあります。

## 行列の対角化とその強力な恩恵

[固有値と固有ベクトル](https://kenji.blog/p/eigenvalues-and-eigenvectors/)の最も重要な応用のひとつが **行列の[対角化](/p/diagonalization-and-jordan-normal-form/)** です。[対角化](/p/diagonalization-and-jordan-normal-form/)は、$A$ に $n$ 個の線形独立な固有ベクトルがある場合に、固有ベクトルを列に並べた可逆行列 $P$ と対角行列 $D$ を用いて次のように表す分解です。すべての正方行列が対角化できるわけではありません。

分解 $A=PDP^{-1}$ が成り立つのは、$A$ が対角化可能な場合に限ります。つまり、$n\times n$ 行列が $n$ 個の一次独立な固有ベクトルを持つ必要があります。

$$ A = P D P^{-1} $$

ここで、$P$ は固有ベクトルを列ベクトルとして並べた行列、$D$ は対応する固有値を対角成分に持つ対角行列です。

先ほどの例を用いると、

$$
P = \begin{pmatrix} 1 & 1 \\ -2 & 1 \end{pmatrix}, \quad D = \begin{pmatrix} 2 & 0 \\ 0 & 5 \end{pmatrix}
$$

となります。この[対角化](/p/diagonalization-and-jordan-normal-form/)がなぜ重要なのでしょうか？それは、**行列の累乗計算が劇的に簡単になる** からです。

たとえば、$A$ を $100$ 乗したいとします。$A^{100}$ を直接計算するのは非常に大変な計算量となります。しかし、[対角化](/p/diagonalization-and-jordan-normal-form/)を利用すると、

$$
A^{100} = (P D P^{-1})(P D P^{-1}) \dots (P D P^{-1}) = P D^{100} P^{-1}
$$

途中の $P^{-1}P$ がすべて単位行列 $I$ になって消えるため、非常にシンプルな式に帰着します。対角行列 $D$ の累乗は、単に対角成分を累乗するだけで済みます。

$$
D^{100} = \begin{pmatrix} 2^{100} & 0 \\ 0 & 5^{100} \end{pmatrix}
$$

この性質は、[マルコフ連鎖](https://kenji.blog/p/markov-chain/)などの確率モデルで長期的な状態を予測する際や、微分方程式の系を解く際、さらには[フィボナッチ](https://kenji.blog/p/fibonacci/)数列の一般項を求めるような問題において不可欠なテクニックとなります。

## 現実世界における固有値・固有ベクトルの応用

ここまで数学的な側面を見てきましたが、これらの概念は現実世界の様々な課題を解決するエンジンの役割を果たしています。

### 1. 主成分分析 (PCA) とデータサイエンス

機械学習やデータサイエンスの分野で、高次元のデータを分析可能な低次元に圧縮する **主成分分析 (Principal Component Analysis, PCA)** という手法があります。

PCAでは、通常、中心化したデータの共分散行列（実対称行列）を調べます。その固有ベクトルが主成分の方向、固有値が各方向の分散です。固有値の大きい順に軸を選びます。特徴量の単位や尺度が異なると結果に影響するため、標準化するかは用途に応じて判断します。
- **固有ベクトル**: データの分散が最も大きくなる「新しい軸（主成分）」の方向を表します。
- **固有値**: その新しい軸に沿ったデータの分散の大きさ（情報量）を表します。

固有値が大きい固有ベクトルから順に選ぶことで、情報の損失を最小限に抑えながらデータの次元を削減できます。これにより、データの可視化や機械学習モデルの学習の高速化、ノイズの除去が可能になります。

```mermaid
flowchart TD
    A["高次元データセット"] --> B["データの中心化"]
    B --> C["共分散行列の算出"]
    C --> D["固有値と固有ベクトルの計算"]
    D --> E["固有値の降順にソート"]
    E --> F["上位 k 個の固有ベクトルを抽出"]
    F --> G["新しい低次元空間へのデータ変換"]
```

### 2. GoogleのPageRankアルゴリズム

インターネット黎明期、Googleの[検索エンジン](/p/how-search-engines-work/)を世界一に押し上げたのは **PageRank (ページランク)** というアルゴリズムです。ウェブページ間のリンク構造を巨大な行列として表現し、「重要なページからリンクされているページもまた重要である」という考え方を数理モデル化しました。

PageRankは、生のリンク行列そのものではなく、ダングリングノード等を扱うための調整と減衰（テレポーテーション）を加えた確率遷移行列（Google行列）の定常分布として定義されます。このモデルでは、PageRankベクトルは固有値1に対応する確率固有ベクトルで、反復法で近似的に計算できます。

### 3. 量子力学と物理システム

物理学の世界、特に量子力学において、観測可能な物理量（エネルギー、運動量など）は「エルミート演算子（行列）」として表されます。離散スペクトルを持つ理想的な射影測定では、可能な測定結果は対応する固有値です。縮退がある場合、測定後の状態は一つの特定の固有ベクトルとは限らず、結果に対応する固有空間へ射影された状態になります。連続スペクトルを持つ観測量もあります。

有名なシュレーディンガー方程式：

$$ \hat{H}\psi = E\psi $$

これは時間に依存しないシュレーディンガー方程式で、ハミルトニアン $\hat{H}$ の固有値問題です。離散固有状態では $E$ がエネルギー固有値、$\psi$ が対応する状態です。時間依存方程式を含むシュレーディンガー方程式全体がこの固有値問題だけを指すわけではありません。

また、構造物の無減衰自由振動では、剛性行列 $K$ と質量行列 $M$ に対して一般化固有値問題 $K\phi=\omega^2M\phi$ を解きます。固有値は固有角振動数 $\omega$ の二乗、固有ベクトル $\phi$ は振動モードを表します。実際の周波数や共振評価には、単位や減衰、外力なども考慮します。設計の際、特定の固有振動数が外部からの力（風や地震）の振動数と一致して共振破壊を起こさないようにするために、固有値解析が行われます。

## 適用範囲と応用上の注意

固有値・固有ベクトルの存在や性質は、実数体・複素数体のどちらで考えるかに依存します。対角化できるのは、行列が次元と同じ数の線形独立な固有ベクトルを持つ場合です。PCAでは中心化したデータの対称な共分散行列を使い、標準化の要否は特徴量の尺度に応じて決めます。PageRankは生のリンク行列ではなく、減衰やダングリングノード処理を含む確率遷移行列の定常分布です。

量子力学では、理想的な離散射影測定の結果は固有値ですが、縮退がある場合、測定後の状態は対応する固有空間に属し、単一の固有ベクトルとは限りません。構造物の無減衰振動では一般に $K\phi=\omega^2 M\phi$ を解くため、固有値は固有角振動数の二乗です。NumPyは固有値の順序を保証しないので、各固有値と同じ列番号の固有ベクトルを対応させます。

## まとめ

[固有値と固有ベクトル](https://kenji.blog/p/eigenvalues-and-eigenvectors/)は、一見すると抽象的な数学のパズルに思えるかもしれません。しかし、幾何学的には「行列による複雑な変換の中で、決して変化しない本質的な軸」を抽出する操作であり、その応用範囲はコンピュータサイエンス、データサイエンス、理論物理学、機械工学まで多岐にわたります。

- **固有ベクトル**: 変換によって向きが変わらない、システムの本質的な方向・モード。
- **固有値**: その方向が変換によってどれだけ拡大・縮小されるかを表すスケールファクター（重要度・エネルギー量・周波数など）。

この直感的なイメージを持つことで、線形代数が単なる計算ルールの羅列ではなく、複雑な世界をシンプルに記述し、隠れた構造を暴き出すための極めて強力な言語であることが見えてくるはずです。より高度な数学や機械学習のアルゴリズムを学ぶ上で、この基礎概念はあなたの最も信頼できる武器となるでしょう。

## 参考資料

- [MIT OpenCourseWare: Diagonalization and powers of A](https://ocw.mit.edu/courses/18-06-linear-algebra-spring-2010/resources/lecture-22-diagonalization-and-powers-of-a/)
- [NumPy: numpy.linalg.eig](https://numpy.org/doc/stable/reference/generated/numpy.linalg.eig.html)
- [scikit-learn: PCA](https://scikit-learn.org/stable/modules/generated/sklearn.decomposition.PCA.html)
- [Cornell: PageRank algorithm](https://pi.math.cornell.edu/~mec/Winter2009/RalucaRemus/Lecture3/lecture3.html)
- [MIT OpenCourseWare: Frequencies and mode shapes](https://ocw.mit.edu/courses/res-2-002-finite-element-procedures-for-solids-and-structures-spring-2010/resources/lecture-12/)
- [University of Glasgow: Introduction to Quantum Information](https://www.gla.ac.uk/media/Media_344957_smxx.pdf)
