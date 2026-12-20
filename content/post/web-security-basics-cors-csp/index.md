---
title: "Webセキュリティの基礎と最新動向：XSS, CSRFからCORS, CSPまで"
description: "Webアプリケーションを脅威から守るためのセキュリティ対策。古典的なXSSやCSRFから、現代の必須技術であるCORS、CSP、SameSite Cookieまでを網羅的に解説します。"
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

# はじめに
Webアプリケーションは進化を続け、単なるドキュメントビューアから、高度な業務システムやエンターテイメントプラットフォームへと変貌を遂げました。それに伴い、Webアプリケーションが扱うデータはますます機密性の高いものとなり、サイバー攻撃の標的となりやすくなっています。

本記事では、XSSやCSRFの仕組みと対策、CORSによるブラウザー上のクロスオリジン応答共有、CSPによるリソース制御、SameSite Cookieの役割を説明します。これらは別々の目的を持つ仕組みであり、CORSは認可やCSRF対策の代わりにはなりません。コード例と図を使い、各対策の適用範囲と限界も示します。

---

# 1. 古典的かつ現代でも脅威となる脆弱性

Webアプリケーションの歴史の中で古くから存在し、現在でも[OWASP](https://kenji.blog/p/web-application-vulnerability-owasp-top-10/) Top 10の常連となっているのが **インジェクション** や **アクセス制御の不備** に関連する脆弱性です。ここでは、その代表格であるクロスサイトスクリプティング（XSS）とクロスサイトリクエストフォージェリ（CSRF）について深く掘り下げます。

## 1.1 クロスサイトスクリプティング (XSS)

クロスサイトスクリプティング（XSS）は、攻撃者が悪意のあるスクリプトを脆弱なWebサイトに注入し、それを閲覧したユーザーのブラウザ上で実行させる攻撃手法です。これにより、セッショントークンの窃取、ユーザーの操作の偽装、さらにはマルウェアの配布など、甚大な被害をもたらす可能性があります。

### 1.1.1 XSSの種類

XSSは主に以下の3つに分類されます。

1.  **Reflected XSS（反射型XSS）**
    攻撃者が用意したリンクなどを通じて入力を送らせ、アプリケーションがその値を適切にエンコードせずHTMLへ反映したとき、ブラウザー上でコードが実行される手法です。単にスクリプトを含むリクエストを送っただけで成立するわけではありません。
2.  **Stored XSS（蓄積型XSS）**
    掲示板やコメント欄などに保存された入力が、後で不適切にHTMLとして出力されることで、閲覧者のブラウザー上でコードが実行される手法です。影響範囲は閲覧者や機能、出力方法によって異なります。
3.  **DOM-based XSS**
    クライアント側のJavaScriptがURLなどの入力を危険なDOM操作先へ安全でない形で渡すことで発生する脆弱性です。サーバー応答を介さずに成立する場合もあります。

### 1.1.2 XSSの攻撃フロー（Stored XSSの例）

以下の図は、Stored XSSの攻撃フローを示しています。

```mermaid
sequenceDiagram
    participant Attacker as 攻撃者
    participant Server as 脆弱なサーバー
    participant Victim as 被害者

    Attacker->>Server: 悪意のあるスクリプトを含むコメントを投稿
    Note over Server: スクリプトをDBに保存
    Server-->>Attacker: 投稿完了
    Victim->>Server: コメント一覧ページをリクエスト
    Server-->>Victim: 悪意のあるスクリプトを含むHTMLをレスポンス
    Note over Victim: ブラウザがスクリプトを実行
    Note over Victim: 注入されたコードが同一オリジンの権限で動作<br>HttpOnly Cookieの値を直接読めるとは限らない
    Victim->>Attacker: 読み取り可能なページ情報や操作結果を送信する場合がある
```

### 1.1.3 [XSS](https://kenji.blog/p/web-application-vulnerability-owasp-top-10/)の具体的なコード例と防御策

**脆弱なコード例（Node.js / Express）**

```javascript
app.get('/search', (req, res) => {
    const query = req.query.q;
    // ユーザー入力をそのままHTMLに出力しているため、XSSに対して脆弱
    res.send(`<h1>検索結果: ${query}</h1>`);
});
```

この値を送るだけでスクリプトが実行されるわけではありません。アプリケーションがユーザーの値を、出力先の文脈に合ったエンコードをせずHTMLへ挿入した場合にXSSが成立します。

**防御策：エスケープ処理**

[XSS](https://kenji.blog/p/web-application-vulnerability-owasp-top-10/)対策では、ユーザー入力を出力先の文脈に合わせてエンコードします。HTML本文のテキストとして出力する場合は、`<`, `>`, `&`, `"`, `'` をHTMLエンティティへ変換し、HTMLとして解釈されないようにします。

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
    res.send(`<h1>検索結果: ${query}</h1>`);
});
```

この関数は、この例のように値をHTML本文のテキストとして出力する場合に限った例です。HTML属性、JavaScript、CSS、URLなど別の文脈にはそれぞれ適切な処理が必要で、入力の検証やHTMLサニタイズとも区別してください。ReactやVue.jsは通常のテンプレート出力をエスケープしますが、 `dangerouslySetInnerHTML` （React）や `v-html` （Vue.js）などの危険な出力先、DOM操作、依存ライブラリの問題までは自動で解決しません。

---

## 1.2 クロスサイトリクエストフォージェリ ([CSRF](https://kenji.blog/p/web-application-vulnerability-owasp-top-10/))

クロスサイトリクエストフォージェリ（CSRF）は、ブラウザーがCookieなどの認証情報を自動で付ける仕組みを悪用し、利用者の意図しない状態変更リクエストを信頼されたサイトへ送らせる攻撃です。成立条件は認証方式とサイトの実装に依存します。

### 1.2.1 CSRFの攻撃フロー

```mermaid
sequenceDiagram
    participant Victim as 被害者
    participant BankServer as 銀行サイト（認証済み）
    participant AttackerSite as 攻撃者の罠サイト

    Victim->>BankServer: ログイン
    BankServer-->>Victim: セッションCookieを付与
    Victim->>AttackerSite: 罠サイトを訪問
    Note over AttackerSite: 不正な送金リクエストを自動送信する<br>スクリプトやフォームが埋め込まれている
    AttackerSite->>BankServer: 送金リクエスト (VictimのCookieが自動で付与される)
    BankServer-->>Victim: 送金処理の応答
    Note over AttackerSite: SOPにより罠サイトはクロスオリジン応答を読み取れない
