---
title: "Web安全基础与最新动态：从XSS, CSRF到CORS, CSP"
description: "保护Web应用免受威胁的安全对策。全面解析从经典的XSS和CSRF，到现代必备技术CORS、CSP和SameSite Cookie。"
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

# 前言
Web应用程序在不断发展，已经从单纯的文档查看器蜕变为高级的业务系统和娱乐平台。随之而来的是，Web应用程序处理的数据变得越来越机密，也更容易成为网络攻击的目标。

本文介绍XSS与CSRF的机制和防护、CORS在浏览器中共享跨源响应的作用、CSP对资源加载与执行的限制，以及SameSite Cookie的用途。这些机制目的不同：CORS不是授权机制，也不能替代CSRF防护。文中说明它们的适用范围与局限。

---

# 1. 经典且至今仍具威胁的漏洞

在Web应用程序的历史中，一直存在并常年占据[OWASP](https://kenji.blog/zh-cn/p/web-application-vulnerability-owasp-top-10/) Top 10榜单的是与 **注入** 和 **访问控制不当** 相关的漏洞。在这里，我们将深入探讨其典型代表：跨站脚本攻击（XSS）和跨站请求伪造（CSRF）。

## 1.1 跨站脚本攻击 (XSS)

跨站脚本攻击（XSS）是指攻击者将恶意脚本注入到存在漏洞的网站中，并使其在访问该网站的用户的浏览器上执行的攻击手法。这可能让攻击者读取页面脚本可访问的数据、代替用户执行操作，或分发恶意软件。若会话Cookie设有HttpOnly，脚本不能直接读取其值，但仍可能借用用户权限发出请求。

### 1.1.1 XSS的种类

XSS主要分为以下三种：

1.  **Reflected XSS（反射型XSS）**
    攻击者诱使用户提交输入，而应用未对输出到HTML的输入作适当编码时，浏览器便可能执行代码。仅在请求中包含脚本并不足以构成反射型XSS。
2.  **Stored XSS（存储型XSS）**
    攻击者把输入提交到留言板或评论区等功能；如果该输入稍后被当作不安全HTML输出，浏览者的浏览器就可能执行代码。影响范围取决于受影响功能、浏览者和输出方式。
3.  **DOM-based XSS**
    客户端JavaScript把URL等输入未经安全处理就传给危险的DOM操作接口时，便可能产生此漏洞；有些情况不需要服务器响应参与。

### 1.1.2 XSS的攻击流程（以存储型XSS为例）

下图展示了存储型XSS的攻击流程。

```mermaid
sequenceDiagram
    participant Attacker as "攻击者"
    participant Server as "存在漏洞的服务器"
    participant Victim as "受害者"

    Attacker->>Server: "发布包含恶意脚本的评论"
    Note over Server: "将脚本保存至DB"
    Server-->>Attacker: "发布完成"
    Victim->>Server: "请求评论列表页面"
    Server-->>Victim: "响应包含恶意脚本的HTML"
    Note over Victim: "浏览器执行脚本"
    Note over Victim: "注入代码以该源的权限运行<br>它不一定能直接读取HttpOnly Cookie"
    Victim->>Attacker: "可读取的页面数据或操作结果可能被发送"
```

### 1.1.3 [XSS](https://kenji.blog/zh-cn/p/web-application-vulnerability-owasp-top-10/)的具体代码示例与防御对策

**存在漏洞的代码示例（Node.js / Express）**

```javascript
app.get('/search', (req, res) => {
    const query = req.query.q;
    // 直接将用户输入输出到HTML中，因此容易受到XSS攻击
    res.send(`<h1>搜索结果: ${query}</h1>`);
});
```

仅发送这个值并不会执行脚本。只有应用未按输出上下文正确编码，就把用户输入插入HTML时，才会形成XSS漏洞。

**防御对策：转义处理**

防范[XSS](https://kenji.blog/zh-cn/p/web-application-vulnerability-owasp-top-10/)时，应根据输出上下文编码用户可控数据。将文本插入HTML正文时，把 `<`、`>`、`&`、`"` 和 `'` 转换为HTML实体，使其不会被解析为标记。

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
    res.send(`<h1>搜索结果: ${query}</h1>`);
});
```

此函数只适用于像本例这样把值作为HTML正文文字输出的情况。HTML属性、JavaScript、CSS和URL需要各自符合上下文的处理；输入验证与HTML净化也不是同一操作。React和Vue.js会转义普通模板输出，但不会自动解决 `dangerouslySetInnerHTML`、`v-html`、不安全DOM操作或有漏洞的依赖项。

---

## 1.2 跨站请求伪造 ([CSRF](https://kenji.blog/zh-cn/p/web-application-vulnerability-owasp-top-10/))

跨站请求伪造（CSRF）利用浏览器自动附加Cookie等凭据的行为，诱使浏览器向可信网站发送用户未预期的状态变更请求。攻击能否成立取决于认证方式与应用设计。

### 1.2.1 CSRF的攻击流程

```mermaid
sequenceDiagram
    participant Victim as "受害者"
    participant BankServer as "银行网站（已认证）"
    participant AttackerSite as "攻击者的陷阱网站"

    Victim->>BankServer: "登录"
    BankServer-->>Victim: "授予会话Cookie"
    Victim->>AttackerSite: "访问陷阱网站"
    Note over AttackerSite: "嵌入了自动发送恶意转账请求的<br>脚本或表单"
    AttackerSite->>BankServer: "转账请求 (自动附带Victim的Cookie)"
    BankServer-->>Victim: "转账响应"
    Note over AttackerSite: "SOP阻止陷阱网站读取跨源响应"
