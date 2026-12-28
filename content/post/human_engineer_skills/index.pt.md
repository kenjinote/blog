---
title: "Habilidades de engenheiro 'exclusivas dos humanos' necessárias na era em que a IA escreve código"
slug: "human-engineer-skills-ai-era"
date: "2026-09-12T12:00:00+09:00"
image: "img/eyecatch.jpg"
math: true
mermaid: true
categories: ["career", "ai", "software-engineering"]
tags: ["Generative AI", "DDD", "Architecture", "Future of Work"]
---

# Habilidades de engenheiro "exclusivas dos humanos" necessárias na era em que a IA escreve código

Nos últimos anos, com a rápida evolução da IA Generativa e dos Grandes Modelos de Linguagem ([LLM](https://kenji.blog/pt/p/large-language-models-llm-transformer-prompt-engineering/)), o cenário da engenharia de software mudou drasticamente. O GitHub Copilot e vários assistentes de codificação de IA passaram a ser usados diariamente, e o fenômeno de "se você der instruções em linguagem natural, a IA gerará código instantaneamente" não é mais uma ficção científica do futuro, mas a realidade de hoje.

Nessa era, é natural que muitos engenheiros se sintam ansiosos, pensando: "Meu trabalho será roubado pela IA?". Certamente, o "simples ato de codificar (Typing Code)", como criar boilerplate para aplicações CRUD de rotina, implementar algoritmos simples ou chamar APIs de bibliotecas conhecidas, está se tornando comoditizado rapidamente.

No entanto, a essência da engenharia de software não é "digitar código". É resolver problemas de negócios por meio da tecnologia e construir sistemas escaláveis e de fácil manutenção. Neste artigo, exploraremos as "habilidades de engenheiro exclusivas dos humanos" cujo valor aumenta justamente na era em que a IA escreve código, aprofundando de forma muito detalhada e técnica a partir de perspectivas como os limites dos LLMs, Design Orientado a Domínio (DDD), arquitetura de sistemas e depuração de [sistemas distribuídos](/pt/p/cap-theorem-distributed-systems-tradeoff/).

---

## 1. Compreendendo as limitações estruturais dos Grandes Modelos de Linguagem (LLM)

Para avaliar corretamente as capacidades da IA e determinar em quais áreas os humanos devem demonstrar seu valor, primeiro precisamos entender as limitações estruturais da IA (especialmente dos LLMs) sob uma perspectiva matemática e arquitetônica.

### 1.1 Limites de complexidade computacional e de contexto na arquitetura [Transformer](https://kenji.blog/pt/p/large-language-models-llm-transformer-prompt-engineering/)

A maior parte dos LLMs atuais baseia-se na arquitetura "Transformer" introduzida pelo Google em 2017. O núcleo do Transformer está no "Mecanismo de Autoatenção (Self-Attention Mechanism)". Esse mecanismo calcula o grau de relação entre cada token em uma sequência de entrada e todos os outros tokens.

A fórmula de cálculo para esta atenção é expressa da seguinte forma:

$$ \text{Attention}(Q, K, V) = \text{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V $$

Aqui, $Q$ (Query), $K$ (Key) e $V$ (Value) são transformações lineares da sequência de entrada, e $d_k$ é a dimensão da chave.
Na autoatenção densa padrão, a multiplicação $QK^T$ exige trabalho aritmético da ordem de $O(N^2 \cdot d)$. Materializar a matriz completa de pontuações de atenção $N \times N$ pode exigir memória da ordem de $O(N^2)$. O uso de memória depende da implementação; alguns algoritmos evitam armazenar toda a matriz.

$$ \text{Complexity} = O(N^2 \cdot d) $$

[FlashAttention](https://arxiv.org/abs/2205.14135) usa blocos para reduzir a movimentação de dados entre níveis de memória da GPU, embora o cálculo da atenção densa continue quadrático em relação ao comprimento da sequência. Sparse Attention pode reduzir o trabalho ao limitar as interações. [Mamba](https://arxiv.org/abs/2312.00752) é uma arquitetura distinta de espaço de estados seletivo, com escalonamento linear em relação ao comprimento da sequência na implementação estudada no artigo; a comparação depende da tarefa e dos recursos.

Alguns testes de recuperação e perguntas e respostas com contextos longos mostram que o desempenho de certos modelos depende da posição da informação: pode ser maior quando ela está no início ou no fim e menor quando está no meio ([estudo Lost in the Middle](https://aclanthology.org/2024.tacl-1.9/)). Isso não significa que todo modelo ignore informações intermediárias em todas as tarefas.

### 1.2 Características dos modelos generativos probabilísticos e as "Alucinações"

Modelos de linguagem grandes autorregressivos estimam uma distribuição de probabilidade para o próximo token com base no contexto anterior. O método de decodificação determina se o token mais provável é escolhido ou se um token é amostrado; portanto, o token de maior probabilidade nem sempre é a saída.

$$ P(w_t | w_{1:t-1}) = \text{softmax}(W \cdot h_t) $$

Os modelos aprendem padrões e representações a partir dos dados de treinamento, mas isso não garante que toda resposta seja verdadeira nem fundamentada em informações confiáveis e atuais. Eles podem gerar texto ou código aparentemente plausível, mas falso; isso costuma ser chamado de alucinação. As causas não se limitam à coocorrência de palavras: dados, contexto, decodificação e avaliação também podem influenciar.
Exemplos incluem chamar uma função inexistente de uma biblioteca ou passar tipos incompatíveis. Essas saídas devem ser verificadas com documentação e testes; não são uma consequência inevitável de um único mecanismo de geração.

### 1.3 A falta de ancoragem no mundo real (Grounding)

A IA não recebe automaticamente as restrições físicas nem informações específicas do negócio e do ambiente. Por exemplo, não é possível avaliar com confiança o efeito da latência de pagamentos nas conversões ou de um processamento em lote noturno de um banco de dados legado nas transações sem medições confiáveis e contexto operacional.

A IA pode ajudar tanto na geração de código quanto em tarefas de projeto de sistemas. Sua utilidade depende do contexto, das ferramentas e do fluxo de trabalho disponíveis. Quando os requisitos são ambíguos ou sujeitos a restrições de negócio e operação, os engenheiros ainda precisam esclarecê-los, validar as propostas e assumir a responsabilidade pelas decisões.

---

## 2. Habilidade humana ①: Extrair o "verdadeiro problema" a partir de requisitos ambíguos

O maior desafio no desenvolvimento de software não é o ato de escrever o código em si.
Frederick Brooks, autor do clássico da engenharia de software "O Mítico Homem-Mês", afirma:

> "The hardest single part of building a software system is deciding precisely what to build."
> (A parte mais difícil na construção de um sistema de software é decidir precisamente o que construir.)

Na maioria das vezes, os stakeholders não técnicos (diretoria, vendas, clientes) não conseguem verbalizar o que realmente precisam. Exigências extremamente ambíguas e contraditórias como "Quero que você construa um sistema usando IA para aumentar as vendas" ou "Quero uma tela onde tudo é automatizado apertando um único botão" chegam todos os dias.

Mesmo se você colocar no prompt da IA "Escreva o código de um sistema que aumente as vendas", nenhum sistema útil será produzido. O processo exigido dos engenheiros é o seguinte:

1. **Aprofundamento no Domínio**: Extrair os "verdadeiros problemas de negócios" por trás das palavras dos stakeholders através do diálogo.
2. **Definição do escopo dos requisitos**: Ponderar a viabilidade técnica e o custo (ROI) para decidir o que "não fazer".
3. **Formalização das especificações**: Converter exigências ambíguas em restrições lógicas claras que a IA possa entender (prompts ou diagramas de arquitetura).

A comunicação com as partes interessadas e a compreensão do contexto delas continuam importantes. Ferramentas de IA podem resumir informações e elaborar perguntas, mas os requisitos ainda precisam ser validados e as decisões tomadas com as pessoas responsáveis.

## 3. Habilidade humana ②: Design Orientado a Domínio (DDD) e Modelagem

Domain-Driven Design (DDD) é uma abordagem de modelagem de software que pode ajudar quando regras de domínio ou limites entre equipes são complexos. Limites claros podem organizar requisitos para ferramentas de IA, mas não garantem código correto.

### 3.1 Estabelecimento de uma Linguagem Ubíqua (Ubiquitous Language)

Diferenças no significado de termos entre as partes interessadas podem gerar requisitos conflitantes, seja a implementação feita por uma pessoa ou por uma ferramenta de IA. Por exemplo, “usuário” pode significar um cliente potencial para marketing e uma conta contratada para o suporte.

No DDD, a linguagem ubíqua é definida em colaboração dentro de cada contexto delimitado. Um vocabulário único para todo o sistema nem sempre é adequado quando os termos do domínio variam conforme o contexto. Os termos devem ser documentados e usados de modo consistente nos modelos, no código e nas instruções dadas às ferramentas de IA.

### 3.2 Design de Contextos Delimitados (Bounded Context)

Representar um sistema grande com um único modelo pode ficar difícil quando as regras do domínio diferem. O DDD separa os modelos em contextos delimitados com fronteiras explícitas. Por exemplo, “Produto” pode ter atributos e comportamentos diferentes no catálogo e na gestão de estoque.

Limites e requisitos claros podem fornecer à ferramenta de IA um contexto mais restrito e pertinente, mas não tornam o código gerado correto por si só. Testes, revisão de projeto e validação dos requisitos de negócio continuam necessários.

```mermaid
flowchart TD
    A["Requisitos de negócios e Demandas dos stakeholders"] --> B["Design Orientado a Domínio (Papel humano)"]
    B --> C["Definição de Contextos Delimitados"]
    B --> D["Estabelecimento da Linguagem Ubíqua"]
    C --> E["Entrada de prompt para IA e geração de código"]
    D --> E
    E --> F["Revisão de código e validação de arquitetura"]
    F --> G["Implantação de sistema e monitoramento de operações"]
    
    style B fill:#f9f,stroke:#333,stroke-width:2px
    style C fill:#f9f,stroke:#333,stroke-width:2px
    style D fill:#f9f,stroke:#333,stroke-width:2px
```

Limitar uma tarefa de IA a um contexto delimitado com requisitos claros pode ser útil em certos trabalhos. A abordagem deve se adequar ao sistema e à equipe, e os resultados precisam ser revisados; não é uma regra universal para todo desenvolvimento de software.

---

Projetar sistemas distribuídos exige considerar as interações entre falhas parciais, partições, novas tentativas e consistência de dados. Ferramentas de IA podem auxiliar na análise e implementação, mas os resultados ainda precisam ser verificados em relação aos requisitos do sistema.

### 4.1 O Teorema CAP e a avaliação de trade-offs

O teorema CAP não significa que um sistema possa sempre escolher quaisquer duas entre três propriedades. Na formalização de Gilbert e Lynch, durante uma partição de rede um serviço não pode garantir simultaneamente consistência linearizável e disponibilidade. Aqui, disponibilidade significa que toda solicitação a um nó que não falhou recebe uma resposta. Tolerância a partições descreve o comportamento quando a comunicação entre grupos de nós sofre atrasos ou perdas.

- **Consistency (consistência)**: leituras e gravações equivalem a uma única execução sequencial válida (linearizabilidade)
- **Availability (disponibilidade)**: solicitações a nós que não falharam recebem resposta durante a partição
- **Partition Tolerance (tolerância a partições)**: o sistema tem comportamento definido mesmo quando a comunicação entre nós é dividida, atrasada ou perdida

A IA pode ajudar a comparar opções e explicitar riscos, mas escolher quais riscos são aceitáveis requer critérios de negócio claros e uma pessoa responsável. As ferramentas devem apoiar essa decisão, sem substituir a revisão nem a responsabilização.

### 4.2 Comunicação Assíncrona e Consistência Eventual ([Eventual Consistency](https://kenji.blog/pt/p/cap-theorem-distributed-systems-tradeoff/))

Sistemas distribuídos podem usar comunicação síncrona de solicitação e resposta, como REST, ou eventos assíncronos por filas de mensagens. O crescimento do sistema não exige, por si só, a mudança para comunicação assíncrona; a escolha depende da latência, do comportamento em falhas, de novas tentativas, da ordenação e do custo operacional.
Sistemas assíncronos talvez precisem lidar com consistência eventual entre serviços. Padrões como Saga e CQRS podem ajudar em problemas específicos, mas aumentam a complexidade e devem ser adotados quando houver necessidade clara.

```mermaid
flowchart LR
    Client["Cliente"] --> API["API Gateway"]
    API --> Order["Serviço de Pedidos (Contexto)"]
    Order -. Evento Assíncrono (Kafka) .-> Inventory["Serviço de Estoque"]
    Order -. Evento Assíncrono (Kafka) .-> Payment["Serviço de Pagamento"]
    
    Inventory --> DB1["DB de Estoque"]
    Payment --> DB2["DB de Pagamento"]
    Order --> DB3["DB de Pedidos"]
```

Este é um exemplo simplificado de decomposição orientada a eventos. Garantias de entrega, tratamento de duplicatas, ordenação, consistência entre gravações no banco de dados e publicação de eventos, além de ações compensatórias, exigem um projeto separado.

---

## 5. Habilidade humana ④: Depuração e Resolução de Problemas em Sistemas Complexos

À medida que aumenta o volume de código gerado por IA, pode ficar mais difícil compreender e revisar cada mudança, dependendo dos processos de desenvolvimento e da complexidade do sistema. Investigar e resolver incidentes faz parte do trabalho de engenharia: engenheiros ajudam a delimitar causas, avaliar impactos e escolher uma resposta.

### 5.1 Design de Observabilidade (Observability)

Em um ambiente de microsserviços, uma solicitação pode atravessar vários serviços; por isso, logs isolados talvez não expliquem atrasos ou falhas. Identificadores de correlação e traces distribuídos ajudam a relacionar eventos entre serviços.
Logs, métricas e traces costumam ser descritos como três sinais comuns de observabilidade, não como uma lista exaustiva. OpenTelemetry ajuda a gerar, coletar e exportar telemetria; outras ferramentas fazem o armazenamento e a visualização. A instrumentação deve atender às perguntas operacionais e considerar privacidade e custo.

### 5.2 Bugs Dependentes de Ambiente e Engenharia do Caos

A análise estática, sozinha, pode não revelar esses problemas em tempo de execução; telemetria operacional e testes reproduzíveis ou de carga também são importantes.

A engenharia do caos define indicadores mensuráveis do comportamento normal, introduz perturbações controladas —como falhas ou latência— e compara o comportamento observado com uma hipótese para revelar fragilidades. Os experimentos devem ser monitorados e ter o raio de impacto limitado ([princípios](https://principlesofchaos.org/)).

Com ferramentas adequadas e permissões bem delimitadas, um agente de IA pode ajudar a analisar telemetria ou executar diagnósticos restritos. O acesso à produção deve seguir o princípio do menor privilégio, exigir aprovação humana e ser auditável.
Conhecimentos de baixo nível e investigação orientada por hipóteses podem ajudar em alguns incidentes, mas a especialização necessária depende do sistema e do tipo de falha.

---

## 6. A Função de Valor e a Alocação de Tempo do Engenheiro na Era da IA

O valor de um engenheiro e a distribuição do seu tempo na era da IA não podem ser representados por uma fórmula universal nem por percentuais fixos. Isso varia conforme o papel, o trabalho, as ferramentas e as práticas da organização. O importante é combinar conhecimento do domínio, esclarecimento de requisitos, projeto, implementação e verificação, mantendo a responsabilidade pelos resultados que recebem ajuda de ferramentas de IA.

Se tarefas repetitivas de programação exigirem menos tempo, pode sobrar mais tempo para requisitos, projeto, revisão de código, verificações de segurança e operação. Não há percentuais padrão para essa mudança; cada organização e projeto precisa medir o próprio trabalho.

## 7. Conclusão: Navegar pela onda em vez de rejeitar a evolução

O efeito do código gerado por IA varia conforme o papel, as ferramentas e as práticas de trabalho. Essas ferramentas podem acelerar algumas tarefas de implementação, mas não eliminam a necessidade de entender problemas, esclarecer requisitos, projetar sistemas, verificar o código e operar sistemas com segurança. Use a IA como apoio e meça seu impacto em cada equipe e projeto, sem presumir um ganho fixo de produtividade.

Conhecimento do domínio, projeto, testes, revisão e operação continuam sendo habilidades práticas. O desenvolvimento profissional combina essas habilidades com novas ferramentas, verifica os resultados e assume responsabilidade por eles.

