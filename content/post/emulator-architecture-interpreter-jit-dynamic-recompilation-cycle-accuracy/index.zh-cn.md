---
title: "为什么老旧游戏机能用软件重现：模拟器架构——指令解释、JIT动态重编译、Fastmem与周期级精度"
description: "介绍游戏机模拟的基本原理，涵盖解释器、JIT 重编译、内存映射与芯片同步，并讨论精度、兼容性和性能之间的权衡。"
slug: "emulator-architecture-interpreter-jit-dynamic-recompilation-cycle-accuracy"
lastmod: "2026-12-13"
date: "2026-10-14T12:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "计算机科学"
tags:
  - "Emulation"
  - "Computer Architecture"
  - "JIT Compilation"
  - "Systems Programming"
  - "Computer Science"
math: true
draft: false
---

## 1. 从硅片到数学：通用图灵机与硬件的有限状态机同构

1983 年的红白机（NES）、1990 年的超级任天堂（SNES）、2000 年的 PlayStation 2 和 2001 年的 GameCube 都由专用芯片与外设构成。今天，软件模拟器可以在 x86-64 或 ARM64 设备上重现其中一部分硬件行为，并运行相应软件；兼容性、时序精度和画面效果取决于具体实现与设置。

### 1.1 通用图灵机与可计算性

