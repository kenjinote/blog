---


title: "Generar un .gitignore con el comando dotnet"
slug: "dotnetComandoで.gitignoreを生成する"
date: 2022-09-13T00:25:12+09:00
tags: ["dotnet","git"]
draft: false
image: "img_1.webp"
categories: ["tools-development-environment"]
description: "Crea un .gitignore para tu proyecto con el SDK de .NET, instala el SDK LTS vigente y evita sobrescribir por accidente un archivo existente."
---
## Instalar el SDK de .NET

`dotnet new gitignore` es una plantilla incluida en el SDK de .NET. A 12 de diciembre de 2026, .NET 10 es la versión LTS con soporte. El soporte de .NET 6 terminó el 12 de noviembre de 2024, así que no lo uses en una instalación nueva.

En Windows puedes instalar el SDK de .NET 10 con WinGet. Abre la terminal como administrador si lo vas a instalar para todo el sistema.

```powershell
winget install Microsoft.DotNet.SDK.10
```

Comprueba los SDK instalados con:

```sh
dotnet --list-sdks
```

## Generar .gitignore

En la terminal, ve a la raíz del repositorio y ejecuta:

```sh
dotnet new gitignore
```

El comando crea `.gitignore`. Revisa el archivo antes de confirmarlo en Git. La plantilla se distribuye con el SDK, por lo que sus reglas pueden cambiar entre versiones. Este fragmento se generó con .NET SDK 10.0.401:

```gitignore
# dotenv files
.env

# Build results
[Bb]in/
[Oo]bj/
.vs/
```

Si ya existe un `.gitignore`, el comando se detiene con el código de salida 73 y conserva el archivo. Si quieres reemplazarlo, revisa o guarda una copia antes y usa `--force` de forma intencionada. Puedes anticipar la operación con `--dry-run`.

Añadir a `.gitignore` un archivo que Git ya sigue no hace que deje de estar en el índice.

## Referencias

- [Instalar .NET en Windows](https://learn.microsoft.com/es-es/dotnet/core/install/windows)
- [Política de soporte de .NET](https://dotnet.microsoft.com/es-es/platform/support/policy/dotnet-core)
- [Plantillas predeterminadas de dotnet new](https://learn.microsoft.com/es-es/dotnet/core/tools/dotnet-new-sdk-templates)

Información comprobada: 12 de diciembre de 2026.
