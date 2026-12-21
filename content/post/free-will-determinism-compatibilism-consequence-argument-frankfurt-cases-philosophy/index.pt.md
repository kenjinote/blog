---
title: "Se tudo é determinado pelas leis da física, os humanos têm 'livre-arbítrio'? Determinismo, compatibilismo e responsabilidade moral"
description: "Uma análise filosófica e formal exaustiva do livre-arbítrio e da responsabilidade moral: o Demônio de Laplace e o determinismo causal, o Argumento da Consequência de Peter van Inwagen, o indeterminismo quântico e o Argumento da Sorte, o Argumento Básico de Galen Strawson, David Hume e os casos de Harry Frankfurt, as atitudes reativas de P.F. Strawson e o potencial de prontidão de Benjamin Libet."
slug: "free-will-determinism-compatibilism-consequence-argument-frankfurt-cases-philosophy"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Filosofia"
tags:
  - "Free Will"
  - "Metaphysics"
  - "Ethics"
  - "Philosophy of Action"
  - "Philosophy"
math: true
draft: false
---

## 1. Introdução: O trilema clássico do determinismo causal, livre-arbítrio e responsabilidade moral

Quando você rola esta página ou estende a mão para pegar o café, pode sentir o <strong>sentido de agência (Sense of Agency)</strong>: a impressão de que a maneira de agir depende de você e de que havia alternativas. Essa experiência aparece nos debates sobre elogio, censura e responsabilidade moral; algumas justificativas filosóficas da punição também recorrem a ela. Mas afirmar que toda condenação pressupõe a capacidade metafísica de ter agido de outro modo é uma posição filosófica, não uma descrição geral de todos os sistemas jurídicos.

