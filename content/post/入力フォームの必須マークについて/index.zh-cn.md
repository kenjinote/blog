---
title: '输入表单必填标记的优化｜从海外UI指南中学习的最佳实践'
slug: "输入表单の必須マークについて"
date: 2025-07-14T13:47:51+09:00
lastmod: "2026-12-15"
tags: ["输入表单", "Web开发", "UX"]
draft: false
image: "img.webp"
categories: ["blogging"]
description: '依据W3C WAI指南说明如何标记必填表单项：使用清晰标签和HTML原生required属性。'
---

## 1. 如何标明必填项

在表单前说明哪些字段必填、哪些可选，并提供必要的输入格式。如果所有字段都必填，请明确说明；如果两类字段并存，请用一致的方法区分。

在每个必填字段的标签中写明“必填”，可以清楚传达状态。如果使用星号（*），应在表单前解释其含义。不要只依赖颜色或符号。

可见标记与程序可识别的必填状态承担不同作用。对必填的HTML控件设置原生`required`属性，并将每个控件与标签关联。对于原生HTML输入框，通常无需在`required`之外再添加`aria-required`。

## 2. HTML示例

示例将说明放在表单前，在标签中写明“必填”，并为输入框设置原生`required`属性。

```html
<p>Fields marked “required” must be completed.</p>
<form>
  <label for="email">Email (required)</label>
  <input id="email" name="email" type="email" required>
</form>
```

统一标记方式，并在出错时指出需要更正的字段。服务器端也应验证输入；仅依赖浏览器验证并不足够。

## 3. 参考资料

- [W3C WAI: Form Instructions](https://www.w3.org/WAI/tutorials/forms/instructions/)
- [W3C WAI: Required Fields — Easy Checks](https://www.w3.org/WAI/test-evaluate/easy-checks/required-fields/)
- [W3C WAI: Understanding WCAG 2.2 Success Criterion 3.3.2, Labels or Instructions](https://www.w3.org/WAI/WCAG22/Understanding/labels-or-instructions)
