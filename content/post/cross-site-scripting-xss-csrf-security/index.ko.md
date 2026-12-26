---
title: "XSS와 CSRF의 본질적인 차이와 모던 방어책"
description: "웹 애플리케이션의 2대 취약점은 어떻게 악용되는가."
slug: cross-site-scripting-xss-csrf-security
categories:
  - software-development
  - security
tags:
  - tech
  - security
  - xss
  - csrf
  - web-security
image: eyecatch.jpg
date: 2026-09-27T23:49:42+09:00
lastmod: 2026-12-26T15:30:00+09:00
---

## 시작하며

현대 웹 애플리케이션에서 보안은 단순한 추가 기능이 아니라 시스템의 기반을 이루는 가장 중요한 요소 중 하나입니다. 그 중에서도 **XSS (Cross-Site Scripting)**와 **CSRF (Cross-Site Request Forgery)**는 역사가 오래되었고 여전히 많은 웹 애플리케이션에서 발견되는 심각한 취약점입니다. 이들은 종종 혼동되기 쉽지만, 공격의 메커니즘도 그에 대한 방어책도 근본적으로 다릅니다.

이 글에서는 XSS와 CSRF의 본질적인 차이를 밝히고, 공격자가 어떻게 이러한 취약점을 악용하는지, 그리고 개발자가 구현해야 할 모던 방어책에 대해 역사적인 변천과 함께 자세히 해설합니다.

---

## 1. XSS (Cross-Site Scripting)의 심층

XSS는 공격자가 웹 페이지에 악의적인 스크립트(주로 JavaScript)를 주입하고, 해당 페이지를 열람한 다른 사용자의 브라우저에서 그 스크립트를 실행시키는 공격 기법입니다. 이 공격의 본질은 "신뢰할 수 없는 데이터가 적절한 처리를 거치지 않고 실행 가능한 코드로 해석되어 버리는 것"에 있습니다.

### XSS의 3가지 주요 유형

XSS는 데이터가 저장되거나 반사되는 방식과 안전하지 않은 해석이 일어나는 위치에 따라 설명할 수 있습니다. 이 분류는 서로 배타적이지 않습니다. 저장되거나 반사된 데이터도 클라이언트에서 안전하지 않게 처리될 수 있습니다.

#### 1. Stored XSS (저장형 XSS)
저장형 XSS는 여러 방문자에게 영향을 줄 수 있습니다. 악성 스크립트가 데이터베이스나 파일 시스템 등 서버에 저장되고, 사용자가 해당 데이터를 포함한 페이지를 방문하면 브라우저로 전달되어 실행됩니다. 실제 심각도는 실행 권한과 맥락에 따라 달라집니다.
*   **전형적인 발생 위치:** 댓글란, 게시판, 사용자 프로필, 리뷰 기능 등.
*   **위협:** 영향 범위가 매우 넓으며, 페이지를 연 모든 사용자가 피해를 입을 가능성이 있습니다.

#### 2. Reflected XSS (반사형 XSS)
Reflected XSS는 악의적인 스크립트가 서버에 저장되지 않고 리퀘스트의 일부(URL 파라미터나 폼 데이터 등)로 전송되어, 서버로부터의 리스폰스에 그대로 "반사"되어 포함됨으로써 발생합니다.
*   **전형적인 발생 위치:** 검색 결과 페이지, 에러 메시지 표시, 단계 간의 데이터 전달 등.
*   **공격 기법:** 공격자는 악의적인 파라미터가 포함된 URL을 사용자가 클릭하게 함(피싱 메일이나 SNS 이용)으로써 공격을 성립시킵니다.

#### 3. DOM-based XSS
DOM 기반 XSS는 클라이언트 JavaScript가 신뢰할 수 없는 데이터를 안전하지 않은 싱크로 처리할 때 발생합니다. 데이터가 서버를 거쳤을 수도 있으며, 핵심은 안전하지 않은 처리가 클라이언트에서 일어난다는 점입니다.
*   **메커니즘:** 애플리케이션의 JavaScript가 `window.location`이나 `document.referrer` 등 공격자가 제어할 수 있는 소스에서 데이터를 읽어와, 그것을 `innerHTML`이나 `eval()` 등 위험한 싱크(실행 포인트)에 직접 전달해 버림으로써 발생합니다.
*   **위협:** 서버의 로그에 남지 않는 경우가 많아, WAF (Web Application Firewall) 등에 의한 탐지가 어려울 수 있습니다.

### XSS로 인한 피해와 컨텍스트 내 스크립트 실행 수법

