---
title: "Microscopia eletrônica (TEM/SEM): formação de imagem, resolução e limites"
description: "Da onda de de Broglie às lentes eletrônicas, SEM, TEM, STEM e Cryo-EM: princípios de formação de imagem, resolução e limites práticos da microscopia eletrônica."
slug: "electron-microscopy-tem-sem-imaging-physics"
date: "2026-10-03T05:00:00+09:00"
categories: ["engineering", "physics"]
tags: ["microscopy", "electron-microscopy", "nanotechnology", "quantum-physics"]
image: "eyecatch.jpg"
---

# Introdução: estudar estruturas microscópicas com microscopia eletrônica

A microscopia óptica é útil para estudar células e muitas estruturas pequenas, mas sua resolução depende do comprimento de onda da luz, da abertura numérica e do método de imagem. O microscópio eletrônico usa o pequeno comprimento de onda de de Broglie dos elétrons; esse comprimento, porém, não determina sozinho a resolução prática. Aberrações das lentes, fonte, espessura e estabilidade da amostra, detector e processamento também influenciam o resultado.

Neste artigo, explicamos os princípios de SEM, TEM e STEM, as fontes de elétrons e lentes eletromagnéticas, além do papel dos corretores de aberração e da Cryo-EM. A observação de estruturas em escala atômica depende das condições da amostra e do instrumento; não é uma capacidade universal de todo microscópio eletrônico.

## Capítulo 1: O Limite dos Microscópios Ópticos e o Salto de de Broglie: O Início da Natureza Ondulatória e da Mecânica Quântica

### 1.1 Limite de Difração de Abbe: Restrições Físicas da Natureza Ondulatória da Luz e da Frequência Espacial
Na imagem óptica, por trás do ato humano de "ver um objeto", existe um processo de transformação espacial de Fourier onde as frentes de onda da luz dispersas e difratadas pelo objeto são reconstruídas usando um sistema de lentes. O físico alemão Ernst Abbe formulou o mecanismo de formação de imagem dos microscópios como um fenômeno de difração em 1873. Quando uma onda plana de comprimento de onda $\lambda$ incide sobre um objeto (por exemplo, uma grade de difração com período $d$), a luz é difratada em vários ângulos $\theta$. A condição mínima para a formação de uma imagem é que, além da onda de ordem 0 que viaja em linha reta, pelo menos a onda difratada de 1ª ordem seja capturada pela pupila (abertura) da lente objetiva, causando interferência.

Na equação básica de difração $d \sin \theta = n\lambda$, considerando a difração de 1ª ordem ($n=1$), a resolução é determinada pelo ângulo máximo que a lente pode capturar (relacionado à abertura numérica $NA = n \sin \theta$). A fórmula do limite de difração de Abbe é a seguinte:

$$ d = \frac{\lambda}{2NA} $$

Aqui, $d$ é a resolução (a distância mínima para distinguir dois pontos), $\lambda$ é o comprimento de onda da luz utilizada, e $NA$ é a abertura numérica (Numerical Aperture) da lente objetiva. Mais estritamente, como o raio do disco de Airy de uma abertura circular baseado no critério de Rayleigh (Rayleigh criterion), a resolução $\delta$ é expressa como $\delta = 0.61 \frac{\lambda}{NA}$. Em ambas as formulações, o limite é proporcional ao comprimento de onda $\lambda$ e inversamente proporcional à abertura numérica $NA$, indicando uma lei absoluta da natureza.

No ar comum (índice de refração $n \approx 1$), $NA$ é inferior a 1; cerca de 1,4 é um limite superior indicativo para imersão em óleo. Substituir 400 nm e $NA=1{,}4$ em $d=\lambda/(2NA)$ resulta em aproximadamente 143 nm; o critério de Rayleigh $0{,}61\lambda/NA$ resulta em cerca de 174 nm. São estimativas baseadas em definições diferentes de resolução; 200 nm não é o resultado para esses valores. O tamanho dos vírus varia, e sua detecção óptica também depende de coloração, marcação e método. O pequeno comprimento de onda do elétron, por si só, não determina a resolução prática: aberrações, fonte, amostra, detector e processamento também impõem limites.

