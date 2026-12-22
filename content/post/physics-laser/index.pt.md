---
title: "Física: Como Funciona o Laser - Emissão Estimulada, Inversão de População e Amplificação Óptica"
description: "Compreenda a física quântica do laser: os três processos radiativos de Einstein, inversão de população, ressonadores ópticos, equações de taxa e pulsos ultracurtos."
slug: "physics-laser"
date: "2026-09-24T19:44:38+09:00"
image: "eyecatch.jpg"
draft: false
categories: ["physics", "science"]
tags: ["laser", "optics", "quantum"]
---

# Física: Como Funciona o Laser - Emissão Estimulada, Inversão de População e Amplificação Óptica

Os lasers são usados em muitas áreas, como comunicações por fibra óptica, leitura de códigos de barras, medicina, processamento de materiais e LiDAR.

“LASER” é o acrônimo de “Light Amplification by Stimulated Emission of Radiation” (amplificação da luz por emissão estimulada de radiação).

Este artigo explica três componentes básicos do funcionamento do laser: emissão estimulada, inversão de população e ressonador óptico.

## 1. Luz e Átomos: Absorção, Emissão Espontânea e Emissão Estimulada

Em um artigo de 1917, Albert Einstein tratou da interação entre radiação e matéria e introduziu coeficientes para absorção, emissão espontânea e emissão estimulada ([artigo](https://www.rle.mit.edu/cua_pub/8.421_S16/Papers/Einstein%201917.pdf)). Distinguir esses processos é importante para entender os lasers.

### Absorção
Quando um átomo está em um estado de energia mais baixo ($E_1$), ele pode absorver luz cuja energia corresponde à diferença de transição $h\nu=E_2-E_1$ e passar ao estado mais alto ($E_2$). Aqui, $h$ é a constante de Planck e $\nu$ é a frequência da luz.

### Emissão espontânea
Um átomo excitado pode passar probabilisticamente para um estado de energia mais baixo sem ser estimulado por um campo de luz externo e emitir luz com energia correspondente à diferença entre os níveis. Essa emissão não fica sincronizada em fase com um campo incidente; suas distribuições angular e de polarização dependem da transição e do ambiente. A emissão espontânea participa da fluorescência, mas a luz solar é radiação térmica de matéria quente e não se explica simplesmente como emissão espontânea de átomos isolados.

### Emissão estimulada
A emissão estimulada é central para o funcionamento do laser. Quando uma luz em ressonância com a energia de transição $h\nu=E_2-E_1$ interage com um átomo no estado excitado $E_2$, o átomo pode passar ao estado de menor energia $E_1$ e emitir luz. Na descrição quântica, essa emissão se soma ao mesmo modo óptico do campo estimulante e aumenta a ocupação de fótons desse modo. A relação de fase, a direção de propagação e a polarização dependem do modo do campo e da transição. Esse processo permite a amplificação óptica.

```mermaid
flowchart TD
    A["Átomo em estado excitado"] --> B["Luz incidente em um modo óptico"]
    B --> C["A emissão estimulada acrescenta luz ao mesmo modo"]
    C --> D["Esse modo óptico é amplificado"]
```

## 2. Inversão de População: Condição para Ganho Óptico Líquido

Para que um meio laser produza ganho óptico líquido, a emissão estimulada deve superar a absorção na transição utilizada. No equilíbrio térmico, a distribuição de Boltzmann normalmente deixa o nível de energia mais baixo mais populado, de modo que a absorção predomina. Em um modelo simples de dois níveis com degenerescências iguais, a inversão é representada por uma população maior no nível superior que no inferior, $N_2>N_1$. Em lasers reais, a degenerescência dos níveis e a intensidade das transições também importam; a condição relevante é haver ganho líquido na transição laser.

### Excitação (bombeamento)
Para criar a inversão, é preciso fornecer energia externa ao meio e afastá-lo do equilíbrio térmico. Isso é chamado bombeamento. Os métodos incluem bombeamento óptico com uma lâmpada ou outro laser, bombeamento elétrico por descarga ou injeção de corrente e bombeamento químico que utiliza a energia de uma reação química.

### Sistemas de três e quatro níveis
O laser de rubi é um exemplo típico de sistema de três níveis. Os átomos são bombeados do estado fundamental para um nível mais alto e depois relaxam rapidamente para um nível laser superior metaestável. A transição laser os leva de volta ao estado fundamental. Como o nível laser inferior é o estado fundamental, é necessário bombear uma grande fração dos átomos para obter a inversão.

O laser Nd:YAG é um exemplo típico de sistema de quatro níveis. Os átomos bombeados relaxam para o nível laser superior e, após a transição laser, deixam rapidamente o nível laser inferior em direção ao estado fundamental. Como esse nível inferior permanece pouco povoado, a inversão costuma ser mais fácil de obter do que em um sistema de três níveis. O laser de hélio-neônio também é multinível, mas envolve transferência de energia por colisões do hélio excitado para o neônio; não é descrito corretamente como um bombeamento direto simples do neônio.

Para exemplos de diagramas de níveis de energia, consulte as [notas de aula de óptica laser da Universidade do Arizona](https://wp.optics.arizona.edu/opti544/wp-content/uploads/sites/54/2021/03/OPTI-544-Lecture-Posted-03222021.pdf).

## 3. O Ressonador Óptico: Realimentação e Oscilação Laser

Com inversão de população, um meio de ganho pode amplificar um modo óptico selecionado. Para manter a oscilação, é necessária uma realimentação que devolva luz ao meio de ganho. Muitos lasers usam um ressonador óptico formado por dois espelhos ao redor do meio, embora existam outros projetos, como ressonadores em anel. Um espelho reflete a maior parte da luz; o acoplador de saída transmite uma fração determinada pelo projeto. Não há uma porcentagem fixa de reflexão ou transmissão válida para todos os lasers.

1. O bombeamento cria a inversão de população, enquanto a emissão espontânea e outras fontes fornecem luz inicial nos modos do ressonador.
2. A luz que percorre os modos sustentados pelo ressonador é amplificada ao atravessar o meio de ganho.
3. O ressonador devolve parte da luz ao meio. A oscilação começa quando o ganho em uma volta completa pode compensar as perdas; parte da luz então sai pelo acoplador de saída.
4. Um laser real tem largura de linha e coerência finitas, que dependem do ressonador, do meio de ganho, das perdas e do ruído. Lasers podem operar continuamente ou em pulsos.

### Limiar de Oscilação e Equações de Taxa

O limiar laser é a condição em que o ganho em uma volta completa do ressonador compensa as perdas. A evolução temporal das populações e do campo óptico costuma ser descrita por equações de taxa acopladas, incluindo as populações dos níveis e o número de fótons dentro do ressonador. Como exemplo limitado, um modelo simples de dois níveis com degenerescências iguais pode usar a equação a seguir para a densidade populacional do nível superior:

$$
\frac{dN_2}{dt}=R-\frac{N_2}{\tau}-B\rho(\nu)(N_2-N_1)
$$

Aqui, $N_2,N_1$ são as densidades populacionais dos níveis, $R$ é a taxa de bombeamento por unidade de volume, $\tau$ é o tempo de vida da emissão espontânea, $B$ é o coeficiente de Einstein para transições estimuladas e $\rho(\nu)$ é a densidade de energia da radiação próxima da frequência $\nu$. Esta equação isolada descreve apenas a variação da população do nível superior. Para calcular a saída, a partida ou as oscilações de relaxação, é necessário um modelo acoplado mais completo, que inclua o nível inferior, o campo intracavidade e as perdas do ressonador.

## 4. Propriedades Comuns da Radiação Laser

A oscilação laser resulta do ganho óptico por emissão estimulada e da realimentação de uma cavidade ressonante. As propriedades observadas dependem do meio de ganho, da cavidade e das condições de operação. Os pontos abaixo são tendências gerais, não propriedades ideais alcançadas perfeitamente por todo laser.

1. **Largura espectral estreita**: Muitos lasers têm espectro mais estreito que fontes de banda larga porque a cavidade seleciona as frequências amplificadas. A largura de linha real depende do laser e de suas condições de operação; a luz laser não é perfeitamente monocromática.
2. **Direcionalidade**: A cavidade favorece a luz que se propaga em direções selecionadas, portanto a saída costuma formar um feixe relativamente estreito. Ainda assim, o feixe diverge por um ângulo finito, que depende do projeto e do comprimento de onda.
3. **Coerência**: A emissão estimulada amplifica a luz em um modo óptico que mantém uma relação de fase com o campo estimulante. Em um laser real, a correlação de fase é limitada no tempo e no espaço e sofre influência da largura de linha e do ruído.
4. **Alta intensidade**: Concentrar potência óptica suficiente em uma área pequena pode produzir alta intensidade. O valor depende da potência de saída, do tamanho do foco, da duração do pulso e de outras condições; não é igual para todos os lasers.

Para uma introdução à oscilação e à direcionalidade dos lasers, consulte a [OpenStax](https://openstax.org/books/university-physics-volume-3/pages/8-6-lasers) e a [Cambridge University Press](https://www.cambridge.org/core/books/abs/principles-of-photonics/laser-oscillation/EAE57C0DF25BCAC5FD21ECF4984F72C9).

## 5. Arquiteturas Modernas e Fronteiras Tecnológicas

Os sistemas laser usam diferentes meios de ganho e arquiteturas.

- **Lasers semicondutores (diodos laser)** são compactos e amplamente usados em comunicações ópticas e em aparelhos de CD, DVD e Blu-ray.
- **Lasers de estado sólido**, como Nd:YAG e titânio-safira, usam um cristal ou vidro como meio de ganho. Conforme o projeto, são empregados no processamento de materiais, na medicina e na pesquisa.
- **Lasers de fibra** usam fibra óptica dopada com elementos de terras raras como meio de ganho. Podem oferecer alta potência média e boa qualidade de feixe e são usados, entre outras aplicações, no processamento industrial de materiais.

O travamento de modos sincroniza as fases de vários modos longitudinais da cavidade e é usado com frequência para produzir pulsos ultracurtos, sobretudo na faixa de femtossegundos ($10^{-15}$ s). Pulsos de attossegundos ($10^{-18}$ s) são produzidos por métodos como a geração de harmônicos de alta ordem, cujas componentes coerentes se combinam para formar um pulso ultracurto. O Nobel de Física de 2023 reconheceu métodos experimentais para gerar pulsos de luz de attossegundos e estudar a dinâmica dos elétrons na matéria ([Nobel Prize](https://www.nobelprize.org/uploads/2023/10/advanced-physicsprize2023-2.pdf)).

Exemplos são apresentados pela [Cambridge University Press sobre lasers semicondutores](https://www.cambridge.org/core/books/abs/lasers-and-electrooptics/semiconductor-lasers/EAA0554B0EF2F6C4607891E1A8FB8D95), no [manual de segurança laser da Universidade de Boston](https://www.bu.edu/research/files/2017/03/BU-BMC-Laser-Safety-Manual-Rev3-V3-2016-10-13-reformat-FINAL1.pdf) e na explicação do [Lawrence Livermore National Laboratory sobre lasers de fibra](https://lmf.llnl.gov/science/expanding-photonics-frontiers/fiber-lasers).

## Conclusão

Em 1917, a teoria quântica da radiação de Einstein tratou da emissão estimulada, um processo usado posteriormente nos lasers. Em maio de 1960, Theodore Maiman e seus colegas demonstraram o primeiro laser funcional, usando rubi como meio de ganho. Os lasers combinam ganho óptico, inversão de população e realimentação; suas propriedades dependem do projeto. Hoje são usados em comunicações, medição, pesquisa, fabricação e medicina ([artigo de Einstein de 1917](https://www.rle.mit.edu/cua_pub/8.421_S16/Papers/Einstein%201917.pdf); [história do primeiro laser pela HRL Laboratories](https://www.hrl.com/lasers/lsr_laser.html)).
