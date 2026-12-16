---
title: "Why Old Game Consoles Can Be Recreated in Software: The Architecture of Emulation — Interpreters, JIT Dynamic Recompilation, Fastmem, and Cycle Accuracy"
description: "An overview of console emulation, from interpreters and JIT recompilation to memory mapping and chip synchronization, with a focus on the trade-offs among accuracy, compatibility, and performance."
slug: "emulator-architecture-interpreter-jit-dynamic-recompilation-cycle-accuracy"
lastmod: "2026-12-13"
date: "2026-10-14T12:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Computer Science"
tags:
  - "Emulation"
  - "Computer Architecture"
  - "JIT Compilation"
  - "Systems Programming"
  - "Computer Science"
math: true
draft: false
---

The Nintendo Entertainment System (1983), the Super Nintendo Entertainment System (1990), the Sony PlayStation 2 (2000), and the Nintendo GameCube (2001) were not general-purpose personal computers. They were highly specialized <strong>constellations of custom silicon (ASICs and custom LSI chips)</strong>. Working under tight transistor budgets and aggressive manufacturing cost constraints, hardware engineers of the 1980s through the early 2000s etched bespoke instruction set extensions, custom Picture Processing Units (PPUs) capable of hardware tile composition and per-scanline affine transformations (such as SNES Mode 7), custom Audio Processing Units (APUs) with dedicated DSP waveform synthesizers, and intricate DMA bus matrices directly into silicon wafers.

Yet today, without owning a single piece of that original silicon, we can boot commercial ROM images and optical discs from those consoles on a general-purpose PC or smartphone powered by an Intel/AMD x86-64 processor or an Apple Silicon ARM64 chip—sometimes offering enhancements such as higher internal resolutions or latency-reduction features, depending on the emulator and configuration. The software discipline that makes this possible is <strong>hardware emulation</strong>.

Game consoles and modern PCs use different instruction sets and device designs. An emulator must model more than the guest CPU: it also has to account for memory maps, graphics and audio devices, interrupts, and timing. This article looks at approaches to compatibility and accuracy, and the performance trade-offs they involve.