```

Cookieを使う認証では、ブラウザーが対象サイト向けのCookieをリクエストへ自動で付けることがあります。[CSRF](https://kenji.blog/p/web-application-vulnerability-owasp-top-10/)はこの性質を悪用します。状態変更操作では、フレームワークの保護機能や予測困難なCSRFトークンを使い、サーバー側で検証してください。

### 1.2.2 CSRFの防御策

CSRFを防ぐためには、リクエストが本当にユーザーの意図した操作によるものかを確認する必要があります。

**1. CSRFトークンの利用**

最も一般的な対策は、サーバー側でランダムな推測困難な文字列（CSRFトークン）を生成し、フォームの隠しフィールド（ `hidden` ）として埋め込む方法です。リクエスト受信時に、セッションに保存されたトークンと送信されたトークンを比較し、一致しなければリクエストを拒否します。

```html
<!-- フォームにCSRFトークンを埋め込む -->
<form action="/transfer" method="POST">
    <input type="hidden" name="csrf_token" value="サーバーで生成されたランダムな文字列">
    <input type="text" name="amount" value="10000">
    <button type="submit">送金</button>
</form>
```

**2. SameSite Cookie属性の活用**

**SameSite** 属性は一部のクロスサイト要求におけるCookie送信を制限する補助策です。CSRFトークンやサーバー側の検証を置き換えるものではありません。

---

# 2. 現代のWebセキュリティを支える防御機構

Webアプリケーションが複雑化し、APIベースのSPA（Single Page Application）が広く使われる中、ブラウザーが応答の共有やリソース読み込みを制御する仕組みも重要です。ここでは **CORS**、**CSP**、**SameSite Cookie** の役割と、これらだけでは防げない攻撃も説明します。

## 2.1 オリジン間リソース共有 (CORS)

Webには古くから **同一オリジンポリシー（Same-Origin Policy: SOP）** という強力なセキュリティモデルが存在します。SOPは、あるオリジンの文書やスクリプトが別オリジンの応答を読み取ることなどを制限するモデルです。フォーム送信など一部のクロスオリジン要求そのものを一律に防ぐものではありません。

しかし、現代のWebでは、フロントエンド（例： `https://frontend.example.com` ）とバックエンドAPI（例： `https://api.example.com` ）のオリジンが異なる構成が一般的です。SOPにより、APIが許可を返さない場合、フロントエンドのスクリプトはAPIの応答を読み取れません。ただし、リクエスト自体が送信される場合があります。

