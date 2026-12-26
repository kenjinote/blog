---
title: '[PQC] A Ameaça dos Computadores Quânticos e o Panorama da Criptografia Pós-Quântica de Próxima Geração'
date: "2026-09-24T19:44:38+09:00"
slug: "post-quantum-cryptography"
tags: ["Criptografia", "PQC", "Segurança", "Tecnologia de Próxima Geração"]
image: "eyecatch.jpg"
categories: ["math-cryptography-quantum"]
description: 'A criptografia de chave pública corre o risco de ser quebrada no futuro devido à aplicação prática dos computadores quânticos. Neste artigo, explicamos em detalhes os mecanismos e a importância da ''Criptografia Pós-Quântica (PQC)'', a tecnologia de segurança de próxima geração em desenvolvimento para combater essa ameaça (o problema Y2Q).'
---

## Introdução: A "Ameaça" dos Computadores Quânticos à Criptografia

No HTTPS e em alguns sistemas de pagamento e mensagens online, a criptografia de chave pública ajuda a autenticar a outra parte ou a estabelecer uma chave compartilhada. Em seguida, são derivadas chaves de sessão, e os dados costumam ser protegidos por criptografia simétrica, mais eficiente. Sistemas de chave pública como RSA e [criptografia de curva elíptica (ECC)](/pt/p/elliptic-curve-cryptography-math-cpp/) continuam sendo componentes importantes do mundo digital.

Esses métodos de criptografia baseiam sua segurança em problemas matemáticos complexos, como a "fatoração de números primos gigantes" e o "problema do logaritmo discreto", que levariam um tempo astronômico para serem resolvidos por computadores clássicos atuais (incluindo supercomputadores). No entanto, com a concretização dos **"computadores quânticos"** , que têm feito progressos notáveis nos últimos anos, essa premissa será fundamentalmente derrubada.

Em 1994, Peter Shor mostrou que [seu algoritmo](/pt/p/quantum-computing-shors-algorithm/) pode resolver eficientemente a fatoração de inteiros e o logaritmo discreto em um computador quântico suficientemente grande e tolerante a falhas. Isso ameaça sistemas de criptografia de chave pública e assinatura como RSA e ECC, cuja segurança depende da dificuldade desses problemas. Isso não significa que toda a criptografia da Internet seria quebrada da mesma forma: a criptografia simétrica e as funções hash são afetadas de modo diferente, e medidas como chaves maiores estão sendo consideradas.

Ainda mais grave é a existência de um método de ataque chamado "Harvest Now, Decrypt Later" (Roube agora, decifre depois). Dados que precisam manter a confidencialidade por décadas, como informações confidenciais de estados, propriedade intelectual corporativa e informações biométricas pessoais, já podem ser alvo de roubo hoje, com a intenção de serem decodificados no futuro.

Para responder a essa crise sem precedentes, criptógrafos e instituições de pesquisa em todo o mundo estão trabalhando juntos para desenvolver a criptografia de próxima geração que pode manter a segurança mesmo contra ataques de computadores quânticos, a **Criptografia Pós-Quântica (PQC)** . Neste artigo, explicaremos em detalhes desde os fundamentos da PQC até os mecanismos de seus principais algoritmos e as tendências mais recentes de padronização global lideradas pelo Instituto Nacional de Padrões e Tecnologia dos EUA (NIST).

---

## O que é a Criptografia Pós-Quântica (PQC)?

A Criptografia Pós-Quântica (Post-Quantum Cryptography, PQC) é um termo genérico para algoritmos de criptografia projetados para operar em computadores clássicos existentes e, ao mesmo tempo, serem resistentes a ataques (como o algoritmo de Shor) de computadores quânticos de grande escala que surgirão no futuro.

