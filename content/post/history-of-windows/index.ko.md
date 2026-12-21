---
title: "Windows의 역사: MS-DOS에서 NT 아키텍처까지"
description: "명령줄 환경에서 NT 기반의 현대적 운영체제까지 Windows의 발전"
slug: "history-of-windows"
date: "2026-09-23T02:00:00+09:00"
image: "eyecatch.jpg"
categories:
    - "technology"
    - "computer-science"
tags:
    - "windows"
    - "microsoft"
    - "os"
    - "history"
---

Windows는 개인용 컴퓨터의 역사에서 큰 역할을 해 왔습니다. 전 세계에서 사무 작업, PC 게임, 소프트웨어 개발에 사용됩니다. 이 글에서는 명령줄 환경에서 그래픽 인터페이스를 거쳐 현대 Windows의 기반인 NT 아키텍처에 이르기까지의 변화를 살펴봅니다.

## 1. 초기: MS-DOS와 Windows의 탄생

Windows의 역사를 이해하려면 먼저 MS-DOS를 살펴볼 필요가 있습니다. 1980년대 초 개인용 컴퓨터는 키보드로 명령을 입력하는 문자 기반 인터페이스(CUI)로 조작하는 것이 일반적이었습니다. IBM은 Microsoft에 IBM PC용 운영 체제 공급을 요청했습니다. Microsoft는 Seattle Computer Products가 개발한 86-DOS를 라이선스한 뒤 IBM과 협력해 PC DOS 1.0으로 다듬었습니다. 이후 Microsoft는 운영 체제의 권리를 취득하고 IBM 호환 PC 제조사에 MS-DOS라는 이름으로 라이선스했습니다. IBM 호환 PC가 보급되면서 MS-DOS는 널리 쓰이는 PC 운영 체제가 되었습니다.

Apple Lisa(1983)와 Macintosh(1984)는 마우스로 조작하는 그래픽 인터페이스가 개인용 컴퓨터에서 지닌 가능성을 보여 주었습니다. 그러나 Microsoft는 이미 1983년에 Windows를 발표했으므로 그래픽 인터페이스를 둘러싼 경쟁은 Macintosh 출시 전에 시작되었습니다.

### Windows 1.0 (1985)

1985년에 출시된 Windows 1.0은 MS-DOS 위에서 실행되는 그래픽 운영 환경이었습니다. 창을 겹칠 수 없어 나란히 배열해야 했습니다. 마우스로 조작하는 인터페이스와 기존 MS-DOS 프로그램의 제한적인 멀티태스킹을 제공했지만, 이후 Windows 버전에 비해 기능은 제한적이었습니다.

### Windows 2.0 (1987)과 Windows 3.0 (1990)

Windows 2.0에서는 창을 겹쳐 표시할 수 있어 그래픽 환경의 사용성이 나아졌습니다. Windows용 Excel은 1987년에, Windows용 Word는 1989년에 출시됐습니다. 이런 앱들은 업무에서 Windows를 활용하는 기반이 됐습니다.

1990년 출시된 Windows 3.0은 VGA 그래픽을 지원하고 더 세련된 인터페이스를 제공했습니다. Computer History Museum은 이를 상업적으로 성공한 첫 Windows 버전으로 설명합니다. 이 버전의 보급은 PC에서 Windows 그래픽 환경의 확산에 기여했습니다.

### Windows 3.1 (1992)

Windows 3.1은 TrueType 글꼴을 지원했습니다. 일본에서는 DOS/V의 등장과 Windows의 보급도 공통 플랫폼으로 옮겨 가는 더 큰 흐름의 일부였습니다. 자체 규격을 가진 NEC PC-9800 시리즈가 강한 위치를 차지하던 일본 시장에도 변화의 조짐이 나타나기 시작했습니다.

## 2. 혁명: Windows 95와 인터넷 시대의 개막

1995년은 기술 업계에서 가장 열광적인 해 가운데 하나로 기억됩니다. 그 중심에는 Windows 95가 있었습니다.

### 완전히 새로운 사용자 인터페이스

Windows 95는 Program Manager와 File Manager를 없애고 지금도 익숙한 시작 버튼, 작업 표시줄, 바탕 화면을 도입했습니다. 초보자도 응용 프로그램을 실행하고 파일을 관리하기 쉬워졌습니다.

### 플러그 앤 플레이와 32비트 전환

