---
title: '入力フォームの必須マーク最適化｜海外UIガイドラインから学ぶベストプラクティス'
slug: "入力フォームの必須マークについて"
date: 2025-07-14T13:47:51+09:00
lastmod: "2026-12-15"
tags: ["入力フォーム", "Web開発", "UX"]
draft: false
image: "img.webp"
categories: ["blogging"]
description: '必須入力の示し方を、W3C WAIの指針に沿って整理します。記号の説明、ラベルへの明記、HTMLのrequired属性を使った実装例を紹介します。'
---

## 1. 必須項目をどう示すか

フォームの利用者が入力の要否を判断できるよう、必須と任意の項目、入力形式などの説明をフォームの前に示します。項目がすべて必須ならその旨を明記し、任意項目が混在する場合は一貫した方法で区別します。

必須項目ごとにラベルへ「必須」または「(required)」と文字で示す方法は、意味を読み取りやすくします。アスタリスク（*）を使う場合は、フォームの前にその意味を説明してください。色や記号だけに頼らないでください。

表示上の印とHTML上の必須状態は別の役割を持ちます。ネイティブの入力欄には`required`属性を設定し、ラベルと入力欄を正しく関連付けます。通常のHTML入力欄で`required`と`aria-required`を重ねて指定する必要はありません。

## 2. HTMLの例

次の例では、説明をフォームより前に置き、ラベルに必須であることを文字で示し、入力欄にネイティブの`required`属性を指定しています。

```html
<p>Fields marked “required” must be completed.</p>
<form>
  <label for="email">Email (required)</label>
  <input id="email" name="email" type="email" required>
</form>
```

必須項目の表示方法を一貫させ、エラー時にもどの項目が必要かを明確に伝えてください。ブラウザー側の検証だけに依存せず、サーバー側でも入力を検証します。

## 3. 参考資料

- [W3C WAI: Form Instructions](https://www.w3.org/WAI/tutorials/forms/instructions/)
- [W3C WAI: Required Fields — Easy Checks](https://www.w3.org/WAI/test-evaluate/easy-checks/required-fields/)
- [W3C WAI: Understanding WCAG 2.2 Success Criterion 3.3.2, Labels or Instructions](https://www.w3.org/WAI/WCAG22/Understanding/labels-or-instructions)
