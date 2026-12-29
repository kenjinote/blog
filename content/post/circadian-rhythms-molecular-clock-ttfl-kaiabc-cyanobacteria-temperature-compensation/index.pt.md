---
title: "Por que os seres vivos mantêm um ritmo de 24 horas mesmo na escuridão total? A ciência do relógio biológico e das oscilações moleculares"
description: "Do experimento de de Mairan com a planta Mimosa pudica (1729) e do circuito de retroalimentação transcrição-tradução (CLOCK:BMAL1 e PER:CRY, Prêmio Nobel 2017) até a bifurcação de Hopf do oscilador de Goodwin-Goldbeter, o relógio proteico KaiABC das cianobactérias em tubo de ensaio e o mistério biofísico da compensação de temperatura (Q10 ≈ 1,0)."
slug: "circadian-rhythms-molecular-clock-ttfl-kaiabc-cyanobacteria-temperature-compensation"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Ciência"
tags:
  - "Chronobiology"
  - "Molecular Biology"
  - "Systems Biology"
  - "Nonlinear Dynamics"
  - "Biology"
math: true
draft: false
---

Os seres vivos perdem a noção de dia e noite quando permanecem na escuridão constante? Muitas plantas, animais e microrganismos estudados mantêm ritmos internos próximos de 24 horas quando os sinais diários habituais são removidos. Esses ritmos são chamados circadianos. Isso não significa que todas as funções de todas as espécies obedeçam ao mesmo relógio, nem que esses ritmos sejam independentes do ambiente.

A cronobiologia investiga questões fundamentais: como um ciclo pode durar muito mais do que as reações químicas que o compõem? Como ele se mantém? E por que o período de alguns relógios varia menos com a temperatura do que a velocidade de uma reação isolada? A seguir, apresentamos alguns modelos e exemplos, distinguindo observações experimentais de explicações teóricas.

---

## 1. Da dormideira no escuro às mutações em moscas-das-frutas

### 1.1 O experimento de de Mairan em 1729 e o período em livre curso $\tau$

Em 1729, o astrônomo francês Jean-Jacques d’Ortous de Mairan colocou uma dormideira (*Mimosa pudica*) no escuro e observou o movimento de suas folhas. Experimentos posteriores mostraram que alguns ritmos de plantas e outros organismos persistem sem o ciclo diário de claro e escuro. O período medido após a remoção dos sinais ambientais é chamado período em livre curso, $\tau$. Seu valor depende do organismo e das condições e não é sempre exatamente 24 horas.

### 1.2 A descoberta de Konopka e Benzer (1971): o gene *period* altera o período

No laboratório de Seymour Benzer, Ronald Konopka identificou mutações no gene *period* de moscas-das-frutas. Diferentes mutações podiam encurtar ou alongar o ritmo de atividade, ou tornar o ritmo indetectável. O trabalho forneceu forte evidência genética de uma relação entre comportamento circadiano e um gene específico. O experimento de 1971, por si só, não revelou todo o mecanismo molecular.

## 2. O ciclo de retroalimentação transcrição-tradução (TTFL) em mamíferos

### 2.1 Ciclo central: CLOCK:BMAL1 regula PER e CRY

Nas células de mamíferos, as proteínas CLOCK e BMAL1 ativam a transcrição de vários genes, entre eles *Period* (*Per*) e *Cryptochrome* (*Cry*). As proteínas PER e CRY são produzidas e depois inibem essa ativação. A produção, o transporte e a degradação das proteínas levam tempo e contribuem para a oscilação. Este é um esquema útil, não uma descrição completa de todas as espécies e tecidos.

```mermaid
flowchart LR
  A[CLOCK:BMAL1] -->|transcrição de Per e Cry| B[mRNA de PER e CRY]
  B --> C[proteínas PER e CRY]
  C --> D[complexo entra no núcleo celular]
  D --|inibe CLOCK:BMAL1| A
```

### 2.2 Síndrome familiar de fase avançada do sono (FASPS): uma alteração pode mudar o ritmo

