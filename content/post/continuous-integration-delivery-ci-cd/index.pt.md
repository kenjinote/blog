---
title: "A Evolução de CI/CD: A Trajetória de Jenkins a GitHub Actions e GitOps"
description: "A tecnologia que torna o lançamento de software uma 'tarefa chata'. Desvendando a história e a prática desde os horrores da implantação manual até o GitOps."
date: "2026-09-27T18:56:58+09:00"
slug: "continuous-integration-delivery-ci-cd"
categories: ["software-development", "devops"]
tags: ["tech", "devops", "ci-cd", "gitops", "automation"]
image: "eyecatch.jpg"
---

## Introdução: O "Terror" e o Esforço (Toil) em Nome do Deploy

No passado, o lançamento de software era sinônimo de "terror". Os engenheiros se reuniam à noite e nos fins de semana, operavam clientes FTP manualmente e faziam upload de arquivos para os servidores. Extensos arquivos do Excel, chamados de "manuais de procedimento", continham inúmeros itens de verificação. Um único erro silenciaria o sistema, resultando em trabalho de madrugada (marcha da morte) para reverter (rollback).

Essa implantação (deploy) manual era o exemplo definitivo de "toil" (esforço repetitivo e improdutivo). O toil diminui a motivação dos engenheiros e rouba o tempo para a inovação. Neste artigo, exploraremos a grande trajetória de como a Integração Contínua/Entrega Contínua (CI/CD) evoluiu profundamente desde os tempos sombrios do deploy manual até o moderno GitOps, e como isso transformou fundamentalmente o mundo do desenvolvimento de software.

## Capítulo 1: Extreme Programming (XP) e o Nascimento da Integração Contínua

A Integração Contínua (CI) é uma prática de desenvolvimento que integra alterações com frequência e as valida com builds e testes. O Extreme Programming (XP), proposto por Kent Beck e outros no final dos anos 1990, é um exemplo importante que ajudou a popularizar e formalizar essa prática para equipes. A história da CI não pode ser atribuída apenas ao XP.

Na época, o método dominante no desenvolvimento era a "Integração Big Bang". Cada desenvolvedor escrevia código independentemente durante semanas ou meses e, finalmente, tentava mesclar (integrar) todo o código. Mas, sem falhar, uma "tempestade de conflitos de merge" ocorreria nesse momento. Incontáveis horas foram desperdiçadas apenas para identificar qual alteração de quem quebrou o sistema.

O XP tentou resolver esse problema integrando "frequentemente". Os desenvolvedores mesclavam código na branch principal várias vezes ao dia e testes automatizados eram executados a cada vez. A filosofia era: "Se estiver quebrado, perceba imediatamente e conserte". Para que isso funcionasse na prática, no entanto, ferramentas que pudessem automatizar a construção (build) e testes eram essenciais, algo que qualquer um pudesse executar com facilidade.

## Capítulo 2: A Democratização da Automação com Hudson (Jenkins)

Em meados dos anos 2000, "Hudson", mais tarde chamado "Jenkins", passou a ser amplamente usado como ferramenta para automatizar a CI.

Desenvolvido por Kohsuke Kawaguchi, o Hudson, um servidor CI de código aberto baseado em Java, ganhou popularidade explosiva. O que tornou o Jenkins revolucionário foi seu poderoso ecossistema de plug-ins. Ele permitiu a integração perfeita com todas as ferramentas: sistemas de controle de versão (Subversion, Git), ferramentas de construção (Ant, Maven, Gradle), estruturas de teste e até ferramentas de notificação (e-mail, Slack, etc.).

```mermaid
graph TD
    A["Desenvolvedor"] -- "Comita o código" --> B["Repositório Git"]
    B -- "Webhook" --> C["Servidor Jenkins"]
    C -- "Executa o Build" --> D["Compilação"]
    D -- "Sucesso" --> E["Testes Automatizados"]
    E -- "Sucesso" --> F["Preparo para Deploy"]
    E -- "Falha" --> G["Notificação de Erro"]
```

O Jenkins conectou várias ferramentas por meio de plugins e facilitou a adoção de builds e testes automatizados pelas equipes. Compartilhar os resultados dos builds também ajudou a identificar e corrigir falhas mais cedo.

Entretanto, Jenkins também tinha seus desafios. Havia a necessidade de operação e manutenção de servidores, e era fácil cair no "inferno dos plugins", onde as dependências dos plugins ficavam complicadas. Além disso, as configurações eram frequentemente feitas via GUI, o que era insuficiente do ponto de vista de Infraestrutura como Código (Infrastructure as Code).

## Capítulo 3: A Fusão com a Tecnologia de Contêineres (Docker)

Em 2013, o advento do Docker mudou drasticamente o paradigma do desenvolvimento de software. A antiga desculpa "Funciona na minha máquina" (It works on my machine) tornou-se coisa do passado graças à tecnologia de contêiner.

A combinação de CI/CD e contêineres pode facilitar o alinhamento dos ambientes e aumentar a reprodutibilidade das entregas. Empacotar uma aplicação, bibliotecas e runtimes em uma imagem não elimina todas as diferenças de kernel do host, hardware, configuração ou serviços externos. Contêineres, por si só, não eliminam completamente as diferenças entre desenvolvimento, testes e produção.

