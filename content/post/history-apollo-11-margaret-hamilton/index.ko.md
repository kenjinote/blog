---
title: "인류를 달로 이끈 코드: 마거릿 해밀턴과 아폴로 11호의 소프트웨어 공학"
date: "2026-09-24T19:44:38+09:00"
description: "1969년 인류 최초의 달 착륙을 성공시킨 아폴로 11호. 그 이면에는 마거릿 해밀턴과 그녀의 팀이 개발한 견고한 소프트웨어가 있었습니다. 현대 소프트웨어 공학의 초석을 다진 그녀의 업적과 아폴로 유도 컴퓨터(AGC)의 소스 코드의 전모를 철저히 해설합니다."
slug: "history-apollo-11-margaret-hamilton"
categories: ["history"]
tags: ["apollo", "margaret-hamilton", "software-engineering"]
image: "eyecatch.jpg"
---

## 1. 서론: 달 착륙이라는 전대미문의 도전

1969년 7월 20일 미국 동부 일광절약시간에 아폴로 11호의 달 착륙선이 고요의 바다에 착륙했고, 선장 닐 암스트롱이 달 표면에 첫발을 내디뎠습니다. 착륙과 월면 활동은 [NASA 임무 기록](https://nssdc.gsfc.nasa.gov/planetary/lunar/apollo11info.html)에 정리되어 있습니다.

아폴로 유도 컴퓨터(AGC)는 달 착륙선과 사령선의 유도를 맡았으며, 당시 비교적 새로운 기술이었던 집적회로를 사용했습니다. 마거릿 해밀턴은 MIT 계기연구소에서 비행 소프트웨어 개발을 이끌었고, 실제 작업은 해밀턴과 동료들이 참여한 더 큰 팀이 수행했습니다. [MIT](https://news.mit.edu/2026/margaret-hamilton-computing-pioneer-dies-1007) [Computer History Museum](https://computerhistory.org/profile/margaret-hamilton/?key=margaret-hamilton) [NASA 컴퓨터 역사](https://www.nasa.gov/wp-content/uploads/static/history/computers/Ch2-5.html)

이 글은 AGC와 비행 소프트웨어, 그리고 해밀턴과 동료들의 작업을 살펴봅니다. 해밀턴은 소프트웨어 개발을 공학 작업으로 인정받도록 노력했고, 아폴로 팀은 이를 위한 실무 방법을 발전시켰습니다. [IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering)

***

## 2. 아폴로 유도 컴퓨터(AGC)란 무엇인가

아폴로의 유도·항법·제어 시스템은 센서 등에서 얻은 정보로 우주선의 위치와 속도를 계산하고 필요할 때 추진 계통에 제어 신호를 보냈습니다. 지상국은 무선으로 명령과 데이터를 전송하고 기체의 텔레메트리를 수신했습니다. 기내에서 실시간 처리와 시간 제약이 있는 제어를 수행하기 위해 사령선과 달 착륙선에 각각 AGC가 탑재되었습니다. [NASA Apollo News Reference](https://www.nasa.gov/wp-content/uploads/static/history/alsj/LM08_Guidance-Navigation-Control_ppGN1-48.pdf#page=41)

### 하드웨어의 제약과 독자적인 아키텍처

AGC는 집적회로(IC)를 대대적으로 채택한 초창기 컴퓨터 중 하나입니다. 그 사양은 현대의 기준에서 보면 놀라울 정도로 빈약했습니다.

- **클럭 주파수**: 1.024 MHz (마스터 오실레이터: 2.048 MHz)
- **RAM (Erasable Memory)**: 2,048워드(각 16비트 워드는 데이터 15비트와 홀수 패리티 1비트로 구성, 총 약 4 KiB)
- **ROM (Fixed Memory)**: 36,864워드(약 72킬로바이트)
- **무게**: 약 32kg
[AGC 사양 및 NASA 컴퓨터 역사](https://www.nasa.gov/wp-content/uploads/static/history/computers/Ch2-5.html)

이 제한된 리소스로 실시간 궤도 계산, 스러스터 제어, 디스플레이 묘사, 우주비행사의 입력 처리를 동시에 해내야만 했습니다.

### 코어 로프 메모리: 물리적으로 엮인 코드

Raytheon의 숙련 작업자들이 도선을 손으로 꿰었습니다. AGC 프로젝트 관계자들은 훗날 일부 엔지니어가 여성 작업자들을 “Little Old Ladies”라고 불렀다고 회고했습니다. [MIT AGC conference recording](https://infinite.mit.edu/video/apollo-guidance-computer-project-mit-conference-series-part-3-11302001/)

고정 메모리에 넣을 소프트웨어는 로프를 제조하고 시험할 수 있도록 임무 수개월 전에 납품해야 했습니다. 봉인된 모듈을 바꾸려면 배선을 다시 해야 하므로 쉽지 않았지만, 제조가 끝나기 전에 발견한 오류는 공장에서 수정할 수 있었습니다. 따라서 변경의 어려움은 조기 검증을 강하게 요구했지만, 문자 그대로 완벽을 보장한 것은 아닙니다. [NASA 우주 컴퓨팅 역사 자료](https://ntrs.nasa.gov/api/citations/19880069935/downloads/19880069935_Optimized.pdf#page=47)
***

## 3. 마거릿 해밀턴과 소프트웨어 공학

해밀턴은 얼햄 칼리지에서 수학을 공부해 1958년 학사 학위를 받았습니다. 이후 MIT에서 에드워드 로렌츠와 기상 예측 소프트웨어를 개발했고, 1961년부터 링컨 연구소의 SAGE 프로젝트에 참여했습니다. 1965년 아폴로 프로젝트에 프로그래머로 합류했으며, 이후 유인 임무의 비행 소프트웨어 팀을 이끌었습니다. [MIT](https://news.mit.edu/2026/margaret-hamilton-computing-pioneer-dies-1007) 및 [Computer History Museum](https://computerhistory.org/profile/margaret-hamilton/?key=margaret-hamilton).

### 해밀턴과 소프트웨어 공학의 인정

아폴로 초기에는 소프트웨어 개발이 하드웨어 공학과 같은 전문적 위상을 얻지 못했습니다. 해밀턴은 이후 자신의 팀이 실시간 비행 소프트웨어를 위한 방법과 도구를 개발했다고 회고했습니다. 그 경험은 소프트웨어 개발도 공학 업무로 인정받아야 한다는 그녀의 주장을 뒷받침했습니다. [IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering).

해밀턴은 소프트웨어 개발도 공학 분야로 인정받아야 한다고 주장했습니다. 하드웨어 공학과 구별하고 정당한 평가를 요구하기 위해 “software engineering”이라는 표현을 쓰기 시작했다고 설명했습니다. 아폴로 비행 소프트웨어의 방법과 도구는 더 큰 팀의 협업으로 개발됐습니다. [IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering).

널리 알려진 사진에는 해밀턴이 아폴로 소프트웨어 출력물 더미 옆에 서 있는 모습이 담겨 있습니다. 이 사진은 비행 소프트웨어 개발에 방대한 문서 작업이 수반됐음을 보여 줍니다.

***

## 4. 아폴로 11호 소스 코드의 전모

사령선 프로그램 Comanche 055와 달 착륙선 프로그램 Luminary 099의 소스 코드는 Virtual AGC와 MIT Museum의 작업을 통해 디지털화되어 GitHub에 공개됐습니다. 이 전사본은 당시 엔지니어들의 작업 방식과 실용적인 해결책을 살펴볼 수 있게 해 줍니다. [아폴로 11 AGC 소스 저장소](https://github.com/chrislgarry/Apollo-11).

### AGC 어셈블리와 Interpreter

AGC는 어셈블리 언어와 함께 MIT가 개발한 고수준 해석 언어도 사용했습니다. Interpreter는 이 언어의 명령을 기본 서브루틴 연결을 통해 실행해 벡터·행렬 계산 등을 간결하게 표현할 수 있었습니다. 기계어로 직접 구현하는 방식보다 저장 공간을 절약했지만 실행 시간은 더 길었습니다. [NASA 컴퓨터 역사](https://www.nasa.gov/wp-content/uploads/static/history/computers/Ch2-6.html)

### Executive와 Waitlist의 스케줄링

AGC의 Executive와 Waitlist는 서로 다른 종류의 작업을 조정했습니다. Executive는 미리 정한 우선순위에 따라 대기 중인 job을 최대 7개까지 관리하고 가장 우선순위가 높은 job을 실행했습니다. Waitlist는 가까운 시점에 실행할 시간 지정 task를 최대 6개까지 관리했으며, 실행 시각이 되면 덜 긴급한 job을 중단하고 해당 task를 실행했습니다. [AGC Executive/Waitlist 기술 메모](https://www.ibiblio.org/apollo/Documents/dg_memo_88.pdf#page=3)

### 오류 처리와 재시작 메커니즘(BAILOUT 기능)

과부하가 발생하면 재시작 처리가 컴퓨터를 다시 초기화한 뒤, 선택된 프로그램을 실행 흐름의 지정된 재시작 지점에서 다시 시작했습니다. 과부하를 일으킨 작업은 재시작하지 않으면서 필수 작업을 계속할 수 있었습니다.

출처: [NASA Apollo 11 Lunar Surface Journal, Program Alarms](https://history.nasa.gov/wp-content/uploads/static/history/alsj/a11/a11.1201-pa.html).

## 5. 아폴로 11호 프로그램 알람 1202와 1201

최종 하강 중 AGC에 프로그램 알람 1202가 표시된 뒤 1201도 발생했습니다. 두 알람 모두 Executive가 필요한 메모리 영역을 할당하지 못했음을 뜻했습니다.

### 알람의 원인

랑데부 레이더 모드 스위치가 잘못 설정되어 AGC는 실제로는 얻을 수 없는 레이더 데이터를 처리하는 job을 반복해서 예약했습니다. 사용 가능한 core set이 모두 소진되자 1202 알람이 발생했습니다. 이후 VAC 영역을 요청했지만 할당할 공간이 없어 1201이 발생했습니다. 이 알람은 CPU 사용률 측정값이 아닙니다.

### 재시작 처리와 승무원의 대응

각 알람이 발생할 때 AGC는 재부팅 및 재초기화한 뒤 선택된 프로그램을 정해진 재시작 지점부터 이어서 실행했습니다. 문제를 일으킨 레이더 job은 다시 시작하지 않았습니다. 알람 코드 목록을 준비했던 잭 가먼이 1202를 알아보고 하강을 계속해도 된다고 조언했고, 스티브 베일스가 “Go”를 선언했습니다. [NASA Apollo 11 Lunar Surface Journal, Program Alarms](https://history.nasa.gov/wp-content/uploads/static/history/alsj/a11/a11.1201-pa.html).

```mermaid
sequenceDiagram
    participant R as "랑데부 레이더"
    participant A as "AGC"
    participant E as "Executive"
    participant S as "재시작 처리"
    participant D as "유도 및 승무원 표시"

    R->>A: "스위치 설정 오류로 레이더 데이터 job 반복"
    A->>E: "job 요청이 core set을 할당해 빈 세트가 소진"
    E->>A: "빈 core set 없음: 1202 알람"
    E->>A: "후속 VAC 요청에 공간 없음: 1201 알람"
    A->>S: "AGC 재부팅 및 재초기화"
    S->>D: "선택된 프로그램 재개, 원인 레이더 job은 제외"
    D->>A: "유도 및 승무원 표시 재개"
```

## 6. 현대 소프트웨어 개발에 미친 영향

아폴로 11호의 코드는 단순히 달에 갔다는 사실 이상의 것을 우리에게 남겼습니다.

### 비동기 처리와 페일세이프 설계의 선구자

NASA는 2003년 발표에서 해밀턴 팀의 비동기 소프트웨어, 우선순위 스케줄링, 종단 간 테스트, 사람의 의사결정 참여를 현대의 신뢰성 높은 소프트웨어 설계를 이룬 기반으로 설명했습니다. 이는 자원이 제한된 시스템에서 작업을 관리하는 원칙을 보여 주지만, 모든 현대 시스템으로 이어지는 직접적인 계보를 입증하지는 않습니다. [NASA 발표](https://history.nasa.gov/wp-content/uploads/static/history/alsj/a11/a11Hamilton.html).

### 오픈소스와 커뮤니티의 반응

소스 코드는 이미 온라인에 공개되어 있었고, 2016년 크리스 개리의 GitHub 저장소가 더 널리 알려졌습니다. 파일에는 BURN_BABY_BURN 같은 재치 있는 이름과 셰익스피어 인용이 담겨 있습니다. [Virtual AGC FAQ](https://www.ibiblio.org/apollo/faq.html) 및 [아폴로 11 저장소](https://github.com/chrislgarry/Apollo-11).

***

## 7. 결론: 해밀턴의 작업과 유산

해밀턴은 아폴로의 기내 비행 소프트웨어를 개발한 팀을 이끌었고, 소프트웨어 개발이 공학 작업으로 인정받도록 노력했습니다. 아폴로의 방법과 소프트웨어 공학의 발전에는 많은 엔지니어와 연구자가 기여했습니다. [IEEE Computer Society](https://www.computer.org/publications/tech-news/events/what-to-know-about-the-scientist-who-invented-the-term-software-engineering)

2016년 버락 오바마 대통령은 해밀턴에게 미국 최고 민간인 훈장인 대통령 자유 훈장을 수여했습니다. [백악관 발표](https://obamawhitehouse.archives.gov/the-press-office/2016/11/16/president-obama-names-recipients-presidential-medal-freedom/)

아폴로 11호 AGC에는 고정 메모리 36,864워드와 삭제 가능한 메모리 2,048워드가 있었습니다. 제한된 자원 아래 비행 소프트웨어를 설계하고 검증한 역사는 실시간 운용을 뒷받침한 해밀턴과 동료들, 그리고 많은 사람의 협업을 보여 줍니다. [NASA AGC 사양](https://ntrs.nasa.gov/api/citations/19700015154/downloads/19700015154.pdf?attachment=true#page=29)
