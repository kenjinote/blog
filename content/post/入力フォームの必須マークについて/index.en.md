---
title: 'Optimizing Required Marks in Input Forms | Best Practices from Global UI Guidelines'
slug: "Input Formの必須マークについて"
date: 2025-07-14T13:47:51+09:00
lastmod: "2026-12-15"
tags: ["Input Form", "Web Development", "UX"]
draft: false
image: "img.webp"
categories: ["blogging"]
description: 'Learn how to indicate required form fields using W3C WAI guidance, clear labels and the native HTML required attribute, with an implementation example.'
---

## 1. How to indicate required fields

Tell users which fields are required or optional and provide any relevant input-format instructions before the form. If every field is required, say so. If required and optional fields are mixed, distinguish them consistently.

Text such as “required” in each required field’s label makes the status clear. If you use an asterisk (*), explain its meaning before the form. Do not rely on color or a symbol alone.

A visible indicator and the programmatic required state serve different purposes. Set the native `required` attribute on required HTML controls and associate each control with its label. For a native HTML input, adding `aria-required` on top of `required` is generally unnecessary.

## 2. HTML example

This example places instructions before the form, includes the word “required” in the label, and sets the native `required` attribute on the input.

```html
<p>Fields marked “required” must be completed.</p>
<form>
  <label for="email">Email (required)</label>
  <input id="email" name="email" type="email" required>
</form>
```

Use one consistent convention and make errors identify which fields need attention. Validate input on the server as well; browser validation alone is not sufficient.

## 3. References

- [W3C WAI: Form Instructions](https://www.w3.org/WAI/tutorials/forms/instructions/)
- [W3C WAI: Required Fields — Easy Checks](https://www.w3.org/WAI/test-evaluate/easy-checks/required-fields/)
- [W3C WAI: Understanding WCAG 2.2 Success Criterion 3.3.2, Labels or Instructions](https://www.w3.org/WAI/WCAG22/Understanding/labels-or-instructions)
