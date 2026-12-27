---
title: "O código que levou a humanidade à Lua: Margaret Hamilton e a engenharia de software da Apollo 11"
date: "2026-09-24T19:44:38+09:00"
description: "A Apollo 11, que realizou o primeiro pouso lunar tripulado em 1969, teve sucesso graças ao software robusto desenvolvido por Margaret Hamilton e sua equipe. Exploramos suas conquistas, que estabeleceram as bases da engenharia de software moderna, e os detalhes do código-fonte do Apollo Guidance Computer (AGC)."
slug: "history-apollo-11-margaret-hamilton"
categories: ["history"]
tags: ["apollo", "margaret-hamilton", "software-engineering"]
image: "eyecatch.jpg"
---

## 1. Introdução: O desafio sem precedentes de pousar na Lua

Em 20 de julho de 1969, no horário de verão do leste dos Estados Unidos, o módulo lunar da Apollo 11 pousou no Mar da Tranquilidade, e o comandante Neil Armstrong deu o primeiro passo na superfície lunar. Os [registros da missão da NASA](https://nssdc.gsfc.nasa.gov/planetary/lunar/apollo11info.html) documentam o pouso e a atividade extraveicular.

O Apollo Guidance Computer (AGC) orientava os módulos lunar e de comando e empregava circuitos integrados, uma tecnologia então relativamente nova. Margaret Hamilton liderou o desenvolvimento do software de voo no Instrumentation Laboratory do MIT; o trabalho foi realizado por uma equipe ampla, da qual ela e seus colegas faziam parte. [MIT](https://news.mit.edu/2026/margaret-hamilton-computing-pioneer-dies-1007) [Computer History Museum](https://computerhistory.org/profile/margaret-hamilton/?key=margaret-hamilton) [História da computação da NASA](https://www.nasa.gov/wp-content/uploads/static/history/computers/Ch2-5.html)

Este artigo examina o AGC, seu software de voo e o trabalho de Hamilton com seus colegas. Hamilton defendeu que o desenvolvimento de software fosse reconhecido como trabalho de engenharia, enquanto a equipe Apollo desenvolveu práticas para esse trabalho. [IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering)

***

## 2. O que é o Apollo Guidance Computer (AGC)?

O sistema de orientação, navegação e controle da Apollo usava dados de sensores e outras fontes para determinar a posição e a velocidade da nave e, quando necessário, enviar sinais de controle aos sistemas de propulsão. As estações em terra transmitiam comandos e dados por rádio e recebiam a telemetria da nave. Para o processamento em tempo real e o controle de bordo sujeito a prazos críticos, havia um AGC tanto no módulo de comando quanto no módulo lunar. [Apollo News Reference da NASA](https://www.nasa.gov/wp-content/uploads/static/history/alsj/LM08_Guidance-Navigation-Control_ppGN1-48.pdf#page=41)

### Restrições de hardware e arquitetura única

O AGC foi um dos primeiros computadores a adotar em grande escala os circuitos integrados (ICs). Suas especificações eram surpreendentemente fracas para os padrões modernos.

- **Frequência de clock**: 1,024 MHz (oscilador mestre: 2,048 MHz)
- **RAM (Erasable Memory)**: 2.048 palavras (cada palavra de 16 bits tem 15 bits de dados e 1 bit de paridade ímpar; cerca de 4 KiB no total)
- **ROM (Fixed Memory)**: 36.864 palavras (cerca de 72 kilobytes)
- **Peso**: cerca de 32 kg
[especificações do AGC e história da computação da NASA](https://www.nasa.gov/wp-content/uploads/static/history/computers/Ch2-5.html)

Com esses recursos limitados, ele tinha que realizar cálculos de trajetória em tempo real, controle de propulsores, renderização de tela e processamento de entrada dos astronautas simultaneamente.

### Core Rope Memory: Código fisicamente tecido

Trabalhadores qualificados da Raytheon passavam os fios à mão. Participantes do projeto AGC recordaram mais tarde que alguns engenheiros chamavam as trabalhadoras de “Little Old Ladies”. [MIT AGC conference recording](https://infinite.mit.edu/video/apollo-guidance-computer-project-mit-conference-series-part-3-11302001/)

O software destinado à memória fixa precisava ser entregue meses antes da missão para que as cordas fossem fabricadas e testadas. Alterar um módulo selado era difícil e exigia refazer a fiação, embora erros encontrados antes do fim da fabricação pudessem ser corrigidos na fábrica. A dificuldade de mudança pressionava as equipes a verificar o software cedo, mas não equivalia a uma garantia literal de perfeição. [História da computação espacial da NASA](https://ntrs.nasa.gov/api/citations/19880069935/downloads/19880069935_Optimized.pdf#page=47)
***

## 3. Margaret Hamilton e a engenharia de software

Hamilton estudou matemática no Earlham College e obteve o diploma de graduação em 1958. Depois, trabalhou no MIT com Edward Lorenz em software de previsão do tempo e, a partir de 1961, no projeto SAGE do Lincoln Laboratory. Entrou no projeto Apollo como programadora em 1965 e mais tarde liderou a equipe de software de voo das missões tripuladas. [MIT](https://news.mit.edu/2026/margaret-hamilton-computing-pioneer-dies-1007) e [Computer History Museum](https://computerhistory.org/profile/margaret-hamilton/?key=margaret-hamilton).

### Hamilton e o reconhecimento da engenharia de software

Nos primeiros anos da Apollo, o desenvolvimento de software ainda não tinha o mesmo reconhecimento profissional da engenharia de hardware. Hamilton relatou mais tarde que sua equipe desenvolveu métodos e ferramentas para o software de voo em tempo real. Essa experiência fundamentou sua defesa do reconhecimento do desenvolvimento de software como trabalho de engenharia. [IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering).

Hamilton defendeu que o desenvolvimento de software merecia reconhecimento como disciplina de engenharia. Ela explicou que começou a usar a expressão “software engineering” para distinguir esse trabalho da engenharia de hardware e reivindicar seu reconhecimento. Os métodos e as ferramentas do software de voo Apollo foram desenvolvidos por equipes maiores. [IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering).

Uma fotografia conhecida mostra Hamilton ao lado de uma pilha de impressões do software Apollo. A imagem dá uma ideia da documentação envolvida no desenvolvimento do software de voo.

***

## 4. A visão completa do código-fonte da Apollo 11

O código-fonte do programa Comanche 055 do módulo de comando e do Luminary 099 do módulo lunar foi digitalizado por meio do Virtual AGC e do MIT Museum e está disponível no GitHub. Essas transcrições revelam métodos de trabalho e soluções práticas dos engenheiros da época. [Repositório do código AGC da Apollo 11](https://github.com/chrislgarry/Apollo-11).

### Assembly do AGC e Interpreter

Além da linguagem assembly, o AGC usava uma linguagem interpretativa de nível mais alto desenvolvida no MIT. O Interpreter executava suas instruções por meio de ligações entre sub-rotinas básicas, permitindo descrever de forma compacta operações como cálculos vetoriais e matriciais. Isso economizava memória em comparação com uma implementação direta em código de máquina, mas aumentava o tempo de execução. [História da computação da NASA](https://www.nasa.gov/wp-content/uploads/static/history/computers/Ch2-6.html)

### Escalonamento com Executive e Waitlist

O Executive e o Waitlist do AGC coordenavam tipos diferentes de trabalho. O Executive gerenciava até sete jobs pendentes segundo prioridades definidas previamente e executava o job de maior prioridade. O Waitlist gerenciava até seis tarefas programadas para um momento próximo; quando chegava a hora, a tarefa interrompia um job menos urgente. [Memorando técnico do AGC sobre Executive e Waitlist](https://www.ibiblio.org/apollo/Documents/dg_memo_88.pdf#page=3)

### Tratamento de erros e mecanismo de reinicialização (BAILOUT)

Durante uma sobrecarga, o mecanismo de reinicialização reconfigurava o computador e reiniciava programas selecionados em pontos definidos de sua execução. Assim, o trabalho essencial podia continuar sem reiniciar as tarefas que causaram a sobrecarga.

Fonte: [NASA Apollo 11 Lunar Surface Journal, Program Alarms](https://history.nasa.gov/wp-content/uploads/static/history/alsj/a11/a11.1201-pa.html).

## 5. Alarmes de programa da Apollo 11: 1202 e 1201

Durante a descida final, o AGC exibiu o alarme de programa 1202 e, mais tarde, o 1201. Ambos indicavam que o Executive não conseguia alocar a área de memória necessária.

### Causa dos alarmes

A configuração incorreta dos seletores de modo do radar de encontro fez o AGC programar repetidamente jobs para processar dados de radar que não estavam realmente disponíveis. Quando não restou nenhum core set livre, foi acionado o alarme 1202. Mais tarde, o 1201 ocorreu porque não havia área VAC disponível para uma solicitação. Esses alarmes não eram leituras de uso da CPU.

### Tratamento do reinício e resposta da tripulação

A cada alarme, o AGC reinicializava e voltava a inicializar; em seguida, retomava programas selecionados em pontos de reinício definidos. Os jobs de radar que causaram o problema não eram reiniciados. Jack Garman, que havia preparado uma lista de códigos de alarme, reconheceu o 1202 e recomendou continuar a descida; Steve Bales deu o “Go”. [NASA Apollo 11 Lunar Surface Journal, Program Alarms](https://history.nasa.gov/wp-content/uploads/static/history/alsj/a11/a11.1201-pa.html).

```mermaid
sequenceDiagram
    participant R as "Radar de encontro"
    participant A as "AGC"
    participant E as "Executive"
    participant S as "Reinício"
    participant D as "Orientação e visor da tripulação"

    R->>A: "Configuração repete jobs de dados do radar"
    A->>E: "Solicitações ocupam core sets até não restar nenhum"
    E->>A: "Sem core set livre: alarme 1202"
    E->>A: "Solicitação posterior de VAC sem espaço: alarme 1201"
    A->>S: "Reinicializar e reconfigurar o AGC"
    S->>D: "Retomar programas escolhidos, não repetir jobs de radar causadores"
    D->>A: "Retomar orientação e visor da tripulação"
```

## 6. O impacto no desenvolvimento de software moderno

O código da Apollo 11 nos deixou muito mais do que apenas o fato de que fomos à Lua.

### Pioneirismo em processamento assíncrono e design fail-safe

Em um comunicado de 2003, a NASA descreveu o software assíncrono, o agendamento por prioridade, os testes de ponta a ponta e a participação humana nas decisões da equipe de Hamilton como fundamentos do projeto moderno de software confiável. Esses exemplos mostram como organizar o trabalho com recursos limitados, mas não comprovam uma ligação direta com todos os sistemas atuais. [Comunicado da NASA](https://history.nasa.gov/wp-content/uploads/static/history/alsj/a11/a11Hamilton.html).

### Código aberto e a resposta da comunidade

O código já estava disponível on-line antes de o repositório de Chris Garry no GitHub receber mais atenção em 2016. Os arquivos incluem nomes e comentários bem-humorados, como BURN_BABY_BURN e uma citação de Shakespeare. [FAQ do Virtual AGC](https://www.ibiblio.org/apollo/faq.html) e [repositório Apollo 11](https://github.com/chrislgarry/Apollo-11).

***

## 7. Conclusão: o trabalho e o legado de Hamilton

Hamilton liderou a equipe que desenvolveu o software de voo a bordo da Apollo e defendeu o reconhecimento do desenvolvimento de software como trabalho de engenharia. Muitos engenheiros e pesquisadores contribuíram para os métodos da Apollo e para o desenvolvimento da engenharia de software. [IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering)

Em 2016, o presidente Barack Obama concedeu a Hamilton a Medalha Presidencial da Liberdade, a maior honraria civil dos Estados Unidos. [Comunicado da Casa Branca](https://obamawhitehouse.archives.gov/the-press-office/2016/11/16/president-obama-names-recipients-presidential-medal-freedom/)

O AGC da Apollo 11 tinha 36.864 palavras de memória fixa e 2.048 palavras de memória apagável. A história do projeto e dos testes do software de voo sob essas limitações mostra a colaboração de Hamilton, seus colegas e muitas outras pessoas para sustentar as operações em tempo real. [Especificações do AGC da NASA](https://ntrs.nasa.gov/api/citations/19700015154/downloads/19700015154.pdf?attachment=true#page=29)
