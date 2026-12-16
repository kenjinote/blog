---
title: "بطل تنسيق الحاويات: بنية Kubernetes (K8s)"
description: "لماذا لم يكن Docker وحده كافيًا؟ شرح متعمق لفلسفة تصميم Kubernetes التي نشأت من Borg الخاص بـ Google، وهيكل Control Plane و Worker Node، وأهمية الـ Pod."
date: 2026-09-27T19:06:00+09:00
slug: container-orchestration-kubernetes-k8s
categories: ["software-development", "cloud"]
tags: ["tech", "kubernetes", "docker", "cloud-native", "infrastructure"]
image: eyecatch.jpg
---

## مقدمة: لماذا لا تكفي "الحاويات" وحدها؟

في تطوير البرمجيات الحديثة، أصبحت تقنية الحاويات التي يمثلها Docker أمرًا لا غنى عنه. من خلال تجميع التطبيق وتبعياته في صورة واحدة، تحل الحاويات المشكلة القديمة المتمثلة في "أنه يعمل في بيئة التطوير ولكن لا يعمل في بيئة الإنتاج"، مما يوفر "قابلية نقل" (Portability) هائلة.

ومع ذلك، مع نمو الأنظمة واعتماد بنية الخدمات المصغرة (Microservices)، تبرز الحاجة إلى تشغيل وإدارة المئات أو الآلاف من الحاويات. هنا نواجه تحديات إدارة المجموعات (Clusters) التالية:

- **الجدولة (Scheduling)**: على أي مضيف (خادم) يجب وضع كل حاوية؟ كيف يتم استيعاب توفر الموارد (وحدة المعالجة المركزية، الذاكرة)؟
- **الإصلاح الذاتي (Self-healing)**: عندما تتعطل حاوية أو مضيف، هل يمكن إعادة تشغيل الحاوية تلقائيًا على مضيف آخر؟
- **التوسع (Scaling)**: هل يمكن زيادة أو تقليل عدد الحاويات على الفور استجابة لتقلبات حركة المرور؟
- **اكتشاف الخدمات وموازنة التحميل (Service Discovery and Load Balancing)**: كيف يتم توزيع حركة المرور بشكل مناسب عبر مجموعة من الحاويات التي تتغير عناوين IP الخاصة بها ديناميكيًا؟
- **إدارة الأسرار والتكوين (Secrets and Configuration Management)**: كيف يمكن تمرير المعلومات الحساسة مثل كلمات المرور ومفاتيح واجهة برمجة التطبيقات (API keys)، وملفات التكوين الخاصة بالبيئة، بأمان ومرونة إلى الحاويات؟

يصعب على Docker وحده (أو docker-compose على مضيف واحد) تلبية هذه المتطلبات المتقدمة التي تمتد عبر مضيفين متعددين. وهنا ظهر مفهوم "تنسيق الحاويات" (Container Orchestration)، وأصبح **Kubernetes (K8s)** هو المعيار الفعلي لذلك.

---

## أصول Kubernetes: نظام "Borg" الداخلي لشركة Google

تأثر Kubernetes بالخبرة المكتسبة من Borg، نظام Google الداخلي لإدارة العناقيد، وصدر كمشروع مفتوح المصدر عام 2014. وهو ليس نسخة Borg المنشورة ولا إعادة تنفيذ بسيطة لها. لا نذكر هنا رقم «مليارات الحاويات أسبوعياً» المتداول، لأن نطاقه وطريقة احتسابه غير محددين بوضوح.

تُعد خبرة تشغيل Borg وOmega جزءاً من خلفية تطوير Kubernetes. وفي Kubernetes، يعلن المستخدمون الحالة المطلوبة عبر كائنات API، وتواصل وحدات التحكم تقريب الحالة المرصودة منها.

### فلسفة تصميم واجهة برمجة التطبيقات التعريفية (الحالة المرغوبة Desired State)

كانت إدارة البنية التحتية التقليدية (مثل سكربتات الصدفة Shell Scripts) تتبع نهجًا **حتميًا (Imperative)**: "افعل أ، ثم افعل ب، ثم افعل ج". في المقابل، يتبنى Kubernetes نهجًا **تعريفيًا (Declarative)**.