### 1.2 Onda de Matéria de de Broglie e a Abordagem da Mecânica Quântica
A chave para romper essa barreira desesperadora veio de uma direção completamente inesperada. Em 1924, o físico francês Louis de Broglie propôs a hipótese da "onda de matéria (onda de de Broglie)", argumentando que, se a luz possui a dualidade de onda e partícula, as partículas de matéria com massa, como os elétrons, também deveriam ter natureza ondulatória. Da analogia da hipótese dos quanta de luz de Einstein $E = h\nu$ e a teoria da relatividade especial $E = mc^2$, o comprimento de onda da onda de de Broglie $\lambda$ é inversamente proporcional ao momento da partícula $p$ (produto da massa $m$ e velocidade $v$), e é expresso usando a constante de Planck $h$ da seguinte maneira:

$$ \lambda = \frac{h}{p} = \frac{h}{mv} $$

Quando um elétron é acelerado num campo elétrico com uma diferença de potencial $V$ (tensão de aceleração), a energia cinética $E_k$ obtida pelo elétron é $E_k = eV$, onde $e$ é a carga do elétron. No domínio não-relativístico, a relação entre a energia cinética e o momento é $E_k = \frac{p^2}{2m}$, logo o momento $p$ é $p = \sqrt{2meV}$. Substituindo isto na fórmula do comprimento de onda de de Broglie, o comprimento de onda do elétron pode ser calculado como a seguir:

$$ \lambda = \frac{h}{\sqrt{2meV}} $$

### 1.3 Derivação Rigorosa da Tensão de Aceleração com Correção Relativística e do Comprimento de Onda do Elétron
Nos microscópios eletrônicos de transmissão (TEM) reais, são utilizadas tensões de aceleração extremamente altas, de dezenas de kV a milhares de kV. Por exemplo, a velocidade de um elétron acelerado por 200 kV atinge cerca de 70% da velocidade da luz, e a 300 kV, atinge cerca de 78% da velocidade da luz. Nessa região de ultra-alta velocidade, o efeito do aumento da massa devido à teoria da relatividade especial (fator de Lorentz $\gamma = \frac{1}{\sqrt{1 - v^2/c^2}}$) não pode ser ignorado, e as equações da mecânica clássica causam erros graves.

A energia total $E$ é expressa como a soma da energia cinética $E_k$ e a energia de massa de repouso $m_0 c^2$.
$$ E = E_k + m_0 c^2 = eV + m_0 c^2 $$

Por outro lado, a equação da relação entre a energia relativística e o momento $p$ é dada por:
$$ E^2 = (pc)^2 + (m_0 c^2)^2 $$

Eliminando a energia $E$ dessas duas equações, resolvemos para o momento $p$:
$$ (eV + m_0 c^2)^2 = (pc)^2 + (m_0 c^2)^2 $$
$$ (eV)^2 + 2eV m_0 c^2 + (m_0 c^2)^2 = (pc)^2 + (m_0 c^2)^2 $$
$$ (pc)^2 = (eV)^2 + 2eV m_0 c^2 $$
$$ p = \frac{1}{c} \sqrt{(eV)^2 + 2eV m_0 c^2} = \sqrt{2m_0 eV \left(1 + \frac{eV}{2m_0 c^2}\right)} $$

Substituindo este momento relativístico $p$ na fórmula de de Broglie $\lambda = \frac{h}{p}$, derivamos a fórmula do comprimento de onda do feixe de elétrons com correção relativística.
$$ \lambda = \frac{h}{\sqrt{2m_0 eV \left(1 + \frac{eV}{2m_0 c^2}\right)}} $$

Substituindo cada constante física (constante de Planck $h \approx 6.626 \times 10^{-34} \text{ J s}$, massa de repouso do elétron $m_0 \approx 9.109 \times 10^{-31} \text{ kg}$, carga elementar $e \approx 1.602 \times 10^{-19} \text{ C}$, velocidade da luz $c \approx 2.998 \times 10^8 \text{ m/s}$) e reorganizando, o comprimento de onda $\lambda$ [nm] para a tensão de aceleração $V$ [volts] pode ser calculado aproximadamente da seguinte maneira:

$$ \lambda \approx \frac{1.226}{\sqrt{V \left(1 + 0.978 \times 10^{-6} V\right)}} \text{ [nm]} $$

Um comprimento de onda eletrônico muito menor que os espaçamentos atômicos típicos permite imagens de alta resolução, mas não significa, por si só, que os átomos possam ser resolvidos ou vistos. A resolução prática depende também das aberrações, da espessura e estabilidade da amostra, dos danos do feixe, do detector e do modo de aquisição.


## Capítulo 2: A Física dos Canhões e Fontes de Feixe de Elétrons: Como Criar a Onda Perfeita

