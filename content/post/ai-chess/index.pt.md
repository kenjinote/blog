---
title: "Jogos de tabuleiro e IA: o xadrez, do Deep Blue aos dias atuais"
description: "Uma visão das regras e da complexidade do xadrez e das arquiteturas de Deep Blue, AlphaZero e Stockfish, com contexto para os números e comparações publicados."
slug: "ai-chess"
date: "2026-09-24T19:44:38+09:00"
image: "eyecatch.jpg"
draft: false
categories: ["ai", "gaming"]
tags: ["Chess", "Deep Blue", "Artificial Intelligence"]
---

# Jogos de tabuleiro e IA: o xadrez, do Deep Blue aos dias atuais

Jogos de tabuleiro são usados há muito tempo na pesquisa em inteligência artificial (IA) para estudar busca e tomada de decisão. O xadrez é um jogo determinístico, de soma zero, com informação perfeita e dois jogadores, e tem sido um tema importante na história da IA. Este artigo apresenta as regras básicas e as fases estratégicas do jogo e compara, com base em fontes primárias, os projetos distintos de Deep Blue, AlphaZero e Stockfish.

## 1. Regras e estrutura do xadrez

O xadrez é disputado em um tabuleiro de 8 × 8 casas. Cada jogador começa com 16 peças, e as brancas jogam primeiro. O objetivo é dar xeque-mate no rei adversário: atacá-lo sem que exista um lance legal que elimine a ameaça.

### Tipos de peças e movimentos
Há seis tipos de peças, cada um com regras próprias de movimento:
- **Rei**: move-se uma casa em qualquer direção, mas não pode ir para uma casa atacada por uma peça adversária.
- **Dama**: move-se por qualquer número de casas na horizontal, vertical ou diagonal, desde que o caminho esteja livre.
- **Torre**: move-se por qualquer número de casas na horizontal ou vertical, por um caminho livre.
- **Bispo**: move-se por qualquer número de casas na diagonal, por um caminho livre.
- **Cavalo**: avança duas casas na horizontal ou vertical e depois uma em ângulo reto. Pode saltar sobre outras peças.
- **Peão**: avança uma casa, ou duas a partir da casa inicial quando permitido, e captura uma casa na diagonal para a frente. As regras especiais incluem a captura en passant e a promoção, na última fileira, a dama, torre, bispo ou cavalo.

### As três fases de uma partida

```mermaid
flowchart TD
    Opening["Abertura (fase 1)\nDesenvolver peças, disputar o centro e proteger o rei"] --> Middlegame["Meio-jogo (fase 2)\nTática, planos posicionais e rupturas de peões"]
    Middlegame --> Endgame["Final (fase 3)\nPromoção, reis ativos e cálculo preciso"]
```

1. **Abertura**: os jogadores desenvolvem as peças, disputam casas centrais como d4, e4, d5 e e5 e muitas vezes fazem o roque para proteger o rei. Séculos de prática produziram uma ampla teoria de aberturas.
2. **Meio-jogo**: as peças desenvolvidas entram em confronto. Planos posicionais sobre estrutura de peões, postos avançados e casas fracas se combinam com táticas como combinações e sacrifícios.
3. **Final**: muitas peças já foram trocadas. Os peões e a atividade dos reis ganham importância especial, e uma promoção pode decidir a partida.

### Complexidade da árvore do jogo: a estimativa de Shannon

Em um artigo de 1950, Claude Shannon usou uma estimativa do número médio de lances disponíveis para calcular em cerca de $10^{120}$ as variantes da árvore do jogo a partir da posição inicial. Trata-se de uma estimativa, não de uma contagem de partidas realmente jogadas. O artigo também apresenta uma estimativa simplificada de cerca de $10^{43}$ arranjos possíveis das peças. Uma posição completa inclui ainda informações como de quem é a vez, os direitos de roque e o direito de captura en passant.

Essas estimativas mostram por que uma busca exaustiva é impraticável. Elas não provam matematicamente que seja impossível resolver o xadrez.

## 2. Padrões estratégicos e julgamento humano

Como as pessoas lidam com tantas jogadas possíveis? Experiência e reconhecimento de padrões ajudam a identificar planos e lances candidatos relevantes sem examinar todas as continuações legais.

A estratégia do xadrez combina duas dimensões relacionadas:
- **Tática**: sequências curtas e forçadas que podem ganhar material ou levar ao xeque-mate. Temas comuns incluem cravada, garfo, ataque descoberto e desvio.
- **Jogo posicional**: planejamento de longo prazo envolvendo estrutura de peões, postos avançados, colunas abertas, par de bispos e segurança do rei.

Durante boa parte da história da IA no xadrez, pesquisadores tentaram combinar busca com avaliação de características posicionais.

## 3. Deep Blue: busca e hardware especializado

Os primeiros programas de xadrez usavam o **algoritmo minimax** e a **poda alfa-beta**, uma otimização que ignora ramificações incapazes de afetar o resultado, junto a uma **função de avaliação** que atribui pontuações às posições. Esses métodos fazem parte da família de [algoritmos de busca](/p/search-algorithms-linear-binary-hash-table-principles/).

