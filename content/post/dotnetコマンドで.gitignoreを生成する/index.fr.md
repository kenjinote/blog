---
title: "Créer un .gitignore avec la commande dotnet"
slug: "dotnetCommandeで.gitignoreを生成する"
date: 2022-09-13T00:25:12+09:00
tags: ["dotnet","git"]
draft: false
image: "img_1.webp"
categories: ["tools-development-environment"]
description: "Créez un .gitignore avec le SDK .NET, installez le SDK LTS actuel et évitez d’écraser par erreur un fichier existant."
---
## Installer le SDK .NET

`dotnet new gitignore` est un modèle fourni avec le SDK .NET. Au 12 décembre 2026, .NET 10 est la version LTS prise en charge. Le support de .NET 6 a pris fin le 12 novembre 2024 ; ne l’utilisez donc pas pour une nouvelle installation.

Sous Windows, installez le SDK .NET 10 avec WinGet. Ouvrez le terminal en tant qu’administrateur si vous effectuez une installation à l’échelle du système.

```powershell
winget install Microsoft.DotNet.SDK.10
```

Vérifiez les SDK installés avec :

```sh
dotnet --list-sdks
```

## Générer .gitignore

Dans le terminal, placez-vous à la racine du dépôt et exécutez :

```sh
dotnet new gitignore
```

La commande crée `.gitignore`. Vérifiez le fichier avant de l’ajouter au dépôt. Le modèle est livré avec le SDK ; ses règles peuvent donc changer d’une version à l’autre. Cet extrait a été généré avec le SDK .NET 10.0.401 :

```gitignore
# dotenv files
.env

# Build results
[Bb]in/
[Oo]bj/
.vs/
```

Si un fichier `.gitignore` existe déjà, la commande s’arrête avec le code de sortie 73 et le conserve. Pour le remplacer volontairement, vérifiez-le ou sauvegardez-le, puis utilisez `--force`. L’option `--dry-run` permet de prévisualiser l’opération.

Ajouter à `.gitignore` un fichier déjà suivi par Git ne le retire pas de l’index.

## Références

- [Installer .NET sur Windows](https://learn.microsoft.com/fr-fr/dotnet/core/install/windows)
- [Politique de support .NET](https://dotnet.microsoft.com/fr-fr/platform/support/policy/dotnet-core)
- [Modèles par défaut de dotnet new](https://learn.microsoft.com/fr-fr/dotnet/core/tools/dotnet-new-sdk-templates)

Informations vérifiées le 12 décembre 2026.
