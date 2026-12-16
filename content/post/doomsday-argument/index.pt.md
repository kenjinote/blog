---
title: "Argumento do Juízo Final: a ordem de nascimento pode revelar o futuro da humanidade?"
image: "eyecatch.jpg"
date: 2026-09-14T00:00:51+09:00
description: "Uma apresentação do Argumento do Juízo Final como debate probabilístico sobre ordem de nascimento e seleção de observadores, com suas premissas e limitações."
categories: ["probability-theory", "thought-experiment", "philosophy"]
tags: ["Inferência Bayesiana", "Argumento do Juízo Final", "Doomsday Argument", "Matemática"]
slug: "doomsday-argument"
---
---
## 1. Introdução: vivemos em uma era “especial”?

Quando a humanidade vai desaparecer? A pergunta aparece há muito tempo na religião, na filosofia e na ficção científica. O **Argumento do Juízo Final** (Doomsday Argument) usa o raciocínio probabilístico sobre nossa posição entre os observadores para discutir quantas pessoas poderão nascer no futuro.

O argumento é associado a trabalhos de Brandon Carter e John Leslie e foi desenvolvido como um debate sobre seleção de observadores e ordem de nascimento. Sua conclusão depende de como os observadores são amostrados, de qual classe de referência se escolhe e das probabilidades prévias atribuídas às hipóteses. O argumento delta-t de J. Richard Gott é relacionado, mas distinto: parte de uma hipótese sobre a posição temporal de uma observação.

Neste artigo, apresentamos uma analogia com urnas, um modelo bayesiano finito, o argumento delta-t e algumas objeções. Os números servem para ilustrar os pressupostos; não constituem uma previsão empírica da data de extinção humana.

## 2. Contexto: princípio copernicano e seleção de observadores

Uma ideia de contexto é o **princípio copernicano**: na cosmologia, não se pressupõe que nossa localização seja privilegiada em escalas suficientemente grandes. O raciocínio baseado na ordem de nascimento, porém, não decorre automaticamente desse princípio. Ele exige hipóteses adicionais sobre como os observadores são escolhidos e agrupados.

O modelo heliocêntrico colocou a Terra entre os planetas que orbitam o Sol. A cosmologia moderna também não supõe um lugar privilegiado no Universo em grandes escalas. Essas ideias incentivam cautela ao raciocinar sobre a posição do observador e os efeitos de seleção.

O Argumento do Juízo Final combina essas intuições com uma hipótese de seleção de observadores no tempo ou na ordem de nascimento. Em termos práticos, trata a própria pessoa como se tivesse sido escolhida aleatoriamente de uma classe de referência definida. Essa hipótese é controversa e não equivale ao princípio copernicano.

O Population Reference Bureau estimou que cerca de 117 bilhões de pessoas da nossa espécie haviam nascido até 2022, com base em hipóteses sobre a população e as taxas de natalidade no passado. Nos cálculos abaixo, arredondamos a ordem de nascimento para $n \approx 1.17\times10^{11}$ apenas para ilustrar. Esse valor não é a posição exata de nenhuma pessoa.

## 3. Uma analogia com urnas para explicar a ordem de nascimento

Imagine uma urna cujo conteúdo não pode ser visto. Sabemos que ela é uma destas duas:

* **Hipótese 1 (urna pequena):** contém 10 bolas numeradas de 1 a 10.
* **Hipótese 2 (urna grande):** contém 1.000 bolas numeradas de 1 a 1.000.

Uma bola é retirada ao acaso e o número observado é **7**. Se as probabilidades prévias das duas urnas forem iguais, a verossimilhança dessa observação é $1/10$ para a urna pequena e $1/1.000$ para a grande. Nesse modelo, a probabilidade posterior favorece a urna pequena. A conclusão também depende das probabilidades prévias e do procedimento de amostragem.

A analogia com a história humana fica assim:

* Número da bola = sua ordem de nascimento (aproximadamente 117 bilhões neste exemplo).
* Urna pequena = hipótese com um total comparativamente baixo de nascimentos humanos (por exemplo, 200 bilhões).
* Urna grande = hipótese com um total muito maior de nascimentos humanos (por exemplo, 20 trilhões).

Sob essas hipóteses e probabilidades prévias iguais, a ordem “117 bilhões” favorece o cenário com menos nascimentos totais.

```mermaid
graph TD
    subgraph "Analogia das urnas"
        A["Retirar uma bola"] -->|"O número é 7"| B{"Qual urna foi escolhida?"}
        B -->|"Probabilidades prévias iguais"| C["Hipótese 1: urna com 10 bolas"]
        B -->|"Probabilidades prévias iguais"| D["Hipótese 2: urna com 1.000 bolas"]
        C -.->|"P(E#124;H1) = 1/10"| E["Maior verossimilhança neste modelo"]
        D -.->|"P(E#124;H2) = 1/1.000"| E
    end
```

## 4. Formulação matemática com inferência bayesiana

Agora calculamos um modelo finito simples usando **inferência bayesiana** e deixamos explícitas suas hipóteses. Ele não mede diretamente a probabilidade real de extinção humana. O [teorema de Bayes](https://kenji.blog/pt/p/bayes-theorem/) descreve como atualizar a probabilidade de uma hipótese quando se observa uma nova evidência.

$$ P(H|E) = \frac{P(E|H) \cdot P(H)}{P(E)} $$

As variáveis significam:
* $H$: hipótese considerada
* $E$: evidência observada
* $P(H)$: probabilidade prévia, antes da evidência
* $P(E|H)$: verossimilhança da evidência sob a hipótese
* $P(H|E)$: probabilidade posterior, após considerar a evidência

Seja $N$ o número total de nascimentos humanos no cenário e $n$ a ordem de nascimento observada. Para simplificar, consideramos apenas duas hipóteses concorrentes e fixamos o total de nascimentos de cada uma:

* $H_{DOOM}$: total de $N_{DOOM}=2\times10^{11}$ (200 bilhões de nascimentos).
* $H_{BOOM}$: total de $N_{BOOM}=2\times10^{13}$ (20 trilhões de nascimentos).

A evidência ilustrativa é uma ordem de nascimento $n$ próxima de $1.17\times10^{11}$ (117 bilhões). Para esta demonstração, atribuímos probabilidades prévias iguais; elas não foram estabelecidas empiricamente.

$$ P(H_{DOOM})=P(H_{BOOM})=0.5 $$

Em seguida calculamos as verossimilhanças. Conforme uma versão da **Self-Sampling Assumption (SSA)**, supomos que um observador tenha a mesma chance de ser selecionado entre todos os indivíduos da classe de referência definida. Essa regra de amostragem é uma premissa do modelo, não uma consequência do princípio copernicano por si só.

$$ P(n|H_{DOOM})=\frac{1}{N_{DOOM}}=\frac{1}{2\times10^{11}} $$
$$ P(n|H_{BOOM})=\frac{1}{N_{BOOM}}=\frac{1}{2\times10^{13}} $$

Com o teorema da probabilidade total no denominador de Bayes, temos:

$$ P(H_{DOOM}|n)=\frac{P(n|H_{DOOM})P(H_{DOOM})}{P(n|H_{DOOM})P(H_{DOOM})+P(n|H_{BOOM})P(H_{BOOM})} $$

Substituindo os valores:

$$ P(H_{DOOM}|n)=\frac{\frac{1}{2\times10^{11}}\times0.5}{\frac{1}{2\times10^{11}}\times0.5+\frac{1}{2\times10^{13}}\times0.5} $$

Cancelando o fator $0.5$:

$$ P(H_{DOOM}|n)=\frac{\frac{1}{2\times10^{11}}}{\frac{1}{2\times10^{11}}+\frac{1}{2\times10^{13}}} $$

Multiplicando o numerador e o denominador por $2\times10^{11}$:

$$ P(H_{DOOM}|n)=\frac{1}{1+\frac{2\times10^{11}}{2\times10^{13}}}=\frac{1}{1+\frac{1}{100}}=\frac{1}{1.01}\approx0.9901 $$

Neste modelo finito, a probabilidade posterior de $H_{DOOM}$ é de aproximadamente 99% após condicionar pela ordem de nascimento indicada. O resultado depende das duas hipóteses escolhidas, das probabilidades prévias iguais, da classe de referência e da regra de amostragem uniforme. Não é evidência empírica de que a extinção humana tenha 99% de probabilidade nem de que ocorra em uma data específica.

```mermaid
pie
    title Probabilidades prévias (antes da observação; modelo ilustrativo)
    "H_DOOM (menor total de nascimentos)" : 50
    "H_BOOM (maior total de nascimentos)" : 50
```
```mermaid
pie
    title Probabilidades posteriores (condicionadas a n; sob estas hipóteses)
    "H_DOOM (menor total de nascimentos)" : 99
    "H_BOOM (maior total de nascimentos)" : 1
```

## 5. O argumento delta-t de J. Richard Gott

J. Richard Gott propôs um argumento delta-t distinto do raciocínio por ordem de nascimento. Ele supõe que o momento de uma observação ocupa uma posição aleatória na duração total de um objeto. Seu exemplo do Muro de Berlim considera uma visita em 1969 e quanto tempo o muro ainda duraria.

Seja $t_{past}$ o tempo transcorrido até a observação e $t_{future}$ o tempo restante. A duração total é $t_{total}=t_{past}+t_{future}$. Se o instante da visita for uniforme ao longo da duração completa, estar no intervalo central de 95% corresponde à seguinte faixa. Ela é condicional a esse modelo de instante aleatório, não uma probabilidade de 95% independente das hipóteses.

$$ 0.025 \leq \frac{t_{past}}{t_{past}+t_{future}} \leq 0.975 $$

Resolvendo para $t_{future}$:

$$ \frac{1}{39}t_{past} \leq t_{future} \leq 39t_{past} $$

Para o Muro de Berlim, com $t_{past}=8$ anos, o modelo dá um intervalo de aproximadamente 0,2 a 312 anos para o tempo restante. O muro caiu em 1989, 20 anos depois. Esse exemplo retrospectivo não demonstra a precisão ou a calibração geral do método.

A Smithsonian informa que Homo sapiens existe há pelo menos cerca de 300 mil anos. Usando $t_{past}\approx300{,}000$ anos, temos:

$$ \frac{300,000}{39} \leq t_{future} \leq 39\times300,000 $$
$$ 7,692\text{ anos (aprox.)} \leq t_{future} \leq 11,700,000\text{ anos} $$

Sob essas hipóteses, o resultado é um intervalo de 95% dependente do modelo para o tempo restante de Homo sapiens. Não deve ser lido como uma probabilidade definitiva de que os humanos realmente se extinguirão nesse intervalo, nem como uma previsão sobre todas as formas possíveis de vida inteligente futura.

```mermaid
graph LR
    subgraph "Intervalo de 95% sob a hipótese de tempo uniforme"
        A["Início da duração"] -. "Primeiros 2,5% excluídos" .-> B["Limite inferior de t_past"]
        B -->|"Faixa central de 95% dos instantes de observação"| C["Limite superior de t_past"]
        C -. "Últimos 2,5% excluídos" .-> D["Fim da duração"]
    end
```

## 6. Objeções ao Argumento do Juízo Final: SSA e SIA

O debate filosófico se concentra, entre outros pontos, em como tratar como evidência o fato de que existimos e qual regra de seleção de observadores adotar.

### Self-Sampling Assumption (SSA)

Em linhas gerais, a SSA trata a própria pessoa como se tivesse sido escolhida ao acaso entre os observadores de uma classe de referência especificada. Isso permite comparar verossimilhanças baseadas na ordem de nascimento, mas tanto a regra de amostragem quanto a escolha da classe são discutidas.

### Self-Indication Assumption (SIA)

A **SIA** é um princípio de localização própria segundo o qual a evidência de que existimos favorece, mantidas as demais condições, hipóteses que contêm mais observadores. Não se deve reduzi-la à afirmação simples de que alguém é sorteado de um conjunto de todos os observadores “possíveis”.

Neste modelo finito, ponderar as probabilidades prévias por $N$ e usar a mesma verossimilhança uniforme da ordem de nascimento faz o fator de tamanho populacional se cancelar; assim, a ordem de nascimento deixa de alterar as probabilidades relativas. Esse é o resultado deste modelo. Há controvérsias sobre adotar SSA ou SIA e sobre como tratar classes de referência infinitas.

$$ P_{SIA}(H_{BOOM})\propto N_{BOOM}\times P(H_{BOOM}) $$
$$ P_{SIA}(H_{DOOM})\propto N_{DOOM}\times P(H_{DOOM}) $$

## 7. O problema da classe de referência

Outra questão é definir a **classe de referência**: quem deve ser contado como observador relevante para a comparação?

* Devemos incluir parentes extintos próximos, como os neandertais?
* Devemos incluir futuros pós-humanos, caso surjam por meio de engenharia genética ou outras transformações?
* Seriam formas de vida extraterrestres ou inteligências artificiais conscientes observadores da mesma classe?

A ordem de nascimento e a interpretação do modelo podem mudar conforme a classe de referência. Decidir se pós-humanos ou inteligências artificiais futuras pertencem à mesma classe faz parte do debate; a escolha, por si só, não determina se o resultado será extinção total ou transição para outra forma.

```mermaid
graph TD
    subgraph "Consequências da classe de referência escolhida"
        A["Como definimos 'nós'?"] -->|"Somente Homo sapiens"| B["n ≈ 117 bilhões\n(apenas Homo sapiens)"]
        A -->|"Todos os seres conscientes"| C["N em escala cósmica\n(a conclusão pode mudar)"]
        A -->|"Humanos atuais + pós-humanos"| D["N muito maior\n(outra classe de referência)"]
    end
```

## 8. Pressupostos, alcance e fontes

- O valor de aproximadamente 99% só resulta do modelo finito com duas hipóteses, probabilidades prévias iguais e amostragem uniforme da ordem de nascimento. Outras probabilidades prévias, classes de referência ou regras de seleção podem alterar o resultado. Não é uma medição da probabilidade real de extinção.
- O argumento delta-t de Gott é relacionado, mas distinto. Ele supõe um instante de observação uniforme durante a duração do objeto; o intervalo de 95% é condicional a esse modelo. O Muro de Berlim é um exemplo retrospectivo dentro do intervalo, não uma prova de calibração.
- A estimativa do Population Reference Bureau de cerca de 117 bilhões de nascimentos até 2022 depende de hipóteses. A evidência de que Homo sapiens existe há pelo menos cerca de 300 mil anos vem de fósseis. Os valores arredondados de ordem e duração neste texto são ilustrativos, não posições individuais exatas ou previsões.

[FAQ de Nick Bostrom sobre o Argumento do Juízo Final](https://anthropic-principle.com/faq/) · [J. Richard Gott, “Implications of the Copernican principle for our future prospects” (Nature, 1993)](https://doi.org/10.1038/363315a0) · [Population Reference Bureau: How Many People Have Ever Lived?](https://www.prb.org/news/how-many-people-have-ever-lived-on-earth/) · [Smithsonian: Homo sapiens](https://humanorigins.si.edu/evidence/human-fossils/species/homo-sapiens)

## 9. Conclusão: como devemos encarar o Argumento do Juízo Final?

O Argumento do Juízo Final é um debate de probabilidade e filosofia sobre seleção de observadores e localização própria. Ele não estabelece uma previsão de extinção humana; seu valor está em examinar os pressupostos da inferência probabilística que inclui o próprio observador. A avaliação de riscos concretos à humanidade exige evidências e análises específicas.
