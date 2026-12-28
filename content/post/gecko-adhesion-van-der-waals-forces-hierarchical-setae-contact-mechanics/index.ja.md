---
title: "なぜヤモリはガラスの天井を逆さまに歩けるのか：ファンデルワールス力と階層的ナノ毛（セタ）の凝着科学"
description: "粘着剤も吸盤も使わずに垂直なガラス壁や天井を自在に疾走するヤモリ。ロンドン分散力、セタとスパチュラの階層構造、JKR接触力学、方向性凝着と歩行時の足指の過伸展を、実験と理論に基づいて解説する。"
slug: "gecko-adhesion-van-der-waals-forces-hierarchical-setae-contact-mechanics"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "科学"
tags:
  - "Biophysics"
  - "Biomimetics"
  - "Contact Mechanics"
  - "Intermolecular Forces"
  - "Physics"
math: true
draft: false
---
## 1. 古代の記述から現代の接着機構へ

アリストテレス（紀元前384–322年）は『動物誌』第9巻第9章で、キツツキが頭を下にして木を登り降りすると記し、その動きを「ヤモリのように」と比較しています。この箇所の主語はキツツキで、ヤモリが逆さまに走る様子を直接記述したものではありません。ここでは古代の比較表現として紹介します（[『動物誌』第9巻第9章の英訳](https://classics.mit.edu/Aristotle/history_anim.9.ix.html)）。

トッケイヤモリ（*Gekko gecko*）は大型のヤモリで、体の大きさには性別や個体による差があります。別種 *Hemidactylus garnotii* の垂直登攀を測定した研究では、最高速度 $0.77\,\text{m/s}$、歩行周期 $15\,\text{Hz}$ が報告されています。別の研究では典型的な歩行間隔が約 $20\,\text{ms}$ とされますが、速度や歩行周期は種・条件で変わり、すべてのヤモリに共通する値ではありません（[垂直登攀](https://pubmed.ncbi.nlm.nih.gov/16391348/)、[足裏接着・剥離](https://pmc.ncbi.nlm.nih.gov/articles/PMC1748224/)）。

ヤモリの足裏は、分泌液で接着する湿式ではなく、ケラチン質の剛毛（セタ）による乾式凝着で、分子間力がその機構に関与する。よく引用される約 $130\,\text{kgf}$ という値は、トッケイヤモリの約650万本のセタがすべて同時に最大の力を発揮すると仮定した理論上の推定であり、ヤモリが実際にその荷重を支えた実験結果ではない。実際の力は接触できるセタの数や向きなどに左右される（[Autumn & Peattie, 2002](https://academic.oup.com/icb/article-abstract/42/6/1081/698253)）。

では、ヤモリはどうして垂直面に登り、付着と剥離を素早く切り替えられるのか。以下では、理論上の力の推定と実際に観察された登攀性能を区別しながら、ファンデルワールス力、接触力学、足指の運動からそのしくみを見ていく。

---

## 2. 接着機構の仮説を実験結果から評価する

ヤモリの足裏については、吸盤、分泌液、単純摩擦、機械的な引っかかり、静電気、毛細管力など複数の説明が提案されてきました。2000年と2002年の研究が検証したのは特定の予測であり、あらゆる表面・湿度・動作条件で他の力が一切寄与しないと証明したわけではありません。

2000年の研究では、向きを整え、法線方向に予圧した後に約5 μmずらした単一セタが、平均最大接着力194 ± 25 μN（n=28）を示しました。滑らかなセンサー面でも力が測定され、結果は分子間力による接着と整合します。全セタが同時に最大接触すると仮定して算出した個体全体の力は理論外挿であり、実際にヤモリがその力を発揮したという意味ではありません。この結果も、別の表面におけるあらゆる機械的寄与を排除するものではありません（[Autumn et al., 2000](https://pubmed.ncbi.nlm.nih.gov/10864324/)）。

2002年の研究では、生きたトッケイヤモリの趾と単離セタを、高分極性の基板で比較しました。強疎水性のGaAs上で趾が示したせん断応力は0.213 ± 0.007 N/mm²、Si上では0.218 ± 0.008 N/mm²で、有意差はありませんでした（P > 0.5）。この結果は毛細管水橋が接着に必須という説明に反し、試験条件ではファンデルワールス接着を支持します。湿度による二次的影響まで否定するものではありません（[Autumn et al., 2002](https://pmc.ncbi.nlm.nih.gov/articles/PMC129431/)）。

これらの研究から、吸盤や単純摩擦だけでは観察された接着を説明できず、分泌液も主要機構として支持されないと言えます。静電気や毛細管力が必須という予測も支持されません。一方、摩擦は接着と同時に働き得ますし、粗い面での機械的な寄与や湿度の影響が常にゼロだと結論することもできません。試験された条件では、乾式接着にファンデルワールス相互作用が大きく寄与することが示されています。

## 3. トッケイヤモリ足裏のマルチスケール階層構造（マクロからナノへ）

ここで一つの重大な疑問が浮かび上がる。もしファンデルワールス力がすべての物質間に普遍的に働いているのであれば、<strong>なぜ私たち人間は手のひらをガラス壁に押し付けてもヤモリのように張り付くことができないのか？</strong>

ファンデルワールス相互作用による接着は、表面同士が原子スケールに近づいたときに強く働く。皮膚やゴムは肉眼では滑らかに見えても微細な凹凸があり、接触の広がりは表面形状、荷重、材料の変形しやすさで変わる。そのため、特定の実接触面積をすべての皮膚やゴムに共通する割合として示すことはできない。



```mermaid
flowchart TD
    L1["トッケイヤモリ<br/>（Gekko gecko）"] --> L2["趾下薄板（ラメラ）<br/>4足・20本の趾<br/>各趾に約15–20枚"]
    L2 --> L3["剛毛（セタ）<br/>Setaeの配列"]
    L3 --> L4["階層的に分岐<br/>中間枝の直径<br/>約1–2 μm"]
    L4 --> L5["へら状ナノ突起<br/>スパチュラ"]
    L5 --> L6["β-ケラチン鎖<br/>量子双極子<br/>D₀：約0.3–0.4 nm<br/>ロンドン分散力が<br/>基板原子を引く"]
```

この階層構造は、趾下薄板からセタ、枝分かれ構造、スパチュラまでをつなぐ。図では主要な構成要素を大分類で示している。枝分かれを何段として数えるかは、研究やモデルの定義によって異なる。


Russellら（2026）は腱で定義するLDT領域を足裏の境界とし、全20趾への外挿から総面積約402 mm²、セタ約573万本、スパチュラ先端約23.36億個と推定した。これは標本に基づく推定であり、従来値と異なるのは足裏の境界定義や外挿方法にもよる。総数は直接数えた値ではない（[Russell et al., 2026](https://doi.org/10.1111/joa.70251)）。

同研究は腱で定義したLDT領域のセタ密度を約16,000〜24,000本/mm²と報告し、趾下パッド内で密度が変化することも示した。

同領域で報告されたセタの長さは約50〜130 μm、基部直径は3.5〜4.5 μmである。これは全てのセタに共通する値ではなく、腱で定義されたLDT領域の測定範囲である。

### 3.1 ラメラ（薄板）からセタ（剛毛）、そしてスパチュラ（ナノへら）へ

トッケイヤモリの足裏をマクロからナノへとズームインしていくと、以下のような精緻な階層構造が現れる（Ruibal & Ernst, 1965; Russell, 1975; Autumn et al., 2000）。

1. <strong>趾下薄板（Scansors / Lamellae：ミリメートル領域 $\sim 1\text{〜}10\,\text{mm}$）</strong>
   ヤモリの4本の足にはそれぞれ5本の指（趾）があり、各指の裏側には屋根瓦のように重なり合った約 $15\text{〜}20$ 枚の柔らかいひだ——<strong>趾下薄板（ラメラ）</strong>が並んでいる。従来の投影面積による推定では、4足の足裏パッド合計は $A_{\text{total}} \approx 220\,\text{mm}^2$（$2.2\,\text{cm}^2$）とされた。ラメラの内部には<strong>血管洞（血洞：Vascular sinus）</strong>と呼ばれる血液のクッションと、指の屈伸と連動する精巧な<strong>側方腱ネットワーク</strong>が張り巡らされており、ミリメートル単位の大きな壁面のうねりに足裏全体を柔らかく追従させる。
2. <strong>剛毛：セタ（Setae：マイクロメートル領域 $\sim 100\,\mu\text{m}$）</strong>
   各ラメラの表面を走査型電子顕微鏡（SEM）で拡大すると、ビロードの絨毯のようにびっしりと生え揃った微細な毛——<strong>セタ（Seta、複数形 Setae）</strong>の格子状配列が現れる。
   - 1本のセタの長さは $L_s \approx 30\text{〜}130\,\mu\text{m}$（代表値 $100\,\mu\text{m}$）、太さ（直径）は $d_s \approx 4.2\text{〜}5\,\mu\text{m}$（人間の髪の毛の約20分の1の細さ）である。
   - セタ密度は約 $14,000$ 本/$\text{mm}^2$、4足のパッド面積は約 $220\,\text{mm}^2$ とされる。Autumn et al. (2000) は1足あたり約50万本と記し、4足で約200万本となる。密度と面積からの概算は約308万本となるため、個体数は推定法により異なる。
3. <strong>へら状終端：スパチュラ（Spatulae：ナノメートル領域 $\sim 200\,\text{nm}$）</strong>
   さらに倍率を上げて1本のセタの先端を拡大すると、セタは数段階にわたって細い枝（Branches）へと枝分かれし、その最先端には<strong>1本のセタあたり $100\text{〜}1,000$ 個</strong>もの極小の三角形の「へら（しゃもじ）」のような構造——<strong>スパチュラ（Spatula、複数形 Spatulae）</strong>がついている。
   - スパチュラの柄の長さは約 $0.5\,\mu\text{m}$（$500\,\text{nm}$）、先端の三角形パドル部分の幅は $b_s \approx 200\,\text{nm}$（可視光の波長よりも小さい！）、そして<strong>先端の厚みはわずか $t_s \approx 5\text{〜}10\,\text{nm}$</strong> しかない。
   - 以前のセタ総数と1本あたりの先端数を組み合わせた外挿では、4足のスパチュラ先端数は<strong>$2\times 10^8$〜$2\times 10^9$個</strong>と見積もられていた。新しい境界定義に基づく推定値は直前の段落に示す。

Russellら（2026）は、腱で区切ったLDT領域でセタ1本あたり約250〜560個のへら状先端を推定し、その数は趾パッドの近位側から遠位側に増えると報告した。個々のセタに属する先端だけを分離して数えるのは難しく、この値も近似である。

### 3.2 実効弾性率とダールキスト基準：モデル値と実測値

粘着テープ分野のダールキスト基準は、室温・1 Hzでのヤング率が概ね100 kPa以下という経験的な目安です。感圧接着剤の指標であり、ヤモリの接着を直接示す普遍法則ではありません。

傾いた円柱状セタを片持ち梁、配列を連続体層とみなす簡略モデルでは、実効弾性率は次式です。

$$E_{\mathrm{eff}} = \frac{3\pi}{4\sin\alpha_0} E_{\mathrm{bulk}} \left(\frac{r}{L}\right)^2 \left(\frac{r}{s}\right)^2$$

E_bulk=2 GPa、r=2.1 μm、L=100 μm、s=8.5 μm、α₀=45°を代入すると約179 kPaです。これはモデル推定で、実測値ではありません。Autumn et al. (2006) は単離セタ配列で、垂直圧縮83 ± 4.0 kPa、自然なドラッグ方向の+45°圧縮86 ± 4.4 kPa、逆向き−45°圧縮110 ± 4.7 kPaを測定しました。配列は方向依存の剛性をもつ弾性体で、粘弾性テープとは異なります。「基準に全方向で完全一致」とは言えません（[Autumn et al., 2006](https://pubmed.ncbi.nlm.nih.gov/16943496/)）。

### 3.3 単一セタの測定と個体全体への理論外挿

2000年の『Nature』論文において、オータム、リャン（Y. A. Liang）、ケニー、フルらは、半導体微細加工技術で作製した超高感度の二軸ピエゾ抵抗型MEMSカンチレバーセンサーを用い、ピンセットで切り出した<strong>たった1本のセタ</strong>が発生させる凝着力を世界で初めて直接測定した。

- <strong>単一セタの最大せん断凝着力（壁面に沿って引っ張る力）</strong>：
  微小な垂直予荷重（Preload）を与えて壁面に平行に約 $5\,\mu\text{m}$ 引きずったとき、1本のセタは最大で <strong>$F_{\parallel,\text{seta}} \approx 194 \pm 25\,\mu\text{N}$（約 $200\,\mu\text{N} \approx 20\,\text{mgf}$）</strong>もの力を発生させた。
- <strong>単一セタの法線方向引き離し凝着力：</strong>Autumn et al. (2002) は、単一セタをMEMSカンチレバーに接触させて引き離す測定で、約 $40\,\mu\text{N}$ の法線方向凝着力を測定した。これは初期せん断力ではなく、約 $5\,\mu\text{m}$ 滑らせた後の最大せん断力とは別の測定量である。
- <strong>4足の法線方向凝着力の理論外挿（セタ数の推定に依存）</strong>：法線方向の引き離し凝着力を $F_{\perp,\text{seta}} \approx 40\,\mu\text{N}$、4足の合計を $2 \times 10^6$ 本と仮定した積は、
  $$F_{\perp,\text{total}} = (2 \times 10^6) \times (40 \times 10^{-6}\,\text{N}) = 80\,\text{N} \quad (\text{約 } 8.2\,\text{kgf})$$
  Autumn et al. (2000) が示した「1足あたり約50万本」という見積もりを4足に当てはめると、合計は約200万本となる。各セタが最大せん断力 $200\,\mu\text{N}$ を同時に発揮するという理論上限は、
  $$F_{\parallel,\text{total,max}} = (5 \times 10^5\,\text{本/足} \times 4\,\text{足}) \times 200\,\mu\text{N} = 400\,\text{N} \quad (約 41\,\text{kgf})$$
  一方、Autumn と Peattie (2002) が示した別の推定は、トッケイヤモリ1個体あたり $6.5 \times 10^6$ 本であり、同じ仮定では $1,300\,\text{N}$（約 $133\,\text{kgf}$）となる。個体数の推定は文献間で異なるため、どちらも全セタが最適配向で同時に接触すると仮定した理論値であり、実測された荷重ではない。
- <strong>単純な力の比較の読み方：</strong>質量 $50\,\text{g}$ の個体の重力は約 $0.5\,\text{N}$ である。最大せん断力 $200\,\mu\text{N}$ を各セタが出すと仮定した算術では、同じ大きさに約2,500本が必要になる。これは実測の安全率や接触本数ではなく、力が同じ向きに加算されるとする単純比較である。法線方向の約 $40\,\mu\text{N}$ は別の測定なので、体重を支えるせん断力として数えない。

## 4. ファンデルワールス力とロンドン分散力の量子電気力学（ミクロからマクロへの積分）

では、1個のスパチュラ（幅 $200\,\text{nm}$、厚さ $5\,\text{nm}$）とガラスや半導体基板の間でどのようにして引力が生まれるのか？ ここでは分子間力の量子力学的起源から出発し、ハマカー（Hugo C. Hamaker, 1937）の体積積分およびリフシッツ（Evgeny Lifshitz, 1956）のマクロ量子電気力学（カシミール＝リフシッツ理論）までを厳密に導出する。

### 4.1 ファンデルワールス相互作用の3成分（Keesom・Debye・London）

1873年、オランダの物理学者ヨハネス・ファン・デル・ワールス（Johannes Diderik van der Waals、1910年ノーベル物理学賞）は、実在気体の状態方程式 $\left(P + \frac{a}{V_m^2}\right)(V_m - b) = RT$ において、電荷を持たない中性分子同士の間にも普遍的な引力項 $a/V_m^2$ が存在することを示した。その後、20世紀初頭にケーソム（W. H. Keesom, 1915）、デバイ（P. Debye, 1920）、そしてフリッツ・ロンドン（Fritz London, 1930）の研究により、距離 $r$ だけ離れた2つの中性分子間に働くファンデルワールス相互作用ポテンシャル $U_{\text{vdW}}(r)$ は、すべて<strong>距離の6乗に反比例する3つの引力項の和</strong>として表されることが明らかになった：

$$U_{\text{vdW}}(r) = -\frac{C_{\text{total}}}{r^6} = -\frac{C_{\text{Keesom}} + C_{\text{Debye}} + C_{\text{London}}}{r^6}$$

この $r^{-6}$ 則は、分子の代表的な電子遷移波長より十分短い距離における非遅延領域の近似である。距離がその波長に比べて大きくなると、光速が有限であることによる遅延効果で漸近的な距離依存性は $r^{-7}$ に変わる（Casimir–Polder相互作用）。

1. <strong>ケーソム配向力（Keesom Orientation Force：永久双極子 — 永久双極子）</strong>
   水分子（$\text{H}_2\text{O}$）のように永久電気双極子モーメント $p_1, p_2$ を持つ極性分子同士が、熱運動（温度 $T$）の中で互いに引力が働く向きに統計力学的に優先配向することで生じる引力：
   $$U_{\text{Keesom}}(r) = -\frac{2}{3 k_B T} \frac{p_1^2 p_2^2}{(4\pi\varepsilon_0)^2 r^6} \implies C_{\text{Keesom}} = \frac{2 p_1^2 p_2^2}{3 (4\pi\varepsilon_0)^2 k_B T}$$
2. <strong>デバイ誘起力（Debye Induction Force：永久双極子 — 誘起双極子）</strong>
   片方の分子の永久双極子 $p_1$ が作る電場によって、もう片方の分子（分極率 $\alpha_2$）に双極子が誘起されることで生じる引力：
   $$U_{\text{Debye}}(r) = -\frac{p_1^2 \alpha_2 + p_2^2 \alpha_1}{(4\pi\varepsilon_0)^2 r^6} \implies C_{\text{Debye}} = \frac{p_1^2 \alpha_2 + p_2^2 \alpha_1}{(4\pi\varepsilon_0)^2}$$
3. <strong>ロンドン分散力（London Dispersion Force：瞬時量子双極子 — 誘起双極子）</strong>
   ヤモリの剛毛はケラチンを基礎とするが、最外表面を一様な非極性βケラチンとみなすことはできない。表面分析ではスパチュラ上の秩序化したナノメートル厚の脂質膜が報告されており、分子レベルの表面化学は現在も研究されている（Rasmussen et al., 2022; Holler et al., 2022）。生きたヤモリの趾は高い疎水性を示す一方、強い疎水性・親水性の分極可能な表面に同程度に接着した（Autumn et al., 2002）。仮に非極性分子対を考えると、永久双極子に由来するKeesom項とDebye項は消えるが、London分散項は残り得る。この分子対のモデルだけから、ヤモリの接着がLondon相互作用だけで生じるとは結論できない。
### 4.2 ロンドン分散力の量子力学的導出（結合調和振動子の2次摂動論）

2つの中性原子（または分子）1, 2が距離 $r$ だけ離れて置かれているとする。ドルーデ（Drude）モデルに従い、各分子の電子雲（電荷 $-e$、有効質量 $m_e$）が原子核の周りで角振動数 $\omega_1, \omega_2$ の3次元等方調和振動子として束縛されているとモデル化しよう。静電場 $\mathbf{E}$ 中での分子の電子分極率 $\alpha_i$（SI単位系で誘起双極子 $\mathbf{p}_{\text{ind}} = \alpha_i \mathbf{E}$ と定義、または分極体積 $\alpha_i' = \alpha_i / (4\pi\varepsilon_0)$）は、フックの法則 $m_e \omega_i^2 \mathbf{u}_i = e\mathbf{E}$ より $\alpha_i = \frac{e^2}{m_e \omega_i^2}$ と表される。

相互作用がないときの非摂動ハミルトニアン $\hat{H}_0$ は次の通りである：

$$\hat{H}_0 = \sum_{i=1,2} \left( \frac{\hat{\mathbf{p}}_i^2}{2m_e} + \frac{1}{2} m_e \omega_i^2 \hat{\mathbf{u}}_i^2 \right)$$

基底状態 $|0, 0\rangle$ において、電子変位の期待値はゼロであり、したがって時間平均された永久双極子モーメントは完全にゼロである：

$$\langle 0 | e\hat{\mathbf{u}}_i | 0 \rangle = \mathbf{0}$$

しかし、<strong>ハイゼンベルクの不確定性原理（$\Delta x \Delta p_x \ge \hbar/2$）</strong>により、電子は基底状態であっても決して静止することはできず、零点エネルギー $E_0 = \frac{3}{2}\hbar\omega_i$ を持って絶えず量子的にゆらいでいる（<strong>量子零点振動</strong>）。そのため、双極子モーメントの2乗平均（分散）はゼロにならない：

$$\langle 0 | (e\hat{\mathbf{u}}_i)^2 | 0 \rangle = \frac{3 e^2 \hbar}{2 m_e \omega_i} \neq 0$$

ある瞬間に分子1の電子雲がゆらいで<strong>瞬時双極子（Instantaneous dipole）</strong> $\mathbf{p}_1 = e\mathbf{u}_1$ が生じると、距離 $r$（$z$ 軸方向とする）離れた分子2の位置に双極子電場 $\mathbf{E}_{1\to 2} \propto 1/r^3$ を作り、分子2の電子雲を同期して偏らせる（<strong>誘起双極子：Induced dipole</strong> $\mathbf{p}_2 = e\mathbf{u}_2$）。2つの瞬時双極子間の静電相互作用ハミルトニアン $\hat{V}_{\text{dd}}$ は次式で与えられる：

$$\hat{V}_{\text{dd}} = \frac{e^2}{4\pi\varepsilon_0 r^3} \left( \hat{x}_1 \hat{x}_2 + \hat{y}_1 \hat{y}_2 - 2\hat{z}_1 \hat{z}_2 \right)$$

1次摂動エネルギーは対称性からゼロとなる：

$$\Delta E^{(1)} = \langle 0, 0 | \hat{V}_{\text{dd}} | 0, 0 \rangle = 0$$

続いて<strong>2次摂動エネルギー $\Delta E^{(2)}$</strong> を計算する。基底状態から両方の分子が第1励起状態 $|1_x, 1_x\rangle, |1_y, 1_y\rangle, |1_z, 1_z\rangle$ へと仮想励起される遷移行列要素 $\langle 1 | \hat{x}_i | 0 \rangle = \sqrt{\frac{\hbar}{2 m_e \omega_i}}$ を代入し、方向因子の2乗和 $1^2 + 1^2 + (-2)^2 = 6$ を用いると、エネルギー変化は必ず<strong>負（引力）</strong>となる：

$$\Delta E^{(2)} = -\sum_{(n_1, n_2) \neq (0,0)} \frac{|\langle n_1, n_2 | \hat{V}_{\text{dd}} | 0, 0 \rangle|^2}{E_{n_1, n_2}^{(0)} - E_{0,0}^{(0)}} = -\frac{6 e^4}{(4\pi\varepsilon_0)^2 r^6} \frac{\hbar}{2 m_e \omega_1} \frac{\hbar}{2 m_e \omega_2} \frac{1}{\hbar(\omega_1 + \omega_2)}$$

ここに $\frac{e^2}{m_e \omega_i^2} = \alpha_i$（ガウス単位・分極体積表記では $4\pi\varepsilon_0 \alpha_i' = \frac{e^2}{m_e \omega_i^2}$）を代入すると、<strong>フリッツ・ロンドンの分散力公式（1930）</strong>が導かれる：

$$U_{\text{London}}(r) = -\frac{3}{2} \frac{\hbar \omega_1 \omega_2}{\omega_1 + \omega_2} \frac{\alpha_1 \alpha_2}{(4\pi\varepsilon_0)^2 r^6}$$

特に両物質の特性励起エネルギー（第1イオン化エネルギー $I \approx \hbar\omega_0 \sim 10\,\text{eV}$）がほぼ等しい（$\omega_1 \approx \omega_2 = \omega_0$）とき、この式は極めて美しい形に簡約される：

$$U_{\text{London}}(r) = -\frac{3}{4} \frac{\hbar \omega_0 \alpha_1 \alpha_2}{(4\pi\varepsilon_0)^2 r^6} \implies C_{\text{London}} = \frac{3}{4} \frac{\hbar \omega_0 \alpha_1 \alpha_2}{(4\pi\varepsilon_0)^2}$$

この理想化モデルから、ロンドン分散項はプランク定数 $\hbar$ に比例する量子効果であり、単純な $1/T$ 依存性を持たないことが分かる。ただし、これは工学的な接着材が極低温でも性能を維持することを意味しない。実際の接着は材料全体と接触状態を試験して確かめる必要がある。等方的なロンドンモデルでは、分極可能な原子・分子間の分散寄与は引力となるが、そのことだけで巨視的な表面間接着の大きさや、ヤモリが任意の壁面を登れることまでは示されない。

### 4.3 ハマカー（Hamaker 1937）の体積積分とマクロ物体の凝着力公式

分子1対のポテンシャル $U(r) = -C/r^6$ は距離の6乗で急激に減衰するが、マクロな物体（スパチュラ先端とガラス基板）には単位体積あたり $\rho_1, \rho_2 \approx 3 \times 10^{28}\,\text{個/m}^3$ という膨大な数の分子が詰まっている。1937年、オランダの物理学者ヒューゴ・ハマカー（Hugo C. Hamaker）は、半無限の平坦な基板（分子数密度 $\rho_2$）から最短隙間（ギャップ） $D_0$ の位置にある<strong>曲率半径 $R$ の球体（分子数密度 $\rho_1$、$R \gg D_0$）</strong>に働く全ファンデルワールス引力を体積積分によって求めた。

1. <strong>1個の分子と半無限平面基板の相互作用</strong>：
   平面基板の表面から垂直距離 $z$ にある1個の分子と、基板内のすべての分子との間の $-C/r^6$ ポテンシャルを円筒座標 $(\rho_{\text{cyl}}, \phi, z')$ で積分すると、距離の6乗則は3次元積分（体積要素 $dV \propto r^3$）によって<strong>距離の3乗則</strong>へと長距離化する：
   $$U_{\text{mol-plane}}(z) = -\int_z^\infty dz' \int_0^\infty \frac{C \rho_2}{\left(\rho_{\text{cyl}}^2 + z'^2\right)^3} 2\pi\rho_{\text{cyl}}\,d\rho_{\text{cyl}} = -\frac{\pi C \rho_2}{6 z^3}$$

2. <strong>半径 $R$ の球体（スパチュラ先端モデル）と平面基板の相互作用（デルヤギン近似：Derjaguin Approximation）</strong>：
   次に、最短距離 $D_0$ にある半径 $R$ の球体を、基板に平行な薄い円盤スライス（高さ $z = D_0 + h$、微小体積 $dV(h) \approx 2\pi R h\,dh$、よってその上に積み重なる柱要素の積分）に分割して積分すると、ポテンシャルはついに<strong>隙間 $D_0$ の1乗に反比例</strong>する形になる：
   $$U_{\text{sphere-plane}}(D_0) = -\frac{\pi^2 C \rho_1 \rho_2 R}{6 D_0} = -\frac{A_H R}{6 D_0}$$
   ここで導入された比例定数 $A_H$ を<strong>ハマカー定数（Hamaker Constant）</strong>と呼ぶ：
   $$A_H \equiv \pi^2 C \rho_1 \rho_2 \approx (0.4 \sim 4.0) \times 10^{-19}\,\text{J} \quad (\text{典型値：} A_H \approx 10^{-19}\,\text{J} = 100\,\text{zJ})$$

3. <strong>スパチュラ先端に働くファンデルワールス引力 $F_{\text{vdW}}(D_0)$</strong>：
   ポテンシャル $U_{\text{sphere-plane}}(D_0)$ をギャップ $D_0$ で微分すると、半径 $R$ のスパチュラ先端と平面基板の間に働く<strong>引力の大きさ</strong>は次のようになる：
   $$|F_{\text{vdW}}(D_0)| = \left|-\frac{\partial U_{\text{sphere-plane}}(D_0)}{\partial D_0}\right| = \frac{A_H R}{6 D_0^2}$$
   また、面積 $A$ の平行平板同士に働く単位面積あたりのファンデルワールス圧力（凝着応力）は次式となる：
   $$P_{\text{vdW}}(D_0) = \frac{A_H}{6\pi D_0^3}$$
   さらに、距離 $D_0$ にある2つの平面を無限遠（$D \to \infty$）まで引き離すのに必要な単位面積あたりの仕事（熱力学的凝着仕事 $W_{\text{ad}} = 2\gamma$）は、この圧力を $D_0$ から $\infty$ まで積分することで直ちに求まる：
   $$W_{\text{ad}} = \int_{D_0}^{\infty} P_{\text{vdW}}(D)\,dD = \int_{D_0}^{\infty} \frac{A_H}{6\pi D^3}\,dD = \frac{A_H}{12\pi D_0^2}$$
   ここに $A_H = 1.0 \times 10^{-19}\,\text{J}$、$D_0 = 0.35\,\text{nm}$ を代入すると、$W_{\text{ad}} \approx 21.6\,\text{mJ/m}^2$（表面エネルギー $\gamma = W_{\text{ad}}/2 \approx 10.8\,\text{mJ/m}^2$）、また理論的な最大引張凝着応力（理論凝着強度 $\sigma_{\text{th}}$）はレナード＝ジョーンズ（Lennard-Jones 6-12）ポテンシャル $w(D) = -\frac{A_H}{12\pi D_0^2}\left[\left(\frac{D_0}{D}\right)^2 - \frac{1}{4}\left(\frac{D_0}{D}\right)^8\right]$ の変曲点 $D_{\text{inst}}=3^{1/6}D_0\approx1.201D_0$ において、
   $$\sigma_{\text{th}}\approx\frac{4}{3\sqrt{3}}\frac{W_{\text{ad}}}{D_0}\approx0.770\frac{W_{\text{ad}}}{D_0}\approx47.5\,\text{MPa} \quad (\text{約 } 470\,\text{気圧})$$
   という途方もない局所引張強度に達することが分かる。

<strong>【数値検証：ヤモリのスパチュラ1個の引力を計算する】</strong>
この公式にヤモリのスパチュラの実測パラメータを代入してみよう。
- ハマカー定数：$A_H \approx 1.0 \times 10^{-19}\,\text{J}$（ケラチンとガラス／ケイ素酸化物の間）
- スパチュラ先端の有効曲率半径：$R \approx 100\,\text{nm} = 1.0 \times 10^{-7}\,\text{m}$
- 原子間接触距離（反発ボルン壁までの平衡距離）：$D_0 \approx 0.35\,\text{nm} = 3.5 \times 10^{-10}\,\text{m}$

$$F_{\text{vdW, 1 spatula}} = \frac{(1.0 \times 10^{-19}\,\text{J}) \times (1.0 \times 10^{-7}\,\text{m})}{6 \times (3.5 \times 10^{-10}\,\text{m})^2} = \frac{1.0 \times 10^{-26}}{7.35 \times 10^{-19}} \approx 1.36 \times 10^{-8}\,\text{N} = 13.6\,\text{nN}$$

HuberらはAFMで単一スパチュラの接着力を約 $10\,\text{nN}$ と報告した（2005年、*Biology Letters*）。ここでの $13.6\,\text{nN}$ は、仮定したHamaker定数・先端半径・間隔を球‐平面モデルに入れた概算であり、測定値との一致は桁の整合性を示すにとどまる。実際の接触形状や環境条件をこの計算が再現したわけではない。スパチュラ全数が同時に荷重を支えると仮定した単純な総和も、実際の足の支持力の予測にはならない。

### 4.4 カシミール＝リフシッツ理論（1956）とPTFE上の接着

ハマカーの積分は分子間の二体相互作用を単純に足し合わせる近似であり、固体や液体の凝縮系で起きる多体電磁効果を完全には扱わない。1956年、エフゲニー・リフシッツ（Evgeny Lifshitz）は、媒質3を介して向かい合う媒質1（ケラチン）と媒質2（基板）の相互作用を、松原振動数（虚数周波数 $\xi_n=\frac{2\pi n k_B T}{\hbar}$）に沿った周波数依存誘電関数 $\varepsilon_i(i\xi)$ で表した。Israelachviliは静的誘電率 $\varepsilon_i$ と可視光屈折率 $n_i$ を使う実用的な光学近似を示している：

$$A_{132} \approx \frac{3}{4} k_B T \left(\frac{\varepsilon_1 - \varepsilon_3}{\varepsilon_1 + \varepsilon_3}\right)\left(\frac{\varepsilon_2 - \varepsilon_3}{\varepsilon_2 + \varepsilon_3}\right) + \frac{3\hbar \omega_e}{8\sqrt{2}} \frac{(n_1^2 - n_3^2)(n_2^2 - n_3^2)}{\sqrt{n_1^2 + n_3^2}\sqrt{n_2^2 + n_3^2}\left(\sqrt{n_1^2 + n_3^2} + \sqrt{n_2^2 + n_3^2}\right)}$$

第1項はゼロ周波数の静電・極性成分（Keesom、Debye）、第2項は主な電子吸収周波数 $\omega_e\approx3\times10^{16}\,\text{rad/s}$ に基づく光学分散成分（London）を近似する。この二項近似は周波数依存性を単純化したモデルであり、材料の全誘電応答を置き換えるものではない。したがって、屈折率だけから実際の接着力を一意に予測することはできない。

この枠組みで考えられる現象と、実験で確認された範囲を分けて見る必要がある：
1. <strong>疎水性のGaAsでなぜ接着が生じるのか？</strong>
   GaAsは水をはじくが、屈折率は可視域で概ね $n_2\approx3.3\text{〜}3.8$ と高い。この光学近似では大きな屈折率差がLondon分散成分に寄与し得る。ただし、これはモデル上の説明である。Autumnら（2002）が比較したのはGaAsとSiであり、両基板の趾せん断応力に有意差はなかった；この実験はGaAsとガラスを直接比較したものではない（[一次研究](https://pmc.ncbi.nlm.nih.gov/articles/PMC129431/)）。
2. <strong>乾燥PTFEで接着が弱いのはなぜか？</strong>
   乾燥PTFE上で接着が弱いことは報告されている。低い屈折率・分極応答は一つの寄与候補だが、原因をそれだけに決めることはできない。Starkら（2013）は、Tokay geckoの全個体試験で乾燥PTFE上のせん断接着が弱く、水中のPTFEではより強くなる結果を報告した（[一次研究](https://pmc.ncbi.nlm.nih.gov/articles/PMC3631644/); [2015年の研究](https://doi.org/10.1098/rsif.2015.0464)）。
3. <strong>水中で接着はどう変わるのか？</strong>
   空気から水へ媒質3が変わると、誘電応答と界面エネルギーも変わる。Starkら（2013）は、親水性表面では水中のせん断接着が乾燥時より低下し、中間的または疎水性の試験面では差が見られず、PTFEでは水中の接着が乾燥時より強いという結果を報告した。2014年の研究は、超疎水性の趾パッド周囲にできる空気層（plastron）が水を界面から押しのける仕組みを検討している（[一次研究](https://pubmed.ncbi.nlm.nih.gov/24944119/)）。これらの結果は水中での接着が表面と条件に依存することを示し、すべての疎水性面で同じ機構や強さが得られるとは限らない。

光学屈折率は分散相互作用を考える粗い指標である。媒質3を含む全材料の周波数依存誘電応答を扱わずに、Hamaker定数や接着力を表面間で一意に順位づけることはできない。Autumnら（2002）はGaAs上で $0.213\pm0.007\,\text{N/mm}^2$、Si上で $0.218\pm0.008\,\text{N/mm}^2$ の趾せん断応力を測定し、有意差を認めなかった（$P>0.5$；[一次研究](https://pmc.ncbi.nlm.nih.gov/articles/PMC129431/)）。2013年の全個体実験ではPTFEの乾湿で異なる結果が得られている。これらの観測だけで、各表面の正確なHamaker定数や滑りの唯一の原因が決まるわけではない。

## 5. 接触分割で接着が強まることがある理由：JKR接触力学と接触分割の原理

ここでは、接触を細分化すると接着が強まる場合がある理由を、接触力学から見ていく。
「ヤモリの足裏の総面積 $A_0$ が同じであるならば、なぜ1枚の滑らかな柔らかいパッドにするのではなく、わざわざ<strong>約10億〜20億個ものナノサイズのスパチュラに細かく分割（細分化）</strong>しているのか？」

壁面の微細な凹凸に追従できることは、接触を細分化する幾何学的な利点の一つである。もう一つは、Arzt、Gorb、Spolenak（2003）の理想化モデルが示す力学的な効果だ。総投影面積を保ち、各接触の表面条件と接触力学の領域が同じで、すべての接触が荷重を分担すると仮定すると、面積を $N$ 個の類似した接触に分けた際の総引き剥がし力は $\sqrt{N}$ に比例して増える。ただし、これはモデルの結論であり、現実の接触点すべてが同時に荷重を支えることや、異なる接触領域をまたいでも同じ倍率が得られることを意味しない。

### 5.1 JKR理論による接触半径と引き剥がし力の導出（Johnson, Kendall, Roberts, 1971）

古典的なヘルツの接触力学（Hertzian contact mechanics, 1882）では表面間の分子間引力（凝着エネルギー）を無視するため、半径 $R$ の弾性球を平面に押し付けたときの接触円の半径 $a_{\text{Hertz}}$ は $a_{\text{Hertz}}^3 = \frac{3 R P}{4 E^*}$ となり、引張荷重（$P < 0$）を支えることはできない。

1971年、ケンブリッジ大学のケネス・ジョンソン（Kenneth L. Johnson）、ケヴィン・ケンドール（Kevin Kendall）、アラン・ロバーツ（Alan D. Roberts）の3名は、弾性変形エネルギーと表面凝着エネルギー（グリフィスの破壊力学）を融合させた<strong>JKR接触力学理論</strong>（*Proc. R. Soc. Lond. A* 324:301–313, 1971）を打ち立てた。

半径 $R$ の弾性球が平面基板と接触し、半径 $a$ の円形接触面を形成しているとする。複合ヤング率を $E^* = \left(\frac{1-\nu_1^2}{E_1} + \frac{1-\nu_2^2}{E_2}\right)^{-1}$ とし、単位面積あたりの熱力学的凝着仕事（Dupré work of adhesion、接触面を剥がして2つの自由表面を作るのに必要なエネルギー）を $W_{\text{ad}} = \gamma_1 + \gamma_2 - \gamma_{12}$（ファンデルワールス接触では $W_{\text{ad}} \approx \frac{A_H}{12\pi D_0^2} \approx 30\text{〜}60\,\text{mJ/m}^2$）とする。

系の全エネルギー $U_{\text{total}}(a)$ は、弾性ひずみエネルギー $U_E$、外力 $P$ のポテンシャルエネルギー $U_M$、そして接触によって得をする表面エネルギー $U_S = -\pi a^2 W_{\text{ad}}$ の和で表される。全エネルギーを接触半径 $a$ で極小化（$\frac{\partial U_{\text{total}}}{\partial a} = 0$）すると、外力 $P$ と接触半径 $a$ の間に成り立つ<strong>JKR基本方程式</strong>が得られる：

$$a^3 = \frac{3 R}{4 E^*} \left( P + 3\pi W_{\text{ad}} R + \sqrt{6\pi W_{\text{ad}} R P + (3\pi W_{\text{ad}} R)^2} \right)$$

外力がない場合（$P=0$）でも、凝着によって接触半径は有限となる：

$$a_0 = \left(\frac{9\pi W_{\text{ad}} R^2}{2E^*}\right)^{1/3}$$

ここで、球を基板から引き剥がすために逆向きの引張荷重（$P < 0$）を加えていく状況を考えよう。引張力を大きくしていくと、上式のルートの中身 $6\pi W_{\text{ad}} R P + (3\pi W_{\text{ad}} R)^2$ がゼロに達した瞬間に実数解が消滅し（$\frac{\partial P}{\partial a} = 0$ の力学的不安定点）、接触面が一気に破断して球が剥がれる（Pull-off）。
ルートの中身がゼロになる条件：

$$6\pi W_{\text{ad}} R P_{\text{crit}} + (3\pi W_{\text{ad}} R)^2 = 0 \implies P_{\text{crit}} = -\frac{3}{2}\pi W_{\text{ad}} R$$

すなわち、半径 $R$ の単一の球状接触を引き剥がすのに必要な<strong>JKR最大引き剥がし力（Pull-off force） $F_{\text{JKR}}^{(1)}$</strong> は次式で与えられる：

$$F_{\text{JKR}}^{(1)} = \frac{3}{2}\pi W_{\text{ad}} R$$

（※なお、より硬く曲率半径が小さい極限を扱うDMT理論［Derjaguin-Muller-Toporov, 1975］では係数がわずかに変わり $F_{\text{DMT}}^{(1)} = 2\pi W_{\text{ad}} R$ となるが、JKR理論でもDMT理論でも、<strong>引き剥がし力は接触面積 $\pi R^2$ ではなく、曲率半径 $R$ の1乗（長さスケール）に比例する</strong>という本質は全く同じである！）

なお、JKRとDMTは接触力学の両極限であり、中間のMaugis–Dugdale領域では係数が遷移パラメータに依存する（Maugis, 1992）。したがって、接触が同じモデル領域に留まる範囲でのみ、同じ係数とスケーリングを用いる。

### 5.2 アルツト・ゴルブ・スポレナクの「$\sqrt{N}$ 倍スケーリング則」の証明

この $F_{\text{JKR}}^{(1)} \propto R$（面積 $R^2$ ではなく半径 $R$ に比例する！）という非直感的な性質こそが、接触分割の魔法を生み出す源泉である。
いま、見かけの半径が $R_0$（見かけの総面積 $A_0 = \pi R_0^2$）の1つの大きなパッドがあるとする。これを分割せずに1個の球状パッドとして壁に貼り付けた場合、引き剥がし力は次の通りである：

$$F_{\text{JKR}}^{(1)} = \frac{3}{2}\pi W_{\text{ad}} R_0$$

次に、この同じ見かけ面積 $A_0 = \pi R_0^2$ を、<strong>$N$ 個の小さな自己相似な球状サブコンタクト（それぞれ曲率半径 $r_N$）</strong>に均等に分割してみよう。総投影面積が保存されるとすると（充填率を定数として）：

$$N \cdot \pi r_N^2 = \pi R_0^2 \implies r_N = \frac{R_0}{\sqrt{N}}$$

分割された小さなサブコンタクト1個あたりのJKR引き剥がし力 $f_i$ は、半径が $r_N = R_0 / \sqrt{N}$ になったので、

$$f_i = \frac{3}{2}\pi W_{\text{ad}} r_N = \frac{3}{2}\pi W_{\text{ad}} \left(\frac{R_0}{\sqrt{N}}\right) = \frac{1}{\sqrt{N}} F_{\text{JKR}}^{(1)}$$

となる。ところが、そのようなサブコンタクトが足裏全体に <strong>$N$ 個</strong> 並列に存在している！ すべてのサブコンタクトが均等に荷重を分担するとき、足裏全体の<strong>総引き剥がし力 $F_{\text{total}}(N)$</strong> は $f_i$ の $N$ 倍となる：

$$F_{\text{total}}(N) = N \cdot f_i = N \cdot \frac{3}{2}\pi W_{\text{ad}} \left(\frac{R_0}{\sqrt{N}}\right) = \sqrt{N} \left(\frac{3}{2}\pi W_{\text{ad}} R_0\right) = \sqrt{N} \, F_{\text{JKR}}^{(1)}$$

$$\boxed{F_{\text{total}}(N) = \sqrt{N} \, F_{\text{JKR}}^{(1)}}$$

この数式が示す衝撃的な結論を味わってほしい。
- 接触面を $N = 100$ 個に分割すれば、同じ面積・同じ素材でありながら凝着力は $\sqrt{100} = 10$ 倍になる。
- 接触面を $N = 10,000$ 個に分割すれば、凝着力は $\sqrt{10^4} = 100$ 倍になる。
- 同じ理想化モデルで $N \approx 10^9$ 個の接触に分割した例では、単一パッドに対する総引き剥がし力は $\sqrt{10^9} \approx 31,623$ 倍と予測される。この倍率はモデル上の比較であり、実際のヤモリの足がその力を発揮するという測定結果ではない。

この理想化モデルの結果は幾何学的には次のように捉えられる。単一の円形接触の周長は $2\pi R_0$ である。接触を、半径 $R_0/\sqrt{N}$ の同じ大きさの円形接触 $N$ 個に分けると、周長の合計は $N \times 2\pi (R_0/\sqrt{N}) = \sqrt{N} \times 2\pi R_0$ となる。これは同面積の円形接触を仮定した幾何学的な説明であり、実際の剥離き裂が常に周長に比例して進むという一般則を示すものではない。GaoとYao（2004）のモデルでは、接触サイズを小さくすると形状への接着強度の感度が下がり、特定の仮定のもとで欠陥を含む形状と最適形状の予測値が近づく。ただし、これは全ての実際のスパチュラで亀裂が発生しないことや、進化がスパチュラ幅を臨界値に合わせたことを証明するものではない。臨界半径はモデルと材料パラメータに依存し、実際のスパチュラ幅と直接同一視できない。

### 5.3 接着構造の比較データに見られるアロメトリック・スケーリング

接触分割モデルは、異なる動物群の接着構造を比べる際のスケーリングを考える手掛かりの一つになる。
動物の代表的な体長を $L$ とすると、幾何学的相似性から<strong>体重（質量） $m$ は体長の3乗（$m \propto L^3$）</strong>に比例して増大する一方、<strong>足裏の面積 $A_0$ は体長の2乗（$A_0 \propto L^2 \propto m^{2/3}$）</strong>にしか比例しない。したがって、動物が大型化して体重が重くなるほど、単位足裏面積あたりに支えなければならない荷重 $m / A_0 \propto m^{1/3}$ は厳しくなっていく。

体重 $m$ を支えるために必要な凝着力 $F_{\text{total}} \propto \sqrt{N} R_0 = \sqrt{\rho_A A_0} \sqrt{A_0} = \sqrt{\rho_A} A_0 \propto m$（ここで $\rho_A = N / A_0$ は単位面積あたりの毛先の本数密度）を満たすためには、毛先の密度 $\rho_A$ と毛先の直径 $d_{\text{tip}} \propto 1/\sqrt{\rho_A}$ は体重 $m$ に対して以下の<strong>アロメトリー（相対成長）スケーリング則</strong>に従わなければならない：

$$\rho_A \propto \left(\frac{m}{A_0}\right)^2 \propto m^{2/3}, \qquad d_{\text{tip}} \propto m^{-1/3}$$

アルツト、ゴルブ、スポレナク（2003）は、ハエ、甲虫、クモ、ヤモリなど複数の動物群の毛状接着器官について、終端接触要素の面密度 $N_A$ と体重 $m$ の比較データを示した。論文の回帰は $\log N_A = 13.8 + 0.699\log m$（$m$ は kg、$N_A$ は $\text{m}^{-2}$、$R=0.919$）で、傾きは理論上の $2/3$ に近い。これは同論文が扱った比較データの傾向であり、300種以上を測定した結果でも、すべての動物に当てはまる普遍則の証明でもない。

同論文が報告した終端要素の直径範囲は $0.2\text{〜}5.0\,\mu\text{m}$ である。種ごとの体重・密度・接着方式を並べた数値表は、同論文の回帰結果だけでは裏付けられないため掲載しない。

このモデルは、体重を支える条件と接触要素の幾何が一定の仮定を満たすとき、体重の増加に伴って接触要素の面密度を高める必要が生じることを示す。比較データはこの傾向と整合するが、それだけで特定種の進化経路や、ヤモリが生物界で最も高密度の接着構造を持つことまで証明するものではない。

### 5.4 欠陥鈍感性（Flaw Insensitivity：Gao & Yao, 2004）とフラクタル粗面追従性

さらに、接触をナノメートル領域（半径 $r_N \approx 50\text{〜}100\,\text{nm}$）まで細分化することには、単純な $\sqrt{N}$ 倍スケーリング則を超えた<strong>3つの本質的な破壊力学的メリット</strong>が存在する。

1. <strong>テイバー・パラメータ（Tabor Parameter）とJKR–DMT遷移</strong>：
   接触力学において、弾性球の凝着挙動は接触領域を整理する無次元数<strong>テイバー・パラメータ $\mu_T$</strong> によって支配される：
   $$\mu_T = \left( \frac{R W_{\text{ad}}^2}{E^{*2} D_0^3} \right)^{1/3}$$
   マクロな軟質ゴム球（$\mu_T \gg 5$）はJKR極限（$F_{\text{pull}} = \frac{3}{2}\pi W_{\text{ad}} R$）に、ナノスケールの硬質チップ（$\mu_T \ll 0.1$）はDMT極限（$F_{\text{pull}} = 2\pi W_{\text{ad}} R$）に近づく。これらの極限では、全接触が同じモデル領域にとどまり、総投影面積と表面条件を保つ理想化接触分割に対して $\sqrt{N}$ 則を導ける。一方、中間のMaugis–Dugdale (1992)領域では係数が遷移パラメータに依存し、そのパラメータは接触サイズにも依存するため、領域をまたいで同じ係数や普遍的な $\sqrt{N}$ 則を仮定することはできない。

2. <strong>接触形状への感度低下と「欠陥鈍感性（Flaw Insensitivity）」（Gao & Yao, 2004）</strong>：
   マクロな接触面を引き剥がす際、界面の外周や内部の微小な未接触欠陥（クラック）の先端に激しい応力集中が生じ、理論的なファンデルワールス凝着強度 $\sigma_{\text{th}} \approx \frac{W_{\text{ad}}}{D_0} \approx 20\text{〜}100\,\text{MPa}$ より何桁も低い応力で界面き裂が伝播して破断してしまう。
   2004年、ガオ（Huajian Gao）とヤオ（Haimin Yao）は『PNAS』論文で、円柱状ファイバーの接着強度が先端形状にどれほど敏感かを解析した。以下の式は、その論文のモデルに基づく臨界半径の関係を表す：
   $$r \le r_{\text{crit}} = \frac{8}{\pi} \frac{E^* W_{\text{ad}}}{\sigma_{\text{th}}^2}$$
   ここに $\beta$-ケラチンの複合弾性率 $E^* \approx 2\,\text{GPa}$、凝着仕事 $W_{\text{ad}} \approx 30\,\text{mJ/m}^2$、理論凝着強度 $\sigma_{\text{th}} \approx 30\,\text{MPa}$ を代入すると：
   $$r_{\text{crit}} \approx \frac{8}{\pi} \frac{(2 \times 10^9\,\text{Pa}) \times (0.03\,\text{J/m}^2)}{(3 \times 10^7\,\text{Pa})^2} \approx 1.7 \times 10^{-7}\,\text{m} = 170\,\text{nm} \quad (\text{直径 } d_{\text{crit}} \approx 340\,\text{nm})$$
   このパラメータ例では半径 $r_{\text{crit}} \approx 170\,\text{nm}$、直径に換算すると $d_{\text{crit}} \approx 340\,\text{nm}$ となる。報告されるスパチュラ幅 $100\text{〜}200\,\text{nm}$ は半径とは異なる量であり、幅を臨界半径と直接比較できない。論文のモデルでは、臨界サイズ付近で理想形状と形状欠陥を含む場合の接着強度が近づき、局所形状への感度が下がる。これは実際の全てのスパチュラで亀裂が発生しないことや、進化がこの値に幅を合わせたことを示すものではない。

3. <strong>粗面への階層的追従と欠陥耐性</strong>：
   多くの自然表面は複数の長さスケールにわたる粗さを持ち、自己アフィンな表面の一部は $C(q) \propto q^{-2(1+H)}$ のようなパワースペクトルで近似されるが、指数 $H$ は材料や測定スケールに依存する（Persson, 2001, 2003）。YaoとGao（2006）の理論モデルでは、階層的な繊維構造が複数スケールの粗面に対する欠陥耐性を高めうる。ただし、この結論はモデルの仮定に基づき、繊維自体の破断も考慮すると欠陥耐性を保てるサイズには上限がある。したがって、1本のスパチュラの剥離が常に隣へ伝わらない、あるいは全体剥離を完全に防げるとは言えない。

---

## 6. 方向性凝着と足指の過伸展による制御された剥離

強い付着を実現する仕組みとは別に、ヤモリは歩行中に足指を過伸展させ、趾下パッドを基板から外す。剥離の力学を考える際は、一般的な薄膜剥離モデルと、ヤモリのセタ配列・趾で測定された方向性凝着を区別する必要がある。

<strong>ヤモリは、強い付着と歩行中の制御された剥離をどのように両立するのだろうか？</strong>

Autumn et al. (2006) の実験は、ヤモリの趾の剥離力を単純なテープ剥離モデルで説明する仮説を支持せず、せん断力に依存する摩擦凝着モデルを支持した。足指の過伸展は剥離に伴う運動として報告されているが、Kendall式からヤモリの必要剥離力や「ほぼゼロ」の力を導けることを意味しない。

```mermaid
flowchart TD
    subgraph Attach["付着：せん断依存の摩擦凝着"]
        A1["趾下パッドが基板に接触"] --> A2["セタ配列を自然な曲率方向へせん断"]
        A2 --> A3["せん断力に応じて凝着力が増加"]
    end
    subgraph Detach["剥離：観察された足指の過伸展"]
        D1["剥離時に足指を過伸展"] --> D2["平均剥離角：生体趾 25.5 ± 0.2°"]
        D2 --> D3["孤立配列 24.6 ± 0.9°；孤立セタ 30.0 ± 0.27°"]
    end
    Attach --> Detach
```

### 6.1 一般モデルとしてのKendall弾性薄膜剥離式（1975）

Kendallは1975年、剛体基板から弾性薄膜を剥がす場合を解析した。以下は一般的な薄膜の式である。Autumn et al.（2006）は巨視的なテープ剥離力則でヤモリの趾の剥離を説明する仮説を支持しなかったため、この式からヤモリの趾の剥離力や時間を推定しない。

テープが基板から微小長さ $\Delta x$ だけ新しく剥がれる過程を考えよう。
1. <strong>新しい表面を作るのに必要な表面凝着エネルギー $\Delta U_{\text{surf}}$</strong>：
   亀裂速度 $\dot{c}$ における単位面積あたりの界面破壊エネルギー $R(\dot{c})$ に剥離面積 $b\Delta x$ を掛けて、
   $$\Delta U_{\text{surf}} = b R(\dot{c}) \Delta x$$
2. <strong>新しく剥がれたテープ要素 $\Delta x$ に蓄えられる弾性引張ひずみエネルギー $\Delta U_{\text{el}}$</strong>：
   張力 $F_{\text{peel}}$ を受けるテープの引張応力は $\sigma = \frac{F_{\text{peel}}}{bd}$、ひずみは $\varepsilon = \frac{F_{\text{peel}}}{bdE}$ であるから、体積 $bd\Delta x$ に蓄えられる弾性エネルギーは、
   $$\Delta U_{\text{el}} = \frac{1}{2} (bd\Delta x) E \varepsilon^2 = \frac{F_{\text{peel}}^2}{2 b d E} \Delta x$$
3. <strong>外力 $F_{\text{peel}}$ がなす仕事 $\Delta W_{\text{ext}}$</strong>：
   テープが $\Delta x$ だけ剥がれると、幾何学的な回転によって荷重点は $\Delta x (1 - \cos\theta)$ だけ移動し、さらに新しく剥がれた部分がひずみ $\varepsilon$ だけ伸びることで $\Delta x \cdot \varepsilon = \frac{F_{\text{peel}}}{bdE}\Delta x$ だけ余分に移動する。よって外力がなす仕事は、
   $$\Delta W_{\text{ext}} = F_{\text{peel}} \Delta x (1 - \cos\theta) + \frac{F_{\text{peel}}^2}{b d E} \Delta x$$

グリフィスのエネルギー平衡条件 $\Delta W_{\text{ext}} - \Delta U_{\text{el}} = \Delta U_{\text{surf}}$ に代入して両辺を $b\Delta x$ で割ると、<strong>ケンドールの弾性テープ剥離方程式（Kendall's Peel Equation）</strong>が得られる：

$$\left(\frac{F_{\text{peel}}}{b}\right)^2 \frac{1}{2 d E} + \frac{F_{\text{peel}}}{b}(1 - \cos\theta) = R(\dot{c})$$

Kendallの原論文では $R$ は亀裂速度に依存し得る界面破壊エネルギーであり、熱力学的な表面エネルギーや付着仕事とは区別される。極限ケースは薄膜モデルに限った説明である。$\theta \to 0$ では幾何学項が消え、弾性伸びが力を決める。伸びを無視する薄膜なら $F/b \approx R(\dot{c})/(1-\cos\theta)$ となる。これらの理想化された極限は、ヤモリのセタや趾の剥離を定量的に表すものではない。

### 6.2 摩擦凝着と実測された剥離角

Autumn et al. (2006) は孤立したセタ配列と生きたヤモリの趾を測定した。セタ配列を自然な曲率方向に引くと、せん断力に応じて凝着力が増加した。平均剥離角は、生体の趾で $25.5\pm0.2^\circ$（$N=181$）、孤立セタ配列で $24.6\pm0.9^\circ$、孤立セタで $30.0\pm0.27^\circ$ だった。試験した荷重範囲で剥離角がほぼ一定だったことは摩擦凝着モデルと整合し、著者らはヤモリの趾を巨視的なテープ剥離モデルで説明する仮説を退けた。

ヤモリの歩行で足指の過伸展は剥離時の運動として観察される。ただし、これはKendallの弾性薄膜モデルと同じ説明ではない。2006年の力測定は、剥離角だけからヤモリの剥離力を計算できることを支持せず、$15\,\text{ms}$ の剥離時間や $0.1\,\text{mN}$ 未満の力を実証したものでもない。
---

## 7. 自己洗浄機能（Self-Cleaning）と宇宙工学・バイオミメティクスへの応用

### 7.1 接触による乾式自己洗浄（Hansen & Autumn, 2005）

HansenとAutumnは、半径 $2.5\,\mu\text{m}$ のシリカ・アルミナ微粒子で生体ヤモリの趾下パッドと孤立セタ配列を汚染し、清浄なガラスとの接触を繰り返してせん断力を測定した。生体の趾では、8回の模擬歩行後に汚染で失われたせん断力の平均 $35.65\%$（SD $34.09\%$）が回復し、1本の趾で体重を支えるのに十分な力となった。孤立セタ配列では、4回の模擬接触後に失われた力の平均 $51.00\%$（SD $23.64\%$）が回復した。

著者らは、球状粒子と壁、粒子とスパチュラの相互作用エネルギーを比較した。半径 $R_p=2.5\,\mu\text{m}$ の粒子と曲率半径 $R_s=0.1\,\mu\text{m}$ のスパチュラというモデルでは、球状粒子が壁から離れるよりも、複数のスパチュラから離れる方が難しくなるには26本超の同時接触が必要と推定された（Hamaker定数とすき間距離が同程度との仮定。Hamaker定数の差を最大2倍とする場合は13本）。すき間距離は未測定であり、実際には一粒子に接触するスパチュラは比較的少ないと著者らは述べる。したがって、清浄な基板との接触で粒子が壁側へ移るという説明はモデルに基づく。足の動きが毎秒30回で、半径2.5\,\mu\text{m}の粒子が最遠位のラメラ上にあるとした著者らの概算では、粒子に働く慣性力は単一スパチュラの付着力より2桁以上小さい。したがって、足の動きだけでは基本的な自己洗浄機構を説明できない。一方、過伸展などの動きが粒子を滑らせたり転がしたりして、除去を助ける可能性はある。

### 7.2 ヤモリ着想の接着技術と宇宙用グリッパー

1. <strong>人工微細柱（Geim et al., 2003）</strong>：マンチェスター大学のAndre Geimらはポリイミド製微細柱を作製し、小型Spider-Man人形をガラス面に保持する実演を報告した。

2. <strong>人間のガラス壁登攀（Hawkes et al., 2015）</strong>：Stanfordの研究者らは接着パッチに荷重分配機構を組み合わせ、70 kgの人が片手あたり $140\,\text{cm}^2$ の接着面で垂直ガラス面を登る実演を報告した（[研究論文](https://doi.org/10.1098/rsif.2014.0675)）。JPLは別の無重力飛行機試験で、浮遊目標を「ほぼゼロの力」で解放したと説明する。これは機関の表現であり、実測値が厳密にゼロだったという意味ではない（[JPLプロジェクト](https://www-robotics.jpl.nasa.gov/what-we-do/research-tasks/gecko-like-adhesives-for-orbital-debris-applications/)）。さらに別のDARPA Z-Man実演では、約99 kgの登攀者が約7.6 mのガラス壁を登降し、別の試行では約23 kgの荷重も運んだ（[DARPA報告](https://www.darpa.mil/news/2014/z-man-program-demonstration)）。

3. <strong>カーボンナノチューブ配列（Qu et al., 2008）</strong>：先端が曲がって絡み合う垂直配向CNT配列は、せん断方向に約 $100\,\text{N/cm}^2$ の付着力を示し、垂直方向の付着力は弱く、剥離しやすかった。論文の要旨は、このせん断付着力をヤモリ足の値のおよそ10倍と報告している（[研究論文](https://doi.org/10.1126/science.1159503)）。

4. <strong>NASA JPLのグリッパーとISS Astrobee</strong>：JPLは接着材を30種類超の宇宙機表面で試験し、熱真空チャンバー内で $-60\,^{\circ}\text{C}$ でも評価したと報告しているが、性能保持率は示していない（[JPLの2014年報告](https://www.jpl.nasa.gov/news/gecko-grippers-get-a-microgravity-test-flight/)）。NASAは2021年、ISS上のAstrobeeで別の試験を報告した（[NASAの報告](https://www.nasa.gov/image-article/sticking-around-astrobee-tests-gecko-inspired-adhesives-space/)）。

---

## 8. 結論：量子相互作用から足裏の力学まで

ヤモリの付着は、分子間相互作用、階層構造、接触力学、歩行時の運動が組み合わさる現象である。乾燥条件で行われた実験は、ファンデルワールス相互作用が付着に重要な寄与をすることを支持する。ただし、粗さや湿度など表面・環境の影響がすべて無視できることを示したわけではない。

1. 球‐平面のHamakerモデルに仮定値を入れると、単一スパチュラについて約 $13.6\,\text{nN}$ という概算になる。Huberらは単一スパチュラのAFM接着力を約 $10\,\text{nN}$ と報告した。これは桁の整合性であり、モデルが実際の接触形状や環境を再現したことを意味しない。
2. セタ配列の有効弾性率は測定方向によって異なる。約 $100\,\text{kPa}$ のDahlquist値は感圧接着剤に関する経験的な目安であり、ヤモリの全接触や表面への密着を保証する普遍条件ではない。
3. 等しい総面積を理想化したJKRモデルでは、接触を $N$ 個に分割すると引き離し力は $\sqrt{N}$ に比例する。この関係はモデルの条件付き結果で、実際の全スパチュラが同時に荷重を担うことや最大支持荷重を直接示すものではない。
4. 実験ではせん断力に応じた摩擦凝着と、剥離時の足指の過伸展が観察されている。接触による自己洗浄も試験条件下で確認された。一方、Kendallの薄膜剥離式は一般モデルであり、ヤモリの剥離力や剥離時間を直接与える実測則ではない。

これらの結果は、ヤモリの付着を単一の式や一つの材料特性だけで説明できないことを示している。
---

## 参考文献（References）

1. Aristotle (c. 350 BCE). *Historia Animalium* (*History of Animals*), Book IX, Part 9.
2. Dellit, W.-D. (1934). "Zur Anatomie und Physiologie der Geckozehe." *Jenaische Zeitschrift für Naturwissenschaft*, 68, 613–656.
3. Ruibal, R., & Ernst, V. (1965). "The structure of the digital setae of lizards." *Journal of Morphology*, 117(3), 271–293.
4. London, F. (1930). "Zur Theorie und Systematik der Molekularkräfte." *Zeitschrift für Physik*, 63(3–4), 245–279.
5. Hamaker, H. C. (1937). "The London–van der Waals attraction between spherical particles." *Physica*, 4(10), 1058–1072.
6. Lifshitz, E. M. (1956). "The theory of molecular attractive forces between solids." *Soviet Physics JETP*, 2(1), 73–83.
7. Dahlquist, C. A. (1966). "Tack." In *Adhesion: Fundamentals and Practice* (pp. 143–151). McLaren and Sons, London.
8. Johnson, K. L., Kendall, K., & Roberts, A. D. (1971). "Surface energy and the contact of elastic solids." *Proceedings of the Royal Society of London. A. Mathematical and Physical Sciences*, 324(1558), 301–313. [DOI: 10.1098/rspa.1971.0141](https://doi.org/10.1098/rspa.1971.0141).
9. Kendall, K. (1971). "The adhesion and surface energy of elastic solids." *Journal of Physics D: Applied Physics*, 4(8), 1186–1195. https://doi.org/10.1088/0022-3727/4/8/320.
10. Autumn, K., Liang, Y. A., Hsieh, S. T., Zesch, W., Chan, W. P., Kenny, T. W., Fearing, R., & Full, R. J. (2000). "Adhesive force of a single gecko foot-hair." *Nature*, 405(6787), 681–685.
11. Autumn, K., Sitti, M., Liang, Y. A., Peattie, A. M., Hansen, W. R., Sponberg, S., Kenny, T. W., Fearing, R., Israelachvili, J. N., & Full, R. J. (2002). "Evidence for van der Waals adhesion in gecko setae." *Proceedings of the National Academy of Sciences (PNAS)*, 99(19), 12252–12256. [DOI: 10.1073/pnas.192252799](https://doi.org/10.1073/pnas.192252799).
12. Arzt, E., Gorb, S., & Spolenak, R. (2003). "From micro to nano contacts in biological attachment devices." *Proceedings of the National Academy of Sciences (PNAS)*, 100(19), 10603–10606. [DOI: 10.1073/pnas.1534701100](https://doi.org/10.1073/pnas.1534701100).
13. Geim, A. K., Dubonos, S. V., Grigorieva, I. V., Novoselov, K. S., Zhukov, A. A., & Shapoval, S. Y. (2003). "Microfabricated adhesive mimicking gecko foot-hair." *Nature Materials*, 2(7), 461–463. https://doi.org/10.1038/nmat917.
14. Gao, H., & Yao, H. (2004). "Shape insensitive optimal adhesion of nanoscale fibrillar structures." *Proceedings of the National Academy of Sciences (PNAS)*, 101(21), 7851–7856. https://doi.org/10.1073/pnas.0400757101.
15. Hansen, W. R., & Autumn, K. (2005). "Evidence for self-cleaning in gecko setae." *Proceedings of the National Academy of Sciences (PNAS)*, 102(2), 385–389. https://doi.org/10.1073/pnas.0408304102.
16. Huber, G., Mantz, H., Spolenak, R., Mecke, K., Jacobs, K., Gorb, S. N., & Arzt, E. (2005). "Evidence for capillarity contributions to gecko adhesion from single spatula nanomechanical measurements." *Proceedings of the National Academy of Sciences (PNAS)*, 102(45), 16293–16296.
17. Autumn, K., Dittmore, A., Santos, D., Spenko, M., & Cutkosky, M. (2006). "Frictional adhesion: a new angle on gecko attachment." *Journal of Experimental Biology*, 209(18), 3569–3579. https://doi.org/10.1242/jeb.02486.
18. Qu, L., Dai, L., Stone, M., Xia, Z., & Wang, Z. L. (2008). "Carbon nanotube arrays with strong shear binding-on and easy normal lifting-off." *Science*, 322(5899), 238–242. https://doi.org/10.1126/science.1159503.
19. Hawkes, E. W., Eason, E. V., Christensen, D. L., & Cutkosky, M. R. (2015). "Human climbing with efficiently scaled gecko-inspired dry adhesives." *Journal of the Royal Society Interface*, 12(102), 20140675. https://doi.org/10.1098/rsif.2014.0675.
20. Jiang, H., Hawkes, E. W., Fuller, C., Estrada, M. A., Suresh, S. A., Abcouwer, N., Han, A. K., Wang, S., Ploch, C. J., Parness, A., & Cutkosky, M. R. (2017). "Actuation-controlled gecko adhesive grippers for robotic manipulation on orbital debris." *Science Robotics*, 2(7), eaan4545.
21. Yao, H., & Gao, H. (2006). "Mechanics of robust and releasable adhesion in biology: Bottom–up designed hierarchical structures of gecko." *Journal of the Mechanics and Physics of Solids*, 54(6), 1120–1146. https://doi.org/10.1016/j.jmps.2006.01.002.
22. Maugis, D. (1992). "Adhesion of spheres: The JKR-DMT transition using a Dugdale model." *Journal of Colloid and Interface Science*, 150(1), 243–269. https://doi.org/10.1016/0021-9797(92)90285-T.
23. Kendall, K. (1975). "Thin-film peeling—the elastic term." *Journal of Physics D: Applied Physics*, 8(13), 1449–1452. https://doi.org/10.1088/0022-3727/8/13/005.
24. Huber, G., Gorb, S. N., Spolenak, R., & Arzt, E. (2005). “Resolving the nanoscale adhesion of individual gecko spatulae by atomic force microscopy.” *Biology Letters*, 1(1), 2–4. https://doi.org/10.1098/rsbl.2004.0254.
25. Stark, A. Y., Badge, I., Wucinich, N. A., Sullivan, T. W., Niewiarowski, P. H., & Dhinojwala, A. (2013). “Surface wettability plays a significant role in gecko adhesion underwater.” *Proceedings of the National Academy of Sciences (PNAS)*, 110(16), 6340–6345. https://doi.org/10.1073/pnas.1219317110.
26. Stark, A. Y., Dryden, D. M., Olderman, J., Peterson, K. A., Niewiarowski, P. H., French, R. H., & Dhinojwala, A. (2015). “Adhesive interactions of geckos with wet and dry fluoropolymer substrates.” *Journal of the Royal Society Interface*, 12(108), 20150464. https://doi.org/10.1098/rsif.2015.0464.
27. Russell, A. P., Delannoy, S. M., & Garner, A. M. (2026). “Integrative architecture and structural boundaries of the subdigital adhesive toe pads of Gekko gecko (Linnaeus, 1758) and guidelines for toe pad demarcation in other geckos.” *Journal of Anatomy*. First published online September 27, 2026. https://doi.org/10.1111/joa.70251.
28. Derjaguin, B. V., Muller, V. M., & Toporov, Y. P. (1975). "Effect of contact deformations on the adhesion of particles." *Journal of Colloid and Interface Science*, 53(2), 314–326. [DOI: 10.1016/0021-9797(75)90018-1](https://doi.org/10.1016/0021-9797(75)90018-1).
29. Tabor, D. (1977). “Surface forces and surface interactions.” *Journal of Colloid and Interface Science*, 58(1), 2–13. https://doi.org/10.1016/0021-9797(77)90366-6.
30. Rasmussen, M. H., Holler, K. R., Baio, J. E., Jaye, C., Fischer, D. A., Gorb, S. N., & Weidner, T. (2022). "Evidence that gecko setae are coated with an ordered nanometre-thin lipid film." *Biology Letters*, 18(7), 20220093. https://doi.org/10.1098/rsbl.2022.0093.
31. Holler, K. R., Rasmussen, M. A., Baio, J. E., Jaye, C., Fischer, D. A., Gorb, S. N., & Weidner, T. (2022). "Structure of keratins in adhesive gecko setae determined by near-edge X-ray absorption fine structure spectromicroscopy." *The Journal of Physical Chemistry Letters*, 13(9), 2193–2196. https://doi.org/10.1021/acs.jpclett.2c00004.
