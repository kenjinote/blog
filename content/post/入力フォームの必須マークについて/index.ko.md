---








title: '입력 폼의 필수 마크 최적화｜해외 UI 가이드라인에서 배우는 모범 사례'
slug: "입력 폼の必須マークについて"
date: 2025-07-14T13:47:51+09:00
lastmod: "2026-12-15"
tags: ["입력 폼", "Web 개발", "UX"]
draft: false
image: "img.webp"
categories: ["blogging"]
description: 'W3C WAI 지침을 바탕으로 명확한 레이블과 HTML 기본 required 속성을 사용해 필수 입력란을 표시하는 방법을 설명합니다.'
---









## 1. 필수 입력란 표시 방법

폼 앞에서 어떤 항목이 필수 또는 선택인지, 필요한 입력 형식은 무엇인지 안내합니다. 모든 항목이 필수라면 그 사실을 명시하고, 두 종류가 섞여 있다면 일관된 방식으로 구분합니다.

필수 항목의 레이블에 “필수”라는 단어를 넣으면 상태가 명확합니다. 별표(*)를 사용한다면 폼 앞에서 그 의미를 설명하세요. 색상이나 기호에만 의존하지 마세요.

화면에 보이는 표시와 프로그램이 인식하는 필수 상태는 서로 다른 역할을 합니다. 필수 HTML 컨트롤에는 기본 `required` 속성을 설정하고 각 컨트롤을 레이블과 연결하세요. 기본 HTML 입력 요소에서는 `required`에 `aria-required`를 더하는 것이 보통 불필요합니다.

## 2. HTML 예제

이 예제는 폼 앞에 안내를 두고 레이블에 “필수”를 표시하며 입력란에 기본 `required` 속성을 지정합니다.

```html
<p>Fields marked “required” must be completed.</p>
<form>
  <label for="email">Email (required)</label>
  <input id="email" name="email" type="email" required>
</form>
```

표시 방식을 일관되게 유지하고 오류가 있으면 수정할 항목을 알려 주세요. 브라우저 검증만으로 충분하지 않으므로 서버에서도 입력을 검증해야 합니다.

## 3. 참고 자료

- [W3C WAI: Form Instructions](https://www.w3.org/WAI/tutorials/forms/instructions/)
- [W3C WAI: Required Fields — Easy Checks](https://www.w3.org/WAI/test-evaluate/easy-checks/required-fields/)
- [W3C WAI: Understanding WCAG 2.2 Success Criterion 3.3.2, Labels or Instructions](https://www.w3.org/WAI/WCAG22/Understanding/labels-or-instructions)
