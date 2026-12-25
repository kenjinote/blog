---
title: "高次元では、なぜ直感が通用しなくなるのか：距離・体積・確率の不思議"
description: "高次元球の体積が0へ収束する理由、超立方体から球がはみ出す球充填パラドックス、オレンジの体積が皮に集まる測度集中現象、ガウス分布のシャボン玉定理、次元の呪い、そしてジョンソン・リンデンシュトラウスの補題まで、高次元幾何学と確率論の深淵を数理的に徹底解剖する。"
slug: "high-dimensional-geometry-curse-of-dimensionality-concentration-of-measure"
date: "2026-10-14T02:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "数学"
tags:
  - "High-Dimensional Geometry"
  - "Mathematics"
  - "Probability Theory"
  - "Machine Learning"
  - "Data Science"
math: true
draft: false
---

## 1. 導入：3次元の檻と「高次元空間」という異界

私たち人類の脳は、進化の過程で2次元の地表を歩き、3次元の空間（$\mathbb{R}^3$）で獲物を追い、石を投げるために最適化されてきた。そのため、私たちは「球」「立方体」「距離」「角度」「確率分布」といった幾何学的・確率的な概念について、きわめて強固な直感を持っている。たとえば、「箱の中に球を隙間なく詰めれば、箱の大部分は球で満たされる」「オレンジの可食部（果肉）は皮よりもずっと体積が大きい」「正規分布（ガウス分布）に従う乱数を発生させれば、平均値である原点の近くに最も多くの点がプロットされる」といった感覚は、3次元空間においては疑いようのない事実である。

しかし、現代の科学技術が扱う空間は3次元ではない。たとえば単原子粒子からなる1モルの気体は約 $6.02\times10^{23}$ 個の粒子を含み、各粒子の位置と運動量を記述する古典的な位相空間はおよそ $3.6\times10^{24}$ 個の座標を持つ。ゲノム解析や金融ポートフォリオ最適化では数千〜数万の特徴量を扱うことがあり、現代の大規模言語モデル（LLM）や画像生成AIの埋め込み空間（Embedding Space）では $d = 768, 4096, 12288$ といった高次元ユークリッド空間 $\mathbb{R}^d$ が計算の舞台となっている。

高次元幾何学と確率論が示すように、<strong>3次元で培われた幾何学的直感をそのまま高次元空間へ持ち込むと、重大な誤りにつながりうる</strong>。次元 $d$ が $10, 100, 1000$ と増大するとき、私たちが慣れ親しんだユークリッド空間は、まるでSF小説のような異界へと変貌する。

高次元空間で起きる代表的な「5つの反直観的パラドックス」を挙げよう。

1. <strong>超球の体積消滅パラドックス</strong>：半径 $1$ の $d$ 次元単位球の体積 $V_d(1)$ は、$d=5$（約 $5.2638$）で最大値を記録した後、次元が増えるにつれて急速に減少し、$d \to \infty$ で <strong>$0$ へと収束する</strong>。
2. <strong>ウニ化する超立方体と「球充填パラドックス」</strong>：高次元の超立方体は、中心の小さな核から $2^d$ 本の巨大な棘（コーナー）が突き出た「ウニ」のような形状をしており、頂点までの距離は $\sqrt{d}$ だが、超立方体から一様に選んだ点 $\mathbf{X}$ では $\mathbb{E}\|\mathbf{X}\|_2^2=d/3$、$\operatorname{Var}(\|\mathbf{X}\|_2^2)=4d/45$ であり、典型的な距離は $\sqrt{d/3}$ 程度である。単位球の外にある体積の割合は $1-V_d(1)/2^d \to 1$ となるが、体積が頂点のごく近傍に集まるわけではない。さらに、1辺 $2$ の超立方体 $[-1,1]^d$ の内部に $2^d$ 個の球を詰め、その真ん中の隙間に内接する中心球を置くと、<strong>$d \ge 10$ で中心球が外側の超立方体の壁を突き破って外部へはみ出す</strong>。
3. <strong>薄殻集中と赤道集中（測度集中現象）</strong>：適切に選んだ定数 $c$ に対して、半径 $c/d$ の表面殻に高次元単位球の $99.99\%$ 以上の体積を含められる。また、球面上の面積のほぼすべては<strong>各々固定した赤道</strong>のごく近傍に集中し、高次元球面から独立一様に選んだ2つの単位ベクトルはほぼ確実に準直交（なす角 $\theta \approx 90^\circ$）する。
4. <strong>ガウス分布のシャボン玉定理（Gaussian Annulus Theorem）</strong>：原点 $\mathbf{0}$ に最大確率密度（モード）を持つ標準正規分布 $\mathcal{N}(\mathbf{0}, I_d)$ でも、任意の固定半径 $R$ に対する原点中心の球に入る確率は $d\to\infty$ で $0$ に近づく。確率質量は<strong>半径 $\sqrt{d}$ の周囲、厚さ $O(1)$ の球殻に集中する</strong>。
5. <strong>次元の呪い（Curse of Dimensionality）と次元の祝福（Blessing of Dimensionality）</strong>：高次元では、適切な仮定のもとで距離コントラストが縮小し、素朴な近傍探索が難しくなることがある。一方、ジョンソン・リンデンシュトラウスの補題は、任意の有限な $N$ 点集合について、十分な確率で全てのペア間の<strong>二乗距離</strong>を相対誤差 $\varepsilon$（$0<\varepsilon<1$）以内、すなわち $1\pm\varepsilon$ 倍の範囲で保つランダム線形写像を、出力次元 $m=O(\varepsilon^{-2}\log N)$ で構成できると保証する。必要な $m$ は点数と誤差に依存し、元の次元より小さくなる場合に次元削減として使える。

本稿では、これら5つの不思議を単なる「数学トリビア」として紹介するのではなく、ガウス積分・ガンマ関数・確率不等式を用いて第一原理から厳密に導出し、それらが互いになぜ必然的な帰結として結びついているのか、そして現代の機械学習やデータサイエンスがいかにして「次元の呪い」を克服しているのかを体系的に解き明かす。

```mermaid
flowchart TD
    accTitle: 高次元幾何の要点
    accDescr: 体積と測度の集中、距離コントラストの消失、次元の呪いとJohnson-Lindenstrauss補題を示す図。
    A["低次元の直感<br/>(d=1, 2, 3)<br/>球は箱を満たす<br/>ガウス分布は原点付近<br/>角度は多様"] --> B["高次元幾何の<br/>基本原理"]
    B --> C["体積は r^d に比例"]
    B --> D["IID座標なら<br/>||x||^2/d → E[x_1^2]"]
    B --> E["ガウス積分<br/>V_d = π^(d/2)/Γ(d/2+1)"]
    C --> F["薄殻：<br/>体積は表面付近に集中"]
    E --> G["球の体積は d=5 で最大<br/>その後 0 に近づく"]
    D --> H["ランダムベクトルは<br/>ほぼ直交"]
    D --> I["ガウス標本：<br/>半径 ≈ √d"]
    F & G & H & I --> J["次元の呪い：<br/>グリッド数が急増<br/>距離差が縮小"]
    F & H & I --> K["次元の祝福：<br/>JL射影で距離を保ち<br/>m=O(ε^-2 log N)"]
```

---

## 2. 超球の体積パラドックスと「ウニ化する超立方体」

### 2.1 ガウス積分による $d$ 次元球の体積公式の厳密導出

まず、すべての議論の出発点となる $d$ 次元ユークリッド空間 $\mathbb{R}^d$ における半径 $R$ の超球（$d$-ball）

$$B_d(R) = \left\{ \mathbf{x} = (x_1, x_2, \dots, x_d) \in \mathbb{R}^d \,\middle|\, \|\mathbf{x}\|_2 = \sqrt{\sum_{i=1}^d x_i^2} \le R \right\}$$

の体積 $V_d(R)$ と、その境界である $(d-1)$ 次元超球面（hypersphere）$S^{d-1}(R) = \partial B_d(R)$ の表面積 $A_{d-1}(R)$ を求めよう。多重積分の漸化式を1次元ずつ計算する方法もあるが、最も美しく本質的な導出法は、<strong>$d$ 次元ガウス積分を直交座標系と極座標系（球面座標系）の2通りで評価する方法</strong>である。

直交座標系において、関数 $f(\mathbf{x}) = \exp(-\|\mathbf{x}\|_2^2) = \exp\left(-\sum_{i=1}^d x_i^2\right)$ を $\mathbb{R}^d$ 全体で積分すると、各座標の1次元ガウス積分 $\int_{-\infty}^{\infty} e^{-x^2} dx = \sqrt{\pi}$ の積に完全に変数分離される。

$$I_d = \int_{\mathbb{R}^d} e^{-\|\mathbf{x}\|_2^2} \, d\mathbf{x} = \prod_{i=1}^d \left( \int_{-\infty}^{\infty} e^{-x_i^2} \, dx_i \right) = \left(\sqrt{\pi}\right)^d = \pi^{d/2}$$

一方、同じ積分 $I_d$ を原点からの距離 $r = \|\mathbf{x}\|_2$ の球殻（厚さ $dr$）ごとに積分してみよう。空間のスケール変換の性質から、半径 $r$ の球の体積は単位球の体積 $V_d(1)$ を用いて

$$V_d(r) = V_d(1) r^d$$

と表される。球の体積を半径 $r$ で微分すれば、半径 $r$ の球の表面積 $A_{d-1}(r)$ が得られるから、

$$A_{d-1}(r) = \frac{d}{dr} V_d(r) = d \cdot V_d(1) r^{d-1} = \omega_{d-1} r^{d-1} \qquad \left(\text{ただし } \omega_{d-1} \equiv A_{d-1}(1) = d \cdot V_d(1)\right)$$