### O projeto do Deep Blue

Em 1997, o Deep Blue, da IBM, venceu o então campeão mundial Garry Kasparov por 3,5 a 2,5 em um match de seis partidas. Foi o primeiro computador a derrotar um campeão mundial em atividade em um match disputado sob condições padrão de torneio.

O Deep Blue combinava um computador paralelo com chips de xadrez especializados e pesquisava, em média, cerca de 200 milhões de posições por segundo. Também usava uma função de avaliação projetada por pessoas, uma base de aberturas e bases de finais. Seu projeto combinava busca em larga escala com avaliação especializada e conhecimento de xadrez armazenado.

### O que o resultado mostrou — e o que não mostrou

O match demonstrou a capacidade de um sistema computacional em um domínio específico de jogo. O Deep Blue não aprendeu sua política de jogadas por meio de autojogo; combinava busca, avaliação projetada por pessoas e hardware especializado. Uma vitória no xadrez não deve ser confundida com a aquisição de inteligência geral.

## 4. A abordagem diferente do AlphaZero

Depois do Deep Blue, a pesquisa continuou combinando redes neurais e aprendizado por reforço com busca. O AlphaZero é um exemplo.

O artigo do AlphaZero de 2017 relatou 28 vitórias, 72 empates e nenhuma derrota do AlphaZero em uma avaliação de 100 partidas contra o Stockfish. Cada programa tinha um minuto por lance. O AlphaZero foi executado em uma máquina com quatro TPUs; o Stockfish usou 64 threads e uma tabela hash de 1 GB. A comparação vale para as condições específicas do experimento e não deve ser generalizada sem ressalvas para outro hardware ou controle de tempo.

### Como o AlphaZero funcionava

O AlphaZero recebeu as regras do jogo, mas não conhecimento enxadrístico específico fornecido por pessoas. Por meio do aprendizado por reforço em autojogo, aprendeu uma política de jogadas e uma estimativa de valor das posições.

1. **Aprendizado por autojogo**: aprendeu em muitas partidas contra si mesmo e atualizou as estimativas de política e valor com base nos resultados.
2. **Redes neurais e busca**: a rede estimava o valor de uma posição e uma política de lances promissores para orientar a busca. Nas condições relatadas no artigo, o AlphaZero pesquisava cerca de 80 mil posições por segundo, enquanto o Stockfish pesquisava cerca de 70 milhões. São taxas de busca experimentais; não significam que o sistema raciocine como uma pessoa.
3. **Busca em árvore de Monte Carlo (MCTS)**: combina estimativas de política e valor e prioriza ramificações promissoras. Os resultados dependem, entre outros fatores, da rede, do hardware e do tempo de busca.

As partidas do AlphaZero incluíram lances que valorizavam a atividade das peças e fatores posicionais, chamando a atenção de pesquisadores e enxadristas. Lances individuais devem ser entendidos como produtos de aprendizado e busca, e não como prova de intuição humana ou de uma regra estratégica universal.

## 5. Motores modernos e Stockfish

Os resultados do AlphaZero não tornaram obsoletos os motores baseados em busca. O Stockfish continua combinando busca alfa-beta e avaliação por rede neural.

O Stockfish 12 introduziu a avaliação NNUE em 2020 e a combinou com a busca alfa-beta. Em setembro de 2026, o Stockfish 19 anunciou a rede SFNNv16 e atualizações nos métodos de treinamento. O Stockfish continua entre os motores mais fortes, embora a classificação dependa das condições da competição e do hardware. Também não é correto generalizar que NNUE sempre supera abordagens de aprendizado profundo puro.

## 6. Conclusão: pessoas e motores de xadrez

A IA no xadrez evoluiu por abordagens diferentes: da busca com funções de avaliação projetadas por pessoas a sistemas que combinam aprendizado por autojogo, redes neurais e busca.

Os motores são usados para analisar partidas e estudar aberturas. Suas análises podem ajudar a pesquisa, mas não substituem automaticamente a habilidade ou a compreensão humanas. Os lances candidatos devem ser interpretados considerando o limite de tempo, as configurações e a avaliação do motor.

Busca, aprendizado por reforço e redes neurais desenvolvidos na IA para jogos têm aplicações em outras áreas. Porém, resultados no xadrez não se transferem diretamente para a descoberta de medicamentos ou a previsão do tempo; cada campo precisa de dados, objetivos e métodos de validação próprios.

## 7. Referências

- [Leis do Xadrez da FIDE](https://handbook.fide.com/chapter/E012023)
- [Claude Shannon, “Programming a Computer for Playing Chess” (1950)](https://people.math.harvard.edu/~knill/various/queengambit/shannon_chess.pdf)
- [IBM: Deep Blue](https://www.ibm.com/history/deep-blue)
- [Silver et al., “Mastering Chess and Shogi by Self-Play with a General Reinforcement Learning Algorithm”](https://arxiv.org/abs/1712.01815)
- [Stockfish 12: introdução do NNUE](https://stockfishchess.org/blog/2020/stockfish-12/)
- [Lançamento do Stockfish 19](https://stockfishchess.org/blog/2026/stockfish-19/)
