---
title: "Segurança e funcionamento dos elevadores: tração, frenagem, controle de grupo e alta velocidade"
description: "Da demonstração do dispositivo de segurança de Otis em 1854 aos contrapesos, à proteção contra excesso de velocidade, ao controle de grupo e aos desafios dos elevadores rápidos."
date: 2026-10-12T00:00:00+09:00
image: "eyecatch.jpg"
slug: "elevator-safety-engineering-traction-control-skyscraper-guide"
categories:
  - "mechanical-engineering"
  - "urban-technology"
  - "control-systems"
tags:
  - "elevator"
  - "skyscraper"
  - "safety-engineering"
  - "traction-machine"
  - "control-engineering"
  - "fluid-dynamics"
math: true
---

## Introdução: como os elevadores gerenciam riscos

Os elevadores usados no dia a dia combinam funções mecânicas, elétricas e de controle com inspeções e manutenção periódicas para gerenciar riscos. A construção da cabine e a ventilação variam conforme o equipamento e a instalação.

Os meios de suspensão, os freios da máquina, a detecção de excesso de velocidade, o freio de segurança e a proteção dos limites de percurso têm funções diferentes. Nenhuma máquina pode garantir que não haverá falhas. A segurança depende de projeto, instalação, inspeção e manutenção adequados, além das normas aplicáveis.

Para comparar acidentes com elevadores aos de outros meios de transporte, é preciso usar definições, períodos, jurisdições e dados de exposição consistentes. Este artigo evita classificações e probabilidades sem fundamento e explica as funções e os limites dos sistemas de proteção.

Os dispositivos de segurança ajudaram a tornar viáveis os elevadores de passageiros, mas o desenvolvimento de edifícios altos também dependeu de avanços estruturais, energéticos, de controle e de proteção contra incêndio, além de mudanças regulatórias. A seguir, apresentamos elevadores de tração, transmissão por atrito, frenagem, proteção contra excesso de velocidade, controle de grupo e desafios da operação em alta velocidade. Valores e configurações variam conforme o produto, o edifício e a jurisdição. Para decisões de projeto ou segurança, consulte a documentação do fabricante e os requisitos locais aplicáveis.

```mermaid
flowchart TD
    subgraph ElevatorStructure["Arquitetura mecânica básica de um elevador de tração"]
        direction TB
        MachineRoom["Casa de máquinas ou parte superior do poço<br/>Motor síncrono de ímãs permanentes (PMSM) e freio"]
        TractionSheave["Polia de tração"]
        Governor["Limitador de velocidade (quando presente)"]
        MachineRoom --> TractionSheave
        MachineRoom -.-> Governor
        TractionSheave -->|Meios de suspensão (configuração variável)| Car["Estrutura e cabine de passageiros<br/>Operador de porta"]
        TractionSheave -->|Lado do contrapeso| CWT["Estrutura do contrapeso<br/>Massa da cabine mais parte da carga nominal, conforme o projeto"]
        Governor -.->|Cabo ou mecanismo do limitador| SafetyGear["Freio de segurança<br/>Frenagem nos trilhos-guia"]
        SafetyGear -.-> Car
        GuideRail["Trilhos-guia"]
        Car --- GuideRail
        CWT --- GuideRail
        Buffer["Amortecedores no poço inferior"]
        Car -.->|Folga do limite inferior| Buffer
        CWT -.->|Folga do limite inferior| Buffer
    end
```

---

## Capítulo 1: o dispositivo de segurança de Elisha Otis e a história dos elevadores

### 1.1 A demonstração de 1854 no Crystal Palace

