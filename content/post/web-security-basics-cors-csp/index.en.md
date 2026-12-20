---
title: "Web Security Basics and Latest Trends: From XSS and CSRF to CORS and CSP"
description: "Security measures to protect Web applications from threats. Comprehensively explains from classic XSS and CSRF to modern essential technologies such as CORS, CSP, and SameSite Cookie."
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

# Introduction
Web applications continue to evolve, transforming from mere document viewers into advanced business systems and entertainment platforms. Along with this, the data handled by Web applications is becoming increasingly sensitive, making them more prone to being targets of cyber attacks.

This article explains XSS and CSRF, CORS-based sharing of cross-origin responses in browsers, CSP resource controls, and the role of SameSite cookies. These mechanisms have different purposes: CORS is not authorization or a CSRF defense. Code examples and diagrams show both their uses and their limits.

---

# 1. Classic Yet Modern Vulnerabilities

Vulnerabilities related to **Injection** and **Broken Access Control** have existed since the early history of Web applications and remain regulars in the [OWASP](https://kenji.blog/en/p/web-application-vulnerability-owasp-top-10/) Top 10. Here, we delve deeply into their most representative types: Cross-Site Scripting (XSS) and Cross-Site Request Forgery (CSRF).

## 1.1 Cross-Site Scripting (XSS)

Cross-Site Scripting (XSS) is an attack method where an attacker injects malicious scripts into a vulnerable website, causing them to execute on the browsers of users viewing the site. This can lead to catastrophic damage, such as session token theft, forgery of user actions, and even malware distribution.

### 1.1.1 Types of XSS

XSS is mainly classified into the following three types:

1.  **Reflected XSS**
    An attack in which an attacker induces a user to submit input, and the application returns that input in HTML without suitable encoding, allowing code to run in the browser. A request containing script is not sufficient by itself.
2.  **Stored XSS**
    An attack in which input stored by a feature such as a forum or comment section is later emitted as unsafe HTML, allowing code to run in viewers’ browsers. The impact depends on the affected feature, viewers, and output context.
3.  **DOM-based XSS**
    A vulnerability in which client-side JavaScript passes input, such as a URL value, unsafely to a dangerous DOM sink. It can occur without a server response being involved.

### 1.1.2 XSS Attack Flow (Stored XSS Example)

The diagram below shows the attack flow of Stored XSS.

```mermaid
sequenceDiagram
    participant Attacker as "Attacker"
    participant Server as "Vulnerable Server"
    participant Victim as "Victim"

    Attacker->>Server: "Post comment containing malicious script"
    Note over Server: "Save script to DB"
    Server-->>Attacker: "Post completed"
    Victim->>Server: "Request comment list page"
    Server-->>Victim: "Response HTML containing malicious script"
    Note over Victim: "Browser executes script"
    Note over Victim: "Injected code runs with the origin’s authority<br>It cannot necessarily read an HttpOnly Cookie"
    Victim->>Attacker: "Readable page data or action results may be sent"
```

### 1.1.3 Specific Code Examples and Defense Measures for [XSS](https://kenji.blog/en/p/web-application-vulnerability-owasp-top-10/)

**Vulnerable code example (Node.js / Express)**

```javascript
app.get('/search', (req, res) => {
    const query = req.query.q;
    // Vulnerable to XSS because user input is output directly to HTML
    res.send(`<h1>Search Results: ${query}</h1>`);
});
```

Sending this value alone does not execute a script. XSS occurs if the application inserts the user value into HTML without encoding it for the output context.

**Defense Measure: Escaping**

The fundamental way to prevent [XSS](https://kenji.blog/en/p/web-application-vulnerability-owasp-top-10/) is to sanitize (escape) user input so that it is not interpreted as HTML. Specifically, the five special characters `<`, `>`, `&`, `"`, and `'` are converted into HTML entities.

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
    res.send(`<h1>Search Results: ${query}</h1>`);
});
```

This helper is only an example for outputting a value as text in an HTML body. HTML attributes, JavaScript, CSS, and URLs need context-appropriate handling; validation and HTML sanitization are distinct operations. React and Vue.js escape ordinary template output, but they do not automatically make dangerous sinks such as `dangerouslySetInnerHTML` (React) or `v-html` (Vue.js), unsafe DOM operations, or vulnerable dependencies safe.

---

## 1.2 Cross-Site Request Forgery ([CSRF](https://kenji.blog/en/p/web-application-vulnerability-owasp-top-10/))

Cross-Site Request Forgery (CSRF) abuses browsers’ automatic attachment of credentials such as cookies to induce unintended state-changing requests to a trusted site. Whether an attack succeeds depends on the authentication method and application design.

### 1.2.1 CSRF Attack Flow

```mermaid
sequenceDiagram
    participant Victim as "Victim"
    participant BankServer as "Bank Site (Authenticated)"
    participant AttackerSite as "Attacker's Trap Site"

    Victim->>BankServer: "Log in"
    BankServer-->>Victim: "Grant session Cookie"
    Victim->>AttackerSite: "Visit trap site"
    Note over AttackerSite: "Embedded scripts or forms automatically<br>send fraudulent transfer requests"
    AttackerSite->>BankServer: "Transfer request (Victim's Cookie is automatically attached)"
    BankServer-->>Victim: "Transfer response"
    Note over AttackerSite: "SOP prevents the trap site from reading the cross-origin response"
