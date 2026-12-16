---
title: 'Optimierung der Pflichtfeld-Markierungen in Eingabeformularen | Best Practices aus internationalen UI-Richtlinien'
slug: "Eingabeformularの必須マークについて"
date: 2025-07-14T13:47:51+09:00
lastmod: "2026-12-15"
tags: ["Eingabeformular", "Webentwicklung", "UX"]
draft: false
image: "img.webp"
categories: ["blogging"]
description: 'So kennzeichnen Sie Pflichtfelder nach den Hinweisen der W3C WAI: mit verständlichen Labels und dem nativen HTML-Attribut required.'
---

## 1. Pflichtfelder kennzeichnen

Informieren Sie Nutzer vor dem Formular darüber, welche Felder Pflichtfelder oder freiwillig sind, und nennen Sie relevante Eingabeformate. Sind alle Felder Pflichtfelder, sagen Sie dies ausdrücklich. Bei einer Mischung kennzeichnen Sie die Felder einheitlich.

Der Text „Pflichtfeld“ im Label jedes erforderlichen Feldes macht den Status deutlich. Wenn Sie ein Sternchen (*) verwenden, erklären Sie seine Bedeutung vor dem Formular. Verlassen Sie sich nicht allein auf Farbe oder Symbol.

Eine sichtbare Kennzeichnung und der programmatische Pflichtstatus erfüllen unterschiedliche Aufgaben. Setzen Sie bei erforderlichen HTML-Steuerelementen das native Attribut `required` und verknüpfen Sie jedes Steuerelement korrekt mit seinem Label. Bei nativen HTML-Eingaben ist ein zusätzliches `aria-required` zu `required` normalerweise unnötig.

## 2. HTML-Beispiel

Das Beispiel platziert den Hinweis vor dem Formular, nennt „Pflichtfeld“ im Label und setzt das native Attribut `required` am Eingabefeld.

```html
<p>Fields marked “required” must be completed.</p>
<form>
  <label for="email">Email (required)</label>
  <input id="email" name="email" type="email" required>
</form>
```

Verwenden Sie eine einheitliche Kennzeichnung und weisen Sie bei Fehlern darauf hin, welche Felder korrigiert werden müssen. Prüfen Sie Eingaben auch auf dem Server; die Browserprüfung allein reicht nicht aus.

## 3. Quellen

- [W3C WAI: Form Instructions](https://www.w3.org/WAI/tutorials/forms/instructions/)
- [W3C WAI: Required Fields — Easy Checks](https://www.w3.org/WAI/test-evaluate/easy-checks/required-fields/)
- [W3C WAI: Understanding WCAG 2.2 Success Criterion 3.3.2, Labels or Instructions](https://www.w3.org/WAI/WCAG22/Understanding/labels-or-instructions)
