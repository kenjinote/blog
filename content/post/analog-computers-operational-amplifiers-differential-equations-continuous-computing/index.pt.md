---
title: "Computar sem contar números: a história, a física e o renascimento dos computadores analógicos"
description: "Do mecanismo de Anticítera, do previsor de marés de Lord Kelvin e do analisador diferencial de Vannevar Bush aos integradores com amplificadores operacionais (Op-Amp), ao método bootstrap de Kelvin, ao limite de ruído térmico de Johnson-Nyquist e ao renascimento moderno da computação analógica em memória (memristores) e fotônica para IA."
slug: "analog-computers-operational-amplifiers-differential-equations-continuous-computing"
date: "2026-10-14T02:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Computação e Ciência"
tags:
  - "Analog Computing"
  - "Operational Amplifiers"
  - "Differential Equations"
  - "Computer Architecture"
  - "History of Computing"
math: true
draft: false
---

## 1. Introdução: "Computar" significa necessariamente contar dígitos?

Quando ouvimos a palavra "computador" hoje, imaginamos quase exclusivamente um <strong>computador digital (Digital Computer)</strong>. No paradigma digital, todo fenômeno contínuo do universo físico — ondas sonoras, turbulências de fluidos, órbitas planetárias ou a inferência de redes neurais — deve primeiro ser discretizado por amostragem e quantização em sequências finitas de dígitos binários ($0$ e $1$). Bilhões de portas lógicas comutam então ao ritmo de um clock global para aproximar a matemática contínua por meio de bilhões de passos aritméticos elementares.

Contudo, sob a perspectiva da física e da história da ciência, reduzir todo cálculo à contagem de dígitos discretos (do latim *digitus*, "dedo") é um desvio relativamente recente. As leis fundamentais da natureza — a mecânica de Newton, a eletrodinâmica de Maxwell, as equações de Navier-Stokes e a equação de Schrödinger — são formuladas nativamente na linguagem de <strong>variáveis reais contínuas governadas por equações diferenciais</strong>.

Muito antes de os computadores digitais alcançarem a hegemonia em meados do século XX, cientistas e engenheiros desenvolveram uma filosofia computacional radicalmente diferente: o <strong>computador analógico (Analog Computer)</strong>.

Um computador analógico não conta números. Ele não possui endereços de memória, nem contador de programa, nem ciclos de clock discretos, nem laços iterativos de integração numérica (como os métodos de Euler ou Runge-Kutta). Em vez disso, ele resolve um problema construindo um <strong>sistema físico — composto por engrenagens, integradores mecânicos de disco, amplificadores operacionais (Op-Amps), capacitores ou interferômetros ópticos — cujas equações físicas governantes são matematicamente isomorfas às equações diferenciais do problema investigado</strong>. No instante em que a chave é ligada, as leis de Kirchhoff e a conservação da carga forçam as tensões contínuas dos nós $V(t)$ e as correntes de ramo $I(t)$ a evoluírem em tempo real segundo a solução exata da equação diferencial, sem erros de truncamento por discretização e sem o gargalo de von Neumann de movimentação de dados entre memória e processador.

Neste artigo, exploramos toda a trajetória e a física da computação analógica: dos integradores mecânicos de James Thomson, Lord Kelvin e Vannevar Bush ao amplificador operacional, ao método de realimentação (Bootstrap) de Kelvin, aos limites termodinâmicos de ruído de Johnson-Nyquist e ao espetacular <strong>renascimento analógico do século XXI</strong> na computação em memória (memristores), na fotônica de silício e nos chips neuromórficos.

---

## 2. A linhagem mecânica: cálculo infinitesimal com engrenagens e discos

### 2.1 Do mecanismo de Anticítera à régua de cálculo

O mais antigo computador analógico complexo conhecido é o <strong>mecanismo de Anticítera</strong>, construído na Grécia helenística por volta do século II a.C. Com mais de trinta engrenagens de bronze (incluindo um mecanismo diferencial epicicloidal), calculava as posições eclípticas contínuas do Sol, da Lua e dos planetas, bem como os ciclos de eclipses de Saros. Por volta de 1622, com base nos logaritmos de John Napier, William Oughtred inventou a <strong>régua de cálculo (Slide Rule)</strong>, que mapeava cada número real positivo $x$ em um comprimento físico proporcional a $\log_{10} x$, transformando a multiplicação $x \cdot y$ na soma mecânica contínua de dois deslocamentos espaciais $\log_{10} x + \log_{10} y = \log_{10}(xy)$.

