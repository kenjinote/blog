---
title: "Gerar um .gitignore com o comando dotnet"
slug: "dotnetComandoで.gitignoreを生成する"
date: 2022-09-13T00:25:12+09:00
tags: ["dotnet","git"]
draft: false
image: "img_1.webp"
categories: ["tools-development-environment"]
description: "Crie um .gitignore com o SDK do .NET, instale o SDK LTS atual e evite sobrescrever acidentalmente um arquivo existente."
---
## Instalar o SDK do .NET

`dotnet new gitignore` é um modelo incluído no SDK do .NET. Em 12 de dezembro de 2026, o .NET 10 é a versão LTS com suporte. O suporte ao .NET 6 terminou em 12 de novembro de 2024; portanto, não o use em uma nova instalação.

No Windows, instale o SDK do .NET 10 com o WinGet. Abra o terminal como administrador se a instalação for para todo o sistema.

```powershell
winget install Microsoft.DotNet.SDK.10
```

Confira os SDKs instalados com:

```sh
dotnet --list-sdks
```

## Gerar .gitignore

No terminal, acesse a raiz do repositório e execute:

```sh
dotnet new gitignore
```

O comando cria o arquivo `.gitignore`. Revise o arquivo antes de adicioná-lo ao repositório. O modelo acompanha o SDK, então suas regras podem mudar entre versões. Este trecho foi gerado com o SDK do .NET 10.0.401:

```gitignore
# dotenv files
.env

# Build results
[Bb]in/
[Oo]bj/
.vs/
```

Se já existir um `.gitignore`, o comando para com o código de saída 73 e preserva o arquivo. Para substituí-lo intencionalmente, revise ou faça uma cópia antes e use `--force`. A opção `--dry-run` permite pré-visualizar a operação.

Adicionar ao `.gitignore` um arquivo já rastreado pelo Git não o remove do índice.

## Referências

- [Instalar o .NET no Windows](https://learn.microsoft.com/pt-br/dotnet/core/install/windows)
- [Política de suporte do .NET](https://dotnet.microsoft.com/pt-br/platform/support/policy/dotnet-core)
- [Modelos padrão do dotnet new](https://learn.microsoft.com/pt-br/dotnet/core/tools/dotnet-new-sdk-templates)

Informações verificadas em 12 de dezembro de 2026.
