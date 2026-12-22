---
title: "웹 보안의 기초와 최신 동향: XSS, CSRF부터 CORS, CSP까지"
description: "웹 애플리케이션을 위협으로부터 보호하기 위한 보안 대책. 고전적인 XSS나 CSRF부터, 현대의 필수 기술인 CORS, CSP, SameSite Cookie까지 망라하여 해설합니다."
slug: "web-security-basics-cors-csp"
date: 2026-09-20T17:10:00+09:00
image: eyecatch.jpg
categories:
  - "security"
  - "web-development"
tags:
  - "xss"
  - "csrf"
  - "cors"
  - "csp"

---

# 시작하며
웹 애플리케이션은 진화를 거듭하여 단순한 문서 뷰어에서 고도의 업무 시스템이나 엔터테인먼트 플랫폼으로 변모했습니다. 이에 따라 웹 애플리케이션이 다루는 데이터는 점점 더 기밀성이 높아져 사이버 공격의 표적이 되기 쉬워졌습니다.

본 기사에서는 웹 보안의 기초인 [XSS](https://kenji.blog/ko/p/web-application-vulnerability-owasp-top-10/)나 [CSRF](https://kenji.blog/ko/p/web-application-vulnerability-owasp-top-10/)와 같은 고전적이면서도 현재까지 맹위를 떨치는 취약점부터, 현대 웹 개발에서 필수가 된 CORS, CSP, 그리고 SameSite Cookie와 같은 최신 방어 메커니즘까지 포괄적이고 상세하게 해설합니다. 또한, 이러한 기술들이 어떻게 연계하여 견고한 웹 애플리케이션을 구축하는지 구체적인 코드 예제와 Mermaid 도표를 사용하여 알기 쉽게 설명합니다.

---

# 1. 고전적이면서도 현대에도 위협이 되는 취약점

웹 애플리케이션의 역사 속에서 예전부터 존재하며 현재에도 [OWASP](https://kenji.blog/ko/p/web-application-vulnerability-owasp-top-10/) Top 10의 단골이 된 것이 **인젝션** 과 **접근 제어의 미비** 와 관련된 취약점입니다. 여기서는 그 대표격인 크로스 사이트 스크립팅(XSS)과 크로스 사이트 요청 위조(CSRF)에 대해 깊이 파고들어 봅니다.

## 1.1 크로스 사이트 스크립팅 (XSS)

XSS 취약점은 신뢰할 수 없는 입력으로 사이트 권한 아래 사용자 브라우저에서 코드가 실행되게 합니다. 코드는 페이지가 접근 가능한 데이터를 읽거나 사용자를 대신해 동작할 수 있습니다. HttpOnly 쿠키 값을 직접 읽을 수는 없지만 인증된 요청을 보낼 수 있습니다.

### 1.1.1 XSS의 종류

XSS는 주로 다음의 3가지로 분류됩니다.

1.  **Reflected XSS (반사형 XSS)**
    공격자가 입력값을 포함한 링크를 열게 하고, 애플리케이션이 해당 값을 문맥에 맞게 인코딩하지 않고 HTML에 반영해 브라우저에서 코드가 실행되게 합니다.
2.  **Stored XSS (축적형 XSS)**
    사용자 입력을 저장한 뒤 안전하지 않은 HTML로 출력하여 방문자의 브라우저에서 코드가 실행될 수 있습니다. 영향 범위는 기능과 출력 방식에 따라 달라집니다.
3.  **DOM-based XSS**
    클라이언트 측 JavaScript가 URL 같은 입력을 안전하게 처리하지 않은 채 위험한 DOM 처리 지점으로 전달할 때 발생합니다. 서버 응답이 없어도 성립할 수 있습니다.

### 1.1.2 XSS의 공격 흐름 (Stored XSS의 예)

다음 그림은 Stored XSS의 공격 흐름을 보여줍니다.

```mermaid
sequenceDiagram
    participant Attacker as "공격자"
    participant Server as "취약한 서버"
    participant Victim as "피해자"

    Attacker->>Server: "악의적인 스크립트를 포함한 댓글을 게시"
    Note over Server: "스크립트를 DB에 저장"
    Server-->>Attacker: "게시 완료"
    Victim->>Server: "댓글 목록 페이지를 요청"
    Server-->>Victim: "악의적인 스크립트를 포함한 HTML을 응답"
    Note over Victim: "브라우저가 스크립트를 실행"
    Note over Victim: "코드가 HttpOnly Cookie를 직접 읽을 수 없을 수 있음<br>하지만 인증된 요청은 보낼 수 있음"
    Victim->>Attacker: "읽을 수 있는 페이지 정보나 작업 결과가 전송될 수 있음"
```

### 1.1.3 [XSS](https://kenji.blog/ko/p/web-application-vulnerability-owasp-top-10/)의 구체적인 코드 예제와 방어책

**취약한 코드 예제 (Node.js / Express)**

```javascript
app.get('/search', (req, res) => {
    const query = req.query.q;
    // 사용자 입력을 그대로 HTML에 출력하고 있으므로, XSS에 취약함
    res.send(`<h1>검색 결과: ${query}</h1>`);
});
```

이 값을 보내는 것만으로 스크립트가 실행되는 것은 아닙니다. 애플리케이션이 사용자 값을 출력 문맥에 맞게 인코딩하지 않고 HTML에 삽입할 때 XSS가 발생합니다.

**방어책: 이스케이프 처리**

[XSS](https://kenji.blog/ko/p/web-application-vulnerability-owasp-top-10/)를 방지하려면 사용자 제어 데이터를 출력 문맥에 맞게 인코딩해야 합니다. HTML 본문에 텍스트로 삽입할 때는 `<`, `>`, `&`, `"`, `'`를 HTML 엔티티로 바꿔 마크업으로 해석되지 않게 합니다.

```javascript
function escapeHTML(str) {
    return str.replace(/[&<>'"]/g, function(match) {
        const escapeMap = {
            '&': '&amp;',
            '<': '&lt;',
            '>': '&gt;',
            "'": '&#39;',
            '"': '&quot;'
        };
        return escapeMap[match];
    });
}

app.get('/search', (req, res) => {
    const query = escapeHTML(req.query.q);
    res.send(`<h1>검색 결과: ${query}</h1>`);
});
```

이 예시는 HTML 본문에 텍스트를 출력하는 경우에만 해당합니다. 속성, JavaScript, CSS, URL에는 각 문맥에 맞는 처리가 필요합니다. React와 Vue.js는 일반 템플릿 출력을 인코딩하지만 `dangerouslySetInnerHTML`, `v-html`, 안전하지 않은 DOM 작업, 취약한 의존성이 자동으로 안전해지는 것은 아닙니다. 이스케이프와 입력 검증, HTML 정제도 서로 다른 작업입니다.

---

## 1.2 크로스 사이트 요청 위조 ([CSRF](https://kenji.blog/ko/p/web-application-vulnerability-owasp-top-10/))

크로스 사이트 요청 위조(CSRF)는 쿠키 같은 인증 정보를 브라우저가 자동으로 보내는 점을 악용해, 신뢰된 사이트에 의도하지 않은 상태 변경 요청을 보내게 합니다. 공격 성립 여부는 인증 방식과 애플리케이션 설계에 달려 있습니다.

### 1.2.1 CSRF의 공격 흐름

```mermaid
sequenceDiagram
    participant Victim as "피해자"
    participant BankServer as "은행 사이트 (인증됨)"
    participant AttackerSite as "공격자의 함정 사이트"

    Victim->>BankServer: "로그인"
    BankServer-->>Victim: "세션 Cookie를 부여"
    Victim->>AttackerSite: "함정 사이트를 방문"
    Note over AttackerSite: "부정한 송금 요청을 자동 전송하는<br>스크립트나 폼이 삽입되어 있음"
    AttackerSite->>BankServer: "송금 요청 (Victim의 Cookie가 자동으로 부여됨)"
    BankServer-->>Victim: "송금 응답"
    Note over AttackerSite: "SOP는 함정 사이트가 교차 출처 응답을 읽지 못하게 함"
```

브라우저의 사양상, 특정 도메인에 대한 요청에는 해당 도메인과 연결된 Cookie가 자동으로 전송됩니다. [CSRF](https://kenji.blog/ko/p/web-application-vulnerability-owasp-top-10/)는 이 메커니즘을 악용한 것입니다.

### 1.2.2 CSRF의 방어책

CSRF를 방지하기 위해서는 요청이 정말로 사용자가 의도한 조작에 의한 것인지 확인할 필요가 있습니다.

**1. CSRF 토큰의 이용**

가장 일반적인 대책은 서버 측에서 무작위로 추측하기 어려운 문자열(CSRF 토큰)을 생성하여 폼의 숨겨진 필드( `hidden` )로 삽입하는 방법입니다. 요청 수신 시, 세션에 저장된 토큰과 전송된 토큰을 비교하여 일치하지 않으면 요청을 거부합니다.

```html
<!-- 폼에 CSRF 토큰을 삽입 -->
<form action="/transfer" method="POST">
    <input type="hidden" name="csrf_token" value="서버에서 생성된 무작위 문자열">
    <input type="text" name="amount" value="10000">
    <button type="submit">송금</button>
</form>
```

**2. SameSite Cookie 속성의 활용**

**SameSite** 속성은 일부 사이트 간 요청에서 쿠키 전송을 제한하는 보조 방어입니다. CSRF 토큰이나 서버 측 검증을 대체하지 않습니다.

---

# 2. 현대 웹 보안을 지탱하는 방어 메커니즘

웹 애플리케이션이 복잡해지고 API 기반 SPA(Single Page Application)가 널리 쓰이면서 응답 공유와 리소스 로딩을 제어하는 브라우저 기능도 중요해졌습니다. 여기서는 **CORS**, **CSP**, **SameSite Cookie**의 역할과 이러한 기능만으로 막을 수 없는 공격을 설명합니다.

## 2.1 교차 출처 리소스 공유 (CORS)

웹에는 오래전부터 **동일 출처 정책(Same-Origin Policy: SOP)**이라는 강력한 보안 모델이 존재합니다. SOP는 한 출처의 문서나 스크립트가 다른 출처의 응답을 읽는 것을 제한합니다. 하지만 폼 제출과 같은 교차 출처 요청을 일괄적으로 막지는 않습니다.

하지만 현대 웹에서는 프런트엔드(예: `https://frontend.example.com`)와 백엔드 API(예: `https://api.example.com`)의 출처가 다른 구성이 흔합니다. SOP에 따라 API가 허용하지 않으면 프런트엔드 스크립트는 API 응답을 읽을 수 없습니다. 요청 자체는 전송될 수 있습니다.

**CORS(Cross-Origin Resource Sharing)**는 서버가 선택한 출처의 브라우저 코드에 응답 읽기를 허용하게 합니다. 서버 측 인가 기능이 아니며, 단순 요청의 전송을 일반적으로 막지도 않습니다.

### 2.1.1 사전 요청 (Preflight Request)의 메커니즘

안전 목록 조건을 충족하지 않는 일부 교차 출처 요청의 경우, 브라우저는 실제 요청 전에 **사전 요청**을 보냅니다. 예를 들어 `PUT`, `DELETE`, 안전 목록에 없는 헤더, `application/json`과 같은 콘텐츠 유형이 해당합니다. 폼 콘텐츠 유형처럼 단순 요청 조건을 충족하는 `POST`는 사전 요청 없이 전송될 수 있습니다. 따라서 CORS를 CSRF 방어로 취급하면 안 됩니다.

사전 요청은 `OPTIONS` 메서드를 사용하며 다음 헤더를 포함합니다.
- `Origin`: 요청을 보낸 출처
- `Access-Control-Request-Method`: 실제 요청에서 사용할 메서드
- `Access-Control-Request-Headers`: 실제 요청에서 사용할 커스텀 헤더

```mermaid
sequenceDiagram
    participant Browser as "브라우저"
    participant API as "API 서버 (api.example.com)"

    Note over Browser: "POST 요청을 준비<br>(Content-Type: application/json)"
    Browser->>API: "[Preflight] OPTIONS /data<br>Origin: https://frontend.example.com<br>Access-Control-Request-Method: POST<br>Access-Control-Request-Headers: Content-Type"
    API-->>Browser: "200 OK<br>Access-Control-Allow-Origin: https://frontend.example.com<br>Access-Control-Allow-Methods: POST, GET, OPTIONS<br>Access-Control-Allow-Headers: Content-Type"
    Note over Browser: "Preflight 검증 성공"
    Browser->>API: "[Actual Request] POST /data"
    API-->>Browser: "200 OK (데이터)"
```

### 2.1.2 CORS 설정의 모범 사례와 성능

**적절한 `Access-Control-Allow-Origin` 의 설정**

`Access-Control-Allow-Origin: *`는 자격 증명 없는 요청의 응답을 모든 오리진과 공유하도록 허용합니다. XHR의 `withCredentials: true`처럼 자격 증명을 포함하는 요청에서는 와일드카드를 사용할 수 없습니다. 서버는 정확히 허용된 오리진을 반환하고 `Access-Control-Allow-Credentials: true`를 설정해야 합니다. 허용 오리진은 적절히 제한하세요.

**사전 요청 캐시를 통한 성능 향상**

사전 요청은 통신량을 추가합니다. `Access-Control-Max-Age`는 브라우저가 결과를 재사용할 수 있는 시간을 지정하지만, 브라우저별 상한이 적용될 수 있습니다.

```http
Access-Control-Max-Age: 86400
```
(단위는 초이며 브라우저가 실제 캐시 시간을 제한할 수 있습니다.)

**성능 비교 (수식 모델)**

단순화한 모델에서 $L$은 편도 네트워크 지연, $2L$은 왕복 지연, $S$는 서버 처리 시간입니다. 연결 설정, 브라우저 캐시 상한, 병렬 처리는 포함하지 않습니다.

일반적인 동일 출처 요청:
$$ T_{normal} = 2L + S $$

캐시되지 않은 CORS 요청 (사전 요청 포함):
$$ T_{cors\_uncached} = 4L + S_{options} + S_{actual} $$

프리플라이트가 캐시된 요청의 단순화된 시간 추정치는 다음과 같습니다.

$$
\begin{aligned}
T_{cors\_cached} &= 2L + S_{actual} \\
&\approx T_{normal}
\end{aligned}
$$

이 모델에서는 사전 요청 캐시로 OPTIONS 왕복과 처리 시간을 절약합니다. 실제 절감 폭은 연결 상태, 브라우저 상한, 네트워크 조건에 따라 달라집니다.

---

## 2.2 콘텐츠 보안 정책 (CSP)

**콘텐츠 보안 정책(Content Security Policy: CSP)**은 브라우저가 로드하거나 실행할 수 있는 리소스를 제한하는 추가 방어 계층입니다. XSS의 영향을 줄일 수 있지만, 문맥에 맞는 출력 인코딩, 안전한 DOM API, 필요한 HTML 정제를 대체하지는 않습니다.

### 2.2.1 CSP의 기본 구문

CSP는 HTTP 응답 헤더 `Content-Security-Policy` 를 통해 브라우저에 전달됩니다.

```http
Content-Security-Policy: default-src 'self'; script-src 'self' https://trusted.cdn.com; img-src *;
```

- `default-src 'self'`: 더 구체적인 가져오기 지시자가 없는 리소스 유형에 자신의 출처를 대체 출처로 지정.
- `script-src 'self' https://trusted.cdn.com`: JavaScript 로드를 자신의 출처와 지정한 CDN에서만 허용.
- `img-src *`: 이미지는 어디에서나 로드 가능.

### 2.2.2 인라인 스크립트 제한으로 [XSS](https://kenji.blog/ko/p/web-application-vulnerability-owasp-top-10/) 영향 줄이기

`script-src`(없으면 `default-src`)는 인라인 스크립트와 이벤트 핸들러 속성을 제한할 수 있습니다. nonce와 hash는 특정 `<script>` 요소를 허용하는 데 사용할 수 있고, 이벤트 속성은 제거한 뒤 `addEventListener`로 옮기는 편이 일반적으로 낫습니다. 예시 정책은 인라인 실행을 허용하지 않습니다. 잘못된 설정이나 허용된 스크립트의 침해 가능성이 있으므로 CSP가 XSS 제거를 보장하지는 않습니다.

```mermaid
flowchart TD
    A["사용자가 페이지에 접근"] --> B["서버가 CSP 헤더와 함께 응답"]
    B --> C{"HTML 내에 인라인<br>스크립트가 존재하는가?"}
    C -- "Yes" --> D{"CSP에서 허용<br>(nonce/hash)되었는가?"}
    D -- "No" --> E["브라우저가 스크립트 실행을 차단<br>(XSS 공격을 방어)"]
    D -- "Yes" --> F["스크립트 실행"]
    C -- "No" --> G["외부 스크립트 로드 판정으로 이동"]
```

### 2.2.3 nonce와 hash의 활용

어쩔 수 없이 인라인 스크립트를 사용해야 하는 경우(예: Google Analytics의 태그 등), 안전하게 허용하는 방법이 준비되어 있습니다.

**1. Nonce (논스)의 이용**

CSP 정책이 포함된 응답마다 서버는 암호학적으로 안전한 난수 생성기를 사용해 새롭고 예측하기 어려운 nonce를 만듭니다. 이를 CSP 헤더와 허용할 `<script>` 요소의 속성에 지정합니다. 재사용되거나 예측 가능한 값은 안전한 nonce가 아닙니다.

HTTP 헤더:
```http
Content-Security-Policy: script-src 'nonce-{fresh-random-value}';
```

HTML:
```html
<script nonce="{fresh-random-value}">
    console.log("이 스크립트는 실행됩니다");
</script>
<script>
    alert("공격자의 스크립트는 차단됩니다");
</script>
```

**2. Hash (해시)의 이용**

스크립트 내용의 정확한 바이트열에서 해시값(예: SHA-256)을 계산해 CSP 헤더에 지정합니다. 아래 값은 형식을 보여주는 플레이스홀더이며 그대로 사용할 수 있는 해시가 아닙니다.

HTTP 헤더:
```http
Content-Security-Policy: script-src 'sha256-{base64-hash-of-exact-script-bytes}';
```

### 2.2.4 CSP 위반 리포트 기능

정책 위반이 발생하면 브라우저가 설정된 엔드포인트로 보고서를 보낼 수 있습니다. 보고서는 위반과 설정 오류 가능성을 확인하는 데 도움이 되지만, 그 자체로 XSS 시도를 입증하지는 않습니다.

```http
Reporting-Endpoints: csp-endpoint="https://example.com/csp-reports"
Content-Security-Policy: default-src 'self'; report-to csp-endpoint
```
`report-uri` 지시자는 현재 사양에서 더 이상 권장되지 않지만 호환성을 위해 유지될 수 있습니다. 새 구성에서는 `Reporting-Endpoints` 헤더로 전송 대상을 선언하고 CSP의 `report-to` 지시자로 이름을 선택합니다. 구형 `Report-To` 헤더를 현재 권장 사항으로 소개하지 마세요.

---

## 2.3 SameSite Cookie에 의한 [CSRF](https://kenji.blog/ko/p/web-application-vulnerability-owasp-top-10/) 방어

Cookie 기반 인증에서는 크로스 사이트 요청에 Cookie가 자동으로 전송되는 것이 CSRF의 한 원인이 될 수 있습니다. Cookie의 **SameSite 속성**은 일부 크로스 사이트 전송을 보조적으로 제한하지만, CSRF 토큰이나 다른 적절한 방어를 대체하지는 않습니다.

### 2.3.1 SameSite 속성의 3가지 모드

SameSite 속성에는 다음의 3가지 값을 설정할 수 있습니다.

1.  **Strict**
    사이트 간 요청에서는 쿠키가 대개 전송되지 않습니다. ‘사이트’는 ‘오리진’과 같지 않으며, 판정에는 스킴과 등록 가능 도메인이 고려됩니다. 외부 링크로 접근할 때 사용성이 영향을 받을 수 있습니다.

2.  **Lax**
    사이트 간 하위 요청이나 안전하지 않은 메서드에는 쿠키를 대개 보내지 않지만, GET 같은 안전한 메서드를 사용하는 최상위 내비게이션에는 보냅니다. 속성을 생략했을 때의 동작은 브라우저마다 다르고 일부 구현에는 일시적인 예외가 있습니다. SameSite를 명시적으로 설정하세요.

3.  **None**
    사이트 간 컨텍스트에서도 쿠키 전송을 허용합니다. 최신 브라우저는 `SameSite=None`에 `Secure`를 요구합니다.

```http
Set-Cookie: session_id=abc123xyz; SameSite=Strict; Secure; HttpOnly
```

### 2.3.2 SameSite = Lax의 보호 메커니즘

다음 표는 다른 도메인의 사이트(함정 사이트)에서 은행 사이트로 요청을 전송했을 때의 Cookie의 동작(SameSite=Lax 설정 시)을 보여줍니다.

| 사용자의 조작 (함정 사이트 상) | HTTP 메서드 | 요청의 종류 | Cookie 전송 | [CSRF](https://kenji.blog/ko/p/web-application-vulnerability-owasp-top-10/)에 대한 영향 |
| :--- | :--- | :--- | :--- | :--- |
| 링크 (`<a>`) 클릭 | GET | 최상위 내비게이션 | **전송됨** | GET으로 상태를 변경하면 안 됨 |
| 폼 (`<form>`) 전송 | GET | 최상위 내비게이션 | **전송됨** | GET으로 상태를 변경하면 안 됨 |
| 폼 (`<form>`) 전송 | POST | 최상위 내비게이션 | **대개 전송되지 않음** | CSRF 위험을 낮추지만 완전한 방어는 아님 |
| 비동기 통신 (fetch, XHR) | GET/POST | 사이트 간 하위 요청 | **대개 전송되지 않음** | 같은 사이트의 다른 오리진은 별도로 고려 |
| 이미지 로드 (`<img>`) | GET | 사이트 간 하위 요청 | **대개 전송되지 않음** | GET으로 상태를 변경하지 말 것 |

`SameSite=Lax`는 사이트 간 POST에서 쿠키를 대개 보내지 않지만 CSRF 전반을 막지는 못합니다. GET으로 상태를 변경하지 말고 CSRF 토큰이나 프레임워크 보호 기능을 적용하세요. 같은 사이트의 신뢰할 수 없는 다른 오리진에서 오는 위협도 고려해야 합니다. 속성을 생략했을 때의 동작은 브라우저마다 다릅니다.

---

# 3. 보안 대책의 트레이드오프

견고한 보안 대책을 도입할 때는 항상 **편의성** 과 **성능** 과의 트레이드오프를 고려해야 합니다.

## 3.1 보안 vs 편의성

예를 들어 SameSite를 `Strict`로 설정하면 다른 사이트에서 일부 Cookie가 전송되는 것을 억제해 [CSRF](https://kenji.blog/ko/p/web-application-vulnerability-owasp-top-10/) 위험을 줄일 수 있습니다. 같은 사이트의 다른 오리진에서 오는 요청 등 모든 위협을 막지는 못합니다. 또한 프로모션 이메일 링크로 방문한 사용자가 로그인되지 않은 상태로 취급될 수 있어 사용성이 나빠질 수 있습니다. 애플리케이션 특성에 맞춰 `Lax`를 선택하고 중요한 작업에는 일회용 비밀번호나 [재인증](https://kenji.blog/ko/p/oauth2-oidc-authentication-authorization-difference/)을 고려하세요.

## 3.2 보안 vs 성능

적절히 설정한 CSP는 추가 방어 계층이 되지만, 효과는 정책과 적용 범위에 따라 달라집니다. 엄격한 정책을 만들고 유지하는 데는 운영 비용이 듭니다. 요청마다 nonce를 생성하고 CORS 프리플라이트를 보내는 일도 서버 자원과 네트워크 대역폭을 일부 사용할 수 있습니다.

CORS에서는 적절한 `Access-Control-Max-Age` 값을 지정하면 브라우저가 프리플라이트 결과를 재사용해 반복되는 네트워크 요청을 줄일 수 있습니다. 브라우저마다 캐시 기간 상한이 있으며 실제 효과는 브라우저와 네트워크 상황에도 좌우됩니다.

---

# 4. 요약과 향후 전망

본 기사에서는 웹 애플리케이션을 위협으로부터 보호하기 위한 기초 지식부터 최신 기술까지 해설했습니다.

*   **[XSS](https://kenji.blog/ko/p/web-application-vulnerability-owasp-top-10/)와 [CSRF](https://kenji.blog/ko/p/web-application-vulnerability-owasp-top-10/)**: 고전적이면서도 현재까지 치명적인 피해를 주는 취약점. 적절한 이스케이프와 토큰을 통한 방어가 기본.
*   **CORS**: 브라우저가 어떤 교차 출처 응답을 스크립트와 공유할지 제어합니다. 인가 기능이 아니며 단순 요청의 전송 자체를 막지도 않습니다.
*   **CSP**: XSS의 영향을 줄일 수 있는 추가 방어 계층이며, 문맥에 맞는 출력 인코딩 및 안전한 DOM API와 함께 사용해야 합니다.
*   **SameSite Cookie**: 사이트 간 쿠키 전송을 제한하지만 CSRF 토큰이나 서버 측 검증을 대체하지는 않습니다.

웹 보안의 세계는 항상 쫓고 쫓기는 관계입니다. 브라우저 벤더가 강력한 방어 메커니즘(CSP나 SameSite)을 제공해도, 공격자는 새로운 우회 기법(DOM Clobbering이나 CSS Injection 등)을 고안해 냅니다.

개발자는 '은탄환'은 존재하지 않는다는 점을 인식하고, 입력값 검증(유효성 검사), 출력 시 이스케이프, 적절한 HTTP 헤더 설정(CSP, CORS, HSTS 등), 그리고 지속적인 취약점 진단을 조합한 **다계층 방어 (Defense in Depth)** 의 접근법을 철저히 해야 합니다.

최신 동향을 계속 주시하며, 더 안전하고 신뢰받는 웹 애플리케이션을 구축해 나갑시다.

참고 자료: [OWASP XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html), [OWASP CSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html), [WHATWG Fetch Standard](https://fetch.spec.whatwg.org/), [W3C Content Security Policy Level 3](https://www.w3.org/TR/CSP3/), [MDN CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS), [MDN Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies).