```

根据浏览器的规范，向特定域名发送请求时，会自动发送与该域名关联的Cookie。[CSRF](https://kenji.blog/zh-cn/p/web-application-vulnerability-owasp-top-10/)正是滥用了这一机制。

### 1.2.2 CSRF的防御对策

为了防止CSRF，必须确认请求是否真的是由用户的意图操作引起的。

**1. 使用CSRF令牌**

最常见的对策是，在服务器端生成一个随机且难以猜测的字符串（CSRF令牌），并将其作为表单的隐藏字段（ `hidden` ）嵌入。在收到请求时，比较保存在会话中的令牌和发送的令牌，如果不一致则拒绝该请求。

```html
<!-- 在表单中嵌入CSRF令牌 -->
<form action="/transfer" method="POST">
    <input type="hidden" name="csrf_token" value="服务器生成的随机字符串">
    <input type="text" name="amount" value="10000">
    <button type="submit">转账</button>
</form>
```

**2. 活用SameSite Cookie属性**

**SameSite** 属性会限制部分跨站请求中的Cookie发送，是一种辅助防护措施。它不能替代CSRF令牌或服务器端验证。

---

# 2. 支撑现代Web安全的防御机制

随着Web应用程序日益复杂，基于API的SPA（Single Page Application）广泛普及，浏览器对响应共享和资源加载的控制也变得重要。本文说明 **CORS**、**CSP** 和 **SameSite Cookie** 的作用，以及这些机制单独无法阻止的攻击。

## 2.1 跨源资源共享 (CORS)

Web长期以来都采用一种强大的安全模型，即 **同源策略（Same-Origin Policy: SOP）**。SOP等机制会限制一个源中的文档或脚本读取另一个源的响应，但不会一概阻止跨源请求，例如表单提交。

然而，现代Web中前端（如 `https://frontend.example.com`）与后端API（如 `https://api.example.com`）使用不同源很常见。根据SOP，除非API允许，否则前端脚本不能读取API响应；但请求本身仍可能发出。

**CORS（Cross-Origin Resource Sharing）**让服务器可以允许指定来源的浏览器脚本读取响应。它不是服务器端授权机制，也不会一概阻止简单请求发出。

### 2.1.1 预检请求 (Preflight Request) 的机制

