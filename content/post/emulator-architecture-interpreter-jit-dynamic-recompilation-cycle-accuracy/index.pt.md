---
title: "Por que consoles antigos podem ser recriados via software: Arquitetura de emuladores — Interpretadores, JIT Dynarec, Fastmem e precisão de ciclo"
description: "Uma visão geral da emulação de consoles, de interpretadores e recompilação JIT ao mapeamento de memória e à sincronização entre chips, abordando o equilíbrio entre precisão, compatibilidade e desempenho."
slug: "emulator-architecture-interpreter-jit-dynamic-recompilation-cycle-accuracy"
lastmod: "2026-12-13"
date: "2026-10-14T12:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Ciência da Computação"
tags:
  - "Emulation"
  - "Computer Architecture"
  - "JIT Compilation"
  - "Systems Programming"
  - "Computer Science"
math: true
draft: false
---

## 1. Do silício à matemática: a máquina de Turing universal e os modelos de estados finitos

Consoles como NES, SNES, PlayStation 2 e GameCube combinam processadores, memória e dispositivos especializados. Um emulador pode modelar parte do comportamento observável desses sistemas em outro computador e executar software criado para eles. Compatibilidade, temporização e fidelidade dependem da implementação e das configurações.

### 1.1 Máquina de Turing universal e computabilidade

