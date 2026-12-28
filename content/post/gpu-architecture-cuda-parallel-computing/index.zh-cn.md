---
title: "GPU大规模并行架构与CUDA：SIMT、Warp和Tensor Core"
description: "介绍SM、Warp调度、Tensor Core与共享内存如何支持GPU上的并行计算。"
slug: "gpu-architecture-cuda-parallel-computing"
date: "2026-10-03T05:00:00+09:00"
categories: ["architecture", "technology"]
tags: ["gpu", "cuda", "parallel-computing", "hardware"]
image: "eyecatch.jpg"
---

# GPU大规模并行架构与CUDA：SIMT、Warp和Tensor Core

支撑现代高级计算科学、人工智能、深度学习（Deep Learning）以及高清晰度计算机图形学的核心技术，正是GPU（Graphics Processing Unit，图形处理器）。本文将深入剖析GPU架构以及在其上运行的并行计算基础架构CUDA（Compute Unified Device Architecture）的物理与硬件层面。这不仅仅是编程语法，我们将从流式多处理器（SM）、SIMT执行模型、Warp调度、Tensor Core以及内存层次结构的视角，彻底解剖硬件“为何如此设计”以及“如何爆发出极限的计算吞吐量”。

## 第1章：CPU与GPU设计理念的分水岭

### 1.1 追求低延迟 vs 追求高吞吐量
CPU和GPU通常在延迟与吞吐量之间采用不同的设计取舍。CPU往往侧重于通用任务的单线程性能，而GPU在大量运算可以并行执行时侧重于高吞吐量。这些只是总体趋势；实际设计取决于架构、产品和工作负载。

CPU可以利用分支预测、乱序执行和缓存来减轻依赖关系及内存等待的影响。这些资源的规模和实现因产品而异，仅凭这些机制并不能保证每项任务都获得更高的单线程性能。

历史上，图形工作负载（包括对大量元素执行着色运算）推动了GPU的发展。现代GPU也具备缓存和控制逻辑。它们会根据设计目标，在这些资源与并行执行资源之间进行权衡；GPU并非只有简单的运算单元。
### 1.2 芯片面积中缓存、控制电路与ALU的分配比例
如何分配硅片（半导体芯片）有限的面积（晶体管预算），决定了两者架构的差异。

- **CPU芯片面积分配**：缓存和控制逻辑所占面积因CPU产品而异。没有依据将“这些结构占每款CPU芯片面积的一半以上”作为普遍结论。
- **GPU芯片面积分配**：GPU将相当一部分芯片面积用于SM内的并行执行单元，同时也包含缓存和控制逻辑。具体比例因产品和代际而异，因此不能笼统地说芯片大部分由CUDA核心构成。NVIDIA将GPU描述为由SM、L2缓存和高带宽DRAM组成的架构（[GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/dl-performance-gpu-background/)）。

GPU并非通过不使用缓存来隐藏内存延迟。它采用包含缓存的内存层次结构，并可在一个warp等待时发出其他就绪warp的指令。能隐藏多少延迟取决于可驻留且就绪的warp数量和指令依赖；占用率本身不能决定性能。参见[NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model)。

## 第2章：SIMT执行模型的本质

### 2.1 SIMD与SIMT的区别
作为并行处理的分类，有弗林分类法（Flynn's taxonomy），GPU的执行模型经常被拿来与SIMD（Single Instruction, Multiple Data）进行比较。CPU的向量扩展指令（如AVX等）是纯粹的SIMD，一条指令同时处理多个数据（例如存储在256位宽寄存器中的8个32位浮点数）。在SIMD中，针对数据的每个元素执行不同的分支（if-else）是非常困难的。 [Intel向量化指南](https://www.intel.com/content/www/us/en/docs/opencl-sdk/developer-guide-processor-graphics/2019-4/vectorization-basics-for-intel-architecture.html)

另一方面，NVIDIA提出的CUDA执行模型被称为**SIMT（Single Instruction, Multiple Threads）**。在SIMT中，多个独立的“线程”形成一个组（后文所述的“Warp”），共享并执行相同的指令。然而，与SIMD不同，SIMT的每个线程都拥有**独立的寄存器状态和指令地址计数器（在编程模型上）**。这使得程序员能够像每个线程都在独立运行一样来编写代码。 这是对编程模型的说明；物理执行细节可能因GPU架构而异。 [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html)

### 2.2 以32个线程为单位的“Warp”
GPU以32个线程组成的warp组织执行。warp调度器会选择就绪的warp，并向其中的活动通道发出一条公共指令。每个通道处理自己的数据；实际执行宽度和并发程度取决于具体架构。
**Reference:** [NVIDIA CUDA Programming Guide: SIMT execution model](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model).
### 2.3 Warp Divergence（分支发散）的物理惩罚

在 CUDA 的 SIMT 模型中，Warp 的活动 Lane 会收到共同的指令。如果一个 Warp 中的 Lane 进入不同分支，则每条必要路径上的指令会在该路径对应的 Lane 处于活动状态时执行，其余 Lane 暂时不活动。编译器也可能把条件分支改写为谓词指令，因此最终指令序列取决于代码和架构。