Windows 95는 Plug and Play(PnP) 지원을 확대했습니다. PnP는 호환되는 장치를 식별하고 리소스를 설정하며 사용 가능한 드라이버를 자동으로 불러오도록 설계됐습니다. 지원되는 주변기기를 추가하기 쉬워졌지만, 호환 하드웨어와 드라이버가 필요했습니다. Windows 95는 32비트 지원도 확대해 32비트 앱에 선점형 멀티태스킹을 제공했습니다. 16비트 앱과의 호환성도 유지했으므로 모든 프로그램이 같은 방식으로 실행된 것은 아닙니다.

### 인터넷 연결

Internet Explorer 1은 Windows 95의 첫 OEM 버전에 포함되었고, 이후 OSR1에는 Internet Explorer 2가 포함되었습니다. 브라우저를 함께 제공한 것도 PC에서 웹을 이용하는 환경을 넓히는 데 기여했습니다.

```mermaid
graph TD
    DOS["MS-DOS"] --> W95["Windows 95 (9x 커널)"]
    W95 --> W98["Windows 98"]
    W98 --> WME["Windows Me (마지막 9x 버전)"]
    VMS["VMS OS 개념"] --> NT["Windows NT (NT 커널)"]
    NT --> W2K["Windows 2000"]
    W2K --> WXP["Windows XP (NT 기반 통합)"]
```

## 3. 9x 계열의 종말과 NT의 부상

Windows 95의 성공 이후 Microsoft는 소비자용 9x 계열과 기업용 NT 계열을 병행해 개발했습니다.

### Windows 98 (1998)과 Windows Me (2000)

Windows 98은 USB 지원을 넓히고 Active Desktop 등으로 인터넷 통합을 강화해 Windows 95를 발전시켰습니다. Windows Me(Millennium Edition)는 시스템 복원과 향상된 미디어 플레이어 등 가정용 기능을 추가했습니다.

9x 계열은 MS-DOS와 16비트 Windows 코드를 포함한 기존 소프트웨어와의 호환성을 유지했습니다. Windows 95는 Windows 3.1보다 안정성이 높아졌지만, 16비트 앱은 여전히 같은 주소 공간을 공유하고 협력형 멀티태스킹으로 실행됐습니다. 반면 32비트 앱은 별도 주소 공간과 선점형 스케줄링을 사용했습니다. 앱이나 드라이버의 오류가 시스템 전체에 영향을 줄 수 있어 안정성은 계속 과제였습니다.

### Windows NT의 발전

1993년에 출시된 Windows NT(New Technology)는 9x 계열과 다른 설계를 따랐습니다. Microsoft는 DEC의 VMS 개발에 참여했던 David Cutler를 영입해 새로운 이식성 높은 운영체제 개발을 맡겼습니다. 이 작업에서 Windows NT가 탄생했습니다.

NT는 메모리 보호, 보안 기능, 멀티프로세서 지원을 갖춘 32비트 운영체제로 설계됐으며 다양한 하드웨어 플랫폼에서 실행될 수 있도록 이식성도 고려했습니다. 초기 하드웨어 요구 사항이 높아 가정용 PC에서의 사용은 제한적이었습니다. Windows NT 4.0은 Windows 95와 비슷한 인터페이스를 채택했습니다. 2000년 2월 Microsoft는 Windows 2000 Professional, Server, Advanced Server를 전 세계에 출시해 기업용 PC와 서버를 지원했습니다.

## 4. Windows XP와 NT 기반으로의 전환

2001년 Microsoft는 가정용 Home Edition과 기업용 Professional 에디션으로 Windows XP를 출시했습니다. 당시 Microsoft는 Windows 2000의 기반을 가정용 PC에도 제공하는 제품이라고 설명했습니다.

Windows XP는 소비자용 제품으로 Windows Me의 뒤를 이었지만, 기술적 기반은 Windows 2000과 마찬가지로 NT 계열이었으며 Me의 커널을 물려받지 않았습니다. Home Edition과 Professional은 모두 NT 기반이어서 가정용 PC에도 NT 기반 환경을 제공했습니다.

Windows XP는 “Luna” 인터페이스와 향상된 멀티미디어 기능을 제공하고 디지털 카메라와 무선 네트워크를 지원했습니다. Windows XP에 대한 Microsoft의 연장 지원은 2014년 4월 8일 종료됐습니다.

## 5. 보안과 현대화: Vista에서 Windows 7까지

Microsoft는 Windows XP의 수명 주기 동안 보안 개선을 계속했습니다. Microsoft는 2004년에 출시된 Service Pack 2를 Windows의 기본 보안 수준을 높이기 위한 대규모 노력이라고 설명했습니다. 이후 Windows Vista에는 UAC와 같은 보안 기능이 추가됐습니다.

### Windows Vista (2006–2007)

