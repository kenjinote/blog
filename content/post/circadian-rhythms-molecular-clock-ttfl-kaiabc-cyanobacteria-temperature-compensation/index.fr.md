---
title: "Comment les êtres vivants gardent un rythme proche de 24 heures : horloges biologiques et oscillations moléculaires"
description: "Introduction à l’histoire de l’horloge circadienne, au TTFL, aux oscillateurs mathématiques, à KaiABC, à la compensation thermique et aux signaux lumineux."
slug: "circadian-rhythms-molecular-clock-ttfl-kaiabc-cyanobacteria-temperature-compensation"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Science"
tags:
  - "Chronobiologie"
  - "Biologie moléculaire"
  - "Biologie des systèmes"
  - "Dynamique non linéaire"
  - "Biologie"
math: true
draft: false
---

Les êtres vivants perdent-ils la notion du jour et de la nuit lorsqu’ils restent dans une obscurité constante ? De nombreuses plantes, animaux et microorganismes étudiés conservent des rythmes internes proches de 24 heures quand on supprime les signaux quotidiens habituels. On parle de rythmes circadiens. Cela ne signifie ni que toutes les fonctions de toutes les espèces suivent la même horloge, ni que ces rythmes sont indépendants de l’environnement.

La chronobiologie pose des questions fondamentales : comment un rythme peut-il durer bien plus longtemps que les réactions chimiques qui le composent ? Comment se maintient-il ? Et pourquoi la période de certaines horloges varie-t-elle moins avec la température que la vitesse d’une réaction isolée ? Nous présentons quelques modèles et exemples en distinguant les observations expérimentales des explications théoriques.

---

## 1. De la sensitive dans l’obscurité aux mutations de la drosophile

### 1.1 L’expérience de de Mairan et la période en libre cours $\tau$

En 1729, l’astronome français Jean-Jacques d’Ortous de Mairan plaça une sensitive (*Mimosa pudica*) dans l’obscurité et observa que ses feuilles continuaient de suivre un rythme quotidien. Cette observation indiquait que leurs mouvements n’étaient pas uniquement une réponse immédiate au soleil, sans toutefois expliquer le mécanisme moléculaire de l’horloge.

Plus tard, Augustin Pyramus de Candolle, entre autres, mesura le cycle des feuilles en conditions constantes et constata qu’il pouvait différer de 24 heures. La période que conserve une horloge interne en l’absence de signaux temporels externes réguliers est appelée période en libre cours et notée $\tau$. Elle varie selon l’espèce, l’individu et les conditions expérimentales : des valeurs comme 23,5 ou 24,2 heures sont des approximations, non des constantes universelles.

La lumière, la température et les horaires des repas peuvent agir comme synchroniseurs (*Zeitgeber*) en ajustant l’horloge interne à l’environnement. La persistance d’un rythme en conditions constantes plaide en faveur d’un oscillateur endogène. Franz Halberg a forgé le terme « circadien » à partir des mots latins *circa* et *dies* (« environ un jour »).

### 1.2 Mutations du gène `period` chez la drosophile

En 1971, Ronald Konopka et Seymour Benzer ont décrit des mutations du gène `period` chez la drosophile (*Drosophila melanogaster*) qui modifiaient les rythmes quotidiens : l’une supprimait le rythme observable, une autre raccourcissait la période et une troisième l’allongeait. Ces résultats ont montré qu’un gène peut influencer le moment d’un comportement quotidien, sans pour autant réduire l’horloge à un seul gène.

Le gène a été cloné dans les années 1980, puis d’autres composants moléculaires des horloges biologiques ont été identifiés. Jeffrey Hall, Michael Rosbash et Michael Young ont reçu le prix Nobel de physiologie ou médecine 2017 pour leurs découvertes sur les mécanismes moléculaires de l’horloge circadienne, et non pour avoir résolu tous ses détails actuels.

---

