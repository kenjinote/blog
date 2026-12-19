---
title: "A História da Evolução da Coleta de Lixo (Garbage Collection - GC)"
description: "Da marcação e varredura (Mark & Sweep) aos modernos ZGC/Shenandoah. Uma explicação detalhada desde as dificuldades do gerenciamento manual de memória até as mais recentes tecnologias que alcançam tempos de pausa de milissegundos."
date: 2026-09-27T14:20:15+09:00
slug: garbage-collection-history-zgc
categories: ["computer-science", "algorithms"]
tags: ["tech", "garbage-collection", "memory-management", "java", "performance"]
image: eyecatch.jpg
---

# A História da Evolução da Coleta de Lixo (GC): Do Gerenciamento Manual ao ZGC

No desenvolvimento de software moderno, a capacidade de programar sem a necessidade constante de se preocupar com o gerenciamento de memória se deve, em grande parte, à evolução de uma tecnologia chamada "Coleta de Lixo" (Garbage Collection - GC). Muitas das linguagens de programação amplamente utilizadas hoje, como Java, C#, Python, JavaScript e Go, possuem alguma forma de coleta de lixo embutida.

No entanto, o caminho até aqui não foi de forma alguma suave. Tudo começou em uma época onde os próprios programadores tinham controle total sobre a alocação e liberação de memória e, lutando contra inúmeros bugs que surgiam com a crescente complexidade dos programas, houve um histórico de automação gradual do gerenciamento de memória.

Neste artigo, vamos desvendar a história do gerenciamento de memória na ciência da computação e explorar em profundidade, do ponto de vista de algoritmos e arquitetura, o processo de evolução desde as limitações do gerenciamento manual de memória, passando por contagem de referências, marcação e varredura (Mark and Sweep), GC geracional, G1GC, até as incríveis tecnologias modernas de ZGC e Shenandoah.

---

## 1. A Era do Caos: Gerenciamento Manual de Memória e Suas Limitações

Em ambientes sem coleta de lixo por rastreamento, como C e C++, os programadores gerenciam explicitamente a alocação de memória e o tempo de vida dos objetos. Rust adota outra abordagem: o compilador verifica as regras de propriedade e empréstimo.

### O Mundo de `malloc` e `free`

Na linguagem C, funções da família `malloc` são usadas para alocação dinâmica de memória, e `free` é usado para liberá-la.

```c
#include <stdlib.h>
#include <stdio.h>

void process_data() {
    // Aloca memória para 100 inteiros no heap
    int* data = (int*)malloc(100 * sizeof(int));
    if (data == NULL) {
        // Tratamento de erro em caso de falha na alocação
        return;
    }

    // Processamento usando os dados
    for (int i = 0; i < 100; i++) {
        data[i] = i * 2;
    }

    // Libera a memória quando o processamento for concluído
    free(data);
}
```

A maior vantagem dessa abordagem era o "controle" e a "performance". Os programadores podiam saber exatamente quando e onde a memória era alocada e quando era liberada, na precisão de milissegundos. Nos primeiros sistemas de computadores com severas restrições de hardware, esse controle absoluto era essencial.

### Os 3 Grandes Pecados Causados Pelo Gerenciamento Manual

Contudo, à medida que a escala dos softwares crescia para dezenas de milhares a milhões de linhas de código, e múltiplas threads se entrelaçavam complexamente, o gerenciamento manual de memória começou a exceder os limites cognitivos humanos. Como resultado, os seguintes bugs graves tornaram-se frequentes:

1. **Vazamento de Memória (Memory Leak)**
   O problema de esquecer de liberar a memória alocada. Quando ocorre um vazamento de memória em um aplicativo de servidor de longa duração, a memória disponível diminui gradualmente e, por fim, o processo é encerrado à força pelo sistema operacional (OOM: Out Of Memory).

2. **Ponteiro Pendente (Dangling Pointer) e Uso Após Liberação (Use-After-Free)**
   Um bug onde um ponteiro que aponta para uma área de memória continua a ser usado mesmo após essa área ter sido liberada com `free`. A área de memória liberada pode ter sido realocada para novos dados, e acessar ou escrever nela corromperá dados completamente não relacionados. Isso se tornou um foco para vulnerabilidades de segurança (como a execução arbitrária de código).

