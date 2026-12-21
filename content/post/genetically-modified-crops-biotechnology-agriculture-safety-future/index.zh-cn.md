---
title: "转基因作物与基因编辑科学全书：分子生物学原理、安全性评估、生态影响、国际法规与未来粮食安全"
slug: "genetically-modified-crops-biotechnology-agriculture-safety-future"
date: "2026-10-04T00:00:00+09:00"
lastmod: "2026-10-04T00:00:00+09:00"
author: "Kenji"
description: "关于转基因作物（GMO）与CRISPR-Cas9基因编辑技术的综合学术白皮书。深入解析农杆菌T-DNA转染、Bt晶体蛋白杀虫机理、草甘膦抗性生物化学、实质等同性食品安全评价、生态基因流、全球监管博弈与2050年97亿人口粮食危机解决方案。"
categories: ["biotechnology", "agriculture-science"]
tags: ["gmo", "genetic-engineering", "genome-editing", "crispr-cas9", "food-safety", "sustainable-agriculture", "biosecurity"]
draft: false
eyecatch: "eyecatch.jpg"
image: eyecatch.jpg
---
## 引言：理解植物生物技术的背景

数千年来，人们通过选择、杂交和农业实践不断改变作物。驯化改变了植物性状和遗传变异的频率，但它并非现代意义上有意重写基因组；不同作物和环境中的过程与结果也各不相同。

重组DNA技术以及后来的基因组编辑，为研究和开发性状提供了不同方法。编辑结果取决于目标、工具、细胞修复过程和植株选择。采用靶向方法并不意味着每项改变都完全精确或没有非预期影响。

这些技术涉及生物学机制、具体产品的安全性、环境影响、经济和监管等问题。公众看法也不能只用知识水平来解释。本文将结合证据、适用背景和局限进行讨论，不把所有产品的益处或风险一概而论。

```mermaid
flowchart TD
    BIO["概览"]
    BIO --> M1["分子机制"]
    BIO --> M2["产品安全与环境"]
    BIO --> M3["经济与监管"]
    BIO --> M4["农业与气候"]
    M1 & M2 & M3 & M4 --> S["证据、背景与局限"]
```

---

## 第1章：植物育种与重组DNA技术

### 1.1 驯化、杂交和诱变

