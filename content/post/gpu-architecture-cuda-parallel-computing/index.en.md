---
title: "GPU Massively Parallel Architecture and CUDA: SIMT, Warps, and Tensor Cores"
description: "How SMs, warp scheduling, Tensor Cores, and shared memory support parallel computing on GPUs."
slug: "gpu-architecture-cuda-parallel-computing"
date: "2026-10-03T05:00:00+09:00"
categories: ["architecture", "technology"]
tags: ["gpu", "cuda", "parallel-computing", "hardware"]
image: "eyecatch.jpg"
---

# GPU Massively Parallel Architecture and CUDA: SIMT, Warps, and Tensor Cores

The foundational technology supporting modern advanced computational science, artificial intelligence, deep learning, and high-definition computer graphics is the GPU (Graphics Processing Unit). In this article, we will deeply delve into the architecture of the GPU and the physical and hardware aspects of CUDA (Compute Unified Device Architecture), the parallel computing platform that runs on it. Rather than just programming syntax, we will thoroughly dissect "why the hardware is designed the way it is" and "how it achieves extreme computational throughput" from the perspectives of Streaming Multiprocessors (SM), the SIMT execution model, warp scheduling, tensor cores, and the memory hierarchy.

## Chapter 1: The Divergence in Design Philosophy Between CPU and GPU

### 1.1 Pursuit of Low Latency vs. Pursuit of High Throughput
CPUs and GPUs are often designed with different balances between latency and throughput. CPUs tend to provide strong per-thread performance for general-purpose work, while GPUs target high throughput when many operations can run in parallel. These are broad tendencies; the actual design varies by architecture, product, and workload.

A CPU may use branch prediction, out-of-order execution, and caches to reduce the effects of dependencies and memory waits. The size and implementation of these resources vary across products, and they do not by themselves guarantee higher single-thread performance for every task.

Graphics workloads, including applying shading operations to many elements, historically helped drive GPU development. Modern GPUs also contain caches and control logic. Their designs balance those resources with parallel execution resources according to the design goals; GPUs are not made up only of simple arithmetic units.
### 1.2 Die Area Allocation Ratio of Cache, Control Circuits, and ALUs
How the limited area (transistor budget) of a silicon die (semiconductor chip) is allocated determines the architectural differences between the two.

- **CPU Die Area Allocation**: The area devoted to caches and control logic varies by CPU. There is no basis for a general claim that these structures occupy more than half of every CPU die.
- **GPU Die Area Allocation**: GPUs devote substantial area to parallel execution units within SMs, while also including caches and control logic. The proportions vary by product and generation, so it is not generally true that most of the die is CUDA cores. NVIDIA describes GPUs as comprising SMs, L2 cache, and high-bandwidth DRAM ([GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/dl-performance-gpu-background/)).

GPUs do not hide memory latency by avoiding caches. They use a memory hierarchy that includes caches and can issue instructions from other eligible warps while one warp waits. How much latency is hidden depends on resident eligible warps and instruction dependencies; occupancy alone does not determine performance. See the [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model).

## Chapter 2: The Essence of the SIMT Execution Model