## 2. Boucle de rétroaction transcription-traduction (TTFL)

### 2.1 Boucle centrale : CLOCK:BMAL1 et PER:CRY

Dans les cellules de mammifères, CLOCK et BMAL1 forment un facteur de transcription qui active notamment les gènes `Per` et `Cry` en se liant à des régions régulatrices de l’ADN, telles que les boîtes E. Après leur traduction, les protéines PER et CRY s’accumulent, interagissent avec d’autres protéines et contribuent à inhiber l’activité de CLOCK:BMAL1. Les délais de transcription, traduction, modification chimique, transport et dégradation séparent dans le temps l’activation et l’inhibition.

```mermaid
flowchart TD
 A["CLOCK:BMAL1 active la transcription"] --> B["ARNm de Per et Cry"] --> C["Traduction et accumulation de PER et CRY"] --> D["Modification et transport des protéines"] --> E["Inhibition de CLOCK:BMAL1"] --> F["Dégradation des protéines et fin de l’inhibition"] --> A
```

Des kinases comme CK1δ/ε régulent la stabilité et le calendrier de PER ; la dégradation par le protéasome intervient également. Les composants diffèrent selon les tissus et les espèces. Le modèle des mammifères n’est pas un schéma universel de tous les eucaryotes.

### 2.2 Syndrome familial de phase avancée du sommeil (FASPS)

Des variantes de gènes de l’horloge, notamment `PER2` ou `CK1δ`, ont été observées dans certaines familles présentant une phase de sommeil avancée. Une modification moléculaire peut influer sur le calendrier d’un rythme, mais son effet dépend de la variante ainsi que du contexte génétique et environnemental. Un résultat obtenu dans une famille ne doit pas être généralisé à tout le monde.

### 2.3 Boucles auxiliaires et phases d’expression génique

Les voies REV-ERB et ROR régulent `Bmal1` via des éléments RORE ; des facteurs tels que DBP et NFIL3 agissent sur d’autres gènes par des éléments D-box. Ces boucles se coordonnent avec la boucle centrale. La part des gènes dont l’expression est rythmique dépend de l’organe, de la méthode de mesure et de la définition du rythme : aucun pourcentage unique ne s’applique à tous les tissus.

---

## 3. Biologie mathématique des oscillateurs génétiques

### 3.1 Pourquoi une boucle négative à deux variables ne suffit pas

Un modèle simplifié avec un ARN messager $M$ et une protéine inhibitrice $P$ s’écrit :

$$\frac{dM}{dt} = f(P) - \gamma_M M \equiv F_1(M, P), \qquad \frac{dP}{dt} = k_s M - \gamma_P P \equiv F_2(M, P)$$

Dans une boucle négative, $f'(P)<0$. La divergence du champ vectoriel dans l’espace des phases vaut donc :

$$\nabla \cdot \mathbf{F} = \frac{\partial F_1}{\partial M} + \frac{\partial F_2}{\partial P} = -\gamma_M - \gamma_P < 0$$

Sous les hypothèses du critère de Bendixson, il n’existe pas d’orbite périodique fermée dans une région simplement connexe adaptée de ce modèle bidimensionnel si la divergence reste non nulle et de signe constant. Pour une trajectoire fermée hypothétique, le flux à travers sa frontière serait nul, le champ étant tangent à cette trajectoire. Le théorème de Green donnerait alors :

$$\iint_{\Omega} (\nabla \cdot \mathbf{F}) \, dM dP = \oint_{\Gamma} (\mathbf{F} \cdot \mathbf{n}) \, ds = 0$$

Ce résultat contredit une divergence négative partout dans la région. Il s’agit d’une conclusion sur ce modèle et ses hypothèses, pas d’une preuve que toute oscillation biologique à deux variables est impossible.

Au point d’équilibre, la matrice jacobienne est :

$$J = \begin{pmatrix} -\gamma_M & f'(P^*) \\ k_s & -\gamma_P \end{pmatrix}$$

