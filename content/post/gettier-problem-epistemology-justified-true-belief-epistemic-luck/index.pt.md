---
title: "É possível crer com boas razões e acertar por pura sorte sem 'saber'?：O problema de Gettier e a essência do conhecimento"
slug: "gettier-problem-epistemology-justified-true-belief-epistemic-luck"
date: 2026-10-14T01:00:00+09:00
image: "eyecatch.jpg"
math: true
draft: false
tags: ["Filosofia", "Epistemologia", "Problema de Gettier", "Crença verdadeira justificada", "Sorte epistêmica", "Filosofia contemporânea", "Epistemologia da IA"]
categories: ["Filosofia"]
description: "Como uma crença pode ser justificada e verdadeira sem constituir conhecimento? Em 1963, Edmund Gettier questionou, em um artigo de três páginas, a suficiência da análise da crença verdadeira justificada (JTB). Da teoria causal aos celeiros falsos e aos desafios da inteligência artificial."
---

## Introdução: O artigo de três páginas que questionou uma análise do conhecimento

No dia a dia, empregamos a palavra «saber» com absoluta naturalidade:
- «Eu sei que está chovendo» (porque vejo a chuva pela janela);
- «Eu sei que a Terra orbita o Sol» (graças à física e à astronomia);
- «Eu sei que $2 + 2 = 4$» (pelas leis da lógica matemática).

Porém, sob o olhar da epistemologia: <strong>o que significa rigorosamente para uma mente consciente 'saber' algo? Quais são os requisitos definitivos do conhecimento?</strong>

No *Teeteto*, Platão examina a proposta de que conhecimento seja juízo verdadeiro acompanhado de uma explicação (logos); o *Mênon* discute como opiniões verdadeiras podem se tornar conhecimento estável quando “amarradas” por uma explicação. São antecedentes importantes, mas não a fórmula moderna de JTB aceita por 2.300 anos. A análise JTB foi articulada em debates de meados do século XX sobre condições necessárias e suficientes do conhecimento; em 1963, Gettier questionou sua suficiência.
Um sujeito $S$ sabe que $P$ se e somente se:
1. <strong>Crença</strong>: $S$ crê genuinamente que $P$ ($B_S(P)$);
2. <strong>Verdade</strong>: $P$ é um fato objetivo na realidade ($P = \text{Verdadeiro}$);
3. <strong>Justificação</strong>: $S$ possui evidências racionais e adequadas para crer que $P$ ($J_S(P)$).

```mermaid
flowchart TD
    subgraph JTB ["A Definição Clássica do Conhecimento (JTB)"]
        direction LR
        J["Justificação (J)<br/>Evidências racionais suficientes"] --- T["Verdade (T)<br/>Fato objetivo no mundo"]
        T --- B["Crença (B)<br/>Assentimento mental do sujeito"]
    end
    JTB ==>|Interseção das três condições| K["Conhecimento (K)<br/>S sabe que P"]
```

A análise JTB tornou-se um tema central nos debates sobre a definição do conhecimento em meados do século XX. Em <strong>junho de 1963</strong>, um jovem professor da Wayne State University, <strong>Edmund L. Gettier (1927–2021)</strong>, publicou um artigo de apenas <strong>três páginas</strong> na revista *Analysis*: *«Is Justified True Belief Knowledge?»*. Gettier apresentou contraexemplos irrefutáveis demonstrando que as três condições da JTB podem ser plenamente satisfeitas sem que haja qualquer conhecimento genuíno!

---

## 1. Os contraexemplos originais de Gettier

### Caso 1: Smith, Jones e as dez moedas
Smith e Jones se candidataram à mesma vaga. O presidente da empresa assegura a Smith que Jones será escolhido. Dez minutos antes, Smith havia contado as dez moedas no bolso de Jones. Smith deduz formalmente:
> *(e) O homem que conseguirá o emprego tem dez moedas no bolso.*

