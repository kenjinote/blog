---
title: "gRPC e Protocol Buffers: comunicação eficiente entre microsserviços"
description: "Como o gRPC usa Protocol Buffers e HTTP/2, com benefícios práticos e limitações."
slug: "grpc-and-protocol-buffers"
categories: ["technology", "software-development"]
tags: ["tech", "grpc", "protocol-buffers", "microservices", "network"]
date: 2026-09-27T13:47:26+09:00
image: "eyecatch.jpg"
---

No desenvolvimento de sistemas modernos, a adoção da arquitetura de microsserviços tornou-se uma escolha padrão. Embora o fato de cada serviço escalar de forma independente e poder ser desenvolvido com diferentes linguagens e stacks tecnológicos seja uma grande vantagem, o impacto da comunicação entre serviços (comunicação interprocessos) no desempenho e na confiabilidade do sistema é maior do que nunca.

APIs REST sobre HTTP/1.1 com JSON continuam comuns na comunicação entre microsserviços. **gRPC** com **Protocol Buffers (Protobuf)** é uma opção para APIs entre serviços que se beneficiam de contratos definidos por esquema e streaming. O desempenho e a adequação operacional dependem dos dados, da implementação e do ambiente.

Neste artigo, explicaremos detalhadamente por que o gRPC e o Protocol Buffers são tão poderosos, como funcionam, seus benefícios, uma comparação com JSON/REST, e os desafios na implementação real.

## 1. As limitações do REST e JSON

Para entender a superioridade do gRPC, primeiro precisamos organizar os desafios da abordagem tradicional de REST + JSON.

### O custo de parsing e o tamanho dos dados do JSON
JSON (JavaScript Object Notation) é um formato baseado em texto que tem a grande vantagem de ser legível por humanos. No entanto, não é necessariamente eficiente para os computadores.

1. **Tamanho dos dados**: Como o JSON inclui nomes de campos como texto, ele pode ser maior que o Protobuf em muitas mensagens pequenas com a mesma estrutura. O tamanho real depende dos dados e do uso de compressão.
2. **Trabalho de serialização e desserialização**: Analisar JSON para convertê-lo em valores da aplicação consome tempo de CPU. O custo e seu efeito na latência dependem do tamanho das mensagens, das bibliotecas, da compressão e do restante da aplicação.

### Os gargalos do HTTP/1.1
As APIs REST tradicionais operam principalmente sobre HTTP/1.1. O HTTP/1.1 tem as seguintes limitações estruturais:

- **Ordem das respostas em uma conexão**: O pipelining do HTTP/1.1 pode enviar várias requisições, mas as respostas na mesma conexão precisam voltar na ordem das requisições. Assim, uma resposta anterior lenta pode atrasar as seguintes nessa conexão. Os clientes podem abrir várias conexões para reduzir esse efeito.
- **Compressão de cabeçalhos**: A especificação básica do HTTP/1.1 não define um método de compressão de cabeçalhos como o HPACK do HTTP/2. Cabeçalhos repetidos podem consumir largura de banda, embora outros mecanismos de compressão possam ser usados em uma implantação.
- **Streaming**: Trocas HTTP comuns de requisição e resposta são iniciadas pelo cliente. O envio contínuo pelo servidor ou o streaming bidirecional geralmente usam mecanismos como Server-Sent Events ou WebSocket.

## 2. O que é o Protocol Buffers (Protobuf)?

Desenvolvido pelo Google, o **Protocol Buffers** (Protobuf, abreviado) é um mecanismo extensível e independente de linguagem e plataforma para serializar dados estruturados. Seu formato binário pode ser menor que formatos de texto como JSON, mas as diferenças de tamanho e velocidade dependem dos dados, da implementação, da compressão e da carga de trabalho.

### O poder da serialização binária
O Protobuf codifica os dados em formato binário. Em vez de enviar nomes de campos como strings, ele utiliza "tags" (números de campo) inteiras predefinidas para identificar os dados.