XSS가 성공하면, 공격자의 스크립트는 사용자의 브라우저에서 해당 웹 사이트와 동일한 오리진(권한)으로 실행됩니다. 이로 인해 다음과 같은 심각한 피해가 발생합니다.

1.  **세션 하이재킹:** 인증 Cookie에 `HttpOnly`가 없으면 공격자가 `document.cookie`로 세션 ID를 훔칠 수 있습니다. `HttpOnly`가 있어도 XSS가 사용자 권한으로 인증된 요청을 보내는 것까지 막지는 못합니다.
2.  **부정 조작 실행:** 사용자의 권한으로 애플리케이션 내의 임의의 조작(비밀번호 변경, 송금, 메시지 전송 등)을 백그라운드에서 실행시킵니다.
3.  **피싱:** 가짜 로그인 폼을 DOM 상에 그려 사용자의 인증 정보를 직접 훔칩니다.
4.  **멀웨어 배포:** 패치되지 않은 브라우저 취약점까지 악용하는 공격에서는 악성 콘텐츠로의 리디렉션이 멀웨어 감염으로 이어질 수 있습니다.

### XSS에 대한 모던 방어책

XSS를 방지하기 위해서는 심층 방어 (Defense in Depth) 접근 방식이 필수적입니다.

#### 1. 컨텍스트에 따른 이스케이프 처리 (Output Encoding)
가장 기본적이고 중요한 대책은 사용자로부터의 입력을 웹 페이지에 출력할 때 무해한 문자열로 변환하는 이스케이프(인코딩) 처리입니다. 중요한 것은 데이터가 출력되는 **컨텍스트(HTML 본문, HTML 속성, JavaScript 내부, CSS 내부, URL 내부 등)**에 따라 적절한 이스케이프 방식을 선택하는 것입니다. 현대의 많은 웹 프레임워크(React, Vue, Angular 등)는 기본적으로 HTML 이스케이프를 수행하지만, 그래도 주의가 필요합니다.

#### 2. CSP (Content Security Policy) 도입
CSP는 브라우저가 불러오거나 실행할 수 있는 스크립트와 기타 리소스를 제한하여 XSS의 영향을 줄이는 추가 방어 계층을 제공합니다.
```http
Content-Security-Policy: default-src 'self'; script-src 'self' https://trusted.cdn.com;
```
이것은 호스트 허용 목록을 사용하는 단순화된 예시입니다. CSP는 컨텍스트에 맞는 출력 인코딩, 안전한 DOM API, HTML 정화를 대체하지 않는 추가 방어 계층입니다. 운영 환경에서는 가능한 경우 nonce 또는 hash 기반의 엄격한 정책을 우선하고 신뢰할 호스트를 신중히 제한하세요.

#### 3. HttpOnly Cookie 속성 활용
세션 ID 등을 저장하는 Cookie에 `HttpOnly` 속성을 부여함으로써, JavaScript(예: `document.cookie`)에서 해당 Cookie에 접근할 수 없게 됩니다. 이는 XSS 자체의 발생을 막는 것은 아니지만, XSS로 인한 세션 하이재킹의 위험을 대폭 낮추는 중요한 완화책입니다.


#### 4. 안전한 DOM API와 HTML 새니타이즈

일반 텍스트만 삽입할 때는 값을 HTML로 해석하지 않는 `textContent` 같은 DOM API를 사용하고, 신뢰할 수 없는 문자열을 `innerHTML`처럼 HTML을 파싱하는 싱크에 전달하지 마세요. 기능상 리치 HTML 입력을 허용해야 한다면 DOM에 넣기 전에 DOMPurify처럼 지속적으로 유지 관리되는 HTML 새니타이저로 처리하세요. 처리 후 마크업을 다시 변경하지 말고 새니타이저도 최신 버전으로 유지해야 합니다. `href`, `src`처럼 URL을 받는 속성은 허용할 스킴도 검증해야 하므로 새니타이즈만 믿어서는 안 됩니다. 브라우저가 지원하는 경우 CSP와 함께 Trusted Types를 사용하면 보호 대상 DOM 싱크가 받는 값을 제한할 수 있습니다. Trusted Types 자체가 데이터를 새니타이즈하는 것은 아니므로 정책에서 적절히 검증하거나 새니타이즈해야 합니다. [OWASP XSS 방지 치트 시트](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)도 참고하세요.

---

## 2. CSRF (Cross-Site Request Forgery)의 본질

