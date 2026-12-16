---
title: "Fontes hidrotermais do fundo do mar: quimiossíntese, extremófilos e hipóteses sobre a origem da vida"
slug: "deep-sea-hydrothermal-vent-ecosystem-chemosynthesis-guide"
date: 2026-10-12T14:40:00+09:00
lastmod: "2026-12-02T00:00:00+09:00"
author: "Kenji"
description: "Uma visão geral da circulação hidrotermal, da quimiossíntese, dos organismos das fontes, das hipóteses sobre a origem da vida, dos mundos oceânicos e da conservação do mar profundo."
categories:
  - "Oceanography"
  - "Biochemistry"
  - "Earth Science"
  - "Astrobiology"
tags:
  - "Deep Sea"
  - "Hydrothermal Vents"
  - "Chemosynthesis"
  - "Origin of Life"
  - "Extremophiles"
  - "Astrobiology"
math: true
image: "eyecatch.jpg"
draft: false
---

A luz solar sustenta a produção primária em muitos ecossistemas. No entanto, alguns ecossistemas hidrotermais do mar profundo dependem de microrganismos que utilizam energia química. Em 1977, foram observadas fontes hidrotermais e comunidades biológicas até então desconhecidas perto das ilhas Galápagos, a cerca de 2.500 metros de profundidade.

O submersível tripulado *Alvin* encontrou fluidos quentes e animais reunidos em torno das fontes num fundo marinho sem luz solar. As fumarolas negras, que emitem fluidos quentes com partículas minerais escuras, foram descritas pela primeira vez em 1979 na dorsal do Pacífico Oriental. Animais de maior porte, como vermes tubícolas, também se concentram onde os fluidos hidrotermais se misturam com a água do mar.

A descoberta mostrou que a produção primária independente da luz solar pode sustentar alguns ecossistemas do mar profundo. Os microrganismos obtêm energia de reações entre substâncias reduzidas, como sulfureto de hidrogénio ou hidrogénio, e aceitadores de eletrões adequados; essa energia e o poder redutor podem apoiar a fixação de dióxido de carbono. Nem todas as fontes nem todos os organismos utilizam o mesmo metabolismo. A relação destes ambientes com a origem da vida e com uma possível vida extraterrestre continua a ser objeto de investigação e de hipóteses.

Este artigo apresenta a circulação hidrotermal, a quimiossíntese, os organismos das fontes, várias hipóteses sobre a origem da vida, a habitabilidade das luas geladas e a conservação do mar profundo. Distingue as observações estabelecidas das questões ainda em estudo.

---

## 1. Geofísica e geologia da atividade hidrotermal profunda

### 1.1 Como funciona a circulação hidrotermal

As fontes hidrotermais formam-se sobretudo perto de limites divergentes de placas, como as dorsais oceânicas e as bacias de retroarco, onde o magma ascende à crosta superficial. A água fria do mar infiltra-se por fraturas, circula através de rochas quentes e reage com elas. Em seguida, o fluido, menos denso, volta a subir até ao fundo marinho. A profundidade da circulação, a temperatura, a pressão e a composição dos fluidos variam consoante o local.

```mermaid
flowchart TD
    A[Água fria infiltra-se por fraturas na crosta] --> B[Circulação e aquecimento junto de rochas quentes]
    B --> C[Reações água-rocha alteram a química do fluido]
    C --> D[Alguns fluidos incorporam metais e gases reduzidos]
    D --> E[A flutuabilidade faz os fluidos ascenderem]
    E --> F[Mistura com água do mar mais fria]
    F --> G[Precipitam minerais e formam-se chaminés em alguns locais]
```

Em muitos sistemas, o magnésio proveniente da água do mar é removido durante as reações água-rocha. Os fluidos quentes podem tornar-se ácidos e transportar ferro, cobre, zinco, manganês e outros elementos; os gases podem incluir sulfureto de hidrogénio, metano ou hidrogénio. As proporções dependem da rocha hospedeira e das condições locais, pelo que o processo não é igual em todas as fontes.

### 1.2 Fumarolas negras, fumarolas brancas e sistemas alcalinos

As fontes variam na temperatura, na composição química e no enquadramento geológico. A tabela apresenta características representativas, não limites fixos aplicáveis a todos os campos hidrotermais.