Sa trace et son déterminant sont :

$$\operatorname{Tr}(J) = -(\gamma_M + \gamma_P) < 0, \qquad \det(J) = \gamma_M \gamma_P - k_s f'(P^*) > 0$$

Cela indique un équilibre localement stable dans le modèle linéarisé. Dans des modèles plus détaillés, l’apparition d’oscillations dépend de la structure du réseau et de ses paramètres, pas seulement du coefficient de Hill.

### 3.2 Oscillateur de Goodwin et modèle de Goldbeter

Des états intermédiaires et les délais dus aux modifications, au transport et à la dégradation permettent une dynamique plus riche qu’une boucle à deux variables. Brian Goodwin a proposé un modèle précoce d’oscillateur génétique ; Albert Goldbeter a développé des modèles de l’horloge circadienne intégrant l’ARN messager et des protéines dans le cytoplasme et le noyau. Un système simplifié est :

$$\frac{dM}{dt} = \frac{v_s K_I^n}{K_I^n + P_N^n} - v_m \frac{M}{K_m + M}, \qquad \frac{dP_C}{dt} = k_s M - v_d \frac{P_C}{K_d + P_C} - k_1 P_C + k_2 P_N, \qquad \frac{dP_N}{dt} = k_1 P_C - k_2 P_N$$

$M$ désigne l’ARN messager, $P_C$ la protéine cytoplasmique et $P_N$ la protéine nucléaire. Les paramètres décrivent la transcription, la traduction, la dégradation et le transport. C’est une version simplifiée, pas une description complète de l’horloge des mammifères.

### 3.3 Conditions d’oscillation et limites du modèle de Goodwin

Dans certaines chaînes linéaires simplifiées à trois étapes, un gain de rétroaction suffisant et un délai peuvent déstabiliser l’équilibre. Dans un cas symétrique, l’équation caractéristique peut s’écrire :

$$(\lambda + k)^3 + g = 0$$

Dans cet exemple, la condition de phase au seuil de Hopf est :

$$\cos\left(\frac{\pi}{3}\right) = \frac{1}{2} \implies \frac{g}{k^3} \ge \sec^3\left(\frac{\pi}{3}\right) = 2^3 = 8$$

Une condition telle que $n>8$ concerne une version précise du modèle de Goodwin et ses hypothèses de dégradation linéaire et de délai. Ce n’est pas une loi générale des horloges biologiques. La saturation enzymatique, des boucles supplémentaires, l’inhibition mutuelle et la séquestration stœchiométrique peuvent modifier les conditions d’oscillation. Dans un modèle d’association entre activateur et inhibiteur, la concentration libre de l’activateur peut être approximée par :

$$A_{\text{free}} = \frac{1}{2}\left[ (A_T - I_T - K_d) + \sqrt{(A_T - I_T - K_d)^2 + 4 A_T K_d} \right]$$

Une liaison forte près du point d’équivalence stœchiométrique peut produire une réponse abrupte, sans pour autant expliquer à elle seule toutes les horloges circadiennes.

---

## 4. Oscillateur KaiABC des cyanobactéries

### 4.1 Découverte des gènes `kaiABC`

Les gènes `kaiA`, `kaiB` et `kaiC` participent à la régulation circadienne de certaines cyanobactéries, notamment *Synechococcus elongatus*. Ces protéines agissent dans un réseau cellulaire qui interagit avec l’expression des gènes et les sorties de l’horloge.

### 4.2 Reconstitution de l’oscillation in vitro

En 2005, Nakajima et ses collègues ont reconstitué in vitro une oscillation de la phosphorylation de KaiC en mélangeant les protéines purifiées KaiA, KaiB et KaiC avec de l’ATP et les autres composants nécessaires à la réaction. L’ADN et l’ARNm n’étaient pas nécessaires à la reconstitution de cette oscillation biochimique précise ; les sorties de l’horloge dans la cellule impliquent toutefois d’autres processus.

