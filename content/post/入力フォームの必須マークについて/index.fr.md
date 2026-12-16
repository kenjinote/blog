---
title: 'Optimisation de la marque « obligatoire » des formulaires de saisie | Les meilleures pratiques des directives UI internationales'
slug: "Formulaire de saisieの必須マークについて"
date: 2025-07-14T13:47:51+09:00
lastmod: "2026-12-15"
tags: ["Formulaire", "Développement Web", "UX"]
draft: false
image: "img.webp"
categories: ["blogging"]
description: 'Indiquer les champs obligatoires selon les recommandations de W3C WAI, avec des libellés explicites et l’attribut HTML natif required.'
---

## 1. Comment indiquer les champs obligatoires

Avant le formulaire, précisez quels champs sont obligatoires ou facultatifs ainsi que les formats de saisie utiles. Si tous les champs sont obligatoires, indiquez-le. S’ils sont mélangés, distinguez-les de façon cohérente.

Le mot « obligatoire » dans le libellé de chaque champ requis rend son statut clair. Si vous utilisez un astérisque (*), expliquez sa signification avant le formulaire. Ne vous fiez pas uniquement à la couleur ou à un symbole.

L’indicateur visible et l’état obligatoire programmatique remplissent des rôles différents. Ajoutez l’attribut natif `required` aux contrôles HTML obligatoires et associez chaque contrôle à son libellé. Pour un champ HTML natif, ajouter `aria-required` à `required` est généralement inutile.

## 2. Exemple HTML

Cet exemple place les instructions avant le formulaire, indique « obligatoire » dans le libellé et utilise l’attribut natif `required` sur le champ.

```html
<p>Fields marked “required” must be completed.</p>
<form>
  <label for="email">Email (required)</label>
  <input id="email" name="email" type="email" required>
</form>
```

Gardez une convention cohérente et précisez les champs à corriger en cas d’erreur. Validez aussi les données côté serveur ; la validation du navigateur ne suffit pas à elle seule.

## 3. Références

- [W3C WAI: Form Instructions](https://www.w3.org/WAI/tutorials/forms/instructions/)
- [W3C WAI: Required Fields — Easy Checks](https://www.w3.org/WAI/test-evaluate/easy-checks/required-fields/)
- [W3C WAI: Understanding WCAG 2.2 Success Criterion 3.3.2, Labels or Instructions](https://www.w3.org/WAI/WCAG22/Understanding/labels-or-instructions)
