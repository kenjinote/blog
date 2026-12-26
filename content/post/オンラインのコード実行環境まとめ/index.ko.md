---





title: '[언어별] 브라우저에서 사용하는 온라인 프로그래밍 환경'
slug: "온라인の코드 실행 환경まとめ"
date: 2023-04-09T14:01:00+09:00
lastmod: 2026-12-26
tags: ["온라인", "코드 실행 환경", "프로그래밍"]
draft: false
image: "img.webp"
categories: ["programming"]
description: '환경 구축 없이 손쉽게 프로그래밍을 시작할 수 있는 편리한 온라인 코드 실행 환경을 언어별(Python, JavaScript, C++ 등)로 정리했습니다. Google Colab이나 AWS Cloud9 등의 특징을 자세히 해설합니다.'
---






## Python

- [Google Colaboratory](https://colab.research.google.com/#create=true)

Google Colaboratory(콜라보래토리)란, 온라인상에서 실행 가능한 Python 실행 환경.

- GPU를 사용할 수 있는 경우도 있지만, 사용 가능 여부와 한도는 리소스 상황과 사용량에 따라 달라집니다([Google Colab 안내](https://colab.research.google.com/notebooks/pro.ipynb)).
- Colab 노트북을 사용하면 실행 가능한 코드와 리치 텍스트(이미지, HTML, LaTeX 등도 가능)를 하나의 문서로 작성 가능.

Jupyter Notebook을 기반으로 하고 있다.

## [Rust](https://kenji.blog/ko/p/webassembly-wasm-current-future/)

- [Rust Playground](https://play.rust-lang.org/?version=stable&mode=debug&edition=2021)

## JavaScript

- [JavaScript Playground](https://playcode.io/)

## [Java](https://kenji.blog/ko/p/programming-languages-history-paradigm-evolution/)

- [paiza.IO Online Java compiler](https://paiza.io/en/projects/new?language=java)

## Haskell

- [Haskell Playground](https://play.haskell.org/)

## Swift

- [Online Swift Playground](https://online.swiftplayground.run/)

## C++
- [C++ compiler](https://www.onlinegdb.com/online_c++_compiler)

## 기타

- [AWS Cloud9](https://aws.amazon.com/cloud9/)

Amazon Web Services가 제공하는 온라인 통합 개발 환경입니다. Node.js, JavaScript, Python, PHP, Ruby, [Go](https://kenji.blog/ko/p/programming-languages-history-paradigm-evolution/), C++ 등의 언어로 개발할 수 있습니다. AWS Cloud9은 2024년 7월 25일부터 신규 고객에게 제공되지 않지만 기존 고객은 계속 사용할 수 있습니다([AWS 안내](https://aws.amazon.com/blogs/devops/how-to-migrate-from-aws-cloud9-to-aws-ide-toolkits-or-aws-cloudshell/)). 언어 개요는 [프로그래밍 언어 글](https://kenji.blog/ko/p/programming-languages-history-paradigm-evolution/)도 참고하세요.

- [Visual Studio Code for the Web](https://vscode.dev/)

Microsoft가 제공하는 브라우저 기반 개발 환경입니다. 브라우저 샌드박스에서는 터미널과 디버거를 사용할 수 없어 Rust나 Go 앱을 브라우저 안에서 컴파일·실행·디버깅할 수 없습니다. 다만 [Remote Tunnels](https://code.visualstudio.com/docs/remote/vscode-web)를 이용하면 다른 컴퓨터에 연결해 그 컴퓨팅 자원으로 코드를 실행할 수 있습니다.

- [paiza.IO](https://paiza.io/en/)

C, C++, [Java](https://kenji.blog/ko/p/programming-languages-history-paradigm-evolution/), Ruby, Python, PHP, Perl 등 여러 주요 언어를 지원하는 온라인 실행 환경.

- [CodePen](https://codepen.io/)

HTML, CSS, JavaScript의 온라인 실행 환경.
