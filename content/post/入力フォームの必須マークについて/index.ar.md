---
title: 'تحسين علامات "الخانة الإلزامية" في نماذج الإدخال | أفضل الممارسات من إرشادات واجهة المستخدم العالمية'
slug: "نموذج إدخالの必須マークについて"
date: 2025-07-14T13:47:51+09:00
lastmod: "2026-12-15"
tags: ["نماذج الإدخال", "تطوير الويب", "تجربة المستخدم"]
draft: false
image: "img.webp"
categories: ["blogging"]
description: 'طريقة توضيح الحقول المطلوبة وفق إرشادات W3C WAI، باستخدام تسميات واضحة وسمة HTML الأصلية required.'
---

## 1. كيفية توضيح الحقول المطلوبة

وضّح قبل النموذج الحقول المطلوبة والاختيارية، واذكر تنسيقات الإدخال اللازمة. إذا كانت كل الحقول مطلوبة فصرّح بذلك. وإذا اجتمع النوعان فميّز بينهما بطريقة متسقة.

توضح كلمة «مطلوب» في تسمية كل حقل إلزامي حالته. وإذا استخدمت النجمة (*) فاشرح معناها قبل النموذج. لا تعتمد على اللون أو الرمز وحده.

للعلامة المرئية وحالة الإلزام التي تدركها البرامج وظيفتان مختلفتان. أضف سمة `required` الأصلية إلى عناصر HTML المطلوبة واربط كل عنصر بتسميته. لا حاجة عادة إلى تكرار `aria-required` في حقل HTML أصلي لديه `required`.

## 2. مثال HTML

يضع المثال التعليمات قبل النموذج، ويذكر كلمة «مطلوب» في التسمية، ويستخدم سمة `required` الأصلية في حقل الإدخال.

```html
<p>Fields marked “required” must be completed.</p>
<form>
  <label for="email">Email (required)</label>
  <input id="email" name="email" type="email" required>
</form>
```

استخدم أسلوبًا موحدًا للتوضيح، وبيّن الحقول التي يجب تصحيحها عند ظهور خطأ. تحقّق من المدخلات على الخادم أيضًا؛ فتحقق المتصفح وحده لا يكفي.

## 3. المراجع

- [W3C WAI: Form Instructions](https://www.w3.org/WAI/tutorials/forms/instructions/)
- [W3C WAI: Required Fields — Easy Checks](https://www.w3.org/WAI/test-evaluate/easy-checks/required-fields/)
- [W3C WAI: Understanding WCAG 2.2 Success Criterion 3.3.2, Labels or Instructions](https://www.w3.org/WAI/WCAG22/Understanding/labels-or-instructions)
