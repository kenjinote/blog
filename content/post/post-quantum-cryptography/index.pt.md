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

Esquemas baseados em hash são usados principalmente para assinaturas digitais e dependem das propriedades de segurança de funções hash criptográficas. Isso não é uma prova de segurança incondicional: a segurança depende da função hash, da construção, dos parâmetros e da implementação escolhidos.

**Visão geral do mecanismo:** 
Ela tem como ponto de partida um esquema de assinatura descartável de uso único (assinatura de uso único) chamado "Assinatura Lamport (Lamport Signature)". Ao agrupar isso em um formato de dados em estrutura de árvore chamado "Árvore de Merkle (Merkle [Tree](https://kenji.blog/pt/p/tree-graph-data-structures-search-dfs-bfs-dijkstra/))", possibilita múltiplas assinaturas com um único par de chaves.

**Vantagens:** 
- Em algumas construções, os argumentos de segurança podem ser reduzidos às propriedades da função hash subjacente, mas ainda dependem de limites concretos e de hipóteses de implementação.
- Oferecem hipóteses de segurança diferentes das dos reticulados, mas não eliminam os riscos nas funções hash nem nas construções de assinatura.

**Desvantagens:** 
- Não pode ser usada para compartilhamento de chaves (KEM), servindo apenas para assinaturas digitais.
- O tamanho da assinatura tende a ser grande.
- Existem as modalidades "stateful" (com estado) e "stateless" (sem estado). A versão stateful (como XMSS) requer um gerenciamento rigoroso do número de vezes que a chave é usada, tornando a implementação mais difícil.

O NIST padronizou o "SLH-DSA (anteriormente SPHINCS+)" como uma assinatura baseada em hash stateless.

### 3. Criptografia multivariada (Multivariate Cryptography)

O problema MQ geral — resolver sistemas de equações quadráticas multivariáveis — é NP-difícil em certas formulações. Esse resultado, porém, diz respeito à complexidade no pior caso e não comprova por si só a segurança de um criptossistema específico. A segurança prática depende da geração das instâncias e das chaves públicas, dos parâmetros e dos ataques conhecidos. Propostas anteriores, como Rainbow, foram quebradas por ataques clássicos.

**Visão geral do mecanismo:** 
Muitos esquemas multivariáveis são esquemas de assinatura. Em uma construção típica, uma armadilha secreta permite resolver um sistema quadrático para criar uma assinatura; as equações da chave pública servem para verificá-la. As construções variam, portanto a geração de assinaturas não deve ser descrita como criptografia de texto simples com chave pública.

