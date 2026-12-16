---








title: 'Optimización de la marca de campo obligatorio en formularios | Mejores prácticas basadas en pautas de UI internacionales'
slug: "Formulario de entradaの必須マークについて"
date: 2025-07-14T13:47:51+09:00
lastmod: "2026-12-15"
tags: ["Formularios", "Desarrollo Web", "UX"]
draft: false
image: "img.webp"
categories: ["blogging"]
description: 'Cómo indicar los campos obligatorios según W3C WAI, con etiquetas claras, el atributo nativo required de HTML y un ejemplo práctico.'
---









## 1. Cómo indicar los campos obligatorios

Antes del formulario, explica qué campos son obligatorios u opcionales e indica los formatos de entrada pertinentes. Si todos son obligatorios, dilo expresamente. Si se mezclan, distínguelos de forma coherente.

La palabra «obligatorio» en la etiqueta de cada campo requerido deja claro su estado. Si usas un asterisco (*), explica su significado antes del formulario. No dependas solo del color ni de un símbolo.

El indicador visible y el estado obligatorio programático cumplen funciones distintas. Añade el atributo nativo `required` a los controles HTML obligatorios y asocia cada control con su etiqueta. En un campo HTML nativo, normalmente no hace falta añadir `aria-required` además de `required`.

## 2. Ejemplo HTML

El ejemplo coloca las instrucciones antes del formulario, incluye la palabra «obligatorio» en la etiqueta y establece el atributo nativo `required` en el campo.

```html
<p>Fields marked “required” must be completed.</p>
<form>
  <label for="email">Email (required)</label>
  <input id="email" name="email" type="email" required>
</form>
```

Mantén una convención coherente e indica qué campos deben corregirse cuando haya errores. Valida los datos también en el servidor; la validación del navegador por sí sola no basta.

## 3. Referencias

- [W3C WAI: Form Instructions](https://www.w3.org/WAI/tutorials/forms/instructions/)
- [W3C WAI: Required Fields — Easy Checks](https://www.w3.org/WAI/test-evaluate/easy-checks/required-fields/)
- [W3C WAI: Understanding WCAG 2.2 Success Criterion 3.3.2, Labels or Instructions](https://www.w3.org/WAI/WCAG22/Understanding/labels-or-instructions)