Nos microscópios eletrônicos que alcançam resolução ultra-alta, torna-se fatalmente importante "quão brilhante, com comprimento de onda uniforme e quão fino pode ser criado o feixe de elétrons". Para avaliar o desempenho das fontes de feixe de elétrons (fontes de luz), os três indicadores físicos a seguir têm um significado extremamente importante.

1. **Brilho (Brightness, $\beta$)**
O brilho é definido como a densidade de corrente por unidade de área e por unidade de ângulo sólido. Ao focar o feixe no sistema de lentes de condensação, de acordo com o teorema de Liouville (lei de conservação de volume no espaço de fase), o brilho se torna um invariante conservado num sistema de lentes ideal.
$$ \beta = \frac{I}{\pi r^2 \cdot \pi \alpha^2} = \frac{J}{\pi \alpha^2} $$
(Aqui $I$ é a corrente do feixe, $r$ é o raio efetivo da fonte, $\alpha$ é o semi-ângulo de abertura do feixe, $J$ é a densidade de corrente)
No STEM e SEM de alta resolução, como é necessário obter quantidade de sinal suficiente (grande $I$) com uma microssonda ($r$ é mínimo), o brilho da própria fonte dita diretamente o desempenho.

2. **Espalhamento de Energia (Energy spread, $\Delta E$)**
Os elétrons emitidos pelo canhão de elétrons não têm uma energia única, mas sim uma distribuição de energia devido às características da energia térmica ou do efeito túnel. Se essa dispersão $\Delta E$ for grande, isso causará a aberração cromática (Chromatic Aberration) das lentes eletromagnéticas descritas mais adiante, deteriorando significativamente a resolução.

3. **Coerência Espacial (Spatial coherence)**
Quanto menor o tamanho da fonte, maior a interferência espacial (coerência). No TEM de alta resolução (HRTEM) e na holografia de elétrons, para formar padrões de interferência claros das ondas de elétrons, uma fonte de elétrons com alta coerência espacial (próxima a uma fonte pontual) é indispensável.

Os mecanismos dos "canhões de elétrons" que emitem elétrons no vácuo são amplamente divididos em dois tipos: "tipo de emissão termiônica" e "tipo de emissão de campo", dependendo de como os elétrons superam a barreira de potencial chamada função de trabalho do material.

### 2.1 Limites do Tipo de Emissão Termiônica (Thermionic Emission)
Quando o material é aquecido a altas temperaturas, os elétrons próximos ao nível de Fermi adquirem alta energia térmica $kT$ ($k$ é a constante de Boltzmann, $T$ é a temperatura absoluta). Quando essa energia excede a função de trabalho (Work function, $\Phi$) do material, os elétrons podem escapar para o vácuo. Isso é chamado de efeito Richardson-Dushman (Richardson-Dushman effect), e a densidade de corrente emitida $J$ é descrita pela seguinte equação:

$$ J = A T^2 \exp\left( -\frac{\Phi}{kT} \right) $$
Aqui $A$ é a constante de Richardson (cerca de $1.2 \times 10^6 \text{ A/m}^2\text{K}^2$).

Nos primeiros microscópios eletrônicos, eram utilizados filamentos de tungstênio (W) em forma de grampo. O tungstênio tem um alto ponto de fusão (cerca de 3400 K) e é usado aquecido a cerca de 2800 K, mas como a função de trabalho é alta (cerca de 4.5 eV), temperaturas ultra-altas eram necessárias para obter corrente suficiente. Como resultado, a dispersão da energia térmica possuída pelos elétrons se torna diretamente o espalhamento de energia do feixe de elétrons, tendo uma grande propagação de cerca de 1.5 a 3.0 eV.
O que melhorou isso foi o monocristal de hexaboreto de lantânio (LaB6). Como o LaB6 tem uma função de trabalho significativamente menor, cerca de 2.4 eV, ele pode atingir um brilho superior a 10 vezes o do tungstênio ($10^6 \text{ A/cm}^2\cdot\text{sr}$) a uma temperatura mais baixa (cerca de 1800 K). No entanto, como o tipo de emissão termiônica tem inerentemente um grande diâmetro de crossover (tamanho virtual da fonte) de dezenas de $\mu\text{m}$ e uma baixa coerência espacial, é insuficiente para a ultramicroimagem em escala nanométrica.