分支发散可能降低 Lane 利用率或增加执行的指令数。其影响取决于路径长度、参与的线程和生成的指令；存在 32 条可能路径并不意味着整个内核必然慢 32 倍。优化前应通过性能分析确认影响。参见 [NVIDIA CUDA 最佳实践指南](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#branching-and-divergence)。

## 第3章：流式多处理器（SM）的硬件解剖

GPU是由大量**流式多处理器（SM: Streaming Multiprocessor）**集合而成的。SM才是GPU真正的计算引擎。在最新的架构（例如：Hopper H100）中，单个GPU芯片上搭载了100多个SM。 NVIDIA的H100架构白皮书列出：H100 SXM5有132个SM，H100 PCIe有114个SM。 [NVIDIA H100 GPU Architecture Whitepaper](https://resources.nvidia.com/en-us-hopper-architecture)

### 3.1 SM内部的流水线构成
SM子分区的数量和组织方式因GPU架构而异。Warp调度器和指令分派单元将warp指令发送到执行单元。

**Reference:** [NVIDIA Inside Pascal](https://developer.nvidia.com/blog/inside-pascal/).

- **Warp 调度器（Warp Scheduler）**：选择下一条指令已就绪的 Warp，并向其发出该指令。Warp 的执行上下文在其生命周期内保留在 SM 上，因此切换 Warp 不需要将上下文保存到内存。选择另一个可执行的 Warp 有助于隐藏等待时间，但效果取决于可执行 Warp 数量和指令依赖关系，并非总能隐藏延迟（参见 [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#hardware-multithreading)）。
- **调度单元（Dispatch Unit）**: 向被调度的Warp发射指令。
- **CUDA核心（INT32 / FP32 / FP64 ALU）**: 负责实际整数运算和浮点运算的单元。
- **加载/存储单元（LD/ST Unit）**: 负责对内存的读写。
- **特殊功能单元（SFU）**: 专用于高速计算sin、cos、exp、倒数等超越函数的硬件。

流水线细节和指令延迟取决于GPU架构及指令类型。NVIDIA按Compute Capability发布算术吞吐量。发出其他就绪warp的指令可以帮助隐藏延迟，但不能保证流水线始终满载。参见[NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#throughput-of-native-arithmetic-instructions)。

### 3.2 庞大的寄存器文件与寄存器压力
每个SM都有用于保存线程局部值的寄存器文件。其容量因GPU架构而异，是由驻留在SM上的线程共享的有限资源。编译器决定每个线程的寄存器使用量，这会影响可同时驻留的线程块和warp数量。

warp的执行上下文（包括程序计数器和寄存器）在其生命周期内保存在SM上，因此切换warp不需要将该状态保存到内存再恢复。每个线程使用更多寄存器可能减少可同时驻留的warp数量。如果寄存器需求超过可用分配，编译器可能将部分值溢出到本地内存；额外的内存流量可能影响性能。
这里的“本地”描述的是每个线程的逻辑作用域，并不表示它在SM内具有物理片上位置：本地内存实际位于设备内存中。访问开销取决于访问模式和缓存行为。参见 [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#local-memory)。
### 3.3 共享内存（Shared Memory）与Bank冲突
共享内存是由程序员管理的片上存储，用于在线程块（以及受支持配置中的线程块集群）内交换和复用数据。在支持的GPU上，L1与共享内存使用统一的数据缓存资源；可分配容量及其划分取决于架构和内核设置。

共享内存的物理结构被划分为多个独立的模块（通常为32个），称为**内存Bank（Memory Banks）**。连续的32位地址被交错（分配）到不同的Bank中。

当warp访问映射到不同Bank时，可以避免因Bank冲突而串行处理。但这并不表示整条指令会在一个周期内完成；具体行为取决于访问宽度、请求形状和GPU代际。
多个线程访问同一Bank中的不同地址时，请求会被串行处理，从而产生Bank冲突。影响取决于请求和访问模式；冲突度不能直接视为总访问时间的固定倍数。填充（Padding）可能减少矩阵转置等某些模式中的冲突，但应结合实际访问模式和性能分析来确认是否有效。

[CUDA Programming Guide: Shared Memory Access Patterns](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#shared-memory-access-patterns)
## 第4章：Tensor Core的乘加运算流水线

NVIDIA 在 Volta 架构中引入了 Tensor Core，用于加速受支持的矩阵乘法。后续 GPU 世代扩展了支持的数据类型和运算。许多 AI 和深度学习工作负载会使用 Tensor Core，但并非所有任务都会用到它。参见 [NVIDIA Turing Tuning Guide](https://docs.nvidia.com/cuda/turing-tuning-guide/)。
[NVIDIA Volta Architecture Whitepaper](https://images.nvidia.com/content/volta-architecture/pdf/volta-architecture-whitepaper.pdf)
### 4.1 矩阵乘加运算（MMA）的硬件实现
矩阵乘法（GEMM）是神经网络工作负载中的常见计算构件，包括对权重矩阵和激活矩阵进行的运算。矩阵乘加运算可写为 $D = A \times B + C$，其中 A 和 B 的维度相容，C 是累加矩阵，D 是结果矩阵。

Tensor Core是用于加速矩阵乘加（MMA）的专用硬件，处理受支持的数据类型和矩阵片段。支持的形状与数据类型取决于架构和API。Tile尺寸并不意味着4×4或16×16运算能在一个周期内完成。参见[NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/)。
Tensor Core使用专用并行硬件执行MMA，但乘法器数量和加法器组织方式因产品与代际而异。MMA累加器以寄存器片段表示，因此不能笼统地说中间结果从不写入寄存器。详情参见[NVIDIA PTX ISA](https://docs.nvidia.com/cuda/parallel-thread-execution/)。

### 4.2 混合精度（Mixed-Precision）的奥秘
Tensor Core支持的输入格式、MMA运算和累加器组合取决于GPU代际及指令/API，并非所有GPU都相同。
FP16和BF16是常见的训练格式。BF16与FP32一样有8位指数位、尾数位较短，因此动态范围比FP16更大，但不能保证避免梯度消失。
FP8、INT8和INT4仅在部分代际与指令中提供。低精度可能减少数据量并提高理论吞吐量，但精度和实际速度取决于量化/缩放、模型和内核。例如，Hopper的FP8 Tensor Core支持FP8输入与FP16或FP32累加（[NVIDIA Hopper Architecture](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)）。

## 第5章：CUDA内存层次结构与优化技术

要发挥高计算吞吐量，也需要高效供数。内存带宽或延迟可能成为某些工作负载的瓶颈，但优化目标因负载而异。应通过性能分析定位限制因素（[NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#performance-metrics)）。
Tensor Core支持的输入格式、MMA运算和累加器组合取决于GPU代际及指令/API，并非所有GPU都相同。
FP16和BF16是常见的训练格式。BF16与FP32一样有8位指数位、尾数位较短，因此动态范围比FP16更大，但不能保证避免梯度消失。
FP8、INT8和INT4仅在部分代际与指令中提供。低精度可能减少数据量并提高理论吞吐量，但精度和实际速度取决于量化/缩放、模型和内核。例如，Hopper的FP8 Tensor Core支持FP8输入与FP16或FP32累加（[NVIDIA Hopper Architecture](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)）。
### 5.1 全局内存的合并访问
全局内存是连接到GPU的DRAM，例如HBM或GDDR。容量、带宽和延迟因产品与访问条件而异；访问成本可能高于片上内存。

当多个线程访问相邻地址时，合并访问是一项重要优化，可减少内存事务。是否适用及其收益取决于访问模式和性能分析结果。
全局内存访问的合并方式取决于GPU代际和访问模式。NVIDIA现行指南显示，在Compute Capability 6.0及更高版本中，warp从对齐数组读取32个相邻的32-bit值时会使用4个32-byte事务。地址未对齐或部分线程未参与时，事务数可能变化，并非总是一次事务。参见[NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#coalesced-access-to-global-memory)。

如果warp内的访问无法合并，可能需要更多内存事务并降低有效带宽。影响取决于对齐、访问模式和GPU代际，没有固定的性能下降比例。

### 5.2 CUDA C++代码示例：矩阵转置的优化与共享内存

这是一个使用共享内存的矩阵转置内核示例。假设 `TILE_DIM=32`、`BLOCK_ROWS=8`、线程块维度为 `(32,8)`，网格维度为 `(ceil(width/TILE_DIM), ceil(height/TILE_DIM))`；省略了主机端启动代码。该示例展示如何安排 tile 内部访问，但不保证性能提升。请在目标矩阵尺寸和 GPU 上测量。

```cpp
// 使用共享内存优化的矩阵转置内核
// 设置为 TILE_DIM = 32, BLOCK_ROWS = 8
constexpr int TILE_DIM = 32;
constexpr int BLOCK_ROWS = 8;
__global__ void transposeSharedOptimized(float *odata, const float *idata, int width, int height) {
    // 在此32位float转置模式中，行宽增加一个元素，以避免按列读取时发生Bank冲突
    __shared__ float tile[TILE_DIM][TILE_DIM + 1];

    // 输入矩阵上的全局索引（用于读取）
    int xIndex = blockIdx.x * TILE_DIM + threadIdx.x;
    int yIndex = blockIdx.y * TILE_DIM + threadIdx.y;

    // 输出矩阵上的全局索引（用于写入）
    // 交换块坐标，以计算转置 tile 中的输出索引。
    int xIndex_out = blockIdx.y * TILE_DIM + threadIdx.x;
    int yIndex_out = blockIdx.x * TILE_DIM + threadIdx.y;

    // 1. 从全局内存读取到共享内存（合并访问）
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex < width && (yIndex + j) < height) {
            // 线程读取连续的地址
            tile[threadIdx.y + j][threadIdx.x] = idata[(yIndex + j) * width + xIndex];
        }
    }

    // 同步块内所有线程，确保读取完成
    __syncthreads();

    // 2. 从共享内存写入到全局内存（合并访问）
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex_out < height && (yIndex_out + j) < width) {
            // 从共享内存中按转置后的位置读出。
            // 这只适用于此tile形状和访问模式；不保证其他模式不会发生冲突。
            odata[(yIndex_out + j) * height + xIndex_out] = tile[threadIdx.x][threadIdx.y + j];
        }
    }
}
```

这段代码有3个要点：
**输入读取**：在tile的每一行中，相邻的`threadIdx.x`通道读取相邻的float值。边缘tile可能有不活动通道；事务数量也取决于对齐和布局。
**输出写入**：交换块坐标后，输出位置沿`threadIdx.x`方向相邻。边缘可能有通道不活动，实际事务数量还取决于对齐等因素。
**共享内存填充**：`TILE_DIM+1`的行跨度可避免此32位float转置访问模式中的Bank冲突。这只适用于该tile形状和Bank映射，并不保证任意访问模式都无冲突。

[NVIDIA CUDA C++ Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/)
### 5.3 缓存层次与特殊内存
- **L1/L2缓存策略**：PTX缓存操作符是提示，其效果取决于具体指令。`.cg`绕过L1并在全局层级（L2及以下）缓存，`.cs`表示流式访问或优先驱逐处理。这不意味着只访问一次的数据通常会绕过L2。参见NVIDIA的[PTX ISA缓存操作符](https://docs.nvidia.com/cuda/parallel-thread-execution/#cache-operators)。
- **纹理/表面内存与常量内存**：纹理和表面读取使用针对二维空间局部性优化的纹理缓存。缓存命中可降低 DRAM 带宽需求，但不一定缩短读取延迟。Warp 中的线程读取同一地址时，常量内存可以高效服务；对不同地址的请求会拆分，可能降低吞吐量。参见 [NVIDIA CUDA 编程指南](https://docs.nvidia.com/cuda/cuda-programming-guide/)。

## 第6章：深度学习时代下GPU的未来

当前计算科学的前沿不仅在于提升单个GPU的性能，更在于整个系统的扩展。

### 6.1 通过NVLink和NVSwitch实现的超高速互连
大型LLM的权重、激活值和KV缓存可能超过单个GPU的内存容量，具体取决于模型、精度、批量大小和上下文长度。模型并行（如张量并行或流水线并行）是将工作分配到多块GPU的一种方式。通信量和带宽需求取决于并行策略与工作负载；并非所有配置都需要GPU之间每秒传输太字节级的数据。
NVIDIA系统使用NVLink和NVSwitch进行GPU间通信。8-GPU HGX系统支持无阻塞通信；H100这一代的NVLink Switch System曾被描述为可连接最多256个H100 GPU的集群。这是互连网络，不是一个GPU。 [NVIDIA HGX NVLink/NVSwitch](https://developer.nvidia.com/blog/nvidia-nvlink-and-nvidia-nvswitch-supercharge-large-language-model-inference/); [H100-generation NVLink Switch System](https://developer.nvidia.com/blog/?p=53977).
### 6.2 Transformer Engine与FP8生态系统
Transformer Engine提供FP8量化与计算所需的缩放方案，并支持使用Hopper Tensor Core的FP8工作负载。方案包括依据当前张量值确定缩放因子的方法，以及依据最大绝对值（amax）历史记录进行的延迟缩放。支持的格式以及对精度和速度的影响取决于方案、模型和硬件；因此不能保证精度，应在实际工作负载上评估结果。

### 6.3 GPU集群的缩放定律与未来展望
OpenAI提出的缩放定律描述了语言模型损失与模型规模、数据集规模和训练计算量之间的经验关系。它并不保证仅增加参数量或计算量就能让能力无限提升。GPU集群将多个独立GPU互连，并由分布式软件协调；集群并不会字面上变成一块GPU。 [OpenAI empirical scaling-law study](https://openai.com/index/scaling-laws-for-neural-language-models/).
光互连和共封装光学仍在开发中，其采用情况和时间取决于产品与系统设计。HBM是连接到GPU的DRAM，而片上缓存位于存储层级的另一层。实际设计会因产品代际和工作负载而异。参见 [NVIDIA GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/pdf/GPU-Performance-Background-User-Guide.pdf) 和 [NVIDIA共封装光学](https://developer.nvidia.com/blog/how-industry-collaboration-fosters-nvidia-co-packaged-optics/)。
## 【追加论述】GPU中调度与占用率的数学分析

支撑现代高级计算科学、人工智能、深度学习（Deep Learning）以及高清晰度计算机图形学的核心技术，正是图形运算处理器（Graphics Processing Unit）。本文将深入剖析图形运算处理器的架构以及在其上运行的并行计算基础架构CUDA（Compute Unified Device Architecture）的物理与硬件层面。这不仅仅是编程语法，我们将从流式多处理器（SM）、SIMT执行模型、Warp调度、Tensor Core以及内存层次结构的视角，彻底解剖硬件“为何如此设计”以及“如何爆发出极限的计算吞吐量”。

$$
\mathrm{Occupancy} = \frac{\text{active warps per SM}}{\text{maximum supported active warps per SM}}
$$

驻留warp数量受寄存器、共享内存等资源以及架构上限约束。占用率提高并不保证性能提高；它能否帮助隐藏延迟取决于工作负载。应结合实测和 [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#occupancy) 进行评估。
## 补充第1章的说明：通用运算处理器与图形运算处理器设计理念的分水岭

### 1.1 追求低延迟 vs 追求高吞吐量
CPU和GPU通常在延迟与吞吐量之间采用不同的设计取舍。CPU往往侧重于通用任务的单线程性能，而GPU在大量运算可以并行执行时侧重于高吞吐量。这些只是总体趋势；实际设计取决于架构、产品和工作负载。

CPU可以利用分支预测、乱序执行和缓存来减轻依赖关系及内存等待的影响。这些资源的规模和实现因产品而异，仅凭这些机制并不能保证每项任务都获得更高的单线程性能。

历史上，图形工作负载（包括对大量元素执行着色运算）推动了GPU的发展。现代GPU也具备缓存和控制逻辑。它们会根据设计目标，在这些资源与并行执行资源之间进行权衡；GPU并非只有简单的运算单元。
### 1.2 芯片面积中缓存、控制电路与ALU的分配比例
如何分配硅片（半导体芯片）有限的面积（晶体管预算），决定了两者架构的差异。

- **CPU芯片面积分配**：缓存和控制逻辑所占面积因CPU产品而异。没有依据将“这些结构占每款CPU芯片面积的一半以上”作为普遍结论。
- **GPU芯片面积分配**：GPU将相当一部分芯片面积用于SM内的并行执行单元，同时也包含缓存和控制逻辑。具体比例因产品和代际而异，因此不能笼统地说芯片大部分由CUDA核心构成。NVIDIA将GPU描述为由SM、L2缓存和高带宽DRAM组成的架构（[GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/dl-performance-gpu-background/)）。

GPU并非通过不使用缓存来隐藏内存延迟。它采用包含缓存的内存层次结构，并可在一个warp等待时发出其他就绪warp的指令。能隐藏多少延迟取决于可驻留且就绪的warp数量和指令依赖；占用率本身不能决定性能。参见[NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model)。

## 补充第2章的说明：SIMT执行模型的本质

### 2.1 SIMD与SIMT的区别
作为并行处理的分类，有弗林分类法（Flynn's taxonomy），GPU的执行模型经常被拿来与SIMD（Single Instruction, Multiple Data）进行比较。CPU的向量扩展指令（如AVX等）是纯粹的SIMD，一条指令同时处理多个数据（例如存储在256位宽寄存器中的8个32位浮点数）。在SIMD中，针对数据的每个元素执行不同的分支（if-else）是非常困难的。 [Intel向量化指南](https://www.intel.com/content/www/us/en/docs/opencl-sdk/developer-guide-processor-graphics/2019-4/vectorization-basics-for-intel-architecture.html)

另一方面，NVIDIA提出的CUDA执行模型被称为**SIMT（Single Instruction, Multiple Threads）**。在SIMT中，多个独立的“线程”形成一个组（后文所述的“Warp”），共享并执行相同的指令。然而，与SIMD不同，SIMT的每个线程都拥有**独立的寄存器状态和指令地址计数器（在编程模型上）**。这使得程序员能够像每个线程都在独立运行一样来编写代码。 这是对编程模型的说明；物理执行细节可能因GPU架构而异。 [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html)

### 2.2 以32个线程为单位的“Warp”
GPU以32个线程组成的warp组织执行。warp调度器会选择就绪的warp，并向其中的活动通道发出一条公共指令。每个通道处理自己的数据；实际执行宽度和并发程度取决于具体架构。
**Reference:** [NVIDIA CUDA Programming Guide: SIMT execution model](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model).
### 2.3 Warp Divergence（分支发散）的物理惩罚

在 CUDA 的 SIMT 模型中，Warp 的活动 Lane 会收到共同的指令。如果一个 Warp 中的 Lane 进入不同分支，则每条必要路径上的指令会在该路径对应的 Lane 处于活动状态时执行，其余 Lane 暂时不活动。编译器也可能把条件分支改写为谓词指令，因此最终指令序列取决于代码和架构。

分支发散可能降低 Lane 利用率或增加执行的指令数。其影响取决于路径长度、参与的线程和生成的指令；存在 32 条可能路径并不意味着整个内核必然慢 32 倍。优化前应通过性能分析确认影响。参见 [NVIDIA CUDA 最佳实践指南](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#branching-and-divergence)。

## 补充第3章的说明：流式多处理器（SM）的硬件解剖

图形运算处理器是由大量**流式多处理器（SM: Streaming Multiprocessor）**集合而成的。SM才是图形运算处理器真正的计算引擎。在最新的架构（例如：Hopper H100）中，单个图形运算处理器芯片上搭载了100多个SM。 NVIDIA的H100架构白皮书列出：H100 SXM5有132个SM，H100 PCIe有114个SM。 [NVIDIA H100 GPU Architecture Whitepaper](https://resources.nvidia.com/en-us-hopper-architecture)

### 3.1 SM内部的流水线构成
SM子分区的数量和组织方式因GPU架构而异。Warp调度器和指令分派单元将warp指令发送到执行单元。

**Reference:** [NVIDIA Inside Pascal](https://developer.nvidia.com/blog/inside-pascal/).

- **Warp 调度器（Warp Scheduler）**：选择下一条指令已就绪的 Warp，并向其发出该指令。Warp 的执行上下文在其生命周期内保留在 SM 上，因此切换 Warp 不需要将上下文保存到内存。选择另一个可执行的 Warp 有助于隐藏等待时间，但效果取决于可执行 Warp 数量和指令依赖关系，并非总能隐藏延迟（参见 [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#hardware-multithreading)）。
- **调度单元（Dispatch Unit）**: 向被调度的Warp发射指令。
- **CUDA核心（INT32 / FP32 / FP64 ALU）**: 负责实际整数运算和浮点运算的单元。
- **加载/存储单元（LD/ST Unit）**: 负责对内存的读写。
- **特殊功能单元（SFU）**: 专用于高速计算sin、cos、exp、倒数等超越函数的硬件。

流水线细节和指令延迟取决于GPU架构及指令类型。NVIDIA按Compute Capability发布算术吞吐量。发出其他就绪warp的指令可以帮助隐藏延迟，但不能保证流水线始终满载。参见[NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#throughput-of-native-arithmetic-instructions)。

### 3.2 庞大的寄存器文件与寄存器压力
每个SM都有用于保存线程局部值的寄存器文件。其容量因GPU架构而异，是由驻留在SM上的线程共享的有限资源。编译器决定每个线程的寄存器使用量，这会影响可同时驻留的线程块和warp数量。

warp的执行上下文（包括程序计数器和寄存器）在其生命周期内保存在SM上，因此切换warp不需要将该状态保存到内存再恢复。每个线程使用更多寄存器可能减少可同时驻留的warp数量。如果寄存器需求超过可用分配，编译器可能将部分值溢出到本地内存；额外的内存流量可能影响性能。
这里的“本地”描述的是每个线程的逻辑作用域，并不表示它在SM内具有物理片上位置：本地内存实际位于设备内存中。访问开销取决于访问模式和缓存行为。参见 [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#local-memory)。
### 3.3 共享内存（Shared Memory）与Bank冲突
共享内存是由程序员管理的片上存储，用于在线程块（以及受支持配置中的线程块集群）内交换和复用数据。在支持的GPU上，L1与共享内存使用统一的数据缓存资源；可分配容量及其划分取决于架构和内核设置。

共享内存的物理结构被划分为多个独立的模块（通常为32个），称为**内存Bank（Memory Banks）**。连续的32位地址被交错（分配）到不同的Bank中。

当warp访问映射到不同Bank时，可以避免因Bank冲突而串行处理。但这并不表示整条指令会在一个周期内完成；具体行为取决于访问宽度、请求形状和GPU代际。
多个线程访问同一Bank中的不同地址时，请求会被串行处理，从而产生Bank冲突。影响取决于请求和访问模式；冲突度不能直接视为总访问时间的固定倍数。填充（Padding）可能减少矩阵转置等某些模式中的冲突，但应结合实际访问模式和性能分析来确认是否有效。

[CUDA Programming Guide: Shared Memory Access Patterns](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#shared-memory-access-patterns)
## 补充第4章的说明：Tensor Core的乘加运算流水线

NVIDIA 在 Volta 架构中引入了 Tensor Core，用于加速受支持的矩阵乘法。后续 GPU 世代扩展了支持的数据类型和运算。许多 AI 和深度学习工作负载会使用 Tensor Core，但并非所有任务都会用到它。参见 [NVIDIA Turing Tuning Guide](https://docs.nvidia.com/cuda/turing-tuning-guide/)。
[NVIDIA Volta Architecture Whitepaper](https://images.nvidia.com/content/volta-architecture/pdf/volta-architecture-whitepaper.pdf)

运算。许多 AI 和深度学习工作负载会使用 Tensor Core，但并非所有任务都会用到它。参见 [NVIDIA Turing Tuning Guide](https://docs.nvidia.com/cuda/turing-tuning-guide/)。
### 4.1 矩阵乘加运算（MMA）的硬件实现
矩阵乘法（GEMM）是神经网络工作负载中的常见计算构件，包括对权重矩阵和激活矩阵进行的运算。矩阵乘加运算可写为 $D = A \times B + C$，其中 A 和 B 的维度相容，C 是累加矩阵，D 是结果矩阵。

Tensor Core是用于加速矩阵乘加（MMA）的专用硬件，处理受支持的数据类型和矩阵片段。支持的形状与数据类型取决于架构和API。Tile尺寸并不意味着4×4或16×16运算能在一个周期内完成。参见[NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/)。
Tensor Core使用专用并行硬件执行MMA，但乘法器数量和加法器组织方式因产品与代际而异。MMA累加器以寄存器片段表示，因此不能笼统地说中间结果从不写入寄存器。详情参见[NVIDIA PTX ISA](https://docs.nvidia.com/cuda/parallel-thread-execution/)。

### 4.2 混合精度（Mixed-Precision）的奥秘
Tensor Core支持的输入格式、MMA运算和累加器组合取决于GPU代际及指令/API，并非所有GPU都相同。
FP16和BF16是常见的训练格式。BF16与FP32一样有8位指数位、尾数位较短，因此动态范围比FP16更大，但不能保证避免梯度消失。
FP8、INT8和INT4仅在部分代际与指令中提供。低精度可能减少数据量并提高理论吞吐量，但精度和实际速度取决于量化/缩放、模型和内核。例如，Hopper的FP8 Tensor Core支持FP8输入与FP16或FP32累加（[NVIDIA Hopper Architecture](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)）。

## 补充第5章的说明：CUDA内存层次结构与优化技术

要发挥高计算吞吐量，也需要高效供数。内存带宽或延迟可能成为某些工作负载的瓶颈，但优化目标因负载而异。应通过性能分析定位限制因素（[NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#performance-metrics)）。

### 5.1 全局内存的合并访问
全局内存是连接到GPU的DRAM，例如HBM或GDDR。容量、带宽和延迟因产品与访问条件而异；访问成本可能高于片上内存。

当多个线程访问相邻地址时，合并访问是一项重要优化，可减少内存事务。是否适用及其收益取决于访问模式和性能分析结果。
全局内存访问的合并方式取决于GPU代际和访问模式。NVIDIA现行指南显示，在Compute Capability 6.0及更高版本中，warp从对齐数组读取32个相邻的32-bit值时会使用4个32-byte事务。地址未对齐或部分线程未参与时，事务数可能变化，并非总是一次事务。参见[NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#coalesced-access-to-global-memory)。

如果warp内的访问无法合并，可能需要更多内存事务并降低有效带宽。影响取决于对齐、访问模式和GPU代际，没有固定的性能下降比例。

### 5.2 CUDA C++代码示例：矩阵转置的优化与共享内存

这是一个使用共享内存的矩阵转置内核示例。假设 `TILE_DIM=32`、`BLOCK_ROWS=8`、线程块维度为 `(32,8)`，网格维度为 `(ceil(width/TILE_DIM), ceil(height/TILE_DIM))`；省略了主机端启动代码。该示例展示如何安排 tile 内部访问，但不保证性能提升。请在目标矩阵尺寸和 GPU 上测量。

```cpp
// 使用共享内存优化的矩阵转置内核
// 设置为 TILE_DIM = 32, BLOCK_ROWS = 8
constexpr int TILE_DIM = 32;
constexpr int BLOCK_ROWS = 8;
__global__ void transposeSharedOptimized(float *odata, const float *idata, int width, int height) {
    // 在此32位float转置模式中，行宽增加一个元素，以避免按列读取时发生Bank冲突
    __shared__ float tile[TILE_DIM][TILE_DIM + 1];

    // 输入矩阵上的全局索引（用于读取）
    int xIndex = blockIdx.x * TILE_DIM + threadIdx.x;
    int yIndex = blockIdx.y * TILE_DIM + threadIdx.y;

    // 输出矩阵上的全局索引（用于写入）
    // 交换块坐标，以计算转置 tile 中的输出索引。
    int xIndex_out = blockIdx.y * TILE_DIM + threadIdx.x;
    int yIndex_out = blockIdx.x * TILE_DIM + threadIdx.y;

    // 1. 从全局内存读取到共享内存（合并访问）
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex < width && (yIndex + j) < height) {
            // 线程读取连续的地址
            tile[threadIdx.y + j][threadIdx.x] = idata[(yIndex + j) * width + xIndex];
        }
    }

    // 同步块内所有线程，确保读取完成
    __syncthreads();

    // 2. 从共享内存写入到全局内存（合并访问）
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex_out < height && (yIndex_out + j) < width) {
            // 从共享内存中按转置后的位置读出。
            // 这只适用于此tile形状和访问模式；不保证其他模式不会发生冲突。
            odata[(yIndex_out + j) * height + xIndex_out] = tile[threadIdx.x][threadIdx.y + j];
        }
    }
}
```

这段代码有3个要点：
**输入读取**：在tile的每一行中，相邻的`threadIdx.x`通道读取相邻的float值。边缘tile可能有不活动通道；事务数量也取决于对齐和布局。
**输出写入**：交换块坐标后，输出位置沿`threadIdx.x`方向相邻。边缘可能有通道不活动，实际事务数量还取决于对齐等因素。
**共享内存填充**：`TILE_DIM+1`的行跨度可避免此32位float转置访问模式中的Bank冲突。这只适用于该tile形状和Bank映射，并不保证任意访问模式都无冲突。

[NVIDIA CUDA C++ Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/)
### 5.3 缓存层次与特殊内存
- **L1/L2缓存策略**：PTX缓存操作符是提示，其效果取决于具体指令。`.cg`绕过L1并在全局层级（L2及以下）缓存，`.cs`表示流式访问或优先驱逐处理。这不意味着只访问一次的数据通常会绕过L2。参见NVIDIA的[PTX ISA缓存操作符](https://docs.nvidia.com/cuda/parallel-thread-execution/#cache-operators)。
- **纹理/表面内存与常量内存**：纹理和表面读取使用针对二维空间局部性优化的纹理缓存。缓存命中可降低 DRAM 带宽需求，但不一定缩短读取延迟。Warp 中的线程读取同一地址时，常量内存可以高效服务；对不同地址的请求会拆分，可能降低吞吐量。参见 [NVIDIA CUDA 编程指南](https://docs.nvidia.com/cuda/cuda-programming-guide/)。

## 补充第6章的说明：深度学习时代下图形运算处理器的未来

当前计算科学的前沿不仅在于提升单个图形运算处理器的性能，更在于整个系统的扩展。

### 6.1 通过NVLink和NVSwitch实现的超高速互连
大型LLM的权重、激活值和KV缓存可能超过单个GPU的内存容量，具体取决于模型、精度、批量大小和上下文长度。模型并行（如张量并行或流水线并行）是将工作分配到多块GPU的一种方式。通信量和带宽需求取决于并行策略与工作负载；并非所有配置都需要GPU之间每秒传输太字节级的数据。
NVIDIA系统使用NVLink和NVSwitch进行GPU间通信。8-GPU HGX系统支持无阻塞通信；H100这一代的NVLink Switch System曾被描述为可连接最多256个H100 GPU的集群。这是互连网络，不是一个GPU。 [NVIDIA HGX NVLink/NVSwitch](https://developer.nvidia.com/blog/nvidia-nvlink-and-nvidia-nvswitch-supercharge-large-language-model-inference/); [H100-generation NVLink Switch System](https://developer.nvidia.com/blog/?p=53977).
### 6.2 Transformer Engine与FP8生态系统
Transformer Engine提供FP8量化与计算所需的缩放方案，并支持使用Hopper Tensor Core的FP8工作负载。方案包括依据当前张量值确定缩放因子的方法，以及依据最大绝对值（amax）历史记录进行的延迟缩放。支持的格式以及对精度和速度的影响取决于方案、模型和硬件；因此不能保证精度，应在实际工作负载上评估结果。

### 6.3 图形运算处理器集群的缩贴定律与未来展望
OpenAI提出的缩放定律描述了语言模型损失与模型规模、数据集规模和训练计算量之间的经验关系。它并不保证仅增加参数量或计算量就能让能力无限提升。GPU集群将多个独立GPU互连，并由分布式软件协调；集群并不会字面上变成一块GPU。 [OpenAI empirical scaling-law study](https://openai.com/index/scaling-laws-for-neural-language-models/).
光互连和共封装光学仍在开发中，其采用情况和时间取决于产品与系统设计。HBM是连接到GPU的DRAM，而片上缓存位于存储层级的另一层。实际设计会因产品代际和工作负载而异。参见 [NVIDIA GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/pdf/GPU-Performance-Background-User-Guide.pdf) 和 [NVIDIA共封装光学](https://developer.nvidia.com/blog/how-industry-collaboration-fosters-nvidia-co-packaged-optics/)。
## 专业术语解说（Glossary）

- **SM (Streaming Multiprocessor)**: GPU中的主要执行单元，负责调度warp，并包含执行流水线以及寄存器、共享内存等资源；它与CPU核心并非一对一对应。
- **SIMT (Single Instruction, Multiple Threads)**: 一种GPU特有的执行模型，Warp内的所有线程共享同一条指令，同时对各自独立的数据进行运算。
- **Warp (Warp)**: 32个线程的集合体。硬件调度和指令发射的最小单位。
- **Warp Divergence (分支发散)**: Warp内的线程间产生分支条件分歧，导致执行路径串行化从而吞吐量下降的现象。
- **Tensor Core (张量核心)**: 用于加速受支持矩阵乘加（MMA）运算的执行单元。支持的数据格式、矩阵形状和性能因GPU代际与API而异。
- **合并访问（Coalesced Access）**：硬件将warp线程对相邻全局内存地址的请求合并处理，以减少内存事务数量。事务大小和数量取决于GPU代际、访问模式与对齐情况，并非总是一次事务（[NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#coalesced-access-to-global-memory)）。
- **Shared Memory (共享内存)**: 由程序员管理的片上内存，用于在线程块（以及受支持配置中的集群）内交换和复用数据。它与L1之间的资源分配因架构而异。
- **Bank Conflict (Bank冲突)**: 在共享内存中，当多个线程同时访问同一Bank的不同地址时，访问被串行化而产生的惩罚。
- **Occupancy (占用率)**: 内核运行期间驻留在SM上的warp数量相对于硬件最大值的比例。较高的占用率可能有助于隐藏延迟，但不能单独决定性能。
- **Register Spilling (寄存器溢出)**: 当寄存器需求或资源限制需要时，编译器将线程局部值放入本地内存的情况。由此产生的额外内存流量可能影响性能。

## 参考文献及推荐阅读列表

1. **NVIDIA CUDA C++ Programming Guide**: CUDA执行模型、内存和编程功能的官方参考资料 ([CUDA C++ Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/)).2. **NVIDIA Hopper Architecture In-Depth**: NVIDIA关于Hopper SM、Tensor Core、FP8和Transformer Engine的官方资料。具体信息适用于相应代际和产品 ([NVIDIA Hopper Architecture In-Depth](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)).
3. **Computer Architecture: A Quantitative Approach (John L. Hennessy, David A. Patterson)**.
4. **Programming Massively Parallel Processors: A Hands-on Approach (David B. Kirk, Wen-mei W. Hwu)**.
5. **Dissecting the NVIDIA Volta GPU Architecture via Microbenchmarking**: 通过微基准测试和指令分析研究Volta微架构的报告。结论针对所测试的Volta配置，不应直接推广到后续代际 ([arXiv:1804.06826](https://arxiv.org/abs/1804.06826)).

本文所解说的架构知识，部分内容可能会随着硬件的进化而过时，但是“最大化带宽、挖掘并行性、隐藏延迟”这一根本的物理原则，将作为计算机科学的普遍真理长存。
