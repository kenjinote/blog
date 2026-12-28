---
title: "GPU의 대규모 병렬 아키텍처와 CUDA: SIMT, 워프, 텐서 코어"
description: "SM, 워프 스케줄링, 텐서 코어, 공유 메모리가 GPU 병렬 연산을 어떻게 뒷받침하는지 설명합니다."
slug: "gpu-architecture-cuda-parallel-computing"
date: "2026-10-03T05:00:00+09:00"
categories: ["architecture", "technology"]
tags: ["gpu", "cuda", "parallel-computing", "hardware"]
image: "eyecatch.jpg"
---

# GPU의 대규모 병렬 아키텍처와 CUDA: SIMT, 워프, 텐서 코어

현대의 고도화된 계산 과학, 인공지능, 딥러닝, 그리고 고해상도 컴퓨터 그래픽스를 뒷받침하는 근간 기술, 그것이 바로 GPU(Graphics Processing Unit)입니다. 본 문서에서는 GPU의 아키텍처와 그 위에서 동작하는 병렬 계산 기반인 CUDA(Compute Unified Device Architecture)의 물리적, 하드웨어적 측면을 깊이 파헤칩니다. 단순한 프로그래밍 문법이 아니라, 하드웨어가 '왜 그렇게 설계되었는지', '어떻게 극한의 계산 처리량을 낼 수 있는지'를 스트리밍 멀티프로세서(SM), SIMT 실행 모델, 워프 스케줄링, 텐서 코어, 그리고 메모리 계층의 관점에서 철저하게 해부합니다.

## 제1장: CPU와 GPU의 설계 사상의 분기점

### 1.1 짧은 지연 시간 추구 vs 높은 처리량 추구
CPU와 GPU는 일반적으로 지연 시간과 처리량 사이에서 서로 다른 균형을 두고 설계됩니다. CPU는 범용 작업에서 스레드당 성능을 높이는 경향이 있고, GPU는 많은 연산을 병렬로 실행할 수 있을 때 높은 처리량을 목표로 합니다. 이는 일반적인 경향이며 실제 설계는 아키텍처, 제품, 작업 부하에 따라 달라집니다.

CPU는 의존성과 메모리 대기의 영향을 줄이기 위해 분기 예측, 비순차 실행, 캐시를 사용할 수 있습니다. 이러한 자원의 크기와 구현은 제품마다 다르며, 그 자체만으로 모든 작업에서 더 높은 단일 스레드 성능을 보장하지는 않습니다.

많은 요소에 셰이딩 연산을 적용하는 작업을 비롯한 그래픽 워크로드는 역사적으로 GPU 발전을 이끌었습니다. 현대 GPU에도 캐시와 제어 로직이 있습니다. 설계 목표에 따라 이러한 자원과 병렬 실행 자원의 균형을 맞추며, 단순한 연산기만으로 구성되지는 않습니다.
### 1.2 다이 면적에서 캐시, 제어 회로, ALU의 할당 비율
실리콘 다이(반도체 칩)의 제한된 면적(트랜지스터 예산)을 어떻게 배분할 것인가가 두 아키텍처의 차이를 결정짓습니다.

- **CPU 다이 면적 배분**: 캐시와 제어 로직이 차지하는 면적은 CPU 제품마다 다르다. 모든 CPU 다이의 절반 이상을 이 구조가 차지한다고 일반화할 근거는 없다.
- **GPU 다이 면적 배분**: GPU는 SM 내부의 병렬 실행 유닛에 상당한 면적을 할당하지만 캐시와 제어 로직도 포함한다. 비율은 제품과 세대에 따라 달라지므로 다이 대부분이 CUDA 코어라고 일반화할 수 없다. NVIDIA는 GPU를 SM, L2 캐시, 고대역폭 DRAM으로 구성된 구조로 설명한다([GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/dl-performance-gpu-background/)).

GPU는 캐시를 쓰지 않고 메모리 지연을 숨기는 것이 아니다. 캐시를 포함한 메모리 계층을 사용하며, 한 워프가 기다리는 동안 실행 가능한 다른 워프의 명령을 발행할 수 있다. 숨길 수 있는 지연은 상주하면서 실행 가능한 워프 수와 명령 의존성 등에 달려 있으며 점유율만으로 성능이 결정되지는 않는다. [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model)를 참고하라.

## 제2장: SIMT 실행 모델의 본질

