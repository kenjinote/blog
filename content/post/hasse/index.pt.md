---
title: "Helmut Hasse: O gigante da teoria dos números que uniu o local e o global"
description: "Um mergulho profundo na vida de Helmut Hasse, um dos principais matemáticos do século XX, e suas realizações matemáticas, incluindo o Princípio de Hasse e as curvas elípticas."
slug: "hasse"
date: "2026-09-20T20:10:00+09:00"
image: "eyecatch.jpg"
categories: ["mathematics", "biography"]
tags:
  - "Helmut Hasse"
  - "Teoria dos números"
  - "Princípio de Hasse"
  - "Curvas elípticas"
  - "História da matemática"
---

## 1. Introdução: Conectando o local e o global

No mundo da matemática, particularmente na teoria dos números, muitos leitores podem ter ouvido falar do "princípio local-global". Uma figura central para o desenvolvimento deste conceito e para a teoria algébrica dos números do século XX foi o matemático alemão **[Helmut Hasse](https://kenji.blog/pt/p/hasse/)** (1898–1979). Ele transformou a teoria dos números p-ádicos, iniciada pelo seu mentor [Kurt Hensel](https://kenji.blog/pt/p/hensel/), numa ferramenta poderosa e contribuiu para estabelecer bases importantes da matemática moderna.

Neste artigo, aprofundaremos os episódios da vida turbulenta de Hasse e suas brilhantes realizações matemáticas. O **Princípio de Hasse**, que Hasse desenvolveu, tornou-se um conceito importante na matemática moderna, continuando a inspirar muitos matemáticos até hoje.

## 2. Antecedentes e primeiros anos: De Kassel à Marinha

[Helmut Hasse](https://kenji.blog/pt/p/hasse/) nasceu em 25 de agosto de 1898 na cidade de Kassel, no Império Alemão. O seu pai era juiz, e ele cresceu num ambiente intelectual e rigoroso. Embora Hasse tenha demonstrado um talento extraordinário para a matemática desde tenra idade, a sua juventude foi profundamente afetada pela eclosão da Primeira Guerra Mundial.

Em 1915, ainda adolescente, Hasse ingressou na Marinha Imperial Alemã e serviu a bordo de um navio de guerra. Mesmo na vida militar dura e incessantemente dilacerada pela guerra, a sua paixão pela matemática nunca arrefeceu. Diz-se que durante cada licença, lia avidamente livros de matemática e trabalhava de forma independente em cálculos, mantendo uma sede inesgotável de aprendizagem.

## 3. Göttingen e Marburgo: Encontro com [Kurt Hensel](https://kenji.blog/pt/p/hensel/)

Após o fim da guerra em 1918, Hasse matriculou-se oficialmente na Universidade de Göttingen. Naquela época, Göttingen era um dos principais centros mundiais de matemática, onde trabalhavam matemáticos como [David Hilbert](https://kenji.blog/pt/p/hilbert/), Edmund Landau e [Emmy Noether](https://kenji.blog/pt/p/noether/). Ali, Hasse conheceu a investigação matemática mais avançada da época e desenvolveu ainda mais as suas capacidades.

Mais tarde, Hasse transferiu-se para a Universidade de Marburgo, onde teve um encontro fatídico com **[Kurt Hensel](https://kenji.blog/pt/p/hensel/)**, que se tornaria o seu mentor para toda a vida. [Hensel](https://kenji.blog/pt/p/hensel/) foi o descobridor de um sistema numérico completamente novo: os números p-ádicos. Enquanto muitos matemáticos da época viam os números p-ádicos como meras curiosidades matemáticas, Hasse reconheceu imediatamente o imenso potencial deste novo conceito e desenvolveu-o como uma ferramenta importante para a sua própria investigação.

## 4. O que são os números p-ádicos? Um novo sistema numérico

Para compreender as realizações de Hasse, não se pode evitar o conceito dos números p-ádicos. Os números reais que usamos diariamente são obtidos ao completar os números racionais (frações) com base no conceito de "tamanho (valor absoluto)", um processo de tomada de limites para preencher as lacunas.

No entanto, [Hensel](https://kenji.blog/pt/p/hensel/) introduziu um conceito de "distância" completamente diferente. Fixando um número primo $p$, dois números racionais são definidos como "próximos" se a sua diferença for divisível por potências cada vez maiores de $p$. Completar os números racionais com base nesta distância estranha produz o corpo dos números p-ádicos $\mathbb{Q}_p$. No mundo dos números p-ádicos, séries infinitas que divergiriam no mundo real podem convergir, tornando possível tratar problemas de congruência usando métodos analíticos.

## 5. Estabelecimento do Princípio de Hasse (Princípio local-global)
O princípio local-global não se verifica para todas as equações. Um exemplo central é o teorema de Hasse-Minkowski para formas quadráticas sobre os racionais. Ele afirma que uma forma quadrática $Q$ tem um zero racional não trivial se, e somente se, tem um zero não trivial sobre o corpo real $\mathbb{R}$ e sobre cada corpo $p$-ádico $\mathbb{Q}_p$. Para uma forma quadrática fixa, critérios aritméticos dos corpos locais podem, na prática, reduzir as verificações a um número finito de lugares.

## 6. O Teorema de Hasse-Minkowski: Aplicação a formas quadráticas

O exemplo mais belo deste princípio local-global em ação é o **Teorema de Hasse-Minkowski** para formas quadráticas.

Suponhamos que queremos determinar se uma equação $Q(x_1, x_2, \dots, x_n) = 0$, definida por uma forma quadrática $Q$ com coeficientes racionais, tem uma solução racional não trivial (uma solução onde nem todas as variáveis são zero). Neste caso, aplica-se o seguinte teorema:

$$
\text{A equação } Q(x) = 0 \text{ tem uma solução não trivial sobre } \mathbb{Q} \iff \text{tem uma solução não trivial sobre } \mathbb{Q}_p \text{ para todo primo } p \text{ e sobre } \mathbb{R}
$$

Graças a este teorema, o problema de determinar a existência de soluções racionais para formas quadráticas foi completamente resolvido. Este sucesso esmagador fez com que o nome de Hasse ressoasse em todo o mundo matemático desde tenra idade.

## 7. Diagrama de Hasse: Visualizando estruturas de ordem e álgebra

O nome de Hasse também sobrevive no **Diagrama de Hasse**, frequentemente utilizado na álgebra abstrata e na matemática discreta. É um gráfico para representar visualmente conjuntos parcialmente ordenados. Embora o próprio Hasse não tenha sido o inventor original deste diagrama, o seu nome foi-lhe atribuído porque ele o utilizou de forma muito eficaz para compreender estruturas algébricas.

Abaixo está um exemplo de um diagrama de Hasse introduzindo a ordem de "divisibilidade" no conjunto de divisores de 30.

```mermaid
graph BT
    A["1"] --> B["2"]
    A --> C["3"]
    A --> D["5"]
    B --> E["6"]
    B --> F["10"]
    C --> E
    C --> G["15"]
    D --> F
    D --> G
    E --> H["30"]
    F --> H
    G --> H
```

Desta forma, Hasse foi excecionalmente hábil a captar de forma intuitiva e visual conceitos abstratos.

## 8. Teorema de Hasse-Weil: Pontos racionais em curvas elípticas

Outra contribuição extremamente importante de Hasse é o **Teorema de Hasse sobre curvas elípticas** sobre corpos finitos. Este foi um resultado marcante, considerado o primeiro passo em direção a um "análogo da Hipótese de [Riemann](https://kenji.blog/pt/p/riemann/)" para variedades algébricas sobre corpos finitos.

Seja $N$ o número de pontos racionais numa curva elíptica $E$ definida sobre um corpo finito $\mathbb{F}_q$ (um corpo com $q$ elementos). Hasse provou que o número de pontos racionais $N$ está próximo de $q + 1$ (o número de pontos na reta projetiva), e o erro é limitado da seguinte forma:

$$
|N - (q + 1)| \le 2\sqrt{q}
$$

De modo mais geral, o limite de Hasse-Weil para uma curva $C$ lisa, projetiva e geometricamente conexa, de género $g$, sobre $\mathbb{F}_q$ é $\left|\#C(\mathbb{F}_q)-(q+1)\right|\leq 2g\sqrt{q}$. Separadamente, Weil formulou conjeturas sobre as funções zeta de variedades sobre corpos finitos; em 1974, Deligne demonstrou a parte correspondente à hipótese de Riemann.

## 9. Contribuição para a Teoria dos Corpos de Classes: Teoria Local e Reciprocidade de Artin

Ao discutir as realizações de Hasse, a sua enorme contribuição para a **Teoria dos Corpos de Classes** é indispensável. A teoria dos corpos de classes é uma teoria que tenta descrever completamente as extensões abelianas (extensões cujo grupo de [Galois](https://kenji.blog/pt/p/galois/) é abeliano) de um corpo de números (uma extensão finita de $\mathbb{Q}$) utilizando informação interna do próprio corpo base.

Na demonstração da "Lei de Reciprocidade" proposta por Emil Artin, Hasse desempenhou um papel de vital importância. Utilizando métodos analíticos e a teoria dos números p-ádicos, Hasse ofereceu conselhos cruciais a Artin, contribuindo grandemente para a conclusão da demonstração. O próprio Hasse também desempenhou um papel central na construção da Teoria Local dos Corpos de Classes, reconstruindo a teoria global dos corpos de classes a partir da perspetiva dos corpos locais.

## 10. Interação com [Emmy Noether](https://kenji.blog/pt/p/noether/) e contemporâneos

Uma figura particularmente notável nas interações académicas de Hasse é **[Emmy Noether](https://kenji.blog/pt/p/noether/)**, frequentemente chamada a mãe da álgebra abstrata. Hasse identificava-se profundamente com a abordagem abstrata e estrutural de Noether e incorporou ideias da álgebra não comutativa na sua investigação em teoria dos números.

Como resultado desta colaboração, o **Teorema de Albert-Brauer-Hasse-Noether**, provado por Hasse, Noether, Richard Brauer e A. A. Albert, ergue-se como uma realização monumental na teoria das álgebras. Este é também um belo exemplo do princípio local-global.

## 11. A obra-prima "Teoria dos números" e atividades educativas

Hasse não foi apenas um investigador excecional, mas também um educador muito apaixonado e excelente. O seu manual **"Teoria dos Números"** (Zahlentheorie) foi considerado durante muitos anos como uma bíblia para os estudantes de teoria algébrica dos números. Neste livro, explicou cuidadosamente conceitos abstratos e difíceis utilizando exemplos concretos e intuitivos. A sua valorização de métodos de cálculo teve uma influência profunda em muitos dos seus alunos.

## 12. Tempos turbulentos: Segunda Guerra Mundial e reconstrução no pós-guerra
A relação de Hasse com o regime nazi não pode ser resumida como se ele tivesse sido apenas forçado a fazer concessões políticas. Tinha fortes convicções nacionalistas alemãs e aprovava algumas políticas de Hitler, mas manteve relações académicas com matemáticos judeus, incluindo o seu mentor Kurt Hensel, e opôs-se a algumas tentativas nazis de subordinar a matemática a uma doutrina política. Durante a guerra, trabalhou em problemas militares numa unidade de investigação naval ([MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Hasse/), [Deutsche Biographie](https://www.deutsche-biographie.de/dbo063122.html)).

Em setembro de 1945, as autoridades britânicas de ocupação afastaram-no do cargo em Göttingen e retiraram-lhe o direito de ensinar. Mais tarde, obteve um posto de investigação em Berlim, retomou o ensino nessa cidade em 1948, foi nomeado professor da Universidade Humboldt em 1949 e transferiu-se para a Universidade de Hamburgo em 1950.

## 13. Edição do Journal de Crelle e últimos anos

Hasse também se dedicou à edição do **Journal für die reine und angewandte Mathematik**, conhecido como Journal de Crelle. Como editor, apoiou a publicação de trabalhos promissores de jovens matemáticos e deu-lhes visibilidade. Mesmo no caos do pós-guerra, os seus esforços em prol da reconstrução da comunidade matemática alemã e do reatamento dos intercâmbios internacionais foram incomensuráveis.

## 14. Conclusão: Legado para a matemática moderna

[Helmut Hasse](https://kenji.blog/pt/p/hasse/) morreu em 1979. O facto de ele ter sempre integrado magistralmente os conceitos opostos de "concreto e abstrato" e "local e global" é comprovado pelos numerosos teoremas que deixou para trás.

A sua abordagem p-ádica e o Princípio de Hasse têm aplicações em diversas áreas, incluindo a geometria aritmética moderna e a criptografia. A figura de um académico que continuou a procurar a verdade enquanto sobrevivia a uma época turbulenta, e as belas teorias matemáticas que ele teceu, continuarão a inspirar quem pretende dedicar-se à matemática.