3. **Liberação Dupla (Double Free)**
   O problema de chamar `free` duas vezes para a mesma área de memória. Isso destrói as estruturas de dados internas do alocador de memória (como a free list), causando travamentos (crashes) e falhas de segurança fatais.

```c
// Exemplo de Use-After-Free
int* ptr = malloc(sizeof(int));
*ptr = 42;
free(ptr);
// ... processamento complexo ...
*ptr = 100; // PERIGO! Gravando em uma área que já foi liberada
```

Para lidar com esses problemas, conceitos como RAII (Resource Acquisition Is Initialization) e smart pointers foram introduzidos em C++, mas a coleta de lixo nasceu da ideia: "Por que não tirar o gerenciamento de memória das mãos dos programadores e deixá-lo com o sistema?"

---

## 2. O Primeiro Passo em Direção à Automação: Contagem de Referências (Reference Counting)

A primeira grande abordagem para superar as limitações do gerenciamento manual de memória foi a "Contagem de Referências". Até hoje é amplamente utilizada em Python, PHP, Objective-C/Swift (ARC: Automatic Reference Counting) e `std::shared_ptr` de C++.

### O Princípio Básico da Contagem de Referências

O mecanismo de contagem de referências é muito simples. O cabeçalho de cada objeto possui um contador (contagem de referências) que indica "por quantas variáveis (ponteiros) este objeto está sendo referenciado atualmente".

- Quando um objeto é recém-criado e atribuído a uma variável, o contador é definido como `1`.
- Quando outra variável começa a referenciar o objeto, o contador é incrementado em `+1`.
- Quando uma variável sai de escopo e a referência é perdida, o contador é decrementado em `-1`.
- No momento em que o contador chega a `0`, é determinado que o objeto "não é mais referenciado por ninguém", e a memória é liberada imediatamente.

```mermaid
graph TD;
    Root1["Variável Raiz (Escopo)"] -- "ref count: 2" --> ObjA["Objeto A"];
    Root2["Outra Variável"] -- "ref count: 2" --> ObjA;
    ObjA -- "ref count: 1" --> ObjB["Objeto B"];
```

### Prós e Contras da Contagem de Referências

**Vantagens:**
1. **Liberação Determinística:** Como a memória é liberada no instante em que as referências chegam a zero, o ciclo de vida dos recursos é fácil de prever.
2. **Distribuição do Tempo de Pausa (Pause Time):** Como a carga da liberação de memória é distribuída ao longo da execução do programa, grandes tempos de pausa, como o "Stop-The-World (STW)" discutido posteriormente, são menos propensos a ocorrer.

**Desvantagens:**
1. **Sobrecarga de Atualização do Contador (Overhead):** Adicionar ou remover uma referência exige atualizar o contador. Se um objeto for compartilhado entre threads, operações atômicas ou outra sincronização podem ser necessárias, e esse custo pode afetar o desempenho.
2. **Falha Fatal de Referência Circular (Circular Reference):** Essa é a maior fraqueza. Se o Objeto A referencia o Objeto B, e o Objeto B referencia o Objeto A, mesmo que nem A nem B estejam acessíveis de qualquer lugar do programa, os contadores nunca chegarão a `0` porque eles continuam referenciando um ao outro, resultando em um vazamento de memória permanente.

Para resolver a referência circular, os desenvolvedores precisam usar explicitamente "Referências Fracas (Weak References)", mas isso significa que "os desenvolvedores ainda devem estar cientes das dependências de memória", o que falha em ser uma automação completa.

---

## 3. O Desafio da Erradicação: Marcação e Varredura (Mark and Sweep) e GC de Rastreamento (Tracing GC)

O que resolveu fundamentalmente o problema de referências circulares e realizou o verdadeiro gerenciamento automático de memória foi a "Coleta de Lixo de Rastreamento (Tracing GC)", e seu algoritmo representativo é "Marcação e Varredura (Mark and Sweep)".

O artigo de John McCarthy sobre LISP, publicado em 1960, descreve um sistema inicial de gerenciamento automático de memória. Mark & Sweep é um dos algoritmos de GC por rastreamento: ele marca os objetos alcançáveis e recupera a memória não marcada. Os coletores modernos usam algoritmos variados; por exemplo, Go usa Mark & Sweep, enquanto o Major GC do V8 usa Mark-Compact.