另一种计算模型能够模拟图灵机计算过程的理论依据之一，是英国数学家<strong>艾伦·图灵（Alan Turing）</strong>在 1936 年的论文[《On Computable Numbers, with an Application to the Entscheidungsproblem》](https://cs.stanford.edu/people/trevisan/cs172-07/turing36.pdf)中提出的<strong>通用图灵机（Universal Turing Machine, UTM）</strong>：

$$U(\langle M \rangle, x) = M(x)$$

通用图灵机的结果说明了一种理论可能性：给定某台图灵机的描述和输入，另一台机器可以模拟其计算过程。但它并不能证明某个具体模拟器准确建模了硬件的所有相关行为，也不能保证其满足实时期限；这些仍需通过硬件研究、测量和测试来验证。

### 1.2 数字电路与有限状态机

在抽象模型中，由有限状态寄存器和同步逻辑组成的电路可表示为<strong>确定性有限状态自动机（Deterministic Finite State Machine, FSM）</strong>。设游戏机在离散时钟周期 $t$ 的全部寄存器、标志位、VRAM、OAM 及主内存（WRAM）比特构成的总体状态向量为 $S_t \in \mathcal{S}$，外部手柄输入为 $I_t \in \mathcal{I}$，则芯片内部数百万个逻辑门在两个时钟沿之间执行的物理运算，严格对应两个纯数学函数：

$$S_{t+1} = \delta(S_t, I_t), \qquad O_t = \lambda(S_t, I_t)$$

在抽象数字模型中，可以用宿主 CPU 的位运算实现相同的状态转移和输出规则。这只说明离散模型之间的对应关系，并不能证明模拟器复现了硬件时序或物理效应。

### 1.3 模拟与仿真，以及实时期限

可计算性并不等于实时性。以 NTSC 制式的超级任天堂为例，用公称主时钟和简化的 $262$ 条扫描线、每行 $1364$ 个时钟估算，帧率约为：

$$f_{\text{frame}} \approx \frac{21,477,272\,\text{Hz}}{262 \times 1364} \approx 60.1\,\text{Hz} \implies T_{\text{frame}} \approx 16.64\,\text{ms}$$

这是近似值。扫描线长度、隔行模式、DMA 和设备时钟都会影响实际时序。

实体硬件中的数字逻辑按照各自的时钟和时序并行工作。软件模拟器必须及时更新模型状态，才能跟上目标系统；缓冲、调度和宿主性能都会影响音视频是否流畅。

---

## 2. CPU 模拟基础：从 Switch 解释器到直接线程化代码

### 2.1 经典取指、译码与执行 Switch 解释器

最直观的 CPU 模拟方式是编写一个 `while` 循环，按照<strong>取指（Fetch）$\to$ 译码（Decode）$\to$ 执行（Execute）</strong>的顺序，用庞大的 `switch (opcode)` 语句逐条解释客体机（Guest）指令。

```c
void cpu_run_timeslice(CPUState *cpu) {
    while (cpu->cycles_remaining > 0) {
        uint8_t opcode = bus_read8(cpu, cpu->pc++);
        switch (opcode) {
        case 0xA9: /* LDA #imm */
            cpu->a = bus_read8(cpu, cpu->pc++);
            cpu->flag_z = (cpu->a == 0);
            cpu->flag_n = (cpu->a & 0x80) != 0;
            cpu->cycles_remaining -= 2;
            break;
        case 0x4C: /* JMP abs */
            cpu->pc = bus_read16(cpu, cpu->pc);
            cpu->cycles_remaining -= 3;
            break;
        default:
            cpu_raise_illegal_opcode(cpu, opcode);
            return;
        }
    }
}
```

这种结构易于实现和调试，但它按客体指令逐条取指和译码。编译器可能将密集的 `switch` 编译为跳转表和间接跳转；生成代码依赖编译器、选项和分支结构。间接分支预测失败会浪费流水线工作，但成本和频率取决于宿主 CPU 与客体指令流，不能假定每条指令都有固定惩罚。

### 2.2 间接分支与预测

当多个操作码共享一个间接跳转点时，宿主处理器需要预测该分支的目标。不同 CPU 的预测器设计不同，编译器还可能合并多个分支点，因此预测效果与速度提升都依赖实现和工作负载。

### 2.3 直接线程化代码与尾调用解释器

GCC 和 Clang 的标签地址扩展（`&&label` 与 `goto *expr`）可用于在各操作码处理器末尾安排独立的分发点。若编译器保留这些分支点，某些工作负载的预测可能改善；编译器也可能合并分支，效果需要实测。解释器性能与分支预测的关系可参见 [Ertl 和 Gregg 的评估](https://jilp.org/vol5/v5paper12.pdf)。尾调用解释器是另一种实现方式；`[[clang::musttail]]` 等机制有编译器和签名限制，不能保证更好的寄存器分配或性能。

```c
/* GCC/Clang 扩展示意：真实代码还需处理非法操作码。 */
void cpu_run_threaded(CPUState *cpu) {
static const void *dispatch[256] = { [0xA9] = &&op_lda, [0x4C] = &&op_jmp };
#define DISPATCH() do { \
    if (cpu->cycles_remaining <= 0) return; \
    uint8_t op = bus_read8(cpu, cpu->pc++); \
    goto *dispatch[op]; \
} while (0)
DISPATCH();
op_lda:
    cpu->a = bus_read8(cpu, cpu->pc++);
    cpu->cycles_remaining -= 2;
    DISPATCH();
op_jmp:
    cpu->pc = bus_read16(cpu, cpu->pc);
    cpu->cycles_remaining -= 3;
    DISPATCH();
}
```

## 3. 动态二进制翻译（JIT / Dynarec）

许多模拟器和指令集转换系统使用<strong>动态二进制翻译（DBT）</strong>执行客体代码，也称为动态重编译（Dynarec）或即时编译（JIT）。项目实现各有不同，也有系统把 JIT 与解释执行结合起来。JIT 可在客体程序计数器到达尚未编译的代码块时翻译该块，并缓存宿主代码；只要代码块仍有效，就可能复用翻译结果，减少重复取指和译码。代码块划分、缓存失效方式及性能收益均取决于具体实现和工作负载。

### 3.1 JIT 重编译流水线

下图展示一种基于中间表示的常见流程；各实现可能省略、合并或调整这些阶段。

```mermaid
flowchart TD
    G["客体机器码基本块 (Guest MIPS / PowerPC / 65816)"] --> L["1. 指令提升与译码 (Lifting to SSA IR)<br/>将客体指令拆解为架构无关的静态单赋值中间表示"]
    L --> O["2. 中间表示优化遍 (IR Optimization Passes)<br/>常量传播、死标志消除 (Dead-Flag Elision)、窥孔优化"]
    O --> R["3. 寄存器分配与指令选择 (Register Allocation)<br/>线性扫描将最热客体寄存器映射至宿主 x86-64 / ARM64 物理寄存器"]
    R --> E["4. 代码发射与块链接 (Code Emission & Block Chaining)<br/>写入可执行内存页并直接修补块间原生 jmp 指令"]
    E --> X["5. 执行生成的宿主机器码<br/>代码缓存与自修改代码失效机制因实现而异"]
```

JIT 可在客体程序计数器（$\\text{PC}$）到达尚未编译的代码块时进行翻译，并缓存宿主代码。只要代码块仍有效，就可能复用翻译结果，减少重复取指和译码。代码块划分、缓存失效方式及性能收益均取决于具体实现和工作负载。

### 3.2 SSA 中间表示与优化

图中的中间表示将客体指令拆解为较小操作，供后续分析和优化。

### 3.3 死标志消除

客体指令可能更新随后不会被读取的标志位。JIT 可通过活跃性分析删除不会影响后续行为的计算；可删除的比例和性能效果因指令流与实现而异。

### 3.4 寄存器分配与基本块链接

JIT 可以把常用客体寄存器映射到宿主寄存器，并在目标块仍有效时直接链接已编译块，减少重复调度。实现和获益取决于客体代码与宿主架构。

### 3.5 自修改代码（SMC）

如果客体程序改写了已编译代码，模拟器必须识别受影响的缓存块并使其失效。写保护、页追踪或显式检查等实现各不相同。

以下是活跃性分析的简化伪代码：前两次运算产生的标志在被读取前就被覆盖；第三次运算只需保留此分支读取的 Z 标志。实际转换还须正确处理客体与宿主标志语义的差异。

```c
/* 简化的 SSA 风格伪代码，不是某模拟器的实际输出。 */
r0 = r1 + 4;                 /* 其标志未被读取 */
r2 = r3 + r0;                /* 上一次标志被覆盖 */
r4 = r2 - 1;
if (r4 == 0) goto loop_target; /* 此例只需要 Z */
```

下面的 C 风格伪代码对比了朴素翻译和一种可能的优化结果。生成的宿主指令会因后端与目标架构而异：

```c
/* 优化前：每次运算都计算并保存客体标志。 */
r0 = add_with_flags(r1, 4, &flags);
r2 = add_with_flags(r3, r0, &flags);
r4 = sub_with_flags(r2, 1, &flags);
if (!flags.z) goto loop_target;

/* 优化后示意：只保留控制流真正读取的 Z 条件。 */
r0 = r1 + 4;
r2 = r3 + r0;
r4 = r2 - 1;
if (r4 != 0) goto loop_target;
```

工业级 JIT 引擎常见的优化包括：
1. <strong>死标志消除（Dead-Flag Elision）与惰性标志求值</strong>：若客体代码中的标志在读取前被覆盖，JIT 可用活跃性分析省略相应计算。可省略的工作比例取决于指令流与实现。
2. <strong>寄存器分配</strong>：编译器可把部分客体值保存在宿主寄存器中，减少某些状态的内存读写；分配与溢出策略取决于后端。
3. <strong>基本块链接</strong>：部分 JIT 可把有效的已编译目标块直接连接起来，减少调度开销。代码地址改变或块失效时必须更新链接。
4. <strong>自修改代码处理</strong>：客体代码被改写时，模拟器需要使受影响的翻译失效。显式缓存操作、写入追踪、页保护等方法视客体硬件和宿主平台而定。

| 评估维度 | Switch 解释器 | 直接线程化解释器 | 动态重编译（JIT / Dynarec） |
| :--- | :--- | :--- | :--- |
| 核心机制 | 每条客体指令取指、译码并分发 | 在各操作码处理程序中分发下一条客体指令 | 编译并缓存客体代码块，再执行宿主代码 |
| 性能表现 | 取决于解释循环、编译器、宿主及负载 | 某些负载中分发预测可能改善；需实测 | 可减少重复取指和译码，但编译与缓存也有成本 |
| 优化能力 | 跨指令视野通常有限 | 仍以逐指令解释为主 | 可使用中间表示、活跃性分析和寄存器分配等优化 |
| 实现与移植 | 相对直接；仍需处理目标硬件语义 | 常依赖编译器扩展 | 需要代码缓存、失效机制及宿主后端 |
| 时序建模 | 可逐指令更新时钟；总线时序另行建模 | 同样可逐指令更新 | 需管理代码块内的时钟、事件和中断边界 |

---

## 4. 内存系统与 Fastmem

### 4.1 MMIO 与非均匀内存映射

下面的简化伪代码展示软件总线分发的基本思路；地址范围和未映射访问策略取决于目标系统：

```c
void bus_write32(System *sys, uint32_t addr, uint32_t value) {
    if (addr < RAM_END) {
        ram_write32(sys, addr, value);
    } else if (is_mmio(addr)) {
        mmio_dispatch_write(sys, addr, value);
    } else if (is_read_only_rom(addr)) {
        return;
    } else {
        cpu_raise_bus_error(sys->cpu, addr);
    }
}
```

游戏机的 CPU 不仅访问普通 RAM，还通过读写特定地址的<strong>内存映射 I/O（MMIO）</strong>寄存器来控制 PPU 画面合成、触发 DMA 传输或读取手柄状态。软件地址分发会增加工作，但实际成本取决于地址映射、访问类型、宿主与实现；MMIO 访问通常还需要调用设备处理逻辑。

### 4.2 Fastmem

一些模拟器使用宿主虚拟内存功能缩短常见 RAM 访问路径。Fastmem 并非所有项目都采用同一机制，也不能一概说会申请 4 GB 连续地址空间：
1. 模拟器为客体地址空间保留或映射宿主虚拟地址区域；具体大小和平台 API 因实现而异。
2. 普通 RAM 地址可以直接映射或通过快速查表转换。
3. MMIO、未映射区和特殊访问需按项目的保护、异常或显式分发机制处理。

常见 RAM 访问在某些实现中可缩短为简单的宿主访存；地址转换、MMIO 和异常处理的成本仍取决于处理器、访问模式及实现：

```nasm
; rbx = 某实现保留的客体地址映射基址, edi = 客体虚拟地址
mov eax, dword ptr [rbx + rdi]   ; 某些实现中，普通 RAM 快速路径可能类似这样
```

Fastmem 可以减少某些软件地址检查，但不能消除 MMIO、保护、失效处理或宿主内存访问本身的成本。

---

## 5. 并行设备、时序与周期精度

模拟器开发者 Near（曾用名 byuu）在[2011 年 Ars Technica 的文章](https://arstechnica.com/gaming/2011/08/accuracy-takes-power-one-mans-3ghz-quest-to-build-a-perfect-snes-emulator/)中提到，当时注重精度的 bsnes 根据游戏不同，需要约 2–3 GHz 的宿主处理能力。这是特定时期、实现和工作负载下的经验，并非周期精确模拟的通用最低配置。

### 5.1 SNES 的并行设备与时钟域

SNES 有多个并行设备。NTSC 主时钟约为 $21.477272\,\text{MHz}$；主 CPU（Ricoh 5A22）、DMA/HDMA 控制器和两颗 PPU 处理总线访问与显示工作。音频 SPC700/S-DSP 使用独立时钟域，部分卡带还带有 SA-1、Super FX 等增强芯片。设备时序和通信不能简化为单一 CPU 时钟（[SNESdev 时序资料](https://snes.nesdev.org/wiki/Timing)）；具体细节应按芯片资料与实现核实。

### 5.2 扫描线批处理与光栅效果

简化的扫描线模拟器会让 CPU 按一条扫描线的时序运行，再一次性绘制这一行。NTSC 扫描线通常为 $1364$ 个主时钟，但存在特例，DMA 和显示模式也会影响时序。一个有文献记录的例子是 SNES 游戏 [《Air Strike Patrol》](https://archive.ares-emu.net/near.sh/articles/emulation/state-of-emulation-iii.html)：游戏通过定时中断，在几条扫描线中短暂修改显示亮度，以绘制机体阴影。若模拟器只在扫描线结束时绘图，就可能错过这些中途变化。

```mermaid
flowchart TD
    subgraph Inaccurate["粗粒度扫描线模拟 (Scanline-Accurate: 快速但易出渲染错误)"]
        S1["CPU 在一段扫描线期间运行<br/>显示亮度寄存器短暂改变后恢复"] --> S2["扫描线结束时才渲染整行<br/>可能只看到恢复后的最终寄存器值"]
    end

    subgraph CycleAcc["周期级精度协程同步 (Cycle-Accurate Co-routine Synchronization)"]
        C1["CPU 与 PPU 按实现选定的同步点推进<br/>CPU 写入显示寄存器"] --> C2["必要时先处理此前待完成的 PPU 工作<br/>再应用寄存器变化"]
        C2 --> C3["之后继续推进并输出画面<br/>可保留时序重要的中途效果"]
    end
```

### 5.3 以协程与事件调度进行同步

Near 在 bsnes 等模拟器中采用的方案之一是用户态协程，使用 [`libco`](https://bsnes.org/articles/cooperative-threading) 等库在主要设备模型间切换。模拟器可在总线访问或其他同步点比较设备时钟，让需要追赶的设备继续运行。SNES 音频子系统有独立时钟，因此还必须建模时钟比率和同步点。上下文切换的成本、切换频率和可达到的精度取决于平台与实现；事件调度也可减少不必要的切换。

## 6. 非标准浮点行为、Run-Ahead、FPGA 与数字保存

### 6.1 与 IEEE 754 不同的 PS2 浮点行为

PlayStation 2 的 Emotion Engine（EE）和向量单元（VU0/VU1）在浮点格式及指令行为上与 IEEE 754 有差异。例如，在某些 PS2 单元中，IEEE 754 用指数位模式 `0xFF` 表示 `Inf` 或 `NaN` 的位型可能有不同解释，包括作为有限值处理的情况。溢出、非规格化数和舍入的行为会随单元和指令变化，不应简化为一条统一规则。可参阅 [PS2 技术资料](https://israpps.github.io/ps2tek/) 与 [PCSX2 的实现和设置](https://github.com/PCSX2/pcsx2/blob/master/pcsx2/Config.h)。

模拟器不能总是把客体浮点指令直接映射到宿主运算，而要重现目标单元和指令的行为。PCSX2 有 EE/VU 溢出处理设置和针对特定游戏的兼容修正；实现路径因指令而异，不能假定始终使用某一套宿主指令或软件浮点回退。

### 6.2 Run-Ahead：降低游戏内部输入延迟

有些游戏从读取输入到画面反映输入需要一帧或多帧。手柄、操作系统、模拟器、视频输出和显示器也会增加延迟。Run-Ahead 使用保存状态先行模拟，补偿配置的游戏内部延迟帧数；效果取决于游戏和设置，额外模拟会增加宿主处理负荷。它针对游戏内部延迟，不保证手柄到屏幕的总延迟一定低于原机（[Libretro 的 Run-Ahead 文档](https://docs.libretro.com/guides/runahead/)）。

简化地说，若游戏的内部延迟为 $k=2$ 帧，模拟器可从较早保存的状态恢复，注入最新输入，先行计算两帧并丢弃中间输出，再把最终状态送入正常显示流程。状态演进可示意为：

$$S'_{T-1} = \delta(S_{T-2}, I_{\text{new}}), \quad S'_T = \delta(S'_{T-1}, I_{\text{new}})$$

具体流程取决于实现；非确定性游戏或保存状态不适用时可能无法使用。

下表概括常见技术及其取舍；实际表现取决于具体实现和工作负载。

| 领域 | 技术 | 核心做法 | 注意事项 |
| :--- | :--- | :--- | :--- |
| CPU 执行 | Switch 解释器 | 在循环中逐条取指、译码和执行 | 实现相对直接；时序精度由模型决定 |
| CPU 执行 | Threaded code / tail call | 从操作码处理器分发到下一个处理器 | 效果取决于编译器、宿主和工作负载 |
| CPU 执行 | JIT / Dynarec | 翻译并复用客体基本块的宿主代码 | 需要后端、代码缓存、失效和事件管理 |
| CPU / OS | HLE | 用宿主例程替代部分 BIOS、OS 或 DSP 处理 | 可能与底层硬件行为不同 |
| 内存 | 软件总线分发 | 将访问路由到 RAM、ROM 或 MMIO | 开销与精度取决于地址映射和实现 |
| 内存 | Fastmem | 用宿主虚拟内存加速部分常见访问 | MMIO、保护和异常仍需专门处理 |
| 芯片同步 | 扫描线批处理 | 按扫描线等时间段推进 CPU 和 PPU | 可能遗漏扫描线中途的寄存器变化 |
| 芯片同步 | 周期 / 事件同步 | 按选定粒度推进各设备 | 可建模细粒度交互，成本取决于设计 |

### 6.3 FPGA 硬件重建与软件模拟

FPGA 包含可编程逻辑单元（如查找表和触发器）以及可配置互连。Verilog 或 VHDL 设计可以把多个操作映射到并行逻辑中。FPGA 核心并不会自动与原机行为一致；它和软件模拟器都依赖硬件模型、实现和验证。硬件测量、芯片分析、软件模型和 HDL 实现可以互相补充。

### 6.4 数字文化遗产的保存

工程师和研究者出于兼容性、研究、访问和数字保存等原因，持续记录旧处理器并开发模拟器。电子设备和存储介质会老化，故障模式与发生时间因部件而异；长期保存需要文档、经验证的软件副本、定期检查、权利信息以及可用的读取设备。模拟器可以帮助在其他系统上运行旧软件，但源码单独并不能保留原硬件的一切行为。
