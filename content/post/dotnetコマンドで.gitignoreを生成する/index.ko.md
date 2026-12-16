---



title: ".NET SDK로 .gitignore 만들기"
slug: "dotnet명령어で.gitignoreを生成する"
date: 2022-09-13T00:25:12+09:00
tags: ["dotnet","git"]
draft: false
image: "img_1.webp"
categories: ["tools-development-environment"]
description: "지원 중인 LTS .NET SDK를 설치하고 프로젝트 .gitignore를 생성하는 방법을 설명합니다. 기존 파일을 실수로 덮어쓰지 않는 동작과 SDK별 템플릿 차이도 다룹니다."
---
## .NET SDK 설치

`dotnet new gitignore`는 .NET SDK에 포함된 템플릿입니다. 2026년 12월 12일 기준, .NET 10은 지원 중인 LTS 릴리스입니다. .NET 6 지원은 2024년 11월 12일 종료되었으므로 새 설치에는 사용하지 마세요.

Windows에서는 WinGet으로 .NET 10 SDK를 설치할 수 있습니다. 시스템 전체에 설치하려면 관리자 권한으로 터미널을 엽니다.

```powershell
winget install Microsoft.DotNet.SDK.10
```

설치된 SDK는 다음 명령으로 확인합니다.

```sh
dotnet --list-sdks
```

## .gitignore 생성

터미널에서 저장소 루트로 이동한 다음 실행합니다.

```sh
dotnet new gitignore
```

명령이 `.gitignore` 파일을 생성합니다. 커밋하기 전에 내용을 검토하세요. 템플릿은 SDK와 함께 배포되므로 규칙은 SDK 버전에 따라 바뀔 수 있습니다. 아래는 .NET SDK 10.0.401에서 생성된 파일의 일부입니다.

```gitignore
# dotenv files
.env

# Build results
[Bb]in/
[Oo]bj/
.vs/
```

`.gitignore`가 이미 있으면 명령은 종료 코드 73으로 중단되고 기존 파일을 보존합니다. 의도적으로 교체하려면 먼저 파일을 검토하거나 백업한 뒤 `--force`를 사용하세요. `--dry-run`으로 실행 전 작업 요약을 볼 수 있습니다.

이미 Git이 추적 중인 파일을 `.gitignore`에 추가해도 Git 인덱스에서 제거되지는 않습니다.

## 참고 자료

- [Windows에 .NET 설치](https://learn.microsoft.com/ko-kr/dotnet/core/install/windows)
- [.NET 지원 정책](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core)
- [dotnet new 기본 템플릿](https://learn.microsoft.com/ko-kr/dotnet/core/tools/dotnet-new-sdk-templates)

정보 확인일: 2026년 12월 12일.
