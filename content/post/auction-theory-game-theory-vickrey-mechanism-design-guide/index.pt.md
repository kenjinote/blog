---
title: "Teoria dos Leilões e Teoria dos Jogos: Análise Matemática de Vickrey ao Desenho de Mecanismos Modernos"
slug: "auction-theory-game-theory-vickrey-mechanism-design-guide"
description: "Um tratado aprofundado sobre a teoria dos leilões e teoria dos jogos, cobrindo o Teorema da Equivalência de Receita, leilões de Vickrey, a maldição do vencedor, o leilão de espectro da FCC e os algoritmos de anúncios digitais GSP."
date: 2026-03-31T09:00:00+09:00
image: "eyecatch.jpg"
categories:
  - "Economia"
  - "Matemática"
tags:
  - "Teoria dos Leilões"
  - "Teoria dos Jogos"
  - "Equilíbrio de Nash"
  - "William Vickrey"
  - "Desenho de Mecanismos"
  - "Espectro FCC"
  - "Anúncios Digitais"
math: true
draft: false
---
Quando uma pessoa pesquisa no Google, os anúncios patrocinados são distribuídos por leilões em tempo real executados em milissegundos. A publicidade digital e muitos mercados modernos dependem de algoritmos da teoria dos jogos e da teoria dos leilões.

As frequências necessárias às redes móveis 4G e 5G também são recursos públicos escassos. Governos usam regras de leilão para atribuir licenças às operadoras que melhor as podem utilizar. Paul Milgrom e Robert Wilson receberam o Prémio Nobel da Economia de 2020 pelas suas contribuições à teoria dos leilões e ao desenho desses mercados.

A teoria dos leilões estuda como atribuir bens e definir pagamentos quando a informação é desigual e os participantes agem estrategicamente. O desenho de mecanismos procura criar regras que conciliem os incentivos individuais com uma utilização eficiente dos recursos.

```mermaid
timeline
    title Desenvolvimento da teoria dos leilões e do desenho de mecanismos
    1961 : William Vickrey publica um trabalho pioneiro sobre o leilão de segundo preço
    Década de 1970 : Robert Wilson formaliza valores comuns e a maldição do vencedor
    1981 : Roger Myerson publica o trabalho sobre desenho ótimo de leilões
    1994 : A FCC inicia leilões de frequências concebidos por Milgrom e Wilson
    1996 : William Vickrey recebe o Prémio Nobel da Economia
    2002 : Google adota GSP nos anúncios de pesquisa do AdWords
    2020 : Paul Milgrom e Robert Wilson recebem o Prémio Nobel da Economia
```

---

## 1. Os quatro formatos básicos e a estrutura da informação

Um leilão é um mecanismo de mercado que determina a atribuição e o preço de um bem cujo preço não está previamente fixado, com base nas ofertas estratégicas dos compradores.

### 1.1 Regras dos quatro formatos básicos
```mermaid
flowchart TD
    Auction[Quatro formatos clássicos] --> Open[Leilões abertos]
    Open --> English[Inglês: o preço sobe]
    Open --> Dutch[Holandês: o preço desce]
    Auction --> Sealed[Ofertas fechadas]
    Sealed --> First[Primeiro preço: vencedor paga a própria oferta]
    Sealed --> Second[Segundo preço / Vickrey: paga a segunda oferta]
```

1. **Leilão inglês (ascendente)**: o leiloeiro aumenta o preço e os participantes desistem quando ele ultrapassa a sua avaliação. Vence quem fica até ao fim e paga o preço a que o penúltimo participante saiu.
2. **Leilão holandês (descendente)**: o preço começa alto e desce continuamente; vence quem o aceita primeiro.
3. **Primeiro preço em envelope fechado (FPSB)**: cada participante apresenta uma oferta secreta. A oferta mais alta vence e o vencedor paga o valor que propôs.
4. **Segundo preço em envelope fechado (SPSB ou leilão de Vickrey)**: vence a oferta mais alta, mas o vencedor paga a segunda oferta mais alta.

### 1.2 Equivalência estratégica
- **Leilão holandês ≡ primeiro preço em envelope fechado**: em ambos, o participante escolhe antecipadamente quando parar ou qual a oferta a apresentar.
- **Leilão inglês ≈ segundo preço em envelope fechado** no modelo de valores privados: a licitação pode continuar até à avaliação própria e o preço final aproxima-se da oferta do segundo participante.