Equipes que usam contêineres podem criar imagens como artefatos de CI além de arquivos executáveis. Elas podem armazenar as imagens em um registro e usar um processo de CD para distribuí-las e implantá-las nos ambientes. Artefatos e procedimentos de lançamento variam de projeto para projeto.

## Capítulo 4: GitHub Actions e runners gerenciados de CI/CD

Serviços de CI/CD na nuvem, como Travis CI e CircleCI, se popularizaram como alternativas para reduzir o trabalho de administrar servidores Jenkins, e depois o GitHub lançou o GitHub Actions. A escolha depende da plataforma de desenvolvimento existente, dos requisitos, dos custos e do modelo operacional da equipe.

O GitHub Actions permite definir fluxos de trabalho acionados por eventos do repositório. Em geral, eles são armazenados como arquivos YAML em `.github/workflows`. Os jobs podem ser executados em runners hospedados pelo GitHub ou autogerenciados; permissões, acesso à rede e gestão do ambiente dependem da configuração.

Runners hospedados pelo GitHub reduzem a necessidade de manter hosts próprios. Com runners autogerenciados, a equipe continua responsável pelos hosts e pela segurança. Actions reutilizáveis podem ser combinadas em pipelines, mas também é preciso avaliar as permissões e a confiabilidade de Actions de terceiros.

```mermaid
graph LR
    A["Pull Request"] -- "Trigger (Gatilho)" --> B["GitHub Actions"]
    B -- "Lint / Test" --> C["Verificação de Status"]
    C -- "Aprovado" --> D["Permitir Merge"]
    D -- "Merge" --> E["Build da Imagem de Produção"]
```

## Capítulo 5: GitOps — Gerenciamento de estado com abordagem pull

GitOps é uma prática operacional que declara o estado desejado dos sistemas gerenciados, obtém esse estado de uma fonte versionada por meio de agentes e o reconcilia continuamente com o estado real. O OpenGitOps descreve os princípios como declarativo, versionado e imutável, obtido automaticamente e reconciliado continuamente. Um repositório Git pode ser a fonte do estado desejado dos recursos gerenciados; isso não significa que todos os dados e segredos do sistema devam estar em um único repositório.

Implantações sem um agente GitOps podem aplicar alterações ao ambiente de destino a partir de um pipeline de CI/CD. Esse pipeline pode ter credenciais do ambiente, portanto suas permissões precisam ser gerenciadas. Em qualquer modelo, alterações manuais em produção podem criar drift entre a configuração declarada e o estado real.

Ferramentas como Argo CD e Flux podem implementar um modelo pull em que agentes obtêm e reconciliam o estado desejado.

1. **Definição declarativa**: Declare o estado desejado da infraestrutura e dos aplicativos gerenciados por meio de manifestos Kubernetes, gráficos Helm ou configurações semelhantes.
2. **Obtenção automática**: Um agente GitOps obtém o estado desejado de uma fonte como um repositório Git. A frequência de consulta e o método de notificação dependem da configuração da ferramenta.
3. **Reconciliação contínua**: Se os estados declarado e real forem diferentes, o agente detecta a diferença e tenta sincronizar em direção ao estado desejado conforme a política configurada. A sincronização pode falhar ou exigir aprovação ou configuração adicional.

```mermaid
graph TD
    A["Git do Código da Aplicação"] -- "Pipeline de CI" --> B["Registro de Contêineres"]
    B -- "Atualização de Imagem" --> C["Repositório Git de Manifestos"]
    D["Desenvolvedor"] -- "Commit de Mudança de Configuração" --> C
    C -- "Monitoramento (Pull)" --> E["ArgoCD (No Cluster Kubernetes)"]
    E -- "Aplicação do Estado" --> F["Ambiente de Produção"]
    E -- "Autorreparação" --> F
```

Com GitOps, as equipes podem revisar e registrar no Git as alterações do estado desejado e implantá-las por meio da reconciliação dos agentes. Para reverter uma alteração, podem restaurar a configuração desejada para um estado anterior no Git e sincronizar novamente. Isso pode não ser imediato; erros de sincronização ou mudanças em bancos de dados podem impedir uma recuperação segura apenas revertendo o Git.

## Conclusão: Tornando os Lançamentos "Chatos"

Práticas maduras de CI/CD e GitOps buscam tornar os lançamentos mais previsíveis por meio de procedimentos verificáveis e reproduzíveis.

Dos uploads manuais por FTP e das práticas XP aos plugins do Jenkins, à padronização de ambientes com Docker, aos runners gerenciados do GitHub Actions e à reconciliação contínua de agentes GitOps, essas mudanças fazem parte do esforço para reduzir trabalho manual e ajudar desenvolvedores a se concentrarem em tarefas valiosas.

A tecnologia e as práticas operacionais continuarão mudando. Automatizar tarefas repetitivas e entregar valor verificando a qualidade continuam sendo ideias úteis ao projetar CI/CD.

## Referências

- [Docker Docs: Continuous integration with Docker](https://docs.docker.com/build/ci/)
- [GitHub Docs: Understanding GitHub Actions](https://docs.github.com/en/actions/get-started/understand-github-actions)
- [GitHub Docs: Self-hosted runners reference](https://docs.github.com/en/actions/reference/runners/self-hosted-runners)
- [OpenGitOps: GitOps Principles](https://opengitops.dev/)
- [Argo CD: Automated Sync Policy](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/)
