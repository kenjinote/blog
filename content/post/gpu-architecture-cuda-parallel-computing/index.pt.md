---
title: "Arquitetura Massivamente Paralela de GPUs e CUDA: SIMT, Warps e Tensor Cores"
description: "Como SMs, escalonamento de warps, Tensor Cores e memória compartilhada apoiam a computação paralela em GPUs."
slug: "gpu-architecture-cuda-parallel-computing"
date: "2026-10-03T05:00:00+09:00"
categories: ["architecture", "technology"]
tags: ["gpu", "cuda", "parallel-computing", "hardware"]
image: "eyecatch.jpg"
---

# Arquitetura Massivamente Paralela de GPUs e CUDA: SIMT, Warps e Tensor Cores

A tecnologia fundamental que sustenta a ciência computacional avançada, a inteligência artificial, o aprendizado profundo (deep learning) e os gráficos de computador de alta definição da atualidade é a GPU (Graphics Processing Unit). Neste artigo, vamos nos aprofundar na arquitetura da GPU e nos aspectos físicos e de hardware da CUDA (Compute Unified Device Architecture), que é a infraestrutura de computação paralela executada sobre ela. Mais do que a simples sintaxe de programação, faremos uma dissecação detalhada, do ponto de vista do multiprocessador de streaming (SM), modelo de execução SIMT, agendamento de warp, Tensor Core e hierarquia de memória, para entender o hardware sob a ótica de "por que foi projetado assim" e "como alcança um throughput computacional extremo".

## Capítulo 1: O Ponto de Bifurcação na Filosofia de Design da CPU e GPU

### 1.1 A Busca por Baixa Latência vs. A Busca por Alto Throughput
CPUs e GPUs costumam ser projetadas com equilíbrios diferentes entre latência e throughput. As CPUs tendem a oferecer bom desempenho por thread em tarefas de uso geral, enquanto as GPUs buscam alto throughput quando muitas operações podem ser executadas em paralelo. São tendências gerais; o projeto concreto varia conforme a arquitetura, o produto e a carga de trabalho.

Uma CPU pode usar predição de desvios, execução fora de ordem e caches para reduzir os efeitos das dependências e das esperas pela memória. O tamanho e a implementação desses recursos variam entre produtos, e eles não garantem, por si só, maior desempenho de uma única thread em toda tarefa.

Historicamente, cargas gráficas, incluindo aplicar operações de sombreamento a muitos elementos, ajudaram a impulsionar o desenvolvimento das GPUs. GPUs modernas também têm caches e lógica de controle. Seus projetos equilibram esses recursos com os de execução paralela conforme os objetivos de projeto; elas não são compostas apenas por unidades aritméticas simples.
### 1.2 Proporção de Distribuição de Cache, Circuitos de Controle e ALU na Área do Die
A forma como a área limitada (orçamento de transistores) do die de silício (chip semicondutor) é distribuída é o que define a diferença entre essas duas arquiteturas.

- **Distribuição da área do die da CPU**: A área dedicada a cache e lógica de controle varia entre CPUs. Não há base para generalizar que essas estruturas ocupem mais da metade de todo die de CPU.
- **Distribuição da área do die da GPU**: GPUs dedicam uma parcela importante às unidades de execução paralela dentro dos SMs, mas também incluem cache e lógica de controle. As proporções variam por produto e geração; portanto, não se pode afirmar em geral que a maior parte do die seja formada por CUDA cores. A NVIDIA descreve GPUs como compostas por SMs, cache L2 e DRAM de alta largura de banda ([GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/dl-performance-gpu-background/)).

GPUs não ocultam a latência da memória deixando de usar caches. Elas usam uma hierarquia de memória com caches e podem emitir instruções de outros warps prontos enquanto um warp aguarda. A latência ocultada depende dos warps residentes disponíveis e das dependências entre instruções; a ocupação, por si só, não determina o desempenho. Consulte o [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model).

## Capítulo 2: A Essência do Modelo de Execução SIMT