### 2.2 O Avanço da Mecânica Quântica do Canhão de Emissão de Campo (Field Emission Gun: FEG)
O que melhorou drasticamente o brilho, a monocromaticidade da energia e a coerência espacial ao mesmo tempo foi o canhão de elétrons de emissão de campo (FEG), que utiliza o efeito de tunelamento quântico.
A ponta de um monocristal de tungstênio extremamente afiado com um raio de curvatura de vários nm a dezenas de nm (chip) é mantida em um potencial altamente negativo em relação ao ânodo, e um forte campo elétrico (da ordem de $10^9 \text{ V/m}$) é aplicado. Então, a barreira de potencial da superfície torna-se extremamente fina e, os elétrons são emitidos diretamente no vácuo pelo efeito de tunelamento quântico, sem a necessidade de pegar emprestada energia térmica. Isso é chamado de efeito Fowler-Nordheim.

Existem principalmente dois métodos para o tipo de emissão de campo:

**① Emissão de Campo de Cátodo Frio (Cold FEG, C-FEG)**
Os elétrons são extraídos apenas por um campo elétrico forte, mantendo o chip à temperatura ambiente. Como a energia dos elétrons é limitada a uma região extremamente estreita em torno do nível de Fermi, o espalhamento de energia é surpreendentemente estreito (cerca de 0.25 a 0.3 eV), e os efeitos da aberração cromática podem ser minimizados. Além disso, como o tamanho da fonte é minúsculo (alguns nm), possui brilho ultra-alto (mais de $10^8 \text{ A/cm}^2\cdot\text{sr}$) e altíssima coerência espacial. Devido a essas características, é ideal para a holografia de elétrons e o STEM de altíssima resolução que utiliza microssondas. No entanto, quando moléculas de gás residual aderem à ponta do chip, a função de trabalho muda e a corrente de emissão torna-se instável; portanto, há uma dificuldade operacional de que o ultra-alto vácuo (na faixa de $10^{-9}$ Pa) e *flashing* periódico (limpeza da superfície por aquecimento instantâneo) sejam indispensáveis.

**② Tipo Schottky (Schottky FEG, Emissão de Campo Térmico)**
O revestimento da superfície do chip monocristalino de tungstênio (100) com óxido de zircônio (ZrO2) reduz significativamente a função de trabalho (cerca de 2.7 eV). Em seguida, o chip é aquecido a cerca de 1800 K e, ao mesmo tempo, um forte campo elétrico é aplicado para extrair elétrons. Isso não é estritamente um efeito de túnel, mas sim uma extensão da emissão termiônica utilizando o "efeito Schottky" onde a função de trabalho parece diminuir devido ao campo elétrico.
Embora o espalhamento de energia seja ligeiramente maior que o C-FEG (cerca de 0.7 eV), como a ponta é continuamente aquecida, a adsorção de gases residuais é evitada e a corrente de emissão permanece extremamente estável por longos períodos. Além disso, como a corrente total que pode ser emitida de uma vez é grande, é amplamente difundido mundialmente como a fonte de luz principal para recursos de análise como o EDS (espectroscopia de raios X por dispersão em energia) e o EELS (espectroscopia de perda de energia de elétrons), bem como para o SEM/TEM de alta resolução altamente versáteis.


## Capítulo 3: A Óptica de Formação de Imagem das Lentes Eletromagnéticas e a Barreira das Aberrações: O Desesperador Teorema de Scherzer

Assim como a refração da luz pelas lentes de vidro, o papel de dobrar o feixe de elétrons para formar uma imagem é desempenhado pelas "lentes eletromagnéticas (Electromagnetic Lens)". Na óptica eletrônica, existem lentes eletrostáticas que utilizam campos elétricos estáticos e lentes magnéticas que utilizam campos magnéticos, mas nas lentes objetivas e condensadoras dos microscópios eletrônicos, são utilizadas principalmente as lentes magnéticas, que têm poucas aberrações e possuem um poder de foco extremamente poderoso (distância focal curta).

### 3.1 O Controle das Órbitas Eletrônicas pela Força de Lorentz e a Derivação da Distância Focal
A estrutura básica de uma lente magnética é uma bobina de fio de cobre (solenoide) recoberta com um material magnético macio como ferro puro (*pole piece* ou peça polar). Um vão (gap) de alguns milímetros é deixado perto do eixo óptico na peça polar, e quando uma corrente contínua flui pela bobina, um poderoso campo magnético de vazamento assimétrico em torno do eixo $B_z$ é formado ao longo do eixo óptico (eixo Z). Nas lentes objetivas de maior desempenho, um campo magnético intenso de 2 a 3 Tesla se concentra no gap.

