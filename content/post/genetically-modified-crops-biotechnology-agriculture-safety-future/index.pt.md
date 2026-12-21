---
title: "Ciência dos Cultivos Transgênicos e Edição Genômica: Princípios Moleculares, Biossegurança, Legislação e Segurança Alimentar"
slug: "genetically-modified-crops-biotechnology-agriculture-safety-future"
date: "2026-10-04T00:00:00+09:00"
lastmod: "2026-10-04T00:00:00+09:00"
author: "Kenji"
description: "Tratado científico abrangente sobre culturas geneticamente modificadas e edição gênica por CRISPR-Cas9. Bioquímica de toxinas Bt, resistência ao glifosato, equivalência substancial, fluxo gênico, políticas internacionais e os desafios alimentares para 2050."
categories: ["biotechnology", "agriculture-science"]
tags: ["gmo", "genetic-engineering", "genome-editing", "crispr-cas9", "food-safety", "sustainable-agriculture", "biosecurity"]
draft: false
eyecatch: "eyecatch.jpg"
image: eyecatch.jpg
---
## Introdução: A biotecnologia vegetal em contexto

As culturas agrícolas mudaram ao longo de milênios por seleção, cruzamentos e práticas agrícolas. A domesticação alterou características das plantas e a frequência de variantes genéticas, mas não foi uma reescrita deliberada do genoma no sentido atual; seus resultados também variaram entre culturas e ambientes.

As técnicas de DNA recombinante e, mais tarde, a edição genômica ofereceram maneiras diferentes de estudar e desenvolver características. O resultado de uma edição depende do alvo, da ferramenta, do reparo celular e da seleção das plantas. Um método direcionado não significa que toda alteração seja perfeitamente precisa ou livre de efeitos não intencionais.

Essas tecnologias levantam questões sobre mecanismos biológicos, segurança de cada produto, efeitos ambientais, economia e regulação. As opiniões públicas não são explicadas apenas pelo conhecimento. Este artigo examina evidências, contexto e limites sem generalizar benefícios ou riscos para todos os produtos.

```mermaid
flowchart TD
    BIO["Visão geral"]
    BIO --> M1["Mecanismos moleculares"]
    BIO --> M2["Segurança do produto e ambiente"]
    BIO --> M3["Economia e regulação"]
    BIO --> M4["Agricultura e clima"]
    M1 & M2 & M3 & M4 --> S["Evidências, contexto e limites"]
```

---

## Capítulo 1: História do melhoramento e princípios do DNA recombinante

### 1.1 Domesticação, cruzamentos e mutações induzidas