Variantes genéticas raras em *PER2* ou em quinases relacionadas foram associadas à fase avançada do sono em algumas famílias. Esses exemplos mostram que modificações ou a estabilidade de uma proteína podem influenciar o horário e o período do relógio. Nem todos os casos de FASPS têm a mesma causa genética, e uma variante não produz necessariamente o mesmo efeito em todas as pessoas.

### 2.3 Ciclos auxiliares: REV-ERB/ROR e DBP/E4BP4 formam uma arquitetura em camadas

Fatores de transcrição conectados ao ciclo central, como REV-ERB e ROR, afetam a expressão de *Bmal1* em direções diferentes. DBP e NFIL3 (também chamado E4BP4) ajudam a regular o momento de expressão de outros genes-alvo. Esses ciclos interligados moldam o ritmo celular e a expressão gênica; não são uma simples cadeia unidirecional.

## 3. Teoria matemática dos osciladores: a retroalimentação negativa pode oscilar?

### 3.1 Limite de estabilidade em um sistema de retroalimentação com duas variáveis (argumento de Bendixson–Green)

Considere um sistema simples com a quantidade de mRNA $M$ e de proteína $P$:

$$\frac{dM}{dt}=f(P)-\gamma_M M\equiv F_1(M,P),\qquad\frac{dP}{dt}=k_sM-\gamma_P P\equiv F_2(M,P)$$

Se $f(P)$ diminui quando $P$ aumenta, há retroalimentação negativa. Nesse modelo simples:

$$\nabla\cdot\mathbf{F}=\frac{\partial F_1}{\partial M}+\frac{\partial F_2}{\partial P}=-\gamma_M-\gamma_P<0$$

Pelo teorema de Green, em uma região limitada e simplesmente conexa:

$$\iint_{\Omega}(\nabla\cdot\mathbf{F})\,dM\,dP=\oint_{\Gamma}(\mathbf{F}\cdot\mathbf{n})\,ds=0$$

Como o lado esquerdo é sempre negativo, uma órbita fechada não pode surgir nesse modelo de duas variáveis. A conclusão depende das hipóteses do modelo e não é um teorema sobre todos os sistemas biológicos de retroalimentação.

### 3.2 Oscilador de Goodwin (1965) e modelo mínimo de Goldbeter (1995)

O modelo de Goodwin representa a repressão do próprio mRNA pela proteína com uma função de Hill, introduzindo não linearidade e atraso. O modelo de Goldbeter também estuda oscilações distinguindo diferentes formas de proteínas na célula. São idealizações e não incluem todas as reações de uma célula real.

Uma relação simplificada de titulação estequiométrica para a quantidade de ativador livre é:

$$A_{\text{free}}=\frac{1}{2}\left[(A_T-I_T-K_d)+\sqrt{(A_T-I_T-K_d)^2+4A_TK_d}\right]$$

A matriz jacobiana linearizada em torno de um ponto fixo é:

$$J=\begin{pmatrix}-\gamma_M&f'(P^*)\\k_s&-\gamma_P\end{pmatrix}$$

Uma condição geral de estabilidade local é:

$$\operatorname{Tr}(J)=-(\gamma_M+\gamma_P)<0,\qquad\det(J)=\gamma_M\gamma_P-k_sf'(P^*)>0$$

### 3.3 Três condições para a instabilidade de Hopf e a “barreira do coeficiente de Hill $n>8$”

Uma forma de um modelo de Goodwin com três variáveis é:

$$\frac{dM}{dt}=\frac{v_sK_I^n}{K_I^n+P_N^n}-v_m\frac{M}{K_m+M},\quad\frac{dP_C}{dt}=k_sM-v_d\frac{P_C}{K_d+P_C}-k_1P_C+k_2P_N,\quad\frac{dP_N}{dt}=k_1P_C-k_2P_N$$

Para essa forma e suas hipóteses específicas, a equação característica pode ser reduzida a:

$$(\lambda+k)^3+g=0$$

Nesse caso, o limiar para a oscilação é:

$$\cos\left(\frac{\pi}{3}\right)=\frac{1}{2}\implies\frac{g}{k^3}\geq\sec^3\left(\frac{\pi}{3}\right)=2^3=8$$

Isso indica que o modelo requer não linearidade elevada. $n>8$ não é uma regra universal para todos os relógios biológicos; variáveis, mecanismos e escolhas de modelagem podem alterar o limiar.