自农业开始以来，人们就通过选择来改良作物，目标包括产量、口味和收获便利性。玉米由大刍草驯化而来；转录调控因子 *tga1* 的变化对露出原先被坚硬颖壳包裹的籽粒具有重要作用。但玉米驯化并非由单一基因造成，而是多种遗传变化与持续选择累积的结果。([Wang等，Nature 2005](https://www.nature.com/articles/nature03863))

杂交育种中，育种者让亲本品系交配，再从后代中选择所需性状。F1杂种在某些性状上可能超过亲本，这种杂种优势促进了部分作物的生产力提升。通过杂交转移基因通常受可交配物种和育种材料限制；远缘杂交及胚胎拯救等技术有时可以跨越障碍。目标基因附近的不良区域可能随之转移（连锁拖带），但这并非必然，也没有固定的清除年限。

诱变育种用辐射或化学物质诱发遗传变异，再从育种群体中筛选有用变异。它不会预先指定某个突变；筛选以及必要时的杂交和评估都是流程的一部分。这不等于均匀破坏整个基因组，带有不良变化的植株可以被淘汰。FAO/IAEA数据库记录了参与国报告正式发布的突变品种。([FAO/IAEA突变品种数据库](https://nucleus.iaea.org/Sites/Mvd/SitePages/Home.Aspx))

```mermaid
flowchart TD
 WILD["野生植物"] --> SEL["驯化与选择：收获和籽粒性状"]
 SEL --> CROSS["杂交育种：从相容的育种材料中选择"]
 CROSS --> MUT["诱变育种：从诱导变异中选择"]
 MUT --> RDNA["重组DNA：导入设计的DNA构建体"]
 RDNA --> EDIT["基因组编辑：改变靶位点；结果取决于方法"]
```

### 1.2 重组DNA工具

重组DNA技术使研究者能够在体外连接DNA片段，并构建可在细胞中复制和维持的分子。限制酶识别并切割特定DNA序列；不同酶的识别位点和切割末端各异，也并非都识别回文序列。DNA连接酶以共价键连接DNA末端；所需辅因子因酶而异，可以是ATP或NAD+。质粒和噬菌体可作载体，将DNA带入宿主细胞并使其复制或维持。

1973年，Stanley Cohen、Annie Chang、Herbert Boyer和Robert Helling在体外连接来自不同质粒的限制酶切片段，再将有功能的重组质粒导入大肠杆菌（*E. coli*）。这一实验表明，可以组合不同来源的遗传物质并在细菌中维持；它并不意味着当时已经能按设计精确转移任意单个基因。([Cohen等，PNAS 1973](https://pmc.ncbi.nlm.nih.gov/articles/PMC427208/))

### 1.3 植物细胞DNA导入方法：农杆菌与粒子轰击

将DNA导入植物的代表性方法包括农杆菌介导转化和粒子轰击。可用方法及效率取决于植物种类、品种、组织和实验方案。

#### ① *Agrobacterium tumefaciens* 介导转化

部分农杆菌菌株可将Ti质粒中的T-DNA转入植物细胞，并引起冠瘿病。遗传转化使用去除了致瘤区域的失活菌株和载体，将目标基因置于T-DNA边界之间。*vir*基因产物帮助形成并转运单链T-DNA。T-DNA进入细胞核后可能随机整合到植物基因组；整合机制并非单一简单途径。([Gelvin 2012](https://pmc.ncbi.nlm.nih.gov/articles/PMC3355731/)；[van Kregten等，2016](https://www.nature.com/articles/nplants2016164))

早期研究多集中于双子叶植物，但农杆菌介导的水稻转化于1994年已有报道。此后该方法用于包括单子叶植物在内的多种作物。效率仍取决于品种和实验条件，并非始终高效或低拷贝。([Hiei等，1994](https://onlinelibrary.wiley.com/doi/10.1046/j.1365-313X.1994.6020271.x))

```mermaid
flowchart LR
AGRO["改造后的农杆菌"] --> TDNA["T-DNA形成并转入细胞"]
TDNA --> NUC["进入细胞核并随机整合"]
NUC --> CALLUS["组织培养与再生"]
CALLUS --> SELECT["筛选并评估转化细胞"]
```

#### ② 粒子轰击（基因枪）

这是一种物理方法，将包覆DNA的金或钨等微粒加速送入植物组织。Sanford等人于1987年报告了早期形式。微粒、设备和条件随方案而异，因此不存在普遍适用的单一粒径或压力。整合结果也不一致，可能形成复杂插入结构。该方法还广泛用于质体转化，包括叶绿体。([Sanford等，1987](https://doi.org/10.1080/02726358708904533)；[Ye等，1990](https://pubmed.ncbi.nlm.nih.gov/2103474/))

### 1.4 表达盒
表达盒可包括启动子、编码序列、转录终止/RNA加工区域和筛选标记。密码子优化本身不能保证表达量提高；部分设计可以在后续去除标记，但并非所有品系的通用做法。

---

## 第2章：主要转基因性状的生物化学作用机理

### 2.1 除草剂耐受：草甘膦与草铵膦

耐除草剂作物可在登记的使用条件下耐受特定除草剂，从而简化杂草管理。效果取决于作物、杂草、制剂和施用条件；反复依赖同一作用机制可能选择出抗性杂草。

#### ① 草甘膦耐受

草甘膦抑制EPSPS。该酶属于莽草酸途径，植物和许多微生物利用此途径合成芳香族氨基酸。EPSPS以S3P和PEP为底物。草甘膦结合PEP结合位点：相对于PEP为竞争性抑制，相对于S3P为反竞争性抑制。动物没有莽草酸途径，需从食物获得芳香族氨基酸。([EPSPS结构研究](https://pmc.ncbi.nlm.nih.gov/articles/PMC2665107/))

Roundup Ready等作物表达来自*Agrobacterium* sp. CP4菌株的CP4-EPSPS。该酶对草甘膦不太敏感，能较好维持活性，使作物在登记条件下耐受施药；这并非完全免疫。([CP4-EPSPS研究](https://pmc.ncbi.nlm.nih.gov/articles/PMC6333898/))

```mermaid
flowchart TD
PEP["磷酸烯醇式丙酮酸（PEP）"] & S3P["莽草酸-3-磷酸（S3P）"] --> ENZEPSPS酶
GLY["草甘膦"] -. "结合PEP位点并抑制" .-> ENZ
ENZ -- "受抑制后途径受阻" --> ARO["芳香族氨基酸合成减少"]
CP4["导入的CP4-EPSPS"] -- "对草甘膦较不敏感" --> BYPASS["作物耐受登记条件下的使用"]
```

#### ② 草铵膦耐受

草铵膦与微生物产生的膦丝菌素（PPT）相关，并抑制植物氮同化过程中的谷氨酰胺合成酶（GS），可能导致氨积累、谷氨酰胺减少。([EPA的PAT评估](https://archive.epa.gov/scipoly/sap/meetings/web/pdf/pipinertenvironmentalriskassessment11-18-05.pdf#page=2))

导入的*pat*和*bar*基因编码PAT。PAT利用乙酰辅酶A对PPT进行N-乙酰化，将其转化为不抑制GS的产物。*pat*与*Streptomyces viridochromogenes*有关，*bar*与*S. hygroscopicus*有关。([FAO评估](https://www.fao.org/fileadmin/user_upload/gmfp/docs/A1081-GM-AppR-SD1.pdf#page=10))

### 2.2 抗虫性状：苏云金芽孢杆菌（Bt）Cry晶体蛋白

Bt作物表达源自土壤细菌苏云金芽孢杆菌（*Bacillus thuringiensis*）的杀虫Cry蛋白，可控制敏感的目标害虫。效果取决于作物、害虫压力和当地管理方式，可能减少部分化学杀虫剂的使用；综合害虫管理、抗性管理和非靶标生物影响评估仍不可少。([EPA关于Bt作物与抗性管理](https://www.epa.gov/regulation-biotechnology-under-tsca-and-fifra/insect-resistance-management-bt-plant-incorporated))

对某些Cry蛋白，昆虫摄入的晶体前体会在目标昆虫中肠溶解或加工，活化蛋白随后与细胞表面成分相互作用。一项Cry1Ab研究发现，与类钙黏蛋白受体结合可促进蛋白水解切割和寡聚体前孔形成。成孔只是代表性作用模型之一；不同Cry蛋白和目标物种的受体及具体机制会有差异。中肠功能受损可能影响取食和存活，但不能把反应及发生时间推广到所有Cry蛋白和昆虫。([Cry1Ab原始研究](https://pubmed.ncbi.nlm.nih.gov/11904158/))

不能仅凭“所有蛋白都会被胃酸立即分解”或“非靶标生物完全没有相关受体”等单一说法证明安全。应针对每种作物和性状评估导入蛋白的毒性与致敏性、食品组成、表达量、膳食与环境暴露，以及相关的非靶标影响。([EPA非靶标节肢动物风险评估指南](https://www.epa.gov/sites/default/files/2015-09/documents/tier-based-testing.pdf))

```mermaid
flowchart TD
 INGEST["敏感幼虫取食Bt作物组织"] --> PROCESS["Cry活化因毒素、昆虫和肠道条件而异"]
 PROCESS --> BIND["活化Cry可能与敏感昆虫受体结合"]
 BIND --> MODE["代表性途径：寡聚化并形成膜孔"]
 MODE --> EFFECT["肠道受损可能影响取食和存活"]
 MAMMAL["哺乳动物暴露：按个案评估"]
```

### 2.3 抗病毒病与生物强化
- **Rainbow和SunUp番木瓜**表达PRSV外壳蛋白基因，对夏威夷的多个PRSV分离株表现出抗性；序列依赖的转录后基因沉默参与其中，但这不代表对所有毒株完全免疫。
- **黄金大米**旨在让胚乳产生β-胡萝卜素（维生素A原）。早期品系与Golden Rice 2使用的*psy*来源不同，*crtI*来自细菌。食品安全评估并不能单独证明它会降低某一人群的维生素A缺乏；效果还取决于摄入量和生物利用度。

参考资料: [Primary PRSV study](https://www.microbiologyresearch.org/content/journal/jgv/10.1099/0022-1317-82-11-2827); [PRSV review](https://pmc.ncbi.nlm.nih.gov/articles/PMC6640413/).

### 2.4 营养强化：黄金大米

维生素A缺乏是非洲和东南亚部分地区的公共卫生问题。精米胚乳几乎不含β-胡萝卜素，这种类胡萝卜素可作为维生素A原。世界卫生组织估计，每年有25万至50万名缺乏维生素A的儿童失明。([世界卫生组织](https://www.who.int/data/nutrition/nlis/info/vitamin-a-deficiency))

黄金大米旨在使水稻胚乳产生β-胡萝卜素。早期品系使用水仙的 *psy* 和细菌 *Pantoea ananatis*（旧称 *Erwinia uredovora*）的 *crtI*。黄金大米2使用玉米来源的 *psy* 增加类胡萝卜素。CrtI推动从八氢番茄红素向番茄红素转化；水稻自身的酶随后可将番茄红素转成β-胡萝卜素。([早期研究](https://pubmed.ncbi.nlm.nih.gov/11880581/)，[黄金大米2研究](https://www.nature.com/articles/nbt1082))

人体会将β-胡萝卜素转化为维生素A，但可利用量受加工和饮食影响。加拿大卫生部没有评价GR2E能否降低目标人群的缺乏。因此它是潜在营养来源，并非已证实的治疗方法，也不保证每份提供固定数量。([GR2E评估](https://www.canada.ca/en/health-canada/services/food-nutrition/genetically-modified-foods-other-novel-foods/approved-products/golden-rice-gr2e.html))

```mermaid
flowchart LR
GGPP["牻牛儿基牻牛儿基二磷酸（GGPP）"] -- "psy" --> PHY["八氢番茄红素"]
PHY -- "crtI" --> LYCO["番茄红素"]
LYCO -- "水稻酶" --> BETA["β-胡萝卜素"]
BETA --> VITA["维生素A；可利用量受饮食影响"]
```

### 2.5 抗旱玉米 MON 87460
商业化的 MON 87460（DroughtGard）玉米表达土壤细菌 *Bacillus subtilis* 来源的 *cspB* 基因。CSPB 是一种可结合 RNA 的冷休克蛋白，预计能在胁迫下帮助稳定 RNA、维持细胞功能；但该作物抗旱的详细机制尚未完全确定。([加拿大食品检验局评估](https://inspection.canada.ca/en/plant-varieties/plants-novel-traits/approved-under-review/decision-documents/dd2010-82))

2009—2011年的田间试验中，水分受限时其平均籽粒产量比常规对照高6%。这一差异与吐丝期附近叶片生长和耗水较少，以及果穗生长、籽粒数变化有关。水分充足时没有观察到一致差异。开花、灌浆等敏感阶段缺水时，MON 87460仍可能减产；现有结果不能证明其始终维持光合作用或完全避免干旱损害。([田间生理与产量研究](https://pubmed.ncbi.nlm.nih.gov/25210866/))

---

## 第3章：传统转基因（GMO）与CRISPR基因编辑的本质区别

## 第3章：靶向基因组编辑
### 3.1 定向改变

“传统GMO”和“基因组编辑”不是两个整齐划一、彼此排斥的类别。这里区分导入DNA的典型转化方法与利用靶向核酸酶改变选定序列的方法。转化过程中，DNA插入位置和拷贝数可能无法完全控制，因此要对获得的品系进行筛选和表征。基因组编辑虽瞄准特定区域，修复结果却各不相同；靶外变化和靶位点的大幅改变也可能需要评估。([EFSA对基因组编辑植物的评估](https://www.efsa.europa.eu/en/news/existing-guidance-appropriate-assessment-genome-editing-plants))

| 比较项 | 导入DNA的典型转化 | 靶向基因组编辑示例 |
| :--- | :--- | :--- |
| **改造设计** | 通过导入DNA增加序列或性状；插入位置可能难以控制，具体取决于方法。 | 用核酸酶等工具改变选定区域。SDN-1/2/3在修复模板和DNA插入方式上不同。 |
| **外源DNA** | 导入的DNA常会留在最终品系中；也可能使用有性相容供体进行顺式基因转移。 | 有些方法不使用外源DNA，但递送方式和后续育种会影响残留情况。必须检查最终品系。 |
| **变异性质** | 插入位点、拷贝数和表达量可能因品系而异，应逐个表征。 | 某些编辑属于自然变异或传统育种也可能产生的类型，但具体突变及其生物学效应并不会因此自动相同。 |
| **检测与来源** | 已知的导入序列或插入连接处往往可以检测。 | 仅凭小变异的序列有时无法判断其产生方式。能否检测与能否判定来源是不同问题；记录和验证也很重要。 |

定点编辑不代表每种结果都完全可预测，也不代表该方法自动保证安全。评估应考虑最终产品及其预期用途。

### 3.2 ZFN、TALEN与CRISPR-Cas
ZFN和TALEN用蛋白质识别靶点，CRISPR-Cas使用引导RNA。常用SpCas9通常需要NGG等PAM；其他Cas的要求不同。


这些核酸酶会切割选定的DNA位点，随后由细胞修复机制产生变化。每种应用都应评估设计、递送、效率和非预期变化；特异性并非总能保证。2012年的研究将细菌CRISPR系统中的Cas9展示为可由RNA编程的DNA切割酶。
参考资料: [Jinek et al. (2012)](https://pubmed.ncbi.nlm.nih.gov/22745249/).

### 3.3 SDN类别与监管

SDN分类用于说明靶向核酸酶编辑的设计方式，但不一定与各司法辖区的法律分类一一对应。

| 类别 | 修复模板 | 典型结果 | 说明 |
| :--- | :--- | :--- | :--- |
| **SDN-1** | 无 | 切口修复可能产生小片段插入或缺失。 | 变化大小不一；应确认递送用DNA是否留在最终品系中。 |
| **SDN-2** | 短模板 | 按模板引导的小幅序列改变。 | 应检查模板类型和最终序列。 |
| **SDN-3** | 较大的DNA片段 | 在选定位点插入DNA序列。 | 根据序列来源和设计，结果可能属于顺式基因或转基因。 |

监管因司法辖区、最终产品、残留DNA和预期用途而异。欧盟于2026年6月17日通过针对靶向诱变和顺式基因转移植物的规则；该规则于2026年7月16日生效，并将从2028年7月17日起适用。在此之前，现行GMO规则继续有效，实施细则仍在准备中。([欧盟委员会：法规](https://food.ec.europa.eu/plants/new-genomic-techniques/legislation-plants_en))

日本公布基因组编辑食品的申报信息，包括高GABA番茄和可食部分增加的真鲷。申报或测得的成分变化本身并不能证明健康益处。([日本厚生劳动省清单](https://www.mhlw.go.jp/stf/seisakunitsuite/bunya/kenkou_iryou/shokuhin/bio/genomed/newpage_00010.html))

### 3.4 碱基编辑与先导编辑
碱基编辑通常在不刻意造成双链断裂的情况下实现C→T或A→G变化；单链切口、编辑窗口内的邻近碱基变化及脱靶效应仍可能发生。先导编辑结合Cas9切口酶、逆转录酶和pegRNA，可尝试引入替换、插入或缺失，但效率和副产物会随生物种类与靶点而变。

参考资料: [Komor et al. (2016)](https://www.nature.com/articles/nature17946); [Anzalone et al. (2019)](https://pmc.ncbi.nlm.nih.gov/articles/PMC6907074/); [Plant prime-editing review](https://academic.oup.com/jxb/article/75/17/5344/7609109).

### 3.5 案例与限制
日本公布了高GABA番茄以及生长或可食部分性状经过编辑的鱼类申报信息；成分增加本身不能证明临床健康获益。2016年，USDA-APHIS认为一项具体申请中描述的抗褐变蘑菇不受该机构当时执行的植物害虫法规管辖；这不是全球性的安全批准。降低某些过敏原的研究不等于食品无过敏原或对所有患者安全；乳糜泻也不同于普通小麦过敏。

参考资料: [USDA-APHIS response](https://www.aphis.usda.gov/sites/default/files/15-321-01_air_response_signed.pdf#page=1).

## 第4章：全球种植格局与农业经济影响
ISAAA称，2024年有31个国家种植了20多种生物技术/转基因作物；美国报告的种植面积最大，为7,990万公顷。该数字属于特定统计序列，不能与定义或作物范围不同的估算值直接比较。([ISAAA Brief 57](https://isaaa.org/resources/publications/briefs/57/)；[ISAAA 2024年摘要](https://www.isaaa.org/kc/cropbiotechupdate/article/default.asp?ID=21764))

PG Economics估算，1996—2020年农户收入累计增加2,613亿美元，其中72%归因于产量/生产增加，28%归因于成本降低。同一时期，报告估算农药有效成分用量比建模的常规作物情景少7.486亿公斤（7.2%），EIQ低17.3%。这些是依赖该报告方法和假设的估算，并非所有地区都实测到的普遍效果。免耕并非GM体系专有，土壤与碳排结果也取决于地点和管理方式。([PG Economics报告](https://pgeconomics.co.uk/pdf/Globalimpactbiotechcropsfinalreportoctober2022.pdf)；[经同行评审的农药使用分析](https://pmc.ncbi.nlm.nih.gov/articles/PMC9578716/))

种子市场集中度因作物、国家、年份和市场定义而异。收获种子能否再次播种取决于国家法律、品种或专利保护及购买条款，不能将其概括为适用于所有农户和GM种子的统一禁令。([OECD](https://www.oecd.org/en/publications/concentration-in-seed-markets_9789264308367-en.html)；[UPOV常见问题](https://www.upov.int/en/plant-variety-protection/learn/faqs/))

---

## 第5章：人体健康安全性评估与科学共识
**实质等同性**：对每种食品逐案评估，与适当的常规对照品比较，并同时考虑预期和非预期变化。比较本身不等于自动保证无风险。
**毒性与致敏性评估**：所需数据和补充试验取决于具体产品和性状。致敏性评估综合多种证据；序列检索或胃蛋白酶消化试验都不能单独预测过敏，也不存在“必须在两分钟内完全分解”的通用标准。
**如何理解证据**：美国国家科学院等机构2016年报告未发现当时上市的转基因作物与常规作物在人类健康风险方面存在差异的有力证据，同时承认细微或长期影响难以检测。WHO强调逐种评估，不能把结论概括到所有转基因食品。
- **如何理解两项常被引用的研究**：英国皇家学会认为，普斯陶伊的转基因马铃薯研究在方法上存在缺陷，不能据此得出结论；塞拉利尼论文则于2013年因数据无法得出定论、论文结论不可靠而被撤稿。这不等于认定存在造假，也不能据此概括所有转基因食品。

---

## 第6章：生态环境与生物安全综合评估
- **卡塔赫纳生物安全议定书**：事先知情同意程序通常适用于拟在进口方环境中有意释放的LMO首次有意越境转移。直接用作食品/饲料、加工、过境和封闭使用另有规定或例外。
- **非靶标生物**：美国评估认为，在所研究条件下，某些Bt玉米事件花粉对帝王蝶种群的风险较低或可忽略。这并不适用于所有事件、昆虫和地区。
- **基因流动**：杂交取决于作物、可交配近缘种和当地条件。已有油菜逸生植株及杂交的记录；发生频率与生态后果应分别评估。隔离要求因地而异。
- **抗性治理**：反复使用作用机制相近的除草剂可能选择出抗性杂草。非Bt庇护区在特定假设下可延缓害虫抗性，但不能保证永久阻止；面积和要求随性状、害虫及地区而变。

## 第7章：监管制度比较

### 4.1 ISAAA采用情况指标

ISAAA的2024年报告及摘要指出，2024年有20多种生物技术/转基因作物在31个国家种植。美国报告的面积最大，为7,990万公顷。这是特定2024年报告系列中的数值，不能与采用不同定义或作物范围的估算直接比较。下文列出的2019年面积和作物占比属于历史数据，不代表当前采用率。([ISAAA Brief 57](https://isaaa.org/resources/publications/briefs/57/)，[2024年按作物和国家汇总](https://www.isaaa.org/kc/cropbiotechupdate/article/default.asp?ID=21764))

### 4.2 主要种植国

ISAAA的2024年摘要将巴西、阿根廷、印度和加拿大列在美国之后，作为主要种植国。比较种植面积、作物构成和采用比例时，应注明年份和数据系列。某一年的排名不能证明某种性状对一国农业必不可少，也不能说明其政策动机。把欧洲视为单一模式，会掩盖各国、作物和获批用途之间的差异。([ISAAA 2024年摘要](https://www.isaaa.org/kc/cropbiotechupdate/article/default.asp?ID=21764))

### 4.3 农业生产率、经济效益与免耕评估

PG Economics报告估算，1996—2020年农户收入累计增加2,613亿美元，其中72%归因于产量和生产增加（包括南美复种大豆），28%归因于成本下降。与模型中的常规作物情景相比，报告还估算有效成分使用量累计减少7.486亿千克（7.2%），EIQ降低17.3%。这些是依据该报告方法和假设得出的估算，不是普遍实测效果或独立共识数据。([PG Economics报告](https://pgeconomics.co.uk/pdf/Globalimpactbiotechcropsfinalreportoctober2022.pdf)，[同行评审的农药使用分析](https://pmc.ncbi.nlm.nih.gov/articles/PMC9578716/))

耐除草剂作物可能影响杂草管理和耕作选择，但采用保护性耕作或免耕也取决于作物、地区、农场管理和杂草压力。免耕并非GM体系专有；土壤碳和温室气体结果也受土壤、气候和管理方式影响。

### 4.4 农业企业集中与种子自主权

讨论种子和性状市场集中度时，应说明作物、国家、年份，以及是否把农户留种纳入市场。OECD于2018年发布的分析主要采用2016年数据，发现集中度因作物和国家而异，GM性状市场有时比种子市场更集中。该分析不能支持“目前四家公司控制全球大部分种子和农药”这一统一说法。([OECD](https://www.oecd.org/en/publications/concentration-in-seed-markets_9789264308367-en.html))

收获后的种子能否再次播种，取决于国家法律、品种权或专利范围、购买合同和作物。UPOV允许成员国在一定条件下自行设置农户留种例外，并非适用于所有农户或GM种子的统一规则。美国最高法院曾就未经许可繁殖专利种子的个案作出裁决。种子价格、选择、地方品种和农户自主权都是重要政策议题，但采用GM作物本身并不意味着所有农户每年都必须向同一家公司购买种子和农药。([UPOV常见问题](https://www.upov.int/en/plant-variety-protection/learn/faqs/)，[美国判决](https://www.govinfo.gov/content/pkg/USREPORTS-569/pdf/USREPORTS-569-278.pdf))

### 5.1 实质等同性与逐案评估

Codex指南将重组DNA植物来源食品与适当的传统对照食品比较，并考察预期和非预期变化。比较是安全评估的起点；食品相似并不自动意味着安全，也不能证明风险为零。毒性、潜在致敏性、营养重要成分以及导入遗传物质的稳定性等，都要依据具体产品的数据评估。([Codex植物食品指南](https://www.who.int/docs/default-source/food-safety/food-genetically-modified/cxg-045e.pdf)，[世界卫生组织说明](https://www.who.int/news-room/questions-and-answers/item/FAQ-genetically-modified-foods))

### 5.2 毒性、致敏性与成分评估

需要哪些证据和补充试验，取决于导入性状、预期食用方式及已有知识。并非所有GM食品都必须接受同一套急性毒性试验，也不存在类似药物研发的统一试验流程。

新表达蛋白的潜在致敏性要综合多方面证据评估，包括来源生物、与已知过敏原的相似性，以及消化性和热稳定性等。序列检索和胃蛋白酶消化试验只是线索，不能单独决定是否致敏。也没有要求所有蛋白都必须在pH 1.2下两分钟内完全降解的通用标准。必要时还会比较营养成分及作物特有的有毒或抗营养化合物。([Codex指南](https://www.who.int/docs/default-source/food-safety/food-genetically-modified/cxg-045e.pdf))

### 5.3 如何解读科学证据

美国国家科学院等机构的2016年报告没有发现可靠证据表明，当时上市的转基因作物与传统育种作物在人类健康风险上存在差异；报告同时承认，微小或长期影响可能难以检出。世界卫生组织指出，目前上市的GM食品经过了安全评估，但每种食品仍应逐案评估。这些结论不能被解读为对所有作物和性状的无条件安全保证。([美国国家科学院2016年报告](https://www.nationalacademies.org/news/genetically-engineered-crops-experiences-and-prospects-new-report)，[世界卫生组织](https://www.who.int/news-room/questions-and-answers/item/FAQ-genetically-modified-foods))

### 5.4 普斯陶伊和塞拉利尼研究能说明什么、不能说明什么

这两项研究常出现在GM食品安全讨论中，应区分结果与局限：
- **普斯陶伊的GM马铃薯研究：**大鼠喂养结果于1999年以研究通讯形式发表于《柳叶刀》。英国皇家学会指出设计、实施和分析存在多项问题，认为不应据此得出结论，也未发现测试马铃薯造成不良影响的有力证据。一项动物、产品、基因和转化方法的研究不能推广到所有GM食品。该评估没有证明论文被撤稿，也没有证明蛋白质不足是结果的唯一解释。([英国皇家学会](https://royalsociety.org/-/media/policy/publications/1999/10092.pdf#page=1)，[PubMed](https://pubmed.ncbi.nlm.nih.gov/10533866/))
- **塞拉利尼的NK603玉米研究：**2012年论文报告，接受NK603玉米和/或Roundup的大鼠出现肿瘤和死亡。期刊于2013年撤稿，编辑认为数据不足以得出结论、论文结论不可靠。EFSA指出，各处理组样本量太小，无法对长期致癌性或死亡率作结论。这些批评并不证明肿瘤由GM玉米导致，也不等于认定研究造假。([撤稿通知](https://www.prnewswire.com/news-releases/elsevier-announces-article-retraction-from-journal-food-and-chemical-toxicology-233754901.html)，[EFSA评估](https://www.efsa.europa.eu/en/press/news/121128))

### 6.1《卡塔赫纳议定书》与生物多样性

《卡塔赫纳议定书》为处理改性活生物体（LMO）跨境移动对生物多样性的潜在影响提供国际框架。对于拟有意引入进口缔约方环境的LMO，事先知情同意程序通常适用于首次有意跨境转移之前。直接用作食物或饲料、加工、过境或封闭使用的LMO适用不同规定或例外。国内种植和进口管控取决于作物、用途和国家规则。([第7条](https://www.cbd.int/biosafety/articles.shtml?a=cpb-07)，[常见问题](https://bch.cbd.int/protocol/cpb_faq.shtml))

```mermaid
flowchart TD
BIO["环境风险评估的主要问题"]
BIO --> NT["对非目标生物的影响及实际暴露"]
BIO --> GF["花粉/种子导致的基因流动与杂交可能性"]
BIO --> RES["管理条件下杂草和害虫抗性的演化"]
NT --> MON["Bt玉米花粉：按性状和地区评估"]
GF --> ISO["共存措施：依据作物和当地条件制定"]
RES --> REF["避难所及其他抗性管理措施"]
```

### 6.2 非目标昆虫：Bt玉米花粉与帝王蝶

1999年的实验室研究报告称，帝王蝶幼虫食用沾有Bt玉米花粉的马利筋后受到影响，促使研究者进一步评估非目标生物风险。此后的美国研究发现，不同Bt事件的花粉毒素含量和毒性不同，暴露量与时间也因地点而异。美国针对主要商业事件的评估认为，在所研究条件下种群层面风险较低或可忽略。这并不表示Bt花粉对所有昆虫都无害，或所有作物和地区都没有风险。([EPA](https://www3.epa.gov/pesticides/chem_search/reg_actions/pip/regofbtcrops.htm)，[美国国家科学院评估](https://www.nationalacademies.org/read/10258/chapter/7))

Bt作物在一些生产体系中可减少广谱杀虫剂使用。其对非目标生物和生物多样性的影响取决于作物、目标害虫、地区、栖息地和替代防治方式，不能据此断言所有农场的生物多样性都会一致改善。

### 6.3 基因流动与杂交

花粉或种子是否导致基因流动及其影响大小，取决于作物生物学、是否存在可杂交的野生近缘种、当地生态以及种植和运输方式。若当地没有可杂交的野生近缘种，就不会向这类野生种发生基因流动；但与同种作物非GM品种的花粉杂交、种子混杂仍是不同的可能性。大豆需要结合区域情况，因为野生近缘种 *Glycine soja* 分布于包括日本在内的东亚部分地区。

油菜（*Brassica napus*）可与其他栽培油菜及部分野生近缘种杂交；运输中洒落的种子也可能长成逸生植株。基因流动频率与除草剂耐受性状建立后的生态影响是两个问题。隔离距离和共存措施因作物、地区、用途及国家规定而异，并不存在适用于所有种植的统一法定距离。([USDA-APHIS油菜评估](https://www.aphis.usda.gov/sites/default/files/17_32101p_dea.pdf#page=74))

### 6.4 抗除草剂杂草与Bt抗性管理

#### ① 抗除草剂杂草

反复依赖同一种除草剂或有限的作用机制，可能选择出抗性杂草。在种植耐草甘膦作物的地区已发现抗草甘膦杂草；帕尔默苋中，EPSPS基因拷贝数增加是已确认的抗性机制之一。抗性受杂草管理和选择压力影响，并非由作物性状单独决定。仅依靠叠加多种除草剂耐受性状并不能阻止抗性；综合管理可结合不同作用机制的药剂、轮作、覆盖作物和机械防除。([美国国家科学院2016年报告](https://www.nationalacademies.org/read/23395/chapter/7))

#### ② Bt抗性与避难所

非Bt避难所可提供敏感害虫，与Bt田中的抗性个体交配，从而减缓抗性扩散。简化的高剂量/避难所模型假设抗性罕见且为隐性、Bt能充分控制杂合个体，并且避难所敏感个体会与抗性幸存者交配；若这些假设、害虫或性状不同，结果也会不同。

避难所面积、位置和作物构成取决于目标害虫、Bt性状和当地规定。美国EPA现行要求因作物和性状而异，例如5%、10%、20%或50%。避难所不能永久保证阻止抗性；其作用还依赖合理设计、遵守要求和监测。([EPA现行要求](https://www.epa.gov/regulation-biotechnology-under-tsca-and-fifra/insect-resistance-management-bt-plant-incorporated)，[EPA文件](https://www.epa.gov/sites/default/files/2018-07/documents/position_paper_07132018.pdf))

### 7.1 美国：各机构按法定职责监管
1986年建立的联邦协调框架按照产品用途和各机构的法定权限分配监管职责。USDA-APHIS依据植物保护法管理可能危害植物健康的部分基因改造生物。FDA主要负责食品和饲料安全；其新品种咨询是自愿的，并不存在适用于所有新品种的一般性FDA上市前审批。EPA依据农药法规监管植物内生保护物质（PIP），例如某些Bt蛋白。因此，把美国整个制度简单概括为“产品导向”并不准确。

联邦法院于2024年12月2日撤销了USDA的2020年SECURE规则。APHIS于2025年恢复许可及相关程序。因此，不应把已撤销的规则称为现行法规，也不应称其普遍豁免所有SDN-1作物。

### 7.2 欧盟：现行转基因法规与2026年NGT法规
欧盟转基因法规（包括指令2001/18/EC）也考虑生物体的获得方式。欧盟法院2018年裁定，较新的诱变技术所得生物通常适用转基因法规；传统上已使用且安全记录悠久的技术属于例外。

欧盟法规2026/1388于2026年7月16日生效，并将自2028年7月17日起适用。在此之前，范围内通过定向诱变和顺式基因技术获得的植物及其食品、饲料仍适用现行转基因法规。新法规为某些NGT植物设立不同类别，并不表示所有SDN-1植物现在都已豁免。

### 7.3 日本：环境、食品和标签分别判断
根据日本《卡塔赫纳法》，基因编辑生物的监管分类部分取决于编辑后是否仍含有在生物体外加工的核酸。没有此类残留核酸的生物被归为不属于该法所称活体改性生物的范围。农业和环境领域的主管部门会向开发者索取资料、审查后公开；这不等于法律要求所有基因编辑生物都必须统一事前申报。

按照日本现行食品卫生程序，开发者须在申报前与消费者厅进行事前咨询；经判断需要申报的产品必须在上市前申报。属于重组DNA技术范围的食品需要进行安全性审查。标签制度另行处理：被归为不属于重组DNA技术的基因编辑食品不属于强制转基因标签范围，企业额外提供信息则属自愿。

法规可能变化，具体产品应查阅主管部门最新说明。来源：[APHIS和SECURE](https://www.aphis.usda.gov/biotechnology/court-vacatur-2020-biotechnology-regulations)、[FDA](https://www.fda.gov/food/food-new-plant-varieties/programs-food-new-plant-varieties)、[EPA](https://www.epa.gov/regulation-biotechnology-under-tsca-and-fifra/overview-plant-incorporated-protectants)、[欧盟委员会](https://food.ec.europa.eu/plants/new-genomic-techniques/legislation-plants_en)、[日本农林水产省](https://www.maff.go.jp/j/syouan/nouan/carta/tetuduki/nbt_tetuzuki.html)和[日本消费者厅](https://www.caa.go.jp/policies/policy/standards_evaluation/bio/genome_edited_food/), [CAA genome-editing food labeling](https://www.caa.go.jp/policies/policy/food_labeling/quality/genome/assets/food_labeling_cms201_240401_03.pdf)。

---

参考资料: [USDA-APHIS regulations](https://www.aphis.usda.gov/web/biotechnology/regulations).

## 第8章：消费者心理、标签与科学传播

### 8.1 风险认知并非只由概率决定
人们还会考虑后果严重性、能否自主选择和控制、熟悉程度、对机构的信任，以及利益与负担如何分配。风险认知研究描述这些因素，并不能证明有顾虑的人普遍不理性或带有偏见。讨论转基因食品时，应把具体作物、性状和用途的安全证据，与信任、伦理和农业政策问题区分开来。

### 8.2 带有立场的措辞与“非转基因”声明
“Frankenfood”等贬义词可能把复杂技术简化成怪物或不自然的联想。各方都不应无证据地揣测对方动机，或指控机构、企业行为不当。“非转基因”声明表示产品符合某项标签或验证标准及其涵盖原料；仅凭该声明，不能证明产品比可比食品更安全。

### 8.3 日本的自愿标签
日本自愿转基因标签规则于2023年4月1日修订。对于大豆、玉米及其加工食品，若将非故意混入控制在5%以内，可以标示进行了适当的分别生产流通管理。“非转基因”声明还需要分流记录及科学验证，以确认所涉及的大豆或玉米未含转基因作物。5%规则并非对所有其他作物一概适用。

### 8.4 带着背景传播科学
知识会影响态度，但不会单独决定态度；社会和制度背景也很重要。沟通应允许提问，并说明证据、局限、不确定性、益处和监管作用，而不能假设单向提供信息就会消除所有顾虑。“反弹效应”不是普遍规律：纠错实验在一般条件下没有发现人们更加依赖错误信息；在刻意引发对纠错内容怀疑时，结果则不一致。

来源：[风险认知](https://doi.org/10.1126/science.3563507)、[风险与情感](https://doi.org/10.1111/j.0272-4332.2004.00433.x)、[知识与态度](https://doi.org/10.1177/0963662504042690)、[纠错实验](https://pmc.ncbi.nlm.nih.gov/articles/PMC10317933/)及[日本转基因标签规则](https://www.caa.go.jp/policies/policy/food_labeling/quality/genetically_modified/)。

---

## 第9章：气候、粮食安全与作物研究

### 9.1 人口与粮食需求预测
联合国预计2050年世界人口约为97亿。FAO在2017年的预测估计，为满足需求，2050年的食品、饲料和生物燃料产量需比2012年高约50%。数字会随基准年份和衡量指标变化，并非普遍适用的最低产量目标。

### 9.2 气候对作物的影响
IPCC评估认为气候变化已影响作物生产，高温、干旱等极端事件会增加产量风险。影响取决于作物、地区、生育阶段、水土条件及适应措施。单一温度阈值无法描述所有作物开花期的热害，也不应把盐渍化导致固定比例灌溉土地无法耕作的说法一概推广。

### 9.3 C4水稻：目标与研究阶段
研究者正尝试把与C4光合作用相关的生化途径和叶片结构引入水稻等C3作物。C4 Rice项目提出的增产和节水数据属于目标或预测，并非完整C4水稻已普遍实现的结果。项目已报告部分代谢和结构原型；稳定组合相关性状并在田间验证农艺收益仍是挑战。

### 9.4 氮肥与生物固氮
氨生产约占全球终端能源消费的2%，也是矿物氮肥的基础。氮管理不当还会影响气候和水质。研究正探索把豆科植物—根瘤菌共生机制用于谷物，以及利用固氮微生物；这些方法尚未让谷物摆脱肥料。微生物产品的效果取决于作物、土壤、气候、管理和试验设计。

### 9.5 适应干旱与盐害
气孔、根系和离子运输等性状正在育种和基因工程研究中探索。耐受性取决于环境和生育阶段，也可能与产量或生长存在权衡。单个基因不会自动使作物“抗旱”或适合海水灌溉；仍需评估田间表现和环境影响。

来源：[联合国人口预测](https://www.un.org/en/desa/world-population-reach-8-billion-15-november-2022)、[FAO](https://www.fao.org/3/i6583e/i6583e.pdf)、[IPCC](https://www.ipcc.ch/report/ar6/wg2/chapter/chapter-5/)、[C4水稻项目目标](https://c4rice.com/project-goal/)、[项目动态](https://c4rice.com/our-news/)和[IEA氨技术报告](https://www.iea.org/reports/ammonia-technology-roadmap/executive-summary)。

---

## 第10章：基因组编辑与分子农业研究

### 10.1 野生植物的从头驯化
研究者使用CRISPR编辑野生番茄中多个与驯化有关的基因位点，尝试加入栽培性状，同时保留部分有用的野生特征。2018年的两项研究报告了果实大小、数量和植株形态等性状的变化；在所测试的材料中，部分编辑后代还保留了抗病性或耐盐性。这些结果证明了研究思路的可行性，并不表示一代之内就培育出了可与现代番茄相当的商业品种。产量、品质和稳定性仍需通过后续育种与田间试验评估。

### 10.2 分子农业：在植物中生产蛋白质
分子农业利用植物或植物细胞生产药用或食品蛋白质。这是一种可能的生产平台，但并不必然比现有方法更快或更便宜。蛋白纯化、生产一致性、安全性和有效性评估、监管审批及规模化仍是挑战。

加拿大于2022年批准了Covifenz，这是一种利用植物生产的类病毒颗粒制成的COVID-19疫苗；应申办方请求，该许可于2023年3月撤销。能在植物中生产与产品能够持续供应和使用是两个不同问题。植物生产的抗体和食品蛋白也需要针对具体产品进行评估。

来源：[野生番茄从头驯化研究（Zsögön等，2018）](https://www.nature.com/articles/nbt.4272)、[野生番茄基因组编辑研究（Li等，2018）](https://www.nature.com/articles/nbt.4273)及[加拿大卫生部：Covifenz许可状态](https://covid-vaccine.canada.ca/covifenz/product-details)。
---

## 结语：以科学理性护航人类与地球共生

植物生物技术提供了研究和开发某些性状的方法，这些性状可能难以通过其他育种方式实现。不过，最终性状与效益取决于作物、目标性状、环境和种植条件。因此，应结合具体产品特征及其预期用途评估安全性和环境影响，并在投入使用后持续关注。粮食安全、气候与可持续发展问题需要综合运用植物育种、农业实践、公平获取和生态系统保护等措施。