である。したがって、ガウス積分 $I_d$ を動径 $r \in [0, \infty)$ について積分すると、

$$I_d = \int_0^\infty A_{d-1}(r) e^{-r^2} \, dr = d \cdot V_d(1) \int_0^\infty r^{d-1} e^{-r^2} \, dr$$

となる。ここで変数変換 $t = r^2$（すなわち $r = t^{1/2}, \, dr = \frac{1}{2} t^{-1/2} dt$）を施すと、オイラーのガンマ関数 $\Gamma(z) = \int_0^\infty t^{z-1} e^{-t} dt$ がそのまま現れる。

$$I_d = d \cdot V_d(1) \int_0^\infty t^{\frac{d-1}{2}} e^{-t} \left(\frac{1}{2} t^{-1/2} \, dt\right) = \frac{d}{2} V_d(1) \int_0^\infty t^{\frac{d}{2} - 1} e^{-t} \, dt = V_d(1) \cdot \frac{d}{2} \Gamma\left(\frac{d}{2}\right)$$

ガンマ関数の基本性質 $z\Gamma(z) = \Gamma(z+1)$ より $\frac{d}{2}\Gamma\left(\frac{d}{2}\right) = \Gamma\left(\frac{d}{2} + 1\right)$ であるから、直交座標系での結果 $I_d = \pi^{d/2}$ と等置することで、<strong>$d$ 次元球の体積公式と表面積公式</strong>がただちに得られる。

$$V_d(R) = \frac{\pi^{d/2}}{\Gamma\left(\frac{d}{2} + 1\right)} R^d, \qquad A_{d-1}(R) = \frac{2\pi^{d/2}}{\Gamma\left(\frac{d}{2}\right)} R^{d-1}$$

---

### 2.2 なぜ単位球の体積は $d=5$ で最大となり、その後 $0$ へ消滅するのか？

この美しい公式 $V_d(1) = \frac{\pi^{d/2}}{\Gamma(d/2 + 1)}$ に具体的な次元 $d$ を代入したとき、私たちの直感は最初の衝撃を受ける。ガンマ関数の性質から、2次元離れた球の体積の間には次の単純な漸化式が成り立つ。

$$V_d(1) = \frac{\pi^{d/2}}{\frac{d}{2}\Gamma\left(\frac{d}{2}\right)} = \frac{2\pi}{d} \cdot \frac{\pi^{(d-2)/2}}{\Gamma\left(\frac{d-2}{2} + 1\right)} = \frac{2\pi}{d} V_{d-2}(1)$$

この漸化式の係数 $\frac{2\pi}{d}$ に注目してほしい。円周率の2倍は $2\pi \approx 6.28318$ である。したがって、
- $d \le 6$ の間は、乗数 $\frac{2\pi}{d} > 1$ であるため、次元が2つ上がるごとに体積は増加する。
- $d \ge 7$ になると、乗数 $\frac{2\pi}{d} < 1$ に転じるため、次元が上がるたびに体積は縮小し始める。
- 偶数系列（$V_2 = \pi \approx 3.1416 \to V_4 = \frac{\pi^2}{2} \approx 4.9348 \to V_6 = \frac{\pi^3}{6} \approx 5.1677$）と奇数系列（$V_1 = 2 \to V_3 = \frac{4\pi}{3} \approx 4.1888 \to V_5 = \frac{8\pi^2}{15} \approx 5.2638 \to V_7 = \frac{16\pi^3}{105} \approx 4.7248$）を比較すると、<strong>整数次元における単位球の体積 $V_d(1)$ は $d = 5$ で最大値 $\frac{8\pi^2}{15} \approx 5.26379$ をとる</strong>（連続変数として微分すれば $d \approx 5.2569$ で極大となる）。また、単位球の表面積 $A_{d-1}(1) = d \cdot V_d(1)$ は $d = 7$（6次元球面 $S^6$）で最大値 $\frac{16\pi^3}{15} \approx 33.0734$ を記録した後、同じく $0$ へと減少する。

さらに $d \to \infty$ の極限における減衰速度を調べるため、スターリングの近似公式 $\Gamma(z+1) \sim \sqrt{2\pi z}\left(\frac{z}{e}\right)^z$ を $z = d/2$ に適用しよう。

$$V_d(1) \sim \frac{\pi^{d/2}}{\sqrt{\pi d} \left(\frac{d}{2e}\right)^{d/2}} = \frac{1}{\sqrt{\pi d}} \left( \frac{2\pi e}{d} \right)^{d/2}$$

分母に $d^{d/2}$ という超指数関数（階乗オーダー）の成長項があるため、分子の定数のべき乗 $(2\pi e)^{d/2} \approx (17.079)^{d/2}$ は $d > 2\pi e \approx 17.08$ を超えた瞬間から圧倒され、$V_d(1)$ は猛烈なスピードで $0$ へと崩壊する。

逆に、体積が $1$ となる球の半径 $R_d$ を求めると、$V_d(1)R_d^d=1$ より

$$R_d = \left[\Gamma\left(\frac{d}{2} + 1\right)\right]^{1/d} \pi^{-1/2} \sim \sqrt{\frac{d}{2\pi e}}$$

となる。つまり、体積 $1$ を保つ球の半径は次元に比例して増えるのではなく、漸近的に $\sqrt{d}$ のオーダーで増加する。

| 次元 $d$ | 単位球の体積 $V_d(1)$ | 単位球の表面積 $A_{d-1}(1)$ | 外接超立方体の体積 $2^d$ | 体積比 $V_d(1) / 2^d$ | 立方体の頂点距離 $\sqrt{d}$ | 体積が $1$ になる球の半径 $R_d$ |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| $1$ | $2.0000$ | $2.0000$ | $2$ | $1.0000$ ($100\%$) | $1.000$ | $0.500$ |
| $2$ | $\pi \approx 3.1416$ | $2\pi \approx 6.2832$ | $4$ | $0.7854$ ($78.5\%$) | $1.414$ | $0.564$ |
| $3$ | $\frac{4}{3}\pi \approx 4.1888$ | $4\pi \approx 12.5664$ | $8$ | $0.5236$ ($52.4\%$) | $1.732$ | $0.620$ |
| $4$ | $\frac{1}{2}\pi^2 \approx 4.9348$ | $2\pi^2 \approx 19.7392$ | $16$ | $0.3084$ ($30.8\%$) | $2.000$ | $0.671$ |
| <strong>$5$ (体積最大)</strong> | <strong>$\frac{8}{15}\pi^2 \approx 5.2638$</strong> | $\frac{8}{3}\pi^2 \approx 26.3189$ | $32$ | $0.1645$ ($16.5\%$) | $2.236$ | $0.717$ |
| $6$ | $\frac{1}{6}\pi^3 \approx 5.1677$ | $\pi^3 \approx 31.0063$ | $64$ | $0.0807$ ($8.07\%$) | $2.449$ | $0.761$ |
| <strong>$7$ (表面積最大)</strong> | $\frac{16}{105}\pi^3 \approx 4.7248$ | <strong>$\frac{16}{15}\pi^3 \approx 33.0734$</strong> | $128$ | $0.0369$ ($3.69\%$) | $2.646$ | $0.802$ |
| $10$ | $\frac{1}{120}\pi^5 \approx 2.5502$ | $\frac{1}{12}\pi^5 \approx 25.5016$ | $1,024$ | $2.49 \times 10^{-3}$ | $3.162$ | $0.911$ |
| $20$ | $\frac{1}{10!}\pi^{10} \approx 0.0258$ | $0.5161$ | $1.05 \times 10^6$ | $2.46 \times 10^{-8}$ | $4.472$ | $1.201$ |
| $50$ | $1.73 \times 10^{-13}$ | $8.65 \times 10^{-12}$ | $1.13 \times 10^{15}$ | $1.54 \times 10^{-28}$ | $7.071$ | $1.800$ |
| $100$ | $2.37 \times 10^{-40}$ | $2.37 \times 10^{-38}$ | $1.27 \times 10^{30}$ | $1.87 \times 10^{-70}$ | $10.000$ | $2.491$ |
| $1000$ | $3.08 \times 10^{-886}$ | $3.08 \times 10^{-883}$ | $1.07 \times 10^{301}$ | $2.87 \times 10^{-1187}$ | $31.623$ | $7.683$ |

---

### 2.3 「ウニ化する超立方体」と球充填パラドックス（Sphere Packing Paradox）

ここで1つの重大な疑問が湧く。「単位球 $B_d(1)$ は、各座標が $[-1, 1]$ の範囲を動く超立方体 $[-1, 1]^d$ にぴったり内接している。外接する超立方体の体積は $2^d$ で無限大へ発散するのに、内接する球の体積 $V_d(1)$ が $0$ へ収束するとは、いったい幾何学的にどういうことなのか？」

その答えは、ピタゴラスの定理（$L_2$ ノルム）にある。超立方体 $[-1, 1]^d$ の原点から「面の中心」$(1, 0, \dots, 0)$ までの距離は常に $1$ であり、単位球はこの面の中心で超立方体の壁に接している。しかし、超立方体の「頂点（角）」$(\pm 1, \pm 1, \dots, \pm 1)$ までの距離は、

$$\|\mathbf{v}_{\text{corner}}\|_2 = \sqrt{1^2 + 1^2 + \dots + 1^2} = \sqrt{d}$$

である。たとえば $d = 100$ のとき、中心から壁までの距離は $1$ しかないのに、中心から四隅の頂点までの距離は $\sqrt{100} = 10$ もある。しかも、そのような頂点が $2^{100} \approx 1.27 \times 10^{30}$ 個も存在するのだ。