| Característica | Fumarola negra | Fumarola branca ou fluxo difuso | Sistema alcalino, como Lost City |
| :--- | :--- | :--- | :--- |
| Temperatura | Fluidos concentrados podem atingir cerca de 300–400°C ou mais, consoante o local | Intervalo amplo, muitas vezes inferior ao dos fluidos concentrados das fumarolas negras | Fluidos mornos a quentes; a temperatura máxima observada em Lost City é cerca de 90°C |
| pH | Alguns campos têm fluidos ácidos | Varia com os fluidos, minerais e mistura | Alcalino; em Lost City foram medidos valores de pH próximos de 9–11 |
| Partículas e minerais | Partículas finas de sulfuretos metálicos de ferro, cobre e zinco | Podem incluir sílica, sulfatos e diversos sulfuretos | São comuns carbonatos e hidróxido de magnésio; a química dos fluidos difere dos sistemas vulcânicos |
| Contexto geológico | Frequentemente associado à atividade magmática e a reações água-rocha | Depende do arrefecimento, da mistura e da geologia local | Muitas vezes associado à serpentinização de rochas ultramáficas |

Sistemas alcalinos como Lost City formam-se quando a água do mar reage com rochas ultramáficas, por processos que incluem a serpentinização. Fluidos ricos em hidrogénio e desequilíbrios químicos são relevantes para várias hipóteses sobre a origem da vida. Não existem provas de que a vida tenha surgido aí, nem foi estabelecido um cenário único para a sua origem.

---

## 2. Bioquímica da quimiossíntese

### 2.1 Fotossíntese e quimiossíntese

A fotossíntese utiliza energia dos fotões para impulsionar reações que reduzem dióxido de carbono e produzem matéria orgânica. Quando a água fornece os eletrões, é libertado oxigénio. Algumas bactérias e arqueias obtêm energia, em vez disso, de reações entre dadores de eletrões — como sulfureto de hidrogénio, hidrogénio ou metano — e aceitadores, como oxigénio, nitrato ou sulfato. As substâncias utilizadas dependem do organismo e do ambiente. A energia e o poder redutor resultantes podem apoiar a fixação de carbono.

```mermaid
graph LR
    subgraph Fotossíntese
        Sun[Luz solar] --> Light[Fotosistemas]
        Water[H2O] -->|oxidação| O2[O2]
        Light --> ATP1[ATP e poder redutor]
        CO2a[CO2] --> Bio1[Matéria orgânica]
    end
    subgraph Quimiossíntese
        Donor[Dador de eletrões reduzido] --> Resp[Respiração e transporte de eletrões]
        Acceptor[Aceitador adequado de eletrões] --> Resp
        Resp --> ATP2[ATP e poder redutor]
        CO2b[CO2] --> Bio2[Matéria orgânica]
    end
```

### 2.2 Exemplos de metabolismo e termodinâmica

As equações seguintes são exemplos simplificados de reações de oxidação-redução que os microrganismos podem utilizar em ambientes hidrotermais. A energia livre real depende da concentração, temperatura, pressão e pH; um único valor não representa todos os ambientes.

**Oxidação do sulfureto**

$$H_2S + 2O_2 \rightarrow SO_4^{2-} + 2H^+$$

$$2H_2S + O_2 \rightarrow 2S^0 + 2H_2O$$

Alguns microrganismos armazenam temporariamente enxofre elementar e podem oxidá-lo mais tarde, consoante a espécie e as condições. Entre os simbiontes de vermes tubícolas e de alguns bivalves há microrganismos oxidantes de enxofre.

**Oxidação do hidrogénio e redução do sulfato**

$$2H_2 + O_2 \rightarrow 2H_2O$$

Em condições anóxicas, os microrganismos redutores de sulfato podem utilizar hidrogénio como dador de eletrões:

$$4H_2 + SO_4^{2-} + 2H^+ \rightarrow H_2S + 4H_2O$$

**Oxidação do metano**

Oxidação aeróbia do metano:

$$CH_4 + 2O_2 \rightarrow CO_2 + 2H_2O$$

A oxidação anaeróbia do metano (AOM) pode ocorrer em comunidades microbianas que incluem arqueias anaeróbias oxidantes de metano (ANME) e bactérias redutoras de sulfato:

$$CH_4 + SO_4^{2-} \rightarrow HCO_3^- + HS^- + H_2O$$

### 2.3 Vias de fixação do carbono

Os microrganismos fixam carbono através de várias vias conhecidas, incluindo o ciclo de Calvin-Benson, o ciclo redutor do ácido tricarboxílico (rTCA) e a via de Wood-Ljungdahl. O diagrama apresenta dois exemplos, não uma lista exaustiva.

```mermaid
flowchart TD
    subgraph Ciclo de Calvin-Benson
        A[CO2] --> B[Fixação por Rubisco]
        B --> C[3-fosfoglicerato]
        C --> D[Consumo de ATP e NADPH]
        D --> E[Biomassa]
    end
    subgraph Ciclo rTCA
        F[CO2 e intermediários do ciclo cítrico] --> G[Algumas reações decorrem em sentido inverso]
        G --> H[Requer enzimas e poder redutor]
        H --> I[Acetil-CoA e outros compostos de carbono]
    end
```

O ciclo rTCA inverte algumas reações relacionadas com o ciclo do ácido cítrico para fixar carbono. Há microrganismos de ambientes hidrotermais que o utilizam, mas as espécies e as necessidades energéticas variam com as condições. Não está estabelecido que tenha sido a primeira via de fixação de carbono na Terra.

---

## 3. Organismos das fontes hidrotermais e simbiose

### 3.1 *Riftia pachyptila* e as suas bactérias simbiontes

O verme tubícola *Riftia pachyptila* vive em agregações junto de algumas fontes da dorsal do Pacífico Oriental e pode atingir cerca de 1,5 a 2 metros. Os adultos não têm boca, estômago, intestino nem ânus. Um órgão especializado, o trofossoma, contém bactérias simbiontes oxidantes de enxofre no interior das células.

```mermaid
flowchart LR
    A[Pluma vermelha] -->|O2, H2S e carbono inorgânico| B[Transporte pelo sangue]
    B --> C[Trofossoma e bactérias simbiontes]
    C --> D[Oxidação do enxofre e fixação de carbono]
    D --> E[Compostos orgânicos utilizados pelo hospedeiro]
```

Hemoglobinas extracelulares especializadas transportam oxigénio e sulfureto até aos simbiontes. O sistema inclui várias hemoglobinas de diferentes tamanhos; foram descritas moléculas com cerca de 3,5 milhões e 400 mil daltons. O oxigénio e o sulfureto podem ligar-se a locais distintos. Esta adaptação ajuda a fornecer substâncias aos simbiontes e a proteger os tecidos do hospedeiro neste contexto, mas não torna o sulfureto de hidrogénio inofensivo em geral.

### 3.2 O caracol-de-pé-escamoso

O caracol-de-pé-escamoso (*Chrysomallon squamiferum*) é conhecido do campo hidrotermal Kairei, na dorsal do Índico Central. Tem escamas no pé, e a concha e as escamas podem conter minerais de sulfureto de ferro. O grau de mineralização depende, em parte, das condições locais e da disponibilidade de ferro.

```mermaid
classDiagram
    class CaracolEscamoso
    CaracolEscamoso : concha em camadas com componentes orgânicos e minerais
    CaracolEscamoso : escamas no pé
    CaracolEscamoso : a armadura mineralizada pode conter sulfuretos de ferro
    CaracolEscamoso : a composição varia com a química local dos fluidos
```

Os investigadores estudam a estrutura em camadas da concha e as suas propriedades mecânicas. Esse interesse não significa que já exista uma aplicação de engenharia estabelecida.

### 3.3 Microrganismos hipertermófilos

Alguns ambientes hidrotermais albergam microrganismos que prosperam a temperaturas elevadas. Um exemplo de crescimento a alta temperatura é a arqueia *Methanopyrus kandleri* estirpe 116, cujo crescimento foi observado a 122°C sob uma pressão de 20 MPa. O resultado aplica-se a condições de cultivo específicas, não à temperatura de todas as fontes nem à tolerância térmica de todos os microrganismos.

