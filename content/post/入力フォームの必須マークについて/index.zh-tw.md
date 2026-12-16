---
title: '輸入表單的必填標記最佳化｜從海外UI指南學習最佳實踐'
slug: "輸入表單の必須マークについて"
date: 2025-07-14T13:47:51+09:00
lastmod: "2026-12-15"
tags: ["輸入表單", "網頁開發", "UX"]
draft: false
image: "img.webp"
categories: ["blogging"]
description: '依據W3C WAI指引說明如何標示必填表單欄位：使用清楚的標籤與HTML原生required屬性。'
---

## 1. 如何標示必填欄位

在表單前說明哪些欄位必填、哪些選填，並提供必要的輸入格式。若所有欄位皆必填，請明確說明；若兩種類型並存，請以一致方式區分。

在每個必填欄位的標籤中寫明「必填」，可清楚傳達狀態。若使用星號（*），請在表單前解釋其意義。不要只依賴顏色或符號。

可見標示與程式可辨識的必填狀態各有不同作用。對必填的HTML控制項設定原生`required`屬性，並將每個控制項與標籤關聯。對原生HTML輸入欄位，通常不必在`required`之外再加上`aria-required`。

## 2. HTML範例

範例將說明放在表單前，在標籤中寫明「必填」，並為輸入欄位設定原生`required`屬性。

```html
<p>Fields marked “required” must be completed.</p>
<form>
  <label for="email">Email (required)</label>
  <input id="email" name="email" type="email" required>
</form>
```

採用一致的標示方式，並在發生錯誤時指出需要修正的欄位。伺服器端也應驗證輸入；只依賴瀏覽器驗證並不足夠。

## 3. 參考資料

- [W3C WAI: Form Instructions](https://www.w3.org/WAI/tutorials/forms/instructions/)
- [W3C WAI: Required Fields — Easy Checks](https://www.w3.org/WAI/test-evaluate/easy-checks/required-fields/)
- [W3C WAI: Understanding WCAG 2.2 Success Criterion 3.3.2, Labels or Instructions](https://www.w3.org/WAI/WCAG22/Understanding/labels-or-instructions)
