---
title: "Por que as osgas (lagartixas) conseguem caminhar de cabeça para baixo em tetos de vidro: forças de van der Waals, setas hierárquicas e mecânica de contato"
description: "Como as osgas se deslocam em paredes de vidro e tetos sem cola nem sucção. O artigo aborda as forças de dispersão de London, a hierarquia de setas e espátulas, a mecânica de contato JKR, a adesão direcional e o movimento dos dedos com base em experiências e modelos."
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

No livro IX, capítulo 9 de *Historia Animalium*, Aristóteles (384–322 a.C.) descreve um pica-pau que sobe e desce por uma árvore, mesmo de cabeça para baixo, e o compara ao lagarto-gecko. O sujeito da passagem é o pica-pau; ela não descreve diretamente um gecko correndo de cabeça para baixo. Aqui, a passagem é citada como comparação antiga ([tradução inglesa, livro IX, capítulo 9](https://classics.mit.edu/Aristotle/history_anim.9.ix.html)).

A lagartixa-tokay (*Gekko gecko*) é uma espécie de grande porte; o tamanho varia conforme o sexo e o indivíduo. Um estudo de escalada vertical de outra espécie, *Hemidactylus garnotii*, registrou velocidade máxima de $0,77\,\text{m/s}$ e frequência de passos de $15\,\text{Hz}$. Outro estudo relata intervalos típicos de cerca de $20\,\text{ms}$ entre passos. Velocidade e marcha variam conforme espécie e condições; esses valores não são universais ([escalada vertical](https://pubmed.ncbi.nlm.nih.gov/16391348/), [adesão e desprendimento dos dedos](https://pmc.ncbi.nlm.nih.gov/articles/PMC1748224/)).

As almofadas dos dedos das lagartixas aderem a seco por meio de cerdas de queratina, e não com cola líquida. A estimativa frequentemente citada de cerca de $130\,\text{kgf}$ supõe que aproximadamente 6,5 milhões de cerdas de uma lagartixa-tokay se prendam simultaneamente com força máxima. Trata-se de uma extrapolação teórica, não de uma demonstração de que uma lagartixa consiga sustentar essa carga; a força real depende do número de cerdas em contato e de sua orientação ([Autumn e Peattie, 2002](https://academic.oup.com/icb/article-abstract/42/6/1081/698253)).

Como os geckos escalam superfícies verticais e alternam rapidamente entre aderir e se soltar? A seguir, examinamos as forças de van der Waals, a mecânica do contato e o movimento dos dedos, distinguindo estimativas teóricas de força do desempenho observado.

## 2. Avaliar as hipóteses de adesão à luz dos experimentos

Para explicar a adesão dos geckos, foram propostas hipóteses de sucção, secreções, atrito simples, encaixe mecânico, forças eletrostáticas e forças capilares. Os estudos de 2000 e 2002 testaram previsões específicas; não provaram que nenhuma outra força contribui em todas as superfícies, condições de umidade ou movimentos.

Em 2000, uma seta orientada corretamente e pré-carregada perpendicularmente à superfície produziu força adesiva máxima média de 194 ± 25 μN (n=28) após deslizar cerca de 5 μm. A força também foi medida numa superfície lisa do sensor, e os resultados são compatíveis com adesão intermolecular. A força calculada para o animal inteiro supondo que todas as setas se prendam simultaneamente ao máximo é uma extrapolação, não uma força demonstrada por um gecko. Isso não exclui toda possível contribuição mecânica em outras superfícies ([Autumn et al., 2000](https://pubmed.ncbi.nlm.nih.gov/10864324/)).

Em 2002, pesquisadores compararam dedos de geckos tokay vivos e setas isoladas em substratos muito polarizáveis. A tensão de cisalhamento foi de 0,213 ± 0,007 N/mm² no GaAs muito hidrofóbico e de 0,218 ± 0,008 N/mm² no Si, sem diferença significativa (P > 0,5). O resultado contraria a necessidade de pontes capilares de água e apoia a adesão de van der Waals nas condições testadas. Não exclui todos os efeitos secundários da umidade ([Autumn et al., 2002](https://pmc.ncbi.nlm.nih.gov/articles/PMC129431/)).

Essas evidências indicam que sucção ou atrito isolados não explicam a adesão observada, e não sustentam secreções como mecanismo principal. A atração eletrostática e as pontes capilares também não são apoiadas como explicações necessárias. O atrito ainda pode atuar junto com a adesão, e os estudos não demonstram que o encaixe mecânico em superfícies ásperas ou os efeitos da umidade sejam sempre nulos. Eles apoiam uma contribuição importante das interações de van der Waals para a adesão seca nas condições testadas.

## 3. Arquitetura hierárquica multiescala da almofada da osga-tokay (do macro ao nano)

Se as forças de van der Waals atuam entre todos os materiais, porque não conseguimos pressionar a palma da mão contra uma parede de vidro e ficar presos como uma osga?

A adesão de van der Waals torna-se importante quando as superfícies se aproximam a distâncias quase atómicas. A pele e a borracha podem parecer lisas a olho nu, mas a rugosidade microscópica limita o contacto. A área real de contacto depende da topografia da superfície, da carga e da deformabilidade do material; por isso, não se pode atribuir uma percentagem única a todas as superfícies de pele ou borracha.

```mermaid
flowchart TD
    L1["Osga-tokay<br/>(Gekko gecko)"] --> L2["Lamelas subdigitais<br/>4 patas · 20 dedos<br/>~15–20 por dedo"]
    L2 --> L3["Setas<br/>(microcerdas)"]
    L3 --> L4["Ramificação hierárquica<br/>Ramos intermédios<br/>~1–2 μm de diâmetro"]
    L4 --> L5["Espátulas nanométricas"]
    L5 --> L6["Cadeias de β-queratina<br/>Dipolos quânticos<br/>D₀: ~0,3–0,4 nm<br/>Forças de London<br/>atraem átomos<br/>do substrato"]
```

Esta hierarquia liga lamelas, setas, ramificações e espátulas. O diagrama reúne esses elementos em categorias estruturais gerais; estudos e modelos podem contar de modo diferente os níveis de ramificação.


Russell et al. (2026) usaram o limite LDT definido pelos tendões e extrapolaram, para os 20 dedos, uma área total das almofadas de 402 mm², cerca de 5,73 milhões de hastes de setas e mais de 2,33 mil milhões de pontas espatuladas. São estimativas baseadas em amostras, não contagens diretas do animal inteiro; diferenças face a valores anteriores também dependem da delimitação da almofada e do método de extrapolação ([Russell et al., 2026](https://doi.org/10.1111/joa.70251)).

Na região LDT delimitada pelos tendões, o estudo registou cerca de 16.000–24.000 hastes de setas/mm²; a densidade varia ao longo da almofada.

Nessa região, os comprimentos das setas registados foram de cerca de 50–130 μm e os diâmetros basais de 3,5–4,5 μm. São medições da região LDT delimitada pelos tendões, não dimensões universais de cada seta.

### 3.1 Das lamelas às setas e às espátulas

Cada dedo tem cerca de 15–20 lamelas sobrepostas; uma estimativa anterior baseada na área projetada situava a área total das almofadas das quatro patas em cerca de $220\,\text{mm}^2$. Sinus vasculares com sangue e uma rede lateral de tendões ajudam a almofada a acompanhar irregularidades à escala dos milímetros.

As lamelas têm fileiras densas de setas finas, com cerca de $30$–$130\,\mu\text{m}$ de comprimento e $4{,}2$–$5\,\mu\text{m}$ de diâmetro. A densidade estimada é de aproximadamente 14.000 por $\text{mm}^2$. Autumn et al. (2000) estimaram cerca de 500.000 setas por pata, ou aproximadamente $2\times10^6$ nas quatro patas. Área vezes densidade dá uma estimativa grosseira de $3{,}08\times10^6$; o total depende do método de contagem.

Cada seta ramifica-se várias vezes e termina em cerca de 100–1.000 espátulas. Uma espátula terminal tem aproximadamente $200\,\text{nm}$ de largura e $5$–$10\,\text{nm}$ de espessura; o pedúnculo mede cerca de $0{,}5\,\mu\text{m}$. Extrapolações anteriores estimavam entre $2\times10^8$ e $2\times10^9$ espátulas nas quatro patas; a estimativa mais recente, com outra delimitação, está acima. São estimativas de estudos, não um número fixo para cada animal.

Na região LDT delimitada pelos tendões, Russell et al. (2026) estimaram cerca de 250–560 extremidades espatuladas por seta, aumentando da região proximal para a distal da almofada. É difícil isolar e contar as extremidades de cada seta, pelo que esta estimativa também é aproximada.

### 3.2 Módulo efetivo e critério de Dahlquist: modelo e medições

O critério de Dahlquist é uma orientação empírica para adesivos sensíveis à pressão: um módulo de Young de cerca de 100 kPa ou menos à temperatura ambiente e a 1 Hz é associado à aderência. Não é uma lei universal nem um teste direto da adesão do gecko.

Um modelo simplificado trata uma seta cilíndrica inclinada como viga em balanço e o conjunto como camada contínua:

$$E_{\mathrm{eff}} = \frac{3\pi}{4\sin\alpha_0} E_{\mathrm{bulk}} \left(\frac{r}{L}\right)^2 \left(\frac{r}{s}\right)^2$$

Com E_bulk=2 GPa, r=2,1 μm, L=100 μm, s=8,5 μm e α₀=45°, o modelo dá cerca de 179 kPa. É uma estimativa idealizada, não uma medição. Autumn et al. (2006) mediram conjuntos isolados: 83 ± 4,0 kPa em compressão vertical, 86 ± 4,4 kPa a +45° no sentido natural de arrasto e 110 ± 4,7 kPa a −45° no sentido oposto. Os conjuntos se comportaram como sólidos elásticos com rigidez direcional, não como adesivos viscoelásticos. Não se demonstrou cumprimento total do critério em todas as direções ([Autumn et al., 2006](https://pubmed.ncbi.nlm.nih.gov/16943496/)).

### 3.3 Medição de uma seta e extrapolações teóricas para o animal inteiro

No artigo de 2000 publicado na *Nature*, Autumn, Liang (Y. A. Liang), Kenny e Full usaram um sensor MEMS cantilever piezoresistivo de dois eixos, microfabricado e altamente sensível. Com ele, fizeram pela primeira vez uma medição direta da força adesiva produzida por uma única seta isolada com uma pinça.

- <strong>Adesão máxima ao cisalhamento de uma seta (força paralela à superfície):</strong> Após uma pequena pré-carga normal, a seta foi arrastada cerca de $5\,\mu\text{m}$ paralelamente à superfície. A força máxima foi $F_{\parallel,\text{seta}} \approx 194 \pm 25\,\mu\text{N}$ (cerca de $200\,\mu\text{N} \approx 20\,\text{mgf}$).
- <strong>Adesão normal de desprendimento de uma seta isolada:</strong> Autumn et al. (2002) mediram cerca de $40\,\mu\text{N}$ de adesão normal ao pôr uma seta isolada em contato com um cantiléver MEMS e afastá-la. Não é uma força de cisalhamento inicial e é uma medição diferente da força máxima de cisalhamento após cerca de $5\,\mu\text{m}$ de deslizamento.
- <strong>Extrapolação teórica da adesão normal de desprendimento para as quatro patas (depende da estimativa do número de setas)</strong>: Com $F_{\perp,\text{seta}} \approx 40\,\mu\text{N}$ e $2 \times 10^6$ setas, o produto é:
  $$F_{\perp,\text{total}} = (2 \times 10^6) \times (40 \times 10^{-6}\,\text{N}) = 80\,\text{N} \quad (cerca de 8{,}2\,\text{kgf})$$
  Autumn et al. (2000) estimaram cerca de 500.000 setas por pata, ou aproximadamente 2 milhões nas quatro patas. Se cada seta exercesse simultaneamente a força máxima de cisalhamento de $200\,\mu\text{N}$, o limite teórico seria:
  $$F_{\parallel,\text{total,max}} = (5 \times 10^5\,\text{setas/pata} \times 4\,\text{patas}) \times 200\,\mu\text{N} = 400\,\text{N} \quad (cerca de 41\,\text{kgf})$$
  Uma estimativa separada de Autumn e Peattie (2002) indica $6{,}5 \times 10^6$ setas por osga-tokay; sob a mesma hipótese, isso daria $1.300\,\text{N}$ (cerca de $133\,\text{kgf}$). As estimativas publicadas do número de setas diferem. Ambos são valores teóricos que pressupõem contato simultâneo e orientação ideal de todas as setas; não são cargas medidas.
- <strong>Como interpretar a comparação simples de forças:</strong> Um animal de $50\,\text{g}$ pesa cerca de $0{,}5\,\text{N}$. Pela hipótese aritmética de que cada seta produz força máxima de cisalhamento de $200\,\mu\text{N}$, cerca de 2.500 setas somariam esse valor. Isso não é fator de segurança nem número de contatos medidos; pressupõe forças alinhadas e aditivas. A adesão normal de desprendimento de cerca de $40\,\mu\text{N}$ corresponde a outra direção e não é contada como força de cisalhamento que sustente o peso.

## 4. Forças de van der Waals: das moléculas ao contato macroscópico

A adesão seca entre a espátula de uma lagartixa e vidro ou semicondutores pode envolver interações intermoleculares de van der Waals. É preciso distinguir as interações entre pares moleculares da geometria das superfícies reais; as equações abaixo são modelos idealizados.

### 4.1 Três contribuições às interações de van der Waals

Em 1873, o físico neerlandês Johannes Diderik van der Waals (laureado com o Nobel de Física em 1910) introduziu, na equação de estado dos gases reais, um termo de atração $a/V_m^2$ entre moléculas neutras. Nas décadas seguintes, os trabalhos de Keesom (1915), Debye (1920) e Fritz London (1930) mostraram que, para duas moléculas neutras separadas por $r$, o potencial de van der Waals pode ser expresso como a soma de três contribuições atrativas, todas proporcionais a $r^{-6}$.

Para duas moléculas neutras separadas por $r$, o potencial reúne as contribuições de Keesom (orientação de dipolos permanentes), Debye (indução) e London (dispersão):
$$U_{\mathrm{vdW}}(r)=-\frac{C_{\mathrm{Keesom}}+C_{\mathrm{Debye}}+C_{\mathrm{London}}}{r^6}$$

A forma $r^{-6}$ aplica-se ao regime não retardado, quando a separação é muito menor que os comprimentos de onda característicos das transições eletrónicas. A distâncias muito maiores, o retardamento altera a dependência assintótica para $r^{-7}$ (interação de Casimir–Polder).
As cerdas do gecko são constituídas por queratina, mas não se deve tratar a sua superfície mais externa como uma camada uniforme de β-queratina apolar. Estudos sensíveis à superfície relatam uma película lipídica ordenada, com poucos nanómetros, nas espátulas; a química molecular da superfície continua a ser investigada (Rasmussen et al., 2022; Holler et al., 2022). Os dedos de geckos vivos eram muito hidrofóbicos, mas aderiam de modo semelhante a superfícies polarizáveis muito hidrofóbicas e hidrofílicas (Autumn et al., 2002). Para um par hipotético de moléculas apolares, os termos de Keesom e Debye associados a dipolos permanentes desaparecem, mas a dispersão de London pode permanecer; isso não demonstra que a adesão do gecko resulte apenas da interação de London.

As interações de orientação médias no equilíbrio térmico são descritas pelos termos de Keesom e Debye:
$$U_{\text{Keesom}}(r)=-\frac{2}{3k_BT}\frac{p_1^2p_2^2}{(4\pi\varepsilon_0)^2r^6},\qquad C_{\text{Keesom}}=\frac{2p_1^2p_2^2}{3(4\pi\varepsilon_0)^2k_BT}$$
$$U_{\text{Debye}}(r)=-\frac{p_1^2\alpha_2+p_2^2\alpha_1}{(4\pi\varepsilon_0)^2r^6},\qquad C_{\text{Debye}}=\frac{p_1^2\alpha_2+p_2^2\alpha_1}{(4\pi\varepsilon_0)^2}$$
### 4.2 Derivação quântica da dispersão de London

Considere dois átomos ou moléculas neutros e esfericamente simétricos, $1$ e $2$, separados por uma distância $r$ ao longo do eixo $z$ ($r\gg a_0$, em que $a_0$ é o raio de Bohr, de modo que as funções de onda eletrônicas não se sobrepõem). No modelo de oscilador de Drude de London, a nuvem de elétrons de valência de cada partícula (carga efetiva $-e$, massa $m_e$) é representada por um oscilador harmônico quântico tridimensional isotrópico, com deslocamento $\hat{\mathbf{u}}_i=(\hat{x}_i,\hat{y}_i,\hat{z}_i)$, momento $\hat{\mathbf{p}}_i$ e frequência de ressonância característica $\omega_i$. Vale aproximadamente $\hbar\omega_i\approx I_i$, em que $I_i$ é o primeiro potencial de ionização (da ordem de $10\,\text{eV}$).

Em um campo elétrico estático $\mathbf{E}$, a força restauradora clássica $m_e\omega_i^2\mathbf{u}_i=e\mathbf{E}$ induz um momento de dipolo $\mathbf{d}_i=e\mathbf{u}_i=\frac{e^2}{m_e\omega_i^2}\mathbf{E}$. Assim, a polarizabilidade eletrônica estática $\alpha_i$, em unidades SI ($\mathbf{d}_i=\alpha_i\mathbf{E}$), é:

$$\alpha_i=\frac{e^2}{m_e\omega_i^2}$$

O Hamiltoniano não perturbado $\hat{H}_0$ dos dois osciladores sem interação é:

$$\hat{H}_0=\sum_{i=1,2}\left(\frac{\hat{\mathbf{p}}_i^2}{2m_e}+\frac{1}{2}m_e\omega_i^2\hat{\mathbf{u}}_i^2\right)$$

O estado fundamental $|0,0\rangle=|0_x,0_y,0_z\rangle_1\otimes|0_x,0_y,0_z\rangle_2$ tem energia total de ponto zero $E_{0,0}^{(0)}=\frac{3}{2}\hbar(\omega_1+\omega_2)$. Como a função de onda gaussiana do estado fundamental tem paridade par, o valor esperado do operador de dipolo elétrico $\hat{\mathbf{d}}_i=e\hat{\mathbf{u}}_i$ é exatamente nulo:

$$\langle0|\hat{\mathbf{d}}_i|0\rangle=\mathbf{0}$$

No entanto, de acordo com o <strong>princípio da incerteza de Heisenberg ($\Delta x_i\Delta p_{x,i}\ge\hbar/2$)</strong>, a nuvem eletrônica não pode ficar imóvel no núcleo. Ela sofre <strong>flutuações quânticas de ponto zero</strong> contínuas; por isso, a variância do dipolo no estado fundamental não é nula:

$$\langle0|\hat{\mathbf{d}}_i^2|0\rangle=e^2\langle0|\hat{x}_i^2+\hat{y}_i^2+\hat{z}_i^2|0\rangle=3e^2\left(\frac{\hbar}{2m_e\omega_i}\right)=\frac{3}{2}\hbar\omega_i\alpha_i\neq0$$

Em um dado instante, o <strong>dipolo instantâneo</strong> flutuante $\hat{\mathbf{d}}_1$ da molécula 1 gera um campo elétrico $\mathbf{E}_{1\to2}$ na molécula 2 e induz ali um dipolo correlacionado e em fase $\hat{\mathbf{d}}_2$. O Hamiltoniano de perturbação eletrostática dipolo-dipolo $\hat{V}_{\text{dd}}$ ao longo do eixo $z$ é:

$$\hat{V}_{\text{dd}}=\frac{\hat{\mathbf{d}}_1\cdot\hat{\mathbf{d}}_2-3(\hat{\mathbf{d}}_1\cdot\hat{\mathbf{z}})(\hat{\mathbf{d}}_2\cdot\hat{\mathbf{z}})}{4\pi\varepsilon_0r^3}=\frac{e^2}{4\pi\varepsilon_0r^3}\left(\hat{x}_1\hat{x}_2+\hat{y}_1\hat{y}_2-2\hat{z}_1\hat{z}_2\right)$$

Apliquemos a teoria de perturbações de Rayleigh–Schrödinger:

- <strong>Deslocamento de energia de primeira ordem $\Delta E^{(1)}$:</strong>
  $$\Delta E^{(1)}=\langle0,0|\hat{V}_{\text{dd}}|0,0\rangle=0$$
  porque $\langle0|\hat{x}_i|0\rangle=\langle0|\hat{y}_i|0\rangle=\langle0|\hat{z}_i|0\rangle=0$.
- <strong>Deslocamento de energia de segunda ordem $\Delta E^{(2)}$:</strong>
  $$\Delta E^{(2)}=-\sum_{(n_1,n_2)\neq(0,0)}\frac{|\langle n_1,n_2|\hat{V}_{\text{dd}}|0,0\rangle|^2}{E_{n_1,n_2}^{(0)}-E_{0,0}^{(0)}}$$
  O operador de criação em $\hat{x}_i=\sqrt{\frac{\hbar}{2m_e\omega_i}}(\hat{a}_{x,i}+\hat{a}_{x,i}^\dagger)$ acopla o estado fundamental $|0\rangle$ apenas ao primeiro estado excitado $|1\rangle$. O elemento de matriz é $\langle1|\hat{x}_i|0\rangle=\sqrt{\frac{\hbar}{2m_e\omega_i}}$, e o denominador de excitação é $E_{1,1}^{(0)}-E_{0,0}^{(0)}=\hbar(\omega_1+\omega_2)$. Portanto, somente os três estados intermediários duplamente excitados $|1_x,1_x\rangle$, $|1_y,1_y\rangle$ e $|1_z,1_z\rangle$ contribuem. A soma dos quadrados dos fatores direcionais é $1^2+1^2+(-2)^2=6$:
  $$U_{\text{London}}(r)=\Delta E^{(2)}=-\frac{6e^4}{(4\pi\varepsilon_0)^2r^6}\left(\frac{\hbar}{2m_e\omega_1}\right)\left(\frac{\hbar}{2m_e\omega_2}\right)\frac{1}{\hbar(\omega_1+\omega_2)}$$

Substituindo $\frac{e^2}{m_e\omega_i}=\alpha_i\omega_i$, obtém-se o <strong>potencial de dispersão de Fritz London (1930)</strong>:

$$U_{\text{London}}(r)=-\frac{3}{2}\frac{\hbar\omega_1\omega_2}{\omega_1+\omega_2}\frac{\alpha_1\alpha_2}{(4\pi\varepsilon_0)^2r^6}$$

Quando as frequências características de excitação ou ionização das duas espécies são semelhantes ($\omega_1\approx\omega_2=\omega_0$), a expressão se reduz à forma usual:

$$\boxed{U_{\text{London}}(r)=-\frac{3}{4}\frac{\hbar\omega_0\alpha_1\alpha_2}{(4\pi\varepsilon_0)^2r^6}\implies C_{\text{London}}=\frac{3}{4}\frac{\hbar\omega_0\alpha_1\alpha_2}{(4\pi\varepsilon_0)^2}}$$

Essa equação tem várias consequências físicas:

1. Ela é diretamente proporcional à constante de Planck reduzida $\hbar$: a dispersão de London é uma contribuição quântica. Na adesão do gecko, é uma das contribuições discutidas aqui; esse potencial de pares, por si só, não determina a adesão macroscópica entre superfícies nem a capacidade de escalada, que também dependem dos materiais, da separação e da geometria do contato.
2. Diferentemente da interação de orientação de Keesom ($\propto1/T$), o termo idealizado de dispersão de London não tem dependência simples de $1/T$. Isso, por si só, não prova que um adesivo projetado mantenha seu desempenho em temperaturas criogênicas; é preciso testar o sistema completo de material e contato.
3. No modelo de oscilador isotrópico, a contribuição da dispersão de London entre átomos e moléculas polarizáveis ($\alpha>0$) é atrativa e independente da orientação. Isso não significa que todos os pares de materiais tenham a mesma força de adesão macroscópica.

### 4.3 Integração de Hamaker e lei da força esfera-plano
Para uma molécula a uma distância $z$ acima de um semiespaço plano e, em seguida, para uma esfera de raio $R$ diante do plano, a integração volumétrica resulta em:
$$U_{\text{mol-plane}}(z)=-\int_z^{\infty}dz'\int_0^{\infty}\frac{C\rho_2}{(\rho_{\text{cyl}}^2+z'^2)^3}\,2\pi\rho_{\text{cyl}}\,d\rho_{\text{cyl}}=-\frac{\pi C\rho_2}{6z^3}$$
$$U_{\text{sphere-plane}}(D_0)=-\int_0^{\infty}\frac{\pi C\rho_2}{6(D_0+h)^3}\rho_1(2\pi Rh\,dh)=-\frac{\pi^2C\rho_1\rho_2R}{6D_0}=-\frac{A_HR}{6D_0}$$
Essas integrais levam a um potencial molécula-plano proporcional a $z^{-3}$ e a um potencial esfera-plano proporcional a $D_0^{-1}$. A constante de Hamaker é definida por:
$$A_H=\pi^2 C\rho_1\rho_2$$
Aqui, $\rho_1$ e $\rho_2$ são as densidades numéricas dos dois materiais; valores típicos de $A_H$ estão entre $0{,}4$ e $4{,}0\times10^{-19}\,\text{J}$, com $10^{-19}\,\text{J}$ como ordem de grandeza representativa.
**Aproximação de Hamaker e modelo esfera-plano**
Em 1937, Hamaker integrou o potencial molecular por pares sobre dois corpos macroscópicos. Para uma ponta esférica de raio $R$ a uma distância $D_0\ll R$ de um plano, obtém-se:
$$A_H=\pi^2C\rho_1\rho_2,\quad U_{\mathrm{sphere-plane}}=-\frac{A_HR}{6D_0},\quad |F_{\mathrm{vdW}}|=\frac{A_HR}{6D_0^2},\quad P_{\mathrm{vdW}}=\frac{A_H}{6\pi D_0^3}.$$
Com $A_H=10^{-19}\,\mathrm{J}$, $R=100\,\mathrm{nm}$ e $D_0=0{,}35\,\mathrm{nm}$, o modelo estima cerca de $13{,}6\,\mathrm{nN}$. Huber et al. mediram aproximadamente $10\,\mathrm{nN}$ para uma espátula individual. A ordem de grandeza é semelhante, mas o cálculo depende de parâmetros assumidos e de uma geometria idealizada; não é uma medição direta nem uma previsão universal ([Huber et al. (2005)](https://doi.org/10.1098/rsbl.2004.0254)).

O trabalho termodinâmico de adesão por unidade de área é obtido pela integração da pressão atrativa desde a separação de equilíbrio até o infinito:
$$W_{\text{ad}}=\int_{D_0}^{\infty}P_{\text{vdW}}(D)\,dD=\int_{D_0}^{\infty}\frac{A_H}{6\pi D^3}\,dD=\frac{A_H}{12\pi D_0^2}$$
Com os valores assumidos $A_H=1.0\times10^{-19}\,\text{J}$ e $D_0=0.35\,\text{nm}$, obtém-se $W_{\text{ad}}\approx21.6\,\text{mJ/m}^2$ ($\gamma=W_{\text{ad}}/2\approx10.8\,\text{mJ/m}^2$). Para um potencial ideal de Lennard–Jones 6–12:
$$w(D)=-\frac{A_H}{12\pi D_0^2}\left[\left(\frac{D_0}{D}\right)^2-\frac{1}{4}\left(\frac{D_0}{D}\right)^8\right],\qquad D_{\text{inst}}=3^{1/6}D_0\approx1.201D_0$$
$$\sigma_{\text{th}}\approx\frac{4}{3\sqrt{3}}\frac{W_{\text{ad}}}{D_0}\approx0.770\frac{W_{\text{ad}}}{D_0}\approx47.5\,\text{MPa}$$
Esse valor é uma resistência teórica local idealizada, não uma medição da adesão do pé da lagartixa.

### 4.4 Teoria de Lifshitz e superfícies reais

O modelo de Hamaker soma interações moleculares aos pares e não descreve por completo os efeitos eletromagnéticos de muitos corpos em materiais condensados. A teoria de Casimir–Lifshitz descreve a interação dos materiais 1 e 2 através do meio 3 usando suas respostas dielétricas. Uma aproximação óptica comum é:
$$A_{132} \approx \frac{3}{4}k_BT\left(\frac{\varepsilon_1-\varepsilon_3}{\varepsilon_1+\varepsilon_3}\right)\left(\frac{\varepsilon_2-\varepsilon_3}{\varepsilon_2+\varepsilon_3}\right)+\frac{3\hbar\omega_e}{8\sqrt{2}}\frac{(n_1^2-n_3^2)(n_2^2-n_3^2)}{\sqrt{n_1^2+n_3^2}\sqrt{n_2^2+n_3^2}(\sqrt{n_1^2+n_3^2}+\sqrt{n_2^2+n_3^2})}.$$

O primeiro termo aproxima as contribuições eletrostáticas e polares de frequência zero (Keesom e Debye). O segundo aproxima a dispersão óptica (London), usando uma frequência principal de absorção eletrônica de $\omega_e\approx3\times10^{16}\,\text{rad/s}$. Essa aproximação de dois termos simplifica a dependência com a frequência; não substitui a resposta dielétrica completa dos três meios. Portanto, o índice de refração sozinho não permite prever de forma unívoca a adesão real.

Esse quadro sugere mecanismos possíveis, mas os experimentos estabelecem apenas o comportamento observado nas condições testadas:

1. <strong>Por que pode haver adesão sobre GaAs hidrofóbico?</strong> O GaAs repele água, mas seu índice de refração na faixa visível é relativamente alto, $n_2\approx3{,}3\text{–}3{,}8$. Na aproximação óptica, esse contraste pode contribuir para o termo de dispersão de London. Trata-se de uma explicação do modelo. Autumn et al. (2002) compararam GaAs com Si, não com vidro, e não encontraram diferença significativa entre as tensões de cisalhamento dos dedos: $0{,}213\pm0{,}007\,\text{N/mm}^2$ em GaAs e $0{,}218\pm0{,}008\,\text{N/mm}^2$ em Si ($P>0{,}5$; [estudo primário](https://pmc.ncbi.nlm.nih.gov/articles/PMC129431/)).
2. <strong>Por que a adesão é fraca em PTFE seco?</strong> Já foi relatada adesão mais fraca em PTFE seco. Seu baixo índice de refração e sua resposta de polarização podem contribuir, mas não estabelecem sozinhos a causa. Stark et al. (2013) relataram, em testes com animais inteiros, adesão por cisalhamento mais fraca em PTFE seco e mais forte em PTFE submerso ([estudo primário](https://pmc.ncbi.nlm.nih.gov/articles/PMC3631644/); [estudo de 2015](https://doi.org/10.1098/rsif.2015.0464)).
3. <strong>Como a adesão muda debaixo d’água?</strong> Substituir o ar pela água como meio 3 altera a resposta dielétrica e a energia interfacial. Stark et al. (2013) observaram menor adesão por cisalhamento debaixo d’água em superfícies hidrofílicas, nenhuma diferença em superfícies de molhabilidade intermediária ou hidrofóbicas, e adesão mais forte em PTFE. Um estudo de 2014 investigou se uma camada de ar (plastron) ao redor das almofadas digitais super-hidrofóbicas desloca a água da interface ([estudo primário](https://pubmed.ncbi.nlm.nih.gov/24944119/)). Esses resultados mostram que a adesão subaquática depende da superfície e das condições de teste; não demonstram um mecanismo ou intensidade iguais para todas as superfícies hidrofóbicas.

O índice de refração visível é apenas um indicador aproximado das interações de dispersão. Sem as respostas dielétricas dependentes da frequência dos três meios, não é possível ordenar de modo unívoco as constantes de Hamaker ou a adesão entre superfícies. As medições em GaAs/Si e os resultados de PTFE seco/molhado não determinam as constantes de Hamaker exatas nem uma causa única para o deslizamento.

## 5. Dividir o contato pode aumentar a adesão: mecânica JKR e princípio de Contact Splitting

Passemos à mecânica de contato usada para explicar por que a divisão pode favorecer a adesão. Se a área total $A_0$ das almofadas permanecer fixa, por que ela é distribuída por tantas espátulas nanométricas — estimadas anteriormente em cerca de 1–2 bilhões nas quatro patas?

Acompanhar a rugosidade microscópica da parede é uma razão geométrica. Outra é o resultado idealizado de Arzt, Gorb e Spolenak (2003): mantendo a área total e as hipóteses do modelo, dividi-la em $N$ contatos semelhantes pode aumentar a força total de desprendimento proporcionalmente a $\sqrt{N}$. Essa relação depende dessas condições e não implica que todas as espátulas reais suportem carga simultaneamente.



### 5.1 Derivação da força de desprendimento JKR (Johnson, Kendall e Roberts, 1971)

Na mecânica de contato de Hertz, a adesão superficial é ignorada: uma esfera elástica de raio $R$, pressionada contra um substrato plano por uma carga compressiva $P$, forma um contato de raio $a_{\text{Hertz}}=(3RP/4E^*)^{1/3}$. Como ignora a adesão superficial, essa teoria não suporta carga de tração e prevê força de desprendimento nula. Em 1971, Kenneth L. Johnson, Kevin Kendall e Alan D. Roberts incorporaram à teoria do contato elástico o trabalho termodinâmico de adesão $W_{\text{ad}}=\gamma_1+\gamma_2-\gamma_{12}$, no contexto da mecânica da fratura de Griffith (*Proc. R. Soc. Lond. A* 324:301–313). Para contatos de van der Waals, $W_{\text{ad}}\approx A_H/(12\pi D_0^2)$; a faixa aproximada de 30–60 mJ/m² depende dos valores adotados para $A_H$ e $D_0$. No exemplo da seção 4.3, $A_H=10^{-19}$ J e $D_0=0{,}35$ nm resultam em 21,6 mJ/m².

A energia total reúne a deformação elástica, o potencial da carga aplicada e a energia superficial ganha ao formar uma área de contato $\pi a^2$: $U_S=-\pi a^2W_{\text{ad}}$. Ao minimizar a energia total em relação ao raio de contato, obtém-se a equação de equilíbrio JKR:

$$a^3 = \frac{3 R}{4 E^*} \left( P + 3\pi W_{\text{ad}} R + \sqrt{6\pi W_{\text{ad}} R P + (3\pi W_{\text{ad}} R)^2} \right)$$

Mesmo sem carga externa ($P=0$), a energia superficial produz um contato finito, $a_0=(9\pi W_{\text{ad}}R^2/2E^*)^{1/3}$. Quando a carga de tração aumenta ($P<0$), a solução fica instável quando o discriminante da raiz chega a zero:

$$6\pi W_{\text{ad}}RP_{\text{crit}}+(3\pi W_{\text{ad}}R)^2=0 \implies P_{\text{crit}}=-\frac{3}{2}\pi W_{\text{ad}}R$$

Logo, a força máxima de desprendimento de um contato esférico é $F_{\text{JKR}}^{(1)}=\frac{3}{2}\pi W_{\text{ad}}R$. No limite DMT, aplicável a contatos mais rígidos e de menor raio, o coeficiente passa a $2\pi W_{\text{ad}}R$. JKR e DMT preveem dependência linear com o raio $R$, e não com a área projetada $\pi R^2$. Na região intermediária de Maugis–Dugdale (1992), o coeficiente muda; não se deve estender o mesmo fator de escala sem verificar se os contatos permanecem no mesmo regime.

### 5.2 Derivação da amplificação $\sqrt{N}$ pela divisão do contato

Considere uma única almofada esférica de raio aparente $R_0$ e área projetada $A_0=\pi R_0^2$. Sua força JKR de desprendimento é $F_{\text{JKR}}^{(1)}=\frac{3}{2}\pi W_{\text{ad}}R_0$. Ao dividir a mesma área em $N$ subcontatos esféricos semelhantes, de raio $r_N$, mantendo constante a fração de ocupação da área:

$$N\pi r_N^2=\pi R_0^2 \implies r_N=\frac{R_0}{\sqrt{N}}$$

A força de cada subcontato diminui para $f_i=\frac{3}{2}\pi W_{\text{ad}}r_N=F_{\text{JKR}}^{(1)}/\sqrt{N}$. Se os $N$ subcontatos atuam em paralelo e compartilham a carga, a força total ideal é:

$$F_{\text{total}}(N)=Nf_i=\sqrt{N}\,F_{\text{JKR}}^{(1)}$$

Assim, no modelo ideal, dividir o contato em $10^9$ elementos multiplica a força por $\sqrt{10^9}\approx31\,623$. Geometricamente, o perímetro total cresce de $2\pi R_0$ para $N\,2\pi r_N=\sqrt{N}\,2\pi R_0$. A dedução pressupõe área aparente e condições superficiais comparáveis; não garante que todos os contatos reais suportem carga ao mesmo tempo nem que o fator persista quando os contatos passam a outro regime mecânico.

Como exemplos, $N=100$ dá o fator ideal $\sqrt{100}=10$, enquanto $N=10\,000$ dá $\sqrt{10^4}=100$.

### 5.3 Escala alométrica em estruturas adesivas comparadas

Sob escala geométrica isométrica, a massa corporal $m$ cresce com o cubo de uma dimensão característica $L$ ($m\propto L^3$), enquanto a área da almofada cresce como $A_0\propto L^2\propto m^{2/3}$. Para que a força JKR ideal ($F_{\text{total}}\propto\sqrt{N}R_0$) acompanhe o peso, é necessário $N\propto m^{4/3}$. Portanto, a densidade areal de contatos terminais $\rho_A=N/A_0$ varia como:

$$\rho_A\propto m^{2/3},\qquad d_{\text{tip}}\propto\rho_A^{-1/2}\propto m^{-1/3}$$

Arzt, Gorb e Spolenak (2003) compararam a densidade de elementos terminais em sistemas adesivos pilosos de moscas, besouros, aranhas, lagartos e outros grupos animais. O ajuste publicado foi $\log N_A=13{,}8+0{,}699\log m$ (com $m$ em kg, $N_A$ em $\text{m}^{-2}$ e $R=0{,}919$), próximo da inclinação teórica $2/3$. O artigo não relata medições de 300 espécies: trata-se de uma tendência na amostra comparativa, não de uma lei universal. Os diâmetros terminais relatados nos animais estudados vão de $0{,}2$ a $5{,}0\,\mu\text{m}$. O modelo relaciona massa e densidade sob suas hipóteses; por si só, não demonstra uma trajetória evolutiva específica.

### 5.4 Insensibilidade a defeitos e adaptação a superfícies rugosas fractais

A subdivisão do contato em escala nanométrica envolve questões de mecânica da fratura além da regra idealizada de $\sqrt{N}$.
Os raios de contato em escala nanométrica considerados aqui são aproximadamente $r_N \approx 50\text{–}100\,\text{nm}$.

1. **Parâmetro de Tabor e transição JKR–DMT.** O parâmetro adimensional de Tabor ajuda a caracterizar os regimes de contato adesivo:

   $$\mu_T = \left(\frac{R W_{\text{ad}}^2}{E^{*2} D_0^3}\right)^{1/3}$$

   Para $\mu_T \gg 5$, o contato se aproxima do limite JKR, com $F_{\text{pull}} = \frac{3}{2}\pi W_{\text{ad}}R$; para $\mu_T \ll 0.1$, aproxima-se do limite DMT, com $F_{\text{pull}} = 2\pi W_{\text{ad}}R$. Na região intermediária de Maugis–Dugdale, o coeficiente depende do parâmetro de transição, que também depende do tamanho do contato. Portanto, não se deve aplicar o mesmo coeficiente nem uma regra universal de $\sqrt{N}$ a contatos que atravessam diferentes regimes.

2. **Sensibilidade à forma do contato e raio crítico (Gao e Yao, 2004).** Defeitos e trincas podem concentrar tensões e reduzir a resistência adesiva em relação à resistência teórica $\sigma_{\text{th}} \approx W_{\text{ad}}/D_0 \approx 20\text{–}100\,\text{MPa}$. No modelo de fibras cilíndricas de Gao e Yao, a relação para o raio crítico é:

   $$r \le r_{\text{crit}} = \frac{8}{\pi}\frac{E^*W_{\text{ad}}}{\sigma_{\text{th}}^2}$$

   Usando os valores ilustrativos $E^* \approx 2\,\text{GPa}$, $W_{\text{ad}} \approx 30\,\text{mJ/m}^2$ e $\sigma_{\text{th}} \approx 30\,\text{MPa}$:

   $$r_{\text{crit}} \approx \frac{8}{\pi}\frac{(2\times10^9\,\text{Pa})(0.03\,\text{J/m}^2)}{(3\times10^7\,\text{Pa})^2} \approx 1.7\times10^{-7}\,\text{m}=170\,\text{nm},\qquad d_{\text{crit}}\approx340\,\text{nm}$$

   Esse raio crítico depende do modelo e dos parâmetros. Não é a largura de uma espátula: a largura reportada de 100–200 nm é outra grandeza. O resultado tampouco demonstra que não se formem trincas em todas as espátulas reais ou que a evolução tenha ajustado a largura a esse raio.

3. **Rugosidade fractal e estrutura hierárquica.** Parte das superfícies autoafins pode ser aproximada por um espectro de potência $C(q)\propto q^{-2(1+H)}$; o expoente $H$ depende do material e da faixa de escalas medida. O modelo teórico de fibras hierárquicas de Yao e Gao (2006) prevê maior tolerância a defeitos em várias escalas sob suas hipóteses. A ruptura das próprias fibras limita essa tolerância, portanto o modelo não garante que uma trinca nunca se propague nem que o sistema adesivo real não possa falhar.

---

## 6. Adesão direcional e liberação da almofada digital


### 6.1 Equação de destacamento de filme elástico de Kendall (1975) como modelo geral

A equação de Kendall (1975) descreve o destacamento de um filme elástico genérico de um substrato rígido, incluindo o seu alongamento:

$$\left(\frac{F_{\text{peel}}}{b}\right)^2\frac{1}{2dE}+\frac{F_{\text{peel}}}{b}(1-\cos\theta)=R(\dot{c})$$

Nesta equação, $R(\dot{c})$ representa a energia de fratura interfacial por unidade de área à velocidade de trinca $\dot{c}$; não é o trabalho termodinâmico de adesão e pode depender dessa velocidade.

Se a frente de destacamento avançar $\Delta x$ ($b$ largura, $d$ espessura e $E$ módulo elástico), as contribuições são:
1. Energia de formação da nova interface: $$\Delta U_{\text{surf}}=bR(\dot{c})\Delta x.$$
2. Energia de deformação elástica armazenada: $$\Delta U_{\text{el}}=\frac{1}{2}(bd\Delta x)E\varepsilon^2=\frac{F_{\text{peel}}^2}{2bdE}\Delta x.$$
3. Trabalho da força externa: $$\Delta W_{\text{ext}}=F_{\text{peel}}\Delta x(1-\cos\theta)+\frac{F_{\text{peel}}^2}{bdE}\Delta x.$$
Do balanço $\Delta W_{\text{ext}}-\Delta U_{\text{el}}=\Delta U_{\text{surf}}$, dividido por $b\Delta x$, resulta a equação acima. É um modelo geral de filme, não um modelo validado para prever o desprendimento dos dedos do gecko.

Nos limites do modelo geral de filme fino, quando $\theta\to0$ o termo geométrico desaparece e a extensão elástica determina a força. Se a extensão for desprezada, obtém-se $F_{\text{peel}}/b\approx R(\dot{c})/(1-\cos\theta)$. Esses casos-limite idealizados não descrevem quantitativamente o desprendimento dos dedos nem das setas do gecko.

### 6.2 Adesão por atrito e ângulos de desprendimento medidos

Autumn et al. (2006) mediram conjuntos de setas isoladas e dedos de geckos vivos. O ângulo médio de desprendimento foi $25,5\pm0,2^\circ$ num dedo vivo ($N=181$), $24,6\pm0,9^\circ$ nos conjuntos isolados e $30,0\pm0,27^\circ$ nas setas isoladas. A adesão aumentou com a força de cisalhamento, enquanto o ângulo permaneceu quase constante no intervalo de forças testado. Por isso, os autores rejeitaram o modelo macroscópico de descolamento de fita para os dedos e propuseram a adesão por fricção. A hiperextensão dos dedos é observada durante a liberação, mas não demonstra que a equação de Kendall preveja a força ou o tempo de desprendimento do gecko.

```mermaid
flowchart TD
    subgraph Attach["Aderência: adesão friccional dependente do cisalhamento"]
        A1["A almofada digital toca o substrato"] --> A2["O conjunto de setas é cisalhado ao longo da curvatura natural"]
        A2 --> A3["A adesão aumenta com a força de cisalhamento"]
    end
    subgraph Detach["Liberação: hiperextensão observada do dedo"]
        D1["O dedo hiperestende durante a liberação"] --> D2["Ângulo médio de desprendimento: dedo vivo 25,5 ± 0,2°"]
        D2 --> D3["Conjunto isolado: 24,6 ± 0,9°; seta isolada: 30,0 ± 0,27°"]
    end
    Attach --> Detach
```

## 7. Autolimpeza a seco e aplicações biomiméticas (Garras espaciais do NASA JPL)


### 7.1 Autolimpeza a seco por contato (Hansen & Autumn, 2005)

Hansen e Autumn contaminaram dedos de lagartixas vivas e conjuntos isolados de setas com microesferas de sílica-alumina de raio médio $2{,}5\,\mu\text{m}$ e mediram a força de cisalhamento durante contatos repetidos com vidro limpo. Após oito passos simulados, os dedos vivos recuperaram em média $35{,}65\%$ da força perdida pela contaminação (DP $34{,}09\%$), o bastante para um dedo sustentar o peso corporal do animal. Os conjuntos isolados de setas recuperaram em média $51{,}00\%$ da força perdida após quatro contatos simulados (DP $23{,}64\%$).

Os autores compararam as energias de interação entre uma partícula esférica e uma parede, e entre a partícula e as espátulas. No modelo, para uma partícula de raio $R_p=2{,}5\,\mu\text{m}$ e espátulas de raio de curvatura $R_s=0{,}1\,\mu\text{m}$, seriam necessários mais de 26 contatos simultâneos com espátulas para que a partícula fosse mais difícil de desprender delas do que da parede, supondo constantes de Hamaker e lacunas semelhantes. Se as constantes diferirem por até um fator de dois, o limiar cai para 13 contatos. A lacuna não foi medida e, segundo os autores, relativamente poucas espátulas tocam uma mesma partícula. Portanto, a transferência para um substrato limpo é uma explicação baseada em modelo. Na estimativa para uma partícula de raio $2{,}5\,\mu\text{m}$ na lamela mais distal e frequência de passo de 30 Hz, a força de inércia sobre a partícula era mais de duas ordens de grandeza menor que a adesão de uma única espátula. Portanto, o movimento do pé, por si só, não explica o mecanismo básico de limpeza. Movimentos dos dedos como a hiperextensão ainda podem ajudar a deslizar ou rolar as partículas, mas as interações entre partícula e substrato explicam o processo subjacente.

### 7.2 Adesivos inspirados na lagartixa e garras espaciais

1. <strong>Micropilares microfabricados (Geim et al., 2003)</strong>: Andre Geim e colegas fabricaram micropilares de poliimida e demonstraram uma pequena figura do Homem-Aranha aderida ao vidro.

2. <strong>Escalada humana de parede de vidro (Hawkes et al., 2015)</strong>: Pesquisadores de Stanford combinaram adesivos inspirados na lagartixa com um mecanismo de distribuição de carga; uma pessoa de 70 kg escalou vidro vertical usando $140\,\text{cm}^2$ de adesivo por mão ([estudo](https://doi.org/10.1098/rsif.2014.0675)). Separadamente, a JPL relata que alvos flutuantes foram soltos com “força quase nula” em um teste de avião de gravidade zero; essa é a descrição da agência, não uma afirmação de que a força medida foi exatamente zero ([projeto JPL](https://www-robotics.jpl.nasa.gov/what-we-do/research-tasks/gecko-like-adhesives-for-orbital-debris-applications/)). Em uma demonstração DARPA Z-Man distinta, uma pessoa de cerca de 99 kg subiu e desceu uma parede de vidro de aproximadamente 7,6 m e, em um ensaio, carregou cerca de 23 kg adicionais ([relato da DARPA](https://www.darpa.mil/news/2014/z-man-program-demonstration)).

3. <strong>Conjuntos de nanotubos de carbono (Qu et al., 2008)</strong>: Nanotubos de carbono alinhados verticalmente, com extremidades superiores curvas e entrelaçadas, produziram adesão ao cisalhamento próxima de $100\,\text{N/cm}^2$ e adesão normal muito mais fraca, facilitando a remoção. O resumo do artigo informa que esse valor de cisalhamento é quase dez vezes o de um pé de lagartixa ([estudo](https://doi.org/10.1126/science.1159503)).

4. <strong>Garras da NASA JPL e Astrobee na ISS</strong>: A JPL relata testes em mais de 30 tipos de superfícies de veículos espaciais e em câmara termovácuo a $-60\,^{\circ}\text{C}$, mas não informa uma percentagem de desempenho mantido ([relatório da JPL de 2014](https://www.jpl.nasa.gov/news/gecko-grippers-get-a-microgravity-test-flight/)). Em 2021, a NASA relatou um teste separado do adesivo com a Astrobee na ISS ([relato da NASA](https://www.nasa.gov/image-article/sticking-around-astrobee-tests-gecko-inspired-adhesives-space/)).

---

## 8. Conclusão: a adesão da osga em várias escalas

A adesão da osga combina forças intermoleculares, estruturas hierárquicas, mecânica de contacto e movimentos durante a marcha. Ensaios a seco sustentam uma contribuição importante das interações de van der Waals, mas não demonstram que a rugosidade, a humidade ou outros fatores ambientais sejam irrelevantes em todas as situações.

Com parâmetros assumidos, o modelo de Hamaker esfera-plano estima cerca de 13,6 nN para uma espátula. Huber et al. mediram por AFM cerca de 10 nN numa espátula individual: a concordância é da ordem de grandeza, sem provar que o modelo reproduza o contacto real. O módulo efetivo medido de um conjunto de setas varia com a direção da carga; os 100 kPa de Dahlquist são uma referência empírica para adesivos sensíveis à pressão, não uma garantia universal. Num modelo JKR idealizado com área total fixa, dividir o contacto em N contactos dá uma força proporcional a √N, mas não prova que todas as espátulas suportem carga ao mesmo tempo nem define a carga máxima do animal. As experiências observaram adesão por fricção dependente do cisalhamento, hiperextensão durante a libertação e autolimpeza por contacto em condições específicas. A equação de Kendall é um modelo geral, não uma lei medida da força ou do tempo de libertação da osga.


Estes resultados também mostram que a adesão da osga não pode ser explicada apenas por uma equação ou por uma propriedade do material.
## References

1. Aristotle (c. 350 BCE). *Historia Animalium* (*History of Animals*), Book IX, Part 9.
2. Dellit, W.-D. (1934). "Zur Anatomie und Physiologie der Geckozehe." *Jenaische Zeitschrift für Naturwissenschaft*, 68, 613–656.
3. Ruibal, R., & Ernst, V. (1965). "The structure of the digital setae of lizards." *Journal of Morphology*, 117(3), 271–293.
4. London, F. (1930). "Zur Theorie und Systematik der Molekularkräfte." *Zeitschrift für Physik*, 63(3–4), 245–279.
5. Hamaker, H. C. (1937). "The London–van der Waals attraction between spherical particles." *Physica*, 4(10), 1058–1072.
6. Lifshitz, E. M. (1956). "The theory of molecular attractive forces between solids." *Soviet Physics JETP*, 2(1), 73–83.
7. Dahlquist, C. A. (1966). "Tack." In *Adhesion: Fundamentals and Practice* (pp. 143–151). McLaren and Sons, London.
8. Johnson, K. L., Kendall, K., & Roberts, A. D. (1971). "Surface energy and the contact of elastic solids." *Proceedings of the Royal Society of London. A. Mathematical and Physical Sciences*, 324(1558), 301–313. [DOI: 10.1098/rspa.1971.0141](https://doi.org/10.1098/rspa.1971.0141).
9. Kendall, K. (1971). "The adhesion and surface energy of elastic solids." *Journal of Physics D: Applied Physics*, 4(8), 1186–1195. https://doi.org/10.1088/0022-3727/4/8/320.
10. Autumn, K., Liang, Y. A., Hsieh, S. T., Zesch, W., Chan, W. P., Kenny, T. W., Fearing, R., & Full, R. J. (2000). "Adhesive force of a single gecko foot-hair." *Nature*, 405(6787), 681–685.
11. Autumn, K., Sitti, M., Liang, Y. A., Peattie, A. M., Hansen, W. R., Sponberg, S., Kenny, T. W., Fearing, R., Israelachvili, J. N., & Full, R. J. (2002). "Evidence for van der Waals adhesion in gecko setae." *Proceedings of the National Academy of Sciences (PNAS)*, 99(19), 12252–12256. [DOI: 10.1073/pnas.192252799](https://doi.org/10.1073/pnas.192252799).
12. Arzt, E., Gorb, S., & Spolenak, R. (2003). "From micro to nano contacts in biological attachment devices." *Proceedings of the National Academy of Sciences (PNAS)*, 100(19), 10603–10606. [DOI: 10.1073/pnas.1534701100](https://doi.org/10.1073/pnas.1534701100).
13. Geim, A. K., Dubonos, S. V., Grigorieva, I. V., Novoselov, K. S., Zhukov, A. A., & Shapoval, S. Y. (2003). "Microfabricated adhesive mimicking gecko foot-hair." *Nature Materials*, 2(7), 461–463. https://doi.org/10.1038/nmat917.
14. Gao, H., & Yao, H. (2004). "Shape insensitive optimal adhesion of nanoscale fibrillar structures." *Proceedings of the National Academy of Sciences (PNAS)*, 101(21), 7851–7856. https://doi.org/10.1073/pnas.0400757101.
15. Hansen, W. R., & Autumn, K. (2005). "Evidence for self-cleaning in gecko setae." *Proceedings of the National Academy of Sciences (PNAS)*, 102(2), 385–389. https://doi.org/10.1073/pnas.0408304102.
16. Huber, G., Mantz, H., Spolenak, R., Mecke, K., Jacobs, K., Gorb, S. N., & Arzt, E. (2005). "Evidence for capillarity contributions to gecko adhesion from single spatula nanomechanical measurements." *Proceedings of the National Academy of Sciences (PNAS)*, 102(45), 16293–16296.
17. Autumn, K., Dittmore, A., Santos, D., Spenko, M., & Cutkosky, M. (2006). "Frictional adhesion: a new angle on gecko attachment." *Journal of Experimental Biology*, 209(18), 3569–3579. https://doi.org/10.1242/jeb.02486.
18. Qu, L., Dai, L., Stone, M., Xia, Z., & Wang, Z. L. (2008). "Carbon nanotube arrays with strong shear binding-on and easy normal lifting-off." *Science*, 322(5899), 238–242. https://doi.org/10.1126/science.1159503.
19. Hawkes, E. W., Eason, E. V., Christensen, D. L., & Cutkosky, M. R. (2015). "Human climbing with efficiently scaled gecko-inspired dry adhesives." *Journal of the Royal Society Interface*, 12(102), 20140675. https://doi.org/10.1098/rsif.2014.0675.
20. Jiang, H., Hawkes, E. W., Fuller, C., Estrada, M. A., Suresh, S. A., Abcouwer, N., Han, A. K., Wang, S., Ploch, C. J., Parness, A., & Cutkosky, M. R. (2017). "Actuation-controlled gecko adhesive grippers for robotic manipulation on orbital debris." *Science Robotics*, 2(7), eaan4545.
21. Yao, H., & Gao, H. (2006). "Mechanics of robust and releasable adhesion in biology: Bottom–up designed hierarchical structures of gecko." *Journal of the Mechanics and Physics of Solids*, 54(6), 1120–1146. https://doi.org/10.1016/j.jmps.2006.01.002.
22. Maugis, D. (1992). "Adhesion of spheres: The JKR-DMT transition using a Dugdale model." *Journal of Colloid and Interface Science*, 150(1), 243–269. https://doi.org/10.1016/0021-9797(92)90285-T.
23. Kendall, K. (1975). "Thin-film peeling—the elastic term." *Journal of Physics D: Applied Physics*, 8(13), 1449–1452. https://doi.org/10.1088/0022-3727/8/13/005.
24. Huber, G., Gorb, S. N., Spolenak, R., & Arzt, E. (2005). “Resolving the nanoscale adhesion of individual gecko spatulae by atomic force microscopy.” *Biology Letters*, 1(1), 2–4. https://doi.org/10.1098/rsbl.2004.0254.
25. Stark, A. Y., Badge, I., Wucinich, N. A., Sullivan, T. W., Niewiarowski, P. H., & Dhinojwala, A. (2013). “Surface wettability plays a significant role in gecko adhesion underwater.” *Proceedings of the National Academy of Sciences (PNAS)*, 110(16), 6340–6345. https://doi.org/10.1073/pnas.1219317110.
26. Stark, A. Y., Dryden, D. M., Olderman, J., Peterson, K. A., Niewiarowski, P. H., French, R. H., & Dhinojwala, A. (2015). “Adhesive interactions of geckos with wet and dry fluoropolymer substrates.” *Journal of the Royal Society Interface*, 12(108), 20150464. https://doi.org/10.1098/rsif.2015.0464.
27. Russell, A. P., Delannoy, S. M., & Garner, A. M. (2026). “Integrative architecture and structural boundaries of the subdigital adhesive toe pads of Gekko gecko (Linnaeus, 1758) and guidelines for toe pad demarcation in other geckos.” *Journal of Anatomy*. First published online September 27, 2026. https://doi.org/10.1111/joa.70251.
28. Derjaguin, B. V., Muller, V. M., & Toporov, Y. P. (1975). "Effect of contact deformations on the adhesion of particles." *Journal of Colloid and Interface Science*, 53(2), 314–326. [DOI: 10.1016/0021-9797(75)90018-1](https://doi.org/10.1016/0021-9797(75)90018-1).
29. Tabor, D. (1977). “Surface forces and surface interactions.” *Journal of Colloid and Interface Science*, 58(1), 2–13. https://doi.org/10.1016/0021-9797(77)90366-6.
30. Rasmussen, M. H., Holler, K. R., Baio, J. E., Jaye, C., Fischer, D. A., Gorb, S. N., & Weidner, T. (2022). "Evidence that gecko setae are coated with an ordered nanometre-thin lipid film." *Biology Letters*, 18(7), 20220093. https://doi.org/10.1098/rsbl.2022.0093.
31. Holler, K. R., Rasmussen, M. A., Baio, J. E., Jaye, C., Fischer, D. A., Gorb, S. N., & Weidner, T. (2022). "Structure of keratins in adhesive gecko setae determined by near-edge X-ray absorption fine structure spectromicroscopy." *The Journal of Physical Chemistry Letters*, 13(9), 2193–2196. https://doi.org/10.1021/acs.jpclett.2c00004.
