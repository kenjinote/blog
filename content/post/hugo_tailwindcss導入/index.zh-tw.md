---
Hugo 是以 Go 為基礎的靜態網站產生器，Tailwind CSS 透過工具類別組合樣式。兩者可在建置時產生樣式；建置時間取決於頁面數量、範本、圖片處理、相依套件與環境。
slug: 'hugo-tailwind-css-customization-guide'
date: '2026-09-13T03:00:00+09:00'
image: 'img/eyecatch.jpg'
math: true
mermaid: true
categories: ["web", "design", "hugo"]
tags: ["Hugo", "Tailwind CSS", "CSS", "Frontend"]
---

# 前言：靜態網站生成器Hugo與Tailwind CSS的強大協同效應

Hugo 是以 Go 為基礎的靜態網站產生器，Tailwind CSS 透過工具類別組合樣式。兩者可在建置時產生樣式；建置時間取決於頁面數量、範本、圖片處理、相依套件與環境。

Hugo 使用 [Go](https://kenji.blog/zh-tw/p/programming-languages-history-paradigm-evolution/) 撰寫，可以快速建置大型網站。不過，實際建置時間會因網站結構與建置環境而異，不能只憑頁面數量就斷言能在幾秒或幾毫秒內完成。Tailwind CSS 可將 `flex`、`text-center` 和 `mt-4` 等工具類別直接寫在 HTML 中，減少 CSS 與 HTML 檔案之間的切換，讓設計迭代更容易。

本文將徹底且詳細地解說在Hugo主題中導入Tailwind CSS，並進一步使用PostCSS建立進階資源管道（Hugo Pipes）的步驟，內容涵蓋從架構的基礎到數學的效能最佳化觀點。

---
## 1. 實用優先CSS與元件導向的演變

在進入Tailwind CSS的導入步驟之前，深入理解為什麼我們應該使用Tailwind CSS，以及其背景中的CSS設計思想歷史與演變，是非常有幫助的。

### 傳統CSS設計（BEM與OOCSS）的極限
在過去的Web開發中，賦予語意化的類別名稱被認為是最佳實踐。例如，當建立卡片元件時，會像以下這樣將HTML與CSS分離。

```html
<div class="card">
  <img class="card__image" src="image.jpg" alt="thumbnail">
  <div class="card__content">
    <h2 class="card__title">標題</h2>
    <p class="card__description">說明文字會放在這裡。</p>
  </div>
</div>
```

```css
.card {
  border-radius: 8px;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1);
  background-color: #ffffff;
  overflow: hidden;
}
.card__title {
  font-size: 1.5rem;
  font-weight: bold;
  color: #333333;
}
/* 之後會接著詳細的樣式 */
```

像這樣基於BEM（Block Element Modifier）的設計，在專案規模較小時還能運作良好，但往往會引發以下問題：

1. **命名枯竭與疲勞** ：每當製作類似的元件時，就必須思考新的類別名稱（例：`card-news`、`card-featured`等）。
2. **CSS的肥大化** ：每當新增新功能時，CSS的行數就會持續增加，而一旦寫好的CSS因為害怕「不知道在哪裡被使用」，所以很少會被刪除，導致無效程式碼（Dead Code）不斷累積。
3. **切換檔案**：HTML 和 CSS 分開管理時，編輯過程可能需要在檔案間切換。影響取決於專案規模和工作流程。
### Tailwind CSS帶來的典範轉移
Tailwind CSS透過「實用類別的組合」這種方法來解決這些問題。如果使用Tailwind CSS，上述的卡片元件將會變成如下所示：

```html
<div class="rounded-lg shadow-md bg-white overflow-hidden">
  <img class="w-full h-48 object-cover" src="image.jpg" alt="thumbnail">
  <div class="p-6">
    <h2 class="text-2xl font-bold text-gray-800">標題</h2>
    <p class="mt-2 text-gray-600">說明文字會放在這裡。</p>
  </div>
</div>
```

Tailwind v4 會掃描已註冊的來源檔案，並為偵測到的類別候選產生 CSS。由字串片段動態組合的類別名稱可能無法偵測。

---

## 2. Hugo Pipes與PostCSS的架構

Hugo Pipes 可透過 `resources.PostCSS` 執行 PostCSS 外掛，並將結果納入 Hugo 資源處理流程。Tailwind CSS v4 的 PostCSS 外掛位於獨立的 `@tailwindcss/postcss` 套件中。Tailwind 會從已註冊的來源檔案偵測類別名稱候選並產生對應的工具類 CSS。v4 也會處理匯入與瀏覽器前綴。

```mermaid
flowchart TD
    A["CSS source"] --> B["PostCSS parser"]
    B --> C["@tailwindcss/postcss v4"]
    C --> D["Scan registered sources"]
    D --> E["Generate utility CSS"]
    E --> F["Import handling and vendor prefixes"]
    F --> G["Compiled CSS"]
```

## 3. 環境建置與先決條件

### 先決條件

此 PostCSS 流程使用目前的 Hugo standard 版本、Node.js（建議 LTS）和 npm 即可。PostCSS 不要求 Hugo Extended。若使用 Sass/SCSS，請查看所用 Hugo 版本的要求。

### npm 套件

在專案根目錄（與 `hugo.toml` 同層）初始化 npm，並將 Tailwind v4 的 PostCSS 外掛及 Hugo 呼叫的 CLI 安裝為開發依賴套件。

Tailwind CSS v4 使用較新的 CSS 功能。採用前請確認其支援的瀏覽器範圍。

```bash
hugo version
node -v
npm -v
npm init -y
npm install -D tailwindcss @tailwindcss/postcss postcss postcss-cli
```

## 4. 建立設定檔（PostCSS & Tailwind CSS）

### PostCSS 與 CSS 設定

Tailwind v4 不會自動載入 `tailwind.config.js`。此範例使用 CSS `@source` 指示詞註冊 Hugo 的 Markdown、layouts 和主題範本。路徑相對於 CSS 檔案。由字串片段動態組合的類別名稱可能無法偵測；請使用完整類別名稱，或明確註冊其來源。

**File: `assets/css/main.css`**

```css
@import "tailwindcss" source(none);

/* Paths are relative to assets/css/main.css. */
@source "../../content";
@source "../../layouts";
@source "../../themes";
@source "../../assets";

@layer components {
  .btn-primary {
    @apply rounded bg-blue-600 px-4 py-2 font-bold text-white transition-colors hover:bg-blue-700;
  }
}
```

**File: `postcss.config.js`**

```javascript
module.exports = {
  plugins: {
    "@tailwindcss/postcss": {},
  },
};
```

## 5. 在Hugo中建立CSS資源管道

設定完成後，終於要在Hugo的主題端整合Tailwind CSS了。

### 5-1. 建立作為進入點的CSS檔案

在 `assets/css/` 目錄（如果不存在請建立它）中，建立作為進入點的CSS檔案。這裡我們將其命名為 `main.css`。

**檔案路徑：`assets/css/main.css`**

```css
@import "tailwindcss" source(none);

/* Paths are relative to assets/css/main.css. */
@source "../../content";
@source "../../layouts";
@source "../../themes";
@source "../../assets";

@layer components {
  .btn-primary {
    @apply rounded bg-blue-600 px-4 py-2 font-bold text-white transition-colors hover:bg-blue-700;
  }
}
```

### 5-2. 編輯版面配置檔（head.html）

接著，要撰寫從Hugo的樣板載入上述CSS檔案，並透過PostCSS處理的管道。一般來說，會編輯定義 `<head>` 標籤內的局部樣板（Partial Template）（例如：`layouts/partials/head.html`）。

**檔案路徑：`layouts/partials/head.html`**

```go-html-template
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>{{ .Title }} | {{ .Site.Title }}</title>

  <!-- 取得 assets/css/main.css -->
  {{ $css := resources.Get "css/main.css" }}

  <!-- Process CSS with PostCSS -->
  {{ $css = $css | resources.PostCSS }}

  <!-- 針對正式環境（Production）的資源最佳化管道 -->
  {{ if hugo.IsProduction }}
    <!-- 1. 壓縮（Minify） -->
    {{ $css = $css | minify }}
    <!-- 2. Fingerprint（為了快取破壞（Cache Busting）的雜湊賦予） -->
    {{ $css = $css | fingerprint "sha512" }}
    <!-- 3. 輸出包含SRI（Subresource Integrity）的標籤 -->
    <link rel="stylesheet" href="{{ $css.RelPermalink }}" integrity="{{ $css.Data.Integrity }}" crossorigin="anonymous">
  {{ else }}
    <!-- 在開發環境（Development）不進行壓縮，直接輸出（優先考量建置速度） -->
    <link rel="stylesheet" href="{{ $css.RelPermalink }}">
  {{ end }}
</head>
```

#### 管道解說與Mermaid圖解

上述的[Go](https://kenji.blog/zh-tw/p/programming-languages-history-paradigm-evolution/)樣板程式碼是如何處理CSS檔案的，這裡將一連串的管道處理進行圖解。

```mermaid
flowchart TD
    A["assets/css/main.css"] --> B["Hugo resources.PostCSS"]
    B --> C["Tailwind CSS v4 plugin"]
    C --> D["Scan registered sources"]
    D --> E["Generate utility CSS"]
    E --> F["Minify and fingerprint in production"]
```

1. **`resources.Get`**：尋找 `assets` 目錄內指定的檔案，並將其作為資源物件載入到記憶體中。
2. **`resources.PostCSS`**：Hugo 讀取專案的 PostCSS 設定，並使用 `@tailwindcss/postcss` 掃描來源、產生 CSS。Tailwind v4 已包含匯入處理和瀏覽器前綴，不必另外加入 Autoprefixer。
3. **`minify`**：在正式環境建置時（如 `hugo --environment production`），刪除不需要的空白與註解，將檔案大小最小化。
4. **`fingerprint`**：根據檔案的內容計算SHA雜湊值，並附加到檔案名稱上（例：`main.ab12cd...css`）。藉此，在利用瀏覽器強大快取的同時，也能實現在CSS更新時確保讀取新檔案的「快取破壞（Cache Busting）」。
5. **`integrity`**：使用Fingerprint計算出的雜湊值，輸出SRI屬性，以防止來自CDN等的竄改。

---
## 6. CSS最佳化中的數學效能分析

Tailwind 會根據偵測到的類別候選產生 CSS，但沒有普遍適用的縮減比例或輸出大小。結果取決於主題、自訂 CSS、外掛、掃描的來源檔案和使用的類別。

作為簡化模型，壓縮後的傳輸大小可表示如下。請根據實際 CSS 和伺服器設定測量壓縮率。

$$ S_{wire} \approx S_{css} \times (1 - R_{compress}) $$

First Contentful Paint（FCP）取決於關鍵路徑：HTML 和阻擋繪製的 CSS 交付、CSS 解析與繪製。HTTP/2 或 HTTP/3、連線重用、快取、樣式表載入和裝置也會影響，因此單純相加 RTT 並非準確的通用模型。只有在 CSS 傳輸確實是瓶頸時，減少 CSS 才可能幫助 FCP。請在已發布的網站測量 CSS 大小和 Core Web Vitals。

## 7. 啟動開發伺服器與確認熱重載（Hot Reload）

當所有設定都完成後，啟動Hugo的開發伺服器，並確認Tailwind CSS是否能正常運作。

```bash
hugo server -D
```

使用瀏覽器造訪 `http://localhost:1313/`，並確認網站是否正常顯示。
請打開Markdown的內容檔或是Hugo的樣板（`layouts/` 以下的檔案），試著加入類別看看。

```html
<!-- 測試用的Tailwind類別套用範例 -->
<div class="bg-gradient-to-r from-blue-500 to-purple-600 text-white p-8 rounded-xl shadow-2xl text-center transform transition duration-500 hover:scale-105">
  <h1 class="text-4xl font-extrabold tracking-tight">Tailwind CSS + Hugo is Awesome!</h1>
  <p class="mt-4 text-lg font-medium">請確認熱重載（Hot Reload）是否瞬間反映。</p>
</div>
```

儲存後，Hugo 和 PostCSS 可以偵測變更、重新產生 CSS，並由開發伺服器通知瀏覽器更新。重建時間取決於監控的檔案、外掛和環境，不保證毫秒級或即時更新。

### 疑難排解：如果樣式沒有反映的情況

如果變更沒有反映，請檢查以下幾點：

1. **Tailwind v4 來源偵測**：檢查相對於 `assets/css/main.css` 的 `@source` 路徑、主題路徑，以及掃描檔案中是否有完整類別名稱。
2. **PostCSS 錯誤**：確認已安裝 `postcss-cli` 和 `@tailwindcss/postcss`，並檢查根目錄的 `postcss.config.js` 是否有效。
3. **清除Hugo的快取**
   有時候會因為Hugo快取的原因而殘留舊的CSS。請停止伺服器，然後使用 `hugo server --ignoreCache` 來啟動，或是試著刪除OS的暫存目錄（例如 `/tmp/hugo_cache/`）。

---

## 8. 針對正式環境的建置與進一步的進階設定

產生正式環境 CSS 時執行 `hugo --minify --environment production`。Hugo 不需要透過 `NODE_ENV` 選擇正式環境。

### 使用 Typography 外掛設定 Markdown 樣式

Typography 外掛可以為 Markdown 產生的標題、段落和其他 HTML 元素套用預設樣式。Tailwind v4 透過 CSS `@plugin` 指示詞載入外掛。

1. 安裝
   ```bash
   npm install -D @tailwindcss/typography
   ```
2. 加入 `assets/css/main.css`
   ```css
   @plugin "@tailwindcss/typography";
   ```
3. 在範本中套用
   ```go-html-template
   <article class="prose prose-lg prose-blue mx-auto mt-10">
     {{ .Content }}
   </article>
   ```

`prose` 類別會為 Markdown 產生的 HTML 元素設定樣式。請依使用的外掛和主題調整結果。

## 9. 總結：完成具高維護性的前端生態系統

Tailwind CSS v4 可透過 Hugo Pipes 和 PostCSS 為靜態網站產生 CSS。請協調設定 PostCSS 外掛、來源偵測和 Hugo 資源流程。CSS 大小、Core Web Vitals 與開發時重建耗時會因專案和環境而異。請檢查類別偵測和頁面呈現，並測量已發布的網站。