## 4. Relógio proteico KaiABC em cianobactérias: oscilação sem RNA

### 4.1 O conjunto de genes `kaiABC` que mede o tempo nas cianobactérias

Nas cianobactérias, as proteínas KaiA, KaiB e KaiC estão associadas a ritmos bioquímicos diários. O estado de fosforilação de KaiC muda ao longo do tempo, enquanto KaiA e KaiB influenciam esse ciclo. Dentro da célula, esse mecanismo também se relaciona à expressão gênica e ao metabolismo.

### 4.2 O experimento de *Science* de 2005: oscilação em tubo de ensaio sem DNA nem mRNA

Em 2005, foi possível reconstituir em um tubo de ensaio um ciclo de fosforilação de KaiC próximo de um dia usando proteínas KaiA, KaiB e KaiC purificadas e ATP. O resultado demonstrou a reconstituição de um mecanismo bioquímico específico. Não demonstra que o relógio da célula viva inteira funcione apenas com esses componentes.

### 4.3 Fosforilação e dinâmica estrutural no oscilador proteico KaiABC (PTO)

A atividade ATPase de KaiC, sua fosforilação e mudanças conformacionais contribuem para o ritmo temporal. As taxas de ATPase medidas em laboratório dependem das condições e do método de ensaio. KaiABC é melhor entendido como exemplo de um oscilador com organização molecular diferente do TTFL eucariótico, e não como uma cópia dele.

```mermaid
flowchart LR
  A[KaiC: baixa fosforilação] -->|auxílio de KaiA| B[KaiC: fosforilação aumenta]
  B --> C[complexo KaiC-P]
  C -->|KaiB se liga a KaiA| D[fosforilação diminui]
  D --> A
```

## 5. Estabilidade das escalas de tempo: o enigma da compensação de temperatura ($Q_{10}\approx1.0$)

### 5.1 O paradoxo da lei de Arrhenius: por que o relógio não acelera como uma reação química comum?

O aumento da temperatura geralmente eleva a velocidade de uma reação química isolada. A equação de Arrhenius expressa essa relação:

$$k(T)=A\exp\left(-\frac{E_a}{RT}\right)$$

Para um aumento de 10 graus:

$$Q_{10}=\frac{k(T+10)}{k(T)}=\exp\left(\frac{10E_a}{RT(T+10)}\right)$$

Por exemplo, com $E_a=60\,\mathrm{kJ/mol}$ e temperatura próxima de 300 K:

$$Q_{10}\approx\exp\left(\frac{10\times60{,}000}{8.314\times300\times310}\right)\approx e^{0.78}\approx2.2$$

Os valores variam entre reações; 2 a 3 é apenas uma faixa aproximada comum, não um valor fixo para todos os processos biológicos.

Para o período do relógio, usa-se:

$$Q_{10}^{(\tau)}=\frac{\tau(T)}{\tau(T+10^\circ\text{C})}\approx0.95\text{–}1.05\quad(\text{próximo de }1.0)$$

### 5.2 Adaptação em nível de sistema: a ideia de coeficientes de controle de Peter Ruoff (1992)

Peter Ruoff propôs que os efeitos de temperatura de processos que encurtam e alongam o período podem se compensar. Se $k_i$ é a velocidade de um processo e $C_i^\tau$ seu coeficiente de controle do período:

$$\frac{d\ln\tau}{dT}=\sum_{i=1}^{N}\left(\frac{\partial\ln\tau}{\partial\ln k_i}\right)\frac{d\ln k_i}{dT}=\frac{1}{RT^2}\sum_{i=1}^{N}C_i^\tau E_{a,i}$$

A definição é:

$$C_i^\tau\equiv\frac{\partial\ln\tau}{\partial\ln k_i}=\frac{k_i}{\tau}\frac{\partial\tau}{\partial k_i}$$

Em alguns modelos, a soma dos coeficientes de controle é:

$$\sum_{i=1}^{N}C_i^\tau=-1$$

Quando as contribuições dos processos têm sinais opostos, seu efeito total pode se aproximar de zero:

$$\sum_{i=1}^{N}C_i^\tau E_{a,i}=\sum_{i\in\text{processos que encurtam o período}}|C_i^\tau|(-E_{a,i})+\sum_{j\in\text{processos que alongam o período}}C_j^\tau E_{a,j}\approx0$$

Essa é uma explicação baseada em modelo; por si só, não comprova o mecanismo biológico da compensação em cada espécie.

### 5.3 Comparação em nível molecular: CK1δ/ε e temperatura da ATPase KaiC

No relógio dos mamíferos, a fosforilação de PER por CK1δ/ε está relacionada à estabilidade da proteína e ao período do relógio. A atividade ATPase de KaiC foi medida no contexto do sistema circadiano de cianobactérias. Diferentes processos proteicos têm dependências térmicas distintas; a compensação do período pode emergir da interação entre vários processos, e não de uma única enzima em todos os organismos.

## 6. Sinais de luz, núcleo supraquiasmático (SCN) e sincronização neural

### 6.1 Por que o período interno humano não é “exatamente 24 horas”? Curva de resposta de fase (PRC) e melanopsina

O período interno humano varia entre pessoas e conforme o método de estudo. Um estudo conhecido em condições controladas mediu uma média de cerca de 24,18 horas; esse não é um valor fixo para todos. Células ganglionares da retina sensíveis à luz transmitem informações, por meio da melanopsina, ao relógio cerebral. A luz pode adiantar ou atrasar a fase conforme o horário de exposição; esse padrão é descrito pela curva de resposta de fase (PRC).

### 6.2 Cerca de 20 mil neurônios no SCN e o “relógio integrado”

O SCN é uma região do hipotálamo com neurônios interconectados. As células apresentam oscilações próprias, e os sinais entre elas podem sincronizar o ritmo coletivo. A estimativa de cerca de 20 mil células não é uma contagem universal exata para seres humanos; depende da espécie e do método. O SCN também não é o único relógio do corpo: outros tecidos têm relógios locais.

### 6.3 A fronteira da cronomedicina e da cronoterapia

A cronomedicina estuda a relação entre o tempo biológico, a saúde e o tratamento. Algumas bulas incluem recomendações de horário, e estudos clínicos avaliaram o momento de administração de terapias. Um estudo observacional de centro único sobre melanoma encontrou associação entre o horário de certos inibidores de checkpoint imunológico e a sobrevida, mas não demonstrou causalidade. Um ensaio randomizado de fase III, também de centro único, publicado em 2026 comparou dois horários de quimioimunoterapia para câncer de pulmão avançado; o resultado se limita àquele contexto terapêutico. Esses dados não estabelecem uma regra para todos os cânceres ou medicamentos. As decisões devem ser tomadas com a equipe médica.

## 7. Conclusão: relógios moleculares em interação com o ambiente

Os relógios circadianos mostram como redes de genes e proteínas podem gerar ritmos e se sincronizar com a luz e outros sinais ambientais. TTFL e KaiABC ilustram arquiteturas distintas de oscilador. A compensação de temperatura pode emergir da interação de vários processos. Os detalhes dependem da espécie, do tecido e das condições experimentais; resultados de laboratório devem ser distinguidos de evidências clínicas.

## Referências

- [Reconstituição *in vitro* da fosforilação de KaiC, *Science* (2005)](https://pubmed.ncbi.nlm.nih.gov/15831759/)
- [Atividade ATPase de KaiC e relógio cianobacteriano (2007)](https://pmc.ncbi.nlm.nih.gov/articles/PMC2042214/)
- [Fosforilação associada à CK1ε/δ e período circadiano de mamíferos (2009)](https://sys-pharm.m.u-tokyo.ac.jp/pdf/Isojima_2009.pdf)
- [Período intrínseco humano em condições controladas (Czeisler et al., 1999)](https://pubmed.ncbi.nlm.nih.gov/10381883/)
- [Estudo observacional sobre horário de imunoterapia para melanoma (2021)](https://pubmed.ncbi.nlm.nih.gov/34780711/)
- [Ensaio randomizado de quimioimunoterapia em NSCLC avançado (2026)](https://pubmed.ncbi.nlm.nih.gov/41629425/)