```

With cookie-based authentication, browsers may automatically attach cookies for the target site to a request. [CSRF](https://kenji.blog/en/p/web-application-vulnerability-owasp-top-10/) exploits this behavior. For state-changing actions, use framework protections or unpredictable CSRF tokens and validate them on the server.

### 1.2.2 CSRF Defense Measures

To prevent CSRF, it is necessary to verify whether a request is truly the result of a user's intended action.

**1. Using CSRF Tokens**

The most common countermeasure is to generate a random, hard-to-guess string (CSRF token) on the server side and embed it as a hidden field (`hidden`) in the form. When receiving a request, the server compares the token stored in the session with the submitted token and rejects the request if they do not match.

```html
<!-- Embed CSRF token in the form -->
<form action="/transfer" method="POST">
    <input type="hidden" name="csrf_token" value="Random string generated on the server">
    <input type="text" name="amount" value="10000">
    <button type="submit">Transfer</button>
</form>
```

**2. Utilizing the SameSite Cookie Attribute**

The **SameSite** attribute limits cookie sending for some cross-site requests as a supplementary defense. It does not replace CSRF tokens or server-side validation.

---

# 2. Defense Mechanisms Supporting Modern Web Security

As Web applications have become more complex and API-based SPAs (Single Page Applications) have become widespread, browser controls for response sharing and resource loading have also become important. Here we explain **CORS**, **CSP**, and **SameSite cookies**, along with attacks these mechanisms do not prevent by themselves.

## 2.1 Cross-Origin Resource Sharing (CORS)

The Web has long had a powerful security model known as the **Same-Origin Policy (SOP)**. SOP limits, among other things, a document or script from one origin reading responses from another origin. It does not uniformly prevent cross-origin requests such as form submissions.

However, in the modern Web, it is common for the frontend (e.g., `https://frontend.example.com`) and the backend API (e.g., `https://api.example.com`) to have different origins. Under SOP, the frontend script cannot read the API response unless the API permits it. The request itself may still be sent.

**CORS (Cross-Origin Resource Sharing)** lets a server permit browser code from selected origins to read a response. It is not server-side authorization and does not uniformly prevent a simple request from being sent.

### 2.1.1 Mechanism of Preflight Requests

For some cross-origin requests that do not meet the safelisted conditions, the browser sends a **preflight request** before the actual request. Examples include PUT or DELETE, non-safelisted headers, and a content type such as `application/json`. A POST that meets the simple-request conditions, such as a form content type, may be sent without a preflight. Because simple requests can be sent without one, CORS must not be treated as a CSRF defense.

A preflight request uses the `OPTIONS` method and normally includes these headers:
- `Origin`: The origin of the request source
- `Access-Control-Request-Method`: The method to be used in the actual request
- `Access-Control-Request-Headers`: Custom headers to be used in the actual request

```mermaid
sequenceDiagram
    participant Browser as "Browser"
    participant API as "API Server (api.example.com)"

    Note over Browser: "Prepare POST request<br>(Content-Type: application/json)"
    Browser->>API: "[Preflight] OPTIONS /data<br>Origin: https://frontend.example.com<br>Access-Control-Request-Method: POST<br>Access-Control-Request-Headers: Content-Type"
    API-->>Browser: "200 OK<br>Access-Control-Allow-Origin: https://frontend.example.com<br>Access-Control-Allow-Methods: POST, GET, OPTIONS<br>Access-Control-Allow-Headers: Content-Type"
    Note over Browser: "Preflight verification successful"
    Browser->>API: "[Actual Request] POST /data"
    API-->>Browser: "200 OK (Data)"
```

### 2.1.2 CORS Configuration Best Practices and Performance

**Appropriate Configuration of `Access-Control-Allow-Origin`**

`Access-Control-Allow-Origin: *` allows response sharing with any origin for requests without credentials. For a credentialed request such as XHR with `withCredentials: true`, the wildcard is not accepted: the server must return the exact allowed origin and set `Access-Control-Allow-Credentials: true`. Limit the allowed origins appropriately.

**Improving Performance by Caching Preflights**

Preflight requests add communication overhead. The `Access-Control-Max-Age` header specifies how long a result may be cached, but browsers impose their own caps, so the specified value may not be used as-is.