Desde o início da agricultura, as pessoas selecionam plantas por características como produtividade, sabor e facilidade de colheita. O milho foi domesticado a partir do teosinto; uma mudança no regulador de transcrição *tga1* foi importante para expor os grãos antes cobertos por glumas duras. Ainda assim, a domesticação não foi causada por um único gene, mas por várias mudanças genéticas e seleção acumulada. ([Wang et al., Nature 2005](https://www.nature.com/articles/nature03863))

No cruzamento, melhoristas acasalam linhagens parentais e selecionam características desejadas na descendência. A heterose, em que um híbrido F1 pode superar os pais em certos traços, contribuiu para ganhos de produtividade em algumas culturas. A transferência de genes por cruzamento costuma ser limitada a espécies e materiais de melhoramento compatíveis; cruzamentos amplos e técnicas como resgate de embriões podem superar algumas barreiras. Uma região indesejada próxima ao gene de interesse pode ser transferida junto (arrasto de ligação), mas isso não é inevitável nem leva sempre um prazo fixo para ser eliminado.

O melhoramento por mutação induz variação genética com radiação ou substâncias químicas e seleciona variantes úteis numa população. Não visa previamente uma mutação específica; seleção e, quando necessário, cruzamento e avaliação fazem parte do processo. Isso não equivale a destruir uniformemente todo o genoma: plantas com alterações indesejadas podem ser descartadas. A base FAO/IAEA registra variedades mutantes que países participantes relataram como oficialmente lançadas. ([Base de Variedades Mutantes FAO/IAEA](https://nucleus.iaea.org/Sites/Mvd/SitePages/Home.Aspx))

```mermaid
flowchart TD
 WILD["Plantas silvestres"] --> SEL["Domesticação e seleção: traços de colheita e grãos"]
 SEL --> CROSS["Cruzamentos: seleção de material compatível"]
 CROSS --> MUT["Mutagênese: seleção de variação induzida"]
 MUT --> RDNA["DNA recombinante: introduzir uma construção planejada"]
 RDNA --> EDIT["Edição genômica: alterar locais-alvo; resultados dependem do método"]
```

### 1.2 Ferramentas do DNA recombinante

A tecnologia de DNA recombinante tornou possível unir fragmentos de DNA in vitro e criar moléculas que podem se replicar e ser mantidas em células. Enzimas de restrição reconhecem e cortam sequências específicas; os sítios de reconhecimento e as extremidades produzidas variam, e nem todas reconhecem sequências palindrômicas. DNA ligases unem covalentemente as extremidades do DNA; conforme a enzima, o cofator pode ser ATP ou NAD+. Plasmídeos e fagos podem atuar como vetores para levar DNA a células hospedeiras e permitir sua replicação ou manutenção.

Em 1973, Stanley Cohen, Annie Chang, Herbert Boyer e Robert Helling uniram in vitro fragmentos cortados por enzimas de restrição provenientes de plasmídeos diferentes e introduziram plasmídeos recombinantes funcionais em *E. coli*. O experimento mostrou que material genético de origens distintas podia ser combinado e mantido em bactérias; não significou que já existia uma tecnologia geral para transferir qualquer gene individual exatamente como projetado. ([Cohen et al., PNAS 1973](https://pmc.ncbi.nlm.nih.gov/articles/PMC427208/))

### 1.3 Métodos de transferência de DNA para plantas: Agrobacterium e biobalística

Dois métodos representativos para introduzir DNA em plantas são a transferência mediada por *Agrobacterium* e o bombardeamento de partículas. A disponibilidade e a eficiência dependem da espécie, cultivar, tecido e protocolo.

#### ① Transformação mediada por *Agrobacterium tumefaciens*

Algumas linhagens de *Agrobacterium* transferem T-DNA de um plasmídeo Ti para células vegetais e podem causar galha-do-colo. A transformação usa linhagens e vetores desarmados, sem regiões causadoras de tumor, e posiciona o gene de interesse entre as bordas do T-DNA. Produtos dos genes *vir* ajudam a formar e transferir T-DNA de fita simples. Ele chega ao núcleo e pode integrar-se aleatoriamente ao genoma; o mecanismo não é uma via única e simples. ([Gelvin 2012](https://pmc.ncbi.nlm.nih.gov/articles/PMC3355731/), [van Kregten et al. 2016](https://www.nature.com/articles/nplants2016164))

Os primeiros estudos focaram bastante em dicotiledôneas, mas a transformação de arroz mediada por *Agrobacterium* foi relatada em 1994. Hoje o método é usado em muitas culturas, inclusive monocotiledôneas. A eficiência depende da cultivar e das condições experimentais; não é sempre alta nem resulta necessariamente em poucas cópias. ([Hiei et al. 1994](https://onlinelibrary.wiley.com/doi/10.1046/j.1365-313X.1994.6020271.x))

```mermaid
flowchart LR
AGRO["Agrobacterium modificado"] --> TDNA["Formação e transferência de T-DNA"]
TDNA --> NUC["Entrada no núcleo e integração aleatória"]
NUC --> CALLUS["Cultura de tecidos e regeneração"]
CALLUS --> SELECT["Seleção e avaliação de células transformadas"]
```

#### ② Bombardeamento de partículas (gene gun)

Este método físico acelera partículas, geralmente de ouro ou tungstênio revestidas com DNA, contra o tecido vegetal. Sanford e colegas descreveram uma forma inicial em 1987. Partículas, equipamento e condições variam conforme o protocolo; não há tamanho ou pressão universal. A integração também varia e pode gerar inserções complexas. O método foi amplamente usado para transformar plastídios, inclusive cloroplastos. ([Sanford et al. 1987](https://doi.org/10.1080/02726358708904533), [Ye et al. 1990](https://pubmed.ncbi.nlm.nih.gov/2103474/))

### 1.4 Cassetes de expressão
Um cassete pode conter promotor, sequência codificadora, região terminadora/de processamento de RNA e marcador de seleção. A otimização de códons não garante, por si só, maior expressão; alguns projetos permitem remover marcadores posteriormente, mas isso não é universal.

---

## Capítulo 2: Bioquímica das características transgênicas

### 2.1 Tolerância a herbicidas: glifosato e glufosinato

Culturas tolerantes podem facilitar o controle de plantas daninhas nas condições de uso registradas. O desempenho depende da cultura, da planta daninha, do produto e da aplicação; a dependência repetida de um mesmo mecanismo pode selecionar plantas resistentes.

#### ① Tolerância ao glifosato

O glifosato inibe a EPSPS da via do shikimato, usada por plantas e muitos microrganismos para sintetizar aminoácidos aromáticos. A EPSPS usa S3P e PEP como substratos. O glifosato se liga ao sítio de PEP: é competitivo em relação ao PEP e incompetitivo em relação ao S3P. Animais não possuem essa via e obtêm esses aminoácidos da dieta. ([Estudo estrutural](https://pmc.ncbi.nlm.nih.gov/articles/PMC2665107/))

Culturas Roundup Ready expressam CP4-EPSPS da linhagem CP4 de *Agrobacterium* sp. A enzima é menos sensível ao glifosato e pode manter atividade, permitindo tolerância sob condições registradas, mas não imunidade completa. ([Estudo de CP4-EPSPS](https://pmc.ncbi.nlm.nih.gov/articles/PMC6333898/))

```mermaid
flowchart TD
PEP["Fosfoenolpiruvato (PEP)"] & S3P["Shikimato-3-fosfato (S3P)"] --> ENZEnzima EPSPS
GLY["Glifosato"] -. "liga-se ao sítio PEP e inibe" .-> ENZ
ENZ -- "a inibição interrompe a via" --> ARO["menor síntese de aminoácidos aromáticos"]
CP4["CP4-EPSPS introduzida"] -- "menos sensível ao glifosato" --> BYPASS["Cultura tolera o uso registrado"]
```

#### ② Tolerância ao glufosinato

O glufosinato relaciona-se à fosfinotricina (PPT) microbiana e inibe a glutamina sintetase (GS), envolvida na assimilação de nitrogênio pela planta. Isso pode acumular amônia e reduzir glutamina. ([Avaliação da PAT pela EPA](https://archive.epa.gov/scipoly/sap/meetings/web/pdf/pipinertenvironmentalriskassessment11-18-05.pdf#page=2))

Os genes introduzidos *pat* e *bar* codificam PAT. Com acetil-CoA, a PAT N-acetila o PPT e o transforma em produto que não inibe a GS. *pat* está associado a *Streptomyces viridochromogenes* e *bar* a *S. hygroscopicus*. ([Avaliação da FAO](https://www.fao.org/fileadmin/user_upload/gmfp/docs/A1081-GM-AppR-SD1.pdf#page=10))

### 2.2 Resistência a insetos: Proteínas Cry de Bacillus thuringiensis

Culturas Bt expressam proteínas Cry inseticidas derivadas da bactéria do solo *Bacillus thuringiensis* e podem controlar pragas-alvo suscetíveis. Conforme a cultura, a pressão da praga e o manejo local, podem reduzir algumas aplicações de inseticidas químicos. O manejo integrado de pragas, o manejo da resistência e a avaliação de efeitos em organismos não alvo continuam necessários. ([EPA sobre culturas Bt e manejo da resistência](https://www.epa.gov/regulation-biotechnology-under-tsca-and-fifra/insect-resistance-management-bt-plant-incorporated))

Para algumas proteínas Cry, o precursor cristalino ingerido é solubilizado ou processado no intestino médio do inseto-alvo; depois, a proteína ativa interage com componentes da superfície celular. Em um estudo de Cry1Ab, a ligação a um receptor semelhante à caderina favoreceu a clivagem proteolítica e a formação de um pré-poro oligomérico. A formação de poros é um modelo representativo; receptores e detalhes variam entre proteínas Cry e espécies-alvo. A disfunção intestinal pode afetar a alimentação e a sobrevivência, mas a resposta e o tempo não se generalizam para toda proteína Cry e inseto. ([Estudo primário sobre Cry1Ab](https://pubmed.ncbi.nlm.nih.gov/11904158/))

A segurança não pode ser comprovada por uma única afirmação, como a de que toda proteína é destruída imediatamente pelo ácido gástrico ou de que organismos não alvo não possuem receptores relevantes. Cada cultura e característica são avaliadas quanto à toxicidade e alergenicidade da proteína introduzida, composição do alimento, expressão, exposição alimentar e ambiental e efeitos pertinentes em organismos não alvo. ([Orientação da EPA para avaliar riscos a artrópodes não alvo](https://www.epa.gov/sites/default/files/2015-09/documents/tier-based-testing.pdf))

```mermaid
flowchart TD
 INGEST["Larvas suscetíveis ingerem tecido de plantas Bt"] --> PROCESS["A ativação de Cry varia conforme toxina, inseto e intestino"]
 PROCESS --> BIND["Cry ativo pode ligar-se a receptores de insetos suscetíveis"]
 BIND --> MODE["Via representativa: oligomerização e poros de membrana"]
 MODE --> EFFECT["Disfunção intestinal pode afetar alimentação e sobrevivência"]
 MAMMAL["Exposição de mamíferos: avaliar caso a caso"]
```

### 2.3 Resistência viral e biofortificação
- **Mamão Rainbow e SunUp**: expressam um gene da proteína do capsídeo do PRSV e mostraram resistência a vários isolados havaianos. O silenciamento gênico pós-transcricional dependente de sequência contribui para isso; não significa imunidade completa a todas as estirpes.
- **Arroz Dourado**: foi desenvolvido para produzir β-caroteno, precursor da vitamina A, no endosperma. A variante de *psy* difere entre as primeiras linhagens e o Golden Rice 2; *crtI* é de origem bacteriana. Uma avaliação de segurança não prova, por si só, redução da deficiência numa população; o efeito também depende do consumo e da biodisponibilidade.

Fontes: [Primary PRSV study](https://www.microbiologyresearch.org/content/journal/jgv/10.1099/0022-1317-82-11-2827); [PRSV review](https://pmc.ncbi.nlm.nih.gov/articles/PMC6640413/).

### 2.4 Biofortificação: Arroz Dourado

A deficiência de vitamina A é um problema de saúde pública em partes da África e do Sudeste Asiático. O endosperma do arroz polido contém pouquíssimo β-caroteno, uma provitamina A. A OMS estima que 250 mil a 500 mil crianças com deficiência ficam cegas a cada ano. ([OMS](https://www.who.int/data/nutrition/nlis/info/vitamin-a-deficiency))

O Arroz Dourado foi desenvolvido para produzir β-caroteno no endosperma. As primeiras linhagens usaram *psy* do narciso e *crtI* de *Pantoea ananatis* (antes *Erwinia uredovora*). O Arroz Dourado 2 usou *psy* do milho para elevar os carotenoides. CrtI conduz reações do fitoeno em direção ao licopeno; enzimas próprias do arroz podem depois converter o licopeno em β-caroteno. ([Estudo inicial](https://pubmed.ncbi.nlm.nih.gov/11880581/), [estudo do Arroz Dourado 2](https://www.nature.com/articles/nbt1082))

O organismo converte β-caroteno em vitamina A, mas a quantidade disponível depende também do preparo e da dieta. A Health Canada não avaliou se o GR2E reduz a deficiência em uma população. É uma fonte potencial, não um tratamento comprovado nem uma quantidade fixa garantida por porção. ([Avaliação do GR2E](https://www.canada.ca/en/health-canada/services/food-nutrition/genetically-modified-foods-other-novel-foods/approved-products/golden-rice-gr2e.html))

```mermaid
flowchart LR
GGPP["Difosfato de geranilgeranila (GGPP)"] -- "psy" --> PHY["Fitoeno"]
PHY -- "crtI" --> LYCO["Licopeno"]
LYCO -- "enzimas do arroz" --> BETA["β-caroteno"]
BETA --> VITA["Vitamina A; disponibilidade depende da dieta"]
```

### 2.5 Tolerância à seca: milho MON 87460
O milho comercial MON 87460 (DroughtGard) expressa o gene *cspB* da bactéria do solo *Bacillus subtilis*. A proteína CSPB, que se liga ao RNA, deve ajudar a estabilizá-lo e a apoiar a função celular sob estresse; porém, o mecanismo detalhado de tolerância à seca nessa cultura ainda não está completamente estabelecido. ([avaliação da Agência Canadense de Inspeção de Alimentos](https://inspection.canada.ca/en/plant-varieties/plants-novel-traits/approved-under-review/decision-documents/dd2010-82))

Em ensaios de campo realizados de 2009 a 2011, o rendimento médio de grãos foi 6% maior que o do controle convencional sob disponibilidade limitada de água. Isso se associou a menor crescimento foliar e uso de água perto da emissão dos estilos-estigmas, além de mudanças no crescimento da espiga e no número de grãos. Não houve diferença consistente com irrigação suficiente. O MON 87460 também pode perder rendimento quando falta água, sobretudo em fases sensíveis como florescimento e enchimento dos grãos. Os dados não demonstram manutenção permanente da fotossíntese nem prevenção total dos danos da seca. ([estudo de campo](https://pubmed.ncbi.nlm.nih.gov/25210866/))

---

## Capítulo 3: Diferenciação: Transgênicos vs Edição Genômica CRISPR

## Capítulo 3: Edição direcionada do genoma
### 3.1 Alteração dirigida

“OGM convencional” e “edição genômica” não são categorias uniformes e mutuamente exclusivas. Aqui distinguimos a transformação típica que introduz DNA dos métodos que alteram uma sequência escolhida com uma nuclease direcionada. Na transformação, a posição de inserção e o número de cópias podem não ser totalmente controlados; por isso, as linhagens resultantes são selecionadas e caracterizadas. A edição genômica direciona a mudança a uma região escolhida, mas os resultados de reparo variam; alterações fora do alvo e mudanças grandes no próprio alvo também podem precisar de avaliação. ([Avaliação da EFSA sobre plantas editadas](https://www.efsa.europa.eu/en/news/existing-guidance-appropriate-assessment-genome-editing-plants))

| Critério | Transformação típica com DNA introduzido | Exemplos de edição genômica direcionada |
| :--- | :--- | :--- |
| **Projeto da mudança** | Acrescenta uma sequência ou característica com DNA introduzido; dependendo do método, a posição de inserção pode ser difícil de controlar. | Altera uma região escolhida com nuclease ou outra ferramenta. SDN-1/2/3 diferem no uso de molde e na inserção de DNA. |
| **DNA externo** | O DNA introduzido costuma permanecer na linhagem final; também pode ocorrer cisgênese de um doador sexualmente compatível. | Alguns métodos não usam DNA externo, mas a entrega e o cruzamento afetam o que permanece. É preciso verificar a linhagem final. |
| **Natureza da mudança** | O local de inserção, o número de cópias e a expressão podem variar por linhagem e são caracterizados em cada uma. | Algumas edições são de tipos que também podem surgir por variação natural ou melhoramento convencional, mas a mutação específica e o efeito biológico não são automaticamente iguais. |
| **Detecção e origem** | Sequências introduzidas ou suas junções podem muitas vezes ser detectadas quando são conhecidas. | A sequência isolada pode não revelar como uma pequena variante foi produzida. Detectabilidade e determinação da origem são questões distintas; registros e validação também importam. |

Uma edição direcionada não significa que todos os resultados sejam perfeitamente previsíveis nem que o método garanta segurança. A avaliação deve considerar o produto final e o uso pretendido.

### 3.2 ZFN, TALEN e CRISPR-Cas
ZFN e TALEN reconhecem alvos por proteínas; CRISPR-Cas usa RNA guia. SpCas9 costuma exigir um PAM como NGG; outros Cas têm requisitos diferentes.


Essas nucleases cortam locais escolhidos do DNA, e o reparo celular produz as alterações resultantes. Cada aplicação exige avaliar desenho, entrega, eficiência e alterações não intencionais; a especificidade nem sempre é garantida. O estudo de 2012 mostrou Cas9, de um sistema CRISPR bacteriano, como enzima de corte de DNA programável por RNA.
Fontes: [Jinek et al. (2012)](https://pubmed.ncbi.nlm.nih.gov/22745249/).

### 3.3 Categorias SDN e regulação

As categorias SDN descrevem o projeto de edições com nucleases direcionadas, mas não correspondem necessariamente, uma a uma, às categorias jurídicas de cada jurisdição.

| Categoria | Molde de reparo | Resultado típico | Ressalva |
| :--- | :--- | :--- | :--- |
| **SDN-1** | Nenhum | O reparo no corte pode gerar pequenas inserções ou deleções. | O tamanho varia; verifique se o DNA de entrega permanece na linhagem final. |
| **SDN-2** | Molde curto | Pequena alteração orientada pelo molde. | Verifique o tipo de molde e a sequência final. |
| **SDN-3** | Fragmento maior de DNA | Inserção de DNA em um local escolhido. | Conforme origem e projeto, o resultado pode ser cisgênico ou transgênico. |

A regulamentação varia conforme jurisdição, produto final, DNA residual e uso. A UE adotou regras para plantas de mutagênese direcionada e cisgênese em 17 de junho de 2026; elas entraram em vigor em 16 de julho de 2026 e serão aplicadas a partir de 17 de julho de 2028. Até lá, valem as regras atuais para OGM; atos de implementação estão sendo preparados. ([Comissão Europeia: legislação](https://food.ec.europa.eu/plants/new-genomic-techniques/legislation-plants_en))

O Japão publica notificações de alimentos editados, como tomate com mais GABA e pargo-vermelho com maior parte comestível. Notificação ou mudança de composição não comprova, por si só, benefício à saúde. ([Lista do Ministério da Saúde do Japão](https://www.mhlw.go.jp/stf/seisakunitsuite/bunya/kenkou_iryou/shokuhin/bio/genomed/newpage_00010.html))

### 3.4 Edição de bases e prime editing
Editores de bases geralmente visam mudanças C→T ou A→G sem provocar intencionalmente uma quebra de dupla fita; nick de fita simples, alterações acompanhantes na janela e efeitos fora do alvo ainda podem ocorrer. Prime editing combina Cas9 nickase, transcriptase reversa e pegRNA para inserir substituições, inserções ou deleções, com eficiência e subprodutos variáveis conforme organismo e alvo.

Fontes: [Komor et al. (2016)](https://www.nature.com/articles/nature17946); [Anzalone et al. (2019)](https://pmc.ncbi.nlm.nih.gov/articles/PMC6907074/); [Plant prime-editing review](https://academic.oup.com/jxb/article/75/17/5344/7609109).

### 3.5 Exemplos e limites
O Japão publica notificações de tomate com mais GABA e peixes editados com características alteradas de crescimento ou porção comestível; aumentar um componente não comprova benefício clínico. Em 2016, o USDA-APHIS considerou que um cogumelo anti-escurecimento descrito em pedido específico não era regulado pelas regras de pragas vegetais então administradas pela agência; isso não foi aprovação mundial de segurança. Pesquisas para reduzir certos alérgenos não provam que o alimento seja livre de alérgenos ou seguro para todos; doença celíaca não é uma alergia comum ao trigo.

Fontes: [USDA-APHIS response](https://www.aphis.usda.gov/sites/default/files/15-321-01_air_response_signed.pdf#page=1).

## Capítulo 4: Panorama global e impactos socioeconômicos
Segundo a ISAAA, em 2024 mais de 20 culturas biotecnológicas/GM foram cultivadas em 31 países; os Estados Unidos registraram a maior área, 79,9 milhões de hectares. O valor pertence a uma série de dados específica e não deve ser comparado diretamente a estimativas com definições ou cobertura de culturas diferentes. ([ISAAA Brief 57](https://isaaa.org/resources/publications/briefs/57/); [resumo da ISAAA de 2024](https://www.isaaa.org/kc/cropbiotechupdate/article/default.asp?ID=21764))

Para 1996–2020, a PG Economics estimou um aumento acumulado de US$ 261,3 bilhões na renda agrícola, atribuindo 72% a ganhos de produção/rendimento e 28% à redução de custos. No mesmo período, estimou 748,6 milhões de kg (7,2%) a menos de ingredientes ativos de pesticidas e EIQ 17,3% menor em comparação com um cenário convencional modelado. São estimativas dependentes dos métodos e pressupostos do relatório, não efeitos universais medidos em todos os lugares. O plantio direto não é exclusivo de sistemas GM, e os resultados de solo e carbono dependem do local e do manejo. ([relatório da PG Economics](https://pgeconomics.co.uk/pdf/Globalimpactbiotechcropsfinalreportoctober2022.pdf); [análise revisada por pares sobre pesticidas](https://pmc.ncbi.nlm.nih.gov/articles/PMC9578716/))

A concentração varia conforme cultura, país, ano e definição do mercado. A possibilidade de replantar sementes colhidas depende da legislação nacional, da proteção de variedades ou patentes e dos termos de compra; não há uma proibição única aplicável a todos os agricultores e sementes GM. ([OCDE](https://www.oecd.org/en/publications/concentration-in-seed-markets_9789264308367-en.html); [FAQ da UPOV](https://www.upov.int/en/plant-variety-protection/learn/faqs/))

---

## Capítulo 5: Avaliação de segurança alimentar e consenso científico
**Equivalência substancial**: Cada alimento é avaliado caso a caso em comparação com um equivalente convencional adequado, considerando alterações intencionais e não intencionais. A comparação não garante automaticamente ausência de risco.
**Toxicidade e alergenicidade**: Os dados e ensaios adicionais dependem do produto e da característica. A avaliação de alergenicidade combina várias evidências; uma pesquisa de sequências ou um ensaio com pepsina não prevê sozinho uma alergia. Não existe uma regra universal de degradação completa em dois minutos.
**Leitura das evidências**: O relatório de 2016 das National Academies dos EUA não encontrou evidências fundamentadas de diferenças nos riscos para a saúde entre as culturas geneticamente modificadas então disponíveis e as convencionais, mas reconheceu limites para detetar efeitos subtis ou de longo prazo. A OMS recomenda avaliar cada alimento caso a caso, sem generalizar para todos os alimentos GM.
- **Como interpretar dois estudos frequentemente citados**: A Royal Society considerou que o estudo de Pusztai tinha falhas metodológicas e não permitia tirar conclusões; o artigo de Séralini foi retratado em 2013 porque os dados foram considerados inconclusivos e as conclusões, pouco fiáveis. Isso não demonstra fraude nem permite generalizar sobre todos os alimentos GM.

---

## Capítulo 6: Avaliação de riscos ecológicos e biossegurança
- **Protocolo de Cartagena**: O procedimento de acordo prévio informado aplica-se, em regra, antes do primeiro movimento transfronteiriço intencional de um OVM destinado à introdução deliberada no ambiente do país importador. Alimentos/rações, processamento, trânsito e uso confinado têm regras ou exceções próprias.
- **Organismos não alvo**: Avaliações dos EUA estimaram baixo ou insignificante, nas condições estudadas, o risco para populações de monarcas associado ao pólen de certos eventos de milho Bt. Isso não é uma conclusão universal para todos os eventos, insetos ou regiões.
- **Fluxo gênico**: O cruzamento depende da espécie, de parentes compatíveis e do local. Plantas espontâneas e cruzamentos de canola foram documentados; frequência e efeitos ecológicos devem ser avaliados separadamente. As distâncias de isolamento variam.
- **Gestão da resistência**: O uso repetido de herbicidas com modos de ação semelhantes pode selecionar plantas daninhas resistentes. Refúgios sem Bt podem retardar a resistência sob certas premissas, mas não a impedem com garantia; exigências variam conforme característica, praga e região.

## Capítulo 7: Comparação dos sistemas regulatórios

### 4.1 Indicadores de adoção da ISAAA

O relatório e o resumo da ISAAA informam que, em 2024, mais de 20 culturas biotecnológicas/GM foram cultivadas em 31 países. Os Estados Unidos registraram a maior área, 79,9 milhões de hectares. O número pertence a uma série específica de relatórios de 2024 e não deve ser comparado diretamente a estimativas com definições ou cobertura de culturas diferentes. As áreas e participações de 2019 citadas adiante são dados históricos, não taxas atuais. ([ISAAA Brief 57](https://isaaa.org/resources/publications/briefs/57/), [resumo de 2024 por cultura e país](https://www.isaaa.org/kc/cropbiotechupdate/article/default.asp?ID=21764))

### 4.2 Principais países produtores

O resumo da ISAAA de 2024 lista Brasil, Argentina, Índia e Canadá depois dos Estados Unidos entre os principais produtores. Área, composição de culturas e proporções de adoção devem ser associadas a um ano e a uma série de dados específicos. A posição em um ano não prova que uma característica seja indispensável à agricultura de um país nem explica suas motivações políticas. Tratar a Europa como um padrão único oculta diferenças entre países, culturas e usos aprovados. ([Resumo da ISAAA de 2024](https://www.isaaa.org/kc/cropbiotechupdate/article/default.asp?ID=21764))

### 4.3 Avaliação da produtividade, economia e plantio direto

O relatório da PG Economics estima que, entre 1996 e 2020, a renda agrícola acumulada aumentou US$ 261,3 bilhões: atribui 72% a ganhos de produtividade/produção, incluindo a soja de segunda safra na América do Sul, e 28% à redução de custos. Em comparação com um cenário modelado de culturas convencionais, estima também 748,6 milhões de kg a menos de ingrediente ativo (7,2%) e redução de 17,3% no EIQ. São estimativas conforme os métodos e pressupostos do relatório, não efeitos universais medidos nem números de consenso independente. ([Relatório da PG Economics](https://pgeconomics.co.uk/pdf/Globalimpactbiotechcropsfinalreportoctober2022.pdf), [análise revisada por pares sobre pesticidas](https://pmc.ncbi.nlm.nih.gov/articles/PMC9578716/))

Culturas tolerantes a herbicidas podem influenciar o controle de plantas daninhas e o preparo do solo, mas a adoção de plantio direto ou conservação também depende da cultura, região, manejo e pressão de plantas daninhas. O plantio direto não é exclusivo de sistemas GM; carbono do solo e gases de efeito estufa variam conforme solo, clima e manejo.

### 4.4 Concentração do agronegócio e soberania das sementes

Discussões sobre concentração nos mercados de sementes e características devem indicar cultura, país, ano e se incluem sementes guardadas pelos agricultores. Uma análise da OCDE publicada em 2018, baseada sobretudo em dados de 2016, encontrou variação por cultura e país; mercados de características GM podiam ser mais concentrados que mercados de sementes. Ela não sustenta uma afirmação global atual de que quatro empresas controlem a maior parte das sementes e dos pesticidas. ([OCDE](https://www.oecd.org/en/publications/concentration-in-seed-markets_9789264308367-en.html))

A possibilidade de replantar sementes colhidas depende da legislação nacional, da proteção de cultivares ou patentes, do contrato de compra e da cultura. A exceção da UPOV para sementes guardadas na fazenda é opcional aos membros sob certas condições; não há uma regra única para todos. A Suprema Corte dos EUA julgou um caso específico de propagação não autorizada de sementes patenteadas. Preços, opções, variedades locais e autonomia dos agricultores são questões políticas relevantes, mas adotar culturas GM não significa, por si só, que todos tenham de comprar sementes e pesticidas de uma empresa todo ano. ([FAQ da UPOV](https://www.upov.int/en/plant-variety-protection/learn/faqs/), [decisão dos EUA](https://www.govinfo.gov/content/pkg/USREPORTS-569/pdf/USREPORTS-569-278.pdf))

### 5.1 Equivalência substancial e avaliação caso a caso

A diretriz do Codex compara um alimento derivado de planta com DNA recombinante a um equivalente convencional apropriado, considerando mudanças intencionais e não intencionais. A comparação inicia a avaliação de segurança; não declara automaticamente que o alimento é seguro por ser semelhante nem prova risco zero. Toxicidade, possível alergenicidade, componentes nutricionalmente importantes e estabilidade do material genético introduzido são avaliados com dados específicos do produto. ([Diretriz do Codex](https://www.who.int/docs/default-source/food-safety/food-genetically-modified/cxg-045e.pdf), [visão geral da OMS](https://www.who.int/news-room/questions-and-answers/item/FAQ-genetically-modified-foods))

### 5.2 Avaliação de toxicidade, alergenicidade e composição

As evidências e os estudos adicionais dependem da característica introduzida, do uso alimentar previsto e do conhecimento disponível. Não há uma bateria idêntica de testes de toxicidade aguda obrigatória para todo alimento GM, nem uma sequência uniforme de ensaios como a dos medicamentos.

A possível alergenicidade de uma nova proteína é avaliada por várias evidências: organismo de origem, semelhança com alérgenos conhecidos e propriedades como digestibilidade e estabilidade ao calor. Buscas por similaridade de sequência e testes de digestão com pepsina são indícios, não previsores definitivos isolados. Não existe regra universal que exija degradação completa de toda proteína em dois minutos a pH 1,2. Quando pertinente, também se comparam nutrientes e compostos tóxicos ou antinutricionais próprios da cultura. ([Diretriz do Codex](https://www.who.int/docs/default-source/food-safety/food-genetically-modified/cxg-045e.pdf))

### 5.3 Como interpretar as evidências científicas

O relatório de 2016 das National Academies dos EUA não encontrou evidências fundamentadas de diferença nos riscos à saúde humana entre culturas geneticamente modificadas então disponíveis comercialmente e culturas obtidas por melhoramento convencional. Também reconheceu limites para detectar efeitos sutis ou de longo prazo. A OMS informa que alimentos GM atualmente comercializados passaram por avaliações de segurança, mas ressalta que cada alimento deve ser avaliado caso a caso. Isso não é uma garantia incondicional para todas as culturas e características. ([National Academies 2016](https://www.nationalacademies.org/news/genetically-engineered-crops-experiences-and-prospects-new-report), [OMS](https://www.who.int/news-room/questions-and-answers/item/FAQ-genetically-modified-foods))

### 5.4 O que os estudos de Pusztai e Séralini podem — e não podem — mostrar

Os dois estudos aparecem em debates sobre segurança de alimentos GM; resultados e limitações devem ser separados:
- **Estudo de Pusztai com batata GM:** os resultados de alimentação de ratos foram publicados como carta de pesquisa em *The Lancet* em 1999. A Royal Society apontou falhas de desenho, execução e análise, recomendou não tirar conclusões e não encontrou evidência convincente de efeitos adversos das batatas testadas. Um estudo não permite generalizar para todos os alimentos GM. A revisão não estabeleceu que o artigo foi retirado nem que deficiência de proteína, sozinha, explicava os resultados. ([Royal Society](https://royalsociety.org/-/media/policy/publications/1999/10092.pdf#page=1), [PubMed](https://pubmed.ncbi.nlm.nih.gov/10533866/))
- **Estudo de Séralini com milho NK603:** o artigo de 2012 relatou tumores e mortalidade em ratos que receberam NK603 e/ou Roundup. A revista o retratou em 2013 porque o editor considerou os dados inconclusivos e as conclusões não confiáveis. A EFSA avaliou que os grupos eram pequenos demais para concluir sobre câncer ou mortalidade de longo prazo. Essas críticas não provam que o milho GM causou os tumores nem caracterizam uma constatação de fraude. ([Aviso de retratação](https://www.prnewswire.com/news-releases/elsevier-announces-article-retraction-from-journal-food-and-chemical-toxicology-233754901.html), [EFSA](https://www.efsa.europa.eu/en/press/news/121128))

### 6.1 Protocolo de Cartagena e biodiversidade

O Protocolo de Cartagena estabelece um marco internacional para tratar possíveis efeitos à biodiversidade decorrentes do movimento transfronteiriço de organismos vivos modificados (OVMs). O procedimento de acordo prévio informado geralmente se aplica antes do primeiro movimento intencional para introdução do OVM no ambiente da Parte importadora. Há regras ou exceções distintas para uso direto como alimento ou ração, processamento, trânsito e uso confinado. O controle nacional de cultivo e importação depende da cultura, finalidade e legislação. ([Artigo 7](https://www.cbd.int/biosafety/articles.shtml?a=cpb-07), [FAQ](https://bch.cbd.int/protocol/cpb_faq.shtml))

```mermaid
flowchart TD
BIO["Questões centrais da avaliação de risco ambiental"]
BIO --> NT["Efeitos em organismos não alvo e exposição real"]
BIO --> GF["Fluxo gênico por pólen/sementes e possibilidade de cruzamento"]
BIO --> RES["Evolução de resistência de plantas daninhas e pragas"]
NT --> MON["Pólen de milho Bt: avaliar por característica e região"]
GF --> ISO["Medidas de coexistência conforme cultura e condições locais"]
RES --> REF["Áreas de refúgio e outras medidas de manejo da resistência"]
```

### 6.2 Insetos não alvo: pólen de milho Bt e borboletas-monarca

Um estudo de laboratório de 1999 relatou efeitos em larvas de monarca que comeram serralha com pólen de milho Bt, motivando avaliações adicionais de riscos a organismos não alvo. Pesquisas posteriores nos EUA mostraram que teor e toxicidade da toxina no pólen variam entre eventos Bt; quantidade e época de exposição também variam conforme o local. Avaliações americanas de eventos comerciais importantes consideraram baixo ou insignificante o risco populacional nas condições estudadas. Isso não significa que o pólen Bt seja inofensivo a todo inseto ou que não haja risco em toda cultura e região. ([EPA](https://www3.epa.gov/pesticides/chem_search/reg_actions/pip/regofbtcrops.htm), [National Academies](https://www.nationalacademies.org/read/10258/chapter/7))

Culturas Bt podem reduzir inseticidas de amplo espectro em alguns sistemas. Os efeitos sobre organismos não alvo e biodiversidade dependem da cultura, praga, região, habitat e alternativas de controle; não demonstram aumento uniforme da biodiversidade em todas as propriedades.

### 6.3 Fluxo gênico e cruzamento

A ocorrência e a relevância do fluxo gênico por pólen ou sementes dependem da biologia da cultura, de parentes silvestres compatíveis, da ecologia local e das práticas de cultivo e transporte. Onde não há parentes silvestres compatíveis, não ocorre fluxo para essas espécies; cruzamento com variedades não GM da mesma cultura e mistura de sementes são possibilidades distintas. A soja exige contexto regional porque sua parente silvestre *Glycine soja* ocorre em partes do leste asiático, inclusive no Japão.

A canola (*Brassica napus*) pode cruzar com outras canolas cultivadas e alguns parentes silvestres; sementes derramadas no transporte podem originar plantas ferais. A frequência do fluxo e os efeitos ecológicos de uma tolerância a herbicidas estabelecida são questões separadas. Distâncias de isolamento e medidas de coexistência variam com cultura, região, uso e regras nacionais; não há uma distância legal única para todos os plantios. ([Avaliação de canola da USDA-APHIS](https://www.aphis.usda.gov/sites/default/files/17_32101p_dea.pdf#page=74))

### 6.4 Plantas daninhas resistentes a herbicidas e manejo da resistência a Bt

#### ① Plantas daninhas resistentes a herbicidas

A dependência repetida do mesmo herbicida ou de poucos mecanismos de ação pode selecionar plantas daninhas resistentes. Há registros de resistência ao glifosato em áreas com culturas tolerantes; no caruru-palmeri, o aumento de cópias do gene EPSPS é um mecanismo identificado. A resistência é moldada pelo manejo e pela pressão de seleção, não apenas por uma característica da cultura. Empilhar tolerâncias não a impede por si só; o manejo integrado pode combinar mecanismos de ação distintos, rotação de culturas, plantas de cobertura e controle mecânico. ([National Academies 2016](https://www.nationalacademies.org/read/23395/chapter/7))

#### ② Resistência a Bt e áreas de refúgio

Refúgios sem Bt fornecem insetos suscetíveis que podem cruzar com resistentes e retardar a disseminação da resistência. Um modelo simplificado de alta dose/refúgio pressupõe, entre outros pontos, resistência rara e recessiva, controle suficiente dos heterozigotos por Bt e cruzamento entre insetos suscetíveis do refúgio e sobreviventes resistentes. Os resultados mudam se essas premissas, a praga ou a característica forem diferentes.

Tamanho, posição e cultura do refúgio variam conforme praga, característica Bt e regra local. As exigências atuais da EPA dos EUA incluem proporções como 5%, 10%, 20% ou 50%, conforme cultura e característica. O refúgio não garante prevenção permanente; depende de projeto adequado, cumprimento e monitoramento. ([Requisitos da EPA](https://www.epa.gov/regulation-biotechnology-under-tsca-and-fifra/insect-resistance-management-bt-plant-incorporated), [documento da EPA](https://www.epa.gov/sites/default/files/2018-07/documents/position_paper_07132018.pdf))

### 7.1 Estados Unidos: competências das agências
A estrutura federal coordenada de 1986 distribui a supervisão conforme o uso e as leis aplicáveis. O USDA-APHIS trata de certos organismos modificados que podem representar riscos à saúde vegetal. A FDA tem responsabilidade principal pela segurança de alimentos e rações; sua consulta sobre novas variedades é voluntária, e não há aprovação prévia geral da FDA para toda nova variedade. A EPA regula protetores incorporados às plantas (PIP), como certas proteínas Bt, sob leis de pesticidas. Portanto, descrever todo o sistema dos EUA simplesmente como “baseado no produto” é impreciso.

Um tribunal federal anulou a regra SECURE de 2020 do USDA em 2 de dezembro de 2024. A APHIS retomou em 2025 as permissões e procedimentos relacionados. A regra anulada não deve ser descrita como vigente nem como uma isenção geral para todas as plantas SDN-1.

### 7.2 União Europeia: legislação vigente e Regulamento NGT de 2026
A legislação europeia sobre OGM, incluindo a Diretiva 2001/18/CE, também considera os métodos usados para obter os organismos. Em 2018, o Tribunal de Justiça da União Europeia decidiu que organismos obtidos por novas técnicas de mutagênese estão, em geral, sujeitos à legislação de OGM, com exceção de técnicas usadas convencionalmente e com longo histórico de segurança.

O Regulamento (UE) 2026/1388 entrou em vigor em 16 de julho de 2026 e será aplicado a partir de 17 de julho de 2028. Até lá, plantas e produtos alimentares ou rações abrangidos, obtidos por mutagênese direcionada e cisgênese, continuam sujeitos às regras atuais de OGM. O novo regulamento cria categorias distintas para certas plantas NGT; isso não significa que todas as plantas SDN-1 já estejam isentas.

### 7.3 Japão: decisões distintas sobre ambiente, alimentos e rotulagem
Pela Lei de Cartagena do Japão, a classificação de um organismo editado depende, em parte, de permanecer ou não ácido nucleico processado fora do organismo. Organismos sem esse ácido nucleico residual são tratados como fora do escopo da lei para organismos vivos modificados. Em assuntos agrícolas e ambientais, as autoridades solicitam informações aos desenvolvedores e as analisam antes da publicação; isso não cria uma obrigação legal uniforme de notificação prévia para todo organismo editado.

No procedimento japonês atual de higiene alimentar, os desenvolvedores consultam a Agência de Assuntos do Consumidor antes da notificação; os produtos sujeitos à notificação devem ser comunicados antes da comercialização. Alimentos abrangidos pelas regras de DNA recombinante exigem avaliação de segurança. A rotulagem é um sistema separado: alimentos editados classificados fora da tecnologia de DNA recombinante não estão sujeitos à rotulagem obrigatória de OGM; informações adicionais das empresas são voluntárias.

As regras podem mudar; consulte as autoridades para decisões sobre cada produto. Fontes: [APHIS e SECURE](https://www.aphis.usda.gov/biotechnology/court-vacatur-2020-biotechnology-regulations), [FDA](https://www.fda.gov/food/food-new-plant-varieties/programs-food-new-plant-varieties), [EPA](https://www.epa.gov/regulation-biotechnology-under-tsca-and-fifra/overview-plant-incorporated-protectants), [Comissão Europeia](https://food.ec.europa.eu/plants/new-genomic-techniques/legislation-plants_en), [MAFF do Japão](https://www.maff.go.jp/j/syouan/nouan/carta/tetuduki/nbt_tetuzuki.html) e [Agência de Assuntos do Consumidor do Japão](https://www.caa.go.jp/policies/policy/standards_evaluation/bio/genome_edited_food/), [CAA genome-editing food labeling](https://www.caa.go.jp/policies/policy/food_labeling/quality/genome/assets/food_labeling_cms201_240401_03.pdf).

---

Fontes: [USDA-APHIS regulations](https://www.aphis.usda.gov/web/biotechnology/regulations).

## Capítulo 8: Psicologia do consumidor, rotulagem e comunicação científica

### 8.1 A percepção de risco não depende apenas da probabilidade
As pessoas também consideram a gravidade possível, se podem escolher ou controlar o risco, a familiaridade, a confiança nas instituições e a distribuição de benefícios e custos. A pesquisa sobre percepção de risco descreve esses fatores; não demonstra que pessoas preocupadas sejam, em geral, irracionais ou tendenciosas. Em alimentos geneticamente modificados, é importante separar as evidências de segurança de um produto específico de questões de confiança, ética e política agrícola.

### 8.2 Linguagem carregada e alegações “Non-GMO”
Termos depreciativos como “Frankenfood” podem reduzir uma tecnologia complexa a imagens de monstruosidade ou artificialidade. Todos os lados devem evitar presumir motivos ou acusar organizações e empresas de conduta imprópria sem provas. Uma alegação “Non-GMO” descreve um produto segundo determinado padrão de rotulagem ou verificação e os ingredientes abrangidos; por si só, não prova que seja mais seguro que um alimento comparável.

### 8.3 Rotulagem voluntária no Japão
As regras japonesas de rotulagem voluntária de OGM mudaram em 1º de abril de 2023. Para soja, milho e alimentos derivados, pode-se informar a gestão adequada de segregação quando a mistura não intencional é mantida em até 5%. A alegação “não geneticamente modificado” exige registros de segregação e verificação científica de que a soja ou o milho abrangidos não contêm culturas OGM. A regra de 5% não se aplica uniformemente a todas as demais culturas.

### 8.4 Comunicar ciência com contexto
O conhecimento pode influenciar atitudes, mas não as determina sozinho; o contexto social e institucional também importa. A comunicação deve acolher perguntas e explicar evidências, limites, incerteza, benefícios e o papel da regulação, sem presumir que informação unilateral resolverá todas as preocupações. O “efeito rebote” não é uma regra geral: experimentos de correção não observaram maior dependência de desinformação em condições comuns; os resultados foram mistos quando se induziu ceticismo em relação à correção.

Fontes: [percepção de risco](https://doi.org/10.1126/science.3563507), [risco e emoção](https://doi.org/10.1111/j.0272-4332.2004.00433.x), [conhecimento e atitudes](https://doi.org/10.1177/0963662504042690), [experimentos sobre correções](https://pmc.ncbi.nlm.nih.gov/articles/PMC10317933/) e [regras japonesas de rotulagem](https://www.caa.go.jp/policies/policy/food_labeling/quality/genetically_modified/)。

---

## Capítulo 9: Clima, segurança alimentar e pesquisa agrícola

### 9.1 População e projeções de demanda por alimentos
A ONU projeta cerca de 9,7 bilhões de habitantes em 2050. Uma projeção da FAO de 2017 estimou que, para atender à demanda, a produção de alimentos, rações e biocombustíveis em 2050 precisaria ser cerca de 50% maior que em 2012. Os valores variam conforme o ano-base e a medida; não são uma meta mínima universal de produção.

### 9.2 Efeitos do clima nas culturas
O IPCC avalia que a mudança climática já afeta a produção agrícola e que extremos como calor e seca aumentam os riscos de rendimento. Os efeitos variam conforme cultura, região, estágio de crescimento, água, solo e adaptação. Um único limite de temperatura não descreve danos pelo calor na floração de todas as culturas; também não se deve generalizar uma proporção fixa de terras irrigadas inviabilizadas pela salinidade.

### 9.3 Arroz C4: objetivos e estágio da pesquisa
Pesquisadores tentam introduzir vias bioquímicas e características anatômicas da fotossíntese C4 em culturas C3, como o arroz. Os ganhos de rendimento e uso da água descritos pelo Projeto C4 Rice são objetivos ou previsões, não resultados gerais já alcançados por um arroz C4 completo. Há protótipos metabólicos e anatômicos parciais; combinar os traços de forma estável e demonstrar benefícios agronômicos em campo ainda é um desafio.

### 9.4 Fertilizantes nitrogenados e fixação biológica
A produção de amônia consome cerca de 2% da energia final global e é a base dos fertilizantes minerais de nitrogênio. O manejo inadequado do nitrogênio também pode afetar o clima e a água. Pesquisas estudam transferir aos cereais mecanismos de simbiose entre leguminosas e rizóbios e usar microrganismos fixadores de nitrogênio. Isso ainda não tornou os cereais independentes de fertilizantes; os resultados de produtos microbianos variam conforme cultura, solo, clima, manejo e desenho dos ensaios.

### 9.5 Adaptação à seca e à salinidade
Características de estômatos, raízes e transporte de íons são estudadas no melhoramento e na engenharia genética. A tolerância depende do ambiente e do estágio de crescimento e pode envolver perdas de rendimento. Um gene específico não torna automaticamente uma cultura resistente à seca ou apta à irrigação com água do mar; é necessário avaliar o desempenho no campo e os efeitos ambientais.

Fontes: [projeções da ONU](https://www.un.org/en/desa/world-population-reach-8-billion-15-november-2022), [FAO](https://www.fao.org/3/i6583e/i6583e.pdf), [IPCC](https://www.ipcc.ch/report/ar6/wg2/chapter/chapter-5/), [objetivos do Projeto C4 Rice](https://c4rice.com/project-goal/), [atualizações do projeto](https://c4rice.com/our-news/) e [IEA sobre amônia](https://www.iea.org/reports/ammonia-technology-roadmap/executive-summary)。

---

## Capítulo 10: Edição do genoma e agricultura molecular

### 10.1 Domesticação de novo de plantas silvestres
Pesquisadores usaram CRISPR para editar vários loci ligados à domesticação em tomates silvestres, buscando acrescentar características de cultivo e conservar algumas características úteis das plantas silvestres. Dois estudos de 2018 relataram mudanças em aspectos como tamanho e número dos frutos e arquitetura da planta. Em alguns acessos testados, a descendência editada também manteve resistência a doenças ou tolerância ao sal. São provas de conceito, não evidência de que uma variedade comercial equivalente aos tomates modernos tenha sido concluída em uma geração. Produtividade, qualidade e estabilidade ainda exigem melhoramento e avaliações de campo.

### 10.2 Agricultura molecular: produção de proteínas em plantas
A agricultura molecular usa plantas ou células vegetais para produzir proteínas farmacêuticas ou alimentícias. É uma plataforma possível, mas não é automaticamente mais rápida ou barata que os métodos existentes. Purificação, consistência de fabricação, avaliação de segurança e eficácia, aprovação regulatória e ampliação da escala continuam sendo desafios.

O Canadá autorizou em 2022 a Covifenz, vacina contra COVID-19 feita com partículas semelhantes a vírus produzidas em plantas; a autorização foi cancelada a pedido do patrocinador em março de 2023. Demonstrar que a produção em plantas é possível e manter um produto disponível são questões distintas. Anticorpos e proteínas alimentícias produzidos em plantas também precisam de avaliação específica para cada produto.

Fontes: [domesticação de novo do tomate silvestre (Zsögön et al., 2018)](https://www.nature.com/articles/nbt.4272), [edição de tomates silvestres (Li et al., 2018)](https://www.nature.com/articles/nbt.4273) e [Health Canada: situação da autorização da Covifenz](https://covid-vaccine.canada.ca/covifenz/product-details).
---

## Conclusão: Razão científica e sustentabilidade planetária

A biotecnologia vegetal oferece métodos para estudar e desenvolver características que podem ser difíceis de obter por outras abordagens de melhoramento. As características e os benefícios resultantes, porém, dependem da cultura, do traço, do ambiente e das condições de cultivo. Por isso, a segurança e os efeitos ambientais devem ser avaliados para cada produto e uso previsto, com acompanhamento após a introdução. Os desafios de segurança alimentar, clima e sustentabilidade exigem combinar melhoramento vegetal, práticas agrícolas, acesso equitativo e proteção dos ecossistemas.
