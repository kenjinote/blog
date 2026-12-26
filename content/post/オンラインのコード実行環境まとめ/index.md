---
title: '【言語別】ブラウザで使えるオンラインプログラミング環境まとめ'
slug: "オンラインのコード実行環境まとめ"
date: 2023-04-09T14:01:00+09:00
lastmod: 2026-12-26
tags: ["オンライン", "コード実行環境", "プログラミング"]
draft: false
image: "img.webp"
categories: ["programming"]
description: '環境構築不要で手軽にプログラミングを始められる、便利なオンラインコード実行環境を言語別（Python、JavaScript、C++など）にまとめました。Google ColabやAWS Cloud9などの特徴を詳しく解説します。'
---

## Python

- [Google Colaboratory](https://colab.research.google.com/#create=true)

Google Colaboratory（コラボラトリー）とは、オンライン上で実行可能なPythonの実行環境。

- GPUを利用できる場合がありますが、利用可否や上限はリソースの提供状況と利用状況によって変わります（[Google Colabの案内](https://colab.research.google.com/notebooks/pro.ipynb)）。
- Colab ノートブックを使用すると、実行可能コードとリッチテキスト（画像、HTML、LaTeX なども可）を 1 つのドキュメントで記述可能。

Jupyter Notebookをベースにしている。

## [Rust](https://kenji.blog/p/webassembly-wasm-current-future/)

- [Rust Playground](https://play.rust-lang.org/?version=stable&mode=debug&edition=2021)

## JavaScript

- [JavaScript Playground](https://playcode.io/)

## [Java](https://kenji.blog/p/programming-languages-history-paradigm-evolution/)

- [paiza.IO Online Java compiler](https://paiza.io/en/projects/new?language=java)

## Haskell

- [Haskell Playground](https://play.haskell.org/)

## Swift

- [Online Swift Playground](https://online.swiftplayground.run/)

## C++
- [C++のオンラインコンパイラー](https://www.onlinegdb.com/online_c++_compiler)

## その他

- [AWS Cloud9](https://aws.amazon.com/cloud9/)

Amazon AWSが提供するオンライン統合開発環境です。Node.js、JavaScript、Python、PHP、Ruby、[Go](https://kenji.blog/p/programming-languages-history-paradigm-evolution/)、C++ などの開発に使えます。AWS Cloud9は2024年7月25日以降、新規顧客には提供されていません。既存顧客は引き続き利用できます（[AWSのお知らせ](https://aws.amazon.com/jp/blogs/devops/how-to-migrate-from-aws-cloud9-to-aws-ide-toolkits-or-aws-cloudshell/)）。対応言語の概要は[プログラミング言語の記事](https://kenji.blog/p/programming-languages-history-paradigm-evolution/)も参照してください。

- [Visual Studio Code for the Web](https://vscode.dev/)

Microsoftが提供するブラウザー版の開発環境です。ブラウザーのサンドボックス内ではターミナルとデバッガーを使えないため、RustやGoなどのアプリをブラウザー内でコンパイル・実行・デバッグすることはできません。一方、[Remote Tunnels](https://code.visualstudio.com/docs/remote/vscode-web)を使えば、リモートマシンに接続してその計算資源上でコードを実行できます。

- [paiza.IO](https://paiza.io/en/)

C、C++、[Java](https://kenji.blog/p/programming-languages-history-paradigm-evolution/)、Ruby、Python、PHP、Perlなど、多くの主要言語に対応したオンライン実行環境。

- [CodePen](https://codepen.io/)

HTML,CSS,JavaScriptのオンライン実行環境。