### 1.3 Estrutura da informação: valores privados e comuns
- **Valores privados independentes (IPV)**: a avaliação $v_i$ representa o valor pessoal do bem para o participante $i$ e não muda ao conhecer as avaliações dos outros.
- **Valor comum**: o bem tem um valor objetivo desconhecido $V$, como as reservas de um campo petrolífero ou uma licença de frequência, mas cada participante observa apenas um sinal imperfeito $s_i$. A informação dos concorrentes pode alterar a avaliação de cada um.

---

## 2. Vickrey: dizer a verdade como estratégia dominante

Em 1961, William Vickrey mostrou que, num leilão de segundo preço, apresentar a avaliação verdadeira $b_i=v_i$ é uma **estratégia fracamente dominante**.

```mermaid
flowchart TD
    Truth[Declarar a avaliação verdadeira b_i = v_i] --> Over[Ofertar acima: pode vencer pagando mais do que o bem vale]
    Truth --> Under[Ofertar abaixo: pode perder uma oportunidade rentável]
    Over --> Best[A oferta verdadeira é fracamente dominante]
    Under --> Best
```

### 2.1 Demonstração matemática da compatibilidade de incentivos
Seja $B_{-i}$ a oferta mais alta dos restantes participantes. A utilidade do participante $i$ é:
$$
\pi_i = \begin{cases} v_i-B_{-i} & b_i>B_{-i} \\ 0 & b_i<B_{-i} \end{cases}
$$

#### Caso 1: ofertar acima da avaliação verdadeira
Se $b_i>v_i$, o resultado só muda quando $v_i<B_{-i}<b_i$. O participante vence, mas paga mais do que o valor que atribui ao bem, obtendo $v_i-B_{-i}<0$.

#### Caso 2: ofertar abaixo da avaliação verdadeira
Se $b_i<v_i$ e $B_{-i}<b_i$, vence e paga o mesmo que pagaria com uma oferta verdadeira. Se $b_i<B_{-i}<v_i$, perde um excedente que teria sido positivo.

#### Conclusão
Nenhuma oferta falsa garante um resultado melhor para qualquer oferta dos concorrentes; mentir pode causar uma perda ou fazer perder um excedente. A regra separa a decisão de quem vence, baseada na própria oferta, do valor pago, baseado nas ofertas dos outros.

### 2.2 A revolução no desenho de mecanismos
Num leilão de primeiro preço, ofertar o valor verdadeiro deixa excedente zero em caso de vitória: $v_i-v_i=0$. Por isso, os participantes reduzem as ofertas para preservar margem e tentam adivinhar as ofertas rivais. A regra de Vickrey separa o pagamento da oferta própria e reduz esse esforço estratégico.

### 2.3 Extensão a vários bens: mecanismo VCG
Edward Clarke (1971) e Theodore Groves (1973) generalizaram a ideia de Vickrey para a atribuição de vários bens e para a provisão de bens públicos. O **mecanismo Vickrey–Clarke–Groves (VCG)** escolhe a atribuição que maximiza o excedente total declarado.

```mermaid
flowchart TD
    Allocation[Escolher a atribuição x* que maximiza o excedente total] --> Payment[Calcular o pagamento de i pela regra de Clarke]
    Payment --> Externality[Máximo excedente dos outros sem i menos excedente real com i]
    Externality --> Incentive[i paga a externalidade que impõe aos outros]
```

Seja $N$ o conjunto de participantes, $X$ o conjunto de atribuições possíveis e $v_i(x)$ o valor da atribuição $x$ para o participante $i$. O VCG escolhe:
$$
x^* = \arg\max_{x \in X} \sum_{j \in N} v_j(x)
$$
O pagamento de $i$ é:
$$
P_i = \max_{x \in X} \sum_{j \ne i} v_j(x) - \sum_{j \ne i} v_j(x^*)
$$
O primeiro termo é o excedente máximo que os outros obteriam sem $i$; o segundo é o excedente que obtêm com $i$. Assim, o participante paga a redução do excedente alheio causada pela sua presença.
$$
\pi_i = v_i(x^*) - P_i = \left(v_i(x^*) + \sum_{j \ne i} v_j(x^*)\right) - \max_{x \in X} \sum_{j \ne i} v_j(x)
$$
A expressão entre parênteses é o excedente social total. Maximizar a utilidade individual coincide, assim, com maximizar o excedente total, eliminando o incentivo para declarar um valor falso.

#### Fórmula da regra de Clarke–pivot
As expressões anteriores definem a atribuição eficiente e o pagamento da externalidade imposta a terceiros.

#### Por que o VCG não é usado em todos os casos?
1. **Vulnerabilidade à colusão**: dois participantes podem coordenar ofertas falsas para dividir os bens sem pagar.
2. **Risco de baixa receita do vendedor**: em algumas situações, a receita pode ser nula ou até negativa.
3. **Complexidade computacional**: encontrar a atribuição ótima entre milhares de bens e combinações pode ser intratável (NP-difícil).

