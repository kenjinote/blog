---
title: "Ciencia de los cultivos transgénicos y edición genómica: Principios moleculares, bioseguridad, legislación y seguridad alimentaria"
slug: "genetically-modified-crops-biotechnology-agriculture-safety-future"
date: "2026-10-04T00:00:00+09:00"
lastmod: "2026-10-04T00:00:00+09:00"
author: "Kenji"
description: "Libro blanco científico sobre cultivos genéticamente modificados y CRISPR-Cas9. Bioquímica de toxinas Bt, tolerancia al glifosato, equivalencia sustancial, impacto ecológico, marcos normativos internacionales y soluciones ante el desafío poblacional de 2050."
categories: ["biotechnology", "agriculture-science"]
tags: ["gmo", "genetic-engineering", "genome-editing", "crispr-cas9", "food-safety", "sustainable-agriculture", "biosecurity"]
draft: false
eyecatch: "eyecatch.jpg"
image: eyecatch.jpg
---
## Introducción: La biotecnología vegetal en contexto

Los cultivos han cambiado durante milenios mediante selección, cruzamientos y prácticas agrícolas. La domesticación modificó características vegetales y la frecuencia de variantes genéticas, pero no fue una reescritura deliberada del genoma en el sentido actual; sus resultados también variaron entre cultivos y entornos.

Las técnicas de ADN recombinante y, más tarde, la edición genómica ofrecieron distintas formas de estudiar y desarrollar rasgos. El resultado de una edición depende del objetivo, la herramienta, la reparación celular y la selección de plantas. Un método dirigido no implica que cada cambio sea perfectamente preciso ni que carezca de efectos no previstos.

Estas tecnologías plantean preguntas sobre mecanismos biológicos, seguridad de cada producto, efectos ambientales, economía y regulación. Las opiniones públicas no se explican solo por el conocimiento. Este artículo examina la evidencia, el contexto y los límites, sin generalizar beneficios o riesgos para todos los productos.

```mermaid
flowchart TD
    BIO["Panorama"]
    BIO --> M1["Mecanismos moleculares"]
    BIO --> M2["Seguridad del producto y ambiente"]
    BIO --> M3["Economía y regulación"]
    BIO --> M4["Agricultura y clima"]
    M1 & M2 & M3 & M4 --> S["Evidencia, contexto y límites"]
```

---

## Capítulo 1: Historia del fitomejoramiento y principios del ADN recombinante

### 1.1 Domesticación, cruzamiento y mutaciones inducidas