Elisha Graves Otis projetou um dispositivo destinado a parar uma plataforma de elevação nos trilhos-guia caso o cabo de içamento falhasse. Registros da Biblioteca do Congresso dos Estados Unidos e do Smithsonian situam a demonstração pública de Otis na exposição do Crystal Palace, em Nova York, em 1854 ([Biblioteca do Congresso](https://www.loc.gov/item/today-in-history/september-20/), [National Academies](https://www.nationalacademies.org/read/24906/chapter/19)). A exposição foi inaugurada em 1853; essa data não deve ser confundida com a da demonstração.

Relatos da demonstração contam que Otis subiu à plataforma e pediu que cortassem o cabo de içamento. Seu dispositivo inicial usava uma mudança na tensão do cabo para acionar o mecanismo. Seu projeto e suas condições de funcionamento eram diferentes dos limitadores e freios de segurança atuais.

### 1.2 Como funcionava o dispositivo de segurança inicial

Segundo a National Academies, o dispositivo inicial de Otis usava uma mola de lâminas mantida flexionada pela tensão do cabo de içamento. Quando o cabo perdia tensão, a mola voltava em direção à sua forma original e sapatas nas extremidades se encaixavam em entalhes dos trilhos-guia. Esse mecanismo histórico foi projetado para as plataformas de elevação da época; não descreve todos os sistemas de proteção modernos.

Elevadores atuais combinam dispositivos com funções diferentes, como freios de máquina, detecção de excesso de velocidade, circuitos de segurança, freio de segurança e proteção dos limites de percurso. A configuração e a interação entre eles variam conforme o produto e as normas aplicáveis.

## Capítulo 2: mecânica dos elevadores de tração

A tração é amplamente usada em elevadores de passageiros, sobretudo em edifícios altos, embora existam sistemas e aplicações diferentes. Em um elevador de tração, o motor move a cabine e o contrapeso pelos meios de suspensão que passam pela polia de tração. O contrapeso reduz a diferença de carga gravitacional, mas o acionamento ainda precisa lidar com esse desequilíbrio, a aceleração, o atrito e outras cargas do sistema.

### 2.1 Contrapesos e equilíbrio de cargas

Como analogia simplificada, imagine duas massas suspensas em lados opostos de uma polia. O contrapeso equilibra parte da carga da cabine e reduz a diferença gravitacional que o acionamento precisa vencer.

A massa do contrapeso $M_{\text{cwt}}$ não costuma ser igual à massa da cabine vazia $M_{\text{car}}$. Como a carga de passageiros varia, alguns fabricantes dão como exemplo um contrapeso formado pela massa da cabine mais uma parte da carga nominal (frequentemente cerca de 40–50%). Esse fator de equilíbrio ($\alpha$) depende do produto e não é universal:

$$M_{\text{cwt}} = M_{\text{car}} + \alpha \cdot Q \quad (\alpha \approx 0.40 \sim 0.50)$$

```
[Exemplo simplificado de equilíbrio de carga]
1. Cabine vazia: o contrapeso pode ser mais pesado.
2. Carga de equilíbrio do projeto: as massas podem ser iguais neste exemplo simplificado.
3. Cabine cheia: a cabine pode ser mais pesada.
```

O dimensionamento do contrapeso depende da carga nominal e do projeto do produto. A faixa acima é um exemplo, não uma regra universal. A carga real do acionamento também depende da quantidade de passageiros, do sentido de viagem, da aceleração, da massa dos cabos, do atrito e dos equipamentos auxiliares.

O contrapeso reduz o desequilíbrio gravitacional entre ele e a cabine, mas não elimina a carga do motor. A potência necessária depende das massas, da velocidade, da aceleração, da eficiência e do atrito da instalação.

Conforme a carga e o sentido de deslocamento, o acionamento pode operar de forma regenerativa. A energia recuperada pode ser usada na própria instalação ou devolvida por meio de equipamentos de conversão de energia. A disponibilidade e o efeito da regeneração dependem dos equipamentos e do sistema elétrico do edifício.

### 2.2 Equação do atrito de Euler e polias de tração

Os cabos de suspensão de aço não são aparafusados à polia motriz: eles se apoiam nas ranhuras ao redor dela. O atrito entre os cabos e a polia transmite movimento sem deslizamento nas condições de operação previstas.

A relação que descreve esse fenômeno é a **equação do atrito de Euler**, também chamada equação do cabrestante. Para um cabo enrolado em uma polia com ângulo de contato $\theta$ (em radianos), o limite idealizado da razão entre a tensão no lado esticado ($T_1$) e no lado frouxo ($T_2$), antes de começar o deslizamento, é:

$$\frac{T_1}{T_2} \le e^{\mu' \theta}$$

Aqui, $e$ é a base do logaritmo natural (aprox. 2,718), $\theta$ é o ângulo de contato e $\mu'$ é o **coeficiente de atrito aparente ou efetivo**, que incorpora a geometria da ranhura. O atrito depende dos materiais, da lubrificação, do estado das superfícies e das condições de contato; portanto, não existe um único coeficiente válido para todos os elevadores. As ranhuras são projetadas considerando tanto a tração quanto o desgaste.

```
[Exemplos de perfis de ranhura]
1. Ranhura arredondada: o cabo se apoia em um perfil curvo; contato e desgaste dependem do projeto e dos materiais.
2. Ranhura rebaixada (undercut): o fundo é escavado para que o cabo toque as laterais.
3. Ranhura em V: o efeito de cunha depende da geometria de contato e do projeto.
```

A geometria da ranhura afeta a tração, mas o coeficiente efetivo e a razão limite de tensões dependem da ranhura, do cabo ou da correia, do desgaste, da contaminação, do ângulo de contato e das condições de operação. Os valores admissíveis devem seguir o projeto, a certificação e as especificações do fabricante. A relação ideal, por si só, não certifica que uma instalação não deslizará durante uma frenagem de emergência.

### 2.3 Meios de suspensão e fatores de segurança

Elevadores de passageiros usam vários cabos de aço ou outros meios de suspensão aprovados, escolhidos conforme o equipamento, a carga, a velocidade, a disposição e as normas aplicáveis. O número de cabos não é universal.

O fator de segurança de um cabo de suspensão é definido para condições de carga especificadas. Isso não significa que um único cabo restante sustente com segurança uma cabine lotada. Os números e diâmetros mínimos, fatores de segurança e critérios de inspeção variam conforme a jurisdição e o projeto. Projetistas e equipes de manutenção devem seguir as normas aplicáveis e as instruções do fabricante.

Vários elementos de suspensão oferecem redundância, mas não tornam impossível uma falha simultânea. Dispositivos de equalização de tensão e procedimentos de inspeção também variam entre instalações. Outros dispositivos protegem contra situações como excesso de velocidade, descritas a seguir.

---

## Capítulo 3: dispositivos de proteção dos elevadores

O que acontece após uma falha na suspensão depende do tipo de falha, do projeto do sistema e da condição dos dispositivos de proteção. Nenhum dispositivo ou conjunto deles garante proteção contra todos os cenários de falha.

```mermaid
flowchart TD
    subgraph SafetyCascade["Funções de proteção do elevador (configuração variável)"]
        Normal["Operação normal"] -->|Condição anormal detectada| Abnormal["Detecção de velocidade ou condição especificada"]
        Abnormal --> Monitor["Um dispositivo de monitoramento detecta o limite definido"]
        Monitor --> Response["O controle ou circuito de segurança inicia a resposta prevista"]
        Response --> Brake{"O freio da máquina parou a cabine?"}
        Brake -->|Desaceleração normal| Stop["Parada controlada"]
        Brake -->|Outra condição de proteção atingida| Governor["O limitador ou outro dispositivo atua conforme seu ajuste"]
        Governor --> Gear["Cabo ou mecanismo aciona o freio de segurança (conforme o projeto)"]
        Gear --> Rail["O freio de segurança aplica força aos trilhos-guia"]
        Rail --> Result["O resultado depende da velocidade, da carga e do equipamento"]
    end
```

### 3.1 Freio da máquina e comportamento em caso de falta de energia

O freio mecânico da máquina ajuda a parar e manter a cabine imóvel. Em muitos projetos, molas aplicam a força de frenagem e a alimentação elétrica libera o freio, mas a configuração, o controle e as condições de funcionamento variam conforme o produto e as normas.

Aplicar o freio quando falta energia é um exemplo de projeto que tende a um estado seguro diante de uma falha. Isso não significa que o freio sozinho consiga lidar com qualquer falha, carga ou velocidade. A distância de parada e a capacidade de retenção dependem do projeto do equipamento, da carga e da manutenção.

### 3.2 Limitador e detecção de excesso de velocidade

O limitador monitora a velocidade da cabine e aciona um circuito de segurança ou o freio de segurança quando a condição especificada de excesso de velocidade é atingida. Alguns limitadores mecânicos usam um cabo ou mecanismo dedicado conectado à cabine.

O método de detecção, a velocidade de acionamento e a sequência de parada variam conforme o equipamento e as normas aplicáveis. Mecanismos centrífugos podem ser combinados com detecção elétrica de excesso de velocidade. O limitador não impede sozinho todos os cenários de queda ou falha; ele atua junto com outros freios e dispositivos de proteção.

### 3.3 Freio de segurança

Quando o limitador detecta o excesso de velocidade especificado, seu cabo ou mecanismo pode acionar o freio de segurança na cabine. Esse dispositivo aplica força de frenagem aos trilhos-guia para desacelerar e parar a cabine.

Os tipos de freio de segurança têm características diferentes de velocidade de acionamento e desaceleração. Nomes, limites de velocidade e condições de ensaio variam conforme as normas, a jurisdição e o produto. A seleção e a inspeção devem seguir as especificações do equipamento certificado e os requisitos aplicáveis.

O desempenho de parada é avaliado em ensaios de segurança especificados, mas o dispositivo não garante que os ocupantes sairão ilesos. A distância de parada e seus efeitos sobre os passageiros dependem da velocidade, da carga, do equipamento e da manutenção.

### 3.4 Amortecedores no fundo do poço

Os amortecedores do poço são previstos para determinadas situações de sobrecurso em que a cabine ou o contrapeso chega à parte inferior do poço. São dispositivos de proteção dos limites de percurso, não freios de parada normal nem garantia contra ferimentos. Há projetos com mola e com óleo; a escolha depende do equipamento, da velocidade nominal, da instalação e das normas aplicáveis.

Em um balanço energético simplificado de um amortecedor hidráulico, o trabalho absorvido ao longo de um curso $S$ pode ser representado por:

$$E_k = \frac{1}{2} M v^2 = \int_0^S F_{\text{hydraulic}}(x) \, dx$$

O amortecedor absorve energia ao longo de um curso especificado e sob condições de ensaio definidas. Sua presença não garante uma parada sem ferimentos; o resultado depende da velocidade e da carga da cabine, do equipamento e da instalação.

---

## Capítulo 4: controle de grupo e seleção de destino

Em edifícios com vários elevadores, o controle de grupo distribui chamadas entre as cabines. Os algoritmos e métodos de otimização variam conforme o sistema.

```mermaid
flowchart LR
    subgraph ControlEvolution["Evolução geral do controle de grupo de elevadores"]
        Gen1["Sistemas iniciais<br/>Operador e comandos na cabine"] --> Gen2["Lógica de relés<br/>Alguns setores fixos"]
        Gen2 --> Gen3["Controle por microprocessador"]
        Gen3 --> Gen4["Sistemas de entrada de destino"]
        Gen4 --> Gen5["Sistemas recentes<br/>Controle de grupo conforme o produto"]
    end
```

### 4.1 Exemplo de função de avaliação para controle de grupo

Em um edifício com várias cabines, é preciso distribuir chamadas de diferentes andares. A escolha adequada depende da posição atual das cabines, do fluxo de passageiros e dos objetivos do sistema.

Uma atribuição simples à cabine mais próxima pode concentrar cabines em uma área em certos padrões de tráfego. O efeito e as formas de reduzi-lo dependem do edifício e do controlador.

A função de custo multiobjetivo simplificada abaixo ilustra uma maneira de pensar sobre a atribuição:

$$J(k) = w_1 T_{\text{wait}}(k) + w_2 T_{\text{ride}}(k) + w_3 P_{\text{long}}(k) + w_4 E_{\text{energy}}(k), \qquad k^* = \arg\min_k J(k)$$

Onde:
- $T_{\text{wait}}(k)$: tempo de espera previsto se a cabine $k$ for atribuída
- $T_{\text{ride}}(k)$: tempo adicional imposto aos passageiros que já estão na cabine $k$
- $P_{\text{long}}(k)$: termo ilustrativo que representa o risco de uma espera longa
- $E_{\text{energy}}(k)$: energia associada ao deslocamento
- $w_1, w_2, w_3, w_4$: coeficientes de ponderação que podem refletir objetivos operacionais e condições de tráfego

Essa função é um exemplo esquemático que considera espera, tempo de viagem, risco de longa espera e energia. As funções objetivo, ponderações e algoritmos de otimização reais variam conforme o fabricante, a instalação e as condições de tráfego; não se deve presumir o uso de um método específico de IA.

### 4.2 Sistemas de seleção de destino

Alguns edifícios usam sistemas de seleção de destino. Os passageiros informam o andar antes de embarcar, e o controlador pode atribuir a mesma cabine a pessoas que vão para andares iguais ou próximos.

Assim, o controlador recebe informações de destino antes do que em uma configuração convencional, na qual o andar é selecionado após o embarque. Os efeitos sobre espera, tempo de viagem e capacidade de transporte dependem da altura do edifício, da demanda, do número de cabines, da configuração e do método de comparação; não é possível inferir um percentual universal de melhoria.

```mermaid
flowchart TD
    Passenger["O passageiro informa o destino"] --> Controller["O controlador considera as chamadas e o estado das cabines"]
    Controller --> Assignment["O sistema atribui uma cabine"]
    Assignment --> Board["O passageiro embarca na cabine atribuída"]
    Board --> Outcome["Paradas e espera dependem do sistema e do tráfego"]
```

---

## Capítulo 5: desafios técnicos dos elevadores de alta velocidade

Instalações de alta velocidade precisam considerar velocidade, capacidade de transporte, conforto, configuração dos equipamentos e condições de operação.

| Edifício (cidade) | Ano de conclusão | Velocidade nominal máxima | Velocidade (km/h) | Percurso vertical |
| :--- | :--- | :--- | :--- | :--- |
| **Sunshine 60 (Tóquio)** | 1978 | 600 m/min | 36,0 km/h | Cerca de 240 m |
| **Yokohama Landmark Tower (Yokohama)** | 1993 | 750 m/min | 45,0 km/h | Cerca de 290 m |
| **Taipei 101 (Taipei)** | 2004 | 1.010 m/min | 60,6 km/h | Cerca de 382 m |
| **Shanghai Tower (Xangai)** | 2016 | 1.230 m/min | 73,8 km/h | Cerca de 578 m |
| **Guangzhou CTF Finance Centre (Guangzhou)** | 2019 | 1.260 m/min | 75,6 km/h | Cerca de 500 m |

A tabela reúne exemplos de instalações em edifícios e condições diferentes. Em 2019, a Hitachi informou que um elevador instalado no Guangzhou CTF Finance Centre tinha velocidade nominal de 1.260 m/min (21 m/s, ou 75,6 km/h). É um valor de uma instalação específica, não uma velocidade típica nem uma afirmação sobre o recorde mundial atual ([Hitachi](https://www.hitachi.com/en/press/articles/2019/09/0927/)).

### 5.1 Efeito pistão e resistência aerodinâmica

Quando uma cabine se desloca rapidamente pelo poço, ela desloca o ar entre si e as paredes. As mudanças de pressão e a resistência aerodinâmica dependem da geometria da cabine e do poço, da ventilação e da velocidade. Esse fenômeno também é chamado de **efeito pistão**.

Uma forma simplificada de representar a força de arrasto aerodinâmico é:

$$F_{\text{aero}} = \frac{1}{2} C_d \cdot \rho_{\text{air}} \cdot A_{\text{frontal}} \cdot v^2$$

Elevadores rápidos lidam com resistência do ar, ruído e vibrações por meio do projeto da cabine e do poço, da ventilação ou do controle de pressão e dos sistemas de guiamento. As medidas específicas, inclusive carenagens aerodinâmicas, variam conforme o produto; nem todo elevador rápido usa a mesma configuração.

```mermaid
flowchart TD
    subgraph HighSpeed["Considerações de projeto para elevadores rápidos (dependem do produto)"]
        Aero["Aerodinâmica e gestão de pressão"]
        Shape["Geometria da cabine e do poço"]
        Vent["Ventilação e fluxo de ar"]
        Pressure["Controle de pressão (quando instalado)"]
        Vibration["Gestão de vibrações"]
        Guide["Sistemas de guiamento ou roletes (conforme o projeto)"]
        Aero --- Shape
        Aero --- Vent
        Aero --- Pressure
        Vibration --- Guide
    end
```

### 5.2 Gestão das mudanças de pressão durante o percurso

Em edifícios altos, um deslocamento vertical rápido pode criar diferença de pressão entre a cabine e o ambiente, contribuindo para desconforto nos ouvidos. A diferença depende da altitude, do tempo de viagem, da ventilação da cabine e de sua vedação.

Alguns elevadores rápidos usam vedação da cabine ou controle de pressão para reduzir o desconforto. O projeto e a faixa de controle variam conforme o produto e não garantem que os sintomas sejam evitados. A sensibilidade às mudanças de pressão também varia entre as pessoas.

### 5.3 Redução de vibrações

Em altas velocidades, as condições dos trilhos, o fluxo de ar no poço e a estrutura da cabine podem afetar o conforto.

Alguns elevadores rápidos usam sistemas ativos de guiamento ou roletes para reduzir vibrações. Os resultados dependem do alinhamento dos trilhos, do fluxo de ar, da estrutura da cabine, da velocidade e do ajuste. Relatos como o de uma moeda que permanece em pé não devem ser tratados como garantia geral de desempenho.

---

## Capítulo 6: desenvolvimentos atuais e conceitos futuros

Sistemas sem cabos com várias cabines também estão em desenvolvimento, em paralelo aos elevadores convencionais com cabos.

### 6.1 Elevadores sem casa de máquinas (MRL)

Em instalações sem casa de máquinas (MRL), parte dos equipamentos de acionamento e controle fica dentro ou perto do poço, em vez de em uma sala separada. Arranjo, capacidade, velocidade, percurso e espaço necessário variam conforme o produto e a instalação. MRL não significa que todos os equipamentos na cobertura sejam eliminados.

### 6.2 MULTI: conceito de várias cabines sem cabos

Em sistemas convencionais com cabos, a operação geralmente é organizada em torno de uma cabine por poço. MULTI é um conceito de desenvolvimento diferente, projetado para fazer circular várias cabines sem cabos.

A TK Elevator apresentou MULTI como um sistema sem cabos que usa motores lineares para mover várias cabines. Materiais públicos descrevem instalações de desenvolvimento e teste; o conceito deve ser diferenciado de um sistema amplamente instalado em edifícios comuns.

```mermaid
flowchart LR
    subgraph MultiSystem["Conceito de elevador circulante sem cabos MULTI"]
        direction TB
        Up["Poço vertical de subida"] --> Top["Trecho superior de transferência"]
        Top --> Down["Poço vertical de descida"]
        Down --> Bottom["Trecho inferior de transferência"]
        Bottom --> Up
    end
```

A TK Elevator descreveu MULTI como um conceito para circular várias cabines sem cabos, combinando deslocamentos verticais e transferências horizontais. Descrições públicas e instalações de teste não comprovam adoção comercial generalizada; o diagrama representa o conceito anunciado.

### 6.3 O conceito de elevador espacial

Um elevador espacial para a Terra continua sendo um conceito de pesquisa que envolve um cabo ou fita estendendo-se da superfície para além da órbita geoestacionária, veículos escaladores e desafios ambientais e operacionais. Nanotubos de carbono e outros materiais foram estudados como candidatos, mas uma fita com a resistência e a qualidade necessárias ainda não foi fabricada em comprimento e escala práticos. Os custos de construção e de transporte de carga também não têm estimativas estabelecidas.

---

## Conclusão: elevadores, segurança e ambiente construído

Elevadores combinam sistemas mecânicos, elétricos e de controle para transportar pessoas e cargas dentro dos edifícios. Seu desenvolvimento dependeu de muitos avanços de engenharia, incluindo suspensão, acionamentos de tração, freios e controle automático.

Elevadores permitem o uso de edifícios altos, enquanto a forma urbana também depende de transporte, uso do solo, construção, energia e políticas públicas. Uma operação segura requer projeto e instalação adequados, inspeção, manutenção e cumprimento dos requisitos aplicáveis a cada instalação. Dispositivos de proteção reduzem riscos em condições especificadas; não tornam falhas ou ferimentos impossíveis.

## Referências

- [Biblioteca do Congresso: demonstração de Otis no Crystal Palace em maio de 1854](https://www.loc.gov/item/today-in-history/september-20/)
- [National Academies: história e mecanismo do dispositivo de segurança de Otis](https://www.nationalacademies.org/read/24906/chapter/19)
- [Smithsonian: desenvolvimento inicial dos elevadores e demonstração de Otis em 1854](https://www.govinfo.gov/content/pkg/GOVPUB-SI-PURL-gpo20744/pdf/GOVPUB-SI-PURL-gpo20744.pdf)
- [Otis: sistemas de segurança para elevadores de edifícios altos](https://www.otis.com/tools-resources/high-rise-safety-systems)
- [TK Elevator: contrapesos](https://www.tkelevator.com/us/tools/classroom-on-demand/counterweights.html)
- [ASME: código de segurança A17.1 para elevadores e escadas rolantes](https://www.asme.org/codes-standards/find-codes-standards/safety-code-for-elevators-and-escalators/2022)
- [Hitachi: velocidade nominal de 1.260 m/min no Guangzhou CTF](https://www.hitachi.com/en/press/articles/2019/09/0927/)
- [Toshiba: tecnologia de controle de pressão para elevadores ultrarrápidos](https://www.toshiba-elevator.co.jp/elv/infoeng/technology/fastest/tec02.html)
- [TK Elevator: anúncio do sistema MULTI](https://www.tkelevator.com/global-en/newsroom/press-releases/thyssenkrupp-makes-the-future-a-reality-inauguration-of-the-worlds-first-rope-less-horizontal-vertical-elevator-system-multi-119755.html)
- [NASA NTRS: tecnologias críticas para futuros sistemas de elevador espacial](https://ntrs.nasa.gov/citations/20060000015)
- [J-STAGE: controle de grupo com entrada antecipada do destino](https://www.jstage.jst.go.jp/article/ieejeiss/124/7/124_7_1471/_article/-char/en)
