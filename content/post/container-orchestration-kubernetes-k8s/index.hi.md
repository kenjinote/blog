---
title: "कंटेनर ऑर्केस्ट्रेशन का विजेता: Kubernetes (K8s) आर्किटेक्चर"
description: "अकेला Docker पर्याप्त क्यों नहीं था? Google के Borg से उत्पन्न Kubernetes की डिज़ाइन फिलॉसफी, Control Plane और Worker Node की संरचना, और Pod के महत्व पर गहराई से चर्चा।"
date: 2026-09-27T19:06:00+09:00
slug: container-orchestration-kubernetes-k8s
categories: ["software-development", "cloud"]
tags: ["tech", "kubernetes", "docker", "cloud-native", "infrastructure"]
image: eyecatch.jpg
---

## परिचय: केवल 'कंटेनर' पर्याप्त क्यों नहीं हैं?

कंटेनर एप्लिकेशन और उसकी निर्भरताओं को एक इमेज में पैक करते हैं, जिससे निष्पादन परिवेश को दोहराना आसान हो सकता है। वे होस्ट kernel या बाहरी सेवाओं जैसे अंतर समाप्त नहीं करते और development तथा production में समान व्यवहार की गारंटी नहीं देते।

हालाँकि, जैसे-जैसे सिस्टम बढ़ते हैं और माइक्रोसर्विसेज आर्किटेक्चर को अपनाया जाता है, सैकड़ों या हजारों कंटेनरों को संचालित और प्रबंधित करने की आवश्यकता उत्पन्न होती है। यहीं हम निम्नलिखित क्लस्टर प्रबंधन चुनौतियों का सामना करते हैं:

- **शेड्यूलिंग (Scheduling)**: कौन सा कंटेनर किस होस्ट (सर्वर) पर रखा जाना चाहिए? संसाधनों (CPU, मेमोरी) की उपलब्धता कैसे ट्रैक करें?
- **स्व-उपचार (Self-healing)**: यदि कोई कंटेनर या होस्ट डाउन हो जाता है, तो क्या कंटेनर स्वचालित रूप से किसी अन्य होस्ट पर पुनरारंभ किया जा सकता है?
- **स्केलिंग (Scaling)**: क्या ट्रैफ़िक में वृद्धि या कमी के अनुसार कंटेनरों की संख्या को तुरंत बढ़ाया या घटाया जा सकता है?
- **सर्विस डिस्कवरी और लोड बैलेंसिंग (Service Discovery and Load Balancing)**: आप उन कंटेनरों के बीच ट्रैफ़िक को ठीक से कैसे वितरित करते हैं जिनके IP पते गतिशील रूप से बदलते हैं?
- **सीक्रेट्स और कॉन्फ़िगरेशन प्रबंधन (Secrets and Configuration Management)**: पासवर्ड और API कुंजियों जैसी संवेदनशील जानकारी, साथ ही पर्यावरण-विशिष्ट कॉन्फ़िगरेशन फ़ाइलों को कंटेनरों में सुरक्षित और लचीले ढंग से कैसे पास करें?

अकेले Docker (या एकल होस्ट पर docker-compose) का उपयोग करके कई होस्ट्स पर फैले इन उन्नत आवश्यकताओं को पूरा करना मुश्किल है। यहीं 'कंटेनर ऑर्केस्ट्रेशन' की अवधारणा सामने आई, और **Kubernetes (K8s)** इसका वास्तविक मानक (de facto standard) बन गया।

---

## Kubernetes की उत्पत्ति: Google का आंतरिक सिस्टम 'Borg'

Kubernetes, Google के आंतरिक क्लस्टर प्रबंधक Borg से मिले अनुभव से प्रभावित था और 2014 में ओपन-सोर्स परियोजना के रूप में जारी हुआ। यह Borg को सार्वजनिक करना या उसका साधारण पुनःनिर्माण नहीं है। “हर सप्ताह अरबों कंटेनर” वाला अक्सर दोहराया जाने वाला आँकड़ा यहाँ नहीं दिया गया है, क्योंकि उसका दायरा और गिनने का तरीका स्पष्ट नहीं है।

Borg और Omega के संचालन से मिला अनुभव Kubernetes की पृष्ठभूमि का एक हिस्सा है। Kubernetes में उपयोगकर्ता API objects के जरिए इच्छित स्थिति घोषित करते हैं और controllers देखी गई स्थिति को लगातार उसके करीब लाते हैं।

### डिक्लेरेटिव API (Desired State) की डिज़ाइन फिलॉसफी

पारंपरिक बुनियादी ढांचा प्रबंधन (जैसे शेल स्क्रिप्ट) का दृष्टिकोण **आदेशात्मक (Imperative)** था, जिसमें कहा जाता था 'A करो, फिर B करो, फिर C करो'। दूसरी ओर, Kubernetes एक **घोषणात्मक (Declarative)** दृष्टिकोण अपनाता है।

