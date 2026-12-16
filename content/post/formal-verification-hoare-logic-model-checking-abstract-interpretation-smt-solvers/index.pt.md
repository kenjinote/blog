---
title: "Como provar que um programa satisfaz propriedades especificadas sem executá-lo? Verificação formal e model checking"
description: "Da máxima de Dijkstra e do teorema de Rice à lógica de Floyd-Hoare, solucionadores SMT Z3, Model Checking temporal (TLA+), o desastre do foguete Ariane 5, interpretação abstrata (conexões de Galois) e assistentes de prova (Coq, Lean 4, CompCert, seL4)."
slug: "formal-verification-hoare-logic-model-checking-abstract-interpretation-smt-solvers"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Ciência da Computação"
tags:
  - "Formal Verification"
  - "Software Engineering"
  - "Programming Languages"
  - "Logic"
  - "Computer Science"
math: true
draft: false
---

## 1. Limites dos testes e indecidibilidade: por que passar em 1.000.000 de testes não basta para provar a correção

### 1.1 A máxima imortal de Dijkstra e a explosão combinatória

Em *Notes on Structured Programming*, publicado em 1970, o vencedor do Prêmio Turing <strong>Edsger W. Dijkstra</strong> escreveu sua conhecida observação sobre testes. [Fonte original (EWD 268)](https://www.cs.utexas.edu/~EWD/transcriptions/EWD02xx/EWD268.html)

> <strong>"Program testing can be used to show the presence of bugs, but never to show their absence!"</strong>
> (O teste de programas pode ser usado para mostrar a presença de bugs, mas nunca para mostrar a sua ausência!)

Considere uma simples função pura `f(x, y)` que recebe dois inteiros com sinal de 64 bits (`int64_t`). O número total de pares de entrada possíveis é:

Testes finitos podem demonstrar uma propriedade para um domínio de entrada finito se todos os casos forem verificados. Passar em uma amostra não exaustiva, porém, em geral não prova a correção para todas as entradas.
$$N_{\text{inputs}} = 2^{64} \times 2^{64} = 2^{128} \approx 3,4028 \times 10^{38}$$

Mesmo que um supercomputador executasse <strong>um bilhão ($10^9$) de testes por segundo</strong>, testar todas as entradas levaria cerca de <strong>$1,08 \times 10^{22}$ anos</strong> — 780 bilhões de vezes a idade do universo! Quando adicionamos alocação dinâmica de memória, pacotes de rede e entrelaçamentos (interleavings) não determinísticos de threads, o espaço de execuções pode ser ilimitado ou infinito, dependendo do modelo e das hipóteses.

Em 2006, <strong>Joshua Bloch</strong> (Google) revelou um bug que permaneceu oculto por <strong>9 anos</strong> na biblioteca padrão do Java (`java.util.Arrays.binarySearch`): o famoso <strong>bug de estouro de inteiro (integer overflow) na busca binária</strong>:

```java
public static int binarySearch(int[] a, int key) {
    int low = 0;
    int high = a.length - 1;
    while (low <= high) {
        int mid = (low + high) / 2; // ★ BUG FATAL: overflow negativo quando low + high >= 2^31!
        int midVal = a[mid];
        if (midVal < key) low = mid + 1;
        else if (midVal > key) high = mid - 1;
        else return mid;
    }
    return -(low + 1);
}
```

Quando a soma `low + high` ultrapassa o limite máximo de um inteiro de 32 bits ($2^{31} - 1 = 2.147.483.647$), ocorre um overflow em complemento de dois para um número negativo, disparando `ArrayIndexOutOfBoundsException`. [[relato original de Bloch (2006)]](https://research.google/blog/extra-extra-read-all-about-it-nearly-all-binary-searches-and-mergesorts-are-broken/)

### 1.2 O Problema da Parada de Turing (1936) e o Teorema de Rice (1953)

Por que um analisador geral não pode decidir, para cada programa $P$ e entrada, se o programa termina? O Problema da Parada exclui um decisor correto que sempre termine para todos os programas e entradas. O Teorema de Rice amplia o limite para propriedades extensionais não triviais das funções parciais calculadas pelos programas:

$$\text{Teorema (Rice, 1953): Toda propriedade extensional não trivial } \mathcal{S} \text{ de funções parcialmente computáveis é indecidível.}$$

([Stanford Encyclopedia of Philosophy: Recursive Functions, §3.2](https://plato.stanford.edu/archives/sum2025/entries/recursive-functions/index.html#Undecidability))

O Teorema de Rice aplica-se a propriedades extensionais não triviais da função parcial calculada por um programa; não decide diretamente eventos como divisão por zero. Demonstrar a indecidibilidade de um evento específico exige formalização e redução próprias. Um analisador geral não pode decidir todas as questões de parada e essas propriedades para qualquer programa Turing-completo. As ferramentas práticas limitam o escopo ou deixam alguns casos sem resolução.

### 1.3 O que a verificação formal pode provar apesar da indecidibilidade

A verificação formal não elimina a indecidibilidade; ela prova propriedades especificadas dentro de um modelo e de hipóteses declaradas. Se uma análise sound mostra que uma superaproximação não intersecta os estados de erro modelados, a conclusão vale apenas para essa propriedade e esse modelo; não prova que o programa esteja livre de todos os bugs. Alguns métodos precisam de invariantes fornecidos por pessoas, e as ferramentas podem retornar alertas, `unknown` ou timeout em vez de uma prova:

$$\mathcal{R}_{\text{approx}} \cap \mathcal{B} = \emptyset \implies \mathcal{R}_{\text{exact}} \cap \mathcal{B} = \emptyset$$

```mermaid
flowchart TD
    A["Questões gerais de alcançabilidade e segurança para programas arbitrários (algumas indecidíveis por redução do problema da parada)"] --> B["Os 4 Pilares da Verificação Formal"]
    B --> C["Pilar 1: Verificação Dedutiva (Lógica de Hoare e SMT)"]
    B --> D["Pilar 2: Model Checking (Lógica Temporal e TLA+)"]
    B --> E["Pilar 3: Interpretação Abstrata (Conexões de Galois e Astrée)"]
    B --> F["Pilar 4: Provadores Interativos (Coq / Lean 4 / Isabelle)"]
    C --> C1["Fornecer invariante de laço I; Z3 tenta provar VCs automaticamente nas teorias compatíveis"]
    D --> D1["Modelo de Kripke finito M; exploração simbólica do espaço de estados via BDDs/SAT/IC3"]
    E --> E1["Superaproximação automática R_exact ⊆ γ(a#) provando γ(a#) ∩ Bad = ∅"]
    F --> F1["Isomorfismo de Curry-Howard: conforme o sistema, núcleos ou regras de inferência confiáveis verificam as provas formais"]
```

---

## 2. Pilar 1: Verificação Dedutiva — Lógica de Floyd-Hoare, Pré-condição Mais Fraca e Solucionadores SMT

### 2.1 A Tripla de Hoare, Invariantes de Laço e Funções de Ranking

Em 1969, <strong>C. A. R. Hoare</strong> estabeleceu a <strong>lógica de Floyd-Hoare</strong> baseada na <strong>Tripla de Hoare</strong>:

$$\{P\}\; C \;\{Q\}$$

- <strong>Correção Parcial</strong>: Se a pré-condição $P$ vale antes de $C$ e <strong>se $C$ termina</strong>, então a pós-condição $Q$ vale ao final.
- <strong>Correção Total</strong>: Sob $P$, <strong>$C$ obrigatoriamente termina</strong> em passos finitos e satisfaz $Q$.

As regras fundamentais incluem o axioma da atribuição $\{\,Q[E/x]\,\}\; x := E \;\{\,Q\,\}$ (com substituição que evita que variáveis livres de $E$ sejam capturadas por variáveis ligadas) e a regra do laço `while` com um <strong>invariante de laço</strong> $I$ e uma <strong>função de ranking (variante)</strong> $V \in \mathbb{N}$ estritamente decrescente:

$$\frac{\{I \land B \land V = v_0\}\; S \;\{I \land V < v_0\} \qquad (I \land B) \implies V \ge 0}{[I]\; \text{while } B \text{ do } S \;[I \land \neg B]}$$

Com o cálculo da <strong>pré-condição mais fraca (Weakest Precondition, $\text{wp}(C, Q)$, Dijkstra 1975)</strong>, a prova do programa reduz-se a <strong>condições de verificação (VCs)</strong> matemáticas: $P \implies \text{wp}(C, Q)$.

<strong>Regras de wp em resumo.</strong> [texto original EWD 472 (1975)](https://www.cs.utexas.edu/~EWD/transcriptions/EWD04xx/EWD472.html) O cálculo parte da condição final desejada $Q$ e trabalha para trás:

$$\begin{aligned}
\text{wp}(\text{skip},Q)&=Q\\
\text{wp}(x:=E,Q)&=Q[E/x]\\
\text{wp}(C_1;C_2,Q)&=\text{wp}(C_1,\text{wp}(C_2,Q))\\
\text{wp}(\text{if }B\text{ then }C_1\text{ else }C_2,Q)&=(B\implies\text{wp}(C_1,Q))\land(\neg B\implies\text{wp}(C_2,Q))
\end{aligned}$$

Para um laço, é preciso um invariante e provas de inicialização, preservação e condição de saída; isso estabelece apenas correção parcial. A correção total também exige uma medida que diminua a cada iteração segundo uma ordem bem fundada. No exemplo Dafny a seguir, `decreases high - low` cumpre esse papel. Essas obrigações não tornam automática a verificação de qualquer programa.
### Cálculo da pré-condição mais fraca

O cálculo da pré-condição mais fraca (wp) transforma uma pós-condição $Q$ no predicado mais fraco sobre o estado inicial que garante que o comando $C$ termina satisfazendo $Q$. Por exemplo: $\mathrm{wp}(\mathrm{skip},Q)=Q$, $\mathrm{wp}(x:=E,Q)=Q[E/x]$ e $\mathrm{wp}(C_1;C_2,Q)=\mathrm{wp}(C_1,\mathrm{wp}(C_2,Q))$; numa ramificação, conjugam-se as obrigações de cada ramo condicionadas pela respetiva guarda. Para ciclos, as condições de verificação cobrem a inicialização e a preservação do invariante e a condição de saída. A correção total também exige uma medida que diminua numa ordem bem fundada. Essas obrigações estruturam a prova, mas não automatizam a verificação completa de programas arbitrários. [Dijkstra, EWD 472](https://www.cs.utexas.edu/~EWD/transcriptions/EWD04xx/EWD472.html)

### 2.2 Exemplo: especificação da busca binária e análise das obrigações de prova em Dafny

Nota: `int` em Dafny representa inteiros matemáticos sem limite; portanto, este exemplo, por si só, não prova a ausência de overflow em inteiros de largura fixa. Para isso, é preciso modelar `bv32` ou restrições de intervalo explícitas. A prova vale apenas para a especificação e as hipóteses declaradas. O exemplo é ilustrativo: foi revisado estaticamente, mas não foi executado com Dafny.

```dafny
method BinarySearch(a: array<int>, key: int) returns (index: int)
  requires forall i, j :: 0 <= i < j < a.Length ==> a[i] <= a[j]
  ensures 0 <= index ==> index < a.Length && a[index] == key
  ensures index < 0 ==> forall k :: 0 <= k < a.Length ==> a[k] != key
{
  var low := 0;
  var high := a.Length;
  while low < high
    invariant 0 <= low <= high <= a.Length
    invariant forall i :: 0 <= i < a.Length && !(low <= i < high) ==> a[i] != key
    decreases high - low
  {
    var mid := low + (high - low) / 2; // Dafny int são inteiros matemáticos; modele o overflow de máquina separadamente.
    if a[mid] < key { low := mid + 1; }
    else if key < a[mid] { high := mid; }
    else { return mid; }
  }
  return -1;
}
```

---

### Solucionadores SMT e execução simbólica

Um solucionador SMT amplia a busca booleana SAT com teorias de fundo compatíveis, como aritmética linear, igualdade com funções não interpretadas, vetores de bits de largura fixa e arrays. Em arquiteturas como DPLL(T)/CDCL(T), o núcleo SAT coopera com solucionadores dessas teorias. Se a negação de uma condição de verificação for insatisfatível (`unsat`), a condição está demonstrada dentro da teoria e das hipóteses codificadas; `sat` fornece um modelo contrário. O solver também pode responder `unknown` ou atingir o limite de tempo.

Na **execução simbólica**, a ferramenta usa entradas simbólicas. Em cada desvio, acrescenta a condição do ramo ou sua negação à condição do caminho e consulta o solucionador SMT para saber se o caminho é possível. Isso pode gerar entradas de teste concretas para os caminhos explorados. Porém, o número de caminhos pode crescer rapidamente, portanto não há garantia de explorar todos. [Documentação do Z3](https://z3prover.github.io/papers/programmingz3), [visão geral do KLEE](https://github.com/klee/klee/blob/master/docs/overview)

## 3. Pilar 2: Model Checking e Lógica Temporal — Exploração Exaustiva de Sistemas Distribuídos

### 3.1 Estruturas de Kripke e Lógica Temporal LTL / CTL

Em 1981, <strong>Clarke</strong>, <strong>Emerson</strong> e <strong>Sifakis</strong> (Prêmio Turing 2007) criaram o <strong>Model Checking</strong>, enquanto <strong>Leslie Lamport</strong> (Prêmio Turing 2013) desenvolveu o <strong>TLA+</strong>. O sistema concorrente é modelado como uma <strong>estrutura de Kripke</strong> $M = (S, S_0, R, L)$ e especificado em <strong>LTL</strong> ou <strong>CTL</strong>:

1. <strong>Segurança (Safety — "Nada de ruim acontece jamais")</strong>: Exclusão mútua:
   $$\text{LTL}: \quad \mathbf{G}\, \neg (\text{crit}_1 \land \text{crit}_2) \qquad \text{CTL}: \quad \mathbf{AG}\, \neg (\text{crit}_1 \land \text{crit}_2)$$
2. <strong>Vivacidade (Liveness — "Algo bom eventualmente acontece")</strong>: Ausência de inanição (Starvation Freedom):
   $$\text{LTL}: \quad \mathbf{G}\, (\text{req}_1 \implies \mathbf{F}\, \text{crit}_1) \qquad \text{CTL}: \quad \mathbf{AG}\, (\text{req}_1 \implies \mathbf{AF}\, \text{crit}_1)$$

Esta fórmula expressa um requisito de progresso, mas não garante por si só que a implementação progrida. Se o progresso depender do escalonamento, especifique as hipóteses de justiça para as ações relevantes; sem elas, o modelo pode permitir que um processo habilitado seja adiado indefinidamente.

### 3.2 Autômatos de Büchi, BDDs, IC3 e o Sucesso do TLA+ na AWS

Na abordagem baseada em autômatos ilustrada pela <a href="https://spinroot.com/spin/Man/ltl.html">documentação do SPIN</a>, constrói-se um autômato de Büchi para a negação da propriedade LTL, forma-se o produto síncrono com o modelo do sistema e procura-se nele um ciclo de aceitação alcançável. Esse ciclo representa um rastro infinito de contraexemplo dentro do modelo. Esta é a abordagem ilustrada pelo SPIN; isso não implica que o TLC use o mesmo procedimento.


A verificação simbólica pode representar conjuntos de estados e transições, por exemplo com BDDs, e calcular a alcançabilidade sem enumerar cada estado individualmente. O tamanho dessa representação depende muito da estrutura do modelo e da ordem das variáveis: as BDDs podem ser compactas em alguns problemas, mas crescer bastante em outros. Portanto, não há um limite geral de estados nem uma garantia de desempenho.

Para o algoritmo de replicação e tolerância a falhas do DynamoDB, o [artigo da AWS](https://lamport.azurewebsites.net/tla/formal-methods-amazon.pdf) relata um bug que poderia causar perda de dados; o contraexemplo mais curto que o demonstrava tinha 35 etapas de alto nível. Trata-se de um traço no modelo e sob suas hipóteses; isso não significa que todo o comportamento em produção tenha sido modelado nem que testes não pudessem encontrar o bug.

---

### Crescimento do espaço de estados: BDD, BMC, k-indução e IC3/PDR

O número de estados possíveis pode crescer rapidamente com a quantidade de processos e variáveis. **Diagramas de decisão binária (BDDs)** representam conjuntos de estados por funções booleanas. A representação pode ser compacta, mas seu tamanho depende muito da estrutura do modelo e da ordem das variáveis e também pode crescer de forma explosiva.

O **Bounded Model Checking (BMC)** desenrola a relação de transição até o limite $k$ e pergunta ao SAT se algum caminho chega a um estado de erro dentro desse limite. `sat` fornece um caminho de contraexemplo; `unsat` exclui apenas os caminhos codificados até $k$. Para provar segurança sem limite, é necessário um limite de completude ou outro argumento de prova. A **k-indução** combina um caso-base para os primeiros $k$ passos com um passo indutivo sobre quaisquer $k$ estados seguros consecutivos; podem ser necessários invariantes mais fortes.

**IC3/PDR** concentra-se em propriedades de segurança e usa consultas SAT para aprender cláusulas indutivas progressivamente. Pode produzir um invariante indutivo ou um caminho de contraexemplo. Os métodos são complementares e nenhum elimina, em geral, a explosão do espaço de estados. [Artigo sobre BDD](https://people.eecs.berkeley.edu/~russell/classes/cs289/f04/readings/Bryant%3A1986.pdf), [artigo sobre BMC](https://ix.cs.uoregon.edu/~michal/Classes/04u/fsv/readings/Biere-BMC.pdf), [indução com SAT](https://www.di.ens.fr/~pouzet/cours/mpri/bib/sheeran-FMCAD00.pdf), [IC3/PDR](https://theory.stanford.edu/~arbrad/papers/IC3.pdf)

## 4. Pilar 3: Interpretação Abstrata e a Lição do Desastre do Foguete Ariane 5

### 4.1 4 de junho de 1996: A falha do Ariane 5 Flight 501

Segundo a comissão de investigação, as informações de orientação e atitude foram perdidas cerca de 37 segundos após a ignição do motor principal (aproximadamente 30 segundos após a decolagem); o veículo se desintegrou sob forças aerodinâmicas em H0+39 segundos. Os quatro satélites Cluster também foram perdidos. O SRI de reserva falhou em H0+36,7 segundos e, cerca de 50 milissegundos depois, o SRI ativo falhou pelo mesmo motivo. O computador de bordo interpretou as informações de diagnóstico do SRI ativo como dados de voo e comandou grandes movimentos dos bocais.

A sequência dos acontecimentos e as conclusões técnicas estão documentadas no <a href="https://esamultimedia.esa.int/docs/esa-x-1819eng.pdf">relatório original da comissão de investigação do Ariane 501 (PDF em inglês)</a>. Segundo o relatório, um módulo Ada de alinhamento herdado do Ariane 4 continuou ativo por cerca de 40 segundos após a decolagem devido a um requisito antigo. Ao converter o valor BH, relacionado à velocidade horizontal, de ponto flutuante de 64 bits para inteiro com sinal de 16 bits, o valor excedeu o intervalo representável. Como essa conversão não estava protegida contra um Operand Error, o erro gerou uma exceção de software que interrompeu o SRI.


### 4.2 Interpretação abstrata (1977) e um resultado documentado do Astrée no Airbus A340

Criada em 1977 por <strong>Patrick Cousot</strong> e <strong>Radhia Cousot</strong>, a <strong>interpretação abstrata</strong> conecta o reticulado concreto $(\mathcal{C}, \subseteq) = (\mathcal{P}(\Sigma), \subseteq)$ a um domínio abstrato $(\mathcal{A}, \sqsubseteq^\#)$ (intervalos $[a,b]$, octógonos $\pm x \pm y \le c$, poliedros convexos) por meio de uma <strong>Conexão de Galois</strong>:

$$(\mathcal{C}, \subseteq) \underset{\alpha}{\overset{\gamma}{\leftrightarrows}} (\mathcal{A}, \sqsubseteq^\#) \quad \text{tal que} \quad \alpha(S) \sqsubseteq^\# a^\# \iff S \subseteq \gamma(a^\#)$$

Para descrever a alcançabilidade, seja $S_0$ o conjunto de estados iniciais e $\operatorname{Post}(S)$ o conjunto de sucessores de $S$ em uma etapa. Definimos $F(S)=S_0 \cup \operatorname{Post}(S)$; seu menor ponto fixo é o conjunto de todos os estados alcançáveis. Se a transformação abstrata for sólida e $a^{\#}$ contiver os estados iniciais e satisfizer $F^{\#}(a^{\#}) \sqsubseteq^{\#} a^{\#}$, então $a^{\#}$ contém todos os estados alcançáveis. Widening pode ajudar a calcular em tempo finito um pós-ponto fixo sólido desse tipo, mas o resultado não precisa ser o menor ponto fixo abstrato; a precisão depende do domínio e da configuração da análise.

Seja $\mathcal{B}$ o conjunto de estados problemáticos definidos no modelo. Se $\gamma(a^{\#}) \cap \mathcal{B} = \emptyset$, a análise mostra que esses estados são inalcançáveis segundo a semântica e as hipóteses do modelo. Isso não exclui erros fora dele.

$$S_0 \subseteq \gamma(a^{\#}), \qquad F^{\#}(a^{\#}) \sqsubseteq^{\#} a^{\#} \quad\Longrightarrow\quad \mathcal{R}_{\text{exact}} = \operatorname{lfp} F \subseteq \gamma(a^{\#})$$

```mermaid
flowchart TD
    subgraph Concrete["Domínio Concreto C = P(Σ)"]
        S["Conjunto de estados concretos S"] -->|"Transição de um passo Post"| FS["Estados sucessores Post(S)"]
        LFP_C["Estados alcançáveis R_exact = lfp F; F(X)=S₀ ∪ Post(X)"]
    end
    subgraph Abstract["Domínio Abstrato A (Intervalos / Octógonos / poliedros convexos)"]
        A_elem["Estado abstrato a#"] -->|"Transição abstrata de um passo Post#"| FA["Próximo estado abstrato Post#(a#)"]
        LFP_A["Pós-ponto fixo abstrato sólido a# com S₀ ⊆ γ(a#) (pode ser calculado com Widening ∇)"]
    end
    S -->|"Abstração α(S)"| A_elem
    FA -->|"Concretização γ(Post#(a#)) ⊇ Post(γ(a#))"| FS
    LFP_A -->|"Sobreaproximação sólida: R_exact ⊆ γ(a#)"| LFP_C
```

O analisador estático <strong>Astrée</strong> foi projetado para provar a ausência de erros de execução especificados em programas C compatíveis. Segundo o registro do projeto, em novembro de 2003 o Astrée analisou automaticamente o software primário de controle de voo Fly-by-Wire do Airbus A340, com 132 mil linhas de C, e provou a ausência de erros de execução. A análise levou 1h20 em um PC de 32 bits, 2,8 GHz e 300 MB de memória. Foi o primeiro resultado documentado sem falsos alarmes para software reativo crítico à segurança. A conclusão limita-se aos erros de execução analisados, ao programa e às hipóteses do modelo; não prova a ausência de todo tipo de defeito. A partir de 2004, o Astrée também foi ampliado para analisar códigos de controle elétrico de voo da série A380. [Visão geral do projeto Astrée](https://www.astree.ens.fr/)

---

### 4.3 Domínios numéricos abstratos: intervalos, octógonos e poliedros convexos

Os domínios numéricos diferem pelas relações entre variáveis que conseguem preservar. O **domínio de intervalos** acompanha separadamente os limites inferior e superior de cada variável; é simples, mas costuma perder relações como $x=y$. O **domínio de octógonos** representa restrições da forma $\pm x_i \pm x_j \le c$. Assim, após `y := x`, pode preservar $x=y$ e concluir $z=0$ ao analisar `z := x - y`. **Poliedros convexos** representam desigualdades lineares gerais e relações mais expressivas.

| Domínio | Forma das restrições | Principal compromisso |
| :--- | :--- | :--- |
| Intervalos | $l_i \le x_i \le u_i$ | Baixo custo; perde relações entre variáveis |
| Octógonos | $\pm x_i \pm x_j \le c$ | Preserva relações entre pares; o fechamento DBM padrão custa $O(n^3)$ para restrições racionais/reais; o tratamento inteiro de alta precisão pode chegar a $O(n^4)$ no pior caso |
| Poliedros convexos | Desigualdades lineares gerais | Alta expressividade; no pior caso, o custo pode crescer exponencialmente conforme a dimensão, a representação e a operação |

A análise estática geralmente usa uma sobreaproximação segura dos estados alcançáveis e pode emitir alarmes falsos. As conclusões limitam-se à propriedade, ao modelo e às hipóteses analisadas. [Artigo sobre o domínio de octógonos](https://mine.perso.lip6.fr/publi/article-mine-HOSC06.pdf), [sobre o custo dos poliedros convexos](https://doi.org/10.1016/j.entcs.2018.03.004)

Na análise de laços, os estados abstratos são iterados para aproximar um ponto fixo. O <strong>operador widening (∇)</strong> acelera a convergência extrapolando sequências crescentes e permite alcançar um pós-ponto fixo seguro em um número finito de etapas. O narrowing pode aumentar a precisão, mas o resultado depende dos operadores e da ordem de iteração e, em geral, não é o menor ponto fixo abstrato. [Artigo original de Cousot e Cousot (1977)](https://www.di.ens.fr/~cousot/COUSOTpapers/publications.www/CousotCousot-POPL-77-ACM-p238--252-1977.pdf)

Os custos também diferem: o fecho padrão de uma matriz de limites diferenciais (DBM) para octógonos custa $O(n^3)$ com restrições racionais/reais; o tratamento inteiro de alta precisão pode chegar a $O(n^4)$ no pior caso; operações com poliedros convexos têm complexidade exponencial no pior caso em função da dimensão. O custo prático depende da representação e da operação.

## 5. Pilar 4: Provadores Interativos de Teoremas (Coq / Lean 4 / Isabelle) e Comparação Global

O princípio de Curry-Howard aplica-se diretamente a sistemas de tipos dependentes como Coq/Rocq e Lean 4: proposições correspondem a tipos e provas a termos. Já Isabelle/HOL segue uma arquitetura de inferência ao estilo LCF. Os exemplos de CompCert e seL4 a seguir mostram propriedades demonstradas dentro de especificações formalizadas.

A linguagem central do Coq/Rocq é o <strong>Calculus of Inductive Constructions (CIC)</strong>; o kernel do Lean 4 verifica uma variante do <strong>Calculus of Constructions</strong> com tipos indutivos. Ambos se baseiam na teoria dos tipos dependentes (<a href="https://rocq-prover.org/doc/V9.3.0/refman/language/cic.html">referência do Rocq</a>; <a href="https://lean-lang.org/doc/reference/latest/Elaboration-and-Compilation/#the-kernel">referência do kernel do Lean</a>).
1. <strong>CompCert (Xavier Leroy, INRIA)</strong>: Compilador C verificado em Coq. Nos testes do Csmith (PLDI 2011), não foi encontrado erro de código incorreto no middle-end verificado do CompCert, enquanto foram encontrados erros no GCC e no LLVM. É um resultado de teste limitado à parte examinada, não uma garantia geral de ausência de defeitos. Ao longo de três anos, o estudo relatou aos desenvolvedores mais de 325 falhas de compiladores até então desconhecidas. [Estudo Csmith (PLDI 2011)](https://www.flux.utah.edu/paper/yang-pldi11/)
2. <strong>seL4 (Gerwin Klein et al.)</strong>: A prova original mostrou que a implementação C verificada segue a especificação abstrata. Na época, cobria cerca de 7.500 linhas de C e pressupunha corretos o compilador, o assembly, o código de inicialização e o hardware. Provas binárias e de segurança foram adicionadas depois para configurações e plataformas específicas; elas não se aplicam automaticamente a todas as compilações do seL4. [Documentação do CompCert](https://compcert.org/doc/), [artigo do seL4 de 2009](https://sel4.systems/Research/pdfs/sel4-formal-verification-os-kernel.pdf), [escopo da verificação](https://sel4.org/Verification/proofs.html), [estatísticas das provas](https://trustworthy.systems/projects/OLD/l4.verified/numbers)

| Paradigma de Verificação | Base Matemática | Ferramentas e Linguagens | Automação | Aplicações Industriais | Força Principal e Trade-off |
| :--- | :--- | :--- | :--- | :--- | :--- |
| <strong>1. Verificação Dedutiva</strong> | Lógica de Hoare, cálculo $\text{wp}$, SMT | <strong>Dafny</strong>, <strong>Frama-C</strong>, <strong><a href="https://docs.adacore.com/spark2014-docs/html/ug/en/introduction.html">SPARK Ada</a></strong>, <strong>Verus</strong>, <strong>Z3</strong> | Semiautomática (Invariantes + SMT) | Criptografia, controle aéreo, <a href="https://www.amazon.science/publications/formally-verified-cloud-scale-authorization">AWS AuthV2 (verificado em Dafny)</a> e <a href="https://www.amazon.science/blog/how-we-built-cedar-with-automated-reasoning-and-differential-testing">Cedar</a> (modelo Dafny provado; implementação Rust testada diferencialmente) | Pode provar propriedades funcionais especificadas em relação a uma especificação formal; o resultado depende dessa especificação e de suas hipóteses, e muitas vezes requer invariantes de laço. |
| <strong>2. Model Checking</strong> | Estruturas de Kripke, LTL/CTL, Büchi, BDDs | <strong>TLA+ (TLC)</strong>, <strong>SPIN</strong>, <strong>NuSMV</strong>, <strong>CBMC</strong> | A exploração é automatizada após a especificação de um modelo finito e da propriedade a verificar (<a href="https://spinroot.com/spin/Man/Manual.html">manual do SPIN</a>) | <strong>AWS S3 e DynamoDB</strong>, Paxos/Raft, CPUs | Pode gerar rastros concretos de contraexemplo dentro do modelo analisado; sua ocorrência numa implementação depende da correspondência com o modelo, e a explosão de estados continua sendo um limite. |
| <strong>3. Interpretação abstrata</strong> | Reticulados completos, conexões de Galois e aproximação de pontos fixos | <strong>Astrée</strong>, <strong>Polyspace</strong>, <strong>Infer</strong> | Automática para propriedades compatíveis; revisar hipóteses e alertas | Análise do controle de voo do Airbus A340 pelo Astrée; análises posteriores do A380 | Analisa programas grandes para propriedades de segurança definidas; a aproximação pode gerar falsos alarmes. |
| <strong>4. Prova interativa de teoremas</strong> | Coq/Rocq e Lean 4: Curry-Howard / teoria dos tipos dependentes<br>Isabelle/HOL: lógica de ordem superior (HOL) / inferência ao estilo LCF | <strong>Coq (Rocq)</strong>, <strong>Lean 4</strong>, <strong>Isabelle/HOL</strong>, <strong>Agda</strong>, <strong>F&#42;</strong> | Coq/Rocq e Lean verificam termos com núcleos pequenos; Isabelle/HOL segue o modelo LCF, com regras de inferência confiáveis | CompCert, propriedades verificadas do seL4 e a <a href="https://project-everest.github.io/record/">camada de registro TLS 1.3 (Project Everest)</a> | Garante propriedades especificadas sob hipóteses; exige alto esforço de prova. |

Modelos de linguagem podem sugerir código, invariantes e estratégias de prova, mas suas respostas podem conter erros. As ferramentas de verificação conferem apenas a propriedade formalizada sob as hipóteses declaradas; a assistência de IA não substitui a revisão da especificação, das hipóteses e da base de confiança.

A verificação inicial da correção funcional do seL4 exigiu cerca de 20 pessoas-ano de trabalho de prova; o projeto relata cerca de 25 pessoas-ano no total para projeto, documentação, implementação e verificação. São números específicos desse projeto, não uma estimativa geral. [Estatísticas de verificação do seL4](https://trustworthy.systems/projects/OLD/l4.verified/numbers)

A prova inicial de correção funcional do seL4 exigiu cerca de 20 pessoas-ano, incluindo pesquisa e o desenvolvimento de frameworks, ferramentas de prova, automação e bibliotecas. A equipe do seL4 relata cerca de 25 pessoas-ano para o projeto como um todo, incluindo projeto, documentação, implementação e verificação. São dados históricos desse projeto, não uma estimativa geral. [Artigo original do seL4 de 2009](https://trustworthy.systems/publications/nicta_full_text/3783.pdf), [estatísticas da prova](https://trustworthy.systems/projects/OLD/l4.verified/numbers)