Quando um elétron (carga $-e$, velocidade $\mathbf{v}$) entra nesse campo magnético $\mathbf{B}$, ele sofre a força de Lorentz $\mathbf{F} = -e(\mathbf{v} \times \mathbf{B})$ de acordo com a regra da mão esquerda de Fleming.
Um elétron que entra num ângulo pequeno em relação ao eixo óptico tem um componente de velocidade na direção do eixo óptico $v_z$ e um componente de velocidade na direção radial $v_r$.
1. Perto da entrada da lente, a velocidade radial do elétron $v_r$ e o campo magnético radial vazante $B_r$ interagem, gerando uma força na direção azimutal (direção $\theta$). Com isso, o elétron começa a girar em espiral ao redor do eixo óptico (velocidade de rotação $v_\theta$).
2. Em seguida, essa velocidade de rotação $v_\theta$ interage com o poderoso campo magnético axial $B_z$ no centro da lente, gerando uma força centrípeta (força de convergência) $F_r = -e v_\theta B_z$ que puxa constantemente o elétron de volta em direção ao eixo óptico.

Ao resolver a equação de movimento usando a aproximação paraxial (Paraxial approximation), onde as órbitas dos elétrons estão próximas ao eixo óptico, a distância focal $f$ de uma lente fina é derivada da seguinte maneira:

$$ \frac{1}{f} = \frac{e}{8m_0 V_r} \int_{-\infty}^{\infty} B_z^2(z) dz $$

Aqui, $V_r$ é a tensão de aceleração com correção relativística ($V_r = V(1 + \frac{eV}{2m_0 c^2})$).
Existe uma consequência física extremamente importante que pode ser lida dessa fórmula matemática. Como o campo magnético $B_z$ dentro da integral é elevado ao quadrado, mesmo que o sentido da corrente da bobina seja invertido e a direção do campo magnético seja revertida, o valor da integral será sempre positivo. Em outras palavras, lentes eletromagnéticas com simetria axial só podem agir "sempre como lentes convexas (lentes convergentes)". É fundamentalmente impossível criar lentes côncavas (lentes divergentes) como as vistas nas lentes ópticas.

### 3.2 Classificação das Aberrações Geométricas e as Aberrações Esférica e Cromática
Semelhante às lentes ópticas, as lentes eletromagnéticas não podem alcançar uma formação de imagem pontual ideal e sempre são acompanhadas de "aberrações (Aberration)". As principais aberrações incluem o seguinte:

**Aberração Esférica (Spherical Aberration, $C_s$)**
É o fenômeno no qual os elétrons que entram na lente distantes do eixo óptico (elétrons com um grande ângulo de incidência) são dobrados mais fortemente do que os elétrons próximos ao eixo óptico e se concentram antes do foco ideal. O raio do círculo de confusão $\Delta r_s$ no plano focal aumenta exponencialmente na proporção do cubo do ângulo de incidência $\alpha$.
$$ \Delta r_s = C_s \alpha^3 $$
O coeficiente de aberração esférica $C_s$ geralmente tem um valor comparável à distância focal $f$ da lente (alguns mm). Para melhorar a resolução tentando encurtar o comprimento de onda, é necessário aumentar o ângulo de abertura $\alpha$, mas quando $\alpha$ é aumentado, enfrenta-se o dilema do aumento explosivo da aberração esférica.

**Aberração Cromática (Chromatic Aberration, $C_c$)**
Como mencionado no capítulo anterior, devido à dispersão de energia $\Delta E$ da fonte de elétrons, a flutuação da tensão de aceleração $\Delta V$, e a flutuação da corrente da lente $\Delta I$, o momento (comprimento de onda) dos elétrons sofre variações. Elétrons de menor energia (mais lentos) são fortemente curvados, enquanto elétrons de maior energia (mais rápidos) são fracamente curvados, causando desvios na distância focal.
$$ \Delta r_c = C_c \alpha \sqrt{\left(\frac{\Delta V}{V}\right)^2 + \left(\frac{2\Delta I}{I}\right)^2 + \left(\frac{\Delta E}{E}\right)^2} $$

### 3.3 Teorema de Scherzer e seu escopo

O resultado de Scherzer se aplica a uma classe restrita de lentes eletrônicas: campos eletromagnéticos estáticos e com simetria rotacional, sem carga espacial. Nessa classe, os coeficientes de aberração esférica e cromática são positivos. O teorema não proíbe sistemas corretivos que empregam campos multipolares adicionais ou outras simetrias. Corretores podem compensar aberrações, mas a resolução prática ainda depende da fonte, do alinhamento, da amostra, do detector e do método de medição.

## Capítulo 4: Princípio de Funcionamento do Microscópio Eletrônico de Varredura (SEM) e a Observação de Superfícies