يحدد المسؤولون "كيف ينبغي أن تكون الحالة النهائية (الحالة المرغوبة Desired State)" كملف بيان (Manifest) بتنسيق YAML ويرسلونه إلى Kubernetes. على سبيل المثال، يقومون فقط بالتصريح: "أريد أن تعمل 3 حاويات من خادم الويب هذا في جميع الأوقات".

داخليًا، يراقب Kubernetes باستمرار الحالة الحالية (Current State). إذا كانت تختلف عن الحالة المرغوبة (Desired State)، فإنه يتخذ إجراءات ذاتية لمواءمتهما. هذه هي "حلقة التسوية". على سبيل المثال، إذا توقفت حاوية واحدة بسبب فشل في العقدة (Node)، فسيستنتج Kubernetes تلقائيًا: "هناك 2 حاليًا، والمرغوب هو 3. لذلك سأقوم بتشغيل واحدة جديدة".

---

## نظرة عامة على بنية Kubernetes

يتكون Kubernetes بشكل أساسي من جزأين رئيسيين: **Control Plane (مستوى التحكم)** و **Worker Node (عقدة العامل)**.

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

### Control Plane: دماغ المجموعة (Cluster)

مستوى التحكم (Control Plane) هو مجموعة من المكونات التي تدير التحكم في المجموعة (Cluster) بأكملها. وعادة ما تتكون من عدة خوادم لضمان التوافر العالي.

#### 1. kube-apiserver
يوفّر هذا المكوّن واجهة Kubernetes البرمجية. تستخدم kubectl ومكوّنات العنقود طلبات API لقراءة كائنات العنقود وتغييرها. ويتولى API Server المصادقة والتفويض والتحقق من الطلبات، ثم يحفظ بيانات API في etcd.

#### 2. etcd
مخزن متسق وعالي التوافر من نوع المفتاح والقيمة للبيانات الدائمة الخاصة بواجهة Kubernetes البرمجية. لا تُشفّر بيانات Secret في etcd افتراضياً؛ فعّل التشفير أثناء التخزين، وطبّق RBAC بأقل صلاحيات، واحمِ نسخ etcd الاحتياطية.

#### 3. kube-scheduler
يراقب kube-scheduler وحدات Pod التي لم تُعيّن لها عقدة بعد. ويستبعد العقد غير المناسبة وفق طلبات الموارد وقيود التوزيع، ثم يقيّم المرشحين المؤهلين ويختار أحدهم. ولا يضمن اختيار عقدة «مثلى» بالمعنى الرياضي.

#### 4. kube-controller-manager
يشغّل kube-controller-manager عدة وحدات تحكم، منها Node Controller وReplicaSet Controller وEndpointSlice Controller الذي يحدّث بيانات نقاط نهاية Service وPod. تستخدم وحدات التحكم API Server لتقريب الحالة المرصودة من الحالة المطلوبة.

### Worker Node: بيئة تنفيذ أعباء العمل

عقد العامل (Worker Nodes) هي الخوادم التي تعمل عليها حاويات التطبيق (Pods) فعليًا.

#### 1. kubelet
وكيل يعمل على كل عقدة ويوفّق بين مواصفات Pod والحاويات التي تعمل فعلياً عليها. يستخدم CRI للتواصل مع بيئة التشغيل ويرسل حالة العقدة وPod إلى API Server. كما ينفذ الفحوصات: قد يؤدي فشل فحص liveness إلى إعادة تشغيل الحاوية، أما فشل readiness فيزيلها من وجهات حركة Service.

#### 2. kube-proxy
يدير kube-proxy قواعد على كل عقدة لتوجيه حركة المرور إلى عناوين Service الافتراضية نحو نقاط النهاية المناسبة، ويمكنه استخدام iptables أو nftables. ليس مطلوباً في كل عنقود؛ إذ يمكن لتطبيق شبكي مكافئ أن يحل محله. أُهمل وضع IPVS في Kubernetes 1.35.