| Área de adaptação | Exemplos |
| :--- | :--- |
| Estabilidade da membrana | Algumas linhagens têm lípidos com ligações éter e lípidos tetraéter |
| Estabilidade do ADN | A girase inversa contribui para o superenrolamento positivo do ADN em alguns hipertermófilos |
| Estabilidade das proteínas | Vários mecanismos, incluindo chaperonas moleculares, variam conforme o organismo e a proteína |
| Solutos compatíveis | Compostos como o difosfoglicerato cíclico 2,3 e o manosilglicerato podem contribuir para estabilizar algumas proteínas ou enzimas |

---

## 4. Hipóteses sobre a origem da vida e fontes alcalinas

Ainda não se sabe onde nem através de que processos surgiu a vida. São investigados vários ambientes possíveis, desde águas pouco profundas até sistemas hidrotermais profundos. A proposta de Darwin de uma “pequena poça morna” e as experiências de descargas elétricas de Miller são marcos históricos da química pré-biótica, não explicações completas da origem da vida.

A hipótese das fontes hidrotermais alcalinas é um dos cenários desenvolvidos por investigadores como Michael Russell e Nick Lane. Analisa se o hidrogénio, os gradientes químicos e as superfícies minerais poderiam ter favorecido reações pré-bióticas. Não constitui um consenso científico estabelecido.

```mermaid
flowchart TD
    A[Fluidos alcalinos ricos em H2 em algumas fontes] --> B[Reações água-rocha e formação de minerais]
    C[A composição e o pH do oceano primitivo são incertos] --> B
    B --> D[Podem formar-se gradientes locais de pH e redox]
    D --> E[O uso de gradientes em barreiras minerais é uma hipótese]
    E --> F[Efeitos pré-bióticos estudados com modelos e experiências]
    F --> G[A via até à vida permanece desconhecida]
    G --> H[Não há provas diretas que identifiquem o local de origem da vida]
```

### 4.1 O gradiente de protões como hipótese

Todas as células atuais conhecidas utilizam gradientes eletroquímicos através das membranas para produzir ATP. Uma expressão da força protomotriz é:

$$\Delta p = \Delta \Psi - \frac{2.3 RT}{F} \Delta \text{pH}$$

Nos sistemas modernos de serpentinização observam-se fluidos com pH elevado. No entanto, o pH e a composição global do oceano hadeano são incertos, pelo que os valores atuais da água do mar ou de Lost City não podem ser aplicados diretamente ao oceano primitivo.

Poderá ter-se formado um gradiente químico no limite entre o fluido alcalino e a água do mar, mas as condições do oceano primitivo, a dimensão e duração do gradiente e a possibilidade de a química inicial o utilizar continuam em debate. Não foi demonstrado que um gradiente semelhante ao das células atuais tenha persistido na Terra primitiva e impulsionado a origem da vida.

---

## 5. Astrobiologia: habitabilidade de mundos oceânicos

Os sistemas hidrotermais da Terra servem de comparação para estudar a habitabilidade de mundos com pouca luz solar. O aquecimento por marés poderá manter oceanos subterrâneos em algumas luas de Júpiter e Saturno, mas não foram confirmadas fontes hidrotermais nem ecossistemas nos fundos oceânicos desses mundos.

```mermaid
flowchart LR
    A[Forças de maré] --> B[Possível aquecimento interno]
    B --> C[Aquecimento do interior rochoso]
    C --> D[Possíveis reações entre água e rocha]
    D --> E[Observação remota de plumas e composição]
```

### 5.1 Encélado e Europa

- **Encélado:** A sonda *Cassini*, da NASA, observou plumas perto do polo sul e detetou sais, compostos orgânicos e hidrogénio molecular. Partículas finas de sílica e medições de hidrogénio fornecem várias linhas de evidência que apoiam reações entre água e rocha e atividade hidrotermal no fundo oceânico. São observações indiretas; a sonda não observou diretamente esse fundo. A dimensão e a duração da atividade são incertas, e não foi detetada vida.
- **Europa:** Os indícios apontam para um grande oceano subterrâneo sob uma crosta de gelo, talvez com mais do dobro da água de todos os oceanos da Terra juntos. A missão *Europa Clipper*, da NASA, foi lançada em 2024 e tem chegada a Júpiter prevista para 2030. Fará várias passagens próximas para investigar se Europa tem ambientes capazes de sustentar vida; não é uma missão de deteção de vida.

