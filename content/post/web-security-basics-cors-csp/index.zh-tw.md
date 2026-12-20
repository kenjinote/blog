---
title: "Web安全性的基礎與最新動向：從XSS、CSRF到CORS、CSP"
description: "保護Web應用程式免受威脅的安全對策。從經典的XSS與CSRF，到現代必備技術的CORS、CSP及SameSite Cookie，進行全面的解說。"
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
Web應用程式持續演進，從單純的文件檢視器，蛻變為高度的業務系統與娛樂平台。伴隨而來的是，Web應用程式處理的資料變得越來越機密，也更容易成為網路攻擊的目標。

本文說明XSS與CSRF的機制及防護、CORS在瀏覽器中分享跨來源回應的用途、CSP對資源載入與執行的限制，以及SameSite Cookie的角色。這些機制目的不同：CORS不是授權機制，也不能取代CSRF防護。文中並說明各機制的適用範圍與限制。

---

# 1. 經典且在現代仍具威脅的漏洞

在Web應用程式的歷史中， **隱碼攻擊** (Injection) 與 **存取控制缺陷** 等相關漏洞由來已久，且至今仍是[OWASP](https://kenji.blog/zh-tw/p/web-application-vulnerability-owasp-top-10/) Top 10的常客。在此，我們將深入探討其中的代表：跨站指令碼 (XSS) 與跨站請求偽造 (CSRF)。

## 1.1 跨站指令碼 (XSS)

跨站指令碼（XSS）是一種攻擊手法，攻擊者將惡意的腳本注入到有漏洞的網站中，並讓瀏覽該網站的受害者在瀏覽器上執行該腳本。這可能讓攻擊者讀取頁面腳本可存取的資料、代替使用者執行操作，或散佈惡意軟體。若工作階段Cookie設有HttpOnly，腳本無法直接讀取其值，但仍可能借用使用者權限發出請求。

### 1.1.1 XSS的種類

XSS主要可分為以下三種：

1.  **反射型XSS (Reflected XSS)**
    攻擊者誘使使用者提交輸入，而應用程式未將輸出到HTML的輸入適當編碼時，瀏覽器便可能執行程式碼。僅在請求中包含腳本並不足以構成反射型XSS。
2.  **儲存型XSS (Stored XSS)**
    攻擊者把輸入提交到留言板或評論區等功能；如果該輸入之後被當成不安全HTML輸出，瀏覽者的瀏覽器便可能執行程式碼。影響範圍取決於受影響功能、瀏覽者與輸出方式。
3.  **基於DOM的XSS (DOM-based XSS)**
    用戶端JavaScript把URL等輸入未經安全處理就傳入危險的DOM操作介面時，便可能產生此漏洞；某些情況不需伺服器回應參與。

### 1.1.2 XSS的攻擊流程（以儲存型XSS為例）

下圖展示了儲存型XSS的攻擊流程。

```mermaid
sequenceDiagram
    participant Attacker as "攻擊者"
    participant Server as "脆弱的伺服器"
    participant Victim as "受害者"

    Attacker->>Server: "發布包含惡意腳本的評論"
    Note over Server: "將腳本儲存至資料庫"
    Server-->>Attacker: "發布完成"
    Victim->>Server: "請求評論列表頁面"
    Server-->>Victim: "回傳包含惡意腳本的HTML"
    Note over Victim: "瀏覽器執行腳本"
    Note over Victim: "注入程式碼以該來源的權限執行<br>不一定能直接讀取HttpOnly Cookie"
    Victim->>Attacker: "可讀取的頁面資料或操作結果可能被傳送"
```

### 1.1.3 [XSS](https://kenji.blog/zh-tw/p/web-application-vulnerability-owasp-top-10/)的具體程式碼範例與防禦策略

**有漏洞的程式碼範例（Node.js / Express）**

```javascript
app.get('/search', (req, res) => {
    const query = req.query.q;
    // 直接將使用者輸入輸出為HTML，因此容易受到XSS攻擊
    res.send(`<h1>搜尋結果: ${query}</h1>`);
});
```

僅送出這個值並不會執行腳本。只有應用程式未依輸出情境正確編碼，便將使用者輸入插入HTML時，才會形成XSS漏洞。

**防禦策略：跳脫處理 (Escape)**

防禦[XSS](https://kenji.blog/zh-tw/p/web-application-vulnerability-owasp-top-10/)的基礎在於將使用者輸入無害化（跳脫），使其不被當作HTML來解析。特別是將 `<`, `>`, `&`, `"`, `'` 這五個特殊字元轉換為HTML實體。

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
    res.send(`<h1>搜尋結果: ${query}</h1>`);
});
```

此函式僅適用於像本例這樣將值作為HTML本文文字輸出的情況。HTML屬性、JavaScript、CSS與URL各需要符合脈絡的處理；輸入驗證與HTML淨化也不是同一操作。React與Vue.js會跳脫一般範本輸出，但不會自動解決 `dangerouslySetInnerHTML`、`v-html`、不安全DOM操作或有漏洞的相依套件。

---

## 1.2 跨站請求偽造 ([CSRF](https://kenji.blog/zh-tw/p/web-application-vulnerability-owasp-top-10/))

跨站請求偽造（CSRF）利用瀏覽器自動附加Cookie等憑證的行為，誘使瀏覽器向可信網站送出使用者未預期的狀態變更請求。攻擊能否成立取決於認證方式與應用程式設計。

### 1.2.1 CSRF的攻擊流程

```mermaid
sequenceDiagram
    participant Victim as "受害者"
    participant BankServer as "銀行網站（已驗證）"
    participant AttackerSite as "攻擊者的陷阱網站"

    Victim->>BankServer: "登入"
    BankServer-->>Victim: "核發工作階段Cookie"
    Victim->>AttackerSite: "造訪陷阱網站"
    Note over AttackerSite: "嵌入了會自動傳送<br>不正當匯款請求的腳本或表單"
    AttackerSite->>BankServer: "匯款請求 (會自動附加受害者的Cookie)"
    BankServer-->>Victim: "匯款回應"
    Note over AttackerSite: "SOP會阻止陷阱網站讀取跨來源回應"
