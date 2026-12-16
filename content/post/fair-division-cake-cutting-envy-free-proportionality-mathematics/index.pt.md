---
title: "Como dividir um bolo de forma 'justa'? A matemática da partilha livre de inveja e design de mecanismos"
date: 2026-10-14T01:00:00+09:00
draft: false
slug: "fair-division-cake-cutting-envy-free-proportionality-mathematics"
tags:
  - Matemática
  - Teoria dos Jogos
  - Teoria da Decisão
  - Algoritmos
  - Economia
categories:
  - Matemática
image: "eyecatch.jpg"
math: true
---

Seja ao repartir uma herança familiar complexa, dividir bens acumulados num divórcio litigioso ou fixar quartos e aluguel entre colegas de apartamento, a humanidade depara-se inevitavelmente com o dilema da <strong>justiça (equidade)</strong>.

A regra secular mais conhecida para duas pessoas é a clássica: *«Um corta, o outro escolhe (Cut and Choose)»*. Quem corta empenha-se em criar duas partes rigorosamente iguais para se proteger, e quem escolhe fica livre para selecionar o pedaço que mais lhe agrada.

Mas como proceder quando há <strong>três ou mais pessoas</strong> envolvidas?
E se o bolo não for homogêneo — tendo cobertura de chocolate de um lado, morangos no centro e creme de baunilha do outro — e os participantes tiverem preferências altamente assimétricas? Dividir em três volumes geometricamente idênticos provocará a revolta daquele que detesta morangos.

Existe algum algoritmo matemático rigoroso que garanta que todos fiquem plenamente satisfeitos e <strong>ninguém sinta inveja da fatia alheia</strong>?

Esse é o cerne da <strong>teoria da partilha justa (Fair Division)</strong>, amplamente conhecida como o <strong>problema da divisão do bolo (Cake-Cutting Problem)</strong>. Formulado na década de 1940 pelo matemático polonês Hugo Steinhaus, este campo transcendeu a curiosidade recreativa para se tornar uma sofisticada disciplina científica que articula teoria da medida, topologia algébrica (lema de Sperner e teoremas de ponto fixo), teoria dos jogos e ciência da computação. Em 2016, Haris Aziz e Simon Mackenzie alcançaram um marco histórico mundial ao provar o primeiro algoritmo finito e limitado sem inveja para qualquer número arbitrário $n$ de pessoas.

---

## 1. Fundamentos em teoria da medida

O bolo é formalmente modelado como um intervalo real contínuo $X = [0, 1]$ ou um subconjunto compacto mensurável de $\mathbb{R}^d$. Qualquer fatia corresponde a um elemento da $\sigma$-álgebra de Borel $\mathcal{B}(X)$.

Cada participante $i \in \{1, \dots, n\}$ possui uma medida de valor subjetiva $V_i: \mathcal{B}(X) \to [0, 1]$ não atômica, aditiva e não negativa:
1. <strong>Normalização</strong>: $V_i(X) = 1, V_i(\emptyset) = 0$.
2. <strong>Aditividade enumerável</strong>: para qualquer sequência enumerável de conjuntos mensuráveis dois a dois disjuntos, o valor da união é a soma dos valores de cada conjunto:
   $$
   V_i\left(\bigcup_{k=1}^{\infty} A_k\right) = \sum_{k=1}^{\infty} V_i(A_k)
   $$
3. <strong>Não atomicidade (divisibilidade)</strong>: para toda porção mensurável $A$ com $V_i(A)>0$ e todo $\alpha\in[0,1]$, existe $B\subseteq A$ tal que $V_i(B)=\alpha V_i(A)$.

Se $V_i$ é absolutamente contínua em relação à medida de Lebesgue em $X$, existe uma função de densidade de valor integrável e não negativa $v_i:X\to\mathbb{R}_{\ge0}$ tal que

$$
V_i(A)=\int_A v_i(x)\,dx,\qquad \int_X v_i(x)\,dx=1.
$$

O ponto fulcral deste modelo é o respeito à individualidade: cada pessoa avalia o bolo segundo a sua própria medida de valor.

---

## 2. Quatro critérios fundamentais de equidade

Para uma partição $(X_1, \dots, X_n)$ do bolo:

| Critério | Definição formal | Significado | Observação |
| :---: | :---: | :---: | :---: |
| <strong>Proporcionalidade (PROP)</strong> | $\forall i, \quad V_i(X_i) \ge \frac{1}{n}$ | Cada um recebe pelo menos $1/n$ do valor total sob a sua ótica | Os procedimentos clássicos remontam a trabalhos da década de 1940 ([Steinhaus, 1948](https://www.jstor.org/stable/1914289)). |
| <strong>Ausência de Inveja (EF)</strong> | $\forall i, j, \quad V_i(X_i) \ge V_i(X_j)$ | Ninguém prefere a fatia de outrem à sua própria | Construir uma alocação completa sem inveja é um desafio central e tecnicamente difícil da teoria moderna. |
| <strong>Equitabilidade (EQ)</strong> | $\forall i, j, \quad V_i(X_i) = V_j(X_j)$ | Utilidades subjetivas numericamente idênticas | Exige escalas de utilidade comparáveis entre pessoas. |
| <strong>Eficiência de Pareto (PE)</strong> | Impossível melhorar alguém sem prejudicar outro | Qualquer mudança viável que melhore a situação de alguém piora a de pelo menos outra pessoa | Critério padrão em economia e otimização. |

### Por que a ausência de inveja é uma condição mais forte
Para dois jogadores ($n=2$), proporcionalidade e ausência de inveja são equivalentes. No entanto, para três ou mais pessoas, a proporcionalidade não elimina conflitos!
Se Alice recebe uma fatia de valor $0,35$ ($> 0,333$), ela obteve uma parcela proporcional. Mas se Bob recebe uma fatia que Alice avalia em $0,50$, ela sentirá uma profunda e corrosiva <strong>inveja</strong>. A <strong>ausência de inveja (Envy-Freeness)</strong> é um critério exigente de comparação entre as parcelas.



### Hipóteses e relações entre os critérios

Supomos que as partes mensuráveis dividem o bolo inteiro e que as avaliações estão normalizadas para $V_i(X)=1$. Com duas pessoas ($n=2$), a proporcionalidade impede a inveja, pois o valor da parte alheia não pode exceder $1/2$. Em sentido inverso, a ausência de inveja implica proporcionalidade para qualquer $n$: se $V_i(X_i) \ge V_i(X_j)$ para todo $j$, então $nV_i(X_i) \ge \sum_j V_i(X_j)=1$ e, portanto, $V_i(X_i) \ge 1/n$. A recíproca geralmente não vale para três pessoas ou mais.

A equitabilidade compara utilidades subjetivas numéricas entre pessoas diferentes e pressupõe escalas interpessoais comparáveis. Eficiência de Pareto significa que não há realocação viável que melhore a situação de alguém sem piorar a de outra pessoa; não significa apenas que nenhum recurso fique sem uso.

---
## 3. Divisão entre duas pessoas: “cortar e escolher”

Aqui usamos o intervalo clássico unidimensional do bolo, $[0,1]$, um caso particular do modelo de medidas mais geral da seção 1.

A primeira pessoa divide o bolo em duas partes que considera de igual valor. A segunda escolhe a parte que prefere, e a primeira fica com a outra.

### 3.1 Por que a regra evita a inveja?

Quem corta considera as duas partes equivalentes e, portanto, não prefere uma à outra. Quem escolhe fica com a parte que avalia melhor. Assim, segundo as avaliações individuais, nenhuma das pessoas inveja a parte da outra. Quem escolhe recebe pelo menos metade segundo sua própria avaliação e, se as preferências forem diferentes, pode atribuir à sua parte mais da metade. Esses percentuais usam escalas subjetivas distintas e não podem ser somados como um excedente social comum.

---

## 4. O protocolo Selfridge-Conway para 3 pessoas

Desenvolvido por volta de 1960 por John Selfridge e John Horton Conway, este brilhante algoritmo resolve a partilha para três jogadores em no máximo cinco cortes:

1. <strong>Etapa 1 (Divisão do bolo principal e apara)</strong>:
   - $P_1$ divide o bolo em três fatias iguais perante $V_1$ ($A, B, C$).
   - Se, na avaliação de $P_2$, houver uma única fatia maior que as demais, ele apara uma sobra $T$ para que o restante ($A'$) tenha o mesmo valor que a segunda maior. Se houver empate no primeiro lugar, não corta nada e a segunda etapa é dispensada.
   - Escolha das fatias principais: $P_3$ escolhe primeiro, depois $P_2$ (que tem o dever de escolher a fatia aparada se $P_3$ não a escolher), e finalmente $P_1$.
   - $P_1$ recebe uma fatia intacta de valor $1/3$, ficando imune a qualquer sentimento de inveja!
2. <strong>Etapa 2 (Distribuição das sobras $T$)</strong>:
   - O jogador que ficou com a fatia aparada é denominado $T_{\text{in}}$, e o outro entre $\{P_2, P_3\}$ é denominado $T_{\text{out}}$.
   - $T_{\text{out}}$ divide as sobras $T$ em três partes iguais.
   - Ordem de escolha: $T_{\text{in}} \to P_1 \to T_{\text{out}}$.
   - <strong>O golpe de mestre do protocolo</strong>: mesmo que $T_{\text{in}}$ recebesse a totalidade das sobras $T$, o conjunto valeria no máximo $1/3$ aos olhos de $P_1$. Logo, $P_1$ jamais invejará $T_{\text{in}}$!

$$
V_1(A' \cup T) = V_1(A) = \frac{1}{3}
$$

### Verificação final: das garantias por etapa à alocação completa
Na primeira etapa, nem $T_{\text{in}}$ nem $T_{\text{out}}$ inveja a fatia principal de outra pessoa. Na segunda, $T_{\text{in}}$ escolhe primeiro o aparo que prefere, e $T_{\text{out}}$ recebe uma das três partes iguais segundo sua própria avaliação; assim, nenhum dos dois inveja as aparas alheias. Portanto, nenhum deles inveja o conjunto completo de outra pessoa. $P_1$ também não inveja $T_{\text{out}}$: para $P_1$, sua fatia principal vale pelo menos tanto quanto a de $T_{\text{out}}$, e ele escolhe uma apara antes dele. Quanto a $T_{\text{in}}$, a equação acima limita o valor de $A'$ somado à apara recebida a, no máximo, $1/3$ na avaliação de $P_1$, enquanto $P_1$ já possui uma fatia principal intacta que vale $1/3$. Logo, $P_1$ também não inveja $T_{\text{in}}$, o que completa a prova de ausência de inveja entre os conjuntos finais.



Para uma descrição passo a passo, consulte a [explicação da Florida International University](https://faculty.fiu.edu/~rosentha/MGF1107/SelfCon.htm).

---

## 5. Generalização para qualquer número de participantes: do avanço de 2016 aos limites de consultas de 2026

Para mais de três participantes, a complexidade das consultas torna-se uma questão central: é possível limitar de antemão, por uma função apenas de $n$, o número de consultas Robertson–Webb necessárias para uma divisão sem inveja?

### 5.1 O modelo de consultas de Robertson–Webb

No modelo de consultas de Robertson–Webb a seguir, usamos o bolo clássico unidimensional como o intervalo $[0,1]$, um caso particular do modelo de medida da seção 1.

No modelo de Robertson–Webb, o algoritmo pode fazer dois tipos de consulta aos participantes:

1. A consulta de avaliação $\text{Eval}_i(x,y)$ pergunta à pessoa $i$ o valor que atribui ao intervalo $[x,y]$.
2. A consulta de corte $\text{Cut}_i(x,\alpha)$ solicita um ponto $y$ para que a pessoa $i$ atribua valor $\alpha$ ao intervalo $[x,y]$.

O número de consultas mede a complexidade de um protocolo.

### 5.2 O protocolo de Brams e Taylor

Em 1995, Steven Brams e Alan Taylor apresentaram o primeiro protocolo que garante uma divisão sem inveja em um número finito de etapas para qualquer quantidade de participantes. Porém, esse número não tem um limite definido de antemão que dependa apenas de $n$: pode depender das avaliações concretas dos participantes.

### 5.3 O resultado de Aziz e Mackenzie (2016) e melhorias posteriores

Em 2016, Haris Aziz e Simon Mackenzie provaram que existe, para qualquer quantidade de participantes, um protocolo cujo limite prévio de consultas depende somente de $n$. O limite demonstrado é enorme:

$$
O\left(n^{n^{n^{n^{n^{n}}}}}\right)
$$

Esse limite não é prático para dividir um bolo de verdade. A contribuição teórica foi provar pela primeira vez que o número de consultas tem um limite finito definido apenas pelo número de participantes ([artigo original](https://arxiv.org/abs/1604.03655)).


A versão v13, publicada em 1º de dezembro de 2026, também oferece garantias parciais sem executar todo o protocolo: com no máximo $n^3(n^2)^n$ consultas, encontra uma alocação parcial proporcional e sem inveja na qual cada pessoa recebe pelo menos $1/n$ do valor total do bolo. Com o mesmo limite de consultas, encontra uma alocação parcial sem inveja formada por partes conexas, dando a cada pessoa pelo menos $1/(3n)$ do valor total.


### 5.4 Fronteira de 2026: um preprint relata $\Theta(n^3)$ consultas determinísticas

O limite em torre de 2016 foi depois reduzido para $n^{8n^2(1+o(1))}$ por Sokolov (2023), para $n^{O(1)}2^n$ por Ye e Bai (2026) e para $O(n^6\log n)$ por Aziz (novembro de 2026) ([Sokolov](https://arxiv.org/abs/2306.03854), [Ye–Bai](https://arxiv.org/abs/2609.05191v2), [Aziz](https://arxiv.org/abs/2611.30002v1)). Um preprint colaborativo publicado em dezembro de 2026 relata um limite superior $O(n^3)$ e um limite inferior correspondente $\Omega(n^3)$ para consultas determinísticas de Robertson–Webb numa alocação completa e exatamente sem inveja ([preprint](https://hexagonmath.org/pdf/2612.00180v2)).

Esse trabalho muito recente ainda é um preprint, não um artigo revisado por pares. Os colaboradores declaram que GPT-6.2 Astra desenvolveu a maior parte das provas e que a verificação formal integral do limite superior continua em andamento. Esses limites contam consultas, não limitam o tempo real de execução.


---

## 6. Topologia e harmonia de aluguéis: Lema de Sperner

Em 1999, Francis Su provou o teorema Rental Harmony usando o <strong>lema de Sperner</strong>. Uma alocação de quartos e aluguel sem inveja existe sob algumas hipóteses moderadas: cada pessoa tem um quarto aceitável em qualquer divisão do aluguel, cada inquilino prefere um quarto gratuito (com aluguel zero) a qualquer quarto pago e seus conjuntos de preferências são fechados. A garantia não vale para preferências sem restrições ([artigo de Su](https://math.hmc.edu/su/wp-content/uploads/sites/10/2019/06/Rental-harmony.pdf)).

Com $n$ quartos e um aluguel total $R$, as divisões possíveis formam o simplex

$$
\Delta=\{(p_1,\ldots,p_n): p_i\ge0,\ p_1+\cdots+p_n=R\}.
$$

O simplex é subdividido em partes cada vez menores. A partir dos quartos escolhidos nos vértices, constrói-se uma rotulagem que satisfaz as condições de fronteira de Sperner. O lema garante um simplex pequeno com todos os rótulos de quarto. Ao refinar a malha e tomar o limite, o fechamento dos conjuntos de preferências garante preços nos quais cada pessoa escolhe um quarto diferente.

Numa subdivisão baricêntrica suficientemente fina, atribui-se um morador como responsável por cada vértice, de modo que cada simplex pequeno contenha os rótulos de todos os moradores. Em cada vértice, pergunta-se ao responsável qual quarto escolheria com aqueles preços, e esse quarto rotula o vértice. A condição sobre quartos gratuitos restringe os rótulos na fronteira.

Essa não é a rotulagem comum de Sperner usada no exemplo do bolo. Su aplica um argumento dual de Sperner, também chamado lema de Scarf, para obter um simplex pequeno com todos os rótulos de quartos. Ao refinar a malha, a compacidade fornece uma subsequência convergente; o fechamento dos conjuntos de preferências garante que, no vetor de aluguéis limite, os moradores possam escolher quartos diferentes.

Francis Su e Elisha Peterson desenvolveram o Fair Division Calculator, um applet Java para dividir bens, encargos ou aluguel sem inveja. A página de projetos de Su informa que O applet original não funciona mais nos navegadores atuais; a página indica uma versão interativa posterior do The New York Times e um artigo relacionado ([página de projetos de Su](https://math.hmc.edu/su/projects/)).

---

## 7. Divisão de tarefas indesejáveis

Nem tudo o que se divide é desejado. Também é preciso repartir tarefas desagradáveis, como limpar uma casa desarrumada, arcar com o impacto de um aterro ou dividir as dívidas de um negócio em comum. O estudo da distribuição justa desses encargos chama-se divisão de tarefas (Chore Division). O problema pode ser modelado por um custo $C_i(A)\ge0$ ou por uma utilidade não positiva $V_i(A)=-C_i(A)\le0$.

Se o conjunto total de tarefas é dividido como $X=\bigsqcup_{i=1}^n X_i$, proporcionalidade significa $C_i(X_i)\le C_i(X)/n$, e ausência de inveja significa $C_i(X_i)\le C_i(X_j)$ para todos $i,j$.

### 7.1 “Cortar e escolher” para tarefas

As garantias a seguir pressupõem que o custo de cada pessoa é aditivo para grupos disjuntos de tarefas e que quem divide consegue formar dois grupos que, segundo sua própria avaliação, tenham exatamente metade do custo total.

A primeira pessoa divide a lista de tarefas em dois grupos que, segundo sua avaliação, têm o mesmo custo. A segunda escolhe o grupo menos oneroso, e a primeira fica com o outro. Quem divide assume exatamente metade do custo que estima; quem escolhe assume no máximo metade de seu custo total estimado. Como as preferências diferem, a pessoa que escolhe pode considerar sua carga bem inferior à metade do total.

---


[artigo do IJCAI sobre divisão justa de tarefas](https://ijcai.org/proceedings/2018/9)

## 8. Bens indivisíveis e o bem-estar de Nash

Quando os bens a serem repartidos não podem ser cortados fisicamente sem destruição de valor (veículos, casas, joias), a ausência estrita de inveja é muitas vezes impossível. Para aliviar esse problema, usam-se conceitos como <strong>EF1</strong> e <strong>EFX</strong>. EF1 exige que, para cada par de pessoas, seja possível remover no máximo um item do conjunto da outra pessoa e eliminar a inveja. EFX exige que a inveja desapareça após a remoção, uma de cada vez, de cada item que tenha valor positivo para quem avalia. A definição padrão de EFX não testa itens de valor zero para essa pessoa; incluí-los corresponde à variante mais forte EFX₀. Para valorações aditivas não negativas, a existência de uma alocação completa EFX continua em aberto no caso geral com quatro ou mais pessoas. A existência de uma alocação completa EFX foi provada para três pessoas com valorações aditivas ([Chaudhury et al.](https://arxiv.org/abs/2002.05119)).

Para valorações aditivas, há algoritmos de tempo pseudopolinomial que encontram alocações EF1 e Pareto-ótimas; quando os valores são limitados, também há algoritmos polinomiais ([Barman et al.](https://arxiv.org/abs/1707.04731)).

Um preprint de 2026 prova a existência de uma alocação completa EFX₀ (a variante forte, que também considera bens de valor zero) para quatro pessoas com valorações aditivas não negativas e até nove bens. É um caso especial com número limitado de bens; não resolve o problema geral para qualquer quantidade de bens ([artigo](https://arxiv.org/abs/2608.08590)).

Um preprint de novembro de 2026 prova que, para avaliações aditivas não negativas, existe uma alocação completa α-EFX para qualquer número finito de agentes e bens, com α≈0,647799, e apresenta um algoritmo de tempo fortemente polinomial. A definição α-EFX do artigo também verifica a remoção de bens que o agente comparador avalia em zero. Trata-se de uma garantia aproximada; ela não prova a existência de uma alocação EFX exata. O artigo informa que o teorema de existência foi verificado formalmente no Lean 4.24 e que o GPT-6.2 Astra foi usado no desenvolvimento da prova ([preprint](https://arxiv.org/abs/2611.41829)).

Se nenhuma alocação puder dar utilidade positiva a todas as pessoas, a definição padrão de MNW primeiro maximiza o número de pessoas com utilidade positiva e, em seguida, o produto das utilidades desse grupo. A fórmula de maximização do produto, sozinha, não expressa essa regra para o caso-limite.

$$
\arg\max_{(X_1,\ldots,X_n)} \prod_{i=1}^n V_i(X_i)
$$

Para valorações aditivas não negativas, Caragiannis et al. (2016) demonstraram que toda alocação que maximiza o <strong>Bem-Estar Social de Nash</strong> (o produto das utilidades individuais) satisfaz EF1 e é Pareto-ótima ([artigo original](https://eprints.gla.ac.uk/123283/)). Isso não significa que o cálculo exato seja fácil: maximizar o bem-estar de Nash com bens indivisíveis é, em geral, NP-difícil; também são estudados algoritmos de aproximação ([Cole e Gkatzelis](https://epubs.siam.org/doi/10.1137/15M1053682)).


## 9. Conclusão: o que garantem os teoremas de divisão justa

Os teoremas de divisão justa garantem alocações que satisfazem critérios definidos, como proporcionalidade ou ausência de inveja, sob modelos de valoração e hipóteses explícitos. Eles não são “algoritmos da paz” universais capazes de eliminar todos os desacordos.

Quando as preferências diferem, um protocolo explicita o modelo de valoração e o objetivo de equidade. O método disponível e suas garantias dependem de fatores como a divisibilidade dos bens, a aditividade das valorações e o número de participantes.