---

## 3. Teorema da equivalência de receitas

### 3.1 Enunciado matemático
Roger Myerson formalizou o teorema da equivalência de receitas. Com $n$ participantes neutros ao risco e avaliações independentes e identicamente distribuídas em $[\underline{v},\bar{v}]$, se o bem for atribuído a quem mais o valoriza e o tipo de avaliação mínima tiver utilidade esperada nula, os formatos padrão geram a mesma receita esperada para o vendedor e a mesma utilidade esperada para cada participante.

```mermaid
flowchart LR
    English[Leilão inglês] --- RET[Receita esperada equivalente]
    Dutch[Leilão holandês] --- RET
    First[Primeiro preço] --- RET
    Second[Segundo preço / Vickrey] --- RET
```

### 3.2 Intuição: reduzir a oferta
No primeiro preço, o vencedor paga a própria oferta e, por isso, reduz o valor que apresenta. No segundo preço, paga a oferta do concorrente seguinte. Sob as hipóteses do teorema, estas diferenças compensam-se em expectativa.

### 3.3 Derivação do equilíbrio simétrico no primeiro preço
#### Modelo de equilíbrio
Suponha que há $n$ participantes e que as avaliações são independentes e uniformes em $[0,1]$. Todos usam a mesma estratégia estritamente crescente e diferenciável $b(v)$. Um participante com valor $v$ que oferta como se o seu valor fosse $r$ vence quando os outros $n-1$ valores são inferiores a $r$, com probabilidade $r^{n-1}$. A utilidade esperada é:
$$
E[\pi(r;v)] = (v-b(r))r^{n-1}
$$
No equilíbrio, $r=v$ maximiza a utilidade esperada:
$$
\left.\frac{\partial E[\pi(r;v)]}{\partial r}\right|_{r=v}=0
$$
Derivando e simplificando:
$$
(n-1)v\,v^{n-2}-b'(v)v^{n-1}-(n-1)b(v)v^{n-2}=0
$$
$$
vb'(v)+(n-1)b(v)=(n-1)v
$$
Multiplicando pelo fator integrante $v^{n-2}$ e integrando com $b(0)=0$:
$$
\frac{d}{dv}[v^{n-1}b(v)]=(n-1)v^{n-1}
$$
$$
v^{n-1}b(v)=\int_0^v(n-1)t^{n-1}dt=\frac{n-1}{n}v^n
$$
Logo, a estratégia simétrica de equilíbrio é:
$$
b(v)=\frac{n-1}{n}v
$$
#### Interpretação económica
Com dois participantes, cada um oferece metade da sua avaliação; à medida que $n$ cresce, a oferta aproxima-se do valor verdadeiro.

---

## 4. Valor comum e maldição do vencedor

### 4.1 Vence quem mais sobrestimou o bem
Em leilões de valor comum, como os de campos petrolíferos e frequências, cada participante observa um sinal ruidoso $X_i=V+\epsilon_i$, com erro médio zero. Se todos oferecerem ingenuamente com base nesse sinal, é provável que vença quem tiver o maior erro positivo:
$$
\max_j X_j=V+\max_j\epsilon_j>V
$$

```mermaid
flowchart TD
    Estimates[Empresas recebem estimativas ruidosas do campo] --> Highest[Vence a estimativa mais alta]
    Highest --> Error[É provável que inclua o maior erro positivo]
    Error --> Curse[O vencedor pode pagar acima do valor real]
```

### 4.2 Defesa estratégica: ajustar o sinal ao vencer
Vencer significa que os sinais dos concorrentes foram inferiores. O participante racional deve considerar o que esse facto revela:
$$
E[V\mid s_i=\max_j s_j] \ll E[V\mid s_i]
$$
Por isso, reduz a oferta para compensar a seleção adversa. A observação das desistências num leilão inglês pode revelar informação e diminuir a incerteza.

### 4.3 O leilão de frequências da Nova Zelândia em 1990
O governo da Nova Zelândia vendeu licenças de frequência num leilão de segundo preço sem definir um **preço de reserva** suficiente:
- Um estudante universitário ganhou uma licença local de televisão por apenas 1 dólar neozelandês, pois não houve ofertas concorrentes.
- Noutra licença importante, a oferta vencedora foi de 100 mil dólares neozelandeses, mas a segunda oferta foi de apenas 6 dólares. O vencedor pagou 6.

A receita ficou muito abaixo das previsões e a venda foi criticada como uma liquidação de um bem público. O episódio mostra a importância do preço de reserva e da concorrência efetiva.

---