CSRF는 공격자가 사용자를 함정 사이트로 유도하고, 그 사용자가 이미 인증(로그인)되어 있는 다른 웹 사이트에 대해 의도치 않은 요청을 강제로 전송하게 만드는 공격입니다.

XSS가 "브라우저 내에서 부정 스크립트를 실행시키는 것"에 비해, CSRF는 "브라우저의 표준적인 동작(Cookie의 자동 전송)을 악용하여 부정 요청을 전송시키는 것"이라는 점이 결정적으로 다릅니다.

### CSRF의 메커니즘: "Cookie의 자동 전송" 악용

브라우저는 Cookie 전송 조건이 충족되면 세션 Cookie 등을 자동으로 첨부합니다. 다른 사이트의 이미지나 폼이 유발한 요청도 포함될 수 있지만, `SameSite`, `Secure`, Domain, Path 및 브라우저의 Cookie 제한에 따라 전송되지 않을 수 있습니다.

**공격 시나리오:**

이 교육용 예시는 취약한 애플리케이션을 가정합니다. 인증 Cookie가 `SameSite=None; Secure`로 사이트 간 전송을 허용하고, CSRF 토큰 검증과 Origin 검사가 모두 없습니다. `bank.example`과 `attacker.invalid`는 서로 다른 사이트에 속하는 예약된 예시 도메인입니다.
또한 이 예시는 사용자의 브라우저 설정과 개인정보 보호 기능이 이 사이트 간(제3자) 쿠키 전송을 허용한다고 가정합니다.
1.  사용자가 은행 사이트 (`bank.example`)에 로그인하고 세션 Cookie를 받습니다.
2.  사용자가 다른 탭에서 공격자의 함정 사이트 (`attacker.invalid`)를 열람합니다.
3.  함정 사이트에는 다음과 같은 숨김 폼과 자동 전송 스크립트가 장치되어 있습니다.
    ```html
    <form action="https://bank.example/transfer" method="POST" id="csrf-form">
        <input type="hidden" name="toAccount" value="ATTACKER_ACCOUNT">
        <input type="hidden" name="amount" value="1000000">
    </form>
    <script>document.getElementById('csrf-form').submit();</script>
    ```
4.  브라우저는 `bank.example`으로 POST 요청을 전송합니다. 이때 **은행 사이트의 세션 Cookie가 자동으로 부여됩니다.**
5.  은행 서버는 정상적인 세션 Cookie가 포함되어 있으므로 정당한 사용자로부터의 요청으로 처리하고, 부정 송금이 실행됩니다.

### CSRF에 대한 방어책의 역사적 변천과 최신 프랙티스

CSRF를 방지하기 위해서는 리퀘스트가 "의도한 정당한 페이지에서 전송된 것인지"를 검증해야 합니다.

#### 1. CSRF 토큰 (Anti-CSRF Tokens): 전통적이고 확실한 방어
가장 오래전부터 널리 사용되고 있는 확실한 방어책은 CSRF 토큰(Synchronizer Token Pattern)입니다.
*   서버는 세션마다 예측 불가능한 랜덤한 토큰을 생성하여 서버 측(세션 등)에 저장합니다.
*   클라이언트에게 전송하는 HTML 폼 내에 이 토큰을 hidden 필드로 임베드합니다.
*   폼 전송 시, 서버는 보내온 토큰과 서버 측에 저장된 토큰을 비교하여, 일치하는 경우에만 요청을 처리합니다.
공격자는 함정 사이트에서 리퀘스트를 전송시킬 수는 있지만, 대상 사이트의 페이지를 읽어 올바른 토큰을 취득하는 것은 불가능(Same-Origin Policy에 의해)하므로 공격은 실패합니다.

#### 2. Double Submit Cookie 패턴
서버 측에서 상태(세션)를 갖지 않는 API 등에서 자주 사용되는 기법입니다.
*   서버는 랜덤한 토큰을 생성하여 Cookie로 클라이언트에게 전송합니다.
*   클라이언트의 JavaScript는 그 Cookie의 값을 읽어 리퀘스트 헤더(예: `X-CSRF-Token`)에 설정하여 전송합니다.
*   서버는 Cookie 내의 토큰 값과 헤더 내의 토큰 값이 일치하는지를 검증합니다.
위 단계는 단순한 일치 검사입니다. 공격자가 Cookie를 주입할 수 있다면 일치 검사에만 의존하는 방식은 권장되지 않습니다. 프레임워크의 내장 보호 기능을 우선 사용하세요. Double Submit을 사용한다면 서버 비밀키로 HMAC 인증하고 현재 인증 세션에 결합한 Signed Double Submit 토큰을 검증해야 합니다. 사용자 정의 헤더를 사용하는 API는 신뢰할 수 없는 오리진에 인증 정보를 포함하는 CORS 접근을 허용하지 않아야 합니다.