对于不满足安全列表条件的部分跨源请求，浏览器会在实际请求前发送 **预检请求**。例如PUT、DELETE、非安全列表请求标头，或 `application/json` 等内容类型。满足简单请求条件的POST（如表单内容类型）可能不触发预检。简单请求可能直接发出，因此不能把CORS当作CSRF防护。

预检请求使用 `OPTIONS` 方法，并包含以下标头：
- `Origin`: 请求源的来源
- `Access-Control-Request-Method`: 实际请求中使用的HTTP方法
- `Access-Control-Request-Headers`: 实际请求中使用的自定义标头

```mermaid
sequenceDiagram
    participant Browser as "浏览器"
    participant API as "API服务器 (api.example.com)"

    Note over Browser: "准备POST请求<br>(Content-Type: application/json)"
    Browser->>API: "[Preflight] OPTIONS /data<br>Origin: https://frontend.example.com<br>Access-Control-Request-Method: POST<br>Access-Control-Request-Headers: Content-Type"
    API-->>Browser: "200 OK<br>Access-Control-Allow-Origin: https://frontend.example.com<br>Access-Control-Allow-Methods: POST, GET, OPTIONS<br>Access-Control-Allow-Headers: Content-Type"
    Note over Browser: "Preflight验证成功"
    Browser->>API: "[Actual Request] POST /data"
    API-->>Browser: "200 OK (数据)"
```

### 2.1.2 CORS设置的最佳实践与性能

**正确设置 `Access-Control-Allow-Origin`**

`Access-Control-Allow-Origin: *`允许在请求不带凭据时与任意源共享响应。对于带凭据的请求（如设置`withCredentials: true`的XHR），不能使用通配符：服务器必须返回精确的允许源，并设置`Access-Control-Allow-Credentials: true`。应适当限制允许的源。

**通过缓存预检请求提升性能**

预检会增加通信开销。`Access-Control-Max-Age` 可指定结果的缓存时间，但浏览器会设置自己的上限，实际时间未必等于指定值。

```http
Access-Control-Max-Age: 86400
```
（单位为秒。浏览器可能限制实际缓存时长。）

**性能比较（数学模型）**

在这个简化模型中，$L$ 表示单向网络延迟，$2L$ 表示往返延迟，$S$ 表示服务器处理时间。估算不包含连接建立、浏览器缓存上限或并行处理。

正常的同源请求：
$$ T_{normal} = 2L + S $$

未缓存的CORS请求（带有预检请求）：
$$ T_{cors\_uncached} = 4L + S_{options} + S_{actual} $$

预检结果已缓存时，简化的请求耗时估算如下：

$$
\begin{aligned}
T_{cors\_cached} &= 2L + S_{actual} \\\\
&\approx T_{normal}
\end{aligned}
$$

在此模型中，缓存预检可以省去OPTIONS往返及其处理时间。实际节省取决于连接状态、浏览器上限和网络条件。

---

## 2.2 内容安全策略 (CSP)

**内容安全策略（Content Security Policy: CSP）**是限制浏览器可加载或执行哪些资源的一种纵深防御措施。CSP有时能减轻XSS影响，但不能替代按输出上下文进行编码、安全DOM API或HTML净化。

### 2.2.1 CSP的基本语法

CSP通过HTTP响应标头 `Content-Security-Policy` 传递给浏览器。

```http
Content-Security-Policy: default-src 'self'; script-src 'self' https://trusted.cdn.com; img-src *;
```

- `default-src 'self'`: 为没有更具体获取指令的资源类型指定自身源作为备用来源。
- `script-src 'self' https://trusted.cdn.com`: 仅允许从自身源和指定的CDN加载JavaScript。
- `img-src *`: 可以从任何地方加载图片。

### 2.2.2 通过限制内联脚本减轻[XSS](https://kenji.blog/zh-cn/p/web-application-vulnerability-owasp-top-10/)的影响

设置 `script-src`（若未设置则使用 `default-src`）可以限制内联脚本和事件处理器属性。nonce和hash可用于允许特定的`<script>`元素；通常应移除事件属性并改用`addEventListener`。示例策略不允许内联执行。配置错误或获准脚本遭入侵仍有可能，因此CSP不能保证根除XSS。