### O Conceito de Alcançabilidade (Reachability)

A Marcação e Varredura não rastreia "quem está referenciando quem" como faz a contagem de referências. Em vez disso, toma decisões de vida ou morte com base na "Alcançabilidade" - "Isso pode ser alcançado rastreando a partir do ponto de partida (raiz) do programa?".

Os pontos de partida, chamados **Raízes do GC (GC Roots)**, incluem:
- Variáveis locais na pilha de chamadas (call stack) da thread atualmente em execução.
- Variáveis globais e variáveis estáticas (static).
- Registradores da CPU.

### As Duas Fases da Marcação e Varredura

Como o nome sugere, o algoritmo consiste em duas fases.

1. **Fase de Marcação (Mark Phase):**
   Partindo das raízes do GC, ele segue os ponteiros e coloca uma marca (mark) de "vivo (Live)" em todos os objetos acessíveis. Isso é frequentemente implementado definindo um único bit (mark bit) no cabeçalho do objeto.

2. **Fase de Varredura (Sweep Phase):**
   Ele escaneia (varre) toda a memória heap do início ao fim. Objetos que não foram marcados são determinados como "lixo que não pode mais ser alcançado a partir do programa (Garbage)", e a área de memória é recuperada e devolvida à Lista Livre (Free List). Objetos marcados têm suas marcas limpas para o próximo ciclo de GC.

```mermaid
graph TD;
    Root["Raiz do GC (GC Root)"] --> Obj1["Objeto 1 (Marcado)"];
    Root --> Obj2["Objeto 2 (Marcado)"];
    Obj1 --> Obj3["Objeto 3 (Marcado)"];
    Obj4["Objeto 4 (Não Marcado / Lixo)"] --> Obj5["Objeto 5 (Não Marcado / Lixo)"];
    Obj5 --> Obj4;
```
*(No diagrama acima, os Objetos 4 e 5 possuem referência circular, mas como não podem ser alcançados pela Raiz do GC, eles são recuperados juntos como Lixo.)*

### Stop-The-World (STW) e Fragmentação

Marcação e Varredura parecia ser o método perfeito para resolver referências circulares, mas veio com um grande preço.

O primeiro custo é o **Stop-The-World (STW)**. Se as threads da aplicação (mutators) alterarem as referências entre objetos durante a marcação, o coletor pode deixar de identificar objetos vivos. Por isso, implementações simples de Stop-The-World interrompem as threads da aplicação durante o GC para preservar a consistência. A duração da pausa depende do coletor, do heap e da aplicação; ela pode ser significativa em heaps grandes.

O segundo preço era a **Fragmentação de Memória (Fragmentation)**.
As ruínas deixadas após a coleta do lixo na fase de varredura se espalhavam por todo o heap como um queijo suíço. O espaço livre total podia ser suficiente, mas grandes blocos contíguos de memória não podiam ser alocados, resultando em erros OutOfMemoryError.

Para resolver isso, uma técnica chamada "Marcação e Compactação (Mark and Compact)" foi introduzida. Ela move os objetos vivos para um lado da área de memória (compactação) para criar um espaço livre grande e contínuo. No entanto, como as localizações dos objetos (endereços de memória) mudavam, os processos para atualizar todos os ponteiros que referenciam os objetos eram necessários, causando tempos ainda mais longos de STW.

---

## 4. O Nascimento do GC Geracional e a Introdução das Heurísticas

Para superar a ineficiência de "escanear todo o heap a cada vez" em Mark and Sweep, a "Coleta de Lixo Geracional (Generational GC)" foi concebida. Pode-se dizer que essa é uma das heurísticas (otimizações baseadas em regras de ouro) mais bem-sucedidas na ciência da computação.

### A Hipótese Geracional Fraca (Weak Generational Hypothesis)

Pesquisadores da IBM e de outros lugares conduziram perfilamento de memória de várias aplicações e descobriram uma forte regra.

**"A maioria dos objetos recém-alocados tornam-se inúteis rapidamente (são de vida curta)."**
**"Objetos mais antigos tendem a sobreviver por um longo período depois."**

Por exemplo, strings criadas temporariamente dentro de um loop ou objetos DTO armazenando valores de retorno de métodos tornam-se lixo após alguns milissegundos. Por outro lado, dados em cache ou pools de conexão sobrevivem até o término da aplicação.

