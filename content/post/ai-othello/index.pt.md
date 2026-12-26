---
title: "Jogos de tabuleiro e IA: regras do Othello e a solução fraca de 2023"
description: "Uma introdução às regras e estratégias do Othello e à prova de 2023 de que o jogo perfeito desde a posição inicial termina empatado."
slug: "ai-othello"
date: "2026-09-24T19:44:38+09:00"
image: "eyecatch.jpg"
categories: ["ai", "gaming"]
tags: ["Othello", "Reversi", "Artificial Intelligence"]
---

# Jogos de tabuleiro e IA: regras do Othello e a solução fraca de 2023

O Othello, também conhecido como Reversi, é um jogo de tabuleiro para duas pessoas, disputado com discos pretos e brancos em um tabuleiro 8 × 8. Quando uma jogada encurrala discos do adversário, eles são virados. As regras são simples, mas escolher jogadas legais e calcular o final exige estratégia.

Este artigo apresenta as regras, estimativas do tamanho do jogo, a IA de Othello baseada em busca e alguns conceitos estratégicos. Por fim, explica a solução fraca relatada em um artigo de Hiroki Takizawa publicado em 2023: a partir da posição inicial, o valor teórico do jogo com ambos os lados jogando perfeitamente é empate.

## 1. Regras do Othello e complexidade da árvore do jogo

As pretas começam e, depois, os jogadores se alternam. Uma jogada deve colocar um disco de modo que um ou mais discos adversários fiquem em linha reta entre o novo disco e outro disco da própria cor, sem casas vazias entre eles. Os discos adversários encurralados são virados. Não é permitido jogar em uma casa onde nenhum disco seria virado. Se um jogador não tiver uma jogada legal, passa a vez. O jogo termina quando o tabuleiro fica cheio ou nenhum dos dois jogadores tem jogada legal. Vence quem tiver mais discos ao final.

```mermaid
flowchart LR
    Start["Vez das pretas"] --> Move["Colocar disco"]
    Move --> Flip["Virar discos encurralados"]
    Flip --> Check{Há jogada legal?}
    Check -- Sim --> Next["Vez do adversário"]
    Check -- Não --> Pass["Passar"]
    Pass --> Next
```

Estimativas do número de configurações do tabuleiro e de continuações do jogo ajudam a descrever sua escala. Elas não são necessariamente contagens exatas das posições alcançáveis ou das partidas realmente disputadas.

Em sua tese de doutorado de 1994, L. V. Allis estimou a complexidade do espaço de estados do Othello em cerca de $10^{28}$ e a complexidade da árvore do jogo em cerca de $10^{58}$.

$$
\text{Complexidade da árvore do jogo} \approx 10^{58}
$$

Enumerar todos os ramos possíveis nessa escala não é prático. Programas reais usam poda de busca e avaliação de posições. Essas estimativas, por si só, não medem o desempenho de um método de busca específico.

## 2. IA no Othello e sua evolução técnica

As pesquisas sobre programas que jogam Othello remontam à década de 1970. Os primeiros programas usavam principalmente o **algoritmo minimax** e a **poda alfa-beta**, que fazem parte da família de [algoritmos de busca](/p/search-algorithms-linear-binary-hash-table-principles/).

### Minimax e poda alfa-beta

O minimax examina vários lances à frente e supõe que cada lado escolhe o lance que maximiza seu próprio resultado. A poda alfa-beta ignora ramos que não podem alterar a decisão final, reduzindo a quantidade de busca necessária.

### Evolução das funções de avaliação

Uma **função de avaliação** atribui uma pontuação numérica à posição para estimar qual lado está melhor. Os primeiros programas usavam heurísticas como a contagem de discos e o valor de determinadas casas, entre elas os cantos.

Na década de 1990, métodos de aprendizado de máquina passaram a ajustar automaticamente os parâmetros de avaliação. Em 1997, o programa Logistello, desenvolvido por Michael Buro, derrotou o então campeão mundial Takeshi Murakami por 6 a 0 em um match de seis partidas. O resultado mostrou que os principais programas de Othello haviam superado os jogadores humanos em matches.

## 3. Padrões estratégicos no Othello

A estratégia no Othello não se resume à quantidade de discos. O valor dos cantos, as opções de jogadas legais e a distribuição das casas vazias variam conforme a posição e a fase do jogo.

### 1. Cantos e discos estáveis