Sem que Smith soubesse, ele próprio — e não Jones — conseguiu a vaga. Ele também não sabia que tinha <strong>exatamente dez moedas</strong> no bolso.
A proposição *(e)* é verdadeira, acreditada por Smith e plenamente justificada. Contudo, Smith sabia disso? <strong>Não!</strong> Foi um mero golpe de sorte.

---

### Caso 2: O Ford e Brown em Barcelona

Smith tem fortes evidências para acreditar em $(f)$, isto é, que Jones possui um Ford: pelo que Smith consegue lembrar, Jones sempre teve um Ford e, pouco antes, ofereceu-lhe uma carona dirigindo um Ford. Smith, porém, não sabe onde está seu amigo Brown. Com base em sua crença justificada em $(f)$, Smith infere:
> <strong>$(h)$ Jones possui um Ford, ou Brown está em Barcelona.</strong>

A inferência de $(f)$ para $(h)$ é logicamente válida, portanto Smith está justificado ao acreditar em $(h)$. Mas Jones não é dono do carro que dirige naquele momento; trata-se de um carro alugado. Por pura coincidência, Brown está de fato em Barcelona, sem que Smith saiba. Assim, $(h)$ é verdadeira, acreditada por Smith e justificada. Ainda assim, Smith não sabe que ela é verdadeira: sua verdade depende da localização desconhecida de Brown, não das evidências de Smith sobre a propriedade do carro por Jones.

---
## 2. Uma interpretação influente: sorte epistêmica (Epistemic Luck)

O caso clássico das dez moedas costuma ser explicado pela combinação de <strong>má sorte e boa sorte</strong>:
1. <strong>Má sorte inicial</strong>: a justificação apoia-se num fato falso (Jones não é contratado);
2. <strong>Boa sorte corretiva</strong>: uma coincidência cósmica independente torna a proposição verdadeira (Smith tem dez moedas).
Segundo esse diagnóstico, a verdade da crença depende de uma coincidência e se desconecta de sua base justificativa. Segundo algumas abordagens, esse tipo de sorte ameaça o conhecimento, mas ainda se discute quais tipos de sorte são incompatíveis com ele.

---

## 3. Debates sobre uma quarta condição

- <strong>Eliminação de premissas falsas (No False Lemmas)</strong>: É questionada pelo caso do <strong>relógio parado</strong> (olhar às 8h20 para um relógio quebrado há 24 horas exatamente às 8h20).
- <strong>Teoria causal de Goldman</strong>: Exige uma conexão causal adequada entre fato e crença; seus limites aparecem no caso do <strong>país dos celeiros falsos (Fake Barn Country)</strong>.
- <strong>Rastreamento da verdade de Nozick (Truth-Tracking)</strong>: Demanda sensibilidade contrafactual: «se $P$ não fosse verdade, $S$ não acreditaria que $P$».

---

### 3.4 Internalismo e externalismo