प्रशासक परिभाषित करते हैं कि 'अंतिम वांछित स्थिति क्या होनी चाहिए (Desired State)' एक YAML प्रारूप मैनिफेस्ट फ़ाइल के रूप में और इसे Kubernetes को सबमिट करते हैं। उदाहरण के लिए, वे बस यह घोषणा करते हैं, 'मैं चाहता हूँ कि इस वेब सर्वर के 3 कंटेनर हमेशा चल रहे हों'।

Kubernetes के अंदर, यह लगातार वर्तमान स्थिति (Current State) की निगरानी करता है, और यदि यह वांछित स्थिति से भिन्न होता है, तो यह स्वायत्तता से दोनों से मेल खाने के लिए कार्रवाई करता है। यही 'रेकन्सिलेशन लूप' है। भले ही नोड विफलता के कारण एक कंटेनर बंद हो जाए, Kubernetes स्वचालित रूप से निर्णय लेगा: 'वर्तमान में 2 हैं, 3 वांछित हैं। इसलिए, मैं एक नया शुरू करूंगा।'

---

## Kubernetes आर्किटेक्चर का अवलोकन

Kubernetes मोटे तौर पर दो मुख्य भागों से बना है: **Control Plane (कंट्रोल प्लेन)** और **Worker Node (वर्कर नोड)**।

```mermaid
graph TD
    subgraph Control_Plane ["Control Plane"]
        API["kube-apiserver"]
        ETCD["etcd (API data store)"]
        SCHED["kube-scheduler"]
        CM["kube-controller-manager"]
        API -- "Read/Write API data" --> ETCD
        API -- "Watch" --> SCHED
        API -- "Watch" --> CM
    end

    subgraph Worker_Node_1 ["Worker Node 1"]
        KLET1["kubelet"]
        CRI1["CRI runtime"]
        PROXY1["kube-proxy or network equivalent"]
        POD1["Pod"]
        API -- "Pod spec / status" --> KLET1
        KLET1 -- "CRI" --> CRI1
        CRI1 --> POD1
        API -- "Service / EndpointSlice state" --> PROXY1
    end

    subgraph Worker_Node_2 ["Worker Node 2"]
        KLET2["kubelet"]
        CRI2["CRI runtime"]
        PROXY2["kube-proxy or network equivalent"]
        POD2["Pod"]
        API -- "Pod spec / status" --> KLET2
        KLET2 -- "CRI" --> CRI2
        CRI2 --> POD2
        API -- "Service / EndpointSlice state" --> PROXY2
    end
```

### Control Plane: क्लस्टर का मस्तिष्क

Control Plane में वे घटक होते हैं जो क्लस्टर API स्थिति उपलब्ध कराते और संग्रहीत करते हैं तथा control loops के जरिए workloads का समन्वय करते हैं। छोटे या सीखने के क्लस्टर में एक Control Plane node हो सकता है; high availability के लिए ये घटक कई nodes में वितरित किए जा सकते हैं।

#### 1. kube-apiserver
यह घटक Kubernetes API उपलब्ध कराता है। kubectl और क्लस्टर के घटक API अनुरोधों से क्लस्टर ऑब्जेक्ट पढ़ते और बदलते हैं। API Server अनुरोधों का प्रमाणीकरण, प्राधिकरण और सत्यापन करता है तथा API डेटा को etcd में स्थायी रूप से रखता है।

#### 2. etcd
Kubernetes API के स्थायी डेटा के लिए एक सुसंगत और उच्च-उपलब्धता वाला key-value store। Secret का डेटा डिफ़ॉल्ट रूप से etcd में एन्क्रिप्ट नहीं होता; at-rest encryption चालू करें, न्यूनतम-अधिकार वाला RBAC लागू करें और etcd बैकअप सुरक्षित रखें।

#### 3. kube-scheduler
kube-scheduler उन Pods पर नज़र रखता है जिन्हें अभी कोई node नहीं दिया गया है। संसाधन अनुरोधों और placement constraints के आधार पर वह nodes छाँटता है, उपयुक्त उम्मीदवारों का मूल्यांकन करता है और एक चुनता है। वह गणितीय अर्थ में “सर्वोत्तम” node की गारंटी नहीं देता।

#### 4. kube-controller-manager
kube-controller-manager कई controllers चलाता है। उदाहरणों में Node Controller, ReplicaSet Controller और EndpointSlice Controller शामिल हैं, जो Service और Pod के endpoint डेटा को अद्यतन रखता है। Controllers API Server के माध्यम से देखी गई स्थिति को इच्छित स्थिति के करीब लाते हैं।

### Worker Node: वर्कलोड निष्पादन का वातावरण

Worker Node वह सर्वर है जहां वास्तविक एप्लिकेशन के कंटेनर (Pods) चलते हैं।