## 5. Leilões de frequências da FCC e SMRA

### 5.1 Desenho do leilão ascendente simultâneo por múltiplas rondas
Em 1994, a FCC adotou o **leilão ascendente simultâneo por múltiplas rondas (SMRA)**, concebido por Paul Milgrom e Robert Wilson. Licenças de regiões vizinhas são complementares: uma operadora pode valorizar muito mais um conjunto de regiões contíguas do que uma licença isolada.

```mermaid
flowchart TD
    Parallel[Oferecer simultaneamente licenças complementares] --> Round[Rondas de licitação e regras de atividade]
    Round --> Info[Publicar as ofertas entre rondas]
    Info --> Package[Participantes combinam licenças regionais]
    Package --> Stop{Há novas ofertas?}
    Stop -- Sim --> Round
    Stop -- Não --> End[Fechar todas as licenças em simultâneo]
```

A simultaneidade reduz a incerteza sobre licenças que seriam vendidas mais tarde numa sequência. As rondas e a divulgação das ofertas ajudam a descobrir preços e a mitigar a maldição do vencedor.

---

## 6. GSP e a economia da publicidade digital

### 6.1 Funcionamento do GSP
Em cada pesquisa, um leilão de várias posições decide que anúncios aparecem e em que ordem. O Google popularizou o **leilão generalizado de segundo preço (GSP)**, que combina a oferta com a qualidade do anúncio:
$$
\text{Ad Rank}_i=b_i\times q_i
$$

```mermaid
flowchart TD
    Query[Pesquisa do utilizador] --> Eligible[Selecionar anunciantes e ofertas elegíveis]
    Eligible --> Rank[Calcular classificação com oferta e qualidade]
    Rank --> Slots[Atribuir posições pela classificação]
    Slots --> Price[Calcular custo por clique face ao anúncio seguinte]
```

### 6.2 Por que razão o GSP se difundiu
Os anunciantes indicam o máximo que aceitam pagar por clique. As posições, com diferentes volumes esperados de cliques, são atribuídas pela classificação; o preço depende do concorrente seguinte:
$$
p_i=\frac{\text{Ad Rank}_{i+1}}{q_i}+\$0.01=\frac{b_{i+1}q_{i+1}}{q_i}+\$0.01
$$
Ao contrário do VCG, o GSP não garante que revelar o valor verdadeiro seja uma estratégia dominante. Ainda assim, existem equilíbrios de Nash localmente livres de inveja, nos quais os anunciantes não desejam trocar de posição com os adjacentes.

### 6.3 Header bidding e o regresso ao primeiro preço
No final da década de 2010, o mercado de publicidade digital começou a migrar do GSP para leilões de primeiro preço. No antigo sistema em cascata, o servidor consultava compradores sequencialmente e podia não vender o espaço ao anunciante que mais o valorizava.

O **header bidding** permite ao navegador pedir ofertas simultâneas a várias redes de publicidade, aumentando a transparência e a concorrência. Em 2019, o Google também passou os principais espaços publicitários para leilões de primeiro preço.

```mermaid
flowchart TD
    Waterfall[Sistema antigo: consultas sequenciais] --> Problem[O comprador de maior avaliação pode ficar de fora]
    Problem --> Header[Header bidding: ofertas simultâneas no navegador]
    Header --> Competition[Concorrência mais transparente]
    Competition --> First[Transição para o primeiro preço]
```

---

## 7. Lições atuais e fronteiras do desenho de mecanismos
A eficiência dos mercados concorrenciais não é um acaso: pode resultar de regras concebidas matematicamente.

| Conceito teórico | Aplicação prática | Princípio estratégico |
| :--- | :--- | :--- |
| **Preço de Vickrey (segundo preço)** | Licitação automática do eBay e publicidade digital | Separar pagamento e oferta reduz a manipulação estratégica. |
| **Equivalência de receitas** | Contratos públicos e defesa | Importam a informação e as barreiras à entrada, não apenas o formato. |
| **Mitigação da maldição do vencedor** | Aquisições e concessões de recursos | Descontar estimativas excessivamente otimistas em ambientes de valor comum. |
| **SMRA** | Eletricidade por grosso e frequências 5G | Avaliar e atribuir em conjunto bens complementares. |
| **GSP ponderado pela qualidade** | Publicidade programática | Combinar oferta e qualidade pode alinhar a plataforma e a experiência do utilizador. |

### Conclusão
Dos boletins de papel dos primeiros mercados aos leilões algorítmicos que operam em milissegundos, a teoria dos leilões une formalização matemática e desenho de instituições reais. Regras rigorosas podem orientar o interesse individual para uma atribuição mais eficiente dos recursos.