```mermaid
flowchart TD
    A["用户访问页面"] --> B["服务器返回带有CSP标头的响应"]
    B --> C{"HTML中是否存在内联<br>脚本?"}
    C -- "Yes" --> D{"是否在CSP中允许<br>(nonce/hash)?"}
    D -- "No" --> E["浏览器阻止执行未获授权的脚本<br>(可能减轻XSS的影响)"]
    D -- "Yes" --> F["执行脚本"]
    C -- "No" --> G["进入外部脚本的加载判定"]
```

### 2.2.3 灵活运用nonce和hash

如果无论如何都必须使用内联脚本（例如：Google Analytics标签等），也有提供安全允许的方法。

**1. 使用Nonce（随机数）**

对于每个包含CSP策略的响应，服务器都应使用密码学安全的随机数生成器创建新的、难以预测的nonce，并将其写入CSP标头和获准 `<script>` 元素的属性。重复使用或可预测的值不属于安全nonce。

HTTP标头:
```http
Content-Security-Policy: script-src 'nonce-{fresh-random-value}';
```

HTML:
```html
<script nonce="{fresh-random-value}">
    console.log("此脚本将被执行");
</script>
<script>
    alert("攻击者的脚本将被拦截");
</script>
```

**2. 使用Hash（哈希）**

根据脚本内容的精确字节计算哈希值（如SHA-256），并写入CSP标头。示例中的值只是格式占位符，不是可直接使用的哈希。

HTTP标头:
```http
Content-Security-Policy: script-src 'sha256-{base64-hash-of-exact-script-bytes}';
```

### 2.2.4 CSP违反的报告功能

发生策略违规时，浏览器可以向配置的端点发送报告。这有助于发现违规和潜在的配置错误，但报告本身不能证明发生了XSS攻击尝试。

```http
Reporting-Endpoints: csp-endpoint="https://example.com/csp-reports"
Content-Security-Policy: default-src 'self'; report-to csp-endpoint
```
当前规范已弃用 `report-uri`，但为兼容性仍可能保留。新配置使用 `Reporting-Endpoints` 标头声明报告端点，并由CSP的 `report-to` 指令引用端点名称。不要把旧版 `Report-To` 标头作为新配置的推荐方案。

---

## 2.3 基于SameSite Cookie的[CSRF](https://kenji.blog/zh-cn/p/web-application-vulnerability-owasp-top-10/)防御

在基于Cookie的认证中，Cookie自动附加到跨站请求是CSRF的成因之一。Cookie的 **SameSite属性**可限制部分跨站发送，但不能替代CSRF令牌等防护措施。

### 2.3.1 SameSite属性的3种模式

SameSite属性可以设置以下3个值。

1.  **Strict**
    跨站请求不会携带Cookie。这里的“站点”不同于“源”，判定依据包括scheme和可注册域名，因此同一站点的另一个源发起请求时仍可能携带Cookie。用户从外部链接进入时也可能无法延续登录状态。

2.  **Lax**
    跨站子请求和不安全方法通常不会携带Cookie；使用安全方法的顶级导航（如点击链接）则会携带。浏览器对未显式设置SameSite的Cookie处理不一，部分实现还有短时间例外。请显式设置SameSite。

3.  **None**
    此设置允许Cookie出现在跨站上下文中。当前浏览器要求同时设置 `Secure` 属性。

```http
Set-Cookie: session_id=abc123xyz; SameSite=Strict; Secure; HttpOnly
```

### 2.3.2 SameSite = Lax 的保护机制

下表列出显式设置 `SameSite=Lax` 时，对来自其他站点的请求通常适用的行为。浏览器实现以及来自同一站点其他源的请求可能不同。

