---
title: "小平邦彦：日本初のフィールズ賞受賞者とその幾何学のシンフォニー"
description: "日本で初めてフィールズ賞を受賞した数学者、小平邦彦の生涯と、調和積分論から複素多様体論に至る偉大な業績を解説します。"
slug: "kodaira-kunihiko"
date: "2026-09-20T20:30:00+09:00"
lastmod: "2026-12-15"
image: "eyecatch.jpg"
categories: ["mathematics", "biography"]
tags: ["Kodaira Kunihiko", "Fields Medal", "Complex Geometry"]
---

## 1. はじめに

小平邦彦（1915–1997）は、日本初のフィールズ賞受賞者です。複素多様体論と代数幾何学、とりわけ複素曲面の分類や小平埋め込み定理に大きな足跡を残しました。本記事では、確認できる伝記的事実と主要な業績を紹介します。

## 2. 生涯の軌跡

小平は1915年に東京で生まれ、数学者となる前からピアノに親しみました。1949年にプリンストン高等研究所に移り、1954年にフィールズ賞を受賞。1967年に日本へ戻り、大学で研究と教育を続けました。

```mermaid
flowchart TD
  A["東京帝国大学入学"] -->|"物理学と数学を専攻"| B["終戦後の孤立した研究"]
  B -->|"論文がワイルの目に留まる"| C["プリンストン高等研究所へ招待"]
  C -->|"調和積分論と複素幾何学の展開"| D["フィールズ賞受賞"]
  D -->|"ジョンズ・ホプキンス大学など"| E["日本への帰国と後進の育成"]
```

小平の調和形式を用いた研究は、複素多様体の幾何を解析的に調べる方法の発展に寄与しました。具体的な定理の仮定はそれぞれ異なるため、ここでは非コンパクト多様体や任意の層への一括した拡張とは述べません。

## 3. 主要な数学的業績

小平の数学は、極めて幾何学的・直感的なものでした。

### 3.1 調和積分論の拡張

小平の調和形式を用いた研究は、複素多様体の幾何を解析的に調べる方法の発展に寄与しました。具体的な定理の仮定はそれぞれ異なるため、ここでは非コンパクト多様体や任意の層への一括した拡張とは述べません。

### 3.2 小平埋め込み定理 (Kodaira Embedding Theorem)

小平埋め込み定理は、コンパクト複素多様体 $X$ が正の正則直線束をもつことと、複素射影空間への正則埋め込みが可能であることを結び付けます。コンパクト・ケーラー多様体では、これはケーラー類が整数コホモロジーから来る条件と同値です。曲率形式を $2\pi$ で割る規約では、正の直線束 $L$ の曲率形式 $\omega_L$ は

$$ [\omega_L] = c_1(L)_\mathbb{R} \in H^2(X, \mathbb{R}) $$

を満たします。ここで $c_1(L)_\mathbb{R}$ は整数係数の第一チャーン類を実係数へ移したものです。したがって、整数係数の類と微分形式の類を同じ係数群の元として等置する表記は避ける必要があります。

### 3.3 複素曲面の分類と小平次元

小平は複素曲面の分類に大きく貢献しました。一方、高次元多様体の分類に用いる小平次元の概念は、飯高茂が1970年代に発展させ、小平にちなみ名付けられました。$n=\dim X$ とすると、その値は $-\infty$ または $0,1,\ldots,n$ です。一般型であることと $\kappa(X)=n$ であることは同値ですが、一般型でない場合の値が常に $-\infty$ になるわけではありません。

次の関数は、既知の小平次元と次元から一般型かどうかを判定するだけです。小平次元そのものは計算しません。

```python
def is_general_type(kappa: int, dimension: int) -> bool:
    return kappa == dimension
```

### 3.4 小平・スペンサー理論

ドナルド・スペンサーとともに、複素構造の変形理論を創始しました。これは、図形の構造を連続的に少しずつ変化させたときの性質を記述する画期的な理論でした。

## 4. 教育者としての小平と「数覚」

著書『怠け数学者の記』では、数学的対象を見抜く感覚を「数覚」と表現しています。これは同書に記された数学観として紹介し、視覚・聴覚と同様の一般的能力を科学的に主張したものとは扱いません。

## 5. 結論

[小平邦彦](https://kenji.blog/p/kodaira-kunihiko/)の遺した数学は、解析学、代数学、幾何学が美しく調和した壮大なシンフォニーのようです。彼の直感的なアプローチと深い洞察は、今もなお多くの数学者を魅了してやみません。

## 6. 参考資料

- [Institute for Advanced Study: Kunihiko Kodaira](https://www.ias.edu/scholars/kunihiko-kodaira)
- [国際数学者連合: 1954年フィールズ賞](https://www.mathunion.org/fileadmin/IMU/Prizes/Fields/1954/index.html)
- [MacTutor: Kunihiko Kodaira](https://mathshistory.st-andrews.ac.uk/Biographies/Kodaira/)
- [CiNii Books: 『怠け数学者の記』](https://ci.nii.ac.jp/ncid/BA47847482)
- [Andreas Höring, Kodaira embedding theorem, §4.B](https://math.univ-cotedazur.fr/u/hoering/hodge3/hodge.pdf)
- [Fujino & Reid, The Birational Classification of Algebraic Varieties](https://www.math.kyoto-u.ac.jp/~fujino/Fujino-Reid.pdf)
