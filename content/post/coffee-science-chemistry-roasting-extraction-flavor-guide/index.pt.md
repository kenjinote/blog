---
title: "A Ciência do Café: Fermentação, Termodinâmica da Torra, Hidrodinâmica da Extração e Química Sensorial"
slug: "coffee-science-chemistry-roasting-extraction-flavor-guide"
date: 2026-10-14T00:30:00+09:00
image: "eyecatch.jpg"
math: true
draft: false
tags:
  - "Ciência do café"
  - "Química orgânica"
  - "Mecânica dos fluidos"
  - "Termodinâmica"
  - "Engenharia de alimentos"
  - "Ciência sensorial"
categories:
  - "Química e Física"
  - "Ciência de Alimentos"
description: "Tratado científico definitivo sobre o café: anatomia da cereja, fermentação anaeróbica, pirólise e reação de Maillard, fluxo em meios porosos (Darcy), TDS e química da água SCA."
---

---
Uma xícara de café resulta de mudanças biológicas, de processamento, térmicas, químicas e sensoriais. Modelos de transferência de calor, escoamento e difusão ajudam a descrever parte desses processos, mas o resultado também depende do café, da torra, da água, do equipamento e do método de preparo.

```mermaid
flowchart TD
 A[Café verde e precursores] --> B[Processamento e fermentação]
 B --> C[Torra e reações químicas]
 C --> D[Moagem e escoamento poroso]
 D --> E[Extração e composição da água]
 E --> F[Aroma, sabor e sensação na boca]
```

---

### 1. Estrutura da cereja e composição do grão

#### 1.1 Camadas de tecido da cereja do café

A cereja do café tem várias camadas de tecido que mudam durante o amadurecimento e o processamento:

1. **Exocarpo:** casca externa do fruto.
2. **Mesocarpo:** polpa que contém água, açúcares e ácidos orgânicos.
3. **Mucilagem:** camada rica em pectina que envolve as sementes.
4. **Endocarpo (pergaminho):** cobertura protetora da semente.
5. **Película prateada:** película fina que pode se soltar parcialmente durante a torra.
6. **Endosperma:** semente comercializada como café verde após o processamento e a secagem.

```mermaid
flowchart TD
 A[Exocarpo] --> B[Mesocarpo]
 B --> C[Mucilagem]
 C --> D[Endocarpo: pergaminho]
 D --> E[Película prateada]
 E --> F[Endosperma: grão de café]
```

#### 1.2 Comparação geral entre arábica e canephora (robusta)

*Coffea arabica* e *Coffea canephora* (geralmente chamada de robusta no comércio) diferem, em média, na genética e na composição. As faixas abaixo são estimativas publicadas para café verde. Os valores variam conforme a variedade, a origem, a colheita e o método analítico; o nome da espécie, por si só, não prevê o sabor nem a qualidade de uma xícara.

| Componente (aprox. % da massa seca) | Arábica | Canephora/robusta |
| :--- | :---: | :---: |
| Número de cromossomos | 2n = 4x = 44 | 2n = 2x = 22 |
| Sacarose | aprox. 6–9 | aprox. 3–7 |
| Cafeína | aprox. 0,8–1,4 | aprox. 1,7–4,0 |
| Ácidos clorogênicos | aprox. 6,7–9,2 | aprox. 7,1–12,1 |
| Trigonelina | aprox. 0,6–1,2 | aprox. 0,3–0,9 |