サーバーが許可したオリジンのブラウザーコードに応答を共有する仕組みが **CORS（Cross-Origin Resource Sharing）** です。CORSはサーバー側の認可機構ではなく、単純リクエストの送信自体を一律に止めるものでもありません。

### 2.1.1 プリフライトリクエスト (Preflight Request) の仕組み

一定の条件を満たさないクロスオリジンリクエストでは、ブラウザーが実際のリクエストに先立って **プリフライトリクエスト** を送ります。PUTやDELETE、許可リスト外のヘッダー、 `application/json` などが例です。POSTでも、フォーム形式などの単純リクエスト条件を満たせばプリフライトなしで送信される場合があります。プリフライトがない単純リクエストもあるため、CORSをCSRF対策として扱ってはいけません。

プリフライトリクエストは `OPTIONS` メソッドを使用し、通常は次のヘッダーを含みます。
- `Origin`: リクエスト元のオリジン
- `Access-Control-Request-Method`: 実際のリクエストで使用するメソッド
- `Access-Control-Request-Headers`: 実際のリクエストで使用するカスタムヘッダー

```mermaid
sequenceDiagram
    participant Browser as ブラウザ
    participant API as APIサーバー (api.example.com)

    Note over Browser: POSTリクエストを準備<br>(Content-Type: application/json)
    Browser->>API: [Preflight] OPTIONS /data<br>Origin: https://frontend.example.com<br>Access-Control-Request-Method: POST<br>Access-Control-Request-Headers: Content-Type
    API-->>Browser: 200 OK<br>Access-Control-Allow-Origin: https://frontend.example.com<br>Access-Control-Allow-Methods: POST, GET, OPTIONS<br>Access-Control-Allow-Headers: Content-Type
    Note over Browser: Preflight検証成功
    Browser->>API: [Actual Request] POST /data
    API-->>Browser: 200 OK (データ)
```

### 2.1.2 CORS設定のベストプラクティスとパフォーマンス

**適切な `Access-Control-Allow-Origin` の設定**

`Access-Control-Allow-Origin: *` は、資格情報を伴わないリクエストについて、すべてのオリジンへの応答共有を許可します。Cookieなどを伴うリクエスト（XHRの `withCredentials: true` など）ではワイルドカードを使えず、サーバーは許可した正確なオリジンを返し、`Access-Control-Allow-Credentials: true` も指定する必要があります。許可するオリジンは適切に制限してください。

**プリフライトのキャッシュによるパフォーマンス向上**

プリフライトリクエストは通信のオーバーヘッドになります。 `Access-Control-Max-Age` ヘッダーでキャッシュ時間を指定できますが、ブラウザーごとに上限があり、指定値がそのまま使われるとは限りません。

