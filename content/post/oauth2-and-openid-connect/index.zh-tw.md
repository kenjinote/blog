---
title: "OAuth 2.0 與 OpenID Connect：「驗證」與「授權」有何不同？"
description: "現代登入機制的背後原理與 JWT (JSON Web Token) 的運作方式。"
date: 2026-09-27T13:55:42+09:00
slug: oauth2-and-openid-connect
categories: ["technology", "software-development"]
tags: ["tech", "security", "authentication", "authorization", "oauth2"]
image: eyecatch.jpg
---

在使用網路服務時，我們經常會看到「使用 Google 登入」、「使用 X (原 Twitter) 登入」等按鈕，這已經是家常便飯。然而，真正了解這些按鈕背後運作原理的開發者，可能意外地少。

支撐這個機制的，是 **OAuth 2.0** 與 **OpenID Connect (OIDC)** 這兩個標準協定。而要了解這些協定，最重要的一步，就是正確體認「驗證 (Authentication)」與「授權 (Authorization)」這兩個概念的差異。

本篇文章將從這兩個概念的差異開始說起，深入探討 OAuth 2.0 的授權流程、歷史背景、將 OAuth 挪用於驗證的風險，以及為了解決此問題而誕生的 OpenID Connect，最後還會介紹現代驗證與授權基礎架構中不可或缺的 JWT (JSON Web Token) 的運作機制。

## 1. 驗證 (Authentication) 與授權 (Authorization) 的根本差異

在資安領域中，驗證與授權是完全不同的概念。如果將兩者混淆，將會成為產生重大資安漏洞的原因。

### 驗證 (Authentication / AuthN)
這是用來確認 **「你是誰？ (Who are you?)」** 的流程。
以現實世界來說，這相當於出示護照或駕照來證明身分的行為。
在系統上，輸入使用者 ID 與密碼、生物辨識（指紋或臉部），或是使用智慧型手機進行多重要素驗證（MFA）等，都屬於驗證。

### 授權 (Authorization / AuthZ)
護照可以證明身分，但僅憑這一點並不能決定你是否有權進入 VIP 室或閱覽機密檔案。
以現實世界來說，這相當於判斷「你是否有權限進入這間 VIP 室」或「你是否能閱覽這份機密文件」的行為，而與你是否持有護照無關。
在系統上，「允許一般使用者僅能讀取，而允許管理員寫入與刪除」這類的存取控制，就屬於授權。

### 兩者的關聯性
通常，**驗證會先於授權進行**。因為必須先確定「你是誰（驗證）」之後，才能判斷「允許該對象做什麼（授權）」。
不過，這兩個是獨立的概念，因此「雖然已正確通過驗證，但並未獲准執行特定操作」的狀態是非常普遍的。

## 2. OAuth 2.0 的本質與歷史背景

OAuth 2.0 常常被誤解為「用於登入的協定」，但本質上它是一個 **「授權 (Authorization)」的框架**。

### 歷史背景與 OAuth 的誕生
過去，當網路服務想要使用其他服務的資料時（例如：相片分享服務想要取得社群網站的好友名單），會採取讓使用者直接輸入「社群網站的 ID 與密碼」這種非常危險的做法。這被稱為「密碼反模式 (Password Anti-pattern)」。

這表示使用者必須將自己的密碼交給第三方應用程式，如果該應用程式心懷不軌，使用者的帳號就會完全被劫持。

為了解決這個問題，**OAuth** 應運而生。OAuth 的基本概念是：「與其交出密碼，不如給予一把權限受限的『鑰匙 (Access Token, 存取權杖)』」。

### OAuth 2.0 的主要角色 (Role)
要了解 OAuth 2.0，必須先掌握四種角色：

