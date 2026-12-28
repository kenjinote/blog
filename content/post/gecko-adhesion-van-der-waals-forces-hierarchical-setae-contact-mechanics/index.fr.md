---
title: "Pourquoi les geckos peuvent marcher la tête en bas sur un plafond de verre : forces de van der Waals, sétules hiérarchiques et mécanique du contact"
description: "Comment les geckos se déplacent sur des parois de verre et des plafonds sans colle ni ventouse. L’article présente les forces de dispersion de London, les structures hiérarchiques des soies et spatules, la mécanique de contact JKR, l’adhésion directionnelle et le mouvement des doigts à partir d’expériences et de modèles."
slug: "gecko-adhesion-van-der-waals-forces-hierarchical-setae-contact-mechanics"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Science"
tags:
  - "Biophysics"
  - "Biomimetics"
  - "Contact Mechanics"
  - "Intermolecular Forces"
  - "Physics"
math: true
draft: false
---
## 1. D’une comparaison antique à la mécanique moderne de l’adhésion

Au livre IX, chapitre 9 de l’*Historia animalium*, Aristote (384–322 av. J.-C.) décrit un pic qui monte et descend le long d’un arbre, même la tête en bas, et le compare au « lézard gecko ». Le sujet est le pic ; il ne s’agit pas d’un récit direct d’un gecko courant la tête en bas. Nous citons ce passage comme une comparaison antique ([traduction anglaise, livre IX, chapitre 9](https://classics.mit.edu/Aristotle/history_anim.9.ix.html)).

Le gecko tokay (*Gekko gecko*) est un grand gecko, dont la taille varie selon le sexe et l’individu. Une étude de l’escalade verticale chez une autre espèce, *Hemidactylus garnotii*, rapporte une vitesse maximale de $0,77\,\text{m/s}$ et une fréquence de pas de $15\,\text{Hz}$. Une autre étude indique des intervalles typiques d’environ $20\,\text{ms}$ entre les pas. Vitesse et démarche varient selon l’espèce et les conditions ; ces valeurs ne sont pas universelles ([escalade verticale](https://pubmed.ncbi.nlm.nih.gov/16391348/), [adhésion et détachement des doigts](https://pmc.ncbi.nlm.nih.gov/articles/PMC1748224/)).

Les doigts des geckos adhèrent à sec grâce à des soies de kératine, et non à une colle liquide. L’estimation souvent citée d’environ $130\,\text{kgf}$ suppose qu’environ 6,5 millions de soies d’un gecko tokay adhèrent toutes simultanément à leur force maximale. Il s’agit d’une extrapolation théorique, et non d’une démonstration qu’un gecko puisse porter cette charge ; la force réelle dépend du nombre de soies en contact et de leur orientation ([Autumn et Peattie, 2002](https://academic.oup.com/icb/article-abstract/42/6/1081/698253)).

Comment les geckos peuvent-ils grimper sur des surfaces verticales et alterner rapidement entre adhérence et décollement ? Les sections suivantes examinent les forces de van der Waals, la mécanique du contact et le mouvement des doigts, en distinguant les estimations théoriques des performances observées.

## 2. Évaluer les hypothèses d’adhésion à la lumière des expériences

La succion, les sécrétions, le frottement simple, l’accrochage mécanique, l’électrostatique et les forces capillaires ont été proposés pour expliquer l’adhésion des geckos. Les études de 2000 et 2002 ont testé des prédictions précises ; elles n’ont pas prouvé qu’aucune autre force ne contribue dans toutes les conditions de surface, d’humidité ou de mouvement.

En 2000, une soie correctement orientée et préchargée perpendiculairement à la surface a produit une force adhésive maximale moyenne de 194 ± 25 μN (n=28) après un glissement d’environ 5 μm. La force a également été mesurée sur une surface lisse du capteur, et les résultats sont compatibles avec une adhésion intermoléculaire. Une force calculée pour l’animal entier en supposant que toutes les soies adhèrent simultanément au maximum est une extrapolation, et non une force démontrée chez un gecko. Ces résultats n’excluent pas toute contribution mécanique possible sur d’autres surfaces ([Autumn et al., 2000](https://pubmed.ncbi.nlm.nih.gov/10864324/)).

En 2002, les chercheurs ont comparé les doigts de geckos tokay vivants et des soies isolées sur des substrats très polarisables. La contrainte de cisaillement était de 0,213 ± 0,007 N/mm² sur le GaAs très hydrophobe et de 0,218 ± 0,008 N/mm² sur le Si, sans différence significative (P > 0,5). Ce résultat contredit l’idée que des ménisques d’eau capillaires soient nécessaires et soutient l’adhésion de van der Waals dans les conditions testées. Il n’exclut pas tout effet secondaire de l’humidité ([Autumn et al., 2002](https://pmc.ncbi.nlm.nih.gov/articles/PMC129431/)).

Ces résultats indiquent que la succion ou le frottement seul n’expliquent pas l’adhésion observée et que les sécrétions ne sont pas étayées comme mécanisme principal. L’attraction électrostatique et les ménisques capillaires ne sont pas non plus étayés comme explications nécessaires. Le frottement peut agir en même temps que l’adhésion ; les expériences ne montrent pas que l’accrochage mécanique sur des surfaces rugueuses ou les effets de l’humidité soient toujours nuls. Elles soutiennent une contribution importante des interactions de van der Waals à l’adhésion sèche dans les conditions étudiées.

## 3. Structure hiérarchique multi-échelle des coussinets du gecko tokay (du macro au nano)

Si les forces de van der Waals agissent entre toutes les matières, pourquoi ne pouvons-nous pas appuyer la paume contre une vitre et y adhérer comme un gecko ?

L’adhésion de van der Waals devient importante lorsque les surfaces s’approchent à une distance presque atomique. La peau et le caoutchouc peuvent sembler lisses à l’œil nu, mais leur rugosité microscopique limite le contact. L’aire réelle de contact dépend de la topographie, de la charge et de la déformabilité du matériau ; aucun pourcentage unique ne s’applique donc à toutes les surfaces de peau ou de caoutchouc.

```mermaid
flowchart TD
    L1["Gecko tokay<br/>(Gekko gecko)"] --> L2["Lamelles subdigitales<br/>4 pattes · 20 doigts<br/>~15–20 par doigt"]
    L2 --> L3["Soies<br/>(micro-poils)"]
    L3 --> L4["Ramification hiérarchique<br/>Branches intermédiaires<br/>~1–2 μm de diamètre"]
    L4 --> L5["Spatules nanométriques"]
    L5 --> L6["Chaînes de β-kératine<br/>Dipôles quantiques<br/>D₀ : ~0,3–0,4 nm<br/>Forces de London<br/>attirent les atomes<br/>du substrat"]
```

La hiérarchie relie lamelles, soies, ramifications et spatules. La figure regroupe ces éléments en grandes catégories structurelles ; les études et modèles peuvent compter différemment les niveaux de ramification.


Russell et al. (2026) ont utilisé la limite LDT définie par les tendons et extrapolé, pour les 20 doigts, une surface totale de coussinets de 402 mm², environ 5,73 millions de tiges de soies et plus de 2,33 milliards de pointes spatulées. Ce sont des estimations fondées sur un échantillon, et non des comptages directs sur l’animal entier ; les écarts avec les estimations antérieures dépendent aussi de la délimitation du coussinet et de la méthode d’extrapolation ([Russell et al., 2026](https://doi.org/10.1111/joa.70251)).

Dans la région LDT délimitée par les tendons, l’étude a relevé environ 16 000–24 000 tiges de soies/mm² ; la densité varie le long du coussinet.

Dans cette région, la longueur des soies rapportée était d’environ 50–130 μm et leur diamètre basal de 3,5–4,5 μm. Ces mesures concernent la région LDT délimitée par les tendons et ne sont pas des dimensions universelles pour chaque soie.

### 3.1 Des lamelles aux soies et aux spatules

Chaque doigt porte environ 15 à 20 replis souples superposés, appelés lamelles subdigitales. Une estimation antérieure fondée sur la surface projetée évaluait la surface totale des coussinets des quatre pattes à environ $220\,\text{mm}^2$. Les lamelles contiennent des sinus vasculaires formant un coussin de sang et un réseau de tendons latéraux lié à la flexion et à l’extension des doigts ; ces structures aident le coussinet à suivre les grandes ondulations de l’ordre du millimètre.

La surface des lamelles porte des rangées denses de fines soies, longues d’environ $30$ à $130\,\mu\text{m}$ et larges de $4{,}2$ à $5\,\mu\text{m}$. La densité estimée est d’environ 14 000 par $\text{mm}^2$. Autumn et al. (2000) estimaient environ 500 000 soies par patte, soit près de $2\times10^6$ pour quatre pattes. Le calcul surface × densité donne environ $3{,}08\times10^6$ ; le total dépend de la méthode d’estimation.

Chaque soie se ramifie plusieurs fois et se termine par environ 100 à 1 000 spatules. Une spatule terminale mesure environ $200\,\text{nm}$ de large et $5$ à $10\,\text{nm}$ d’épaisseur ; son pédoncule mesure environ $0{,}5\,\mu\text{m}$. Des extrapolations antérieures estimaient entre $2\times10^8$ et $2\times10^9$ spatules pour les quatre pattes ; l’estimation plus récente, fondée sur une autre délimitation, figure ci-dessus. Ce sont des estimations d’étude, pas une valeur fixe pour chaque animal.

Dans la région LDT délimitée par les tendons, Russell et al. (2026) ont estimé environ 250 à 560 extrémités spatulées par soie, avec une augmentation de la partie proximale vers la partie distale du coussinet. Il est difficile d’isoler et de compter les extrémités de chaque soie ; cette estimation reste donc approximative.

### 3.2 Module effectif et critère de Dahlquist : modèle et mesures

Le critère de Dahlquist est une règle empirique pour les adhésifs sensibles à la pression : un module de Young d’environ 100 kPa ou moins à température ambiante et à 1 Hz est associé à l’adhérence. Ce n’est ni une loi universelle ni un test direct de l’adhésion du gecko.

Un modèle simplifié assimile une soie cylindrique inclinée à une poutre en porte-à-faux et le réseau à une couche continue :

$$E_{\mathrm{eff}} = \frac{3\pi}{4\sin\alpha_0} E_{\mathrm{bulk}} \left(\frac{r}{L}\right)^2 \left(\frac{r}{s}\right)^2$$

Avec E_bulk=2 GPa, r=2,1 μm, L=100 μm, s=8,5 μm et α₀=45°, le modèle donne environ 179 kPa. C’est une estimation idéalisée, pas une mesure. Autumn et al. (2006) ont mesuré des réseaux isolés : 83 ± 4,0 kPa en compression verticale, 86 ± 4,4 kPa à +45° dans le sens naturel de traction et 110 ± 4,7 kPa à −45° dans le sens opposé. Les réseaux sont des solides élastiques à rigidité directionnelle, et non des adhésifs viscoélastiques. Une conformité totale dans toutes les directions n’est pas démontrée ([Autumn et al., 2006](https://pubmed.ncbi.nlm.nih.gov/16943496/)).

### 3.3 Mesures sur une soie et extrapolations théoriques à l’animal entier

Dans leur article de 2000 publié dans *Nature*, Autumn, Liang (Y. A. Liang), Kenny et Full ont utilisé un capteur MEMS piézorésistif à deux axes, fabriqué par microtechnique et très sensible. Ils ont ainsi mesuré directement pour la première fois la force d’adhésion produite par une seule soie isolée à l’aide d’une pince.

- <strong>Adhésion maximale en cisaillement d’une soie (force parallèle à la surface) :</strong> Après une faible précharge normale, la soie a été tirée d’environ $5\,\mu\text{m}$ parallèlement à la surface. La force maximale mesurée était $F_{\parallel,\text{seta}} \approx 194 \pm 25\,\mu\text{N}$ (environ $200\,\mu\text{N} \approx 20\,\text{mgf}$).
- <strong>Adhésion normale au retrait d’une soie isolée :</strong> Autumn et al. (2002) ont mesuré environ $40\,\mu\text{N}$ d’adhésion normale en mettant une soie isolée en contact avec un microlevier MEMS puis en la retirant. Il ne s’agit pas d’une force de cisaillement initiale ; cette mesure diffère de la force de cisaillement maximale après environ $5\,\mu\text{m}$ de glissement.
- <strong>Extrapolation théorique de l’adhésion normale au retrait pour quatre pattes (selon le nombre estimé de soies)</strong>: Avec $F_{\perp,\text{seta}} \approx 40\,\mu\text{N}$ et $2 \times 10^6$ soies, le produit vaut :
  $$F_{\perp,\text{total}} = (2 \times 10^6) \times (40 \times 10^{-6}\,\text{N}) = 80\,\text{N} \quad (\text{environ } 8{,}2\,\text{kgf})$$
  Autumn et al. (2000) estimaient environ 500 000 soies par patte, soit près de 2 millions pour les quatre pattes. Si chaque soie exerçait simultanément la force maximale de cisaillement de $200\,\mu\text{N}$, la limite théorique serait :
  $$F_{\parallel,\text{total,max}} = (5 \times 10^5\,\text{soies/patte} \times 4\,\text{pattes}) \times 200\,\mu\text{N} = 400\,\text{N} \quad (\text{environ } 41\,\text{kgf})$$
  Une estimation distincte d’Autumn et Peattie (2002) donne $6{,}5 \times 10^6$ soies pour un gecko tokay ; sous la même hypothèse, cela donnerait $1\,300\,\text{N}$ (environ $133\,\text{kgf}$). Les estimations publiées du nombre de soies diffèrent. Ces résultats sont théoriques : ils supposent que toutes les soies touchent simultanément la surface avec une orientation optimale et ne correspondent pas à des charges mesurées.
- <strong>Comment lire cette comparaison simple des forces :</strong> Un animal de $50\,\text{g}$ pèse environ $0{,}5\,\text{N}$. En supposant arithmétiquement que chaque soie exerce une force maximale de cisaillement de $200\,\mu\text{N}$, environ 2 500 soies totaliseraient cette valeur. Ce n’est ni un facteur de sécurité mesuré ni un nombre de contacts mesuré ; les forces doivent être alignées et s’additionner. L’adhésion normale au retrait d’environ $40\,\mu\text{N}$ correspond à une autre direction et ne compte pas comme force de cisaillement soutenant le poids.

## 4. Forces de van der Waals : des molécules au contact macroscopique

L’adhésion sèche entre une spatule de gecko et du verre ou un semi-conducteur peut faire intervenir des interactions de van der Waals entre molécules. Il faut distinguer les interactions par paires de la géométrie réelle des surfaces ; les équations ci-dessous sont des modèles idéalisés.

### 4.1 Trois contributions aux interactions de van der Waals

Pour deux molécules neutres séparées par $r$, le potentiel de van der Waals regroupe les contributions de Keesom (orientation de dipôles permanents), de Debye (induction) et de London (dispersion) :
$$U_{\mathrm{vdW}}(r)=-\frac{C_{\mathrm{Keesom}}+C_{\mathrm{Debye}}+C_{\mathrm{London}}}{r^6}$$

La loi en $r^{-6}$ s’applique dans le régime non retardé, lorsque la distance est très inférieure aux longueurs d’onde caractéristiques des transitions électroniques. À des distances beaucoup plus grandes, le retard modifie la dépendance asymptotique en $r^{-7}$ (interaction de Casimir–Polder).
Les soies du gecko sont constituées de kératine, mais leur couche la plus externe ne doit pas être assimilée à une surface uniforme de β-kératine apolaire. Des études sensibles à la surface signalent un film lipidique ordonné de quelques nanomètres sur les spatules, tandis que la chimie moléculaire de la surface reste à l’étude (Rasmussen et al., 2022 ; Holler et al., 2022). Les doigts de geckos vivants étaient très hydrophobes, tout en adhérant de façon comparable à des surfaces polarisables très hydrophobes et hydrophiles (Autumn et al., 2002). Pour une paire hypothétique de molécules apolaires, les termes de Keesom et de Debye liés aux dipôles permanents s’annulent, mais la dispersion de London peut subsister ; cela ne prouve pas que l’adhésion du gecko repose uniquement sur l’interaction de London.

Les interactions moyennées sur les orientations thermiques sont décrites par les termes de Keesom et de Debye :
$$U_{\text{Keesom}}(r)=-\frac{2}{3k_BT}\frac{p_1^2p_2^2}{(4\pi\varepsilon_0)^2r^6},\qquad C_{\text{Keesom}}=\frac{2p_1^2p_2^2}{3(4\pi\varepsilon_0)^2k_BT}$$
$$U_{\text{Debye}}(r)=-\frac{p_1^2\alpha_2+p_2^2\alpha_1}{(4\pi\varepsilon_0)^2r^6},\qquad C_{\text{Debye}}=\frac{p_1^2\alpha_2+p_2^2\alpha_1}{(4\pi\varepsilon_0)^2}$$
### 4.2 Dérivation quantique de la dispersion de London

Considérons deux atomes ou molécules neutres et sphériquement symétriques, $1$ et $2$, séparés par une distance $r$ le long de l’axe $z$ ($r\gg a_0$, où $a_0$ est le rayon de Bohr, de sorte que les fonctions d’onde électroniques ne se recouvrent pas). Dans le modèle d’oscillateur de Drude de London, le nuage d’électrons de valence de chaque particule (charge effective $-e$, masse $m_e$) est représenté par un oscillateur harmonique quantique tridimensionnel isotrope, de déplacement $\hat{\mathbf{u}}_i=(\hat{x}_i,\hat{y}_i,\hat{z}_i)$, d’impulsion $\hat{\mathbf{p}}_i$ et de fréquence de résonance caractéristique $\omega_i$. On a approximativement $\hbar\omega_i\approx I_i$, où $I_i$ est le premier potentiel d’ionisation (de l’ordre de $10\,\text{eV}$).

Dans un champ électrique statique $\mathbf{E}$, la force de rappel classique $m_e\omega_i^2\mathbf{u}_i=e\mathbf{E}$ induit un moment dipolaire $\mathbf{d}_i=e\mathbf{u}_i=\frac{e^2}{m_e\omega_i^2}\mathbf{E}$. La polarisabilité électronique statique $\alpha_i$, en unités SI ($\mathbf{d}_i=\alpha_i\mathbf{E}$), est donc :

$$\alpha_i=\frac{e^2}{m_e\omega_i^2}$$

Le hamiltonien non perturbé $\hat{H}_0$ des deux oscillateurs sans interaction s’écrit :

$$\hat{H}_0=\sum_{i=1,2}\left(\frac{\hat{\mathbf{p}}_i^2}{2m_e}+\frac{1}{2}m_e\omega_i^2\hat{\mathbf{u}}_i^2\right)$$

L’état fondamental $|0,0\rangle=|0_x,0_y,0_z\rangle_1\otimes|0_x,0_y,0_z\rangle_2$ a une énergie totale de point zéro $E_{0,0}^{(0)}=\frac{3}{2}\hbar(\omega_1+\omega_2)$. La fonction d’onde gaussienne de cet état ayant une parité paire, la valeur moyenne de l’opérateur de dipôle électrique $\hat{\mathbf{d}}_i=e\hat{\mathbf{u}}_i$ est exactement nulle :

$$\langle0|\hat{\mathbf{d}}_i|0\rangle=\mathbf{0}$$

Cependant, selon le <strong>principe d’incertitude de Heisenberg ($\Delta x_i\Delta p_{x,i}\ge\hbar/2$)</strong>, le nuage électronique ne peut pas rester immobile au niveau du noyau. Il subit en permanence des <strong>fluctuations quantiques de point zéro</strong>, si bien que la variance du dipôle dans l’état fondamental n’est pas nulle :

$$\langle0|\hat{\mathbf{d}}_i^2|0\rangle=e^2\langle0|\hat{x}_i^2+\hat{y}_i^2+\hat{z}_i^2|0\rangle=3e^2\left(\frac{\hbar}{2m_e\omega_i}\right)=\frac{3}{2}\hbar\omega_i\alpha_i\neq0$$

À un instant donné, le <strong>dipôle instantané</strong> fluctuant $\hat{\mathbf{d}}_1$ de la molécule 1 crée un champ électrique $\mathbf{E}_{1\to2}$ à la position de la molécule 2 et y induit un dipôle corrélé en phase $\hat{\mathbf{d}}_2$. Le hamiltonien de perturbation électrostatique dipôle-dipôle $\hat{V}_{\text{dd}}$ le long de l’axe $z$ est :

$$\hat{V}_{\text{dd}}=\frac{\hat{\mathbf{d}}_1\cdot\hat{\mathbf{d}}_2-3(\hat{\mathbf{d}}_1\cdot\hat{\mathbf{z}})(\hat{\mathbf{d}}_2\cdot\hat{\mathbf{z}})}{4\pi\varepsilon_0r^3}=\frac{e^2}{4\pi\varepsilon_0r^3}\left(\hat{x}_1\hat{x}_2+\hat{y}_1\hat{y}_2-2\hat{z}_1\hat{z}_2\right)$$

Appliquons la théorie des perturbations de Rayleigh-Schrödinger :

- <strong>Décalage d’énergie au premier ordre $\Delta E^{(1)}$ :</strong>
  $$\Delta E^{(1)}=\langle0,0|\hat{V}_{\text{dd}}|0,0\rangle=0$$
  car $\langle0|\hat{x}_i|0\rangle=\langle0|\hat{y}_i|0\rangle=\langle0|\hat{z}_i|0\rangle=0$.
- <strong>Décalage d’énergie au deuxième ordre $\Delta E^{(2)}$ :</strong>
  $$\Delta E^{(2)}=-\sum_{(n_1,n_2)\neq(0,0)}\frac{|\langle n_1,n_2|\hat{V}_{\text{dd}}|0,0\rangle|^2}{E_{n_1,n_2}^{(0)}-E_{0,0}^{(0)}}$$
  Dans $\hat{x}_i=\sqrt{\frac{\hbar}{2m_e\omega_i}}(\hat{a}_{x,i}+\hat{a}_{x,i}^\dagger)$, l’opérateur de création ne couple l’état fondamental $|0\rangle$ qu’au premier état excité $|1\rangle$. L’élément de matrice vaut $\langle1|\hat{x}_i|0\rangle=\sqrt{\frac{\hbar}{2m_e\omega_i}}$ et le dénominateur d’excitation vaut $E_{1,1}^{(0)}-E_{0,0}^{(0)}=\hbar(\omega_1+\omega_2)$. Seuls les trois états intermédiaires doublement excités $|1_x,1_x\rangle$, $|1_y,1_y\rangle$ et $|1_z,1_z\rangle$ contribuent. La somme des carrés des facteurs directionnels est $1^2+1^2+(-2)^2=6$ :
  $$U_{\text{London}}(r)=\Delta E^{(2)}=-\frac{6e^4}{(4\pi\varepsilon_0)^2r^6}\left(\frac{\hbar}{2m_e\omega_1}\right)\left(\frac{\hbar}{2m_e\omega_2}\right)\frac{1}{\hbar(\omega_1+\omega_2)}$$

En substituant $\frac{e^2}{m_e\omega_i}=\alpha_i\omega_i$, on obtient le <strong>potentiel de dispersion de Fritz London (1930)</strong> :

$$U_{\text{London}}(r)=-\frac{3}{2}\frac{\hbar\omega_1\omega_2}{\omega_1+\omega_2}\frac{\alpha_1\alpha_2}{(4\pi\varepsilon_0)^2r^6}$$

Lorsque les fréquences caractéristiques d’excitation ou d’ionisation des deux espèces sont proches ($\omega_1\approx\omega_2=\omega_0$), l’expression prend sa forme habituelle :

$$\boxed{U_{\text{London}}(r)=-\frac{3}{4}\frac{\hbar\omega_0\alpha_1\alpha_2}{(4\pi\varepsilon_0)^2r^6}\implies C_{\text{London}}=\frac{3}{4}\frac{\hbar\omega_0\alpha_1\alpha_2}{(4\pi\varepsilon_0)^2}}$$

Cette équation a plusieurs conséquences physiques :

1. Elle est directement proportionnelle à la constante de Planck réduite $\hbar$ : la dispersion de London est une contribution quantique. Dans l’adhésion du gecko, elle constitue l’une des contributions décrites ici ; ce potentiel de paire ne détermine pas, à lui seul, l’adhésion macroscopique entre surfaces ni la capacité à grimper, qui dépendent aussi des matériaux, de la séparation et de la géométrie du contact.
2. Contrairement à l’interaction d’orientation de Keesom ($\propto1/T$), le terme idéalisé de dispersion de London ne présente pas de dépendance simple en $1/T$. Cela ne prouve pas, à lui seul, qu’un adhésif technique conserve ses performances à température cryogénique ; il faut tester le système complet, matériau et contact compris.
3. Dans le modèle d’oscillateur isotrope, la contribution de dispersion de London entre atomes et molécules polarisables ($\alpha>0$) est attractive et indépendante de l’orientation. Cela n’implique pas que toutes les paires de matériaux présentent la même force d’adhésion macroscopique.

### 4.3 Intégration de Hamaker et loi de force sphère-plan
Pour une molécule à distance $z$ au-dessus d’un demi-espace plan, puis pour une sphère de rayon $R$ face au plan, l’intégration volumique donne :
$$U_{\text{mol-plane}}(z)=-\int_z^{\infty}dz'\int_0^{\infty}\frac{C\rho_2}{(\rho_{\text{cyl}}^2+z'^2)^3}\,2\pi\rho_{\text{cyl}}\,d\rho_{\text{cyl}}=-\frac{\pi C\rho_2}{6z^3}$$
$$U_{\text{sphere-plane}}(D_0)=-\int_0^{\infty}\frac{\pi C\rho_2}{6(D_0+h)^3}\rho_1(2\pi Rh\,dh)=-\frac{\pi^2C\rho_1\rho_2R}{6D_0}=-\frac{A_HR}{6D_0}$$

Pour les solides, la constante de Hamaker dépend du matériau ; une plage indicative est $(0{,}4\text{–}4{,}0)\times10^{-19}\,\text{J}$. On utilise ici $10^{-19}\,\text{J}$ ($100\,\text{zJ}$) comme valeur représentative.

Ces intégrales conduisent à un potentiel molécule-plan en $z^{-3}$ et à un potentiel sphère-plan en $D_0^{-1}$. $A_H=\pi^2 C
ho_1
ho_2$ est la constante de Hamaker.

 Approximation de Hamaker et modèle sphère-plan

En 1937, Hamaker a intégré le potentiel moléculaire par paires sur deux corps macroscopiques. Pour une pointe sphérique de rayon $R$ à distance $D_0\ll R$ d’un plan, on obtient :
$$A_H=\pi^2C\rho_1\rho_2,\quad U_{\mathrm{sphere-plane}}=-\frac{A_HR}{6D_0},\quad |F_{\mathrm{vdW}}|=\frac{A_HR}{6D_0^2},\quad P_{\mathrm{vdW}}=\frac{A_H}{6\pi D_0^3}.$$
Avec $A_H=10^{-19}\,\mathrm{J}$, $R=100\,\mathrm{nm}$ et $D_0=0{,}35\,\mathrm{nm}$, le modèle estime la force à environ $13{,}6\,\mathrm{nN}$. Huber et al. ont mesuré environ $10\,\mathrm{nN}$ pour une spatule individuelle. Les ordres de grandeur concordent, mais le calcul dépend de paramètres supposés et d’une géométrie idéalisée ; ce n’est ni une mesure directe ni une prédiction universelle ([Huber et al. (2005)](https://doi.org/10.1098/rsbl.2004.0254)).

Le travail thermodynamique d’adhésion par unité de surface s’obtient en intégrant la pression attractive depuis l’écart d’équilibre jusqu’à l’infini :
$$W_{\text{ad}}=\int_{D_0}^{\infty}P_{\text{vdW}}(D)\,dD=\int_{D_0}^{\infty}\frac{A_H}{6\pi D^3}\,dD=\frac{A_H}{12\pi D_0^2}$$
Avec les valeurs supposées $A_H=1.0\times10^{-19}\,\text{J}$ et $D_0=0.35\,\text{nm}$, on obtient $W_{\text{ad}}\approx21.6\,\text{mJ/m}^2$ ($\gamma=W_{\text{ad}}/2\approx10.8\,\text{mJ/m}^2$). Pour un potentiel idéal de Lennard–Jones 6–12 :
$$w(D)=-\frac{A_H}{12\pi D_0^2}\left[\left(\frac{D_0}{D}\right)^2-\frac{1}{4}\left(\frac{D_0}{D}\right)^8\right],\qquad D_{\text{inst}}=3^{1/6}D_0\approx1.201D_0$$
$$\sigma_{\text{th}}\approx\frac{4}{3\sqrt{3}}\frac{W_{\text{ad}}}{D_0}\approx0.770\frac{W_{\text{ad}}}{D_0}\approx47.5\,\text{MPa}$$
Il s’agit d’une résistance théorique locale idéalisée, et non d’une mesure de l’adhésion du pied du gecko.

### 4.4 Théorie de Lifshitz et surfaces réelles

La somme par paires de Hamaker ne représente qu’approximativement les effets électromagnétiques à plusieurs corps dans les matériaux denses. La théorie de Casimir-Lifshitz décrit l’interaction des matériaux 1 et 2 à travers le milieu 3 à partir de leur réponse diélectrique. Une approximation optique courante s’écrit :
$$A_{132} \approx \frac{3}{4}k_BT\left(\frac{\varepsilon_1-\varepsilon_3}{\varepsilon_1+\varepsilon_3}\right)\left(\frac{\varepsilon_2-\varepsilon_3}{\varepsilon_2+\varepsilon_3}\right)+\frac{3\hbar\omega_e}{8\sqrt{2}}\frac{(n_1^2-n_3^2)(n_2^2-n_3^2)}{\sqrt{n_1^2+n_3^2}\sqrt{n_2^2+n_3^2}(\sqrt{n_1^2+n_3^2}+\sqrt{n_2^2+n_3^2})}.$$

Le premier terme approxime les contributions électrostatiques et polaires à fréquence nulle (Keesom et Debye). Le second approxime la dispersion optique (London), en utilisant une fréquence principale d’absorption électronique de $\omega_e\approx3\times10^{16}\,\text{rad/s}$. Cette approximation à deux termes simplifie la dépendance en fréquence ; elle ne remplace pas la réponse diélectrique complète des trois milieux. L’indice de réfraction seul ne permet donc pas de prédire univoquement l’adhésion réelle.

Ce cadre suggère des mécanismes possibles ; les expériences établissent seulement les comportements observés dans les conditions testées :

1. <strong>Pourquoi une adhésion est-elle possible sur le GaAs hydrophobe ?</strong> Le GaAs repousse l’eau, mais son indice de réfraction dans le domaine visible est relativement élevé, $n_2\approx3{,}3\text{–}3{,}8$. Dans l’approximation optique, ce contraste peut contribuer au terme de dispersion de London. Il s’agit d’une explication par le modèle. Autumn et al. (2002) ont comparé le GaAs au Si, et non au verre ; ils n’ont constaté aucune différence significative entre les contraintes de cisaillement des doigts : $0{,}213\pm0{,}007\,\text{N/mm}^2$ sur le GaAs contre $0{,}218\pm0{,}008\,\text{N/mm}^2$ sur le Si ($P>0{,}5$ ; [étude primaire](https://pmc.ncbi.nlm.nih.gov/articles/PMC129431/)).
2. <strong>Pourquoi l’adhésion est-elle faible sur le PTFE sec ?</strong> Une adhésion plus faible sur le PTFE sec a été rapportée. Son faible indice de réfraction et sa réponse de polarisation peuvent y contribuer, mais ne suffisent pas à en établir la cause. Stark et al. (2013) ont observé chez des geckos entiers une adhésion par cisaillement plus faible sur le PTFE sec et plus forte sur le PTFE immergé ([étude primaire](https://pmc.ncbi.nlm.nih.gov/articles/PMC3631644/) ; [étude de 2015](https://doi.org/10.1098/rsif.2015.0464)).
3. <strong>Comment l’adhésion change-t-elle sous l’eau ?</strong> Remplacer l’air par l’eau comme milieu 3 modifie la réponse diélectrique et l’énergie interfaciale. Stark et al. (2013) ont rapporté une baisse de l’adhésion par cisaillement sous l’eau sur les surfaces hydrophiles, aucune différence sur les surfaces de mouillabilité intermédiaire ou hydrophobes, et une adhésion plus forte sur le PTFE. Une étude de 2014 a examiné si une couche d’air (plastron) autour des coussinets digitaux superhydrophobes chasse l’eau de l’interface ([étude primaire](https://pubmed.ncbi.nlm.nih.gov/24944119/)). Ces résultats montrent que l’adhésion sous l’eau dépend de la surface et des conditions d’essai ; ils ne démontrent ni un mécanisme ni une intensité identiques pour toutes les surfaces hydrophobes.

L’indice de réfraction dans le domaine visible n’est qu’un indicateur approximatif des interactions de dispersion. Sans les réponses diélectriques dépendant de la fréquence des trois milieux, il est impossible de classer de manière univoque les constantes de Hamaker ou l’adhésion selon les surfaces. Les mesures GaAs/Si et les résultats sur le PTFE sec et humide ne déterminent ni les constantes de Hamaker exactes ni une cause unique du glissement.


## 5. Comment la division du contact peut renforcer l’adhésion : mécanique de contact JKR et principe de division du contact

Passons à la mécanique du contact qui permet d’expliquer pourquoi sa subdivision peut favoriser l’adhésion. Si l’aire apparente totale $A_0$ des coussinets reste fixe, pourquoi la répartir entre autant de spatules nanométriques ? Des estimations antérieures en comptaient environ un à deux milliards sur les quatre pattes.

L’adaptation à la rugosité microscopique des parois est une raison géométrique. Un autre élément est le résultat idéalisé d’Arzt, Gorb et Spolenak (2003) : à aire totale fixe et pour des contacts semblables, la division en $N$ contacts peut accroître la force totale d’arrachement en proportion de $\sqrt{N}$. Cette relation dépend des hypothèses du modèle et ne signifie pas que toutes les spatules réelles supportent une charge simultanément.

### 5.1 Dérivation de la force d’arrachement JKR (Johnson, Kendall et Roberts, 1971)

Dans la mécanique de contact de Hertz, l’adhésion de surface est ignorée : une sphère élastique de rayon $R$, pressée contre un substrat plan par une charge compressive $P$, forme un contact de rayon $a_{\text{Hertz}}=(3RP/4E^*)^{1/3}$. Comme elle ignore l’adhésion de surface, cette théorie ne peut supporter une charge de traction et prédit une force d’arrachement nulle. En 1971, Kenneth L. Johnson, Kevin Kendall et Alan D. Roberts ont intégré le travail thermodynamique d’adhésion $W_{\text{ad}}=\gamma_1+\gamma_2-\gamma_{12}$ à la théorie du contact élastique, dans le cadre de la mécanique de la rupture de Griffith (*Proc. R. Soc. Lond. A* 324:301–313). Pour un contact de van der Waals, on utilise ici l’estimation $W_{\text{ad}}\approx A_H/(12\pi D_0^2)\approx30\text{–}60\,\text{mJ/m}^2$. Le module effectif vaut $E^*=\left((1-\nu_1^2)/E_1+(1-\nu_2^2)/E_2\right)^{-1}$.

L’énergie totale réunit la déformation élastique, le potentiel de la charge appliquée et l’énergie de surface gagnée lors de la formation d’une aire de contact $\pi a^2$ : $U_S=-\pi a^2W_{\text{ad}}$. La minimisation de l’énergie totale par rapport au rayon de contact donne l’équation d’équilibre JKR :

$$a^3 = \frac{3 R}{4 E^*} \left( P + 3\pi W_{\text{ad}} R + \sqrt{6\pi W_{\text{ad}} R P + (3\pi W_{\text{ad}} R)^2} \right)$$

Même sans charge extérieure ($P=0$), l’énergie de surface crée un contact fini, $a_0=(9\pi W_{\text{ad}}R^2/2E^*)^{1/3}$. Quand la traction augmente ($P<0$), la solution devient instable lorsque le discriminant de la racine atteint zéro :

$$6\pi W_{\text{ad}}RP_{\text{crit}}+(3\pi W_{\text{ad}}R)^2=0 \implies P_{\text{crit}}=-\frac{3}{2}\pi W_{\text{ad}}R$$

La force maximale d’arrachement d’un contact sphérique est donc $F_{\text{JKR}}^{(1)}=\frac{3}{2}\pi W_{\text{ad}}R$. Dans la limite DMT, applicable à des contacts plus rigides et de plus petit rayon, le coefficient devient $2\pi W_{\text{ad}}R$. JKR et DMT prédisent une dépendance linéaire au rayon ; dans le régime intermédiaire de Maugis–Dugdale (1992), le coefficient varie. Il ne faut donc pas étendre la même loi d’échelle sans vérifier que les contacts restent dans le même régime.

### 5.2 Dérivation de l’amplification $\sqrt{N}$ par division du contact

Considérons un coussinet sphérique de rayon apparent $R_0$ et d’aire projetée $A_0=\pi R_0^2$. Sa force d’arrachement JKR vaut $F_{\text{JKR}}^{(1)}=\frac{3}{2}\pi W_{\text{ad}}R_0$. Si la même aire est divisée en $N$ sous-contacts sphériques semblables de rayon $r_N$, tout en conservant la fraction d’occupation de surface :

$$N\pi r_N^2=\pi R_0^2 \implies r_N=\frac{R_0}{\sqrt{N}}$$

La force de chaque sous-contact devient $f_i=\frac{3}{2}\pi W_{\text{ad}}r_N=F_{\text{JKR}}^{(1)}/\sqrt{N}$. Si les $N$ sous-contacts agissent en parallèle et se partagent la charge, la force totale idéale est :

$$F_{\text{total}}(N)=Nf_i=\sqrt{N}\,F_{\text{JKR}}^{(1)}$$

Dans ce modèle idéal, diviser le contact en $10^9$ éléments multiplie donc la force par $\sqrt{10^9}\approx31\,623$. Géométriquement, le périmètre total passe de $2\pi R_0$ à $N\,2\pi r_N=\sqrt{N}\,2\pi R_0$. Cette déduction suppose une aire apparente et des conditions de surface comparables ; elle ne garantit pas que tous les contacts réels portent simultanément une charge ni que le facteur subsiste lorsque les contacts changent de régime mécanique.

À titre d’exemple, $N=100$ donne le facteur idéal $\sqrt{100}=10$ ; $N=10\,000$ donne $\sqrt{10^4}=100$.

### 5.3 Mise à l’échelle allométrique dans les structures adhésives comparées

Sous une mise à l’échelle géométrique isométrique, la masse corporelle $m$ croît comme le cube d’une longueur caractéristique $L$ ($m\propto L^3$), tandis que l’aire du coussinet suit $A_0\propto L^2\propto m^{2/3}$. Pour que la force JKR idéale ($F_{\text{total}}\propto\sqrt{N}R_0$) suive le poids, il faut $N\propto m^{4/3}$. La densité surfacique des contacts terminaux $\rho_A=N/A_0$ suit alors :

$$\rho_A\propto m^{2/3},\qquad d_{\text{tip}}\propto\rho_A^{-1/2}\propto m^{-1/3}$$

Arzt, Gorb et Spolenak (2003) ont comparé la densité d’éléments terminaux dans des systèmes adhésifs pileux de plusieurs groupes animaux. L’ajustement publié était $\log N_A=13.8+0.699\log m$ (avec $m$ en kg, $N_A$ en $\text{m}^{-2}$ et $R=0.919$), proche de la pente théorique $2/3$. L’article ne rapporte pas de mesures sur 300 espèces : c’est une tendance de l’échantillon comparatif, pas une loi universelle. Les diamètres terminaux rapportés pour les animaux étudiés vont de $0.2$ à $5.0\,\mu\text{m}$. Le modèle relie masse et densité sous ses hypothèses ; il ne démontre pas à lui seul une trajectoire évolutive précise.

---

### 5.4 Insensibilité aux défauts et adaptation aux surfaces rugueuses fractales

Réduire davantage les contacts jusqu’à des rayons de l’ordre de $50\text{–}100\,\text{nm}$ fait apparaître trois aspects de mécanique de la rupture qui dépassent la loi idéalisée en $\sqrt{N}$.

1. **Paramètre de Tabor et transition JKR–DMT.** Le comportement adhésif de sphères élastiques dépend du paramètre sans dimension de Tabor :

$$
\mu_T = \left( \frac{R W_{\text{ad}}^2}{E^{*2} D_0^3} \right)^{1/3}
$$

Les sphères macroscopiques souples ($\mu_T \gg 5$) se rapprochent de la limite JKR ; les pointes dures à l’échelle nanométrique ($\mu_T \ll 0{,}1$) se rapprochent de la limite DMT. Pour une division idéalisée à aire projetée totale et conditions de surface identiques, la loi en $\sqrt{N}$ ne se déduit que si tous les contacts restent dans le même régime. Dans la transition de Maugis–Dugdale, le coefficient dépend du paramètre de transition, qui peut lui-même varier avec la taille du contact. On ne peut donc supposer un coefficient commun ni une loi universelle en $\sqrt{N}$ entre les régimes.
Dans ces limites, les forces d’arrachement sont : JKR $F_{\text{pull}} = \frac{3}{2}\pi W_{\text{ad}}R$ et DMT $F_{\text{pull}} = 2\pi W_{\text{ad}}R$.

2. **Sensibilité réduite à la forme et insensibilité aux défauts (Gao et Yao, 2004).** À grande échelle, les contraintes se concentrent au bord des contacts et à la pointe des microfissures ; une fissure interfaciale peut ainsi se propager bien en dessous de la résistance théorique d’adhésion $\sigma_{\text{th}} \approx W_{\text{ad}}/D_0 \approx 20\text{–}100\,\text{MPa}$. Gao et Yao ont étudié la sensibilité de l’adhésion de fibres cylindriques à la forme de leur extrémité. Leur modèle donne le rayon critique :

$$
r \le r_{\text{crit}} = \frac{8}{\pi} \frac{E^* W_{\text{ad}}}{\sigma_{\text{th}}^2}
$$

Avec les valeurs d’exemple $E^* \approx 2\,\text{GPa}$, $W_{\text{ad}} \approx 30\,\text{mJ/m}^2$ et $\sigma_{\text{th}} \approx 30\,\text{MPa}$, on obtient :

$$
r_{\text{crit}} \approx \frac{8}{\pi} \frac{(2 \times 10^9\,\text{Pa})(0.03\,\text{J/m}^2)}{(3 \times 10^7\,\text{Pa})^2} \approx 1.7 \times 10^{-7}\,\text{m} = 170\,\text{nm} \quad (d_{\text{crit}} \approx 340\,\text{nm})
$$

Cette valeur dépend du modèle et des paramètres choisis ; elle n’est pas une mesure d’un seuil commun à toutes les setae. La largeur de spatule rapportée de $100\text{–}200\,\text{nm}$ est une largeur, différente du rayon critique, et ne doit pas lui être comparée directement. Le modèle prédit que les résistances adhésives de pointes idéales et de pointes avec défauts se rapprochent près de la taille critique ; il ne prouve ni l’absence de fissures dans toutes les spatules réelles ni une adaptation évolutive à cette valeur.

3. **Adaptation hiérarchique aux surfaces rugueuses et tolérance aux défauts.** Sur une plage de mesure limitée, certaines surfaces naturelles peuvent être décrites par un spectre de puissance auto-affine :

$$
C(q) \propto q^{-2(1+H)}
$$

L’exposant $H$ dépend du matériau et de la plage de longueurs d’onde mesurée. Sous ses hypothèses, le modèle hiérarchique de fibres de Yao et Gao (2006) prédit une meilleure tolérance aux défauts à plusieurs échelles de rugosité. La rupture des fibres limite toutefois la taille à laquelle cette tolérance peut être conservée. Le modèle ne prouve donc ni qu’un décollement réel ne peut jamais affecter les contacts voisins, ni qu’une défaillance de tout le système adhésif est impossible.

## 6. Adhésion directionnelle et libération du coussinet digital


### 6.1 Équation de pelage des films élastiques de Kendall (1975) : modèle général

L’équation de Kendall (1975) décrit le pelage d’un film élastique générique d’un substrat rigide, en tenant compte de son extension :

$$\left(\frac{F_{\text{peel}}}{b}\right)^2\frac{1}{2dE}+\frac{F_{\text{peel}}}{b}(1-\cos\theta)=R(\dot{c})$$

Dans cette équation, $R(\dot{c})$ désigne l’énergie de rupture interfaciale par unité de surface à la vitesse de fissure $\dot{c}$ ; elle n’est pas identique au travail thermodynamique d’adhésion et peut dépendre de cette vitesse.

Pour une avancée du front de pelage de $\Delta x$ (largeur $b$, épaisseur $d$, module $E$), les contributions sont :
1. Énergie de création de la nouvelle interface: $$\Delta U_{\text{surf}}=bR(\dot{c})\Delta x.$$
2. Énergie de déformation élastique stockée: $$\Delta U_{\text{el}}=\frac{1}{2}(bd\Delta x)E\varepsilon^2=\frac{F_{\text{peel}}^2}{2bdE}\Delta x.$$
3. Travail de la force extérieure: $$\Delta W_{\text{ext}}=F_{\text{peel}}\Delta x(1-\cos\theta)+\frac{F_{\text{peel}}^2}{bdE}\Delta x.$$
Le bilan $\Delta W_{\text{ext}}-\Delta U_{\text{el}}=\Delta U_{\text{surf}}$, divisé par $b\Delta x$, donne l’équation ci-dessus. Cette dérivation concerne le film général, pas le doigt du gecko.


Il s’agit d’un modèle général de film, qui ne constitue pas à lui seul un modèle validé du détachement des doigts du gecko.

Dans les limites du modèle général de film mince, lorsque $\theta\to0$, le terme géométrique disparaît et l’extension élastique détermine la force. Si l’on néglige l’extension, on obtient $F_{\text{peel}}/b\approx R(\dot{c})/(1-\cos\theta)$. Ces limites idéalisées ne décrivent pas quantitativement le détachement des doigts ou des sétules du gecko.

### 6.2 Adhésion par friction et angles de détachement mesurés

Autumn et al. (2006) ont mesuré des réseaux de sétules isolés et les doigts de geckos vivants. L’angle moyen de détachement était de $25{,}5\pm0{,}2^\circ$ pour un doigt vivant ($N=181$), de $24{,}6\pm0{,}9^\circ$ pour les réseaux isolés et de $30{,}0\pm0{,}27^\circ$ pour les sétules isolées. L’adhésion augmentait avec la force de cisaillement, tandis que l’angle restait presque constant dans la plage de forces testée. Les auteurs ont donc rejeté le modèle macroscopique de pelage d’un ruban pour les doigts du gecko et proposé l’adhésion frictionnelle. L’hyperextension digitale est un mouvement de libération observé, mais ne prouve pas que l’équation de Kendall prédit la force ou la durée du détachement.

```mermaid
flowchart TD
    subgraph Attach["Adhésion : adhésion frictionnelle dépendante du cisaillement"]
        A1["Le coussinet digital touche le substrat"] --> A2["Le réseau de soies est cisaillé selon sa courbure naturelle"]
        A2 --> A3["L’adhésion augmente avec la force de cisaillement"]
    end
    subgraph Detach["Libération : hyperextension observée de l’orteil"]
        D1["L’orteil s’hyperétend pendant la libération"] --> D2["Angle moyen de détachement : orteil vivant 25,5 ± 0,2°"]
        D2 --> D3["Réseau isolé : 24,6 ± 0,9° ; soie isolée : 30,0 ± 0,27°"]
    end
    Attach --> Detach
```

## 7. Auto-nettoyage à sec et applications biomimétiques (Robotique spatiale NASA JPL)


### 7.1 Auto-nettoyage par contact à sec (Hansen & Autumn, 2005)

Hansen et Autumn ont contaminé des doigts de geckos vivants et des réseaux de sétules isolés avec des microsphères de silice-alumine de rayon moyen $2{,}5\,\mu\text{m}$, puis ont mesuré la force de cisaillement lors de contacts répétés avec du verre propre. Après huit pas simulés, les doigts vivants ont récupéré en moyenne $35{,}65\%$ de la force perdue à cause de la contamination (écart-type $34{,}09\%$), soit assez pour qu’un doigt soutienne le poids du gecko. Les réseaux de sétules isolés ont récupéré en moyenne $51{,}00\%$ de la force perdue après quatre contacts simulés (écart-type $23{,}64\%$).

Les auteurs ont comparé les énergies d’interaction entre une particule sphérique et une paroi, puis entre cette particule et des spatules. Dans leur modèle, pour une particule de rayon $R_p=2{,}5\,\mu\text{m}$ et des spatules de rayon de courbure $R_s=0{,}1\,\mu\text{m}$, plus de 26 contacts simultanés avec les spatules seraient nécessaires pour que le détachement de celles-ci soit plus difficile que celui de la paroi, en supposant des constantes de Hamaker et des écarts comparables. Si les constantes diffèrent d’un facteur pouvant atteindre deux, le seuil est de 13 contacts. L’écart n’a pas été mesuré et, selon les auteurs, relativement peu de spatules touchent une même particule. Le transfert vers un substrat propre reste donc une explication fondée sur un modèle. Dans leur estimation d’une particule de $2{,}5\,\mu\text{m}$ sur la lamelle la plus distale à une fréquence de pas de 30 Hz, la force d’inertie exercée sur la particule était plus de deux ordres de grandeur inférieure à l’adhésion d’une seule spatule. Le mouvement du pied à lui seul n’explique donc pas le mécanisme élémentaire de nettoyage. Des mouvements des doigts comme l’hyperextension peuvent néanmoins aider à faire glisser ou rouler les particules ; les interactions entre la particule et le substrat expliquent le mécanisme sous-jacent.

### 7.2 Adhésifs inspirés du gecko et préhenseurs spatiaux

1. <strong>Micropiliers microfabriqués (Geim et al., 2003)</strong> : Andre Geim et ses collègues ont fabriqué des micropiliers en polyimide et montré une petite figurine de Spider-Man maintenue sur du verre.

2. <strong>Escalade humaine d’un mur de verre (Hawkes et al., 2015)</strong> : Des chercheurs de Stanford ont associé des patchs adhésifs inspirés du gecko à un mécanisme de répartition de la charge ; une personne de 70 kg a grimpé sur du verre vertical avec $140\,\text{cm}^2$ d’adhésif par main ([étude](https://doi.org/10.1098/rsif.2014.0675)). Par ailleurs, JPL indique que, lors d’un essai en avion à gravité zéro, des cibles flottantes ont été relâchées avec une « force presque nulle » ; c’est la formulation de l’agence, et non l’affirmation que la force mesurée était exactement nulle ([projet JPL](https://www-robotics.jpl.nasa.gov/what-we-do/research-tasks/gecko-like-adhesives-for-orbital-debris-applications/)). Lors d’une démonstration DARPA Z-Man distincte, une personne d’environ 99 kg a grimpé puis redescendu un mur de verre d’environ 7,6 m et transporté environ 23 kg supplémentaires lors d’un essai ([rapport DARPA](https://www.darpa.mil/news/2014/z-man-program-demonstration)).

3. <strong>Réseaux de nanotubes de carbone (Qu et al., 2008)</strong> : Des nanotubes alignés verticalement, dont les extrémités supérieures sont recourbées et enchevêtrées, ont produit une adhésion en cisaillement proche de $100\,\text{N/cm}^2$ et une adhésion normale bien plus faible, facilitant le retrait. Le résumé de l’article donne une adhésion en cisaillement presque dix fois supérieure à celle d’un pied de gecko ([étude](https://doi.org/10.1126/science.1159503)).

4. <strong>Préhenseurs NASA JPL et Astrobee sur l’ISS</strong> : JPL indique des essais sur plus de 30 types de surfaces de véhicules spatiaux et dans une chambre thermovacuum à $-60\,^{\circ}\text{C}$, sans préciser de pourcentage de performances conservées ([rapport JPL de 2014](https://www.jpl.nasa.gov/news/gecko-grippers-get-a-microgravity-test-flight/)). En 2021, la NASA a signalé un essai distinct de l’adhésif avec Astrobee à bord de l’ISS ([rapport NASA](https://www.nasa.gov/image-article/sticking-around-astrobee-tests-gecko-inspired-adhesives-space/)).

---

## 8. Conclusion : l’adhésion du gecko à plusieurs échelles

L’adhésion du gecko associe forces intermoléculaires, structures hiérarchisées, mécanique du contact et mouvements pendant la marche. Les expériences en conditions sèches étayent une contribution importante des interactions de van der Waals, sans démontrer que la rugosité, l’humidité ou d’autres facteurs environnementaux sont négligeables dans tous les cas.

Avec des paramètres supposés, le modèle de Hamaker sphère-plan donne une estimation illustrative d’environ 13,6 nN pour une spatule. Huber et al. ont mesuré par AFM environ 10 nN pour une spatule individuelle : l’accord porte sur l’ordre de grandeur, sans montrer que le modèle reproduit le contact réel. Le module effectif mesuré d’un réseau de sétules varie selon la direction de charge ; les 100 kPa de Dahlquist sont un repère empirique pour les adhésifs sensibles à la pression, pas une garantie universelle. Dans un modèle JKR idéalisé à aire totale constante, diviser le contact en N contacts plus petits donne une force proportionnelle à √N, sans prouver que toutes les spatules réelles portent simultanément la charge ni fixer la charge maximale de l’animal. Les expériences ont observé une adhésion frictionnelle dépendant du cisaillement, l’hyperextension des doigts lors du détachement et l’auto-nettoyage par contact dans des conditions précises. L’équation de Kendall est un modèle général, pas une loi mesurée de la force ou du temps de détachement du gecko.


Ces résultats montrent aussi que l’adhésion du gecko ne peut pas s’expliquer par une seule équation ou une seule propriété du matériau.
## References

1. Aristotle (c. 350 BCE). *Historia Animalium* (*History of Animals*), Book IX, Part 9.
2. Dellit, W.-D. (1934). "Zur Anatomie und Physiologie der Geckozehe." *Jenaische Zeitschrift für Naturwissenschaft*, 68, 613–656.
3. Ruibal, R., & Ernst, V. (1965). "The structure of the digital setae of lizards." *Journal of Morphology*, 117(3), 271–293.
4. London, F. (1930). "Zur Theorie und Systematik der Molekularkräfte." *Zeitschrift für Physik*, 63(3–4), 245–279.
5. Hamaker, H. C. (1937). "The London–van der Waals attraction between spherical particles." *Physica*, 4(10), 1058–1072.
6. Lifshitz, E. M. (1956). "The theory of molecular attractive forces between solids." *Soviet Physics JETP*, 2(1), 73–83.
7. Dahlquist, C. A. (1966). "Tack." In *Adhesion: Fundamentals and Practice* (pp. 143–151). McLaren and Sons, London.
8. Johnson, K. L., Kendall, K., & Roberts, A. D. (1971). "Surface energy and the contact of elastic solids." *Proceedings of the Royal Society of London. A. Mathematical and Physical Sciences*, 324(1558), 301–313. [DOI: 10.1098/rspa.1971.0141](https://doi.org/10.1098/rspa.1971.0141).
9. Kendall, K. (1971). "The adhesion and surface energy of elastic solids." *Journal of Physics D: Applied Physics*, 4(8), 1186–1195. https://doi.org/10.1088/0022-3727/4/8/320.
10. Autumn, K., Liang, Y. A., Hsieh, S. T., Zesch, W., Chan, W. P., Kenny, T. W., Fearing, R., & Full, R. J. (2000). "Adhesive force of a single gecko foot-hair." *Nature*, 405(6787), 681–685.
11. Autumn, K., Sitti, M., Liang, Y. A., Peattie, A. M., Hansen, W. R., Sponberg, S., Kenny, T. W., Fearing, R., Israelachvili, J. N., & Full, R. J. (2002). "Evidence for van der Waals adhesion in gecko setae." *Proceedings of the National Academy of Sciences (PNAS)*, 99(19), 12252–12256. [DOI: 10.1073/pnas.192252799](https://doi.org/10.1073/pnas.192252799).
12. Arzt, E., Gorb, S., & Spolenak, R. (2003). "From micro to nano contacts in biological attachment devices." *Proceedings of the National Academy of Sciences (PNAS)*, 100(19), 10603–10606. [DOI: 10.1073/pnas.1534701100](https://doi.org/10.1073/pnas.1534701100).
13. Geim, A. K., Dubonos, S. V., Grigorieva, I. V., Novoselov, K. S., Zhukov, A. A., & Shapoval, S. Y. (2003). "Microfabricated adhesive mimicking gecko foot-hair." *Nature Materials*, 2(7), 461–463. https://doi.org/10.1038/nmat917.
14. Gao, H., & Yao, H. (2004). "Shape insensitive optimal adhesion of nanoscale fibrillar structures." *Proceedings of the National Academy of Sciences (PNAS)*, 101(21), 7851–7856. https://doi.org/10.1073/pnas.0400757101.
15. Hansen, W. R., & Autumn, K. (2005). "Evidence for self-cleaning in gecko setae." *Proceedings of the National Academy of Sciences (PNAS)*, 102(2), 385–389. https://doi.org/10.1073/pnas.0408304102.
16. Huber, G., Mantz, H., Spolenak, R., Mecke, K., Jacobs, K., Gorb, S. N., & Arzt, E. (2005). "Evidence for capillarity contributions to gecko adhesion from single spatula nanomechanical measurements." *Proceedings of the National Academy of Sciences (PNAS)*, 102(45), 16293–16296.
17. Autumn, K., Dittmore, A., Santos, D., Spenko, M., & Cutkosky, M. (2006). "Frictional adhesion: a new angle on gecko attachment." *Journal of Experimental Biology*, 209(18), 3569–3579. https://doi.org/10.1242/jeb.02486.
18. Qu, L., Dai, L., Stone, M., Xia, Z., & Wang, Z. L. (2008). "Carbon nanotube arrays with strong shear binding-on and easy normal lifting-off." *Science*, 322(5899), 238–242. https://doi.org/10.1126/science.1159503.
19. Hawkes, E. W., Eason, E. V., Christensen, D. L., & Cutkosky, M. R. (2015). "Human climbing with efficiently scaled gecko-inspired dry adhesives." *Journal of the Royal Society Interface*, 12(102), 20140675. https://doi.org/10.1098/rsif.2014.0675.
20. Jiang, H., Hawkes, E. W., Fuller, C., Estrada, M. A., Suresh, S. A., Abcouwer, N., Han, A. K., Wang, S., Ploch, C. J., Parness, A., & Cutkosky, M. R. (2017). "Actuation-controlled gecko adhesive grippers for robotic manipulation on orbital debris." *Science Robotics*, 2(7), eaan4545.
21. Yao, H., & Gao, H. (2006). "Mechanics of robust and releasable adhesion in biology: Bottom–up designed hierarchical structures of gecko." *Journal of the Mechanics and Physics of Solids*, 54(6), 1120–1146. https://doi.org/10.1016/j.jmps.2006.01.002.
22. Maugis, D. (1992). "Adhesion of spheres: The JKR-DMT transition using a Dugdale model." *Journal of Colloid and Interface Science*, 150(1), 243–269. https://doi.org/10.1016/0021-9797(92)90285-T.
23. Kendall, K. (1975). "Thin-film peeling—the elastic term." *Journal of Physics D: Applied Physics*, 8(13), 1449–1452. https://doi.org/10.1088/0022-3727/8/13/005.
24. Huber, G., Gorb, S. N., Spolenak, R., & Arzt, E. (2005). “Resolving the nanoscale adhesion of individual gecko spatulae by atomic force microscopy.” *Biology Letters*, 1(1), 2–4. https://doi.org/10.1098/rsbl.2004.0254.
25. Stark, A. Y., Badge, I., Wucinich, N. A., Sullivan, T. W., Niewiarowski, P. H., & Dhinojwala, A. (2013). “Surface wettability plays a significant role in gecko adhesion underwater.” *Proceedings of the National Academy of Sciences (PNAS)*, 110(16), 6340–6345. https://doi.org/10.1073/pnas.1219317110.
26. Stark, A. Y., Dryden, D. M., Olderman, J., Peterson, K. A., Niewiarowski, P. H., French, R. H., & Dhinojwala, A. (2015). “Adhesive interactions of geckos with wet and dry fluoropolymer substrates.” *Journal of the Royal Society Interface*, 12(108), 20150464. https://doi.org/10.1098/rsif.2015.0464.
27. Russell, A. P., Delannoy, S. M., & Garner, A. M. (2026). “Integrative architecture and structural boundaries of the subdigital adhesive toe pads of Gekko gecko (Linnaeus, 1758) and guidelines for toe pad demarcation in other geckos.” *Journal of Anatomy*. First published online September 27, 2026. https://doi.org/10.1111/joa.70251.
28. Derjaguin, B. V., Muller, V. M., & Toporov, Y. P. (1975). "Effect of contact deformations on the adhesion of particles." *Journal of Colloid and Interface Science*, 53(2), 314–326. [DOI: 10.1016/0021-9797(75)90018-1](https://doi.org/10.1016/0021-9797(75)90018-1).
29. Tabor, D. (1977). “Surface forces and surface interactions.” *Journal of Colloid and Interface Science*, 58(1), 2–13. https://doi.org/10.1016/0021-9797(77)90366-6.
30. Rasmussen, M. H., Holler, K. R., Baio, J. E., Jaye, C., Fischer, D. A., Gorb, S. N., & Weidner, T. (2022). "Evidence that gecko setae are coated with an ordered nanometre-thin lipid film." *Biology Letters*, 18(7), 20220093. https://doi.org/10.1098/rsbl.2022.0093.
31. Holler, K. R., Rasmussen, M. A., Baio, J. E., Jaye, C., Fischer, D. A., Gorb, S. N., & Weidner, T. (2022). "Structure of keratins in adhesive gecko setae determined by near-edge X-ray absorption fine structure spectromicroscopy." *The Journal of Physical Chemistry Letters*, 13(9), 2193–2196. https://doi.org/10.1021/acs.jpclett.2c00004.
