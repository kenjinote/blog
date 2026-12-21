---
title: "A areia é um sólido ou um líquido? A estranha física da matéria granular e a transição de jamming"
date: 2026-10-14T01:00:00+09:00
slug: "granular-matter-physics-jamming-transition-friction-sand-rheology"
image: "eyecatch.jpg"
math: true
draft: false
categories:
  - "Ciência"
  - "Física"
tags:
  - "Matéria granular"
  - "Transição de jamming"
  - "Cadeias de força"
  - "Ampulheta"
  - "Dilatância"
  - "Física não linear"
---

Apanhe um punhado de areia seca na praia e os pequenos grãos escorrerão pelos seus dedos com a fluidez da água. No entanto, amontoe essa mesma areia e suba nela: ela sustentará todo o seu peso com a firmeza de uma laje de concreto. Despeje areia em um funil ou numa ampulheta e ela fluirá como um fluido. Com uma abertura suficientemente grande, a vazão granular em regime estacionário pode depender pouco da altura de enchimento. Agite uma lata de castanhas mistas e as maiores castanhas-do-pará subirão misteriosamente até o topo.

Areia, grãos agrícolas, pós farmacêuticos e o regolito em asteroides distantes: todos esses aglomerados macroscópicos de partículas discretas são denominados na física como <strong>matéria granular (Granular Matter)</strong>.

A matéria granular desafia a classificação convencional nos três estados da matéria (sólido, líquido, gás). A energia potencial gravitacional dos grãos supera por trilhões de vezes as flutuações térmicas ($k_B T$), e a energia mecânica é dissipada irreversivelmente por atrito e colisões inelásticas. O laureado com o Nobel Pierre-Gilles de Gennes descreveu a matéria granular como o "quarto estado da matéria".

Neste artigo examinamos detalhadamente essa fascinante mecânica: do efeito Janssen às cadeias de força fotoelásticas, da dilatância de Reynolds à lei de Beverloo e à inovadora transição de jamming.

---

## 1. O quarto estado da matéria: natureza atérmica e dissipação

### 1.1 Flutuações térmicas desprezáveis à escala do grão

Na termodinâmica dos fluidos moleculares e meios contínuos, como água e ar, a energia térmica $k_B T$ é proporcional à temperatura absoluta $T$. À temperatura ambiente ($300\,\text{K}$), $k_B T$ vale aproximadamente $4.14 \times 10^{-21}\,\text{J}$; $k_B$ é a constante de Boltzmann. Essa energia impulsiona o movimento browniano das moléculas e contribui para a difusão.

Considere um grão comum de areia de quartzo com diâmetro $d = 1\,\text{mm}$ e densidade $\rho = 2.5 \times 10^3\,\text{kg/m}^3$. A sua massa $m$ é:
$$m = \frac{\pi}{6} \rho d^3 \approx \frac{3.1416}{6} \times (2500) \times (10^{-3})^3 \approx 1.31 \times 10^{-6}\,\text{kg} = 1.31\,\text{mg}$$

A energia potencial gravítica $\Delta E_g$ necessária para elevar o grão a uma altura igual ao seu diâmetro ($h = 1\,\text{mm}$) é:
$$\Delta E_g = m g h = (1.31 \times 10^{-6}\,\text{kg}) \times (9.8\,\text{m/s}^2) \times (10^{-3}\,\text{m}) \approx 1.28 \times 10^{-8}\,\text{J}$$

A razão entre essa energia e a energia térmica é:
$$\frac{\Delta E_g}{k_B T} \approx \frac{1.28 \times 10^{-8}}{4.14 \times 10^{-21}} \approx 3.1 \times 10^{12}$$