一方、単位球 $B_d(1)$ に含まれるための条件は $x_1^2 + x_2^2 + \dots + x_d^2 \le 1$ である。したがって、その内部にある点の座標二乗平均は $1/d$ 以下でなければならない。これは、超立方体から一様に選んだ点で各座標の二乗平均が $1/3$ となることと比べて、非常に厳しい条件である。その結果、高次元の超立方体 $[-1,1]^d$ を単位球を基準にして眺めると、真ん中に半径 $1$ の極小の芯があり、そこから長さ $\sqrt{d}$ の細長い棘（スパイク）が $2^d$ 本も四方八方へ突き出した「ウニ（Sea Urchin）」のような形をしている。ただし、ここで「ウニ」と呼んでいるのは頂点までの距離が長いという幾何学的なたとえであり、体積が頂点の近傍に集まるという意味ではない。超立方体から一様に選んだ点 $\mathbf{X}$ では $\mathbb{E}\|\mathbf{X}\|_2^2=d/3$、$\operatorname{Var}(\|\mathbf{X}\|_2^2)=4d/45$ なので、距離は典型的に $\sqrt{d/3}$ 程度となる。頂点の距離 $\sqrt{d}$ とは異なり、確かなのは単位球の内側にある体積の割合が $V_d(1)/2^d \to 0$ となることである。

この「コーナーの巨大さ」を示す幾何学的な構成を考えよう。

1辺の長さが $2$ の超立方体 $[-1, 1]^d$ を考えよう。この超立方体は、各座標の符号によって $2^d$ 個の「1辺 $1$ の小立方体（たとえば $[0, 1]^d$ など）」に分割される。
1. 各小立方体の中心 $(\pm \frac{1}{2}, \pm \frac{1}{2}, \dots, \pm \frac{1}{2})$ に、半径 $\frac{1}{2}$ の球を1つずつ置く。すると、合計 $2^d$ 個の球が、互いに隣り合う球と接し、かつ外側の超立方体 $[-1, 1]^d$ の壁にぴったり内接して配置される。
2. 次に、これら $2^d$ 個の球に囲まれた原点 $\mathbf{0} = (0, 0, \dots, 0)$ の隙間に、周囲の $2^d$ 個の球すべてに外接する「中心球」を1つ配置する。この中心球の半径 $r_d$ はいくらになるだろうか？

原点から各小立方体の中心 $(\pm \frac{1}{2}, \dots, \pm \frac{1}{2})$ までの距離は、ピタゴラスの定理より

$$D_{\text{center}} = \sqrt{\sum_{i=1}^d \left(\frac{1}{2}\right)^2} = \frac{\sqrt{d}}{2}$$

である。周囲の球の半径は $\frac{1}{2}$ だから、それらに接する中心球の半径 $r_d$ は、

$$r_d = D_{\text{center}} - \frac{1}{2} = \frac{\sqrt{d} - 1}{2}$$

となる。この式に次元 $d$ を順番に代入してみると、信じがたい現象が起きる。

- <strong>$d = 2$（平面）</strong>：$r_2 = \frac{\sqrt{2}-1}{2} \approx 0.2071$。4つの円の真ん中の隙間に収まる小さな円である。
- <strong>$d = 3$（3次元空間）</strong>：$r_3 = \frac{\sqrt{3}-1}{2} \approx 0.3660$。8個の球の隙間に収まる小さな球である。
- <strong>$d = 4$（4次元空間）</strong>：$r_4 = \frac{\sqrt{4}-1}{2} = 0.5$。なんと、<strong>隙間に置いたはずの中心球が、周囲を取り囲む16個の球と同じ大きさになる</strong>。
- <strong>$d = 9$（9次元空間）</strong>：$r_9 = \frac{\sqrt{9}-1}{2} = 1.0$。周囲の $2^9 = 512$ 個の球の「内側」に閉じ込められているはずの中心球が、半径 $1.0$ に達し、<strong>外側の超立方体 $[-1, 1]^9$ の壁面に内側から接触する</strong>。
- <strong>$d \ge 10$（10次元以上）</strong>：$r_{10} = \frac{\sqrt{10}-1}{2} \approx 1.0811 > 1$。ついに<strong>周囲の球の隙間にあるはずの中心球が、外側の超立方体 $[-1, 1]^d$ の壁を突き破って箱の外部へはみ出す</strong>。また、$r_d=(\sqrt{d}-1)/2$ は次元とともに無限に増加する。

なぜ、箱の中に収まっている $2^d$ 個の球に「囲まれた」中心球が、箱の外へはみ出すことができるのか？それは、$2^d$ 個の球が配置されているのが対角線方向（コーナー方向 $(\pm 1, \pm 1, \dots, \pm 1)$）であるのに対し、超立方体の壁が最も原点に近いのは軸方向 $(\pm 1, 0, \dots, 0)$ だからである。高次元では対角線方向のスペースが軸方向に比べて $\sqrt{d}$ 倍も広大であるため、対角線方向に置かれた球たちの間をすり抜けて、軸方向の壁（距離 $1$）を軽々と突破してしまうのである。

---

## 3. 測度集中現象（Concentration of Measure）の3つの顔

高次元幾何学で繰り返し現れる現象の一つが、<strong>測度集中（Concentration of Measure）</strong>である。空間や確率分布に適切な条件があると、多くの点で値がほとんど変わらない関数や、確率質量の大半が典型的な領域の近くに集まることがある。集中の形と強さは、空間・測度・関数の仮定によって異なる。ここでは、単位球、一様球面分布、標準ガウス分布に現れる三つの例を導出する。

### 3.1 薄殻への集中（Thin-Shell Concentration）：高次元オレンジは「皮」しかない

半径 $1$ の $d$ 次元球 $B_d(1)$ を「高次元のオレンジ」に見立てよう。表面から厚さ $\varepsilon \in (0, 1)$ だけの薄い皮（球殻 $1-\varepsilon \le \|\mathbf{x}\|_2 \le 1$）をむいたとき、残る内側の果肉部分（半径 $1-\varepsilon$ の球 $B_d(1-\varepsilon)$）の体積は全体の何割を占めるだろうか？

先ほど確認した通り、$d$ 次元球の体積は半径の $d$ 乗に比例する（$V_d(R) = V_d(1) R^d$）。したがって、単位球全体の体積に対する果肉部分の体積の比率は、複雑なガンマ関数や $\pi$ がすべて約分されて消え、驚くほど単純な式になる。

$$\frac{V_d(1-\varepsilon)}{V_d(1)} = \frac{V_d(1)(1-\varepsilon)^d}{V_d(1)} = (1-\varepsilon)^d$$

よって、表面の厚さ $\varepsilon$ の「皮（球殻）」が占める体積の割合は、基本不等式 $1 - \varepsilon \le e^{-\varepsilon}$ を用いて次のように評価できる。

$$\frac{\operatorname{Vol}\left(\{\mathbf{x} \in B_d(1) : 1-\varepsilon \le \|\mathbf{x}\|_2 \le 1\}\right)}{V_d(1)} = 1 - (1-\varepsilon)^d \ge 1 - e^{-\varepsilon d}$$

この式が意味する事実は衝撃的である。たとえば皮の厚さを半径のわずか $1\%$（$\varepsilon = 0.01$）としよう。
- $d = 3$ の普通のオレンジでは、果肉の割合は $(0.99)^3 \approx 97.03\%$ であり、皮はわずか $3\%$ 弱にすぎない。
- $d = 100$ では、果肉の割合は $(0.99)^{100} \approx 36.6\%$ に減少し、厚さ $1\%$ の皮の中に $63.4\%$ の体積が集まる。
- $d = 1000$ では、果肉の割合は $(0.99)^{1000} \approx 0.00004317$（$0.0043\%$）となり、<strong>体積の $99.9957\%$ が表面わずか $1\%$ の薄皮の中に集中する</strong>！

逆に、「体積の $1-\delta$（たとえば $99\%$、$\delta = 0.01$）を含むためには、表面からどれだけの厚さ $\varepsilon$ があれば十分か？」を計算すると、$(1-\varepsilon)^d \approx e^{-\varepsilon d} = \delta$ より、

$$\varepsilon \approx \frac{\ln(1/\delta)}{d} = \mathcal{O}\left(\frac{1}{d}\right)$$

となる。つまり、高次元球の体積は、表面から厚さ $O(1/d)$ の極薄の殻（Thin Shell）の中にすべて吸い寄せられており、球の内部は実質的に空洞なのである。

---

### 3.2 赤道への集中と「ランダムベクトルの直交性」

体積が球の表面 $S^{d-1}$ に集中することがわかった。では、その球面 $S^{d-1}$ の上では、面積（一様測度）はどこに集中しているのだろうか？答えは<strong>「任意の北極に対する赤道の周囲」</strong>である。

単位球面 $S^{d-1} = \{\mathbf{u} \in \mathbb{R}^d : \|\mathbf{u}\|_2 = 1\}$ 上で一様ランダムに点 $\mathbf{u} = (u_1, u_2, \dots, u_d)$ を選ぶとする。球面の回転対称性から、特定の単位ベクトル（北極）を第1座標軸 $\mathbf{e}_1 = (1, 0, \dots, 0)$ に固定して一般性を失わない。このとき、$\mathbf{u}$ と北極 $\mathbf{e}_1$ の内積（なす角 $\theta$ の余弦）は

$$\langle \mathbf{u}, \mathbf{e}_1 \rangle = u_1 = \cos\theta$$

