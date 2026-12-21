---
title: "Por que as osgas (lagartixas) conseguem caminhar de cabeça para baixo em tetos de vidro: forças de van der Waals, setas hierárquicas e mecânica de contato"
description: "Uma análise física completa da adesão biológica seca na osga-tokay (Gekko gecko): desde Aristóteles e a refutação experimental das sete hipóteses clássicas por Kellar Autumn até às forças quânticas de dispersão de Fritz London, a teoria de Hamaker-Lifshitz, a hierarquia seta-espátula, a divisão de contato JKR e a equação de destacamento de Kendall."
slug: "gecko-adhesion-van-der-waals-forces-hierarchical-setae-contact-mechanics"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Ciência"
tags:
  - "Biophysics"
  - "Biomimetics"
  - "Contact Mechanics"
  - "Intermolecular Forces"
  - "Physics"
math: true
draft: false
---
## 1. De uma comparação antiga à mecânica moderna da adesão

No livro IX, capítulo 9 de *Historia Animalium*, Aristóteles (384–322 a.C.) descreve um pica-pau que sobe e desce por uma árvore, mesmo de cabeça para baixo, e o compara ao lagarto-gecko. O sujeito da passagem é o pica-pau; ela não descreve diretamente um gecko correndo de cabeça para baixo. Aqui, a passagem é citada como comparação antiga ([tradução inglesa, livro IX, capítulo 9](https://penelope.uchicago.edu/aristotle/histanimals9.html)).

A lagartixa-tokay (*Gekko gecko*) é uma espécie de grande porte; o tamanho varia conforme o sexo e o indivíduo. Um estudo de escalada vertical de outra espécie, *Hemidactylus garnotii*, registrou velocidade máxima de $0,77\,	ext{m/s}$ e frequência de passos de $15\,	ext{Hz}$. Outro estudo relata intervalos típicos de cerca de $20\,	ext{ms}$ entre passos. Velocidade e marcha variam conforme espécie e condições; esses valores não são universais ([escalada vertical](https://pubmed.ncbi.nlm.nih.gov/16391348/), [adesão e desprendimento dos dedos](https://pmc.ncbi.nlm.nih.gov/articles/PMC1748224/)).

As almofadas dos dedos das lagartixas aderem a seco por meio de cerdas de queratina, e não com cola líquida. A estimativa frequentemente citada de cerca de $130\,\text{kgf}$ supõe que aproximadamente 6,5 milhões de cerdas de uma lagartixa-tokay se prendam simultaneamente com força máxima. Trata-se de uma extrapolação teórica, não de uma demonstração de que uma lagartixa consiga sustentar essa carga; a força real depende do número de cerdas em contato e de sua orientação ([Autumn e Peattie, 2002](https://academic.oup.com/icb/article-abstract/42/6/1081/698253)).

Como os geckos escalam superfícies verticais e alternam rapidamente entre aderir e se soltar? A seguir, examinamos as forças de van der Waals, a mecânica do contato e o movimento dos dedos, distinguindo estimativas teóricas de força do desempenho observado.

## 2. Avaliar as hipóteses de adesão à luz dos experimentos

Para explicar a adesão dos geckos, foram propostas hipóteses de sucção, secreções, atrito simples, encaixe mecânico, forças eletrostáticas e forças capilares. Os estudos de 2000 e 2002 testaram previsões específicas; não provaram que nenhuma outra força contribui em todas as superfícies, condições de umidade ou movimentos.

Em 2000, uma seta orientada corretamente e pré-carregada perpendicularmente à superfície produziu força adesiva máxima média de 194 ± 25 μN (n=28) após deslizar cerca de 5 μm. A força também foi medida numa superfície lisa do sensor, e os resultados são compatíveis com adesão intermolecular. A força calculada para o animal inteiro supondo que todas as setas se prendam simultaneamente ao máximo é uma extrapolação, não uma força demonstrada por um gecko. Isso não exclui toda possível contribuição mecânica em outras superfícies ([Autumn et al., 2000](https://pubmed.ncbi.nlm.nih.gov/10864324/)).

Em 2002, pesquisadores compararam dedos de geckos tokay vivos e setas isoladas em substratos muito polarizáveis. A tensão de cisalhamento foi de 0,213 ± 0,007 N/mm² no GaAs muito hidrofóbico e de 0,218 ± 0,008 N/mm² no Si, sem diferença significativa (P > 0,5). O resultado contraria a necessidade de pontes capilares de água e apoia a adesão de van der Waals nas condições testadas. Não exclui todos os efeitos secundários da umidade ([Autumn et al., 2002](https://pmc.ncbi.nlm.nih.gov/articles/PMC129431/)).

Essas evidências indicam que sucção ou atrito isolados não explicam a adesão observada, e não sustentam secreções como mecanismo principal. A atração eletrostática e as pontes capilares também não são apoiadas como explicações necessárias. O atrito ainda pode atuar junto com a adesão, e os estudos não demonstram que o encaixe mecânico em superfícies ásperas ou os efeitos da umidade sejam sempre nulos. Eles apoiam uma contribuição importante das interações de van der Waals para a adesão seca nas condições testadas.

## 3. Arquitetura hierárquica de 7 níveis e o critério de Dahlquist

As forças de van der Waals apenas atuam a distâncias de $D_0 \approx 0{,}3\text{–}0{,}4\,\text{nm}$. Para se adaptar à rugosidade superficial desde milímetros até nanómetros, a osga desenvolveu uma hierarquia de 7 níveis:

```mermaid
flowchart TD
    L1["Nível 1: Osga-tokay (Gekko gecko)"] --> L2["Nível 2: 4 patas e 20 dedos (Digits)<br/>Capazes de hiperextensão digital distal-proximal"]
    L2 --> L3["Nível 3: Lamelas subdigitais (Scansors / Lamellae)<br/>15–20 lamelas por dedo | Área total A₀ ≈ 220 mm² (2,2 cm²)"]
    L3 --> L4["Nível 4: Setas de β-queratina (Setae)<br/>Comprimento L ≈ 100 μm, diâmetro d ≈ 4,2 μm | Densidade ~ 14.000/mm² (~ 2–3 milhões no total)"]
    L4 --> L5["Nível 5: Ramificações hierárquicas (Branches)<br/>Bifurcações sucessivas em ramos de 1–2 μm"]
    L5 --> L6["Nível 6: Nano-espátulas terminais (Spatulae)<br/>100–1.000 espátulas por seta (~ 1–2 mil milhões no total!) | Largura ~ 200 nm, espessura ~ 5 nm"]
    L6 --> L7["Nível 7: Cadeias de β-queratina e dipolos quânticos<br/>Contato íntimo a D₀ ≈ 0,35 nm por forças de dispersão de London"]
```

### 3.1 Das lamelas às setas e às espátulas

Cada dedo tem cerca de 15–20 lamelas sobrepostas; a área visível total das almofadas das quatro patas é aproximadamente $220\,\text{mm}^2$. Sinus vasculares com sangue e uma rede lateral de tendões ajudam a almofada a acompanhar irregularidades à escala dos milímetros.

As lamelas têm fileiras densas de setas de β-queratina, com cerca de $30$–$130\,\mu\text{m}$ de comprimento e $4{,}2$–$5\,\mu\text{m}$ de diâmetro. A densidade estimada é de aproximadamente 14.000 por $\text{mm}^2$. Autumn et al. (2000) estimaram cerca de 500.000 setas por pata, ou aproximadamente $2\times10^6$ nas quatro patas. Área vezes densidade dá uma estimativa grosseira de $3{,}08\times10^6$; o total depende do método de contagem.

Cada seta ramifica-se várias vezes e termina em cerca de 100–1.000 espátulas. Uma espátula terminal tem aproximadamente $200\,\text{nm}$ de largura e $5$–$10\,\text{nm}$ de espessura; o pedúnculo mede cerca de $0{,}5\,\mu\text{m}$. A estimativa para as quatro patas varia de $2\times10^8$ a $2\times10^9$ espátulas. São estimativas de estudos, não um número fixo para cada animal.

### 3.2 Módulo efetivo e critério de Dahlquist: modelo e medições

O critério de Dahlquist é uma orientação empírica para adesivos sensíveis à pressão: um módulo de Young de cerca de 100 kPa ou menos à temperatura ambiente e a 1 Hz é associado à aderência. Não é uma lei universal nem um teste direto da adesão do gecko.

Um modelo simplificado trata uma seta cilíndrica inclinada como viga em balanço e o conjunto como camada contínua:

$$E_{\mathrm{eff}} = \frac{3\pi}{4\sin\alpha_0} E_{\mathrm{bulk}} \left(\frac{r}{L}\right)^2 \left(\frac{r}{s}\right)^2$$

Com E_bulk=2 GPa, r=2,1 μm, L=100 μm, s=8,5 μm e α₀=45°, o modelo dá cerca de 179 kPa. É uma estimativa idealizada, não uma medição. Autumn et al. (2006) mediram conjuntos isolados: 83 ± 4,0 kPa em compressão vertical, 86 ± 4,4 kPa a +45° no sentido natural de arrasto e 110 ± 4,7 kPa a −45° no sentido oposto. Os conjuntos se comportaram como sólidos elásticos com rigidez direcional, não como adesivos viscoelásticos. Não se demonstrou cumprimento total do critério em todas as direções ([Autumn et al., 2006](https://pubmed.ncbi.nlm.nih.gov/16943496/)).

### 3.3 Orçamento quantitativo de forças: de uma espátula isolada aos limites teóricos para o animal

Huber et al. (2005) mediram por microscopia de força atômica uma força de arrancamento de cerca de $10\,\text{nN}$ para uma espátula individual. No estudo de 2000 publicado na *Nature*, Autumn et al. usaram um sensor MEMS de cantiléver piezoresistivo de dois eixos para medir as forças de uma seta isolada de gecko-tokay:

- Em condições usuais de contato, estima-se em $40\,\mu\text{N}$ a força adesiva de arrancamento de uma seta; cada seta porta cerca de 100–1.000 espátulas.
- No ensaio de força, a seta recebeu uma pré-carga normal máxima de aproximadamente $15\,\mu\text{N}$ e depois foi arrastada cerca de $5\,\mu\text{m}$ paralelamente ao substrato. Nessas condições, a força de cisalhamento máxima medida foi $194\pm25\,\mu\text{N}$, ou aproximadamente $200\,\mu\text{N}$.

As extrapolações para o animal inteiro são limites superiores hipotéticos, não cargas de transporte medidas. Com $2\times10^6$ setas e $40\,\mu\text{N}$ por seta, o produto é $80\,\text{N}$ (cerca de $8{,}2\,\text{kgf}$). Usando o máximo de cisalhamento de aproximadamente $200\,\mu\text{N}$, o resultado depende da contagem: $2\times10^6$ setas dão $400\,\text{N}$ (cerca de $41\,\text{kgf}$); a estimativa aproximada $220\,\text{mm}^2\times14.000$ setas/$\text{mm}^2$ dá $3{,}08\times10^6$ setas e $616\,\text{N}$ (cerca de $63\,\text{kgf}$). Autumn e Peattie (2002) citaram separadamente uma estimativa de $6{,}5\times10^6$ setas, correspondente a $1.300\,\text{N}$ (cerca de $133\,\text{kgf}$). Todos esses cálculos pressupõem que cada seta faça contato simultâneo e com orientação ideal.

Como comparação in vivo independente, Irschick et al. (1996) mediram uma força média de aderência de $20{,}04\pm1{,}33\,\text{N}$ em *Gekko gecko* numa superfície quase vertical. No protocolo, as duas patas dianteiras ficaram sobre a plataforma de força enquanto o animal era puxado para baixo; não foi uma medição com as quatro patas. A massa corporal média dos tokays da amostra foi $43{,}4\pm1{,}48\,\text{g}$. Esse resultado deve ser separado dos limites teóricos acima e não demonstra que o animal consiga transportar as cargas calculadas.

## 4. Forças de van der Waals: das moléculas ao contato macroscópico

A adesão seca entre a espátula de uma lagartixa e vidro ou semicondutores pode envolver interações intermoleculares de van der Waals. É preciso distinguir as interações entre pares moleculares da geometria das superfícies reais; as equações abaixo são modelos idealizados.

### 4.1 Três contribuições às interações de van der Waals

Para duas moléculas neutras separadas por $r$, o potencial de van der Waals reúne as contribuições de Keesom (orientação de dipolos permanentes), Debye (indução) e London (dispersão):
$$U_{\mathrm{vdW}}(r)=-\frac{C_{\mathrm{Keesom}}+C_{\mathrm{Debye}}+C_{\mathrm{London}}}{r^6}$$
A contribuição de Keesom depende da orientação térmica de dipolos permanentes; a de Debye envolve dipolos induzidos. A dispersão de London também atua entre moléculas apolares por dipolos instantâneos correlacionados, sendo relevante para a β-queratina apolar.

### 4.2 Origem quântica da dispersão de London

No modelo simplificado de London, as nuvens eletrônicas são tratadas como osciladores harmônicos acoplados, com frequências $\omega_i$ e polarizabilidades $\alpha_i$. O dipolo médio no estado fundamental é zero, mas suas flutuações quânticas não são. A teoria de perturbação de segunda ordem resulta no potencial atrativo:
$$U_{\mathrm{London}}(r)=-\frac{3}{2}\frac{\hbar\omega_1\omega_2}{\omega_1+\omega_2}\frac{\alpha_1\alpha_2}{(4\pi\varepsilon_0)^2r^6}$$
Для близких характерных частот $\omega_1\approx\omega_2=\omega_0$ это упрощается до
$$U_{\mathrm{London}}(r)=-\frac{3}{4}\frac{\hbar\omega_0\alpha_1\alpha_2}{(4\pi\varepsilon_0)^2r^6}.$$

### 4.3 Aproximação de Hamaker e modelo esfera-plano

Em 1937, Hamaker integrou o potencial molecular por pares sobre dois corpos macroscópicos. Para uma ponta esférica de raio $R$ a uma distância $D_0\ll R$ de um plano, obtém-se:
$$A_H=\pi^2C\rho_1\rho_2,\quad U_{\mathrm{sphere-plane}}=-\frac{A_HR}{6D_0},\quad |F_{\mathrm{vdW}}|=\frac{A_HR}{6D_0^2},\quad P_{\mathrm{vdW}}=\frac{A_H}{6\pi D_0^3}.$$
Com $A_H=10^{-19}\,\mathrm{J}$, $R=100\,\mathrm{nm}$ e $D_0=0{,}35\,\mathrm{nm}$, o modelo estima cerca de $13{,}6\,\mathrm{nN}$. Huber et al. mediram aproximadamente $10\,\mathrm{nN}$ para uma espátula individual. A ordem de grandeza é semelhante, mas o cálculo depende de parâmetros assumidos e de uma geometria idealizada; não é uma medição direta nem uma previsão universal ([Huber et al. (2005)](https://doi.org/10.1098/rsbl.2004.0254)).

### 4.4 Teoria de Lifshitz e superfícies reais

A soma de pares de Hamaker aproxima apenas os efeitos eletromagnéticos de muitos corpos em materiais densos. A teoria de Casimir–Lifshitz descreve a interação dos materiais 1 e 2 através do meio 3 usando suas respostas dielétricas. Uma aproximação óptica comum é:
$$A_{132} \approx \frac{3}{4}k_BT\left(\frac{\varepsilon_1-\varepsilon_3}{\varepsilon_1+\varepsilon_3}\right)\left(\frac{\varepsilon_2-\varepsilon_3}{\varepsilon_2+\varepsilon_3}\right)+\frac{3\hbar\omega_e}{8\sqrt{2}}\frac{(n_1^2-n_3^2)(n_2^2-n_3^2)}{\sqrt{n_1^2+n_3^2}\sqrt{n_2^2+n_3^2}(\sqrt{n_1^2+n_3^2}+\sqrt{n_2^2+n_3^2})}.$$
$\varepsilon_i$ e $n_i$ representam, respectivamente, a resposta dielétrica e o índice de refração dos materiais; a aproximação simplifica a dependência com a frequência. Em um ensaio seco, os dedos da lagartixa apresentaram adesão ao cisalhamento semelhante em GaAs polarizável e SiO$_2$ hidrofílico. Foi observada adesão menor em PTFE seco, mas o índice de refração sozinho não demonstra a causa. Outro comportamento foi relatado em PTFE molhado; portanto, os resultados não se aplicam a todas as superfícies e condições de umidade.

---

## 5. O princípio da divisão do contato («Contact Splitting») via mecânica JKR

### 5.1 Derivação da força de desprendimento JKR (Johnson, Kendall e Roberts, 1971)

Na mecânica de contato de Hertz, a adesão superficial é ignorada: uma esfera elástica de raio $R$, comprimida por uma carga $P$, forma um contato de raio $a_{\text{Hertz}}=(3RP/4E^*)^{1/3}$, mas não suporta carga de tração. Em 1971, Johnson, Kendall e Roberts incorporaram à teoria do contato elástico o trabalho termodinâmico de adesão $W_{\text{ad}}=\gamma_1+\gamma_2-\gamma_{12}$. O módulo efetivo é $E^*=\left((1-\nu_1^2)/E_1+(1-\nu_2^2)/E_2\right)^{-1}$.

A energia total reúne a deformação elástica, o potencial da carga aplicada e a energia superficial ganha ao formar uma área de contato $\pi a^2$: $U_S=-\pi a^2W_{\text{ad}}$. Ao minimizar a energia total em relação ao raio de contato, obtém-se a equação de equilíbrio JKR:

$$a^3 = \frac{3 R}{4 E^*} \left( P + 3\pi W_{\text{ad}} R + \sqrt{6\pi W_{\text{ad}} R P + (3\pi W_{\text{ad}} R)^2} \right)$$

Mesmo sem carga externa ($P=0$), a energia superficial produz um contato finito, $a_0=(9\pi W_{\text{ad}}R^2/2E^*)^{1/3}$. Quando a carga de tração aumenta ($P<0$), a solução fica instável quando o discriminante da raiz chega a zero:

$$6\pi W_{\text{ad}}RP_{\text{crit}}+(3\pi W_{\text{ad}}R)^2=0 \implies P_{\text{crit}}=-\frac{3}{2}\pi W_{\text{ad}}R$$

Logo, a força máxima de desprendimento de um contato hemisférico é $F_{\text{JKR}}^{(1)}=\frac{3}{2}\pi W_{\text{ad}}R$. No limite DMT, aplicável a contatos mais rígidos e de menor raio, o coeficiente passa a $2\pi W_{\text{ad}}R$. JKR e DMT preveem dependência linear com o raio, mas na região intermediária de Maugis–Dugdale o coeficiente muda; não se deve estender o mesmo fator de escala sem verificar se os contatos permanecem no mesmo regime.

### 5.2 Derivação da amplificação $\sqrt{N}$ pela divisão do contato

Considere uma única almofada hemisférica de raio aparente $R_0$ e área projetada $A_0=\pi R_0^2$. Sua força JKR de desprendimento é $F_{\text{JKR}}^{(1)}=\frac{3}{2}\pi W_{\text{ad}}R_0$. Ao dividir a mesma área em $N$ subcontatos hemisféricos semelhantes, de raio $r_N$, mantendo constante a fração de ocupação da área:

$$N\pi r_N^2=\pi R_0^2 \implies r_N=\frac{R_0}{\sqrt{N}}$$

A força de cada subcontato diminui para $f_i=\frac{3}{2}\pi W_{\text{ad}}r_N=F_{\text{JKR}}^{(1)}/\sqrt{N}$. Se os $N$ subcontatos atuam em paralelo e compartilham a carga, a força total ideal é:

$$F_{\text{total}}(N)=Nf_i=\sqrt{N}\,F_{\text{JKR}}^{(1)}$$

Assim, no modelo ideal, dividir o contato em $10^9$ elementos multiplica a força por $\sqrt{10^9}\approx31.623$. Geometricamente, o perímetro total cresce de $2\pi R_0$ para $N\,2\pi r_N=\sqrt{N}\,2\pi R_0$. A dedução pressupõe área aparente e condições superficiais comparáveis; não garante que todos os contatos reais suportem carga ao mesmo tempo nem que o fator persista quando os contatos passam a outro regime mecânico.

### 5.3 Escala alométrica em estruturas adesivas comparadas

Sob escala geométrica isométrica, a massa corporal $m$ cresce com o cubo de uma dimensão característica $L$ ($m\propto L^3$), enquanto a área da almofada cresce como $A_0\propto L^2\propto m^{2/3}$. Para que a força JKR ideal ($F_{\text{total}}\propto\sqrt{N}R_0$) acompanhe o peso, é necessário $N\propto m^{4/3}$. Portanto, a densidade areal de contatos terminais $\rho_A=N/A_0$ varia como:

$$\rho_A\propto m^{2/3},\qquad d_{\text{tip}}\propto\rho_A^{-1/2}\propto m^{-1/3}$$

Arzt, Gorb e Spolenak (2003) compararam a densidade de elementos terminais em sistemas adesivos pilosos de vários grupos animais. O ajuste publicado foi $\log N_A=13.8+0.699\log m$ (com $m$ em kg, $N_A$ em $\text{m}^{-2}$ e $R=0.919$), próximo da inclinação teórica $2/3$. O artigo não relata medições de 300 espécies: trata-se de uma tendência na amostra comparativa, não de uma lei universal. Os diâmetros terminais relatados nos animais estudados vão de $0.2$ a $5.0\,\mu\text{m}$. O modelo relaciona massa e densidade sob suas hipóteses; por si só, não demonstra uma trajetória evolutiva específica.

### 5.4 Insensibilidade a defeitos e adaptação a superfícies rugosas fractais

A subdivisão do contato em escala nanométrica envolve questões de mecânica da fratura além da regra idealizada de $\sqrt{N}$.

1. **Parâmetro de Tabor e transição JKR–DMT.** O parâmetro adimensional de Tabor ajuda a caracterizar os regimes de contato adesivo:

   $$\mu_T = \left(\frac{R W_{\text{ad}}^2}{E^{*2} D_0^3}\right)^{1/3}$$

   Para $\mu_T \gg 5$, o contato se aproxima do limite JKR, com $F_{\text{pull}} = \frac{3}{2}\pi W_{\text{ad}}R$; para $\mu_T \ll 0.1$, aproxima-se do limite DMT, com $F_{\text{pull}} = 2\pi W_{\text{ad}}R$. Na região intermediária de Maugis–Dugdale, o coeficiente depende do parâmetro de transição, que também depende do tamanho do contato. Portanto, não se deve aplicar o mesmo coeficiente nem uma regra universal de $\sqrt{N}$ a contatos que atravessam diferentes regimes.

2. **Sensibilidade à forma do contato e raio crítico (Gao e Yao, 2004).** Defeitos e trincas podem concentrar tensões e reduzir a resistência adesiva em relação à resistência teórica $\sigma_{\text{th}} \approx W_{\text{ad}}/D_0$. No modelo de fibras cilíndricas de Gao e Yao, a relação para o raio crítico é:

   $$r \le r_{\text{crit}} = \frac{8}{\pi}\frac{E^*W_{\text{ad}}}{\sigma_{\text{th}}^2}$$

   Usando os valores ilustrativos $E^* \approx 2\,\text{GPa}$, $W_{\text{ad}} \approx 30\,\text{mJ/m}^2$ e $\sigma_{\text{th}} \approx 30\,\text{MPa}$:

   $$r_{\text{crit}} \approx \frac{8}{\pi}\frac{(2\times10^9\,\text{Pa})(0.03\,\text{J/m}^2)}{(3\times10^7\,\text{Pa})^2} \approx 1.7\times10^{-7}\,\text{m}=170\,\text{nm},\qquad d_{\text{crit}}\approx340\,\text{nm}$$

   Esse raio crítico depende do modelo e dos parâmetros. Não é a largura de uma espátula: a largura reportada de 100–200 nm é outra grandeza. O resultado tampouco demonstra que não se formem trincas em todas as espátulas reais ou que a evolução tenha ajustado a largura a esse raio.

3. **Rugosidade fractal e estrutura hierárquica.** Parte das superfícies autoafins pode ser aproximada por um espectro de potência $C(q)\propto q^{-2(1+H)}$; o expoente $H$ depende do material e da faixa de escalas medida. O modelo teórico de fibras hierárquicas de Yao e Gao (2006) prevê maior tolerância a defeitos em várias escalas sob suas hipóteses. A ruptura das próprias fibras limita essa tolerância, portanto o modelo não garante que uma trinca nunca se propague nem que o sistema adesivo real não possa falhar.

---

## 6. Adesão direcional e liberação da almofada digital

A equação de Kendall (1975) descreve o destacamento de um filme elástico genérico de um substrato rígido, incluindo o seu alongamento:

$$\left(\frac{F_{\text{peel}}}{b}\right)^2\frac{1}{2dE}+\frac{F_{\text{peel}}}{b}(1-\cos\theta)=R(\dot{c})$$

Nesta equação, $R(\dot{c})$ representa a energia de fratura interfacial por unidade de área à velocidade de trinca $\dot{c}$; não é o trabalho termodinâmico de adesão e pode depender dessa velocidade.


É um modelo geral de filme, não um modelo validado por si só para o desprendimento dos dedos do gecko.

Autumn et al. (2006) mediram conjuntos de setas isoladas e dedos de geckos vivos. O ângulo médio de desprendimento foi $25.5\pm0.2^\circ$ num dedo vivo ($N=181$), $24.6\pm0.9^\circ$ nos conjuntos isolados e $30.0\pm0.27^\circ$ nas setas isoladas. A adesão aumentou com a força de cisalhamento, enquanto o ângulo permaneceu quase constante no intervalo de forças testado. Por isso, os autores rejeitaram o modelo macroscópico de descolamento de fita para os dedos e propuseram a adesão por fricção. A hiperextensão dos dedos é observada durante a liberação, mas não demonstra que a equação de Kendall preveja a força ou o tempo de desprendimento do gecko.

## 7. Autolimpeza a seco e aplicações biomiméticas (Garras espaciais do NASA JPL)

1. <strong>Autolimpeza por contato (Hansen & Autumn, 2005)</strong>: O estudo usou microesferas de sílica-alumina com raio médio de $2{,}5\,\mu\text{m}$. Após oito contatos simulados, os dedos vivos recuperaram em média $35{,}65\%$ da força perdida pela contaminação (DP $34{,}09\%$), o bastante para um dedo sustentar o peso do animal. Os conjuntos de setas isolados recuperaram em média $51{,}00\%$ da força perdida após quatro contatos. A explicação energética da transferência para um substrato limpo depende de hipóteses sobre constantes de Hamaker e lacunas semelhantes; as lacunas não foram medidas.
2. <strong>Garras da NASA JPL inspiradas na lagartixa e testes com a Astrobee na ISS</strong>: O projeto da JPL descreve testes em mais de 30 tipos de superfícies de veículos espaciais e numa câmara de vácuo fria. Um relatório da JPL de 2014 especifica −60 °C para um teste em câmara térmica de vácuo, mas não informa uma percentagem de desempenho mantido. Em 2021, a NASA relatou um teste separado do adesivo com a Astrobee na ISS ([projeto da JPL](https://www-robotics.jpl.nasa.gov/what-we-do/research-tasks/gecko-like-adhesives-for-orbital-debris-applications/); [relatório da JPL de 2014](https://www.jpl.nasa.gov/news/gecko-grippers-get-a-microgravity-test-flight/); [relato da NASA sobre a Astrobee](https://www.nasa.gov/image-article/sticking-around-astrobee-tests-gecko-inspired-adhesives-space/)).

## 8. Conclusão: a adesão da osga em várias escalas

A adesão da osga combina forças intermoleculares, estruturas hierárquicas, mecânica de contacto e movimentos durante a marcha. Ensaios a seco sustentam uma contribuição importante das interações de van der Waals, mas não demonstram que a rugosidade, a humidade ou outros fatores ambientais sejam irrelevantes em todas as situações.

Com parâmetros assumidos, o modelo de Hamaker esfera-plano estima cerca de 13,6 nN para uma espátula. Huber et al. mediram por AFM cerca de 10 nN numa espátula individual: a concordância é da ordem de grandeza, sem provar que o modelo reproduza o contacto real. O módulo efetivo medido de um conjunto de setas varia com a direção da carga; os 100 kPa de Dahlquist são uma referência empírica para adesivos sensíveis à pressão, não uma garantia universal. Num modelo JKR idealizado com área total fixa, dividir o contacto em N contactos dá uma força proporcional a √N, mas não prova que todas as espátulas suportem carga ao mesmo tempo nem define a carga máxima do animal. As experiências observaram adesão por fricção dependente do cisalhamento, hiperextensão durante a libertação e autolimpeza por contacto em condições específicas. A equação de Kendall é um modelo geral, não uma lei medida da força ou do tempo de libertação da osga.
## References

1. Aristotle (c. 350 BCE). *Historia Animalium* (*History of Animals*), Book IX, Part 9.
2. Dellit, W.-D. (1934). "Zur Anatomie und Physiologie der Geckozehe." *Jenaische Zeitschrift für Naturwissenschaft*, 68, 613–656.
3. Ruibal, R., & Ernst, V. (1965). "The structure of the digital setae of lizards." *Journal of Morphology*, 117(3), 271–293.
4. London, F. (1930). "Zur Theorie und Systematik der Molekularkräfte." *Zeitschrift für Physik*, 63(3–4), 245–279.
5. Hamaker, H. C. (1937). "The London–van der Waals attraction between spherical particles." *Physica*, 4(10), 1058–1072.
6. Lifshitz, E. M. (1956). "The theory of molecular attractive forces between solids." *Soviet Physics JETP*, 2(1), 73–83.
7. Dahlquist, C. A. (1966). "Tack." In *Adhesion: Fundamentals and Practice* (pp. 143–151). McLaren and Sons, London.
8. Johnson, K. L., Kendall, K., & Roberts, A. D. (1971). "Surface energy and the contact of elastic solids." *Proceedings of the Royal Society of London. A. Mathematical and Physical Sciences*, 324(1558), 301–313.
9. Kendall, K. (1971). "The adhesion and surface energy of elastic solids." *Journal of Physics D: Applied Physics*, 4(8), 1186–1195. https://doi.org/10.1088/0022-3727/4/8/320.
10. Autumn, K., Liang, Y. A., Hsieh, S. T., Zesch, W., Chan, W. P., Kenny, T. W., Fearing, R., & Full, R. J. (2000). "Adhesive force of a single gecko foot-hair." *Nature*, 405(6787), 681–685.
11. Autumn, K., Sitti, M., Liang, Y. A., Peattie, A. M., Hansen, W. R., Sponberg, S., Kenny, T. W., Fearing, R., Israelachvili, J. N., & Full, R. J. (2002). "Evidence for van der Waals adhesion in gecko setae." *Proceedings of the National Academy of Sciences (PNAS)*, 99(19), 12252–12256.
12. Arzt, E., Gorb, S., & Spolenak, R. (2003). "From micro to nano contacts in biological attachment devices." *Proceedings of the National Academy of Sciences (PNAS)*, 100(19), 10603–10606.
13. Geim, A. K., Dubonos, S. V., Grigorieva, I. V., Novoselov, K. S., Zhukov, A. A., & Shapoval, S. Y. (2003). "Microfabricated adhesive mimicking gecko foot-hair." *Nature Materials*, 2(7), 461–463.
14. Gao, H., & Yao, H. (2004). "Shape insensitive optimal adhesion of nanoscale fibrillar structures." *Proceedings of the National Academy of Sciences (PNAS)*, 101(21), 7851–7856.
15. Hansen, W. R., & Autumn, K. (2005). "Evidence for self-cleaning in gecko setae." *Proceedings of the National Academy of Sciences (PNAS)*, 102(2), 385–389.
16. Huber, G., Mantz, H., Spolenak, R., Mecke, K., Jacobs, K., Gorb, S. N., & Arzt, E. (2005). "Evidence for capillarity contributions to gecko adhesion from single spatula nanomechanical measurements." *Proceedings of the National Academy of Sciences (PNAS)*, 102(45), 16293–16296.
17. Autumn, K., Dittmore, A., Santos, D., Spenko, M., & Cutkosky, M. (2006). "Frictional adhesion: a new angle on gecko attachment." *Journal of Experimental Biology*, 209(18), 3569–3579.
18. Qu, L., Dai, L., Stone, M., Xia, Z., & Wang, Z. L. (2008). "Carbon nanotube arrays with strong shear binding-on and easy normal lifting-off." *Science*, 322(5899), 238–242.
19. Hawkes, E. W., Eason, E. V., Christensen, D. L., & Cutkosky, M. R. (2015). "Human climbing with efficiently scaled gecko-inspired dry adhesives." *Journal of the Royal Society Interface*, 12(102), 20140675. https://doi.org/10.1098/rsif.2014.0675.
20. Jiang, H., Hawkes, E. W., Fuller, C., Estrada, M. A., Suresh, S. A., Abcouwer, N., Han, A. K., Wang, S., Ploch, C. J., Parness, A., & Cutkosky, M. R. (2017). "Actuation-controlled gecko adhesive grippers for robotic manipulation on orbital debris." *Science Robotics*, 2(7), eaan4545.
21. Irschick, D. J., Austin, C. C., Petren, K., Fisher, R. N., Losos, J. B., & Ellers, O. (1996). "A comparative analysis of clinging ability among pad-bearing lizards." *Biological Journal of the Linnean Society*, 59(1), 21–35. https://doi.org/10.1111/j.1095-8312.1996.tb01451.x.
22. Yao, H., & Gao, H. (2006). "Mechanics of robust and releasable adhesion in biology: Bottom–up designed hierarchical structures of gecko." *Journal of the Mechanics and Physics of Solids*, 54(6), 1120–1146. https://doi.org/10.1016/j.jmps.2006.01.002.
23. Maugis, D. (1992). "Adhesion of spheres: The JKR-DMT transition using a Dugdale model." *Journal of Colloid and Interface Science*, 150(1), 243–269. https://doi.org/10.1016/0021-9797(92)90285-T.
24. Kendall, K. (1975). "Thin-film peeling—the elastic term." *Journal of Physics D: Applied Physics*, 8(13), 1449–1452. https://doi.org/10.1088/0022-3727/8/13/005.
25. Huber, G., Gorb, S. N., Spolenak, R., & Arzt, E. (2005). “Resolving the nanoscale adhesion of individual gecko spatulae by atomic force microscopy.” *Biology Letters*, 1(1), 2–4. https://doi.org/10.1098/rsbl.2004.0254.
26. Stark, A. Y., Dryden, D. M., Olderman, J., Peterson, K. A., Niewiarowski, P. H., French, R. H., & Dhinojwala, A. (2015). “Adhesive interactions of geckos with wet and dry fluoropolymer substrates.” *Journal of the Royal Society Interface*, 12(108), 20150464. https://doi.org/10.1098/rsif.2015.0464.