기업용 볼륨 라이선스 제공은 2006년 11월 30일 시작되었고, 일반 소비자용 출시는 2007년 1월 30일이었습니다.

Windows Vista는 사용자 계정 컨트롤(UAC) 같은 보안 기능을 도입하고 반투명한 Aero 인터페이스를 채택했습니다. 일부 사용자는 UAC 확인 창이 지나치게 잦고 번거롭다고 느꼈으며, 당시 일부 PC에서 느린 성능을 유발한다는 이유로 하드웨어 요구 사항도 비판받았습니다. 다만 Vista를 상업적 실패로 단정하는 것은 정확하지 않습니다. Microsoft는 출시 후 1년이 조금 지난 시점에 Vista 라이선스 1억 4천만 개 이상이 설치되었다고 발표했습니다.

### Windows 7 (2009)

Windows 7은 작업 표시줄과 사용 경험을 개선했습니다. Microsoft는 더 빠른 시작·복귀·종료와 향상된 전원 관리를 주요 개선점으로 제시했습니다. Microsoft에 따르면 Windows 7 라이선스 판매는 2010년 7월 1억 7,500만 개를 넘었고, 회사는 2011년에 기업 도입이 늘고 있다고 밝혔습니다.

## 6. 터치 인터페이스 실험: Windows 8에서 Windows 10까지

2010년대에는 Apple iPad 같은 태블릿과 스마트폰이 등장하면서 터치 조작이 새로운 컴퓨팅 트렌드가 되었습니다.

### Windows 8 (2012)과 Windows 8.1 (2013)

Windows 8은 태블릿과 PC를 하나의 경험으로 묶으려 했습니다. 시작 버튼을 없애고 당시 Modern UI라고 불린 타일형 전체 화면 인터페이스를 전면에 내세웠습니다. 일부 기존 PC 사용자는 이 변화에 혼란을 느꼈습니다. Windows 8.1은 시작 버튼을 되살리고 사용 경험을 조정했지만, 통합된 설계는 사용자에게 새로운 조작 방식을 요구했습니다.

### Windows 10 (2015)

Windows 10은 기존 데스크톱을 유지하면서 시작 메뉴를 되살렸습니다. 터치 기능도 제공하고 가상 데스크톱을 기본 시스템 기능으로 추가했습니다.

Microsoft는 Windows 10을 지속적으로 업데이트되는 서비스로 제공하겠다고 밝혔습니다. 초기 계획은 기능 업데이트를 연 2회 제공하는 것이었지만 이후 주기가 바뀌었습니다. Windows 10 Home과 Pro 지원은 2025년 10월 14일 종료되었으며, 장기 서비스 채널 등 일부 에디션은 별도의 수명 주기를 따릅니다.

2016년 Anniversary Update에서 Windows 10에 WSL이 추가되어 Linux 명령줄 도구를 Windows에서 실행할 수 있게 됐습니다. 이후 나온 WSL 2는 Linux 커널을 사용합니다. 기능과 구현 방식은 버전에 따라 다릅니다. 개발자는 Windows와 Linux 도구를 함께 사용할 수 있습니다. [WSL 설정 안내](/ko/p/wsl2-ultimate-development-setup-guide/)를 참고하세요.

## 7. 현재: Windows 11과 AI

Windows 11은 2021년 10월 5일 일반 제공을 시작했습니다. 시작 메뉴와 작업 표시줄을 포함해 인터페이스 여러 부분이 바뀌었으며, 시작 버튼은 중앙에 배치되고 둥근 모서리 디자인이 적용됐습니다.

Microsoft는 Windows 11에 AI 관련 기능을 계속 추가하고 있습니다. Copilot 앱을 사용할 수 있고 Copilot+ PC에서는 기기에서 실행되는 AI 기능을 제공합니다. 이용 가능 여부는 에디션, 기기, 지역, 업데이트에 따라 다릅니다.

## 맺음말

Windows는 MS-DOS 위에서 실행되는 그래픽 환경으로 시작해 30여 년 동안 세계에서 사용되는 폭넓은 플랫폼으로 발전했습니다.

NT 기반으로 전환하면서 9x 계열에서 두드러졌던 불안정 문제를 크게 개선했고, 소비자용과 기업용 제품군도 통합했습니다. Windows는 클라우드 서비스, AI, Linux와의 통합에 맞추어 계속 변화하고 있습니다.

Windows의 역사는 PC 사용 방식의 변화와 함께 호환성을 유지하면서 기능과 구성을 발전시켜 온 과정을 보여줍니다. Start 버튼처럼 일상적으로 쓰는 요소에도 당시의 요구에 대응한 엔지니어들의 설계와 구현이 담겨 있습니다.