Os microscópios eletrônicos são amplamente divididos em SEM (Scanning Electron Microscope), que observa as estruturas das superfícies dos materiais, e TEM (Transmission Electron Microscope), que transmite através deles para observar os seus interiores. Aqui vamos primeiro explicar a física e os mecanismos de extração de informações do SEM, que é o mais amplamente difundido desde a ciência dos materiais até a biologia e a indústria de semicondutores.

O princípio de formação de imagens do SEM consiste em varrer bidimensionalmente (direções X-Y) a superfície da amostra com um feixe de elétrons muito finamente focado (diâmetro da sonda: de alguns nm a dezenas de nm), detectar os vários sinais gerados pela interação entre os elétrons e o material, e visualizar isso sincronizando a intensidade com o brilho dos pixels correspondentes no monitor (display). A "ampliação $M$" do SEM é determinada apenas pela relação entre a largura da varredura no monitor $W_d$ e a largura real da varredura do feixe de elétrons na amostra $W_s$ ($M = W_d / W_s$). Ou seja, difere fundamentalmente do conceito do TEM, que amplia uma imagem real com lentes.

### 4.1 Volume de interação entre elétrons e matéria
Ao entrar em um sólido, os elétrons primários produzem sinais por espalhamento elástico e inelástico em um volume de interação. Seu tamanho e formato dependem da tensão de aceleração, da composição, da densidade e da geometria; não existe uma profundidade máxima única válida para todas as amostras. Diferentes sinais podem vir de diferentes profundidades desse volume.

### 4.2 Elétrons secundários e contraste topográfico
Elétrons secundários são elétrons de baixa energia produzidos principalmente por interações inelásticas. Apenas os gerados perto da superfície conseguem escapar e chegar ao detector. O rendimento e o sinal medido dependem da inclinação da superfície, das bordas, da composição, das condições do feixe e da geometria do detector; não podem ser descritos por uma única relação angular simples. Em bordas e superfícies inclinadas, as direções de escape e coleta mudam, gerando contraste topográfico no SEM. O brilho não é simplesmente uma sombra óptica, por isso a geometria do detector deve ser considerada na interpretação.

### 4.3 Elétrons retroespalhados e contraste de composição
Elétrons retroespalhados são elétrons incidentes que deixam a amostra após espalhamento elástico, mantendo energia relativamente alta. Seu rendimento geralmente aumenta com o número atômico médio; em condições adequadas de detecção, regiões com elementos mais pesados costumam aparecer mais brilhantes. Porém, o contraste também depende da direção do detector, da forma da superfície, da orientação cristalina, da tensão de aceleração e da composição da amostra. Uma imagem BSE não é um mapa simples de composição. EDS ou outra análise pode ser necessária para identificar ou estimar a quantidade de elementos.

### 4.4 Raios X característicos e análise EDS
Quando o feixe remove um elétron de uma camada interna, um elétron de uma camada de maior energia pode preencher a vacância e emitir um raio X com energia característica do elemento. Um espectrômetro de raios X por dispersão de energia (EDS) mede a energia desses fótons e pode identificar elementos. Com padrões, calibração e modelos adequados, também é possível estimar concentrações. A varredura do feixe pode gerar mapas elementares; a resolução espacial depende do volume de interação e das condições de medição.

## Capítulo 5: O Ápice do Microscópio Eletrônico de Transmissão (TEM) e STEM: A Interferência de Ondas e a Matemática da Fase

O SEM usa principalmente sinais emitidos pela superfície, enquanto o TEM usa elétrons transmitidos e espalhados por uma amostra fina. A espessura adequada depende do material, da tensão de aceleração e do objetivo; não há um limite universal de algumas dezenas de nanômetros. FIB e polimento iônico são métodos de preparação.### 5.1 Imagens de campo claro e campo escuro

No TEM, o feixe que atravessa a amostra forma primeiro um padrão de difração no plano focal posterior da lente objetiva e depois é recombinado no plano da imagem para formar uma imagem ampliada. Ao inserir uma abertura objetiva no plano focal posterior e selecionar feixes específicos, obtém-se contraste baseado na difração.

- **Campo claro (BF):** em geral, a abertura seleciona principalmente o feixe transmitido, embora elétrons espalhados em ângulos baixos também possam passar conforme a abertura e as condições. O sinal varia com a espessura, a composição e as condições de difração; uma região escura pode ter diferentes causas.
- **Campo escuro (DF):** a abertura exclui o feixe transmitido e forma a imagem com um feixe difratado selecionado. Regiões cristalinas que satisfazem a condição de difração podem aparecer claras, mas o fundo não é necessariamente preto. A interpretação de defeitos e deformações deve considerar orientação cristalina, condição de difração e espessura da amostra.