```http
Access-Control-Max-Age: 86400
```
(The unit is seconds. The effective cache duration is also subject to browser-specific caps.)

**Performance Comparison (Mathematical Model)**

For this simplified model, let $L$ be one-way network latency and $2L$ a round trip; let $S$ be server processing time. This estimate omits connection setup, browser cache caps, and parallelism.

Normal same-origin request:
$ T_{\text{normal}} = 2L + S $

Uncached CORS request (with preflight):
$ T_{\text{cors\_uncached}} = 4L + S_{\text{options}} + S_{\text{actual}} $

The time required for a cached CORS request is significantly reduced and becomes almost equivalent to normal access.

$$
\begin{aligned}
T_{\text{cors\_cached}} &= 2L + S_{\text{actual}} \\\\
&\approx T_{\text{normal}}
\end{aligned}
$$

In this model, caching a preflight avoids the OPTIONS round trip and its processing time. Actual savings depend on connection state, browser cache caps, and network conditions.

---

## 2.2 Content Security Policy (CSP)

**Content Security Policy (CSP)** is one defense-in-depth control that restricts which resources a browser may load or execute. CSP can reduce the impact of XSS, but it does not replace context-aware output encoding, safe DOM APIs, or HTML sanitization.

### 2.2.1 Basic CSP Syntax

CSP is communicated to the browser via the HTTP response header `Content-Security-Policy`.

```http
Content-Security-Policy: default-src 'self'; script-src 'self' https://trusted.cdn.com; img-src *;
```

- `default-src 'self'`: Restricts the default source to the same origin for resource types without a more specific fetch directive.
- `script-src 'self' https://trusted.cdn.com`: Allows JavaScript loading only from its own origin and the specified CDN.
- `img-src *`: Images can be loaded from anywhere.

### 2.2.2 Reducing [XSS](https://kenji.blog/en/p/web-application-vulnerability-owasp-top-10/) Impact by Restricting Inline Scripts

`script-src` (or `default-src` when `script-src` is absent) can restrict inline scripts and event handler attributes. Nonces and hashes can allow specific `<script>` elements; event handler attributes should generally be removed and replaced with `addEventListener`. The example policy does not allow inline execution. Misconfiguration and compromised allowed scripts remain possible, so CSP cannot guarantee that XSS is eradicated.

```mermaid
flowchart TD
    A["User accesses page"] --> B["Server responds with CSP header"]
    B --> C{"Is there an inline<br>script in the HTML?"}
    C -- "Yes" --> D{"Is it allowed by CSP<br>(nonce/hash)?"}
    D -- "No" --> E["Browser blocks this execution<br>(Reduces XSS impact)"]
    D -- "Yes" --> F["Execute script"]
    C -- "No" --> G["Proceed to evaluate external script loading"]
```

### 2.2.3 Utilizing Nonce and Hash

If you absolutely must use inline scripts (e.g., Google Analytics tags), there are safe ways to allow them.

**1. Using Nonce**

For each response, the server creates a fresh, cryptographically secure and unpredictable nonce and specifies it in the CSP header and on each permitted `<script>` tag. Reused or predictable values are not secure nonces.

HTTP Header:
```http
Content-Security-Policy: script-src 'nonce-{fresh-random-value}';
```

HTML:
```html
<script nonce="{fresh-random-value}">
    console.log("This script will be executed");
</script>
<script>
    alert("An inline script without a nonce is rejected by this policy");
</script>
```

**2. Using Hash**

Calculate a hash (such as SHA-256) from the exact script bytes and specify it in the CSP header. The value shown below is a format placeholder, not a usable hash.

HTTP Header:
```http
Content-Security-Policy: script-src 'sha256-{base64-hash-of-exact-script-bytes}';
```

### 2.2.4 CSP Violation Reporting Feature

When a policy violation occurs, the browser can send a report to a configured endpoint. These reports can help identify violations and possible configuration errors, but do not by themselves prove that an XSS attempt occurred.

```http
Reporting-Endpoints: csp-endpoint="https://example.com/csp-reports"
Content-Security-Policy: default-src 'self'; report-to csp-endpoint
```
The `report-uri` directive is deprecated in the current specification but may be retained for compatibility. New configurations declare a destination with the `Reporting-Endpoints` header and select its name with CSP’s `report-to` directive. Do not use the legacy `Report-To` header as the current recommendation.

---

## 2.3 [CSRF](https://kenji.blog/en/p/web-application-vulnerability-owasp-top-10/) Defense with SameSite Cookie

With cookie-based authentication, automatic cookie attachment to cross-site requests is one contributor to CSRF. The **SameSite attribute** limits some cross-site cookie sending, but does not replace CSRF tokens or other proper defenses.