```

在以Cookie驗證的系統中，瀏覽器可能會自動將目標網站的Cookie附加到請求。[CSRF](https://kenji.blog/zh-tw/p/web-application-vulnerability-owasp-top-10/)會利用這項行為。狀態變更操作應使用框架防護或難以預測的CSRF權杖，並在伺服器端驗證。

### 1.2.2 CSRF的防禦策略

為了防禦CSRF，必須確認請求是否真的出於使用者的意願。

**1. 使用CSRF權杖 (Token)**

最常見的對策是，伺服器端產生一組難以猜測的隨機字串（CSRF權杖），並將其作為表單的隱藏欄位（ `hidden` ）嵌入。在收到請求時，比對儲存在工作階段中的權杖與傳送過來的權杖，若不一致則拒絕該請求。

```html
<!-- 在表單中嵌入CSRF權杖 -->
<form action="/transfer" method="POST">
    <input type="hidden" name="csrf_token" value="伺服器產生的隨機字串">
    <input type="text" name="amount" value="10000">
    <button type="submit">匯款</button>
</form>
```

**2. 活用SameSite Cookie屬性**

**SameSite** 屬性會限制部分跨網站請求中的Cookie傳送，是一種輔助防護措施。它不能取代CSRF權杖或伺服器端驗證。

---

# 2. 支撐現代Web安全性的防禦機制

隨著Web應用程式變得越來越複雜，以API為基礎的SPA（Single Page Application）成為主流，傳統對策的極限也逐漸顯現。因此，為了在瀏覽器層級確保安全性，新的標準接連問世。在此，我們將詳細解說作為現代Web安全性核心的 **CORS** 、 **CSP** 以及 **SameSite Cookie** 。

## 2.1 跨來源資源共用 (CORS)

Web長期以來採用一種強大的安全模型，稱為 **同源政策 (Same-Origin Policy: SOP)**。SOP等機制會限制某個來源中的文件或指令碼讀取另一來源的回應，但不會一概阻止跨來源請求，例如表單提交。

然而，現代Web常見前端（例如 `https://frontend.example.com`）與後端API（例如 `https://api.example.com`）使用不同來源。依SOP，除非API允許，否則前端程式無法讀取API回應；但請求本身仍可能送出。

