---
title: '[Par langage] Environnements de programmation en ligne dans le navigateur'
slug: "En ligneのEnvironnement d'exécution de codeまとめ"
date: 2023-04-09T14:01:00+09:00
lastmod: 2026-12-26
tags: ["En ligne", "Environnement d'exécution de code", "Programmation"]
draft: false
image: "img.webp"
categories: ["programming"]
description: 'Nous avons résumé les environnements d''exécution de code en ligne pratiques par langage (Python, JavaScript, C++, etc.), vous permettant de commencer facilement à programmer sans avoir besoin de configurer un environnement. Nous expliquons en détail les fonctionnalités de Google Colab, AWS Cloud9, etc.'
---

## Python

- [Google Colaboratory](https://colab.research.google.com/#create=true)

Google Colaboratory est un environnement d'exécution Python disponible en ligne.

- L’accès à un GPU peut être disponible, mais sa disponibilité et ses limites dépendent des ressources et de l’utilisation ([informations Google Colab](https://colab.research.google.com/notebooks/pro.ipynb)).
- Avec les notebooks Colab, vous pouvez écrire du code exécutable et du texte enrichi (images, HTML, LaTeX, etc.) dans un seul document.

Il est basé sur Jupyter Notebook.

## [Rust](https://kenji.blog/fr/p/webassembly-wasm-current-future/)

- [Rust Playground](https://play.rust-lang.org/?version=stable&mode=debug&edition=2021)

## JavaScript

- [JavaScript Playground](https://playcode.io/)

## [Java](https://kenji.blog/fr/p/programming-languages-history-paradigm-evolution/)

- [paiza.IO Online Java compiler](https://paiza.io/en/projects/new?language=java)

## Haskell

- [Haskell Playground](https://play.haskell.org/)

## Swift

- [Online Swift Playground](https://online.swiftplayground.run/)

## C++
- [C++ compiler](https://www.onlinegdb.com/online_c++_compiler)

## Autres

- [AWS Cloud9](https://aws.amazon.com/cloud9/)

Un environnement de développement intégré en ligne fourni par Amazon Web Services. Il permet de développer avec des langages comme Node.js, JavaScript, Python, PHP, Ruby, [Go](https://kenji.blog/fr/p/programming-languages-history-paradigm-evolution/) et C++. AWS Cloud9 n’est plus proposé aux nouveaux clients depuis le 25 juillet 2024 ; les clients existants peuvent continuer à l’utiliser ([annonce d’AWS](https://aws.amazon.com/blogs/devops/how-to-migrate-from-aws-cloud9-to-aws-ide-toolkits-or-aws-cloudshell/)). Consultez aussi notre article sur les [langages de programmation](https://kenji.blog/fr/p/programming-languages-history-paradigm-evolution/).

- [Visual Studio Code for the Web](https://vscode.dev/)

Un environnement de développement Microsoft accessible dans le navigateur. Le bac à sable du navigateur ne fournit ni terminal ni débogueur : il n’est donc pas possible d’y compiler, exécuter ou déboguer des applications Rust ou Go. En revanche, [Remote Tunnels](https://code.visualstudio.com/docs/remote/vscode-web) permet de se connecter à une autre machine et d’utiliser ses ressources de calcul.

- [paiza.IO](https://paiza.io/en/)

Un environnement d’exécution en ligne compatible avec de nombreux langages courants, dont C, C++, [Java](https://kenji.blog/fr/p/programming-languages-history-paradigm-evolution/), Ruby, Python, PHP et Perl.

- [CodePen](https://codepen.io/)

Un environnement d'exécution en ligne pour HTML, CSS et JavaScript.
