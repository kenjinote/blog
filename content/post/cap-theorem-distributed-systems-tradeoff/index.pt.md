---
title: "Teorema CAP e Sistemas Distribuídos (Trade-off de Consistência, Disponibilidade e Tolerância à Partição)"
description: "A regra absoluta 'Teorema CAP' em arquitetura de sistemas distribuídos e o compromisso de arquitetura adotado pelos bancos de dados modernos."
slug: "cap-theorem-distributed-systems-tradeoff"
date: "2026-09-22T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
    - "architecture"
    - "database"
tags:
    - "cap-theorem"
    - "distributed-systems"
    - "consistency"
    - "availability"

---

# Teorema CAP e Sistemas Distribuídos (Trade-off de Consistência, Disponibilidade e Tolerância à Partição)

Em serviços web e aplicativos corporativos modernos, os **sistemas distribuídos** (Distributed Systems) tornaram-se elementos essenciais. Para lidar com um tráfego enorme ou com dados que não podem ser processados por um único servidor, ou para evitar a interrupção do serviço devido a falha do servidor, vários nós (servidores) são coordenados para operar como um único sistema.

No entanto, há uma lei absoluta inevitável ao projetar sistemas distribuídos. É o **Teorema CAP** (CAP Theorem). Este artigo fornece uma explicação muito detalhada e abrangente do Teorema CAP, que forma a base do projeto de sistemas distribuídos, a partir de sua definição, fundamentação matemática e lógica, as abordagens de cada produto de banco de dados e o **Teorema PACELC** , que é o compromisso no mundo real.

## 1. História e Contexto do Teorema CAP

O Teorema CAP foi proposto no ano 2000 na conferência ACM PODC (Principles of Distributed Computing) pelo cientista da computação da Universidade da Califórnia, Berkeley, Eric Brewer. Inicialmente, foi apresentado como uma conjetura (Conjecture) baseada na observação, mas em 2002, foi provado matematicamente por Seth Gilbert e Nancy Lynch do Instituto de Tecnologia de Massachusetts (MIT), e oficialmente estabelecido como um "Teorema (Theorem)".