**CORS（Cross-Origin Resource Sharing）**讓伺服器可允許指定來源的瀏覽器程式碼讀取回應。它不是伺服器端授權機制，也不會一律阻止簡單請求送出。

### 2.1.1 預檢請求 (Preflight Request) 的機制

對於不符合安全清單條件的部分跨來源請求，瀏覽器會在實際請求前先送出 **預檢請求**。例如PUT、DELETE、非安全清單中的標頭，或 `application/json` 等內容類型。符合簡單請求條件的POST（如表單內容類型）可能不觸發預檢。簡單請求可能直接送出，因此不可將CORS視為CSRF防護。

預檢請求使用 `OPTIONS` 方法，並包含以下標頭：
- `Origin`: 請求來源的網域
- `Access-Control-Request-Method`: 實際請求將使用的方法
- `Access-Control-Request-Headers`: 實際請求將使用的自訂標頭

```mermaid
sequenceDiagram
    participant Browser as "瀏覽器"
    participant API as "API伺服器 (api.example.com)"

    Note over Browser: "準備POST請求<br>(Content-Type: application/json)"
    Browser->>API: "[Preflight] OPTIONS /data<br>Origin: https://frontend.example.com<br>Access-Control-Request-Method: POST<br>Access-Control-Request-Headers: Content-Type"
    API-->>Browser: "200 OK<br>Access-Control-Allow-Origin: https://frontend.example.com<br>Access-Control-Allow-Methods: POST, GET, OPTIONS<br>Access-Control-Allow-Headers: Content-Type"
    Note over Browser: "Preflight驗證成功"
    Browser->>API: "[Actual Request] POST /data"
    API-->>Browser: "200 OK (資料)"
```

### 2.1.2 CORS設定的最佳實踐與效能

**正確設定 `Access-Control-Allow-Origin` **

`Access-Control-Allow-Origin: *`允許在請求不帶憑證時與任何來源共用回應。對於帶憑證的請求（例如設定`withCredentials: true`的XHR），不能使用萬用字元：伺服器必須回傳精確允許的來源，並設定`Access-Control-Allow-Credentials: true`。應適當限制允許的來源。

**透過快取預檢請求提升效能**

預檢會增加通訊成本。`Access-Control-Max-Age` 可指定結果的快取時間，但瀏覽器各自設有上限，實際時間未必等於指定值。

```http
Access-Control-Max-Age: 86400
```
（單位為秒。瀏覽器可能會限制實際快取時間。）

**效能比較（數學模型）**

在這個簡化模型中，$L$ 表示單向網路延遲，$2L$ 表示往返延遲，$S$ 表示伺服器處理時間。估算不包含連線建立、瀏覽器快取上限或平行處理。

一般的同源請求：
$ T_{normal} = 2L + S $

未快取的CORS請求（有預檢請求）：
$ T_{cors\_uncached} = 4L + S_{options} + S_{actual} $

快取後的CORS請求所需時間將會大幅縮短，幾乎等同於一般存取。

$$
\begin{aligned}
T_{cors\_cached} &= 2L + S_{actual} \\\\
&\approx T_{normal}
\end{aligned}
$$

在此模型中，快取預檢可以省去OPTIONS往返及其處理時間。實際節省取決於連線狀態、瀏覽器上限與網路條件。

---

## 2.2 內容安全策略 (CSP)

**內容安全策略 (Content Security Policy: CSP)**是限制瀏覽器可載入或執行哪些資源的多層防禦之一。CSP有時能減輕XSS的影響，但不能取代依輸出脈絡編碼、安全DOM API或HTML淨化。

### 2.2.1 CSP的基本語法

CSP是透過HTTP回應標頭 `Content-Security-Policy` 傳達給瀏覽器的。

```http
Content-Security-Policy: default-src 'self'; script-src 'self' https://trusted.cdn.com; img-src *;
```

- `default-src 'self'`: 為沒有更具體擷取指令的資源類型指定自身來源作為備援來源。
- `script-src 'self' https://trusted.cdn.com`: 僅允許從自身來源與指定的CDN載入JavaScript。
- `img-src *`: 圖片可以從任何地方載入。

### 2.2.2 藉由限制內嵌指令碼降低[XSS](https://kenji.blog/zh-tw/p/web-application-vulnerability-owasp-top-10/)的影響