Esta comparação mostra que, para grãos com cerca de 1 mm, as flutuações térmicas são normalmente desprezáveis para provocar rearranjos à escala do grão. Isso não significa que a temperatura termodinâmica, nem toda a grandeza chamada «temperatura efetiva», seja o zero absoluto. Em sistemas granulares sujeitos a estímulos externos, a temperatura granular pode descrever flutuações de velocidade; o seu significado e valor dependem do estado e da definição adotada ([Baldassarri et al. (2005)](https://arxiv.org/abs/cond-mat/0501488); [Bi et al. (2015)](https://arxiv.org/abs/1404.1854)).

```mermaid
flowchart TD
    subgraph ComparacaoTermodinamica["Sistemas moleculares e matéria granular"]
        Molecular["Sistemas moleculares (água e gases)<br>Energia térmica k_B T ≫ gravidade<br>Movimento browniano espontâneo e entropia"]
        Granular["Matéria granular (areia e grãos)<br>Gravidade mgh ≫ k_B T (razão de 10^12)<br>Rearranjo térmico desprezável à escala do grão"]
    end
    Molecular --> Equilibrio["Domínio da termodinâmica de equilíbrio"]
    Granular --> NaoEquilibrio["Fora do equilíbrio, dissipação por atrito e bloqueio metaestável"]
```

### 1.2 Dissipação de energia em colisões inelásticas

Colisões entre grãos secos frequentemente dissipam parte da energia cinética por atrito ou deformação dos grãos. Um modelo simplificado de colisão representa isso por um coeficiente de restituição $e<1$. Esse coeficiente depende do material e das condições da colisão; um único valor não se aplica a todos os sistemas ou choques.

Em um gás granular sem entrada externa de energia, colisões repetidas reduzem as flutuações de velocidade. Aglomerados podem se formar em certas condições, mas isso não significa que o sistema necessariamente se solidifique em tempo finito. Sistemas acionados por vibração ou cisalhamento podem permanecer fora do equilíbrio quando a entrada de energia compensa a dissipação (veja este [estudo experimental de um gás granular em resfriamento livre](https://arxiv.org/abs/0803.3567)).

---

## 2. O modelo de Janssen: saturação de tensão em silos e hipóteses

### 2.1 Diferença em relação à pressão hidrostática

Em um líquido parado de densidade $\rho_f$, a pressão manométrica à profundidade $z$ é $P(z)=\rho_f g z$. O material granular pode se comportar de outra forma porque o atrito com a parede cilíndrica do silo sustenta parte da carga. O modelo de Janssen, de 1895, idealiza a saturação da tensão vertical no silo.

### 2.2 Equilíbrio de forças e hipóteses do modelo

A profundidade $z$ é medida para baixo a partir da superfície livre e o raio do silo é $R$. Para densidade aparente $\rho_b$, tensão vertical $\sigma_v$ e tensão de cisalhamento na parede $\tau_w$, o equilíbrio de uma camada horizontal fina resulta em
$$\frac{d\sigma_v}{dz}=\rho_b g-\frac{2}{R}\tau_w.$$
O modelo supõe atrito na parede suficientemente mobilizado, $\tau_w=\mu_w\sigma_h$, e razão de tensões constante $K=\sigma_h/\sigma_v$. Aqui, $\mu_w$ é o coeficiente de atrito da parede e $\sigma_h$ a tensão horizontal. São hipóteses; a razão e o estado de atrito podem variar com a profundidade em silos reais.

Com $\lambda=R/(2K\mu_w)$ e a condição $\sigma_v(0)=0$ na superfície livre, o modelo resulta em
$$\sigma_v(z)=\rho_b g\lambda\left(1-e^{-z/\lambda}\right).$$
No modelo ideal, a tensão perto da superfície é próxima de $\rho_bgz$ e se aproxima de $\rho_b g\lambda$ em grande profundidade. Medições podem diferir dessa forma exponencial simples (veja este [comentário sobre o trabalho original de Janssen](https://arxiv.org/abs/cond-mat/0511618)). A equação, sozinha, não explica uma descarga de ampulheta quase independente da altura do material: o fluxo também depende dos tamanhos da abertura e dos grãos, do atrito e do regime de escoamento; a tensão na base não explica por si só a taxa observada (veja este [estudo do fluxo em ampulhetas](https://arxiv.org/abs/2104.08186)).
## 3. Cadeias de força: transmissão heterogênea de cargas

### 3.1 Redes de força em experimentos fotoelásticos

As forças de contato em um material granular não precisam se distribuir igualmente por todos os grãos. Experimentos quase bidimensionais com partículas fotoelásticas mostram cargas concentradas em alguns contatos, formando redes ramificadas semelhantes a cadeias. Esses padrões são chamados de cadeias ou redes de força. Sua estrutura depende da disposição das partículas, do atrito, da carga e da escala de observação; forças de contato individuais não são o mesmo que o campo macroscópico de tensões.

### 3.2 Distribuição das forças de contato

Uma força de contato pode ser normalizada como $f=F/\langle F\rangle$. Em muitos empacotamentos granulares estáticos, estudos relatam uma cauda aproximadamente exponencial para forças grandes. A região de forças pequenas e os detalhes da distribuição variam com o material, o empacotamento, o atrito, as condições de contorno e o método de medição. Portanto, a forma ou a taxa de decaimento não é uma constante universal; contatos fracos também podem suportar carga.

### 3.3 Reorganização dos caminhos de carga

Quando a carga ou as condições de contorno mudam, a rede de contatos e os caminhos de força intensa podem se reorganizar. Alterações locais podem afetar a resposta global, mas cadeias de força não são colunas delgadas simples sujeitas a uma regra universal de flambagem. O movimento de uma pequena fração fixa de grãos também não provoca necessariamente um colapso. Liquefação do solo e ruptura de encostas dependem de diversos fatores, como pressão nos poros, densidade, drenagem e forças entre partículas.

[Kollmer e Daniels (2017)](https://arxiv.org/abs/1703.09169) apresentam exemplos de medições fotoelásticas e estatísticas de redes de força. [Goldenberg e Goldhirsch (2003)](https://arxiv.org/abs/cond-mat/0308603) discutem a diferença entre forças na escala dos grãos e tensões médias em escala maior.
## 4. Dilatância de Reynolds: mudança de volume sob cisalhamento

### 4.1 Por que a areia molhada pode parecer clara e seca por um instante

Ao pisar em areia saturada perto da água, pode surgir ao redor da pegada uma área temporariamente clara que parece seca. Quando a areia densa dilata sob cisalhamento, o espaço poroso aumenta e a pressão local da água diminui. A água se desloca então da areia saturada próxima para os novos poros; até chegar, a superfície pode parecer seca. Quando os grãos se acomodam e a água retorna, a aparência muda. Esse exemplo depende da saturação e das condições de drenagem.

### 4.2 Empacotamento denso sob cisalhamento

As partículas não podem se sobrepor. Ao cisalhar um conjunto denso e friccional, os grãos podem subir e passar sobre os vizinhos, aumentando o volume do empacotamento. Isso é a dilatância de Reynolds. Um conjunto solto pode, ao contrário, se compactar durante o cisalhamento. Expansão ou contração depende da densidade inicial, pressão de confinamento, forma das partículas e trajetória de tensões.

### 4.3 Estado crítico e resistência ao cisalhamento

No estado crítico da mecânica dos solos, o cisalhamento continua com volume e tensão estáveis, e a taxa de dilatância se aproxima de zero. A densidade nesse estado depende da pressão de confinamento e do material. Areia densa pode dilatar no início do cisalhamento e atingir um pico de resistência, mas a relação entre tensão e dilatância depende do material, da densidade, da trajetória de tensões e do modelo; não há uma equação universal única.

Sobre a secagem temporária da areia molhada e a competição entre dilatância e compactação induzida pelo fluxo, veja [Kabla e Senden (2009)](https://doi.org/10.1103/PhysRevLett.102.228301). Um exemplo de resposta ao cisalhamento dependente da forma das partículas é apresentado neste estudo de [reologia quase estática](https://arxiv.org/abs/0805.0178).
## 5. Lei de Beverloo e descarga granular

Em um líquido idealizado que escoa por um orifício pequeno, a relação de Torricelli $v=\sqrt{2gH}$ faz a velocidade de saída depender da altura $H$. Em contraste, o escoamento granular estacionário por uma abertura suficientemente grande pode depender pouco da altura de enchimento. Isso não significa que a vazão seja perfeitamente constante em todo sistema: propriedades das partículas, formato da abertura, atrito nas paredes, empacotamento e transientes também influenciam.

Para a descarga tridimensional por uma abertura circular, a lei de Beverloo é um ajuste empírico da vazão mássica observada:

$$W = C \rho_b g^{1/2} (D - k d)^{5/2}$$

Aqui, $W$ é a vazão mássica, $\rho_b$ é a densidade aparente, $g$ é a aceleração da gravidade, $D$ é o diâmetro da abertura e $d$ é um diâmetro representativo das partículas. Os coeficientes adimensionais $C$ e $k$ dependem das partículas, da abertura e das condições de escoamento; não são constantes universais. Essa forma é usada principalmente para aberturas circulares grandes o bastante para evitar obstruções persistentes. Outras geometrias, como fendas, não precisam seguir o mesmo expoente.

A escala $D^{5/2}$ é compatível com uma área efetiva da ordem de $D^2$ multiplicada por uma velocidade característica da ordem de $\sqrt{gD}$, estimada a partir da gravidade e da escala da abertura. Esse argumento dimensional justifica a escala, mas não prova um mecanismo microscópico único. O termo $(D-kd)$ é uma correção empírica para o tamanho finito das partículas. O “anel vazio” é uma maneira de visualizar essa correção; não exige a formação de uma região vazia bem delimitada ([Beverloo, Leniger and van de Velde (1961)](https://doi.org/10.1016/0009-2509(61)85030-6)).

Quando a abertura fica pequena em relação às partículas, arcos temporários ou persistentes podem obstruí-la e interromper o escoamento. A probabilidade de obstrução depende de mais fatores que a razão entre tamanhos: forma e atrito das partículas, geometria da abertura, deformabilidade e vibrações também contam. Portanto, não existe um único valor crítico universal de $D/d$ ([Wang et al. (2021)](https://arxiv.org/abs/2102.00958)).

---
## 6. Transição de jamming: modelos e âmbito

Jamming descreve um conjunto desordenado de partículas que passa a sustentar tensões e resistir ao fluxo sem cristalizar. Liu e Nagel propuseram um diagrama de fases conceitual com densidade, tensão e temperatura nos eixos para comparar o jamming em materiais granulares, coloides, espumas e emulsões. O diagrama é uma estrutura de comparação; não demonstra que todos os sistemas compartilhem um mecanismo nem que passem pela mesma transição termodinâmica. Tratar areia à temperatura ambiente como $T=0$ é um limite de modelagem atérmica que despreza flutuações térmicas ([Liu e Nagel (1998)](https://www.nature.com/articles/23819)).

“Ponto J” designa um limite de jamming para partículas repulsivas no limite de temperatura e tensão aplicada nulas. Para esferas tridimensionais sem atrito e quase monodispersas, protocolos usuais de preparação podem produzir uma fração de empacotamento limite próxima de $0{,}64$. Esse valor, porém, depende da distribuição de tamanhos e da preparação, e “random close packing” (RCP) não tem uma definição universal única. Em empacotamentos de esferas com atrito, a fração de jamming e o número médio de contatos variam com o atrito e o histórico de preparação; o número de contatos não é sempre seis ([O’Hern et al. (2003)](https://doi.org/10.1103/PhysRevE.68.011306); [Silbert (2010)](https://doi.org/10.1039/C001973A); [Kamien e Liu (2007)](https://arxiv.org/abs/cond-mat/0701343)).

O número de coordenação $Z$ é a média de contatos por partícula. No limite ideal de jamming de esferas sem atrito, a contagem de restrições fornece o valor isostático $Z_c=2D$ no limite de um sistema grande, sendo $D$ a dimensão espacial; em três dimensões, $Z_c=6$. Essa regra não se aplica sem alterações a todo empacotamento com atrito nem a sistemas finitos. Além disso, as leis de potência da coordenação e dos módulos elásticos perto do jamming dependem do potencial de interação, da preparação e da grandeza medida; expoentes e saltos de módulo não devem ser apresentados como constantes universais ([O’Hern et al. (2003)](https://doi.org/10.1103/PhysRevE.68.011306)).

---

## 7. Segregação por vibração: o efeito castanha-do-Pará

Em uma mistura vibrada, partículas grandes podem se acumular acima das pequenas. Esse padrão de segregação por tamanho é chamado de efeito castanha-do-Pará. Isso não significa que partículas grandes ou pesadas sempre subam. A direção depende da intensidade e frequência da vibração, da densidade, forma e atrito das partículas e da geometria do recipiente.

Entre os mecanismos propostos estão a percolação de partículas pequenas pelos espaços abertos pela vibração, efeitos semelhantes à flutuação causados pelo movimento e a convecção granular impulsionada pelas paredes. Eles podem competir ou atuar juntos, e sua importância depende das condições. Não há uma explicação universal em que dois mecanismos sempre cooperem, nem as partículas grandes ficam necessariamente presas na superfície ([Knight et al. (1993)](https://doi.org/10.1103/PhysRevLett.70.3728)).

Em certas condições, as partículas grandes descem: é o efeito castanha-do-Pará inverso. Alterar a vibração pode mudar a direção da segregação mesmo para a mesma mistura ([Huerta e Ruiz-Suárez (2003)](https://doi.org/10.1103/PhysRevLett.90.014302); [Ellenberger et al. (2006)](https://doi.org/10.1016/j.powtec.2006.03.012)).

---

## 8. Avalanches, ângulos de encosta e criticidade auto-organizada (SOC)

### 8.1 Ângulos da encosta em repouso e em fluxo

O atrito e o encaixe entre os grãos podem manter uma encosta granular em repouso até certa inclinação; acima dela, uma avalanche pode começar. Durante o movimento, a encosta pode parar em um ângulo menor. Os nomes e valores medidos dos ângulos de início e parada dependem da distribuição de tamanhos, umidade, recipiente, preparação e protocolo experimental. Não há um único valor fixo aplicável a toda areia.

### 8.2 O modelo de pilha de areia BTW e a criticidade auto-organizada

O modelo de pilha de areia proposto por Bak, Tang e Wiesenfeld em 1987 é um modelo de rede conhecido para estudar a criticidade auto-organizada (SOC). Grãos são adicionados lentamente à rede. Quando a altura local supera um limite, eles são redistribuídos para sítios vizinhos; novos excedentes podem desencadear uma avalanche. Nas versões em que há perda de grãos pelas bordas, a entrada lenta e o relaxamento por avalanches se repetem.

Dependendo das hipóteses, o modelo pode produzir uma faixa de tamanhos de avalanche com comportamento de lei de potência. O expoente e a distribuição, porém, dependem do modelo, da dimensão e das condições de contorno. SOC não é uma lei geral estabelecida que explique todos os fenômenos complexos, como terremotos ou oscilações do mercado. Identificar SOC em um sistema real exige evidências e testes independentes. Consulte o modelo original de [Bak, Tang e Wiesenfeld (1987)](https://doi.org/10.1103/PhysRevLett.59.381).

## 9. Aplicações de engenharia e exploração planetária

A mecânica granular é relevante para a engenharia que processa pós e partículas e também para as ciências da Terra e dos planetas. Fluxo, segregação, compactação e entupimento dependem do material, da geometria do equipamento, da umidade e das condições de operação. Por isso, a avaliação combina experimentos, modelos numéricos e dados de campo.

| Área | Exemplos de problemas com materiais granulares |
|---|---|
| Processos farmacêuticos e químicos | Fluxo de pós, segregação durante a mistura, compactação e alimentação regular |
| Engenharia civil e gestão de riscos | Movimento e deposição em fluxos de detritos, deslizamentos e avalanches |
| Construção e materiais | Granulometria e empacotamento de agregados; fluxo e conformação de pós e componentes do concreto |
| Mineração, armazenamento e transporte | Transporte de material britado, descarga de silos e moegas, formação de arcos e entupimentos |
| Ciências planetárias | Movimento do regolito, impactos e coleta de amostras em baixa gravidade |

### 9.1 O asteroide Ryugu e a mecânica do regolito

A Hayabusa2 realizou o primeiro contato com a superfície do asteroide Ryugu em fevereiro de 2019 e coletou material superficial. Em abril, acionou o Small Carry-on Impactor (SCI), que formou uma cratera artificial; em julho, um segundo contato permitiu coletar material abaixo da superfície. Foram operações distintas ([JAXA: primeiro contato](https://www.isas.jaxa.jp/en/topics/002051.html); [JAXA: cratera artificial do SCI](https://www.isas.jaxa.jp/en/topics/002146.html)).

As observações da sonda mostram Ryugu coberto por blocos e com alta porosidade, compatível com uma estrutura de pilha de detritos. Como a gravidade na superfície do asteroide é muito fraca, os papéis relativos da gravidade, dos contatos entre grãos, dos impactos e da coesão diferem dos terrestres. A importância de cada força depende do tamanho dos grãos, do estado da superfície e do movimento. Consulte [Watanabe et al. (2019)](https://doi.org/10.1126/science.aav8032) sobre a forma e a estrutura interna de Ryugu e [Arakawa et al. (2020)](https://doi.org/10.1126/science.aaz1701) sobre o experimento de impacto.

---

## 10. Conclusão: materiais granulares respondem conforme seu estado

Em repouso, a areia sustenta cargas por meio de uma rede de contatos. Em fluxo, os grãos se rearranjam; sob forte agitação, colidem repetidamente. As analogias com sólido, líquido e gás descrevem aspectos desses estados, mas a matéria granular é um sistema fora do equilíbrio cuja resposta muda com as condições.

A forma e o empacotamento dos grãos, o atrito, as colisões inelásticas e a ação externa influenciam o comportamento. Para compreender montes de areia, silos ou superfícies de asteroides, é preciso estabelecer as condições de cada caso e comparar os modelos com observações.