---

## 6. Recursos minerais do fundo do mar e conservação

Alguns campos hidrotermais contêm depósitos de sulfuretos maciços do fundo do mar (SMS), que podem incluir cobre, chumbo, zinco, ouro e prata. Os tipos e as concentrações variam entre depósitos; isso não significa que todos os campos possam ser explorados economicamente.

```mermaid
flowchart TD
    A[Possível utilização de recursos do fundo do mar] --> B[Possível perturbação do habitat e ressuspensão de sedimentos]
    B --> C[Possíveis efeitos sobre organismos e ecossistemas]
    A --> D[Potencial valor económico]
    D <-->|avaliação e proteção| E[Regras da ISA e quadros internacionais]
```

Os habitats hidrotermais ativos ocupam uma pequena parte do fundo do mar, e a distribuição e as comunidades biológicas variam entre regiões. A mineração pode danificar habitats e ressuspender sedimentos; por isso, são importantes a avaliação de impacto e a gestão preventiva. As atividades minerais em águas internacionais enquadram-se nas regras da Autoridade Internacional dos Fundos Marinhos (ISA); em 2026, as regras de exploração ainda estavam em desenvolvimento. O Acordo BBNJ entrou em vigor em 17 de janeiro de 2026. É um quadro para conservar a biodiversidade marinha fora das jurisdições nacionais e não substitui as regras de mineração da ISA.

---

## 7. Exploração do mar profundo e engenharia de alta pressão

A exploração hidrotermal e a recolha de amostras exigem equipamento concebido para suportar pressão e funcionar com frio, escuridão e fluidos localmente muito quentes. As especificações variam entre veículos.

```mermaid
flowchart TD
    P[Alta pressão exterior] --> H[Casco de pressão e materiais estruturais]
    C[Água fria e escuridão] --> L[Sistemas de iluminação e imagem]
    V[Fluido hidrotermal localmente quente] --> M[Manipuladores e ferramentas de amostragem]
```

### 7.1 Casco de pressão

A 6.500 metros de profundidade, a pressão ambiente é de cerca de 65 MPa. Alguns submersíveis tripulados utilizam cascos esféricos de ligas de titânio, como Ti-6Al-4V. O material, as dimensões e o fabrico dependem do projeto do veículo. A geometria esférica e a resistência do material são importantes, mas não existe uma única tolerância de esfericidade aplicável a todos os submersíveis.

### 7.2 Espuma sintática

Os submersíveis precisam de manter flutuabilidade neutra enquanto transportam baterias e cascos pesados. Alguns usam espuma sintática, um material compósito com pequenas microesferas ocas de vidro numa matriz de resina. A composição, a densidade e a resistência à pressão são escolhidas para o veículo e a profundidade de operação.

---

## 8. Zoneamento mineral e precipitação nas chaminés

As chaminés hidrotermais podem conter zonas de sulfuretos, sulfatos e sílica. A composição e a distribuição dependem da rocha hospedeira, da química dos fluidos, da temperatura, da mistura com água do mar e da fase de crescimento da chaminé. Não existe uma sequência fixa de camadas comum a todos os locais.

```mermaid
classDiagram
    class Chaminé
    Chaminé : sulfuretos internos podem incluir calcopirite ou pirrotite
    Chaminé : esfalerite ou pirite podem surgir em zonas intermédias
    Chaminé : anidrite ou outros sulfatos podem formar-se no exterior
    Chaminé : sílica ou óxidos de ferro e manganês podem formar-se em certas condições
```

### 8.1 Precipitação de anidrite

A solubilidade da anidrite ($CaSO_4$) varia com a temperatura, salinidade e outras condições. Pode precipitar onde a água do mar se mistura com o fluido hidrotermal. O local e a velocidade dependem da química local, pelo que não há uma temperatura universal nem a precipitação ocorre sempre de forma instantânea.

$$Ca^{2+} + SO_4^{2-} \rightarrow CaSO_4$$

A anidrite e os minerais de sulfureto podem contribuir para o crescimento das chaminés. A composição e a estrutura mineral registam a mistura, o arrefecimento e as alterações ao longo do tempo, mas as chaminés não são tubos metálicos uniformes.

---