設定 `script-src`（若未設定則使用 `default-src`）可以限制內嵌腳本與事件處理器屬性。nonce與hash可用來允許特定的`<script>`元素；一般建議移除事件屬性並改用`addEventListener`。範例政策不允許內嵌執行。設定錯誤或獲准腳本遭入侵仍有可能，因此CSP不能保證根除XSS。

```mermaid
flowchart TD
    A["使用者存取頁面"] --> B["伺服器回傳附帶CSP標頭的回應"]
    B --> C{"HTML內是否存在內聯<br>腳本？"}
    C -->|"Yes"| D{"是否受到CSP許可<br>(nonce/hash)？"}
    D -->|"No"| E["瀏覽器阻擋腳本執行<br>(防禦XSS攻擊)"]
    D -->|"Yes"| F["執行腳本"]
    C -->|"No"| G["進入外部腳本讀取判定"]
```

### 2.2.3 nonce與hash的活用

如果絕對有必要使用內聯腳本（例如：Google Analytics的標籤等），也有提供安全的許可方法。

**1. 使用Nonce (隨機數)**

每個包含CSP政策的回應，伺服器都應使用密碼學安全的亂數產生器建立新的、難以預測的nonce，並寫入CSP標頭及獲准 `<script>` 元素的屬性。重複使用或可預測的值都不是安全nonce。

HTTP標頭:
```http
Content-Security-Policy: script-src 'nonce-{fresh-random-value}';
```

HTML:
```html
<script nonce="{fresh-random-value}">
    console.log("此腳本將會被執行");
</script>
<script>
    alert("攻擊者的腳本將會被阻擋");
</script>
```

**2. 使用Hash (雜湊)**

根據腳本內容的精確位元組計算雜湊值（例如SHA-256），並寫入CSP標頭。範例中的值只是格式佔位符，並非可直接使用的雜湊。

HTTP標頭:
```http
Content-Security-Policy: script-src 'sha256-{base64-hash-of-exact-script-bytes}';
```

### 2.2.4 CSP違規的報告功能

發生政策違規時，瀏覽器可以向設定的端點發送報告。這有助於發現違規和可能的設定錯誤，但報告本身不能證明發生了XSS攻擊嘗試。

```http
Reporting-Endpoints: csp-endpoint="https://example.com/csp-reports"
Content-Security-Policy: default-src 'self'; report-to csp-endpoint
```
目前規範已棄用 `report-uri`，但為了相容性仍可能保留。新設定使用 `Reporting-Endpoints` 標頭宣告回報端點，再由CSP的 `report-to` 指令指定端點名稱。不要將舊版 `Report-To` 標頭視為新設定的建議方案。

---

## 2.3 藉由 SameSite Cookie 防禦[CSRF](https://kenji.blog/zh-tw/p/web-application-vulnerability-owasp-top-10/)

在以Cookie驗證的系統中，Cookie自動附加至跨網站請求是CSRF成因之一。Cookie的 **SameSite屬性**可限制部分跨網站傳送，但不能取代CSRF權杖等防護。

### 2.3.1 SameSite屬性的三種模式

SameSite屬性可以設定為以下三種值：

1.  **Strict**
    跨網站請求不會帶上Cookie。這裡的「網站」不同於「來源」，判定依據包含scheme與可註冊網域，因此同一網站的另一個來源發出請求時仍可能帶上Cookie。使用者從外部連結進入時，也可能無法延續登入狀態。

2.  **Lax**
    跨網站子請求與不安全方法通常不會帶上Cookie；使用安全方法的頂層導覽（如點擊連結）則會帶上。瀏覽器對未明確設定SameSite的Cookie處理方式不同，部分實作還有短時間例外。請明確設定SameSite。

3.  **None**
    此設定允許Cookie出現在跨網站情境中。現行瀏覽器要求同時設定 `Secure` 屬性。

```http
Set-Cookie: session_id=abc123xyz; SameSite=Strict; Secure; HttpOnly
```

### 2.3.2 SameSite = Lax 的保護機制

下表列出明確設定 `SameSite=Lax` 時，來自不同網站的請求通常適用的行為。瀏覽器實作以及來自同一網站其他來源的請求可能不同。