```http
Access-Control-Max-Age: 86400
```
（単位は秒。実際のキャッシュ時間はブラウザー側の上限にも左右されます。）

**パフォーマンスの比較（数式モデル）**

単純化のため、片道のネットワーク遅延を $L$、往復遅延を $2L$、サーバー処理時間を $S$ とします。接続確立、キャッシュ上限、並列化などは含めない概算です。

通常の同一オリジンリクエスト：
$$ T_{normal} = 2L + S $$

キャッシュされていないCORSリクエスト（プリフライトあり）：
$$ T_{cors\_uncached} = 4L + S_{options} + S_{actual} $$

プリフライトがキャッシュされている場合の単純化した所要時間の見積もりは、次のとおりです。

$$
\begin{aligned}
T_{cors\_cached} &= 2L + S_{actual} \\\\
&\approx T_{normal}
\end{aligned}
$$

このモデルでは、プリフライトのキャッシュによりOPTIONSの往復と処理時間を省けます。実際の短縮幅は接続状態、ブラウザーのキャッシュ上限、ネットワーク条件によって異なります。

---

## 2.2 コンテンツセキュリティポリシー (CSP)

**コンテンツセキュリティポリシー（Content Security Policy: CSP）** は、ブラウザーが読み込んだり実行したりできるリソースを制限する多層防御の一つです。CSPはXSSの影響を抑えられる場合がありますが、文脈に応じた出力エンコードや安全なDOM API、HTMLサニタイズの代わりにはなりません。

### 2.2.1 CSPの基本構文

CSPは、HTTPレスポンスヘッダー `Content-Security-Policy` を通じてブラウザに伝達されます。

```http
Content-Security-Policy: default-src 'self'; script-src 'self' https://trusted.cdn.com; img-src *;
```

- `default-src 'self'`: 個別の取得先ディレクティブがない種類のリソースについて、既定の読み込み元を自身のオリジンに制限。
- `script-src 'self' https://trusted.cdn.com`: JavaScriptの読み込みを自身のオリジンと指定したCDNからのみ許可。
- `img-src *`: 画像はどこからでも読み込み可能。

### 2.2.2 インラインスクリプト制限による[XSS](https://kenji.blog/p/web-application-vulnerability-owasp-top-10/)の影響低減

`script-src`（未設定なら `default-src`）でインラインスクリプトやイベントハンドラーを制限できます。nonceやhashは個別の `<script>` 要素の許可に使い、イベント属性は削除して `addEventListener` へ移すのが基本です。例のポリシーはインライン実行を許可しません。設定ミスや許可済みスクリプトの侵害は残り得るため、CSPはXSSを根絶する保証にはなりません。

```mermaid
flowchart TD
    A["ユーザーがページにアクセス"] --> B["サーバーがCSPヘッダー付きでレスポンス"]
    B --> C{"HTML内にインライン<br>スクリプトが存在するか?"}
    C -- "Yes" --> D{"CSPで許可<br>(nonce/hash)されているか?"}
    D -- "No" --> E["ブラウザーがこの実行をブロック<br>(XSSの影響を抑える)"]
    D -- "Yes" --> F["スクリプト実行"]
    C -- "No" --> G["外部スクリプトの読み込み判定へ"]
```

### 2.2.3 nonceとhashの活用

どうしてもインラインスクリプトを使用しなければならない場合（例：Google Analyticsのタグなど）、安全に許可する方法が用意されています。

**1. Nonce（ノンス）の利用**

サーバーがリクエストごとに暗号学的に安全で予測困難なnonceを新しく生成し、CSPヘッダーと許可する `<script>` タグの属性に指定します。再利用や予測可能な値は安全なnonceになりません。

HTTPヘッダー:
```http
Content-Security-Policy: script-src 'nonce-{fresh-random-value}';
```