### Divisão do Heap: Young e Old

Com base nesta hipótese, o GC Geracional divide o heap logicamente em gerações.

1. **Geração Jovem (Young Generation):**
   É o lugar onde objetos recém-criados são primeiramente alocados. O espaço Young é posteriormente subdividido em "Eden" e dois "espaços Survivor" (From/To).
   Objetos são inicialmente alocados no Eden. Quando o Eden fica cheio, ocorre um **Minor GC**.
   No Minor GC, apenas as operações de marcação e cópia são realizadas dentro do espaço Young. Os objetos sobreviventes são movidos para o espaço Survivor. Apenas os objetos que sobrevivem a várias rodadas de Minor GCs (ganham "idade") são promovidos (Promotion) à Geração Antiga como "objetos de vida longa".
   Como existem muitos objetos de vida curta, pouquíssimos objetos sobrevivem na Geração Jovem. As cópias são completadas de forma extremamente rápida, mantendo o tempo de STW extremamente curto.

2. **Geração Antiga (Old Generation / Tenured):**
   É a área dos objetos longevos. Em coletores geracionais clássicos, a coleta da geração Old ou de todo o heap depende da ocupação, do espaço livre e das condições do coletor. A regra “Old cheia, então ocorre Full GC” é uma simplificação; o significado e os gatilhos de Major GC e Full GC variam conforme o coletor. Um Full GC pode levar tempo. O GC geracional busca reduzir a frequência de coleta da geração Old, mas a frequência real depende da aplicação e do coletor.

```mermaid
graph TD;
    subgraph "Geração Jovem (Young Generation)"
    Eden["Espaço Eden"]
    S0["Survivor 0 (From)"]
    S1["Survivor 1 (To)"]
    end
    subgraph "Geração Antiga (Old Generation)"
    Old["Espaço Tenured"]
    end
    Eden -- "Minor GC (Sobreviveu)" --> S0;
    S0 -- "Minor GC (Sobreviveu)" --> S1;
    S1 -- "Limite de Idade Atingido" --> Old;
```

### Otimização usando Tabela de Cartões (Card Table)

Para realizar o GC Geracional, havia outro desafio técnico: "Quando um objeto na Geração Antiga referencia um objeto na Geração Jovem, como executar com segurança um GC visando apenas a Geração Jovem (Minor GC)?". Rastreando a partir das raízes do GC, você seria forçado a escanear a Geração Antiga inteira.

Para isso, foi introduzida a estrutura Card Table. A geração Old é dividida em cartões pequenos. Uma Write Barrier marca um cartão como Dirty ao gravar uma referência de Old para Young. Um Minor GC verifica esses cartões junto com as raízes do GC, reduzindo a necessidade de percorrer toda a geração Old a cada vez.

Com o advento dos GCs Geracionais (como CMS: Concurrent Mark Sweep), a linguagem Java obteve grande domínio de participação em ambientes corporativos (Enterprise).

---

## 5. Lidando com Heaps de Grande Capacidade: A Ascensão do G1GC (Garbage-First GC)

Com o declínio nos preços da memória, a memória alocada nos servidores se tornou massiva—indo de alguns GBs para dezenas a centenas de GBs. A arquitetura de GC geracional tradicional enfrentava agora um novo obstáculo.
Ao acionar um Full GC num heap de dezenas de GBs, mesmo utilizando GCs concorrentes como CMS, uma pausa STW da ordem de segundos ocorria ao resolver a fragmentação (compactação).

Para superar isso, o **G1GC (Garbage-First GC)** foi adotado como o GC padrão a partir do Java 9.

### Arquitetura Baseada em Regiões (Regions)

A maior característica do G1GC foi o abandono da divisão física e monolítica contígua em "Geração Jovem" e "Geração Antiga".
Em vez disso, ele dividiu todo o heap em milhares de áreas muito menores e de tamanho idêntico (geralmente 1MB a 32MB) chamadas de "Regiões (Regions)", muito semelhante a um tabuleiro de xadrez.

Cada região, dinamicamente, assume um dos papéis: Eden, Survivor ou Old.

### O Significado de "Garbage-First" e Modelos Preditivos

