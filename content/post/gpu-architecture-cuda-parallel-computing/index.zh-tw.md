---
title: "GPU大規模平行架構與CUDA：SIMT、Warp與Tensor Core"
description: "說明SM、Warp排程、Tensor Core與共用記憶體如何支援GPU平行運算。"
slug: "gpu-architecture-cuda-parallel-computing"
date: "2026-10-03T05:00:00+09:00"
categories: ["architecture", "technology"]
tags: ["gpu", "cuda", "parallel-computing", "hardware"]
image: "eyecatch.jpg"
---

# GPU大規模平行架構與CUDA：SIMT、Warp與Tensor Core

支撐現代高階計算科學、人工智慧、深度學習（Deep Learning）以及高解析度電腦圖學的根基技術，這就是GPU（Graphics Processing Unit，圖形處理器）。本文將深入探討GPU的架構，以及在之上運作的平行運算基礎設施CUDA（Compute Unified Device Architecture）的物理與硬體層面。我們不單純討論程式設計的語法，而是從串流多處理器（SM）、SIMT執行模型、Warp排程、Tensor Core以及記憶體階層等角度，徹底解剖硬體「為什麼會被設計成這樣」以及「如何榨出極致的運算吞吐量」。

## 第1章：CPU與GPU設計理念的分歧點

### 1.1 追求低延遲 vs 追求高吞吐量
CPU 與 GPU 通常在延遲與吞吐量之間採取不同的設計取捨。CPU 往往著重於一般用途工作的單執行緒效能；GPU 則在大量運算可平行執行時著重於高吞吐量。這些是整體趨勢；實際設計會因架構、產品與工作負載而異。

CPU 可運用分支預測、亂序執行與快取，降低相依性及等待記憶體所造成的影響。這些資源的規模與實作方式因產品而異，單靠這些機制並不能保證每項工作都有較高的單一執行緒效能。

從歷史來看，圖形工作負載（包括對大量元素套用著色運算）推動了 GPU 的發展。現代 GPU 也具備快取與控制邏輯。它們會依設計目標，在這些資源與平行執行資源之間權衡；GPU 並非只有簡單的運算單元。
### 1.2 晶粒面積中快取、控制電路、ALU的分配比例
如何分配矽晶粒（半導體晶片）有限的面積（電晶體預算），決定了兩者架構差異的關鍵。

- **CPU晶粒面積分配**：快取與控制邏輯所占面積因CPU產品而異。沒有依據將「這些結構占每款CPU晶粒面積的一半以上」當成普遍結論。
- **GPU晶粒面積分配**：GPU將相當一部分晶粒面積用於SM內的平行執行單元，同時也包含快取與控制邏輯。比例因產品與世代而異，因此不能概括地說晶粒大部分由CUDA核心構成。NVIDIA將GPU描述為由SM、L2快取與高頻寬DRAM組成的架構（[GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/dl-performance-gpu-background/)）。

GPU並非透過不使用快取來隱藏記憶體延遲。它採用包含快取的記憶體階層，並可在一個warp等待時發出其他就緒warp的指令。能隱藏多少延遲取決於可駐留且就緒的warp數量與指令相依性；佔用率本身不能決定效能。參見[NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model)。

## 第2章：SIMT執行模型的本質

### 2.1 SIMD與SIMT的差異
在平行處理的分類中，雖然有Flynn氏分類法（Flynn's taxonomy），但GPU的執行模型經常被拿來與SIMD（Single Instruction, Multiple Data）比較。CPU的向量擴充指令（如AVX等）是純粹的SIMD，以1個指令同時處理多筆資料（例如存放在256位元寬暫存器中的8個32位元浮點數）。在SIMD中，要讓資料的每個元素執行不同的分支（if-else）是非常困難的。 [Intel向量化指南](https://www.intel.com/content/www/us/en/docs/opencl-sdk/developer-guide-processor-graphics/2019-4/vectorization-basics-for-intel-architecture.html)

另一方面，NVIDIA提倡的CUDA執行模型被稱為**SIMT（Single Instruction, Multiple Threads）**。在SIMT中，多個獨立的「執行緒」組成群組（後述的「Warp」），共用並執行相同的指令。但是，與SIMD不同的是，SIMT的各個執行緒**擁有獨立的暫存器狀態與指令位址計數器（在程式設計模型上）**。因此，程式設計師在撰寫程式碼時，可以彷彿各個執行緒都在獨立運作一般。 這是對程式設計模型的說明；實體執行細節可能因GPU架構而異。 [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html)

### 2.2 以32個執行緒為單位的「Warp」
GPU以32個執行緒組成的warp來組織執行。warp排程器會選擇就緒的warp，並向其中的啟用通道發出共同指令。每個通道處理自己的資料；實際執行寬度與並行程度取決於架構。
**Reference:** [NVIDIA CUDA Programming Guide: SIMT execution model](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model).
### 2.3 Warp Divergence（分支發散）的實體懲罰

在 CUDA 的 SIMT 模型中，Warp 的作用中 Lane 會收到共同的指令。如果同一 Warp 中的 Lane 進入不同分支，則每條必要路徑上的指令會在該路徑對應的 Lane 處於作用中時執行，其餘 Lane 暫時不作用。編譯器也可能將條件分支改寫為述詞指令，因此最終指令序列取決於程式碼與架構。