## 9. Adaptações à pressão em microrganismos do mar profundo

Os microrganismos do fundo marinho estão sujeitos à pressão hidrostática, além dos efeitos da temperatura. A pressão pode afetar equilíbrios que envolvem variações de volume e alterar estruturas moleculares. No interior das células, interagem várias reações e efeitos cinéticos; este princípio, por si só, não permite prever a resposta de todos os organismos.

Para uma reação em equilíbrio, a dependência da constante de equilíbrio em relação à pressão, a temperatura constante, pode escrever-se assim:

$$\left(\frac{\partial \ln K}{\partial P}\right)_T = -\frac{\Delta V^\circ}{RT}$$

```mermaid
flowchart LR
    P[Aumento da pressão ambiental] --> M[Possíveis efeitos nas propriedades da membrana]
    M --> L[A composição lipídica varia com a espécie e as condições]
    P --> R[Possíveis efeitos na função das proteínas]
    R --> S[Solutos compatíveis podem contribuir em alguns organismos]
    P --> C[Efeitos em várias funções celulares]
    C --> A[Respostas dependem da pressão, temperatura e espécie]
```

### 9.1 Lípidos de membrana

A pressão elevada afeta as propriedades das membranas e a função das proteínas. Em alguns microrganismos piezófilos foram descritas alterações na proporção de ácidos gordos insaturados e noutros lípidos de membrana. Os mecanismos variam conforme a espécie, a temperatura e a pressão; nenhum ácido gordo explica sozinho todas as adaptações a alta pressão.

### 9.2 Piezólitos e estabilidade das proteínas

Solutos compatíveis, como o óxido de trimetilamina (TMAO), poderão atenuar os efeitos da pressão nas proteínas de alguns peixes de profundidade. Um estudo extrapolou a relação entre a concentração de TMAO e a profundidade para propor um possível limite próximo dos 8.200 metros para alguns peixes ósseos. Trata-se de uma hipótese baseada em extrapolação, não de um limite físico confirmado para todos os peixes.

---

## 10. Enzimas extremófilas

Enzimas de microrganismos adaptados a temperaturas, pressões ou salinidades elevadas são utilizadas em investigação e em algumas aplicações industriais. As propriedades e os usos variam de enzima para enzima; as enzimas do mar profundo não estão todas amplamente comercializadas.

| Exemplo | Origem ou propriedade | Utilização ou contexto |
| :--- | :--- | :--- |
| ADN polimerase KOD | *Thermococcus kodakarensis* KOD1, isolada de uma fumarola costeira na ilha Kodakara, prefeitura de Kagoshima | Polimerase termoestável com atividade de revisão, usada na amplificação de ADN como PCR; o desempenho depende do produto e das condições de reação |
| ADN polimerase Pfu | *Pyrococcus furiosus*; tem atividade de revisão | PCR e investigação em biologia molecular |
| Amilases e pululanases termoestáveis | Produzidas por vários microrganismos | Estudadas ou utilizadas em alguns processos de conversão de amido e hidratos de carbono |
| Proteases e lipases adaptadas à pressão | Há exemplos em microrganismos do mar profundo | As aplicações dependem da enzima e continuam em estudo |

As polimerases termoestáveis foram importantes para tornar a PCR prática e apoiam análises de ADN em investigação e diagnóstico. A utilização e a precisão de uma enzima específica dependem do produto e das condições de reação.

---

## 11. Investigação hidrotermal perto do Japão

Várias placas tectónicas interagem em torno do Japão. Existem campos hidrotermais em regiões como o Trough de Okinawa e o arco Izu-Ogasawara, com geologia e química dos fluidos diferentes consoante o local.

```mermaid
flowchart TD
    O[Trough de Okinawa] --> S[Alguns campos interagem com sedimentos espessos]
    I[Arco Izu-Ogasawara] --> V[Campos vulcânicos e hidrotermais]
    K[Campo Kairei na dorsal do Índico Central] --> B[Habitats hidrotermais profundos]
    J[JAMSTEC e equipas de investigação] --> R[Prospeção, amostragem e estudos geoquímicos]
```

### 11.1 Sistemas cobertos por sedimentos no Trough de Okinawa