Uma máquina de Turing universal consegue simular o cálculo de outra máquina a partir da descrição e dos dados de entrada dela. Alan Turing apresentou esse modelo no artigo de 1936 [“On Computable Numbers, with an Application to the Entscheidungsproblem”](https://cs.stanford.edu/people/trevisan/cs172-07/turing36.pdf). A relação pode ser representada de forma esquemática:

$$U(\langle M \rangle, x) = M(x)$$

Isso demonstra uma possibilidade teórica, não que um emulador específico represente corretamente todos os comportamentos relevantes do hardware ou cumpra prazos de tempo real. Essas questões exigem análise, medições e testes.

### 1.2 Circuitos digitais como máquinas de estados finitos

Em um modelo digital abstrato, registradores e lógica síncrona podem ser descritos por estados discretos, entradas e regras de transição e saída. Se $S_t$ representa o estado do sistema no instante $t$ e $I_t$ a entrada, podemos escrever:

$$S_{t+1} = \delta(S_t, I_t)$$
$$O_t = \lambda(S_t, I_t)$$

Esse modelo descreve o comportamento lógico. Ele não significa que o emulador reproduza temporização, sinais elétricos ou todos os efeitos físicos do hardware.

### 1.3 Emulação e prazos de tempo real

Para dar uma escala aproximada, o clock mestre nominal do SNES NTSC é de cerca de $21.477272\,\text{MHz}$. Uma estimativa simplificada com 262 linhas e 1364 clocks mestres por linha resulta em aproximadamente 60,1 quadros por segundo, ou 16,64 ms por quadro. O comprimento das linhas, o modo de vídeo, o DMA e os clocks independentes dos dispositivos alteram a temporização real; essa conta não vale exatamente para todos os quadros. O emulador precisa atualizar seu modelo a tempo para manter áudio e vídeo fluidos. Bufferização, escalonamento e desempenho do computador hospedeiro também influenciam.

---

## 2. Fundamentos da emulação de CPU: interpretadores Switch e código threaded

### 2.1 Interpretador clássico de busca, decodificação e execução

Um interpretador pode buscar uma instrução convidada, decodificar seu opcode e executar o handler correspondente dentro de um laço `while` com `switch`. O exemplo em C abaixo é reduzido: omite a maioria das instruções, exceções e detalhes de temporização do barramento.

```c
void cpu_run_timeslice(CPUState *cpu) {
    while (cpu->cycles_remaining > 0) {
        uint8_t opcode = bus_read8(cpu, cpu->pc++);
        switch (opcode) {
        case 0xA9: /* LDA #imm: carrega valor imediato */
            cpu->a = bus_read8(cpu, cpu->pc++);
            cpu->flag_z = (cpu->a == 0);
            cpu->flag_n = (cpu->a & 0x80) != 0;
            cpu->cycles_remaining -= 2;
            break;
        case 0x4C: /* JMP abs: salto absoluto */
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

Um interpretador Switch costuma ser simples de implementar e depurar. O compilador pode transformar um `switch` denso em uma tabela de saltos com uma ramificação indireta, mas o código gerado depende do compilador, das opções e dos casos. A penalidade de uma previsão incorreta varia conforme o processador hospedeiro e o programa convidado; não há um custo fixo por instrução.

### 2.2 Previsão de ramificações indiretas

Uma ramificação indireta pode escolher entre vários handlers. A qualidade da previsão depende do projeto do processador, do código gerado e da carga executada. Uma previsão incorreta desperdiça parte do trabalho especulativo, mas a frequência e o custo precisam ser medidos em cada caso.

### 2.3 Direct Threaded Code e interpretadores Tail Call

GCC e Clang oferecem extensões como “labels as values” (`&&label` e `goto *expr`). Com elas, um handler pode saltar diretamente para o próximo, em vez de voltar ao início do laço `switch`. O compilador pode manter esses pontos de despacho separados ou combiná-los. O exemplo a seguir é esquemático e não inclui a tabela completa de opcodes nem o tratamento de erros.

```c
/* Exemplo esquemático para GCC/Clang; handlers foram omitidos. */
void cpu_run_threaded(CPUState *cpu) {
    static const void *dispatch[256] = {
        [0xA9] = &&op_lda, [0x4C] = &&op_jmp
    };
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

Um interpretador threaded ainda busca e decodifica cada instrução convidada. Um JIT pode reutilizar blocos traduzidos, mas acrescenta custos de compilação, cache e invalidação. Um interpretador Tail Call também é uma opção; depende do compilador e das assinaturas das funções e não garante mais desempenho. Para medições sobre interpretadores e previsão de desvios, consulte [Ertl e Gregg](https://jilp.org/vol5/v5paper12.pdf).

---

## 3. Tradução binária dinâmica (DBT / JIT Dynarec)

Emuladores e sistemas de tradução usam tradução binária dinâmica para executar código convidado em um computador com outra arquitetura. Ela também é chamada de recompilação dinâmica, Dynarec ou compilação Just-in-Time (JIT). Algumas implementações combinam JIT e interpretação.

### 3.1 Fluxo de recompilação JIT

Quando o contador de programa convidado chega a um bloco ainda não traduzido, um JIT pode traduzi-lo e guardar o código hospedeiro gerado em um cache. O bloco pode ser reutilizado enquanto continuar válido. O diagrama mostra um fluxo comum, de forma simplificada.

```mermaid
flowchart TD
    A["Contador de programa convidado"] --> B{"Há bloco válido no cache JIT?"}
    B -- "Sim" --> C["Executar código hospedeiro traduzido"]
    B -- "Não" --> D["Decodificar instruções convidadas e formar bloco"]
    D --> E["Converter operações para representação intermediária"]
    E --> F["Otimizar respeitando a semântica convidada"]
    F --> G["Selecionar instruções hospedeiras e alocar registradores"]
    G --> H["Gerar e armazenar código traduzido"]
    H --> C
    C --> I["Atualizar ciclos, eventos e interrupções"]
```

### 3.2 Blocos básicos e representação intermediária SSA

Alguns JITs convertem as instruções convidadas para uma representação intermediária antes de gerar código hospedeiro. A forma Static Single Assignment (SSA) facilita a análise de dependências e certas otimizações. Efeitos implícitos do processador convidado, como flags e acessos à memória, precisam ser preservados quando forem observáveis.

### 3.3 Eliminação de flags que não serão usadas

Se uma instrução altera flags que são sobrescritas antes de serem lidas, o compilador pode omitir parte desse cálculo. O que pode ser removido depende da sequência de instruções e da implementação; não há uma porcentagem universal. Neste exemplo esquemático, as flags das duas primeiras operações não são usadas, e o desvio verifica apenas se o último resultado é zero.

```nasm
; Sequência esquemática de instruções convidadas
ADDS r0, r1, #4      ; flags são sobrescritas antes da leitura
ADDS r2, r3, r0      ; estas flags também são sobrescritas
SUBS r4, r2, #1      ; o desvio seguinte consulta somente Z
BNE  loop_target
```

```c
/* Pseudocódigo: antes e depois da análise de vivacidade */
r0 = add_with_flags(r1, 4, &flags);  /* flags não usadas neste exemplo */
r2 = add_with_flags(r3, r0, &flags);
r4 = sub_with_flags(r2, 1, &flags);
if (!flags.z) goto loop_target;

/* Forma simplificada possível; o código real depende do backend. */
r0 = r1 + 4;
r2 = r3 + r0;
r4 = r2 - 1;
if (r4 != 0) goto loop_target;
```

### 3.4 Alocação de registradores e encadeamento de blocos

Um backend JIT pode manter valores convidados usados com frequência em registradores hospedeiros durante um bloco traduzido. Quando os registradores não bastam ou um valor precisa sobreviver fora do bloco, ele pode ser enviado à memória. A estratégia depende das arquiteturas convidada e hospedeira e da implementação do JIT.

Alguns JITs encadeiam blocos traduzidos para alcançar um sucessor conhecido sem voltar ao dispatcher central em toda transição. Alvos de desvio dinâmicos ainda podem exigir uma busca. O encadeamento precisa considerar alterações no código, eventos e interrupções.

### 3.5 Código automodificável e coerência de cache

Se o software convidado altera instruções já traduzidas, o emulador precisa detectar a mudança e invalidar ou atualizar os blocos afetados. Pode observar escritas no código, tratar instruções convidadas de gerenciamento de cache, usar proteção de memória ou verificar o código traduzido. A estratégia depende das regras de cache convidadas, do sistema hospedeiro e do projeto do JIT.

---

## 4. Sistemas de memória e Fastmem

### 4.1 Mapas de memória e E/S mapeada em memória

O espaço de endereços de um console pode conter RAM, espelhos, ROM e registradores de E/S mapeada em memória (MMIO). Uma escrita em MMIO pode iniciar um DMA ou mudar o estado de um dispositivo, em vez de guardar um byte na RAM. O exemplo abaixo mostra uma estratégia de despacho simplificada; os endereços e regras de erro variam conforme o sistema.

```c
void bus_write32(System *sys, uint32_t addr, uint32_t value) {
    if (addr < RAM_END) {
        ram_write32(sys, addr, value);
    } else if (is_mmio(addr)) {
        mmio_dispatch_write(sys, addr, value);
    } else if (is_read_only_rom(addr)) {
        return; /* política ilustrativa para esta ROM */
    } else {
        cpu_raise_bus_error(sys->cpu, addr);
    }
}
```

As verificações de software podem acrescentar trabalho ao caminho da memória. O custo depende do mapa, do padrão de acesso, do hospedeiro e da implementação.

### 4.2 Fastmem

Alguns emuladores usam a memória virtual do computador hospedeiro para encurtar determinados acessos comuns à RAM. Fastmem não tem uma implementação única nem exige sempre reservar uma região contígua de 4 GB. Tamanho e organização das regiões, espelhos, proteção e tratamento de MMIO variam por projeto e plataforma.

Um acesso JIT a uma região de RAM mapeada poderia se parecer com o exemplo abaixo; ele não representa todas as implementações:

```nasm
; Base e mapeamento do endereço convidado dependem do JIT
mov eax, dword ptr [rbx + rdi]   ; caminho rápido esquemático para RAM
```

Fastmem pode reduzir algumas verificações de endereço feitas por software. Acesso à memória e casos especiais como MMIO, regiões não mapeadas e falhas de proteção ainda precisam ser tratados.

---

## 5. Concorrência, temporização e precisão de ciclo

Em um [artigo da Ars Technica de 2011](https://arstechnica.com/gaming/2011/08/accuracy-takes-power-one-mans-3ghz-quest-to-build-a-perfect-snes-emulator/), Near, desenvolvedor do bsnes, relatou que a versão do emulador voltada à precisão exigia cerca de 2–3 GHz de processamento hospedeiro, dependendo do jogo. É uma observação sobre uma época, implementação e carga de trabalho específicas, não um requisito mínimo geral.

### 5.1 Dispositivos e domínios de clock do SNES

O SNES tem vários dispositivos e domínios de clock. O clock mestre NTSC é nominalmente de cerca de $21.477272\,\text{MHz}$. A CPU Ricoh 5A22, o controlador DMA/HDMA e as duas PPUs participam das operações de barramento e vídeo. O subsistema de áudio SPC700/S-DSP usa uma fonte de clock independente, nominalmente de $24.576\,\text{MHz}$; alguns cartuchos incluem chips como SA-1 ou Super FX. Uma única frequência de CPU não descreve toda a temporização. Consulte as [notas de temporização do SNESdev](https://snes.nesdev.org/wiki/Timing).

### 5.2 Efeitos raster e renderização por scanline

Muitas linhas NTSC do SNES têm 1364 clocks mestres, mas há exceções. Um renderizador por scanline pode avançar a CPU durante uma linha e então desenhá-la de uma só vez. Se um registrador muda e retorna ao valor anterior antes da renderização, o efeito intermediário pode se perder.

Um exemplo documentado é [Air Strike Patrol](https://archive.ares-emu.net/near.sh/articles/emulation/state-of-emulation-iii.html). Interrupções temporizadas alteram brevemente o registrador de brilho por algumas linhas para desenhar a sombra da aeronave. Se o emulador só observa o registrador no fim da linha, pode deixar passar a mudança. O diagrama é esquemático e não indica clocks ou pixels exatos.

```mermaid
flowchart TD
    subgraph Coarse["Agrupamento por scanline: aproximação"]
        A["CPU avança enquanto o brilho muda por instantes"] --> B["PPU desenha no fim com o estado observado"]
        B --> C["O efeito intermediário pode ser perdido"]
    end
    subgraph Fine["Sincronização mais detalhada entre dispositivos"]
        D["CPU escreve em um registrador de vídeo"] --> E["Emulador sincroniza o trabalho pendente da PPU"]
        E --> F["Emulação continua com o novo valor"]
    end
```

### 5.3 Sincronização com eventos e corrotinas

Os modelos de CPU, PPU, DMA e áudio podem ser coordenados com um escalonador de eventos ou corrotinas cooperativas como [libco](https://bsnes.org/articles/cooperative-threading). O escalonador pode avançar um dispositivo quando ele precisa sincronizar com outro. Granularidade, custo de troca e fidelidade dependem da implementação. Dispositivos com clocks independentes, como o áudio do SNES, também exigem modelar as relações de clock e os pontos de sincronização.

| Área | Técnica | Ideia central | Observações |
| :--- | :--- | :--- | :--- |
| Execução de CPU | Interpretador Switch | Busca, decodifica e executa instruções em um laço | Estrutura simples; temporização depende do modelo |
| Execução de CPU | Threaded code / tail call | Despacha de um handler de opcode para outro | Efeito depende do compilador, hospedeiro e carga |
| Execução de CPU | JIT / Dynarec | Traduz blocos convidados e reutiliza código hospedeiro | Exige backend, cache, invalidação e gestão de eventos |
| CPU / sistema operacional | HLE | Substitui partes de BIOS, OS ou DSP por rotinas hospedeiras | Pode diferir do comportamento de baixo nível |
| Memória | Despacho de barramento por software | Encaminha acessos a RAM, ROM ou MMIO | Custo e precisão dependem do mapa e da implementação |
| Memória | Fastmem | Usa memória virtual hospedeira em alguns caminhos | MMIO, proteção e exceções exigem tratamento próprio |
| Sincronização | Agrupamento por scanline | Agrupa o avanço de CPU e PPU em intervalos | Pode perder mudanças dentro da linha |
| Sincronização | Eventos / granularidade fina | Avança dispositivos em clocks ou eventos escolhidos | Representa interações mais detalhadas; custo depende do modelo |

---

## 6. Ponto flutuante, Run-Ahead, FPGA e preservação digital

### 6.1 Comportamento de ponto flutuante do PlayStation 2

A Emotion Engine e as unidades vetoriais VU0/VU1 do PlayStation 2 não seguem IEEE 754 em todos os detalhes. Alguns padrões de bits que IEEE 754 usa para `Inf` e `NaN` podem ter outra interpretação nas unidades do PS2. Overflow, valores não normalizados e arredondamento variam conforme a unidade e a instrução. Consulte a [referência técnica do PS2](https://israpps.github.io/ps2tek/) e a [implementação e configurações do PCSX2](https://github.com/PCSX2/pcsx2/blob/master/pcsx2/Config.h).

Ao traduzir instruções de ponto flutuante convidadas para operações hospedeiras, o emulador precisa considerar a semântica convidada. A mesma entrada pode gerar outro resultado no hospedeiro. O PCSX2 tem opções de comportamento EE/VU e correções específicas por jogo; isso não significa que todas as operações usem o mesmo caminho.

### 6.2 Run-Ahead e latência interna do jogo

Alguns jogos levam um ou mais quadros para mostrar uma entrada depois de lê-la. Run-Ahead usa estados salvos e simulação futura configurável para compensar parte dessa latência interna. O efeito depende do jogo e das opções, e aumenta a carga no hospedeiro. Não há garantia de reduzir toda a latência entre controle e tela nem de superar sempre o console original. Consulte a [documentação do Run-Ahead do Libretro](https://docs.libretro.com/guides/runahead/).

Um exemplo simplificado com dois quadros de latência pode ser escrito assim:

$$S'_{T-1} = \delta(S_{T-2}, I_{\text{new}}), \quad S'_T = \delta(S'_{T-1}, I_{\text{new}})$$

Nesse esquema, as saídas intermediárias são descartadas. O tratamento real do estado e da saída varia por implementação.

### 6.3 FPGA e emulação por software

Uma FPGA tem blocos lógicos configuráveis e conexões reconfiguráveis; seus núcleos podem ser descritos em Verilog ou VHDL. Projetos como o MiSTer FPGA e dispositivos comerciais como o Analogue Pocket usam essa abordagem. A implementação em FPGA não corresponde automaticamente ao hardware original. Projetos de FPGA e emuladores de software dependem de modelos, medições e validação.

### 6.4 Preservação digital

Documentação de hardware, imagens verificadas de software, informações de direitos e leitores utilizáveis ajudam a preservar o patrimônio digital. Mídias e componentes eletrônicos podem falhar de maneiras diferentes. Um emulador permite executar certos programas em outros sistemas, mas o código-fonte sozinho não preserva todos os comportamentos do hardware.