### 4.3 Cycle de phosphorylation et synchronisation

Le profil de phosphorylation de KaiC évolue au cours du cycle. Ses interactions avec KaiA et KaiB influencent les transitions entre états phosphorylés et déphosphorylés ; les interactions entre molécules contribuent à synchroniser le cycle. Les détails structuraux et les vitesses dépendent du protocole expérimental : il vaut donc mieux éviter de qualifier KaiC, sans précision, d’ATPase la plus lente de la nature ou de lui attribuer une consommation d’ATP fixe dans toutes les conditions.

```mermaid
flowchart LR
 U["KaiC non phosphorylée"] --> T["Phosphorylation de Thr"] --> ST["Phosphorylation de Thr et Ser"] --> S["Déphosphorylation de Thr"] --> U
 A["KaiA"] -->|"favorise la phosphorylation à certaines phases"| U
 B["KaiB"] -->|"contribue à réguler le complexe nocturne"| ST
```

---

## 5. Compensation thermique et $Q_{10}$

### 5.1 Le paradoxe d’Arrhenius

De nombreuses réactions chimiques s’accélèrent lorsque la température augmente. L’équation d’Arrhenius décrit la dépendance de la constante de vitesse $k$ à la température absolue $T$ :

$$k(T) = A \exp\left(-\frac{E_a}{R T}\right)$$

Le coefficient thermique correspondant à une hausse de dix degrés se définit approximativement ainsi :

$$Q_{10} = \frac{k(T + 10)}{k(T)} = \exp\left(\frac{10 E_a}{R T (T + 10)}\right)$$

Pour une réaction isolée, des valeurs illustratives d’énergie d’activation et de température peuvent donner un coefficient proche de 2 ou 3. Celui-ci varie selon la réaction et la plage de température : aucune valeur ne s’applique à tous les processus.

$$Q_{10} \approx \exp\left(\frac{10 \times 60,000}{8.314 \times 300 \times 310}\right) \approx e^{0.78} \approx 2.2 \quad (\text{souvent } Q_{10} \approx 2.0\text{–}3.0)$$

La compensation thermique signifie que, dans une plage physiologique donnée, la période de certaines horloges circadiennes varie moins que la vitesse d’une réaction isolée. $Q_{10}$ n’est exactement égal à 1,0 ni pour toutes les espèces ni à toutes les températures.

$$Q_{10}^{(\tau)} = \frac{\tau(T)}{\tau(T + 10^\circ\text{C})} \approx 0.95 \text{–} 1.05 \quad (\text{proche de } 1.0)$$

### 5.2 Hypothèse de l’équilibre antagoniste

Peter Ruoff a proposé que des processus ayant des effets opposés sur la période puissent compenser leurs effets thermiques. Si $C_i^\tau$ est le coefficient de contrôle de la période d’une réaction :

$$\frac{d \ln \tau}{d T} = \sum_{i=1}^{N} \left(\frac{\partial \ln \tau}{\partial \ln k_i}\right) \frac{d \ln k_i}{d T} = \frac{1}{R T^2} \sum_{i=1}^{N} C_i^{\tau} E_{a,i}$$

Le coefficient de contrôle est défini par :

$$C_i^{\tau} \equiv \frac{\partial \ln \tau}{\partial \ln k_i} = \frac{k_i}{\tau} \frac{\partial \tau}{\partial k_i}$$

Dans le modèle considéré, on a :

$$\sum_{i=1}^{N} C_i^{\tau} = -1$$

Les contributions qui accélèrent ou ralentissent le cycle peuvent approximativement s’annuler :

$$\sum_{i=1}^{N} C_i^{\tau} E_{a,i} = \sum_{i \in \text{processus raccourcissant la période}} |C_i^{\tau}| (-E_{a,i}) + \sum_{j \in \text{processus allongeant la période}} C_j^{\tau} E_{a,j} \approx 0$$