である。$u_1 = 0$（$\theta = 90^\circ$）となる超平面との交わりが「赤道」$S^{d-2}$ であり、$u_1 = t \in [-1, 1]$ における球面の断面は、半径 $\sqrt{1 - t^2}$ の $(d-2)$ 次元球面である。その表面積は $(\sqrt{1-t^2})^{d-2} = (1-t^2)^{\frac{d-2}{2}}$ に比例し、球面に沿った弧長要素 $ds = \frac{dt}{\sqrt{1-t^2}}$ を掛けることで、第1座標 $U_1$ の周辺確率密度関数 $f_{U_1}(t)$ が厳密に求まる。

$$f_{U_1}(t) = \frac{\Gamma\left(\frac{d}{2}\right)}{\sqrt{\pi}\,\Gamma\left(\frac{d-1}{2}\right)} \left(1 - t^2\right)^{\frac{d-3}{2}}, \qquad t \in [-1, 1]$$

この密度関数の期待値と分散は、対称性および球面条件 $\sum_{i=1}^d U_i^2 = 1$ からただちに計算できる。各座標 $U_i$ は同一分布に従うから、

$$1 = \mathbb{E}\left[\sum_{i=1}^d U_i^2\right] = d \cdot \mathbb{E}[U_1^2] \implies \mathbb{E}[U_1] = 0, \quad \operatorname{Var}(U_1) = \mathbb{E}[U_1^2] = \frac{1}{d}$$

すなわち、標準偏差は $\operatorname{Std}(U_1) = \frac{1}{\sqrt{d}}$ である！さらに不等式 $1 - t^2 \le e^{-t^2}$ を用いると、任意の $\varepsilon \in (0, 1)$ に対して、北極からの内積 $|U_1|$ が $\varepsilon$ 以上離れた「高緯度帯（北極・南極側）」に点が存在する確率（面積の割合）は、次の指数関数的テールバウンド（Sub-Gaussian Tail Bound）で抑えられる。回転対称性により、この結果は任意に固定した単位ベクトル $\mathbf{v}$ との内積にも当てはまり、$\mathbf{v}$ を独立一様な単位ベクトルとして選ぶ場合にも同じ分布となる。

$$\mathbb{P}\left(|U_1| \ge \varepsilon\right) = \mathbb{P}\left(|\langle \mathbf{u}, \mathbf{v} \rangle| \ge \varepsilon\right) \le 2 \exp\left(-\frac{(d-1)\varepsilon^2}{2}\right)$$

また、変数変換 $Z = \sqrt{d}\, U_1$ を行うと、$\left(1 - \frac{z^2}{d}\right)^{\frac{d-3}{2}} \xrightarrow{d \to \infty} e^{-z^2/2}$ より、$\sqrt{d}\,\langle \mathbf{u}, \mathbf{v} \rangle \xrightarrow{d} \mathcal{N}(0, 1)$ と標準正規分布に法則収束する（<strong>ポアンカレの極限定理 / Maxwell-Boltzmann-Poincaré Limit</strong>）。

この数理から、2つの驚くべき結論が導かれる。

1. <strong>赤道への集中</strong>：球面 $S^{d-1}$ の面積のほぼ $100\%$ は、任意に固定した赤道 $u_1 = 0$ の周囲に幅 $\pm O(1/\sqrt{d})$ の極めて細いベルト地帯として集中している。球面には特別な北極はないため、どの方向を北極として固定しても、その方向に対応する赤道について同じ結論が成り立つ。これは、一つの点がすべての赤道の近くに同時にあるという意味ではない。
2. <strong>ランダムベクトルの準直交性（Quasi-Orthogonality）</strong>：高次元球面から独立一様に2つの単位ベクトル $\mathbf{u}, \mathbf{v} \in S^{d-1}$ を選ぶと、それらの内積は $\langle \mathbf{u}, \mathbf{v} \rangle \approx \pm \frac{1}{\sqrt{d}} \to 0$ となり、なす角 $\theta = \arccos(\langle \mathbf{u}, \mathbf{v} \rangle)$ はほぼ確実に $90^\circ$（直交）になる。

さらに、この準直交性を応用してみよう。$d$ 次元空間において、厳密に直交するベクトル（$\langle \mathbf{u}_i, \mathbf{u}_j \rangle = 0$）は最大で $d$ 本しか取れない。しかし、「内積の絶対値が $\varepsilon$ 以下（$|\langle \mathbf{u}_i, \mathbf{u}_j \rangle| \le \varepsilon$）であるような『ほぼ直交する』ベクトル」なら、何本まで配置できるだろうか？
$N$ 本のベクトルをランダムに選んだとき、全 $\binom{N}{2} < \frac{N^2}{2}$ ペアのうち少なくとも1ペアの内積が $\varepsilon$ を超える確率は、ユニオンバウンド（ブールの不等式）より

$$\mathbb{P}\left(\exists i \ne j : |\langle \mathbf{u}_i, \mathbf{u}_j \rangle| \ge \varepsilon\right) \le \binom{N}{2} \cdot 2 \exp\left(-\frac{(d-1)\varepsilon^2}{2}\right) < N^2 \exp\left(-\frac{(d-1)\varepsilon^2}{2}\right)$$

である。右辺が $1$ 未満であれば、すべてのペアが同時に $|\langle \mathbf{u}_i, \mathbf{u}_j \rangle| < \varepsilon$ を満たす配置が確実に存在する（確率的手法）。その条件は、

$$N < \exp\left(\frac{(d-1)\varepsilon^2}{4}\right)$$

である！すなわち、<strong>$d$ 次元空間には、互いにほぼ直交するベクトルを次元数 $d$ の指数関数倍（$\sim e^{c d \varepsilon^2}$ 本）も詰め込むことができる</strong>。たとえば $d = 1000$、内積の許容値 $\varepsilon = 0.25$ なら、角度がおよそ $75.5^\circ$ から $104.5^\circ$ に収まる準直交ベクトルを数百万本配置できる。この高次元の準直交性は、脳型計算モデルである<strong>超高次元計算（Hyperdimensional Computing: HDC）</strong>で利用され、圧縮センシングの一部の解析にも幾何学的な直感を与える。また、重ね合わせ表現を考える手がかりにもなる。Elhage et al. (2022) は、疎な特徴を重ね合わせて表現する小規模ネットワークのモデルを調べている。

---

### 3.3 ガウス分布のシャボン玉定理（Gaussian Annulus Theorem）

測度集中の3つ目の顔として、機械学習や統計学で最も頻繁に登場する $d$ 次元標準正規分布（ガウス分布）$\mathbf{x} \sim \mathcal{N}(\mathbf{0}, I_d)$ を考察しよう。その確率密度関数は、

$$p(\mathbf{x}) = \frac{1}{(2\pi)^{d/2}} \exp\left(-\frac{\|\mathbf{x}\|_2^2}{2}\right)$$

である。この密度関数 $p(\mathbf{x})$ が最大となる点（最頻値 / モード）は、明らかに原点 $\mathbf{x} = \mathbf{0}$ である。1次元や2次元の正規分布のグラフ（釣鐘型曲線）を見慣れている私たちは、「$\mathcal{N}(\mathbf{0}, I_d)$ からデータを生成すれば、原点 $\mathbf{0}$ の周りに最も高密度にデータが集まるはずだ」と信じ込んでいる。

しかし、高次元ではこの直感は完全に裏切られる。生成されたベクトル $\mathbf{x} = (x_1, \dots, x_d)$ の原点からのユークリッド距離の2乗 $\|\mathbf{x}\|_2^2 = \sum_{i=1}^d x_i^2$ は、独立な標準正規確率変数の2乗和であるから、自由度 $d$ のカイ二乗分布 $\chi^2_d$ に従う。
$\mathbb{E}[x_i^2] = 1, \, \operatorname{Var}(x_i^2) = \mathbb{E}[x_i^4] - (\mathbb{E}[x_i^2])^2 = 3 - 1 = 2$ より、

$$\mathbb{E}\left[\|\mathbf{x}\|_2^2\right] = d, \qquad \operatorname{Var}\left(\|\mathbf{x}\|_2^2\right) = 2d \implies \operatorname{Std}\left(\|\mathbf{x}\|_2^2\right) = \sqrt{2d}$$

である。ここで平方根をとって距離 $r = \|\mathbf{x}\|_2$ の期待値と分散を計算すると、ガンマ関数の漸近展開（またはテイラー展開 $\sqrt{d + \sqrt{2d} Z} \approx \sqrt{d} + \frac{1}{\sqrt{2}} Z$）より、

$$\mathbb{E}\left[\|\mathbf{x}\|_2\right] = \sqrt{2}\,\frac{\Gamma\left(\frac{d+1}{2}\right)}{\Gamma\left(\frac{d}{2}\right)} = \sqrt{d} - \frac{1}{4\sqrt{d}} + \mathcal{O}(d^{-3/2}), \qquad \operatorname{Var}\left(\|\mathbf{x}\|_2\right) = d - \left(\mathbb{E}[\|\mathbf{x}\|_2]\right)^2 \approx \frac{1}{2}$$

となる！注目すべきは、次元 $d$ が大きくなるにつれて、<strong>ユークリッドノルム $\|\mathbf{x}\|_2$ の標準偏差が定数 $\frac{1}{\sqrt{2}} \approx 0.707$ に近づく</strong>という事実である。カイ二乗分布に対する Laurent-Massart の集中不等式（またはガウス空間上の1-リプシッツ関数に対する集中不等式）を適用すると、任意の $t > 0$ に対して、

