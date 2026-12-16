---
title: "為什麼老舊遊戲機能用軟體重現：模擬器架構——指令直譯、JIT動態重編譯、Fastmem與週期級精度"
description: "介紹遊戲機模擬的基本原理，涵蓋直譯器、JIT 重新編譯、記憶體映射與晶片同步，並討論精確度、相容性和效能之間的取捨。"
slug: "emulator-architecture-interpreter-jit-dynamic-recompilation-cycle-accuracy"
lastmod: "2026-12-12"
date: "2026-10-14T12:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "計算機科學"
tags:
  - "Emulation"
  - "Computer Architecture"
  - "JIT Compilation"
  - "Systems Programming"
  - "Computer Science"
math: true
draft: false
---
## 1. 從矽晶片到模型：圖靈機與數位狀態

NES、SNES、PlayStation 2 和 GameCube 結合了 CPU、記憶體及專用晶片。模擬器會在另一台電腦上重現系統可觀察到的部分行為，讓原本為該系統設計的軟體執行。相容性和時序精度取決於實作方式。

### 1.1 通用圖靈機與可計算性

通用圖靈機能根據另一台機器的描述及輸入，模擬其計算過程。艾倫·圖靈在 1936 年的論文[〈On Computable Numbers, with an Application to the Entscheidungsproblem〉](https://cs.stanford.edu/people/trevisan/cs172-07/turing36.pdf)探討了這個模型。可用下式示意：

$$U(\langle M \rangle, x) = M(x)$$

這是關於可計算性的理論結果，並不代表某個模擬器已準確重現硬體的所有相關行為，也不保證它總能符合即時期限。

### 1.2 數位電路的狀態模型

抽象的同步數位模型可以用狀態、輸入、轉移規則和輸出來描述。若 $S_t$ 表示步驟 $t$ 的狀態，$I_t$ 表示輸入，則可寫成：

$$S_{t+1} = \delta(S_t, I_t)$$
$$O_t = \lambda(S_t, I_t)$$

這種模型描述離散邏輯，並不涵蓋電壓、物理延遲或晶片時序的所有細節。

### 1.3 即時效能

以估算而言，NTSC SNES 的主時脈約為 $21.477272\,\text{MHz}$。簡化地以每幀 262 條掃描線、每條 1364 個主時脈週期計算，約為每秒 60.1 幀，亦即每幀約 16.64 毫秒。視訊模式、額外掃描線、DMA 和獨立時脈域都會影響實際排程。模擬器也須考量宿主系統的排程、音訊和緩衝。

---

## 2. CPU 模擬基礎：直譯器與 JIT 編譯

### 2.1 Switch 直譯器

簡單的直譯器會擷取客體指令、解碼 opcode，並在 `while` 迴圈中的 `switch` 執行對應處理函式。以下 C 程式僅供說明，省略了多數指令和匯流排同步細節。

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

直譯器的成本會隨編譯器、宿主平台、客體指令和記憶體存取方式而變化，因此不能假設有適用於所有模擬器的固定成本或分支懲罰。

### 2.2 Threaded code

若編譯器支援，direct threaded code 可使用標籤位址和間接 `goto` 來分派指令。這會改變分派方式，但仍受編譯器和架構限制，也不會消除解碼及同步成本。

### 2.3 JIT 與基本區塊

動態二進位翻譯（DBT/JIT）會在執行時將客體程式碼的基本區塊翻譯為宿主程式碼。許多系統會使用中介表示，但管線階段、快取策略和最佳化方式依實作而異。

```mermaid
flowchart TD
    G["客體指令"] --> D["解碼並建立基本區塊"]
    D --> I["中介表示（若有使用）"]
    I --> O["符合系統語意的最佳化"]
    O --> N["產生宿主程式碼並快取"]
    N --> X["執行；程式碼變更時使快取失效"]
```

算術旗標必須符合客體 CPU 的行為。如果某個旗標在讀取前便會被覆寫，在語意和分析均允許時，編譯器可以省略不必要的計算。實際收益取決於程式碼與 JIT 設計，不能假設有固定比例。

```nasm
; 概念示意：結果與客體旗標仍須保持一致
add eax, ecx
; 依後續需要計算或延後處理客體旗標
```

### 2.4 暫存器配置與區塊連結

JIT 可能將暫存值放在宿主暫存器，或連結已編譯的區塊。這些作法依後端與執行階段策略而異，不能假設所有模擬器都採用相同方式。

### 2.5 自我修改程式碼、快取與實作取捨

若客體程式寫入含有程式碼的記憶體頁，模擬器可能需要使相關 JIT 快取失效。具體機制取決於硬體與實作，還須遵循快取一致性的要求。


| 面向 | 直譯器 | Threaded 直譯器 | JIT/DBT |
|---|---|---|---|
| 分派 | 迴圈與 opcode 選擇 | 編譯器支援時使用標籤分派 | 執行翻譯後的宿主區塊 |
| 可攜性 | 可使用標準 C | 依賴編譯器擴充 | 需要相應的後端或執行階段 |
| 跨指令最佳化 | 通常有限 | 依實作而定 | 可在區塊或更大範圍進行 |
| 時序控制 | 可能較容易細緻控制 | 依設計而定 | 區塊邊界可能影響同步粒度 |

---

## 3. 記憶體匯流排、MMIO 與 Fastmem

### 3.1 記憶體配置與裝置

客體 CPU 可讀寫 RAM，也能存取映射至記憶體位址的裝置暫存器（MMIO）。匯流排會將存取導向正確的元件；位址不一定代表一般 RAM。以下為概念範例：

```c
uint8_t bus_read8(CPUState *cpu, uint32_t address) {
    if (is_ram(address)) return ram_read(address);
    if (is_mmio(address)) return device_read(address);
    return handle_unmapped_read(address);
}
```

鏡像位址、存取寬度、暫存器副作用和存取時序等細節會因主機而異。

### 3.2 Fastmem

Fastmem 是一系列利用宿主位址映射、減少部分軟體檢查的技術。實作可能映射一部分 RAM、使用查表或透過頁面保護和 fault 處理存取。並非所有模擬器都會保留 4 GB 虛擬空間，也不一定用相同方式處理 MMIO 頁面。

```nasm
; 概念示意：只有在映射與位址檢查完成後才安全
mov eax, dword ptr [rbx + rdi]
```

快速存取仍涉及位址轉譯與處理器快取。若存取觸發 fault，處理函式必須辨識指令與操作，再執行正確的裝置語意。這類設計也受平台和記憶體安全限制。

### 3.3 裝置語意

MMIO 讀寫可能會清除旗標、啟動 DMA 或改變裝置狀態，並非單純讀寫記憶體。正確的模擬需要依據系統文件和測試結果處理這些副作用。

### 3.4 Fastmem 的取捨

快速路徑可減少軟體位址檢查，但映射成本、例外處理與平台支援都可能影響收益。效能需在目標系統上測量，不能將示意程式視為完整實作。

---

## 4. 晶片同步與週期精度

### 4.1 SNES 的時脈域

SNES 包含主 CPU、PPU、音訊子系統、DMA 等元件，彼此的時脈關係不盡相同。模擬器可以在指令、事件、掃描線或更細的粒度安排工作，這是實作上的取捨。

### 4.2 光柵效果

遊戲可能在畫面繪製途中修改視訊暫存器。若模擬器以較大的區塊更新畫面，就可能需要特別建模掃描線中途發生的變更，才能重現相符輸出。時點和效果細節取決於暫存器與遊戲。

```mermaid
flowchart LR
    A["CPU 寫入視訊暫存器"] --> B["同步相關裝置"]
    B --> C["在模型對應時點套用變更"]
    C --> D["繪製其餘輸出"]
```

### 4.3 排程與 coroutine

有些模擬器使用事件、scheduler 或 coroutine 協調裝置。`libco` 是特定專案採用的 coroutine 函式庫之一；其他實作可能採用不同設計。`co_switch()` 的成本也不是所有平台共通的固定值。

Near 在[2011 年 Ars Technica 文章](https://arstechnica.com/gaming/2011/08/accuracy-takes-power-one-mans-3ghz-quest-to-build-a-perfect-snes-emulator/)中討論了 SNES 模擬的精度與效能取捨。當時報告的數值反映特定軟體和工作負載，不能視為通用需求。

---

## 5. 數值行為與 Run-Ahead

### 5.1 PlayStation 2 浮點數

若要提高相容性，須研究 PlayStation 2 Emotion Engine 與向量單元的數值行為。特殊情況及其模擬方式可能因單元和軟體版本而異；除非有規格與測試佐證，不應假設所有 IEEE 754 特殊值都以相同方式處理。

### 5.2 Run-Ahead

在遊戲、模擬器和設定允許時，Run-Ahead 會向前執行模擬並使用存檔狀態，藉此降低部分遊戲內延遲。這會增加 CPU 負載，也不一定能改善延遲；效果取決於遊戲緩衝和整個系統。

兩步預測可簡化表示為：

$$S'_{T-1} = \delta(S_{T-2}, I_{\text{new}}), \quad S'_T = \delta(S'_{T-1}, I_{\text{new}})$$

此式僅為示意。實際實作還須保存及還原狀態，並處理副作用。

---

## 6. FPGA 與數位保存

### 6.1 軟體模擬和 FPGA

軟體模擬器以宿主 CPU 執行程式碼來建模系統行為；FPGA 則可設定為實現平行數位邏輯。準確度取決於核心設計、硬體文件和測試。使用 FPGA 不會自動保證重現原硬體的每項行為。

### 6.2 保存技術知識

模擬器程式碼、測試、行為紀錄與硬體文件都有助於保存數位系統。這些資料仍需要維護，並與現有證據相互比對；單靠程式碼無法保證完整保存。

### 6.3 技術參考資料

- [艾倫·圖靈 1936 年論文](https://cs.stanford.edu/people/trevisan/cs172-07/turing36.pdf)
- [Dolphin Emulator](https://dolphin-emu.org/)
- [PCSX2 設定文件](https://pcsx2.net/docs/)
- [Near：SNES 模擬精度](https://arstechnica.com/gaming/2011/08/accuracy-takes-power-one-mans-3ghz-quest-to-build-a-perfect-snes-emulator/)
- [libco](https://github.com/ares-emulator/libco)
- [RetroArch：延遲與 Run-Ahead](https://docs.libretro.com/guides/runahead/)