Em média, canephora tende a apresentar mais cafeína e ácidos clorogênicos, enquanto arábica tende a ter mais sacarose e trigonelina. São tendências, não regras para todos os lotes. [Revisão sobre a composição do café verde](https://www.mdpi.com/2078-1547/7/2/19).

---

### 2. Processamento e fermentação microbiana

#### 2.1 Processo lavado: degradação da pectina

No processo lavado, a polpa e parte da mucilagem são removidas. Enzimas como pectina metilesterase (PME) e poligalacturonase (PG) participam da degradação das estruturas pécticas. As reações podem ser representadas de forma simplificada:

$$\text{Pectina metilada}\xrightarrow{\text{PME}}\text{ácido péctico}+\text{metanol}$$

$$\text{Ácido péctico}\xrightarrow{\text{PG}}\text{cadeias mais curtas de galacturonano (mais solúveis)}$$

Os microrganismos, o tempo de fermentação e o perfil sensorial variam entre produtores e lotes; as espécies e os aromas citados são exemplos, não características obrigatórias de todo café lavado.

#### 2.2 Processo natural: secagem e transferência de substâncias

No processo natural, as cerejas secam inteiras antes que as sementes sejam removidas. A velocidade de secagem depende do clima, da espessura da camada, da ventilação e do revolvimento. Água e substâncias solúveis podem se deslocar dentro do fruto, e microrganismos podem transformar parte dos substratos. A intensidade desses processos varia; o método não garante, por si só, sabor frutado ou corpo específico.

#### 2.3 Fermentação anaeróbia controlada

Em um recipiente fechado, a troca de oxigênio é limitada. Leveduras e bactérias podem transformar açúcares em ácidos e compostos voláteis. Um exemplo simplificado da formação de lactato a partir da glicose é:

$$\text{C}_6\text{H}_{12}\text{O}_6\xrightarrow{\text{glicólise}}2\,\text{CH}_3\text{COCOO}^-+2\,\text{H}^+\xrightarrow{\text{LDH}}2\,\text{CH}_3\text{CH(OH)COO}^-\quad(\text{lactato})$$

A equação ilustra uma via; não descreve toda fermentação. Temperatura, duração, pH, higiene, controle de oxigênio e matéria-prima influenciam o resultado. O processamento anaeróbio não garante notas sensoriais específicas.

```mermaid
flowchart LR
 A[Açúcares e outros substratos] --> B[Atividade microbiana]
 B --> C[Ácidos e compostos voláteis]
 B --> D[Mudanças de calor, pH e gases]
 C --> E[Secagem e desenvolvimento do grão]
 D --> E
```

---

### 3. Engenharia da torra e transferência de calor

#### 3.1 Modos de transferência de calor

Durante a torra, o calor chega ao grão por contato, convecção e radiação. Um balanço simplificado é:

$$\dot{Q}_{\text{total}}=\dot{Q}_{\text{condução}}+\dot{Q}_{\text{convecção}}+\dot{Q}_{\text{radiação}}$$

$$\dot{Q}_{\text{condução}}=h_{\text{contato}}A_{\text{contato}}(T_{\text{tambor}}-T_{\text{grão}})$$

$$\dot{Q}_{\text{convecção}}=h_{\text{convecção}}A_{\text{grão}}(T_{\text{ar}}-T_{\text{grão}})$$

$$\dot{Q}_{\text{radiação}}=\sigma\epsilon_{\text{grão}}A_{\text{grão}}(T_{\text{parede}}^4-T_{\text{grão}}^4)$$

A contribuição relativa de cada modo depende do projeto do torrador, do fluxo de ar, do tamanho do lote e do método de medição.

#### 3.2 Condução no interior do grão e primeiro crack

Uma aproximação esférica simplificada para a transferência radial de calor dentro do grão é:

$$\rho(t)c_p(T)\frac{\partial T}{\partial t}=\frac{1}{r^2}\frac{\partial}{\partial r}\left(k(T)r^2\frac{\partial T}{\partial r}\right)+\dot{q}_{\text{reação}}(T)$$

Durante a torra, o grão perde água, gera gases e modifica sua estrutura porosa. O amolecimento da parede celular às vezes é descrito como transição vítrea, mas a temperatura depende da umidade, da composição e do método de medição. O primeiro crack se refere a eventos sonoros associados a mudanças estruturais; a temperatura e o momento variam entre grãos e torradores. [Estudo sobre porosidade e propriedades termofísicas do café durante a torra](https://doi.org/10.1016/j.jfoodeng.2024.112096).

#### 3.3 RoR e DTR

A taxa de elevação (RoR) descreve a derivada temporal de uma curva de temperatura medida:

$$\text{RoR}=\frac{\mathrm{d}T_b}{\mathrm{d}t}\quad[^\circ\mathrm{C/min}]$$

A proporção do tempo de desenvolvimento (DTR) é a fração do tempo total de torra que ocorre após o primeiro crack:

$$\text{DTR}=\frac{t_{\text{total}}-t_{\text{primeiro crack}}}{t_{\text{total}}}\times100\quad[\%]$$

Essas métricas ajudam a descrever e comparar perfis de torra, mas nenhuma prevê sozinha a qualidade sensorial.

```mermaid
flowchart LR
 A[Perda de umidade] --> B[Reações e mudanças estruturais]
 B --> C[Primeiro crack: eventos sonoros]
 C --> D[Desenvolvimento até a descarga]
 D --> E[Resultado também depende do grão e do perfil]
```

---

### 4. Reações químicas durante a torra

#### 4.1 Reação de Maillard e degradação de Strecker

A reação de Maillard envolve açúcares redutores e compostos amino. A degradação de Strecker pode formar aldeídos a partir de aminoácidos. A equação a seguir é esquemática e não representa um balanço completo da reação:

$$\text{R-CH(NH}_2\text{)COOH}+\text{R'-CO-CO-R''}\longrightarrow\text{R-CHO}+\text{CO}_2+\text{R-CH(NH}_2\text{)-CO-R''}$$

Os produtos dependem dos precursores, do tempo, da temperatura e da atividade de água.

#### 4.2 Caramelização e transformação dos açúcares

Em temperaturas elevadas, os açúcares passam por várias transformações térmicas. Os produtos dependem do tempo, da temperatura, da água disponível e da matriz do grão. Aromas de caramelo não são explicados por um único composto ou por uma temperatura fixa.

#### 4.3 Ácidos clorogênicos e amargor

Os ácidos clorogênicos se transformam durante a torra e podem formar lactonas e outros produtos de degradação. Eles contribuem para o amargor, mas o amargor e a adstringência têm múltiplas causas. As faixas de temperatura associadas a essas mudanças são aproximadas e variam conforme o café e o perfil de torra; não são limites universais.

```mermaid
flowchart TD
 A[Açúcares e compostos amino] --> B[Reações de Maillard e Strecker]
 C[Açúcares] --> D[Caramelização e degradação]
 E[Ácidos clorogênicos] --> F[Lactonas e outros produtos]
 B --> G[Perfil complexo de aroma e sabor]
 D --> G
 F --> G
```

---

### 5. Moagem e escoamento em meios porosos

#### 5.1 Distribuição do tamanho das partículas

A moagem produz partículas de vários tamanhos. As partículas finas têm maior área superficial em relação à massa; as partículas grossas apresentam distâncias de transporte diferentes. A distribuição depende do moinho, do ajuste, do grão e do método de medição; ela não é sempre bimodal.

```mermaid
flowchart LR
 A[Grão de café] --> B[Moagem]
 B --> C[Partículas grossas: trajetos maiores]
 B --> D[Partículas finas: maior área superficial específica]
 C --> E[Extração conjunta no leito]
 D --> E
```

#### 5.2 Lei de Darcy e relação de Kozeny-Carman

Em condições simplificadas, a lei de Darcy descreve o escoamento através de um leito poroso:

$$Q=\frac{-k_pA}{\mu}\frac{\Delta P}{L}$$

Uma relação idealizada para a permeabilidade é:

$$k_p=\frac{\epsilon^3}{K_{\text{CK}}S_v^2(1-\epsilon)^2}$$

Um leito real de café é heterogêneo; essas equações são modelos e não preveem com exatidão cada preparo.

#### 5.3 Canais de fluxo e extração desigual

Fissuras, distribuição irregular do pó e diferenças locais de densidade podem criar caminhos com resistências hidráulicas distintas. Isso pode reduzir a uniformidade da extração; o efeito depende da moagem, da dose e do fluxo.

```mermaid
flowchart LR
 A[Distribuição irregular ou fissura] --> B[Diferenças locais de resistência]
 B --> C[Caminhos de fluxo distintos]
 C --> D[Contato desigual com a água]
```

---

### 6. Extração e transferência de massa

#### 6.1 Difusão interna segundo a segunda lei de Fick

Um modelo simplificado de difusão radial em uma partícula esférica é:

$$\frac{\partial C}{\partial t}=D_{\text{eff}}\left(\frac{\partial^2C}{\partial r^2}+\frac{2}{r}\frac{\partial C}{\partial r}\right)$$

A difusividade efetiva pode resumir a porosidade, a constrição dos poros e a tortuosidade do caminho:

$$D_{\text{eff}}=D_0\frac{\epsilon_pK_c}{\tau}$$

Para soluções diluídas, a relação de Stokes-Einstein relaciona difusão com temperatura, viscosidade e tamanho hidrodinâmico:

$$D_0=\frac{k_BT}{6\pi\mu r_H}$$

Esses modelos simplificam a estrutura do grão e a composição da bebida, que muda durante a extração.

#### 6.2 Cinética dos compostos extraídos

Solubilidade, tamanho molecular, temperatura, fluxo e estrutura das partículas influenciam a passagem de compostos para a bebida. Não existe uma sequência temporal rígida válida para todos os métodos.

```mermaid
flowchart LR
 A[A água molha as partículas] --> B[Substâncias acessíveis se dissolvem]
 B --> C[Difusão a partir do interior]
 C --> D[Tempo, temperatura e fluxo alteram o perfil]
```

---

### 7. Medição: TDS e rendimento de extração

#### 7.1 Sólidos dissolvidos e refratometria

TDS estima a proporção de substâncias dissolvidas na bebida. Como fração mássica, pode ser representado de forma simplificada:

$$\text{TDS}=\frac{M_{\text{solutos}}}{M_{\text{bebida}}}\times100\quad[\%]$$

Um refratômetro estima a concentração a partir do comportamento da luz; o resultado depende da calibração e da temperatura da amostra:

$$n_{\text{líquido}}=n_{\text{prisma}}\sin\theta_c$$

#### 7.2 Definição matemática do rendimento de extração (EY)

O rendimento estima a parcela da dose seca de café que passou para a bebida como material dissolvido:

$$\text{EY}=\frac{M_{\text{bebida}}\times\text{TDS}}{M_{\text{dose}}}\quad[\%]$$

Faixas de referência podem ajudar a comparar receitas, mas não são um ótimo universal de sabor nem garantem preferência sensorial.

```mermaid
flowchart TD
 A[Dose e água] --> B[Preparar e homogeneizar a amostra]
 B --> C[Medir TDS com aparelho calibrado]
 C --> D[Calcular EY pela massa da bebida e dose]
 D --> E[Avaliar o sabor no contexto do método]
```

---

### 8. Química da água e equilíbrio ácido-base

#### 8.1 Cálcio, magnésio e compostos do café

Minerais dissolvidos podem afetar as interações e a extração. O efeito depende da concentração, da composição total da água, do café e do método de preparo. Regras simples como “magnésio para aroma e cálcio para corpo” não são universais.

#### 8.2 Bicarbonato como tampão

O bicarbonato pode reagir com ácidos e amortecer mudanças de pH. Um equilíbrio simplificado é:

$$\text{HCO}_3^-+\text{H}_3\text{O}^+\rightleftharpoons\text{H}_2\text{CO}_3+\text{H}_2\text{O}\rightleftharpoons2\,\text{H}_2\text{O}+\text{CO}_2\uparrow$$

A acidez percebida depende em conjunto da água, do café e do preparo.

#### 8.3 Recomendações históricas da SCA para a água

As recomendações publicadas se referem a uma edição específica e não devem ser apresentadas como um ótimo químico atemporal. Uma especificação histórica da Specialty Coffee Association of America (SCAA), de 2009, indicava TDS de 75–250 mg/L (alvo 150 mg/L), dureza de cálcio de 17–85 mg/L (alvo 68 mg/L), alcalinidade próxima de 40 mg/L como CaCO₃ e pH de 6,5–7,5 (alvo 7,0). Antes de aplicar um padrão formal, consulte a edição vigente. [Documento histórico de qualidade da água, 2009](https://static1.squarespace.com/static/587af1d4db29d69a1a226b95/t/62d5e2682f806f1ecf0501d4/1658184296410/SCAE%2Bwater-standards.pdf).

```mermaid
flowchart TD
 A[Água de preparo] --> B[Cálcio e magnésio: interações]
 A --> C[Bicarbonato: capacidade tampão]
 B --> D[Composição total]
 C --> D
 D --> E[Extração e percepção também dependem do café e do método]
```

---

### 9. Compostos aromáticos e percepção sensorial

#### 9.1 Compostos voláteis e limiares olfativos

O impacto do aroma depende da concentração, do limiar de percepção e da matriz de medição. Os valores aproximados no ar abaixo são relatados em revisões e variam conforme a fonte e o método.

| Composto | Descritor aromático comum | Limiar aproximado no ar |
| :--- | :--- | :---: |
| 2-furfuriltiol | café torrado, nota sulfúrica | 0,01–0,02 ng/L |
| 2-etil-3,5-dimetilpirazina | torrado, nozes | 0,007–0,014 ng/L |
| 3-metilbutanal | malte, fruta | 2–4 ng/L |
| 4-vinilguaiacol | especiarias, cravo | 0,4–0,8 ng/L |

Os limiares, por si só, não medem a qualidade global do aroma nem o frescor. [Revisão sobre aromas do café e limiares olfativos](https://pmc.ncbi.nlm.nih.gov/articles/PMC8346979/). Um estudo relaciona mudanças no 2-furfuriltiol a reações durante o armazenamento; a diminuição desse composto não explica, sozinha, todas as alterações de frescor. [Estudo sobre tióis e melanoidinas](https://pubmed.ncbi.nlm.nih.gov/11782201/).

#### 9.2 Vias ortonasal e retronasal

A percepção ortonasal ocorre ao inspirar o aroma que vem da xícara. A percepção retronasal ocorre quando compostos voláteis passam da boca para a cavidade nasal ao beber e engolir. O cérebro integra olfato, paladar e sensações na boca para formar a experiência de sabor.

```mermaid
flowchart LR
 A[Café na xícara] --> B[Olfação ortonasal]
 A --> C[Paladar e sensação na boca]
 C --> D[Olfação retronasal ao beber]
 B --> E[Integração sensorial]
 D --> E
 C --> E
```

#### 9.3 Coffee Taster's Flavor Wheel da WCR/SCA

A Coffee Taster's Flavor Wheel, desenvolvida em colaboração entre a World Coffee Research e a Specialty Coffee Association em 2016, oferece um vocabulário compartilhado para descrever impressões sensoriais. É uma ferramenta de comunicação e calibração, não um instrumento que mede o sabor nem transforma impressões subjetivas em fatos químicos. [Página oficial da Flavor Wheel da SCA](https://sca.coffee/store/flavor-wheel).

---

### 10. Conclusão: física e química em uma xícara

As características de uma xícara surgem da interação entre processos biológicos, microbianos, térmicos, químicos e sensoriais. Equações e medições ajudam a descrever alguns deles, mas não substituem a diversidade do café, a degustação e as preferências das pessoas.

## Referências e leituras complementares

- [Revisão sobre composição do café verde e diferenças entre variedades](https://www.mdpi.com/2078-1547/7/2/19)
- [Revisão sobre fermentação e microrganismos do café](https://doi.org/10.1016/J.AFRES.2022.100253)
- [Mudanças nos ácidos clorogênicos durante a torra](https://pubs.acs.org/doi/10.1021/jf102110u)
- [Modelo de extração do café, University of California, Davis](https://escholarship.org/uc/item/8cd8n7j8)
- [Porosidade e propriedades termofísicas durante a torra](https://doi.org/10.1016/j.jfoodeng.2024.112096)
