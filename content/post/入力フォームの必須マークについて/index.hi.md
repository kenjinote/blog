---
title: 'इनपुट फॉर्म पर आवश्यक चिह्नों का अनुकूलन | विदेशी यूआई दिशानिर्देशों से सीखने के लिए सर्वोत्तम अभ्यास'
slug: "इनपुट फॉर्मの必須マークについて"
date: 2025-07-14T13:47:51+09:00
lastmod: "2026-12-15"
tags: ["इनपुट फॉर्म", "वेब विकास", "UX"]
draft: false
image: "img.webp"
categories: ["blogging"]
description: 'W3C WAI के मार्गदर्शन के अनुसार आवश्यक फ़ॉर्म फ़ील्ड दिखाने का तरीका: स्पष्ट लेबल और HTML का मूल required एट्रिब्यूट।'
---

## 1. आवश्यक फ़ील्ड कैसे दिखाएँ

फ़ॉर्म से पहले बताएँ कि कौन-से फ़ील्ड आवश्यक या वैकल्पिक हैं और जहाँ ज़रूरी हो वहाँ इनपुट का प्रारूप भी दें। यदि सभी फ़ील्ड आवश्यक हैं, तो यह स्पष्ट कहें। दोनों प्रकार हों तो उन्हें एक समान तरीके से अलग दिखाएँ।

हर आवश्यक फ़ील्ड के लेबल में “आवश्यक” शब्द लिखने से उसका दर्जा स्पष्ट होता है। तारांकन (*) का उपयोग करें तो फ़ॉर्म से पहले उसका अर्थ बताएँ। केवल रंग या चिह्न पर निर्भर न रहें।

दिखाई देने वाला संकेत और प्रोग्राम द्वारा पढ़ा जाने वाला आवश्यक दर्जा अलग काम करते हैं। आवश्यक HTML नियंत्रणों पर मूल `required` एट्रिब्यूट लगाएँ और हर नियंत्रण को उसके लेबल से जोड़ें। मूल HTML इनपुट में `required` के साथ `aria-required` जोड़ना सामान्यतः आवश्यक नहीं है।

## 2. HTML उदाहरण

इस उदाहरण में निर्देश फ़ॉर्म से पहले हैं, लेबल में “आवश्यक” लिखा है और इनपुट पर मूल `required` एट्रिब्यूट लगा है।

```html
<p>Fields marked “required” must be completed.</p>
<form>
  <label for="email">Email (required)</label>
  <input id="email" name="email" type="email" required>
</form>
```

एक ही संकेत पद्धति अपनाएँ और त्रुटि होने पर बताएँ कि किन फ़ील्ड को सुधारना है। सर्वर पर भी इनपुट की जाँच करें; केवल ब्राउज़र सत्यापन पर्याप्त नहीं है।

## 3. संदर्भ

- [W3C WAI: Form Instructions](https://www.w3.org/WAI/tutorials/forms/instructions/)
- [W3C WAI: Required Fields — Easy Checks](https://www.w3.org/WAI/test-evaluate/easy-checks/required-fields/)
- [W3C WAI: Understanding WCAG 2.2 Success Criterion 3.3.2, Labels or Instructions](https://www.w3.org/WAI/WCAG22/Understanding/labels-or-instructions)