O nome "Garbage-First" do G1GC vem de sua estratégia de coleta.
Através de marcação concorrente (conduzindo o processo de marcação em paralelo à execução da aplicação), o G1GC constantemente calcula "quais regiões contêm o maior número de objetos lixo (i.e., os que têm menos objetos vivos)".

Durante um GC, em vez de compactar o heap inteiro de uma vez, o G1GC recupera as áreas **"priorizando as regiões com mais lixo (as que têm mais alto retorno e menos sobreviventes)"**.

Ainda além, o G1GC suporta abordagens de "soft real-time" que tentam se adequar aos "tempos de pausa almejados (por ex., 200 milissegundos)" estabelecidos pelo usuário. Ao basear as estatísticas nos ciclos GC anteriores, ele utiliza heurísticas para estimar "quantas regiões nós podemos coletar (copiar) nos 200 ms disponíveis desta vez", definindo dinamicamente o número de regiões a coletar (CSet: Collection Set).



O G1GC permite definir um objetivo de pausa, mas não o garante. A duração real varia conforme fatores como o conjunto de raízes, o conjunto de coleta e o estado do heap.

---

## 6. O Ápice dos GCs Modernos: O Mundo de Milissegundos Desbravado por ZGC e Shenandoah

O G1GC melhorou a coleta em heaps grandes ao selecionar regiões e oferecer uma meta de pausa, mas não elimina as pausas, e a duração não cresce simplesmente em proporção ao tamanho do heap. As pausas reais dependem do trabalho de coleta, do conjunto de raízes e da carga da aplicação. ZGC e Shenandoah foram projetados para executar mais trabalho em paralelo e manter as pausas curtas.

ZGC e Shenandoah são coletores de baixa latência que executam grande parte do trabalho em paralelo com a aplicação. O guia da Oracle para JDK 24 afirma que o ZGC não interrompe as threads da aplicação por mais de um milissegundo. O guia do Shenandoah no OpenJDK explica que as pausas são determinadas sobretudo pela varredura e atualização do conjunto de raízes. São características de desempenho, não garantias de prazos rígidos de tempo real.

### Realocação concorrente (Concurrent Relocation)

Em um GC compactador que interrompe a aplicação, mover objetos exige atualizar as referências para que a aplicação não use endereços antigos. As threads da aplicação ficam pausadas durante esse trabalho; caso contrário, poderiam acessar um objeto pelo endereço anterior.

ZGC e Shenandoah executam grande parte da realocação de objetos e da atualização de referências em paralelo com a aplicação. Isso mantém as pausas curtas, mas não as elimina: pausas breves ainda podem ser necessárias para preparação, varredura e atualização das raízes e coordenação entre threads.

### A Tecnologia Central do ZGC: Ponteiros Coloridos (Colored Pointers) e Barreiras de Leitura (Load Barriers)

O ZGC, liderado em desenvolvimento pela Oracle, explorou plenamente e implementou uma tecnologia surpreendente de características para arquiteturas 64 bits chamadas **Ponteiros Coloridos (Colored Pointers)**. A partir do JDK 24, o ZGC é geracional; seu modo não geracional foi removido (JEP 490).

Nas configurações de 64 bits compatíveis, o esquema de ponteiros coloridos do ZGC usa 44 bits para endereços e permite espaço de até 16 TB. O intervalo disponível depende da JVM e da plataforma. O diagrama é simplificado.

```
[ Não Usado ] [ Marked0 ] [ Marked1 ] [ Remapped ] [ Finalizable ] [   Endereço do Objeto (44 bits)   ]
   ...            1           0           0              0        1010101010101010...
```

Ao carregar uma referência de objeto, o código gerado pelo JIT/compilador aplica uma barreira de leitura para verificar os metadados do ponteiro. Ela usa instruções de máquina; não é uma pequena instrução assembly inserida dinamicamente em cada leitura do código-fonte.

**Como Funciona a Barreira de Leitura:**
1. As threads da aplicação leem os ponteiros.
2. As "Cores (metadados)" do ponteiro são checadas.
3. Se o objeto encontra-se no status "sendo transportado pelas re-posições (ou já posicionado numa outra via, porém o seu apontador em curso exibe ainda a localização antiga)" devido ao GC, é momento de intervenção da Barreira de Leitura.
4. Ele adquire/checa o atual Endereço de repasse (Forwarding Table) gerenciado pelo ZGC para descobrir sua localidade definitiva correta.
5. O ponteiro é diretamente atualizado em endereço com destino na nova localidade (Tratativa própria do método chamada: Auto-Cura / Self-Healing) entregando perfeitamente às aplicações, seus objetos nos novos endereços.