$$\mathbb{P}\left( \big| \|\mathbf{x}\|_2 - \sqrt{d} \big| \ge t \right) \le 2 \exp\left(-\frac{t^2}{2}\right)$$

が成り立つ。これを<strong>ガウス円環定理（Gaussian Annulus Theorem）</strong>、あるいは<strong>ガウス分布のシャボン玉定理</strong>と呼ぶ。

なぜ、確率密度 $p(\mathbf{x})$ が最大であるはずの原点 $\mathbf{0}$ 付近には点がまったく存在せず、半径 $\sqrt{d}$、厚さ $O(1)$ の薄いシャボン玉（球殻）の上にほぼすべての点が集中するのだろうか？
理由は、動径方向の確率密度 $f_R(r)$ が「点ごとの確率密度 $p(r) \propto e^{-r^2/2}$」と「半径 $r$ の球の表面積 $A_{d-1}(r) \propto r^{d-1}$」の<strong>積</strong>で決まるからである。

$$f_R(r) \, dr = \underbrace{\frac{1}{(2\pi)^{d/2}} e^{-r^2/2}}_{\text{原点で最大・急激に減少}} \times \underbrace{\frac{2\pi^{d/2}}{\Gamma(d/2)} r^{d-1}}_{\text{原点で0・急激に増大}} dr = \frac{2^{1-d/2}}{\Gamma(d/2)} r^{d-1} e^{-r^2/2} \, dr$$

原点付近（$r \approx 0$）では密度 $e^{-r^2/2}$ は高いものの、そもそも空間の体積要素（表面積 $r^{d-1}$）が実質的に $0$ であるため、「密度 $\times$ 体積 $=$ 確率質量」は $0$ になってしまう。対数 $\ln\left(r^{d-1} e^{-r^2/2}\right) = (d-1)\ln r - \frac{r^2}{2}$ を $r$ で微分して $0$ と置けば、

$$\frac{d-1}{r} - r = 0 \implies r^* = \sqrt{d-1} \approx \sqrt{d}$$

において、減少する密度関数と増大する球面面積が劇的なバランスを取り、鋭いピークを形成することが一目でわかる。

この幾何学は、標準ガウス潜在事前分布のもとで線形補間が持つ性質も説明する。独立な潜在ベクトル $\mathbf{z}_1, \mathbf{z}_2 \sim \mathcal{N}(\mathbf{0}, I_d)$ の中点 $\mathbf{z}_{\text{mid}} = \frac{1}{2}(\mathbf{z}_1 + \mathbf{z}_2)$ は $\mathcal{N}(\mathbf{0}, I_d/2)$ に従い、

$$\mathbb{E}\left[\|\mathbf{z}_{\text{mid}}\|_2^2\right] = \frac{d}{2}, \qquad \|\mathbf{z}_{\text{mid}}\|_2 \text{ は通常 } \sqrt{\frac{d}{2}} \text{ に近い}$$

となる。つまり、線形補間の中点は事前分布から得た標本より小さい半径に位置しやすく、事前分布の動径方向の確率質量がより小さい領域を通ることがある（原点に近いほどガウス分布の点ごとの確率密度は高い）。それが生成結果にどう影響するかはモデルや学習済み潜在分布によるため、この幾何だけから画像のぼけや破綻が必ず起こるとは言えない。補間経路を半径 $\sqrt{d}$ の球面上に保ちたい場合は、両端をその半径に正規化してから<strong>球面線形補間（SLERP: Spherical Linear Interpolation）</strong>を使う方法がある。$\widehat{\mathbf{z}}_i = \mathbf{z}_i/\|\mathbf{z}_i\|_2$、$\theta = \arccos(\langle\widehat{\mathbf{z}}_1,\widehat{\mathbf{z}}_2\rangle)$ とすると、経路は

$$\operatorname{SLERP}_{\sqrt d}(\mathbf{z}_1, \mathbf{z}_2; \alpha) = \sqrt{d}\left(\frac{\sin((1-\alpha)\theta)}{\sin\theta}\widehat{\mathbf{z}}_1 + \frac{\sin(\alpha\theta)}{\sin\theta}\widehat{\mathbf{z}}_2\right)$$

となり、半径一定の大円弧に沿う。SLERPは補間方法の一つであり、すべての生成モデルで必須というわけではない。

---

## 4. 「次元の呪い（Curse of Dimensionality）」の数理的解剖

1957年、動的計画法（Dynamic Programming）の創始者であるリチャード・ベルマン（Richard Bellman）は、高次元空間における最適化問題の計算量が次元 $d$ に対して指数関数的に爆発する現象を<strong>「次元の呪い（Curse of Dimensionality）」</strong>と名付けた。今日、データサイエンスや機械学習において「次元の呪い」と呼ばれる現象は、単なる計算量の爆発にとどまらず、以下の3つの深刻な数理的病理を含んでいる。

### 4.1 標本複雑性の指数爆発とグリッドの希薄化

単位超立方体 $[0, 1]^d$ 上で、軸ごとのグリッド分割を使って未知の関数を近似したり確率密度を推定したりする状況を考えよう。各座標軸を間隔 $\varepsilon = 0.1$（10分割）の解像度で均等に区切ると、グリッドセルの総数 $N$ は、

$$N(\varepsilon, d) = \left(\frac{1}{\varepsilon}\right)^d = 10^d$$

となる。$d=1$ なら10個、$d=3$ なら1,000個のセルがあり、各セルを埋めるには少なくとも同数の点が要る（ランダム標本では全セルを埋める保証にはさらに多く必要となる）。$d=100$ ではセル数だけで $10^{100}$ 個（1グーゴル、観測可能な宇宙に存在する全原子数 $\approx 10^{80}$ の $10^{20}$ 倍）となる。

このグリッド法では、$n$ が有限ならセル数が急増するにつれて未訪問セルが増える。グリッドや局所手法の難しさは、データが低次元構造に集中するなどの構造を利用できるかにも左右され、すべての高次元データセットが同じ意味で疎になるとは限らない。標準的な $d$ 次元ノンパラメトリック回帰では、適切な平滑性クラスや設計条件のもとで、$s$ 階微分可能な関数を推定するミニマックス最適平均二乗誤差（MSE）の代表的な収束レートが

$$\operatorname{MSE}(n) = \mathcal{O}\left(n^{-\frac{2s}{2s + d}}\right)$$

と表される（Stone, 1980）。分母の指数に次元 $d$ が入るため、$d \gg 2s$ では収束が遅くなる。たとえば $d=100,s=2$ なら指数は $-1/26$ で、漸近レート上MSEを半分にするには標本数を約 $2^{26}$ 倍にする必要がある。

---

### 4.2 距離コントラストの崩壊（Beyer et al., 1999）

さらに深刻なのが、高次元空間における<strong>ユークリッド距離（および一般の $L_p$ 距離）の識別能力の喪失</strong>である。

計算機科学者の Kevin Beyer ら（1999）は、高次元データベースにおける最近傍探索（Nearest Neighbor Search）の有効性を広い条件のもとで解析した。ここでは、その現象が見える十分条件の一つとして、独立同分布の座標をもつモデルを考える。
クエリ点 $\mathbf{Q} \in \mathbb{R}^d$（簡単のため原点 $\mathbf{0}$ とする）と、独立同一分布に従う $N$ 個のデータ点 $\mathbf{X}_1, \mathbf{X}_2, \dots, \mathbf{X}_N \in \mathbb{R}^d$ を考える。クエリから最も近い点までの距離を $D_{\min}^{(d)} = \min_{1 \le i \le N} \|\mathbf{X}_i\|_p$、最も遠い点までの距離を $D_{\max}^{(d)} = \max_{1 \le i \le N} \|\mathbf{X}_i\|_p$ と定義しよう。

$p \ge 1$ とし、各データ点の各座標 $X_{i, j}$ ($j = 1, \dots, d$) が独立同一分布に従い、$\mu_p = \mathbb{E}[|X_{i,j}|^p] > 0$ および $0 < \sigma_p^2 = \operatorname{Var}(|X_{i,j}|^p) < \infty$ と仮定する。このとき、距離の $p$ 乗は

$$\left(\|\mathbf{X}_i\|_p\right)^p = \sum_{j=1}^d |X_{i, j}|^p$$

と書ける。大数の法則と中心極限定理により、次元 $d \to \infty$ のとき、距離の $p$ 乗の平均は $d \cdot \mu_p$ に比例して成長するのに対し、その標準偏差（ばらつき）は $\sqrt{d} \cdot \sigma_p$ にしか成長しない。したがって、

$$\frac{\left(\|\mathbf{X}_i\|_p\right)^p}{d} \xrightarrow{p} \mu_p \qquad (d \to \infty)$$

となる。つまり、$p$ 乗距離を次元 $d$ で割った量が $\mu_p$ に確率収束し、生の距離は主要項 $\mu_p^{1/p}d^{1/p}$ を共有する。この結果、最近傍距離 $D_{\min}^{(d)}$ と最遠傍距離 $D_{\max}^{(d)}$ の<strong>相対コントラスト（Relative Contrast）</strong>は、固定されたサンプル数 $N$ に対して $0$ へと収束する。

$$\frac{D_{\max}^{(d)} - D_{\min}^{(d)}}{D_{\min}^{(d)}} \xrightarrow[d \to \infty]{p} 0$$

これは上記の仮定のもとで得られる特別な場合であり、Beyer らの結果はより広い条件を扱う。