Desde el inicio de la agricultura, las personas han seleccionado plantas por rasgos como el rendimiento, el sabor y la facilidad de cosecha. El maíz se domesticó a partir del teosinte; un cambio en el regulador de la transcripción *tga1* fue importante para dejar expuestos los granos antes cubiertos por glumas duras. Sin embargo, la domesticación no se debió a un solo gen, sino a múltiples cambios genéticos y a la selección acumulada. ([Wang et al., Nature 2005](https://www.nature.com/articles/nature03863))

En el cruzamiento, los mejoradores aparean líneas parentales y seleccionan rasgos deseados entre la descendencia. La heterosis, por la que un híbrido F1 puede superar a sus progenitores en algunos rasgos, contribuyó a mejorar la productividad de ciertos cultivos. La transferencia de genes por cruzamiento suele estar limitada a especies y materiales reproductivos compatibles, aunque los cruces amplios y técnicas como el rescate de embriones pueden superar algunas barreras. Puede arrastrarse una región cercana no deseada junto con un gen útil (arrastre de ligamiento), pero no es inevitable ni requiere siempre un número fijo de años para eliminarla.

La mejora por mutación induce variación genética mediante radiación o sustancias químicas y luego selecciona variantes útiles de una población. No dirige de antemano una mutación concreta; la selección y, cuando hace falta, el cruzamiento y la evaluación forman parte del proceso. No equivale a destruir uniformemente todo el genoma: pueden descartarse plantas con cambios no deseados. La base FAO/IAEA registra variedades mutantes que los países participantes notificaron como liberadas oficialmente. ([Base de variedades mutantes FAO/IAEA](https://nucleus.iaea.org/Sites/Mvd/SitePages/Home.Aspx))

```mermaid
flowchart TD
 WILD["Plantas silvestres"] --> SEL["Domesticación y selección: rasgos de cosecha y grano"]
 SEL --> CROSS["Cruces: selección de material compatible"]
 CROSS --> MUT["Mutagénesis: selección de variación inducida"]
 MUT --> RDNA["ADN recombinante: introducir una construcción diseñada"]
 RDNA --> EDIT["Edición genómica: cambiar sitios diana; el resultado depende del método"]
```

### 1.2 Herramientas del ADN recombinante

La tecnología de ADN recombinante permitió unir fragmentos de ADN in vitro y crear moléculas que pueden replicarse y mantenerse en células. Las enzimas de restricción reconocen y cortan secuencias concretas; los sitios de reconocimiento y los extremos que generan varían, y no todas reconocen secuencias palindrómicas. Las ligasas unen covalentemente los extremos del ADN; según la enzima, pueden usar ATP o NAD+ como cofactor. Los plásmidos y fagos pueden servir de vectores para llevar ADN a células hospedadoras y permitir su replicación o mantenimiento.

En 1973, Stanley Cohen, Annie Chang, Herbert Boyer y Robert Helling unieron in vitro fragmentos cortados por enzimas de restricción procedentes de plásmidos distintos e introdujeron plásmidos recombinantes funcionales en *E. coli*. El experimento mostró que se podía combinar material genético de distintos orígenes y mantenerlo en bacterias; no significó que ya existiera una tecnología general para transferir cualquier gen individual exactamente según lo diseñado. ([Cohen et al., PNAS 1973](https://pmc.ncbi.nlm.nih.gov/articles/PMC427208/))

### 1.3 Métodos de transferencia de ADN a plantas: Agrobacterium y biolística

Dos métodos representativos para introducir ADN en plantas son la transferencia mediada por *Agrobacterium* y el bombardeo de partículas. Su disponibilidad y eficiencia dependen de la especie, variedad, tejido y protocolo.

#### ① Transformación mediada por *Agrobacterium tumefaciens*

Algunas cepas de *Agrobacterium* transfieren T-DNA de un plásmido Ti a células vegetales y pueden causar agalla de la corona. Para transformar se usan cepas y vectores desarmados, sin las regiones tumorígenas, y se coloca el gen de interés entre los bordes del T-DNA. Los productos de genes *vir* ayudan a formar y transferir T-DNA monocatenario. Este llega al núcleo y puede integrarse al azar en el genoma; la integración no sigue una sola vía simple. ([Gelvin 2012](https://pmc.ncbi.nlm.nih.gov/articles/PMC3355731/), [van Kregten et al. 2016](https://www.nature.com/articles/nplants2016164))

Los primeros trabajos se centraron mucho en dicotiledóneas, pero la transformación de arroz mediada por *Agrobacterium* se publicó en 1994. Hoy se usa en muchos cultivos, también monocotiledóneos. La eficiencia depende de la variedad y las condiciones experimentales; no es uniformemente alta ni produce siempre pocas copias. ([Hiei et al. 1994](https://onlinelibrary.wiley.com/doi/10.1046/j.1365-313X.1994.6020271.x))

```mermaid
flowchart LR
AGRO["Agrobacterium modificado"] --> TDNA["Formación y transferencia de T-DNA"]
TDNA --> NUC["Entrada al núcleo e integración aleatoria"]
NUC --> CALLUS["Cultivo de tejidos y regeneración"]
CALLUS --> SELECT["Selección y evaluación de células transformadas"]
```

#### ② Bombardeo de partículas (pistola génica)

Es un método físico que acelera partículas, a menudo de oro o tungsteno y recubiertas de ADN, hacia tejido vegetal. Sanford y colaboradores describieron una forma temprana en 1987. Las partículas, el equipo y las condiciones dependen del protocolo, por lo que no hay un tamaño ni presión universal. La integración varía y puede producir inserciones complejas. También se ha usado ampliamente para transformar plastidios, incluidos cloroplastos. ([Sanford et al. 1987](https://doi.org/10.1080/02726358708904533), [Ye et al. 1990](https://pubmed.ncbi.nlm.nih.gov/2103474/))

### 1.4 Casetes de expresión
Un casete puede contener promotor, secuencia codificante, región terminadora/procesadora de ARN y marcador de selección. La optimización de codones no garantiza por sí sola mayor expresión; algunos diseños permiten retirar marcadores después, pero no es universal.

---

## Capítulo 2: Mecanismos bioquímicos de los rasgos transgénicos

### 2.1 Tolerancia a herbicidas: glifosato y glufosinato

Los cultivos tolerantes pueden facilitar el control de malezas bajo las condiciones de uso autorizadas. La eficacia depende del cultivo, la maleza, el producto y la aplicación; depender repetidamente del mismo mecanismo puede seleccionar malezas resistentes.

#### ① Tolerancia al glifosato

El glifosato inhibe EPSPS, enzima de la ruta del shikimato que plantas y muchos microorganismos usan para sintetizar aminoácidos aromáticos. EPSPS utiliza S3P y PEP. El glifosato se une al sitio de PEP: compite con PEP y es no competitivo respecto de S3P. Los animales carecen de esta ruta y obtienen esos aminoácidos de la dieta. ([Estudio estructural](https://pmc.ncbi.nlm.nih.gov/articles/PMC2665107/))

Los cultivos Roundup Ready expresan CP4-EPSPS de *Agrobacterium* sp. cepa CP4. Esta enzima es menos sensible al glifosato y puede conservar actividad, por lo que el cultivo lo tolera bajo condiciones autorizadas; no es inmune por completo. ([Estudio de CP4-EPSPS](https://pmc.ncbi.nlm.nih.gov/articles/PMC6333898/))

```mermaid
flowchart TD
PEP["Fosfoenolpiruvato (PEP)"] & S3P["Shikimato-3-fosfato (S3P)"] --> ENZEnzima EPSPS
GLY["Glifosato"] -. "se une al sitio PEP e inhibe" .-> ENZ
ENZ -- "la inhibición altera la ruta" --> ARO["menor síntesis de aminoácidos aromáticos"]
CP4["CP4-EPSPS introducida"] -- "menos sensible al glifosato" --> BYPASS["Tolerancia bajo uso autorizado"]
```

#### ② Tolerancia al glufosinato

El glufosinato se relaciona con la fosfinotricina (PPT) microbiana e inhibe la glutamina sintetasa (GS), que participa en la asimilación de nitrógeno vegetal. Puede acumularse amoníaco y disminuir la glutamina. ([Evaluación de PAT de EPA](https://archive.epa.gov/scipoly/sap/meetings/web/pdf/pipinertenvironmentalriskassessment11-18-05.pdf#page=2))

Los genes introducidos *pat* y *bar* codifican PAT. Con acetil-CoA, PAT N-acetila PPT y lo convierte en un producto que no inhibe GS. *pat* se asocia con *Streptomyces viridochromogenes* y *bar* con *S. hygroscopicus*. ([Evaluación de FAO](https://www.fao.org/fileadmin/user_upload/gmfp/docs/A1081-GM-AppR-SD1.pdf#page=10))

### 2.2 Resistencia a insectos: Proteínas Cry de Bacillus thuringiensis

Los cultivos Bt expresan proteínas Cry insecticidas derivadas de la bacteria del suelo *Bacillus thuringiensis* y pueden controlar plagas objetivo sensibles. Según el cultivo, la presión de la plaga y la gestión local, pueden reducir algunas aplicaciones de insecticidas químicos. Siguen siendo necesarios el manejo integrado de plagas, la gestión de la resistencia y la evaluación de efectos en organismos no objetivo. ([EPA sobre cultivos Bt y gestión de resistencia](https://www.epa.gov/regulation-biotechnology-under-tsca-and-fifra/insect-resistance-management-bt-plant-incorporated))

En algunas proteínas Cry, el precursor cristalino ingerido se solubiliza o procesa en el intestino medio del insecto objetivo; después, la proteína activa interactúa con componentes de la superficie celular. En un estudio de Cry1Ab, la unión a un receptor similar a cadherina favoreció el corte proteolítico y la formación de un prepóro oligomérico. La formación de poros es un modelo representativo; los receptores y detalles varían entre proteínas Cry y especies objetivo. La alteración intestinal puede afectar la alimentación y la supervivencia, pero la respuesta y el tiempo no deben generalizarse a todas las proteínas Cry e insectos. ([Estudio primario de Cry1Ab](https://pubmed.ncbi.nlm.nih.gov/11904158/))

La seguridad no se demuestra con una sola afirmación, como que todas las proteínas se destruyen de inmediato con el ácido gástrico o que los organismos no objetivo carecen de receptores pertinentes. Cada cultivo y rasgo se evalúa considerando toxicidad y alergenicidad de la proteína introducida, composición del alimento, expresión, exposición dietaria y ambiental, y efectos pertinentes en organismos no objetivo. ([Guía de EPA para evaluar riesgos en artrópodos no objetivo](https://www.epa.gov/sites/default/files/2015-09/documents/tier-based-testing.pdf))

```mermaid
flowchart TD
 INGEST["Larvas sensibles consumen tejido de plantas Bt"] --> PROCESS["La activación de Cry varía según toxina, insecto e intestino"]
 PROCESS --> BIND["Cry activo puede unirse a receptores de insectos sensibles"]
 BIND --> MODE["Vía representativa: oligomerización y poros de membrana"]
 MODE --> EFFECT["El daño intestinal puede afectar alimentación y supervivencia"]
 MAMMAL["Exposición en mamíferos: evaluación caso por caso"]
```

### 2.3 Resistencia viral y biofortificación
- **Papayas Rainbow y SunUp**: expresan un gen de la proteína de la cápside del PRSV y mostraron resistencia a varios aislados de Hawái. Participa el silenciamiento génico postranscripcional dependiente de secuencia; no implica inmunidad completa frente a todas las cepas.
- **Arroz dorado**: se desarrolló para producir β-caroteno, precursor de vitamina A, en el endospermo. La variante de *psy* cambia entre las primeras líneas y Golden Rice 2; *crtI* es bacteriano. Una evaluación de inocuidad no demuestra por sí sola que reduzca la deficiencia en una población; el efecto depende también del consumo y la biodisponibilidad.

Fuentes: [Primary PRSV study](https://www.microbiologyresearch.org/content/journal/jgv/10.1099/0022-1317-82-11-2827); [PRSV review](https://pmc.ncbi.nlm.nih.gov/articles/PMC6640413/).

### 2.4 Biofortificación: arroz dorado

La deficiencia de vitamina A es un problema de salud pública en partes de África y el Sudeste Asiático. El endospermo del arroz pulido contiene muy poco β-caroteno, una provitamina A. La OMS estima que cada año quedan ciegos entre 250.000 y 500.000 niños con esta deficiencia. ([OMS](https://www.who.int/data/nutrition/nlis/info/vitamin-a-deficiency))

El arroz dorado se diseñó para producir β-caroteno en el endospermo. Las primeras líneas usaron *psy* del narciso y *crtI* de *Pantoea ananatis* (antes *Erwinia uredovora*). Golden Rice 2 usó *psy* del maíz para elevar los carotenoides. CrtI transforma compuestos desde fitoeno hacia licopeno; enzimas propias del arroz pueden convertir después el licopeno en β-caroteno. ([Estudio original](https://pubmed.ncbi.nlm.nih.gov/11880581/), [estudio de Golden Rice 2](https://www.nature.com/articles/nbt1082))

El organismo convierte β-caroteno en vitamina A, pero la cantidad disponible depende también de la preparación y la dieta. Health Canada no evaluó si GR2E reduce la deficiencia en una población. Es una fuente potencial de provitamina A, no un remedio demostrado ni una garantía de cantidad fija por ración. ([Evaluación de GR2E](https://www.canada.ca/en/health-canada/services/food-nutrition/genetically-modified-foods-other-novel-foods/approved-products/golden-rice-gr2e.html))

```mermaid
flowchart LR
GGPP["Difosfato de geranilgeranilo (GGPP)"] -- "psy" --> PHY["Fitoeno"]
PHY -- "crtI" --> LYCO["Licopeno"]
LYCO -- "enzimas del arroz" --> BETA["β-caroteno"]
BETA --> VITA["Vitamina A; disponibilidad ligada a la dieta"]
```

### 2.5 Tolerancia a la sequía: maíz MON 87460
El maíz comercial MON 87460 (DroughtGard) expresa el gen *cspB* de la bacteria del suelo *Bacillus subtilis*. Se espera que la proteína CSPB, que se une al ARN, ayude a estabilizarlo y a mantener la función celular durante el estrés; el mecanismo detallado de tolerancia a la sequía en el cultivo no se conoce por completo. ([evaluación de la Agencia Canadiense de Inspección Alimentaria](https://inspection.canada.ca/en/plant-varieties/plants-novel-traits/approved-under-review/decision-documents/dd2010-82))

En ensayos de campo de 2009 a 2011, el rendimiento medio de grano fue un 6 % mayor que el del control convencional en condiciones de agua limitada. Se asoció con menor crecimiento foliar y uso de agua cerca de la emisión de estigmas, además de cambios en el crecimiento de la mazorca y el número de granos. No hubo una diferencia constante con riego suficiente; MON 87460 también puede perder rendimiento cuando falta agua, sobre todo en etapas sensibles como la floración y el llenado del grano. Los datos no demuestran que siempre mantenga la fotosíntesis ni que evite el daño por sequía. ([estudio de campo](https://pubmed.ncbi.nlm.nih.gov/25210866/))

---

## Capítulo 3: Diferenciación: OGM convencionales frente a Edición Genómica

## Capítulo 3: Edición dirigida del genoma
### 3.1 Cambio dirigido

«GMO convencional» y «edición genómica» no son categorías uniformes y mutuamente excluyentes. Aquí se distingue la transformación típica que introduce ADN de los métodos que modifican una secuencia elegida con una nucleasa dirigida. En la transformación, la posición de inserción y el número de copias pueden no controlarse por completo; por eso se seleccionan y caracterizan las líneas resultantes. La edición genómica dirige el cambio a una región concreta, pero los resultados de reparación varían; también puede ser necesario evaluar cambios fuera del objetivo y alteraciones grandes en el sitio objetivo. ([Evaluación de EFSA de plantas editadas genómicamente](https://www.efsa.europa.eu/en/news/existing-guidance-appropriate-assessment-genome-editing-plants))

| Criterio | Transformación típica con ADN introducido | Ejemplos de edición genómica dirigida |
| :--- | :--- | :--- |
| **Diseño del cambio** | Añade una secuencia o rasgo mediante ADN introducido; según el método, puede ser difícil controlar la posición de inserción. | Modifica una región elegida con una nucleasa u otra herramienta. SDN-1/2/3 difieren en el uso de una plantilla y la inserción de ADN. |
| **ADN ajeno** | El ADN introducido suele permanecer en la línea final; también puede haber cisgénesis con un donante sexualmente compatible. | Algunos métodos no usan ADN ajeno, pero la forma de entrega y el cruzamiento afectan a lo que permanece. Hay que comprobar la línea final. |
| **Naturaleza del cambio** | El sitio de inserción, el número de copias y la expresión pueden variar entre líneas y se caracterizan para cada una. | Algunas ediciones son de tipos que también pueden surgir por variación natural o mejora convencional, pero la mutación concreta y su efecto biológico no son automáticamente idénticos. |
| **Detección y origen** | A menudo pueden detectarse las secuencias introducidas o sus uniones de inserción cuando se conocen. | La secuencia por sí sola puede no revelar cómo se produjo una variante pequeña. Detectarla y determinar su origen son cuestiones distintas; también importan los registros y la validación. |

Una edición dirigida no implica que todos los resultados sean totalmente previsibles ni que el método garantice la seguridad. La evaluación debe considerar el producto final y su uso previsto.

### 3.2 ZFN, TALEN y CRISPR-Cas
ZFN y TALEN reconocen el objetivo mediante proteínas; CRISPR-Cas utiliza ARN guía. SpCas9 suele requerir un PAM como NGG; otros Cas tienen requisitos distintos.


Estas nucleasas cortan sitios seleccionados del ADN y la reparación celular genera los cambios resultantes. En cada aplicación deben evaluarse el diseño, la entrega, la eficacia y los cambios no intencionados; la especificidad no está garantizada siempre. El estudio de 2012 mostró Cas9, procedente de un sistema CRISPR bacteriano, como una enzima de corte del ADN programable mediante ARN.
Fuentes: [Jinek et al. (2012)](https://pubmed.ncbi.nlm.nih.gov/22745249/).

### 3.3 Categorías SDN y regulación

Las categorías SDN describen formas de diseñar ediciones con nucleasas dirigidas; no se corresponden necesariamente, una por una, con las categorías jurídicas.

| Categoría | Plantilla de reparación | Resultado típico | Matiz |
| :--- | :--- | :--- | :--- |
| **SDN-1** | Ninguna | La reparación en el corte puede producir inserciones o deleciones pequeñas. | El tamaño varía; hay que comprobar si queda ADN de entrega en la línea final. |
| **SDN-2** | Plantilla corta | Cambio pequeño guiado por la plantilla. | Comprobar tipo de plantilla y secuencia final. |
| **SDN-3** | Fragmento de ADN mayor | Inserción de ADN en un sitio elegido. | Según el origen y el diseño, puede ser cisgénico o transgénico. |

La regulación depende de la jurisdicción, el producto final, el ADN residual y el uso. La UE adoptó normas para plantas obtenidas por mutagénesis dirigida y cisgénesis el 17 de junio de 2026; entraron en vigor el 16 de julio de 2026 y se aplicarán desde el 17 de julio de 2028. Hasta entonces siguen vigentes las normas actuales sobre OMG; se preparan actos de ejecución. ([Comisión Europea: legislación](https://food.ec.europa.eu/plants/new-genomic-techniques/legislation-plants_en))

Japón publica notificaciones de alimentos editados, como tomate con más GABA y dorada con mayor porción comestible. Una notificación o un cambio de composición no demuestra por sí solo un beneficio para la salud. ([Lista del Ministerio de Salud de Japón](https://www.mhlw.go.jp/stf/seisakunitsuite/bunya/kenkou_iryou/shokuhin/bio/genomed/newpage_00010.html))

### 3.4 Edición de bases y edición prime
Los editores de bases suelen buscar cambios C→T o A→G sin provocar intencionadamente una rotura de doble cadena; aún pueden aparecer cortes de una sola hebra, cambios acompañantes en la ventana de edición y efectos fuera del objetivo. La edición prime combina Cas9 nickasa, transcriptasa inversa y pegRNA para introducir sustituciones, inserciones o deleciones, con eficiencia y subproductos variables según el organismo y el sitio.

Fuentes: [Komor et al. (2016)](https://www.nature.com/articles/nature17946); [Anzalone et al. (2019)](https://pmc.ncbi.nlm.nih.gov/articles/PMC6907074/); [Plant prime-editing review](https://academic.oup.com/jxb/article/75/17/5344/7609109).

### 3.5 Ejemplos y límites
Japón publica notificaciones de tomate con más GABA y peces editados con rasgos de crecimiento o porción comestible modificados; un aumento de un componente no demuestra beneficio clínico. En 2016, USDA-APHIS determinó que un hongo anti-pardeamiento descrito en una solicitud concreta no estaba regulado por las normas fitosanitarias que administraba entonces; no fue una aprobación mundial de seguridad. Reducir ciertos alérgenos no demuestra que el alimento sea libre de alérgenos o seguro para todos; la celiaquía no es una alergia común al trigo.

Fuentes: [USDA-APHIS response](https://www.aphis.usda.gov/sites/default/files/15-321-01_air_response_signed.pdf#page=1).

## Capítulo 4: Estadísticas globales y repercusiones socioeconómicas
ISAAA informa que en 2024 se cultivaron más de 20 cultivos biotecnológicos/GM en 31 países; Estados Unidos registró la mayor superficie, 79,9 millones de hectáreas. La cifra corresponde a una serie de datos concreta y no debe compararse directamente con estimaciones que usan otras definiciones o incluyen otros cultivos. ([ISAAA Brief 57](https://isaaa.org/resources/publications/briefs/57/); [resumen de ISAAA de 2024](https://www.isaaa.org/kc/cropbiotechupdate/article/default.asp?ID=21764))

PG Economics estimó para 1996–2020 un aumento acumulado de ingresos agrícolas de 261.300 millones de dólares: atribuyó el 72 % a mayores rendimientos/producción y el 28 % a menores costes. Para el mismo periodo estimó 748,6 millones de kg (7,2 %) menos de ingredientes activos de plaguicidas y un EIQ un 17,3 % menor frente a un escenario convencional modelizado. Son estimaciones sujetas al método y los supuestos del informe, no efectos medidos universalmente. La siembra directa no es exclusiva de sistemas GM, y los resultados sobre carbono y suelo dependen del lugar y del manejo. ([informe de PG Economics](https://pgeconomics.co.uk/pdf/Globalimpactbiotechcropsfinalreportoctober2022.pdf); [análisis revisado por pares sobre plaguicidas](https://pmc.ncbi.nlm.nih.gov/articles/PMC9578716/))

La concentración varía según cultivo, país, año y definición del mercado. Las reglas para volver a sembrar semillas cosechadas dependen de la legislación nacional, la protección de variedades o patentes y las condiciones de compra; no existe una prohibición única aplicable a todos los agricultores y semillas GM. ([OCDE](https://www.oecd.org/en/publications/concentration-in-seed-markets_9789264308367-en.html); [FAQ de UPOV](https://www.upov.int/en/plant-variety-protection/learn/faqs/))

---

## Capítulo 5: Inocuidad para la salud humana y consenso científico
**Equivalencia sustancial**: Cada alimento se evalúa caso por caso frente a un equivalente convencional adecuado, considerando cambios intencionados y no intencionados. La comparación no garantiza automáticamente ausencia de riesgo.
**Toxicidad y alergenicidad**: Los datos y pruebas adicionales dependen del producto y del rasgo. La evaluación de alergenicidad combina varias evidencias; una búsqueda de secuencias o una digestión con pepsina no predice por sí sola una alergia. No existe una regla universal de degradación completa en dos minutos.
**Lectura de la evidencia**: El informe de 2016 de las Academias Nacionales de EE. UU. no halló pruebas fundamentadas de diferencias en riesgos para la salud entre los cultivos modificados disponibles entonces y los convencionales, aunque reconoció límites para detectar efectos sutiles o a largo plazo. La OMS pide evaluar cada alimento por separado, sin generalizar a todos los alimentos GM.
- **Cómo interpretar dos estudios citados con frecuencia**: La Royal Society consideró que el estudio de Pusztai tenía deficiencias metodológicas y no permitía extraer conclusiones; el artículo de Séralini fue retractado en 2013 porque los datos se consideraron no concluyentes y sus conclusiones, poco fiables. Esto no equivale a demostrar fraude ni permite generalizar sobre todos los alimentos GM.

---

## Capítulo 6: Evaluación ambiental y bioseguridad
- **Protocolo de Cartagena**: El procedimiento de acuerdo fundamentado previo se aplica, por regla general, antes del primer movimiento transfronterizo intencional de un OVM destinado a su introducción deliberada en el medio ambiente del país importador. Hay disposiciones o excepciones distintas para alimentos/piensos, procesamiento, tránsito y uso confinado.
- **Organismos no objetivo**: Evaluaciones estadounidenses estimaron bajo o insignificante, en las condiciones estudiadas, el riesgo para poblaciones de monarca asociado al polen de determinados eventos de maíz Bt. No es una conclusión universal para todos los eventos, insectos o regiones.
- **Flujo génico**: El cruzamiento depende de la especie, los parientes compatibles y el lugar. En colza se han documentado plantas espontáneas y cruzamientos; la frecuencia y las consecuencias ecológicas deben evaluarse por separado. Las distancias de aislamiento varían.
- **Gestión de resistencias**: El uso repetido de herbicidas con modos de acción similares puede seleccionar malas hierbas resistentes. Los refugios no Bt pueden retrasar la resistencia bajo ciertos supuestos, pero no la impiden con garantía; los requisitos varían según rasgo, plaga y región.

## Capítulo 7: Comparación de los sistemas regulatorios

### 4.1 Indicadores de adopción de ISAAA

El informe y el resumen de ISAAA indican que en 2024 se cultivaron más de 20 cultivos biotecnológicos/GM en 31 países. Estados Unidos registró la mayor superficie, 79,9 millones de hectáreas. La cifra pertenece a una serie concreta de informes de 2024 y no debe compararse directamente con estimaciones basadas en otras definiciones o coberturas de cultivos. Las superficies y proporciones de 2019 que aparecen después son datos históricos, no tasas actuales. ([ISAAA Brief 57](https://isaaa.org/resources/publications/briefs/57/), [resumen de 2024 por cultivo y país](https://www.isaaa.org/kc/cropbiotechupdate/article/default.asp?ID=21764))

### 4.2 Principales países productores

El resumen de ISAAA de 2024 sitúa a Brasil, Argentina, India y Canadá después de Estados Unidos entre los principales productores. La superficie, la combinación de cultivos y las proporciones de adopción deben vincularse a un año y una serie de datos concretos. Una clasificación anual no demuestra que un rasgo sea indispensable para la agricultura de un país ni explica sus motivos políticos. Tratar Europa como un patrón único oculta diferencias entre países, cultivos y usos autorizados. ([Resumen de ISAAA de 2024](https://www.isaaa.org/kc/cropbiotechupdate/article/default.asp?ID=21764))

### 4.3 Evaluación de productividad, economía y siembra directa

El informe de PG Economics estima que entre 1996 y 2020 los ingresos agrícolas aumentaron acumuladamente 261.300 millones de dólares: atribuye el 72 % a mayores rendimientos y producción, incluida la soja de segunda cosecha en Sudamérica, y el 28 % a menores costes. Frente a una alternativa modelada con cultivos convencionales, estima también 748,6 millones de kg menos de ingrediente activo (7,2 %) y una reducción del 17,3 % en el EIQ. Son estimaciones según los métodos y supuestos del informe, no efectos universales medidos ni cifras de consenso independiente. ([Informe de PG Economics](https://pgeconomics.co.uk/pdf/Globalimpactbiotechcropsfinalreportoctober2022.pdf), [análisis revisado por pares sobre plaguicidas](https://pmc.ncbi.nlm.nih.gov/articles/PMC9578716/))

Los cultivos tolerantes a herbicidas pueden influir en el control de malezas y la labranza, pero la adopción de siembra directa o conservación del suelo también depende del cultivo, la región, la gestión y la presión de malezas. La siembra directa no es exclusiva de los sistemas GM, y los resultados de carbono y gases de efecto invernadero dependen del suelo, clima y manejo.

### 4.4 Concentración empresarial y soberanía de las semillas

Al hablar de concentración en los mercados de semillas y rasgos hay que especificar cultivo, país y año, así como si se incluyen semillas comerciales o guardadas por agricultores. Un análisis de la OCDE publicado en 2018, basado principalmente en datos de 2016, halló diferencias por cultivo y país; los mercados de rasgos GM podían estar más concentrados que los de semillas. No respalda una cifra mundial actual según la cual cuatro empresas controlen la mayor parte de semillas y plaguicidas. ([OCDE](https://www.oecd.org/en/publications/concentration-in-seed-markets_9789264308367-en.html))

La posibilidad de volver a sembrar semillas cosechadas depende de la legislación nacional, la protección de variedades o patentes, el contrato de compra y el cultivo. La excepción de UPOV para semillas guardadas por agricultores es opcional para los miembros bajo ciertas condiciones; no existe una regla única para todos. El Tribunal Supremo de EE. UU. resolvió un caso concreto sobre la propagación no autorizada de semillas patentadas. Los precios, las opciones, las variedades locales y la autonomía agrícola son debates legítimos, pero adoptar cultivos GM no implica por sí solo que todos deban comprar semillas y plaguicidas cada año a una empresa. ([Preguntas de UPOV](https://www.upov.int/en/plant-variety-protection/learn/faqs/), [sentencia estadounidense](https://www.govinfo.gov/content/pkg/USREPORTS-569/pdf/USREPORTS-569-278.pdf))

### 5.1 Equivalencia sustancial y evaluación caso por caso

La guía del Codex compara un alimento derivado de una planta con ADN recombinante con un equivalente convencional apropiado, y considera cambios previstos e imprevistos. La comparación inicia la evaluación de seguridad; no declara automáticamente que un alimento sea seguro por ser similar ni demuestra riesgo cero. La toxicidad, la posible alergenicidad, los componentes nutricionalmente importantes y la estabilidad del material genético introducido se evalúan con datos específicos del producto. ([Guía del Codex](https://www.who.int/docs/default-source/food-safety/food-genetically-modified/cxg-045e.pdf), [visión general de la OMS](https://www.who.int/news-room/questions-and-answers/item/FAQ-genetically-modified-foods))

### 5.2 Evaluación de toxicidad, alergenicidad y composición

Las pruebas necesarias dependen del rasgo introducido, del uso alimentario previsto y del conocimiento disponible. No existe una batería idéntica de pruebas de toxicidad aguda obligatoria para todos los alimentos GM ni una secuencia uniforme de ensayos como la de los medicamentos.

La posible alergenicidad de una proteína nueva se valora con varias evidencias: organismo de origen, similitud con alérgenos conocidos y propiedades como digestibilidad y estabilidad al calor. Las búsquedas de secuencias y pruebas de digestión con pepsina aportan indicios, pero no predicen por sí solas la alergia. Tampoco hay una regla universal que exija degradar toda proteína por completo en dos minutos a pH 1,2. Cuando corresponde, se comparan nutrientes y compuestos tóxicos o antinutricionales propios del cultivo. ([Guía del Codex](https://www.who.int/docs/default-source/food-safety/food-genetically-modified/cxg-045e.pdf))

### 5.3 Cómo interpretar la evidencia científica

El informe de 2016 de las Academias Nacionales de EE. UU. no halló pruebas fundamentadas de diferencias en los riesgos para la salud humana entre los cultivos modificados genéticamente que se comercializaban entonces y los obtenidos por mejora convencional. También reconoció límites para detectar efectos sutiles o de largo plazo. La OMS señala que los alimentos GM comercializados actualmente superaron evaluaciones de seguridad, pero exige evaluarlos caso por caso. Esto no garantiza incondicionalmente la seguridad de todos los cultivos y rasgos. ([National Academies 2016](https://www.nationalacademies.org/news/genetically-engineered-crops-experiences-and-prospects-new-report), [OMS](https://www.who.int/news-room/questions-and-answers/item/FAQ-genetically-modified-foods))

### 5.4 Qué pueden y qué no pueden demostrar los estudios de Pusztai y Séralini

Ambos estudios aparecen en debates sobre la seguridad de los alimentos GM; hay que separar resultados y limitaciones:
- **Estudio de Pusztai con patata GM:** Los resultados de alimentación de ratas se publicaron como carta de investigación en *The Lancet* en 1999. La Royal Society señaló defectos de diseño, ejecución y análisis, dijo que no debían extraerse conclusiones y no encontró pruebas convincentes de efectos adversos de las patatas probadas. Una sola combinación de animal, producto, gen y método no permite generalizar a todos los alimentos GM. La revisión no estableció que el artículo se retirara ni que la falta de proteínas explicara por sí sola los resultados. ([Royal Society](https://royalsociety.org/-/media/policy/publications/1999/10092.pdf#page=1), [PubMed](https://pubmed.ncbi.nlm.nih.gov/10533866/))
- **Estudio de Séralini sobre maíz NK603:** El artículo de 2012 informó de tumores y mortalidad en ratas expuestas a NK603 y/o Roundup. La revista lo retiró en 2013 al considerar el editor que los datos eran inconcluyentes y las conclusiones no fiables. La EFSA consideró demasiado pequeños los grupos para concluir sobre cáncer o mortalidad a largo plazo. Las críticas no prueban que el maíz GM causara los tumores ni constituyen una declaración de fraude. ([Aviso de retirada](https://www.prnewswire.com/news-releases/elsevier-announces-article-retraction-from-journal-food-and-chemical-toxicology-233754901.html), [EFSA](https://www.efsa.europa.eu/en/press/news/121128))

### 6.1 Protocolo de Cartagena y biodiversidad

El Protocolo de Cartagena establece un marco internacional para abordar posibles efectos sobre la biodiversidad del movimiento transfronterizo de organismos vivos modificados (OVM). El procedimiento de acuerdo fundamentado previo se aplica, por regla general, antes del primer movimiento transfronterizo intencional destinado a introducir el OVM en el medio ambiente del país importador. Hay disposiciones o excepciones distintas para alimentos o piensos, procesamiento, tránsito y uso confinado. Los controles nacionales dependen del cultivo, el uso y las normas del país. ([Artículo 7](https://www.cbd.int/biosafety/articles.shtml?a=cpb-07), [preguntas frecuentes](https://bch.cbd.int/protocol/cpb_faq.shtml))

```mermaid
flowchart TD
BIO["Aspectos principales de la evaluación ambiental"]
BIO --> NT["Efectos en organismos no objetivo y exposición real"]
BIO --> GF["Flujo génico por polen/semillas y posibilidad de cruzamiento"]
BIO --> RES["Evolución de resistencia en malezas y plagas"]
NT --> MON["Polen de maíz Bt: evaluar según rasgo y región"]
GF --> ISO["Medidas de coexistencia según cultivo y condiciones locales"]
RES --> REF["Refugios y otras medidas de manejo de resistencia"]
```

### 6.2 Insectos no objetivo: polen de maíz Bt y mariposas monarca

Un estudio de laboratorio de 1999 observó efectos en larvas de monarca que comieron algodoncillo cubierto de polen de maíz Bt, lo que impulsó más evaluaciones de riesgos para organismos no objetivo. Estudios posteriores en EE. UU. mostraron que la cantidad y toxicidad de la toxina del polen varían entre eventos Bt, al igual que la exposición y su momento según el lugar. Las evaluaciones estadounidenses de eventos comerciales importantes consideraron bajo o insignificante el riesgo poblacional en las condiciones estudiadas. Esto no significa que el polen Bt sea inocuo para todos los insectos ni que no haya riesgo en cualquier cultivo o región. ([EPA](https://www3.epa.gov/pesticides/chem_search/reg_actions/pip/regofbtcrops.htm), [National Academies](https://www.nationalacademies.org/read/10258/chapter/7))

Los cultivos Bt pueden reducir insecticidas de amplio espectro en algunos sistemas. Los efectos sobre organismos no objetivo y biodiversidad dependen del cultivo, la plaga, la región, el hábitat y las alternativas; no demuestran una mejora uniforme en todas las explotaciones.

### 6.3 Flujo génico y cruzamiento

Que haya flujo génico por polen o semillas y que sea relevante depende de la biología del cultivo, la existencia de parientes silvestres compatibles, la ecología local y las prácticas de cultivo y transporte. Si no existen parientes silvestres compatibles, no hay flujo hacia ellos; siguen siendo posibilidades distintas el cruce con variedades no GM del mismo cultivo y la mezcla de semillas. La soja requiere contexto regional porque su pariente silvestre *Glycine soja* crece en partes de Asia oriental, incluido Japón.

La colza (*Brassica napus*) puede cruzarse con otras colzas cultivadas y algunos parientes silvestres; semillas derramadas pueden originar plantas espontáneas. La frecuencia del flujo y el impacto ecológico de una tolerancia a herbicidas establecida son cuestiones distintas. El aislamiento y la coexistencia varían por cultivo, región, uso y normas nacionales; no hay una distancia legal única para todas las plantaciones. ([Evaluación de colza de USDA-APHIS](https://www.aphis.usda.gov/sites/default/files/17_32101p_dea.pdf#page=74))

### 6.4 Malezas resistentes a herbicidas y manejo de resistencia Bt

#### ① Malezas resistentes a herbicidas

Depender repetidamente del mismo herbicida o de pocos mecanismos de acción puede seleccionar malezas resistentes. Se han documentado malezas resistentes al glifosato donde se cultivan variedades tolerantes; en el amaranto de Palmer se identificó como mecanismo el aumento de copias del gen EPSPS. La resistencia depende del manejo y la presión de selección, no solo del rasgo del cultivo. Apilar tolerancias no la evita por sí solo: el manejo integrado combina mecanismos de acción adecuados, rotación de cultivos, cultivos de cobertura y control mecánico. ([National Academies 2016](https://www.nationalacademies.org/read/23395/chapter/7))

#### ② Resistencia a Bt y refugios

Los refugios sin Bt aportan insectos susceptibles que pueden aparearse con resistentes y ralentizar la propagación de resistencia. Un modelo simplificado de dosis alta/refugio supone, entre otras cosas, que la resistencia es rara y recesiva, Bt controla suficientemente a los heterocigotos y los insectos susceptibles del refugio se aparean con los supervivientes resistentes. Si cambian esos supuestos, la plaga o el rasgo, cambian los resultados.

Tamaño, ubicación y cultivo del refugio dependen de la plaga, el rasgo Bt y la regulación local. Los requisitos actuales de la EPA de EE. UU. varían según cultivo y rasgo, con proporciones como 5 %, 10 %, 20 % o 50 %. El refugio no garantiza evitar resistencia para siempre; forma parte de una gestión que requiere diseño, cumplimiento y vigilancia. ([Requisitos EPA](https://www.epa.gov/regulation-biotechnology-under-tsca-and-fifra/insect-resistance-management-bt-plant-incorporated), [documento EPA](https://www.epa.gov/sites/default/files/2018-07/documents/position_paper_07132018.pdf))

### 7.1 Estados Unidos: competencias de las agencias
El marco coordinado federal de 1986 distribuye la supervisión según el uso previsto y las leyes aplicables. USDA-APHIS regula ciertos organismos modificados que pueden implicar riesgos para la salud vegetal. FDA tiene la responsabilidad principal sobre la inocuidad de alimentos y piensos; su consulta sobre nuevas variedades es voluntaria y no existe una aprobación previa general de FDA para toda variedad nueva. EPA regula los protectores incorporados a las plantas (PIP), como algunas proteínas Bt, conforme a las leyes sobre plaguicidas. Por ello, describir todo el sistema estadounidense simplemente como «basado en el producto» resulta impreciso.

Un tribunal federal anuló la norma SECURE de USDA de 2020 el 2 de diciembre de 2024. APHIS reanudó en 2025 los permisos y procedimientos relacionados. La norma anulada no debe presentarse como vigente ni como una exención general para todas las plantas SDN-1.

### 7.2 Unión Europea: legislación vigente y Reglamento NGT de 2026
La legislación europea sobre OMG, incluida la Directiva 2001/18/CE, también considera los métodos de obtención. En 2018, el Tribunal de Justicia de la Unión Europea resolvió que, en general, los organismos obtenidos mediante técnicas nuevas de mutagénesis entran en la legislación sobre OMG, con una excepción para técnicas usadas convencionalmente y con un largo historial de seguridad.

El Reglamento (UE) 2026/1388 entró en vigor el 16 de julio de 2026 y se aplicará desde el 17 de julio de 2028. Hasta entonces, las plantas y los alimentos o piensos cubiertos obtenidos mediante mutagénesis dirigida y cisgénesis siguen sujetos a las normas actuales sobre OMG. El nuevo reglamento crea categorías diferenciadas para ciertas plantas NGT; no significa que todas las plantas SDN-1 ya estén exentas.

### 7.3 Japón: decisiones separadas sobre medio ambiente, alimentos y etiquetado
Según la Ley de Cartagena de Japón, la clasificación de un organismo editado depende en parte de si permanece ácido nucleico procesado fuera del organismo. Los organismos sin dicho ácido nucleico residual se consideran fuera del alcance de la ley para organismos vivos modificados. En asuntos agrícolas y ambientales, las autoridades solicitan información a los desarrolladores, la revisan antes de publicarla y no imponen por ello una obligación legal uniforme de notificación previa para todo organismo editado.

En el procedimiento japonés vigente para alimentos, los desarrolladores consultan a la Agencia de Asuntos del Consumidor antes de la notificación; los productos que deban notificarse se declaran antes de su comercialización. Los alimentos sujetos a las normas sobre ADN recombinante requieren evaluación de seguridad. El etiquetado es un sistema separado: los alimentos editados clasificados fuera de la tecnología de ADN recombinante no están sujetos al etiquetado obligatorio de OMG; la información adicional de las empresas es voluntaria.


Las normas pueden cambiar; consulte las autoridades para cada producto. Fuentes: [APHIS y SECURE](https://www.aphis.usda.gov/biotechnology/court-vacatur-2020-biotechnology-regulations), [FDA](https://www.fda.gov/food/food-new-plant-varieties/programs-food-new-plant-varieties), [EPA](https://www.epa.gov/regulation-biotechnology-under-tsca-and-fifra/overview-plant-incorporated-protectants), [Comisión Europea](https://food.ec.europa.eu/plants/new-genomic-techniques/legislation-plants_en), [MAFF de Japón](https://www.maff.go.jp/j/syouan/nouan/carta/tetuduki/nbt_tetuzuki.html) y [CAA de Japón](https://www.caa.go.jp/policies/policy/standards_evaluation/bio/genome_edited_food/), [CAA genome-editing food labeling](https://www.caa.go.jp/policies/policy/food_labeling/quality/genome/assets/food_labeling_cms201_240401_03.pdf).

---

Fuentes: [USDA-APHIS regulations](https://www.aphis.usda.gov/web/biotechnology/regulations).

## Capítulo 8: Psicología del consumidor, etiquetado y comunicación científica

### 8.1 La percepción del riesgo no depende solo de la probabilidad
Las personas también consideran la gravedad posible, si pueden elegir o controlar el riesgo, la familiaridad, la confianza institucional y cómo se distribuyen beneficios y cargas. La investigación describe estos factores; no demuestra que quienes expresan preocupación sean irracionales o estén sesgados en general. En los alimentos modificados genéticamente conviene separar las pruebas de seguridad de un producto concreto de las cuestiones de confianza, ética y política agrícola.

### 8.2 Lenguaje cargado y declaraciones «sin OMG»
Términos despectivos como «Frankenfood» pueden reducir una tecnología compleja a asociaciones con lo monstruoso o antinatural. Todas las partes deberían evitar atribuir motivos o acusar de mala conducta a organizaciones y empresas sin pruebas. Una declaración «sin OMG» describe un producto según una norma de etiquetado o verificación y los ingredientes cubiertos; por sí sola no demuestra que sea más seguro que un producto comparable.

### 8.3 Etiquetado voluntario en Japón
Las normas japonesas de etiquetado voluntario cambiaron con efecto desde el 1 de abril de 2023. Para soja, maíz y sus alimentos derivados, puede indicarse una gestión adecuada de segregación si la mezcla involuntaria se mantiene en el 5 % o menos. La declaración «no modificado genéticamente» requiere registros de segregación y verificación científica de que la soja o el maíz cubiertos no contienen cultivos OMG. La regla del 5 % no se aplica de forma uniforme a todos los demás cultivos.

### 8.4 Comunicar la ciencia con contexto
El conocimiento puede influir en las actitudes, pero no las determina por sí solo; también importa el contexto social e institucional. La comunicación debe permitir preguntas y explicar pruebas, límites, incertidumbre, beneficios y regulación, sin suponer que la información unilateral resolverá todas las inquietudes. El «efecto contraproducente» no es una regla general: en experimentos de corrección no aumentó la dependencia de información errónea en condiciones habituales; los resultados fueron mixtos cuando se provocó escepticismo hacia la corrección.


Fuentes: [percepción del riesgo](https://doi.org/10.1126/science.3563507), [riesgo y emoción](https://doi.org/10.1111/j.0272-4332.2004.00433.x), [conocimiento y actitudes](https://doi.org/10.1177/0963662504042690), [experimentos sobre correcciones](https://pmc.ncbi.nlm.nih.gov/articles/PMC10317933/) y [reglas de etiquetado de la CAA de Japón](https://www.caa.go.jp/policies/policy/food_labeling/quality/genetically_modified/).

---

## Capítulo 9: Clima, seguridad alimentaria e investigación agrícola

### 9.1 Población y demanda de alimentos
La ONU proyecta unos 9.700 millones de personas en 2050. Una previsión de la FAO de 2017 estimó que para atender la demanda habría que producir alrededor de un 50 % más de alimentos, piensos y biocombustibles en 2050 que en 2012. Las cifras varían según el año de referencia y la medida; no constituyen un objetivo mínimo universal de producción.

### 9.2 Efectos del clima en los cultivos
El IPCC evalúa que el cambio climático ya afecta a la producción y que extremos como el calor y la sequía aumentan los riesgos para el rendimiento. Los efectos dependen del cultivo, la región, la etapa de crecimiento, el agua, el suelo y la adaptación. Un único umbral térmico no describe el daño por calor en todos los cultivos, ni debe generalizarse un porcentaje fijo de tierras de regadío inutilizadas por salinidad.

### 9.3 Arroz C4: objetivos y estado de la investigación
Se investiga la incorporación al arroz y otros cultivos C3 de rutas bioquímicas y rasgos anatómicos asociados a la fotosíntesis C4. Las mejoras de rendimiento y uso del agua descritas por el proyecto C4 Rice son objetivos o predicciones, no resultados generales ya logrados en un arroz C4 completo. Hay prototipos metabólicos y anatómicos parciales; combinar los rasgos y demostrar sus ventajas en campo sigue siendo un reto.

### 9.4 Fertilizantes nitrogenados y fijación biológica
La producción de amoníaco representa cerca del 2 % del consumo final mundial de energía y sustenta los fertilizantes minerales de nitrógeno. La gestión inadecuada del nitrógeno también puede afectar al clima y al agua. Se estudia trasladar a los cereales mecanismos de simbiosis entre leguminosas y rizobios, además de usar microbios fijadores. Estas vías aún no hacen que los cereales prescindan del fertilizante; los resultados de productos microbianos dependen del cultivo, el suelo, el clima, el manejo y el diseño del ensayo.

### 9.5 Adaptación a sequía y salinidad
Se investigan rasgos de estomas, raíces y transporte de iones mediante mejora vegetal e ingeniería genética. La tolerancia depende del entorno y de la etapa de crecimiento, y puede implicar compromisos con el rendimiento. Un gen concreto no vuelve un cultivo automáticamente resistente a la sequía ni apto para riego con agua de mar; hay que evaluar el desempeño en campo y sus efectos ambientales.

Fuentes: [proyecciones de la ONU](https://www.un.org/en/desa/world-population-reach-8-billion-15-november-2022), [FAO](https://www.fao.org/3/i6583e/i6583e.pdf), [IPCC](https://www.ipcc.ch/report/ar6/wg2/chapter/chapter-5/), [objetivos del arroz C4](https://c4rice.com/project-goal/), [actualizaciones del proyecto](https://c4rice.com/our-news/) e [IEA sobre amoníaco](https://www.iea.org/reports/ammonia-technology-roadmap/executive-summary).

---

## Capítulo 10: Investigación en edición genómica y agricultura molecular

### 10.1 Domesticación de novo de plantas silvestres
Investigadores han usado CRISPR para editar varios loci relacionados con la domesticación en tomates silvestres, con el fin de añadir rasgos agrícolas y conservar algunas características útiles. Dos estudios de 2018 observaron cambios en rasgos como el tamaño y número de frutos y la arquitectura de la planta; algunas líneas editadas conservaron resistencia a enfermedades o tolerancia a la sal. Son pruebas de concepto en generaciones editadas, no variedades comerciales equivalentes a los tomates modernos creadas en una sola generación. El rendimiento, la calidad y la estabilidad requieren más mejora y ensayos de campo.

### 10.2 Agricultura molecular: producción de proteínas en plantas
La agricultura molecular usa plantas o células vegetales para producir proteínas farmacéuticas o alimentarias. Es una posible plataforma, pero no necesariamente más rápida o barata: siguen siendo importantes la purificación, la consistencia de fabricación, la evaluación de seguridad y eficacia, la autorización y la ampliación de escala.

Canadá autorizó en 2022 Covifenz, una vacuna contra la COVID-19 elaborada con partículas similares a virus producidas en plantas; la autorización se canceló a petición del patrocinador en marzo de 2023. Producir una proteína en plantas y mantener un producto disponible son cuestiones distintas. Los anticuerpos y las proteínas alimentarias vegetales también necesitan evaluación específica.

Fuentes: [domesticación de novo del tomate (2018)](https://www.nature.com/articles/nbt.4272), [edición de tomate silvestre (2018)](https://www.nature.com/articles/nbt.4273) y [Health Canada: estado de Covifenz](https://covid-vaccine.canada.ca/covifenz/product-details).

---

## Conclusión: Armonizando la razón científica y la sostenibilidad

La biotecnología vegetal ofrece métodos para estudiar y desarrollar características que pueden ser difíciles de obtener con otros enfoques de mejora. Sin embargo, los rasgos y beneficios resultantes dependen del cultivo, la característica, el entorno y las condiciones de producción. Por ello, la seguridad y los efectos ambientales deben evaluarse para cada producto y uso previsto, y seguirse después de su introducción. Los retos de la alimentación, el clima y la sostenibilidad requieren combinar el mejoramiento vegetal con prácticas agrícolas, acceso equitativo y protección de los ecosistemas.
