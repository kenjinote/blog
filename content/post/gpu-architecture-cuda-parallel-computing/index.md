---
title: "GPUの超並列アーキテクチャとCUDA：SIMT・ワープ・Tensor Coreのしくみ"
description: "GPUのSM、ワープスケジューリング、Tensor Core、共有メモリが並列処理をどう支えるかを解説します。"
slug: "gpu-architecture-cuda-parallel-computing"
date: "2026-10-03T05:00:00+09:00"
categories: ["architecture", "technology"]
tags: ["gpu", "cuda", "parallel-computing", "hardware"]
image: "eyecatch.jpg"
---

# GPUの超並列アーキテクチャとCUDA：SIMT・ワープ・Tensor Coreのしくみ

現代の高度な計算科学、人工知能、深層学習（ディープラーニング）、そして高精細なコンピュータグラフィックスを支える根幹の技術、それがGPU（Graphics Processing Unit）です。本稿では、GPUのアーキテクチャとその上で動作する並列計算基盤であるCUDA（Compute Unified Device Architecture）の物理的、ハードウェア的な側面に深くメスを入れます。単なるプログラミングの文法ではなく、ハードウェアが「なぜそのように設計されているのか」「どのようにして極限の計算スループットを叩き出しているのか」を、ストリーミング・マルチプロセッサ（SM）、SIMT実行モデル、ワープスケジューリング、テンソルコア、そしてメモリ階層の観点から徹底的に解剖します。

## 第1章：CPUとGPUの設計思想の分岐点

### 1.1 低レイテンシ追求 vs 高スループット追求
CPUとGPUは一般に、レイテンシとスループットのバランスを異なる形で設計します。CPUは汎用処理でスレッド当たりの性能を高める傾向があり、GPUは多くの演算を並列に実行できる場合に高いスループットを目指します。これは大まかな傾向で、実際の設計はアーキテクチャ、製品、ワークロードによって異なります。

CPUは依存関係やメモリ待ちの影響を減らすため、分岐予測、アウトオブオーダー実行、キャッシュを利用することがあります。これらの資源の規模や実装は製品ごとに異なり、どのタスクでも単一スレッド性能が高くなることを保証するものではありません。

多数の要素にシェーディング演算を適用する処理など、グラフィックスのワークロードは歴史的にGPUの発展を後押ししました。現代のGPUにもキャッシュや制御回路があります。設計目標に応じて、これらの資源と並列実行の資源を配分しており、単純な演算器だけで構成されているわけではありません。
### 1.2 ダイ面積におけるキャッシュ・制御回路・ALUの配分比率
シリコンダイ（半導体チップ）の限られた面積（トランジスタ・バジェット）をどのように配分するかが、両者のアーキテクチャの違いを決定づけています。

- **CPUのダイ面積配分**: CPUのキャッシュや制御回路に使う面積は製品ごとに異なります。「どのCPUでもダイの半分以上を占める」と一般化できる根拠はありません。
- **GPUのダイ面積配分**: GPUはSM内の並列演算器に多くの面積を割きますが、キャッシュや制御回路も備えています。各要素の割合は世代や製品により異なり、「ダイの大部分がCUDAコア」と一律には言えません。NVIDIAはGPUをSM、L2キャッシュ、高帯域幅DRAMを含む構成として説明しています（[GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/dl-performance-gpu-background/)）。

GPUはキャッシュを使わずに遅延を隠すわけではありません。キャッシュを含むメモリ階層に加え、実行可能なワープをスケジュールして、別のワープの命令を発行することで待ち時間を隠せる場合があります。効果は常駐ワープ数や命令の依存関係などに左右され、占有率だけで性能は決まりません。[NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model)を参照してください。

## 第2章：SIMT実行モデルの本質

### 2.1 SIMDとSIMTの違い
並列処理の分類としてFlynnのタクソノミー（Flynn's taxonomy）がありますが、GPUの実行モデルはしばしばSIMD（Single Instruction, Multiple Data）と比較されます。CPUのベクタ拡張命令（AVXなど）は純粋なSIMDであり、1つの命令で複数のデータ（例えば256ビット幅のレジスタに格納された8個の32ビット浮動小数点数）を同時に処理します。SIMDでは、データの要素ごとに異なる分岐（if-else）を行うことは非常に困難です。 [Intelのベクトル化ガイド](https://www.intel.com/content/www/us/en/docs/opencl-sdk/developer-guide-processor-graphics/2019-4/vectorization-basics-for-intel-architecture.html)

一方、NVIDIAが提唱したCUDAの実行モデルは**SIMT（Single Instruction, Multiple Threads）**と呼ばれます。SIMTでは、複数の独立した「スレッド」がグループ（後述の「ワープ」）を形成し、同じ命令を共有して実行します。しかし、SIMDとは異なり、SIMTの各スレッドは**独立したレジスタ状態と命令アドレスカウンタ（プログラミングモデル上）**を持っています。これにより、プログラマはあたかも各スレッドが独立して動作しているかのようにコードを書くことができます。 これはプログラミングモデルの説明であり、物理的な命令実行の詳細はGPUアーキテクチャによって異なります。 [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html)

### 2.2 32スレッド単位の「ワープ（Warp）」
GPUは32スレッドのワープを実行単位として扱います。ワープスケジューラは実行可能なワープを選び、共通の命令を有効なレーンに発行します。各レーンは異なるデータを処理しますが、物理的な実行幅や同時性はアーキテクチャに依存します。
**Reference:** [NVIDIA CUDA Programming Guide: SIMT execution model](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model).
### 2.3 ワープダイバージェンス（分岐不一致）の物理的ペナルティ

CUDAのSIMTモデルでは、ワープのアクティブなレーンに共通の命令が発行されます。ワープ内で分岐先が異なる場合、必要なパスごとに該当レーンを有効にして命令を実行し、そのパスにいないレーンは無効になります。コンパイラが条件分岐を述語実行などに変換する場合もあり、実際の命令列はコードやアーキテクチャによって異なります。