### 2.3.1 The Three Modes of the SameSite Attribute

The SameSite attribute can be set to the following three values:

1.  **Strict**
    Cookies are not sent on cross-site requests. “Site” is not the same as “origin”: it is determined using the scheme and registrable domain, so a request from another origin on the same site may still carry the cookie. This setting can also reduce convenience when users follow external links to the site.

2.  **Lax**
    Cookies are normally withheld from cross-site subrequests and unsafe methods, but are sent on top-level navigations using a safe method, such as following a link. Browsers differ in how they treat cookies with no SameSite attribute, and some have a short-lived exception for omitted attributes. Set SameSite explicitly.

3.  **None**
    This permits cookies in cross-site contexts. Current browsers require the `Secure` attribute with this setting.

```http
Set-Cookie: session_id=abc123xyz; SameSite=Strict; Secure; HttpOnly
```

### 2.3.2 Protection Mechanism of SameSite = Lax

The table shows typical behavior for an explicit `SameSite=Lax` setting on requests from a different site. Browser behavior and requests from another origin on the same site may differ.

| User Action (on trap site) | HTTP Method | Request Type | Cookie Transmission | Impact on [CSRF](https://kenji.blog/en/p/web-application-vulnerability-owasp-top-10/) |
| :--- | :--- | :--- | :--- | :--- |
| Clicking a link (`<a>`) | GET | Top-level navigation | **Sent** | Do not design GET requests to change state |
| Submitting a form (`<form>`) | GET | Top-level navigation | **Sent** | Do not design GET requests to change state |
| Submitting a form (`<form>`) | POST | Top-level navigation | **Usually withheld** | Lowers CSRF risk but is not a complete defense |
| Asynchronous request (fetch, XHR) | GET/POST | Cross-site subrequest | **Usually withheld** | Consider same-site requests from other origins separately |
| Loading an image (`<img>`) | GET | Cross-site subrequest | **Usually withheld** | Do not use GET for state changes |

`SameSite=Lax` can suppress some cross-site POST requests, but does not nullify CSRF in general. Do not change state with GET; use CSRF tokens or framework protections; and consider threats from untrusted subdomains that are still same-site.

---

# 3. Trade-offs in Security Measures

When introducing robust security measures, you must always consider the trade-offs with **convenience** and **performance**.

## 3.1 Security vs. Convenience

For example, setting a Cookie's SameSite attribute to `Strict` suppresses some cookie sending from other sites and can reduce CSRF risk. It does not cover every threat, including requests from another origin on the same site. It can also affect usability: a user who follows a promotional email link to your site may be treated as unlogged in. Choose `Lax` based on the application's characteristics, and consider one-time passwords or re-authentication for critical operations.

## 3.2 Security vs. Performance

When configured appropriately, CSP adds a layer of defense, though its effectiveness depends on the policy and where it is enforced. Building and maintaining strict policies has operational costs. Generating a nonce per request and sending CORS preflight requests can also consume some server resources and network bandwidth.

For CORS, an appropriate `Access-Control-Max-Age` lets browsers reuse preflight results and reduce repeated network requests. Browser-specific caps apply, and the actual benefit depends on the browser and network conditions.

---

# 4. Conclusion and Future Outlook

In this article, we explained everything from basic knowledge to the latest technologies for protecting Web applications from threats.

*   **[XSS](https://kenji.blog/en/p/web-application-vulnerability-owasp-top-10/) and [CSRF](https://kenji.blog/en/p/web-application-vulnerability-owasp-top-10/)**: Classic vulnerabilities that still cause fatal damage today. The basics are defending with appropriate escaping and tokens.
*   **CORS**: Controls which cross-origin responses a browser shares with scripts. It is not authorization and does not, by itself, prevent simple requests from being sent.
*   **CSP**: Defense in depth that can reduce XSS impact; use it alongside context-aware output encoding and safe DOM APIs.
*   **SameSite Cookie**: A supplemental restriction on cross-site cookie sending, not a substitute for CSRF tokens or server-side checks.

The world of Web security is a constant game of cat and mouse. Even when browser vendors provide robust defense mechanisms (like CSP or SameSite), attackers will devise new bypass techniques (such as DOM Clobbering or CSS Injection).

Developers must recognize that there is no "silver bullet" and strictly implement a **Defense in Depth** approach combining input validation, output escaping, appropriate HTTP header settings (CSP, CORS, HSTS, etc.), and continuous vulnerability assessments.

Keep checking current specifications and implementation behavior, and combine safe output handling, CSRF defenses, CSP, and access control. References: [OWASP XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html), [OWASP CSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html), [WHATWG Fetch Standard](https://fetch.spec.whatwg.org/), [W3C Content Security Policy Level 3](https://www.w3.org/TR/CSP3/), [MDN CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS), and [MDN Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies).