Alguns sistemas hidrotermais do Trough de Okinawa estão cobertos por sedimentos e apresentam uma química dos fluidos diferente da dos sistemas dominados por basaltos de dorsais oceânicas. A espessura dos sedimentos e a composição dos fluidos variam de local para local. Reações com matéria orgânica podem acrescentar metano, amoníaco e outros compostos a certos fluidos; as concentrações e a mobilidade dos metais dependem da geologia local, não aumentando todos os componentes de forma uniforme.

### 11.2 Investigação sobre geração de eletricidade

A geração de eletricidade a partir de sistemas hidrotermais profundos ainda está em fase de investigação. Estudos anteriores da JAMSTEC e de outros grupos analisaram correntes através de chaminés e células de combustível em ambientes hidrotermais. Em 2026, foi relatado um ensaio no mar em que eletricidade obtida de fluidos hidrotermais do Trough de Okinawa alimentou LEDs subaquáticos. A operação a longo prazo, a potência, os efeitos ambientais e a viabilidade económica ainda precisam de ser avaliados.

---

## 12. O que a investigação hidrotermal revela

As fontes hidrotermais levantam questões fundamentais sobre a vida e oferecem um ambiente para estudar em conjunto a geologia, a química e a biologia.

1. **Fontes de energia:** Alguns ecossistemas podem depender de reações químicas em vez de produção primária diretamente impulsionada pela luz solar.
2. **Origem da vida:** Substâncias reduzidas e gradientes químicos produzidos por reações água-rocha poderão ter apoiado a química pré-biótica. Os sistemas hidrotermais são uma de várias hipóteses; não se demonstrou que a vida tenha começado aí.
3. **Procura de vida além da Terra:** O estudo dos ambientes hidrotermais terrestres serve de comparação para avaliar a habitabilidade das luas geladas. Não prova que exista vida extraterrestre nem garante que venha a ser encontrada.

---

## Referências

- NOAA Ocean Service, [What is a hydrothermal vent?](https://oceanservice.noaa.gov/facts/vents.html)
- Hsu et al. (2015), [Ongoing hydrothermal activities within Enceladus](https://doi.org/10.1038/nature14262)
- Waite et al. (2017), [Cassini finds molecular hydrogen in the Enceladus plume](https://doi.org/10.1126/science.aai8703)
- Kelley et al. (2005), [A Serpentinite-Hosted Ecosystem: The Lost City Hydrothermal Field](https://doi.org/10.1126/science.1102556)
- Van Dover et al. (2018), [Scientific rationale and international obligations for protection of active hydrothermal vent ecosystems](https://doi.org/10.1126/science.aat2985)
- NASA, [Europa Clipper mission FAQ](https://science.nasa.gov/mission/europa-clipper/mission-faq/)
- International Seabed Authority, [Q&A on the ISA](https://isa.org.jm/faq-for-media/)
- MOL (2026), [LED lighting experiment powered by seafloor hydrothermal energy](https://www.mol.co.jp/en/pr/2026/26017.html)
- Takai et al. (2008), [Cell proliferation at 122°C under high-pressure cultivation](https://doi.org/10.1073/pnas.0712334105)
- Sun et al. (2020), [The Scaly-foot Snail genome and biomineralised armour](https://doi.org/10.1038/s41467-020-15522-3)
- Yancey et al. (2014), [Marine fish may be biochemically constrained from inhabiting the deepest ocean depths](https://doi.org/10.1073/pnas.1322003111)
- Cardoso et al. (2016), [Natural pH gradients in hydrothermal alkali vents and origin-of-life hypotheses](https://doi.org/10.1007/s00239-016-9756-6)
- JAMSTEC BISMAL, [Rimicaris kairei and the Kairei Field](https://www.godac.jamstec.go.jp/bismal/e/view/9000172)
- United Nations, [BBNJ Agreement](https://www.un.org/bbnjagreement/en)
- Zal et al. (1998), [S-Sulfohemoglobin and disulfide exchange: The mechanisms of sulfide binding by Riftia pachyptila hemoglobins](https://pmc.ncbi.nlm.nih.gov/articles/PMC21191/)
- Fukui et al. (2005), [Complete genome sequence of Thermococcus kodakaraensis KOD1](https://pmc.ncbi.nlm.nih.gov/articles/PMC551561/)