Um disco colocado em um canto não pode mais ser virado. Esse disco é chamado de **disco estável**. Conquistar um canto costuma ser valioso, mas também é preciso avaliar a sequência necessária para obtê-lo e o restante da posição.

### 2. Mobilidade

**Mobilidade** é o número de jogadas legais disponíveis em uma posição. No meio-jogo, conservar as próprias opções e reduzir as do adversário é uma ideia comum. A quantidade de jogadas, sozinha, não determina quem está melhor; o cálculo do final e a estabilidade dos discos também importam.

### 3. Casas arriscadas: casas X e C

A casa na diagonal imediata de um canto é chamada de **casa X**; a casa na borda ao lado do canto é uma **casa C**. Jogar ali pode dar ao adversário a chance de conquistar o canto, por isso o lance deve ser avaliado com cuidado. O risco depende da posição ao redor; essas casas não são sempre proibidas.

### 4. Paridade

No final, **paridade** significa considerar se há um número par ou ímpar de casas vazias em regiões separadas, além de quem tem a vez. Fazer a última jogada em uma região pode ser vantajoso, mas a paridade, por si só, não garante a última jogada nem a vitória. Também é preciso calcular as jogadas legais, as conexões entre regiões e as viradas de discos.

## 4. O resultado de 2023: uma solução fraca do Othello

Durante muitos anos, pesquisadores perguntaram se o jogo perfeito desde a posição inicial daria a vitória às pretas, às brancas ou terminaria empatado.

Em 2023, o artigo de Hiroki Takizawa relatou uma **solução fraca** do Othello em um tabuleiro 8 × 8. O trabalho demonstrou que o valor teórico da posição inicial é empate com jogo perfeito. O artigo apresenta uma partida ótima e uma estratégia que garante ao menos o empate caso o adversário se desvie. O resultado é descrito como empate; o artigo não afirma que a contagem final de discos seja exatamente 32–32.

### Como a prova foi calculada

A prova não enumerou todos os $10^{58}$ registros de jogo possíveis. O autor aprimorou a configuração da busca alfa-beta, usou o programa Edax para resolver posições com 36 casas vazias e combinou esses resultados para provar o valor da posição inicial. O cálculo foi executado em um cluster de computadores. Segundo o artigo, a configuração de busca reduziu o número de posições necessárias em relação às estimativas anteriores.

### Categorias de jogos resolvidos

A resolução de jogos costuma ser descrita nestas categorias:
- **Solução ultrafraca**: conhece-se o valor teórico da posição inicial, mas nenhuma estratégia para alcançá-lo foi apresentada.
- **Solução fraca**: são apresentadas estratégias para que ambos os jogadores alcancem o valor teórico desde a posição inicial.
- **Solução forte**: conhecem-se o valor e as jogadas ótimas de todas as posições alcançáveis.

O artigo relata uma solução fraca, não uma solução forte de todas as posições alcançáveis. O autor não afirma que o programa sempre transforma um erro do adversário em vitória. O artigo situa esse resultado entre os grandes desafios de resolução de jogos posteriores à solução fraca das damas em 2007.

## 5. IA e o futuro dos jogos de tabuleiro

Saber que o jogo perfeito desde a posição inicial termina empatado não tira o apelo do Othello. Pessoas e programas ainda cometem erros, portanto partidas e competições reais continuam tendo sentido.

O resultado mostra como combinar algoritmos de busca e recursos computacionais para provar o valor de uma posição inicial e construir uma estratégia. Os [algoritmos de busca](/p/search-algorithms-linear-binary-hash-table-principles/) também são usados fora dos jogos, mas as técnicas de resolução do Othello não se transferem automaticamente para a descoberta de medicamentos, a logística ou a computação quântica. Cada problema requer seu próprio modelo e validação.

Mobilidade e paridade ajudam a analisar posições, mas não explicam sozinhas uma linha de jogo perfeita. A solução fraca exigiu busca e prova explícitas.

## 6. Referências

- [Hiroki Takizawa, “Othello is Solved” (2023)](https://arxiv.org/abs/2310.19387)
- [L. V. Allis, “Searching for Solutions in Games and Artificial Intelligence” (1994)](https://doi.org/10.26481/dis.19940923la)
- [Michael Buro, “The Othello Match of the Year: Takeshi Murakami vs. Logistello” (1997)](https://doi.org/10.3233/ICG-1997-20311)