HTML:
```html
<script nonce="{fresh-random-value}">
    console.log("このスクリプトは実行されます");
</script>
<script>
    alert("nonceのないインラインスクリプトはポリシーで拒否されます");
</script>
```

**2. Hash（ハッシュ）の利用**

スクリプト本文の正確なバイト列からハッシュ値（SHA-256など）を計算し、CSPヘッダーに指定します。表示例の値は形式を示すプレースホルダーであり、そのまま使えるハッシュではありません。

HTTPヘッダー:
```http
Content-Security-Policy: script-src 'sha256-{base64-hash-of-exact-script-bytes}';
```

### 2.2.4 CSP違反のレポート機能

CSP違反時にブラウザーから設定したエンドポイントへレポートを送信させる機能があります。違反や設定ミスの可能性を把握する助けになりますが、それだけでXSSの試行があったと断定はできません。

```http
Reporting-Endpoints: csp-endpoint="https://example.com/csp-reports"
Content-Security-Policy: default-src 'self'; report-to csp-endpoint
```
現在の仕様では `report-uri` は非推奨ですが、互換性のため残す実装もあります。新しい構成では `Reporting-Endpoints` ヘッダーで送信先を宣言し、CSPの `report-to` ディレクティブで名前を指定します。旧 `Report-To` ヘッダーを新規構成の推奨として扱わないでください。

---

## 2.3 SameSite Cookie による[CSRF](https://kenji.blog/p/web-application-vulnerability-owasp-top-10/)防御

Cookieを使う認証では、クロスサイトリクエストにCookieが自動送信されることがCSRFの一因になります。Cookieの **SameSite属性** はクロスサイト送信を制限する補助策ですが、CSRFトークンなどの適切な対策を置き換えるものではありません。

### 2.3.1 SameSite属性の3つのモード

SameSite属性には以下の3つの値を設定できます。

1.  **Strict**
    クロスサイトリクエストにはCookieを送信しません。ここでの「サイト」はオリジンと同じではなく、スキームと登録可能ドメインを基準に判定されるため、同じサイト内の別オリジンからのリクエストには送信される場合があります。外部リンクからの移動でログイン状態が引き継がれないなど、利便性を損なうことがあります。

2.  **Lax**
    クロスサイトのサブリクエストや危険なメソッドでは通常Cookieを送りませんが、安全なメソッドを使うトップレベルナビゲーション（リンク先への移動など）では送信します。属性を省略したCookieをLax相当として扱うかはブラウザーにより異なり、省略時の一部実装には短時間の例外もあります。明示的なSameSite設定を行ってください。

3.  **None**
    クロスサイトコンテキストでもCookie送信を許可します。現行ブラウザーでは `Secure` 属性が必要です。

```http
Set-Cookie: session_id=abc123xyz; SameSite=Strict; Secure; HttpOnly
```

### 2.3.2 SameSite = Lax の保護メカニズム

以下は、別サイトからのリクエストに対する、明示的な `SameSite=Lax` 設定の典型的な挙動です。ブラウザー実装や同一サイト内の別オリジンからの要求では結果が異なる場合があります。