**Vantagens:** 
- Algumas construções podem gerar assinaturas pequenas, mas isso não vale para todos os esquemas.
- A velocidade de verificação também varia conforme o esquema e a implementação; a adequação à IoT depende dos tamanhos das chaves e assinaturas e do custo computacional.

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
   - **Características:** O FIPS 203 padroniza um KEM para estabelecer um segredo compartilhado. O protocolo de comunicação deriva desse segredo chaves simétricas para cifrar os dados. É uma opção padronizada para introduzir PQC em protocolos como TLS e mensagens seguras. [NIST FIPS 203](https://csrc.nist.gov/pubs/fips/203/final)

2. **FIPS 204: ML-DSA (Nome anterior: CRYSTALS-Dilithium)** 
   - **Uso:** Assinatura digital
   - **Tecnologia base:** Assinatura digital baseada em reticulados modulares. [NIST FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)
   - **Características:** O FIPS 204 especifica o ML-DSA para gerar e verificar assinaturas digitais. O uso na assinatura de software ou documentos depende do suporte de protocolos e produtos e dos requisitos de cada aplicação. [NIST FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)

3. **FIPS 205: SLH-DSA (Nome anterior: SPHINCS+)** 
   - **Uso:** Assinatura digital
   - **Tecnologia base:** Criptografia baseada em hash (stateless)
   - **Características:** O FIPS 205 especifica a assinatura hash sem estado SLH-DSA, com construção diferente do ML-DSA. O tamanho das assinaturas e o desempenho devem ser avaliados conforme a aplicação; não é uma solução de reserva universal garantida para toda fraqueza dos reticulados. [NIST FIPS 205](https://csrc.nist.gov/pubs/fips/205/final)

### Busca por Maior Diversidade

Em março de 2025, o NIST selecionou o HQC como KEM adicional para complementar o ML-KEM; seu padrão FIPS ainda está em desenvolvimento. O FN-DSA, baseado no FALCON, também está sendo desenvolvido como FIPS 206. O NIST IR 8547, publicado em outubro de 2026, prevê retirar gradualmente dos padrões do NIST os algoritmos vulneráveis à computação quântica até 2035, com migração antecipada para sistemas de alto risco. Consulte o [estado da PQC no NIST](https://csrc.nist.gov/projects/post-quantum-cryptography) e o [resumo do IR 8547](https://csrc.nist.gov/News/2026/transition-to-pqc-standards-nist-ir-8547).

## Cenários e Desafios da Transição para a PQC: A Importância da "Agilidade Criptográfica"

Após a publicação dos padrões do NIST, as organizações planejam a migração para PQC conforme seus usos e riscos. Para os Sistemas de Segurança Nacional dos EUA (NSS), a NSA definiu uma transição gradual para o CNSA 2.0 e, em dezembro de 2026, pediu que fossem acelerados o inventário de dependências criptográficas e os planos de modernização. Essa orientação é específica para NSS; outras organizações devem seguir as regras e normas aplicáveis e avaliar seus próprios riscos. Consulte o [plano NSA CNSA 2.0](https://www.nsa.gov/Resources/CNSA-Suite/) e o [aviso de migração](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/).

### Adoção da Abordagem Híbrida

Uma abordagem híbrida combina algoritmos clássicos e PQC para a mesma função. Quando o protocolo oferece suporte, ECDHE e ML-KEM podem, por exemplo, ser combinados para estabelecer chaves. Um combinador bem projetado pode preservar a segurança se um algoritmo for quebrado, mas acrescenta complexidade à negociação, à implementação e à interoperabilidade e pode aumentar o risco de erros. A NSA não exige universalmente produtos híbridos certificados para NSS; a adoção depende dos padrões e das necessidades de interoperabilidade. Consulte a [FAQ NSA CNSA 2.0](https://www.nsa.gov/Portals/75/documents/CNSA%20Suite%20documents%2009-2026/CSI_CNSA_2.0_FAQ_.pdf).

### Atingindo a Agilidade Criptográfica (Crypto-Agility)

O que empresas e desenvolvedores de sistemas devem ter mais em mente daqui para frente é garantir a **"Agilidade Criptográfica (Crypto-Agility)"** . É essencial ter um projeto arquitetônico flexível que permita a substituição e atualização rápida dos algoritmos de criptografia sem paralisar o sistema, caso falhas sejam encontradas nos algoritmos no futuro ou surjam novos padrões.

Criar um inventário criptográfico (CBOM: Cryptography Bill of Materials) que identifique com precisão "onde", "qual criptografia" e "para qual propósito" está sendo usada dentro do sistema da empresa é um primeiro passo vital em direção à transição para PQC.

---

## Conclusão: Preparando-se para o "Q-Day" Iminente

A evolução dos computadores quânticos trará enormes benefícios à humanidade, mas ao mesmo tempo representa a maior ameaça à segurança criptográfica que é a base de nossa sociedade digital moderna. A Criptografia Pós-Quântica (PQC) não é mais um "tema de pesquisa para um futuro distante". Com o marco da publicação dos padrões FIPS pelo NIST, a PQC entrou na fase de "implementação e transição" em larga escala.

Para se preparar contra ataques de “roubar agora, decifrar depois”, organizações que lidam com dados que precisam permanecer confidenciais por muitos anos devem começar inventariando o uso de criptografia, mapeando dependências e planejando a migração. Prioridades e prazos devem considerar o período de confidencialidade dos dados, o risco do sistema e as limitações de migração; não são iguais para todos. O NIST IR 8547 descreve uma transição até 2035, com ação antecipada para sistemas de alto risco.