1. **資源擁有者 (Resource Owner)**: 擁有資料存取權限的使用者。
2. **用戶端 (Client)**: 想要存取使用者資料的應用程式（例如：相片列印 App）。
3. **授權伺服器 (Authorization Server)**: 負責驗證使用者並核發存取權杖給用戶端的伺服器（例如：Google 的驗證伺服器）。
4. **資源伺服器 (Resource Server)**: 保存使用者資料，負責驗證存取權杖並提供資料的伺服器（例如：Google Photo API）。

### 授權碼流程 (Authorization Code Flow)
目前的 OAuth 2.0 安全指引建議使用搭配 PKCE 的授權碼授權。公開用戶端必須使用 PKCE，機密用戶端也建議使用（[RFC 9700](https://www.rfc-editor.org/rfc/rfc9700.html)）。

```mermaid
sequenceDiagram
    participant User as 資源擁有者(User)
    participant Client as 用戶端(App)
    participant AuthZ as 授權伺服器
    participant Resource as 資源伺服器

    User->>Client: 開始使用服務
    Client->>User: 重新導向至授權伺服器 (PKCE code_challenge)
    User->>AuthZ: 登入並核准權限 (同意畫面)
    AuthZ->>User: 賦予授權碼並重新導向
    User->>Client: 傳遞授權碼
    Client->>AuthZ: 使用 `code_verifier`（PKCE）兌換授權碼；機密用戶端也須進行用戶端驗證
    AuthZ->>Client: 核發存取權杖 (Access Token)
    Client->>Resource: 出示存取權杖並要求資料
    Resource->>Client: 回傳資料
```

授權碼授權會先透過瀏覽器傳遞短效的授權碼，再於權杖端點將它兌換成權杖。伺服器端的機密用戶端會在後端完成兌換，因此存取權杖不會經過瀏覽器。瀏覽器中的 SPA 與原生 App 屬於公開用戶端，會直接收到權杖。嵌入 App 的用戶端密碼並不保密；應使用 PKCE 並妥善保護權杖，避免外洩。

## 3. 將 OAuth 挪用於驗證的風險

隨著 OAuth 2.0 的普及，越來越多開發者開始認為：「如果使用這個機制，是不是就能在不讓使用者管理 ID/密碼的情況下，實作登入功能？」這就是所謂「社群登入 (Social Login)」的開端。

然而，正如前面所述，OAuth 是「授權」的協定，而非「驗證」的協定。如果直接將 OAuth 挪用於驗證，將會產生以下嚴重的風險：

### 1. 「擁有存取權杖 ＝ 該使用者」的誤解
存取權杖代表的是「存取特定資源的權限」，並不能用來證明「誰通過了驗證」。
這會帶來例如「權杖替換攻擊 (Token Substitution Attack)」的風險，也就是惡意的另一個用戶端 (App B) 可以將取得的存取權杖，傳送給目標用戶端 (App A) 以嘗試登入。

### 2. 驗證事件的資訊不足
OAuth 2.0 並未標準化存取權杖中的驗證事件宣告。權杖格式與屬性取決於具體實作，個別權杖也可能包含自訂驗證資料。因此，不要把存取權杖當成使用者已通過驗證的證明。若應用程式需要驗證時間或方式，應使用 OIDC ID 權杖，並在相關宣告存在時驗證 `auth_time`、`acr` 或 `amr`。

## 4. OpenID Connect (OIDC) 的誕生

為了解決這些「將 OAuth 用於驗證時的問題點」，**OpenID Connect (OIDC)** 誕生了。

OIDC 是作為 OAuth 2.0 的擴充規格而建立的。簡單來說，它就是 **「在 OAuth 2.0 的授權流程之上，加上名為 ID 權杖 (ID Token) 的『驗證證明書』」**。

相較於 OAuth 2.0 核發的是「存取權杖 (飯店的房間鑰匙)」，OIDC 則是額外再核發「ID 權杖 (身分證明)」。

### ID 權杖的作用
OpenID Connect 將 ID 權杖定義為 JWT。RFC 7519 規範 JWT 的一般格式，可對其簽章、以 MAC 保護或加密。

## 5. JWT (JSON Web Token) 的機制與驗證
本節介紹 JWT 的結構，以及驗證 OIDC ID 權杖時需要進行的檢查。

### JWT 的結構
JWT 以精簡且適用於 URL 的格式表示宣告（[RFC 7519](https://www.rfc-editor.org/rfc/rfc7519.html)）。JWS 以數位簽章或 MAC 保護完整性；JWE 則會加密宣告。

已簽章的精簡 JWS 依下列順序包含三個部分：

`Header.Payload.Signature`

下方的三段格式是精簡 JWS 的範例；精簡 JWE 通常有五段。Base64URL 是編碼，不是加密，因此簽章 JWT 的內容若未另外加密，仍可被讀取。請勿在未加密的 JWT 中放入機密資訊。在 OIDC 中，`sub` 於發行者的範圍內識別使用者，`aud` 則包含用戶端 ID。

1. **Header (標頭)**:
   包含權杖類型 (JWT) 以及用於簽章的演算法 (例如：RS256) 等中介資料。
2. **Payload (內容/負載)**:
   包含實際資料 (宣告, Claims)。在 OIDC 的 ID 權杖中，會包含以下這類資訊 (標準宣告)：
   - `iss` (Issuer): 核發權杖的授權伺服器 URL。
   - `sub` (Subject): 使用者的唯一識別碼。
   - `aud` (Audience): 權杖的接收者 (用戶端 ID)。
   - `exp` (Expiration Time): 權杖的有效期限。
   - `iat` (Issued At): 權杖核發的日期時間。

3. **簽章 / 驗證標記**: JWS 簽章或 MAC 可防止標頭與內容遭到未察覺的竄改，但不會隱藏內容。非對稱簽章使用私鑰簽署、對應的公鑰驗證；MAC 則使用共用密鑰。

### JWT 的驗證流程
使用 ID 權杖前，請遵循 [OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html) 的驗證規則。在授權碼流程中，對於直接從權杖端點收到的權杖，規範也允許以 TLS 伺服器驗證取代簽章驗證。

1. **簽章與演算法**：只接受為發行者設定的簽章演算法，並使用相應的發行者金鑰資料驗證（例如，非對稱簽章使用公開的 JWKS 公鑰，MAC 使用已設定的共用密鑰）。
2. **確認 `iss` (Issuer)**: 確認權杖是否由預期的授權伺服器所核發。
3. **確認 `aud` (Audience)**: 確認權杖是否是核發給自己的應用程式。(為了防止其他 App 的權杖遭到盜用)。
4. **確認 `exp` (Expiration)**: 確認權杖是否已過期。

5. **確認 `nonce`**：若驗證要求曾送出 `nonce`，請確認 ID 權杖中的值與其相同。

在 OIDC 中，`aud` 必須包含自己的 `client_id`；只有在預期範圍內才信任其他受眾，若有多個受眾也要驗證 `azp`。`iss` 必須與預期發行者完全相符，且只接受為該發行者設定的簽章演算法。

## 總結

*   **驗證 (AuthN)** 是用來確認「是誰」，而 **授權 (AuthZ)** 則是用來控制「能做什麼」。
*   **OAuth 2.0** 是一種安全委派資源存取權限 (存取權杖) 的「授權」協定。
*   直接將 OAuth 用於登入 (驗證) 是危險的。
*   **OpenID Connect (OIDC)** 擴充了 OAuth 2.0，是一種用來實現安全登入的「驗證」協定。
*   OIDC 核發的 **ID 權杖 (JWT)** 可用來證明使用者的驗證結果，並必須經過適當的驗證 (簽章、`iss`、`aud`、`exp`)。

正確理解這些協定與概念並加以實作，便能建構出對使用者來說既便利又安全的應用程式。在現代的網頁與行動應用開發中，OAuth 2.0 與 OIDC 的知識，已經可以說是必須具備的基本常識了。