#### 1. kubelet
हर node पर मौजूद एजेंट Pod विनिर्देशों और वहाँ वास्तव में चल रहे containers का मिलान करता है। यह runtime से CRI के जरिए संवाद करता और node व Pod की स्थिति API Server को बताता है। यह probes भी चलाता है: liveness probe विफल होने पर container फिर शुरू हो सकता है; readiness probe विफल होने पर उसे Service ट्रैफ़िक से हटा दिया जाता है।

#### 2. kube-proxy
kube-proxy हर node पर ऐसे नियमों का प्रबंधन करता है जो Service के virtual IP ट्रैफ़िक को उचित endpoints तक भेजते हैं; यह iptables या nftables का उपयोग कर सकता है। हर cluster में इसकी आवश्यकता नहीं होती: समान कार्यक्षमता वाला network implementation इसे बदल सकता है। Kubernetes 1.35 में IPVS mode को deprecated किया गया।

#### 3. Container Runtime
kubelet, Container Runtime Interface (CRI) के माध्यम से containerd या CRI-O जैसे runtime से बात करके Pod के containers चलाता है। Kubernetes में शामिल dockershim को v1.24 में हटा दिया गया था। Docker Engine को runtime के रूप में चलाने के लिए CRI-संगत adapter cri-dockerd एक विकल्प है।

---

## Kubernetes की सबसे छोटी इकाई: 'Pod' का महत्व

Kubernetes में, कंटेनरों को सीधे तैनात नहीं किया जाता है। इसके बजाय, **Pod (पॉड)** की अवधारणा का उपयोग किया जाता है। Pod, Kubernetes में तैनाती की सबसे छोटी इकाई है।

कंटेनरों को सीधे संभालने के बजाय Pod की अवधारणा क्यों पेश की गई?
ऐसा इसलिए है ताकि 'मजबूती से जुड़ी कई प्रक्रियाओं को एक ही वातावरण में चलाया जा सके'।

एक Pod में एक या अधिक कंटेनर हो सकते हैं। एक ही Pod के भीतर के कंटेनर निम्नलिखित साझा करते हैं:
- **Network Namespace**: समान IP पता और पोर्ट स्पेस (localhost का उपयोग करके एक दूसरे के साथ संवाद कर सकते हैं)
- **Storage Volumes**: Pod के containers डेटा साझा कर सकते हैं, यदि Pod specification में Volume परिभाषित हो और उसे हर आवश्यक container में mount किया जाए। Volumes अपने-आप हर container में mount नहीं होते।

### साइडकार पैटर्न (Sidecar Pattern)

Pod की अवधारणा द्वारा लाया गया सबसे बड़ा लाभ कंटेनर डिज़ाइन पैटर्न, जैसे **साइडकार पैटर्न** की प्राप्ति है।
आप मुख्य एप्लिकेशन कंटेनर को बदले बिना एक ही Pod में सहायक भूमिका (जैसे लॉग फ़ॉरवर्डिंग, ट्रैफ़िक एन्क्रिप्शन या प्रॉक्सींग, डेटा सिंक्रोनाइज़ेशन) करने वाले 'साइडकार कंटेनर' संलग्न कर सकते हैं।

Service mesh के sidecar मोड में Envoy जैसा proxy Pods में जोड़ा जा सकता है, जिससे application code बदले बिना ट्रैफ़िक प्रबंधन या mutual TLS मिलता है। हर service mesh में sidecar जरूरी नहीं; sidecar-विहीन डिज़ाइन भी मौजूद हैं।

---

## आधिकारिक दस्तावेज़

- [Kubernetes आर्किटेक्चर](https://kubernetes.io/docs/concepts/architecture/)
- [Controllers](https://kubernetes.io/docs/concepts/architecture/controller/)
- [Pods](https://kubernetes.io/docs/concepts/workloads/pods/)
- [Container runtimes](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [Secrets के लिए अच्छी प्रथाएँ](https://kubernetes.io/docs/concepts/security/secrets-good-practices/)
- [Services और proxies](https://kubernetes.io/docs/reference/networking/virtual-ips/)
- [Borg और Kubernetes](https://kubernetes.io/blog/2015/04/borg-predecessor-to-kubernetes/)

## निष्कर्ष: इन्फ्रास्ट्रक्चर एब्स्ट्रैक्शन और इकोसिस्टम


Kubernetes containerized workloads को declarative तरीके से प्रबंधित करने का platform है। इसका साझा API अलग-अलग environments में workload ले जाने में मदद कर सकता है, लेकिन storage, networking, identity या operations के अंतर मिटाता नहीं है। Portability provider-specific सुविधाओं और system design पर भी निर्भर करती है।
Helm, Argo CD या Flux, और Prometheus जैसे tools बड़ा ecosystem बनाते हैं। Kubernetes सीखने और चलाने की लागत भी लाता है; इसलिए workload के आकार और जरूरतों के अनुसार इसका मूल्यांकन करें।
