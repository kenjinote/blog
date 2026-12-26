---
title: "Discussão sobre a Segurança na Construção de Sistemas: Projetando uma Arquitetura Robusta"
description: "Projeto de infraestrutura com base na programação defensiva e no zero trust."
date: 2026-10-01T21:58:09+09:00
slug: system-architecture-security
categories:
  - technology
  - security
tags:
  - tech
  - security
  - architecture
  - software-development
image: eyecatch.jpg
---

Na construção de sistemas modernos, a segurança não é algo a ser adicionado posteriormente, mas sim um elemento central que deve ser incorporado desde as fases iniciais do projeto. Neste artigo, assumindo os conceitos de programação defensiva e "zero trust", vamos nos aprofundar nas melhores práticas para a construção de uma arquitetura robusta, desde o isolamento de rede via VPC, a defesa de borda com WAF, o princípio do menor privilégio (PoLP) através do IAM e a criptografia de dados com o KMS.

## 1. Conceito Básico da Arquitetura Zero Trust

A confiança zero não concede confiança implícita apenas pela localização na rede. Autenticação e autorização consideram sujeito, dispositivo, recurso e contexto. A avaliação contínua depende da implementação.

## 2. Isolamento de Rede e Defesa em Profundidade

### Isolamento Lógico usando VPC (Virtual Private Cloud)

Separe sub-redes e rotas por função e limite o tráfego com grupos de segurança. Um ALB público recebe solicitações. Um NAT público permite saída de sub-redes privadas. Restrinja o acesso ao banco às aplicações necessárias.

### Defesa de Borda usando WAF (Web Application Firewall)

Associe o AWS WAF a um recurso compatível como ALB ou CloudFront. Ele avalia solicitações HTTP(S) pelas regras configuradas. Regras de taxa ajudam a limitar solicitações excessivas. Segurança da aplicação e proteção DDoS exigem outras medidas.

## 3. IAM e o Princípio do Menor Privilégio (PoLP)

Use credenciais temporárias por funções IAM e evite chaves duradouras no código. Permita GetObject e PutObject apenas no prefixo S3 necessário. Revise as políticas de confiança e permissões da função.

## 4. Proteção de Dados: Data at Rest e Data in Transit

Para manter a confidencialidade e integridade dos dados, é necessário aplicar a criptografia apropriada tanto em repouso (Data at Rest) quanto em trânsito (Data in Transit).

### Data at Rest (Criptografia de Dados em Repouso)

Configure a criptografia em repouso conforme o serviço e os requisitos. A criptografia por envelope protege os dados com uma chave de dados, protegida por uma chave KMS. Rotacionar a chave KMS e substituir chaves de dados são operações distintas.

### Data in Transit (Criptografia de Dados em Trânsito)

Proteja o tráfego com TLS e valide certificados. Prefira TLS 1.3 quando disponível e use TLS 1.2 seguro se necessário. Criptografe também o tráfego interno da VPC conforme os requisitos.

## 5. Visualização da Arquitetura

```mermaid
flowchart TD
    Client["Client"]
    WAF["AWS WAF"]
    subgraph VPC["VPC"]
        ALB["Application Load Balancer"]
        App["Application / private subnet"]
        DB["Database / restricted subnet"]
        ALB -->|Route| App
        App -->|TLS| DB
    end
    Client -->|HTTPS| ALB
    WAF -.->|Web ACL association| ALB
    App -->|Temporary credentials| STS["AWS STS / IAM role"]
    App -->|Key operations| KMS["AWS KMS"]
```

## 6. Implementação Rigorosa de Programação Defensiva

Além da configuração de segurança da infraestrutura, o próprio código do aplicativo também deve seguir os princípios da programação defensiva.

1.  **Validação de Entradas**: Trate todas as entradas externas (entrada do usuário, respostas de API, leitura de arquivos) como não confiáveis e realize validações rigorosas em um formato de lista branca (whitelist).
2.  **Valores Padrão Seguros**: As configurações iniciais de variáveis ou do sistema devem começar no estado mais seguro (acesso negado, função desativada etc.) e ampliar os privilégios apenas se explicitamente permitido.
3.  **Tratamento de Erros Apropriado**: As mensagens de erro não devem conter rastreamento de pilha (stack trace) ou informações que permitam deduzir a estrutura interna (como informações de esquema de banco de dados). Retorne uma mensagem de erro genérica para o usuário e registre logs detalhados apenas em um sistema de infraestrutura central de logs seguro.

Além da validação, use consultas SQL parametrizadas e codificação HTML adequada ao contexto. Não registre segredos.

## Conclusão

Uma arquitetura de sistema robusta não é alcançada apenas com a introdução de uma única ferramenta de segurança. Ela só é realizada através da combinação de defesa em profundidade (Defense in Depth), como o controle de rede via VPC, defesa de borda usando WAF, implementação rigorosa do menor privilégio com IAM, criptografia de dados com KMS e a programação defensiva.

[AWS WAF](https://docs.aws.amazon.com/waf/latest/developerguide/waf-chapter.html) · [IAM](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html) · [KMS](https://docs.aws.amazon.com/kms/latest/developerguide/kms-cryptography.html)
