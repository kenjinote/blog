---
title: '【依語言分類】在瀏覽器中使用的線上程式設計環境'
slug: "線上の程式碼執行環境まとめ"
date: 2023-04-09T14:01:00+09:00
lastmod: 2026-12-26
tags: ["線上", "程式碼執行環境", "程式設計"]
draft: false
image: "img.webp"
categories: ["programming"]
description: '依語言（Python、JavaScript、C++ 等）整理了免建置環境就能輕鬆開始寫程式的實用線上程式碼執行環境。詳細解說 Google Colab 與 AWS Cloud9 等平台的特色。'
---

## Python

- [Google Colaboratory](https://colab.research.google.com/#create=true)

Google Colaboratory 是一個可線上執行的 Python 執行環境。

- 有時可以使用 GPU，但可用性與使用限制會依資源供應和使用情況而異（[Google Colab 說明](https://colab.research.google.com/notebooks/pro.ipynb)）。
- 使用 Colab 筆記本，可以在單一文件中撰寫可執行的程式碼與富文本（包括圖片、HTML、LaTeX 等）。

以 Jupyter Notebook 為基礎。

## [Rust](https://kenji.blog/zh-tw/p/webassembly-wasm-current-future/)

- [Rust Playground](https://play.rust-lang.org/?version=stable&mode=debug&edition=2021)

## JavaScript

- [JavaScript Playground](https://playcode.io/)

## [Java](https://kenji.blog/zh-tw/p/programming-languages-history-paradigm-evolution/)

- [paiza.IO Online Java compiler](https://paiza.io/en/projects/new?language=java)

## Haskell

- [Haskell Playground](https://play.haskell.org/)

## Swift

- [Online Swift Playground](https://online.swiftplayground.run/)

## C++
- [C++ compiler](https://www.onlinegdb.com/online_c++_compiler)

## 其他

- [AWS Cloud9](https://aws.amazon.com/cloud9/)

由 Amazon Web Services 提供的線上整合開發環境，可用於 Node.js、JavaScript、Python、PHP、Ruby、[Go](https://kenji.blog/zh-tw/p/programming-languages-history-paradigm-evolution/) 和 C++ 等語言的開發。AWS Cloud9 自 2024 年 7 月 25 日起不再開放新客戶使用，現有客戶仍可繼續使用（[AWS 公告](https://aws.amazon.com/blogs/devops/how-to-migrate-from-aws-cloud9-to-aws-ide-toolkits-or-aws-cloudshell/)）。語言概覽也可參考我們的[程式語言文章](https://kenji.blog/zh-tw/p/programming-languages-history-paradigm-evolution/)。

- [Visual Studio Code for the Web](https://vscode.dev/)

Microsoft 提供的瀏覽器開發環境。瀏覽器沙箱沒有終端機和偵錯工具，因此無法在瀏覽器內編譯、執行或偵錯 Rust、Go 應用程式。不過，可透過 [Remote Tunnels](https://code.visualstudio.com/docs/remote/vscode-web) 連線到另一台電腦，使用其運算資源。

- [paiza.IO](https://paiza.io/en/)

支援 C、C++、[Java](https://kenji.blog/zh-tw/p/programming-languages-history-paradigm-evolution/)、Ruby、Python、PHP、Perl 等多種常用語言的線上執行環境。

- [CodePen](https://codepen.io/)

HTML、CSS、JavaScript 的線上執行環境。