| ユーザーの操作（罠サイト上） | HTTPメソッド | リクエストの種類 | Cookieの送信 | [CSRF](https://kenji.blog/p/web-application-vulnerability-owasp-top-10/)への影響 |
| :--- | :--- | :--- | :--- | :--- |
| リンク (`<a>`) のクリック | GET | トップレベルナビゲーション | **送信される** | GETで状態を変更する設計は避ける |
| フォーム (`<form>`) の送信 | GET | トップレベルナビゲーション | **送信される** | GETで状態を変更する設計は避ける |
| フォーム (`<form>`) の送信 | POST | トップレベルナビゲーション | **通常は送信されない** | CSRFリスクを下げるが、単独の防御ではない |
| 非同期通信 (fetch, XHR) | GET/POST | クロスサイトのサブリクエスト | **通常は送信されない** | 同一サイト内の別オリジンなどは別途考慮する |
| 画像の読み込み (`<img>`) | GET | クロスサイトのサブリクエスト | **通常は送信されない** | 状態変更にGETを使わない |

`SameSite=Lax` は一部のクロスサイトPOSTを抑止しますが、CSRF全般を無効化しません。GETで状態を変更しないこと、CSRFトークンやフレームワークの保護機能を使うこと、信頼できないサブドメインを含む同一サイト内の脅威も考慮することが必要です。

---

# 3. セキュリティ対策のトレードオフ

堅牢なセキュリティ対策を導入する際には、常に **利便性** と **パフォーマンス** とのトレードオフを考慮する必要があります。

## 3.1 セキュリティ vs 利便性

たとえば、Cookieの SameSite 属性を `Strict` に設定すると、外部サイトからの一部のCookie送信を抑え、CSRFリスクを下げられます。ただし、同一サイト内の別オリジンなど、すべての脅威を防ぐものではありません。また、ユーザーがプロモーションメールのリンクをクリックして自社サイトにアクセスした際に、未ログイン状態として扱われ、UX（ユーザーエクスペリエンス）を損なう可能性があります。アプリケーションの特性に合わせて `Lax` を選択し、重要な操作にはワンタイムパスワードや再[認証](https://kenji.blog/p/oauth2-oidc-authentication-authorization-difference/)を要求するなどのバランスが求められます。

## 3.2 セキュリティ vs パフォーマンス

CSPは適切に設定すれば追加の防御層になりますが、効果はポリシーと適用範囲に依存し、厳密なポリシーを構築・維持するには運用コストがかかります。また、リクエストごとのNonceの生成やCORSのプリフライトリクエストは、サーバーの計算資源とネットワーク帯域を少量消費することがあります。

CORSでは、適切な `Access-Control-Max-Age` を指定すると、ブラウザーがプリフライト結果を再利用し、繰り返し発生する通信を減らせます。ただし、実際のキャッシュ期間にはブラウザーごとの上限があり、効果は通信環境などにも左右されます。

---

# 4. まとめと将来の展望

本記事では、Webアプリケーションを脅威から守るための基礎知識から最新技術までを解説しました。

*   **[XSS](https://kenji.blog/p/web-application-vulnerability-owasp-top-10/)とCSRF**: 古典的でありながら、現在も致命的な被害をもたらす[脆弱性](https://kenji.blog/p/web-application-vulnerability-owasp-top-10/)。適切なエスケープとトークンによる防御が基本。
*   **CORS**: ブラウザーがスクリプトに共有できるオリジン間レスポンスを制御する仕組み。認可機構ではなく、単純リクエストの送信自体を防ぐものでもありません。
*   **CSP**: XSSの影響を抑える多層防御。文脈に応じた出力エンコードや安全なDOM APIと併用する。
*   **SameSite Cookie**: クロスサイトでのCookie送信を制限する補助策。CSRFトークンやサーバー側検証の代わりにはならない。

Webセキュリティの世界は常にいたちごっこです。ブラウザベンダーが強力な防御機構（CSPやSameSite）を提供しても、攻撃者は新たなバイパス手法（DOM ClobberingやCSS Injectionなど）を編み出してきます。

開発者は「銀の弾丸」は存在しないことを認識し、入力値の検証（バリデーション）、出力時のエスケープ、適切なHTTPヘッダーの設定（CSP、CORS、HSTSなど）、そして継続的な脆弱性診断を組み合わせた **多層防御（Defense in Depth）** のアプローチを徹底する必要があります。

最新の仕様と実装状況を確認し、適切な出力処理、CSRF対策、CSP、アクセス制御を組み合わせてください。参照：[OWASP XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)、[OWASP CSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)、[WHATWG Fetch Standard](https://fetch.spec.whatwg.org/)、[W3C Content Security Policy Level 3](https://www.w3.org/TR/CSP3/)、[MDN CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)、[MDN Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies)。
