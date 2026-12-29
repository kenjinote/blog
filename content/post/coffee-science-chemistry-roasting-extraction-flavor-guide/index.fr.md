---
title: "La Science du Café : Fermentation, Thermodynamique de Torréfaction, Hydrodynamique d'Extraction et Chimie des Arômes"
slug: "coffee-science-chemistry-roasting-extraction-flavor-guide"
date: 2026-10-14T00:30:00+09:00
image: "eyecatch.jpg"
math: true
draft: false
tags:
  - "Science du café"
  - "Chimie organique"
  - "Mécanique des fluides"
  - "Thermodynamique"
  - "Génie alimentaire"
  - "Neurosciences sensorielles"
categories:
  - "Chimie et Physique"
  - "Sciences alimentaires"
description: "Un traité scientifique complet : morphologie de la cerise, fermentation anaérobie, cinétique de Maillard, écoulement en milieu poreux (Darcy), TDS et chimie de l'eau SCA."
---

---
Une tasse de café résulte de changements biologiques, post-récolte, thermiques, chimiques et sensoriels. Les modèles de transfert thermique, d’écoulement et de diffusion décrivent certaines étapes, mais simplifient un système qui dépend aussi du café, de la torréfaction, de l’eau, du matériel et de la méthode d’infusion.

```mermaid
flowchart TD
 A[Café vert et précurseurs] --> B[Transformation et fermentation]
 B --> C[Torréfaction et réactions chimiques]
 C --> D[Mouture et écoulement poreux]
 D --> E[Extraction et composition de l’eau]
 E --> F[Olfaction, goût et sensations en bouche]
```

---

### 1. Structure de la cerise et composition du grain

#### 1.1 Couches de la cerise de café

La cerise de café comprend plusieurs tissus qui évoluent au cours de la maturation et de la transformation :

1. **Exocarpe :** peau extérieure du fruit.
2. **Mésocarpe :** pulpe contenant de l’eau, des sucres et des acides organiques.
3. **Mucilage :** couche riche en pectines qui entoure les graines.
4. **Endocarpe (parche) :** enveloppe protectrice de la graine.
5. **Pellicule argentée :** fine enveloppe qui peut se détacher en partie pendant la torréfaction.
6. **Endosperme :** graine qui, après transformation et séchage, est commercialisée comme café vert.

```mermaid
flowchart TD
 A[Exocarpe] --> B[Mésocarpe]
 B --> C[Mucilage]
 C --> D[Endocarpe : parche]
 D --> E[Pellicule argentée]
 E --> F[Endosperme : grain de café]
```

#### 1.2 Arabica et canephora (robusta) : comparaison générale

*Coffea arabica* et *Coffea canephora* (généralement appelée robusta dans le commerce) présentent en moyenne des différences génétiques et chimiques. Les ordres de grandeur ci-dessous sont tirés de publications sur le café vert ; ils varient selon la variété, l’origine, la récolte et la méthode d’analyse, et ne suffisent pas à prédire le goût d’une tasse.

| Composant (env. % de matière sèche) | Arabica | Canephora/robusta |
| :--- | :---: | :---: |
| Nombre de chromosomes | 2n = 4x = 44 | 2n = 2x = 22 |
| Saccharose | env. 6–9 | env. 3–7 |
| Caféine | env. 0,8–1,4 | env. 1,7–4,0 |
| Acides chlorogéniques | env. 6,7–9,2 | env. 7,1–12,1 |
| Trigonelline | env. 0,6–1,2 | env. 0,3–0,9 |

