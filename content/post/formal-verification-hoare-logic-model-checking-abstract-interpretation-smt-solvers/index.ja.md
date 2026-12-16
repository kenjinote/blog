---
title: "実行前にプログラムの指定した性質を検証できるのか：形式検証とモデル検査"
description: "ダイクストラの格言とライスの定理を踏まえ、フロイド＝ホーア論理、Z3 SMTソルバー、時相論理とモデル検査（TLA+）、アリアン5事故と抽象解釈（ガロア接続）、定理証明支援系（Coq/Lean 4）を紹介し、明示したモデルと仮定のもとで指定した性質をどう証明するかを解説する。"
slug: "formal-verification-hoare-logic-model-checking-abstract-interpretation-smt-solvers"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "コンピュータ科学"
tags:
  - "Formal Verification"
  - "Software Engineering"
  - "Programming Languages"
  - "Logic"
  - "Computer Science"
math: true
draft: false
---

## 1. テストの限界と計算不可能性の壁：100万回のテストだけでは正しさを証明できない

### 1.1 ダイクストラの不滅の格言と入力空間の天文学的爆発

1970年の著作『Notes on Structured Programming』で、構造化プログラミングの提唱者でありチューリング賞受賞者である<strong>エドガー・ダイクストラ（Edsger W. Dijkstra）</strong>は、ソフトウェア工学の歴史上最も有名な格言を記した。[原典 EWD 268](https://www.cs.utexas.edu/~EWD/transcriptions/EWD02xx/EWD268.html)

> <strong>"Program testing can be used to show the presence of bugs, but never to show their absence!"</strong>
> （プログラムのテストはバグの<strong>存在</strong>を示すためには使えるが、バグの<strong>不在</strong>を示すためには決して使えない！）

現代のソフトウェア開発では、単体テスト、結合テスト、ファジング、プロパティベーステストなどが日常的に使われる。有限回のテストに合格したという事実だけでは、一般にプログラム全体の正しさを証明できない。対象の入力領域が有限で、全入力を網羅できる場合などは例外だが、実用的なプログラムでは入力や状態の組合せが膨大になり、網羅は現実的でないことが多い。

極めて単純な例を考えよう。64ビット符号付き整数（`int64_t`）を2つ受け取り、何らかの算術演算を行って結果を返す純粋関数 `f(x, y)` があるとする。この関数への可能な入力の組 $(x, y)$ の総数は次の通りである。

$$N_{\text{inputs}} = 2^{64} \times 2^{64} = 2^{128} \approx 3.4028 \times 10^{38}$$

仮に、毎秒10億件（$10^9$件）のテストを休みなく実行し続けるとしよう。すべての入力パターンを網羅するのに要する時間 $T$ は、

$$T = \frac{3.4028 \times 10^{38}}{10^9 \times 3.1536 \times 10^7 \text{ 秒/年}} \approx 1.079 \times 10^{22} \text{ 年}$$

これは宇宙誕生からの経過時間（約 $1.38 \times 10^{10}$ 年）の<strong>約7800億倍</strong>に相当する。これは入力をすべて試す方法が難しいことを示す例である。内部状態、ヒープ、ネットワークの順序、並行実行まで考えると、実行経路は有限に収まらない場合もある。

実例の一つが、Googleの<strong>ジョシュア・ブロック（Joshua Bloch）</strong>が2006年に報告した<strong>二分探索の整数オーバーフローバグ</strong>である。ジョン・ベントリー（Jon Bentley）の『Programming Pearls』で説明された実装と、Bloch自身がJDK向けに書いた二分探索には、どちらも同じ問題があった。Blochの報告によれば、JDK版の不具合は実際のプログラムで障害が起きて報告されるまで約9年間見つからなかった。[Blochの報告](https://research.google/blog/extra-extra-read-all-about-it-nearly-all-binary-searches-and-mergesorts-are-broken/)

```java
// Java標準ライブラリで2006年に報告された二分探索の実装例
public static int binarySearch(int[] a, int key) {
    int low = 0;
    int high = a.length - 1;
    while (low <= high) {
        int mid = (low + high) / 2; // ★ ここに致命的なバグ！
        int midVal = a[mid];
        if (midVal < key)
            low = mid + 1;
        else if (midVal > key)
            high = mid - 1;
        else
            return mid; // key found
    }
    return -(low + 1);  // key not found
}
```

配列が十分大きくなり、`low + high` が32ビット符号付き整数の最大値 $2^{31} - 1 = 2,147,483,647$ を超えると、加算が<strong>負の数へ算術オーバーフロー</strong>し、`mid` が負になって `ArrayIndexOutOfBoundsException` が起きる。これは、該当する大きさと探索区間をテストしない限り、この境界条件を見つけられない例である。

### 1.2 チューリングの停止問題（1936）とライスの定理（1953）

「テストで全パターンを試せないなら、プログラムのソースコード（構文）を解析して、バグがあるかどうかを自動判定するプログラム（静的解析器）を作ればいいのではないか？」

この自然な発想の前に立ちはだかるのが、計算機科学の根幹をなす2つの不可能性定理――アラン・チューリングの<strong>停止問題（Halting Problem, 1936）</strong>と、それを一般化したヘンリー・ゴードン・ライスの<strong>ライスの定理（Rice's Theorem, 1953）</strong>である。

Riceの定理が扱うのは、プログラムの構文や実行経路ではなく、計算される部分関数だけで決まる<strong>外延的（extensional）な性質</strong>である。性質 $\mathcal{S}$ が非自明とは、満たす部分計算可能関数と満たさない部分計算可能関数の両方があることをいう。たとえば「定義域が全入力である（全域関数である）」や「常に0を返す関数と同じ部分関数を計算する」はそのような性質である。

$$\text{定理（Rice, 1953）: 部分計算可能関数の任意の非自明な外延的性質 } \mathcal{S} \text{ は決定不能である。}$$

([Stanford Encyclopedia of Philosophy: Recursive Functions, §3.2](https://plato.stanford.edu/archives/sum2025/entries/recursive-functions/index.html#Undecidability))

ゼロ除算などの実行時イベントは、入出力部分関数だけでは区別できない実装もあるため、Riceの定理の例として直接挙げるのは適切でない。以下は同定理の適用ではなく、実行意味論でゼロ除算を観測できるモデルにおける停止問題からの個別の帰着である。任意の $P,x$ について「$P(x)$ が実行中にゼロ除算するか」を必ず停止して判定するアルゴリズム $\text{CheckZeroDiv}(P,x)$ があると仮定する。任意のチューリング機械 $M$ と入力 $w$ から、$M$ をネイティブ実行せずデータとして安全に1ステップずつ模擬し、停止状態に達したときだけゼロ除算するプログラムを作る。

```python
# Python風の擬似コード（補助関数の定義は省略）。
# M と w は構成時に固定し、dummy_input は任意入力とする。
def P_M_w(dummy_input):
    config = initial_configuration(M, w)
    while not halted(config):
        config = one_tm_step(config)  # Mをデータとして1遷移ずつ安全に模擬
    return 1 / 0  # Mが停止した場合だけ到達する
```

シミュレータはTM遷移をデータ上で処理し、ゼロ除算を起こさないとする。このときゼロ除算は最後の命令だけなので、$\text{CheckZeroDiv}(P_{M,w},dummy\_input)$ の答えから $M(w)$ の停止を判定できてしまい、矛盾する。これは対角線論法ではなく、停止問題からの多対一帰着である。

Riceの定理は、部分計算可能関数の個々の非自明な外延的性質を必ず停止して判定する手続きが存在しないことを示す。上の帰着は、記載した実行意味論でのゼロ除算イベントも個別に決定不能であることを示した。したがって、任意のチューリング完全なプログラムについて、この種の性質や実行イベントすべてを常に停止して正確に判定する全自動検証器は存在しない。ここで<strong>健全性（Soundness）</strong>とは、`SAFE`の結果がモデルと仮定の範囲で正しく、反例として報告した実行がモデル上で許されていることを指す。<strong>完全性（Completeness）</strong>とは、すべての入力について`SAFE`か有効な反例のいずれかを確定的に返し、`unknown`やタイムアウトで未解決にしないことを指す。実用ツールは、対応するプログラムや性質を限定するか、一部のケースを未解決として返すことでこの限界を扱う。

### 1.3 判定不能性のもとで形式検証ができること

判定不能性があるのに、形式検証で何ができるのだろうか。形式検証は、任意のプログラムに対する全性質の判定を可能にするものではない。対象プログラムのモデルと性質を明示し、その範囲で証明を構成する。手法によっては人が不変条件や補題を与えたり、解析器が警告・未知・タイムアウトを返したりする。検証結果が安全性を示す場合も、その結論は形式化した性質とモデル、前提に限られる。

```mermaid
flowchart TD
    A["任意のプログラムの一般的な到達可能性・安全性判定（停止問題への帰着で判定不能な例がある）"] --> B["形式検証のアプローチ選択"]
    B --> C["第1の柱: 演繹的検証 (Floyd-Hoare論理 / SMT)"]
    B --> D["第2の柱: モデル検査 (TLA+ / 時相論理)"]
    B --> E["第3の柱: 抽象解釈 (Galois接続 / Astrée)"]
    B --> F["対話的定理証明 (Coq / Lean 4 / Isabelle)"]
    C --> C1["ループ不変条件 I を与え、Z3が対応する理論の範囲でVCの証明を試みる"]
    D --> D1["対象を有限状態モデル M に抽象化し、状態空間 S を網羅的・記号的に全探索"]
    E --> E1["抽象状態 a# を求め、R_exact ⊆ γ(a#) と γ(a#) ∩ Bad = ∅ を証明"]
    F --> F1["システムに応じて、信頼されたカーネルまたは推論規則が形式的な証明を検査"]
```

特に自動静的検証（抽象解釈や型システム、SMTベースの検証）が採用するのが<strong>「健全な過大近似（Sound Over-Approximation）」</strong>という概念である。

プログラム $P$ のモデル内で到達し得る状態の集合を $\mathcal{R}_{\text{exact}}$、クラッシュやオーバーフローなどモデル化した危険状態の集合を $\mathcal{B}$ とする。調べたい性質の一つは $\mathcal{R}_{\text{exact}} \cap \mathcal{B} = \emptyset$ である。任意のチューリング完全なプログラムに対する一般の到達可能性・安全性判定には、停止問題への帰着により判定不能となる例がある。実用の解析器は対象の意味論や性質を限定し、対応する解析では健全な過大近似 $\mathcal{R}_{\text{approx}}$ を求めて、危険状態が含まれないことを示す。解析が停止して結果を返すか、どの程度精密かは手法と対象モデルに依存する。

$$\mathcal{R}_{\text{exact}} \subseteq \mathcal{R}_{\text{approx}}$$

もし、この大きめに見積もった集合 $\mathcal{R}_{\text{approx}}$ でさえも危険領域 $\mathcal{B}$ と一切交わらないこと、すなわち

$$\mathcal{R}_{\text{approx}} \cap \mathcal{B} = \emptyset \implies \mathcal{R}_{\text{exact}} \cap \mathcal{B} = \emptyset$$

が示せれば、解析器の健全性とモデルの前提のもとで、解析対象の意味論においてプログラムがモデル化された危険状態へ到達しないことが証明される。逆に $\mathcal{R}_{\text{approx}} \cap \mathcal{B} \neq \emptyset$ となった場合は、本当の危険状態と、近似が粗すぎたことによる誤警報（False Positive）のどちらもあり得る。健全な解析がその対象の性質について安全と判定するなら、解析した意味論上の反例を見逃してはならない。ただし、結論は指定した性質・モデル・環境の前提に限られ、プログラムにあらゆる種類のバグがないことを意味しない。

本稿では、現代の形式検証を支える<strong>「3大支柱」</strong>――①演繹的検証（フロイド＝ホーア論理とSMTソルバー）、②モデル検査と時相論理、③抽象解釈――の数理的構造を基礎から徹底的に解き明かし、さらにCoqやLean 4による対話的定理証明の到達点までを一気に駆け抜ける。

---

## 2. 第1の柱：演繹的検証 —— フロイド＝ホーア論理と最弱事前条件・SMTソルバー

### 2.1 ホーアの三つ組（Hoare Triple）と部分正当性・全正当性

1967年のロバート・フロイド（Robert W. Floyd）によるフローチャートの意味論の研究を受け継ぎ、1969年、<strong>アントニー・ホーア（C. A. R. Hoare）</strong>は論文 *"An Axiomatic Basis for Computer Programming"* において、プログラムの振る舞いを状態空間上の述語論理（Predicate Logic）として推論する公理系――<strong>フロイド＝ホーア論理（Floyd-Hoare Logic）</strong>を確立した。

ホーア論理の基本単位は、次の<strong>ホーアの三つ組（Hoare Triple）</strong>である。

$$\{P\}\; C \;\{Q\}$$

ここで、
- $C$ はプログラムのコマンド（文、あるいは関数全体）
- $P$ は<strong>事前条件（Precondition）</strong>：コマンド $C$ の実行前にプログラムの状態（変数の値の組）が満たすべき論理式（述語）
- $Q$ は<strong>事後条件（Postcondition）</strong>：コマンド $C$ の実行後にプログラムの状態が満たしていることが保証される論理式（述語）

である。ホーアの三つ組には、停止性（Termination）を含めるかどうかによって2種類の厳密な意味論が存在する。

1. <strong>部分正当性（Partial Correctness）</strong>: $\models_{\text{partial}} \{P\}\; C \;\{Q\}$
   「事前条件 $P$ を満たす任意の状態 $\sigma$ からコマンド $C$ を実行したとき、<strong>もし $C$ が停止して</strong>状態 $\sigma'$ に到達したならば、$\sigma'$ は必ず事後条件 $Q$ を満たす。」
   （※もし $C$ が無限ループに陥って停止しない場合、部分正当性は空虚に真（Vacuously True）となる。）
2. <strong>全正当性（Total Correctness）</strong>: $\models_{\text{total}} [P]\; C \;[Q]$
   「事前条件 $P$ を満たす任意の状態 $\sigma$ からコマンド $C$ を実行したとき、<strong>$C$ は必ず有限ステップで停止し</strong>、かつ停止した後の状態 $\sigma'$ は必ず事後条件 $Q$ を満たす。」

$$\text{全正当性（Total Correctness）} = \text{部分正当性（Partial Correctness）} + \text{停止性（Termination）}$$

### 2.2 ホーア論理の推論規則（Inference Rules）と「なぜ代入規則は逆向きなのか」

ホーア論理の驚異的な点は、プログラミング言語のすべての構文要素（代入、順次結合、条件分岐、ループ）に対して、純粋に記号的な<strong>推論規則（Inference Rules）</strong>が定義されていることである。

#### ① 代入公理（Axiom of Assignment）

変数 $x$ に式 $E$ を代入する文 $x := E$ の規則は、一見すると直感に反する「逆向き」の形をしている。

$$\frac{}{\{Q[E/x]\}\; x := E \;\{Q\}} \quad (\text{Assignment})$$

ここで $Q[E/x]$ は、事後条件の論理式 $Q$ の中に現れる自由変数 $x$ を式 $E$ に置き換えた論理式を表す。束縛変数との捕獲が起きないよう、必要に応じて束縛変数を改名して置換する。

なぜ $\{P\}\; x := E \;\{P[x/E]\}$ のような前向きの形にならないのか？ 具体例を見れば一目瞭然である。たとえば代入文 `x := x + 1` の実行後に、事後条件 $Q \equiv (x > 5)$ を成り立たせたいとしよう。実行後の新しい $x$（つまり実行前の $x + 1$）が $5$ より大きいためには、<strong>実行前の時点</strong>で何が成り立っていなければならないか？ 論理式 $x > 5$ の $x$ に $x + 1$ を代入した

$$Q[x+1 / x] \equiv (x + 1 > 5) \iff (x > 4)$$

この同値変形は、整数を数学的な無限精度整数として扱うことを前提とする。固定幅整数ではオーバーフローの挙動もプログラムモデルに含める必要があり、折り返し演算（wraparound）が起こり得る場合、事前条件 $x > 4$ だけでは事後条件を保証できない。

数学的整数のモデルでは、実行前に $x > 4$ が成り立てば、`x := x + 1` の実行直後に確実に $x > 5$ が成り立つ。このように事後条件 $Q$ から代入前の条件 $Q[E/x]$ を導くことで、最も弱い十分な事前条件が得られる。

#### ② 順次結合規則（Rule of Composition）

2つのコマンド $C_1$ と $C_2$ を続けて実行する $C_1 ; C_2$ の規則は、中間状態を表す述語 $R$ を介して推移的に接続される。

$$\frac{\{P\}\; C_1 \;\{R\} \qquad \{R\}\; C_2 \;\{Q\}}{\{P\}\; C_1 ; C_2 \;\{Q\}} \quad (\text{Composition})$$

#### ③ 条件分岐規則（Conditional Rule）

`if B then C1 else C2` の規則は、条件式 $B$ が真である世界の枝と、偽（$\neg B$）である世界の枝の両方で事後条件 $Q$ が成り立つことを要求する。

$$\frac{\{P \land B\}\; C_1 \;\{Q\} \qquad \{P \land \neg B\}\; C_2 \;\{Q\}}{\{P\}\; \text{if } B \text{ then } C_1 \text{ else } C_2 \;\{Q\}} \quad (\text{Conditional})$$

#### ④ 帰結規則（Rule of Consequence）—— プログラム論理と純粋数学の架け橋

プログラムの推論規則と、通常の算術や数学の定理（$\implies$）を結びつけるのが帰結規則である。事前条件は<strong>より強い条件（$P' \implies P$）</strong>に置き換えてよく、事後条件は<strong>より弱い条件（$Q \implies Q'$）</strong>に置き換えてよい。

$$\frac{P' \implies P \qquad \{P\}\; C \;\{Q\} \qquad Q \implies Q'}{\{P'\}\; C \;\{Q'\}} \quad (\text{Consequence})$$

#### ⑤ ループ規則（While Rule）とループ不変条件・ランキング関数

プログラムの検証において最大の難所であり、かつ無限の実行ステップを有限の論理式へと折りたたむ魔法の鍵が、`while B do S` の規則である。ループが10回回るか100億回回るかは実行時の入力に依存するため、ループを展開して検証することはできない。そこで、<strong>「ループの実行前、各反復の直後、そしてループ終了時のすべてにおいて常に変わらず成り立ち続ける性質」</strong>である<strong>ループ不変条件（Loop Invariant）</strong> $I$ を導入する。

$$\frac{\{I \land B\}\; S \;\{I\}}{\{I\}\; \text{while } B \text{ do } S \;\{I \land \neg B\}} \quad (\text{While - Partial Correctness})$$

この規則の意味は極めて深い。
1. ループに入る前に不変条件 $I$ が成り立っている。
2. もしループ継続条件 $B$ が真であるとき（$I \land B$）、ループ本体 $S$ を1回実行すると、再び不変条件 $I$ が回復する（数学的帰納法のステップに相当！）。
3. したがって、ループが何回回ったとしても $I$ は決して壊れない。そしてついにループが終了した瞬間には、継続条件 $B$ が偽になったからこそ抜けたのであるから、必ず <strong>$I \land \neg B$</strong> が成り立っている！

さらに<strong>全正当性（停止性）</strong>まで含めて証明するためには、自然数（または整礎集合）に値をとる<strong>ループ変量（Loop Variant / Ranking Function）</strong> $V(\sigma) \in \mathbb{N}$ を導入する。各反復の開始時に $V \ge 0$ であり、かつループ本体 $S$ を1回実行するたびに $V$ の値が<strong>狭義単調減少（$V_{\text{after}} < V_{\text{before}}$）</strong>することを証明する。自然数の集合 $\mathbb{N} = \{0, 1, 2, \dots\}$ には「無限降下列が存在しない（Well-foundedness）」という公理があるため、この条件がプログラムのすべての継続状態で成り立つなら、整礎性により無限に減少し続けることはできず、ループの停止が証明される。

$$\frac{\{I \land B \land V = v_0\}\; S \;\{I \land V < v_0\} \qquad (I \land B) \implies V \ge 0}{[I]\; \text{while } B \text{ do } S \;[I \land \neg B]} \quad (\text{While - Total Correctness})$$

### 2.3 ダイクストラの最弱事前条件計算（Weakest Precondition Calculus, 1975）

ホーア論理は推論規則を用いてプログラムの正当性を証明する体系である。1975年、ダイクストラは<strong>最弱事前条件（Weakest Precondition, $\text{wp}$）</strong>の変換器（Predicate Transformer Semantics）を定式化し、事後条件から必要な事前条件を計算する方法を示した。[原典 EWD 472](https://www.cs.utexas.edu/~EWD/transcriptions/EWD04xx/EWD472.html)

コマンド $C$ と達成したい事後条件 $Q$ が与えられたとき、$\text{wp}(C, Q)$ とは、<strong>「そこから $C$ を実行すれば必ず停止して事後条件 $Q$ を満たすような、最も制約の緩い（必要十分な）初期状態の条件」</strong>を返す関数である。

$$\begin{aligned}
\text{wp}(\text{skip}, Q) &= Q \\
\text{wp}(x := E, Q) &= Q[E/x] \\
\text{wp}(C_1 ; C_2, Q) &= \text{wp}(C_1, \text{wp}(C_2, Q)) \\
\text{wp}(\text{if } B \text{ then } C_1 \text{ else } C_2, Q) &= (B \implies \text{wp}(C_1, Q)) \land (\neg B \implies \text{wp}(C_2, Q))
\end{aligned}$$

逐次文や条件分岐では、この規則をプログラムの末尾から先頭へ適用し、検証条件を作れる。ループでは不変条件 $I$ を与え、初期化 $P \implies I$、保存 $\{I \land B\}\; S \;\{I\}$、終了時 $I \land \neg B \implies Q$ を確認する。保存条件のホーア三つ組は、本体が停止した場合に不変条件を保つことを表すため、これらは部分正当性を示す条件である。全正当性には本体各回の停止に加え、整礎な順序で減少する停止性の尺度が必要となる。後のDafny例の `decreases high - low` がその役割を担う。したがって、検証条件をSMTソルバーで調べる方法は証明作業を支援するが、任意のプログラムを自動で完全検証するものではない。

これらの条件を<strong>検証条件（Verification Conditions, VCs）</strong>として表すと、少なくとも次の含意を証明する必要がある。

$$\text{VC} : \quad P \implies \text{wp}(C, Q)$$

が成立することを確認する。ループを含むプログラムでは、不変条件や停止性の尺度の適切さも証明の一部である。

### 2.4 実演：Dafnyで二分探索を仕様化し、証明条件を追う

第1節の二分探索バグを念頭に、ここではDafny風の仕様例と証明条件を追う。以下のコードは静的に確認したが、Dafnyでコンパイル・検証していない。記述した仕様、ソート済みという事前条件、およびDafnyの数学的整数モデルの範囲で議論する。

まず、バグのある行 `mid := (low + high) / 2` を考える。検証ツールは証明条件を生成・検査できるが、算術モデル、対応するソルバーの理論、注釈、どこまで自動化されるかはツールと設定によって異なる。以下は、32ビット符号付き整数（範囲 $[-2^{31}, 2^{31}-1]$、最大値 $\text{MAX\_INT} = 2^{31}-1$）で数学的な加算結果を保つと仮定した明示的な安全性モデルであり、どのツールもこの条件を暗黙に追加して自動証明するという意味ではない。第1.1節の二分探索の区間条件のもとで、オーバーフローが起きないための条件の一つは次のとおりである。

$$\text{VC}_{\text{overflow}} : \quad (0 \le \text{low} \le \text{high} < \text{len} \le \text{MAX\_INT}) \implies (\text{low} + \text{high} \le \text{MAX\_INT})$$

SMTソルバー（Z3など）は、この検証条件 $\text{VC}_{\text{overflow}}$ が恒真であるかを調べるため、その<strong>否定（$\neg \text{VC}_{\text{overflow}}$）が充足可能（Satisfiable）かどうか</strong>を判定する。もし $\neg \text{VC}$ を満たす具体的な変数の値の組が見つかれば、それこそが<strong>バグを引き起こす反例（Counterexample）</strong>である！

たとえば、この否定条件を満たす値の組として、次のような反例が考えられる。ここではSMTソルバーを実行した結果を示しているわけではない。

$$\text{Counterexample}: \quad \text{len} = 1,600,000,000, \quad \text{low} = 1,200,000,000, \quad \text{high} = 1,200,000,001$$

この値は $0 \le low < high < len$ を満たすループ内状態の例であり、$\text{low} + \text{high} = 2,400,000,001 > 2,147,483,647 (\text{MAX\_INT})$ となるため、数学的な和を32ビット符号付き整数で表せない。Javaの整数オーバーフローは下位ビットに基づく値へ折り返し、加算そのものは例外を投げない。この例では折り返した中点が負になり、その後の配列アクセスで `ArrayIndexOutOfBoundsException` が起こり得る（[Java言語仕様 §4.2.2](https://docs.oracle.com/javase/specs/jls/se17/html/jls-4.html#jls-4.2.2)）。

二分探索の中央値を `low + (high - low) / 2` と書けば、32ビット符号付き整数であっても、通常の探索範囲の前提のもとで `low + high` の加算オーバーフローを避けられる。以下は探索の仕様と不変条件を示すDafnyの例である。Dafnyの `int` は数学的な整数であり、この例自体はJavaの32ビット演算をモデル化していない。機械整数のオーバーフローまで証明するには、`bv32` などのビットベクトル型または明示的な範囲制約が必要である。

```dafny
// Dafny の二分探索仕様例（Dafny int は数学的整数）
method BinarySearch(a: array<int>, key: int) returns (index: int)
  // 事前条件 P: 配列 a は昇順にソートされている
  requires forall i, j :: 0 <= i < j < a.Length ==> a[i] <= a[j]
  // 事後条件 Q1: 0以上のインデックスが返ったなら、その位置に必ず key が存在する
  ensures 0 <= index ==> index < a.Length && a[index] == key
  // 事後条件 Q2: 負の値が返ったなら、配列全体のどこにも key は存在しない
  ensures index < 0 ==> forall k :: 0 <= k < a.Length ==> a[k] != key
{
  var low := 0;
  var high := a.Length;

  while low < high
    // ループ不変条件 I1: インデックスの範囲は常に配列境界内に収まる
    invariant 0 <= low <= high <= a.Length
    // ループ不変条件 I2: 探索区間 [low, high) の外側には絶対に key は存在しない
    invariant forall i :: 0 <= i < a.Length && !(low <= i < high) ==> a[i] != key
    // ランキング関数 V (停止性の証明): 毎回 high - low の幅が厳密に減少する
    decreases high - low
  {
    // Dafny の int では数学的整数演算として扱われる。
    // 機械整数のオーバーフローを検証するには、bv32 等で別途モデル化する。
    var mid := low + (high - low) / 2;

    if a[mid] < key {
      low := mid + 1;
    } else if key < a[mid] {
      high := mid;
    } else {
      return mid;
    }
  }
  return -1;
}
```

この例で必要となる証明条件を、ホーア論理に沿って整理する。
ループ不変条件 $I$ は次の2つの連言（AND）である。

$$I(\text{low}, \text{high}) \equiv (0 \le \text{low} \le \text{high} \le N) \land \left(\forall k \in [0, N),\; k \notin [\text{low}, \text{high}) \implies a[k] \neq \text{key}\right)$$

1. <strong>初期化（Initialization）</strong>: ループ突入前は $\text{low} = 0, \text{high} = N$ である。$0 \le 0 \le N \le N$ は自明に真であり、また区間 $[0, N)$ の外側の要素 $k \in [0, N)$ は空集合であるため、後半の全称命題も空虚に真である。よって初期状態で $I(0, N)$ が成立する。
2. <strong>探索範囲と配列境界の証明</strong>: ループ内部では $I \land (\text{low} < \text{high})$ が成り立っている。Dafnyの `int` は数学的整数なので、この例では固定幅整数のオーバーフローは発生しない。整数除算の性質より $0 \le \lfloor(\text{high} - \text{low})/2\rfloor < \text{high} - \text{low}$ であるから、
     $$0 \le \text{low} \le \underbrace{\text{low} + \left\lfloor\frac{\text{high} - \text{low}}{2}\right\rfloor}_{\text{mid}} < \text{high} \le a.\text{Length}$$
     が成立し、配列アクセス `a[mid]` は $0 \le \text{mid} < N$ の範囲内に収まるため、<strong>このモデル上で境界外アクセスがない</strong>ことが示される。固定幅整数への変換後の挙動は別途検証する必要がある。
3. <strong>保存（Preservation）</strong>: `a[mid] < key` ならばソート順からすべての $k \le \text{mid}$ について $a[k] < key$ となり、探索対象を除外しても不変条件が保たれる。`key < a[mid]` の場合も、すべての $k \ge \text{mid}$ で $a[k] > key$ となるため、$high := mid$ として右側を除外しても不変条件が保たれる。
4. <strong>停止性（Termination）</strong>: ランキング関数 $V = \text{high} - \text{low}$ について、$\text{low} < \text{high} \implies V > 0$。
   - `a[mid] < key` のとき：$\text{low}' = \text{mid} + 1 > \text{low}$ より、$V' = \text{high} - (\text{mid} + 1) < \text{high} - \text{low} = V$。
   - `key < a[mid]` のとき：$\text{high}' = \text{mid} < \text{high}$ より、$V' = \text{mid} - \text{low} < \text{high} - \text{low} = V$。
   いずれの分岐でも自然数 $V$ が最低でも1以上減少するため、無限ループは100%発生し得ない。
5. <strong>終了時（Completion）</strong>: ループを正常に抜けた時点では $I \land \neg(\text{low} < \text{high})$ が成り立つ。$0 \le \text{low} \le \text{high}$ と $\text{low} \ge \text{high}$ を合わせると $\text{low} = \text{high}$ となり、半開区間 $[\text{low}, \text{high}) = [\text{low}, \text{low}) = \emptyset$（空集合）となる！ すると不変条件 $I$ の後半は「$\forall k \in [0, N),\; k \notin \emptyset \implies a[k] \neq \text{key}$」すなわち「配列の全要素に $\text{key}$ は存在しない」という事後条件 $Q_2$ そのものになる！

### 2.5 SMTソルバー（Z3）と記号実行（Symbolic Execution）の内部エンジン

多くのプログラム検証器や記号実行ツールは、<strong>SMTソルバー（Satisfiability Modulo Theories solver）</strong>を利用する。たとえばDafnyはBoogieを介してZ3で検証し、KLEEはソルバーチェーンを持ち、STPやZ3などのバックエンドを選べる。<strong>Z3</strong>と<strong>cvc5</strong>は別々のSMTソルバーであり、対応する理論や解法はそれぞれ異なる（[Dafnyの検証説明](https://dafny.org/dafny/VerificationOptimization/VerificationOptimization.html)、[KLEEのソルバーチェーン](https://klee-se.org/docs/solver-chain/)、[Programming Z3](https://z3prover.github.io/papers/programmingz3)、[cvc5ドキュメント](https://cvc5.github.io/docs/latest/)）。

ブールSATソルバーが命題論理式の充足可能性を調べるのに対し、SMTソルバーは<strong>対応する一階論理の背景理論</strong>に関する充足可能性を調べる。実用ソルバーの多くは、ブール探索と理論ごとの推論を<strong>DPLL(T)</strong>または<strong>CDCL(T)</strong>と呼ばれる構成で組み合わせるが、詳細はソルバーによって異なる。実用ソルバーがすべての理論・式を判定できるわけではなく、`unknown`やタイムアウトになる場合もある。

- <strong>未解釈関数と等号の理論（EUF: Equality with Uninterpreted Functions）</strong>: $x = y \implies f(x) = f(y)$（Congruence Closure アルゴリズム）
- <strong>線形実数・整数算術（LRA / LIA）</strong>: 数学的な実数または整数上の線形制約を表す。解法や対応する式の範囲はソルバーによって異なる。
- <strong>固定幅ビットベクトル（$\mathcal{T}_{\text{BV}}$）</strong>: 32/64ビット加算、シフト、XOR、剰余的な折り返しなどを固定幅の演算として表す。プログラムの演算と幅を対応するビットベクトル意味論で符号化すれば、機械語の値の振る舞いをモデル化できる。
- <strong>配列の理論（Theory of Arrays, $\mathcal{T}_{\text{A}}$）</strong>: マッカーシー（McCarthy）の Read-over-Write 公理：
  $$\begin{aligned}
  i = j &\implies \text{select}(\text{store}(a, i, v), j) = v \\
  i \neq j &\implies \text{select}(\text{store}(a, i, v), j) = \text{select}(a, j)
  \end{aligned}$$

**記号実行**は、James C. Kingが1976年に論じた手法であり、具体的な入力値を一つ選ぶ代わりに記号値を使ってプログラムを実行する（[King, “Symbolic Execution and Program Testing”](https://doi.org/10.1145/360248.360252)）。条件分岐`if (cond)`では、実装は`cond`とその否定$\neg\text{cond}$で制約された状態を探索し、それぞれの条件をその状態の**パス条件（Path Condition, PC）**に加える。実行器は設定された制約ソルバーに問い合わせて実行不能な経路を除外でき、充足可能なモデルから探索済み経路を通る具体的なテスト入力を得られる。KLEEはソルバーバックエンドを選択でき、すべての問い合わせにZ3を使うわけではない（[KLEEの概要](https://github.com/klee/klee/blob/master/docs/overview)）。経路数や計算資源の制限があるため、すべての経路を探索できる保証はない。

---

## 3. 第2の柱：モデル検査と時相論理 —— 分散システムと並行プロトコルの全状態空間探索

### 3.1 並行・分散システムの悪夢とクリプキ構造（Kripke Structure）

ホーア論理は、計算の前後で成り立つ条件を記述するのによく使われる。一方、OSの排他制御、CPUのキャッシュコヒーレンシプロトコル、Amazon S3やDynamoDBのような分散サービスの多くは、時間とともに相互作用する<strong>並行・分散システム</strong>である。

多くは継続的に外部とやり取りする<strong>リアクティブシステム</strong>であり、正しさは最終的な戻り値だけでなく、スレッドやメッセージのさまざまな順序を含む状態遷移列について考える必要がある。

時間論理を使うモデル検査は、<strong>エドムンド・クラーク（Edmund M. Clarke）</strong>と<strong>アラン・エマーソン（E. Allen Emerson）</strong>の1981年の研究、および<strong>ジャン＝ピエール・ケイユ（Jean-Pierre Queille）</strong>と<strong>ジョセフ・シファキス（Joseph Sifakis）</strong>による独立した1982年の研究から発展した。クラーク、エマーソン、シファキスはモデル検査の発展への貢献により2007年にチューリング賞を受賞した。<strong>レスリー・ランポート</strong>は形式仕様記述言語<strong>TLA+（Temporal Logic of Actions）</strong>を開発し、分散・並行システムへの貢献により2013年に同賞を受賞した（[ClarkeとLerda, 2007](https://www.cs.cmu.edu/~flerda/publications/clarke07model.pdf)、[ACMの受賞発表](https://www.acm.org/binaries/content/assets/press_releases/turing-award-13b.pdf)）。

有限状態モデル検査では、検証対象を<strong>クリプキ構造（Kripke Structure）</strong>と呼ばれる有限の状態遷移モデル $M = (S, S_0, R, L)$、またはその有限抽象として表す。検証結果は符号化した状態・遷移・仮定についてのものであり、モデルから省かれた振る舞いまで保証するものではない。

$$M = (S, S_0, R, L)$$

- $S$: システムが取り得る状態の集合（多くの場合、有限集合）
- $S_0 \subseteq S$: 初期状態の集合
- $R \subseteq S \times S$: ここで使う無限実行列の意味論における<strong>全域的な遷移関係（Total Transition Relation）</strong>。任意の $s \in S$ から少なくとも1つの次状態 $s'$ へ遷移できる。停止状態・デッドロック状態は自己ループ $(s, s)$ を加えて扱える。
- $L : S \to 2^{AP}$: 各状態 $s \in S$ に対して、その状態で真となる<strong>原子命題（Atomic Propositions, $AP$）</strong>の集合を割り当てるラベル付け関数。

### 3.2 時相論理（Temporal Logic）：LTLとCTLによる安全性と活性の定式化

アーミル・プヌーエリ（Amir Pnueli、1996年チューリング賞）は1977年、プログラムの時間的な振る舞いを仕様化する<strong>時相論理（Temporal Logic）</strong>の研究を発表した（[“The Temporal Logic of Programs”](https://doi.org/10.1109/SFCS.1977.32)）。時相論理には、時間の流れを「1本の直線的な無限の未来」として捉える <strong>LTL（Linear Temporal Logic：線形時相論理）</strong> と、「各状態から枝分かれする無限の木構造」として捉える <strong>CTL（Computation Tree Logic：計算木論理）</strong> の2大体系がある。

時相論理では、通常の論理演算子（$\land, \lor, \neg, \implies$）に加えて、次の<strong>時相演算子（Temporal Operators）</strong>を用いる。

- <strong>$\mathbf{X}\, \varphi$（Next / 次状態）</strong>: 次のステップの状態で $\varphi$ が成り立つ。
- <strong>$\mathbf{G}\, \varphi$ または $\square\, \varphi$（Globally / 常に）</strong>: 現在から未来永劫、すべてのステップで常に $\varphi$ が成り立ち続ける。
- <strong>$\mathbf{F}\, \varphi$ または $\lozenge\, \varphi$（Finally / いつか必ず）</strong>: 現在または未来のどこかのステップで、少なくとも1回は必ず $\varphi$ が成り立つ。（なお $\mathbf{F}\,\varphi \equiv \neg \mathbf{G}\,\neg \varphi$ の双対関係がある。）
- <strong>$\varphi \,\mathbf{U}\, \psi$（Until / ～まで）</strong>: 未来のどこかで必ず $\psi$ が成り立ち、かつそこに到達するまでのすべてのステップで $\varphi$ が成り立ち続ける。

CTLではさらに、これらの時相演算子の直前に<strong>経路量化子（Path Quantifiers）</strong>である <strong>$\mathbf{A}$（All paths：その状態から出るすべての可能な実行経路において）</strong> または <strong>$\mathbf{E}$（Exists a path：その状態から出る少なくとも1本の実行経路において）</strong> を組み合わせる（例：$\mathbf{AG}\,\varphi, \mathbf{EF}\,\varphi, \mathbf{AF}\,\varphi$）。

AlpernとSchneiderの古典的な結果は、無限実行列上の任意の性質を<strong>安全性（Safety）</strong>と<strong>活性（Liveness）</strong>の性質の共通部分として表せることを示す（[Alpern and Schneider, “Defining Liveness”](<https://doi.org/10.1016/0020-0190(85)90056-0>)）。

#### ① 安全性（Safety Property）：「悪いことは決して起きない（Nothing bad ever happens）」

たとえば2つのプロセス $P_1, P_2$ が共有資源にアクセスする排他制御（Mutual Exclusion）において、「2つのプロセスが同時にクリティカルセクション（$\text{crit}_1, \text{crit}_2$）に入ることは絶対にない」という性質は、LTLおよびCTLで次のように書ける。

$$\text{LTL}: \quad \mathbf{G}\, \neg (\text{crit}_1 \land \text{crit}_2) \qquad \text{CTL}: \quad \mathbf{AG}\, \neg (\text{crit}_1 \land \text{crit}_2)$$

安全性に違反する反例は、常に<strong>有限の長さの実行履歴（Finite Prefix）</strong>として提示できる（「ステップ1でこうなり、ステップ2でこうなり……ステップ35で2つ同時にクリティカルセクションに入った！」）。

#### ② 活性（Liveness Property）：「良いことがいつか必ず起きる（Something good eventually happens）」

もし排他制御を守るためだけに「誰もクリティカルセクションに一切入れない（全員が永遠にロック待ちで停止する）」というシステムを作れば、安全性 $\mathbf{G}\,\neg(\text{crit}_1 \land \text{crit}_2)$ は100%満たされるが、システムとしては全く役に立たない（デッドロックや飢餓状態 Starvation）。そこで、「プロセス1がリソースを要求（$\text{req}_1$）したならば、<strong>いつか必ず</strong>承認されてクリティカルセクションに入れる（$\text{crit}_1$）」という活性（無飢餓性 Starvation Freedom）が不可欠となる。

$$\text{LTL}: \quad \mathbf{G}\, (\text{req}_1 \implies \mathbf{F}\, \text{crit}_1) \qquad \text{CTL}: \quad \mathbf{AG}\, (\text{req}_1 \implies \mathbf{AF}\, \text{crit}_1)$$

この式は進行性の要求を表すもので、それだけで実装の進行を保証するものではない。進行がスケジューリングに依存する場合は、関係するアクションにどの公平性仮定を置くかをモデルに明記する。仮定がなければ、実行可能なプロセスが無期限に選ばれない経路をモデルが許すことがある。

また、CTL特有の表現として、<strong>「どの到達可能状態からも、初期状態として指定したリセット状態 $\text{reset}$ へ到達する経路が少なくとも1本ある」</strong>という回復可能性は、$\mathbf{AG}$ と $\mathbf{EF}$ を組み合わせて次のように記述できる（この性質はLTLでは記述できない）。

$$\text{CTL}: \quad \mathbf{AG}\,(\mathbf{EF}\,\text{reset})$$

### 3.3 オートマトン理論によるLTLモデル検査とビュヒ・オートマトン（Büchi Automata）

では、SPINのようなオートマトン理論的LTLモデル検査器は、$M \models \varphi$（クリプキ構造 $M$ のすべての初期状態からの無限実行経路がLTL論理式 $\varphi$ を満たすこと）をどう自動判定するのか？ ここでは、<a href="https://spinroot.com/spin/Man/ltl.html">SPINの公式資料</a>にも示されるオートマトン理論的アプローチを説明する。

1. 無限語（$\omega$-word、無限に続く状態列）を入力とする有限オートマトンである<strong>ビュヒ・オートマトン（Büchi Automaton）</strong>を用いる。オートマトンは、その入力列に対して受理状態集合 $F$ の状態を<strong>無限回</strong>訪れる実行経路が少なくとも1本あるとき、その列を受理する。
2. 証明したい仕様 $\varphi$ の<strong>否定 $\neg \varphi$</strong>（すなわち「仕様に違反する振る舞い」）を受理するビュヒ・オートマトン $A_{\neg \varphi}$ を機械的に構築する。
3. システムのクリプキ構造 $M$ と、違反オートマトン $A_{\neg \varphi}$ の<strong>同期積オートマトン（Synchronous Product）</strong> $M \times A_{\neg \varphi}$ を構成する。
4. 判定問題は、<strong>「積オートマトン $M \times A_{\neg \varphi}$ が受理する無限語が空集合（Empty）であるか？」</strong>というグラフ理論の閉路探索問題に完全に帰着する！

$$\mathcal{L}(M) \subseteq \mathcal{L}(\varphi) \iff \mathcal{L}(M) \cap \mathcal{L}(\neg \varphi) = \emptyset \iff \mathcal{L}(M \times A_{\neg \varphi}) = \emptyset$$

もし積の中に、初期状態から到達可能で、受理状態を無限回通るサイクルを含む<strong>強連結成分（SCC: Strongly Connected Component）</strong>があれば、初期状態からそのサイクルまでの有限経路と、繰り返し可能なサイクルからなる<strong>投げ縄型経路（Lasso）</strong>を構成できる。これはモデル内の仕様違反を示す<strong>反例トレース（Counterexample Trace）</strong>であり、実装上で再現できるかはモデルと実装の対応に依存する。タージャンの強連結成分分解やNested Depth-First Search (NDFS) などを使えば、積グラフの大きさに対して線形時間で探索できる。標準的なLTLからビュヒ・オートマトンへの変換では、積グラフの大きさはモデルの大きさに対して式の長さに指数的に増える。

### 3.4 状態爆発問題（State Explosion Problem）と記号モデル検査（BDD・BMC・IC3）

モデル検査の最大の敵は、並行プロセスの数や変数のビット数が増えるにつれて状態数 $|S|$ が指数関数的に膨れ上がる<strong>状態爆発問題（State Explosion Problem）</strong>である。たとえば、$n$ 個のプロセスがそれぞれ $k$ 個の局所状態を持ち、32ビット変数が $m$ 個あるとする。各プロセス状態と変数値が独立で全組合せを許す場合、状態数の上界は次のとおりである。

$$|S| = k^n \times 2^{32m}$$

となり、回路やプロトコルの状態数は構成要素の組合せによって急増し得る。個々の状態をメモリに格納する明示的状態探索（Explicit-State Model Checking）では、状態空間が大きくなるとメモリや実行時間が制約になる。

状態爆発を緩和するため、記号モデル検査、BMC、IC3/PDRなど複数の手法が使われるが、いずれも一般に状態爆発を解消するものではない。<a href="https://people.eecs.berkeley.edu/~russell/classes/cs289/f04/readings/Bryant%3A1986.pdf">ブライアントの1986年の論文</a>は、ブール関数をグラフで表現して操作する手法を示し、BDDの基礎となる研究の一つである。

記号モデル検査では、個々の状態を列挙する代わりに、<strong>状態集合 $X \subseteq \{0, 1\}^n$ をブール特性関数として表し、状態集合や遷移関係をBDDなどの記号表現で操作する</strong>。この表現がどれほど小さくなるかは、モデルの構造や変数順序に大きく依存する。圧縮が効く問題では、到達可能状態集合やCTLの不動点を個別状態ごとの列挙を避けて計算できるが、BDDが常に巨大な状態空間を効率よく扱えるわけではない。変数順序によってBDDが急激に大きくなる場合もあり、実際の性能はモデルごとに異なる。

BDDによる記号表現とは別に、SATソルバーを使うBMCやIC3/PDRなどの手法も研究・利用されている。手法ごとに得意なモデルや性質が異なる。

1. <strong><a href="https://ix.cs.uoregon.edu/~michal/Classes/04u/fsv/readings/Biere-BMC.pdf">有界モデル検査（BMC: Bounded Model Checking, Biere et al. 1999）</a></strong>:
   遷移関係 $R$ を $k$ ステップ分だけ論理式として展開し、「初期状態からちょうど $k$ ステップ後に悪い状態 $\text{Bad}$ に到達するか？」というSAT論理式
   $$I(s_0) \land R(s_0, s_1) \land R(s_1, s_2) \land \dots \land R(s_{k-1}, s_k) \land \text{Bad}(s_k)$$
   を生成してSATソルバーに渡す。充足可能なら、長さ $k$ の反例経路が得られる。充足不能でも、その深さまでに符号化された経路しか排除できず、完全性境界や別の証明がない限り、任意の長さで安全だとは結論できない。適切な深さや性能はモデルと符号化に依存する。
2. <strong>$k$-帰納法（$k$-Induction, Sheeran et al. 2000）</strong>:
   BMCの有限深さ探索だけでは、その深さを超える安全性は一般に証明できない。$k$-帰納法では、最初の $k$ 段階の基底ケースと、任意の $k$ 個の連続した安全状態から次の状態も安全となる帰納ステップの両方を示せれば、モデル上の全実行に対する安全性を結論できる。
3. <strong><a href="https://theory.stanford.edu/~arbrad/papers/IC3.pdf">IC3 / PDR（Property Directed Reachability, Bradley 2011）</a></strong>:
   安全性検査の一手法である。段階的な到達可能性の過大近似フレーム $F_0, F_1, \dots, F_k$ を更新しながら、SATクエリを使って帰納節を学習する。モデル化された安全性を示す帰納的不変条件を得るか、反例トレースを得る。適用効果はモデルと性質に依存する。

### 3.5 DynamoDBのモデル検査で見つかった35段階の反例

モデル検査は実システムの設計にも使われている。<strong>Amazon Web Services (AWS)</strong> のChris Newcombeらが公開した原稿は2014年9月29日付であり、論文 *"How Amazon Web Services Uses Formal Methods"* は2015年4月の *Communications of the ACM* に掲載された（[Amazon Scienceの書誌情報](https://www.amazon.science/publications/how-amazon-web-services-uses-formal-methods)）。

AWSの著者らは、<strong>Amazon S3</strong>、<strong>DynamoDB</strong>、<strong>EBS</strong>に関わるシステムや社内分散ロックマネージャの設計で、レスリー・ランポートの<strong>TLA+（およびPlusCal）</strong>とモデル検査器<strong>TLC</strong>を利用したと報告している。対応する本番コードの実装前にモデルを検査する事例も述べている。

論文は、モデル検査を設計段階で使い、実装前に分散アルゴリズムの誤りを見つけた事例を報告している。これは形式モデルで見つかった不具合についての報告であり、すべてのバグがテストで発見できない、または設計レビューで必ず見逃されるという比較結果を示すものではない。

[AWSの論文](https://lamport.azurewebsites.net/tla/formal-methods-amazon.pdf)によると、DynamoDBの複製・耐障害アルゴリズムの検査で、データ損失につながり得る不具合が見つかった。その不具合を示す最短の反例トレースは、高水準の操作で35ステップだった。これはモデルとその仮定のもとでのトレースであり、本番環境の全振る舞いをモデル化したことや、テストでは発見できなかったことを意味しない。

---

## 4. 第3の柱：抽象解釈（Abstract Interpretation）とアリアン5ロケット爆発の教訓

### 4.1 1996年6月4日：アリアン5 Flight 501 で何が起きたのか

大規模なC/Adaプログラムの実行時安全性を、全実行を列挙せずにどう解析できるだろうか。抽象解釈はその一つの方法であり、解析器が対応し、プログラムのモデルと仮定が適切な場合に、選択した性質を示せる。ただし、あらゆる実行時エラーが起きないことを一般に保証するものではない。

実行時の数値変換エラーが重大な結果につながった事例の一つが、1996年6月4日に南米フランス領ギアナのクールー宇宙基地で発生した欧州宇宙機関（ESA）の<strong>アリアン5初号機（Flight 501）の事故</strong>である。

事故調査委員会によれば、誘導・姿勢情報は主エンジン点火から約37秒後（離昇から約30秒後）に失われ、機体はH0から39秒後に空気力学的な負荷で分解した。搭載されていた4機のCluster衛星も失われた。

事故調査委員会の報告書は、故障に至る技術的な連鎖を次のように説明している。

1. アリアン5の慣性基準システム（SRI: Inertial Reference System）には、前世代機である<strong>「アリアン4」で実績のあったAda言語のソフトウェアモジュールがそのまま再利用</strong>されていた。
2. そのモジュールの中に、ロケットの<strong>水平方向速度（Horizontal Velocity）</strong>に関連する64ビット浮動小数点数（`float64`）の変数 `BH`（Horizontal Bias）を、<strong>16ビット符号付き整数（`int16`：表現可能範囲は $-32,768 \sim +32,767$）</strong>へと型変換（キャスト）する1行のコードがあった。
3. 調査報告書によると、この変換は他の同種の変換と異なり例外から保護されていなかった。アリアン5で飛行モード開始後もアライメント処理を続けた際の値が、設計時に十分分析されていなかった。
4. アリアン5の初期軌道はアリアン4と異なり、水平速度がより大きくなった。そのため内部変数 `BH` が16ビット符号付き整数の上限を超えた。
5. その瞬間、64ビット浮動小数点数から16ビット符号付き整数への変換命令が<strong>ハードウェアのオペランドエラー（Operand Error）</strong>を発生させた。
6. 調査報告書では、待機系SRIがH0+36.7秒に停止し、約50ミリ秒後に同一ソフトウェアを実行していた作動系SRIも同じ理由で停止したとされる。
7. 作動系SRIがバスに送った診断情報を、メインの飛行制御コンピュータ（OBC）は<strong>飛行データと誤認</strong>して制御計算に使い、実際には起きていない姿勢偏差を補正するためブースターと主エンジンのノズルに大きな指令を出した。その急激な姿勢変化が機体の分解につながった。

このオーバーフローを起こしたアライメント機能は、アリアン5では離昇後に不要だったが、アリアン4の要件に合わせて飛行モード開始後50秒間有効となる設計が残っており、アリアン5では離昇後およそ40秒間動作していた。

事故の経過と技術的な原因は、<a href="https://esamultimedia.esa.int/docs/esa-x-1819eng.pdf">Ariane 501調査委員会の原文報告書（英語PDF）</a>に記録されている。

### 4.2 クーゾ夫妻の抽象解釈（Abstract Interpretation, 1977）とガロア接続

フランスの計算機科学者<strong>パトリック・クーゾ（Patrick Cousot）</strong>と<strong>ラディア・クーゾ（Radhia Cousot）</strong>が1977年のPOPL論文で提唱した<strong>抽象解釈（Abstract Interpretation）</strong>は、アリアン5事故より前に成立した理論である。プログラムの振る舞いを健全に過大近似する静的解析の数学的基盤となり、プログラムのモデルと仮定が適切なら、選択した実行時安全性の性質を示せる。この理論だけから、特定の解析器がアリアン5の故障を必ず検出できたとは結論できない。

解析器は、個々の具体的なプログラム状態を一つずつ追跡する代わりに、区間・八角形・凸多面体などの<strong>抽象領域（Abstract Domain）</strong>で計算する。解析結果にはモデル化したプログラムの到達可能状態がすべて含まれる必要があるが、到達不能な状態が余分に含まれることもある。

具体状態集合の領域と抽象領域を結び付けるものが<strong>ガロア接続（Galois Connection）</strong>である。

$$((\mathcal{P}(\Sigma), \subseteq), (\mathcal{A}, \sqsubseteq^{\#}), \alpha, \gamma)$$

ここで$\Sigma$は具体的なプログラム状態の集合、$\mathcal{P}(\Sigma)$はそのべき集合で包含関係により順序付けられる。$\alpha$は具体状態集合を抽象領域で最も精密に表現する要素へ写し、$\gamma$は抽象要素が表す具体状態集合を返す。ガロア接続は次の関係で特徴付けられる。

$$\forall S \subseteq \Sigma,\; \forall a^{\#} \in \mathcal{A}: \qquad \alpha(S) \sqsubseteq^{\#} a^{\#} \iff S \subseteq \gamma(a^{\#})$$

$a^{\#} = \alpha(S)$とすれば、基本的な過大近似性が得られる。

$$S \subseteq \gamma(\alpha(S))$$

抽象化によって余分な状態が加わり精度が落ちることはあるが、元の集合$S$に含まれる状態が抜け落ちることはない。

到達可能性を表すため、初期状態集合を$S_0$、状態集合$S$から1ステップで到達できる状態集合を$\operatorname{Post}(S)$とし、単調な具体変換器を$F(S) = S_0 \cup \operatorname{Post}(S)$と定義する。この最小不動点が到達可能状態全体である（$\mathcal{R}_{\mathrm{exact}} = \operatorname{lfp} F$）。抽象変換器$F^{\#} : \mathcal{A} \to \mathcal{A}$が各具体遷移を過大近似する条件は次の通りである。

$$\forall a^{\#} \in \mathcal{A}: \qquad F(\gamma(a^{\#})) \subseteq \gamma(F^{\#}(a^{\#}))$$

抽象要素$a^{\#}$が初期状態を含み、かつ後続状態をすべて含む不動点（post-fixpoint）なら、すべての到達可能状態を含む。

$$S_0 \subseteq \gamma(a^{\#}), \qquad F^{\#}(a^{\#}) \sqsubseteq^{\#} a^{\#} \quad\Longrightarrow\quad \mathcal{R}_{\mathrm{exact}} = \operatorname{lfp} F \subseteq \gamma(a^{\#})$$

ワイドニングを使うと、このような健全な過大近似を有限回で求められる場合がある。結果は最小の抽象不動点とは限らず、精度は抽象領域、ワイドニング戦略、解析設定に依存する。[Cousot夫妻による抽象解釈の概説](https://www.di.ens.fr/~cousot/publications.www/CousotCousotMauborgne-JACM-59-6-32p-2012.pdf)

$\mathcal{B}$をモデル化した危険状態の集合とする。$\gamma(a^{\#}) \cap \mathcal{B} = \emptyset$ならば、モデルの意味論と仮定の範囲で、その危険状態が到達不能だと解析が示す。モデル外の欠陥まで否定するものではない。

```mermaid
flowchart TD
    subgraph Concrete["具体状態集合 P(Σ)"]
        Init["初期状態 S₀"] --> Reach["到達可能状態 R = lfp F"]
        Reach --> Bad["R ∩ Bad = ∅ を確認"]
    end
    subgraph Abstract["抽象領域 A"]
        A["抽象結果 a#"]
        Sound["健全な後不動点: F#(a#) ⊑# a#"]
        A --> Sound
    end
    Init -. "S₀ ⊆ γ(a#)" .-> A
    Sound -. "R ⊆ γ(a#)" .-> Reach
```

### 4.3 代表的な数値抽象領域：区間（Intervals）・八角形（Octagons）・凸多面体（Polyhedra）

抽象解釈において「どの抽象領域 $\mathcal{A}$ を選ぶか」は、<strong>解析の精度（Precision：誤警報をどれだけ減らせるか）</strong>と<strong>計算コスト（解析対象、実装、設定によって変化する）</strong>の直接的なトレードオフを決定する。

#### ① 区間領域（Interval Domain, Cousot & Cousot 1976）

各変数 $x_i$ の取り得る値の範囲を、独立した閉区間 $[l_i, u_i]$（ただし $l_i, u_i \in \mathbb{Z} \cup \{-\infty, +\infty\}$）として追跡する。
たとえば具体的な集合 $S = \{1, 5, 6, 10\}$ を抽象化すると、途中の隙間を埋めた最小の区間

$$\alpha(\{1, 5, 6, 10\}) = [1, 10], \qquad \gamma([1, 10]) = \{1, 2, 3, 4, 5, 6, 7, 8, 9, 10\}$$

となる。区間同士の抽象算術演算（$+^\#, -^\#, \times^\#$）は次のように定義される。

$$\begin{aligned}
[a, b] +^\# [c, d] &= [a + c,\; b + d] \\
[a, b] -^\# [c, d] &= [a - d,\; b - c] \\
[a, b] \times^\# [c, d] &= [\min(ac, ad, bc, bd),\; \max(ac, ad, bc, bd)]
\end{aligned}$$

ここで積の式は、有限値の端点に対する通常の乗算に加え、無限端点には符号規則を適用する。区間演算では $0 \times (+\infty)=0 \times (-\infty)=0$ と定める（[Minéの区間演算の講義資料](https://www.di.ens.fr/~rival/semverif-2014/sem-10-ia.pdf)）。

区間解析では変数ごとの上下限を追跡し、計算した範囲が機械整数の安全範囲を超える場合に警告できる。ただし、特定のAriane 5入力から正確な区間を得るには、実装・入力範囲・数値モデルを含む解析設定が必要である。ここでは実測したAriane 5解析結果や実行時間を主張しない。

#### ② ワイドニング演算子（Widening Operator $\nabla$）でループ解析を有限回に収束させる

区間領域には1つ問題がある。たとえば次のループを考えよう。

```c
int main(void) {
    int x = 0;
    while (x < 1000000) {
        x = x + 1;
    }
    return 0;
}
```

これを素直に反復計算すると、
- 0回目：$I_0 = [0, 0]$
- 1回目：$I_1 = [0, 0] \sqcup^\# [1, 1] = [0, 1]$
- 2回目：$I_2 = [0, 2]$
- ……

となる。上限が $1{,}000{,}000$ のこの例でも、単純な反復では安定区間を得るまでに多くの解析ステップが必要になる。ワイドニング演算子は増大する区間をたとえば $+\infty$ へ拡張し、有限回で健全な過大近似に到達させる。ナローイングを使うとこの例でより精密な区間を得られる場合があるが、結果と反復回数は演算子や閾値、反復順序に依存する。一般に厳密な区間や決まった回数での収束が保証されるわけではない。

$$[a, b] \nabla [c, d] = \Big[\text{if } c < a \text{ then } -\infty \text{ else } a, \quad \text{if } d > b \text{ then } +\infty \text{ else } b\Big]$$

#### ③ 関係的抽象領域：八角形（Octagons）と凸多面体（Polyhedra）

区間領域は「非関係的（Non-relational）」であり、変数同士の相関関係を記憶できないという弱点がある。たとえば $x \in [0, 10]$ のとき、`y := x` を実行すると、区間領域では $x \in [0, 10], y \in [0, 10]$ となるため、直後に `z := x - y` を計算すると

$$z \in [0, 10] -^\# [0, 10] = [-10, 10]$$

と計算され、「実は常に $x = y$ なので $z = 0$ である」という情報が失われてしまう。これを解決するため、変数間の線形制約を追跡する関係的領域が開発された。

| 抽象領域（Abstract Domain） | 表現される数理的制約の形 | 変数間の関係 | 代表的な演算コスト（変数数 $n$） | 主な用途・特徴 |
| :--- | :--- | :--- | :--- | :--- |
| <strong>符号領域（Sign）</strong> | $x > 0, x = 0, x < 0$ | 非関係的 | $O(n)$ | 最速だが精度は極めて低い |
| <strong>区間領域（Intervals）</strong> | $l_i \le x_i \le u_i$ | 非関係的 | $O(n)$ | 配列境界や単純な範囲検査に高速・有効 |
| <strong>ゾーン / DBM（Zones）</strong> | $x_i - x_j \le c$ | 2変数差制約 | $O(n^3)$ | リアルタイムシステム・時間オートマトン |
| <strong><a href="https://mine.perso.lip6.fr/publi/article-mine-HOSC06.pdf">八角形領域（Octagons, Antoine Miné）</a></strong> | $\pm x_i \pm x_j \le c$ | 2変数加減制約 | 有理数・実数制約で $O(n^3)$ | 2変数の加減制約を追跡する。有理数・実数制約での閉包処理は $O(n^3)$、高精度な整数制約の処理では最悪 $O(n^4)$ となり得る |
| <strong><a href="https://doi.org/10.1016/j.entcs.2018.03.004">凸多面体領域（Polyhedra, Cousot & Halbwachs 1978）</a></strong> | $\sum_{i=1}^n a_i x_i \le c$ | 任意線形結合 | 最悪時は次元に対して指数的に増大し得る | 豊かな線形関係を表せるが計算コストが高い |

特にアントワーヌ・ミネ（Antoine Miné）が提案した<strong>八角形領域（Octagon Abstract Domain）</strong>は、$\pm x \pm y \le c$（2次元平面上で八角形の領域をなす）という制約を重み付き有向グラフの最短経路問題（Floyd-Warshall法。 $O(n^3)$ は有理数・実数制約の場合で、高精度な整数制約の処理では最悪 $O(n^4)$ となり得る）として効率的に管理でき、上記の `z := x - y` では、先に得た $x = y$ の関係を使って $z = 0$ を導ける。八角形領域の代表的な閉包処理は、有理数・実数制約では変数数 $n$ に対して $O(n^3)$ である。高精度な整数制約の処理では最悪 $O(n^4)$ となり得る。

### 4.4 航空ソフトウェアにおける Astrée：Airbus A340で確認された成果

ENSのチームが開発した静的解析器 <strong>Astrée</strong> は、対象とするCプログラムについて、定義された実行時エラー（RTE）がないことを証明するためのツールである。プロジェクトの公開記録によると、2003年11月、AstréeはAirbus A340の一次フライ・バイ・ワイヤ飛行制御ソフトウェア（13万2,000行のCコード）を全自動で解析し、実行時エラーがないことを証明した。解析には2.8 GHzの32ビットPCで1時間20分、メモリ300 MBを要した。この成果は、安全性が重要なリアクティブソフトウェアで誤警報ゼロを達成した最初の事例とされる。これは解析対象と仮定のもとで実行時エラーがないという結論であり、あらゆる種類のソフトウェア欠陥がないことを意味しない。Astréeは2004年以降、開発・試験中のA380電気飛行制御コードにも拡張された。 [Astréeプロジェクトの説明](https://www.astree.ens.fr/)

---

## 5. 対話的定理証明支援系（Coq / Rocq, Lean 4, Isabelle/HOL）と実用システムへの適用

### 5.1 カリー＝ハワード同型対応（Propositions as Types, Proofs as Programs）

コンパイラの意味保存やOSカーネルの仕様適合のような性質を形式化し、証明を対話的に構築するには、<strong>定理証明支援系（Interactive Theorem Provers / Proof Assistants）</strong>を利用できる。自動化されたタクティクなどが証明構築を支援する場合もある。

代表的なシステムには、現在<a href="https://rocq-prover.org/">Rocq Prover（旧称Coq）</a>、<a href="https://lean-lang.org/doc/reference/latest/">Lean 4</a>、<a href="https://isabelle.in.tum.de/">Isabelle/HOL</a>がある。

Coq/Rocqの中核言語は<strong>Calculus of Inductive Constructions（CIC）</strong>であり、Lean 4のカーネルは<strong>Calculus of Constructionsに帰納型などを加えた依存型理論</strong>を扱う。どちらもカリー＝ハワード対応により、型を命題、型を持つ項をその証明として表現する（<a href="https://rocq-prover.org/doc/V9.3.0/refman/language/cic.html">RocqのCIC仕様</a>、<a href="https://lean-lang.org/doc/reference/latest/Elaboration-and-Compilation/#the-kernel">Lean 4のカーネル仕様</a>）。

| 論理学（Logic）の概念 | プログラミング言語・型理論（Type Theory）の概念 |
| :--- | :--- |
| <strong>命題（Proposition）</strong> $P$ | <strong>型（Type）</strong> $T$ |
| <strong>命題 $P$ の証明（Proof）</strong> $p$ | <strong>型 $T$ を持つプログラム（項 / Term）</strong> $t : T$ |
| 含意 $P \implies Q$ | 関数型 $P \to Q$ |
| 連言 $P \land Q$ | 直積型（ペア型）$P \times Q$ |
| 全称量化 $\forall x : A,\; P(x)$ | 依存関数型（$\Pi$型）$\prod_{x:A} P(x)$ |
| 存在量化 $\exists x : A,\; P(x)$ | 依存直和型（$\Sigma$型）$\sum_{x:A} P(x)$ |
| <strong>「命題 $P$ が真であることを証明する」</strong> | <strong>「型 $P$ を持つ項 $t$ を構成し、型チェッカーで確認する」</strong> |

<a href="https://rocq-prover.org/">Coq/Rocq</a>と<a href="https://lean-lang.org/doc/reference/latest/">Lean</a>では、タクティクなどが作った証明項を小さな信頼済みカーネルが型検査する。<a href="https://isabelle.in.tum.de/">Isabelle/HOL</a>はLCF系の構成を採り、信頼された推論規則を通じて定理値を構築する。どちらも信頼する範囲を抑える設計だが、保証はカーネルや推論規則、論理体系、公理、定義、追加の仮定に依存する。検査されるのは形式化した命題であり、現実のシステムへの無条件な保証ではない。

### 5.2 CompCert Cコンパイラと seL4マイクロカーネルの検証事例

大規模な実用ソフトウェアに形式検証を適用した事例として、CompCert CコンパイラとseL4マイクロカーネルがよく知られている。

#### ① CompCert：意味保存を証明したCコンパイラ（Xavier Leroyほか）

いくらソースコード（C言語）の正しさをFrama-CやAstréeで証明したとしても、それを機械語（アセンブリ）に翻訳する<strong>コンパイラ（GCCやClangなど）自体にバグ（Miscompilation）</strong>があれば、生成された実行バイナリにはバグが混入してしまう。

INRIAの<strong>グザヴィエ・ルロワ（Xavier Leroy）</strong>らが開発する<strong>CompCert</strong>は、CompCert Cとして定義されたC言語の大きなサブセットから、複数の対象アーキテクチャ向けのアセンブリを生成する最適化コンパイラである。コンパイラの各段階と機械語生成について、Coq/Rocqで意味保存を形式証明している。保証の範囲は形式化されたソース・ターゲット意味論とコンパイラ実装に関するもので、実行環境全体の無欠陥を意味しない。[CompCertの開発文書](https://compcert.org/doc/)、[ユーザーマニュアル](https://compcert.org/man/manual001.html)

$$\text{定理（CompCert）}: \quad \forall S, C.\; \text{Compile}(S) = \text{OK}(C) \implies \forall B \in \text{Behaviors}(C),\; B \in \text{Behaviors}(S)$$
*（概略：コンパイルが成功したとき、生成コードの定義済みの振る舞いは、形式化されたソースプログラムの意味論が許す振る舞いに含まれる。すべての許容可能なソース側の振る舞いを生成コードが再現する、あるいはツールチェーン全体が無欠陥だという主張ではない。）*

2011年のCsmith研究では、3年間にわたるCコンパイラのランダムテストで、開発者に報告された未知のバグが325件を超えた。著者らは、当時テストしたコンパイラの中で、CsmithがCompCertの検証済みミドルエンドに誤コード生成を見つけられなかったと報告している。これは当時の版・受測範囲に対するテスト結果であり、形式証明の代わりでも、コンパイラのすべての部分やビルド環境についての一般保証でもない。[PLDI 2011論文の概要と資料](https://www.flux.utah.edu/paper/yang-pldi11/)

#### ② seL4：形式検証されたOSマイクロカーネル（Gerwin Klein et al., NICTA / UNSW, 2009）

もう一つの重要な成果が、NICTAとニューサウスウェールズ大学の研究者らによる <strong>seL4</strong> マイクロカーネルである。2009年の研究では、<strong>Isabelle/HOL</strong>を使い、検証対象となったC実装が抽象仕様に従うことを証明した。当時のカーネルは約8,700行のCと600行のアセンブリから成り、プロジェクトの記録ではCコード約7,500行がその証明の対象だった。アセンブリ、ブートコード、コンパイラ、ハードウェアの正しさは仮定されていた。その後、特定の構成・プラットフォームについてバイナリ正当性やセキュリティの証明が追加されているが、すべてのseL4ビルドに一律に当てはまるわけではない。 [seL4の証明統計](https://trustworthy.systems/projects/OLD/l4.verified/numbers)、[証明範囲の説明](https://sel4.org/Verification/proofs.html)

---

## 6. 形式検証の4大アプローチの総合比較と現代ソフトウェア工学への展望

ここまで解説してきた形式検証の4大アプローチの特徴、対象領域、強みと限界を一覧表にまとめよう。

| 検証アプローチ | 数理的基盤 | 代表的ツール・言語 | 自動化レベル | 主な検証対象・産業応用事例 | 強みとトレードオフ |
| :--- | :--- | :--- | :--- | :--- | :--- |
| <strong>1. 演繹的検証</strong><br>(Deductive Verification) | フロイド＝ホーア論理<br>最弱事前条件 ($\text{wp}$)<br>SMTソルバー (DPLL(T)) | <strong>Dafny</strong>, <strong>Frama-C</strong>,<br><strong><a href="https://docs.adacore.com/spark2014-docs/html/ug/en/introduction.html">SPARK Ada</a></strong>, <strong>Verus</strong> (Rust),<br><strong>Z3</strong>, <strong>CVC5</strong> | 半自動<br>（人間が不変条件を記述し、SMTがVCを自動証明） | 重要アルゴリズム、暗号実装、<br>航空管制（SPARK）、<br><a href="https://www.amazon.science/publications/formally-verified-cloud-scale-authorization">AWS AuthV2（Dafnyで検証）</a>、<a href="https://www.amazon.science/blog/how-we-built-cedar-with-automated-reasoning-and-differential-testing">Cedar</a>（Dafnyモデルの証明とRust実装との差分テスト） | 形式仕様に対する指定された機能的性質をコードについて証明できる。結論は仕様と仮定に依存し、ループ不変条件が必要になることが多い。 |
| <strong>2. モデル検査</strong><br>(Model Checking) | クリプキ構造 $M$<br>時相論理 (LTL / CTL)<br>ビュヒ・オートマトン / BDD | <strong>TLA+ (TLC)</strong>, <strong>SPIN</strong>,<br><strong>NuSMV / nuXmv</strong>,<br><strong>Alloy</strong>, <strong>CBMC</strong> | 有限状態モデルと検査する性質を指定した後の探索は自動化される（<a href="https://spinroot.com/spin/Man/Manual.html">SPIN公式マニュアル</a>） | 分散合意プロトコル（Paxos/Raft）、<br>AWS (S3, DynamoDB)、<br>CPU回路・キャッシュプロトコル | 解析したモデル内の反例トレースを生成できる。実装で起きるかはモデルとの対応に依存し、状態爆発が限界となる。 |
| <strong>3. 抽象解釈</strong><br>(Abstract Interpretation) | 完備束とガロア接続 $(\alpha, \gamma)$<br>不動点近似とワイドニング $\nabla$<br>区間・八角形・多面体領域 | <strong>Astrée</strong>, <strong>Polyspace</strong>,<br><strong>Infer</strong> (Meta),<br><strong>ikos</strong> (NASA) | 対象プログラムの指定性質を自動解析。結果や前提の確認が必要 | <strong>AstréeによるAirbus A340の飛行制御C解析</strong>、後年のA380解析、車載・組込みコード | 大規模コードの選択された安全性を解析できる。過大近似は誤警報を生むことがあり、結論はモデル化した性質に限られる。 |
| <strong>4. 対話的定理証明</strong><br>(Interactive Theorem Proving) | Coq/Rocq・Lean 4：Curry–Howard対応／依存型理論<br>Isabelle/HOL：高階論理（HOL）／LCF型推論 | <strong>Coq (Rocq)</strong>, <strong>Lean 4</strong>,<br><strong>Isabelle/HOL</strong>,<br><strong>Agda</strong>, <strong>F&#42;</strong> | 対話的（手動＋タクティクなどの自動化支援） | <strong>CompCert</strong>（検証済みCコンパイラ）、<br><strong>seL4</strong>（検証済みOSカーネル）、<br><a href="https://project-everest.github.io/record/">TLS 1.3の記録層（Project Everest）</a> | 幅広い性質を表現できる。Coq/RocqとLeanは小さな信頼済みカーネルで証明項を検査し、Isabelle/HOLはLCF系の信頼された推論規則を用いる。保証は形式化した命題と仮定の範囲に限られ、証明コストは高くなり得る。 |

### 結び：AI（LLM）による形式検証支援の可能性と限界

形式検証を導入する際の課題の一つは、仕様と証明を作成・保守するコストである。seL4の初期の機能正当性証明では、証明作業全体に約20人年を要したと報告されている。設計・文書化・実装・検証を含むプロジェクト全体では約25人年とされる。これらは当該プロジェクトの実績であり、他のソフトウェアに必要な人員や期間を直接予測する数値ではない。[seL4の証明統計](https://trustworthy.systems/projects/OLD/l4.verified/numbers)、[初期検証論文](https://sel4.systems/Research/pdfs/sel4-formal-verification-os-kernel.pdf) [2009 seL4 proof paper](https://trustworthy.systems/publications/nicta_full_text/3783.pdf)

大規模言語モデル（LLM）などのAIは、コード、ループ不変条件、Lean 4やCoqのタクティクといった候補を提案し、証明構築を支援できる。ただし、出力には誤りがあり得るため、実行や形式検証などによる独立した確認が必要であり、有用性は課題と検証手順に左右される。

形式検証ツールは、指定した仕様とモデルに対する検証条件を調べる。Coq/RocqとLeanは形式化された証明項を小さな信頼済みカーネルで検査し、Isabelle/HOLはLCF系の信頼された推論規則を通じて定理を構築する。SMTソルバーや静的解析器は対応範囲に応じて証明、反例、警告、`unknown`、タイムアウトを返す。成功した結果が裏付けるのは、ツールの信頼基盤・論理・公理・定義・仮定のもとで符号化された性質だけであり、AI支援も仕様や仮定、信頼基盤の確認に取って代わらない。

---

## 参考文献（References）

1. <strong>Dijkstra, E. W.</strong> (1970). *Notes on Structured Programming*. T.H. Report 70-WSK-03, Technological University Eindhoven.
2. <strong>Dijkstra, E. W.</strong> (1975). "Guarded commands, nondeterminacy and formal derivation of programs". *Communications of the ACM*, 18(8), 453–457.
3. <strong>Floyd, R. W.</strong> (1967). "Assigning meanings to programs". *Proceedings of Symposia in Applied Mathematics*, Vol. 19, 19–32.
4. <strong>Hoare, C. A. R.</strong> (1969). "An axiomatic basis for computer programming". *Communications of the ACM*, 12(10), 576–580.
5. <strong>Clarke, E. M., Emerson, E. A., & Sistla, A. P.</strong> (1986). "Automatic verification of finite-state concurrent systems using temporal logic specifications". *ACM Transactions on Programming Languages and Systems (TOPLAS)*, 8(2), 244–263.
6. <strong>Cousot, P., & Cousot, R.</strong> (1977). "Abstract interpretation: a unified lattice model for static analysis of programs by construction or approximation of fixpoints". *Proceedings of the 4th ACM SIGACT-SIGPLAN Symposium on Principles of Programming Languages (POPL)*, 238–252.
7. <strong>Newcombe, C., Rath, T., Zhang, F., Munteanu, B., Brooker, M., & Deardeuff, M.</strong> (2015). "How Amazon Web Services uses formal methods". *Communications of the ACM*, 58(4), 66–73.
8. <strong>Leroy, X.</strong> (2009). "Formal verification of a realistic compiler". *Communications of the ACM*, 52(7), 107–115.
9. <strong>Klein, G., Elphinstone, K., Heiser, G., Andronick, J., Cock, D., Derrin, P., ... & Winwood, S.</strong> (2009). "seL4: formal verification of an OS kernel". *Proceedings of the ACM SIGOPS 22nd Symposium on Operating Systems Principles (SOSP)*, 207–220.
10. <strong>Yang, X., Chen, Y., Eide, E., & Regehr, J.</strong> (2011). "Finding and understanding bugs in C compilers". *Proceedings of the 32nd ACM SIGPLAN Conference on Programming Language Design and Implementation (PLDI)*, 283–294. doi:10.1145/1993498.1993532; [publication and paper](https://www.flux.utah.edu/paper/yang-pldi11/).
11. <strong>De Moura, L., & Bjørner, N.</strong> (2008). "Z3: An efficient SMT solver". *Tools and Algorithms for the Construction and Analysis of Systems (TACAS)*, Lecture Notes in Computer Science 4963, 337–340. [doi:10.1007/978-3-540-78800-3_24](https://doi.org/10.1007/978-3-540-78800-3_24).