This article surveys several emulator architectures: interpreters, dynamic recompilation, memory mapping, and device synchronization. Examples include game emulators and translation systems such as [Apple Rosetta](https://developer.apple.com/documentation/apple-silicon/about-the-rosetta-translation-environment). It also discusses accuracy, compatibility, and performance trade-offs.

---

## Chapter 1: From Silicon to Mathematics — The Universal Turing Machine and Finite-State Models

### 1.1 The Universal Turing Machine and Computability
A theoretical basis for simulating one computational model on another is the universal Turing machine, described by the British mathematician <strong>Alan Turing</strong> in his 1936 paper, ["On Computable Numbers, with an Application to the Entscheidungsproblem"](https://cs.stanford.edu/people/trevisan/cs172-07/turing36.pdf). Practical emulator accuracy is a separate engineering question.

In that paper, Turing formalized the concept of algorithmic computation using an abstract device consisting of an infinite tape, a read/write head, and a finite table of state transitions—now known as a Turing Machine. More importantly, Turing proved that it is possible to construct a single <strong>Universal Turing Machine (UTM)</strong>, denoted $U$, which takes as its input both the encoded structural description $\langle M \rangle$ of *any* arbitrary Turing Machine $M$ and an input string $x$, and step-by-step computes the exact same output that $M$ would produce when given $x$:

$$U(\langle M \rangle, x) = M(x)$$

The universal-machine result establishes a theoretical capability: a machine can simulate a specified Turing machine from its description and input. It does not prove that a particular emulator models every relevant hardware behavior accurately or meets a real-time deadline. Those are engineering questions answered through hardware research, measurement, and testing.

### 1.2 Digital Circuits as Deterministic Finite State Machines (FSMs)
A synchronous digital circuit can be modeled at a chosen level of abstraction as a <strong>Deterministic Finite State Machine (FSM)</strong> operating over discrete time steps. The model captures logical state and transitions; physical timing and electrical effects require separate treatment.

Consider the entirety of the state stored inside a digital game console at a discrete clock tick $t \in \mathbb{N}$:
- Every general-purpose register, program counter ($\text{PC}$), pipeline latch, and status flag inside the CPU.
- Every byte of Video RAM (VRAM), Object Attribute Memory (OAM), palette CGRAM, and internal pixel shift register inside the PPU.
- Every phase accumulator, envelope counter, and sample buffer inside the APU.
- Every bit stored across main Working RAM (WRAM) and cartridge SRAM.

Because all of these storage elements are finite collections of bistable flip-flops and SRAM cells, the total architectural state of the entire console at clock tick $t$ can be represented as a single finite bit-vector $S_t$ belonging to a finite state space $\mathcal{S} = \{0, 1\}^N$ (where $N$ is the total number of state bits in the machine). Similarly, let $I_t \in \mathcal{I}$ represent the external input vector latched at tick $t$ (such as controller button states or optical drive sector reads). Between clock tick $t$ and tick $t+1$, all the combinational logic gates (AND, OR, NOT, XOR, multiplexers, and adders) etched into the console's silicon compute two pure mathematical functions:

$$S_{t+1} = \delta(S_t, I_t)$$
$$O_t = \lambda(S_t, I_t)$$

Here, $\delta: \mathcal{S} \times \mathcal{I} \to \mathcal{S}$ is the <strong>state transition function</strong>, and $\lambda: \mathcal{S} \times \mathcal{I} \to \mathcal{O}$ is the <strong>output function</strong> that yields the RGB pixel voltages sent to the display and the pulse-code modulated (PCM) audio samples sent to the digital-to-analog converter (DAC).

At the level of an abstract digital model, Boolean gates can be implemented with a host CPU’s bitwise operations (`&`, `|`, `^`, `~`, `+`, `<<`). This correspondence describes the discrete model; it does not automatically reproduce analog effects such as voltage transitions or propagation delays. How closely an emulator matches hardware depends on the model and its validation.

### 1.3 Simulation vs. Emulation and the Real-Time Complexity Wall
In computer science, we draw a sharp distinction between <strong>simulation</strong> and <strong>emulation</strong>:
- <strong>Simulation</strong> models the underlying physical or internal processes of a system for analysis—for example, using SPICE to solve differential equations governing transistor gate capacitance and voltage transients. A circuit simulator may take three hours to compute one millisecond of console execution, and that is perfectly acceptable.
- <strong>Emulation</strong> reproduces the externally observable behavior and functional interfaces of a guest system on a host system so that unmodified guest software executes seamlessly.

Therefore, the central challenge of console emulation is not *computability* (Turing settled that in 1936), but <strong>computational complexity under a hard real-time deadline</strong>. An NTSC console refreshes its video frame at roughly $60\,\text{Hz}$. Using the Super Nintendo's nominal $21.477272\,\text{MHz}$ main clock and a simplified frame of $262$ scanlines with $1364$ clocks each gives an estimate of about $60.1\,\text{Hz}$ ($16.64\,\text{ms}$ per frame). Actual timing varies with scanline length, interlace, DMA, and display mode, so this is only an approximation:

$$f_{\text{frame}} \approx \frac{21,477,272\,\text{Hz}}{262 \times 1364} \approx 60.1\,\text{Hz} \implies T_{\text{frame}} \approx 16.64\,\text{ms}$$

In physical hardware, digital logic operates concurrently according to the clocks and timing of its devices. A software emulator running on a general-purpose host must update the modeled state quickly enough to keep up with the target system; buffering, scheduling, and host performance all affect whether audio and video remain smooth. Bridging hardware parallelism and software execution is one of the challenges of emulator architecture.

---

## Chapter 2: Fundamentals of CPU Emulation — From Switch Interpreters to Direct Threaded Code

The heart of any emulator is its virtual Central Processing Unit (CPU), responsible for executing the machine code of the guest processor—whether a MOS 6502 (NES), a WDC 65C816 (SNES), a Motorola 68000 (Sega Genesis), a MIPS R3000A/R5900 (PS1/PS2), or an IBM PowerPC Gekko/Broadway (GameCube/Wii).

### 2.1 The Classical Fetch-Decode-Execute Switch Interpreter
The most straightforward way to emulate a guest CPU is to directly mirror its hardware <strong>Fetch $\to$ Decode $\to$ Execute</strong> cycle using a C/C++ or Rust `while` loop containing a large `switch` statement over the instruction opcode. This architecture is known as a <strong>Switch-Dispatch Interpreter</strong>.

Below is a representative C implementation of a classical switch interpreter for an 8-bit/16-bit accumulator-based guest CPU:

```c
// A classical Switch-Dispatch Interpreter loop
void cpu_run_timeslice(CPUState *cpu) {
    while (cpu->cycles_remaining > 0) {
        // 1. FETCH: Read the 8-bit opcode at the Program Counter (PC)
        uint8_t opcode = bus_read8(cpu, cpu->pc++);

        // 2. DECODE & EXECUTE: Branch to the appropriate instruction handler
        switch (opcode) {
            case 0xA9: { // LDA #imm (Load Immediate into Accumulator A)
                uint8_t imm = bus_read8(cpu, cpu->pc++);
                cpu->a = imm;
                cpu->flag_z = (cpu->a == 0);
                cpu->flag_n = (cpu->a & 0x80) != 0;
                cpu->cycles_remaining -= 2;
                break;
            }
            case 0x69: { // ADC #imm (Add Immediate with Carry to Accumulator A)
                uint8_t imm = bus_read8(cpu, cpu->pc++);
                uint16_t sum = (uint16_t)cpu->a + (uint16_t)imm + (cpu->flag_c ? 1 : 0);
                // Signed overflow occurs if both inputs have the same sign,
                // which differs from the sign of the sum:
                cpu->flag_v = (~(cpu->a ^ imm) & (cpu->a ^ sum) & 0x80) != 0;
                cpu->flag_c = (sum > 0xFF);
                cpu->a = (uint8_t)sum;
                cpu->flag_z = (cpu->a == 0);
                cpu->flag_n = (cpu->a & 0x80) != 0;
                cpu->cycles_remaining -= 2;
                break;
            }
            case 0x4C: { // JMP abs (Unconditional Jump to 16-bit absolute address)
                uint16_t target = bus_read16(cpu, cpu->pc);
                cpu->pc = target;
                cpu->cycles_remaining -= 3;
                break;
            }
            // ... 253 additional opcode handlers ...
        }
    }
}
```

A switch interpreter is relatively straightforward, portable, and easy to debug. It can account for guest instruction costs, but cycle-accurate behavior may require finer-grained bus and device timing than instruction boundaries alone provide. For some early 8-bit systems it can be sufficient; workload, accuracy target, and host hardware determine whether it has enough performance.

### 2.2 Indirect Branch Prediction
Why can a `switch (opcode)` loop be costly? When a C compiler handles a dense `switch`, it may emit a jump table and indirect branch at the top of the loop; the generated code depends on the compiler, options, and cases.

Modern processors use branch prediction and speculative execution to keep their pipelines busy. For an indirect jump (`jmp [reg]`), the hardware <strong>indirect branch predictor</strong> and <strong>Branch Target Buffer (BTB)</strong> use branch history and other implementation-specific information to predict a target before it is resolved. Predictor design and the cost of a wrong prediction vary across CPUs.

When dispatch uses one indirect branch site, that branch can select among many handler targets. This may make prediction less effective for some workloads, but the result depends on branch-predictor design, compiler output, and the guest instruction stream. A misprediction wastes some pipeline work; it does not impose a fixed cost on every guest instruction ([Ertl and Gregg](https://jilp.org/vol5/v5paper12.pdf)).

### 2.3 Direct Threaded Code (Computed Goto) and Tail-Call Interpreters
To change the dispatch structure without abandoning interpretation, some emulator authors use <strong>Direct Threaded Code</strong> with the GCC/Clang labels-as-values extension (`&&label` and `goto *expr`). Instead of jumping back to the top of the `while` loop after each opcode (`break;`), a handler can dispatch directly to the next one:

```c
// Direct Threaded Code using Computed Goto (&&label)
// Schematic example: most opcodes, full table initialization, and error handling are omitted.
void cpu_run_threaded(CPUState *cpu) {
    static const void * const dispatch_table[256] = {
        [0x00] = &&op_BRK,
        // ...
        [0x4C] = &&op_JMP_abs,
        [0x69] = &&op_ADC_imm,
        [0xA9] = &&op_LDA_imm,
        // ...
    };

    #define DISPATCH() do { \
        if (cpu->cycles_remaining <= 0) return; \
        uint8_t next_op = bus_read8(cpu, cpu->pc++); \
        goto *dispatch_table[next_op]; \
    } while (0)

    DISPATCH(); // Kick off execution

op_LDA_imm: {
        uint8_t imm = bus_read8(cpu, cpu->pc++);
        cpu->a = imm;
        cpu->flag_z = (cpu->a == 0);
        cpu->flag_n = (cpu->a & 0x80) != 0;
        cpu->cycles_remaining -= 2;
        DISPATCH(); // Emits a dedicated indirect jmp instruction strictly for LDA!
    }

op_ADC_imm: {
        uint8_t imm = bus_read8(cpu, cpu->pc++);
        // ... ADC arithmetic ...
        cpu->cycles_remaining -= 2;
        DISPATCH(); // Emits a dedicated indirect jmp instruction strictly for ADC!
    }

op_JMP_abs: {
        cpu->pc = bus_read16(cpu, cpu->pc);
        cpu->cycles_remaining -= 3;
        DISPATCH();
    }
}
```

If the compiler preserves a separate dispatch at each handler, computed goto can provide different indirect branch sites for different opcodes. This can help prediction, but compilers may merge dispatch sites, and performance depends on the host CPU, compiler, and workload. See [Ertl and Gregg's evaluation](https://jilp.org/vol5/v5paper12.pdf) for measurements of interpreter branch prediction and threaded code.

Another implementation option is a <strong>tail-call interpreter</strong>, where each opcode is handled by a small function that tail-calls the next handler. Attributes such as Clang's `[[clang::musttail]]` can require a tail call in supported contexts, but impose compiler and signature constraints. A tail call can avoid growing the call stack; it does not guarantee better register allocation or performance.

Yet even the most finely tuned threaded or tail-call interpreter remains bound by a fundamental ceiling: <strong>a basic interpreter generally repeats fetch and decode work</strong> for each guest instruction rather than reusing translated native blocks. The resulting overhead depends on the implementation, compiler, host processor, and workload.

---

## Chapter 3: Anatomy of Dynamic Binary Translation (DBT / JIT Dynarec)

Many emulators and translation systems use <strong>Dynamic Binary Translation (DBT)</strong> to improve execution speed across guest and host instruction sets. In emulator engineering it is also called <strong>Dynamic Recompilation (Dynarec)</strong> or <strong>Just-In-Time (JIT) compilation</strong>. Implementations vary, and some combine JIT compilation with interpretation.

### 3.1 The JIT Recompilation Pipeline
Instead of decoding every guest instruction afresh, a JIT recompiler can translate a guest block when the guest Program Counter ($\text{PC}$) reaches an uncompiled address, then cache the generated host code. While the block remains valid, it can be reused to avoid some repeated fetch and decode work. Block structure, invalidation, and the performance effect vary by implementation and workload.

The complete architectural pipeline of a modern IR-based JIT recompiler is illustrated below:

```mermaid
flowchart TD
    A["Guest Program Counter (e.g., PowerPC 0x80004000)"] --> B{"Compiled Block Exists<br/>in JIT Code Cache?"}
    B -- "Yes (Fast Path: Block Chaining / IBTC)" --> C["Execute Native Host Machine Code Directly<br/>(x86-64 / ARM64 Executable Code Cache)"]
    B -- "No (Cold Path: Invoke JIT Compiler)" --> D["1. Front-End Decoder:<br/>Scan Guest RAM to Extract Basic Block up to Branch"]
    D --> E["2. IR Lifting:<br/>Decompose Complex Guest Instructions into<br/>Architecture-Independent SSA Intermediate Representation (IR)"]
    E --> F["3. Middle-End Optimization Passes:<br/>- Dead Flag Elision (Liveness Analysis)<br/>- Constant Propagation & Folding<br/>- Redundant Load/Store Elimination"]
    F --> G["4. Back-End Code Generator & Register Allocator:<br/>Map Hot Guest GPRs/FPRs to Host Registers (rbx, r12-r15, xmm)<br/>Emit Native x86-64 / ARM64 Machine Code"]
    G --> H["5. Block Chaining (Direct Linking):<br/>Backpatch Calling Block's Trailing JMP to Bypass Dispatcher"]
    H --> C
    C --> I["Decrement Cycle Counter & Check Pending Interrupts<br/>Jump Directly to Next Chained Host Block"]
```

Let us examine the five key compiler engineering techniques that give modern Dynarecs their extraordinary performance.

### 3.2 Basic Block Extraction and Lifting to SSA Intermediate Representation (IR)
Early 1990s Dynarecs translated guest instructions directly into host instructions via simple 1-to-N macro templates. Modern emulators (such as Citra, Ryujinx, RPCS3, and QEMU TCG) instead <strong>lift</strong> guest machine instructions into an architecture-neutral <strong>Static Single Assignment (SSA) Intermediate Representation (IR)</strong> before emitting host code.

Why lift to an IR? Because a single guest instruction in architectures like PowerPC, ARM, or 68000 rarely performs just one operation; it bundles the primary arithmetic operation together with multiple implicit side effects—updating four condition code flags, checking for overflow traps, or post-incrementing an address register. By decomposing each guest instruction into fine-grained SSA micro-operations where every variable is assigned exactly once, the JIT compiler exposes all of those implicit side effects to standard dataflow optimization passes.

### 3.3 Dead Flag Elision (Lazy Flag Evaluation)
Dead flag elision is one optimization used in CPU emulators' JIT middle ends. Its benefit depends on how often guest flags are written and read, the guest and host instruction sets, and the JIT implementation.

In most processor architectures—including ARM, 6502, 68000, x86, and PowerPC record-form instructions—almost every arithmetic or logical operation updates four architectural status flags in the condition register:
- <strong>N (Negative / Sign)</strong>: Set if the most significant bit (MSB) of the result is $1$.
- <strong>Z (Zero)</strong>: Set if the result is identically $0$.
- <strong>C (Carry)</strong>: Set if an unsigned carry-out (or borrow) occurred out of the MSB.
- <strong>V (Overflow)</strong>: Set if signed two's-complement arithmetic overflow occurred.

A straightforward translator may need additional host operations to reproduce guest condition flags, particularly when guest and host flag semantics differ. The instruction count varies by guest ISA, host ISA, compiler, and optimization strategy; dead-flag analysis can avoid computing flags that the guest never reads.

Now observe what happens in a typical sequence of four guest instructions inside a basic block:

```nasm
; A 4-instruction sequence inside a Guest CPU Basic Block
ADDS r0, r1, #4      ; r0 = r1 + 4  (Computes and writes N, Z, C, V flags)
ADDS r2, r3, r0      ; r2 = r3 + r0 (OVERWRITES N, Z, C, V flags!)
SUBS r4, r2, #1      ; r4 = r2 - 1  (OVERWRITES N, Z, C, V flags again!)
BNE  loop_target     ; Branches based ONLY on the Z (Zero) flag of SUBS!
```

Look closely at the dataflow of the condition flags across these four instructions:
1. The N, Z, C, and V flags computed by the first `ADDS` instruction are <strong>never read by any instruction</strong> before being completely overwritten by the second `ADDS` instruction!
2. The N, Z, C, and V flags computed by the second `ADDS` instruction are likewise <strong>completely overwritten</strong> by the third instruction (`SUBS`) without ever being inspected!
3. Even in the third instruction (`SUBS`), the trailing conditional branch `BNE` (*Branch if Not Equal*) only tests the <strong>Z (Zero) flag</strong>. If the target basic block immediately overwrites the flags upon entry, then the N, C, and V flags produced by `SUBS` are also dead!

Guest instructions may update condition flags whose values are overwritten before they are read. A JIT compiler can use liveness analysis within a basic block to remove flag calculations that cannot affect later behavior. The removable work and performance benefit depend on the guest code and implementation.

By running a fast backward <strong>Liveness Analysis</strong> pass over the lifted SSA IR of a basic block, the JIT compiler marks flag-computation IR nodes as dead unless a subsequent instruction (or live-out branch exit) actually consumes them:

```c
// [BEFORE OPTIMIZATION] Naive Per-Instruction Translation
r0 = r1 + 4;
compute_and_store_nzcv_add(r1, 4, r0);     // Dead in this example: overwritten before use

r2 = r3 + r0;
compute_and_store_nzcv_add(r3, r0, r2);    // Dead in this example: overwritten before use

r4 = r2 - 1;
compute_and_store_nzcv_sub(r2, 1, r4);     // <-- N, C, V are DEAD! Only Z is live!
if (!cpu->flag_z) goto loop_target;

// Schematic possible output after optimization; actual code depends on the JIT backend.
lea eax, [rcx + 4]      ; r0 = r1 + 4 (LEA doesn't even touch flags)
lea edx, [rbx + rax]    ; r2 = r3 + r0
mov esi, edx
sub esi, 1              ; r4 = r2 - 1 (Naturally sets host x86-64 ZF flag!)
jnz host_loop_target    ; Branches directly using the host CPU's native ZF flag!
```

In this schematic example, some flag calculations can be omitted and a host condition flag may be usable for a guest branch when the semantics match. The actual generated instructions and speedup depend on the guest ISA, host ISA, compiler, JIT design, and workload. Rosetta 2 is an Apple translation environment for x86-64 code on Apple silicon; its public documentation describes JIT and ahead-of-time translation, but does not document the specific hardware flag mode claimed in some accounts. See [Apple's Rosetta 2 documentation](https://support.apple.com/en-hk/guide/security/secebb113be1/web).

### 3.4 Register Allocation and Block Chaining (Direct Block Linking)
A JIT back end can keep frequently used guest values in host registers while translated code runs, spilling some values to memory when needed. The register allocator, calling convention, and balance between host registers and memory depend on the guest and host architectures and on the JIT implementation.

Some JITs also link translated blocks so that a known successor can be reached without returning to a central dispatcher on every transition. Other paths, such as dynamic branch targets, may still use a lookup or dispatcher. Linking and cache invalidation must account for code changes and events; the details and performance effects vary by project.

### 3.5 Self-Modifying Code (SMC) and Instruction Cache Coherency
If guest software changes instructions that have already been translated, the emulator must detect that change and invalidate or update affected translated blocks. Possible approaches include observing writes to guest code, handling guest cache-management instructions, using host memory protection, or checking translated code against guest memory. A project may combine several methods. The correct strategy depends on guest cache semantics, host operating system, memory layout, and the emulator's JIT design.

---

## Chapter 4: Memory Subsystems and Fastmem — Using Host Virtual Memory

Memory access (guest load and store instructions) is another factor in emulator performance. The share of memory operations varies by architecture and workload. If guest-address translation or MMIO handling is expensive, optimizing arithmetic alone may have limited effect.

### 4.1 The Challenge of Non-Uniform Console Memory Maps and MMIO
Why can't an emulator simply allocate a flat array `uint8_t ram[SIZE]` and translate a guest memory read into `ram[guest_addr]`? Because a console's physical address space is not a single contiguous block of RAM; it is a fragmented patchwork of RAM, mirrored address ranges, ROM banks, scratchpad caches, and <strong>Memory-Mapped I/O (MMIO) hardware registers</strong>.

Consider a simplified 32-bit console address map:
- `0x0000_0000` – `0x01FF_FFFF`: 32 MB Main WRAM
- `0x0200_0000` – `0x03FF_FFFF`: Mirror of Main WRAM (addresses wrap via `addr & 0x01FFFFFF`)
- `0x1000_0000` – `0x1000_FFFF`: <strong>Memory-Mapped I/O (MMIO) Registers</strong> (GPU command FIFOs, DMA channel triggers, audio registers, interrupt controllers)
- `0x1FC0_0000` – `0x1FFF_FFFF`: 4 MB Boot ROM (Read-Only; writes must be silently ignored)

Notice the crucial role of <strong>MMIO</strong>. When a game wants to start a DMA transfer or upload vertices to the GPU, it executes a standard CPU store instruction (such as `sw t0, 0(s1)`) targeting a special physical address like `0x10003000`. That write does not store data in RAM; on real silicon, the address decoder routes the write strobe directly to the DMA controller chip, immediately triggering a hardware side effect.

In a naive emulator using software bus dispatch, *every single load and store instruction* in the guest program must pass through an address classifier:

```c
// Naive Software Bus Dispatch: Runs on EVERY guest memory write!
void bus_write32(System *sys, uint32_t addr, uint32_t val) {
    if (addr < 0x04000000) {
        // Main RAM and its mirror (mask to 32 MB)
        *(uint32_t *)(&sys->ram[addr & 0x01FFFFFF]) = val;
    } else if (addr >= 0x10000000 && addr < 0x10010000) {
        // Memory-Mapped I/O Register: Trigger hardware side effects!
        mmio_dispatch_write(sys, addr, val);
    } else if (addr >= 0x1FC00000 && addr < 0x20000000) {
        // Boot ROM is read-only; ignore writes
        return;
    } else {
        // Unmapped physical address: raise Guest Bus Error exception
        cpu_raise_exception(sys->cpu, EXC_BUS_ERROR, addr);
    }
}
```

The share of ordinary RAM accesses varies by game. Fastmem can reduce software address checks, but translation and memory-access costs still depend on the processor, caches, and access pattern.

### 4.2 Software TLBs and Fastmem
Some emulators use a software translation lookaside buffer (TLB) to look up guest memory pages and route accesses to host RAM or a slower handler. Other designs use host virtual-memory mappings to shorten common RAM access paths. These approaches are implementation-specific and may be combined.

Fastmem can arrange for a JIT-generated host load or store to access mapped guest RAM directly. Some designs reserve a guest-sized virtual address range, while others use different mapping layouts. A simplified access to mapped RAM might look like this:

```nasm
; Schematic only: base and guest-address mapping depend on the JIT design
mov eax, dword ptr [rbx + rdi]   ; possible fast path for mapped RAM
```

Special regions such as MMIO, unmapped addresses, and protected memory still require appropriate handling. Some implementations use faults, explicit checks, or patched slow paths; neither a single instruction nor a one-time fault path is universal. Fastmem can reduce some software address checks, but memory-access costs and the behavior of exceptional regions still depend on the host, workload, and emulator design.

---

## Chapter 5: Concurrency, Timing, and Cycle Accuracy — Accuracy and Performance Trade-offs

Dynamic recompilation and Fastmem can help with some throughput costs in 3D-era consoles, where workloads may include substantial CPU and vertex-processing work. Yet in the realm of 8-bit and 16-bit 2D consoles, a completely different architectural monster lurks: <strong>fine-grained multi-chip concurrency and cycle-accurate timing</strong>.

In a [2011 Ars Technica article](https://arstechnica.com/gaming/2011/08/accuracy-takes-power-one-mans-3ghz-quest-to-build-a-perfect-snes-emulator/), emulator developer Near (formerly byuu) reported that his accuracy-focused bsnes build needed roughly 2–3 GHz of host processing power, depending on the game. This was an observation about a particular emulator, workload, and period—not a universal minimum for cycle-accurate emulation.

Why can higher-fidelity emulation require more host work? A console contains multiple devices that operate concurrently, and an emulator must reproduce the interactions and timing that matter for the compatibility target.

### 5.1 Hardware Parallelism Across Clock Domains
The SNES contains several devices that interact through buses and timing events. Its NTSC main clock is nominally about $21.477272\,\text{MHz}$, while the SPC700/S-DSP audio subsystem uses a separate clock source. The Ricoh 5A22 CPU, DMA/HDMA controller, two PPUs, and optional cartridge chips such as SA-1 or Super FX each contribute behavior that a compatible emulator may need to model. A single CPU-frequency figure cannot describe all device timing; consult chip documentation and measurements such as the [SNESdev timing notes](https://snes.nesdev.org/wiki/Timing).

### 5.2 Scanline Batching and Raster Effects
A scanline renderer is a simplified batching strategy: it advances the CPU for an interval and renders a line using the state visible to the renderer. Many NTSC SNES scanlines have 1364 master clocks, but there are exceptions, and DMA and display mode affect timing. This example is an approximation rather than a complete timing model.

A documented example is the SNES game [*Air Strike Patrol*](https://archive.ares-emu.net/near.sh/articles/emulation/state-of-emulation-iii.html). Timed interrupts briefly change the brightness register across several scanlines to draw the aircraft's shadow. If an emulator samples the relevant register only at the end of a line, it can miss an intermediate change and fail to reproduce the effect. More detailed coordination can preserve such timing-sensitive behavior, though accuracy still depends on the model and its validation.

### 5.3 Fine-Grained Synchronization with Events and Coroutines (`libco`)
For games that depend on mid-scanline behavior, an emulator may need finer-grained coordination than scanline batching. An implementation can coordinate the CPU, PPU, DMA, and APU at selected synchronization points; the required granularity depends on the hardware model and compatibility target:

```mermaid
flowchart TD
    subgraph ScanlineBased ["(A) Scanline-Batched Approximation"]
        S1["Advance CPU over a scanline interval"] --> S2["Render the line using the state visible at that point"]
        S2 --> S3["Intermediate register changes may be missed"]
    end

    subgraph CycleAccurate ["(B) Cooperative Device Coordination (one possible design)"]
        C1["CPU model advances to a synchronization point"] -->|"yield to scheduler"| C2["PPU model processes pending work<br/>at the chosen timing granularity"]
        C2 -->|"yield when needed"| C3["Audio or cartridge device model<br/>catches up according to its clock"]
        C3 -->|"scheduler resumes CPU model"| C1
    end
```

Fine-grained synchronization in software requires careful scheduling. Advancing every device through a function call at each clock tick can add overhead and force device logic into resumable states. Running devices on separate host threads also requires coordination and does not guarantee that each lock causes an operating-system context switch; cost depends on the synchronization design and workload. Emulators therefore use event scheduling or cooperative coroutines to balance code structure, timing detail, and host overhead.

One approach used in bsnes and described by its developer Near is <strong>user-space cooperative threading (coroutines / fibers)</strong>, including the C library [`libco`](https://bsnes.org/articles/cooperative-threading). This is one design choice, not a requirement for all cycle-aware emulators:
- An emulator can place major device models in separate coroutine contexts so each can retain ordinary loops and local variables while yielding control.
- A scheduler can compare device clocks during bus accesses or other synchronization points and switch to a device that must catch up. The clock units and yield conditions depend on the implementation.
- `co_switch()` changes the active coroutine context. The registers saved and switching cost depend on the platform-specific implementation, ABI, and compiler.
- <strong>Catch-up synchronization</strong> can defer advancing a device until an interaction or scheduled event requires it. Devices with independent clocks, such as the SNES audio subsystem, also require the clock relationship and synchronization points to be modeled. Runtime and fidelity depend on the implementation and validation scope.

Let us summarize the architectural trade-offs across CPU, memory, and synchronization paradigms in the comprehensive comparison table below:

| Subsystem | Architectural Technique | Core Mechanism | Execution Speed (Host Load) | Fidelity & Compatibility | Representative Emulators |
| :--- | :--- | :--- | :--- | :--- | :--- |
| <strong>CPU Execution</strong> | <strong>Switch Interpreter</strong> | Single `switch(opcode)` loop fetching and executing one instruction at a time | Relative speed depends on implementation, compiler, host, and workload | Instruction and interrupt timing can be modeled at fine granularity; fidelity depends on implementation | 8/16-bit emulators, debuggers, reference implementations |
| <strong>CPU Execution</strong> | <strong>Direct Threaded / Tail-Call</strong> | Dispatches to the next opcode handler from each handler | Performance can improve or regress depending on compiler, host, and workload | Interpreter approach; fidelity depends on implementation | Selected interpreter implementations |
| <strong>CPU Execution</strong> | <strong>JIT / Dynarec (Dynamic Binary Translation)</strong> | Translates and optimizes guest blocks, then emits host machine code | Can reduce repeated decode work when translated code is reused; gains depend on workload | Adds validation needs for timing, self-modifying code, and interrupts | Dolphin, PCSX2, RPCS3, Citra, Ryujinx |
| <strong>OS / Coprocessor</strong> | <strong>HLE (High-Level Emulation)</strong> | Replaces selected BIOS/OS calls or DSP operations with host-side implementations | Can bypass guest work for selected operations; overall performance depends on implementation | Differences from low-level behavior can affect compatibility | UltraHLE, PPSSPP, Dolphin (HLE DSP), RPCS3 (Lv2 Kernel) |
| <strong>Memory (MMU)</strong> | <strong>Software Bus Dispatch / Soft-TLB</strong> | Maps each guest load/store to the corresponding region using software logic | Cost depends on implementation and access pattern | Can model bus behavior explicitly; accuracy depends on validation | Many software emulators |
| <strong>Memory (MMU)</strong> | <strong>Fastmem (Host Virtual Memory)</strong> | Uses host virtual memory to map guest RAM and handle special regions | Can shorten common access paths; implementations differ | Depends on MMIO, protection, fault, and invalidation handling | Dolphin, PCSX2, RPCS3, Citra, Ryujinx |
| <strong>Chip Sync</strong> | <strong>Scanline-Based Batching</strong> | Runs CPU and PPU work in batches such as one scanline at a time | Trades fine-grained synchronization for batching; speed varies | May miss register changes or timing events within a scanline | Some older emulators |
| <strong>Chip Sync</strong> | <strong>Fine-Grained Event / Cycle Synchronization</strong> | Advances device models at selected bus, clock, or event synchronization points | Performance cost varies by emulator and fidelity target | Can represent finer timing interactions; depends on the model and validation | bsnes / higan / Ares, Mesen and others |

---

## Chapter 6: Non-Standard Floating-Point Behavior, Run-Ahead Latency Reduction, FPGAs, and Digital Preservation

Beyond integer instructions, memory maps, and clock synchronization, emulation engineering also has to reproduce non-standard arithmetic and can offer configurable tools for reducing some sources of input delay.

### 6.1 Floating-Point Behavior That Differs from IEEE 754: The PlayStation 2
Many modern general-purpose CPUs provide <strong>IEEE 754</strong>-based behavior for basic floating-point operations. Details can still vary by instruction and execution mode; for example, some modes treat subnormal values as zero. In IEEE 754 single precision (`float`), an 8-bit exponent of `0xFF` ($255$) is reserved for positive/negative <strong>Infinity (`+Inf` / `-Inf`)</strong> and <strong>Not-a-Number (`NaN`)</strong>, while an exponent of `0x00` includes subnormal numbers.

The floating-point formats and instruction behavior of the PlayStation 2's <strong>Emotion Engine (EE)</strong> and vector units (<strong>VU0 and VU1</strong>) differ from IEEE 754. For example, bit patterns that IEEE 754 interprets as `Inf` or `NaN` can be treated as finite values in PS2 floating-point formats; exponent-zero inputs may also be handled differently. Exact behavior varies by unit and instruction, so avoid treating the EE and both VUs as one identical format. See the [PS2 technical reference](https://israpps.github.io/ps2tek/) and [PCSX2 implementation and settings](https://github.com/PCSX2/pcsx2/blob/master/pcsx2/Config.h).

An emulator must account for guest behavior when translating floating-point instructions to host operations. A direct host operation can produce a different result for the same input. PCSX2 includes EE/VU behavior and overflow settings as well as game-specific compatibility fixes; its implementation varies by instruction and execution path, so one host instruction sequence or software fallback should not be assumed for every operation.

### 6.2 Run-Ahead Latency Reduction: Reducing a Game's Internal Input Delay
Some games take one or more frames to reflect input on screen. Controller, operating system, emulator, video output, and display latency also contribute to total response time. The total latency of original hardware and emulation depends on the devices and settings, so a fixed frame-count comparison does not apply to every setup.

<strong>Run-Ahead</strong>, available in RetroArch and other emulation setups, uses saved states to simulate ahead and compensate for a configured number of frames of internal game delay. Its effect depends on the game's latency and the chosen settings, and the extra simulation increases host processing demand. It targets game-internal delay; it does not guarantee that total controller-to-display latency will always be lower than on original hardware ([Libretro's Run-Ahead guide](https://docs.libretro.com/guides/runahead/)).

Suppose a game has $k = 2$ frames of internal input latency. At the configured frame rate, a simplified Run-Ahead cycle works as follows:
1. Capture the player's latest physical controller input $I_{\text{new}}$.
2. Restore a previously saved emulator state $S_{T-k}$ from $k$ frames in the past.
3. Inject the new input $I_{\text{new}}$ into that past state, and <strong>fast-forward the emulator for $k$ frames in the background with video rendering and audio output disabled</strong>:
   $$S'_{T-k+1} = \delta(S_{T-k}, I_{\text{new}}), \quad \dots, \quad S'_T = \delta(S'_{T-1}, I_{\text{new}})$$
4. Render and output the audiovisual frame for state $S'_T$!

When configured for a game's internal delay, Run-Ahead can reduce the time between an input and the corresponding game state being displayed. It cannot remove delays in the controller, host, video path, or display, and it may be unsuitable for games whose state is not deterministic across replays.

### 6.3 FPGA Hardware Reconstruction (MiSTer) vs. Software Emulation
Alongside software emulators, <strong>Field-Programmable Gate Arrays (FPGAs)</strong>—championed by open-source projects like <strong>MiSTer FPGA</strong> and commercial devices like Analogue Pocket—have emerged as a powerful alternative for retro hardware reproduction.

An FPGA contains programmable logic blocks (such as lookup tables and flip-flops) connected by reconfigurable interconnects. A design written in a Hardware Description Language such as Verilog or VHDL can map multiple operations to concurrent logic. The design can run without software coroutine switches, but the clocking and behavior it reproduces depend on the core and its validation.

An FPGA core is not automatically behaviorally identical to the original hardware. FPGA designs and software emulators both implement models informed by hardware analysis; either can differ from the original if an undocumented behavior is misunderstood or left out. Chip imaging, hardware measurement, software models, and HDL implementations can inform one another, but projects use different methods and workflows.

### 6.4 Conclusion: Digital Preservation and the Modern Library of Alexandria
Engineers and researchers continue to document older processors, implement emulators, and investigate timing behavior for reasons that include compatibility, research, access, and <strong>digital preservation</strong>.

Electronic devices and storage media can degrade over time, creating risks for future access. Examples include component failures, scratches or chemical deterioration in optical media, and the reduced availability of compatible readers and replacement parts. Failure modes and timelines vary, so preservation work includes documentation, verified copies, periodic checks, and maintaining compatible equipment.

It is not possible to predict when all remaining examples of a particular console will stop working. Emulation can help make software usable on other systems, but long-term access also depends on trustworthy software dumps, documentation, rights information, and maintained tools.

Just as sheet music helps people study and perform older works, hardware specifications and emulator source code can help reconstruct and study older computer systems. Neither one alone captures every aspect of the original experience. A well-documented emulator can help preserve knowledge about a computer architecture and make software easier to study, though preservation also depends on reliable software dumps, documentation, and usable hardware or compatible systems.