| 使用者的操作（在陷阱網站上） | HTTP方法 | 請求類型 | Cookie的傳送 | 對[CSRF](https://kenji.blog/zh-tw/p/web-application-vulnerability-owasp-top-10/)的影響 |
| :--- | :--- | :--- | :--- | :--- |
| 點擊連結 (`<a>`) | GET | 頂層導覽 | **傳送** | 不要設計會改變狀態的GET請求 |
| 傳送表單 (`<form>`) | GET | 頂層導覽 | **傳送** | 不要設計會改變狀態的GET請求 |
| 傳送表單 (`<form>`) | POST | 頂層導覽 | **通常不傳送** | 可降低CSRF風險，但不是完整防護 |
| 非同步通訊（fetch、XHR） | GET/POST | 跨網站子請求 | **通常不傳送** | 仍須考慮來自同一網站其他來源的請求 |
| 載入圖片 (`<img>`) | GET | 跨網站子請求 | **通常不傳送** | 不要以GET執行狀態變更 |

`SameSite=Lax`可抑制部分跨網站POST請求，但不能使所有CSRF攻擊失效。不要以GET改變狀態；應使用CSRF權杖或框架防護，並考慮不可信子網域發出的同網站請求。

---

# 3. 安全性對策的權衡

在導入堅固的安全性對策時，必須時常考量 **便利性** 與 **效能** 之間的權衡（Trade-off）。

## 3.1 安全性 vs 便利性

例如，如果將Cookie的 SameSite 屬性設定為 `Strict` ，對抗[CSRF](https://kenji.blog/zh-tw/p/web-application-vulnerability-owasp-top-10/)會非常有效，但當使用者點擊促銷郵件的連結存取自家網站時，可能會被當作未登入狀態處理，進而損害UX（使用者體驗）。我們需要根據應用程式的特性選擇 `Lax` ，並在重要的操作時要求輸入一次性密碼或重新驗證，以取得平衡。

## 3.2 安全性 vs 效能

設定適當的CSP可增加一道防護層，但效果取決於政策與套用範圍。建構及維護嚴格政策需要營運成本。每次回應產生nonce，以及CORS預檢請求，也可能消耗少量伺服器資源與網路頻寬。

在CORS中，設定適當的 `Access-Control-Max-Age` 可讓瀏覽器重用預檢結果，減少重複的網路請求。不過，瀏覽器會套用各自的快取上限，實際效益也會受到瀏覽器與網路狀況影響。

---

# 4. 總結與未來展望

本文解說了為了保護Web應用程式免受威脅的基礎知識與最新技術。

*   **[XSS](https://kenji.blog/zh-tw/p/web-application-vulnerability-owasp-top-10/)與[CSRF](https://kenji.blog/zh-tw/p/web-application-vulnerability-owasp-top-10/)**: 雖然古老，但至今仍會帶來致命損害的漏洞。適當的跳脫處理與權杖防禦是基礎。
*   **CORS**：控制瀏覽器與指令碼共用哪些跨來源回應的機制。它不是授權機制，也不會單獨阻止簡單請求的傳送。
*   **CSP**：可降低XSS影響的多層防禦，應與依脈絡編碼輸出及安全DOM API併用。
*   **SameSite Cookie**：限制跨網站Cookie傳送的輔助措施，不能取代CSRF權杖或伺服器端檢查。

Web安全性的世界是一場永無止盡的貓鼠遊戲。即使瀏覽器廠商提供了強大的防禦機制（CSP或SameSite），攻擊者也會想出新的繞過手法（如DOM Clobbering或CSS Injection等）。

開發者必須認知到「銀彈」並不存在，並徹底貫徹結合輸入值驗證（Validation）、輸出時跳脫、正確的HTTP標頭設定（CSP、CORS、HSTS等），以及持續進行弱點掃描的 **多層次防禦 (Defense in Depth)** 策略。

請持續核對最新規範與瀏覽器實作，並結合安全輸出處理、CSRF防護、CSP與存取控制。參考：[OWASP XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)、[OWASP CSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)、[WHATWG Fetch Standard](https://fetch.spec.whatwg.org/)、[W3C Content Security Policy Level 3](https://www.w3.org/TR/CSP3/)、[MDN CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)與[MDN Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies)。