O contexto no qual Brewer propôs este teorema foi a propagação explosiva da internet desde o final dos anos 1990. Os arquitetos da época tentaram manter as **propriedades [ACID](https://kenji.blog/pt/p/rdbms-transaction-acid-isolation-level-lock/)** (Atomicidade, Consistência, Isolamento, Durabilidade) possuídas pelos bancos de dados relacionais tradicionais operando em um único nó ([RDBMS](https://kenji.blog/pt/p/rdbms-transaction-acid-isolation-level-lock/)) num ambiente distribuído. No entanto, tornou-se claro que em um ambiente onde os nós estão geograficamente dispersos e ocorrem diariamente atrasos de rede e falhas, é quase impossível dimensionar o sistema mantendo completamente as propriedades ACID.

O Teorema CAP forneceu um suporte teórico para a realidade de que "não se pode tornar tudo perfeito" num sistema distribuído, e se tornou uma diretriz importante forçando os projetistas de sistemas a realizar **trade-offs** (sacrificar algo para obter algo).

## 2. Definições Rigorosas dos 3 Elementos do CAP

O Teorema CAP afirma que "num sistema distribuído, no máximo duas das seguintes três garantias podem ser satisfeitas simultaneamente".

*   **C (Consistency: Consistência)**
*   **A (Availability: Disponibilidade)**
*   **P (Partition Tolerance: Tolerância à Partição)**

Primeiro, vamos verificar as definições rigorosas dessas três propriedades no contexto dos sistemas distribuídos.

### 2.1. C: Consistency (Consistência)

**Consistência** no Teorema CAP refere-se à propriedade em que "todos os clientes podem ler sempre os mesmos dados mais recentes ou receber um erro". Academicamente, é um conceito próximo à **Linearizabilidade** (Linearizability).

Num sistema distribuído, os dados são replicados para vários nós para melhorar a disponibilidade e o desempenho. Num sistema com garantia de consistência, se algum cliente tentar ler dados de qualquer nó imediatamente após uma gravação de atualização num nó ser concluída, o resultado de atualização mais recente é sempre retornado ou (se os dados mais recentes não puderem ser retornados, por exemplo, porque a sincronização não ocorreu) um erro é retornado.

Ou seja, exige-se que todo o sistema se comporte como se fosse um "único nó que contém apenas os dados mais recentes". Os clientes nunca podem ler **dados antigos (Stale Data)**.

### 2.2. A: Availability (Disponibilidade)

A **Disponibilidade** no Teorema CAP é a propriedade de que "todos os nós em operação, não defeituosos, sempre retornam uma resposta válida (resposta sem erro) dentro de um tempo razoável".

Num sistema com garantia de disponibilidade, mesmo se uma falha ocorrer em parte do sistema (nós específicos ou links de rede), desde que o cliente possa acessar os nós saudáveis sobreviventes, o sistema retornará dados (mesmo que não seja garantido que sejam os mais recentes). Para solicitações válidas de clientes, o sistema não tem permissão para retornar um erro informando "incapaz de responder devido à inconsistência interna" ou esperar um timeout infinito. Exige-se sempre retornar "alguma resposta".

### 2.3. P: Partition Tolerance (Tolerância à Partição)

A **Tolerância à Partição** no Teorema CAP é a propriedade de que "o sistema como um todo continua a operar (dentro de cada rede particionada) mesmo se a comunicação de rede entre os nós for cortada e o sistema for dividido em vários grupos de rede (partições) que não podem se comunicar".

No ambiente de rede real, a comunicação entre nós atrasa inevitavelmente ou se perde completamente devido a perda de pacotes, falhas no roteador, corte físico de cabos ou sobrecarga temporária. Por se tratar de um sistema distribuído, o particionamento da rede deve ser assumido como um **fenômeno que pode ocorrer diariamente, em vez de uma exceção**. Portanto, um sistema distribuído que abandone o P (Tolerância à Partição) e assuma que "a rede nunca irá cair" não pode existir na realidade.

## 3. Por Que Não Pode Satisfazer os 3 Simultaneamente? (Prova e Lógica)

O Teorema CAP argumenta que é logicamente impossível satisfazer C, A e P simultaneamente. Explicaremos a essência da prova de Gilbert e Lynch com um modelo lógico fácil de entender.

Imagine um sistema distribuído simples baseado num modelo de rede assíncrona, como o seguinte:
*   O sistema consiste em dois nós de dados: **Node 1** e **Node 2** .
*   No estado inicial, o valor de certa variável é `V = 0` . Ambos os nós mantêm este valor sincronizado.

Agora, suponha que ocorra uma **divisão de rede (Partition)**. O caminho de comunicação entre o Node 1 e o Node 2 é completamente cortado e eles não podem enviar ou receber mensagens um do outro (uma situação para testar a tolerância à partição P).

Durante esta divisão de rede, um cliente envia uma solicitação de atualização `V = 1` para o **Node 1** . O Node 1 recebe a solicitação e atualiza seus dados `V` para `1`. No entanto, como a rede está desconectada, o Node 1 não pode enviar uma mensagem de replicação "Atualizou V para 1" para o Node 2.

Imediatamente após isso, outro cliente envia uma solicitação de leitura `Read(V)` para o **Node 2** .

Neste momento, que atitude o sistema (Node 2) deve tomar? O projetista do sistema deve escolher uma das duas opções a seguir.

### Opção 1: Sistema CP (Priorizar a Consistência e Sacrificar a Disponibilidade)

O Node 2 não tem como saber se os dados `V = 0` que ele contém são os mais recentes no sistema como um todo (pois não pode se comunicar para perguntar ao Node 1). Se simplesmente retornar `0` aqui, ele retornará um valor mais antigo que o último valor gravado `V = 1` pelo outro cliente um pouco antes, quebrando a **Consistência (C)** do sistema.

Para manter a consistência estritamente, o Node 2 determina que "não pode responder porque não tem certeza de que seus dados estão atualizados" e deve **retornar um erro** ao cliente ou **bloquear (timeout)** a resposta até a rede recuperar.
No momento em que o erro é retornado, a **Disponibilidade (A)** é perdida, pois o sistema não conseguiu retornar uma resposta normal.

### Opção 2: Sistema AP (Priorizar a Disponibilidade e Sacrificar a Consistência)

O Node 2 não deve retornar um erro ao cliente, deve sempre retornar alguma resposta normal (para proteger a disponibilidade A). O único dado que o Node 2 pode retornar nesta situação é o valor antigo `V = 0` que possui.

Se o Node 2 retornar `0` , uma resposta normal é dada ao cliente e a **Disponibilidade (A)** é mantida. No entanto, a **Consistência (C)** do sistema é perdida porque retorna um valor antigo que contradiz o último valor `V = 1` já gravado no Node 1.

---

Como tal, num contexto em que ocorre o limitação imposta por uma partição da rede (P), verifica-se que o sistema deve, por necessidade lógica, **sacrificar a Consistência (C) ou a Disponibilidade (A)** . Este é o núcleo do Teorema CAP.

```mermaid
flowchart TD
    subgraph "Teorema CAP"
    C("Consistency\nConsistência")
    A("Availability\nDisponibilidade")
    P("Partition Tolerance\nTolerância à Partição")
    
    C ---|"CP: Em caso de partição, responde com erro e\nmantém a consistência"| P
    A ---|"AP: Em caso de partição, responde com dados antigos e\nmantém a disponibilidade"| P
    C -.-|"CA: Em ambiente distribuído\nnão pode ser construído"| A
    end
```

O termo "Sistema CA (sistema que atinge consistência e disponibilidade, mas não tem tolerância a partição)" é frequentemente usado, mas refere-se aos [RDBMS](https://kenji.blog/pt/p/rdbms-transaction-acid-isolation-level-lock/) tradicionais operando num único nó. Como não há colaboração entre nós através de uma rede, o conceito de divisão de rede nem mesmo surge em primeiro lugar. Portanto, **num verdadeiro sistema distribuído, a opção CA não existe e, na prática, é uma escolha entre CP ou AP**.

## 4. Exemplos Reais e Comportamento Detalhado de Sistemas CP e AP

Dependendo de qual característica do teorema CAP o sistema prioriza, a arquitetura do produto de banco de dados e seu comportamento num particionamento de rede variam muito. Aqui, aprofundaremos os produtos representativos de sistemas CP e AP e seus comportamentos específicos, usando diagramas de sequência.

### 4.1. Sistema CP (Consistency and Partition Tolerance)

Um sistema CP é uma arquitetura que dá **prioridade absoluta à consistência** em caso de divisão da rede e **suspende (sacrifica) parcial ou completamente a disponibilidade** do sistema para evitar o risco de inconsistência de dados (como o fenômeno "split-brain").

**Bancos de dados representativos:**
*   HBase
*   [MongoDB](https://kenji.blog/pt/p/nosql-database-selection-kvs-document-graph-wide-column/)
*   [Redis](https://kenji.blog/pt/p/nosql-database-selection-kvs-document-graph-wide-column/) Cluster (dependendo da configuração)
*   Etcd, Zookeeper (estritamente sistemas usando algoritmo de consenso distribuído)
*   Google Cloud Spanner (conforme descrito abaixo, essencialmente é um CP)

É escolhido para casos de uso em que não é aceitável tomar decisões incorretas lendo dados antigos (o que leva a perda financeira ou erros lógicos fatais), como o gerenciamento de saldos bancários, gerenciamento de estoque de sites de comércio eletrônico e sistemas de pagamento.

**Comportamento do sistema CP na divisão de rede (exemplo do MongoDB Replica Set):**

O MongoDB constrói um conjunto de réplicas que consiste num **nó primário (Primary)** e vários **nós secundários (Secondary)**. Por padrão, todas as gravações e leituras são direcionadas ao nó primário para manter a consistência.

```mermaid
sequenceDiagram
    participant Client
    participant Primary as "Primary Node (A)"
    participant Secondary as "Secondary Node (B)"
    
    Note over Primary, Secondary: "Operação normal (No Partition)"
    Client->>Primary: "Write("V=1")"
    Primary->>Secondary: "Replicate("V=1")"
    Secondary-->>Primary: "Ack"
    Primary-->>Client: "Success (Write Confirm)"
    Client->>Primary: "Read()"
    Primary-->>Client: "V=1"

    Note over Primary, Secondary: "Ocorre divisão de rede! (Node A e Node B não conseguem se comunicar)"
    
    %% "Supondo que Node A foi deixado numa partição minoritária (Minority)"
    Note over Primary: "O Primário("A") detecta que não pode se comunicar<br/>com a maioria dos outros nós"
    Note over Primary: "O Primário("A") se rebaixa voluntariamente<br/>para secundário (Step Down)"
    
    Client->>Primary: "Write("V=2")"
    Primary-->>Client: "Error (Not Primary) - Diminuição da disponibilidade"
    
    Client->>Secondary: "Read()"
    Note over Secondary: "Devido à configuração de Read Concern,<br/>não retorna dados sem consenso da maioria"
    Secondary-->>Client: "Error / Timeout - Diminuição da disponibilidade"
```

Suponha que ocorra uma partição de rede e um cluster de 5 nós seja particionado num grupo de "2 nós (incluindo o primário atual)" e num de "3 nós". Nesse momento, o grupo de 2 nós onde existe o primário atual perdeu a maioria (Majority).
Para evitar inconsistência de dados, o [MongoDB](https://kenji.blog/pt/p/nosql-database-selection-kvs-document-graph-wide-column/), sendo um sistema CP, rebaixa (Step Down) automaticamente o nó primário deixado no grupo minoritário para nó secundário. Então, um novo algoritmo de eleição de líder (como o Raft) é executado entre o grupo de 3 nós com maioria e um novo primário é escolhido.
Durante os vários a dezenas de segundos em que a eleição deste líder está a ocorrer, ou para um grupo minoritário onde a partição não é resolvida, as gravações no sistema (e as leituras, dependendo da configuração) resultarão em um erro, reduzindo a **disponibilidade**. Contudo, isso evita que existam dois primários que aceitam gravações diferentes ao mesmo tempo, mantendo uma **consistência** robusta.

### 4.2. Sistema AP (Availability and Partition Tolerance)

Um sistema AP é uma arquitetura que coloca a **disponibilidade como prioridade máxima** mesmo em caso de divisão de rede, e sempre continua a fornecer acesso (leitura/gravação) ao sistema. O custo é que, temporariamente, ocorre uma situação em que os dados não estão sincronizados entre os nós (leitura de dados antigos ou conflitos de atualização), **sacrificando a consistência** .

**Bancos de dados representativos:**
*   Apache [Cassandra](https://kenji.blog/pt/p/nosql-database-selection-kvs-document-graph-wide-column/)
*   Amazon DynamoDB
*   Riak
*   Couchbase

Escolhido em casos de uso em que "basta a tela ser exibida o mais rápido possível (sem travamentos), mesmo que não sejam os dados mais recentes", algo fundamental para os negócios, como exibição da linha do tempo no SNS, coleta de logs de comportamento do usuário ou avaliações e recomendações de produtos num site de compras.

**Comportamento do sistema AP na divisão de rede (exemplo do Cassandra):**

O Cassandra usa uma **arquitetura Leaderless (sem mestre)** sem líder específico (Master). Todos os nós dispostos em um anel aceitam as requisições de leitura e gravação igualmente.

```mermaid
sequenceDiagram
    participant Client
    participant NodeA as "Node A"
    participant NodeB as "Node B"
    
    Note over NodeA, NodeB: "Ocorre divisão de rede! (Não conseguem se comunicar)"
    
    Client->>NodeA: "Write("V=1")"
    Note over NodeA: "Escreve no seu próprio armazenamento (local)"
    NodeA-xNodeB: "Replicate (Fail)"
    Note over NodeA: "Mantém os dados destinados a B localmente<br/>como uma dica (Hinted Handoff)"
    NodeA-->>Client: "Success (Mantém disponibilidade)"
    
    Client->>NodeB: "Read()"
    Note over NodeB: "Não conhece a gravação mais recente (V=1)"
    NodeB-->>Client: "V=0 (Retorna dados antigos = Sacrifica consistência)"
    
    Note over NodeA, NodeB: "Recuperação da rede (Partition Resolved)"
    NodeA->>NodeB: "Envio de Hinted Handoff / Anti-entropy"
    Note over NodeB: "Dados são sincronizados para V=1"
```

Suponha que ocorra uma divisão de rede e que o Node A e o Node B não consigam comunicar. Com as coisas neste estado, se o cliente fizer uma gravação no Node A, o Node A apenas gravará os dados em seu disco local (dependendo de sua configuração do nível de consistência) e retornará imediatamente "Write Successful" ao cliente (alta disponibilidade). A replicação para o Node B falha, mas o Node A regista temporariamente esse facto (Hinted Handoff).

Imediatamente após, quando outro cliente ler os dados do Node B, o Node B devolverá normalmente os dados desatualizados que tem, uma vez que ainda não recebeu a atualização mais recente que teve lugar no Node A. Esse é o **estado de consistência sacrificada**.

No entanto, quando a rede é recuperada, o Node A envia os dados de atualização que reteve para o Node B e os dados são sincronizados em segundo plano. Isso é chamado de **Consistência Eventual (Eventual Consistency)**.

## 5. Mergulho Profundo na Consistência Eventual (Eventual Consistency)

Num sistema AP, "a consistência é sacrificada", mas isso não significa que os dados sejam deixados fragmentados para a eternidade. Consistência eventual é a garantia de que "se não houver novas atualizações no sistema por um determinado período de tempo, **eventualmente (Eventually)** os valores de todas as réplicas irão convergir para o mesmo e o estado da consistência será mantido".

Em sistemas distribuídos baseados na consistência eventual (sistemas com características **BASE**: Basically Available, Soft state, Eventual consistency), os desenvolvedores devem projetar os aplicativos levando em consideração "a possibilidade de leitura de dados antigos" e "a ocorrência de conflito (Conflict) nos dados caso várias atualizações ocorram em vários nós ao mesmo tempo".

### 5.1. Estratégias de Resolução de Conflito de Dados (Conflict)

Durante uma divisão da rede, ou quando os atrasos da rede fazem com que atualizações para a mesma chave ocorram em nós diferentes ao mesmo tempo, o sistema ou o aplicativo deve decidir qual atualização aceitar como verdadeira ou como mesclá-las.

1.  **LWW (Last Write Wins: Última Gravação Vence):**
    Uma estampa de tempo (timestamp) é anexada a cada pedido de atualização do lado do cliente ou do nó. Em caso de conflito, a **atualização com a estampa de tempo mais recente é simplesmente aceita como verdadeira, substituindo (e descartando) as mais antigas**. Frequentemente usado como padrão no [Cassandra](https://kenji.blog/pt/p/nosql-database-selection-kvs-document-graph-wide-column/) e noutros.
    *Vantagens*: Resolve conflitos automaticamente do lado do sistema, a implementação é simples.
    *Desvantagens*: Risco de substituição indesejada de dados devido à diferença de relógio (Clock Skew) entre os clientes e você deve tolerar que uma atualização seja totalmente perdida (descartada).

2.  **Relógios Vetoriais (Vector Clocks):**
    O histórico de atualizações (informação de versão) para cada nó é armazenado num formato de lista e o relacionamento causal (Causality) da atualização é rigorosamente verificado. Quando o sistema detecta um conflito que não pode ser resolvido automaticamente (atualizações simultâneas sem relação causal), o sistema não substitui os dados arbitrariamente, mas **mantém em vez disso as várias versões conflitantes (Siblings) exatamente como estão**. Em seguida, da próxima vez que um cliente ler os dados, todas essas versões conflitantes são retornadas e a **lógica do aplicativo (ou um usuário humano) fica encarregue da resolução do conflito (Merge)**. Este é um método poderoso, adotado pelo Amazon Dynamo e outros.
    *Vantagens*: Pode evitar a perda de dados.
    *Desvantagens*: A implementação por parte da aplicação é complexa.

3.  **CRDT (Conflict-free Replicated Data Type):**
    Conferindo propriedades matemáticas (comutatividade, associatividade, idempotência) à própria estrutura de dados, este é **um tipo de dados especial desenhado para convergir sempre eventualmente para o mesmo estado** mesmo que haja atrasos na rede ou desordem nas mensagens.
    Usado, por exemplo, em contadores distribuídos, conjuntos somente de anexação (Grow-only Set), algoritmos de edição colaborativa de texto, etc. Suportado no Riak, módulos [Redis](https://kenji.blog/pt/p/nosql-database-selection-kvs-document-graph-wide-column/) Enterprise, etc.

### 5.2. Exemplo de Controle pela Aplicação (Resolução de Conflitos tipo Relógios Vetoriais)

Apresentamos a seguir um pseudocódigo (estilo Python) para detectar conflitos de dados em sistemas AP e para a sua resolução na aplicação. Usa-se a adição de itens no carrinho de compras como exemplo.

```python
import time

def update_shopping_cart(user_id, new_item, database):
    """
    Função para adicionar um item ao carrinho de compras.
    No pressuposto de um BD com consistência eventual, executa bloqueio otimista e resolução de conflitos.
    """
    max_retries = 3
    
    for attempt in range(max_retries):
        try:
            # 1. Obter os dados atuais do carrinho e a versão (como Relógios Vetoriais) do banco de dados
            result = database.read(user_id)
            cart_data_list = result.data  # Uma lista de várias versões conflitantes (Siblings) pode ser retornada
            version_context = result.context # Informação da versão necessária no momento da atualização
            
            # 2. Lógica de resolução de conflitos quando várias versões conflitantes são retornadas
            resolved_cart = resolve_conflict(cart_data_list)
            
            # 3. Adicionar o novo item aos dados do carrinho resolvido
            if new_item not in resolved_cart:
                resolved_cart.append(new_item)
            
            # 4. Escrever no banco de dados com o contexto da versão (Optimistic Locking)
            # O lado do BD verifica se o contexto fornecido corresponde ao contexto mais recente no lado do BD
            success = database.write(user_id, resolved_cart, version_context)
            
            if success:
                print("Carrinho atualizado com sucesso.")
                return True
            else:
                # Falha ao escrever devido a conflito de versão (outro cliente atualizou primeiro)
                print(f"Falha de gravação por conflito de versão. Tentando de novo... (Attempt {attempt + 1})")
                continue # Iniciar novamente a partir da releitura no próximo loop
                
        except NetworkException:
            # Tentar de novo em caso de erro de rede
            print(f"Erro de rede. Tentando de novo... (Attempt {attempt + 1})")
            time.sleep(1 * (attempt + 1)) # Backoff exponencial
            
    raise Exception("Falha ao atualizar o carrinho, apesar das várias tentativas.")

def resolve_conflict(conflicting_carts):
    """
    Lógica de resolução de conflitos.
    Neste exemplo, os conteúdos de todos os carrinhos são mesclados (obtendo a união) para evitar a perda de itens.
    Dependendo dos requisitos de negócio, isso poderia ser alterado para lógicas como "dar prioridade àquele com a estampa de tempo mais recente".
    """
    merged_cart = set()
    for cart in conflicting_carts:
        for item in cart:
            merged_cart.add(item)
    return list(merged_cart)
```
Como tal, pela vantagem da alta disponibilidade alcançada pela escolha de um sistema AP, o desenvolvedor arca com a responsabilidade de implementar adequadamente a "Tratamento de novas tentativas", "Bloqueio otimista (Optimistic Locking)" e "Resolução de conflitos baseada na lógica de negócios (Merge)" no código da aplicação.

## 6. De CAP a PACELC: o compromisso em condições normais

O Teorema CAP descreve como um sistema se comporta em situações anómalas, quando ocorre uma **partição da rede**. Na operação quotidiana, porém, uma interrupção total da comunicação entre nós não está sempre a acontecer, embora seja um risco que tenha de ser considerado.

Em 2010, Daniel Abadi, então na Universidade de Yale, propôs o **Teorema PACELC**. Este modelo alarga o CAP e inclui também os compromissos assumidos em condições normais, quando a rede funciona corretamente.

**PACELC** reúne as iniciais dos seguintes termos:

*   **P**artition: quando ocorre uma partição da rede,
*   **A**vailability ou **C**onsistency: escolhe-se entre disponibilidade e consistência, tal como no CAP;
*   **E**lse: nos restantes casos, isto é, em condições normais,
*   **L**atency ou **C**onsistency: escolhe-se entre latência e consistência.

Em condições normais, manter rigorosamente a **consistência (C)** pode exigir que uma escrita espere pela replicação (sincronização) em vários nós antes de confirmar a operação ao cliente. O tempo de ida e volta da comunicação entre nós acrescenta sobrecarga e aumenta a **latência (L)**.

No sentido inverso, para reduzir a **latência (L)**, o sistema pode confirmar a escrita assim que o nó local a recebe e replicá-la de forma assíncrona, em segundo plano. A resposta é mais rápida, mas os dados podem divergir entre nós durante os milissegundos ou segundos necessários à replicação, reduzindo a **consistência (C)**.

O Teorema PACELC permite agrupar as bases de dados distribuídas atuais em quatro padrões:

1.  **PC/EC (consistência durante uma partição e também em condições normais):**
    Exemplos: VoltDB e CockroachDB. Procuram garantir uma consistência forte, incluindo as propriedades ACID. Como exigem comunicação síncrona entre nós mesmo em condições normais, são sensíveis à latência da rede e podem perder desempenho em ambientes com grandes atrasos, como implantações em várias regiões.
2.  **PC/EL (consistência durante uma partição; latência em condições normais):**
    Exemplos: [MongoDB](https://kenji.blog/pt/p/nosql-database-selection-kvs-document-graph-wide-column/) na configuração predefinida e replicação assíncrona do MySQL. Perante uma falha, podem interromper operações para evitar inconsistências como split-brain. Em condições normais, privilegiam o desempenho e aceitam que atrasos na replicação possam, temporariamente, expor dados desatualizados.
3.  **PA/EL (disponibilidade durante uma partição e latência em condições normais):**
    Exemplos: [Cassandra](https://kenji.blog/pt/p/nosql-database-selection-kvs-document-graph-wide-column/), Amazon DynamoDB e Riak. Procuram continuar a responder e reduzir a latência, aceitando a consistência eventual. São arquiteturas orientadas para escalabilidade horizontal e elevada disponibilidade.
4.  **PA/EC (disponibilidade durante uma partição; consistência em condições normais):**
    Esta combinação manteria o sistema ativo durante uma partição, mesmo com dados inconsistentes, mas sacrificaria latência em condições normais para preservar a consistência. Por esse motivo, é pouco comum em bases de dados de uso prático.

## 7. Ajustar a consistência em bases de dados modernas (Tunable Consistency)

A explicação anterior pode dar a impressão de que cada produto de base de dados é sempre CP ou AP. No entanto, muitas bases de dados NoSQL modernas, como Cassandra, DynamoDB e Cosmos DB, permitem aos programadores configurar o **nível de consistência** por consulta ou por sessão. Esta funcionalidade é conhecida como **Tunable Consistency**.

### 7.1. Controlar a consistência com Quorum

No Cassandra, por exemplo, a consistência depende do equilíbrio entre estas variáveis:

*   **N:** número total de nós de réplica que armazenam os dados (Replication Factor);
*   **W:** número de nós cuja confirmação de escrita síncrona é aguardada (Write Consistency Level);
*   **R:** número de nós consultados durante uma leitura (Read Consistency Level).

Se a configuração satisfizer a condição abaixo, o conjunto de nós consultados para a leitura (R) terá pelo menos um nó que recebeu a escrita mais recente (W), garantindo **consistência forte (Strong Consistency)**:

`W + R > N`

**Exemplos de configuração:**

*   **Priorizar consistência forte (leituras e escritas Quorum):** `W = Quorum`, `R = Quorum`
    (Num conjunto de três nós, por exemplo, N=3, W=2 e R=2. A leitura e a escrita aguardam a resposta da maioria dos nós. A leitura obtém os dados mais recentes, com latência moderada.)
*   **Priorizar a latência de escrita (abordagem AP, consistência eventual):** `W = 1`, `R = All`
    (A escrita termina assim que um nó a aceita, pelo que é rápida. A leitura consulta todos os nós para identificar o valor mais recente e, por isso, pode ser mais lenta.)
*   **Priorizar a latência de leitura (abordagem AP, consistência eventual):** `W = All`, `R = 1`
    (A escrita espera por todos os nós e é mais lenta. A leitura consulta apenas um nó e é rápida; a afirmação de que esse nó tem sempre os dados mais recentes depende da configuração e do funcionamento do sistema.)
*   **Priorizar ao máximo a disponibilidade e a latência (PA/EL):** `W = 1`, `R = 1`
    (Tanto a escrita como a leitura terminam num único nó, idealmente o mais próximo. As operações são rápidas e o sistema pode continuar a responder mesmo com falhas noutros nós, mas aumenta a probabilidade de uma leitura devolver dados desatualizados.)

Assim, em vez de fixarem uma única configuração para todo o sistema, os programadores ajustam W e R de acordo com os requisitos de negócio. Por exemplo, podem exigir consistência forte para dados de faturação (`W=Quorum`, `R=Quorum`) e privilegiar a velocidade de escrita para registos de acesso a um site (`W=1`). O equilíbrio entre os compromissos do CAP/PACELC pode variar consoante o tipo de dados, dentro do mesmo cluster.

### 7.2. O Google Cloud Spanner contrariou o Teorema CAP?

Por vezes afirma-se que o Google Cloud Spanner superou o Teorema CAP porque oferece elevada disponibilidade e consistência forte à escala global (External Consistency).

No entanto, como o próprio Eric Brewer, um dos criadores do Spanner, explicou em trabalhos sobre o tema, o Spanner não contraria o Teorema CAP: em sentido rigoroso, é classificado como um sistema **CP**.

A inovação do Spanner está na infraestrutura com suporte de hardware da **TrueTime API**, que combina GPS e relógios atómicos para limitar rigorosamente a incerteza temporal (Clock Uncertainty) em todo o sistema distribuído. Isso permite determinar corretamente a ordem das transações entre nós distribuídos globalmente.

O Spanner funciona na rede privada altamente robusta e redundante da Google, o que torna extremamente improvável uma partição que obrigue a sacrificar a disponibilidade. Essa infraestrutura permite alcançar níveis de disponibilidade muito elevados, mas não elimina o compromisso do CAP. Se ocorrer uma falha física de grande escala que divida a rede, o Spanner foi concebido para preservar a consistência, mesmo que tenha de interromper operações ou devolver erros.

## 8. Boas práticas para projetar sistemas distribuídos

O Teorema CAP e o Teorema PACELC lembram-nos de uma realidade física e lógica: não existe uma solução perfeita para todos os casos.

*   As partições de rede (P) são inevitáveis em redes reais.
*   Quando ocorre uma partição, é necessário escolher entre preservar a consistência (C), podendo interromper o sistema, ou preservar a disponibilidade (A), aceitando dados temporariamente inconsistentes.
*   Como mostra o PACELC, mesmo em condições normais há um compromisso: aumentar a consistência (C) pode aumentar a latência (L), enquanto reduzir a latência pode diminuir a consistência.

Arquitetos e engenheiros de software não devem escolher uma base de dados apenas por ser popular ou por obter bons resultados em benchmarks. A questão essencial é: **perante uma falha, o pior cenário para o sistema é apresentar dados inconsistentes ou ficar completamente indisponível para os utilizadores?**

Para transações financeiras, deve privilegiar-se um sistema CP ou uma base de dados relacional ([RDBMS](https://kenji.blog/pt/p/rdbms-transaction-acid-isolation-level-lock/)) que assegure consistência forte. Para uma rede social global, pode fazer sentido escolher um sistema AP e aceitar consistência eventual em troca de elevada disponibilidade e baixa latência, 24 horas por dia, 365 dias por ano.

Na maioria dos casos, não basta depender das funcionalidades da infraestrutura ou do produto de base de dados. Partindo do princípio de que a base de dados pode operar como um sistema AP, a aplicação deve compensar as suas limitações e lidar com inconsistências através de padrões como tentativas e reprocessamento, garantia de idempotência, transações de compensação (por exemplo, o padrão Saga) e resolução de conflitos. A capacidade de conceber um sistema tolerante a falhas é uma das principais condições para construir sistemas distribuídos robustos.