分支發散可能降低 Lane 使用率或增加執行的指令數。其影響取決於路徑長度、參與的執行緒及產生的指令；有 32 條可能路徑並不表示整個核心必然慢 32 倍。最佳化前應透過效能分析確認影響。參閱 [NVIDIA CUDA 最佳實務指南](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#branching-and-divergence)。

## 第3章：串流多處理器（SM）的硬體解剖

GPU是由多個**串流多處理器（SM: Streaming Multiprocessor）**的集合體所構成。SM正是GPU真正的運算引擎。在最新的架構（例：Hopper H100）中，單一GPU晶粒上搭載了超過100個SM。 NVIDIA的H100架構白皮書列出：H100 SXM5有132個SM，H100 PCIe有114個SM。 [NVIDIA H100 GPU Architecture Whitepaper](https://resources.nvidia.com/en-us-hopper-architecture)

### 3.1 SM內部的管線結構
SM子分割區的數量與組織方式會因GPU架構而異。Warp排程器與指令派發單元會將warp指令送往執行單元。

**Reference:** [NVIDIA Inside Pascal](https://developer.nvidia.com/blog/inside-pascal/).

- **Warp 排程器（Warp Scheduler）**：選擇下一個指令已就緒的 Warp，並向其發出該指令。Warp 的執行內容在其生命週期內保留於 SM，因此切換 Warp 不必將內容存回記憶體。選擇另一個可執行的 Warp 有助於隱藏等待時間，但效果取決於可執行 Warp 數量和指令相依性，無法保證一定能隱藏延遲（參閱 [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#hardware-multithreading)）。
- **派發單元（Dispatch Unit）**：向已排程的Warp發出指令。
- **CUDA核心（INT32 / FP32 / FP64 ALU）**：進行實際整數運算與浮點數運算的單元。
- **載入/儲存單元（LD/ST Unit）**：負責記憶體的讀寫。
- **特殊功能單元（SFU）**：高速計算sin、cos、exp、倒數等超越函數的專用硬體。

管線細節與指令延遲取決於GPU架構及指令類型。NVIDIA依Compute Capability發布算術吞吐量。發出其他就緒warp的指令有助於隱藏延遲，但不能保證管線始終滿載。參見[NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#throughput-of-native-arithmetic-instructions)。

### 3.2 巨大的暫存器檔案與暫存器壓力
每個SM都有用來保存執行緒區域值的暫存器檔案。其容量因GPU架構而異，是由駐留在SM上的執行緒共用的有限資源。編譯器會決定每個執行緒的暫存器用量，進而影響可同時常駐的區塊與warp數量。

warp的執行環境（包括程式計數器與暫存器）在其生命週期內保留於SM上，因此切換warp不需要將狀態存入記憶體再還原。每個執行緒使用較多暫存器可能減少可同時常駐的warp數量。若暫存器需求超過可用配置，編譯器可能將部分值溢出至本機記憶體；額外的記憶體流量可能影響效能。
此處的「本機」描述的是每個執行緒的邏輯範圍，並非表示它在SM內具有實體的晶片上位置：本機記憶體實際位於裝置記憶體中。存取成本取決於存取模式與快取行為。請參閱 [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#local-memory)。
### 3.3 共用記憶體（Shared Memory）與Bank衝突
共享記憶體是由程式設計者管理的晶片內儲存空間，用於在執行緒區塊（以及支援組態中的區塊叢集）內交換與重複使用資料。在支援的GPU上，L1與共享記憶體使用統一的資料快取資源；可配置容量及其分配取決於架構與核心設定。

共用記憶體的實體結構被分割成多個稱為**記憶體Bank（Memory Banks）**的獨立模組（通常為32個）。連續的32位元位址會被交錯（Interleave）分配到不同的Bank。

當warp存取映射到不同Bank時，可避免因Bank衝突而序列化處理。但這不表示整條指令會在一個週期內完成；具體行為取決於存取寬度、請求形狀與GPU世代。
多個執行緒存取同一Bank中的不同位址時，存取會被序列化，因而產生Bank衝突。影響取決於請求與存取模式；衝突程度不能直接視為整體存取時間的固定倍數。填補（Padding）可能減少矩陣轉置等特定模式中的衝突，但應依實際存取模式並透過效能分析確認是否有效。

[CUDA Programming Guide: Shared Memory Access Patterns](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#shared-memory-access-patterns)
## 第4章：Tensor Core的乘加運算管線

NVIDIA 在 Volta 架構中引入 Tensor Core，用於加速支援的矩陣乘法。後續 GPU 世代擴充了支援的資料型別與運算。許多 AI 與深度學習工作負載會使用 Tensor Core，但並非所有工作都會用到它。參閱 [NVIDIA Turing Tuning Guide](https://docs.nvidia.com/cuda/turing-tuning-guide/)。
[NVIDIA Volta Architecture Whitepaper](https://images.nvidia.com/content/volta-architecture/pdf/volta-architecture-whitepaper.pdf)
### 4.1 矩陣乘加運算（MMA）的硬體實作
矩陣乘法（GEMM）是神經網路工作負載中的常見計算構件，包括對權重矩陣與活化矩陣進行的運算。矩陣乘加運算可寫為 $D = A \times B + C$，其中 A 與 B 的維度相容，C 是累加矩陣，D 是結果矩陣。

Tensor Core是用於加速矩陣乘加（MMA）的專用硬體，處理受支援的資料型別與矩陣片段。支援的形狀與資料型別取決於架構和API。Tile尺寸並不代表4×4或16×16運算能在一個週期內完成。參見[NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/)。
Tensor Core使用專用平行硬體執行MMA，但乘法器數量與加法器組織方式因產品及世代而異。MMA累加器以暫存器片段表示，因此不能概括地說中間結果從不寫入暫存器。詳情參見[NVIDIA PTX ISA](https://docs.nvidia.com/cuda/parallel-thread-execution/)。

### 4.2 Mixed-Precision（混合精度）的極意
Tensor Core支援的輸入格式、MMA運算與累加器組合取決於GPU世代及指令/API，並非所有GPU都相同。
FP16和BF16是常見的訓練格式。BF16與FP32一樣有8位元指數位、尾數位較短，因此動態範圍比FP16更大，但不能保證避免梯度消失。
FP8、INT8和INT4僅在部分世代與指令中提供。低精度可能減少資料量並提高理論吞吐量，但精度和實際速度取決於量化/縮放、模型和核心。例如，Hopper的FP8 Tensor Core支援FP8輸入與FP16或FP32累加（[NVIDIA Hopper Architecture](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)）。

## 第5章：CUDA記憶體階層與最佳化技巧

要發揮高運算吞吐量，也需要有效率地供應資料。記憶體頻寬或延遲可能成為部分工作負載的瓶頸，但最佳化目標因負載而異。應透過效能分析找出限制因素（[NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#performance-metrics)）。
Tensor Core支援的輸入格式、MMA運算與累加器組合取決於GPU世代及指令/API，並非所有GPU都相同。
FP16和BF16是常見的訓練格式。BF16與FP32一樣有8位元指數位、尾數位較短，因此動態範圍比FP16更大，但不能保證避免梯度消失。
FP8、INT8和INT4僅在部分世代與指令中提供。低精度可能減少資料量並提高理論吞吐量，但精度和實際速度取決於量化/縮放、模型和核心。例如，Hopper的FP8 Tensor Core支援FP8輸入與FP16或FP32累加（[NVIDIA Hopper Architecture](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)）。
### 5.1 全域記憶體的合併存取（Coalescing）
全域記憶體是連接至GPU的DRAM，例如HBM或GDDR。容量、頻寬與延遲會因產品和存取條件而異；其存取成本可能高於晶片內記憶體。

當多個執行緒存取相鄰位址時，合併存取是一項重要最佳化，可減少記憶體交易。是否適用及其效益取決於存取模式與效能分析結果。
全域記憶體存取的合併方式取決於GPU世代與存取模式。NVIDIA現行指南指出，在Compute Capability 6.0以上，warp從對齊陣列讀取32個相鄰的32-bit值時會使用4個32-byte交易。位址未對齊或部分執行緒未參與時，交易數可能改變，並非總是一次交易。參見[NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#coalesced-access-to-global-memory)。

若warp內的存取無法合併，可能需要更多記憶體交易並降低有效頻寬。影響取決於對齊、存取模式及GPU世代，沒有固定的效能下降比例。

### 5.2 CUDA C++程式碼範例：矩陣轉置的最佳化與共用記憶體

這是使用共用記憶體的矩陣轉置核心範例。假設 `TILE_DIM=32`、`BLOCK_ROWS=8`、區塊維度為 `(32,8)`，網格維度為 `(ceil(width/TILE_DIM), ceil(height/TILE_DIM))`；省略了主機端啟動程式碼。此範例示範如何安排 tile 內部存取，但不保證效能提升。請在目標矩陣尺寸與 GPU 上測量。

```cpp
// 使用共用記憶體的最佳化矩陣轉置核心
// 設定為 TILE_DIM = 32, BLOCK_ROWS = 8
constexpr int TILE_DIM = 32;
constexpr int BLOCK_ROWS = 8;
__global__ void transposeSharedOptimized(float *odata, const float *idata, int width, int height) {
    // 在此32位float轉置模式中，列寬增加一個元素，以避免按欄讀取時發生Bank衝突
    __shared__ float tile[TILE_DIM][TILE_DIM + 1];

    // 輸入矩陣上的全域索引（讀取用）
    int xIndex = blockIdx.x * TILE_DIM + threadIdx.x;
    int yIndex = blockIdx.y * TILE_DIM + threadIdx.y;

    // 輸出矩陣上的全域索引（寫入用）
    // 交換區塊座標，以計算轉置 tile 中的輸出索引。
    int xIndex_out = blockIdx.y * TILE_DIM + threadIdx.x;
    int yIndex_out = blockIdx.x * TILE_DIM + threadIdx.y;

    // 1. 從全域記憶體讀取至共用記憶體（合併存取）
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex < width && (yIndex + j) < height) {
            // 執行緒讀取連續的位址
            tile[threadIdx.y + j][threadIdx.x] = idata[(yIndex + j) * width + xIndex];
        }
    }

    // 同步區塊內全部執行緒的讀取完成
    __syncthreads();

    // 2. 從共用記憶體寫入至全域記憶體（合併存取）
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex_out < height && (yIndex_out + j) < width) {
            // 從共用記憶體的轉置位置讀出。
            // 這僅適用於此tile形狀與存取模式；不保證其他模式不會發生衝突。
            odata[(yIndex_out + j) * height + xIndex_out] = tile[threadIdx.x][threadIdx.y + j];
        }
    }
}
```

這段程式碼的重點有3個：
**輸入讀取**：在tile的每一列中，相鄰的`threadIdx.x`通道讀取相鄰的float值。邊界tile可能有未啟用的通道；交易數也取決於對齊與配置。
**輸出寫入**：交換區塊座標後，輸出位置沿`threadIdx.x`方向相鄰。邊界可能有通道未啟用，實際交易數也會受對齊等因素影響。
**共享記憶體填補**：`TILE_DIM+1`的列跨度可避免此32位元float轉置存取模式中的Bank衝突。這僅適用於該tile形狀與Bank映射，無法保證任意存取模式都不會衝突。

[NVIDIA CUDA C++ Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/)
### 5.3 快取階層與特殊記憶體
- **L1/L2快取策略**：PTX快取運算子是提示，其效果取決於具體指令。`.cg`會繞過L1並在全域層級（L2及以下）快取；`.cs`表示串流存取或優先逐出處理。這不代表只存取一次的資料通常會繞過L2。參見NVIDIA的[PTX ISA快取運算子](https://docs.nvidia.com/cuda/parallel-thread-execution/#cache-operators)。
- **紋理／表面記憶體與常數記憶體**：紋理與表面讀取會使用針對二維空間區域性最佳化的紋理快取。快取命中可降低 DRAM 頻寬需求，但不一定縮短讀取延遲。Warp 中的執行緒讀取相同位址時，常數記憶體可有效處理；對不同位址的要求會拆分，可能降低吞吐量。參閱 [NVIDIA CUDA 程式設計指南](https://docs.nvidia.com/cuda/cuda-programming-guide/)。

## 第6章：深度學習時代的GPU未來

不僅是單一GPU的效能提升，系統整體的擴展性（Scaling）也是當前計算科學的尖端領域。

### 6.1 透過NVLink與NVSwitch的超高速互相連接
大型LLM的權重、啟用值與KV快取可能超過單一GPU的記憶體容量，具體取決於模型、精度、批次大小與內容長度。模型平行化（例如張量平行或管線平行）是將工作分配到多張GPU的方法之一。通訊量與頻寬需求取決於平行策略和工作負載；並非所有組態都需要GPU之間每秒傳輸兆位元組級的資料。
NVIDIA系統使用NVLink與NVSwitch進行GPU間通訊。8-GPU HGX系統支援無阻塞通訊；H100這一代的NVLink Switch System曾被描述為可連接最多256個H100 GPU的叢集。這是互連網路，不是一個GPU。 [NVIDIA HGX NVLink/NVSwitch](https://developer.nvidia.com/blog/nvidia-nvlink-and-nvidia-nvswitch-supercharge-large-language-model-inference/); [H100-generation NVLink Switch System](https://developer.nvidia.com/blog/?p=53977).
### 6.2 Transformer Engine與FP8生態系
Transformer Engine提供FP8量化與運算所需的縮放配方，並支援使用Hopper Tensor Core的FP8工作負載。配方包含依據目前張量值決定縮放因子的方法，以及依據最大絕對值（amax）歷史記錄進行的延遲縮放。支援的格式及其對精度與速度的影響取決於配方、模型和硬體；因此無法保證精度，應在實際工作負載上評估結果。

### 6.3 GPU叢集的縮放定律與未來展望
OpenAI提出的縮放定律描述語言模型損失與模型規模、資料集規模及訓練運算量之間的經驗關係。這不代表只要增加參數或運算量，能力就能無限制提升。GPU叢集會連接多個獨立GPU，並透過分散式軟體協調；叢集並不會在字面上變成單一GPU。 [OpenAI empirical scaling-law study](https://openai.com/index/scaling-laws-for-neural-language-models/).
光互連與共同封裝光學仍在開發中，其採用情況與時程取決於產品和系統設計。HBM是連接至GPU的DRAM，而晶片內快取位於記憶體階層的另一層。實際設計會因產品世代與工作負載而異。參見 [NVIDIA GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/pdf/GPU-Performance-Background-User-Guide.pdf) 與 [NVIDIA共同封裝光學](https://developer.nvidia.com/blog/how-industry-collaboration-fosters-nvidia-co-packaged-optics/)。
## 【追加論考】GPU中的排程與佔用率之數學分析

支撐現代高階計算科學、人工智慧、深度學習（Deep Learning）以及高解析度電腦圖學的根基技術，這就是圖形運算處理器（Graphics Processing Unit）。本文將深入探討圖形運算處理器的架構，以及在之上運作的平行運算基礎設施CUDA（Compute Unified Device Architecture）的物理與硬體層面。我們不單純討論程式設計的語法，而是從串流多處理器（SM）、SIMT執行模型、Warp排程、Tensor Core以及記憶體階層等角度，徹底解剖硬體「為什麼會被設計成這樣」以及「如何榨出極致的運算吞吐量」。

$$
\mathrm{Occupancy} = \frac{\text{active warps per SM}}{\text{maximum supported active warps per SM}}
$$

常駐warp數量受暫存器、共享記憶體等資源及架構上限限制。占用率提高不保證效能提升；它是否有助於隱藏延遲取決於工作負載。請結合實測與 [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#occupancy) 評估。
## 追補第1章的補充：通用運算處理器與圖形運算處理器設計理念的分歧點

### 1.1 追求低延遲 vs 追求高吞吐量
CPU 與 GPU 通常在延遲與吞吐量之間採取不同的設計取捨。CPU 往往著重於一般用途工作的單執行緒效能；GPU 則在大量運算可平行執行時著重於高吞吐量。這些是整體趨勢；實際設計會因架構、產品與工作負載而異。

CPU 可運用分支預測、亂序執行與快取，降低相依性及等待記憶體所造成的影響。這些資源的規模與實作方式因產品而異，單靠這些機制並不能保證每項工作都有較高的單一執行緒效能。

從歷史來看，圖形工作負載（包括對大量元素套用著色運算）推動了 GPU 的發展。現代 GPU 也具備快取與控制邏輯。它們會依設計目標，在這些資源與平行執行資源之間權衡；GPU 並非只有簡單的運算單元。
### 1.2 晶粒面積中快取、控制電路、ALU的分配比例
如何分配矽晶粒（半導體晶片）有限的面積（電晶體預算），決定了兩者架構差異的關鍵。

- **CPU晶粒面積分配**：快取與控制邏輯所占面積因CPU產品而異。沒有依據將「這些結構占每款CPU晶粒面積的一半以上」當成普遍結論。
- **GPU晶粒面積分配**：GPU將相當一部分晶粒面積用於SM內的平行執行單元，同時也包含快取與控制邏輯。比例因產品與世代而異，因此不能概括地說晶粒大部分由CUDA核心構成。NVIDIA將GPU描述為由SM、L2快取與高頻寬DRAM組成的架構（[GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/dl-performance-gpu-background/)）。

GPU並非透過不使用快取來隱藏記憶體延遲。它採用包含快取的記憶體階層，並可在一個warp等待時發出其他就緒warp的指令。能隱藏多少延遲取決於可駐留且就緒的warp數量與指令相依性；佔用率本身不能決定效能。參見[NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model)。

## 追補第2章的補充：SIMT執行模型的本質

### 2.1 SIMD與SIMT的差異
在平行處理的分類中，雖然有Flynn氏分類法（Flynn's taxonomy），但GPU的執行模型經常被拿來與SIMD（Single Instruction, Multiple Data）比較。CPU的向量擴充指令（如AVX等）是純粹的SIMD，以1個指令同時處理多筆資料（例如存放在256位元寬暫存器中的8個32位元浮點數）。在SIMD中，要讓資料的每個元素執行不同的分支（if-else）是非常困難的。 [Intel向量化指南](https://www.intel.com/content/www/us/en/docs/opencl-sdk/developer-guide-processor-graphics/2019-4/vectorization-basics-for-intel-architecture.html)

另一方面，NVIDIA提倡的CUDA執行模型被稱為**SIMT（Single Instruction, Multiple Threads）**。在SIMT中，多個獨立的「執行緒」組成群組（後述的「Warp」），共用並執行相同的指令。但是，與SIMD不同的是，SIMT的各個執行緒**擁有獨立的暫存器狀態與指令位址計數器（在程式設計模型上）**。因此，程式設計師在撰寫程式碼時，可以彷彿各個執行緒都在獨立運作一般。 這是對程式設計模型的說明；實體執行細節可能因GPU架構而異。 [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html)

### 2.2 以32個執行緒為單位的「Warp」
GPU以32個執行緒組成的warp來組織執行。warp排程器會選擇就緒的warp，並向其中的啟用通道發出共同指令。每個通道處理自己的資料；實際執行寬度與並行程度取決於架構。
**Reference:** [NVIDIA CUDA Programming Guide: SIMT execution model](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model).
### 2.3 Warp Divergence（分支發散）的實體懲罰

在 CUDA 的 SIMT 模型中，Warp 的作用中 Lane 會收到共同的指令。如果同一 Warp 中的 Lane 進入不同分支，則每條必要路徑上的指令會在該路徑對應的 Lane 處於作用中時執行，其餘 Lane 暫時不作用。編譯器也可能將條件分支改寫為述詞指令，因此最終指令序列取決於程式碼與架構。

分支發散可能降低 Lane 使用率或增加執行的指令數。其影響取決於路徑長度、參與的執行緒及產生的指令；有 32 條可能路徑並不表示整個核心必然慢 32 倍。最佳化前應透過效能分析確認影響。參閱 [NVIDIA CUDA 最佳實務指南](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#branching-and-divergence)。

## 追補第3章的補充：串流多處理器（SM）的硬體解剖

圖形運算處理器是由多個**串流多處理器（SM: Streaming Multiprocessor）**的集合體所構成。SM正是圖形運算處理器真正的運算引擎。在最新的架構（例：Hopper H100）中，單一圖形運算處理器晶粒上搭載了超過100個SM。 NVIDIA的H100架構白皮書列出：H100 SXM5有132個SM，H100 PCIe有114個SM。 [NVIDIA H100 GPU Architecture Whitepaper](https://resources.nvidia.com/en-us-hopper-architecture)

### 3.1 SM內部的管線結構
SM子分割區的數量與組織方式會因GPU架構而異。Warp排程器與指令派發單元會將warp指令送往執行單元。

**Reference:** [NVIDIA Inside Pascal](https://developer.nvidia.com/blog/inside-pascal/).

- **Warp 排程器（Warp Scheduler）**：選擇下一個指令已就緒的 Warp，並向其發出該指令。Warp 的執行內容在其生命週期內保留於 SM，因此切換 Warp 不必將內容存回記憶體。選擇另一個可執行的 Warp 有助於隱藏等待時間，但效果取決於可執行 Warp 數量和指令相依性，無法保證一定能隱藏延遲（參閱 [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#hardware-multithreading)）。
- **派發單元（Dispatch Unit）**：向已排程的Warp發出指令。
- **CUDA核心（INT32 / FP32 / FP64 ALU）**：進行實際整數運算與浮點數運算的單元。
- **載入/儲存單元（LD/ST Unit）**：負責記憶體的讀寫。
- **特殊功能單元（SFU）**：高速計算sin、cos、exp、倒數等超越函數的專用硬體。

管線細節與指令延遲取決於GPU架構及指令類型。NVIDIA依Compute Capability發布算術吞吐量。發出其他就緒warp的指令有助於隱藏延遲，但不能保證管線始終滿載。參見[NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#throughput-of-native-arithmetic-instructions)。

### 3.2 巨大的暫存器檔案與暫存器壓力
每個SM都有用來保存執行緒區域值的暫存器檔案。其容量因GPU架構而異，是由駐留在SM上的執行緒共用的有限資源。編譯器會決定每個執行緒的暫存器用量，進而影響可同時常駐的區塊與warp數量。

warp的執行環境（包括程式計數器與暫存器）在其生命週期內保留於SM上，因此切換warp不需要將狀態存入記憶體再還原。每個執行緒使用較多暫存器可能減少可同時常駐的warp數量。若暫存器需求超過可用配置，編譯器可能將部分值溢出至本機記憶體；額外的記憶體流量可能影響效能。
此處的「本機」描述的是每個執行緒的邏輯範圍，並非表示它在SM內具有實體的晶片上位置：本機記憶體實際位於裝置記憶體中。存取成本取決於存取模式與快取行為。請參閱 [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#local-memory)。
### 3.3 共用記憶體（Shared Memory）與Bank衝突
共享記憶體是由程式設計者管理的晶片內儲存空間，用於在執行緒區塊（以及支援組態中的區塊叢集）內交換與重複使用資料。在支援的GPU上，L1與共享記憶體使用統一的資料快取資源；可配置容量及其分配取決於架構與核心設定。

共用記憶體的實體結構被分割成多個稱為**記憶體Bank（Memory Banks）**的獨立模組（通常為32個）。連續的32位元位址會被交錯（Interleave）分配到不同的Bank。

當warp存取映射到不同Bank時，可避免因Bank衝突而序列化處理。但這不表示整條指令會在一個週期內完成；具體行為取決於存取寬度、請求形狀與GPU世代。
多個執行緒存取同一Bank中的不同位址時，存取會被序列化，因而產生Bank衝突。影響取決於請求與存取模式；衝突程度不能直接視為整體存取時間的固定倍數。填補（Padding）可能減少矩陣轉置等特定模式中的衝突，但應依實際存取模式並透過效能分析確認是否有效。

[CUDA Programming Guide: Shared Memory Access Patterns](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#shared-memory-access-patterns)
## 追補第4章的補充：Tensor Core的乘加運算管線

NVIDIA 在 Volta 架構中引入 Tensor Core，用於加速支援的矩陣乘法。後續 GPU 世代擴充了支援的資料型別與運算。許多 AI 與深度學習工作負載會使用 Tensor Core，但並非所有工作都會用到它。參閱 [NVIDIA Turing Tuning Guide](https://docs.nvidia.com/cuda/turing-tuning-guide/)。
[NVIDIA Volta Architecture Whitepaper](https://images.nvidia.com/content/volta-architecture/pdf/volta-architecture-whitepaper.pdf)

運算。許多 AI 與深度學習工作負載會使用 Tensor Core，但並非所有工作都會用到它。參閱 [NVIDIA Turing Tuning Guide](https://docs.nvidia.com/cuda/turing-tuning-guide/)。
### 4.1 矩陣乘加運算（MMA）的硬體實作
矩陣乘法（GEMM）是神經網路工作負載中的常見計算構件，包括對權重矩陣與活化矩陣進行的運算。矩陣乘加運算可寫為 $D = A \times B + C$，其中 A 與 B 的維度相容，C 是累加矩陣，D 是結果矩陣。

Tensor Core是用於加速矩陣乘加（MMA）的專用硬體，處理受支援的資料型別與矩陣片段。支援的形狀與資料型別取決於架構和API。Tile尺寸並不代表4×4或16×16運算能在一個週期內完成。參見[NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/)。
Tensor Core使用專用平行硬體執行MMA，但乘法器數量與加法器組織方式因產品及世代而異。MMA累加器以暫存器片段表示，因此不能概括地說中間結果從不寫入暫存器。詳情參見[NVIDIA PTX ISA](https://docs.nvidia.com/cuda/parallel-thread-execution/)。

### 4.2 Mixed-Precision（混合精度）的極意
Tensor Core支援的輸入格式、MMA運算與累加器組合取決於GPU世代及指令/API，並非所有GPU都相同。
FP16和BF16是常見的訓練格式。BF16與FP32一樣有8位元指數位、尾數位較短，因此動態範圍比FP16更大，但不能保證避免梯度消失。
FP8、INT8和INT4僅在部分世代與指令中提供。低精度可能減少資料量並提高理論吞吐量，但精度和實際速度取決於量化/縮放、模型和核心。例如，Hopper的FP8 Tensor Core支援FP8輸入與FP16或FP32累加（[NVIDIA Hopper Architecture](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)）。

## 追補第5章的補充：CUDA記憶體階層與最佳化技巧

要發揮高運算吞吐量，也需要有效率地供應資料。記憶體頻寬或延遲可能成為部分工作負載的瓶頸，但最佳化目標因負載而異。應透過效能分析找出限制因素（[NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#performance-metrics)）。

### 5.1 全域記憶體的合併存取（Coalescing）
全域記憶體是連接至GPU的DRAM，例如HBM或GDDR。容量、頻寬與延遲會因產品和存取條件而異；其存取成本可能高於晶片內記憶體。

當多個執行緒存取相鄰位址時，合併存取是一項重要最佳化，可減少記憶體交易。是否適用及其效益取決於存取模式與效能分析結果。
全域記憶體存取的合併方式取決於GPU世代與存取模式。NVIDIA現行指南指出，在Compute Capability 6.0以上，warp從對齊陣列讀取32個相鄰的32-bit值時會使用4個32-byte交易。位址未對齊或部分執行緒未參與時，交易數可能改變，並非總是一次交易。參見[NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#coalesced-access-to-global-memory)。

若warp內的存取無法合併，可能需要更多記憶體交易並降低有效頻寬。影響取決於對齊、存取模式及GPU世代，沒有固定的效能下降比例。

### 5.2 CUDA C++程式碼範例：矩陣轉置的最佳化與共用記憶體

這是使用共用記憶體的矩陣轉置核心範例。假設 `TILE_DIM=32`、`BLOCK_ROWS=8`、區塊維度為 `(32,8)`，網格維度為 `(ceil(width/TILE_DIM), ceil(height/TILE_DIM))`；省略了主機端啟動程式碼。此範例示範如何安排 tile 內部存取，但不保證效能提升。請在目標矩陣尺寸與 GPU 上測量。

```cpp
// 使用共用記憶體的最佳化矩陣轉置核心
// 設定為 TILE_DIM = 32, BLOCK_ROWS = 8
constexpr int TILE_DIM = 32;
constexpr int BLOCK_ROWS = 8;
__global__ void transposeSharedOptimized(float *odata, const float *idata, int width, int height) {
    // 在此32位float轉置模式中，列寬增加一個元素，以避免按欄讀取時發生Bank衝突
    __shared__ float tile[TILE_DIM][TILE_DIM + 1];

    // 輸入矩陣上的全域索引（讀取用）
    int xIndex = blockIdx.x * TILE_DIM + threadIdx.x;
    int yIndex = blockIdx.y * TILE_DIM + threadIdx.y;

    // 輸出矩陣上的全域索引（寫入用）
    // 交換區塊座標，以計算轉置 tile 中的輸出索引。
    int xIndex_out = blockIdx.y * TILE_DIM + threadIdx.x;
    int yIndex_out = blockIdx.x * TILE_DIM + threadIdx.y;

    // 1. 從全域記憶體讀取至共用記憶體（合併存取）
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex < width && (yIndex + j) < height) {
            // 執行緒讀取連續的位址
            tile[threadIdx.y + j][threadIdx.x] = idata[(yIndex + j) * width + xIndex];
        }
    }

    // 同步區塊內全部執行緒的讀取完成
    __syncthreads();

    // 2. 從共用記憶體寫入至全域記憶體（合併存取）
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex_out < height && (yIndex_out + j) < width) {
            // 從共用記憶體的轉置位置讀出。
            // 這僅適用於此tile形狀與存取模式；不保證其他模式不會發生衝突。
            odata[(yIndex_out + j) * height + xIndex_out] = tile[threadIdx.x][threadIdx.y + j];
        }
    }
}
```

這段程式碼的重點有3個：
**輸入讀取**：在tile的每一列中，相鄰的`threadIdx.x`通道讀取相鄰的float值。邊界tile可能有未啟用的通道；交易數也取決於對齊與配置。
**輸出寫入**：交換區塊座標後，輸出位置沿`threadIdx.x`方向相鄰。邊界可能有通道未啟用，實際交易數也會受對齊等因素影響。
**共享記憶體填補**：`TILE_DIM+1`的列跨度可避免此32位元float轉置存取模式中的Bank衝突。這僅適用於該tile形狀與Bank映射，無法保證任意存取模式都不會衝突。

[NVIDIA CUDA C++ Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/)
### 5.3 快取階層與特殊記憶體
- **L1/L2快取策略**：PTX快取運算子是提示，其效果取決於具體指令。`.cg`會繞過L1並在全域層級（L2及以下）快取；`.cs`表示串流存取或優先逐出處理。這不代表只存取一次的資料通常會繞過L2。參見NVIDIA的[PTX ISA快取運算子](https://docs.nvidia.com/cuda/parallel-thread-execution/#cache-operators)。
- **紋理／表面記憶體與常數記憶體**：紋理與表面讀取會使用針對二維空間區域性最佳化的紋理快取。快取命中可降低 DRAM 頻寬需求，但不一定縮短讀取延遲。Warp 中的執行緒讀取相同位址時，常數記憶體可有效處理；對不同位址的要求會拆分，可能降低吞吐量。參閱 [NVIDIA CUDA 程式設計指南](https://docs.nvidia.com/cuda/cuda-programming-guide/)。

## 追補第6章的補充：深度學習時代中的圖形運算處理器未來

不僅是單一圖形運算處理器的效能提升，系統整體的擴展性也是當前計算科學的尖端領域。

### 6.1 透過NVLink與NVSwitch的超高速互相連接
大型LLM的權重、啟用值與KV快取可能超過單一GPU的記憶體容量，具體取決於模型、精度、批次大小與內容長度。模型平行化（例如張量平行或管線平行）是將工作分配到多張GPU的方法之一。通訊量與頻寬需求取決於平行策略和工作負載；並非所有組態都需要GPU之間每秒傳輸兆位元組級的資料。
NVIDIA系統使用NVLink與NVSwitch進行GPU間通訊。8-GPU HGX系統支援無阻塞通訊；H100這一代的NVLink Switch System曾被描述為可連接最多256個H100 GPU的叢集。這是互連網路，不是一個GPU。 [NVIDIA HGX NVLink/NVSwitch](https://developer.nvidia.com/blog/nvidia-nvlink-and-nvidia-nvswitch-supercharge-large-language-model-inference/); [H100-generation NVLink Switch System](https://developer.nvidia.com/blog/?p=53977).
### 6.2 Transformer Engine與FP8生態系
Transformer Engine提供FP8量化與運算所需的縮放配方，並支援使用Hopper Tensor Core的FP8工作負載。配方包含依據目前張量值決定縮放因子的方法，以及依據最大絕對值（amax）歷史記錄進行的延遲縮放。支援的格式及其對精度與速度的影響取決於配方、模型和硬體；因此無法保證精度，應在實際工作負載上評估結果。

### 6.3 圖形運算處理器叢集的縮放定律與未來展望
OpenAI提出的縮放定律描述語言模型損失與模型規模、資料集規模及訓練運算量之間的經驗關係。這不代表只要增加參數或運算量，能力就能無限制提升。GPU叢集會連接多個獨立GPU，並透過分散式軟體協調；叢集並不會在字面上變成單一GPU。 [OpenAI empirical scaling-law study](https://openai.com/index/scaling-laws-for-neural-language-models/).
光互連與共同封裝光學仍在開發中，其採用情況與時程取決於產品和系統設計。HBM是連接至GPU的DRAM，而晶片內快取位於記憶體階層的另一層。實際設計會因產品世代與工作負載而異。參見 [NVIDIA GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/pdf/GPU-Performance-Background-User-Guide.pdf) 與 [NVIDIA共同封裝光學](https://developer.nvidia.com/blog/how-industry-collaboration-fosters-nvidia-co-packaged-optics/)。
## 專有名詞解釋（Glossary）

- **SM (Streaming Multiprocessor)**： GPU內的主要執行單元，負責排程warp，並包含執行管線以及暫存器、共用記憶體等資源；它與CPU核心並非一對一對應。
- **SIMT (Single Instruction, Multiple Threads)**：Warp內的全部執行緒共用相同指令，並對獨立資料進行運算的GPU獨有執行模型。
- **Warp**：32個執行緒的集合體。硬體排程與指令發出的最小單位。
- **Warp Divergence（分支發散）**：Warp內的執行緒之間分支條件分歧，執行路徑序列化而導致吞吐量降低的現象。
- **Tensor Core（張量核心）**： 用於加速支援的矩陣乘加（MMA）運算之執行單元。支援的資料格式、矩陣形狀與效能會因GPU世代和API而異。
- **合併存取（Coalesced Access）**：硬體會合併warp執行緒對相鄰全域記憶體位址的請求，以減少記憶體交易數量。交易大小與數量取決於GPU世代、存取模式及對齊情況，並非總是一次交易（[NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#coalesced-access-to-global-memory)）。
- **Shared Memory（共用記憶體）**： 由程式設計者管理的晶片內記憶體，用於在執行緒區塊（以及支援組態中的叢集）內交換與重複使用資料。它與L1之間的資源分配因架構而異。
- **Bank Conflict（Bank衝突）**：在共用記憶體中，多個執行緒同時存取同一Bank的不同位址，導致存取被序列化的懲罰。
- **Occupancy（佔用率）**： 核心執行期間常駐於SM的warp數量相對於硬體最大值的比例。較高的佔用率可能有助於隱藏延遲，但不能單獨決定效能。
- **Register Spilling（暫存器退避/溢出）**： 當暫存器需求或資源限制有此需要時，編譯器將執行緒區域值放入本機記憶體的情況。額外的記憶體流量可能影響效能。

## 參考文獻與推薦閱讀清單

1. **NVIDIA CUDA C++ Programming Guide**: CUDA執行模型、記憶體與程式設計功能的官方參考資料 ([CUDA C++ Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/)).2. **NVIDIA Hopper Architecture In-Depth**: NVIDIA關於Hopper SM、Tensor Core、FP8與Transformer Engine的官方資料。具體內容適用於相應世代與產品 ([NVIDIA Hopper Architecture In-Depth](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)).
3. **Computer Architecture: A Quantitative Approach (John L. Hennessy, David A. Patterson)**.
4. **Programming Massively Parallel Processors: A Hands-on Approach (David B. Kirk, Wen-mei W. Hwu)**.
5. **Dissecting the NVIDIA Volta GPU Architecture via Microbenchmarking**: 透過微基準測試與指令分析研究Volta微架構的報告。結論針對受測的Volta組態，不應直接推廣至後續世代 ([arXiv:1804.06826](https://arxiv.org/abs/1804.06826)).

本文所解說的架構知識，或許有部分會隨著硬體的進化而過時，但「最大化頻寬、引出平行性、隱藏延遲」這項根本的物理原則，將作為計算機科學的普遍真理而長存。