Contudo, assim que observamos o ser humano sob a ótica das ciências naturais, essa intuição colide frontalmente com a arquitetura causal do universo físico. A contração das fibras musculares da sua mão resulta de potenciais de ação neuronais desencadeados pela liberação de neurotransmissores no córtex pré-frontal e nos gânglios da base — processos regidos estritamente pelas equações da eletrodinâmica, da termodinâmica e da mecânica quântica. Já em 1674, <strong>Estima-se que um cérebro humano médio contenha cerca de $10^{26}$ átomos ([estimativa da quantidade de átomos em um cérebro humano médio](https://pmc.ncbi.nlm.nih.gov/articles/PMC8017709/)). Baruch Spinoza</strong> (Carta 58) comparou a ilusão humana do livre-arbítrio a uma <strong>pedra lançada ao ar</strong> que subitamente adquirisse consciência: consciente de seu próprio esforço para continuar em movimento, mas ignorante da força externa que a arremessou, a pedra acreditaria voar por seu próprio livre-arbítrio. (Texto primário: [carta 58 de Spinoza, em inglês](https://www.earlymoderntexts.com/assets/pdfs/spinoza1661part3.pdf).)

### O Demônio de Laplace e a formalização modal do determinismo

Em 1814, em seu *Ensaio filosófico sobre as probabilidades*, <strong>Pierre-Simon Laplace</strong> formulou o célebre experimento mental do <strong>Demônio de Laplace</strong>: uma inteligência que em um dado instante conhecesse todas as forças que animam a natureza e as posições de todos os seres que a compõem abrangeria em uma única fórmula os movimentos dos maiores corpos do universo e os do átomo mais leve; nada seria incerto para ela, e tanto o futuro quanto o passado estariam presentes diante de seus olhos.

Na metafísica analítica contemporânea, o <strong>determinismo causal</strong> é definido rigorosamente por meio da lógica modal. Seja $P_0$ uma proposição verdadeira que descreve o estado microfísico completo do universo em um instante $t_0$ do passado remoto (por exemplo, há um bilhão de anos), seja $L$ a conjunção de todas as leis fundamentais verdadeiras da natureza, e seja $P$ uma proposição verdadeira que descreve uma ação humana em um instante futuro $t$ (ex.: *«Você levantará a mão direita no instante $t$»*). O determinismo afirma:

$$\Box \bigl( (P_0 \land L) \to P \bigr)$$

onde $\Box$ denota a necessidade metafísica (*«verdadeiro em todos os mundos possíveis»*). Em todo mundo possível que compartilhe exatamente o mesmo passado remoto $P_0$ e as mesmas leis naturais $L$ que o mundo atual, ocorre inexoravelmente a mesma ação $P$. Para a definição padrão e sua formulação como implicação, consulte o verbete da Stanford Encyclopedia of Philosophy sobre [determinismo causal](https://plato.stanford.edu/entries/determinism-causal/).

### Principais posições no debate sobre o livre-arbítrio

Esta formulação apresenta o trilema clássico do livre-arbítrio: as três teses a seguir parecem plausíveis, mas não podem ser todas verdadeiras ao mesmo tempo.
1. <strong>Tese do determinismo causal</strong>: Todos os acontecimentos, inclusive as decisões humanas e os movimentos do corpo, são determinados causalmente pelo estado passado $P_0$ e pelas leis da natureza $L$.
2. <strong>Tese incompatibilista</strong>: Se todos os acontecimentos são determinados pelo passado e pelas leis, as pessoas não têm a capacidade de agir de outro modo nem são a fonte última de suas ações; portanto, não possuem livre-arbítrio.
3. <strong>Tese da responsabilidade moral</strong>: As pessoas têm livre-arbítrio em pelo menos algumas ações e, por isso, são moralmente responsáveis por elas, podendo merecer elogio ou censura e, em certos casos, punição.
Conforme se aceitem ou rejeitem essas teses, o debate se divide em duas correntes principais — incompatibilismo e compatibilismo — e várias posições filosóficas.

```mermaid
flowchart TD
    Q1["Questão 1: O determinismo causal e o livre-arbítrio são compatíveis?"]
    Q1 -->|"Não (Incompatibilismo)"| Q2["Questão 2: O livre-arbítrio existe (o determinismo é falso)?"]
    Q1 -->|"Sim (Compatibilismo)"| COMP["Determinismo brando / Compatibilismo<br/>Hobbes, Hume, Frankfurt, Strawson, Fischer, Dennett"]

    Q2 -->|"Sim, o livre-arbítrio existe e o determinismo é falso"| LIB["Libertarianismo metafísico<br/>Chisholm, Kane, O'Connor"]
    Q2 -->|"Não, livre-arbítrio e responsabilidade última são impossíveis"| HARD["Incompatibilismo rígido (se o determinismo for verdadeiro: determinismo rígido)<br/>Pereboom, Galen Strawson"]

    LIB --> LIB1["Libertarianismo causal de eventos<br/>(Robert Kane: Ações Autoformadoras / SFA)"]
    LIB --> LIB2["Libertarianismo causal do agente<br/>(Chisholm e O'Connor: Causalidade substancial do Eu)"]

    COMP --> COMP1["Compatibilismo clássico (Ausência de coerção externa)<br/>Hobbes, Locke, Hume"]
    COMP --> COMP2["Compatibilismo de sequência atual e hierárquico<br/>Frankfurt (Volições de 2.ª ordem) e Fischer (Responsividade a razões)"]
    COMP --> COMP3["Compatibilismo interpessoal de atitudes reativas<br/>P.F. Strawson (Gratidão, ressentimento, comunidade moral)"]
```

| Posição Filosófica | Compatível com o determinismo? | Existe livre-arbítrio? | Existe responsabilidade moral última? | Condição central da liberdade | Filósofos representativos |
| :--- | :---: | :---: | :---: | :--- | :--- |
| <strong>Ceticismo incompatibilista sobre o livre-arbítrio</strong><br/>(Hard Incompatibilism) | Não | Não | Não (A punição retributiva é injustificada) | Nega que o indeterminismo, por si só, forneça o controle necessário ao livre-arbítrio ou à responsabilidade última; a autocausação é um argumento, não a definição da posição. | Baruch Derk Pereboom, Galen Strawson |
| <strong>Libertarianismo</strong><br/>(Libertarianism) | Não | Sim | Sim | Possibilidade indeterminista de agir de outro modo e origem última | Roderick Chisholm, Robert Kane, Timothy O'Connor |
| <strong>Compatibilismo clássico</strong><br/>(Classical Compatibilism) | Sim | Sim | Sim | Ausência de restrição ou coerção física externa; agir segundo os próprios desejos | Thomas Hobbes, John Locke, David Hume |
| <strong>Compatibilismo contemporâneo</strong> | Sim | Sim | Sim (Baseada na *sequência causal atual*) | Harmonia entre desejos de 1.ª ordem e volições de 2.ª ordem (Frankfurt); responsividade a razões (Fischer) | Harry Frankfurt, P.F. Strawson, John Martin Fischer, Daniel Dennett |

Spinoza é um cético histórico quanto ao livre-arbítrio e um forte necessitarista, mas sua visão representa um afastamento importante da estrutura do debate moderno. Por isso, ele não é apresentado aqui como representante direto do incompatibilismo duro contemporâneo ([Stanford Encyclopedia of Philosophy, “Free Will”](https://plato.stanford.edu/entries/freewill/)).

Nota terminológica: o <strong>semicompatibilismo</strong> de Fischer é a tese mais restrita de que a responsabilidade moral pode ser compatível com o determinismo. Ela não exige que a capacidade de agir de outro modo — ou o livre-arbítrio nesse sentido — também seja compatível com o determinismo; por isso, não resolve por si só a coluna “Existe livre-arbítrio?” da tabela. Consulte o verbete da Stanford Encyclopedia of Philosophy sobre <a href="https://plato.stanford.edu/entries/compatibilism/">compatibilismo</a>.

É importante distinguir determinismo rígido de incompatibilismo rígido: o determinista rígido aceita que o determinismo é verdadeiro e incompatível com o livre-arbítrio; o incompatibilista rígido nega o livre-arbítrio pertinente ou a responsabilidade última tanto se o determinismo for verdadeiro quanto se for falso. São posições relacionadas e parcialmente sobrepostas, mas não sinônimas. (Consulte as entradas da Stanford Encyclopedia sobre [argumentos a favor do incompatibilismo](https://plato.stanford.edu/entries/incompatibilism-arguments/) e [compatibilismo](https://plato.stanford.edu/entries/compatibilism/).)


---

## 2. O argumento mestre de Peter van Inwagen: O Argumento da Consequência

Em *An Essay on Free Will* (1983), <strong>Peter van Inwagen</strong> formulou <strong>o Argumento da Consequência (The Consequence Argument)</strong>:

> *«Se o determinismo é verdadeiro, então nossos atos são as consequências das leis da natureza e dos eventos no passado remoto. Mas não cabe a nós (not up to us) o que aconteceu antes de nascermos, e tampouco cabe a nós quais são as leis da natureza. Portanto, as consequências dessas coisas (incluindo nossos atos presentes) também não cabem a nós.»*

### O operador modal $\mathcal{N}$ e as regras de inferência $\alpha$ e $\beta$

Van Inwagen introduz o operador modal agencial $\mathcal{N} p$:

$$\mathcal{N} p \iff \text{«A proposição } p \text{ é verdadeira, e nenhum agente humano tem, ou jamais teve, qualquer escolha sobre se } p \text{ é verdadeira.»}$$

Esse operador rege-se por duas regras de inferência:
1. <strong>Regra $\alpha$ (Da necessidade lógica à impotência)</strong>: $\Box p \vdash \mathcal{N} p$. Ninguém tem escolha sobre verdades lógica ou metafisicamente necessárias.
2. <strong>Regra $\beta$ (Transferência da impotência / Transfer of Powerlessness)</strong>: $\mathcal{N} p,\; \mathcal{N}(p \to q) \vdash \mathcal{N} q$. Se ninguém tem escolha sobre $p$ nem sobre a condicional $(p \to q)$, então ninguém tem escolha sobre $q$.

### Derivação formal em sete passos

$$\begin{aligned}
1.\quad &\Box \bigl( (P_0 \land L) \to P \bigr) &&\text{[Premissa 1: Definição do determinismo causal]} \\
2.\quad &\Box \bigl( P_0 \to (L \to P) \bigr) &&\text{[De (1) por exportação proposicional]} \\
3.\quad &\mathcal{N} \bigl( P_0 \to (L \to P) \bigr) &&\text{[De (2) aplicando a Regra } \alpha\text{]} \\
4.\quad &\mathcal{N} P_0 &&\text{[Premissa 2: Princípio da fixidez do passado remoto]} \\
5.\quad &\mathcal{N} (L \to P) &&\text{[De (3) e (4) aplicando a Regra } \beta\text{]} \\
6.\quad &\mathcal{N} L &&\text{[Premissa 3: Princípio da fixidez das leis da natureza]} \\
7.\quad &\mathcal{N} P &&\text{[De (5) e (6) aplicando a Regra } \beta \text{ — Q.E.D.]}
\end{aligned}$$

### Respostas compatibilistas: Os «milagres locais» de David Lewis e o contraexemplo à Regra $\beta$

1. <strong>David Lewis (*«Are We Free to Break the Laws?»*, 1981)</strong>: Lewis distingue entre a capacidade em <strong>sentido forte</strong> (causar mediante a própria ação uma violação das leis físicas, o que é impossível: $\mathcal{N}_{\text{strong}} L$) e a capacidade em <strong>sentido fraco contrafactual</strong>: *se* eu tivesse decidido não levantar a mão ($\neg P$), no mundo possível mais próximo do atual teria ocorrido um minúsculo <strong>milagre local de divergência</strong> nas sinapses do meu cérebro pouco antes da decisão, tornando $L$ falsa nesse mundo contrafactual ($\neg \mathcal{N}_{\text{weak}} L$).
2. <strong>McKay e Johnson (1996) contra a Regra $\beta$</strong>: As regras $\alpha$ e $\beta$ implicam logicamente a <strong>Aglomeração</strong> ($\mathcal{N} p, \mathcal{N} q \vdash \mathcal{N}(p \land q)$). Mas se você escolhe livremente *não* lançar uma moeda justa, tanto $\mathcal{N} p$ (*«A moeda não cai em cara»*) quanto $\mathcal{N} q$ (*«A moeda não cai em coroa»*) são verdadeiras (pois nem mesmo lançando-a você poderia garantir cara ou coroa), mas $\mathcal{N}(p \land q)$ (*«A moeda não cai nem em cara nem em coroa»*) é <strong>falsa</strong>, já que bastava lançar a moeda para garantir que caísse em uma das duas!


**Estado do debate:** Nas apresentações padrão, a Regra $\alpha$ costuma ser considerada plausível, embora também tenha sido contestada. A Regra $\beta$ é o passo central em disputa. O contraexemplo de McKay e Johnson questiona a combinação original do operador $\mathcal{N}$ com a Regra $\beta$; ele não refuta todas as versões do Argumento da Consequência. Van Inwagen propôs uma revisão com $\mathcal{N}^*$, enquanto Finch e Warfield apresentaram uma regra diferente, $\beta_2$. Consulte a [visão geral da Stanford Encyclopedia of Philosophy](https://plato.stanford.edu/entries/incompatibilism-arguments/) para o debate e as respostas.
---

## 3. O indeterminismo quântico salva o livre-arbítrio? O Argumento da Sorte e o Argumento Básico de Strawson

Pode o colapso probabilístico da função de onda segundo a <strong>regra de Born</strong> ($|\psi\rangle = c_1 |A\rangle + c_2 |B\rangle$, com $|c_1|^2 + |c_2|^2 = 1$) resgatar o livre-arbítrio?

### O Argumento da Sorte (The Luck / Mind Argument)

Se a sua decisão moral entre denunciar uma fraude ($A$) ou aceitar um suborno ($B$) for decidida no último microssegundo por um <strong>salto quântico aleatório e sem causa</strong> no seu córtex pré-frontal, então não é *você* quem controla racionalmente o resultado, mas o acaso cego de um dado subatômico! Como demonstram o <strong>Argumento do Rebobinamento (Rollback Argument)</strong> de van Inwagen (2000) e a <strong>sorte entre mundos (Cross-world Luck)</strong> de Alfred Mele (2006), substituir as correntes de Laplace por uma roleta quântica não gera agência responsável, mas espasmos aleatórios.

### Modelos libertários e o Argumento Básico de Galen Strawson (1994)

Uma resposta libertária são as <strong>ações autoformadoras (SFA)</strong> de Robert Kane: em alguns conflitos, um esforço de vontade indeterminado contribuiria para a escolha sem determiná-la. Em 2024, Kane revisou sua antiga resposta de dois esforços simultâneos para propor esforços sucessivos durante a deliberação. Se isso responde à objeção da sorte continua em debate ([SEP](https://plato.stanford.edu/entries/incompatibilism-theories/)). Outra resposta é a <strong>causalidade do agente</strong> de Chisholm e O’Connor ($S \xrightarrow{\text{agent-causes}} A$).

Não obstante, em 1994 <strong>Galen Strawson</strong> apresentou o <strong>Argumento Básico (The Basic Argument)</strong> para defender que a responsabilidade moral última seria impossível, seja o universo determinista ou indeterminista. Essa conclusão depende de premissas filosóficas controversas, e o argumento recebeu críticas e respostas:
1. Quando você age ($A$), faz o que faz devido ao modo como é mental e caracterologicamente ($M_1$).
2. Para ser ultimamente responsável por $A$, deve ser ultimamente responsável por ser $M_1$.
3. Para ser responsável por $M_1$, seria preciso tê-lo escolhido com base em princípios anteriores $M_0$; a responsabilidade por $M_0$ exigiria $M_{-1}$, e assim por diante, em um <strong>regresso infinito ($A \leftarrow M_1 \leftarrow M_0 \leftarrow M_{-1} \leftarrow \cdots$)</strong>. Para Strawson, essa reflexão remete a condições que não escolhemos, como hereditariedade e experiências iniciais. É preciso argumentar mais para concluir que inexiste toda forma de responsabilidade. Nada pode ser <strong>*Causa Sui</strong>* (causa de si mesmo).

---


**Escopo desta seção:** O exemplo quântico-neural é hipotético, não uma explicação estabelecida de como as escolhas ocorrem no cérebro. O Argumento da Sorte apresenta um desafio importante sobre o controle em escolhas indeterministas, mas sua conclusão é debatida e há respostas libertárias. O Argumento Básico de Strawson trata da responsabilidade moral “última” e não decide todos os sentidos de responsabilidade. Consulte a [discussão da SEP sobre livre-arbítrio e sorte](https://plato.stanford.edu/entries/freewill/) e as [críticas e respostas a Strawson](https://plato.stanford.edu/entries/skepticism-moral-responsibility/).
## 4. A revolução compatibilista: De Hume aos casos de Harry Frankfurt

Hobbes e Hume distinguem liberdade de coerção externa; para Hume, a necessidade causal não impede que alguém aja segundo a própria vontade. Ele relaciona a atribuição de uma ação às conexões regulares entre ação, motivos e caráter. Há diferentes interpretações sobre como sua doutrina da necessidade fundamenta a responsabilidade; ela não estabelece uma tese geral e incontestada de que o determinismo, por si só, seja suficiente. Veja <a href="https://plato.stanford.edu/entries/hume-freewill/">SEP: Hume on Free Will</a>.

As posições de Hobbes e Hume não são idênticas. O exemplo de John Locke de uma pessoa presa em um quarto sem saber que a porta está trancada também se tornou importante para o debate posterior sobre possibilidades alternativas. Na primeira metade do século XX, G. E. Moore e A. J. Ayer propuseram análises condicionais: dizer que o agente $S$ poderia ter feito algo diferente de $A$ equivaleria, numa forma simplificada, a dizer que, se tivesse escolhido outra ação, poderia tê-la executado. Essa não é uma definição única e consensual.

Essas análises foram contestadas: uma pessoa pode satisfazer a condição “se tivesse escolhido de outro modo, poderia ter agido assim” e, ainda assim, ser incapaz de formar essa escolha por causa de uma compulsão. Os exemplos de Austin e Lehrer mostram que uma condicional simples nem sempre descreve a capacidade de agir. Além disso, a ausência de obstáculos externos talvez não explique como compulsões internas afetam a formação e o controle dos desejos. Veja <a href="https://plato.stanford.edu/entries/compatibilism/">SEP: Compatibilism</a>.

### O desafio de Harry Frankfurt ao Princípio das Possibilidades Alternativas (PAP, 1969)

Em 1969, no artigo *«Alternate Possibilities and Moral Responsibility»*, <strong>Harry Frankfurt</strong> questionou o <strong>Princípio das Possibilidades Alternativas (PAP: $\text{Resp}(S,A) \implies \Diamond \neg A$)</strong> por meio do caso de <strong>Black e Jones</strong>:

A descrição a seguir é uma variante esquemática para esclarecer o argumento, não uma reconstrução literal do caso original de Frankfurt. O neurochip e os sinais neurológicos são pressupostos deste experimento mental.

O PAP recebeu amplo apoio histórico, mas nunca foi universalmente aceito. Até aproximadamente meados do século XX, ambos os lados dos debates sobre livre-arbítrio e determinismo muitas vezes o tomavam como premissa. Incompatibilistas sustentavam que a responsabilidade exige alternativas reais e que o determinismo as elimina; compatibilistas clássicos defendiam uma interpretação condicional dessas alternativas. Frankfurt propôs que, se seu caso for bem-sucedido, a responsabilidade pode subsistir mesmo quando o agente não poderia agir de outro modo (<a href="https://plato.stanford.edu/entries/alternative-possibilities/">SEP: história e debate do PAP</a>).

* O neurocirurgião <strong>Black</strong> quer que <strong>Jones</strong> vote no candidato $X$ e implanta secretamente um chip em seu cérebro.
* <strong>Protocolo contrafactual</strong>: Se Jones mostrar o sinal neurológico prévio $T$ de que vai votar em $Y$, o chip ativa-se imediatamente e força eletronicamente Jones a votar em $X$. Se Jones mostrar o sinal $\neg T$ e decidir por si mesmo votar em $X$, o chip permanece <strong>completamente inativo (dormant)</strong>.
* <strong>Sequência atual</strong>: Jones delibera por conta própria e vota voluntariamente em $X$; o chip de Black nunca se ativa!

```mermaid
flowchart TD
    START["Jones delibera na cabine de votação<br/>(O chip inativo de Black está implantado em seu cérebro)"]
    START -->|"Sequência causal atual:<br/>Jones mostra o sinal voluntário ¬T"| ACT["O chip permanece 100% inativo (Zero interferência)"]
    START -.->|"Sequência contrafactual:<br/>Se Jones tivesse mostrado o sinal T para o candidato Y"| CF["O chip ativa-se imediatamente e força o voto em X"]

    ACT --> VOTE_ACT["Jones vota em X por suas próprias razões e após deliberar"]
    CF -.-> VOTE_CF["Jones é forçado pelo chip a votar em X"]

    VOTE_ACT --> RESP["Conclusão pretendida por Frankfurt: pode haver responsabilidade mesmo sem alternativas.<br/>Se o caso consegue refutar o PAP continua em debate."]
```

O caso levanta duas perguntas. <strong>Jones poderia ter votado em alguém que não fosse $X$?</strong> Pela hipótese, se ele estivesse prestes a escolher $Y$, Black interviria e o obrigaria a votar em $X$; ainda se discute se casos assim eliminam todas as alternativas relevantes. <strong>Jones é moralmente responsável por votar em $X$?</strong> A resposta proposta por Frankfurt é sim: o chip não interveio, e Jones agiu por suas próprias razões após deliberar. Tanto essa intuição quanto o sucesso do caso em excluir alternativas são contestados.

Os casos de Frankfurt direcionam a atenção para como a ação realmente ocorreu, mas não resolvem por si sós o debate sobre determinismo nem estabelecem uma teoria geral de responsabilidade baseada apenas na sequência causal efetiva.

### A defesa do dilema e suas respostas

A <strong>defesa do dilema</strong>, associada a Robert Kane, David Widerker e Carl Ginet, pergunta se um caso de Frankfurt consegue assegurar ao mesmo tempo a responsabilidade de Jones e a ausência de alternativas:

* Se o sinal prévio determina causalmente a escolha de Jones, incompatibilistas podem rejeitar que ele seja responsável; presumir essa responsabilidade seria pressupor o que está em disputa.
* Se o sinal não determina a escolha, Jones parece conservar uma alternativa robusta. Esse é o segundo lado do dilema e não depende da alegação de que o dispositivo não teria tempo para intervir no último instante.

Os <strong>casos de bloqueio</strong> de Mele e Robb e os <strong>casos de amortecimento</strong> de Hunt tentam fechar alternativas sem um sinal prévio causalmente suficiente. Uma objeção é que o próprio bloqueio pode determinar causalmente a escolha e reabrir o primeiro lado do dilema.

O <strong>caso de evasão fiscal</strong> de Derk Pereboom oferece uma resposta do tipo amortecimento. Joe tem liberdade libertária e considera declarar uma dedução fiscal ilegal. Uma razão moral forte poderia fazê-lo mudar de ideia, mas o surgimento dessa razão não está determinado e sua presença, por si só, não garante que ele pague o imposto. O dispositivo de Black foi programado para intervir se detectasse uma razão moral de intensidade especificada. Na sequência efetiva, tal razão não surge, Joe sonega o imposto e o dispositivo permanece inativo. O caso pretende mostrar que a responsabilidade pode subsistir mesmo que o dispositivo impedisse a alternativa; ainda se discute se ele exclui alternativas sem determinar causalmente sua ausência e se sustenta o juízo de responsabilidade.

O <strong>semicompatibilismo de John Martin Fischer</strong> trata da compatibilidade entre responsabilidade moral e determinismo, não da compatibilidade de toda forma de liberdade com o determinismo. Fischer distingue <strong>controle regulativo</strong> (a capacidade de agir de outro modo) de <strong>controle de orientação</strong>, exercido por um mecanismo do agente sensível a razões. Essa distinção desloca o foco para o processo efetivo da ação, mas não resolve sozinha todas as objeções aos casos de Frankfurt. Veja <a href="https://plato.stanford.edu/entries/alternative-possibilities/">SEP: possibilidades alternativas, dilema e respostas</a>.


<strong>Ressalva:</strong> Os casos de Frankfurt foram propostos como contraexemplos ao PAP, mas ainda se discute se realmente eliminam as alternativas e se a responsabilidade persiste nessas condições. Por si sós, não demonstram que o PAP é falso nem que a responsabilidade depende apenas da sequência causal efetiva. A <a href="https://plato.stanford.edu/entries/alternative-possibilities/">Stanford Encyclopedia of Philosophy</a> reúne objeções e respostas.

---

## 5. Volições hierárquicas, responsividade a razões, atitudes reativas e neurociência

1. <strong>A teoria hierárquica da vontade de Frankfurt (1971)</strong>:
   Frankfurt distingue desejos de primeira ordem das volições de segunda ordem, pelas quais uma pessoa quer que certo desejo se torne sua vontade efetiva. A harmonia entre ambos pode explicar a liberdade da vontade nesse modelo, mas não resolve, por si só, a responsabilidade moral nem a possibilidade de agir de outro modo. A teoria continua em debate.
2. <strong>A responsividade moderada a razões de Fischer e Ravizza (1998)</strong>:
   Na teoria do controle de orientação, o mecanismo que de fato opera deve apresentar um padrão regular de reconhecimento de razões e poder responder, em ao menos alguns casos pertinentes, a uma razão suficiente com outra ação. Também há uma condição histórica de apropriação do mecanismo. São condições propostas para a responsabilidade, e seu alcance e suficiência continuam em debate ([SEP: Moral Responsibility](https://plato.stanford.edu/entries/moral-responsibility/)).
3. <strong>As atitudes reativas de P.F. Strawson (*«Freedom and Resentment»*, 1962)</strong>:
   Strawson analisa como nossas práticas de censura e elogio se relacionam com as atitudes reativas das relações interpessoais. Ele destaca o quanto elas estão enraizadas na vida social, mas não prova simplesmente que abandoná-las seja psicologicamente impossível nem decide se o determinismo é verdadeiro. Essa descrição deve ser distinguida da questão prática de saber se seria desejável abandoná-las.
4. <strong>Dennett sobre determinismo e fatalismo</strong>:
   Dennett argumenta que o determinismo não torna deliberação e escolha causalmente ineficazes: raciocinar, aprender e antecipar podem integrar a cadeia causal que altera o que ocorre. É um argumento compatibilista em favor de certa concepção de liberdade, não uma prova incontestada de que o determinismo seja compatível com toda noção de liberdade ou responsabilidade ([SEP: Compatibilism](https://plato.stanford.edu/entries/compatibilism/)).
5. <strong>O experimento de Libet e o modelo de Schurger (2012)</strong>:
   Nas médias de Libet (1985)](https://www.cambridge.org/core/journals/behavioral-and-brain-sciences/article/abs/div-classtitleunconscious-cerebral-initiative-and-the-role-of-conscious-will-in-voluntary-actiondiv/D215D2A77F1140CD0D8DA6AB93DA5499), o potencial de prontidão precedeu em cerca de 350 ms o momento W relatado pelos participantes. W é um relato subjetivo e a tarefa envolvia um movimento simples; esse intervalo, por si só, não demonstra que uma escolha específica já estivesse definida antes da consciência. Um estudo de fMRI de 2008 encontrou informação preditiva fraca, apenas um pouco acima do acaso, para escolhas arbitrárias entre botões esquerdo e direito — não que cada decisão individual estivesse fixada segundos antes ([Soon et al.](https://doi.org/10.1038/nn.2112)).
   Na pequena amostra de Maoz et al. (2019), a amplitude do RP na condição de escolher deliberadamente uma instituição beneficente não foi estatisticamente diferente de zero, enquanto o RP apareceu na condição arbitrária. Isso indica uma diferença entre tarefas, não a ausência de RP em toda decisão significativa ([estudo](https://elifesciences.org/articles/39787)). Schurger et al. propuseram um modelo de acumulador estocástico no qual a média de tentativas alinhadas ao movimento pode produzir um sinal anterior. É uma explicação alternativa influente, mas não prova que o RP seja apenas ruído nem que a intenção consciente sempre coincida com a passagem do limiar ([Schurger et al.](https://pubmed.ncbi.nlm.nih.gov/22869750/)).
---

## 6. Conclusão: Justiça penal e autonomia humana

As conclusões do debate sobre livre-arbítrio dependem do sentido atribuído à liberdade e à responsabilidade. O argumento da consequência pergunta se podemos agir de outro modo caso o determinismo seja verdadeiro; os argumentos da sorte levantam dificuldades para teorias indeterministas da escolha; e o Argumento Básico de Galen Strawson trata da responsabilidade moral última. São argumentos distintos e controversos; não estabelecem que toda concepção de liberdade ou responsabilidade seja impossível ([SEP: Free Will](https://plato.stanford.edu/entries/freewill/); [SEP: Skepticism About Moral Responsibility](https://plato.stanford.edu/entries/skepticism-moral-responsibility/)).

Céticos da responsabilidade como Derk Pereboom e Gregg Caruso argumentam que a punição retributiva não pode ser justificada apenas pela afirmação de que os infratores merecem sofrer. O modelo de saúde pública e quarentena de Caruso é uma proposta normativa alternativa que considera a proteção social, a reabilitação e mudanças nas condições sociais relevantes. A analogia com a quarentena serve para discutir intervenções protetivas; não equipara pessoas a agentes patogênicos. O alcance e as salvaguardas do modelo continuam em debate ([Caruso, *Rejecting Retributivism*, cap. 6](https://www.cambridge.org/core/books/rejecting-retributivism/public-healthquarantine-model-i/0A8BD1B267B9B5A8616D21ED33418600); [SEP: responsabilidade moral](https://plato.stanford.edu/entries/moral-responsibility/)).

Compatibilistas oferecem explicações diferentes de como liberdade e responsabilidade poderiam existir mesmo que o determinismo fosse verdadeiro. As teorias de Frankfurt, Fischer e Ravizza e Strawson são propostas distintas, e nenhuma encerrou o debate. A deliberação pode integrar a cadeia causal de uma ação; permanece em aberto se isso satisfaz as condições necessárias para liberdade ou responsabilidade. Explicar a ação humana dentro da ordem física e decidir como as pessoas devem ser tratadas e como a sociedade deve responder são questões relacionadas, mas distintas.