### 2.1 A Diferença entre SIMD e SIMT
Embora exista a taxonomia de Flynn para classificar o processamento paralelo, o modelo de execução da GPU costuma ser comparado ao SIMD (Single Instruction, Multiple Data). Instruções estendidas vetoriais das CPUs (como AVX) são puramente SIMD, onde uma instrução processa simultaneamente múltiplos dados (por exemplo, oito números de ponto flutuante de 32 bits armazenados num registrador de 256 bits). No SIMD, é muito difícil ter desvios diferentes (if-else) para cada elemento de dado. [guia de vetorização da Intel](https://www.intel.com/content/www/us/en/docs/opencl-sdk/developer-guide-processor-graphics/2019-4/vectorization-basics-for-intel-architecture.html)

Por outro lado, o modelo de execução do CUDA proposto pela NVIDIA é chamado de **SIMT (Single Instruction, Multiple Threads)**. No SIMT, múltiplas "threads" independentes formam grupos (os chamados "warps", discutidos mais adiante) e compartilham a mesma instrução para executar. No entanto, diferente do SIMD, cada thread no SIMT tem o seu próprio **estado de registrador e contador de endereço de instrução independentes (no modelo de programação)**. Isso permite que os programadores escrevam código como se cada thread estivesse operando independentemente. Esta é uma descrição do modelo de programação; os detalhes da execução física podem variar conforme a arquitetura da GPU. [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html)

### 2.2 O "Warp" em Unidades de 32 Threads
A GPU organiza a execução em warps de 32 threads. O escalonador escolhe um warp apto e emite uma instrução comum para suas lanes ativas. Cada lane opera sobre seus próprios dados; a largura física da execução e o grau de simultaneidade dependem da arquitetura.
**Reference:** [NVIDIA CUDA Programming Guide: SIMT execution model](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model).
### 2.3 A Penalidade Física da Divergência de Warp (Warp Divergence)

No modelo SIMT do CUDA, uma instrução comum é emitida para as lanes ativas de um warp. Quando as lanes de um warp seguem ramificações diferentes, as instruções de cada caminho necessário são executadas com ativas as lanes que o percorrem e inativas as demais. O compilador também pode transformar uma ramificação condicional em instruções predicadas; por isso, a sequência gerada depende do código e da arquitetura.

A divergência pode reduzir a utilização das lanes ou aumentar o número de instruções executadas. O impacto depende do comprimento dos caminhos, das threads participantes e das instruções geradas; 32 caminhos possíveis não tornam necessariamente o kernel inteiro 32 vezes mais lento. Meça o impacto com profiling antes de otimizar. Consulte o [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#branching-and-divergence).

## Capítulo 3: Dissecação do Hardware do Multiprocessador de Streaming (SM)

Uma GPU é composta por um vasto agrupamento de **multiprocessadores de streaming (SM: Streaming Multiprocessor)**. O SM é o verdadeiro motor de computação da GPU. Em arquiteturas mais recentes (ex: Hopper H100), mais de 100 SMs são instalados em um único die de GPU. O whitepaper de arquitetura H100 da NVIDIA informa 132 SMs para o H100 SXM5 e 114 SMs para o H100 PCIe. [NVIDIA H100 GPU Architecture Whitepaper](https://resources.nvidia.com/en-us-hopper-architecture)

### 3.1 A Estrutura do Pipeline Interno do SM
O número e a organização das subpartições do SM variam conforme a arquitetura da GPU. Os escalonadores de warp e as unidades de despacho encaminham instruções de warp às unidades de execução.

**Reference:** [NVIDIA Inside Pascal](https://developer.nvidia.com/blog/inside-pascal/).

- **Agendador de warp (Warp Scheduler)**: Seleciona um warp cuja próxima instrução está pronta e a emite. O contexto de execução do warp permanece no SM durante toda a sua vida, portanto a troca de warp não exige salvar o contexto na memória. Escolher outro warp elegível pode ajudar a ocultar a espera, mas isso depende dos warps elegíveis e das dependências entre instruções e não é garantido ([NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#hardware-multithreading)).
- **Unidade de Despacho (Dispatch Unit)**: Emite instruções para os warps agendados.
- **Núcleos CUDA (ALU INT32 / FP32 / FP64)**: Unidades que realizam os cálculos reais de números inteiros ou ponto flutuante.
- **Unidade de Carga/Armazenamento (LD/ST Unit)**: Lida com leitura e escrita da memória.
- **Unidade de Função Especial (SFU)**: Hardware dedicado a calcular em alta velocidade funções transcendentais, como sen, cos, exp e inversos.

Os detalhes do pipeline e a latência das instruções variam conforme a arquitetura da GPU e o tipo de instrução. A NVIDIA publica o throughput aritmético por Compute Capability. Emitir instruções de outros warps prontos pode ajudar a ocultar a latência, mas não garante que o pipeline esteja sempre cheio. Consulte o [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#throughput-of-native-arithmetic-instructions).

### 3.2 O Imensurável Arquivo de Registradores e a Pressão de Registradores
Cada SM possui um arquivo de registradores que armazena valores locais das threads. Sua capacidade varia conforme a arquitetura da GPU e é um recurso finito compartilhado pelas threads residentes no SM. O compilador determina o uso de registradores por thread, o que afeta quantos blocos e warps podem permanecer residentes ao mesmo tempo.

O contexto de execução de um warp, incluindo contadores de programa e registradores, permanece no SM durante toda a vida do warp. Assim, alternar entre warps não exige salvar e restaurar esse estado na memória. Um uso maior de registradores por thread pode reduzir a quantidade de warps residentes ao mesmo tempo. Se a demanda exceder a alocação disponível, o compilador pode transferir valores para a memória local; esse tráfego adicional pode afetar o desempenho.
Aqui, “local” descreve o escopo lógico por thread, não uma localização física dentro do SM: a memória local fica fisicamente na memória do dispositivo. O custo de acesso depende do padrão de acesso e do cache. Consulte o [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#local-memory).
### 3.3 Memória Compartilhada (Shared Memory) e Conflito de Bancos
A memória compartilhada é um armazenamento on-chip gerenciado pelo programador para trocar e reutilizar dados dentro de um bloco de threads (e, nas configurações compatíveis, dentro de um cluster). Nas GPUs compatíveis, L1 e memória compartilhada usam um recurso unificado de cache de dados; a capacidade alocável e a divisão dependem da arquitetura e das configurações do kernel.

A estrutura física da memória compartilhada é dividida em múltiplos módulos independentes (geralmente 32) chamados de **bancos de memória (Memory Banks)**. Endereços contíguos de 32 bits são intercalados (interleaved) em bancos diferentes.

Quando os acessos de um warp são mapeados para bancos diferentes, eles podem ser atendidos sem serialização por conflito de banco. Isso não significa que a instrução inteira termine em um ciclo; o comportamento depende da largura do acesso, do formato da solicitação e da geração da GPU.
Quando várias threads acessam endereços diferentes do mesmo banco, os acessos são serializados e ocorre um conflito de banco. O efeito depende da solicitação e do padrão de acesso; o grau do conflito não deve ser interpretado como um multiplicador fixo do tempo total de acesso. O padding pode reduzir conflitos em alguns padrões, como a transposição de matrizes, mas sua utilidade deve ser verificada com o padrão real e por meio de perfilamento.

[CUDA Programming Guide: Shared Memory Access Patterns](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#shared-memory-access-patterns)
## Capítulo 4: O Pipeline de Operação Multiplicar e Somar dos Tensor Cores

A NVIDIA introduziu os Tensor Cores com a arquitetura Volta para acelerar operações de multiplicação de matrizes compatíveis. Gerações posteriores de GPUs ampliaram os tipos de dados e as operações suportados. Tensor Cores são usados em muitas cargas de trabalho de IA e deep learning, mas nem toda carga de trabalho os utiliza. Consulte o [NVIDIA Turing Tuning Guide](https://docs.nvidia.com/cuda/turing-tuning-guide/).
[NVIDIA Volta Architecture Whitepaper](https://images.nvidia.com/content/volta-architecture/pdf/volta-architecture-whitepaper.pdf)
### 4.1 A Implementação em Hardware da Multiplicação e Soma de Matrizes (MMA)
A multiplicação de matrizes (GEMM) é um componente comum em cargas de trabalho de redes neurais, incluindo operações sobre matrizes de pesos e ativações. Uma operação de multiplicação e acumulação de matrizes pode ser escrita como $D = A \times B + C$, em que A e B têm dimensões compatíveis, C é a matriz acumuladora e D é o resultado.

Tensor Cores são hardware especializado para acelerar operações de multiplicação e acumulação de matrizes (MMA) com tipos de dados e fragmentos compatíveis. As formas e os tipos aceitos variam conforme a arquitetura e a API. As dimensões do tile não significam que uma operação 4×4 ou 16×16 termine em um ciclo. Consulte o [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/).
Tensor Cores executam operações MMA com hardware paralelo especializado, mas a quantidade de multiplicadores e a organização dos somadores variam por produto e geração. Os acumuladores MMA são representados como fragmentos em registradores; portanto, não é correto afirmar que resultados intermediários nunca são gravados em registradores. Consulte a [NVIDIA PTX ISA](https://docs.nvidia.com/cuda/parallel-thread-execution/).

### 4.2 O Segredo da Precisão Mista (Mixed-Precision)
Os formatos de entrada, as operações MMA e as combinações de acumuladores do Tensor Core dependem da geração da GPU e da instrução/API; não são iguais em todas as GPUs.
FP16 e BF16 são formatos comuns no treinamento. BF16 tem o mesmo expoente de 8 bits do FP32 e uma mantissa menor, oferecendo intervalo dinâmico mais amplo que FP16, mas não garante evitar o desaparecimento do gradiente.
FP8, INT8 e INT4 estão disponíveis em certas gerações e instruções. Menor precisão pode reduzir o volume de dados e elevar o throughput teórico, mas a precisão e a velocidade real dependem da quantização/escala, do modelo e do kernel. Por exemplo, Tensor Cores Hopper aceitam entradas FP8 com acumulação FP16 ou FP32 ([NVIDIA Hopper Architecture](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)).

## Capítulo 5: A Hierarquia de Memória do CUDA e Técnicas de Otimização

O alto throughput de cálculo também depende do fornecimento eficiente de dados. A largura de banda ou a latência da memória pode limitar algumas cargas, mas o alvo da otimização varia conforme o caso. Use profiling para identificar o gargalo ([NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#performance-metrics)).
Os formatos de entrada, as operações MMA e as combinações de acumuladores do Tensor Core dependem da geração da GPU e da instrução/API; não são iguais em todas as GPUs.
FP16 e BF16 são formatos comuns no treinamento. BF16 tem o mesmo expoente de 8 bits do FP32 e uma mantissa menor, oferecendo intervalo dinâmico mais amplo que FP16, mas não garante evitar o desaparecimento do gradiente.
FP8, INT8 e INT4 estão disponíveis em certas gerações e instruções. Menor precisão pode reduzir o volume de dados e elevar o throughput teórico, mas a precisão e a velocidade real dependem da quantização/escala, do modelo e do kernel. Por exemplo, Tensor Cores Hopper aceitam entradas FP8 com acumulação FP16 ou FP32 ([NVIDIA Hopper Architecture](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)).
### 5.1 O Acesso Aglutinado (Coalescing) à Memória Global
A memória global é a DRAM conectada à GPU, como HBM ou GDDR. Capacidade, largura de banda e latência variam conforme o produto e as condições de acesso; acessar essa memória pode custar mais do que acessar a memória on-chip.

Quando várias threads acessam endereços próximos, o acesso coalescido é uma otimização importante que pode reduzir transações de memória. Sua aplicabilidade e benefício dependem do padrão de acesso e do perfilamento.
A coalescência de acessos à memória global depende da geração da GPU e do padrão. O guia atual da NVIDIA mostra que, em Compute Capability 6.0 ou superior, um warp que lê 32 valores contíguos de 32 bits em um array alinhado usa quatro transações de 32 bytes. Desalinhamento ou threads inativas podem alterar a quantidade; uma transação única não é garantida. Consulte o [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#coalesced-access-to-global-memory).

Quando os acessos de um warp não podem ser agrupados, podem ser necessárias mais transações de memória e a largura de banda útil pode cair. O impacto depende do alinhamento, do padrão de acesso e da geração da GPU; não há uma redução fixa.

### 5.2 Exemplo de Código CUDA C++: Otimização da Transposição de Matriz e Memória Compartilhada

Este é um exemplo de kernel de transposição com memória compartilhada. Ele pressupõe `TILE_DIM=32`, `BLOCK_ROWS=8`, dimensões de bloco `(32,8)` e dimensões de grid `(ceil(width/TILE_DIM), ceil(height/TILE_DIM))`; o código de lançamento no host foi omitido. O exemplo organiza os acessos dentro de um tile, mas não garante ganho de desempenho. Meça para os tamanhos de matriz e a GPU de destino.

```cpp
// Kernel de transposição de matriz otimizado usando memória compartilhada
// Configurado com TILE_DIM = 32, BLOCK_ROWS = 8
constexpr int TILE_DIM = 32;
constexpr int BLOCK_ROWS = 8;
__global__ void transposeSharedOptimized(float *odata, const float *idata, int width, int height) {
    // Neste padrão de transposição de float de 32 bits, a linha ganha um elemento para evitar conflitos de banco durante leituras por coluna
    __shared__ float tile[TILE_DIM][TILE_DIM + 1];

    // Índices globais da matriz de entrada (para leitura)
    int xIndex = blockIdx.x * TILE_DIM + threadIdx.x;
    int yIndex = blockIdx.y * TILE_DIM + threadIdx.y;

    // Índices globais da matriz de saída (para escrita)
    // Troca as coordenadas do bloco para calcular os índices de saída no tile transposto.
    int xIndex_out = blockIdx.y * TILE_DIM + threadIdx.x;
    int yIndex_out = blockIdx.x * TILE_DIM + threadIdx.y;

    // 1. Leitura da memória global para a memória compartilhada (acesso coalescido)
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex < width && (yIndex + j) < height) {
            // As threads fazem leituras de endereços consecutivos
            tile[threadIdx.y + j][threadIdx.x] = idata[(yIndex + j) * width + xIndex];
        }
    }

    // Sincroniza a conclusão da leitura de todas as threads no bloco
    __syncthreads();

    // 2. Escrita da memória compartilhada na memória global (acesso coalescido)
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex_out < height && (yIndex_out + j) < width) {
            // Lê da memória compartilhada já a partir de posições transpostas.
            // Isso vale para esta forma de bloco e padrão de acesso; não garante ausência de conflitos em outros padrões.
            odata[(yIndex_out + j) * height + xIndex_out] = tile[threadIdx.x][threadIdx.y + j];
        }
    }
}
```

O código tem três pontos cruciais:
**Leituras de entrada**: Em cada linha do tile, lanes adjacentes de `threadIdx.x` leem valores float adjacentes. Tiles de borda podem ter lanes inativas; a quantidade de transações também depende do alinhamento e do layout.
**Gravações de saída**: A troca das coordenadas do bloco deixa posições de saída adjacentes ao longo de `threadIdx.x`. Nas bordas pode haver lanes inativas, e a quantidade real de transações depende, entre outros fatores, do alinhamento.
**Padding na memória compartilhada**: O stride de linha `TILE_DIM+1` evita conflitos de banco neste padrão de transposição de float de 32 bits. Isso se aplica a essa forma de tile e ao mapeamento de bancos, sem garantir acesso livre de conflitos para qualquer padrão.

[NVIDIA CUDA C++ Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/)
### 5.3 Hierarquia de Caches e Memórias Especiais
- **Políticas de cache L1/L2**: Os operadores de cache do PTX são indicações cujo efeito depende da instrução. `.cg` ignora o L1 e armazena em cache no nível global (L2 e abaixo), enquanto `.cs` indica tratamento de streaming ou prioridade de expulsão. Eles não estabelecem uma regra geral de que dados usados uma única vez ignoram o L2. Consulte os [operadores de cache da PTX ISA da NVIDIA](https://docs.nvidia.com/cuda/parallel-thread-execution/#cache-operators).
- **Memória de textura/superfície e memória constante**: Leituras de textura e superfície usam o cache de textura, otimizado para localidade espacial 2D. Um acerto no cache reduz a demanda de largura de banda da DRAM, mas não necessariamente a latência de leitura. A memória constante pode atender um warp com eficiência quando suas threads leem o mesmo endereço; solicitações a endereços diferentes são divididas e podem reduzir a vazão. Consulte o [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/).

## Capítulo 6: O Futuro da GPU na Era do Aprendizado Profundo

Hoje a fronteira da ciência de computação não se trata apenas do desempenho de uma única GPU, mas sim o dimensionamento geral (scaling) do sistema todo.

### 6.1 Interconexões Ultra-rápidas por Meio de NVLink e NVSwitch
Os pesos, as ativações e o cache KV de um LLM grande podem exceder a memória de uma única GPU, dependendo do modelo, da precisão, do tamanho do lote e do comprimento do contexto. O paralelismo de modelos, como o paralelismo tensorial ou de pipeline, é uma forma de distribuir o trabalho entre várias GPUs. O volume de comunicação e a largura de banda necessária variam conforme a estratégia e a carga de trabalho; nem toda configuração exige tráfego entre GPUs na ordem de terabytes por segundo.
Os sistemas NVIDIA usam NVLink e NVSwitch para comunicação entre GPUs. Sistemas HGX com oito GPUs permitem comunicação não bloqueante; o NVLink Switch System da geração H100 foi descrito para clusters de até 256 GPUs H100. Trata-se de uma rede de interconexão, não de uma única GPU. [NVIDIA HGX NVLink/NVSwitch](https://developer.nvidia.com/blog/nvidia-nvlink-and-nvidia-nvswitch-supercharge-large-language-model-inference/); [H100-generation NVLink Switch System](https://developer.nvidia.com/blog/?p=53977).
### 6.2 O Transformer Engine e o Ecossistema do FP8
O Transformer Engine oferece receitas de escalonamento para quantização e cálculo em FP8 e dá suporte a cargas de trabalho FP8 que usam os Tensor Cores do Hopper. As receitas incluem métodos baseados nos valores atuais do tensor e escalonamento atrasado com base no histórico dos valores absolutos máximos (amax). Os formatos compatíveis e os efeitos sobre a precisão e a velocidade dependem da receita, do modelo e do hardware; portanto, a precisão não é garantida e os resultados devem ser avaliados na carga de trabalho real.

### 6.3 Leis de Dimensionamento e Visão do Futuro dos Clusters de GPU
As leis de escalonamento propostas pela OpenAI descrevem relações empíricas entre a perda de modelos de linguagem, o tamanho do modelo, a quantidade de dados e o custo computacional do treinamento. Elas não garantem que aumentar apenas os parâmetros ou a computação melhore as capacidades sem limite. Clusters conectam muitas GPUs independentes e as coordenam por software distribuído; o cluster não se torna literalmente uma única GPU. [OpenAI empirical scaling-law study](https://openai.com/index/scaling-laws-for-neural-language-models/).
As interconexões ópticas e a óptica co-empacotada continuam em desenvolvimento; sua adoção e seu cronograma dependem do produto e do projeto do sistema. HBM é DRAM conectada à GPU, enquanto os caches on-chip ocupam outro nível da hierarquia de memória. O projeto varia conforme a geração do produto e a carga de trabalho. [NVIDIA GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/pdf/GPU-Performance-Background-User-Guide.pdf); [óptica co-empacotada da NVIDIA](https://developer.nvidia.com/blog/how-industry-collaboration-fosters-nvidia-co-packaged-optics/).
## Discussão adicional: análise matemática do agendamento e da ocupação em GPUs

A tecnologia fundamental que sustenta a ciência computacional avançada, a inteligência artificial, o aprendizado profundo (deep learning) e os gráficos de computador de alta definição da atualidade é o processador de computação gráfica (Graphics Processing Unit). Neste artigo, vamos nos aprofundar na arquitetura do processador de computação gráfica e nos aspectos físicos e de hardware da CUDA (Compute Unified Device Architecture), que é a infraestrutura de computação paralela executada sobre ele. Mais do que a simples sintaxe de programação, faremos uma dissecação detalhada, do ponto de vista do multiprocessador de streaming (SM), modelo de execução SIMT, agendamento de warp, Tensor Core e hierarquia de memória, para entender o hardware sob a ótica de "por que foi projetado assim" e "como alcança um throughput computacional extremo".

$$
\mathrm{Occupancy} = \frac{\text{active warps per SM}}{\text{maximum supported active warps per SM}}
$$
A quantidade de warps residentes é limitada por recursos como registradores e memória compartilhada, além dos limites da arquitetura. Maior ocupação não garante melhor desempenho; o benefício para ocultar latência depende da carga de trabalho. Avalie com medições e o [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#occupancy).

## Apêndice Complementar ao Capítulo 1: O Ponto de Bifurcação na Filosofia de Design de Processadores de Computação de Propósito Geral e Processadores de Computação Gráfica

### 1.1 A Busca por Baixa Latência vs. A Busca por Alto Throughput
CPUs e GPUs costumam ser projetadas com equilíbrios diferentes entre latência e throughput. As CPUs tendem a oferecer bom desempenho por thread em tarefas de uso geral, enquanto as GPUs buscam alto throughput quando muitas operações podem ser executadas em paralelo. São tendências gerais; o projeto concreto varia conforme a arquitetura, o produto e a carga de trabalho.

Uma CPU pode usar predição de desvios, execução fora de ordem e caches para reduzir os efeitos das dependências e das esperas pela memória. O tamanho e a implementação desses recursos variam entre produtos, e eles não garantem, por si só, maior desempenho de uma única thread em toda tarefa.

Historicamente, cargas gráficas, incluindo aplicar operações de sombreamento a muitos elementos, ajudaram a impulsionar o desenvolvimento das GPUs. GPUs modernas também têm caches e lógica de controle. Seus projetos equilibram esses recursos com os de execução paralela conforme os objetivos de projeto; elas não são compostas apenas por unidades aritméticas simples.
### 1.2 Proporção de Distribuição de Cache, Circuitos de Controle e ALU na Área do Die
A forma como a área limitada (orçamento de transistores) do die de silício (chip semicondutor) é distribuída é o que define a diferença entre essas duas arquiteturas.

- **Distribuição da área do die da CPU**: A área dedicada a cache e lógica de controle varia entre CPUs. Não há base para generalizar que essas estruturas ocupem mais da metade de todo die de CPU.
- **Distribuição da área do die da GPU**: GPUs dedicam uma parcela importante às unidades de execução paralela dentro dos SMs, mas também incluem cache e lógica de controle. As proporções variam por produto e geração; portanto, não se pode afirmar em geral que a maior parte do die seja formada por CUDA cores. A NVIDIA descreve GPUs como compostas por SMs, cache L2 e DRAM de alta largura de banda ([GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/dl-performance-gpu-background/)).

GPUs não ocultam a latência da memória deixando de usar caches. Elas usam uma hierarquia de memória com caches e podem emitir instruções de outros warps prontos enquanto um warp aguarda. A latência ocultada depende dos warps residentes disponíveis e das dependências entre instruções; a ocupação, por si só, não determina o desempenho. Consulte o [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model).

## Apêndice Complementar ao Capítulo 2: A Essência do Modelo de Execução SIMT

### 2.1 A Diferença entre SIMD e SIMT
Embora exista a taxonomia de Flynn para classificar o processamento paralelo, o modelo de execução da GPU costuma ser comparado ao SIMD (Single Instruction, Multiple Data). Instruções estendidas vetoriais das CPUs (como AVX) são puramente SIMD, onde uma instrução processa simultaneamente múltiplos dados (por exemplo, oito números de ponto flutuante de 32 bits armazenados num registrador de 256 bits). No SIMD, é muito difícil ter desvios diferentes (if-else) para cada elemento de dado. [guia de vetorização da Intel](https://www.intel.com/content/www/us/en/docs/opencl-sdk/developer-guide-processor-graphics/2019-4/vectorization-basics-for-intel-architecture.html)

Por outro lado, o modelo de execução do CUDA proposto pela NVIDIA é chamado de **SIMT (Single Instruction, Multiple Threads)**. No SIMT, múltiplas "threads" independentes formam grupos (os chamados "warps", discutidos mais adiante) e compartilham a mesma instrução para executar. No entanto, diferente do SIMD, cada thread no SIMT tem o seu próprio **estado de registrador e contador de endereço de instrução independentes (no modelo de programação)**. Isso permite que os programadores escrevam código como se cada thread estivesse operando independentemente. Esta é uma descrição do modelo de programação; os detalhes da execução física podem variar conforme a arquitetura da GPU. [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html)

### 2.2 O "Warp" em Unidades de 32 Threads
A GPU organiza a execução em warps de 32 threads. O escalonador escolhe um warp apto e emite uma instrução comum para suas lanes ativas. Cada lane opera sobre seus próprios dados; a largura física da execução e o grau de simultaneidade dependem da arquitetura.
**Reference:** [NVIDIA CUDA Programming Guide: SIMT execution model](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model).
### 2.3 A Penalidade Física da Divergência de Warp (Warp Divergence)

No modelo SIMT do CUDA, uma instrução comum é emitida para as lanes ativas de um warp. Quando as lanes de um warp seguem ramificações diferentes, as instruções de cada caminho necessário são executadas com ativas as lanes que o percorrem e inativas as demais. O compilador também pode transformar uma ramificação condicional em instruções predicadas; por isso, a sequência gerada depende do código e da arquitetura.

A divergência pode reduzir a utilização das lanes ou aumentar o número de instruções executadas. O impacto depende do comprimento dos caminhos, das threads participantes e das instruções geradas; 32 caminhos possíveis não tornam necessariamente o kernel inteiro 32 vezes mais lento. Meça o impacto com profiling antes de otimizar. Consulte o [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#branching-and-divergence).

## Apêndice Complementar ao Capítulo 3: Dissecação do Hardware do Multiprocessador de Streaming (SM)

Um processador de computação gráfica é composto por um vasto agrupamento de **multiprocessadores de streaming (SM: Streaming Multiprocessor)**. O SM é o verdadeiro motor de computação do processador de computação gráfica. Em arquiteturas mais recentes (ex: Hopper H100), mais de 100 SMs são instalados em um único die de processador de computação gráfica. O whitepaper de arquitetura H100 da NVIDIA informa 132 SMs para o H100 SXM5 e 114 SMs para o H100 PCIe. [NVIDIA H100 GPU Architecture Whitepaper](https://resources.nvidia.com/en-us-hopper-architecture)

### 3.1 A Estrutura do Pipeline Interno do SM
O número e a organização das subpartições do SM variam conforme a arquitetura da GPU. Os escalonadores de warp e as unidades de despacho encaminham instruções de warp às unidades de execução.

**Reference:** [NVIDIA Inside Pascal](https://developer.nvidia.com/blog/inside-pascal/).

- **Agendador de warp (Warp Scheduler)**: Seleciona um warp cuja próxima instrução está pronta e a emite. O contexto de execução do warp permanece no SM durante toda a sua vida, portanto a troca de warp não exige salvar o contexto na memória. Escolher outro warp elegível pode ajudar a ocultar a espera, mas isso depende dos warps elegíveis e das dependências entre instruções e não é garantido ([NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#hardware-multithreading)).
- **Unidade de Despacho (Dispatch Unit)**: Emite instruções para os warps agendados.
- **Núcleos CUDA (ALU INT32 / FP32 / FP64)**: Unidades que realizam os cálculos reais de números inteiros ou ponto flutuante.
- **Unidade de Carga/Armazenamento (LD/ST Unit)**: Lida com leitura e escrita da memória.
- **Unidade de Função Especial (SFU)**: Hardware dedicado a calcular em alta velocidade funções transcendentais, como sen, cos, exp e inversos.

Os detalhes do pipeline e a latência das instruções variam conforme a arquitetura da GPU e o tipo de instrução. A NVIDIA publica o throughput aritmético por Compute Capability. Emitir instruções de outros warps prontos pode ajudar a ocultar a latência, mas não garante que o pipeline esteja sempre cheio. Consulte o [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#throughput-of-native-arithmetic-instructions).

### 3.2 O Imensurável Arquivo de Registradores e a Pressão de Registradores
Cada SM possui um arquivo de registradores que armazena valores locais das threads. Sua capacidade varia conforme a arquitetura da GPU e é um recurso finito compartilhado pelas threads residentes no SM. O compilador determina o uso de registradores por thread, o que afeta quantos blocos e warps podem permanecer residentes ao mesmo tempo.

O contexto de execução de um warp, incluindo contadores de programa e registradores, permanece no SM durante toda a vida do warp. Assim, alternar entre warps não exige salvar e restaurar esse estado na memória. Um uso maior de registradores por thread pode reduzir a quantidade de warps residentes ao mesmo tempo. Se a demanda exceder a alocação disponível, o compilador pode transferir valores para a memória local; esse tráfego adicional pode afetar o desempenho.
Aqui, “local” descreve o escopo lógico por thread, não uma localização física dentro do SM: a memória local fica fisicamente na memória do dispositivo. O custo de acesso depende do padrão de acesso e do cache. Consulte o [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#local-memory).
### 3.3 Memória Compartilhada (Shared Memory) e Conflito de Bancos
A memória compartilhada é um armazenamento on-chip gerenciado pelo programador para trocar e reutilizar dados dentro de um bloco de threads (e, nas configurações compatíveis, dentro de um cluster). Nas GPUs compatíveis, L1 e memória compartilhada usam um recurso unificado de cache de dados; a capacidade alocável e a divisão dependem da arquitetura e das configurações do kernel.

A estrutura física da memória compartilhada é dividida em múltiplos módulos independentes (geralmente 32) chamados de **bancos de memória (Memory Banks)**. Endereços contíguos de 32 bits são intercalados (interleaved) em bancos diferentes.

Quando os acessos de um warp são mapeados para bancos diferentes, eles podem ser atendidos sem serialização por conflito de banco. Isso não significa que a instrução inteira termine em um ciclo; o comportamento depende da largura do acesso, do formato da solicitação e da geração da GPU.
Quando várias threads acessam endereços diferentes do mesmo banco, os acessos são serializados e ocorre um conflito de banco. O efeito depende da solicitação e do padrão de acesso; o grau do conflito não deve ser interpretado como um multiplicador fixo do tempo total de acesso. O padding pode reduzir conflitos em alguns padrões, como a transposição de matrizes, mas sua utilidade deve ser verificada com o padrão real e por meio de perfilamento.

[CUDA Programming Guide: Shared Memory Access Patterns](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#shared-memory-access-patterns)
## Apêndice Complementar ao Capítulo 4: O Pipeline de Operação Multiplicar e Somar dos Tensor Cores

A NVIDIA introduziu os Tensor Cores com a arquitetura Volta para acelerar operações de multiplicação de matrizes compatíveis. Gerações posteriores de GPUs ampliaram os tipos de dados e as operações suportados. Tensor Cores são usados em muitas cargas de trabalho de IA e deep learning, mas nem toda carga de trabalho os utiliza. Consulte o [NVIDIA Turing Tuning Guide](https://docs.nvidia.com/cuda/turing-tuning-guide/).
[NVIDIA Volta Architecture Whitepaper](https://images.nvidia.com/content/volta-architecture/pdf/volta-architecture-whitepaper.pdf)

nem toda carga de trabalho os utiliza. Consulte o [NVIDIA Turing Tuning Guide](https://docs.nvidia.com/cuda/turing-tuning-guide/).
### 4.1 A Implementação em Hardware da Multiplicação e Soma de Matrizes (MMA)
A multiplicação de matrizes (GEMM) é um componente comum em cargas de trabalho de redes neurais, incluindo operações sobre matrizes de pesos e ativações. Uma operação de multiplicação e acumulação de matrizes pode ser escrita como $D = A \times B + C$, em que A e B têm dimensões compatíveis, C é a matriz acumuladora e D é o resultado.

Tensor Cores são hardware especializado para acelerar operações de multiplicação e acumulação de matrizes (MMA) com tipos de dados e fragmentos compatíveis. As formas e os tipos aceitos variam conforme a arquitetura e a API. As dimensões do tile não significam que uma operação 4×4 ou 16×16 termine em um ciclo. Consulte o [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/).
Tensor Cores executam operações MMA com hardware paralelo especializado, mas a quantidade de multiplicadores e a organização dos somadores variam por produto e geração. Os acumuladores MMA são representados como fragmentos em registradores; portanto, não é correto afirmar que resultados intermediários nunca são gravados em registradores. Consulte a [NVIDIA PTX ISA](https://docs.nvidia.com/cuda/parallel-thread-execution/).

### 4.2 O Segredo da Precisão Mista (Mixed-Precision)
Os formatos de entrada, as operações MMA e as combinações de acumuladores do Tensor Core dependem da geração da GPU e da instrução/API; não são iguais em todas as GPUs.
FP16 e BF16 são formatos comuns no treinamento. BF16 tem o mesmo expoente de 8 bits do FP32 e uma mantissa menor, oferecendo intervalo dinâmico mais amplo que FP16, mas não garante evitar o desaparecimento do gradiente.
FP8, INT8 e INT4 estão disponíveis em certas gerações e instruções. Menor precisão pode reduzir o volume de dados e elevar o throughput teórico, mas a precisão e a velocidade real dependem da quantização/escala, do modelo e do kernel. Por exemplo, Tensor Cores Hopper aceitam entradas FP8 com acumulação FP16 ou FP32 ([NVIDIA Hopper Architecture](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)).

## Apêndice Complementar ao Capítulo 5: A Hierarquia de Memória do CUDA e Técnicas de Otimização

O alto throughput de cálculo também depende do fornecimento eficiente de dados. A largura de banda ou a latência da memória pode limitar algumas cargas, mas o alvo da otimização varia conforme o caso. Use profiling para identificar o gargalo ([NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#performance-metrics)).

### 5.1 O Acesso Aglutinado (Coalescing) à Memória Global
A memória global é a DRAM conectada à GPU, como HBM ou GDDR. Capacidade, largura de banda e latência variam conforme o produto e as condições de acesso; acessar essa memória pode custar mais do que acessar a memória on-chip.

Quando várias threads acessam endereços próximos, o acesso coalescido é uma otimização importante que pode reduzir transações de memória. Sua aplicabilidade e benefício dependem do padrão de acesso e do perfilamento.
A coalescência de acessos à memória global depende da geração da GPU e do padrão. O guia atual da NVIDIA mostra que, em Compute Capability 6.0 ou superior, um warp que lê 32 valores contíguos de 32 bits em um array alinhado usa quatro transações de 32 bytes. Desalinhamento ou threads inativas podem alterar a quantidade; uma transação única não é garantida. Consulte o [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#coalesced-access-to-global-memory).

Quando os acessos de um warp não podem ser agrupados, podem ser necessárias mais transações de memória e a largura de banda útil pode cair. O impacto depende do alinhamento, do padrão de acesso e da geração da GPU; não há uma redução fixa.

### 5.2 Exemplo de Código CUDA C++: Otimização da Transposição de Matriz e Memória Compartilhada

Este é um exemplo de kernel de transposição com memória compartilhada. Ele pressupõe `TILE_DIM=32`, `BLOCK_ROWS=8`, dimensões de bloco `(32,8)` e dimensões de grid `(ceil(width/TILE_DIM), ceil(height/TILE_DIM))`; o código de lançamento no host foi omitido. O exemplo organiza os acessos dentro de um tile, mas não garante ganho de desempenho. Meça para os tamanhos de matriz e a GPU de destino.

```cpp
// Kernel de transposição de matriz otimizado usando memória compartilhada
// Configurado com TILE_DIM = 32, BLOCK_ROWS = 8
constexpr int TILE_DIM = 32;
constexpr int BLOCK_ROWS = 8;
__global__ void transposeSharedOptimized(float *odata, const float *idata, int width, int height) {
    // Neste padrão de transposição de float de 32 bits, a linha ganha um elemento para evitar conflitos de banco durante leituras por coluna
    __shared__ float tile[TILE_DIM][TILE_DIM + 1];

    // Índices globais da matriz de entrada (para leitura)
    int xIndex = blockIdx.x * TILE_DIM + threadIdx.x;
    int yIndex = blockIdx.y * TILE_DIM + threadIdx.y;

    // Índices globais da matriz de saída (para escrita)
    // Troca as coordenadas do bloco para calcular os índices de saída no tile transposto.
    int xIndex_out = blockIdx.y * TILE_DIM + threadIdx.x;
    int yIndex_out = blockIdx.x * TILE_DIM + threadIdx.y;

    // 1. Leitura da memória global para a memória compartilhada (acesso coalescido)
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex < width && (yIndex + j) < height) {
            // As threads fazem leituras de endereços consecutivos
            tile[threadIdx.y + j][threadIdx.x] = idata[(yIndex + j) * width + xIndex];
        }
    }

    // Sincroniza a conclusão da leitura de todas as threads no bloco
    __syncthreads();

    // 2. Escrita da memória compartilhada na memória global (acesso coalescido)
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex_out < height && (yIndex_out + j) < width) {
            // Lê da memória compartilhada já a partir de posições transpostas.
            // Isso vale para esta forma de bloco e padrão de acesso; não garante ausência de conflitos em outros padrões.
            odata[(yIndex_out + j) * height + xIndex_out] = tile[threadIdx.x][threadIdx.y + j];
        }
    }
}
```

O código tem três pontos cruciais:
**Leituras de entrada**: Em cada linha do tile, lanes adjacentes de `threadIdx.x` leem valores float adjacentes. Tiles de borda podem ter lanes inativas; a quantidade de transações também depende do alinhamento e do layout.
**Gravações de saída**: A troca das coordenadas do bloco deixa posições de saída adjacentes ao longo de `threadIdx.x`. Nas bordas pode haver lanes inativas, e a quantidade real de transações depende, entre outros fatores, do alinhamento.
**Padding na memória compartilhada**: O stride de linha `TILE_DIM+1` evita conflitos de banco neste padrão de transposição de float de 32 bits. Isso se aplica a essa forma de tile e ao mapeamento de bancos, sem garantir acesso livre de conflitos para qualquer padrão.

[NVIDIA CUDA C++ Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/)
### 5.3 Hierarquia de Caches e Memórias Especiais
- **Políticas de cache L1/L2**: Os operadores de cache do PTX são indicações cujo efeito depende da instrução. `.cg` ignora o L1 e armazena em cache no nível global (L2 e abaixo), enquanto `.cs` indica tratamento de streaming ou prioridade de expulsão. Eles não estabelecem uma regra geral de que dados usados uma única vez ignoram o L2. Consulte os [operadores de cache da PTX ISA da NVIDIA](https://docs.nvidia.com/cuda/parallel-thread-execution/#cache-operators).
- **Memória de textura/superfície e memória constante**: Leituras de textura e superfície usam o cache de textura, otimizado para localidade espacial 2D. Um acerto no cache reduz a demanda de largura de banda da DRAM, mas não necessariamente a latência de leitura. A memória constante pode atender um warp com eficiência quando suas threads leem o mesmo endereço; solicitações a endereços diferentes são divididas e podem reduzir a vazão. Consulte o [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/).

## Apêndice Complementar ao Capítulo 6: O Futuro do Processador de Computação Gráfica na Era do Aprendizado Profundo

Hoje a fronteira da ciência de computação não se trata apenas do desempenho de um único processador de computação gráfica, mas sim o dimensionamento geral (scaling) do sistema todo.

### 6.1 Interconexões Ultra-rápidas por Meio de NVLink e NVSwitch
Os pesos, as ativações e o cache KV de um LLM grande podem exceder a memória de uma única GPU, dependendo do modelo, da precisão, do tamanho do lote e do comprimento do contexto. O paralelismo de modelos, como o paralelismo tensorial ou de pipeline, é uma forma de distribuir o trabalho entre várias GPUs. O volume de comunicação e a largura de banda necessária variam conforme a estratégia e a carga de trabalho; nem toda configuração exige tráfego entre GPUs na ordem de terabytes por segundo.
Os sistemas NVIDIA usam NVLink e NVSwitch para comunicação entre GPUs. Sistemas HGX com oito GPUs permitem comunicação não bloqueante; o NVLink Switch System da geração H100 foi descrito para clusters de até 256 GPUs H100. Trata-se de uma rede de interconexão, não de uma única GPU. [NVIDIA HGX NVLink/NVSwitch](https://developer.nvidia.com/blog/nvidia-nvlink-and-nvidia-nvswitch-supercharge-large-language-model-inference/); [H100-generation NVLink Switch System](https://developer.nvidia.com/blog/?p=53977).
### 6.2 O Transformer Engine e o Ecossistema do FP8
O Transformer Engine oferece receitas de escalonamento para quantização e cálculo em FP8 e dá suporte a cargas de trabalho FP8 que usam os Tensor Cores do Hopper. As receitas incluem métodos baseados nos valores atuais do tensor e escalonamento atrasado com base no histórico dos valores absolutos máximos (amax). Os formatos compatíveis e os efeitos sobre a precisão e a velocidade dependem da receita, do modelo e do hardware; portanto, a precisão não é garantida e os resultados devem ser avaliados na carga de trabalho real.

### 6.3 Leis de Dimensionamento e Visão do Futuro dos Clusters de Processadores de Computação Gráfica
As leis de escalonamento propostas pela OpenAI descrevem relações empíricas entre a perda de modelos de linguagem, o tamanho do modelo, a quantidade de dados e o custo computacional do treinamento. Elas não garantem que aumentar apenas os parâmetros ou a computação melhore as capacidades sem limite. Clusters conectam muitas GPUs independentes e as coordenam por software distribuído; o cluster não se torna literalmente uma única GPU. [OpenAI empirical scaling-law study](https://openai.com/index/scaling-laws-for-neural-language-models/).
As interconexões ópticas e a óptica co-empacotada continuam em desenvolvimento; sua adoção e seu cronograma dependem do produto e do projeto do sistema. HBM é DRAM conectada à GPU, enquanto os caches on-chip ocupam outro nível da hierarquia de memória. O projeto varia conforme a geração do produto e a carga de trabalho. [NVIDIA GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/pdf/GPU-Performance-Background-User-Guide.pdf); [óptica co-empacotada da NVIDIA](https://developer.nvidia.com/blog/how-industry-collaboration-fosters-nvidia-co-packaged-optics/).
## Glossário (Glossary)

- **SM (Streaming Multiprocessor)**: Unidade principal de execução dentro da GPU. Ela escalona warps e contém pipelines de execução e recursos como registradores e memória compartilhada; não equivale individualmente a um núcleo de CPU.
- **SIMT (Single Instruction, Multiple Threads)**: Modelo de execução característico de GPUs, onde todas as threads de um warp executam exatamente e unissonamente as mesmas codificações processadas aos seus alvos independentemente separados.
- **Warp (Warp)**: Congregação maciça compreendendo 32 threads. Configura-se na unidade basilar das ordens escalonadas sob a jurisdição do Hardware no deferimento dos lançamentos funcionais.
- **Warp Divergence (Divergência de Warp)**: Cenário impeditivo decorrente diante as condições divisórias espalhadas entre os comandos nas instâncias intrínsecas aos domínios nos warps, provocando sequenciamento serial atenuando consequentemente o throughput computacional.
- **Tensor Core (Tensor Core)**: Unidade de execução que acelera operações compatíveis de multiplicação e acumulação de matrizes (MMA). Os formatos de dados, formatos de matriz e desempenho compatíveis variam conforme a geração da GPU e a API.
- **Acesso coalescente (Coalesced Access)**: O hardware agrupa solicitações próximas de memória global feitas por threads de um warp para reduzir o número de transações. O tamanho e a quantidade dependem da geração da GPU, do padrão de acesso e do alinhamento; nem sempre há uma única transação ([NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#coalesced-access-to-global-memory)).
- **Shared Memory (Memória Compartilhada)**: Memória on-chip gerenciada pelo programador para trocar e reutilizar dados dentro de um bloco de threads (ou cluster em configurações compatíveis). A divisão de recursos com L1 varia conforme a arquitetura.
- **Bank Conflict (Conflito de Banco)**: Atrasos penais acarretados pelas interpolações nos cenários da memória compartilhada toda vez em quando de forma co-ocorrente surgem solicitações distintas oriundas desde plurais instâncias de threads miradas e convergidas diretamente sobre compartimentos e locações idênticos de forma transversal aos desiguais postos dos endereçamentos pertencentes a igual repartição do banco.- **Occupancy (Ocupação / Taxa de ocupação)**: Proporção entre os warps residentes em um SM durante um kernel e o máximo permitido pelo hardware. Uma occupancy maior pode ajudar a ocultar latência, mas não determina o desempenho por si só.
- **Register Spilling (Derramamento de Registradores)**: O compilador coloca valores locais das threads na memória local quando a demanda por registradores ou as restrições de recursos exigem isso. O tráfego adicional de memória pode afetar o desempenho.

## Lista de Leitura Recomendada e Referências Bibliográficas

1. **NVIDIA CUDA C++ Programming Guide**: Referência oficial sobre execução, memória e recursos de programação CUDA ([CUDA C++ Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/)).2. **NVIDIA Hopper Architecture In-Depth**: Material oficial da NVIDIA sobre SMs Hopper, Tensor Cores, FP8 e Transformer Engine. Os detalhes são específicos da geração e do produto ([NVIDIA Hopper Architecture In-Depth](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)).
3. **Computer Architecture: A Quantitative Approach (John L. Hennessy, David A. Patterson)**.
4. **Programming Massively Parallel Processors: A Hands-on Approach (David B. Kirk, Wen-mei W. Hwu)**.
5. **Dissecting the NVIDIA Volta GPU Architecture via Microbenchmarking**: Relatório de pesquisa sobre a microarquitetura Volta por meio de microbenchmarks e análise de instruções. Os resultados dizem respeito à configuração testada e não devem ser generalizados para gerações posteriores ([arXiv:1804.06826](https://arxiv.org/abs/1804.06826)).

O repertório do entendimento absorvido perante as esferas do âmbito das infraestruturas descritas e avaliadas a longo alcance nesta literatura e documentário poderão certamente, em conjunção à escalada incessante do aparato físico inovador do hardware, acabar caindo porventura numa efemeridade obsolescente tangencial n'algumas searas ou pormenores, ressalva a máxima verossímil a pautar na universal premissa elementar e física baseada em "aumentar ao infinito as taxas da capacidade transmissora dos barramentos (Banda Larga), impulsionar desmedidamente os níveis das simultaneidades na produção conjunta (Paralelismo), e encobrir as vacâncias defasadas dos retardamentos estruturais (ocultação de Latência)" sempre perseverará enraizada qual imutável verdade transcendental e inexpugnável reinante à eternidade nos pilares soberanos pertencentes no âmago supremo e glorioso na Ciência Matemática Computacional de nosso mundo.