### 2.1 SIMD와 SIMT의 차이
병렬 처리의 분류로 플린의 분류학(Flynn's taxonomy)이 있지만, GPU의 실행 모델은 종종 SIMD(Single Instruction, Multiple Data)와 비교됩니다. CPU의 벡터 확장 명령어(AVX 등)는 순수한 SIMD이며, 하나의 명령어로 여러 데이터(예: 256비트 폭의 레지스터에 저장된 8개의 32비트 부동소수점 수)를 동시에 처리합니다. SIMD에서는 데이터 요소마다 다른 분기(if-else)를 수행하는 것이 매우 어렵습니다. [Intel 벡터화 가이드](https://www.intel.com/content/www/us/en/docs/opencl-sdk/developer-guide-processor-graphics/2019-4/vectorization-basics-for-intel-architecture.html)

반면, NVIDIA가 제창한 CUDA의 실행 모델은 **SIMT(Single Instruction, Multiple Threads)**라고 불립니다. SIMT에서는 여러 독립적인 '스레드'가 그룹(후술할 '워프')을 형성하고, 같은 명령어를 공유하여 실행합니다. 그러나 SIMD와 달리 SIMT의 각 스레드는 **독립적인 레지스터 상태와 명령어 주소 카운터(프로그래밍 모델 상)**를 가지고 있습니다. 이를 통해 프로그래머는 마치 각 스레드가 독립적으로 동작하는 것처럼 코드를 작성할 수 있습니다. 이는 프로그래밍 모델에 대한 설명이며, 실제 하드웨어 실행 세부 사항은 GPU 아키텍처에 따라 달라질 수 있습니다. [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html)

### 2.2 32스레드 단위의 '워프(Warp)'
GPU는 32개 스레드로 이루어진 워프 단위로 실행을 구성합니다. 워프 스케줄러는 실행 가능한 워프를 선택해 활성 레인에 공통 명령을 발행합니다. 각 레인은 서로 다른 데이터를 처리하며, 물리적인 실행 폭과 동시성은 아키텍처에 따라 달라집니다.
**Reference:** [NVIDIA CUDA Programming Guide: SIMT execution model](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model).
### 2.3 워프 다이버전스(Warp Divergence, 분기 불일치)의 물리적 페널티

CUDA의 SIMT 모델에서는 워프의 활성 레인에 공통 명령어를 발행합니다. 워프 안의 레인들이 서로 다른 분기 경로를 택하면 필요한 각 경로의 명령어를 해당 경로의 레인만 활성화해 실행하고 나머지 레인은 비활성화합니다. 컴파일러가 조건 분기를 조건부 실행 명령어로 바꾸기도 하므로 생성되는 명령어 순서는 코드와 아키텍처에 따라 달라집니다.

분기 불일치는 레인 활용률을 낮추거나 실행 명령어 수를 늘릴 수 있습니다. 영향은 경로 길이, 참여 스레드, 생성된 명령어에 따라 달라지며, 가능한 분기가 32개라고 해서 커널 전체가 반드시 32배 느려지는 것은 아닙니다. 최적화하기 전에 프로파일링으로 영향을 확인하세요. [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#branching-and-divergence)를 참조하세요.

## 제3장: 스트리밍 멀티프로세서(SM)의 하드웨어 해부

GPU는 다수의 **스트리밍 멀티프로세서(SM: Streaming Multiprocessor)**의 집합체로 구성되어 있습니다. SM이야말로 GPU의 진정한 계산 엔진입니다. 최신 아키텍처(예: Hopper H100)에서는 하나의 GPU 다이에 100개 이상의 SM이 탑재되어 있습니다. NVIDIA H100 아키텍처 백서는 H100 SXM5에 132개 SM, H100 PCIe에 114개 SM이 있다고 명시합니다. [NVIDIA H100 GPU Architecture Whitepaper](https://resources.nvidia.com/en-us-hopper-architecture)

### 3.1 SM 내부의 파이프라인 구성
SM 서브파티션의 수와 구성은 GPU 아키텍처에 따라 달라집니다. 워프 스케줄러와 디스패치 유닛은 워프 명령을 실행 유닛으로 보냅니다.

**Reference:** [NVIDIA Inside Pascal](https://developer.nvidia.com/blog/inside-pascal/).

- **워프 스케줄러(Warp Scheduler)**: 다음 명령어를 실행할 준비가 된 워프를 선택해 명령어를 발행합니다. 워프의 실행 컨텍스트는 워프가 살아 있는 동안 SM에 유지되므로 워프를 바꿀 때 컨텍스트를 메모리에 저장할 필요가 없습니다. 다른 실행 가능한 워프를 선택하면 대기 시간을 숨기는 데 도움이 될 수 있지만, 실행 가능한 워프 수와 명령어 의존성에 따라 달라지므로 항상 보장되지는 않습니다 ([NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#hardware-multithreading)).
- **디스패치 유닛(Dispatch Unit)**: 스케줄링된 워프에 대해 명령어를 발행합니다.
- **CUDA 코어(INT32 / FP32 / FP64 ALU)**: 실제 정수 연산이나 부동소수점 연산을 수행하는 유닛입니다.
- **로드/스토어 유닛(LD/ST Unit)**: 메모리에 대한 읽기/쓰기를 담당합니다.
- **특수 함수 유닛(SFU: Special Function Unit)**: sin, cos, exp, 역수 등의 초월 함수를 빠르게 계산하는 전용 하드웨어입니다.

파이프라인 구성과 명령 지연 시간은 GPU 아키텍처와 명령 종류에 따라 달라진다. NVIDIA는 산술 처리량을 Compute Capability별로 제공한다. 실행 가능한 다른 워프의 명령을 발행하면 지연을 감추는 데 도움이 될 수 있지만 파이프라인이 항상 가득 찬다는 보장은 없다. [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#throughput-of-native-arithmetic-instructions)를 참고하라.

### 3.2 거대한 레지스터 파일과 레지스터 압박
각 SM에는 스레드별 값을 저장하는 레지스터 파일이 있습니다. 용량은 GPU 아키텍처마다 다르며 SM에 상주하는 스레드가 공유하는 유한한 자원입니다. 컴파일러가 스레드당 레지스터 사용량을 결정하고, 이는 동시에 상주할 수 있는 블록과 워프 수에 영향을 줍니다.

프로그램 카운터와 레지스터를 포함한 워프의 실행 컨텍스트는 워프가 유지되는 동안 SM에 보관됩니다. 따라서 워프를 전환할 때 이 상태를 메모리에 저장했다가 복원할 필요는 없습니다. 스레드당 레지스터 사용량이 많아지면 동시에 상주할 수 있는 워프 수가 줄 수 있습니다. 레지스터 요구량이 사용 가능한 할당량을 넘으면 컴파일러가 값을 로컬 메모리로 스필할 수 있으며, 이에 따른 추가 메모리 트래픽이 성능에 영향을 줄 수 있습니다.
여기서 ‘로컬’은 스레드별 논리적 범위를 뜻하며, SM 내부의 물리적인 온칩 위치를 뜻하지 않습니다. 로컬 메모리는 실제로 디바이스 메모리에 있습니다. 접근 비용은 접근 패턴과 캐싱에 따라 달라집니다. [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#local-memory)를 참고하세요.
### 3.3 공유 메모리(Shared Memory)와 뱅크 충돌
공유 메모리는 스레드 블록 내부(지원되는 구성에서는 클러스터 내부)에서 데이터를 교환하고 재사용하기 위한 프로그래머 관리형 온칩 메모리입니다. 지원 GPU에서는 L1과 공유 메모리가 통합 데이터 캐시 자원을 함께 사용하며, 할당 가능한 용량과 배분은 아키텍처 및 커널 설정에 따라 달라집니다.

공유 메모리의 물리적 구조는 **메모리 뱅크(Memory Banks)**라고 불리는 여러 개의 독립된 모듈(보통 32개)로 나뉘어 있습니다. 연속되는 32비트 주소는 다른 뱅크에 인터리브(할당)됩니다.

워프의 접근이 서로 다른 뱅크에 매핑되면 뱅크 충돌로 인한 직렬화 없이 처리할 수 있습니다. 그렇다고 명령 전체가 한 사이클에 완료된다는 뜻은 아닙니다. 동작은 접근 폭, 요청 형태, GPU 세대에 따라 달라집니다.
여러 스레드가 같은 뱅크의 서로 다른 주소에 접근하면 접근이 직렬화되어 뱅크 충돌이 발생합니다. 영향은 요청과 접근 패턴에 따라 달라지며, 충돌 정도를 전체 접근 시간의 고정 배수로 해석해서는 안 됩니다. 행렬 전치와 같은 일부 패턴에서는 패딩으로 충돌을 줄일 수 있지만, 실제 접근 패턴과 프로파일링을 통해 효과를 확인해야 합니다.

[CUDA Programming Guide: Shared Memory Access Patterns](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#shared-memory-access-patterns)
## 제4장: 텐서 코어(Tensor Core)의 적화연산 파이프라인

NVIDIA는 Volta 아키텍처에서 지원되는 행렬 곱셈을 가속하기 위해 Tensor Core를 도입했습니다. 이후 GPU 세대에서는 지원하는 데이터 형식과 연산이 확대되었습니다. Tensor Core는 많은 AI 및 딥러닝 워크로드에서 사용되지만 모든 작업이 이를 사용하는 것은 아닙니다. [NVIDIA Turing Tuning Guide](https://docs.nvidia.com/cuda/turing-tuning-guide/)를 참조하세요.
[NVIDIA Volta Architecture Whitepaper](https://images.nvidia.com/content/volta-architecture/pdf/volta-architecture-whitepaper.pdf)
### 4.1 행렬 적화연산(MMA)의 하드웨어 구현
행렬 곱셈(GEMM)은 가중치 행렬과 활성화 행렬을 다루는 연산을 포함해 신경망 워크로드에서 자주 쓰이는 구성 요소입니다. 행렬 곱셈 누산은 $D = A \times B + C$로 쓸 수 있으며, A와 B의 차원은 서로 맞아야 하고 C는 누산 행렬, D는 결과 행렬입니다.

Tensor Core는 지원되는 데이터 형식과 행렬 조각을 사용하는 행렬 곱셈-누산(MMA)을 가속하는 전용 하드웨어다. 지원 모양과 데이터 형식은 아키텍처와 API에 따라 달라진다. 타일 크기가 4×4 또는 16×16 연산이 한 사이클에 끝난다는 뜻은 아니다. [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/)를 참고하라.
Tensor Core는 전용 병렬 하드웨어로 MMA를 수행하지만, 곱셈기 수와 가산기 구성은 제품과 세대에 따라 다르다. MMA 누산기는 레지스터 프래그먼트로 표현되므로 중간 결과가 레지스터에 전혀 기록되지 않는다고 일반화할 수 없다. 자세한 내용은 [NVIDIA PTX ISA](https://docs.nvidia.com/cuda/parallel-thread-execution/)를 참고하라.

### 4.2 혼합 정밀도(Mixed-Precision)의 진수
Tensor Core에서 사용할 수 있는 입력 형식, MMA 연산, 누산기 조합은 GPU 세대와 명령/API에 따라 다르며 모든 GPU에서 동일하지 않다.
FP16과 BF16은 학습에 흔히 쓰인다. BF16은 FP32와 같은 8비트 지수부와 더 짧은 가수부를 가져 FP16보다 넓은 동적 범위를 제공하지만, 기울기 소실을 방지한다고 보장하지는 않는다.
FP8, INT8, INT4는 일부 세대와 명령에서 지원된다. 낮은 정밀도는 데이터량을 줄이고 이론 처리량을 높일 수 있지만 정확도와 실제 속도는 양자화/스케일링, 모델, 커널에 달려 있다. 예를 들어 Hopper FP8 Tensor Core는 FP8 입력과 FP16 또는 FP32 누산을 지원한다([NVIDIA Hopper Architecture](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)).

## 제5장: CUDA 메모리 계층과 최적화 기법

높은 연산 처리량을 얻으려면 데이터 공급도 효율적이어야 한다. 일부 작업에서는 메모리 대역폭이나 지연 시간이 병목이 되지만 최적화 대상은 작업마다 다르다. 프로파일링으로 병목을 확인한다([NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#performance-metrics)).
Tensor Core에서 사용할 수 있는 입력 형식, MMA 연산, 누산기 조합은 GPU 세대와 명령/API에 따라 다르며 모든 GPU에서 동일하지 않다.
FP16과 BF16은 학습에 흔히 쓰인다. BF16은 FP32와 같은 8비트 지수부와 더 짧은 가수부를 가져 FP16보다 넓은 동적 범위를 제공하지만, 기울기 소실을 방지한다고 보장하지는 않는다.
FP8, INT8, INT4는 일부 세대와 명령에서 지원된다. 낮은 정밀도는 데이터량을 줄이고 이론 처리량을 높일 수 있지만 정확도와 실제 속도는 양자화/스케일링, 모델, 커널에 달려 있다. 예를 들어 Hopper FP8 Tensor Core는 FP8 입력과 FP16 또는 FP32 누산을 지원한다([NVIDIA Hopper Architecture](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)).
### 5.1 글로벌 메모리의 코얼레싱(Coalescing) 접근
글로벌 메모리는 HBM이나 GDDR처럼 GPU에 연결된 DRAM입니다. 용량, 대역폭, 지연 시간은 제품과 접근 조건에 따라 달라지며 온칩 메모리보다 접근 비용이 높을 수 있습니다.

여러 스레드가 인접한 주소에 접근할 때 코얼레싱은 메모리 트랜잭션을 줄일 수 있는 중요한 최적화입니다. 적용 가능성과 효과는 접근 패턴 및 프로파일링 결과에 따라 달라집니다.
전역 메모리 접근의 코얼레싱은 GPU 세대와 접근 패턴에 따라 달라진다. NVIDIA 현행 가이드에 따르면 Compute Capability 6.0 이상에서 정렬된 배열의 연속된 32-bit 값 32개를 워프가 읽으면 32-byte 트랜잭션 4개를 사용한다. 비정렬 접근이나 비활성 스레드는 필요한 수를 바꿀 수 있으므로 한 번의 트랜잭션이 보장되지는 않는다. [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#coalesced-access-to-global-memory)를 참고하라.

워프 접근을 코얼레싱할 수 없으면 메모리 트랜잭션 수가 늘어 유효 대역폭이 낮아질 수 있다. 영향은 정렬, 접근 패턴, GPU 세대에 따라 달라지며 고정된 저하율은 없다.

### 5.2 CUDA C++ 코드 예제: 행렬 전치 최적화와 공유 메모리

이 공유 메모리 행렬 전치 커널은 `TILE_DIM=32`, `BLOCK_ROWS=8`, 블록 크기 `(32,8)`, 그리드 크기 `(ceil(width/TILE_DIM), ceil(height/TILE_DIM))`을 전제로 합니다. 호스트 측 실행 코드는 생략했습니다. 타일 내부 접근을 배열하는 예시이며 성능 향상을 보장하지 않습니다. 대상 행렬 크기와 GPU에서 측정하세요.

```cpp
// 공유 메모리를 사용한 최적화된 행렬 전치 커널
// TILE_DIM = 32, BLOCK_ROWS = 8 로 설정
constexpr int TILE_DIM = 32;
constexpr int BLOCK_ROWS = 8;
__global__ void transposeSharedOptimized(float *odata, const float *idata, int width, int height) {
    // 이 32비트 float 전치 패턴에서 열 읽기 시 뱅크 충돌을 피하도록 행 너비를 요소 하나만큼 늘림
    __shared__ float tile[TILE_DIM][TILE_DIM + 1];

    // 입력 행렬상의 글로벌 인덱스(읽기용)
    int xIndex = blockIdx.x * TILE_DIM + threadIdx.x;
    int yIndex = blockIdx.y * TILE_DIM + threadIdx.y;

    // 출력 행렬상의 글로벌 인덱스(쓰기용)
    // 전치된 타일의 출력 좌표를 계산하도록 블록 좌표를 바꿉니다.
    int xIndex_out = blockIdx.y * TILE_DIM + threadIdx.x;
    int yIndex_out = blockIdx.x * TILE_DIM + threadIdx.y;

    // 1. 글로벌 메모리에서 공유 메모리로 읽기 (코얼레싱 접근)
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex < width && (yIndex + j) < height) {
            // 스레드는 연속된 주소를 읽어들임
            tile[threadIdx.y + j][threadIdx.x] = idata[(yIndex + j) * width + xIndex];
        }
    }

    // 블록 내 모든 스레드의 읽기 완료를 동기화
    __syncthreads();

    // 2. 공유 메모리에서 글로벌 메모리로 쓰기 (코얼레싱 접근)
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex_out < height && (yIndex_out + j) < width) {
            // 공유 메모리에서는 전치된 위치에서 읽어냄.
            // 이 타일 형태와 접근 패턴에 해당하며, 다른 패턴에서도 충돌이 없음을 보장하지 않음
            odata[(yIndex_out + j) * height + xIndex_out] = tile[threadIdx.x][threadIdx.y + j];
        }
    }
}
```

이 코드의 핵심은 3가지입니다.
**입력 읽기**: 타일의 각 행에서 인접한 `threadIdx.x` 레인이 인접한 float 값을 읽습니다. 가장자리 타일에서는 일부 레인이 비활성화될 수 있으며 트랜잭션 수는 정렬과 배치에도 좌우됩니다.
**출력 쓰기**: 블록 좌표를 바꾸면 출력 위치가 `threadIdx.x` 방향으로 인접하게 됩니다. 가장자리에서는 일부 레인이 비활성화될 수 있고 실제 트랜잭션 수는 정렬 등 여러 조건에 따라 달라집니다.
**공유 메모리 패딩**: `TILE_DIM+1` 행 간격은 이 32비트 float 전치 접근 패턴에서 뱅크 충돌을 피합니다. 이는 해당 타일 모양과 뱅크 매핑에 한정되며 임의 패턴의 충돌 방지를 보장하지 않습니다.

[NVIDIA CUDA C++ Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/)
### 5.3 캐시 계층과 특수 메모리
- **L1/L2 캐시 정책**: PTX 캐시 연산자는 명령어에 따라 동작이 달라지는 힌트다. `.cg`는 L1을 우회해 전역 수준(L2 이하)에 캐시하고, `.cs`는 스트리밍 또는 우선 퇴출 처리를 나타낸다. 한 번만 사용하는 데이터가 일반적으로 L2를 우회한다는 뜻은 아니다. NVIDIA의 [PTX ISA 캐시 연산자](https://docs.nvidia.com/cuda/parallel-thread-execution/#cache-operators)를 참고하라.
- **텍스처/서피스 메모리와 상수 메모리**: 텍스처 및 서피스 읽기는 2D 공간 지역성에 최적화된 텍스처 캐시를 사용합니다. 캐시 적중은 DRAM 대역폭 요구를 줄이지만 읽기 지연 시간을 반드시 줄이지는 않습니다. 상수 메모리는 워프의 스레드들이 같은 주소를 읽을 때 효율적으로 처리할 수 있습니다. 서로 다른 주소를 읽는 요청은 분할되어 처리량을 낮출 수 있습니다. [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/)를 참조하세요.

## 제6장: 딥러닝 시대에서의 GPU의 미래

단일 GPU의 성능 향상뿐만 아니라, 시스템 전체로서의 스케일링이 현재 계산 과학의 프론티어입니다.

### 6.1 NVLink와 NVSwitch에 의한 초고속 상호 연결
대규모 LLM의 가중치, 활성값, KV 캐시는 모델, 정밀도, 배치 크기, 컨텍스트 길이에 따라 단일 GPU 메모리를 초과할 수 있습니다. 텐서 병렬화나 파이프라인 병렬화 같은 모델 병렬화는 여러 GPU에 작업을 분산하는 방법 중 하나입니다. 통신량과 필요한 대역폭은 전략과 워크로드에 따라 달라지며, 모든 구성에서 GPU 간 초당 테라바이트급 통신이 필요한 것은 아닙니다.
NVIDIA 시스템은 GPU 간 통신에 NVLink와 NVSwitch를 사용한다. 8-GPU HGX 시스템은 논블로킹 통신을 제공하며, H100 세대 NVLink Switch System은 최대 256개 H100 GPU 클러스터 구성으로 소개됐다. 이는 상호연결 패브릭이지 하나의 GPU가 아니다. [NVIDIA HGX NVLink/NVSwitch](https://developer.nvidia.com/blog/nvidia-nvlink-and-nvidia-nvswitch-supercharge-large-language-model-inference/); [H100-generation NVLink Switch System](https://developer.nvidia.com/blog/?p=53977).
### 6.2 Transformer Engine과 FP8 생태계
Transformer Engine은 FP8 양자화와 계산을 위한 스케일링 레시피를 제공하며 Hopper Tensor Core를 사용하는 FP8 워크로드를 지원합니다. 레시피에는 현재 텐서 값에 기반한 방식과 최대 절댓값(amax)의 기록을 이용하는 지연 스케일링 방식이 있습니다. 지원 형식과 정확도 및 속도에 미치는 영향은 레시피, 모델, 하드웨어에 따라 달라지므로 정확도가 보장되지는 않습니다. 실제 워크로드에서 결과를 평가해야 합니다.

### 6.3 GPU 클러스터의 스케일링 법칙과 미래 전망
OpenAI가 제안한 스케일링 법칙은 언어 모델의 손실과 모델 크기, 데이터 규모, 학습 계산량 사이의 경험적 관계를 설명합니다. 파라미터 수나 계산량만 늘리면 능력이 한계 없이 향상된다는 보장은 아닙니다. GPU 클러스터는 여러 개의 독립된 GPU를 연결하고 분산 소프트웨어로 협력시키며, 클러스터 전체가 문자 그대로 하나의 GPU가 되는 것은 아닙니다. [OpenAI empirical scaling-law study](https://openai.com/index/scaling-laws-for-neural-language-models/).
광 인터커넥트와 CPO는 계속 개발되고 있으며, 도입 여부와 시기는 제품 및 시스템 설계에 따라 달라집니다. HBM은 GPU에 연결된 DRAM이고 온칩 캐시는 메모리 계층의 다른 수준에 있습니다. 실제 설계는 제품 세대와 워크로드에 따라 달라집니다. [NVIDIA GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/pdf/GPU-Performance-Background-User-Guide.pdf), [NVIDIA CPO](https://developer.nvidia.com/blog/how-industry-collaboration-fosters-nvidia-co-packaged-optics/)를 참고하세요.
## 【추가 논고】 GPU의 스케줄링 및 점유율(Occupancy)에 대한 수리적 분석

현대의 고도화된 계산 과학, 인공지능, 딥러닝, 그리고 고해상도 컴퓨터 그래픽스를 뒷받침하는 근간 기술, 그것이 바로 그래픽스 연산 프로세서(Graphics Processing Unit)입니다. 본 문서에서는 그래픽스 연산 프로세서의 아키텍처와 그 위에서 동작하는 병렬 계산 기반인 CUDA(Compute Unified Device Architecture)의 물리적, 하드웨어적 측면을 깊이 파헤칩니다. 단순한 프로그래밍 문법이 아니라, 하드웨어가 '왜 그렇게 설계되었는지', '어떻게 극한의 계산 처리량을 낼 수 있는지'를 스트리밍 멀티프로세서(SM), SIMT 실행 모델, 워프 스케줄링, 텐서 코어, 그리고 메모리 계층의 관점에서 철저하게 해부합니다.

$$
\mathrm{Occupancy} = \frac{\text{active warps per SM}}{\text{maximum supported active warps per SM}}
$$

상주 워프 수는 레지스터와 공유 메모리 같은 자원 및 아키텍처 한도의 제약을 받습니다. 점유율이 높아져도 성능 향상이 보장되지는 않으며, 지연 시간을 숨기는 효과는 워크로드에 따라 다릅니다. 측정값과 [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#occupancy)로 평가하세요.
## 추보 제1장의 보충: 범용 연산 프로세서와 그래픽스 연산 프로세서의 설계 사상 분기점

### 1.1 짧은 지연 시간 추구 vs 높은 처리량 추구
CPU와 GPU는 일반적으로 지연 시간과 처리량 사이에서 서로 다른 균형을 두고 설계됩니다. CPU는 범용 작업에서 스레드당 성능을 높이는 경향이 있고, GPU는 많은 연산을 병렬로 실행할 수 있을 때 높은 처리량을 목표로 합니다. 이는 일반적인 경향이며 실제 설계는 아키텍처, 제품, 작업 부하에 따라 달라집니다.

CPU는 의존성과 메모리 대기의 영향을 줄이기 위해 분기 예측, 비순차 실행, 캐시를 사용할 수 있습니다. 이러한 자원의 크기와 구현은 제품마다 다르며, 그 자체만으로 모든 작업에서 더 높은 단일 스레드 성능을 보장하지는 않습니다.

많은 요소에 셰이딩 연산을 적용하는 작업을 비롯한 그래픽 워크로드는 역사적으로 GPU 발전을 이끌었습니다. 현대 GPU에도 캐시와 제어 로직이 있습니다. 설계 목표에 따라 이러한 자원과 병렬 실행 자원의 균형을 맞추며, 단순한 연산기만으로 구성되지는 않습니다.
### 1.2 다이 면적에서 캐시, 제어 회로, ALU의 할당 비율
실리콘 다이(반도체 칩)의 제한된 면적(트랜지스터 예산)을 어떻게 배분할 것인가가 두 아키텍처의 차이를 결정짓습니다.

- **CPU 다이 면적 배분**: 캐시와 제어 로직이 차지하는 면적은 CPU 제품마다 다르다. 모든 CPU 다이의 절반 이상을 이 구조가 차지한다고 일반화할 근거는 없다.
- **GPU 다이 면적 배분**: GPU는 SM 내부의 병렬 실행 유닛에 상당한 면적을 할당하지만 캐시와 제어 로직도 포함한다. 비율은 제품과 세대에 따라 달라지므로 다이 대부분이 CUDA 코어라고 일반화할 수 없다. NVIDIA는 GPU를 SM, L2 캐시, 고대역폭 DRAM으로 구성된 구조로 설명한다([GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/dl-performance-gpu-background/)).

GPU는 캐시를 쓰지 않고 메모리 지연을 숨기는 것이 아니다. 캐시를 포함한 메모리 계층을 사용하며, 한 워프가 기다리는 동안 실행 가능한 다른 워프의 명령을 발행할 수 있다. 숨길 수 있는 지연은 상주하면서 실행 가능한 워프 수와 명령 의존성 등에 달려 있으며 점유율만으로 성능이 결정되지는 않는다. [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model)를 참고하라.

## 추보 제2장의 보충: SIMT 실행 모델의 본질

### 2.1 SIMD와 SIMT의 차이
병렬 처리의 분류로 플린의 분류학(Flynn's taxonomy)이 있지만, GPU의 실행 모델은 종종 SIMD(Single Instruction, Multiple Data)와 비교됩니다. CPU의 벡터 확장 명령어(AVX 등)는 순수한 SIMD이며, 하나의 명령어로 여러 데이터(예: 256비트 폭의 레지스터에 저장된 8개의 32비트 부동소수점 수)를 동시에 처리합니다. SIMD에서는 데이터 요소마다 다른 분기(if-else)를 수행하는 것이 매우 어렵습니다. [Intel 벡터화 가이드](https://www.intel.com/content/www/us/en/docs/opencl-sdk/developer-guide-processor-graphics/2019-4/vectorization-basics-for-intel-architecture.html)

반면, NVIDIA가 제창한 CUDA의 실행 모델은 **SIMT(Single Instruction, Multiple Threads)**라고 불립니다. SIMT에서는 여러 독립적인 '스레드'가 그룹(후술할 '워프')을 형성하고, 같은 명령어를 공유하여 실행합니다. 그러나 SIMD와 달리 SIMT의 각 스레드는 **독립적인 레지스터 상태와 명령어 주소 카운터(프로그래밍 모델 상)**를 가지고 있습니다. 이를 통해 프로그래머는 마치 각 스레드가 독립적으로 동작하는 것처럼 코드를 작성할 수 있습니다. 이는 프로그래밍 모델에 대한 설명이며, 실제 하드웨어 실행 세부 사항은 GPU 아키텍처에 따라 달라질 수 있습니다. [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html)

### 2.2 32스레드 단위의 '워프(Warp)'
GPU는 32개 스레드로 이루어진 워프 단위로 실행을 구성합니다. 워프 스케줄러는 실행 가능한 워프를 선택해 활성 레인에 공통 명령을 발행합니다. 각 레인은 서로 다른 데이터를 처리하며, 물리적인 실행 폭과 동시성은 아키텍처에 따라 달라집니다.
**Reference:** [NVIDIA CUDA Programming Guide: SIMT execution model](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model).
### 2.3 워프 다이버전스(Warp Divergence, 분기 불일치)의 물리적 페널티

CUDA의 SIMT 모델에서는 워프의 활성 레인에 공통 명령어를 발행합니다. 워프 안의 레인들이 서로 다른 분기 경로를 택하면 필요한 각 경로의 명령어를 해당 경로의 레인만 활성화해 실행하고 나머지 레인은 비활성화합니다. 컴파일러가 조건 분기를 조건부 실행 명령어로 바꾸기도 하므로 생성되는 명령어 순서는 코드와 아키텍처에 따라 달라집니다.

분기 불일치는 레인 활용률을 낮추거나 실행 명령어 수를 늘릴 수 있습니다. 영향은 경로 길이, 참여 스레드, 생성된 명령어에 따라 달라지며, 가능한 분기가 32개라고 해서 커널 전체가 반드시 32배 느려지는 것은 아닙니다. 최적화하기 전에 프로파일링으로 영향을 확인하세요. [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#branching-and-divergence)를 참조하세요.

## 추보 제3장의 보충: 스트리밍 멀티프로세서(SM)의 하드웨어 해부

그래픽스 연산 프로세서는 다수의 **스트리밍 멀티프로세서(SM: Streaming Multiprocessor)**의 집합체로 구성되어 있습니다. SM이야말로 그래픽스 연산 프로세서의 진정한 계산 엔진입니다. 최신 아키텍처(예: Hopper H100)에서는 하나의 그래픽스 연산 프로세서 다이에 100개 이상의 SM이 탑재되어 있습니다. NVIDIA H100 아키텍처 백서는 H100 SXM5에 132개 SM, H100 PCIe에 114개 SM이 있다고 명시합니다. [NVIDIA H100 GPU Architecture Whitepaper](https://resources.nvidia.com/en-us-hopper-architecture)

### 3.1 SM 내부의 파이프라인 구성
SM 서브파티션의 수와 구성은 GPU 아키텍처에 따라 달라집니다. 워프 스케줄러와 디스패치 유닛은 워프 명령을 실행 유닛으로 보냅니다.

**Reference:** [NVIDIA Inside Pascal](https://developer.nvidia.com/blog/inside-pascal/).

- **워프 스케줄러(Warp Scheduler)**: 다음 명령어를 실행할 준비가 된 워프를 선택해 명령어를 발행합니다. 워프의 실행 컨텍스트는 워프가 살아 있는 동안 SM에 유지되므로 워프를 바꿀 때 컨텍스트를 메모리에 저장할 필요가 없습니다. 다른 실행 가능한 워프를 선택하면 대기 시간을 숨기는 데 도움이 될 수 있지만, 실행 가능한 워프 수와 명령어 의존성에 따라 달라지므로 항상 보장되지는 않습니다 ([NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#hardware-multithreading)).
- **디스패치 유닛(Dispatch Unit)**: 스케줄링된 워프에 대해 명령어를 발행합니다.
- **CUDA 코어(INT32 / FP32 / FP64 ALU)**: 실제 정수 연산이나 부동소수점 연산을 수행하는 유닛입니다.
- **로드/스토어 유닛(LD/ST Unit)**: 메모리에 대한 읽기/쓰기를 담당합니다.
- **특수 함수 유닛(SFU: Special Function Unit)**: sin, cos, exp, 역수 등의 초월 함수를 빠르게 계산하는 전용 하드웨어입니다.

파이프라인 구성과 명령 지연 시간은 GPU 아키텍처와 명령 종류에 따라 달라진다. NVIDIA는 산술 처리량을 Compute Capability별로 제공한다. 실행 가능한 다른 워프의 명령을 발행하면 지연을 감추는 데 도움이 될 수 있지만 파이프라인이 항상 가득 찬다는 보장은 없다. [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#throughput-of-native-arithmetic-instructions)를 참고하라.

### 3.2 거대한 레지스터 파일과 레지스터 압박
각 SM에는 스레드별 값을 저장하는 레지스터 파일이 있습니다. 용량은 GPU 아키텍처마다 다르며 SM에 상주하는 스레드가 공유하는 유한한 자원입니다. 컴파일러가 스레드당 레지스터 사용량을 결정하고, 이는 동시에 상주할 수 있는 블록과 워프 수에 영향을 줍니다.

프로그램 카운터와 레지스터를 포함한 워프의 실행 컨텍스트는 워프가 유지되는 동안 SM에 보관됩니다. 따라서 워프를 전환할 때 이 상태를 메모리에 저장했다가 복원할 필요는 없습니다. 스레드당 레지스터 사용량이 많아지면 동시에 상주할 수 있는 워프 수가 줄 수 있습니다. 레지스터 요구량이 사용 가능한 할당량을 넘으면 컴파일러가 값을 로컬 메모리로 스필할 수 있으며, 이에 따른 추가 메모리 트래픽이 성능에 영향을 줄 수 있습니다.
여기서 ‘로컬’은 스레드별 논리적 범위를 뜻하며, SM 내부의 물리적인 온칩 위치를 뜻하지 않습니다. 로컬 메모리는 실제로 디바이스 메모리에 있습니다. 접근 비용은 접근 패턴과 캐싱에 따라 달라집니다. [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#local-memory)를 참고하세요.
### 3.3 공유 메모리(Shared Memory)와 뱅크 충돌
공유 메모리는 스레드 블록 내부(지원되는 구성에서는 클러스터 내부)에서 데이터를 교환하고 재사용하기 위한 프로그래머 관리형 온칩 메모리입니다. 지원 GPU에서는 L1과 공유 메모리가 통합 데이터 캐시 자원을 함께 사용하며, 할당 가능한 용량과 배분은 아키텍처 및 커널 설정에 따라 달라집니다.

공유 메모리의 물리적 구조는 **메모리 뱅크(Memory Banks)**라고 불리는 여러 개의 독립된 모듈(보통 32개)로 나뉘어 있습니다. 연속되는 32비트 주소는 다른 뱅크에 인터리브(할당)됩니다.

워프의 접근이 서로 다른 뱅크에 매핑되면 뱅크 충돌로 인한 직렬화 없이 처리할 수 있습니다. 그렇다고 명령 전체가 한 사이클에 완료된다는 뜻은 아닙니다. 동작은 접근 폭, 요청 형태, GPU 세대에 따라 달라집니다.
여러 스레드가 같은 뱅크의 서로 다른 주소에 접근하면 접근이 직렬화되어 뱅크 충돌이 발생합니다. 영향은 요청과 접근 패턴에 따라 달라지며, 충돌 정도를 전체 접근 시간의 고정 배수로 해석해서는 안 됩니다. 행렬 전치와 같은 일부 패턴에서는 패딩으로 충돌을 줄일 수 있지만, 실제 접근 패턴과 프로파일링을 통해 효과를 확인해야 합니다.

[CUDA Programming Guide: Shared Memory Access Patterns](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#shared-memory-access-patterns)
## 추보 제4장의 보충: 텐서 코어(Tensor Core)의 적화연산 파이프라인

NVIDIA는 Volta 아키텍처에서 지원되는 행렬 곱셈을 가속하기 위해 Tensor Core를 도입했습니다. 이후 GPU 세대에서는 지원하는 데이터 형식과 연산이 확대되었습니다. Tensor Core는 많은 AI 및 딥러닝 워크로드에서 사용되지만 모든 작업이 이를 사용하는 것은 아닙니다. [NVIDIA Turing Tuning Guide](https://docs.nvidia.com/cuda/turing-tuning-guide/)를 참조하세요.
[NVIDIA Volta Architecture Whitepaper](https://images.nvidia.com/content/volta-architecture/pdf/volta-architecture-whitepaper.pdf)

및 딥러닝 워크로드에서 사용되지만 모든 작업이 이를 사용하는 것은 아닙니다. [NVIDIA Turing Tuning Guide](https://docs.nvidia.com/cuda/turing-tuning-guide/)를 참조하세요.
### 4.1 행렬 적화연산(MMA)의 하드웨어 구현
행렬 곱셈(GEMM)은 가중치 행렬과 활성화 행렬을 다루는 연산을 포함해 신경망 워크로드에서 자주 쓰이는 구성 요소입니다. 행렬 곱셈 누산은 $D = A \times B + C$로 쓸 수 있으며, A와 B의 차원은 서로 맞아야 하고 C는 누산 행렬, D는 결과 행렬입니다.

Tensor Core는 지원되는 데이터 형식과 행렬 조각을 사용하는 행렬 곱셈-누산(MMA)을 가속하는 전용 하드웨어다. 지원 모양과 데이터 형식은 아키텍처와 API에 따라 달라진다. 타일 크기가 4×4 또는 16×16 연산이 한 사이클에 끝난다는 뜻은 아니다. [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/)를 참고하라.
Tensor Core는 전용 병렬 하드웨어로 MMA를 수행하지만, 곱셈기 수와 가산기 구성은 제품과 세대에 따라 다르다. MMA 누산기는 레지스터 프래그먼트로 표현되므로 중간 결과가 레지스터에 전혀 기록되지 않는다고 일반화할 수 없다. 자세한 내용은 [NVIDIA PTX ISA](https://docs.nvidia.com/cuda/parallel-thread-execution/)를 참고하라.

### 4.2 혼합 정밀도(Mixed-Precision)의 진수
Tensor Core에서 사용할 수 있는 입력 형식, MMA 연산, 누산기 조합은 GPU 세대와 명령/API에 따라 다르며 모든 GPU에서 동일하지 않다.
FP16과 BF16은 학습에 흔히 쓰인다. BF16은 FP32와 같은 8비트 지수부와 더 짧은 가수부를 가져 FP16보다 넓은 동적 범위를 제공하지만, 기울기 소실을 방지한다고 보장하지는 않는다.
FP8, INT8, INT4는 일부 세대와 명령에서 지원된다. 낮은 정밀도는 데이터량을 줄이고 이론 처리량을 높일 수 있지만 정확도와 실제 속도는 양자화/스케일링, 모델, 커널에 달려 있다. 예를 들어 Hopper FP8 Tensor Core는 FP8 입력과 FP16 또는 FP32 누산을 지원한다([NVIDIA Hopper Architecture](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)).

## 추보 제5장의 보충: CUDA 메모 계층과 최적화 기법

높은 연산 처리량을 얻으려면 데이터 공급도 효율적이어야 한다. 일부 작업에서는 메모리 대역폭이나 지연 시간이 병목이 되지만 최적화 대상은 작업마다 다르다. 프로파일링으로 병목을 확인한다([NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#performance-metrics)).

### 5.1 글로벌 메모리의 코얼레싱(Coalescing) 접근
글로벌 메모리는 HBM이나 GDDR처럼 GPU에 연결된 DRAM입니다. 용량, 대역폭, 지연 시간은 제품과 접근 조건에 따라 달라지며 온칩 메모리보다 접근 비용이 높을 수 있습니다.

여러 스레드가 인접한 주소에 접근할 때 코얼레싱은 메모리 트랜잭션을 줄일 수 있는 중요한 최적화입니다. 적용 가능성과 효과는 접근 패턴 및 프로파일링 결과에 따라 달라집니다.
전역 메모리 접근의 코얼레싱은 GPU 세대와 접근 패턴에 따라 달라진다. NVIDIA 현행 가이드에 따르면 Compute Capability 6.0 이상에서 정렬된 배열의 연속된 32-bit 값 32개를 워프가 읽으면 32-byte 트랜잭션 4개를 사용한다. 비정렬 접근이나 비활성 스레드는 필요한 수를 바꿀 수 있으므로 한 번의 트랜잭션이 보장되지는 않는다. [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#coalesced-access-to-global-memory)를 참고하라.

워프 접근을 코얼레싱할 수 없으면 메모리 트랜잭션 수가 늘어 유효 대역폭이 낮아질 수 있다. 영향은 정렬, 접근 패턴, GPU 세대에 따라 달라지며 고정된 저하율은 없다.

### 5.2 CUDA C++ 코드 예제: 행렬 전치 최적화와 공유 메모리

이 공유 메모리 행렬 전치 커널은 `TILE_DIM=32`, `BLOCK_ROWS=8`, 블록 크기 `(32,8)`, 그리드 크기 `(ceil(width/TILE_DIM), ceil(height/TILE_DIM))`을 전제로 합니다. 호스트 측 실행 코드는 생략했습니다. 타일 내부 접근을 배열하는 예시이며 성능 향상을 보장하지 않습니다. 대상 행렬 크기와 GPU에서 측정하세요.

```cpp
// 공유 메모리를 사용한 최적화된 행렬 전치 커널
// TILE_DIM = 32, BLOCK_ROWS = 8 로 설정
constexpr int TILE_DIM = 32;
constexpr int BLOCK_ROWS = 8;
__global__ void transposeSharedOptimized(float *odata, const float *idata, int width, int height) {
    // 이 32비트 float 전치 패턴에서 열 읽기 시 뱅크 충돌을 피하도록 행 너비를 요소 하나만큼 늘림
    __shared__ float tile[TILE_DIM][TILE_DIM + 1];

    // 입력 행렬상의 글로벌 인덱스(읽기용)
    int xIndex = blockIdx.x * TILE_DIM + threadIdx.x;
    int yIndex = blockIdx.y * TILE_DIM + threadIdx.y;

    // 출력 행렬상의 글로벌 인덱스(쓰기용)
    // 전치된 타일의 출력 좌표를 계산하도록 블록 좌표를 바꿉니다.
    int xIndex_out = blockIdx.y * TILE_DIM + threadIdx.x;
    int yIndex_out = blockIdx.x * TILE_DIM + threadIdx.y;

    // 1. 글로벌 메모리에서 공유 메모리로 읽기 (코얼레싱 접근)
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex < width && (yIndex + j) < height) {
            // 스레드는 연속된 주소를 읽어들임
            tile[threadIdx.y + j][threadIdx.x] = idata[(yIndex + j) * width + xIndex];
        }
    }

    // 블록 내 모든 스레드의 읽기 완료를 동기화
    __syncthreads();

    // 2. 공유 메모리에서 글로벌 메모리로 쓰기 (코얼레싱 접근)
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex_out < height && (yIndex_out + j) < width) {
            // 공유 메모리에서는 전치된 위치에서 읽어냄.
            // 이 타일 형태와 접근 패턴에 해당하며, 다른 패턴에서도 충돌이 없음을 보장하지 않음
            odata[(yIndex_out + j) * height + xIndex_out] = tile[threadIdx.x][threadIdx.y + j];
        }
    }
}
```

이 코드의 핵심은 3가지입니다.
**입력 읽기**: 타일의 각 행에서 인접한 `threadIdx.x` 레인이 인접한 float 값을 읽습니다. 가장자리 타일에서는 일부 레인이 비활성화될 수 있으며 트랜잭션 수는 정렬과 배치에도 좌우됩니다.
**출력 쓰기**: 블록 좌표를 바꾸면 출력 위치가 `threadIdx.x` 방향으로 인접하게 됩니다. 가장자리에서는 일부 레인이 비활성화될 수 있고 실제 트랜잭션 수는 정렬 등 여러 조건에 따라 달라집니다.
**공유 메모리 패딩**: `TILE_DIM+1` 행 간격은 이 32비트 float 전치 접근 패턴에서 뱅크 충돌을 피합니다. 이는 해당 타일 모양과 뱅크 매핑에 한정되며 임의 패턴의 충돌 방지를 보장하지 않습니다.

[NVIDIA CUDA C++ Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/)
### 5.3 캐시 계층과 특수 메모리
- **L1/L2 캐시 정책**: PTX 캐시 연산자는 명령어에 따라 동작이 달라지는 힌트다. `.cg`는 L1을 우회해 전역 수준(L2 이하)에 캐시하고, `.cs`는 스트리밍 또는 우선 퇴출 처리를 나타낸다. 한 번만 사용하는 데이터가 일반적으로 L2를 우회한다는 뜻은 아니다. NVIDIA의 [PTX ISA 캐시 연산자](https://docs.nvidia.com/cuda/parallel-thread-execution/#cache-operators)를 참고하라.
- **텍스처/서피스 메모리와 상수 메모리**: 텍스처 및 서피스 읽기는 2D 공간 지역성에 최적화된 텍스처 캐시를 사용합니다. 캐시 적중은 DRAM 대역폭 요구를 줄이지만 읽기 지연 시간을 반드시 줄이지는 않습니다. 상수 메모리는 워프의 스레드들이 같은 주소를 읽을 때 효율적으로 처리할 수 있습니다. 서로 다른 주소를 읽는 요청은 분할되어 처리량을 낮출 수 있습니다. [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/)를 참조하세요.

## 추보 제6장의 보충: 딥러닝 시대에서의 그래픽스 연산 프로세서의 미래

단일 그래픽스 연산 프로세서의 성능 향상뿐만 아니라, 시스템 전체로서의 스케일링이 현재 계산 과학의 프론티어입니다.

### 6.1 NVLink와 NVSwitch에 의한 초고속 상호 연결
대규모 LLM의 가중치, 활성값, KV 캐시는 모델, 정밀도, 배치 크기, 컨텍스트 길이에 따라 단일 GPU 메모리를 초과할 수 있습니다. 텐서 병렬화나 파이프라인 병렬화 같은 모델 병렬화는 여러 GPU에 작업을 분산하는 방법 중 하나입니다. 통신량과 필요한 대역폭은 전략과 워크로드에 따라 달라지며, 모든 구성에서 GPU 간 초당 테라바이트급 통신이 필요한 것은 아닙니다.
NVIDIA 시스템은 GPU 간 통신에 NVLink와 NVSwitch를 사용한다. 8-GPU HGX 시스템은 논블로킹 통신을 제공하며, H100 세대 NVLink Switch System은 최대 256개 H100 GPU 클러스터 구성으로 소개됐다. 이는 상호연결 패브릭이지 하나의 GPU가 아니다. [NVIDIA HGX NVLink/NVSwitch](https://developer.nvidia.com/blog/nvidia-nvlink-and-nvidia-nvswitch-supercharge-large-language-model-inference/); [H100-generation NVLink Switch System](https://developer.nvidia.com/blog/?p=53977).
### 6.2 Transformer Engine과 FP8 생태계
Transformer Engine은 FP8 양자화와 계산을 위한 스케일링 레시피를 제공하며 Hopper Tensor Core를 사용하는 FP8 워크로드를 지원합니다. 레시피에는 현재 텐서 값에 기반한 방식과 최대 절댓값(amax)의 기록을 이용하는 지연 스케일링 방식이 있습니다. 지원 형식과 정확도 및 속도에 미치는 영향은 레시피, 모델, 하드웨어에 따라 달라지므로 정확도가 보장되지는 않습니다. 실제 워크로드에서 결과를 평가해야 합니다.

### 6.3 그래픽스 연산 프로세서 클러스터의 스케일링 법칙과 미래 전망
OpenAI가 제안한 스케일링 법칙은 언어 모델의 손실과 모델 크기, 데이터 규모, 학습 계산량 사이의 경험적 관계를 설명합니다. 파라미터 수나 계산량만 늘리면 능력이 한계 없이 향상된다는 보장은 아닙니다. GPU 클러스터는 여러 개의 독립된 GPU를 연결하고 분산 소프트웨어로 협력시키며, 클러스터 전체가 문자 그대로 하나의 GPU가 되는 것은 아닙니다. [OpenAI empirical scaling-law study](https://openai.com/index/scaling-laws-for-neural-language-models/).
광 인터커넥트와 CPO는 계속 개발되고 있으며, 도입 여부와 시기는 제품 및 시스템 설계에 따라 달라집니다. HBM은 GPU에 연결된 DRAM이고 온칩 캐시는 메모리 계층의 다른 수준에 있습니다. 실제 설계는 제품 세대와 워크로드에 따라 달라집니다. [NVIDIA GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/pdf/GPU-Performance-Background-User-Guide.pdf), [NVIDIA CPO](https://developer.nvidia.com/blog/how-industry-collaboration-fosters-nvidia-co-packaged-optics/)를 참고하세요.
## 전문 용어 해설(Glossary)

- **SM (Streaming Multiprocessor)**: GPU 내부의 주요 실행 유닛입니다. 워프를 스케줄링하고 실행 파이프라인, 레지스터, 공유 메모리 등의 자원을 갖추며 CPU 코어와 일대일로 대응하지는 않습니다.
- **SIMT (Single Instruction, Multiple Threads)**: 워프 내의 모든 스레드가 동일한 명령어를 공유하면서 독립적인 데이터에 대해 연산을 수행하는 GPU 특유의 실행 모델.
- **Warp (워프)**: 32개 스레드의 집합체. 하드웨어에 의한 스케줄링과 명령어 발행의 최소 단위.
- **Warp Divergence (워프 다이버전스)**: 워프 내의 스레드 간에 분기 조건이 나뉘어, 실행 경로가 직렬화되면서 처리량이 떨어지는 현상.
- **Tensor Core (텐서 코어)**: 지원되는 행렬 곱셈 누산(MMA) 연산을 가속하는 실행 유닛입니다. 지원 데이터 형식과 행렬 모양, 성능은 GPU 세대와 API에 따라 달라집니다.
- **Coalesced Access(코얼레싱)**: 하드웨어가 워프 스레드의 인접한 전역 메모리 요청을 묶어 메모리 트랜잭션 수를 줄이는 방식이다. 트랜잭션 크기와 개수는 GPU 세대, 접근 패턴, 정렬 상태에 따라 달라지므로 항상 한 번의 트랜잭션으로 처리되지는 않는다([NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#coalesced-access-to-global-memory)).
- **Shared Memory (공유 메모리)**: 스레드 블록(지원 구성에서는 클러스터) 안에서 데이터를 교환하고 재사용하기 위한 프로그래머 관리형 온칩 메모리입니다. L1과의 자원 배분은 아키텍처마다 다릅니다.
- **Bank Conflict (뱅크 충돌)**: 공유 메모리에서 여러 스레드가 동일 뱅크의 다른 주소에 동시에 접근하여, 접근이 직렬화되는 페널티.
- **Occupancy (오큐펀시 / 점유율)**: 커널 실행 중 SM에 상주하는 워프 수를 하드웨어 최대치와 비교한 비율입니다. 점유율이 높으면 지연을 숨기는 데 도움이 될 수 있지만, 이것만으로 성능이 결정되지는 않습니다.
- **Register Spilling (레지스터 스필링)**: 레지스터 요구량이나 자원 제약으로 인해 컴파일러가 스레드별 값을 로컬 메모리에 두는 현상입니다. 추가 메모리 트래픽이 성능에 영향을 줄 수 있습니다.

## 참고문헌 및 권장 읽기 목록

1. **NVIDIA CUDA C++ Programming Guide**: CUDA 실행 모델, 메모리, 프로그래밍 기능을 설명하는 공식 참고 자료입니다 ([CUDA C++ Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/)).2. **NVIDIA Hopper Architecture In-Depth**: Hopper 세대의 SM, Tensor Core, FP8, Transformer Engine을 설명하는 NVIDIA 공식 자료입니다. 세부 내용은 세대와 제품에 따라 다릅니다 ([NVIDIA Hopper Architecture In-Depth](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)).
3. **Computer Architecture: A Quantitative Approach (John L. Hennessy, David A. Patterson)**.
4. **Programming Massively Parallel Processors: A Hands-on Approach (David B. Kirk, Wen-mei W. Hwu)**.
5. **Dissecting the NVIDIA Volta GPU Architecture via Microbenchmarking**: 마이크로벤치마크와 명령어 분석으로 Volta 마이크로아키텍처를 조사한 연구 보고서입니다. 결과는 테스트한 Volta 구성에 해당하며 후속 세대에 그대로 일반화할 수 없습니다 ([arXiv:1804.06826](https://arxiv.org/abs/1804.06826)).

본 문서에서 해설한 아키텍처 지식은 하드웨어의 진화와 함께 진부화되는 부분도 있을 수 있지만, '대역폭을 극대화하고 병렬성을 끌어내며 레이턴시를 숨긴다'는 근본적인 물리 원칙은 컴퓨터 과학의 보편적 진리로 계속 남을 것입니다.