分岐不一致はレーン利用率を下げたり、実行命令を増やしたりすることがあります。影響はパスの長さ、参加するスレッド、生成された命令列などに依存し、32通りの分岐がカーネル全体を必ず32倍遅くするわけではありません。プロファイルで影響を確認してから最適化します。[NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#branching-and-divergence)を参照してください。

## 第3章：ストリーミング・マルチプロセッサ（SM）のハードウェア解剖

GPUは、多数の**ストリーミング・マルチプロセッサ（SM: Streaming Multiprocessor）**の集合体として構成されています。SMこそが、GPUの真の計算エンジンです。最新のアーキテクチャ（例：Hopper H100）では、1つのGPUダイに100個以上のSMが搭載されています。 NVIDIAのH100アーキテクチャ資料では、H100 SXM5は132 SM、H100 PCIeは114 SMとされています。 [NVIDIA H100 GPU Architecture Whitepaper](https://resources.nvidia.com/en-us-hopper-architecture)

### 3.1 SM内部のパイプライン構成
SMのサブパーティション数や構成はGPUアーキテクチャによって異なります。ワープスケジューラとディスパッチユニットが、ワープの命令を実行ユニットへ発行します。

**Reference:** [NVIDIA Inside Pascal](https://developer.nvidia.com/blog/inside-pascal/).

- **ワープスケジューラ（Warp Scheduler）**: 次の命令を実行できるワープを選んで命令を発行します。ワープの実行コンテキストは存続中SM上に保持されるため、ワープ切替で状態をメモリに退避・復元するコストはありません。別の実行可能なワープを選ぶことで待ち時間を隠せる場合がありますが、実行可能ワープ数や命令依存などに左右され、レイテンシを常に隠せるわけではありません（[NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#hardware-multithreading)）。
- **ディスパッチユニット（Dispatch Unit）**: スケジュールされたワープに対して命令を発行します。
- **CUDAコア（INT32 / FP32 / FP64 ALU）**: 実際の整数演算や浮動小数点演算を行うユニットです。
- **ロード/ストアユニット（LD/ST Unit）**: メモリへの読み書きを担当します。
- **スペシャルファンクションユニット（SFU）**: sin, cos, exp, 逆数などの超越関数を高速に計算する専用ハードウェアです。

演算パイプラインの構成と命令レイテンシはGPUアーキテクチャや命令によって異なります。CUDAのガイドも演算スループットをCompute Capabilityごとに示しています。実行可能な別ワープから命令を発行すると待ち時間を隠せる場合がありますが、パイプラインが常に満杯になる保証はありません。[NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#throughput-of-native-arithmetic-instructions)を参照してください。

### 3.2 巨大なレジスタファイルとレジスタプレッシャー
SMにはスレッドごとの値を保持するレジスタファイルがあります。容量はGPUアーキテクチャごとに異なり、SM上のスレッド間で共有される有限の資源です。コンパイラが各スレッドのレジスタ使用量を決め、同時に常駐できるブロックやワープ数に影響します。

ワープの実行コンテキスト（プログラムカウンタやレジスタなど）はワープの存続中SM上に保持されるため、ワープ切り替えのたびに状態をメモリへ退避・復元する必要はありません。スレッド当たりのレジスタ使用量が増えると、同時に常駐できるワープ数が減ることがあります。必要なレジスタが割り当て量を超えると、コンパイラが値をローカルメモリへスピルし、追加のメモリアクセスが性能に影響する場合があります。
ここで「ローカル」とはスレッドごとの論理的なスコープを指し、SM内の物理的なオンチップ領域を意味しません。ローカルメモリは実際にはデバイスメモリ上にあり、アクセスコストはアクセスパターンやキャッシュ動作に左右されます。[CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#local-memory)を参照してください。
### 3.3 共有メモリ（Shared Memory）とバンク衝突
共有メモリは、スレッドブロック内（対応する構成ではクラスター内）でデータを共有・再利用するためのプログラマ管理型オンチップメモリです。対応するGPUではL1と共有メモリが統合データキャッシュ資源を共有し、割り当て可能な容量はアーキテクチャやカーネル設定によって異なります。

共有メモリの物理的構造は**メモリバンク（Memory Banks）**と呼ばれる複数の独立したモジュール（通常32個）に分割されています。連続する32ビットのアドレスは、異なるバンクにインターリーブ（割り当て）されます。

ワープ内のアクセスが異なるバンクに分かれると、バンク衝突による直列化を避けて処理できます。ただし、衝突がないことは命令全体が1サイクルで完了することを意味しません。アクセス幅や要求形状、GPU世代によって挙動は異なります。
同じバンク内の異なるアドレスへのアクセスは直列化され、バンク衝突となります。影響は要求の形やアクセス内容によって変わり、ウェイ数をそのままアクセス時間の倍率とみなすことはできません。行列転置など一部のパターンではパディングで競合を減らせますが、必要性は実際のアクセスパターンとプロファイルを見て判断します。

[CUDA Programming Guide: Shared Memory Access Patterns](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#shared-memory-access-patterns)
## 第4章：テンソルコア（Tensor Core）の積和演算パイプライン

Tensor CoreはVoltaアーキテクチャで導入され、対応する行列積演算を高速化します。その後の世代では対応するデータ形式や演算が拡張されました。多くのAI・深層学習ワークロードで使われますが、すべての処理がTensor Coreを利用するわけではありません。詳細は[NVIDIA Turing Tuning Guide](https://docs.nvidia.com/cuda/turing-tuning-guide/)を参照してください。
[NVIDIA Volta Architecture Whitepaper](https://images.nvidia.com/content/volta-architecture/pdf/volta-architecture-whitepaper.pdf)
### 4.1 行列積和演算（MMA）のハードウェア実装
ニューラルネットワークのワークロードでは、重み行列や活性化行列を使う行列積（GEMM）がよく現れます。行列積和演算の例は $D = A \times B + C$ で、AとBは次元が適合する行列、Cは累積行列、Dは結果行列です。

Tensor Coreは、対応するデータ形式と行列フラグメントを用いた積和演算（MMA）を高速化する専用ハードウェアです。対応する形状やデータ形式はアーキテクチャとAPIによって異なります。タイルの寸法から「4×4や16×16の演算が1サイクルで完了する」とは言えません。詳細は[NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/)を参照してください。
Tensor Coreは専用の演算器で積和を並列実行しますが、物理的な乗算器の個数や加算回路の構成は製品・世代で異なります。また、MMA命令のアキュムレータはレジスタ上のフラグメントとして扱われます。「中間結果をレジスタに書き戻さない」と一律には言えません。命令とフラグメントの仕様は[NVIDIA PTX ISA](https://docs.nvidia.com/cuda/parallel-thread-execution/)を参照してください。

### 4.2 Mixed-Precision（混合精度）の極意
Tensor Coreで使える入力形式・積和演算・アキュムレータの組み合わせは、GPU世代や命令/APIによって異なります。すべてのGPUで同じ形式が使えるわけではありません。
FP16とBF16は学習でよく使われる形式です。BF16はFP32と同じ8ビットの指数部を持ち、仮数部が短いため、FP16より広いダイナミックレンジを扱えますが、勾配消失を防ぐ保証にはなりません。
FP8、INT8、INT4などは対応する世代・命令で利用できます。低精度化はデータ量を減らし理論スループットを高める場合がありますが、精度や実際の速度は量子化・スケーリング、モデル、カーネルに依存します。例としてHopperのFP8 Tensor CoreはFP8入力とFP16またはFP32の累積をサポートします（[NVIDIA Hopper Architecture](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)）。

## 第5章：CUDAメモリ階層と最適化技法

GPUの高い演算能力を生かすには、データ供給も重要です。メモリ帯域やレイテンシがボトルネックになる処理もありますが、最適化対象はワークロードによって異なります。まずプロファイリングで制約を特定します（[NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#performance-metrics)）。
Tensor Coreで使える入力形式・積和演算・アキュムレータの組み合わせは、GPU世代や命令/APIによって異なります。すべてのGPUで同じ形式が使えるわけではありません。
FP16とBF16は学習でよく使われる形式です。BF16はFP32と同じ8ビットの指数部を持ち、仮数部が短いため、FP16より広いダイナミックレンジを扱えますが、勾配消失を防ぐ保証にはなりません。
FP8、INT8、INT4などは対応する世代・命令で利用できます。低精度化はデータ量を減らし理論スループットを高める場合がありますが、精度や実際の速度は量子化・スケーリング、モデル、カーネルに依存します。例としてHopperのFP8 Tensor CoreはFP8入力とFP16またはFP32の累積をサポートします（[NVIDIA Hopper Architecture](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)）。
### 5.1 グローバルメモリのコアレッシングアクセス
グローバルメモリはGPUに接続されたDRAM（HBMやGDDRなど）です。容量、帯域幅、レイテンシは製品やアクセス条件により異なり、オンチップメモリよりアクセスコストが高くなる場合があります。

複数スレッドが近接したアドレスへアクセスする場合、コアレッシングはメモリ取引数を抑えるための重要な最適化項目です。適用できるか、効果があるかはアクセス形状とプロファイルで判断します。
グローバルメモリのコアレッシングはGPU世代やアクセス形状に依存します。NVIDIAの現行ガイドでは、Compute Capability 6.0以降、整列した配列からワープ内の32スレッドが隣接する32-bit値を読む例は、4つの32-byte取引で処理されます。アドレスのずれや非参加スレッドで取引数は変わるため、常に1回の取引になるわけではありません。[NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#coalesced-access-to-global-memory)を参照してください。

アクセスがワープ内でまとまらない場合、必要なメモリ取引が増えて有効帯域幅が下がることがあります。影響はアラインメント、アクセス形状、GPU世代によって異なり、固定の低下率では表せません。

### 5.2 CUDA C++コード例：行列転置の最適化と共有メモリ

これは共有メモリを用いる転置カーネル例です。`TILE_DIM=32`、`BLOCK_ROWS=8`、ブロック寸法`(32,8)`を前提とし、グリッド寸法は`(ceil(width/TILE_DIM), ceil(height/TILE_DIM))`です。ホスト側の起動コードは省略しています。タイル内のアクセスを整える例ですが、性能向上を保証しません。対象の行列サイズとGPUで測定してください。

```cpp
// 共有メモリを用いた最適化された行列転置カーネル
// TILE_DIM = 32, BLOCK_ROWS = 8 に設定
constexpr int TILE_DIM = 32;
constexpr int BLOCK_ROWS = 8;
__global__ void transposeSharedOptimized(float *odata, const float *idata, int width, int height) {
    // この32-bit float転置パターンの列読み出しでバンク衝突を避けるため、行幅を1要素分増やす
    __shared__ float tile[TILE_DIM][TILE_DIM + 1];

    // 入力行列上のグローバルインデックス（読み込み用）
    int xIndex = blockIdx.x * TILE_DIM + threadIdx.x;
    int yIndex = blockIdx.y * TILE_DIM + threadIdx.y;

    // 出力行列上のグローバルインデックス（書き込み用）
    // ブロック座標を交換し、転置先タイルの出力座標を計算します。
    int xIndex_out = blockIdx.y * TILE_DIM + threadIdx.x;
    int yIndex_out = blockIdx.x * TILE_DIM + threadIdx.y;

    // 1. グローバルメモリから共有メモリへの読み込み（コアレスド・アクセス）
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex < width && (yIndex + j) < height) {
            // スレッドは連続したアドレスを読み込む
            tile[threadIdx.y + j][threadIdx.x] = idata[(yIndex + j) * width + xIndex];
        }
    }

    // ブロック内の全スレッドの読み込み完了を同期
    __syncthreads();

    // 2. 共有メモリからグローバルメモリへの書き込み（コアレスド・アクセス）
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex_out < height && (yIndex_out + j) < width) {
            // 共有メモリからは転置された位置から読み出す。
            // このタイル形状とアクセスパターンに対する説明であり、他のアクセスでも衝突しない保証ではない
            odata[(yIndex_out + j) * height + xIndex_out] = tile[threadIdx.x][threadIdx.y + j];
        }
    }
}
```

このコードのポイントは3つです。
**入力の読み込み**: 1行のタイル内では`threadIdx.x`に沿って隣接するfloatを読みます。端のタイルでは条件により一部レーンが読み込みを行わず、取引数は配置やアラインメントにも依存します。
**出力の書き込み**: ブロック座標を交換し、`threadIdx.x`に沿って出力先の隣接要素を書きます。端のタイルでは一部レーンが無効になり、実際の取引数はアラインメントなどに左右されます。
**共有メモリのパディング**: `TILE_DIM+1`の行幅により、この32-bit float転置パターンでは列読み出しのバンク衝突を避けます。これはこのタイル形状とバンク配置に対する説明であり、任意のアクセスで衝突をなくす保証ではありません。

[NVIDIA CUDA C++ Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/)
### 5.3 キャッシュ階層と特殊なメモリ
- **L1/L2キャッシュポリシー**: PTXのキャッシュ演算子は、命令に応じたキャッシュ動作のヒントです。例えば、`.cg` はグローバルメモリへのアクセスでL1を迂回してL2側にキャッシュし、`.cs` はストリーミング向けの置換ヒントを示します。これらは「一度だけ使うデータならL2を迂回する」という一般則ではありません。詳細はNVIDIAの[PTX ISA キャッシュ演算子](https://docs.nvidia.com/cuda/parallel-thread-execution/#cache-operators)を参照してください。
- **テクスチャ／サーフェスメモリとコンスタントメモリ**: テクスチャ／サーフェスメモリの読み出しはテクスチャキャッシュを使い、2D空間局所性を活用できます。キャッシュヒットはDRAM帯域の需要を減らしますが、取得レイテンシを必ず短縮するとは限りません。コンスタントメモリでは、ワープ内の複数スレッドが同じアドレスを読む場合に効率よく処理できます。異なるアドレスへの要求は分割され、スループットが下がることがあります。[NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/)。

## 第6章：ディープラーニング時代におけるGPUの未来

単一のGPUの性能向上だけでなく、システム全体としてのスケーリングが現在の計算科学のフロンティアです。

### 6.1 NVLinkとNVSwitchによる超高速相互接続
大規模LLMの重み、実行時のアクティベーションやKVキャッシュは、モデルや精度、バッチサイズ、コンテキスト長によっては単一GPUのメモリに収まらないことがあります。モデル並列化（テンソル並列・パイプライン並列など）は複数GPUへ処理を分ける方法の一つです。通信量と必要帯域は並列化方式やワークロードによって異なり、すべての構成で毎秒テラバイト級の通信が必要なわけではありません。
GPU間通信には、NVIDIAのNVLinkとNVSwitchを使う構成があります。8基のGPUを搭載するHGXシステムでは、NVSwitchにより各GPU間のノンブロッキング通信が可能です。H100世代のNVLink Switch Systemでは最大256基のH100 GPUを接続する構成が示されています。これは相互接続ファブリックであり、GPU群が文字どおり1基のGPUになるわけではありません。 [NVIDIA HGX NVLink/NVSwitch](https://developer.nvidia.com/blog/nvidia-nvlink-and-nvidia-nvswitch-supercharge-large-language-model-inference/); [H100-generation NVLink Switch System](https://developer.nvidia.com/blog/?p=53977).
### 6.2 Transformer EngineとFP8のエコシステム
Transformer Engineは、FP8の量子化・計算に使うスケーリング方式を提供し、HopperのTensor Coreを使うFP8ワークロードを支援します。方式には現在のテンソル値を使うものや、過去の最大絶対値（amax）履歴からスケールを決める遅延方式があります。利用形式や精度・速度の影響はレシピ、モデル、ハードウェアに依存するため、精度を保証するものではなく、実際のワークロードで評価します。

### 6.3 GPUクラスタのスケーリング法則と将来展望
OpenAIらが提案したスケーリング則は、言語モデルの損失とモデル規模・データ量・学習計算量の経験的な関係を記述したものです。パラメータ数や計算量を増やせばAIの能力が際限なく向上するという保証ではありません。GPUクラスタでは多数の独立したGPUを相互接続し、分散ソフトウェアで協調させます。クラスタ全体が文字どおり1基のGPUになるわけではありません。 [OpenAI empirical scaling-law study](https://openai.com/index/scaling-laws-for-neural-language-models/).
光インターコネクトやCPOは開発が続いており、導入時期や範囲は製品・システム設計によって異なります。HBMはGPUに接続されたDRAMで、オンチップキャッシュとはメモリ階層上の役割が異なります。実際の構成は製品世代や用途により異なります。[NVIDIA GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/pdf/GPU-Performance-Background-User-Guide.pdf); [NVIDIA co-packaged optics](https://developer.nvidia.com/blog/how-industry-collaboration-fosters-nvidia-co-packaged-optics/).
## 【追加論考】GPUにおけるスケジューリングとオキュパンシーの数理的分析

現代の高度な計算科学、人工知能、深層学習（ディープラーニング）、そして高精細なコンピュータグラフィックスを支える根幹の技術、それがグラフィックス演算プロセッサ（Graphics Processing Unit）です。本稿では、グラフィックス演算プロセッサのアーキテクチャとその上で動作する並列計算基盤であるCUDA（Compute Unified Device Architecture）の物理的、ハードウェア的な側面に深くメスを入れます。単なるプログラミングの文法ではなく、ハードウェアが「なぜそのように設計されているのか」「どのようにして極限の計算スループットを叩き出しているのか」を、ストリーミング・マルチプロセッサ（SM）、SIMT実行モデル、ワープスケジューリング、テンソルコア、そしてメモリ階層の観点から徹底的に解剖します。

$$
\mathrm{Occupancy} = \frac{\text{active warps per SM}}{\text{maximum supported active warps per SM}}
$$

常駐数はレジスタや共有メモリなどの資源上限とアーキテクチャに制約されます。占有率の上昇が性能向上を保証するわけではなく、レイテンシを隠す助けになるかはワークロード次第です。実測と[NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#occupancy)を使って評価します。
## 追補第1章の補足：汎用演算プロセッサとグラフィックス演算プロセッサの設計思想の分岐点

### 1.1 低レイテンシ追求 vs 高スループット追求
CPUとGPUは一般に、レイテンシとスループットのバランスを異なる形で設計します。CPUは汎用処理でスレッド当たりの性能を高める傾向があり、GPUは多くの演算を並列に実行できる場合に高いスループットを目指します。これは大まかな傾向で、実際の設計はアーキテクチャ、製品、ワークロードによって異なります。

CPUは依存関係やメモリ待ちの影響を減らすため、分岐予測、アウトオブオーダー実行、キャッシュを利用することがあります。これらの資源の規模や実装は製品ごとに異なり、どのタスクでも単一スレッド性能が高くなることを保証するものではありません。

多数の要素にシェーディング演算を適用する処理など、グラフィックスのワークロードは歴史的にGPUの発展を後押ししました。現代のGPUにもキャッシュや制御回路があります。設計目標に応じて、これらの資源と並列実行の資源を配分しており、単純な演算器だけで構成されているわけではありません。
### 1.2 ダイ面積におけるキャッシュ・制御回路・ALUの配分比率
シリコンダイ（半導体チップ）の限られた面積（トランジスタ・バジェット）をどのように配分するかが、両者のアーキテクチャの違いを決定づけています。

- **CPUのダイ面積配分**: CPUのキャッシュや制御回路に使う面積は製品ごとに異なります。「どのCPUでもダイの半分以上を占める」と一般化できる根拠はありません。
- **GPUのダイ面積配分**: GPUはSM内の並列演算器に多くの面積を割きますが、キャッシュや制御回路も備えています。各要素の割合は世代や製品により異なり、「ダイの大部分がCUDAコア」と一律には言えません。NVIDIAはGPUをSM、L2キャッシュ、高帯域幅DRAMを含む構成として説明しています（[GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/dl-performance-gpu-background/)）。

GPUはキャッシュを使わずに遅延を隠すわけではありません。キャッシュを含むメモリ階層に加え、実行可能なワープをスケジュールして、別のワープの命令を発行することで待ち時間を隠せる場合があります。効果は常駐ワープ数や命令の依存関係などに左右され、占有率だけで性能は決まりません。[NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model)を参照してください。

## 追補第2章の補足：SIMT実行モデルの本質

### 2.1 SIMDとSIMTの違い
並列処理の分類としてFlynnのタクソノミー（Flynn's taxonomy）がありますが、GPUの実行モデルはしばしばSIMD（Single Instruction, Multiple Data）と比較されます。CPUのベクタ拡張命令（AVXなど）は純粋なSIMDであり、1つの命令で複数のデータ（例えば256ビット幅のレジスタに格納された8個の32ビット浮動小数点数）を同時に処理します。SIMDでは、データの要素ごとに異なる分岐（if-else）を行うことは非常に困難です。 [Intelのベクトル化ガイド](https://www.intel.com/content/www/us/en/docs/opencl-sdk/developer-guide-processor-graphics/2019-4/vectorization-basics-for-intel-architecture.html)

一方、NVIDIAが提唱したCUDAの実行モデルは**SIMT（Single Instruction, Multiple Threads）**と呼ばれます。SIMTでは、複数の独立した「スレッド」がグループ（後述の「ワープ」）を形成し、同じ命令を共有して実行します。しかし、SIMDとは異なり、SIMTの各スレッドは**独立したレジスタ状態と命令アドレスカウンタ（プログラミングモデル上）**を持っています。これにより、プログラマはあたかも各スレッドが独立して動作しているかのようにコードを書くことができます。 これはプログラミングモデルの説明であり、物理的な命令実行の詳細はGPUアーキテクチャによって異なります。 [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html)

### 2.2 32スレッド単位の「ワープ（Warp）」
GPUは32スレッドのワープを実行単位として扱います。ワープスケジューラは実行可能なワープを選び、共通の命令を有効なレーンに発行します。各レーンは異なるデータを処理しますが、物理的な実行幅や同時性はアーキテクチャに依存します。
**Reference:** [NVIDIA CUDA Programming Guide: SIMT execution model](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model).
### 2.3 ワープダイバージェンス（分岐不一致）の物理的ペナルティ

CUDAのSIMTモデルでは、ワープのアクティブなレーンに共通の命令が発行されます。ワープ内で分岐先が異なる場合、必要なパスごとに該当レーンを有効にして命令を実行し、そのパスにいないレーンは無効になります。コンパイラが条件分岐を述語実行などに変換する場合もあり、実際の命令列はコードやアーキテクチャによって異なります。

分岐不一致はレーン利用率を下げたり、実行命令を増やしたりすることがあります。影響はパスの長さ、参加するスレッド、生成された命令列などに依存し、32通りの分岐がカーネル全体を必ず32倍遅くするわけではありません。プロファイルで影響を確認してから最適化します。[NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#branching-and-divergence)を参照してください。

## 追補第3章の補足：ストリーミング・マルチプロセッサ（SM）のハードウェア解剖

グラフィックス演算プロセッサは、多数の**ストリーミング・マルチプロセッサ（SM: Streaming Multiprocessor）**の集合体として構成されています。SMこそが、グラフィックス演算プロセッサの真の計算エンジンです。最新のアーキテクチャ（例：Hopper H100）では、1つのグラフィックス演算プロセッサダイに100個以上のSMが搭載されています。 NVIDIAのH100アーキテクチャ資料では、H100 SXM5は132 SM、H100 PCIeは114 SMとされています。 [NVIDIA H100 GPU Architecture Whitepaper](https://resources.nvidia.com/en-us-hopper-architecture)

### 3.1 SM内部のパイプライン構成
SMのサブパーティション数や構成はGPUアーキテクチャによって異なります。ワープスケジューラとディスパッチユニットが、ワープの命令を実行ユニットへ発行します。

**Reference:** [NVIDIA Inside Pascal](https://developer.nvidia.com/blog/inside-pascal/).

- **ワープスケジューラ（Warp Scheduler）**: 次の命令を実行できるワープを選んで命令を発行します。ワープの実行コンテキストは存続中SM上に保持されるため、ワープ切替で状態をメモリに退避・復元するコストはありません。別の実行可能なワープを選ぶことで待ち時間を隠せる場合がありますが、実行可能ワープ数や命令依存などに左右され、レイテンシを常に隠せるわけではありません（[NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#hardware-multithreading)）。
- **ディスパッチユニット（Dispatch Unit）**: スケジュールされたワープに対して命令を発行します。
- **CUDAコア（INT32 / FP32 / FP64 ALU）**: 実際の整数演算や浮動小数点演算を行うユニットです。
- **ロード/ストアユニット（LD/ST Unit）**: メモリへの読み書きを担当します。
- **スペシャルファンクションユニット（SFU）**: sin, cos, exp, 逆数などの超越関数を高速に計算する専用ハードウェアです。

演算パイプラインの構成と命令レイテンシはGPUアーキテクチャや命令によって異なります。CUDAのガイドも演算スループットをCompute Capabilityごとに示しています。実行可能な別ワープから命令を発行すると待ち時間を隠せる場合がありますが、パイプラインが常に満杯になる保証はありません。[NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#throughput-of-native-arithmetic-instructions)を参照してください。

### 3.2 巨大なレジスタファイルとレジスタプレッシャー
SMにはスレッドごとの値を保持するレジスタファイルがあります。容量はGPUアーキテクチャごとに異なり、SM上のスレッド間で共有される有限の資源です。コンパイラが各スレッドのレジスタ使用量を決め、同時に常駐できるブロックやワープ数に影響します。

ワープの実行コンテキスト（プログラムカウンタやレジスタなど）はワープの存続中SM上に保持されるため、ワープ切り替えのたびに状態をメモリへ退避・復元する必要はありません。スレッド当たりのレジスタ使用量が増えると、同時に常駐できるワープ数が減ることがあります。必要なレジスタが割り当て量を超えると、コンパイラが値をローカルメモリへスピルし、追加のメモリアクセスが性能に影響する場合があります。
ここで「ローカル」とはスレッドごとの論理的なスコープを指し、SM内の物理的なオンチップ領域を意味しません。ローカルメモリは実際にはデバイスメモリ上にあり、アクセスコストはアクセスパターンやキャッシュ動作に左右されます。[CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#local-memory)を参照してください。
### 3.3 共有メモリ（Shared Memory）とバンク衝突
共有メモリは、スレッドブロック内（対応する構成ではクラスター内）でデータを共有・再利用するためのプログラマ管理型オンチップメモリです。対応するGPUではL1と共有メモリが統合データキャッシュ資源を共有し、割り当て可能な容量はアーキテクチャやカーネル設定によって異なります。

共有メモリの物理的構造は**メモリバンク（Memory Banks）**と呼ばれる複数の独立したモジュール（通常32個）に分割されています。連続する32ビットのアドレスは、異なるバンクにインターリーブ（割り当て）されます。

ワープ内のアクセスが異なるバンクに分かれると、バンク衝突による直列化を避けて処理できます。ただし、衝突がないことは命令全体が1サイクルで完了することを意味しません。アクセス幅や要求形状、GPU世代によって挙動は異なります。
同じバンク内の異なるアドレスへのアクセスは直列化され、バンク衝突となります。影響は要求の形やアクセス内容によって変わり、ウェイ数をそのままアクセス時間の倍率とみなすことはできません。行列転置など一部のパターンではパディングで競合を減らせますが、必要性は実際のアクセスパターンとプロファイルを見て判断します。

[CUDA Programming Guide: Shared Memory Access Patterns](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#shared-memory-access-patterns)
## 追補第4章の補足：テンソルコア（Tensor Core）の積和演算パイプライン

Tensor CoreはVoltaアーキテクチャで導入され、対応する行列積演算を高速化します。その後の世代では対応するデータ形式や演算が拡張されました。多くのAI・深層学習ワークロードで使われますが、すべての処理がTensor Coreを利用するわけではありません。詳細は[NVIDIA Turing Tuning Guide](https://docs.nvidia.com/cuda/turing-tuning-guide/)を参照してください。
[NVIDIA Volta Architecture Whitepaper](https://images.nvidia.com/content/volta-architecture/pdf/volta-architecture-whitepaper.pdf)

れますが、すべての処理がTensor Coreを利用するわけではありません。詳細は[NVIDIA Turing Tuning Guide](https://docs.nvidia.com/cuda/turing-tuning-guide/)を参照してください。
### 4.1 行列積和演算（MMA）のハードウェア実装
ニューラルネットワークのワークロードでは、重み行列や活性化行列を使う行列積（GEMM）がよく現れます。行列積和演算の例は $D = A \times B + C$ で、AとBは次元が適合する行列、Cは累積行列、Dは結果行列です。

Tensor Coreは、対応するデータ形式と行列フラグメントを用いた積和演算（MMA）を高速化する専用ハードウェアです。対応する形状やデータ形式はアーキテクチャとAPIによって異なります。タイルの寸法から「4×4や16×16の演算が1サイクルで完了する」とは言えません。詳細は[NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/)を参照してください。
Tensor Coreは専用の演算器で積和を並列実行しますが、物理的な乗算器の個数や加算回路の構成は製品・世代で異なります。また、MMA命令のアキュムレータはレジスタ上のフラグメントとして扱われます。「中間結果をレジスタに書き戻さない」と一律には言えません。命令とフラグメントの仕様は[NVIDIA PTX ISA](https://docs.nvidia.com/cuda/parallel-thread-execution/)を参照してください。

### 4.2 Mixed-Precision（混合精度）の極意
Tensor Coreで使える入力形式・積和演算・アキュムレータの組み合わせは、GPU世代や命令/APIによって異なります。すべてのGPUで同じ形式が使えるわけではありません。
FP16とBF16は学習でよく使われる形式です。BF16はFP32と同じ8ビットの指数部を持ち、仮数部が短いため、FP16より広いダイナミックレンジを扱えますが、勾配消失を防ぐ保証にはなりません。
FP8、INT8、INT4などは対応する世代・命令で利用できます。低精度化はデータ量を減らし理論スループットを高める場合がありますが、精度や実際の速度は量子化・スケーリング、モデル、カーネルに依存します。例としてHopperのFP8 Tensor CoreはFP8入力とFP16またはFP32の累積をサポートします（[NVIDIA Hopper Architecture](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)）。

## 追補第5章の補足：CUDAメモリ階層と最適化技法

GPUの高い演算能力を生かすには、データ供給も重要です。メモリ帯域やレイテンシがボトルネックになる処理もありますが、最適化対象はワークロードによって異なります。まずプロファイリングで制約を特定します（[NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#performance-metrics)）。

### 5.1 グローバルメモリのコアレッシングアクセス
グローバルメモリはGPUに接続されたDRAM（HBMやGDDRなど）です。容量、帯域幅、レイテンシは製品やアクセス条件により異なり、オンチップメモリよりアクセスコストが高くなる場合があります。

複数スレッドが近接したアドレスへアクセスする場合、コアレッシングはメモリ取引数を抑えるための重要な最適化項目です。適用できるか、効果があるかはアクセス形状とプロファイルで判断します。
グローバルメモリのコアレッシングはGPU世代やアクセス形状に依存します。NVIDIAの現行ガイドでは、Compute Capability 6.0以降、整列した配列からワープ内の32スレッドが隣接する32-bit値を読む例は、4つの32-byte取引で処理されます。アドレスのずれや非参加スレッドで取引数は変わるため、常に1回の取引になるわけではありません。[NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#coalesced-access-to-global-memory)を参照してください。

アクセスがワープ内でまとまらない場合、必要なメモリ取引が増えて有効帯域幅が下がることがあります。影響はアラインメント、アクセス形状、GPU世代によって異なり、固定の低下率では表せません。

### 5.2 CUDA C++コード例：行列転置の最適化と共有メモリ

これは共有メモリを用いる転置カーネル例です。`TILE_DIM=32`、`BLOCK_ROWS=8`、ブロック寸法`(32,8)`を前提とし、グリッド寸法は`(ceil(width/TILE_DIM), ceil(height/TILE_DIM))`です。ホスト側の起動コードは省略しています。タイル内のアクセスを整える例ですが、性能向上を保証しません。対象の行列サイズとGPUで測定してください。

```cpp
// 共有メモリを用いた最適化された行列転置カーネル
// TILE_DIM = 32, BLOCK_ROWS = 8 に設定
constexpr int TILE_DIM = 32;
constexpr int BLOCK_ROWS = 8;
__global__ void transposeSharedOptimized(float *odata, const float *idata, int width, int height) {
    // この32-bit float転置パターンの列読み出しでバンク衝突を避けるため、行幅を1要素分増やす
    __shared__ float tile[TILE_DIM][TILE_DIM + 1];

    // 入力行列上のグローバルインデックス（読み込み用）
    int xIndex = blockIdx.x * TILE_DIM + threadIdx.x;
    int yIndex = blockIdx.y * TILE_DIM + threadIdx.y;

    // 出力行列上のグローバルインデックス（書き込み用）
    // ブロック座標を交換し、転置先タイルの出力座標を計算します。
    int xIndex_out = blockIdx.y * TILE_DIM + threadIdx.x;
    int yIndex_out = blockIdx.x * TILE_DIM + threadIdx.y;

    // 1. グローバルメモリから共有メモリへの読み込み（コアレスド・アクセス）
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex < width && (yIndex + j) < height) {
            // スレッドは連続したアドレスを読み込む
            tile[threadIdx.y + j][threadIdx.x] = idata[(yIndex + j) * width + xIndex];
        }
    }

    // ブロック内の全スレッドの読み込み完了を同期
    __syncthreads();

    // 2. 共有メモリからグローバルメモリへの書き込み（コアレスド・アクセス）
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex_out < height && (yIndex_out + j) < width) {
            // 共有メモリからは転置された位置から読み出す。
            // このタイル形状とアクセスパターンに対する説明であり、他のアクセスでも衝突しない保証ではない
            odata[(yIndex_out + j) * height + xIndex_out] = tile[threadIdx.x][threadIdx.y + j];
        }
    }
}
```

このコードのポイントは3つです。
**入力の読み込み**: 1行のタイル内では`threadIdx.x`に沿って隣接するfloatを読みます。端のタイルでは条件により一部レーンが読み込みを行わず、取引数は配置やアラインメントにも依存します。
**出力の書き込み**: ブロック座標を交換し、`threadIdx.x`に沿って出力先の隣接要素を書きます。端のタイルでは一部レーンが無効になり、実際の取引数はアラインメントなどに左右されます。
**共有メモリのパディング**: `TILE_DIM+1`の行幅により、この32-bit float転置パターンでは列読み出しのバンク衝突を避けます。これはこのタイル形状とバンク配置に対する説明であり、任意のアクセスで衝突をなくす保証ではありません。

[NVIDIA CUDA C++ Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/)
### 5.3 キャッシュ階層と特殊なメモリ
- **L1/L2キャッシュポリシー**: PTXのキャッシュ演算子は、命令に応じたキャッシュ動作のヒントです。例えば、`.cg` はグローバルメモリへのアクセスでL1を迂回してL2側にキャッシュし、`.cs` はストリーミング向けの置換ヒントを示します。これらは「一度だけ使うデータならL2を迂回する」という一般則ではありません。詳細はNVIDIAの[PTX ISA キャッシュ演算子](https://docs.nvidia.com/cuda/parallel-thread-execution/#cache-operators)を参照してください。
- **テクスチャ／サーフェスメモリとコンスタントメモリ**: テクスチャ／サーフェスメモリの読み出しはテクスチャキャッシュを使い、2D空間局所性を活用できます。キャッシュヒットはDRAM帯域の需要を減らしますが、取得レイテンシを必ず短縮するとは限りません。コンスタントメモリでは、ワープ内の複数スレッドが同じアドレスを読む場合に効率よく処理できます。異なるアドレスへの要求は分割され、スループットが下がることがあります。[NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/)。

## 追補第6章の補足：ディープラーニング時代におけるグラフィックス演算プロセッサの未来

単一のグラフィックス演算プロセッサの性能向上だけでなく、システム全体としてのスケーリングが現在の計算科学のフロンティアです。

### 6.1 NVLinkとNVSwitchによる超高速相互接続
大規模LLMの重み、実行時のアクティベーションやKVキャッシュは、モデルや精度、バッチサイズ、コンテキスト長によっては単一GPUのメモリに収まらないことがあります。モデル並列化（テンソル並列・パイプライン並列など）は複数GPUへ処理を分ける方法の一つです。通信量と必要帯域は並列化方式やワークロードによって異なり、すべての構成で毎秒テラバイト級の通信が必要なわけではありません。
GPU間通信には、NVIDIAのNVLinkとNVSwitchを使う構成があります。8基のGPUを搭載するHGXシステムでは、NVSwitchにより各GPU間のノンブロッキング通信が可能です。H100世代のNVLink Switch Systemでは最大256基のH100 GPUを接続する構成が示されています。これは相互接続ファブリックであり、GPU群が文字どおり1基のGPUになるわけではありません。 [NVIDIA HGX NVLink/NVSwitch](https://developer.nvidia.com/blog/nvidia-nvlink-and-nvidia-nvswitch-supercharge-large-language-model-inference/); [H100-generation NVLink Switch System](https://developer.nvidia.com/blog/?p=53977).
### 6.2 Transformer EngineとFP8のエコシステム
Transformer Engineは、FP8の量子化・計算に使うスケーリング方式を提供し、HopperのTensor Coreを使うFP8ワークロードを支援します。方式には現在のテンソル値を使うものや、過去の最大絶対値（amax）履歴からスケールを決める遅延方式があります。利用形式や精度・速度の影響はレシピ、モデル、ハードウェアに依存するため、精度を保証するものではなく、実際のワークロードで評価します。

### 6.3 グラフィックス演算プロセッサクラスタのスケーリング法則と将来展望
OpenAIらが提案したスケーリング則は、言語モデルの損失とモデル規模・データ量・学習計算量の経験的な関係を記述したものです。パラメータ数や計算量を増やせばAIの能力が際限なく向上するという保証ではありません。GPUクラスタでは多数の独立したGPUを相互接続し、分散ソフトウェアで協調させます。クラスタ全体が文字どおり1基のGPUになるわけではありません。 [OpenAI empirical scaling-law study](https://openai.com/index/scaling-laws-for-neural-language-models/).
光インターコネクトやCPOは開発が続いており、導入時期や範囲は製品・システム設計によって異なります。HBMはGPUに接続されたDRAMで、オンチップキャッシュとはメモリ階層上の役割が異なります。実際の構成は製品世代や用途により異なります。[NVIDIA GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/pdf/GPU-Performance-Background-User-Guide.pdf); [NVIDIA co-packaged optics](https://developer.nvidia.com/blog/how-industry-collaboration-fosters-nvidia-co-packaged-optics/).
## 専門用語解説（Glossary）

- **SM (Streaming Multiprocessor)**: GPU内の主要な実行ユニット。ワープをスケジュールし、演算器やレジスタ、共有メモリなどの資源を持つ。CPUコアと一対一に対応するものではない。
- **SIMT (Single Instruction, Multiple Threads)**: ワープ内の全スレッドが同一の命令を共有しながら、独立したデータに対して演算を行うGPU特有の実行モデル。
- **Warp (ワープ)**: 32個のスレッドの集合体。ハードウェアによるスケジューリングと命令発行の最小単位。
- **Warp Divergence (ワープダイバージェンス)**: ワープ内のスレッド間で分岐条件が分かれ、実行パスが直列化してスループットが低下する現象。
- **Tensor Core (テンソルコア)**: 対応する行列積和演算（MMA）を高速化する演算ユニット。対応するデータ形式・行列形状と性能はGPU世代やAPIによって異なる。
- **Coalesced Access（コアレッシング）**: ワープ内の複数スレッドによる近接したグローバルメモリアクセスを、ハードウェアが少ない取引数で処理する仕組みです。取引サイズと必要数はGPU世代、アクセス形状、アラインメントに依存し、常に1取引とは限りません（[NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#coalesced-access-to-global-memory)）。
- **Shared Memory (共有メモリ)**: スレッドブロック（対応する構成ではクラスター）内でデータを共有・再利用するためのプログラマ管理型オンチップメモリ。L1との資源配分はアーキテクチャにより異なる。
- **Bank Conflict (バンク衝突)**: 共有メモリにおいて、複数のスレッドが同一バンクの異なるアドレスに同時にアクセスし、アクセスが直列化するペナルティ。
- **Occupancy (オキュパンシー / 占有率)**: カーネル実行中にSMへ常駐するワープ数の、ハードウェア上の最大値に対する割合。高いと待ち時間を隠しやすくなる場合があるが、それだけで性能は決まらない。
- **Register Spilling (レジスタスピリング)**: レジスタ資源の制約や高いレジスタ需要により、コンパイラがスレッドの値をローカルメモリへ退避すること。追加のメモリアクセスが性能に影響する場合がある。

## 参考文献および推奨リーディングリスト

1. **NVIDIA CUDA C++ Programming Guide**: CUDA実行モデル、メモリ階層、プログラミング機能を確認できる公式リファレンスです ([CUDA C++ Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/)).2. **NVIDIA Hopper Architecture In-Depth**: Hopper世代のSM、Tensor Core、FP8とTransformer Engineを説明するNVIDIA公式資料です。内容は世代・製品に依存します ([NVIDIA Hopper Architecture In-Depth](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)).
3. **Computer Architecture: A Quantitative Approach (John L. Hennessy, David A. Patterson)**.
4. **Programming Massively Parallel Processors: A Hands-on Approach (David B. Kirk, Wen-mei W. Hwu)**.
5. **Dissecting the NVIDIA Volta GPU Architecture via Microbenchmarking**: Volta GPUを対象に、マイクロベンチマークと命令解析でマイクロアーキテクチャを調べた研究報告です。結果は測定対象のVolta構成に関するもので、後続世代へそのまま一般化できません ([arXiv:1804.06826](https://arxiv.org/abs/1804.06826)).

本稿で解説したアーキテクチャの知識は、ハードウェアの進化とともに陳腐化する部分もあるかもしれませんが、「帯域幅を最大化し、並列性を引き出し、レイテンシを隠蔽する」という根本的な物理原則は、計算機科学の普遍の真理として残り続けるでしょう。