Esse mecanismo de autocorreção permite que as threads da aplicação acessem o objeto correto enquanto as threads de GC o realocam. O guia da Oracle diz que as pausas do ZGC independem do tamanho do heap, mas isso não significa pausas idênticas para qualquer tamanho; processamento das raízes e carga também influenciam. O guia do Shenandoah no OpenJDK igualmente destaca que a varredura e atualização das raízes determinam grande parte das pausas.

### A Tecnologia Central de Shenandoah: Ponteiros de Brooks (Brooks Pointers)

Liderado pela Red Hat, o Shenandoah GC também é hábil a desempenhar Reposicionamento Concorrente na mesma finalidade, entretanto emprega diferente estratégia de abordagem em uso.

Shenandoah acrescenta à cabeça do espaço total de todos os objetos os assim chamados **Ponteiros de Brooks (Brooks Pointer)** a título referencial de transferência (Forwarding).
Quando em repouso habitual, o local aponta de fato "para ele mesmo". Ao acontecer porém do GC engatilhar a transição/cópia dos objetos em área nova, esse tal antigo ponteiro Brooks da velha versão de objetos sofre de substituição, a reescrita (Atômica), informando destarte agora, em nova localidade o local exato rumo ao "endereço recém construído aos objetos na nova zona".

Por decorrência destas ações durante os processamentos de leitura ou gravação conduzidos pelos objetos das aplicações, as mesmas fazem sempre travessias contínuas mediando a estes trânsitos aos ponteiros Brooks (Barreira de leitura - barreira de escrita); este mecanismo proporciona o redirecionamento com total acessibilidade contínua – transparente a seu novo local (seja nas instâncias ou processos da própria ação da transição em acontecimento).

---

## Conclusão: O Futuro do Gerenciamento de Memória

Com os tempos conturbados e o caótico histórico propiciado no surgimento pelas tratativas de C por meio dos comandos `malloc/free`, e vindo depois os métodos primórdios criados baseados aos Mark-and-Sweep do LISP; então percorremos e vimos a expansões das épocas gloriosas ao mercado pelas versões suportadas Geracionais. Mais tarde amadurecendo-nos às capacidades monumentais das demandas gerando respostas em Heaps enormes (G1GC), culminamos destarte sobre inovações estupendas em limitações aos atrasos baixos extremos da contemporaneidade do mundo: Shenandoah e ZGC.

A história da coleta de lixo também reflete o esforço para lidar com a complexidade do software. Os coletores modernos aproveitam avanços de hardware e algoritmos para executar grande parte do trabalho em paralelo e manter as pausas curtas. Pausas breves ainda podem ocorrer para processar raízes e coordenar threads; portanto, não é correto dizer que já existe um GC totalmente concorrente e sem pausas.

Outras abordagens, como o gerenciamento estático de memória baseado em um "modelo de propriedade em tempo de compilação (compile-time ownership)" como no Rust, também estão ganhando destaque. No entanto, em aplicações de larga escala que lidam com gráficos de objetos complexos e dinâmicos, a coleta de lixo continuará sendo uma infraestrutura essencial no futuro.
Ocasionalmente, você pode querer reservar um momento para refletir sobre os algoritmos GC, trabalhando silenciosamente nos bastidores com extrema técnica e habilidade, continuando a gerenciar perfeitamente a memória.

---
*References: [McCarthy's 1960 Lisp paper](https://www-formal.stanford.edu/jmc/recursive/), [Go GC guide](https://go.dev/doc/gc-guide), [V8 GC article](https://v8.dev/blog/trash-talk), [Oracle JDK 24 ZGC guide](https://docs.oracle.com/en/java/javase/24/gctuning/z-garbage-collector.html), [OpenJDK Shenandoah performance guidelines](https://wiki.openjdk.org/display/shenandoah/Main), [JEP 333](https://openjdk.org/jeps/333), [JEP 189](https://openjdk.org/jeps/189), [JEP 439](https://openjdk.org/jeps/439), and [JEP 490](https://openjdk.org/jeps/490).*