| 用户的操作（在陷阱网站上） | HTTP方法 | 请求类型 | Cookie的发送 | 对[CSRF](https://kenji.blog/zh-cn/p/web-application-vulnerability-owasp-top-10/)的影响 |
| :--- | :--- | :--- | :--- | :--- |
| 点击链接 (`<a>`) | GET | 顶级导航 | **发送** | 不要设计会改变状态的GET请求 |
| 提交表单 (`<form>`) | GET | 顶级导航 | **发送** | 不要设计会改变状态的GET请求 |
| 提交表单 (`<form>`) | POST | 顶级导航 | **通常不发送** | 降低CSRF风险，但不是完整防护 |
| 异步请求（fetch、XHR） | GET/POST | 跨站子请求 | **通常不发送** | 还需考虑来自同一站点其他源的请求 |
| 加载图片 (`<img>`) | GET | 跨站子请求 | **通常不发送** | 不要用GET执行状态变更 |

`SameSite=Lax`可以抑制部分跨站POST请求，但不能使所有CSRF攻击失效。不要用GET改变状态；应使用CSRF令牌或框架防护，并考虑不可信子域名发起的同站请求。

---

# 3. 安全对策的权衡

在引入坚固的安全对策时，始终需要考虑 **便利性** 和 **性能** 之间的权衡（Trade-off）。

## 3.1 安全性 vs 便利性

例如，将SameSite设为 `Strict` 可限制从其他站点发送部分Cookie，并可能降低[CSRF](https://kenji.blog/zh-cn/p/web-application-vulnerability-owasp-top-10/)风险。但它不能覆盖所有威胁，包括来自同一站点另一个源的请求。此外，这也可能影响使用体验：用户通过促销邮件中的链接访问时，可能会被视为未登录。应根据应用特性选择 `Lax`，并考虑在重要操作中要求一次性密码或[重新认证](https://kenji.blog/zh-cn/p/oauth2-oidc-authentication-authorization-difference/)。

## 3.2 安全性 vs 性能

配置得当的CSP可增加一道防护层，但其效果取决于策略内容和适用范围。构建并维护严格策略需要运营成本。每次请求生成nonce以及发送CORS预检请求，也可能占用少量服务器资源和网络带宽。

在CORS中，设置合适的 `Access-Control-Max-Age` 可让浏览器复用预检结果，减少重复的网络请求。不过，浏览器会设置各自的缓存时长上限，实际收益也取决于浏览器和网络状况。

---

# 4. 总结与未来展望

本文从保护Web应用程序免受威胁的基础知识到最新技术进行了全面解析。

*   **[XSS](https://kenji.blog/zh-cn/p/web-application-vulnerability-owasp-top-10/)和[CSRF](https://kenji.blog/zh-cn/p/web-application-vulnerability-owasp-top-10/)**: 尽管是经典的漏洞，但至今仍会带来致命的危害。基于适当的转义和令牌的防御是基础。
*   **CORS**：控制浏览器与脚本共享哪些跨源响应的机制。它不是授权机制，也不会单独阻止简单请求的发送。
*   **CSP**：一种可减轻XSS影响的纵深防御，应与按上下文输出编码和安全DOM API并用。
*   **SameSite Cookie**：限制跨站Cookie发送的辅助措施，不能替代CSRF令牌或服务器端检查。

Web安全世界永远是一场猫鼠游戏。即使浏览器厂商提供了强大的防御机制（如CSP或SameSite），攻击者也会想出新的绕过手法（如DOM Clobbering或CSS Injection等）。

开发者需要认识到不存在“银弹”，并且必须彻底贯彻结合了输入值验证（Validation）、输出时转义、设置适当的HTTP标头（CSP、CORS、HSTS等），以及持续进行漏洞诊断的 **多层防御（Defense in Depth）** 方法。

请持续核对最新规范与浏览器实现，并结合安全输出处理、CSRF防护、CSP和访问控制。参考：[OWASP XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)、[OWASP CSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)、[WHATWG Fetch Standard](https://fetch.spec.whatwg.org/)、[W3C Content Security Policy Level 3](https://www.w3.org/TR/CSP3/)、[MDN CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)和[MDN Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies)。