#### 3. SameSite Cookie 속성: 모던 브라우저에 의한 강력한 방어
`SameSite` 속성은 사이트 간 요청에서 Cookie 전송을 제어하는 방어 계층입니다. 일반적인 애플리케이션에서는 CSRF 토큰이나 Origin 검증을 대체하는 것으로 취급하지 말고 함께 사용해야 합니다.

*   `SameSite=Strict`: 링크 클릭 등의 톱 레벨 내비게이션을 포함해, 어떠한 크로스 사이트 리퀘스트에서도 Cookie는 전송되지 않습니다. 가장 안전하지만, 다른 사이트에서의 링크로 로그인 상태가 유지되지 않는 등 UX에 영향을 줄 가능성이 있습니다.
*   `SameSite=Lax`: 이미지 로드나 POST 요청과 같은 크로스 사이트 요청에는 Cookie가 전송되지 않지만, GET 링크 클릭처럼 안전한 메서드를 사용하는 톱 레벨 내비게이션에는 전송됩니다. 악의적인 크로스 사이트 POST 폼을 통한 CSRF 공격 대부분을 막을 수 있지만, 상태를 변경하는 GET 엔드포인트는 보호하지 않습니다. 속성을 생략하면 일부 브라우저는 기본값으로 Lax를 적용합니다. 이 기본값에서만 Cookie 설정 후 약 2분 이내의 크로스 사이트 POST에도 Cookie가 전송될 수 있는 예외가 있습니다. 기본값에 의존하지 말고 SameSite를 명시하세요. `SameSite=Lax`를 명시하면 2분 예외는 적용되지 않습니다.
*   `SameSite=None`: 사이트 간 전송에 대한 SameSite 제한을 해제하며 `Secure`가 필요합니다. 다른 Cookie 전송 조건과 브라우저 제한은 계속 적용됩니다.

SameSite는 오리진이 아닌 사이트를 기준으로 구분합니다. 같은 등록 가능 도메인의 형제 서브도메인은 같은 사이트로 취급될 수 있습니다. Lax도 GET으로 상태를 변경하는 엔드포인트는 보호하지 못합니다. 상태 변경에는 적절한 HTTP 메서드와 서버 측 CSRF 검증을 사용하세요. 브라우저 기본 Lax 동작에는 예외가 있을 수 있으므로 필요한 Cookie 속성을 명시적으로 설정해야 합니다.

---

## XSS와 CSRF의 상관관계와 요약

다음 그림은 공격 흐름의 차이를 보여줍니다.

```mermaid
graph TD
    subgraph XSS Attack
        A["공격자"] -- "악의적인 스크립트 주입" --> B["웹 서버"]
        B -- "스크립트를 포함한 페이지" --> C["피해자의 브라우저"]
        C -- "세션 ID 도난 (HttpOnly 없음)" --> A
    end

    subgraph CSRF Attack
        D["피해자"] -- "로그인" --> E["웹 서버"]
        D -- "열람" --> F["공격자의 함정 사이트"]
        F -- "강제 리퀘스트 (Cookie 포함)" --> E
    end
```

XSS와 CSRF는 서로 다른 취약점이지만, **XSS가 존재하는 경우 대부분의 CSRF 대책은 무력화됩니다**. 왜냐하면 XSS에 의해 실행된 스크립트는 정상적인 페이지 내에서 동작하고 있기 때문에, CSRF 토큰을 읽어내거나 동일한 오리진에서 요청을 전송하는 것이 가능하기 때문입니다.

따라서 웹 애플리케이션의 보안을 담보하기 위해서는, 먼저 XSS를 철저히 봉쇄하고(적절한 이스케이프와 CSP), 그 위에 CSRF 대책(SameSite Cookie와 CSRF 토큰)을 구현하는 견고한 기반 구축이 요구됩니다.

개발자는 프레임워크가 제공하는 보안 기능을 과신하지 말고, 이러한 취약점들의 본질적인 메커니즘을 이해하고 적절한 계층에서의 방어를 설계하는 것이 중요합니다.

## 참고 자료

- [OWASP: XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [OWASP: CSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
- [OWASP: DOM based XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html)
- [OWASP: Content Security Policy Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html)
- [MDN: Cross-site request forgery (CSRF)](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/CSRF)
- [MDN: Set-Cookie header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie)