```protobuf
// user.proto
syntax = "proto3";

package user;

message UserRequest {
  int32 user_id = 1;
  string include_details = 2;
}

message UserResponse {
  int32 user_id = 1;
  string name = 2;
  bool is_active = 3;
}
```

Com o esquema definido no arquivo `.proto`, os dados são codificados em um formato binário que inclui números de campo. O runtime Protobuf receptor ainda analisa esses dados para reconstruir os valores. Em algumas cargas de trabalho, o Protobuf pode ocupar menos espaço e serializar mais rápido que o JSON, mas a diferença depende dos dados, do runtime, da compressão e da implementação. Meça a carga real em vez de presumir um multiplicador fixo.

### Desenvolvimento orientado a esquema
Ao usar o Protobuf, a especificação da API (esquema) é claramente definida como um arquivo `.proto`. Isso não é apenas documentação, mas atua como um contrato executável.
Com protoc e plugins adequados, é possível gerar código para C++, Java, Python, Go, Ruby, C# e outras linguagens. O código gerado facilita o uso de tipos e APIs alinhados ao esquema, mas não valida automaticamente as entradas em tempo de execução.

## 3. A arquitetura do gRPC e o HTTP/2

O **gRPC** é um framework de RPC (Remote Procedure Call) de código aberto que usa Protocol Buffers por padrão como Linguagem de Definição de Interface (IDL) e formato de mensagens. As implementações podem usar outros IDLs ou formatos de serialização quando necessário.

```mermaid
graph TD
    A["Client Application (C++)"] -- "gRPC Stub" --> B["HTTP/2 Transport"]
    B -- "Binary Stream" --> C["HTTP/2 Transport"]
    C -- "gRPC Server" --> D["Server Application (Go)"]
```

A maior característica do gRPC é a adoção total do **HTTP/2** como seu protocolo de comunicação.

### Revolução na comunicação com HTTP/2
O HTTP/2 foi projetado para resolver muitos dos problemas que o HTTP/1.1 enfrentava.

1. **Multiplexação**: Vários fluxos HTTP/2 compartilham uma conexão TCP; quadros de fluxos diferentes podem ser intercalados, mantendo a ordem dentro de cada fluxo. Isso reduz a espera causada pela ordem das respostas no HTTP/1.1, mas não elimina completamente o bloqueio Head-of-Line: a perda de pacotes TCP pode atrasar os fluxos na mesma conexão.
2. **Framing Binário**: Diferente do protocolo baseado em texto do HTTP/1.1, o HTTP/2 divide todos os dados em frames binários para transmissão. Isso é altamente compatível com os dados binários do Protobuf.
3. **Compressão de cabeçalho (HPACK)**: Comprime eficientemente cabeçalhos HTTP redundantes, economizando largura de banda da rede.

### 4 modelos de comunicação
O gRPC aproveita os recursos de streaming do HTTP/2 para oferecer quatro modelos de comunicação que vão além do simples requisição-resposta.

1. **Unary RPC**: O cliente envia uma requisição e o servidor retorna uma resposta. É o mais próximo de uma API REST comum.
2. **Server Streaming RPC**: O cliente envia uma requisição e o servidor retorna um fluxo (stream) de dados (várias respostas). É útil ao retornar grandes quantidades de dados gradualmente.
3. **Client Streaming RPC**: O cliente envia um fluxo de dados e o servidor retorna uma única resposta. É adequado para fazer upload de arquivos grandes, etc.
4. **Bidirectional Streaming RPC**: O cliente e o servidor usam fluxos independentes para enviar e receber dados. Esse modelo pode ser adequado quando os dois lados enviam dados continuamente, como em um chat. Considere a latência, o balanceamento de carga e a complexidade operacional antes de escolhê-lo.

## 4. As vantagens do gRPC em um ambiente de microsserviços

Na arquitetura de microsserviços, os benefícios específicos de adotar o gRPC são os seguintes.