#### 3. Container Runtime
يتواصل kubelet عبر Container Runtime Interface (CRI) مع بيئة تشغيل مثل containerd أو CRI-O لتشغيل حاويات Pod. أزيل dockershim المضمّن في Kubernetes في الإصدار 1.24. وعند استخدام Docker Engine كبيئة تشغيل، يُعدّ المحوّل المتوافق مع CRI والمسمى cri-dockerd أحد الخيارات.

---

## أصغر وحدة في Kubernetes: أهمية "Pod"

في Kubernetes، لا يتم نشر الحاويات بشكل مباشر. بدلاً من ذلك، يتم استخدام مفهوم **Pod**. الـ Pod هو أصغر وحدة نشر في Kubernetes.

لماذا تم تقديم مفهوم الـ Pod بدلاً من التعامل مع الحاويات بشكل مباشر؟
السبب هو "تشغيل عمليات متعددة ومترابطة ارتباطًا وثيقًا في نفس البيئة".

يمكن أن يحتوي Pod واحد على حاوية واحدة أو أكثر. تشترك مجموعة الحاويات الموجودة داخل نفس الـ Pod فيما يلي:
- **مساحة اسم الشبكة (Network Namespace)**: نفس عنوان IP ومساحة المنافذ (يمكنها التواصل مع بعضها البعض عبر localhost).
- **وحدات التخزين (Storage Volumes)**: يمكن لحاويات Pod مشاركة البيانات إذا عُرّفت وحدة تخزين في مواصفات Pod ورُكّبت في كل حاوية تحتاج إليها. لا تُركّب وحدات التخزين تلقائياً في جميع الحاويات.

### نمط العربة الجانبية (Sidecar Pattern)

أكبر فائدة جلبها مفهوم الـ Pod هي تحقيق أنماط تصميم الحاويات مثل **نمط العربة الجانبية (Sidecar Pattern)**.
بدون إجراء تغييرات على حاوية التطبيق الرئيسية، يمكنك إرفاق "حاوية جانبية" داخل نفس الـ Pod لأداء أدوار مساعدة (مثل إعادة توجيه السجلات، وتشفير حركة المرور أو الوكيل، ومزامنة البيانات).

في نمط sidecar ضمن Service Mesh، يمكن إضافة وكيل مثل Envoy إلى Pod لإدارة حركة المرور أو توفير TLS متبادل دون تغيير رمز التطبيق. لا تتطلب كل شبكات Service Mesh استخدام sidecar؛ فهناك تصميمات لا تستخدمه.

---

## الوثائق الرسمية

- [بنية Kubernetes](https://kubernetes.io/docs/concepts/architecture/)
- [وحدات التحكم](https://kubernetes.io/docs/concepts/architecture/controller/)
- [Pods](https://kubernetes.io/docs/concepts/workloads/pods/)
- [بيئات تشغيل الحاويات](https://kubernetes.io/docs/setup/production-environment/container-runtimes/)
- [أفضل ممارسات Secret](https://kubernetes.io/docs/concepts/security/secrets-good-practices/)
- [Services والوكلاء](https://kubernetes.io/docs/reference/networking/virtual-ips/)
- [Borg وKubernetes](https://kubernetes.io/blog/2015/04/borg-predecessor-to-kubernetes/)

## الخلاصة: تجريد البنية التحتية والنظام البيئي


Kubernetes منصة لإدارة أعباء العمل المعبأة في حاويات بطريقة تعريفية. قد تساعد واجهته المشتركة على نقل أعباء العمل بين البيئات، لكنها لا تزيل اختلافات التخزين والشبكات والهوية والتشغيل. وتعتمد قابلية النقل أيضاً على ميزات المزوّد وتصميم النظام.
تشكل أدوات مثل Helm وArgo CD أو Flux وPrometheus نظاماً بيئياً واسعاً. ويتطلب Kubernetes وقتاً للتعلم وكلفة تشغيلية، لذا ينبغي تقييم ملاءمته لحجم العمل واحتياجاته.
