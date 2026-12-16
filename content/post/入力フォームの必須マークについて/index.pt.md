---
title: 'Otimização das marcas obrigatórias em formulários de entrada | As melhores práticas aprendidas nos guias de UI internacionais'
slug: "Formulário de Entradaの必須マークについて"
date: 2025-07-14T13:47:51+09:00
lastmod: "2026-12-15"
tags: ["Formulário", "Desenvolvimento Web", "UX"]
draft: false
image: "img.webp"
categories: ["blogging"]
description: 'Como indicar campos obrigatórios segundo a W3C WAI, com rótulos claros e o atributo nativo required do HTML.'
---

## 1. Como indicar campos obrigatórios

Antes do formulário, informe quais campos são obrigatórios ou opcionais e indique os formatos de entrada relevantes. Se todos forem obrigatórios, diga isso claramente. Se houver os dois tipos, diferencie-os de forma consistente.

A palavra “obrigatório” no rótulo de cada campo necessário deixa o estado claro. Se usar um asterisco (*), explique o significado antes do formulário. Não dependa apenas da cor ou de um símbolo.

O indicador visível e o estado obrigatório programático têm funções diferentes. Use o atributo nativo `required` nos controles HTML obrigatórios e associe cada controle ao seu rótulo. Em um campo HTML nativo, geralmente não é necessário acrescentar `aria-required` a `required`.

## 2. Exemplo HTML

O exemplo coloca as instruções antes do formulário, inclui a palavra “obrigatório” no rótulo e usa o atributo nativo `required` no campo.

```html
<p>Fields marked “required” must be completed.</p>
<form>
  <label for="email">Email (required)</label>
  <input id="email" name="email" type="email" required>
</form>
```

Mantenha um padrão consistente e indique quais campos precisam de correção quando houver erros. Valide os dados também no servidor; a validação do navegador, sozinha, não basta.

## 3. Referências

- [W3C WAI: Form Instructions](https://www.w3.org/WAI/tutorials/forms/instructions/)
- [W3C WAI: Required Fields — Easy Checks](https://www.w3.org/WAI/test-evaluate/easy-checks/required-fields/)
- [W3C WAI: Understanding WCAG 2.2 Success Criterion 3.3.2, Labels or Instructions](https://www.w3.org/WAI/WCAG22/Understanding/labels-or-instructions)
