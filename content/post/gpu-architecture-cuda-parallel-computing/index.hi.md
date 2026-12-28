---
title: "GPU का विशाल समानांतर आर्किटेक्चर और CUDA: SIMT, Warp और Tensor Core"
description: "जानें कि SM, warp scheduling, Tensor Core और shared memory GPU पर समानांतर गणना में कैसे मदद करते हैं।"
slug: "gpu-architecture-cuda-parallel-computing"
date: "2026-10-03T05:00:00+09:00"
categories: ["architecture", "technology"]
tags: ["gpu", "cuda", "parallel-computing", "hardware"]
image: "eyecatch.jpg"
---

# GPU का विशाल समानांतर आर्किटेक्चर और CUDA: SIMT, Warp और Tensor Core

आधुनिक उन्नत कम्प्यूटेशनल विज्ञान, आर्टिफिशियल इंटेलिजेंस, डीप लर्निंग और हाई-डेफिनिशन कंप्यूटर ग्राफिक्स का समर्थन करने वाली मुख्य तकनीक GPU (Graphics Processing Unit) है। इस लेख में, हम GPU आर्किटेक्चर और इसके ऊपर चलने वाले समानांतर कंप्यूटिंग बुनियादी ढांचे, CUDA (Compute Unified Device Architecture) के भौतिक और हार्डवेयर पहलुओं में गहराई से जाएंगे। केवल प्रोग्रामिंग सिंटैक्स के बजाय, हम स्ट्रीमिंग मल्टीप्रोसेसर (SM), SIMT निष्पादन मॉडल, वॉर्प शेड्यूलिंग, टेंसर कोर, और मेमोरी पदानुक्रम के दृष्टिकोण से हार्डवेयर को पूरी तरह से विच्छेदित करेंगे कि "इसे इस तरह क्यों डिज़ाइन किया गया है" और "यह कैसे चरम कम्प्यूटेशनल थ्रूपुट प्राप्त करता है"।

## अध्याय 1: CPU और GPU के डिज़ाइन दर्शन का प्रस्थान बिंदु

### 1.1 कम लेटेंसी की खोज बनाम उच्च थ्रूपुट की खोज
CPU और GPU को अक्सर लेटेंसी और थ्रूपुट के बीच अलग-अलग संतुलन के साथ डिज़ाइन किया जाता है। सामान्य कामों में CPU प्रति-थ्रेड अच्छा प्रदर्शन देने की ओर झुकते हैं, जबकि कई ऑपरेशन समानांतर चल सकें तो GPU उच्च थ्रूपुट का लक्ष्य रखते हैं। ये व्यापक रुझान हैं; वास्तविक डिज़ाइन आर्किटेक्चर, उत्पाद और वर्कलोड के अनुसार बदलता है।

निर्भरताओं और मेमोरी की प्रतीक्षा के प्रभाव को कम करने के लिए CPU ब्रांच प्रेडिक्शन, आउट-ऑफ-ऑर्डर निष्पादन और कैश का उपयोग कर सकते हैं। इन संसाधनों का आकार और कार्यान्वयन उत्पादों के बीच अलग होता है, और केवल इनसे हर काम में बेहतर सिंगल-थ्रेड प्रदर्शन की गारंटी नहीं मिलती।

कई तत्वों पर शेडिंग ऑपरेशन लागू करने जैसे ग्राफ़िक्स वर्कलोड ने ऐतिहासिक रूप से GPU के विकास को आगे बढ़ाने में मदद की। आधुनिक GPU में कैश और कंट्रोल लॉजिक भी होते हैं। डिज़ाइन के उद्देश्यों के अनुसार वे इन संसाधनों और समानांतर निष्पादन संसाधनों के बीच संतुलन बनाते हैं; वे केवल साधारण गणना इकाइयों से नहीं बने होते।
### 1.2 डाई एरिया में कैश, कंट्रोल सर्किट और ALU का आवंटन अनुपात
सिलिकॉन डाई (सेमीकंडक्टर चिप) के सीमित क्षेत्र (ट्रांजिस्टर बजट) को कैसे आवंटित किया जाता है, यह दोनों आर्किटेक्चर के बीच का अंतर निर्धारित करता है।

- **CPU die area allocation**: कैश और control logic का क्षेत्रफल CPU मॉडल के अनुसार बदलता है। यह सामान्य दावा समर्थित नहीं है कि ये संरचनाएँ हर CPU die के आधे से अधिक हिस्से पर रहती हैं।
- **GPU die area allocation**: GPU अपने SM के भीतर parallel execution units को पर्याप्त die area देते हैं, साथ ही cache और control logic भी रखते हैं। हिस्सा उत्पाद और पीढ़ी के अनुसार बदलता है, इसलिए यह सामान्यतः सही नहीं कि die का अधिकांश भाग CUDA cores है। NVIDIA GPU को SM, L2 cache और high-bandwidth DRAM वाली संरचना बताता है ([GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/dl-performance-gpu-background/)).

GPU cache छोड़कर memory latency नहीं छिपाते। वे cache सहित memory hierarchy का उपयोग करते हैं और एक warp की प्रतीक्षा के दौरान दूसरे ready warp की instructions जारी कर सकते हैं। छिपने वाली latency resident ready warps और instruction dependencies पर निर्भर करती है; occupancy अकेले performance तय नहीं करती। [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model) देखें।

## अध्याय 2: SIMT निष्पादन मॉडल का सार

