---
title: "प्रोग्राम चलाए बिना उसके निर्दिष्ट गुणों का सत्यापन कैसे किया जा सकता है? औपचारिक सत्यापन और मॉडल चेकिंग"
description: "डाइक्स्ट्रा के सूत्र और राइस के अनिर्णेयता प्रमेय से लेकर फ्लॉयड-होर तर्क, Z3 SMT सॉल्वर, टेम्पोरल लॉजिक और मॉडल चेकिंग (TLA+), एरियन 5 दुर्घटना, अमूर्त व्याख्या तथा इंटरएक्टिव थ्योरम प्रूविंग तक—औपचारिक सत्यापन के उपयोग और सीमाओं का परिचय।"
slug: "formal-verification-hoare-logic-model-checking-abstract-interpretation-smt-solvers"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "कंप्यूटर विज्ञान"
tags:
  - "Formal Verification"
  - "Software Engineering"
  - "Programming Languages"
  - "Logic"
  - "Computer Science"
math: true
draft: false
---

## 1. परीक्षण की सीमाएँ और अनिर्णयता: दस लाख सफल परीक्षण अकेले प्रोग्राम की शुद्धता सिद्ध क्यों नहीं करते?

### 1.1 डाइक्स्ट्रा का अमर सूत्र और इनपुट स्पेस का विस्फोट