### 2.1 The Difference Between SIMD and SIMT
While Flynn's taxonomy exists as a classification of parallel processing, the GPU's execution model is often compared to SIMD (Single Instruction, Multiple Data). CPU vector extension instructions (such as AVX) are purely SIMD, processing multiple pieces of data (e.g., eight 32-bit floating-point numbers stored in a 256-bit wide register) simultaneously with a single instruction. In SIMD, it is very difficult to execute different branches (if-else) for each element of data. [Intel vectorization guide](https://www.intel.com/content/www/us/en/docs/opencl-sdk/developer-guide-processor-graphics/2019-4/vectorization-basics-for-intel-architecture.html)

On the other hand, the execution model of CUDA advocated by NVIDIA is called **SIMT (Single Instruction, Multiple Threads)**. In SIMT, multiple independent "threads" form a group (a "warp," described later) and share and execute the same instruction. However, unlike SIMD, each thread in SIMT has an **independent register state and instruction address counter (in the programming model)**. This allows programmers to write code as if each thread were operating independently. This describes the programming model; physical execution details can vary by GPU architecture. [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html)

### 2.2 The 32-Thread "Warp"
A GPU organizes execution into 32-thread warps. The warp scheduler selects an eligible warp and issues a common instruction to its active lanes. Each lane operates on its own data, while the physical execution width and concurrency depend on the architecture.
**Reference:** [NVIDIA CUDA Programming Guide: SIMT execution model](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model).
### 2.3 The Physical Penalty of Warp Divergence

In CUDA’s SIMT model, a common instruction is issued to the active lanes of a warp. When lanes in a warp take different branch paths, the instructions for each required path execute with the lanes on that path active and the others inactive. A compiler may also transform a conditional branch into predicated instructions, so the generated instruction sequence depends on the code and architecture.

Divergence can reduce lane utilization or increase the instructions executed. Its impact depends on path length, participating threads, and the generated instructions; 32 possible paths do not necessarily make the whole kernel 32 times slower. Profile the effect before optimizing. See NVIDIA’s [CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#branching-and-divergence).

## Chapter 3: Hardware Anatomy of the Streaming Multiprocessor (SM)

A GPU is constructed as a collection of numerous **Streaming Multiprocessors (SMs)**. The SM is the true computation engine of the GPU. In modern architectures (e.g., Hopper H100), over 100 SMs are mounted on a single GPU die. NVIDIA’s H100 architecture whitepaper lists 132 SMs for H100 SXM5 and 114 SMs for H100 PCIe. [NVIDIA H100 GPU Architecture Whitepaper](https://resources.nvidia.com/en-us-hopper-architecture)

### 3.1 Pipeline Structure Inside the SM
The number and organization of SM sub-partitions vary by GPU architecture. Warp schedulers and dispatch units issue warp instructions to execution units.

**Reference:** [NVIDIA Inside Pascal](https://developer.nvidia.com/blog/inside-pascal/).

- **Warp Scheduler**: Selects a warp whose next instruction is ready and issues that instruction. A warp’s execution context stays on the SM for its lifetime, so switching warps does not incur a context-save cost. Selecting another eligible warp can help hide wait time, but latency hiding depends on eligible warps and instruction dependencies and is not guaranteed ([NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#hardware-multithreading)).
- **Dispatch Unit**: Issues instructions to scheduled warps.
- **CUDA Cores (INT32 / FP32 / FP64 ALU)**: Units that perform actual integer and floating-point arithmetic.
- **Load/Store Unit (LD/ST Unit)**: Handles reading from and writing to memory.
- **Special Function Unit (SFU)**: Dedicated hardware for rapidly calculating transcendental functions such as sin, cos, exp, and reciprocals.

Pipeline details and instruction latency vary by GPU architecture and instruction type. NVIDIA publishes arithmetic throughput by compute capability. Issuing instructions from other eligible warps can help cover latency, but does not guarantee a full pipeline. See the [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#throughput-of-native-arithmetic-instructions).

### 3.2 Huge Register Files and Register Pressure
Each SM has a register file that holds thread-local values. Its capacity varies by GPU architecture and is a finite resource shared by threads resident on the SM. The compiler determines register use per thread, which affects how many blocks and warps can reside concurrently.

A warp’s execution context, including program counters and registers, is kept on the SM for the warp’s lifetime, so switching warps does not require saving and restoring that state to memory. Higher register use per thread can reduce the number of warps that reside concurrently. If register demand exceeds the available allocation, the compiler may spill values to local memory, adding memory traffic that can affect performance.
Here, “local” describes the per-thread scope, not a physical on-chip location in the SM: local memory resides in device memory. Its access cost depends on the access pattern and caching. See the [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#local-memory).
### 3.3 Shared Memory and Bank Conflicts
Shared memory is programmer-managed on-chip storage for exchanging and reusing data within a thread block (and, on supported configurations, a cluster). On supported GPUs, L1 and shared memory draw on a unified data-cache resource; the available allocation and balance depend on the architecture and kernel settings.

The physical structure of shared memory is divided into multiple independent modules (usually 32) called **Memory Banks**. Consecutive 32-bit addresses are interleaved (allocated) to different banks.

When warp accesses map to different banks, they can be serviced without bank-conflict serialization. This does not mean the whole instruction completes in one cycle; behavior depends on access width, request shape, and GPU generation.
When multiple threads access different addresses in the same bank, the accesses are serialized, causing a bank conflict. The effect depends on the request and access pattern; the conflict degree should not be read as a fixed multiplier of end-to-end access time. Padding can reduce conflicts in some patterns such as matrix transposition, but whether it helps should be checked against the actual access pattern and profiling.

[CUDA Programming Guide: Shared Memory Access Patterns](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#shared-memory-access-patterns)
## Chapter 4: The Multiply-Accumulate Pipeline of the Tensor Core

NVIDIA introduced Tensor Cores with Volta to accelerate supported matrix multiply operations. Later GPU architectures expanded the supported data types and operations. Tensor Cores are used in many AI and deep-learning workloads, but a workload does not necessarily use them. See the [NVIDIA Turing Tuning Guide](https://docs.nvidia.com/cuda/turing-tuning-guide/).
[NVIDIA Volta Architecture Whitepaper](https://images.nvidia.com/content/volta-architecture/pdf/volta-architecture-whitepaper.pdf)
### 4.1 Hardware Implementation of Matrix Multiply-Accumulate (MMA)
Matrix multiplication (GEMM) is a common building block in neural-network workloads, including operations on weight and activation matrices. A matrix multiply-accumulate can be written as $D = A \times B + C$, where A and B have compatible dimensions, C is the accumulator matrix, and D is the result.

Tensor Cores are specialized hardware for accelerating matrix multiply-accumulate (MMA) operations on supported data types and matrix fragments. Supported shapes and data types depend on the architecture and API. Tile dimensions do not mean that a 4×4 or 16×16 operation completes in one cycle. See the [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/).
Tensor Cores perform matrix multiply-accumulate work with specialized parallel hardware, but the internal multiplier count and adder organization vary by product and generation. MMA accumulators are represented as register fragments, so it is not generally correct to say that intermediate results are never written to registers. See the [NVIDIA PTX ISA](https://docs.nvidia.com/cuda/parallel-thread-execution/) for instruction and fragment details.

### 4.2 The Secret of Mixed-Precision
Tensor Core input formats, MMA operations, and accumulator combinations depend on the GPU generation and instruction/API; they are not uniform across all GPUs.
FP16 and BF16 are common training formats. BF16 has the same 8-bit exponent as FP32 and a shorter mantissa, giving it a wider dynamic range than FP16, but it does not guarantee prevention of vanishing gradients.
FP8, INT8, and INT4 are available on selected generations and instructions. Lower precision can reduce data volume and raise theoretical throughput, while accuracy and actual speed depend on quantization/scaling, the model, and the kernel. For example, Hopper FP8 Tensor Cores support FP8 inputs with FP16 or FP32 accumulation ([NVIDIA Hopper Architecture](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)).

## Chapter 5: CUDA Memory Hierarchy and Optimization Techniques

High compute throughput also depends on supplying data efficiently. Memory bandwidth or latency can bottleneck some workloads, but the best optimization target varies by workload. Use profiling to identify the limiting factor ([NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#performance-metrics)).
Tensor Core input formats, MMA operations, and accumulator combinations depend on the GPU generation and instruction/API; they are not uniform across all GPUs.
FP16 and BF16 are common training formats. BF16 has the same 8-bit exponent as FP32 and a shorter mantissa, giving it a wider dynamic range than FP16, but it does not guarantee prevention of vanishing gradients.
FP8, INT8, and INT4 are available on selected generations and instructions. Lower precision can reduce data volume and raise theoretical throughput, while accuracy and actual speed depend on quantization/scaling, the model, and the kernel. For example, Hopper FP8 Tensor Cores support FP8 inputs with FP16 or FP32 accumulation ([NVIDIA Hopper Architecture](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)).
### 5.1 Global Memory Coalesced Access
Global memory is DRAM attached to the GPU, such as HBM or GDDR. Capacity, bandwidth, and latency vary by product and access conditions; accesses can cost more than using on-chip memory.

When threads access nearby addresses, coalescing is an important optimization that can reduce memory transactions. Whether it applies and how much it helps depend on the access pattern and profiling.
Global-memory coalescing depends on GPU generation and access pattern. NVIDIA’s current guide shows that, on compute capability 6.0 or later, a warp reading 32 adjacent 32-bit values from an aligned array uses four 32-byte transactions. Misalignment or inactive threads can change the count; one transaction is not guaranteed. See the [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#coalesced-access-to-global-memory).

When warp accesses cannot be coalesced, more memory transactions may be needed and useful bandwidth can fall. The impact depends on alignment, access pattern, and GPU generation; there is no fixed slowdown ratio.

### 5.2 CUDA C++ Code Example: Matrix Transpose Optimization and Shared Memory

This is an example transpose kernel using shared memory. It assumes `TILE_DIM=32`, `BLOCK_ROWS=8`, block dimensions `(32,8)`, and grid dimensions `(ceil(width/TILE_DIM), ceil(height/TILE_DIM))`; host launch code is omitted. It illustrates arranging accesses within a tile but does not guarantee a speedup. Measure it for the target matrix sizes and GPU.

```cpp
// Optimized matrix transpose kernel using shared memory
// Assumes TILE_DIM = 32, BLOCK_ROWS = 8
constexpr int TILE_DIM = 32;
constexpr int BLOCK_ROWS = 8;
__global__ void transposeSharedOptimized(float *odata, const float *idata, int width, int height) {
    // For this 32-bit float transpose pattern, increase the row width by one element to avoid bank conflicts during column reads
    __shared__ float tile[TILE_DIM][TILE_DIM + 1];

    // Global index on input matrix (for reading)
    int xIndex = blockIdx.x * TILE_DIM + threadIdx.x;
    int yIndex = blockIdx.y * TILE_DIM + threadIdx.y;

    // Global index on output matrix (for writing)
    // Swap block coordinates to compute output coordinates in the transposed tile.
    int xIndex_out = blockIdx.y * TILE_DIM + threadIdx.x;
    int yIndex_out = blockIdx.x * TILE_DIM + threadIdx.y;

    // 1. Read from global memory to shared memory (coalesced access)
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex < width && (yIndex + j) < height) {
            // Threads read consecutive addresses
            tile[threadIdx.y + j][threadIdx.x] = idata[(yIndex + j) * width + xIndex];
        }
    }

    // Synchronize completion of reading for all threads in the block
    __syncthreads();

    // 2. Write from shared memory to global memory (coalesced access)
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex_out < height && (yIndex_out + j) < width) {
            // Read from transposed position in shared memory.
            // This applies to this tile shape and access pattern; it does not guarantee conflict-free behavior for other patterns.
            odata[(yIndex_out + j) * height + xIndex_out] = tile[threadIdx.x][threadIdx.y + j];
        }
    }
}
```

There are three key points in this code:
**Input loads**: Within each tile row, adjacent `threadIdx.x` lanes read adjacent floats. Edge tiles may have inactive lanes, and transaction count also depends on alignment and layout.
**Output stores**: Swapping the block coordinates makes output positions adjacent along `threadIdx.x`. Edge tiles may have inactive lanes, and actual transaction count depends on alignment and other factors.
**Shared-memory padding**: The `TILE_DIM+1` row stride avoids bank conflicts for this 32-bit-float transpose access pattern. This is specific to the tile shape and bank mapping; it does not guarantee conflict-free access for arbitrary patterns.

[NVIDIA CUDA C++ Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/)
### 5.3 Cache Hierarchy and Special Memory
- **L1/L2 Cache Policies**: PTX cache operators are hints whose behavior depends on the instruction. For example, `.cg` bypasses L1 and caches at the global level (L2 and below), while `.cs` indicates streaming or evict-first treatment. They do not establish a general rule that data accessed once bypasses L2. See NVIDIA’s [PTX ISA cache operators](https://docs.nvidia.com/cuda/parallel-thread-execution/#cache-operators).
- **Texture/Surface Memory and Constant Memory**: Texture and surface reads use the texture cache, which is optimized for 2D spatial locality. A cache hit reduces DRAM bandwidth demand but does not necessarily reduce fetch latency. Constant memory can serve a warp efficiently when its threads read the same address; requests to different addresses are split and can reduce throughput. See the [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/).

## Chapter 6: The Future of GPUs in the Deep Learning Era

Scaling the overall system, rather than just improving the performance of a single GPU, is the current frontier of computational science.

### 6.1 Ultra-High-Speed Interconnection via NVLink and NVSwitch
The weights, activations, and KV cache of a large LLM may exceed one GPU’s memory, depending on the model, precision, batch size, and context length. Model parallelism (such as tensor or pipeline parallelism) is one way to distribute work across GPUs. Communication volume and bandwidth needs vary by strategy and workload; not every setup requires terabytes per second of inter-GPU traffic.
For GPU-to-GPU communication, NVIDIA systems can use NVLink and NVSwitch. Eight-GPU HGX systems provide non-blocking communication among GPUs through NVSwitch. The H100-generation NVLink Switch System was described for clusters of up to 256 H100 GPUs. This is an interconnect fabric; it does not turn the cluster into one literal GPU. [NVIDIA HGX NVLink/NVSwitch](https://developer.nvidia.com/blog/nvidia-nvlink-and-nvidia-nvswitch-supercharge-large-language-model-inference/); [H100-generation NVLink Switch System](https://developer.nvidia.com/blog/?p=53977).
### 6.2 Transformer Engine and the FP8 Ecosystem
Transformer Engine provides scaling recipes for FP8 quantization and computation and supports FP8 workloads using Hopper Tensor Cores. Recipes include approaches based on the current tensor values and delayed scaling based on the history of maximum absolute values (amax). Supported formats and the effects on accuracy and speed depend on the recipe, model, and hardware, so accuracy is not guaranteed and results should be evaluated on the actual workload.

### 6.3 GPU Cluster Scaling Laws and Future Prospects
The scaling laws proposed by OpenAI describe empirical relationships between language-model loss, model size, dataset size, and training compute. They do not guarantee that increasing parameter count or compute alone will improve capability without limit. GPU clusters connect many separate GPUs and coordinate them with distributed software; a cluster does not literally become one GPU. [OpenAI empirical scaling-law study](https://openai.com/index/scaling-laws-for-neural-language-models/).
Optical interconnects and co-packaged optics are under development; their adoption and timing depend on product and system design. HBM is GPU-attached DRAM, while on-chip caches occupy a different level of the memory hierarchy. Actual designs vary by product generation and workload. [NVIDIA GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/pdf/GPU-Performance-Background-User-Guide.pdf); [NVIDIA co-packaged optics](https://developer.nvidia.com/blog/how-industry-collaboration-fosters-nvidia-co-packaged-optics/).
## [Additional Discussion] Mathematical Analysis of Scheduling and Occupancy in GPUs

The foundational technology supporting modern advanced computational science, artificial intelligence, deep learning, and high-definition computer graphics is the Graphics Processing Unit. In this article, we will deeply delve into the architecture of the graphics processing unit and the physical and hardware aspects of CUDA (Compute Unified Device Architecture), the parallel computing platform that runs on it. Rather than just programming syntax, we will thoroughly dissect "why the hardware is designed the way it is" and "how it achieves extreme computational throughput" from the perspectives of Streaming Multiprocessors (SM), the SIMT execution model, warp scheduling, tensor cores, and the memory hierarchy.

$$
\mathrm{Occupancy} = \frac{\text{active warps per SM}}{\text{maximum supported active warps per SM}}
$$

Resident warps are constrained by resources such as registers and shared memory, as well as architecture limits. Higher occupancy does not guarantee higher performance; whether it helps hide latency depends on the workload. Evaluate with measurements and the [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#occupancy).
## Supplement Chapter 1: The Divergence in Design Philosophy Between General-Purpose Processors and Graphics Processing Units

### 1.1 Pursuit of Low Latency vs. Pursuit of High Throughput
CPUs and GPUs are often designed with different balances between latency and throughput. CPUs tend to provide strong per-thread performance for general-purpose work, while GPUs target high throughput when many operations can run in parallel. These are broad tendencies; the actual design varies by architecture, product, and workload.

A CPU may use branch prediction, out-of-order execution, and caches to reduce the effects of dependencies and memory waits. The size and implementation of these resources vary across products, and they do not by themselves guarantee higher single-thread performance for every task.

Graphics workloads, including applying shading operations to many elements, historically helped drive GPU development. Modern GPUs also contain caches and control logic. Their designs balance those resources with parallel execution resources according to the design goals; GPUs are not made up only of simple arithmetic units.
### 1.2 Die Area Allocation Ratio of Cache, Control Circuits, and ALUs
How the limited area (transistor budget) of a silicon die (semiconductor chip) is allocated determines the architectural differences between the two.

- **CPU Die Area Allocation**: The area devoted to caches and control logic varies by CPU. There is no basis for a general claim that these structures occupy more than half of every CPU die.
- **GPU Die Area Allocation**: GPUs devote substantial area to parallel execution units within SMs, while also including caches and control logic. The proportions vary by product and generation, so it is not generally true that most of the die is CUDA cores. NVIDIA describes GPUs as comprising SMs, L2 cache, and high-bandwidth DRAM ([GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/dl-performance-gpu-background/)).

GPUs do not hide memory latency by avoiding caches. They use a memory hierarchy that includes caches and can issue instructions from other eligible warps while one warp waits. How much latency is hidden depends on resident eligible warps and instruction dependencies; occupancy alone does not determine performance. See the [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model).

## Supplement Chapter 2: The Essence of the SIMT Execution Model

### 2.1 The Difference Between SIMD and SIMT
While Flynn's taxonomy exists as a classification of parallel processing, the GPU's execution model is often compared to SIMD (Single Instruction, Multiple Data). CPU vector extension instructions (such as AVX) are purely SIMD, processing multiple pieces of data (e.g., eight 32-bit floating-point numbers stored in a 256-bit wide register) simultaneously with a single instruction. In SIMD, it is very difficult to execute different branches (if-else) for each element of data. [Intel vectorization guide](https://www.intel.com/content/www/us/en/docs/opencl-sdk/developer-guide-processor-graphics/2019-4/vectorization-basics-for-intel-architecture.html)

On the other hand, the execution model of CUDA advocated by NVIDIA is called **SIMT (Single Instruction, Multiple Threads)**. In SIMT, multiple independent "threads" form a group (a "warp," described later) and share and execute the same instruction. However, unlike SIMD, each thread in SIMT has an **independent register state and instruction address counter (in the programming model)**. This allows programmers to write code as if each thread were operating independently. This describes the programming model; physical execution details can vary by GPU architecture. [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html)

### 2.2 The 32-Thread "Warp"
A GPU organizes execution into 32-thread warps. The warp scheduler selects an eligible warp and issues a common instruction to its active lanes. Each lane operates on its own data, while the physical execution width and concurrency depend on the architecture.
**Reference:** [NVIDIA CUDA Programming Guide: SIMT execution model](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model).
### 2.3 The Physical Penalty of Warp Divergence

In CUDA’s SIMT model, a common instruction is issued to the active lanes of a warp. When lanes in a warp take different branch paths, the instructions for each required path execute with the lanes on that path active and the others inactive. A compiler may also transform a conditional branch into predicated instructions, so the generated instruction sequence depends on the code and architecture.

Divergence can reduce lane utilization or increase the instructions executed. Its impact depends on path length, participating threads, and the generated instructions; 32 possible paths do not necessarily make the whole kernel 32 times slower. Profile the effect before optimizing. See NVIDIA’s [CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#branching-and-divergence).

## Supplement Chapter 3: Hardware Anatomy of the Streaming Multiprocessor (SM)

A graphics processing unit is constructed as a collection of numerous **Streaming Multiprocessors (SMs)**. The SM is the true computation engine of the graphics processing unit. In modern architectures (e.g., Hopper H100), over 100 SMs are mounted on a single graphics processing unit die. NVIDIA’s H100 architecture whitepaper lists 132 SMs for H100 SXM5 and 114 SMs for H100 PCIe. [NVIDIA H100 GPU Architecture Whitepaper](https://resources.nvidia.com/en-us-hopper-architecture)

### 3.1 Pipeline Structure Inside the SM
The number and organization of SM sub-partitions vary by GPU architecture. Warp schedulers and dispatch units issue warp instructions to execution units.

**Reference:** [NVIDIA Inside Pascal](https://developer.nvidia.com/blog/inside-pascal/).

- **Warp Scheduler**: Selects a warp whose next instruction is ready and issues that instruction. A warp’s execution context stays on the SM for its lifetime, so switching warps does not incur a context-save cost. Selecting another eligible warp can help hide wait time, but latency hiding depends on eligible warps and instruction dependencies and is not guaranteed ([NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#hardware-multithreading)).
- **Dispatch Unit**: Issues instructions to scheduled warps.
- **CUDA Cores (INT32 / FP32 / FP64 ALU)**: Units that perform actual integer and floating-point arithmetic.
- **Load/Store Unit (LD/ST Unit)**: Handles reading from and writing to memory.
- **Special Function Unit (SFU)**: Dedicated hardware for rapidly calculating transcendental functions such as sin, cos, exp, and reciprocals.

Pipeline details and instruction latency vary by GPU architecture and instruction type. NVIDIA publishes arithmetic throughput by compute capability. Issuing instructions from other eligible warps can help cover latency, but does not guarantee a full pipeline. See the [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#throughput-of-native-arithmetic-instructions).

### 3.2 Huge Register Files and Register Pressure
Each SM has a register file that holds thread-local values. Its capacity varies by GPU architecture and is a finite resource shared by threads resident on the SM. The compiler determines register use per thread, which affects how many blocks and warps can reside concurrently.

A warp’s execution context, including program counters and registers, is kept on the SM for the warp’s lifetime, so switching warps does not require saving and restoring that state to memory. Higher register use per thread can reduce the number of warps that reside concurrently. If register demand exceeds the available allocation, the compiler may spill values to local memory, adding memory traffic that can affect performance.
Here, “local” describes the per-thread scope, not a physical on-chip location in the SM: local memory resides in device memory. Its access cost depends on the access pattern and caching. See the [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#local-memory).
### 3.3 Shared Memory and Bank Conflicts
Shared memory is programmer-managed on-chip storage for exchanging and reusing data within a thread block (and, on supported configurations, a cluster). On supported GPUs, L1 and shared memory draw on a unified data-cache resource; the available allocation and balance depend on the architecture and kernel settings.

The physical structure of shared memory is divided into multiple independent modules (usually 32) called **Memory Banks**. Consecutive 32-bit addresses are interleaved (allocated) to different banks.

When warp accesses map to different banks, they can be serviced without bank-conflict serialization. This does not mean the whole instruction completes in one cycle; behavior depends on access width, request shape, and GPU generation.
When multiple threads access different addresses in the same bank, the accesses are serialized, causing a bank conflict. The effect depends on the request and access pattern; the conflict degree should not be read as a fixed multiplier of end-to-end access time. Padding can reduce conflicts in some patterns such as matrix transposition, but whether it helps should be checked against the actual access pattern and profiling.

[CUDA Programming Guide: Shared Memory Access Patterns](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#shared-memory-access-patterns)
## Supplement Chapter 4: The Multiply-Accumulate Pipeline of the Tensor Core

NVIDIA introduced Tensor Cores with Volta to accelerate supported matrix multiply operations. Later GPU architectures expanded the supported data types and operations. Tensor Cores are used in many AI and deep-learning workloads, but a workload does not necessarily use them. See the [NVIDIA Turing Tuning Guide](https://docs.nvidia.com/cuda/turing-tuning-guide/).
[NVIDIA Volta Architecture Whitepaper](https://images.nvidia.com/content/volta-architecture/pdf/volta-architecture-whitepaper.pdf)

a workload does not necessarily use them. See the [NVIDIA Turing Tuning Guide](https://docs.nvidia.com/cuda/turing-tuning-guide/).
### 4.1 Hardware Implementation of Matrix Multiply-Accumulate (MMA)
Matrix multiplication (GEMM) is a common building block in neural-network workloads, including operations on weight and activation matrices. A matrix multiply-accumulate can be written as $D = A \times B + C$, where A and B have compatible dimensions, C is the accumulator matrix, and D is the result.

Tensor Cores are specialized hardware for accelerating matrix multiply-accumulate (MMA) operations on supported data types and matrix fragments. Supported shapes and data types depend on the architecture and API. Tile dimensions do not mean that a 4×4 or 16×16 operation completes in one cycle. See the [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/).
Tensor Cores perform matrix multiply-accumulate work with specialized parallel hardware, but the internal multiplier count and adder organization vary by product and generation. MMA accumulators are represented as register fragments, so it is not generally correct to say that intermediate results are never written to registers. See the [NVIDIA PTX ISA](https://docs.nvidia.com/cuda/parallel-thread-execution/) for instruction and fragment details.

### 4.2 The Secret of Mixed-Precision
Tensor Core input formats, MMA operations, and accumulator combinations depend on the GPU generation and instruction/API; they are not uniform across all GPUs.
FP16 and BF16 are common training formats. BF16 has the same 8-bit exponent as FP32 and a shorter mantissa, giving it a wider dynamic range than FP16, but it does not guarantee prevention of vanishing gradients.
FP8, INT8, and INT4 are available on selected generations and instructions. Lower precision can reduce data volume and raise theoretical throughput, while accuracy and actual speed depend on quantization/scaling, the model, and the kernel. For example, Hopper FP8 Tensor Cores support FP8 inputs with FP16 or FP32 accumulation ([NVIDIA Hopper Architecture](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)).

## Supplement Chapter 5: CUDA Memory Hierarchy and Optimization Techniques

High compute throughput also depends on supplying data efficiently. Memory bandwidth or latency can bottleneck some workloads, but the best optimization target varies by workload. Use profiling to identify the limiting factor ([NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#performance-metrics)).

### 5.1 Global Memory Coalesced Access
Global memory is DRAM attached to the GPU, such as HBM or GDDR. Capacity, bandwidth, and latency vary by product and access conditions; accesses can cost more than using on-chip memory.

When threads access nearby addresses, coalescing is an important optimization that can reduce memory transactions. Whether it applies and how much it helps depend on the access pattern and profiling.
Global-memory coalescing depends on GPU generation and access pattern. NVIDIA’s current guide shows that, on compute capability 6.0 or later, a warp reading 32 adjacent 32-bit values from an aligned array uses four 32-byte transactions. Misalignment or inactive threads can change the count; one transaction is not guaranteed. See the [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#coalesced-access-to-global-memory).

When warp accesses cannot be coalesced, more memory transactions may be needed and useful bandwidth can fall. The impact depends on alignment, access pattern, and GPU generation; there is no fixed slowdown ratio.

### 5.2 CUDA C++ Code Example: Matrix Transpose Optimization and Shared Memory

This is an example transpose kernel using shared memory. It assumes `TILE_DIM=32`, `BLOCK_ROWS=8`, block dimensions `(32,8)`, and grid dimensions `(ceil(width/TILE_DIM), ceil(height/TILE_DIM))`; host launch code is omitted. It illustrates arranging accesses within a tile but does not guarantee a speedup. Measure it for the target matrix sizes and GPU.

```cpp
// Optimized matrix transpose kernel using shared memory
// Assumes TILE_DIM = 32, BLOCK_ROWS = 8
constexpr int TILE_DIM = 32;
constexpr int BLOCK_ROWS = 8;
__global__ void transposeSharedOptimized(float *odata, const float *idata, int width, int height) {
    // For this 32-bit float transpose pattern, increase the row width by one element to avoid bank conflicts during column reads
    __shared__ float tile[TILE_DIM][TILE_DIM + 1];

    // Global index on input matrix (for reading)
    int xIndex = blockIdx.x * TILE_DIM + threadIdx.x;
    int yIndex = blockIdx.y * TILE_DIM + threadIdx.y;

    // Global index on output matrix (for writing)
    // Swap block coordinates to compute output coordinates in the transposed tile.
    int xIndex_out = blockIdx.y * TILE_DIM + threadIdx.x;
    int yIndex_out = blockIdx.x * TILE_DIM + threadIdx.y;

    // 1. Read from global memory to shared memory (coalesced access)
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex < width && (yIndex + j) < height) {
            // Threads read consecutive addresses
            tile[threadIdx.y + j][threadIdx.x] = idata[(yIndex + j) * width + xIndex];
        }
    }

    // Synchronize completion of reading for all threads in the block
    __syncthreads();

    // 2. Write from shared memory to global memory (coalesced access)
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex_out < height && (yIndex_out + j) < width) {
            // Read from transposed position in shared memory.
            // This applies to this tile shape and access pattern; it does not guarantee conflict-free behavior for other patterns.
            odata[(yIndex_out + j) * height + xIndex_out] = tile[threadIdx.x][threadIdx.y + j];
        }
    }
}
```

There are three key points in this code:
**Input loads**: Within each tile row, adjacent `threadIdx.x` lanes read adjacent floats. Edge tiles may have inactive lanes, and transaction count also depends on alignment and layout.
**Output stores**: Swapping the block coordinates makes output positions adjacent along `threadIdx.x`. Edge tiles may have inactive lanes, and actual transaction count depends on alignment and other factors.
**Shared-memory padding**: The `TILE_DIM+1` row stride avoids bank conflicts for this 32-bit-float transpose access pattern. This is specific to the tile shape and bank mapping; it does not guarantee conflict-free access for arbitrary patterns.

[NVIDIA CUDA C++ Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/)
### 5.3 Cache Hierarchy and Special Memory
- **L1/L2 Cache Policies**: PTX cache operators are hints whose behavior depends on the instruction. For example, `.cg` bypasses L1 and caches at the global level (L2 and below), while `.cs` indicates streaming or evict-first treatment. They do not establish a general rule that data accessed once bypasses L2. See NVIDIA’s [PTX ISA cache operators](https://docs.nvidia.com/cuda/parallel-thread-execution/#cache-operators).
- **Texture/Surface Memory and Constant Memory**: Texture and surface reads use the texture cache, which is optimized for 2D spatial locality. A cache hit reduces DRAM bandwidth demand but does not necessarily reduce fetch latency. Constant memory can serve a warp efficiently when its threads read the same address; requests to different addresses are split and can reduce throughput. See the [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/).

## Supplement Chapter 6: The Future of Graphics Processing Units in the Deep Learning Era

Scaling the overall system, rather than just improving the performance of a single graphics processing unit, is the current frontier of computational science.

### 6.1 Ultra-High-Speed Interconnection via NVLink and NVSwitch
The weights, activations, and KV cache of a large LLM may exceed one GPU’s memory, depending on the model, precision, batch size, and context length. Model parallelism (such as tensor or pipeline parallelism) is one way to distribute work across GPUs. Communication volume and bandwidth needs vary by strategy and workload; not every setup requires terabytes per second of inter-GPU traffic.
For GPU-to-GPU communication, NVIDIA systems can use NVLink and NVSwitch. Eight-GPU HGX systems provide non-blocking communication among GPUs through NVSwitch. The H100-generation NVLink Switch System was described for clusters of up to 256 H100 GPUs. This is an interconnect fabric; it does not turn the cluster into one literal GPU. [NVIDIA HGX NVLink/NVSwitch](https://developer.nvidia.com/blog/nvidia-nvlink-and-nvidia-nvswitch-supercharge-large-language-model-inference/); [H100-generation NVLink Switch System](https://developer.nvidia.com/blog/?p=53977).
### 6.2 Transformer Engine and the FP8 Ecosystem
Transformer Engine provides scaling recipes for FP8 quantization and computation and supports FP8 workloads using Hopper Tensor Cores. Recipes include approaches based on the current tensor values and delayed scaling based on the history of maximum absolute values (amax). Supported formats and the effects on accuracy and speed depend on the recipe, model, and hardware, so accuracy is not guaranteed and results should be evaluated on the actual workload.

### 6.3 Graphics Processing Unit Cluster Scaling Laws and Future Prospects
The scaling laws proposed by OpenAI describe empirical relationships between language-model loss, model size, dataset size, and training compute. They do not guarantee that increasing parameter count or compute alone will improve capability without limit. GPU clusters connect many separate GPUs and coordinate them with distributed software; a cluster does not literally become one GPU. [OpenAI empirical scaling-law study](https://openai.com/index/scaling-laws-for-neural-language-models/).
Optical interconnects and co-packaged optics are under development; their adoption and timing depend on product and system design. HBM is GPU-attached DRAM, while on-chip caches occupy a different level of the memory hierarchy. Actual designs vary by product generation and workload. [NVIDIA GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/pdf/GPU-Performance-Background-User-Guide.pdf); [NVIDIA co-packaged optics](https://developer.nvidia.com/blog/how-industry-collaboration-fosters-nvidia-co-packaged-optics/).
## Glossary

- **SM (Streaming Multiprocessor)**: A major execution unit within a GPU. It schedules warps and provides execution pipelines and resources such as registers and shared memory; it is not a one-to-one equivalent of a CPU core.
- **SIMT (Single Instruction, Multiple Threads)**: A GPU-specific execution model where all threads in a warp share the same instruction while calculating on independent data.
- **Warp**: A collection of 32 threads. The smallest unit of hardware scheduling and instruction issuing.
- **Warp Divergence**: A phenomenon where branch conditions split among threads in a warp, causing the execution paths to serialize and reducing throughput.
- **Tensor Core**: An execution unit that accelerates supported matrix multiply-accumulate (MMA) operations. Supported data types, matrix shapes, and performance vary by GPU generation and API.
- **Coalesced Access**: Hardware combines nearby global-memory requests from threads in a warp to reduce the number of memory transactions. Transaction size and count depend on GPU generation, access pattern, and alignment; the result is not always one transaction ([NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#coalesced-access-to-global-memory)).
- **Shared Memory**: Programmer-managed on-chip memory for exchanging and reusing data within a thread block (or, on supported configurations, a cluster). Its resource balance with L1 varies by architecture.
- **Bank Conflict**: A penalty in shared memory where multiple threads simultaneously access different addresses in the same bank, serializing the accesses.
- **Occupancy**: The number of warps resident on an SM during a kernel, relative to the hardware maximum. Higher occupancy can help hide latency, but does not by itself determine performance.
- **Register Spilling**: When register demand or resource constraints cause the compiler to place thread-local values in local memory. The resulting extra memory traffic can affect performance.

## References and Recommended Reading List

1. **NVIDIA CUDA C++ Programming Guide**: Official reference for CUDA execution, memory, and programming features ([CUDA C++ Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/)).2. **NVIDIA Hopper Architecture In-Depth**: NVIDIA overview of Hopper SMs, Tensor Cores, FP8, and Transformer Engine. Details are generation- and product-specific ([NVIDIA Hopper Architecture In-Depth](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)).
3. **Computer Architecture: A Quantitative Approach (John L. Hennessy, David A. Patterson)**.
4. **Programming Massively Parallel Processors: A Hands-on Approach (David B. Kirk, Wen-mei W. Hwu)**.
5. **Dissecting the NVIDIA Volta GPU Architecture via Microbenchmarking**: Research report examining Volta microarchitecture through microbenchmarks and instruction analysis. Findings concern the tested Volta configuration and should not be generalized directly to later generations ([arXiv:1804.06826](https://arxiv.org/abs/1804.06826)).

While the architectural knowledge explained in this article may become somewhat obsolete as hardware evolves, the fundamental physical principle of "maximizing bandwidth, extracting parallelism, and hiding latency" will remain a universal truth in computer science.