### 2.1 SIMD और SIMT के बीच अंतर
समानांतर प्रसंस्करण के वर्गीकरण के रूप में फ्लिन की टैक्सोनॉमी (Flynn's taxonomy) है, और GPU के निष्पादन मॉडल की तुलना अक्सर SIMD (Single Instruction, Multiple Data) से की जाती है। CPU का वेक्टर एक्सटेंशन निर्देश (जैसे AVX) एक शुद्ध SIMD है, और एक निर्देश एक ही समय में कई डेटा (उदाहरण के लिए, 256-बिट रजिस्टर में संग्रहीत 8 32-बिट फ़्लोटिंग-पॉइंट नंबर) को संसाधित करता है। SIMD में, प्रत्येक डेटा तत्व के लिए अलग-अलग शाखाएं (if-else) बनाना बहुत मुश्किल है। [Intel वेक्टराइज़ेशन गाइड](https://www.intel.com/content/www/us/en/docs/opencl-sdk/developer-guide-processor-graphics/2019-4/vectorization-basics-for-intel-architecture.html)

दूसरी ओर, NVIDIA द्वारा वकालत किए गए CUDA निष्पादन मॉडल को **SIMT (Single Instruction, Multiple Threads)** कहा जाता है। SIMT में, कई स्वतंत्र "थ्रेड" एक समूह बनाते हैं (नीचे वर्णित "वॉर्प"), और एक ही निर्देश को साझा और निष्पादित करते हैं। हालाँकि, SIMD के विपरीत, SIMT में प्रत्येक थ्रेड में एक **स्वतंत्र रजिस्टर अवस्था और निर्देश पता काउंटर (प्रोग्रामिंग मॉडल पर)** होता है। यह प्रोग्रामर को कोड लिखने की अनुमति देता है जैसे कि प्रत्येक थ्रेड स्वतंत्र रूप से काम कर रहा हो। यह प्रोग्रामिंग मॉडल का वर्णन है; भौतिक निष्पादन का विवरण GPU आर्किटेक्चर के अनुसार बदल सकता है। [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html)

### 2.2 32 थ्रेड्स की इकाई "वॉर्प (Warp)"
GPU, 32 थ्रेड वाले warps में निष्पादन व्यवस्थित करता है। Warp scheduler तैयार warp चुनता है और उसकी सक्रिय lanes को एक साझा निर्देश जारी करता है। हर lane अपना डेटा संसाधित करती है; भौतिक निष्पादन चौड़ाई और समकालिकता आर्किटेक्चर पर निर्भर करती है।
**Reference:** [NVIDIA CUDA Programming Guide: SIMT execution model](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model).
### 2.3 वॉर्प डाइवर्जेंस (शाखा बेमेल) का भौतिक जुर्माना

CUDA के SIMT मॉडल में warp की सक्रिय lanes को एक साझा instruction जारी किया जाता है। यदि warp की lanes अलग-अलग branch paths चुनती हैं, तो हर आवश्यक path के instructions उसी path की सक्रिय lanes के साथ चलते हैं और बाकी lanes निष्क्रिय रहती हैं। Compiler conditional branch को predicated instructions में भी बदल सकता है, इसलिए बना हुआ instruction क्रम code और architecture पर निर्भर करता है।

Divergence से lane utilization घट सकता है या चलने वाले instructions बढ़ सकते हैं। इसका प्रभाव path की लंबाई, भाग लेने वाले threads और बने हुए instructions पर निर्भर करता है; 32 संभावित paths होने से पूरा kernel अनिवार्य रूप से 32 गुना धीमा नहीं होता। Optimization से पहले profiling से प्रभाव जाँचें। [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#branching-and-divergence) देखें।

## अध्याय 3: स्ट्रीमिंग मल्टीप्रोसेसर (SM) की हार्डवेयर शारीरिक रचना

GPU कई **स्ट्रीमिंग मल्टीप्रोसेसर (SM: Streaming Multiprocessor)** का एक संयोजन है। SM GPU का सच्चा कंप्यूट इंजन है। नवीनतम आर्किटेक्चर (उदा., Hopper H100) में, एक एकल GPU डाई पर 100 से अधिक SM लगे होते हैं। NVIDIA के H100 आर्किटेक्चर श्वेतपत्र में H100 SXM5 के लिए 132 SM और H100 PCIe के लिए 114 SM दिए गए हैं। [NVIDIA H100 GPU Architecture Whitepaper](https://resources.nvidia.com/en-us-hopper-architecture)

### 3.1 SM के भीतर पाइपलाइन विन्यास
SM उप-विभाजनों की संख्या और व्यवस्था GPU आर्किटेक्चर के अनुसार बदलती है। Warp scheduler और dispatch unit, warp instructions को execution units तक जारी करते हैं।

**Reference:** [NVIDIA Inside Pascal](https://developer.nvidia.com/blog/inside-pascal/).

- **वॉर्प शेड्यूलर (Warp Scheduler)**: ऐसा warp चुनता है जिसका अगला instruction चलने के लिए तैयार हो और उसे जारी करता है। Warp का execution context उसके पूरे जीवनकाल में SM पर रहता है, इसलिए warp बदलते समय context को memory में save करने की लागत नहीं होती। दूसरा eligible warp चुनने से प्रतीक्षा छिपाने में मदद मिल सकती है, लेकिन यह eligible warps और instruction dependencies पर निर्भर करता है, इसकी गारंटी नहीं है ([NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#hardware-multithreading)).
- **डिस्पैच यूनिट (Dispatch Unit)**: निर्धारित वॉर्प्स को निर्देश जारी करता है।
- **CUDA कोर (INT32 / FP32 / FP64 ALU)**: इकाइयां जो वास्तविक पूर्णांक और फ़्लोटिंग-पॉइंट गणना करती हैं।
- **लोड/स्टोर यूनिट (LD/ST Unit)**: मेमोरी को पढ़ने और लिखने के लिए जिम्मेदार।
- **स्पेशल फंक्शन यूनिट (SFU)**: sin, cos, exp, और रेसिप्रोकल जैसे ट्रांसेंडेंटल फंक्शन्स की तेज गणना के लिए समर्पित हार्डवेयर।

Pipeline का विवरण और instruction latency GPU architecture तथा instruction type पर निर्भर करती है। NVIDIA arithmetic throughput को Compute Capability के अनुसार प्रकाशित करता है। दूसरे ready warp से instructions जारी करना latency छिपाने में मदद कर सकता है, लेकिन pipeline हमेशा भरी रहे इसकी गारंटी नहीं है। [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#throughput-of-native-arithmetic-instructions) देखें।

### 3.2 विशाल रजिस्टर फ़ाइल और रजिस्टर दबाव
हर SM में thread-local मान रखने के लिए register file होता है। इसकी क्षमता GPU आर्किटेक्चर के अनुसार बदलती है और SM पर resident threads के बीच साझा सीमित संसाधन है। कंपाइलर प्रति thread रजिस्टर उपयोग तय करता है, जो एक साथ resident blocks और warps की संख्या को प्रभावित करता है।

Warp का निष्पादन संदर्भ, जिसमें प्रोग्राम काउंटर और रजिस्टर शामिल हैं, warp के पूरे जीवनकाल में SM पर बना रहता है; इसलिए warp बदलने के लिए उस स्थिति को मेमोरी में सहेजकर फिर बहाल करने की आवश्यकता नहीं होती। प्रति थ्रेड अधिक रजिस्टर उपयोग से एक साथ resident warps की संख्या घट सकती है। यदि रजिस्टर मांग उपलब्ध आवंटन से बढ़ जाए, तो कंपाइलर मानों को local memory में spill कर सकता है; अतिरिक्त मेमोरी ट्रैफ़िक प्रदर्शन को प्रभावित कर सकता है।
यहाँ “local” का अर्थ प्रति-thread तार्किक दायरा है, SM के भीतर भौतिक ऑन-चिप स्थान नहीं: local memory वास्तव में डिवाइस मेमोरी में होती है। इसकी पहुँच की लागत access pattern और caching पर निर्भर करती है। [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#local-memory) देखें।
### 3.3 शेयर्ड मेमोरी और बैंक संघर्ष
Shared memory, thread block (और समर्थित कॉन्फ़िगरेशन में cluster) के भीतर डेटा साझा करने और दोबारा उपयोग करने के लिए प्रोग्रामर-प्रबंधित on-chip मेमोरी है। समर्थित GPU में L1 और shared memory एक unified data-cache संसाधन का उपयोग करते हैं; उपलब्ध आवंटन और उनका संतुलन आर्किटेक्चर तथा kernel सेटिंग पर निर्भर करता है।

शेयर्ड मेमोरी की भौतिक संरचना को कई स्वतंत्र मॉड्यूल (आमतौर पर 32) में विभाजित किया जाता है जिसे **मेमोरी बैंक (Memory Banks)** कहा जाता है। सन्निहित 32-बिट पते विभिन्न बैंकों में इंटरलीव्ड (आवंटित) किए जाते हैं।

जब warp के एक्सेस अलग-अलग बैंकों में मैप होते हैं, तो उन्हें bank-conflict serialization के बिना सेवा दी जा सकती है। इसका अर्थ यह नहीं कि पूरा निर्देश एक चक्र में पूरा हो जाता है; व्यवहार एक्सेस चौड़ाई, अनुरोध के आकार और GPU पीढ़ी पर निर्भर करता है।
जब कई थ्रेड एक ही बैंक के अलग-अलग पतों तक पहुँचते हैं, तो एक्सेस क्रमबद्ध हो जाते हैं और बैंक संघर्ष होता है। इसका प्रभाव अनुरोध और एक्सेस पैटर्न पर निर्भर करता है; संघर्ष की डिग्री को कुल एक्सेस समय का निश्चित गुणक नहीं मानना चाहिए। मैट्रिक्स ट्रांसपोज़ जैसे कुछ पैटर्न में पैडिंग संघर्ष घटा सकती है, लेकिन इसकी उपयोगिता वास्तविक पैटर्न और प्रोफाइलिंग से जाँचें।

[CUDA Programming Guide: Shared Memory Access Patterns](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#shared-memory-access-patterns)
## अध्याय 4: टेंसर कोर (Tensor Core) पाइपलाइन की गणना करें

NVIDIA ने Volta architecture के साथ Tensor Cores शुरू किए, ताकि समर्थित matrix multiplication तेज़ हो सके। बाद की GPU पीढ़ियों में समर्थित data types और operations बढ़े। Tensor Cores कई AI और deep-learning workloads में उपयोग होते हैं, लेकिन हर workload उनका उपयोग नहीं करता। [NVIDIA Turing Tuning Guide](https://docs.nvidia.com/cuda/turing-tuning-guide/) देखें।
[NVIDIA Volta Architecture Whitepaper](https://images.nvidia.com/content/volta-architecture/pdf/volta-architecture-whitepaper.pdf)
### 4.1 मैट्रिक्स गुणा-संचय (MMA) का हार्डवेयर कार्यान्वयन
Matrix multiplication (GEMM), neural-network workloads का एक सामान्य building block है; इसमें weight और activation matrices पर होने वाली operations शामिल हैं। Matrix multiply-accumulate को $D = A \times B + C$ लिखा जा सकता है, जहाँ A और B के dimensions compatible हैं, C accumulator matrix है और D परिणाम है।

Tensor Core समर्थित data types और matrix fragments पर matrix multiply-accumulate (MMA) को तेज करने वाला विशेष hardware है। समर्थित आकार और data types architecture तथा API पर निर्भर करते हैं। Tile dimensions का अर्थ यह नहीं कि 4×4 या 16×16 operation एक cycle में पूरा हो जाता है। [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/) देखें।
Tensor Core विशेष parallel hardware से MMA करता है, लेकिन multiplier की संख्या और adder का ढाँचा उत्पाद तथा पीढ़ी के अनुसार बदलता है। MMA accumulator register fragments के रूप में होते हैं, इसलिए यह कहना सही नहीं कि intermediate results कभी registers में नहीं लिखे जाते। विवरण के लिए [NVIDIA PTX ISA](https://docs.nvidia.com/cuda/parallel-thread-execution/) देखें।

### 4.2 मिक्स्ड-प्रेसिजन (Mixed-Precision) का रहस्य
Tensor Core के input formats, MMA operations और accumulator combinations GPU generation तथा instruction/API पर निर्भर करते हैं; सभी GPU में समान विकल्प उपलब्ध नहीं होते।
FP16 और BF16 training में आम formats हैं। BF16 में FP32 जैसा 8-bit exponent और छोटा mantissa होता है, इसलिए इसका dynamic range FP16 से बड़ा है; फिर भी यह vanishing gradients रोकने की गारंटी नहीं देता।
FP8, INT8 और INT4 कुछ generations तथा instructions पर उपलब्ध हैं। कम precision से data volume घट सकता है और theoretical throughput बढ़ सकता है, लेकिन accuracy और वास्तविक speed quantization/scaling, model और kernel पर निर्भर हैं। उदाहरण के लिए, Hopper FP8 Tensor Cores FP8 inputs के साथ FP16 या FP32 accumulation का समर्थन करते हैं ([NVIDIA Hopper Architecture](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)).

## अध्याय 5: CUDA मेमोरी पदानुक्रम और अनुकूलन तकनीक

उच्च compute throughput के लिए data supply भी कुशल होना चाहिए। कुछ workloads में memory bandwidth या latency बाधा बन सकती है, पर optimization लक्ष्य workload पर निर्भर है। Profiling से bottleneck पहचानें ([NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#performance-metrics)).
Tensor Core के input formats, MMA operations और accumulator combinations GPU generation तथा instruction/API पर निर्भर करते हैं; सभी GPU में समान विकल्प उपलब्ध नहीं होते।
FP16 और BF16 training में आम formats हैं। BF16 में FP32 जैसा 8-bit exponent और छोटा mantissa होता है, इसलिए इसका dynamic range FP16 से बड़ा है; फिर भी यह vanishing gradients रोकने की गारंटी नहीं देता।
FP8, INT8 और INT4 कुछ generations तथा instructions पर उपलब्ध हैं। कम precision से data volume घट सकता है और theoretical throughput बढ़ सकता है, लेकिन accuracy और वास्तविक speed quantization/scaling, model और kernel पर निर्भर हैं। उदाहरण के लिए, Hopper FP8 Tensor Cores FP8 inputs के साथ FP16 या FP32 accumulation का समर्थन करते हैं ([NVIDIA Hopper Architecture](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)).
### 5.1 ग्लोबल मेमोरी की कोलेसिंग एक्सेस
Global memory GPU से जुड़ी DRAM होती है, जैसे HBM या GDDR। इसकी क्षमता, बैंडविड्थ और लेटेंसी उत्पाद तथा एक्सेस की स्थितियों के अनुसार बदलती हैं; इसका एक्सेस on-chip memory से अधिक महँगा हो सकता है।

जब कई थ्रेड पास-पास के पतों तक पहुँचते हैं, तो coalescing एक महत्वपूर्ण अनुकूलन है जो मेमोरी लेन-देन घटा सकता है। इसकी उपयोगिता एक्सेस पैटर्न और प्रोफाइलिंग पर निर्भर करती है।
ग्लोबल मेमोरी एक्सेस का coalescing GPU पीढ़ी और access pattern पर निर्भर करता है। NVIDIA की मौजूदा गाइड के अनुसार Compute Capability 6.0 या बाद में aligned array से 32 लगातार 32-bit मान पढ़ने वाला warp चार 32-byte transactions उपयोग करता है। Misalignment या inactive threads से संख्या बदल सकती है; एक transaction की गारंटी नहीं है। [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#coalesced-access-to-global-memory) देखें।

यदि warp के accesses coalesce नहीं होते, तो अधिक memory transactions लग सकते हैं और उपयोगी bandwidth घट सकती है। प्रभाव alignment, access pattern और GPU पीढ़ी पर निर्भर है; कोई निश्चित गिरावट दर नहीं है।

### 5.2 CUDA C++ कोड उदाहरण: मैट्रिक्स ट्रांसपोज़ेशन और शेयर्ड मेमोरी का अनुकूलन

यह shared-memory transpose kernel `TILE_DIM=32`, `BLOCK_ROWS=8`, block dimensions `(32,8)` और grid dimensions `(ceil(width/TILE_DIM), ceil(height/TILE_DIM))` मानता है; host launch code शामिल नहीं है। यह tile के भीतर accesses व्यवस्थित करने का उदाहरण है, speedup की गारंटी नहीं। लक्ष्य matrix आकारों और GPU पर मापें।

```cpp
// शेयर्ड मेमोरी का उपयोग करके अनुकूलित मैट्रिक्स ट्रांसपोज़ कर्नेल
// TILE_DIM = 32, BLOCK_ROWS = 8 पर सेट
constexpr int TILE_DIM = 32;
constexpr int BLOCK_ROWS = 8;
__global__ void transposeSharedOptimized(float *odata, const float *idata, int width, int height) {
    // इस 32-बिट float ट्रांसपोज़ पैटर्न में कॉलम रीड के बैंक संघर्ष से बचने के लिए पंक्ति की चौड़ाई एक तत्व बढ़ाई जाती है
    __shared__ float tile[TILE_DIM][TILE_DIM + 1];

    // इनपुट मैट्रिक्स पर वैश्विक सूचकांक (पढ़ने के लिए)
    int xIndex = blockIdx.x * TILE_DIM + threadIdx.x;
    int yIndex = blockIdx.y * TILE_DIM + threadIdx.y;

    // आउटपुट मैट्रिक्स पर वैश्विक सूचकांक (लिखने के लिए)
    // transposed tile में output indices निकालने के लिए block coordinates बदलें।
    int xIndex_out = blockIdx.y * TILE_DIM + threadIdx.x;
    int yIndex_out = blockIdx.x * TILE_DIM + threadIdx.y;

    // 1. ग्लोबल मेमोरी से शेयर्ड मेमोरी में पढ़ें (कोलेस्ड एक्सेस)
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex < width && (yIndex + j) < height) {
            // थ्रेड्स सन्निहित पतों को पढ़ते हैं
            tile[threadIdx.y + j][threadIdx.x] = idata[(yIndex + j) * width + xIndex];
        }
    }

    // ब्लॉक में सभी थ्रेड्स के पढ़ने के पूरा होने को सिंक्रनाइज़ करें
    __syncthreads();

    // 2. शेयर्ड मेमोरी से ग्लोबल मेमोरी में लिखें (कोलेस्ड एक्सेस)
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex_out < height && (yIndex_out + j) < width) {
            // शेयर्ड मेमोरी से ट्रांसपोज़ किए गए स्थान से पढ़ें।
            // यह इसी टाइल आकार और एक्सेस पैटर्न पर लागू होता है; अन्य पैटर्न में संघर्ष न होने की गारंटी नहीं देता।
            odata[(yIndex_out + j) * height + xIndex_out] = tile[threadIdx.x][threadIdx.y + j];
        }
    }
}
```

इस कोड के 3 मुख्य बिंदु हैं:
**इनपुट पढ़ना**: tile की प्रत्येक पंक्ति में पास-पास की `threadIdx.x` lanes पास-पास के float मान पढ़ती हैं। किनारे वाले tiles में कुछ lanes निष्क्रिय हो सकती हैं; transaction count alignment और layout पर भी निर्भर करता है।
**आउटपुट लिखना**: block coordinates बदलने से output positions `threadIdx.x` के साथ पास-पास हो जाते हैं। किनारे पर कुछ lanes निष्क्रिय हो सकती हैं; वास्तविक transaction count alignment आदि पर निर्भर करता है।
**Shared-memory padding**: `TILE_DIM+1` row stride इस 32-bit float transpose pattern में bank conflicts से बचाता है। यह इसी tile shape और bank mapping के लिए है; किसी भी pattern में conflict न होने की गारंटी नहीं देता।

[NVIDIA CUDA C++ Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/)
### 5.3 कैश पदानुक्रम और विशेष मेमोरी
- **L1/L2 कैश नीति**: PTX कैश ऑपरेटर संकेत हैं और उनका प्रभाव निर्देश पर निर्भर करता है। `.cg` L1 को बायपास करके वैश्विक स्तर (L2 और उससे नीचे) पर कैश करता है, जबकि `.cs` स्ट्रीमिंग या प्राथमिक निष्कासन का संकेत देता है। इससे यह सामान्य नियम नहीं बनता कि एक बार उपयोग किया गया डेटा L2 को बायपास करेगा। NVIDIA के [PTX ISA कैश ऑपरेटर](https://docs.nvidia.com/cuda/parallel-thread-execution/#cache-operators) देखें।
- **Texture/Surface Memory और Constant Memory**: Texture और surface reads, 2D spatial locality के लिए optimized texture cache का उपयोग करते हैं। Cache hit से DRAM bandwidth की मांग घटती है, लेकिन fetch latency आवश्यक रूप से कम नहीं होती। Constant memory warp को तब कुशलता से सेवा दे सकती है जब उसके threads एक ही address पढ़ें; अलग-अलग addresses की requests विभाजित होती हैं और throughput घटा सकती हैं। [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/) देखें।

## अध्याय 6: डीप लर्निंग युग में GPU का भविष्य

सिर्फ एक GPU के प्रदर्शन में सुधार करना ही नहीं, बल्कि संपूर्ण रूप से सिस्टम को स्केल करना वर्तमान कम्प्यूटेशनल विज्ञान की सीमा है।

### 6.1 NVLink और NVSwitch के साथ अल्ट्रा-फास्ट इंटरकनेक्शन
बड़े LLM के weights, activations और KV cache मॉडल, precision, batch size और context length के अनुसार एक GPU की मेमोरी से अधिक हो सकते हैं। Tensor या pipeline parallelism जैसे model parallelism से काम को कई GPU में बाँटा जा सकता है। संचार की मात्रा और आवश्यक bandwidth रणनीति तथा workload पर निर्भर करते हैं; हर configuration में GPU के बीच प्रति सेकंड टेराबाइट डेटा की आवश्यकता नहीं होती।
NVIDIA सिस्टम GPU के बीच संचार के लिए NVLink और NVSwitch का उपयोग करते हैं। आठ-GPU वाले HGX सिस्टम non-blocking संचार देते हैं; H100 पीढ़ी के NVLink Switch System को 256 तक H100 GPUs वाले क्लस्टर के लिए वर्णित किया गया था। यह इंटरकनेक्ट फैब्रिक है, एक GPU नहीं। [NVIDIA HGX NVLink/NVSwitch](https://developer.nvidia.com/blog/nvidia-nvlink-and-nvidia-nvswitch-supercharge-large-language-model-inference/); [H100-generation NVLink Switch System](https://developer.nvidia.com/blog/?p=53977).
### 6.2 ट्रांसफार्मर इंजन और FP8 इकोसिस्टम
Transformer Engine, FP8 क्वांटाइज़ेशन और गणना के लिए स्केलिंग रेसिपी देता है और Hopper Tensor Cores का उपयोग करने वाले FP8 वर्कलोड का समर्थन करता है। रेसिपी में मौजूदा टेंसर मानों पर आधारित तरीके और अधिकतम निरपेक्ष मानों (amax) के इतिहास पर आधारित विलंबित स्केलिंग शामिल हैं। समर्थित फ़ॉर्मैट और सटीकता तथा गति पर प्रभाव रेसिपी, मॉडल और हार्डवेयर पर निर्भर करते हैं; इसलिए सटीकता की गारंटी नहीं है और वास्तविक वर्कलोड पर परिणाम जाँचने चाहिए।

### 6.3 GPU क्लस्टर के स्केलिंग कानून और भविष्य की संभावनाएं
OpenAI द्वारा प्रस्तावित स्केलिंग लॉज़, भाषा मॉडल के लॉस, मॉडल आकार, डेटा आकार और प्रशिक्षण गणना के बीच अनुभवजन्य संबंध बताते हैं। वे यह गारंटी नहीं देते कि केवल पैरामीटर या गणना बढ़ाने से क्षमताएँ असीमित रूप से बेहतर होंगी। GPU क्लस्टर कई अलग-अलग GPU को जोड़ते हैं और वितरित सॉफ़्टवेयर से उनका समन्वय करते हैं; पूरा क्लस्टर सचमुच एक GPU नहीं बन जाता। [OpenAI empirical scaling-law study](https://openai.com/index/scaling-laws-for-neural-language-models/).
ऑप्टिकल इंटरकनेक्ट और co-packaged optics का विकास जारी है; उनका उपयोग और समय उत्पाद तथा सिस्टम डिज़ाइन पर निर्भर करते हैं। HBM GPU से जुड़ी DRAM है, जबकि on-chip caches मेमोरी पदानुक्रम के अलग स्तर पर होते हैं। वास्तविक डिज़ाइन उत्पाद पीढ़ी और workload के अनुसार बदलते हैं। [NVIDIA GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/pdf/GPU-Performance-Background-User-Guide.pdf); [NVIDIA co-packaged optics](https://developer.nvidia.com/blog/how-industry-collaboration-fosters-nvidia-co-packaged-optics/).
## [अतिरिक्त चर्चा] GPU में शेड्यूलिंग और ऑक्यूपेंसी का गणितीय विश्लेषण

आधुनिक उन्नत कम्प्यूटेशनल विज्ञान, आर्टिफिशियल इंटेलिजेंस, डीप लर्निंग और हाई-डेफिनिशन कंप्यूटर ग्राफिक्स का समर्थन करने वाली मुख्य तकनीक ग्राफिक्स कंप्यूटिंग प्रोसेसर (Graphics Processing Unit) है। इस लेख में, हम ग्राफिक्स कंप्यूटिंग प्रोसेसर आर्किटेक्चर और इसके ऊपर चलने वाले समानांतर कंप्यूटिंग बुनियादी ढांचे, CUDA (Compute Unified Device Architecture) के भौतिक और हार्डवेयर पहलुओं में गहराई से जाएंगे। केवल प्रोग्रामिंग सिंटैक्स के बजाय, हम स्ट्रीमिंग मल्टीप्रोसेसर (SM), SIMT निष्पादन मॉडल, वॉर्प शेड्यूलिंग, टेंसर कोर, और मेमोरी पदानुक्रम के दृष्टिकोण से हार्डवेयर को पूरी तरह से विच्छेदित करेंगे कि "इसे इस तरह क्यों डिज़ाइन किया गया है" और "यह कैसे चरम कम्प्यूटेशनल थ्रूपुट प्राप्त करता है"।

$$
\mathrm{Occupancy} = \frac{\text{active warps per SM}}{\text{maximum supported active warps per SM}}
$$

Resident warps की संख्या registers और shared memory जैसे संसाधनों तथा architecture की सीमाओं से बंधी होती है। अधिक occupancy बेहतर प्रदर्शन की गारंटी नहीं देती; latency छिपाने में उसका लाभ workload पर निर्भर करता है। माप और [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#occupancy) से मूल्यांकन करें।
## पूरक अध्याय 1 का परिशिष्ट: सामान्य-उद्देश्य कंप्यूटिंग प्रोसेसर और ग्राफिक्स कंप्यूटिंग प्रोसेसर के डिज़ाइन दर्शन का प्रस्थान बिंदु

### 1.1 कम लेटेंसी की खोज बनाम उच्च थ्रूपुट की खोज
CPU और GPU को अक्सर लेटेंसी और थ्रूपुट के बीच अलग-अलग संतुलन के साथ डिज़ाइन किया जाता है। सामान्य कामों में CPU प्रति-थ्रेड अच्छा प्रदर्शन देने की ओर झुकते हैं, जबकि कई ऑपरेशन समानांतर चल सकें तो GPU उच्च थ्रूपुट का लक्ष्य रखते हैं। ये व्यापक रुझान हैं; वास्तविक डिज़ाइन आर्किटेक्चर, उत्पाद और वर्कलोड के अनुसार बदलता है।

निर्भरताओं और मेमोरी की प्रतीक्षा के प्रभाव को कम करने के लिए CPU ब्रांच प्रेडिक्शन, आउट-ऑफ-ऑर्डर निष्पादन और कैश का उपयोग कर सकते हैं। इन संसाधनों का आकार और कार्यान्वयन उत्पादों के बीच अलग होता है, और केवल इनसे हर काम में बेहतर सिंगल-थ्रेड प्रदर्शन की गारंटी नहीं मिलती।

कई तत्वों पर शेडिंग ऑपरेशन लागू करने जैसे ग्राफ़िक्स वर्कलोड ने ऐतिहासिक रूप से GPU के विकास को आगे बढ़ाने में मदद की। आधुनिक GPU में कैश और कंट्रोल लॉजिक भी होते हैं। डिज़ाइन के उद्देश्यों के अनुसार वे इन संसाधनों और समानांतर निष्पादन संसाधनों के बीच संतुलन बनाते हैं; वे केवल साधारण गणना इकाइयों से नहीं बने होते।
### 1.2 डाई एरिया में कैश, कंट्रोल सर्किट और ALU का आवंटन अनुपात
सिलिकॉन डाई (सेमीकंडक्टर चिप) के सीमित क्षेत्र (ट्रांजिस्टर बजट) को कैसे आवंटित किया जाता है, यह दोनों आर्किटेक्चर के बीच का अंतर निर्धारित करता है।

- **CPU die area allocation**: कैश और control logic का क्षेत्रफल CPU मॉडल के अनुसार बदलता है। यह सामान्य दावा समर्थित नहीं है कि ये संरचनाएँ हर CPU die के आधे से अधिक हिस्से पर रहती हैं।
- **GPU die area allocation**: GPU अपने SM के भीतर parallel execution units को पर्याप्त die area देते हैं, साथ ही cache और control logic भी रखते हैं। हिस्सा उत्पाद और पीढ़ी के अनुसार बदलता है, इसलिए यह सामान्यतः सही नहीं कि die का अधिकांश भाग CUDA cores है। NVIDIA GPU को SM, L2 cache और high-bandwidth DRAM वाली संरचना बताता है ([GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/dl-performance-gpu-background/)).

GPU cache छोड़कर memory latency नहीं छिपाते। वे cache सहित memory hierarchy का उपयोग करते हैं और एक warp की प्रतीक्षा के दौरान दूसरे ready warp की instructions जारी कर सकते हैं। छिपने वाली latency resident ready warps और instruction dependencies पर निर्भर करती है; occupancy अकेले performance तय नहीं करती। [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model) देखें।

## पूरक अध्याय 2 का परिशिष्ट: SIMT निष्पादन मॉडल का सार

### 2.1 SIMD और SIMT के बीच अंतर
समानांतर प्रसंस्करण के वर्गीकरण के रूप में फ्लिन की टैक्सोनॉमी (Flynn's taxonomy) है, और GPU के निष्पादन मॉडल की तुलना अक्सर SIMD (Single Instruction, Multiple Data) से की जाती है। CPU का वेक्टर एक्सटेंशन निर्देश (जैसे AVX) एक शुद्ध SIMD है, और एक निर्देश एक ही समय में कई डेटा (उदाहरण के लिए, 256-बिट रजिस्टर में संग्रहीत 8 32-बिट फ़्लोटिंग-पॉइंट नंबर) को संसाधित करता है। SIMD में, प्रत्येक डेटा तत्व के लिए अलग-अलग शाखाएं (if-else) बनाना बहुत मुश्किल है। [Intel वेक्टराइज़ेशन गाइड](https://www.intel.com/content/www/us/en/docs/opencl-sdk/developer-guide-processor-graphics/2019-4/vectorization-basics-for-intel-architecture.html)

दूसरी ओर, NVIDIA द्वारा वकालत किए गए CUDA निष्पादन मॉडल को **SIMT (Single Instruction, Multiple Threads)** कहा जाता है। SIMT में, कई स्वतंत्र "थ्रेड" एक समूह बनाते हैं (नीचे वर्णित "वॉर्प"), और एक ही निर्देश को साझा और निष्पादित करते हैं। हालाँकि, SIMD के विपरीत, SIMT में प्रत्येक थ्रेड में एक **स्वतंत्र रजिस्टर अवस्था और निर्देश पता काउंटर (प्रोग्रामिंग मॉडल पर)** होता है। यह प्रोग्रामर को कोड लिखने की अनुमति देता है जैसे कि प्रत्येक थ्रेड स्वतंत्र रूप से काम कर रहा हो। यह प्रोग्रामिंग मॉडल का वर्णन है; भौतिक निष्पादन का विवरण GPU आर्किटेक्चर के अनुसार बदल सकता है। [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/01-introduction/programming-model.html)

### 2.2 32 थ्रेड्स की इकाई "वॉर्प (Warp)"
GPU, 32 थ्रेड वाले warps में निष्पादन व्यवस्थित करता है। Warp scheduler तैयार warp चुनता है और उसकी सक्रिय lanes को एक साझा निर्देश जारी करता है। हर lane अपना डेटा संसाधित करती है; भौतिक निष्पादन चौड़ाई और समकालिकता आर्किटेक्चर पर निर्भर करती है।
**Reference:** [NVIDIA CUDA Programming Guide: SIMT execution model](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#simt-execution-model).
### 2.3 वॉर्प डाइवर्जेंस (शाखा बेमेल) का भौतिक जुर्माना

CUDA के SIMT मॉडल में warp की सक्रिय lanes को एक साझा instruction जारी किया जाता है। यदि warp की lanes अलग-अलग branch paths चुनती हैं, तो हर आवश्यक path के instructions उसी path की सक्रिय lanes के साथ चलते हैं और बाकी lanes निष्क्रिय रहती हैं। Compiler conditional branch को predicated instructions में भी बदल सकता है, इसलिए बना हुआ instruction क्रम code और architecture पर निर्भर करता है।

Divergence से lane utilization घट सकता है या चलने वाले instructions बढ़ सकते हैं। इसका प्रभाव path की लंबाई, भाग लेने वाले threads और बने हुए instructions पर निर्भर करता है; 32 संभावित paths होने से पूरा kernel अनिवार्य रूप से 32 गुना धीमा नहीं होता। Optimization से पहले profiling से प्रभाव जाँचें। [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#branching-and-divergence) देखें।

## पूरक अध्याय 3 का परिशिष्ट: स्ट्रीमिंग मल्टीप्रोसेसर (SM) की हार्डवेयर शारीरिक रचना

ग्राफिक्स कंप्यूटिंग प्रोसेसर कई **स्ट्रीमिंग मल्टीप्रोसेसर (SM: Streaming Multiprocessor)** का एक संयोजन है। SM ग्राफिक्स कंप्यूटिंग प्रोसेसर का सच्चा कंप्यूट इंजन है। नवीनतम आर्किटेक्चर (उदा., Hopper H100) में, एक एकल ग्राफिक्स कंप्यूटिंग प्रोसेसर डाई पर 100 से अधिक SM लगे होते हैं। NVIDIA के H100 आर्किटेक्चर श्वेतपत्र में H100 SXM5 के लिए 132 SM और H100 PCIe के लिए 114 SM दिए गए हैं। [NVIDIA H100 GPU Architecture Whitepaper](https://resources.nvidia.com/en-us-hopper-architecture)

### 3.1 SM के भीतर पाइपलाइन विन्यास
SM उप-विभाजनों की संख्या और व्यवस्था GPU आर्किटेक्चर के अनुसार बदलती है। Warp scheduler और dispatch unit, warp instructions को execution units तक जारी करते हैं।

**Reference:** [NVIDIA Inside Pascal](https://developer.nvidia.com/blog/inside-pascal/).

- **वॉर्प शेड्यूलर (Warp Scheduler)**: ऐसा warp चुनता है जिसका अगला instruction चलने के लिए तैयार हो और उसे जारी करता है। Warp का execution context उसके पूरे जीवनकाल में SM पर रहता है, इसलिए warp बदलते समय context को memory में save करने की लागत नहीं होती। दूसरा eligible warp चुनने से प्रतीक्षा छिपाने में मदद मिल सकती है, लेकिन यह eligible warps और instruction dependencies पर निर्भर करता है, इसकी गारंटी नहीं है ([NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/03-advanced/advanced-kernel-programming.html#hardware-multithreading)).
- **डिस्पैच यूनिट (Dispatch Unit)**: निर्धारित वॉर्प्स को निर्देश जारी करता है।
- **CUDA कोर (INT32 / FP32 / FP64 ALU)**: इकाइयां जो वास्तविक पूर्णांक और फ़्लोटिंग-पॉइंट गणना करती हैं।
- **लोड/स्टोर यूनिट (LD/ST Unit)**: मेमोरी को पढ़ने और लिखने के लिए जिम्मेदार।
- **स्पेशल फंक्शन यूनिट (SFU)**: sin, cos, exp, और रेसिप्रोकल जैसे ट्रांसेंडेंटल फंक्शन्स की तेज गणना के लिए समर्पित हार्डवेयर।

Pipeline का विवरण और instruction latency GPU architecture तथा instruction type पर निर्भर करती है। NVIDIA arithmetic throughput को Compute Capability के अनुसार प्रकाशित करता है। दूसरे ready warp से instructions जारी करना latency छिपाने में मदद कर सकता है, लेकिन pipeline हमेशा भरी रहे इसकी गारंटी नहीं है। [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/#throughput-of-native-arithmetic-instructions) देखें।

### 3.2 विशाल रजिस्टर फ़ाइल और रजिस्टर दबाव
हर SM में thread-local मान रखने के लिए register file होता है। इसकी क्षमता GPU आर्किटेक्चर के अनुसार बदलती है और SM पर resident threads के बीच साझा सीमित संसाधन है। कंपाइलर प्रति thread रजिस्टर उपयोग तय करता है, जो एक साथ resident blocks और warps की संख्या को प्रभावित करता है।

Warp का निष्पादन संदर्भ, जिसमें प्रोग्राम काउंटर और रजिस्टर शामिल हैं, warp के पूरे जीवनकाल में SM पर बना रहता है; इसलिए warp बदलने के लिए उस स्थिति को मेमोरी में सहेजकर फिर बहाल करने की आवश्यकता नहीं होती। प्रति थ्रेड अधिक रजिस्टर उपयोग से एक साथ resident warps की संख्या घट सकती है। यदि रजिस्टर मांग उपलब्ध आवंटन से बढ़ जाए, तो कंपाइलर मानों को local memory में spill कर सकता है; अतिरिक्त मेमोरी ट्रैफ़िक प्रदर्शन को प्रभावित कर सकता है।
यहाँ “local” का अर्थ प्रति-thread तार्किक दायरा है, SM के भीतर भौतिक ऑन-चिप स्थान नहीं: local memory वास्तव में डिवाइस मेमोरी में होती है। इसकी पहुँच की लागत access pattern और caching पर निर्भर करती है। [CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#local-memory) देखें।
### 3.3 शेयर्ड मेमोरी और बैंक संघर्ष
Shared memory, thread block (और समर्थित कॉन्फ़िगरेशन में cluster) के भीतर डेटा साझा करने और दोबारा उपयोग करने के लिए प्रोग्रामर-प्रबंधित on-chip मेमोरी है। समर्थित GPU में L1 और shared memory एक unified data-cache संसाधन का उपयोग करते हैं; उपलब्ध आवंटन और उनका संतुलन आर्किटेक्चर तथा kernel सेटिंग पर निर्भर करता है।

शेयर्ड मेमोरी की भौतिक संरचना को कई स्वतंत्र मॉड्यूल (आमतौर पर 32) में विभाजित किया जाता है जिसे **मेमोरी बैंक (Memory Banks)** कहा जाता है। सन्निहित 32-बिट पते विभिन्न बैंकों में इंटरलीव्ड (आवंटित) किए जाते हैं।

जब warp के एक्सेस अलग-अलग बैंकों में मैप होते हैं, तो उन्हें bank-conflict serialization के बिना सेवा दी जा सकती है। इसका अर्थ यह नहीं कि पूरा निर्देश एक चक्र में पूरा हो जाता है; व्यवहार एक्सेस चौड़ाई, अनुरोध के आकार और GPU पीढ़ी पर निर्भर करता है।
जब कई थ्रेड एक ही बैंक के अलग-अलग पतों तक पहुँचते हैं, तो एक्सेस क्रमबद्ध हो जाते हैं और बैंक संघर्ष होता है। इसका प्रभाव अनुरोध और एक्सेस पैटर्न पर निर्भर करता है; संघर्ष की डिग्री को कुल एक्सेस समय का निश्चित गुणक नहीं मानना चाहिए। मैट्रिक्स ट्रांसपोज़ जैसे कुछ पैटर्न में पैडिंग संघर्ष घटा सकती है, लेकिन इसकी उपयोगिता वास्तविक पैटर्न और प्रोफाइलिंग से जाँचें।

[CUDA Programming Guide: Shared Memory Access Patterns](https://docs.nvidia.com/cuda/cuda-programming-guide/02-basics/writing-cuda-kernels.html#shared-memory-access-patterns)
## पूरक अध्याय 4 का परिशिष्ट: टेंसर कोर (Tensor Core) पाइपलाइन की गणना करें

NVIDIA ने Volta architecture के साथ Tensor Cores शुरू किए, ताकि समर्थित matrix multiplication तेज़ हो सके। बाद की GPU पीढ़ियों में समर्थित data types और operations बढ़े। Tensor Cores कई AI और deep-learning workloads में उपयोग होते हैं, लेकिन हर workload उनका उपयोग नहीं करता। [NVIDIA Turing Tuning Guide](https://docs.nvidia.com/cuda/turing-tuning-guide/) देखें।
[NVIDIA Volta Architecture Whitepaper](https://images.nvidia.com/content/volta-architecture/pdf/volta-architecture-whitepaper.pdf)

ैं, लेकिन हर workload उनका उपयोग नहीं करता। [NVIDIA Turing Tuning Guide](https://docs.nvidia.com/cuda/turing-tuning-guide/) देखें।
### 4.1 मैट्रिक्स गुणा-संचय (MMA) का हार्डवेयर कार्यान्वयन
Matrix multiplication (GEMM), neural-network workloads का एक सामान्य building block है; इसमें weight और activation matrices पर होने वाली operations शामिल हैं। Matrix multiply-accumulate को $D = A \times B + C$ लिखा जा सकता है, जहाँ A और B के dimensions compatible हैं, C accumulator matrix है और D परिणाम है।

Tensor Core समर्थित data types और matrix fragments पर matrix multiply-accumulate (MMA) को तेज करने वाला विशेष hardware है। समर्थित आकार और data types architecture तथा API पर निर्भर करते हैं। Tile dimensions का अर्थ यह नहीं कि 4×4 या 16×16 operation एक cycle में पूरा हो जाता है। [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/) देखें।
Tensor Core विशेष parallel hardware से MMA करता है, लेकिन multiplier की संख्या और adder का ढाँचा उत्पाद तथा पीढ़ी के अनुसार बदलता है। MMA accumulator register fragments के रूप में होते हैं, इसलिए यह कहना सही नहीं कि intermediate results कभी registers में नहीं लिखे जाते। विवरण के लिए [NVIDIA PTX ISA](https://docs.nvidia.com/cuda/parallel-thread-execution/) देखें।

### 4.2 मिक्स्ड-प्रेसिजन (Mixed-Precision) का रहस्य
Tensor Core के input formats, MMA operations और accumulator combinations GPU generation तथा instruction/API पर निर्भर करते हैं; सभी GPU में समान विकल्प उपलब्ध नहीं होते।
FP16 और BF16 training में आम formats हैं। BF16 में FP32 जैसा 8-bit exponent और छोटा mantissa होता है, इसलिए इसका dynamic range FP16 से बड़ा है; फिर भी यह vanishing gradients रोकने की गारंटी नहीं देता।
FP8, INT8 और INT4 कुछ generations तथा instructions पर उपलब्ध हैं। कम precision से data volume घट सकता है और theoretical throughput बढ़ सकता है, लेकिन accuracy और वास्तविक speed quantization/scaling, model और kernel पर निर्भर हैं। उदाहरण के लिए, Hopper FP8 Tensor Cores FP8 inputs के साथ FP16 या FP32 accumulation का समर्थन करते हैं ([NVIDIA Hopper Architecture](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)).

## पूरक अध्याय 5 का परिशिष्ट: CUDA मेमोरी पदानुक्रम और अनुकूलन तकनीक

उच्च compute throughput के लिए data supply भी कुशल होना चाहिए। कुछ workloads में memory bandwidth या latency बाधा बन सकती है, पर optimization लक्ष्य workload पर निर्भर है। Profiling से bottleneck पहचानें ([NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#performance-metrics)).

### 5.1 ग्लोबल मेमोरी की कोलेसिंग एक्सेस
Global memory GPU से जुड़ी DRAM होती है, जैसे HBM या GDDR। इसकी क्षमता, बैंडविड्थ और लेटेंसी उत्पाद तथा एक्सेस की स्थितियों के अनुसार बदलती हैं; इसका एक्सेस on-chip memory से अधिक महँगा हो सकता है।

जब कई थ्रेड पास-पास के पतों तक पहुँचते हैं, तो coalescing एक महत्वपूर्ण अनुकूलन है जो मेमोरी लेन-देन घटा सकता है। इसकी उपयोगिता एक्सेस पैटर्न और प्रोफाइलिंग पर निर्भर करती है।
ग्लोबल मेमोरी एक्सेस का coalescing GPU पीढ़ी और access pattern पर निर्भर करता है। NVIDIA की मौजूदा गाइड के अनुसार Compute Capability 6.0 या बाद में aligned array से 32 लगातार 32-bit मान पढ़ने वाला warp चार 32-byte transactions उपयोग करता है। Misalignment या inactive threads से संख्या बदल सकती है; एक transaction की गारंटी नहीं है। [NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#coalesced-access-to-global-memory) देखें।

यदि warp के accesses coalesce नहीं होते, तो अधिक memory transactions लग सकते हैं और उपयोगी bandwidth घट सकती है। प्रभाव alignment, access pattern और GPU पीढ़ी पर निर्भर है; कोई निश्चित गिरावट दर नहीं है।

### 5.2 CUDA C++ कोड उदाहरण: मैट्रिक्स ट्रांसपोज़ेशन और शेयर्ड मेमोरी का अनुकूलन

यह shared-memory transpose kernel `TILE_DIM=32`, `BLOCK_ROWS=8`, block dimensions `(32,8)` और grid dimensions `(ceil(width/TILE_DIM), ceil(height/TILE_DIM))` मानता है; host launch code शामिल नहीं है। यह tile के भीतर accesses व्यवस्थित करने का उदाहरण है, speedup की गारंटी नहीं। लक्ष्य matrix आकारों और GPU पर मापें।

```cpp
// शेयर्ड मेमोरी का उपयोग करके अनुकूलित मैट्रिक्स ट्रांसपोज़ कर्नेल
// TILE_DIM = 32, BLOCK_ROWS = 8 पर सेट
constexpr int TILE_DIM = 32;
constexpr int BLOCK_ROWS = 8;
__global__ void transposeSharedOptimized(float *odata, const float *idata, int width, int height) {
    // इस 32-बिट float ट्रांसपोज़ पैटर्न में कॉलम रीड के बैंक संघर्ष से बचने के लिए पंक्ति की चौड़ाई एक तत्व बढ़ाई जाती है
    __shared__ float tile[TILE_DIM][TILE_DIM + 1];

    // इनपुट मैट्रिक्स पर वैश्विक सूचकांक (पढ़ने के लिए)
    int xIndex = blockIdx.x * TILE_DIM + threadIdx.x;
    int yIndex = blockIdx.y * TILE_DIM + threadIdx.y;

    // आउटपुट मैट्रिक्स पर वैश्विक सूचकांक (लिखने के लिए)
    // transposed tile में output indices निकालने के लिए block coordinates बदलें।
    int xIndex_out = blockIdx.y * TILE_DIM + threadIdx.x;
    int yIndex_out = blockIdx.x * TILE_DIM + threadIdx.y;

    // 1. ग्लोबल मेमोरी से शेयर्ड मेमोरी में पढ़ें (कोलेस्ड एक्सेस)
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex < width && (yIndex + j) < height) {
            // थ्रेड्स सन्निहित पतों को पढ़ते हैं
            tile[threadIdx.y + j][threadIdx.x] = idata[(yIndex + j) * width + xIndex];
        }
    }

    // ब्लॉक में सभी थ्रेड्स के पढ़ने के पूरा होने को सिंक्रनाइज़ करें
    __syncthreads();

    // 2. शेयर्ड मेमोरी से ग्लोबल मेमोरी में लिखें (कोलेस्ड एक्सेस)
    for (int j = 0; j < TILE_DIM; j += BLOCK_ROWS) {
        if (xIndex_out < height && (yIndex_out + j) < width) {
            // शेयर्ड मेमोरी से ट्रांसपोज़ किए गए स्थान से पढ़ें।
            // यह इसी टाइल आकार और एक्सेस पैटर्न पर लागू होता है; अन्य पैटर्न में संघर्ष न होने की गारंटी नहीं देता।
            odata[(yIndex_out + j) * height + xIndex_out] = tile[threadIdx.x][threadIdx.y + j];
        }
    }
}
```

इस कोड के 3 मुख्य बिंदु हैं:
**इनपुट पढ़ना**: tile की प्रत्येक पंक्ति में पास-पास की `threadIdx.x` lanes पास-पास के float मान पढ़ती हैं। किनारे वाले tiles में कुछ lanes निष्क्रिय हो सकती हैं; transaction count alignment और layout पर भी निर्भर करता है।
**आउटपुट लिखना**: block coordinates बदलने से output positions `threadIdx.x` के साथ पास-पास हो जाते हैं। किनारे पर कुछ lanes निष्क्रिय हो सकती हैं; वास्तविक transaction count alignment आदि पर निर्भर करता है।
**Shared-memory padding**: `TILE_DIM+1` row stride इस 32-bit float transpose pattern में bank conflicts से बचाता है। यह इसी tile shape और bank mapping के लिए है; किसी भी pattern में conflict न होने की गारंटी नहीं देता।

[NVIDIA CUDA C++ Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/)
### 5.3 कैश पदानुक्रम और विशेष मेमोरी
- **L1/L2 कैश नीति**: PTX कैश ऑपरेटर संकेत हैं और उनका प्रभाव निर्देश पर निर्भर करता है। `.cg` L1 को बायपास करके वैश्विक स्तर (L2 और उससे नीचे) पर कैश करता है, जबकि `.cs` स्ट्रीमिंग या प्राथमिक निष्कासन का संकेत देता है। इससे यह सामान्य नियम नहीं बनता कि एक बार उपयोग किया गया डेटा L2 को बायपास करेगा। NVIDIA के [PTX ISA कैश ऑपरेटर](https://docs.nvidia.com/cuda/parallel-thread-execution/#cache-operators) देखें।
- **Texture/Surface Memory और Constant Memory**: Texture और surface reads, 2D spatial locality के लिए optimized texture cache का उपयोग करते हैं। Cache hit से DRAM bandwidth की मांग घटती है, लेकिन fetch latency आवश्यक रूप से कम नहीं होती। Constant memory warp को तब कुशलता से सेवा दे सकती है जब उसके threads एक ही address पढ़ें; अलग-अलग addresses की requests विभाजित होती हैं और throughput घटा सकती हैं। [NVIDIA CUDA Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/) देखें।

## पूरक अध्याय 6 का परिशिष्ट: डीप लर्निंग युग में ग्राफिक्स कंप्यूटिंग प्रोसेसर का भविष्य

सिर्फ एक ग्राफिक्स कंप्यूटिंग प्रोसेसर के प्रदर्शन में सुधार करना ही नहीं, बल्कि संपूर्ण रूप से सिस्टम को स्केल करना वर्तमान कम्प्यूटेशनल विज्ञान की सीमा है।

### 6.1 NVLink और NVSwitch के साथ अल्ट्रा-फास्ट इंटरकनेक्शन
बड़े LLM के weights, activations और KV cache मॉडल, precision, batch size और context length के अनुसार एक GPU की मेमोरी से अधिक हो सकते हैं। Tensor या pipeline parallelism जैसे model parallelism से काम को कई GPU में बाँटा जा सकता है। संचार की मात्रा और आवश्यक bandwidth रणनीति तथा workload पर निर्भर करते हैं; हर configuration में GPU के बीच प्रति सेकंड टेराबाइट डेटा की आवश्यकता नहीं होती।
NVIDIA सिस्टम GPU के बीच संचार के लिए NVLink और NVSwitch का उपयोग करते हैं। आठ-GPU वाले HGX सिस्टम non-blocking संचार देते हैं; H100 पीढ़ी के NVLink Switch System को 256 तक H100 GPUs वाले क्लस्टर के लिए वर्णित किया गया था। यह इंटरकनेक्ट फैब्रिक है, एक GPU नहीं। [NVIDIA HGX NVLink/NVSwitch](https://developer.nvidia.com/blog/nvidia-nvlink-and-nvidia-nvswitch-supercharge-large-language-model-inference/); [H100-generation NVLink Switch System](https://developer.nvidia.com/blog/?p=53977).
### 6.2 ट्रांसफार्मर इंजन और FP8 इकोसिस्टम
Transformer Engine, FP8 क्वांटाइज़ेशन और गणना के लिए स्केलिंग रेसिपी देता है और Hopper Tensor Cores का उपयोग करने वाले FP8 वर्कलोड का समर्थन करता है। रेसिपी में मौजूदा टेंसर मानों पर आधारित तरीके और अधिकतम निरपेक्ष मानों (amax) के इतिहास पर आधारित विलंबित स्केलिंग शामिल हैं। समर्थित फ़ॉर्मैट और सटीकता तथा गति पर प्रभाव रेसिपी, मॉडल और हार्डवेयर पर निर्भर करते हैं; इसलिए सटीकता की गारंटी नहीं है और वास्तविक वर्कलोड पर परिणाम जाँचने चाहिए।

### 6.3 ग्राफिक्स कंप्यूटिंग प्रोसेसर क्लस्टर के स्केलिंग कानून और भविष्य की संभावनाएं
OpenAI द्वारा प्रस्तावित स्केलिंग लॉज़, भाषा मॉडल के लॉस, मॉडल आकार, डेटा आकार और प्रशिक्षण गणना के बीच अनुभवजन्य संबंध बताते हैं। वे यह गारंटी नहीं देते कि केवल पैरामीटर या गणना बढ़ाने से क्षमताएँ असीमित रूप से बेहतर होंगी। GPU क्लस्टर कई अलग-अलग GPU को जोड़ते हैं और वितरित सॉफ़्टवेयर से उनका समन्वय करते हैं; पूरा क्लस्टर सचमुच एक GPU नहीं बन जाता। [OpenAI empirical scaling-law study](https://openai.com/index/scaling-laws-for-neural-language-models/).
ऑप्टिकल इंटरकनेक्ट और co-packaged optics का विकास जारी है; उनका उपयोग और समय उत्पाद तथा सिस्टम डिज़ाइन पर निर्भर करते हैं। HBM GPU से जुड़ी DRAM है, जबकि on-chip caches मेमोरी पदानुक्रम के अलग स्तर पर होते हैं। वास्तविक डिज़ाइन उत्पाद पीढ़ी और workload के अनुसार बदलते हैं। [NVIDIA GPU Performance Background](https://docs.nvidia.com/deeplearning/performance/pdf/GPU-Performance-Background-User-Guide.pdf); [NVIDIA co-packaged optics](https://developer.nvidia.com/blog/how-industry-collaboration-fosters-nvidia-co-packaged-optics/).
## शब्दावली (Glossary)

- **SM (Streaming Multiprocessor)**: GPU के भीतर एक प्रमुख execution unit। यह warps को schedule करता है और execution pipelines तथा registers और shared memory जैसे संसाधन रखता है; यह CPU core का एक-से-एक समकक्ष नहीं है।
- **SIMT (Single Instruction, Multiple Threads)**: एक GPU-विशिष्ट निष्पादन मॉडल जिसमें वॉर्प में सभी थ्रेड स्वतंत्र डेटा पर संचालन करते हुए समान निर्देश साझा करते हैं।
- **Warp (वॉर्प)**: 32 थ्रेड्स का एक संग्रह। हार्डवेयर शेड्यूलिंग और निर्देश जारी करने की न्यूनतम इकाई।
- **Warp Divergence (वॉर्प डाइवर्जेंस)**: एक ऐसी घटना जिसमें वॉर्प में थ्रेड्स के बीच शाखा की स्थिति विभाजित हो जाती है, जिससे निष्पादन पथ क्रमबद्ध हो जाता है और थ्रूपुट कम हो जाता है।
- **Tensor Core (टेंसर कोर)**: समर्थित matrix multiply-accumulate (MMA) operations को तेज़ करने वाली execution unit। समर्थित data formats, matrix shapes और performance GPU पीढ़ी तथा API के अनुसार बदलते हैं।
- **Coalesced Access**: हार्डवेयर warp के threads के पास-पास वाले global-memory अनुरोधों को कम memory transactions में समेटता है। transaction का आकार और संख्या GPU पीढ़ी, access pattern और alignment पर निर्भर करते हैं; हमेशा एक ही transaction नहीं होता ([NVIDIA CUDA Best Practices Guide](https://docs.nvidia.com/cuda/cuda-c-best-practices-guide/index.html#coalesced-access-to-global-memory)).
- **Shared Memory (शेयर्ड मेमोरी)**: Thread block (और समर्थित configuration में cluster) के भीतर डेटा साझा और पुनः उपयोग करने के लिए programmer-managed on-chip memory। L1 के साथ इसका resource balance architecture पर निर्भर करता है।
- **Bank Conflict (बैंक संघर्ष)**: शेयर्ड मेमोरी में एक जुर्माना जहां कई थ्रेड एक साथ एक ही बैंक में विभिन्न पतों तक पहुंचते हैं, जिसके परिणामस्वरूप एक्सेस का क्रमिकरण होता है।
- **Occupancy (ऑक्यूपेंसी / अधिभोग)**: Kernel के दौरान SM पर resident warps की संख्या और hardware maximum का अनुपात। अधिक occupancy latency छिपाने में मदद कर सकती है, लेकिन अकेले performance तय नहीं करती।
- **Register Spilling (रजिस्टर स्पिलिंग)**: Register demand या resource constraints के कारण compiler द्वारा thread-local मानों को local memory में रखना। अतिरिक्त memory traffic performance को प्रभावित कर सकता है।

## संदर्भ और अनुशंसित पठन सूची

1. **NVIDIA CUDA C++ Programming Guide**: CUDA execution model, memory और programming features का आधिकारिक संदर्भ। ([CUDA C++ Programming Guide](https://docs.nvidia.com/cuda/cuda-programming-guide/)).2. **NVIDIA Hopper Architecture In-Depth**: Hopper पीढ़ी के SM, Tensor Core, FP8 और Transformer Engine पर NVIDIA की आधिकारिक सामग्री। विवरण पीढ़ी और उत्पाद के अनुसार हैं। ([NVIDIA Hopper Architecture In-Depth](https://developer.nvidia.com/blog/nvidia-hopper-architecture-in-depth/)).
3. **Computer Architecture: A Quantitative Approach (John L. Hennessy, David A. Patterson)**.
4. **Programming Massively Parallel Processors: A Hands-on Approach (David B. Kirk, Wen-mei W. Hwu)**.
5. **Dissecting the NVIDIA Volta GPU Architecture via Microbenchmarking**: microbenchmark और instruction analysis के जरिए Volta microarchitecture का अध्ययन करने वाली शोध रिपोर्ट। निष्कर्ष परीक्षण किए गए Volta configuration तक सीमित हैं और बाद की पीढ़ियों पर सीधे लागू नहीं होते। ([arXiv:1804.06826](https://arxiv.org/abs/1804.06826)).

इस लेख में बताए गए आर्किटेक्चरल ज्ञान का कुछ हिस्सा हार्डवेयर विकसित होने पर पुराना हो सकता है, लेकिन "बैंडविड्थ को अधिकतम करने, समानता निकालने और लेटेंसी को छिपाने" का मौलिक भौतिक सिद्धांत कंप्यूटर विज्ञान की सार्वभौमिक सच्चाई के रूप में बना रहेगा।