### 2.2 James Thomson, Lord Kelvin e o integrador de disco e roda

O salto decisivo para resolver mecanicamente <strong>equações diferenciais</strong> ocorreu em 1876, quando <strong>James Thomson</strong>, irmão mais velho de William Thomson (<strong>Lord Kelvin</strong>), inventou o <strong>integrador de disco e roda de fricção (Wheel-and-Disk Integrator)</strong>:

1. Um <strong>disco horizontal</strong> gira um ângulo infinitesimal $dx$ proporcional à variável independente $x$.
2. Uma pequena <strong>roda de fricção vertical</strong> de raio $a$ apoia-se sobre o disco a uma distância radial $y(x)$ do centro (representando o integrando).
3. Quando o disco gira $dx$, o arco percorrido sob o ponto de contato é $y(x)\,dx$. Assumindo rolamento sem deslizamento, o ângulo $dz$ girado pela roda satisfaz $a\,dz = y(x)\,dx$, de modo que a rotação acumulada $z(x)$ avalia fisicamente a integral definida:

$$z(x) = \frac{1}{a} \int_{x_0}^{x} y(x')\,dx'$$

Lord Kelvin utilizou esse integrador para construir sua famosa <strong>máquina previsora de marés (Tide-Predicting Machine)</strong>, somando as componentes harmônicas lunares e solares $\sum_k A_k \cos(\omega_k t + \phi_k)$ para traçar em quatro horas as curvas contínuas de maré de um ano inteiro.

### 2.3 O analisador diferencial de Vannevar Bush e o amplificador de torque

Acoplar vários integradores mecânicos em série foi impossível durante décadas devido ao <strong>baixo torque de saída</strong> da roda de fricção, que deslizava sob carga. Em 1931, no MIT, <strong>Vannevar Bush</strong> resolveu esse obstáculo inventando o <strong>amplificador mecânico de torque (Torque Amplifier)</strong> baseado no cabrestante naval, multiplicando o torque milhares de vezes por meio de um motor externo sem sobrecarregar a roda integradora. Em 1941, <strong>Claude Shannon</strong> demonstrou em sua *Teoria Matemática do Analisador Diferencial* que as funções geráveis por um número finito de integradores coincidem exatamente com as soluções das <strong>equações diferenciais algébricas (ADE)</strong>.

```mermaid
flowchart TD
    subgraph Mechanical ["Computadores analógicos mecânicos (1876–1940: Kelvin e Bush)"]
        M1["Grandeza física: Ângulos de rotação de eixos θ(t) e deslocamentos y(t)"]
        M2["Operador-chave: Integrador de disco e roda (dz = (1/a) y dx)"]
        M3["Amplificação: Amplificador mecânico de torque tipo cabrestante"]
        M4["Limites: Folga de engrenagens, deslizamento e inércia (minutos por cálculo)"]
        M1 --> M2 --> M3 --> M4
    end

    subgraph Electronic ["Computadores analógicos eletrônicos (1940–1970: Bell Labs e Op-Amp)"]
        E1["Grandeza física: Tensões de nó V(t) e correntes de ramo I(t)"]
        E2["Operador-chave: Amplificador operacional (Op-Amp) + Resistores R + Capacitores C"]
        E3["Circuitos-chave: Somador inversor e Integrador de Miller (V_out = -(1/RC) ∫ V_in dt)"]
        E4["Vantagens: Cálculo em milissegundos/microssegundos e painéis de conexão"]
        E1 --> E2 --> E3 --> E4
    end

    Mechanical ==>|"Invenção da realimentação negativa e Op-Amps eletrônicos"| Electronic
```

---

## 3. O coração da computação analógica eletrônica: o amplificador operacional (Op-Amp)

Durante a Segunda Guerra Mundial, <strong>Karl D. Swartzel Jr.</strong> (Bell Labs), <strong>Helmut Hoelzer</strong> (criador do computador analógico de orientação do foguete V-2) e <strong>John R. Ragazzini</strong> (Universidade de Columbia) substituíram os eixos mecânicos por circuitos eletrônicos a válvula. O próprio termo <strong>"amplificador operacional (Operational Amplifier, Op-Amp)"</strong> foi cunhado por Ragazzini em 1947 para designar um amplificador CC de alto ganho projetado especificamente para executar <strong>operações matemáticas</strong> (soma, escalamento e integração).

### 3.1 O Op-Amp ideal e a mágica do "terra virtual (Virtual Ground)"

Com um ganho em malha aberta $A_{\text{OL}} \sim 10^5 \text{–} 10^8$, a tensão de saída é $V_{\text{out}} = A_{\text{OL}}(V_+ - V_-)$. Conectando a entrada não inversora ao terra ($V_+ = 0\,\text{V}$) e aplicando <strong>realimentação negativa (Negative Feedback)</strong> à entrada inversora $V_-$, o limite $A_{\text{OL}} \to \infty$ (com impedância de entrada infinita $Z_{\text{in}} \to \infty$) impõe:

$$V_+ - V_- = \frac{V_{\text{out}}}{A_{\text{OL}}} \to 0 \implies V_- = V_+ = 0\,\text{V}, \quad I_- = 0$$

O nó $V_-$ permanece fixado em $0\,\text{V}$ sem estar fisicamente conectado ao terra: é o <strong>terra virtual (Virtual Ground)</strong>, que elimina as imperfeições internas do amplificador da equação matemática.

### 3.2 Derivação exata do somador e do integrador de Miller

1. <strong>Somador inversor ponderado (Summing Amplifier)</strong>:
   Aplicando a lei das correntes de Kirchhoff (KCL) no terra virtual ($V_- = 0$) para $N$ tensões de entrada $V_k(t)$ através de resistores $R_k$ e um resistor de realimentação $R_f$:
   $$\sum_{k=1}^N \frac{V_k(t)}{R_k} + \frac{V_{\text{out}}(t)}{R_f} = 0 \implies V_{\text{out}}(t) = -\sum_{k=1}^N \left(\frac{R_f}{R_k}\right) V_k(t)$$
2. <strong>Integrador contínuo de Miller (Miller Integrator)</strong>:
   Substituindo $R_f$ por um capacitor de capacitância $C$, a corrente de carga é $I_C(t) = C \frac{d V_{\text{out}}(t)}{dt}$, resultando por KCL em:
   $$\frac{V_{\text{in}}(t)}{R} + C \frac{d V_{\text{out}}(t)}{dt} = 0 \implies V_{\text{out}}(t) = -\frac{1}{RC} \int_0^t V_{\text{in}}(\tau)\,d\tau + V_{\text{out}}(0)$$
3. <strong>Por que computadores analógicos nunca usam diferenciadores, mas apenas integradores</strong>:
   No domínio da frequência ($s = j\omega$), o integrador tem ganho $|H_{\text{int}}(\omega)| = \frac{1}{\omega RC}$ e atua como um <strong>filtro passa-baixas</strong> que atenua o ruído térmico de alta frequência. Já um diferenciador tem ganho $|H_{\text{diff}}(\omega)| = \omega RC$ (<strong>filtro passa-altas</strong>), amplificando qualquer ruído de alta frequência $\varepsilon \sin(\omega_{\text{high}} t)$ por um fator $\omega_{\text{high}}$ e saturando o Op-Amp.

---

## 4. Resolver equações diferenciais por cabeamento: o método Bootstrap de Kelvin

### 4.1 Síntese do oscilador harmônico amortecido

Para resolver o oscilador harmônico amortecido $m \ddot{x} + c \dot{x} + k x = F(t)$ usando apenas integradores, com condições iniciais $x(0)=x_0$ e $\dot{x}(0)=v_0$, o <strong>método de realimentação (Bootstrap) de Kelvin</strong> segue quatro passos:


$$m \frac{d^2x}{dt^2}+c\frac{dx}{dt}+kx(t)=F(t),\quad x(0)=x_0,\quad \dot{x}(0)=v_0$$

1. <strong>Isolar a derivada de maior ordem</strong>: $\ddot{x}(t) = -\frac{c}{m}\dot{x}(t) - \frac{k}{m}x(t) + \frac{1}{m}F(t)$.
2. <strong>Supor que o fio com o sinal $\ddot{x}(t)$ já existe</strong>.
3. <strong>Integrar em cascata</strong>: Um primeiro integrador inversor (condição inicial $-v_0$) gera $-\dot{x}(t)$, e um segundo integrador inversor (condição inicial $+x_0$) gera $+x(t)$.
4. <strong>Fechar a malha de realimentação</strong>: Combinar $-\dot{x}(t)$, $-x(t)$ e $F(t)$ via potenciômetros e um somador para sintetizar o lado direito e <strong>conectar sua saída diretamente ao nó de entrada $\ddot{x}(t)$ suposto no passo 2</strong>!

```mermaid
flowchart LR
    F["Tensão de força +F(t)"] -->|"Potenciômetro 1/m"| SUM["Somador inversor (Σ)"]
    SUM -->|"Nó Bootstrap: d²x/dt²"| INT1["Integrador 1 (-∫dt)<br/>Cond. inicial: -v₀"]
    INT1 -->|"Saída: -dx/dt"| INT2["Integrador 2 (-∫dt)<br/>Cond. inicial: +x₀"]
    INT2 -->|"Solução: +x(t)"| OUT["Osciloscópio / Plotter"]
    INT1 -->|"Amortecimento: -c/m"| SUM
    INT2 -->|"Rigidez: +k/m"| INV["Inversor (-1)"]
    INV -->|"- (k/m) x(t)"| SUM
```

---

### 4.2 Escalonamento de amplitude e tempo e operações não lineares

O escalonamento de amplitude (por exemplo, atribuir $\pm 10\,\text{V}$ a uma unidade de máquina) e o escalonamento temporal ajustam a faixa e a velocidade da simulação. Multiplicadores quarter-square, baseados na identidade $XY=\frac{1}{4}[(X+Y)^2-(X-Y)^2]$, e geradores de função com diodos aproximam operações não lineares e permitem resolver equações diferenciais não lineares em tempo real.

---


## 5. Física da precisão e do ruído: por que o digital destronou o analógico

Embora o computador analógico resolva sistemas de equações diferenciais em paralelo e em tempo real $O(1)$, sua precisão física é limitada pelo ruído e pelas tolerâncias dos componentes.

### 5.1 Ruído térmico, ruído de disparo e deriva do integrador

Todo resistor $R$ a temperatura absoluta $T>0\,\text{K}$ gera ruído térmico de Johnson-Nyquist numa largura de banda $\Delta f$:

$$v_{\text{rms}}=\sqrt{4k_BTR\Delta f}$$

Há também ruído de disparo $i_{\text{rms}}=\sqrt{2eI_{\text{DC}}\Delta f}$, ruído flicker $1/f$ e deriva da tensão de offset contínua $V_{\text{os}}$. Num integrador, até um pequeno offset se acumula como $-\frac{V_{\text{os}}}{RC}t$ e pode saturar a saída; o amplificador estabilizado por chopper, introduzido por Edwin Goldberg em 1949, reduz esse problema.

### 5.2 O custo exponencial de ampliar a precisão

O número efetivo de bits (ENOB), para tensão de escala completa $V_{\max}$ e piso de ruído $v_{\text{noise}}$, é:

$$b_{\text{analog}}=\log_2\left(\frac{V_{\max}}{v_{\text{noise}}}\right)=\frac{1}{2}\log_2(\text{SNR}_{\text{power}})$$

Quatro casas decimais de precisão (erro relativo $10^{-4}$) equivalem a cerca de 13,3 bits; dez casas exigem aproximadamente 34 bits. A precisão dupla IEEE 754 usa 53 bits de mantissa e alcança cerca de 16 casas decimais. Para representar $b$ bits, a relação sinal-ruído de potência deve ser $2^{2b}$; cada bit analógico adicional exige quadruplicar a potência do sinal ou aumentar os recursos físicos de supressão do ruído. Por isso, a precisão analógica custa exponencialmente $O(2^{2b})$, enquanto a expansão digital costuma crescer linear ou polinomialmente, $O(b)$ a $O(b^2)$.

| Dimensão | Computador analógico eletrônico | Computador digital (Von Neumann) |
| :--- | :--- | :--- |
| <strong>Representação</strong> | Grandezas físicas contínuas ($V(t), I(t)$) | Palavras binárias discretas de $b$ bits |
| <strong>Integração</strong> | Integração física contínua da carga no capacitor | Aproximação numérica em passos discretos $\Delta t$ |
| <strong>Paralelismo e tempo</strong> | Paralelismo espacial; tempo real $O(1)$ em relação a $N$ | Multiplexação temporal em ALUs finitas; $O(N\sim N^3)$ |
| <strong>Precisão prática</strong> | 3–4 casas decimais (10–14 bits) | Escalável; dupla precisão de 64 bits, cerca de 16 casas |
| <strong>Custo para precisão $b$</strong> | Exponencial, $O(2^{2b})$ | Linear ou polinomial, $O(b\sim b^2)$ |
| <strong>Hardware conforme $N$</strong> | Um circuito físico por variável | A mesma ALU pode ser reutilizada |
| <strong>Reprogramação</strong> | Alteração manual dos cabos no painel | Alteração do software armazenado |

---

## 6. A era de ouro dos computadores híbridos no programa Apollo

Nas décadas de 1960 e 1970, simular em tempo real a dinâmica de voo de seis graus de liberdade (6-DoF), os atuadores e os motores exigia o paralelismo dos computadores analógicos. A navegação lunar de longo alcance, por sua vez, precisava da precisão digital para evitar o acúmulo de erros.

Os **computadores híbridos** conectavam os dois sistemas por conversores analógico-digitais (A/D) e digital-analógicos (D/A): o subsistema analógico simulava a dinâmica da nave e do motor em tempo real; o digital cuidava da navegação lunar precisa, interpolação de tabelas, lógica da missão e ajuste e calibração automáticos do circuito analógico. Sistemas EAI em centros da NASA, como Marshall e Houston, eram o núcleo físico dos simuladores do módulo lunar Apollo.

---

## 7. O renascimento no século XXI: computação analógica para IA, fotônica e física quântica

A miniaturização CMOS aproxima-se dos limites atômicos, enquanto o movimento de dados entre memória e processador consome grande parte da energia dos modelos de aprendizado profundo e de linguagem.

### 7.1 O gargalo de von Neumann e a energia da IA

Mais de 99% das operações de redes neurais profundas são multiplicações matriz-vetor:

$$y_i=\sum_{j=1}^{N}W_{ij}x_j$$

Buscar pesos na DRAM pode consumir de 100 a 1.000 vezes mais energia que a multiplicação digital. Muitos modelos também funcionam com precisão de 4–8 bits (`INT4`/`INT8`), uma faixa favorável ao cálculo analógico.

### 7.2 Computação analógica na memória e matrizes de memristores

Uma matriz de memristores armazena os pesos como condutâncias $G_{ij}=1/R_{ij}$. Ao aplicar tensões $V_j$ às linhas, a lei de Ohm gera $I_{ij}=G_{ij}V_j$ em cada cruzamento, e a lei de Kirchhoff soma as correntes nas colunas:

$$I_i=\sum_{j=1}^{N}G_{ij}V_j$$

```mermaid
flowchart TD
    subgraph Crossbar ["Matriz analógica crossbar (computação na memória)"]
        V["Vetor de entrada: tensões V₁, V₂, ..., Vₙ nas linhas"]
        G["Condutâncias Gᵢⱼ (= 1/Rᵢⱼ) armazenam pesos Wᵢⱼ"]
        O["Corrente de coluna Iᵢ = Σⱼ Gᵢⱼ Vⱼ (leis de Ohm e Kirchhoff)"]
        M["Multiplicação matriz-vetor dentro da memória"]
        V --> G --> O --> M
    end
```

### 7.3 Processadores fotônicos, chips neuromórficos e máquinas de Ising

Redes de interferômetros de Mach-Zehnder (MZI) usam a interferência da luz para multiplicações matriciais. Chips neuromórficos modelam a dinâmica neural na região subthreshold dos transistores. Neural ODEs descrevem redes com equações diferenciais contínuas, e máquinas de Ising exploram sistemas físicos para procurar soluções de otimização.

---

## 8. Conclusão: a síntese do discreto e do contínuo

A ideia do computador analógico — calcular sem contar dígitos — não é um vestígio do passado. A computação é tanto manipulação abstrata de símbolos quanto processo físico da natureza. No século XX, a humanidade escolheu a lógica digital para superar os limites de ruído e tolerância dos componentes analógicos; no século XXI, o custo energético de mover dados reacende o interesse pelo paralelismo das leis físicas.

A computação digital oferece controle lógico preciso e correção de erros; a analógica resolve álgebra linear, equações diferenciais e simulações físicas em paralelo e com baixo consumo. A integração das duas em silício e fotônica pode abrir caminho para a próxima geração de computação.