さらに具体的に、$p=2$（ユークリッド距離）においてデルタ法（$\sqrt{d\mu_2 + \sqrt{d}\sigma_2 Z} = \sqrt{d\mu_2} + \frac{\sigma_2}{2\sqrt{\mu_2}} Z + o_p(1)$）を適用すれば、距離そのものの差 $D_{\max}^{(d)} - D_{\min}^{(d)} = \mathcal{O}_p(1)$ は定数オーダーにとどまるのに対し、分母の $D_{\min}^{(d)} = \Theta_p(\sqrt{d})$ は無限大へ増大する。

| 距離指標 $L_p$ ノルム | $D_{\min}^{(d)}$ の漸近オーダー | 絶対差 $D_{\max}^{(d)} - D_{\min}^{(d)}$ のオーダー | 相対コントラスト $\frac{D_{\max} - D_{\min}}{D_{\min}}$ | 高次元での幾何学的挙動 |
| :--- | :--- | :--- | :--- | :--- |
| $L_1$（マンハッタン距離） | $\Theta(d)$ | $\Theta(\sqrt{d})$（発散） | $\mathcal{O}(d^{-1/2}) \to 0$ | 絶対差は広がるが相対差は消失 |
| $L_2$（ユークリッド距離） | $\Theta(d^{1/2})$ | 固定 $N$ では $O_p(1)$ | $O_p(d^{-1/2}) \to 0$ | 固定クエリ・固定 $N$ では、距離の主要なスケールが $\propto \sqrt{d}$ にそろう |
| $L_p$（$p \ge 3$） | $\Theta(d^{1/p})$ | $\mathcal{O}_p(d^{1/p - 1/2}) \to 0$（収束） | $\mathcal{O}_p(d^{-1/2}) \to 0$ | 有限 $p$ の仮定下で絶対差も $0$ へ収束 |
| $L_\infty$（チェビシェフ距離） | 座標分布の裾に依存 | 一般的な率は定まらない | 有限 $p$ の仮定だけでは結論できない | 極値の漸近は裾分布など追加条件に依存 |

上の仮定のもとでは、固定されたクエリとデータ点数 $N$ に対し、最近傍距離と最遠傍距離は同じ主要スケールを持ち、相対コントラストは $0$ に近づく。これは、どの高次元データでもすべての点対が等距離になるという意味ではない。コントラストが小さい状況では、わずかな摂動や無関係な特徴量が順位に影響し、単純な $k$ 近傍法（$k$-NN）や距離に基づくクラスタリングの有用性を下げることがある。$L_1$、$L_2$、コサイン類似度などのどれが適切かはデータとタスクによって異なり、この漸近結果だけで常に優れる距離尺度を決めることはできない。

---

### 4.3 ハブ現象（Hubness Phenomenon）の出現

距離コントラストの崩壊と関連するが同一ではない現象として、Radovanović ら（2010）が分析した<strong>ハブ現象（Hubness）</strong>がある。ハブ現象の強さはデータ分布、距離尺度、検索条件に依存し、距離集中だけから必ず生じるとは限らない。

$N$ 個のデータ点からなる集合において、ある点 $\mathbf{x}$ が「他のいくつのデータ点の $k$ 近傍リスト（上位 $k$ 個の最も近い点）に登場するか」という回数を $N_k(\mathbf{x})$ と書こう。各データ点の近傍リストに合計 $Nk$ 個の項目があるため、全データ点にわたる $N_k(\mathbf{x})$ の平均値は、同距離の場合の順位を固定すれば定義から常に $k$ である。

Radovanović らが扱った条件のもとでは、次元が増すにつれて $N_k(\mathbf{x})$ の分布が右に歪み、一部の点は近傍として異常に多く現れる（<strong>ハブ</strong>）一方、ほとんど、またはまったく現れない点（<strong>アンチハブ</strong>）も生じうる。歪みの程度やアンチハブの数はデータ分布、距離尺度、検索条件に依存し、固定の次元しきい値や「大多数がアンチハブ」という結論は一般には成り立たない。

この偏りの一つの仕組みは、独立同分布のガウス点を比較するモデルで見られる。半径が典型値より小さい点は、独立なクエリ点との距離分布も変わり、半径差を動径方向の標準偏差単位で固定して比べる設定では、次元とともに平均距離の差が大きくなる。このため近傍リストに現れる確率が高まることはあるが、その点がすべてのクエリに必ず近いという意味ではない。ハブ現象が検索・学習に与える影響や対策の効果は、対象データと利用条件で測定する必要がある。

独立な等方ガウスベクトルでは、内積項は典型的にはノルム二乗項より小さいオーダーになるため、距離二乗はノルムの影響を受ける。しかし、この近似だけで「平均より少し小さいノルムなら全クエリに一斉に近くなり、近傍枠を独占する」とは結論できない。上記の説明は特定の確率モデルで起こりうる傾向であり、すべての埋め込み検索で特定の無関係な項目が常に上位になることや、特定の正規化が必須であることを意味しない。

$$\|\mathbf{x} - \mathbf{y}\|_2^2 = \|\mathbf{x}\|_2^2 + \|\mathbf{y}\|_2^2 - 2\langle \mathbf{x}, \mathbf{y} \rangle \approx \|\mathbf{x}\|_2^2 + \|\mathbf{y}\|_2^2$$

と、<strong>各点の原点からのノルムの2乗和だけでほぼ決まってしまう</strong>！したがって、自分自身のノルム $\|\mathbf{x}_{\text{hub}}\|_2$ が平均よりほんの少し小さいというだけで、その点は<strong>空間内のあらゆる方向の点 $\mathbf{y}$ に対して一斉に距離が短くなり</strong>、すべての点の最近傍枠を独占してしまうのである。このハブ現象は、音楽推薦システムや画像検索、LLMの埋め込みベクトル検索において「特定の無関係なアイテムがどんなクエリに対しても常に上位にヒットしてしまう」という実務上のバグの直接の原因となっており、コサイン正規化や Centered Norm 正規化（局所スケーリング）が必要とされる理由である。

---

## 5. 呪いから祝福へ：なぜ現代AI・機械学習は高次元で機能するのか？

ここまでの議論を読むと、「高次元空間では体積は消え、距離は意味を失い、標本数は指数爆発する。ならば、何千・何万次元もの特徴量を扱う現代のディープラーニングや大規模言語モデル（LLM）は、なぜこれほど見事に機能しているのか？」という疑問が生じるはずだ。

数学者デヴィッド・ドノホ（David Donoho, 2000）は、高次元性がもたらす「呪い」と「祝福」の両面を論じた。実は、高次元空間が持つ「測度集中」という性質は、素朴なグリッド探索を破壊する一方で、高次元システムの挙動を驚くほど規則的かつ予測可能なものに安定化させ、次元削減を可能にする最大の武器でもあったのである。

```mermaid
flowchart TD
    accTitle: 次元の呪いと祝福
    accDescr: 高次元データの構造、探索の限界、測度集中、多様体仮説、距離を保つ射影を示す図。
    A2["周囲空間<br/>R^d"] --> B2["データ構造と<br/>解析手法"]
    B2 --> C2["次元の呪い：<br/>一様グリッドは急増<br/>近傍の距離差は縮小"]
    B2 --> D2["次元の祝福"]
    D2 --> E2["測度集中：<br/>リプシッツ関数の<br/>値はあまり変わらない"]
    D2 --> F2["多様体仮説：<br/>本質的次元は<br/>dより小さい場合がある"]
    D2 --> G2["JL補題：<br/>m=O(ε^-2 log N)へ射影<br/>距離を保つ"]
```

---

### 5.1 レヴィ・ミルマン・タラグランの測度集中原理（リプシッツ関数の定数化）

測度集中の発展には、球面上の等周不等式を用いたポール・レヴィ（Paul Lévy）、高次元ノルム空間にほぼユークリッド的な断面が存在することを示すドヴォレツキーの定理の確率論的証明を与えたヴィタリ・ミルマン（Vitali Milman）、積空間の測度集中不等式を発展させたミシェル・タラグラン（Michel Talagrand）らが貢献した。タラグランは2024年にアーベル賞を受賞している。

測度集中には複数の定理があり、すべての高次元系に同じ形で適用できるわけではない。共通する考え方は、集中性を持つ確率測度のもとで、リプシッツ定数が制御された観測量は典型値から大きく外れにくい、ということである。

関数 $f: S^{d-1} \to \mathbb{R}$ が定数 $L > 0$ に関して $L$-リプシッツ連続であるとは、任意の $\mathbf{x}, \mathbf{y} \in S^{d-1}$ に対して

$$|f(\mathbf{x}) - f(\mathbf{y})| \le L \|\mathbf{x} - \mathbf{y}\|_2$$

が成り立つことをいう。このとき、一様ランダムな $\mathbf{x} \in S^{d-1}$ に対する<strong>レヴィの補題</strong>の標準的な形では、ある普遍定数 $c,C>0$ が存在して、中央値 $M_f$ の周りの確率が次のように抑えられる。

$$\mathbb{P}\left( \big| f(\mathbf{x}) - M_f \big| \ge t \right) \le C \exp\left( -c\frac{(d-1)t^2}{L^2} \right)$$

期待値の周りに書く定式化もあるが、その場合は定数が異なる。

また、標準ガウスベクトル $\mathbf{x} \sim \mathcal{N}(\mathbf{0}, I_d)$ に対する $L$-リプシッツ関数 $f: \mathbb{R}^d \to \mathbb{R}$ については、次元に依存しない普遍的な<strong>ガウス集中不等式（Tsirelson-Ibragimov-Sudakov の不等式）</strong>

$$\mathbb{P}\left( \big| f(\mathbf{x}) - \mathbb{E}[f(\mathbf{x})] \big| \ge t \right) \le 2 \exp\left( -\frac{t^2}{2 L^2} \right)$$