A distribuição quântica de chaves (QKD) usa estados quânticos para ajudar duas partes a estabelecer uma chave compartilhada. Sob as hipóteses do protocolo, interferências nos sinais quânticos podem revelar algumas tentativas de espionagem. Na prática, porém, a QKD não torna toda espionagem fisicamente impossível: falhas nos dispositivos e ataques por canais laterais podem escapar à deteção, e o canal clássico precisa ser autenticado. A QKD também exige equipamentos especializados e, muitas vezes, fibra dedicada, com limitações de custo e distância. Consulte a [visão geral do NIST](https://www.nist.gov/cybersecurity-and-privacy/what-quantum-cryptography).

A PQC, por sua vez, reúne algoritmos criptográficos projetados para funcionar em computadores clássicos. Eles podem ser implementados em software, hardware ou ambos, e o caminho de migração varia conforme o produto e o ambiente. Para oferecer suporte à PQC na infraestrutura, nos servidores, nos telefones e nos navegadores existentes, é preciso verificar a compatibilidade de protocolos, bibliotecas e módulos criptográficos, além de atualizar o software quando necessário. As funções de chave pública baseadas em RSA ou ECC são migradas de acordo com cada caso de uso.

---

## As 4 Principais Abordagens Matemáticas que Sustentam a PQC

Os esquemas de PQC são projetados com base em famílias de problemas para as quais atualmente não se conhecem algoritmos clássicos ou quânticos eficientes. Isso não prova a segurança pós-quântica, e a NP-dificuldade de um problema geral, por si só, não garante a segurança de um esquema específico. A avaliação depende da formulação concreta do problema, dos parâmetros e da criptoanálise. A seguir, são apresentadas quatro famílias principais de construções.



### Principais Abordagens da Criptografia Pós-Quântica (PQC)

```mermaid
graph LR
    PQC["Criptografia Pós-Quântica PQC"] --> L["Criptografia baseada em reticulados Lattice-based"]
    PQC --> H["Criptografia baseada em hash Hash-based"]
    PQC --> M["Criptografia multivariada Multivariate"]
    PQC --> C["Criptografia baseada em códigos Code-based"]
    
    L --> L1("FIPS 203: ML-KEM")
    L --> L2("FIPS 204: ML-DSA")
    
    H --> H1("FIPS 205: SLH-DSA")
    
    style PQC fill:#f9f,stroke:#333,stroke-width:2px
```

### 1. Criptografia baseada em reticulados (Lattice-based Cryptography)

Uma rede é definida por vetores de base; encontrar qualquer ponto não é o problema difícil. São relevantes encontrar o vetor mais curto ou mais próximo e suas variantes de aproximação. Não se conhecem algoritmos clássicos ou quânticos eficientes para as instâncias de alta dimensão pertinentes. O LWE acrescenta pequenos erros a relações lineares sobre um corpo finito, dificultando recuperar o segredo ou distinguir amostras ruidosas.

**Visão geral do mecanismo:** 
Imagine que inumeráveis pontos estão dispostos em forma de grade (reticulado) dentro de um espaço de dimensão muito alta (centenas a milhares de dimensões). Encontrar um ponto de reticulado específico é fácil em 2 ou 3 dimensões, mas quando se trata de centenas de dimensões, ainda não foi descoberto nenhum algoritmo que o encontre de forma eficiente, seja em um computador clássico ou quântico. O problema LWE, em particular, utiliza a propriedade de que "se você adicionar propositalmente um pequeno 'ruído (erro)' a um sistema de equações lineares, torna-se drasticamente mais difícil adivinhar as variáveis originais".

**Vantagens:** 
- Aplicável tanto ao compartilhamento de chaves (KEM) quanto às assinaturas digitais.
- A velocidade de processamento é muito rápida (em alguns casos, mais rápida que [RSA](https://kenji.blog/pt/p/modern-cryptography-public-key-hash-signature/) e [ECC](/pt/p/elliptic-curve-cryptography-math-cpp/)).
- O tamanho da chave e o tamanho do texto cifrado são relativamente pequenos, oferecendo um bom equilíbrio.

Muitos dos algoritmos atualmente sendo padronizados pelo NIST (como ML-KEM e ML-DSA) adotam essa criptografia baseada em reticulados.

### 2. Criptografia baseada em hash (Hash-based Cryptography)

A criptografia baseada em hash é um algoritmo PQC especializado em assinaturas digitais. A base de sua segurança depende exclusivamente da resistência à colisão e da unidirecionalidade de "funções de hash criptográficas" seguras, como SHA-2 e SHA-3.

**Visão geral do mecanismo:** 
Ela tem como ponto de partida um esquema de assinatura descartável de uso único (assinatura de uso único) chamado "Assinatura Lamport (Lamport Signature)". Ao agrupar isso em um formato de dados em estrutura de árvore chamado "Árvore de Merkle (Merkle [Tree](https://kenji.blog/pt/p/tree-graph-data-structures-search-dfs-bfs-dijkstra/))", possibilita múltiplas assinaturas com um único par de chaves.

**Vantagens:** 
- A base de segurança é extremamente robusta, com a forte prova de que "é segura desde que a função de hash seja segura".
- Como a dependência de estruturas matemáticas é baixa, o risco de serem descobertos métodos inesperados de decodificação é menor.

**Desvantagens:** 
- Não pode ser usada para compartilhamento de chaves (KEM), servindo apenas para assinaturas digitais.
- O tamanho da assinatura tende a ser grande.
- Existem as modalidades "stateful" (com estado) e "stateless" (sem estado). A versão stateful (como XMSS) requer um gerenciamento rigoroso do número de vezes que a chave é usada, tornando a implementação mais difícil.

O NIST padronizou o "SLH-DSA (anteriormente SPHINCS+)" como uma assinatura baseada em hash stateless.

### 3. Criptografia multivariada (Multivariate Cryptography)

O problema MQ geral — resolver sistemas de equações quadráticas multivariáveis — é NP-difícil em certas formulações. Esse resultado, porém, diz respeito à complexidade no pior caso e não comprova por si só a segurança de um criptossistema específico. A segurança prática depende da geração das instâncias e das chaves públicas, dos parâmetros e dos ataques conhecidos. Propostas anteriores, como Rainbow, foram quebradas por ataques clássicos.

**Visão geral do mecanismo:** 
O remetente cria um texto cifrado (assinatura) substituindo o texto simples (ou valor de hash) em uma equação complexa com muitas variáveis fornecida como chave pública. O destinatário legítimo possui como chave privada uma "informação oculta (alçapão) que converte a estrutura da equação em uma forma fácil de resolver", usando-a para realizar a decodificação (ou verificação de assinatura).

**Vantagens:** 
- O tamanho da assinatura é muito pequeno.
- A velocidade de verificação da assinatura é extremamente alta. É adequado para dispositivos de IoT com recursos limitados.

**Desvantagens:** 
- O tamanho da chave pública é muito grande (pode chegar a dezenas ou centenas de kilobytes).
- No passado, algoritmos proeminentes (como Rainbow) foram quebrados por ataques clássicos, tornando mais difícil estabelecer a confiança na segurança em comparação com outros métodos.

### 4. Criptografia baseada em códigos (Code-based Cryptography)

A criptografia baseada em códigos aplica a teoria dos "códigos de correção de erros", usados para corrigir erros nos canais de comunicação, à criptografia. A "Criptografia McEliece", proposta em 1978, é a mais famosa e uma das mais antigas entre as PQC.

**Visão geral do mecanismo:** 
A decodificação geral de síndromes é NP-difícil nas formulações usuais, mas esse é um resultado para o pior caso. A segurança criptográfica também depende da resistência a ataques contra as distribuições específicas utilizadas, como códigos gerados aleatoriamente. As variantes de McEliece são avaliadas com base nos códigos e parâmetros concretos e nos ataques clássicos e quânticos conhecidos.

**Vantagens:** 
- As variantes de McEliece são estudadas há décadas desde a proposta de 1978, mas isso não é uma garantia de segurança. Atualmente não se conhece ataque prático que quebre variantes com parâmetros adequados; a criptoanálise continua, e novos resultados podem alterar a avaliação.
- Os processos de criptografia e descriptografia são rápidos.

**Desvantagens:** 
- O tamanho da chave pública é imenso (pode chegar a vários megabytes). Portanto, é difícil usá-la em ambientes com limitações de largura de banda de comunicação ou memória (como no handshake de TLS).

---

## Tendências Recentes na Padronização PQC pelo NIST

O Instituto Nacional de Padrões e Tecnologia dos EUA (NIST) iniciou em 2016 uma chamada global para algoritmos de criptografia pós-quântica de próxima geração, realizando avaliações rigorosas e várias rodadas de análises ao longo de anos.

Em 2024, o NIST finalmente anunciou os seguintes três algoritmos como Padrões Federais de Processamento de Informações (FIPS) oficiais. Isso concluiu a formação de uma base sólida para que organizações em todo o mundo comecem a implementá-los em ambientes de produção.

### Padrões FIPS Estabelecidos (2024)

1. **FIPS 203: ML-KEM (Nome anterior: CRYSTALS-Kyber)** 
   - **Uso:** Mecanismo de encapsulamento de chaves (KEM) / Estabelecimento de um segredo compartilhado
   - **Tecnologia base:** Criptografia baseada em reticulados (Module-LWE)
   - **Características:** O FIPS 203 padroniza um KEM para estabelecer um segredo compartilhado. O protocolo de comunicação deriva desse segredo chaves simétricas para cifrar os dados. É uma opção padronizada para introduzir PQC em protocolos como TLS e mensagens seguras.

2. **FIPS 204: ML-DSA (Nome anterior: CRYSTALS-Dilithium)** 
   - **Uso:** Assinatura digital
   - **Tecnologia base:** Criptografia baseada em reticulados (Module-LWE)
   - **Características:** O principal padrão para assinaturas digitais. Permite processamento eficiente, tornando-se o novo padrão para todas as aplicações de assinatura eletrônica, como assinaturas de software e autenticação de documentos.

3. **FIPS 205: SLH-DSA (Nome anterior: SPHINCS+)** 
   - **Uso:** Assinatura digital
   - **Tecnologia base:** Criptografia baseada em hash (stateless)
   - **Características:** Desempenha um papel vital como um backup caso vulnerabilidades sejam descobertas na criptografia baseada em reticulados no futuro. Embora o tamanho da assinatura seja grande, é adequado para aplicações que exigem confiabilidade de longo prazo.

### Busca por Maior Diversidade

Em março de 2025, o NIST selecionou o HQC como KEM adicional para complementar o ML-KEM baseado em reticulados; o padrão FIPS do HQC ainda está em desenvolvimento. O FALCON também está sendo desenvolvido como FIPS 206. Em outubro de 2026, o NIST publicou o IR 8547, um roteiro de transição para retirar gradualmente dos padrões do NIST os algoritmos vulneráveis à computação quântica até 2035, com migração antecipada para sistemas de alto risco. Consulte o [estado da PQC no NIST](https://csrc.nist.gov/projects/post-quantum-cryptography) e o [resumo do IR 8547](https://csrc.nist.gov/News/2026/transition-to-pqc-standards-nist-ir-8547).
---

## Cenários e Desafios da Transição para a PQC: A Importância da "Agilidade Criptográfica"

Com o lançamento de padrões oficiais pelo NIST, agências governamentais, instituições financeiras e empresas de tecnologia em todo o mundo acelerarão a transição (migração) do [RSA](https://kenji.blog/pt/p/modern-cryptography-public-key-hash-signature/)/[ECC](/pt/p/elliptic-curve-cryptography-math-cpp/) existente para a PQC. Diretrizes de agências como a NSA (Agência de Segurança Nacional dos EUA) também recomendam a conclusão antecipada dessa transição.

### Adoção da Abordagem Híbrida

Como os algoritmos PQC são novos, eles não passaram pelo "teste do tempo" em comparação com a criptografia clássica. Considerando os riscos de bugs ocultos em implementações ou a descoberta de novos métodos de ataque, recomenda-se uma **"abordagem híbrida"** durante o período de transição. Isso envolve realizar a troca de chaves combinando criptografia existente e comprovada (por exemplo, ECDHE) com a nova PQC (por exemplo, ML-KEM). Atualmente, as principais implementações de teste dessa abordagem estão avançando rapidamente em navegadores e serviços em nuvem.

### Atingindo a Agilidade Criptográfica (Crypto-Agility)

O que empresas e desenvolvedores de sistemas devem ter mais em mente daqui para frente é garantir a **"Agilidade Criptográfica (Crypto-Agility)"** . É essencial ter um projeto arquitetônico flexível que permita a substituição e atualização rápida dos algoritmos de criptografia sem paralisar o sistema, caso falhas sejam encontradas nos algoritmos no futuro ou surjam novos padrões.

Criar um inventário criptográfico (CBOM: Cryptography Bill of Materials) que identifique com precisão "onde", "qual criptografia" e "para qual propósito" está sendo usada dentro do sistema da empresa é um primeiro passo vital em direção à transição para PQC.

---

## Conclusão: Preparando-se para o "Q-Day" Iminente

A evolução dos computadores quânticos trará enormes benefícios à humanidade, mas ao mesmo tempo representa a maior ameaça à segurança criptográfica que é a base de nossa sociedade digital moderna. A Criptografia Pós-Quântica (PQC) não é mais um "tema de pesquisa para um futuro distante". Com o marco da publicação dos padrões FIPS pelo NIST, a PQC entrou na fase de "implementação e transição" em larga escala.

Para se preparar contra ataques de “roubar agora, decifrar depois”, organizações que lidam com dados que precisam permanecer confidenciais por muitos anos devem começar inventariando o uso de criptografia, mapeando dependências e planejando a migração. Prioridades e prazos devem considerar o período de confidencialidade dos dados, o risco do sistema e as limitações de migração; não são iguais para todos. O NIST IR 8547 descreve uma transição até 2035, com ação antecipada para sistemas de alto risco.