1970 में प्रकाशित अपने *Notes on Structured Programming* में ट्यूरिंग पुरस्कार विजेता <strong>एड्सगर डाइक्स्ट्रा (Edsger W. Dijkstra)</strong> ने परीक्षण के बारे में यह प्रसिद्ध कथन लिखा। [मूल स्रोत (EWD 268)](https://www.cs.utexas.edu/~EWD/transcriptions/EWD02xx/EWD268.html)

> <strong>"Program testing can be used to show the presence of bugs, but never to show their absence!"</strong>
> (प्रोग्राम टेस्टिंग का उपयोग बग्स की <strong>उपस्थिति</strong> दिखाने के लिए तो किया जा सकता है, लेकिन उनकी <strong>अनुपस्थिति</strong> साबित करने के लिए कभी नहीं!)

एक अत्यंत सरल फ़ंक्शन `f(x, y)` की कल्पना करें जो दो 64-बिट पूर्णांक (`int64_t`) लेता है। इसके कुल संभावित इनपुट जोड़ों की संख्या है:

यदि किसी सीमित इनपुट डोमेन के सभी मामलों की जाँच हो, तो सीमित परीक्षण उस डोमेन के लिए किसी गुण को सिद्ध कर सकते हैं। लेकिन कुछ चुने हुए परीक्षण पास होना सामान्यतः सभी इनपुट के लिए प्रोग्राम की शुद्धता सिद्ध नहीं करता।
$$N_{\text{inputs}} = 2^{64} \times 2^{64} = 2^{128} \approx 3.4028 \times 10^{38}$$

यदि कोई सुपरकंप्यूटर <strong>प्रति सेकंड एक अरब ($10^9$) टेस्ट</strong> चलाए, तो सभी इनपुट जांचने में लगभग <strong>$1.08 \times 10^{22}$ वर्ष</strong> लगेंगे — जो ब्रह्मांड की आयु का लगभग 780 अरब गुना है! डायनेमिक मेमोरी, नेटवर्क पैकेट और मल्टीथ्रेडिंग जोड़ने पर, मॉडल और मान्यताओं के अनुसार निष्पादन-अंतरिक्ष असीमित या अनंत हो सकता है।

2006 में Google के <strong>जोशुआ ब्लॉख (Joshua Bloch)</strong> ने जावा की मानक लाइब्रेरी (`java.util.Arrays.binarySearch`) में <strong>9 वर्षों</strong> से छिपे <strong>बाइनरी सर्च इंटीजर ओवरफ्लो बग</strong> को उजागर किया:

```java
public static int binarySearch(int[] a, int key) {
    int low = 0;
    int high = a.length - 1;
    while (low <= high) {
        int mid = (low + high) / 2; // ★ घातक बग: जब low + high >= 2^31 होता है, तो यह ऋणात्मक हो जाता है!
        int midVal = a[mid];
        if (midVal < key) low = mid + 1;
        else if (midVal > key) high = mid - 1;
        else return mid;
    }
    return -(low + 1);
}
```

जब बड़े ऐरे में `low + high` का योग 32-बिट पूर्णांक की अधिकतम सीमा ($2^{31} - 1 = 2,147,483,647$) को पार करता है, तो वह ओवरफ्लो होकर ऋणात्मक हो जाता है और तुरंत `ArrayIndexOutOfBoundsException` से क्रैश हो जाता है। [[Bloch की मूल 2006 रिपोर्ट]](https://research.google/blog/extra-extra-read-all-about-it-nearly-all-binary-searches-and-mergesorts-are-broken/)

### 1.2 ट्यूरिंग की हॉल्टिंग समस्या (1936) और राइस का प्रमेय (1953)

कोई सामान्य विश्लेषक हर प्रोग्राम $P$ और इनपुट के लिए यह निर्णय क्यों नहीं कर सकता कि प्रोग्राम रुकेगा या नहीं? हॉल्टिंग समस्या ऐसी सटीक विधि को असंभव ठहराती है जो सभी प्रोग्रामों और इनपुट के लिए हमेशा समाप्त हो। राइस का प्रमेय इस सीमा को प्रोग्रामों द्वारा गणना किए गए आंशिक फलनों के गैर-तुच्छ बाह्य गुणों तक बढ़ाता है:

$$\text{प्रमेय (Rice, 1953): आंशिक रूप से गणनीय फलनों का प्रत्येक गैर-तुच्छ बाह्य गुण } \mathcal{S} \text{ अनिर्णयनीय होता है।}$$

([Stanford Encyclopedia of Philosophy: Recursive Functions, §3.2](https://plato.stanford.edu/archives/sum2025/entries/recursive-functions/index.html#Undecidability))

राइस का प्रमेय प्रोग्राम द्वारा गणना किए गए आंशिक फलन के गैर-तुच्छ बाह्य गुणों पर लागू होता है; यह शून्य से भाग जैसी रनटाइम घटनाओं का सीधे निर्णय नहीं करता। किसी खास घटना की अनिर्णयता सिद्ध करने के लिए अलग औपचारिक निरूपण और reduction चाहिए। सामान्य विश्लेषक सभी Turing-complete प्रोग्रामों के लिए सभी हॉल्टिंग प्रश्नों और ऐसे गुणों का निर्णय नहीं कर सकता। व्यावहारिक उपकरण दायरा सीमित करते हैं या कुछ मामलों को अनिर्णीत छोड़ते हैं.

### 1.3 अनिर्णयता के बावजूद औपचारिक सत्यापन क्या सिद्ध कर सकता है

औपचारिक सत्यापन अनिर्णयता की सीमा को समाप्त नहीं करता; यह घोषित मॉडल और मान्यताओं के भीतर किसी निर्दिष्ट गुण का प्रमाण देता है। यदि साउंड विश्लेषण का over-approximation मॉडल की गई खतरनाक अवस्थाओं से नहीं मिलता, तो निष्कर्ष केवल उसी मॉडल के उस गुण के बारे में है—यह प्रोग्राम को हर तरह के बग से मुक्त सिद्ध नहीं करता। कुछ तरीकों में मनुष्य को invariants देने पड़ते हैं, और विश्लेषक प्रमाण के बजाय चेतावनी, `unknown` या timeout दे सकते हैं:

$$\mathcal{R}_{\text{approx}} \cap \mathcal{B} = \emptyset \implies \mathcal{R}_{\text{exact}} \cap \mathcal{B} = \emptyset$$

```mermaid
flowchart TD
    A["मनमाने प्रोग्रामों के सामान्य पहुँच और सुरक्षा प्रश्न (कुछ हॉल्टिंग समस्या से कमी द्वारा अनिर्णयनीय)"] --> B["औपचारिक सत्यापन के 4 मुख्य स्तंभ"]
    B --> C["स्तंभ 1: निगमनात्मक सत्यापन (फ्लॉयड-होर तर्क और SMT)"]
    B --> D["स्तंभ 2: मॉडल चेकिंग (टेम्पोरल लॉजिक और TLA+)"]
    B --> E["स्तंभ 3: अमूर्त व्याख्या (गैल्वा कनेक्शन और Astrée)"]
    B --> F["स्तंभ 4: इंटरएक्टिव थ्योरम प्रूविंग (Coq / Lean 4 / Isabelle)"]
    C --> C1["लूप इनवेरिएंट I दें; Z3 समर्थित सिद्धांतों में VC को स्वचालित रूप से सिद्ध करने का प्रयास करता है"]
    D --> D1["सीमित Kripke संरचना M में मॉडल करके BDD/SAT से अवस्था-स्थान का अन्वेषण"]
    E --> E1["स्वचालित अति-सन्निकटन R_exact ⊆ γ(a#) जिससे γ(a#) ∩ Bad = ∅ सिद्ध होता है"]
    F --> F1["करी-हावर्ड समरूपता: प्रणाली के अनुसार, विश्वसनीय kernel या inference rules औपचारिक प्रमाण जाँचते हैं"]
```

---

## 2. स्तंभ 1: निगमनात्मक सत्यापन — फ्लॉयड-होर तर्क, सबसे कमजोर पूर्वशर्त और SMT सॉल्वर

### 2.1 होर ट्रिपल (Hoare Triple), लूप इनवेरिएंट और रैंकिंग फ़ंक्शन

1969 में <strong>सी. ए. आर. होर (C. A. R. Hoare)</strong> ने <strong>फ्लॉयड-होर तर्क (Floyd-Hoare Logic)</strong> की स्थापना की, जिसकी मूल इकाई <strong>होर ट्रिपल</strong> है:

$$\{P\}\; C \;\{Q\}$$

- <strong>आंशिक शुद्धता (Partial Correctness)</strong>: यदि कमांड $C$ से पहले पूर्वशर्त $P$ सत्य है और <strong>यदि $C$ समाप्त होता है</strong>, तो बाद में पश्चशर्त $Q$ सत्य होगी।
- <strong>पूर्ण शुद्धता (Total Correctness)</strong>: पूर्वशर्त $P$ के अंतर्गत <strong>$C$ निश्चित रूप से सीमित चरणों में समाप्त होगा</strong> और $Q$ को संतुष्ट करेगा।

इसके मुख्य नियमों में असाइनमेंट स्वयंसिद्ध $\{\,Q[E/x]\,\}\; x := E \;\{\,Q\,\}$ (जहाँ आवश्यक हो, बंधे चरों के नाम बदलकर variable capture से बचाव) और `while` लूप नियम शामिल हैं, जिसमें <strong>लूप इनवेरिएंट (Loop Invariant)</strong> $I$ और प्रत्येक चक्र में सख्ती से घटने वाला <strong>रैंकिंग फ़ंक्शन (Loop Variant)</strong> $V \in \mathbb{N}$ होता है:

$$\frac{\{I \land B \land V = v_0\}\; S \;\{I \land V < v_0\} \qquad (I \land B) \implies V \ge 0}{[I]\; \text{while } B \text{ do } S \;[I \land \neg B]}$$

डाइक्स्ट्रा के <strong>सबसे कमजोर पूर्वशर्त कलन (Weakest Precondition, $\text{wp}(C, Q)$, 1975)</strong> द्वारा प्रोग्राम सत्यापन को शुद्ध गणितीय <strong>सत्यापन शर्तों (Verification Conditions, VCs)</strong> $P \implies \text{wp}(C, Q)$ में बदल दिया जाता है।

<strong>wp के नियम संक्षेप में।</strong> [मूल स्रोत EWD 472 (1975)](https://www.cs.utexas.edu/~EWD/transcriptions/EWD04xx/EWD472.html) गणना इच्छित अंतिम शर्त $Q$ से पीछे की ओर चलती है:

$$\begin{aligned}
\text{wp}(\text{skip},Q)&=Q\\
\text{wp}(x:=E,Q)&=Q[E/x]\\
\text{wp}(C_1;C_2,Q)&=\text{wp}(C_1,\text{wp}(C_2,Q))\\
\text{wp}(\text{if }B\text{ then }C_1\text{ else }C_2,Q)&=(B\implies\text{wp}(C_1,Q))\land(\neg B\implies\text{wp}(C_2,Q))
\end{aligned}$$

लूप के लिए एक invariant चाहिए; उसकी शुरुआत, हर iteration में बने रहना और बाहर निकलने पर शर्त सिद्ध करनी होती है। इससे केवल partial correctness मिलती है। Total correctness के लिए हर iteration में well-founded क्रम के अनुसार घटने वाला measure भी चाहिए। नीचे Dafny उदाहरण में `decreases high - low` यह भूमिका निभाता है। ये proof obligations बनाते हैं, पर हर प्रोग्राम का पूरी तरह automatic verification नहीं करते।
### Weakest precondition की गणना

Weakest precondition (wp) की गणना बाद की शर्त $Q$ को आरंभिक अवस्था पर ऐसे सबसे कमजोर predicate में बदलती है जो गारंटी देता है कि command $C$ समाप्त होकर $Q$ को पूरा करेगा। उदाहरण के लिए: $\mathrm{wp}(\mathrm{skip},Q)=Q$, $\mathrm{wp}(x:=E,Q)=Q[E/x]$, और $\mathrm{wp}(C_1;C_2,Q)=\mathrm{wp}(C_1,\mathrm{wp}(C_2,Q))$; conditional में हर branch की guard के अधीन proof obligations का conjunction लिया जाता है। Loop के लिए verification conditions invariant की initialization और preservation तथा exit condition को कवर करती हैं। Total correctness के लिए well-founded order में घटता हुआ measure भी चाहिए। ये obligations proof को व्यवस्थित करते हैं, लेकिन किसी भी program का पूरा verification अपने-आप नहीं करते। [Dijkstra, EWD 472](https://www.cs.utexas.edu/~EWD/transcriptions/EWD04xx/EWD472.html)

### 2.2 उदाहरण: Dafny में बाइनरी सर्च की विशिष्टता और प्रमाण दायित्व

ध्यान दें: Dafny का `int` असीमित गणितीय पूर्णांकों को दर्शाता है। इसलिए यह उदाहरण अपने आप में सीमित-चौड़ाई वाले मशीन पूर्णांकों में ओवरफ़्लो न होने का प्रमाण नहीं देता। इसके लिए `bv32` या स्पष्ट सीमा-शर्तों का मॉडल बनाना होगा। प्रमाण केवल लिखी गई विशिष्टता और मान्यताओं पर लागू है। यह उदाहरण समझाने के लिए है; इसकी स्थिर समीक्षा की गई, लेकिन Dafny में चलाया नहीं गया।

```dafny
method BinarySearch(a: array<int>, key: int) returns (index: int)
  requires forall i, j :: 0 <= i < j < a.Length ==> a[i] <= a[j]
  ensures 0 <= index ==> index < a.Length && a[index] == key
  ensures index < 0 ==> forall k :: 0 <= k < a.Length ==> a[k] != key
{
  var low := 0;
  var high := a.Length;
  while low < high
    invariant 0 <= low <= high <= a.Length
    invariant forall i :: 0 <= i < a.Length && !(low <= i < high) ==> a[i] != key
    decreases high - low
  {
    var mid := low + (high - low) / 2; // Dafny int गणितीय पूर्णांक हैं; मशीन ओवरफ़्लो अलग से मॉडल करें।
    if a[mid] < key { low := mid + 1; }
    else if key < a[mid] { high := mid; }
    else { return mid; }
  }
  return -1;
}
```

---

### SMT सॉल्वर और सिम्बॉलिक एक्ज़ीक्यूशन

SMT सॉल्वर Boolean SAT खोज को समर्थित पृष्ठभूमि सिद्धांतों तक बढ़ाता है, जैसे रैखिक अंकगणित, uninterpreted functions के साथ समानता, निश्चित चौड़ाई वाले bit-vectors और arrays। DPLL(T)/CDCL(T) जैसी संरचना में SAT इंजन इन सिद्धांतों के सॉल्वर के साथ काम करता है। यदि verification condition का निषेध असंतोषजनक (`unsat`) है, तो एन्कोड किए गए सिद्धांत और मान्यताओं के अंतर्गत शर्त सिद्ध होती है; `sat` एक countermodel देता है। सॉल्वर `unknown` भी लौटा सकता है या समय-सीमा तक पहुँच सकता है।

**Symbolic execution** में टूल ठोस इनपुट के बजाय प्रतीकात्मक इनपुट लेता है। हर branch पर वह path condition में branch की शर्त या उसका निषेध जोड़कर SMT सॉल्वर से पूछता है कि रास्ता संभव है या नहीं। इससे खोजे गए रास्तों के लिए ठोस test inputs मिल सकते हैं। लेकिन paths की संख्या तेज़ी से बढ़ सकती है, इसलिए सभी paths की जाँच की गारंटी नहीं होती। [Z3 दस्तावेज़](https://z3prover.github.io/papers/programmingz3), [KLEE परिचय](https://github.com/klee/klee/blob/master/docs/overview)

## 3. स्तंभ 2: मॉडल चेकिंग और टेम्पोरल लॉजिक — वितरित प्रणालियों की संपूर्ण अवस्था खोज

### 3.1 क्रिप्के संरचना (Kripke Structure) और LTL / CTL

1981 में <strong>क्लार्क</strong>, <strong>एमर्सन</strong> और <strong>सिफाकिस</strong> (2007 ट्यूरिंग पुरस्कार) ने <strong>मॉडल चेकिंग</strong> का आविष्कार किया, और <strong>लेस्ली लैम्पॉर्ट</strong> (2013 ट्यूरिंग पुरस्कार) ने <strong>TLA+</strong> विकसित किया। सिस्टम को <strong>क्रिप्के संरचना</strong> $M = (S, S_0, R, L)$ के रूप में मॉडल किया जाता है और इसके गुणों को <strong>LTL</strong> या <strong>CTL</strong> में लिखा जाता है:

1. <strong>सुरक्षा (Safety — "कुछ भी बुरा कभी नहीं होता")</strong>: म्यूचुअल एक्सक्लूजन:
   $$\text{LTL}: \quad \mathbf{G}\, \neg (\text{crit}_1 \land \text{crit}_2) \qquad \text{CTL}: \quad \mathbf{AG}\, \neg (\text{crit}_1 \land \text{crit}_2)$$
2. <strong>सजीवता (Liveness — "कुछ अच्छा अंततः अवश्य होता है")</strong>: स्टार्वेशन से मुक्ति:
   $$\text{LTL}: \quad \mathbf{G}\, (\text{req}_1 \implies \mathbf{F}\, \text{crit}_1) \qquad \text{CTL}: \quad \mathbf{AG}\, (\text{req}_1 \implies \mathbf{AF}\, \text{crit}_1)$$

यह सूत्र प्रगति की आवश्यकता बताता है, लेकिन अपने आप यह गारंटी नहीं देता कि कार्यान्वयन आगे बढ़ेगा। यदि प्रगति शेड्यूलिंग पर निर्भर है, तो संबंधित क्रियाओं के लिए निष्पक्षता की धारणाएँ स्पष्ट करें; इनके बिना मॉडल किसी सक्षम प्रक्रिया को अनिश्चितकाल तक टालने दे सकता है।

### 3.2 बुची ऑटोमेटा, BDDs, IC3 और AWS में TLA+ की सफलता

<a href="https://spinroot.com/spin/Man/ltl.html">SPIN के दस्तावेज़ों</a> में दिखाए गए automata-theoretic तरीके में LTL गुण के निषेध के लिए Büchi automaton बनाया जाता है, फिर उसका system model के साथ synchronous product लेकर उसमें reachable accepting cycle खोजा जाता है। ऐसा cycle मॉडल के भीतर अनंत counterexample trace दर्शाता है। यह SPIN द्वारा दिखाए गए तरीके का वर्णन है; इससे यह निष्कर्ष नहीं निकलता कि TLC भी यही प्रक्रिया अपनाता है।


सिंबॉलिक मॉडल चेकिंग BDD जैसे निरूपणों से अवस्थाओं के समूह और संक्रमण दर्शाकर हर अवस्था को अलग-अलग गिने बिना reachability निकाल सकती है। निरूपण का आकार मॉडल की संरचना और चर-क्रम पर बहुत निर्भर करता है: BDD कुछ समस्याओं में छोटी रहती हैं, लेकिन दूसरी में बहुत बड़ी हो सकती हैं। इसलिए अवस्थाओं की कोई सामान्य सीमा या प्रदर्शन की गारंटी नहीं है।

DynamoDB के प्रतिकृति और दोष-सहनशीलता एल्गोरिदम के बारे में [AWS शोधपत्र](https://lamport.azurewebsites.net/tla/formal-methods-amazon.pdf) डेटा-हानि का कारण बन सकने वाले एक बग की रिपोर्ट करता है; उसे दिखाने वाला सबसे छोटा प्रतिवाद 35 उच्च-स्तरीय चरणों का था। यह मॉडल और उसकी मान्यताओं के भीतर का क्रम है; इससे यह नहीं माना जा सकता कि उत्पादन का हर व्यवहार मॉडल किया गया था या परीक्षण बग नहीं खोज सकता था।

---

### अवस्था-स्थान का बढ़ना: BDD, BMC, k-induction और IC3/PDR

प्रोसेस और चरों की संख्या बढ़ने पर संभावित अवस्थाओं की संख्या तेजी से बढ़ सकती है। **Binary Decision Diagrams (BDDs)** अवस्था-समुच्चयों को Boolean functions के रूप में दर्शाते हैं। यह निरूपण कभी संक्षिप्त होता है, लेकिन इसका आकार मॉडल की संरचना और variable ordering पर बहुत निर्भर करता है और तेजी से बढ़ भी सकता है।

**Bounded Model Checking (BMC)** transition relation को सीमा $k$ तक खोलता है और SAT से पूछता है कि क्या उस सीमा के भीतर कोई पथ खराब अवस्था तक पहुँचता है। `sat` मिलने पर counterexample path मिलता है; `unsat` केवल $k$ तक encode किए गए पथों को खारिज करता है। बिना सीमा की सुरक्षा सिद्ध करने के लिए completeness bound या अलग प्रमाण चाहिए। **k-induction** पहले $k$ चरणों के आधार मामले को, किसी भी $k$ लगातार सुरक्षित अवस्थाओं से अगली अवस्था सुरक्षित होने वाले induction step के साथ जोड़ता है; कभी-कभी मजबूत invariants चाहिए।

**IC3/PDR** सुरक्षा गुणों पर केंद्रित है और SAT queries से inductive clauses क्रमशः सीखता है। इससे inductive invariant या counterexample path मिल सकता है। ये पूरक तरीके हैं; इनमें से कोई भी सामान्य रूप से state-space explosion समाप्त नहीं करता। [BDD शोधपत्र](https://people.eecs.berkeley.edu/~russell/classes/cs289/f04/readings/Bryant%3A1986.pdf), [BMC शोधपत्र](https://ix.cs.uoregon.edu/~michal/Classes/04u/fsv/readings/Biere-BMC.pdf), [SAT के साथ induction](https://www.di.ens.fr/~pouzet/cours/mpri/bib/sheeran-FMCAD00.pdf), [IC3/PDR](https://theory.stanford.edu/~arbrad/papers/IC3.pdf)

## 4. स्तंभ 3: अमूर्त व्याख्या (Abstract Interpretation) और एरियन 5 रॉकेट दुर्घटना का सबक

### 4.1 4 जून 1996: Ariane 5 Flight 501 की विफलता

जाँच आयोग के अनुसार, मुख्य इंजन के प्रज्वलन के लगभग 37 सेकंड बाद (उड़ान भरने के करीब 30 सेकंड बाद) मार्गदर्शन और दिशा की जानकारी खो गई; H0+39 सेकंड पर वायुगतिकीय बलों से रॉकेट टूट गया। चारों Cluster उपग्रह भी नष्ट हुए। पहले स्टैंडबाय SRI H0+36.7 सेकंड पर बंद हुआ, फिर लगभग 50 मिलीसेकंड बाद वही कारण सक्रिय SRI के बंद होने का बना। सक्रिय SRI के निदान संदेश को ऑन-बोर्ड कंप्यूटर ने उड़ान डेटा समझकर नोज़ल को बड़े सुधार आदेश दिए।

घटनाक्रम और तकनीकी निष्कर्ष <a href="https://esamultimedia.esa.int/docs/esa-x-1819eng.pdf">Ariane 501 जाँच बोर्ड की मूल रिपोर्ट (अंग्रेज़ी PDF)</a> में दर्ज हैं। रिपोर्ट के अनुसार, Ariane 4 से विरासत में मिला Ada alignment मॉड्यूल पुरानी आवश्यकता के कारण उड़ान भरने के बाद लगभग 40 सेकंड तक चलता रहा। क्षैतिज वेग से जुड़ी BH float64 वैल्यू को signed 16-bit integer में बदलते समय उसकी निरूपण-सीमा पार हुई। यह रूपांतरण Operand Error से सुरक्षित नहीं था; त्रुटि से उठे सॉफ़्टवेयर अपवाद ने SRI को बंद कर दिया।


### 4.2 अमूर्त व्याख्या (1977) और Airbus A340 पर Astrée का दर्ज परिणाम

1977 में <strong>पैट्रिक कूसो (Patrick Cousot)</strong> और <strong>राधिया कूसो (Radhia Cousot)</strong> द्वारा रचित <strong>अमूर्त व्याख्या (Abstract Interpretation)</strong> मूर्त अवस्था जालक $(\mathcal{C}, \subseteq) = (\mathcal{P}(\Sigma), \subseteq)$ को अमूर्त डोमेन $(\mathcal{A}, \sqsubseteq^\#)$ (अंतराल $[a,b]$, ऑक्टागन $\pm x \pm y \le c$, बहुफलक) से <strong>गैल्वा कनेक्शन (Galois Connection)</strong> द्वारा जोड़ती है:

$$(\mathcal{C}, \subseteq) \underset{\alpha}{\overset{\gamma}{\leftrightarrows}} (\mathcal{A}, \sqsubseteq^\#) \quad \text{जहाँ} \quad \alpha(S) \sqsubseteq^\# a^\# \iff S \subseteq \gamma(a^\#)$$

पहुँच योग्य अवस्थाओं के लिए, $S_0$ को आरंभिक अवस्थाओं का समुच्चय और $\operatorname{Post}(S)$ को $S$ से एक चरण में मिलने वाली अवस्थाओं का समुच्चय मानें। $F(S)=S_0 \cup \operatorname{Post}(S)$ परिभाषित करें; इसका न्यूनतम स्थिर बिंदु सभी पहुँच योग्य अवस्थाएँ हैं। यदि अमूर्त रूपांतरण साउंड है और $a^{\#}$ में आरंभिक अवस्थाएँ शामिल हैं तथा $F^{\#}(a^{\#}) \sqsubseteq^{\#} a^{\#}$ पूरा होता है, तो $a^{\#}$ में सभी पहुँच योग्य अवस्थाएँ शामिल होंगी। Widening ऐसा साउंड post-fixpoint सीमित चरणों में निकालने में मदद कर सकता है; परिणाम न्यूनतम अमूर्त स्थिर बिंदु होना आवश्यक नहीं, और सटीकता डोमेन व विश्लेषण सेटिंग पर निर्भर करती है।

मानें कि $\mathcal{B}$ मॉडल में परिभाषित ख़राब अवस्थाओं का समुच्चय है। यदि $\gamma(a^{\#}) \cap \mathcal{B} = \emptyset$, तो विश्लेषण मॉडल की semantics और मान्यताओं के अंतर्गत इन अवस्थाओं की पहुँच-असंभवता दिखाता है। इससे मॉडल के बाहर की त्रुटियाँ खारिज नहीं होतीं।

$$S_0 \subseteq \gamma(a^{\#}), \qquad F^{\#}(a^{\#}) \sqsubseteq^{\#} a^{\#} \quad\Longrightarrow\quad \mathcal{R}_{\text{exact}} = \operatorname{lfp} F \subseteq \gamma(a^{\#})$$

```mermaid
flowchart TD
    subgraph Concrete["मूर्त डोमेन C = P(Σ)"]
        S["मूर्त अवस्था समुच्चय S"] -->|"एक चरण का संक्रमण Post"| FS["उत्तरवर्ती अवस्थाएँ Post(S)"]
        LFP_C["प्राप्य अवस्थाएँ R_exact = lfp F; F(X)=S₀ ∪ Post(X)"]
    end
    subgraph Abstract["अमूर्त डोमेन A (अंतराल / ऑक्टागन / उत्तल बहुफलक)"]
        A_elem["अमूर्त अवस्था a#"] -->|"एक चरण का अमूर्त संक्रमण Post#"| FA["अगली अमूर्त अवस्था Post#(a#)"]
        LFP_A["साउंड अमूर्त post-fixpoint a# जहाँ S₀ ⊆ γ(a#) (Widening ∇ से निकाला जा सकता है)"]
    end
    S -->|"अमूर्तन α(S)"| A_elem
    FA -->|"मूर्तीकरण γ(Post#(a#)) ⊇ Post(γ(a#))"| FS
    LFP_A -->|"साउंड ओवर-अप्रॉक्सिमेशन: R_exact ⊆ γ(a#)"| LFP_C
```

स्थैतिक विश्लेषक <strong>Astrée</strong> समर्थित C प्रोग्रामों में निर्दिष्ट रनटाइम त्रुटियों की अनुपस्थिति सिद्ध करने के लिए बनाया गया है। परियोजना के रिकॉर्ड के अनुसार, नवंबर 2003 में Astrée ने Airbus A340 के प्राथमिक Fly-by-Wire उड़ान-नियंत्रण सॉफ़्टवेयर—132,000 पंक्तियों के C कोड—का स्वचालित विश्लेषण करके रनटाइम त्रुटियों की अनुपस्थिति सिद्ध की। 2.8 GHz के 32-बिट PC और 300 MB मेमोरी पर विश्लेषण में 1 घंटा 20 मिनट लगे। सुरक्षा-महत्वपूर्ण रिएक्टिव सॉफ़्टवेयर में शून्य झूठी चेतावनियों का यह पहला दर्ज परिणाम था। यह निष्कर्ष केवल विश्लेषित रनटाइम त्रुटियों, प्रोग्राम और मॉडल की मान्यताओं तक सीमित है; इससे सभी प्रकार के दोषों की अनुपस्थिति सिद्ध नहीं होती। 2004 से Astrée को A380 श्रृंखला के विद्युत उड़ान-नियंत्रण कोड के विश्लेषण के लिए भी विस्तारित किया गया। [Astrée परियोजना का विवरण](https://www.astree.ens.fr/)

---

### 4.3 संख्यात्मक अमूर्त डोमेन: इंटरवल, ऑक्टागन और उत्तल पॉलीहेड्रा

संख्यात्मक डोमेन इस आधार पर अलग होते हैं कि वे चरों के बीच कौन-से संबंध बनाए रखते हैं। **इंटरवल डोमेन** हर चर की निचली और ऊपरी सीमा अलग-अलग रखता है; यह सरल है, पर $x=y$ जैसा संबंध सामान्यतः खो देता है। **ऑक्टागन डोमेन** $\pm x_i \pm x_j \le c$ जैसे प्रतिबंध रखता है। इसलिए `y := x` के बाद यह $x=y$ बनाए रख सकता है और `z := x - y` से $z=0$ निकाल सकता है। **उत्तल पॉलीहेड्रा** सामान्य रैखिक असमानताओं को दर्शाते हैं और अधिक समृद्ध संबंध व्यक्त कर सकते हैं।

| डोमेन | प्रतिबंध का रूप | मुख्य समझौता |
| :--- | :--- | :--- |
| इंटरवल | $l_i \le x_i \le u_i$ | कम लागत; चरों के पारस्परिक संबंध खोते हैं |
| ऑक्टागन | $\pm x_i \pm x_j \le c$ | जोड़ीगत संबंध रखते हैं; मानक DBM closure की लागत परिमेय/वास्तविक constraints के लिए $O(n^3)$ है; उच्च-सटीकता वाले integer handling में यह worst case में $O(n^4)$ तक हो सकती है |
| उत्तल पॉलीहेड्रा | सामान्य रैखिक असमानताएँ | अधिक अभिव्यक्ति क्षमता; सबसे खराब स्थिति में लागत आयाम, निरूपण और क्रिया के अनुसार घातीय हो सकती है |

स्थैतिक विश्लेषण आम तौर पर पहुँचने योग्य अवस्थाओं का सुरक्षित ऊपरी सन्निकटन करता है, इसलिए झूठी चेतावनियाँ दे सकता है। निष्कर्ष केवल जाँचे गए गुण, मॉडल और मान्यताओं तक सीमित होते हैं। [ऑक्टागन डोमेन पर लेख](https://mine.perso.lip6.fr/publi/article-mine-HOSC06.pdf), [उत्तल पॉलीहेड्रा की लागत पर लेख](https://doi.org/10.1016/j.entcs.2018.03.004)

लूप विश्लेषण में स्थिर-बिंदु का सन्निकटन पाने के लिए abstract states को बार-बार iterate किया जाता है। <strong>Widening operator (∇)</strong> बढ़ती शृंखलाओं का extrapolation करके convergence तेज़ करता है और सीमित चरणों में एक sound post-fixpoint तक पहुँचने देता है। Narrowing सटीकता सुधार सकता है, लेकिन परिणाम operators और iteration schedule पर निर्भर करता है और सामान्यतः सबसे छोटा abstract fixed point नहीं होता। [Cousot और Cousot का मूल शोधपत्र (1977)](https://www.di.ens.fr/~cousot/COUSOTpapers/publications.www/CousotCousot-POPL-77-ACM-p238--252-1977.pdf)

लागत भी अलग होती है: octagon domain में standard Difference Bound Matrix (DBM) closure की समय-जटिलता परिमेय/वास्तविक constraints के लिए $O(n^3)$ है; उच्च-सटीकता वाले integer handling में यह worst case में $O(n^4)$ तक हो सकती है; convex polyhedra operations की worst-case complexity dimension के साथ exponential होती है। वास्तविक लागत representation और operation पर निर्भर करती है।

## 5. स्तंभ 4: इंटरएक्टिव थ्योरम प्रूविंग (Coq / Lean 4 / Isabelle) और तुलनात्मक सारांश

Curry-Howard सिद्धांत Coq/Rocq और Lean 4 जैसे dependent-type systems में सीधे लागू होता है: propositions प्रकारों से और proofs terms से मेल खाते हैं। इसके विपरीत, Isabelle/HOL LCF-style inference architecture अपनाता है। नीचे दिए CompCert और seL4 के उदाहरण औपचारिक specifications के भीतर सिद्ध किए गए गुण दिखाते हैं।

Coq/Rocq की मुख्य भाषा <strong>Calculus of Inductive Constructions (CIC)</strong> है; Lean 4 का kernel <strong>Calculus of Constructions</strong> के ऐसे रूप की जाँच करता है जिसमें inductive types शामिल हैं। दोनों dependent type theory पर आधारित हैं (<a href="https://rocq-prover.org/doc/V9.3.0/refman/language/cic.html">Rocq संदर्भ</a>; <a href="https://lean-lang.org/doc/reference/latest/Elaboration-and-Compilation/#the-kernel">Lean kernel संदर्भ</a>)।
1. <strong>CompCert (Xavier Leroy, INRIA)</strong>: Coq में सत्यापित C कंपाइलर। Csmith परीक्षण (PLDI 2011) में CompCert के सत्यापित middle-end में गलत मशीन कोड की कोई त्रुटि नहीं मिली, जबकि GCC और LLVM में त्रुटियाँ मिलीं। यह परीक्षण का परिणाम है और केवल जाँचे गए हिस्से पर लागू होता है; यह सभी दोषों की अनुपस्थिति की सामान्य गारंटी नहीं है। तीन साल के दौरान लेखकों ने कंपाइलर डेवलपरों को 325 से अधिक पहले से अज्ञात बग रिपोर्ट किए। [Csmith अध्ययन (PLDI 2011)](https://www.flux.utah.edu/paper/yang-pldi11/)
2. <strong>seL4 (Gerwin Klein et al.)</strong>: मूल प्रमाण ने दिखाया कि सत्यापित C implementation अपनी abstract specification का पालन करती है। उस समय प्रमाण में लगभग 7,500 C पंक्तियाँ शामिल थीं और compiler, assembly, boot code तथा hardware की शुद्धता मान ली गई थी। बाद में कुछ खास configurations और platforms के लिए binary तथा security proofs जोड़े गए; इन्हें हर seL4 build पर लागू नहीं मानना चाहिए। [CompCert दस्तावेज़](https://compcert.org/doc/), [seL4 का 2009 शोधपत्र](https://sel4.systems/Research/pdfs/sel4-formal-verification-os-kernel.pdf), [सत्यापन का दायरा](https://sel4.org/Verification/proofs.html), [प्रमाण के आँकड़े](https://trustworthy.systems/projects/OLD/l4.verified/numbers)

| सत्यापन दृष्टिकोण | गणितीय आधार | प्रमुख उपकरण और भाषाएँ | स्वचालन स्तर | औद्योगिक अनुप्रयोग | मुख्य शक्ति और सीमा |
| :--- | :--- | :--- | :--- | :--- | :--- |
| <strong>1. निगमनात्मक सत्यापन</strong> | फ्लॉयड-होर तर्क, $\text{wp}$-कलन, SMT | <strong>Dafny</strong>, <strong>Frama-C</strong>, <strong><a href="https://docs.adacore.com/spark2014-docs/html/ug/en/introduction.html">SPARK Ada</a></strong>, <strong>Verus</strong>, <strong>Z3</strong> | अर्ध-स्वचालित (इनवेरिएंट + SMT) | क्रिप्टोग्राफी, वायु यातायात नियंत्रण, <a href="https://www.amazon.science/publications/formally-verified-cloud-scale-authorization">AWS AuthV2 (Dafny में सत्यापित)</a> और <a href="https://www.amazon.science/blog/how-we-built-cedar-with-automated-reasoning-and-differential-testing">Cedar</a> (Dafny मॉडल का प्रमाण; Rust कार्यान्वयन का डिफरेंशियल परीक्षण) | औपचारिक विनिर्देश के सापेक्ष निर्दिष्ट कार्यात्मक गुण सिद्ध कर सकता है; निष्कर्ष विनिर्देश और मान्यताओं पर निर्भर करता है, और अक्सर लूप अपरिवर्तनीय चाहिए। |
| <strong>2. मॉडल चेकिंग</strong> | क्रिप्के संरचना, LTL/CTL, बुची, BDD | <strong>TLA+ (TLC)</strong>, <strong>SPIN</strong>, <strong>NuSMV</strong>, <strong>CBMC</strong> | सीमित-अवस्था मॉडल और जाँचे जाने वाले गुण निर्दिष्ट करने के बाद खोज स्वचालित होती है (<a href="https://spinroot.com/spin/Man/Manual.html">SPIN मैनुअल</a>) | <strong>AWS S3 व DynamoDB</strong>, Paxos/Raft, CPU डिजाइन | विश्लेषित मॉडल के भीतर ठोस प्रतिवाद ट्रेस बना सकता है; कार्यान्वयन में उनका घटित होना मॉडल से संगति पर निर्भर है, और अवस्था-विस्फोट सीमा बना रहता है। |
| <strong>3. अमूर्त व्याख्या</strong> | पूर्ण जालक, गैल्वा कनेक्शन और स्थिर-बिंदु का अनुमान | <strong>Astrée</strong>, <strong>Polyspace</strong>, <strong>Infer</strong> | समर्थित गुणों के लिए स्वचालित; मान्यताओं और चेतावनियों की समीक्षा आवश्यक | Airbus A340 उड़ान-नियंत्रण का Astrée विश्लेषण; बाद में A380 को भी विश्लेषण में शामिल किया गया | बड़े प्रोग्रामों में चुने हुए सुरक्षा गुणों का विश्लेषण; अनुमान से झूठी चेतावनियाँ आ सकती हैं। |
| <strong>4. इंटरएक्टिव प्रमेय-प्रमाण</strong> | Coq/Rocq और Lean 4: Curry–Howard correspondence / dependent type theory<br>Isabelle/HOL: higher-order logic (HOL) / LCF-style inference | <strong>Coq (Rocq)</strong>, <strong>Lean 4</strong>, <strong>Isabelle/HOL</strong>, <strong>Agda</strong>, <strong>F&#42;</strong> | Coq/Rocq और Lean छोटे kernel से proof terms जाँचते हैं; Isabelle/HOL भरोसेमंद LCF inference rules का उपयोग करता है | CompCert, seL4 के सत्यापित गुण, और <a href="https://project-everest.github.io/record/">TLS 1.3 record layer (Project Everest)</a> | मान्यताओं के अंतर्गत निर्दिष्ट गुण की गारंटी; प्रमाण-लेखन में अधिक श्रम। |

बड़े भाषा मॉडल कोड, invariants और proof tactics सुझा सकते हैं, लेकिन उनके उत्तर गलत हो सकते हैं। औपचारिक सत्यापन उपकरण केवल बताई गई मान्यताओं के अंतर्गत formalized गुण की जाँच करते हैं; इसलिए AI सहायता specification, मान्यताओं और trust base की समीक्षा का स्थान नहीं लेती।

seL4 के प्रारंभिक कार्यात्मक-सहीपन सत्यापन में प्रमाण-कार्य पर लगभग 20 व्यक्ति-वर्ष लगे; परियोजना के अनुसार डिज़ाइन, दस्तावेज़ीकरण, कार्यान्वयन और सत्यापन का कुल प्रयास लगभग 25 व्यक्ति-वर्ष था। ये उसी परियोजना के आँकड़े हैं, सामान्य प्रयास-अनुमान नहीं। [seL4 सत्यापन आँकड़े](https://trustworthy.systems/projects/OLD/l4.verified/numbers)

seL4 के शुरुआती functional-correctness proof में लगभग 20 person-years लगे; इसमें शोध और frameworks, proof tools, automation तथा libraries का विकास शामिल था। seL4 टीम ने design, documentation, implementation और verification समेत पूरे project के लिए लगभग 25 person-years बताए। ये उस परियोजना के ऐतिहासिक आँकड़े हैं, सामान्य अनुमान नहीं। [seL4 का 2009 का मूल शोधपत्र](https://trustworthy.systems/publications/nicta_full_text/3783.pdf), [प्रमाण के आँकड़े](https://trustworthy.systems/projects/OLD/l4.verified/numbers)