が成り立つ。半径 $\sqrt{d}$ の球面でも、リプシッツ関数には次元に依存しないオーダーの集中上界が得られるが、ガウス分布と球面一様分布は別の確率測度である。

応用例を述べるときは、測度・観測量・モデルの仮定を区別する必要がある。
1. <strong>統計力学</strong>：適切な統計集団では、系の大きさが増すにつれ、マクロな物理量の一部が典型値の近くに集中し、相対揺らぎが小さくなることがある。その速さは統計集団、相互作用、観測量の感度に依存し、変数が $10^{23}$ 個あるというだけで $\exp(-10^{23})$ の上界が得られるわけではない。
2. <strong>ランダム行列理論と深層学習の損失地形</strong>：スピングラス理論は、特定のランダムエネルギーモデルにおける臨界点を調べる。Choromanska ら（2015）は、変数の独立性、パラメータ化の冗長性、一様性などを仮定した簡略化・完全分離型ニューラルネットワークのモデルを球面スピングラスと結び付け、そのモデルにおける低い臨界値の帯構造を解析した。この結果は、現代のすべてのネットワークで高損失の臨界点が鞍点になることや、SGDが悪い局所解から必ず脱出することを証明するものではない。モデルの仮定と適用範囲を保って解釈する必要がある。

---

### 5.2 多様体仮説（Manifold Hypothesis）と本質的次元

高次元での機械学習を考える際の有用な仮説の一つが、<strong>多様体仮説（Manifold Hypothesis）</strong>である。実世界の高次元データの一部は、$\mathbb{R}^d$ の中の低次元な集合の近くに分布すると考える。ただし、これはデータや課題に応じて検討する仮説であり、一般に成り立つ定理ではない。

たとえば、$1000 \times 1000$ ピクセルのカラー画像は、RGB各チャンネルを並べると $d = 3,000,000$（300万）次元空間の1点である。もし空間 $[0, 1]^{3000000}$ から一様ランダムに1点をサンプリングすれば、得られる画像は99.9999...%の確率で「砂嵐（ホワイトノイズ）」であり、猫や人間の顔や風景写真が偶然現れる確率は事実上ゼロである。

たとえば自然画像・音声・文章などの一部のデータを、外囲空間（Ambient Space）$\mathbb{R}^d$ の中の低次元な<strong>非線形多様体（Manifold）$\mathcal{M}$</strong>、またはその近傍で近似するモデルがある。多様体の自由度の数を<strong>本質的次元（Intrinsic Dimension: $d_{\text{int}}$）</strong>と呼ぶ。

本質的次元の推定値は、データセット、距離尺度、推定方法によって異なり、ベンチマーク全体に共通する唯一の標準値があるわけではない。

多様体上の学習では、問題設定によって本質的次元が外囲次元より重要な役割を果たす。Bickel and Li (2007) は、滑らかさやサンプリングに関する仮定のもとで、多様体上の局所多項式回帰が多様体の次元に応じた収束率を達成できることを示した。Narayanan and Mitter (2010) は別の問題として、多様体の次元・体積・曲率に上限を置く条件のもとで、外囲次元に依存しない多様体推定の標本複雑性を示している。これらの結果を、回帰・分類・近傍探索すべてに共通する単一の誤差率として一般化することはできない。多様体仮説は有用なモデル化の考え方だが、実データが厳密な低次元多様体に載るとは限らず、適用できる結論は課題・データ・距離の定義や幾何学的仮定に依存する。

---

### 5.3 ジョンソン・リンデンシュトラウスの補題（Johnson-Lindenstrauss Lemma）

そして、高次元幾何学の「測度集中」がもたらす最も劇的なアルゴリズム的恩恵が、1984年にウィリアム・ジョンソン（William B. Johnson）とヨラム・リンデンシュトラウス（Joram Lindenstrauss）が証明した<strong>ジョンソン・リンデンシュトラウスの補題（JL Lemma）</strong>である。

> <strong>定理（Johnson-Lindenstrauss Lemma, 1984）</strong>
> 任意の許容誤差 $\varepsilon \in (0, 1)$ と、$d$ 次元ユークリッド空間 $\mathbb{R}^d$ 内の任意の $N$ 個の点集合 $X = \{\mathbf{x}_1, \mathbf{x}_2, \dots, \mathbf{x}_N\} \subset \mathbb{R}^d$ が与えられたとする。このとき、射影先の次元 $m$ を
>
> $$m \ge \frac{4 \ln N}{\varepsilon^2 / 2 - \varepsilon^3 / 3} = \mathcal{O}\left(\frac{\ln N}{\varepsilon^2}\right)$$
>
> を満たす整数にとれば、ある線形写像 $f: \mathbb{R}^d \to \mathbb{R}^m$ が存在し、すべての点ペア $\mathbf{x}_i, \mathbf{x}_j \in X$ に対して、2点間の距離の2乗が誤差 $(1 \pm \varepsilon)$ 倍の範囲で厳密に保存される。
>
> $$(1 - \varepsilon) \|\mathbf{x}_i - \mathbf{x}_j\|_2^2 \le \|f(\mathbf{x}_i) - f(\mathbf{x}_j)\|_2^2 \le (1 + \varepsilon) \|\mathbf{x}_i - \mathbf{x}_j\|_2^2$$

この定理の衝撃的なポイントを2つ確認しよう。
1. <strong>元の次元 $d$ に依存しない上界</strong>：必要な次元の上界 $m = \mathcal{O}(\varepsilon^{-2} \ln N)$ は $d$ に依存しない。ここで示した明示的な十分条件では、$N = 1,000,000$、$\varepsilon = 0.1$ のとき $m \ge 11,842$（整数に切り上げ）となる。より鋭い上界や目標とする失敗確率を選べば定数は変わるが、$N$ への依存は<strong>対数 $\ln N$</strong>である。
2. <strong>写像 $f$ はデータを使わずにランダム行列から構成できる</strong>：以下の証明では、各成分が独立な標準正規分布に従う $m \times d$ 行列 $R$ を用いる。Achlioptas (2003) の疎な分布など、別の分布でも適切な定数によるJL型の保証が得られる。写像を
   $$f(\mathbf{x}) = \frac{1}{\sqrt{m}} R \mathbf{x}$$
   と<strong>ランダム射影（Random Projection）</strong>するだけで、高い確率で上式が成立する。

なぜランダム行列で距離を保てるのだろうか。以下の証明では、ガウス射影から得られるカイ二乗分布の集中を使う。これは第3.3節のガウス円環の議論と関連するが、同じ不等式そのものではない。

<strong>【JL補題の簡潔な証明スケッチ】</strong>
差が $0$ でない任意のペア $(i,j)$ について、差ベクトルを正規化した単位ベクトルを $\mathbf{u} = \frac{\mathbf{x}_i - \mathbf{x}_j}{\|\mathbf{x}_i - \mathbf{x}_j\|_2} \in S^{d-1}$ とおく。線形性より、$\|f(\mathbf{u})\|_2^2 \in [1-\varepsilon, 1+\varepsilon]$ が示せればよい。重複する点のペアは距離 $0$ を自明に保つ。
ランダム行列 $R$ の第 $k$ 行ベクトルを $\mathbf{r}_k \sim \mathcal{N}(\mathbf{0}, I_d)$（$k = 1, \dots, m$）とすると、$\|\mathbf{u}\|_2 = 1$ より、内積 $Z_k = \langle \mathbf{r}_k, \mathbf{u} \rangle$ は独立な1次元標準正規分布 $\mathcal{N}(0, 1)$ に従う（正規分布の回転不変性）。したがって、射影後のノルムの2乗は

$$\|f(\mathbf{u})\|_2^2 = \frac{1}{m} \sum_{k=1}^m \langle \mathbf{r}_k, \mathbf{u} \rangle^2 = \frac{1}{m} \sum_{k=1}^m Z_k^2 \sim \frac{1}{m} \chi^2_m$$

となり、期待値は $\mathbb{E}[\|f(\mathbf{u})\|_2^2] = \frac{1}{m} \cdot m = 1$ である。第3.3節で見たカイ二乗分布の測度集中不等式（薄殻集中）により、1つのペア $(i, j)$ について $\|f(\mathbf{u})\|_2^2$ が $1 \pm \varepsilon$ の範囲から外れる確率は、

$$\mathbb{P}\left( \big| \|f(\mathbf{u})\|_2^2 - 1 \big| > \varepsilon \right) \le 2 \exp\left( -m \left(\frac{\varepsilon^2}{4} - \frac{\varepsilon^3}{6}\right) \right)$$

と、射影先の次元 $m$ に関して指数関数的に減衰する！
データ点集合 $X$ には全部で $\binom{N}{2} = \frac{N(N-1)}{2} < \frac{N^2}{2}$ 個のペアが存在する。ユニオンバウンド（ブールの不等式）をとれば、少なくとも1つのペアで距離の歪みが $\varepsilon$ を超えてしまう「失敗確率」$P_{\text{fail}}$ は、

$$P_{\text{fail}} \le \binom{N}{2} \cdot 2 \exp\left( -m \left(\frac{\varepsilon^2}{4} - \frac{\varepsilon^3}{6}\right) \right) < N^2 \exp\left( -m \left(\frac{\varepsilon^2}{4} - \frac{\varepsilon^3}{6}\right) \right) = \exp\left( 2 \ln N - m \left(\frac{\varepsilon^2}{4} - \frac{\varepsilon^3}{6}\right) \right)$$