### Desempenho avassalador
A codificação binária e a multiplexação do HTTP/2 podem melhorar a eficiência dos dados e das conexões em algumas condições, mas o gRPC nem sempre tem latência menor. Compare a carga real, incluindo tamanho das mensagens, processamento, reutilização de conexões, fluxos simultâneos e número de chamadas entre serviços.

### Colaboração além das barreiras da linguagem
Em sistemas modernos, ambientes "poliglotas" não são incomuns, onde os componentes de aprendizado de máquina são escritos em Python, gateways de API de alto tráfego em Go, e back-ends legados em Java.
Ao usar gRPC e Protobuf, você pode gerar automaticamente código de comunicação otimizado para cada linguagem apenas compartilhando o arquivo `.proto`. Os desenvolvedores não precisam mais escrever processamento de rede de baixo nível ou código de parsing JSON, permitindo que se concentrem na implementação da lógica de negócios.

### Segurança de tipagem robusta e compatibilidade com versões anteriores
Os esquemas Protobuf e o código gerado podem detectar na compilação alguns erros de tipo e de nome de campo em linguagens com tipagem estática. APIs JSON também podem validar esquemas; os dados recebidos geralmente são validados em tempo de execução.
O formato wire do Protobuf facilita algumas alterações compatíveis, como adicionar campos segundo as regras documentadas, mas nem toda alteração é segura. Mudar números ou tipos de campo pode quebrar a compatibilidade. Ao excluir um campo não utilizado, reserve seu número e nome e não os reutilize; siga as regras de compatibilidade.

## 5. Desafios e contramedidas na introdução do gRPC

O gRPC é poderoso, mas também existem alguns obstáculos para sua introdução.

### Compatibilidade com navegadores
As APIs dos navegadores não expõem o comportamento HTTP/2 e o tratamento de trailers necessários ao gRPC padrão da mesma forma que os clientes nativos. Por isso, há limitações para chamar gRPC padrão diretamente do navegador.
Opções comuns incluem:
- **gRPC-Web**: Clientes de navegador se conectam a um serviço gRPC por meio de um proxy. A implementação oficial oferece suporte a RPC unary e streaming do servidor, mas não a streaming do cliente nem bidirecional; o streaming do servidor requer o modo de texto.
- **gRPC-Gateway**: Código gerado a partir de anotações HTTP nas definições `.proto` fornece um proxy reverso que traduz requisições HTTP/JSON para gRPC e expõe uma entrada no estilo REST junto ao serviço gRPC.

### Legibilidade para humanos
Você pode visualizar facilmente o conteúdo do JSON com um comando `curl`, mas o Protobuf, por ser binário, não pode ser lido como está.
Para depuração durante o desenvolvimento, é necessário usar ferramentas CLI dedicadas, como `grpcurl`, ou clientes de API compatíveis com gRPC, como o Postman. Além disso, ao realizar capturas de pacotes, é necessário algum esforço, como carregar o arquivo `.proto` no Wireshark para análise.

## Conclusão

gRPC e Protocol Buffers são opções úteis para comunicação entre serviços quando contratos definidos por esquema, código gerado ou streaming atendem aos requisitos. Os benefícios de desempenho e operação dependem da carga e da implementação.
JSON e REST continuam úteis, inclusive para APIs públicas e clientes de navegador. Compare requisitos, clientes compatíveis, observabilidade, depuração e práticas de compatibilidade; depois meça o desempenho antes de escolher um projeto.

## Referências

- [gRPC Core concepts](https://grpc.io/docs/what-is-grpc/core-concepts/)
- [Protocol Buffers: Proto Best Practices](https://protobuf.dev/best-practices/dos-donts/)
- [gRPC-Web README](https://github.com/grpc/grpc-web)
- [gRPC-Gateway: Introduction](https://grpc-ecosystem.github.io/grpc-gateway/docs/tutorials/introduction/)
- [RFC 9113: HTTP/2](https://www.rfc-editor.org/rfc/rfc9113.html)