O <strong>internalismo</strong> e o <strong>externalismo</strong> são famílias de posições sobre o que importa para a justificação e o conhecimento, não duas doutrinas únicas. Algumas versões internalistas exigem que as razões ou evidências relevantes para a justificação sejam acessíveis ao sujeito por reflexão ou razão. Algumas versões externalistas permitem que fatores como a confiabilidade do processo de formação da crença sejam relevantes, mesmo que o sujeito não consiga reconhecê-los plenamente por reflexão. A distinção não surgiu apenas do problema de Gettier, e cada família inclui versões diferentes. [Panorama das distinções entre internalismo e externalismo](https://academic.oup.com/edited-volume/28233/chapter-abstract/213291819)

### 3.5 A abordagem Knowledge First de Timothy Williamson

Em *Knowledge and Its Limits* (2000), Timothy Williamson propõe um ponto de partida explicativo alternativo: o conhecimento não é analisado como uma combinação de crença, verdade e justificação; o próprio conhecimento é tratado como fundamental na epistemologia. O conhecimento também é factivo: se alguém sabe uma proposição, ela deve ser verdadeira. Crença e justificação são compreendidas a partir desse ponto de partida. Knowledge First é uma alternativa influente, não uma solução universalmente aceita para o problema de Gettier. [A apresentação de Knowledge First por Williamson](https://academic.oup.com/book/12538/chapter-abstract/162294855)

### 3.6 A proposta anti-sorte de Duncan Pritchard

Duncan Pritchard defende uma abordagem anti-sorte segundo a qual o conhecimento exige <strong>segurança epistêmica (safety)</strong>. Em termos aproximados, em situações possíveis próximas nas quais uma pessoa forma a mesma crença de modo semelhante, essa crença não seria facilmente falsa. Isso difere da condição de <strong>sensibilidade</strong> de Nozick, que pergunta se a pessoa deixaria de acreditar em $P$ caso $P$ fosse falsa.

Pritchard defende a segurança como condição <strong>necessária, mas não suficiente</strong> para o conhecimento. Portanto, ela não é apresentada como definição completa, e permanece em debate quais situações possíveis contam como próximas. Trata-se de uma proposta teórica, não de uma definição consensual. [Defesa de Pritchard de uma abordagem anti-sorte modesta](https://www.cambridge.org/core/books/abs/sensitivity-principle-in-epistemology/in-defence-of-modest-antiluck-epistemology/4BADF2C07E0A6B97E41C6C64F4952466)

## 4. Epistemologia das virtudes e IA

- <strong>O modelo AAA de Ernest Sosa</strong>: O conhecimento assemelha-se ao tiro com arco: deve ser preciso (Accurate), hábil (Adroit) e, sobretudo, apropriado (Apt) — a vitória deve provir da virtude do agente, não do acaso. Aplicado às crenças: Accurate significa que a crença é verdadeira; Adroit, que manifesta uma competência cognitiva; e Apt, que é verdadeira graças a essa competência. Sosa distingue o conhecimento animal (crença apta) do conhecimento reflexivo, que também requer reconhecer e defender adequadamente essa aptidão. [artigo de Sosa](https://media.philosophy.ox.ac.uk/assets/pdf_file/0018/909/A_VIRTUE_EPISTEMOLOGY.pdf)
- <strong>Modelos de linguagem (LLM)</strong>: A comparação com Gettier é uma analogia, não um diagnóstico geral dos modelos de linguagem: uma resposta correta, por si só, não prova que o sistema tenha conhecimento nem que sua base seja confiável.

### A explicação genealógica de Edward Craig

Em *Knowledge and the State of Nature* (1990), Edward Craig investiga a possível função social do conceito de conhecimento, em vez de começar pela busca de condições necessárias e suficientes. Por meio de um experimento mental sobre um estado de natureza hipotético, examina como as pessoas poderiam depender umas das outras para obter informações. Segundo sua hipótese, o conceito de “conhecer” ajuda a identificar e recomendar <strong>informantes confiáveis</strong>. Acertar por acaso não garante que alguém forneça informações confiáveis em outros casos. Trata-se de uma explicação filosófica de uma possível função do conceito, não de uma história comprovada de sua origem real. [Descrição do livro pela OUP](https://academic.oup.com/book/2660)

## 5. O problema de Gettier na era da IA: modelos de linguagem podem saber?

Comparar as respostas de modelos de linguagem com os casos de Gettier é uma analogia, não uma conclusão sobre se os modelos têm crenças, justificação ou conhecimento. Uma resposta correta, por si só, não comprova que seus fundamentos sejam confiáveis.

Experimentos mostram que explicações passo a passo podem omitir fatores que influenciaram a resposta ou justificá-la depois; a fidelidade varia conforme a tarefa e as condições ([Turpin et al., 2023](https://arxiv.org/abs/2305.04388); [Lanham et al., 2023](https://arxiv.org/abs/2307.13702)). Por isso, é importante verificar fontes e evidências, testar respostas quando a formulação da pergunta muda e, em usos de alto risco, adotar validação independente e supervisão humana. Esses resultados se limitam a tarefas e modelos específicos e não decidem se máquinas podem ter conhecimento.

## Conclusão

Os contraexemplos de Gettier mostram que a crença verdadeira justificada não basta para constituir conhecimento. Quais condições adicionais uma análise do conhecimento deve exigir continua em debate; não há uma solução universalmente aceita.
