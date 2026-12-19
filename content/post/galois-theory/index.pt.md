---
title: "Teoria de Galois - A Razão pela Qual não Existe Fórmula de Resolução para Equações de Grau 5 ou Superior e o Nascimento da Teoria dos Grupos"
description: "O que é a Teoria de Galois? Por que não existe uma fórmula geral para resolver equações de grau 5 ou superior? Explicamos de forma acessível os fundamentos da teoria dos grupos deixados por Évariste Galois e a beleza da simetria na matemática."
slug: "galois-theory"
date: "2026-09-14T13:04:13+09:00"
image: "eyecatch.jpg"
categories: ["mathematics", "algebra"]
tags:
  - "Teoria de Galois"
  - "Teoria dos grupos"
  - "Simetria"
  - "História"
---

# 1. Introdução: O que é a [Teoria de Galois](https://kenji.blog/pt/p/galois-theory/)?

Na história da matemática, uma das teorias mais dramáticas e profundas é a **[Teoria de Galois](https://kenji.blog/pt/p/galois-theory/)**.
Esta teoria foi construída no início do século XIX pelo jovem matemático francês [Évariste Galois](https://kenji.blog/pt/p/galois/).
A [Teoria de Galois](https://kenji.blog/pt/p/galois-theory/) resolveu de forma brilhante o antigo problema, "Por que não existe uma fórmula geral de resolução para equações de grau 5 ou superior?", usando um conceito totalmente novo: **Grupo**.

Neste artigo, explicaremos desde as ideias básicas da [Teoria de Galois](https://kenji.blog/pt/p/galois-theory/), passando por seu contexto histórico, até seu impacto na matemática moderna, da forma mais profunda e acessível possível. Vamos abrir a porta da álgebra e tocar na beleza da simetria.

## 1.1 O que é a fórmula de resolução de uma equação?

Para a equação do 2º grau $ax^2 + bx + c = 0$, que aprendemos no ensino fundamental, existe a seguinte fórmula de resolução:

$$
x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}
$$

Para $a \ne 0$, esta fórmula expressa as soluções da equação do 2º grau aplicando um número finito de vezes as operações aritméticas (adição, subtração, multiplicação e divisão) e a extração de raízes aos coeficientes $a, b, c$.
Para equações de 3º e 4º graus, embora sejam mais complexas, matemáticos italianos do século XVI (como Cardano, Tartaglia e Ferrari) descobriram que também existem fórmulas de resolução usando as quatro operações e raízes. Esses foram grandes avanços na história da matemática.

A equação geral do quinto grau pode ser escrita como $ax^5 + bx^4 + cx^3 + dx^2 + ex + f = 0$. A afirmação é que não existe uma fórmula por radicais para a equação geral do quinto grau com coeficientes arbitrários; algumas equações específicas de quinto grau podem, sim, ser resolvidas por radicais. [Lagrange](https://kenji.blog/pt/p/lagrange/) estudou as permutações das raízes, e Ruffini publicou uma tentativa inicial de provar a impossibilidade de uma solução geral, mas sua demonstração não foi amplamente aceita como conclusiva. Em 1824, [Abel](https://kenji.blog/pt/p/abel/) provou que não existe uma fórmula por radicais para a equação geral do quinto grau. Esse resultado é conhecido como teorema de [Abel](https://kenji.blog/pt/p/abel/)-Ruffini. Ainda assim, ele não fornecia um critério para decidir se uma equação específica é resolúvel por radicais. ([Ruffini](https://mathshistory.st-andrews.ac.uk/Biographies/Ruffini/); [[Abel](https://kenji.blog/pt/p/abel/)](https://mathshistory.st-andrews.ac.uk/Biographies/[Abel](https://kenji.blog/pt/p/abel/)/))

# 2. Simetria e o Nascimento da Teoria dos Grupos

A maior contribuição de [Galois](https://kenji.blog/pt/p/galois/) foi não tratar as soluções das equações como meros "números", mas sim focar na **simetria** entre as raízes. Ele descreveu a estrutura inerente de uma equação usando um novo conceito chamado "grupo".

## 2.1 Permutação de raízes e Grupo de [Galois](https://kenji.blog/pt/p/galois/)

Considere a operação de trocar (permutar) as raízes de uma equação.
Se, mesmo após permutar as raízes, as relações válidas entre elas (relações como polinômios com coeficientes racionais) se mantiverem, diz-se que essa permutação "preserva a simetria da equação".
[Galois](https://kenji.blog/pt/p/galois/) descobriu que o conjunto dessas permutações que preservam a simetria tem uma estrutura matemática chamada **grupo**. Esse grupo é chamado de **Grupo de [Galois](https://kenji.blog/pt/p/galois/)** da equação.

```mermaid
graph TD
    A["Equação"] -->|"Encontrar as raízes"| B["Conjunto de raízes"]
    B -->|"Operação de permutação"| C["Conjunto de simetrias"]
    C -->|"Estruturação"| D["Grupo de Galois"]
    D -->|"Análise de propriedades"| E["Determinar a existência da fórmula de resolução"]
```

## 2.2 Fundamentos da teoria dos grupos e Grupos Solúveis

Aqui, vamos introduzir os conceitos básicos da teoria dos grupos.
Um grupo $G$ é um conjunto com uma operação binária interna (por exemplo, multiplicação ou composição de aplicações) que é associativa, possui um elemento identidade e para a qual todo elemento tem inverso.

1. **Associatividade**: Para quaisquer $a, b, c \in G$, temos $(a \cdot b) \cdot c = a \cdot (b \cdot c)$.
2. **Existência do elemento neutro**: Existe um elemento $e \in G$ tal que, para qualquer $a \in G$, temos $a \cdot e = e \cdot a = a$.
3. **Existência do elemento inverso**: Para qualquer $a \in G$, existe um $a^{-1} \in G$ tal que $a \cdot a^{-1} = a^{-1} \cdot a = e$.

Para um polinômio sobre um corpo de característica zero, ser solúvel por radicais é equivalente a o grupo de Galois de seu corpo de decomposição ser solúvel. Um grupo $G$ é solúvel quando possui uma série subnormal $\{e\}=G_0 \triangleleft G_1 \triangleleft \cdots \triangleleft G_m=G$, em que cada $G_i$ é normal em $G_{i+1}$ e cada grupo quociente $G_{i+1}/G_i$ é abeliano. Esses grupos quocientes não precisam ser cíclicos.

# 3. Por que a equação do 5º grau não pode ser resolvida?

Usando a [Teoria de Galois](https://kenji.blog/pt/p/galois-theory/), fica surpreendentemente claro por que as equações de grau 5 ou superior não possuem uma fórmula de resolução.

## 3.1 Extensão de Corpos e Correspondência de [Galois](https://kenji.blog/pt/p/galois/)

Para estudar um corpo que contenha as raízes de uma equação, construímos extensões a partir de um corpo base, como o corpo dos racionais $\mathbb{Q}$. O menor corpo que contém todas as raízes de um polinômio é chamado de seu corpo de decomposição.

Em uma extensão de Galois finita $L/K$, há uma correspondência que inverte as inclusões entre os corpos intermediários $K \subseteq M \subseteq L$ e os subgrupos do grupo de Galois $\mathrm{Gal}(L/K)$ (**correspondência de Galois**). O subgrupo correspondente ao corpo intermediário $M$ é $\mathrm{Gal}(L/M)$. O teorema exige que a extensão seja uma extensão de Galois finita.

```mermaid
graph LR
    subgraph "Extensão de corpos"
        E["Corpo de extensão E"]
        M["Corpo intermediário M"]
        K["Corpo base K"]
        E --- M
        M --- K
    end
    subgraph "Grupo de Galois"
        I["Grupo trivial {e}"]
        H["Subgrupo H"]
        G["Grupo de Galois G"]
        I --- H
        H --- G
    end
    E -.->|"Correspondência"| I
    M -.->|"Correspondência"| H
    K -.->|"Correspondência"| G
```

## 3.2 Insolubilidade do Grupo Alternante de grau 5

O grupo de Galois do polinômio geral de grau $n$ com coeficientes independentes é o **grupo simétrico** $S_n$, formado por todas as permutações das $n$ raízes. O grupo de Galois de um polinômio específico pode ser um subgrupo próprio de $S_n$; não é sempre $S_n$.
Para $n=2, 3, 4$, sabe-se que o grupo simétrico $S_n$ é um grupo solúvel. Isso corresponde à existência de fórmulas de resolução para as equações de 2º, 3º e 4º graus.

No entanto, para $n \ge 5$, a estrutura do grupo simétrico $S_n$ muda significativamente. O **Grupo Alternante** $A_5$ (grupo formado apenas por permutações pares) contido em $S_5$ é um "grupo simples", que possui apenas subgrupos normais triviais, e é não-abeliano (não comutativo).
Tais grupos simples não comutativos não são grupos solúveis.
Portanto, o Grupo de [Galois](https://kenji.blog/pt/p/galois/) $S_5$ da equação geral de 5º grau não é um grupo solúvel, resultando na prova de que "não existe uma fórmula de resolução por radicais".

$$
\text{O Grupo de [Galois](https://kenji.blog/pt/p/galois/) } S_5 \text{ de uma equação geral do 5º grau não é um grupo solúvel}
$$

Isso não significa apenas que "a fórmula ainda não foi encontrada", mas mostra o fato conclusivo de que "tal fórmula não pode existir matematicamente".

# 4. A Vida de [Évariste Galois](https://kenji.blog/pt/p/galois/)

Embora a beleza da [Teoria de Galois](https://kenji.blog/pt/p/galois-theory/) brilhe na história da matemática, a vida dramática do próprio [Galois](https://kenji.blog/pt/p/galois/) continua fascinando muitas pessoas.

Galois nasceu perto de Paris em 1811. Desenvolveu seus estudos sobre equações e enviou artigos à Academia Francesa de Ciências em 1829. [Cauchy](https://kenji.blog/pt/p/cauchy/) aconselhou-o a revisar e reapresentar seu trabalho. Um manuscrito revisado, enviado ao concurso da Academia em 1830, não foi encontrado entre os papéis de Fourier após sua morte, embora ele fosse responsável por examiná-lo. Sobre outro manuscrito enviado em 1831, Poisson afirmou que a exposição não era clara nem desenvolvida o bastante para avaliar o rigor da prova e incentivou Galois a publicar uma versão mais completa. Galois também foi reprovado duas vezes no exame de admissão da École Polytechnique, mas não se deve atribuir esses fracassos simplesmente a conflitos com os examinadores. A [biografia da MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Galois/) resume esses episódios.

Além disso, como um republicano fanático, ele se dedicou profundamente ao ativismo político. Suas ações e palavras radicais contra a monarquia levaram à sua expulsão da escola e, mais tarde, ele chegou a ser preso. Sendo um gênio da matemática, sua paixão também estava constantemente voltada para a política e a revolução social.

Em 29 de maio de 1832, Galois escreveu ao amigo Auguste Chevalier uma carta que resumia resultados matemáticos. A carta contém uma frase com o sentido de “não tenho tempo”, mas ela não é uma anotação à margem sobre prever a própria morte: aparece num trecho sobre outra área de pesquisa, no qual Galois diz que lhe falta tempo e que suas ideias ainda não estão desenvolvidas. É possível ler [o texto da carta](https://fr.wikisource.org/wiki/%C5%92uvres_math%C3%A9matiques/6). Os relatos sobre as circunstâncias do duelo divergem, e os documentos preservados não permitem afirmar um motivo definido.

Galois foi atingido no abdômen no duelo de 30 de maio e morreu no dia seguinte, 31 de maio, aos 20 anos. Depois de sua morte, Joseph [Liouville](https://kenji.blog/pt/p/liouville/) estudou e editou seus escritos, que publicou em uma revista de matemática em 1846. Assim, o trabalho de Galois passou a ser conhecido por mais matemáticos. A [biografia da MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Galois/) também registra essa publicação.

# 5. O Impacto da [Teoria de Galois](https://kenji.blog/pt/p/galois-theory/) na Matemática Moderna

As sementes abstratas de "grupo" e "extensão de corpos" que [Galois](https://kenji.blog/pt/p/galois/) plantou transformaram grandemente a matemática subsequente.
A [Teoria de Galois](https://kenji.blog/pt/p/galois-theory/) contribuiu significativamente para o desenvolvimento da **álgebra abstrata** moderna por meio de conceitos como grupos e extensões de corpos. Estabeleceu-se a abordagem de encontrar e estudar as estruturas não apenas em conjuntos de números, mas em coleções de qualquer objeto, como polinômios, matrizes ou funções.

Além disso, a ideia de entender a simetria como um grupo desempenha um papel fundamental em uma ampla gama de campos, não apenas na matemática, mas também na física, na química e na ciência da informação.
Por exemplo, o Modelo Padrão da física de partículas se baseia na teoria dos grupos contínuos chamados grupos de Lie. A criptografia relacionada à segurança das comunicações e os códigos de correção de erros (como os códigos Reed–Solomon usados em CDs, DVDs e códigos QR) utilizam a matemática dos corpos finitos. Esses temas se relacionam à teoria dos corpos finitos, mas não é preciso descrevê-los todos como aplicações diretas da própria Teoria de Galois.

# 6. Resumo e Perspectivas

A [Teoria de Galois](https://kenji.blog/pt/p/galois-theory/) nos ensina que, por trás de equações que parecem apenas sequências complexas de fórmulas matemáticas, esconde-se uma bela estrutura geométrica chamada simetria.
O fato de uma teoria nascida para mostrar o resultado "negativo" de que as equações do 5º grau não podem ser resolvidas ter se tornado uma luz gigantesca que iluminou toda a matemática moderna e abriu um mundo matemático inteiramente novo pode ser considerado o maior paradoxo e milagre na história da ciência.

A jornada para explorar a beleza da simetria oculta nas equações começou com [Galois](https://kenji.blog/pt/p/galois/) e continua até as matemáticas de ponta atuais (como o Programa de Langlands). O insight que [Galois](https://kenji.blog/pt/p/galois/) deixou em sua curta vida, quase 200 anos depois, ainda continua a nos dar inspiração infinita.
