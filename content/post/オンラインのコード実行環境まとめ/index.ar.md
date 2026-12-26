---
title: '[حسب اللغة] بيئات برمجة عبر الإنترنت تعمل من المتصفح'
slug: "متصل بالإنترنتのبيئة تنفيذ الكودまとめ"
date: 2023-04-09T14:01:00+09:00
lastmod: 2026-12-26
tags: ["عبر الإنترنت", "بيئة تنفيذ الأكواد", "برمجة"]
draft: false
image: "img.webp"
categories: ["programming"]
description: 'قمنا بتجميع بيئات مفيدة لتنفيذ الأكواد البرمجية عبر الإنترنت حسب اللغة (Python و JavaScript و C++ وما إلى ذلك)، والتي تتيح لك بدء البرمجة بسهولة دون الحاجة إلى إعداد بيئة. نشرح بالتفصيل ميزات خدمات مثل Google Colab و AWS Cloud9.'
---

## Python

- [Google Colaboratory](https://colab.research.google.com/#create=true)

بيئة Google Colaboratory هي بيئة لتنفيذ Python يمكن تشغيلها عبر الإنترنت.

- قد يتوفر استخدام GPU، لكن الإتاحة والحدود تعتمدان على الموارد المتاحة واستخدامك ([معلومات Google Colab](https://colab.research.google.com/notebooks/pro.ipynb)).
- باستخدام دفاتر Colab، يمكنك كتابة كود قابل للتنفيذ ونص غني (مثل الصور و HTML و LaTeX وما إلى ذلك) في مستند واحد.

وهي مبنية على Jupyter Notebook.

## [Rust](https://kenji.blog/ar/p/webassembly-wasm-current-future/)

- [Rust Playground](https://play.rust-lang.org/?version=stable&mode=debug&edition=2021)

## JavaScript

- [JavaScript Playground](https://playcode.io/)

## [Java](https://kenji.blog/ar/p/programming-languages-history-paradigm-evolution/)

- [paiza.IO Online Java compiler](https://paiza.io/en/projects/new?language=java)

## Haskell

- [Haskell Playground](https://play.haskell.org/)

## Swift

- [Online Swift Playground](https://online.swiftplayground.run/)

## C++
- [C++ compiler](https://www.onlinegdb.com/online_c++_compiler)

## أخرى

- [AWS Cloud9](https://aws.amazon.com/cloud9/)

بيئة تطوير متكاملة عبر الإنترنت تقدمها Amazon Web Services. يمكن استخدامها لتطوير تطبيقات بلغات مثل Node.js وJavaScript وPython وPHP وRuby و[Go](https://kenji.blog/ar/p/programming-languages-history-paradigm-evolution/) وC++. لم تعد AWS Cloud9 متاحة للعملاء الجدد منذ 25 يوليو 2024، بينما يستطيع العملاء الحاليون مواصلة استخدامها ([إعلان AWS](https://aws.amazon.com/blogs/devops/how-to-migrate-from-aws-cloud9-to-aws-ide-toolkits-or-aws-cloudshell/)). راجع أيضًا مقالنا عن [لغات البرمجة](https://kenji.blog/ar/p/programming-languages-history-paradigm-evolution/).

- [Visual Studio Code for the Web](https://vscode.dev/)

بيئة تطوير من Microsoft تعمل في المتصفح. لا يتوفر فيها الطرفية أو مصحح الأخطاء داخل عزل المتصفح، لذلك لا يمكن تجميع تطبيقات Rust أو Go وتشغيلها وتصحيحها هناك. لكن يمكن الاتصال بجهاز بعيد وتشغيل الكود على موارده باستخدام [Remote Tunnels](https://code.visualstudio.com/docs/remote/vscode-web).

- [paiza.IO](https://paiza.io/en/)

بيئة تنفيذ عبر الإنترنت تدعم العديد من اللغات الشائعة، مثل C وC++ و[Java](https://kenji.blog/ar/p/programming-languages-history-paradigm-evolution/) وRuby وPython وPHP وPerl.

- [CodePen](https://codepen.io/)

بيئة تنفيذ عبر الإنترنت لـ HTML و CSS و JavaScript.