En moyenne, le canephora contient davantage de caféine et d’acides chlorogéniques, tandis que l’arabica contient souvent davantage de saccharose et de trigonelline. Ce sont des tendances, pas des règles applicables à chaque lot. [Revue sur la composition du café vert](https://www.mdpi.com/2078-1547/7/2/19).

---

### 2. Traitement post-récolte et fermentation microbienne

#### 2.1 Procédé lavé : dégradation des pectines

Le procédé lavé retire la pulpe et une partie du mucilage. Des enzymes telles que la pectine méthylestérase (PME) et la polygalacturonase (PG) participent à la dégradation des structures pectiques. Les réactions sont schématisées ainsi :

$$\text{Pectine méthylée}\xrightarrow{\text{PME}}\text{acide pectique}+\text{méthanol}$$

$$\text{Acide pectique}\xrightarrow{\text{PG}}\text{chaînes de galacturonane plus courtes (plus solubles)}$$

Les micro-organismes, les durées et le profil en tasse varient selon les producteurs et les lots ; les espèces et arômes cités sont des exemples, non des caractéristiques garanties de tout café lavé.

#### 2.2 Procédé naturel : séchage et transferts de matière

Dans le procédé naturel, les cerises sèchent avec leur pulpe avant le retrait des graines. La vitesse de séchage dépend du climat, de l’épaisseur des couches, de la ventilation et du brassage. De l’eau et des substances solubles peuvent migrer dans le fruit, tandis que des micro-organismes transforment certains substrats. L’ampleur de ces phénomènes varie ; le procédé ne garantit pas à lui seul un goût fruité ni un corps particulier.

#### 2.3 Fermentation anaérobie contrôlée

Dans une cuve fermée, les échanges d’oxygène sont limités. Levures et bactéries peuvent transformer les sucres en acides et en composés volatils. La formation de lactate à partir du glucose peut être représentée de façon simplifiée :

$$\text{C}_6\text{H}_{12}\text{O}_6\xrightarrow{\text{glycolyse}}2\,\text{CH}_3\text{COCOO}^-+2\,\text{H}^+\xrightarrow{\text{LDH}}2\,\text{CH}_3\text{CH(OH)COO}^-\quad(\text{lactate})$$

Cette équation illustre une voie et ne décrit pas toutes les fermentations. La température, la durée, le pH, l’hygiène, la gestion de l’oxygène et la matière première influencent le résultat ; une fermentation anaérobie ne garantit pas des arômes précis.

```mermaid
flowchart LR
 A[Sucres et autres substrats] --> B[Activité microbienne]
 B --> C[Acides et composés volatils]
 B --> D[Variations de chaleur, de pH et de gaz]
 C --> E[Séchage et évolution du grain]
 D --> E
```

---

### 3. Ingénierie de la torréfaction et transfert thermique

#### 3.1 Modes de transfert de chaleur

Pendant la torréfaction, la chaleur atteint le grain par contact, convection et rayonnement. Un bilan simplifié s’écrit :

$$\dot{Q}_{\text{total}}=\dot{Q}_{\text{conduction}}+\dot{Q}_{\text{convection}}+\dot{Q}_{\text{rayonnement}}$$

$$\dot{Q}_{\text{conduction}}=h_{\text{contact}}A_{\text{contact}}(T_{\text{tambour}}-T_{\text{grain}})$$

$$\dot{Q}_{\text{convection}}=h_{\text{convection}}A_{\text{grain}}(T_{\text{air}}-T_{\text{grain}})$$

$$\dot{Q}_{\text{rayonnement}}=\sigma\epsilon_{\text{grain}}A_{\text{grain}}(T_{\text{paroi}}^4-T_{\text{grain}}^4)$$

La part relative de chaque mode dépend du torréfacteur, de la circulation d’air, de la taille du lot et de la méthode de mesure.

#### 3.2 Conduction interne et premier crack

Une approximation sphérique simplifiée du transfert radial de chaleur dans le grain est :

$$\rho(t)c_p(T)\frac{\partial T}{\partial t}=\frac{1}{r^2}\frac{\partial}{\partial r}\left(k(T)r^2\frac{\partial T}{\partial r}\right)+\dot{q}_{\text{réaction}}(T)$$

Pendant la torréfaction, le grain perd de l’eau, produit des gaz et voit sa structure poreuse évoluer. L’assouplissement de la paroi cellulaire est parfois décrit par une transition vitreuse ; sa température dépend toutefois de l’humidité, de la composition et de la méthode de mesure. Le premier crack désigne des événements sonores associés à des changements structurels ; leur température et leur moment varient selon les grains et les torréfacteurs. [Étude de la porosité et des propriétés thermophysiques du café pendant la torréfaction](https://doi.org/10.1016/j.jfoodeng.2024.112096).

#### 3.3 RoR et DTR

Le **Rate of Rise (RoR)** décrit la dérivée temporelle d’une température mesurée :

$$\text{RoR}=\frac{\mathrm{d}T_b}{\mathrm{d}t}\quad[ ^\circ\mathrm{C/min}]$$

Le **Development Time Ratio (DTR)** est la part du temps total de torréfaction qui suit le premier crack :

$$\text{DTR}=\frac{t_{\text{total}}-t_{\text{premier crack}}}{t_{\text{total}}}\times100\quad[\%]$$

Ces indicateurs servent à décrire et comparer des profils ; aucun ne prédit à lui seul la qualité sensorielle.

```mermaid
flowchart LR
 A[Perte d’humidité] --> B[Réactions et changements structurels]
 B --> C[Premier crack : événements sonores]
 C --> D[Développement jusqu’à la sortie]
 D --> E[Résultat lié aussi au grain et au profil]
```

---

### 4. Réactions chimiques pendant la torréfaction

#### 4.1 Réaction de Maillard et dégradation de Strecker

La réaction de Maillard implique des sucres réducteurs et des composés aminés. La dégradation de Strecker peut former des aldéhydes à partir d’acides aminés. L’équation suivante est schématique et ne constitue pas un bilan complet :

$$\text{R-CH(NH}_2\text{)COOH}+\text{R'-CO-CO-R''}\longrightarrow\text{R-CHO}+\text{CO}_2+\text{R-CH(NH}_2\text{)-CO-R''}$$

Les produits dépendent des précurseurs, du temps, de la température et de l’activité de l’eau.

#### 4.2 Caramélisation et transformations des sucres

À température élevée, les sucres subissent diverses transformations thermiques. Les produits dépendent du temps, de la température, de l’eau disponible et de la matrice du grain. Les arômes de caramel ne s’expliquent pas par une seule molécule ni par une température fixe.

#### 4.3 Acides chlorogéniques et amertume

Les acides chlorogéniques se transforment pendant la torréfaction et peuvent former des lactones et d’autres produits de dégradation. Ils contribuent à l’amertume, mais celle-ci et l’astringence ont plusieurs origines. Les plages de température parfois associées à ces transformations sont approximatives et varient selon le café et le profil ; ce ne sont pas des seuils universels.

```mermaid
flowchart TD
 A[Sucres et composés aminés] --> B[Réactions de Maillard et de Strecker]
 C[Sucres] --> D[Caramélisation et dégradation]
 E[Acides chlorogéniques] --> F[Lactones et autres produits]
 B --> G[Profil complexe d’arômes et de saveurs]
 D --> G
 F --> G
```

---

### 5. Mouture et écoulement en milieu poreux

#### 5.1 Distribution granulométrique

La mouture produit des particules de tailles variées. Les particules fines ont une surface spécifique plus grande ; les particules grossières présentent d’autres distances de transport. La distribution dépend du moulin, de son réglage, du grain et de la mesure : elle n’est pas toujours bimodale.

```mermaid
flowchart LR
 A[Grain de café] --> B[Mouture]
 B --> C[Grosses particules : trajets plus longs]
 B --> D[Particules fines : surface spécifique accrue]
 C --> E[Extraction dans le même lit]
 D --> E
```

#### 5.2 Loi de Darcy et relation de Kozeny-Carman

Dans des conditions simplifiées, la loi de Darcy décrit l’écoulement à travers un lit poreux :

$$Q=\frac{-k_pA}{\mu}\frac{\Delta P}{L}$$

Une relation idéalisée pour la perméabilité est :

$$k_p=\frac{\epsilon^3}{K_{\text{CK}}S_v^2(1-\epsilon)^2}$$

Un lit de café réel est hétérogène : ces équations sont des modèles et ne prédisent pas exactement chaque infusion.

#### 5.3 Canaux d’écoulement et extraction inégale

Des fissures, une répartition irrégulière du café ou des différences locales de densité peuvent créer des trajets de résistance hydraulique différente. Ces effets peuvent réduire l’uniformité de l’extraction ; leur ampleur dépend de la mouture, de la dose et de l’écoulement.

```mermaid
flowchart LR
 A[Répartition irrégulière ou fissure] --> B[Résistances locales différentes]
 B --> C[Trajets d’écoulement distincts]
 C --> D[Contact inégal avec l’eau]
```

---

### 6. Extraction et transfert de matière

#### 6.1 Diffusion interne selon la deuxième loi de Fick

Un modèle simplifié de diffusion radiale dans une particule sphérique est :

$$\frac{\partial C}{\partial t}=D_{\text{eff}}\left(\frac{\partial^2C}{\partial r^2}+\frac{2}{r}\frac{\partial C}{\partial r}\right)$$

La diffusivité effective peut regrouper porosité, constrictivité et tortuosité du trajet :

$$D_{\text{eff}}=D_0\frac{\epsilon_pK_c}{\tau}$$

Pour les solutions diluées, la relation de Stokes-Einstein décrit la dépendance de la diffusion à la température, à la viscosité et à la taille hydrodynamique :

$$D_0=\frac{k_BT}{6\pi\mu r_H}$$

Ces modèles simplifient la structure du grain et la composition évolutive de la boisson.

#### 6.2 Cinétique des composés extraits

La solubilité, la taille moléculaire, la température, l’écoulement et la structure des particules influencent le passage des composés dans la boisson. Il n’existe pas de séquence temporelle stricte qui prédise le résultat sensoriel de chaque infusion.

```mermaid
flowchart LR
 A[L’eau mouille les particules] --> B[Les substances accessibles se dissolvent]
 B --> C[Diffusion depuis l’intérieur]
 C --> D[Temps, température et débit modifient le profil]
```

---

### 7. Mesure : TDS et rendement d’extraction

#### 7.1 Solides dissous et réfractométrie

Le TDS estime la proportion de matières dissoutes dans la boisson. En fraction massique, on peut l’écrire de façon simplifiée :

$$\text{TDS}=\frac{M_{\text{solutés}}}{M_{\text{boisson}}}\times100\quad[\%]$$

Un réfractomètre estime la concentration à partir du comportement de la lumière ; le résultat dépend de l’étalonnage et de la température de l’échantillon :

$$n_{\text{liquide}}=n_{\text{prisme}}\sin\theta_c$$

#### 7.2 Définition mathématique du rendement d’extraction (EY)

Le rendement estime la part de la dose de café sec transférée dans la boisson sous forme de matière dissoute :

$$\text{EY}=\frac{M_{\text{boisson}}\times\text{TDS}}{M_{\text{dose}}}\quad[\%]$$

Les plages de référence peuvent aider à comparer des recettes, mais ne constituent ni un optimum universel ni une garantie de préférence sensorielle.

```mermaid
flowchart TD
 A[Dose et eau] --> B[Préparer et homogénéiser l’échantillon]
 B --> C[Mesurer le TDS avec un appareil étalonné]
 C --> D[Calculer l’EY à partir de la masse et de la dose]
 D --> E[Goûter le résultat selon la méthode]
```

---

### 8. Chimie de l’eau et équilibre acido-basique

#### 8.1 Calcium, magnésium et composés du café

Les minéraux dissous peuvent influer sur les interactions et l’extraction. Leur effet dépend de la concentration, de la composition globale de l’eau, du café et de la méthode. Les règles simplifiées du type « magnésium pour l’arôme, calcium pour le corps » ne sont pas universelles.

#### 8.2 Le bicarbonate comme tampon

Le bicarbonate peut réagir avec les acides et atténuer les variations de pH. Un équilibre simplifié s’écrit :

$$\text{HCO}_3^-+\text{H}_3\text{O}^+\rightleftharpoons\text{H}_2\text{CO}_3+\text{H}_2\text{O}\rightleftharpoons2\,\text{H}_2\text{O}+\text{CO}_2\uparrow$$

L’acidité perçue dépend de l’eau, du café et de la méthode de préparation pris ensemble.

#### 8.3 Recommandations historiques de la SCA sur l’eau

Les recommandations publiées se rapportent à une édition donnée et ne doivent pas être présentées comme un optimum chimique intemporel. Une spécification historique de la Specialty Coffee Association of America (SCAA), publiée en 2009, indiquait un TDS de 75–250 mg/L (cible 150 mg/L), une dureté calcique de 17–85 mg/L (cible 68 mg/L), une alcalinité proche de 40 mg/L en équivalent CaCO₃ et un pH de 6,5–7,5 (cible 7,0). Il convient de consulter l’édition en vigueur avant toute application formelle. [Document historique sur l’eau, 2009](https://static1.squarespace.com/static/587af1d4db29d69a1a226b95/t/62d5e2682f806f1ecf0501d4/1658184296410/SCAE%2Bwater-standards.pdf).

```mermaid
flowchart TD
 A[Eau de préparation] --> B[Calcium et magnésium : interactions]
 A --> C[Bicarbonate : capacité tampon]
 B --> D[Composition globale]
 C --> D
 D --> E[Extraction et perception dépendent aussi du café et de la méthode]
```

---

### 9. Composés aromatiques et perception sensorielle

#### 9.1 Composés volatils et seuils olfactifs

L’impact olfactif dépend de la concentration, du seuil et de la matrice de mesure. Les valeurs approximatives dans l’air ci-dessous sont rapportées dans des revues ; elles peuvent varier selon la source et la méthode.

| Composé | Descripteur aromatique courant | Seuil approximatif dans l’air |
| :--- | :--- | :---: |
| 2-furfurylthiol | café torréfié, note soufrée | 0,01–0,02 ng/L |
| 2-éthyl-3,5-diméthylpyrazine | torréfié, fruits à coque | 0,007–0,014 ng/L |
| 3-méthylbutanal | malté, fruité | 2–4 ng/L |
| 4-vinylgaïacol | épicé, clou de girofle | 0,4–0,8 ng/L |

Les seuils seuls ne mesurent ni la qualité globale ni la fraîcheur du café. [Revue sur les arômes du café et les seuils olfactifs](https://pmc.ncbi.nlm.nih.gov/articles/PMC8346979/). Une étude relie les changements du 2-furfurylthiol à des réactions pendant le stockage ; sa diminution n’explique pas à elle seule toutes les évolutions de fraîcheur. [Étude sur les thiols et les mélanoïdines](https://pubmed.ncbi.nlm.nih.gov/11782201/).

#### 9.2 Voies orthonasale et rétronasale

La perception orthonasale se produit lorsqu’on hume le café dans la tasse. La perception rétronasale apparaît lorsque des composés volatils passent de la bouche à la cavité nasale pendant la dégustation et la déglutition. Le cerveau intègre l’odorat, le goût et les sensations en bouche pour former l’expérience aromatique.

```mermaid
flowchart LR
 A[Café dans la tasse] --> B[Olfaction orthonasale]
 A --> C[Goût et sensations en bouche]
 C --> D[Olfaction rétronasale pendant la dégustation]
 B --> E[Intégration sensorielle]
 D --> E
 C --> E
```

#### 9.3 La roue des saveurs WCR/SCA

La Coffee Taster's Flavor Wheel, élaborée en collaboration avec World Coffee Research et la Specialty Coffee Association en 2016, propose un vocabulaire commun pour décrire des impressions sensorielles. C’est un outil de communication et d’étalonnage, non un instrument qui mesure le goût ou transforme une impression subjective en fait chimique. [Page officielle de la roue des saveurs de la SCA](https://sca.coffee/store/flavor-wheel).

---

### 10. Conclusion : l’interaction de la physique et de la chimie

Les caractéristiques d’une tasse résultent de processus biologiques, microbiens, thermiques, chimiques et sensoriels qui interagissent. Les équations et les mesures décrivent certains mécanismes, mais ne remplacent ni la diversité des cafés ni la dégustation et les préférences de chacun.

## Références et lectures complémentaires

- [Composition du café vert et différences entre variétés](https://www.mdpi.com/2078-1547/7/2/19)
- [Revue sur la fermentation et les micro-organismes du café](https://doi.org/10.1016/J.AFRES.2022.100253)
- [Évolution des acides chlorogéniques pendant la torréfaction](https://pubs.acs.org/doi/10.1021/jf102110u)
- [Modèle d’extraction du café, University of California, Davis](https://escholarship.org/uc/item/8cd8n7j8)
- [Porosité et propriétés thermophysiques pendant la torréfaction](https://doi.org/10.1016/j.jfoodeng.2024.112096)