Il s’agit d’une explication à l’échelle du réseau, et non d’une explication unique démontrée pour toutes les horloges.

### 5.3 Mécanismes associés aux protéines et aux enzymes

Des études sur KaiC montrent que son activité ATPase est liée au chronométrage de l’horloge des cyanobactéries et peut présenter une compensation thermique dans certaines conditions expérimentales. Dans les cellules de mammifères, la phosphorylation de PER2 dépendante de CK1δ/ε a été étudiée comme une contribution possible à la détermination de la période et à sa compensation thermique. Les mécanismes varient selon l’espèce et les conditions ; le sujet reste étudié.

---

## 6. Lumière, noyau suprachiasmatique et chronomédecine

### 6.1 Lumière et courbe de réponse de phase

Les cellules rétiniennes sensibles à la lumière, notamment les cellules ganglionnaires intrinsèquement photosensibles contenant de la mélanopsine, transmettent des informations au noyau suprachiasmatique (SCN) par le tractus rétinohypothalamique. La lumière peut modifier la phase de l’horloge interne. Le sens et l’ampleur du changement dépendent notamment du moment, de l’intensité et du spectre de l’exposition ; ces effets sont décrits par une courbe de réponse de phase (PRC).

### 6.2 Synchronisation du SCN et décalage horaire

Le SCN contient un réseau de neurones rythmiques. Des signaux locaux, dont VIP et AVP, contribuent à leur coordination ; les horloges périphériques répondent aussi à des signaux comme l’horaire des repas. Le décalage horaire apparaît lorsque les horloges internes ne s’adaptent pas toutes à la même vitesse à un nouveau fuseau horaire ; il ne se réduit pas à une simple différence entre le SCN et le foie ou l’intestin.

### 6.3 Chronomédecine : ce que montrent les études sur l’horaire des traitements

La chronomédecine étudie si l’heure d’administration peut modifier l’efficacité ou la toxicité d’un traitement. Les résultats cliniques varient selon la maladie, le médicament et le protocole de recherche. Une étude observationnelle menée dans un seul centre a par exemple trouvé une association entre l’horaire de certaines perfusions d’inhibiteurs de points de contrôle immunitaire et la survie de patients atteints d’un mélanome avancé ; elle ne démontre ni causalité ni effet généralisable à tous les cancers. Les décisions thérapeutiques doivent suivre les recommandations de l’équipe médicale.

---

## 7. Conclusion : des horloges moléculaires en interaction avec l’environnement

Les horloges circadiennes montrent comment des réseaux de gènes et de protéines peuvent produire des rythmes et se synchroniser avec la lumière et d’autres signaux environnementaux. TTFL et KaiABC illustrent des architectures d’oscillateur différentes ; la compensation thermique peut résulter de l’interaction de plusieurs processus. Les détails dépendent de l’espèce, du tissu et des conditions ; les résultats de laboratoire doivent être distingués des preuves cliniques.

## Références

- [Reconstitution in vitro de la phosphorylation de KaiC, *Science* (2005)](https://pubmed.ncbi.nlm.nih.gov/15831759/)
- [Activité ATPase de KaiC et horloge cyanobactérienne (2007)](https://pmc.ncbi.nlm.nih.gov/articles/PMC2042214/)
- [Phosphorylation dépendante de CK1ε/δ et période circadienne des mammifères (2009)](https://sys-pharm.m.u-tokyo.ac.jp/pdf/Isojima_2009.pdf)
- [Étude observationnelle sur l’horaire de l’immunothérapie du mélanome (2021)](https://pubmed.ncbi.nlm.nih.gov/34780711/)
- [Essai randomisé de chimio-immunothérapie dans le CPNPC avancé (2026)](https://pubmed.ncbi.nlm.nih.gov/41629425/)