### 5.2 TEM de Alta Resolução (HRTEM) e a Matemática da Função de Transferência de Contraste (CTF)
O HRTEM pode transferir informações na escala da rede cristalina sob condições adequadas; a imagem não deve ser interpretada automaticamente como um mapa direto das posições atômicas.

O que resolve isso é a combinação requintada da aberração esférica da lente objetiva $C_s$ e do montante do desfoque intencional (defocus) $\Delta f$. A aberração e o desfoque da lente aplicam artificialmente um deslocamento de fase $\chi(k)$ à frequência espacial $k$ (o recíproco do comprimento de onda espacial, $k = 1/d$) das ondas dos elétrons. A fórmula matemática que descreve essa propriedade de modulação de fase é a "Função de Transferência de Contraste (Contrast Transfer Function: CTF)".

A função de mudança de fase da CTF $\chi(k)$ é rigorosamente dada pela equação abaixo:
$$ \chi(k) = \pi \Delta f \lambda k^2 + \frac{1}{2} \pi C_s \lambda^3 k^4 $$

O componente de contraste da intensidade da imagem criado pela interferência da onda transmitida com as ondas espalhadas é proporcional ao componente do seno dessa mudança de fase, $\sin(\chi(k))$. Em outras palavras, na banda de frequência espacial onde $\sin(\chi(k)) \approx \pm 1$, a diferença de fase se transforma em diferença de amplitude, e um alto contraste é obtido.
O termo para o desfoque $\Delta f$ e a aberração esférica $C_s$ podem ser definidos de modo que os sinais se oponham (por exemplo, assumir sub-foco $\Delta f < 0$ para $C_s > 0$), e existe uma condição de desfoque ideal onde a CTF mantém uma mudança de fase constante em uma ampla banda de frequências espaciais ($\sin(\chi(k)) \approx -1$). Isto é chamado de "desfoque de Scherzer (Scherzer defocus)" e é dado pela seguinte equação:

$$ \Delta f_S = -1.2 \sqrt{C_s \lambda} $$

Esta aproximação é uma referência idealizada para uma amostra de fase fraca sem correção de aberração. A CTF real também depende de fatores como coerência parcial e características do detector; a convenção de sinais pode variar entre referências e instrumentos. A resolução de Scherzer é uma estimativa, e a interpretação das franjas da rede deve considerar a amostra, sua orientação e espessura e as condições de imagem. A imagem não é automaticamente um mapa direto das posições reais dos átomos.

### 5.3 Microscópio Eletrônico de Transmissão de Varredura (STEM) e o Contraste Z por HAADF
Na STEM, uma sonda de elétrons focalizada percorre uma amostra fina e os elétrons transmitidos e espalhados formam a imagem. O modo HAADF coleta elétrons espalhados em ângulos altos dentro da faixa angular do detector anular. O espalhamento elástico de alto ângulo e o espalhamento difuso térmico contribuem para o sinal; dependendo das condições, a intensidade varia aproximadamente como $Z^{1.5}$ a $Z^2$. A imagem não é um contraste Z puro: espessura e orientação cristalina da amostra, alinhamento do feixe e ângulos do detector também influem. O HAADF é menos sensível a elementos leves e, sozinho, não garante a detecção de hidrogênio ou lítio; outros modos STEM ou espectroscopia podem ser necessários.

## Capítulo 6: Correção de aberrações e Cryo-EM

### 6.1 Realização do Corretor de Aberração Esférica (Cs Corrector) Usando Lentes Multipolo
Pelo teorema de Scherzer, descrito no Capítulo 3, foi considerado impossível corrigir a aberração esférica $C_s$ somente com lentes de campos magnéticos com simetria rotacional. Para romper essa limitação física, a única saída seria o desenvolvimento engenhoso de um campo eletromagnético sem simetria de rotação, criando artificialmente uma "aberração esférica negativa" e forçando-a a compensar a aberração esférica positiva da lente objetiva.
Entretanto, essa proeza precisava de tecnologia de usinagem de altíssima precisão e tecnologia de computador capaz de operar com independência e extrema estabilidade dezenas de eletroímãs, algo que ficou conhecido por bastante tempo como "um desafio ao impossível".