となる。したがって、$m \ge \frac{4 \ln N}{\varepsilon^2/2 - \varepsilon^3/3}$ と選べば指数は $0$ 以下となる。さらに $2\binom{N}{2}<N^2$ なので、上の失敗確率の上界は厳密に $1$ 未満であり、全ペアの距離を同時に保つ写像が存在する。定数を大きくすれば失敗確率は $N$ に対して多項式的に減少する。（証明終）

ここで用いたガウス二乗和（カイ二乗分布）の裾確率評価が、このJL補題の証明における集中の一段階である。圧縮センシングもランダム測定を用いるが、その復元保証には信号のスパース性や測定行列の性質など、別の仮定が必要であり、JL補題だけから導かれるものではない。局所鋭敏ハッシュ（LSH）も別系統の手法だが、埋め込みと組み合わせて使うことがある。

| 次元削減・表現手法 | アプローチの分類 | 計算コストと特徴 | 保存する幾何学的構造 | 主な応用領域 |
| :--- | :--- | :--- | :--- | :--- |
| <strong>ランダム射影 (JL補題)</strong> | 線形・データ非依存 | 行列積（$O(dmN)$。高速化手法もある）・$m = O(\varepsilon^{-2}\ln N)$ | 対象とする有限点集合の全ペア二乗ユークリッド距離を $(1\pm\varepsilon)$ の範囲で近似 | 次元削減・近似近傍探索の前処理・ストリーミング埋め込み |
| <strong>主成分分析 (PCA / SVD)</strong> | 線形・データ依存 | 共分散行列の固有値分解・分散最大化部分空間への直交射影 | 分散（全ペア二乗距離の和）の最適線形近似 | ノイズ除去・特徴圧縮・探索的データ解析 |
| <strong>t-SNE / UMAP</strong> | 非線形・近傍グラフベース | 局所類似度やファジィ近傍グラフをもとに低次元配置を最適化 | 局所近傍の可視化を意図するが、大域距離やクラスタ間隔は歪みうる | シングルセルRNA解析・埋め込みの可視化 |
| <strong>Autoencoder / VAE / 拡散モデル</strong> | 非線形・深層学習ベース | データ依存の表現や生成写像を学習 | 本質的次元や意味距離を一般に保つ保証はない | 画像生成・表現学習・異常検知 |

---

## 6. 結論：直感を超えた先にある数学の視座

高次元空間の世界を旅して、私たちは何を見たのか。最後に全体の論理的なつながりを振り返ろう。

1. $d$ 次元空間では、半径 $r$ の球の体積が $r^d$ に比例する。単位球の表面から厚さ $c/d$ の殻に入る体積の割合は $1-(1-c/d)^d$ で、$d \to \infty$ では $1-e^{-c}$ に近づく。したがって、<strong>任意に高い割合を含めるには定数 $c$ を十分大きく選べばよく、必要な殻の厚さは $O(1/d)$ となる</strong>。
2. 一方、直交座標系におけるピタゴラスの定理 $\|\mathbf{x}\|_2 = \sqrt{\sum_{i=1}^d x_i^2}$ により、超立方体 $[-1,1]^d$ の頂点は原点から $\sqrt{d}$ の彼方へ伸びていく。そのため、<strong>単位球の体積は $d=5$ をピークに $0$ へ消滅し、超立方体から一様に選んだ点の距離の二乗は期待値 $d/3$ に集中するため、典型的な距離は $\sqrt{d/3}$ 程度であり、頂点の距離 $\sqrt{d}$ とは異なる。単位球内の体積比 $V_d(1)/2^d$ は $0$ に近づくが、これは体積が頂点近傍へ集中することを意味しない。$d \ge 10$ では球充填の中心球が箱の壁を突き破る</strong>。
3. 任意に固定した赤道ごとに球面上の面積のほぼすべてがその周囲 $\pm O(1/\sqrt{d})$ に集中する。球面から独立一様に選んだ2つの単位ベクトルは<strong>ほぼ確実に準直交する</strong>。さらに、任意の $0<\varepsilon<1$ に対し、ユニオンバウンドから $N < \exp((d-1)\varepsilon^2/4)$ を満たす本数の単位ベクトルを、すべてのペアの内積が絶対値 $\varepsilon$ 未満となるように選べる。この指数的な容量は超高次元計算や重ね合わせ表現を考える幾何学的な直感になる。
4. 確率密度が原点で最大となる標準ガウス分布 $\mathcal{N}(\mathbf{0}, I_d)$ でも、任意の固定半径 $R$ に対して $\mathbb{P}(\|X\|_2\le R)\to0$（$d\to\infty$）となる。球の表面積 $r^{d-1}$ と密度の積で半径方向の質量が変わるため、確率質量は<strong>半径 $\sqrt{d}$ の周囲、厚さ $O(1)$ の球殻に集中する</strong>。
5. 指数的なグリッド増加と、適切な仮定のもとでの距離コントラストの崩壊は、高次元解析における課題となる。ハブ現象は距離集中と関連するが別の現象であり、データや検索条件に依存する。一方、測度集中や<strong>ジョンソン・リンデンシュトラウスの補題</strong>（$m = O(\varepsilon^{-2} \ln N)$）などは、高次元データの解析や、距離を保つ次元削減に役立つ。

3次元の世界に閉じ込められた私たちの肉眼は、1000次元の球面や10次元の超立方体を直接「見る」ことは決してできない。しかし、ガウス積分、大数の法則、そして測度集中不等式という<strong>数学の眼（レンズ）</strong>を通すとき、私たちは3次元の錯覚を脱ぎ捨て、高次元空間の鮮やかな幾何学的秩序を手に取るように理解し、自在に設計することができるのである。

---

## 参考文献・さらなる学習のために

- Bellman, R. (1957). *Dynamic Programming*. Princeton University Press.
- Achlioptas, D. (2003). "Database-friendly random projections: Johnson-Lindenstrauss with binary coins." *Journal of Computer and System Sciences*, 66(4), 671–687. https://doi.org/10.1016/S0022-0000(03)00025-4.
- Aggarwal, C. C., Hinneburg, A., & Keim, D. A. (2001). "On the Surprising Behavior of Distance Metrics in High Dimensional Spaces." In *Database Theory—ICDT 2001*, LNCS 1973, 420–434. https://doi.org/10.1007/3-540-44503-X_27.
- Bickel, P. J., & Li, B. (2007). "Local polynomial regression on unknown manifolds." *IMS Lecture Notes–Monograph Series*, 54, 177–186. https://doi.org/10.1214/074921707000000148.
- Johnson, W. B., & Lindenstrauss, J. (1984). "Extensions of Lipschitz mappings into a Hilbert space." *Contemporary Mathematics*, 26, 189–206.
- Milman, V. D., & Schechtman, G. (1986). *Asymptotic Theory of Finite Dimensional Normed Spaces*. Lecture Notes in Mathematics, Vol. 1200, Springer.
- Stone, C. J. (1980). "Optimal Rates of Convergence for Nonparametric Estimators." *The Annals of Statistics*, 8(6), 1348–1360.
- Talagrand, M. (1995). "Concentration of measure and isoperimetric inequalities in product spaces." *Publications Mathématiques de l'IHÉS*, 81, 73–205.
- Beyer, K., Goldstein, J., Ramakrishnan, R., & Shaft, U. (1999). "When is 'nearest neighbor' meaningful?" In *Proceedings of ICDT '99* (pp. 217–235).
- Candès, E. J., Romberg, J., & Tao, T. (2006). "Robust uncertainty principles: Exact signal reconstruction from highly incomplete frequency information." *IEEE Transactions on Information Theory*, 52(2), 489–509.
- Choromanska, A., Henaff, M., Mathieu, M., Ben Arous, G., & LeCun, Y. (2015). "The Loss Surfaces of Multilayer Networks." *Proceedings of the 18th International Conference on Artificial Intelligence and Statistics*, PMLR 38, 192–204. https://proceedings.mlr.press/v38/choromanska15.html.
- Donoho, D. L. (2000). *High-Dimensional Data Analysis: The Curses and Blessings of Dimensionality*. Aide-Memoire, Stanford University.
- Laurent, B., & Massart, P. (2000). "Adaptive estimation of a quadratic functional by model selection." *The Annals of Statistics*, 28(5), 1302–1338. https://doi.org/10.1214/aos/1015957395.
- van der Maaten, L., & Hinton, G. (2008). "Visualizing Data using t-SNE." *Journal of Machine Learning Research*, 9(86), 2579–2605. https://www.jmlr.org/papers/v9/vandermaaten08a.html.
- McInnes, L., Healy, J., Saul, N., & Großberger, L. (2018). "UMAP: Uniform Manifold Approximation and Projection." *Journal of Open Source Software*, 3(29), 861. https://doi.org/10.21105/joss.00861.
- Ledoux, M. (2001). *The Concentration of Measure Phenomenon*. American Mathematical Society.
- Narayanan, H., & Mitter, S. (2010). "Sample Complexity of Testing the Manifold Hypothesis." In *Advances in Neural Information Processing Systems 23*.
- Radovanović, M., Nanopoulos, A., & Ivanović, M. (2010). "Hubs in space: Popular nearest neighbors in high-dimensional data." *Journal of Machine Learning Research*, 11, 2487–2531.
- Vershynin, R. (2018). *High-Dimensional Probability: An Introduction with Applications in Data Science*. Cambridge University Press.
- Elhage, N., Hume, T., Olsson, C., Schiefer, N., Henighan, T., Kravec, S., et al. (2022). "Toy Models of Superposition." *Transformer Circuits Thread*, Anthropic. https://arxiv.org/abs/2209.10652.
- Blum, A., Hopcroft, J., & Kannan, R. (2020). *Foundations of Data Science*. Cambridge University Press. (特に Chapter 2: High-Dimensional Space)