No final dos anos de 1990, baseados no desenho teórico de Harald Rose, pesquisadores como Maximilian Haider e Knut Urban conseguiram finalmente o sucesso de uso prático do "Corretor de Aberração Esférica (Cs Corrector)", utilizando lentes multipolo.
No corretor do tipo Rose-Haider mais padrão, arranjam-se sequencialmente duas lentes hexapolo, contendo lentes de transferência pelo meio. A primeira lente hexapolo distorce de forma drástica a órbita dos elétrons em relação ao eixo óptico em um estado de simetria tripla (formato de triângulo). A segunda lente hexapolo cancela totalmente essa distorção de simetria tripla para recriar as órbitas perfeitamente redondas originais, mas durante esse processo contínuo de "distorcer e retomar", o desenho das lentes é matematicamente estruturado para gerar um efeito secundário resultando em uma "aberração esférica negativa" para a órbita inteira.

Alguns equipamentos TEM/STEM corrigidos relataram resolução próxima de 0,04 nm em condições específicas; esse não é um valor geral. A interpretação depende da espessura e orientação da amostra, das aberrações e do detector. A detecção de hidrogênio ou lítio não pode ser generalizada apenas com imagens HAADF.

### 6.2 Crio-Microscopia Eletrônica (Cryo-EM) e a Análise da Estrutura Tridimensional de Biomoléculas
Aliada à revolução em hardware com a tecnologia de correção de aberração, o que ocasionou na ciência da microscopia eletrônica do século XXI, e sobretudo na área biológica, a maior mudança de paradigma foi a tecnologia de "Crio-microscopia Eletrônica (Cryo-EM)". Graças a esta conquista brilhante, o Prêmio Nobel de Química de 2017 foi concedido a Jacques Dubochet, Joachim Frank e Richard Henderson.

Proteínas e ácidos nucleicos funcionam em ambientes aquosos. Uma amostra não fixada perde água no alto vácuo, e o feixe causa danos por radiação. A Cryo-EM com amostras congeladas e hidratadas permite observá-las em baixa temperatura e no vácuo, mas não garante um estado perfeitamente nativo.

Pesquisas de Dubochet e de outras equipes estabeleceram métodos para congelar rapidamente amostras biológicas aquosas e observá-las em gelo vitrificado, não cristalino. A taxa depende da amostra, do suporte e do equipamento; não se deve generalizar um único valor. A baixa temperatura pode limitar movimento e danos, mas não elimina os danos por radiação nem preserva perfeitamente todas as estruturas.

Além disso, Frank e sua equipe desenvolveram algoritmos matemáticos para a "Análise de Partícula Única (Single Particle Analysis: SPA)", que classifica, alinha e tira a média de inúmeras imagens de transmissão 2D ruidosas de moléculas idênticas fotografadas no estado crio (onde as moléculas estão orientadas em ângulos aleatórios no gelo) em um computador, reconstruindo assim a estrutura tridimensional.

Estruturas de Cryo-EM próximas de 1,5 Å são exemplos de alta resolução em amostras específicas, não um resultado típico. A Cryo-EM não supera categoricamente a cristalografia de raios X; os métodos são complementares. O gelo vitrificado facilita observar em condições criogênicas e de vácuo, mas não garante um estado perfeitamente nativo nem elimina os danos por radiação.

## Referências

- [JEOL: SEM basics and signals](https://www.jeol.com/products/science/sem.php)
- [JEOL: TEM bright-field and dark-field images](https://www.jeol.com/words/emterms/20121023.072658.php)
- [JEOL: Scherzer focus and aberration-corrected TEM](https://www.jeol.com/words/emterms/20121023.040959.php)
- [Nellist et al.: HAADF-STEM Z dependence](https://www.nature.com/articles/s41598-018-30941-5)
- [Patwardhan et al. (2026): Single-particle cryo-EM](https://doi.org/10.1017/S0033583526100249)
- [EMDB: Electron Microscopy Data Bank](https://www.ebi.ac.uk/emdb/)

# Conclusão: capacidades e limites da microscopia eletrônica

A natureza ondulatória dos elétrons e as lentes eletromagnéticas permitem diferentes formas de observar estruturas em SEM, TEM e STEM. Corretores de aberração podem melhorar a resolução espacial de certos sistemas, enquanto a Cryo-EM oferece uma abordagem poderosa para estudar estruturas de moléculas biológicas. Ainda assim, a interpretação das imagens deve levar em conta a amostra, as condições do instrumento e o método de medição.

A microscopia eletrônica não é uma substituta direta e simples da microscopia óptica: é um conjunto de técnicas com sinais e limitações próprios. A escolha adequada depende da amostra e da pergunta de pesquisa.
