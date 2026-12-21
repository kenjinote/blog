---
title: "Pourquoi les geckos peuvent marcher la tête en bas sur un plafond de verre : forces de van der Waals, sétules hiérarchiques et mécanique du contact"
description: "Analyse physique approfondie de l'adhésion biologique sèche chez le gecko tokay (Gekko gecko) : d'Aristote et la réfutation expérimentale des sept hypothèses classiques par Kellar Autumn jusqu'aux forces de dispersion quantiques de Fritz London, la théorie de Hamaker-Lifshitz, l'architecture hiérarchique sétule-spatule, la division du contact JKR et l'équation de pelage de Kendall."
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

Au livre IX, chapitre 9 de l’*Historia animalium*, Aristote (384–322 av. J.-C.) décrit un pic qui monte et descend le long d’un arbre, même la tête en bas, et le compare au « lézard gecko ». Le sujet est le pic ; il ne s’agit pas d’un récit direct d’un gecko courant la tête en bas. Nous citons ce passage comme une comparaison antique ([traduction anglaise, livre IX, chapitre 9](https://penelope.uchicago.edu/aristotle/histanimals9.html)).

Le gecko tokay (*Gekko gecko*) est un grand gecko, dont la taille varie selon le sexe et l’individu. Une étude de l’escalade verticale chez une autre espèce, *Hemidactylus garnotii*, rapporte une vitesse maximale de $0,77\,	ext{m/s}$ et une fréquence de pas de $15\,	ext{Hz}$. Une autre étude indique des intervalles typiques d’environ $20\,	ext{ms}$ entre les pas. Vitesse et démarche varient selon l’espèce et les conditions ; ces valeurs ne sont pas universelles ([escalade verticale](https://pubmed.ncbi.nlm.nih.gov/16391348/), [adhésion et détachement des doigts](https://pmc.ncbi.nlm.nih.gov/articles/PMC1748224/)).

Les doigts des geckos adhèrent à sec grâce à des soies de kératine, et non à une colle liquide. L’estimation souvent citée d’environ $130\,\text{kgf}$ suppose qu’environ 6,5 millions de soies d’un gecko tokay adhèrent toutes simultanément à leur force maximale. Il s’agit d’une extrapolation théorique, et non d’une démonstration qu’un gecko puisse porter cette charge ; la force réelle dépend du nombre de soies en contact et de leur orientation ([Autumn et Peattie, 2002](https://academic.oup.com/icb/article-abstract/42/6/1081/698253)).

Comment les geckos peuvent-ils grimper sur des surfaces verticales et alterner rapidement entre adhérence et décollement ? Les sections suivantes examinent les forces de van der Waals, la mécanique du contact et le mouvement des doigts, en distinguant les estimations théoriques des performances observées.

## 2. Évaluer les hypothèses d’adhésion à la lumière des expériences

La succion, les sécrétions, le frottement simple, l’accrochage mécanique, l’électrostatique et les forces capillaires ont été proposés pour expliquer l’adhésion des geckos. Les études de 2000 et 2002 ont testé des prédictions précises ; elles n’ont pas prouvé qu’aucune autre force ne contribue dans toutes les conditions de surface, d’humidité ou de mouvement.

En 2000, une soie correctement orientée et préchargée perpendiculairement à la surface a produit une force adhésive maximale moyenne de 194 ± 25 μN (n=28) après un glissement d’environ 5 μm. La force a également été mesurée sur une surface lisse du capteur, et les résultats sont compatibles avec une adhésion intermoléculaire. Une force calculée pour l’animal entier en supposant que toutes les soies adhèrent simultanément au maximum est une extrapolation, et non une force démontrée chez un gecko. Ces résultats n’excluent pas toute contribution mécanique possible sur d’autres surfaces ([Autumn et al., 2000](https://pubmed.ncbi.nlm.nih.gov/10864324/)).

En 2002, les chercheurs ont comparé les doigts de geckos tokay vivants et des soies isolées sur des substrats très polarisables. La contrainte de cisaillement était de 0,213 ± 0,007 N/mm² sur le GaAs très hydrophobe et de 0,218 ± 0,008 N/mm² sur le Si, sans différence significative (P > 0,5). Ce résultat contredit l’idée que des ménisques d’eau capillaires soient nécessaires et soutient l’adhésion de van der Waals dans les conditions testées. Il n’exclut pas tout effet secondaire de l’humidité ([Autumn et al., 2002](https://pmc.ncbi.nlm.nih.gov/articles/PMC129431/)).

Ces résultats indiquent que la succion ou le frottement seul n’expliquent pas l’adhésion observée et que les sécrétions ne sont pas étayées comme mécanisme principal. L’attraction électrostatique et les ménisques capillaires ne sont pas non plus étayés comme explications nécessaires. Le frottement peut agir en même temps que l’adhésion ; les expériences ne montrent pas que l’accrochage mécanique sur des surfaces rugueuses ou les effets de l’humidité soient toujours nuls. Elles soutiennent une contribution importante des interactions de van der Waals à l’adhésion sèche dans les conditions étudiées.

## 3. Architecture hiérarchique à 7 niveaux et critère de Dahlquist

Les forces de van der Waals n'agissent qu'à une distance de $D_0 \approx 0,3\text{–}0,4\,\text{nm}$. Pour épouser les rugosités de toute surface jusqu'à l'échelle atomique, le gecko déploie une architecture hiérarchique sur 7 ordres de grandeur :

```mermaid
flowchart TD
    L1["Niveau 1 : Gecko tokay (Gekko gecko)"] --> L2["Niveau 2 : 4 pattes et 20 doigts (Digits)<br/>Capables d'hyperextension digitale distale-proximale"]
    L2 --> L3["Niveau 3 : Lamelles subdigitales (Scansors)<br/>15–20 lamelles par doigt | Surface totale A₀ ≈ 220 mm² (2,2 cm²)"]
    L3 --> L4["Niveau 4 : Sétules de β-kératine (Setae)<br/>Longueur L ≈ 100 μm, diamètre d ≈ 4,2 μm | Densité ~ 14 000/mm² (~ 2–3 millions au total)"]
    L4 --> L5["Niveau 5 : Ramifications hiérarchiques (Branches)<br/>Bifurcations successives en branches de 1–2 μm"]
    L5 --> L6["Niveau 6 : Nano-spatules terminales (Spatulae)<br/>100–1 000 spatules par sétule (~ 1–2 milliards au total !) | Largeur ~ 200 nm, épaisseur ~ 5 nm"]
    L6 --> L7["Niveau 7 : Chaînes de β-kératine & dipôles quantiques<br/>Contact intime à D₀ ≈ 0,35 nm par forces de dispersion de London"]
```

### 3.1 Des lamelles aux soies et aux spatules

Chaque doigt porte environ 15 à 20 lamelles superposées ; la surface visible totale des coussinets des quatre pattes est d’environ $220\,\text{mm}^2$. Des sinus vasculaires remplis de sang et un réseau latéral de tendons aident le coussinet à épouser les irrégularités de l’ordre du millimètre.

Les lamelles portent des rangées denses de soies en β-kératine, longues d’environ $30$ à $130\,\mu\text{m}$ et larges de $4{,}2$ à $5\,\mu\text{m}$. La densité estimée est d’environ 14 000 par $\text{mm}^2$. Autumn et al. (2000) estimaient environ 500 000 soies par patte, soit près de $2\times10^6$ pour quatre pattes. Le calcul surface × densité donne environ $3{,}08\times10^6$ ; le total dépend de la méthode de comptage.

Chaque soie se ramifie plusieurs fois et se termine par environ 100 à 1 000 spatules. Une spatule terminale mesure environ $200\,\text{nm}$ de large et $5$ à $10\,\text{nm}$ d’épaisseur ; son pédoncule mesure environ $0{,}5\,\mu\text{m}$. Le total estimé pour quatre pattes va de $2\times10^8$ à $2\times10^9$ spatules. Ce sont des estimations d’étude, pas une valeur fixe pour chaque animal.

### 3.2 Module effectif et critère de Dahlquist : modèle et mesures

Le critère de Dahlquist est une règle empirique pour les adhésifs sensibles à la pression : un module de Young d’environ 100 kPa ou moins à température ambiante et à 1 Hz est associé à l’adhérence. Ce n’est ni une loi universelle ni un test direct de l’adhésion du gecko.

Un modèle simplifié assimile une soie cylindrique inclinée à une poutre en porte-à-faux et le réseau à une couche continue :

$$E_{\mathrm{eff}} = \frac{3\pi}{4\sin\alpha_0} E_{\mathrm{bulk}} \left(\frac{r}{L}\right)^2 \left(\frac{r}{s}\right)^2$$

Avec E_bulk=2 GPa, r=2,1 μm, L=100 μm, s=8,5 μm et α₀=45°, le modèle donne environ 179 kPa. C’est une estimation idéalisée, pas une mesure. Autumn et al. (2006) ont mesuré des réseaux isolés : 83 ± 4,0 kPa en compression verticale, 86 ± 4,4 kPa à +45° dans le sens naturel de traction et 110 ± 4,7 kPa à −45° dans le sens opposé. Les réseaux sont des solides élastiques à rigidité directionnelle, et non des adhésifs viscoélastiques. Une conformité totale dans toutes les directions n’est pas démontrée ([Autumn et al., 2006](https://pubmed.ncbi.nlm.nih.gov/16943496/)).

### 3.3 Budget quantitatif des forces : d’une spatule isolée aux limites théoriques pour l’animal

Huber et al. (2005) ont mesuré par microscopie à force atomique une force d’arrachement d’environ $10\,\text{nN}$ pour une spatule isolée. Dans leur étude publiée dans *Nature* en 2000, Autumn et al. ont utilisé un capteur MEMS piézorésistif à poutre en porte-à-faux et deux axes pour mesurer les forces d’une soie isolée de gecko tokay :

- Dans des conditions de contact usuelles, la force adhésive d’arrachement d’une soie est estimée à $40\,\mu\text{N}$ ; une soie porte environ 100 à 1 000 spatules.
- Lors de l’essai de force, la soie a reçu une précharge normale maximale d’environ $15\,\mu\text{N}$, puis a été entraînée sur environ $5\,\mu\text{m}$ parallèlement au substrat. Dans ces conditions, la force de cisaillement maximale mesurée était de $194\pm25\,\mu\text{N}$, soit environ $200\,\mu\text{N}$.

Les extrapolations à l’animal entier sont des limites supérieures hypothétiques, pas des charges de portage mesurées. Avec $2\times10^6$ soies et $40\,\mu\text{N}$ par soie, le produit donne $80\,\text{N}$ (environ $8{,}2\,\text{kgf}$). En utilisant le maximum de cisaillement d’environ $200\,\mu\text{N}$, le résultat dépend du décompte : $2\times10^6$ soies donnent $400\,\text{N}$ (environ $41\,\text{kgf}$) ; le calcul approximatif $220\,\text{mm}^2\times14 000$ soies/$\text{mm}^2$ donne $3{,}08\times10^6$ soies et $616\,\text{N}$ (environ $63\,\text{kgf}$). Autumn et Peattie (2002) ont cité séparément une estimation de $6{,}5\times10^6$ soies, correspondant à $1 300\,\text{N}$ (environ $133\,\text{kgf}$). Ces calculs supposent tous que chaque soie établit simultanément un contact orienté de façon idéale.

À titre de comparaison in vivo distinct, Irschick et al. (1996) ont mesuré une force moyenne d’adhérence de $20{,}04\pm1{,}33\,\text{N}$ chez *Gekko gecko* sur une surface presque verticale. Pendant l’essai, les deux pattes avant reposaient sur la plateforme de force et le lézard était tiré vers le bas ; il ne s’agit pas d’une mesure avec les quatre pattes. La masse corporelle moyenne des tokays de l’échantillon était de $43{,}4\pm1{,}48\,\text{g}$. Cette mesure doit être distinguée des limites théoriques ci-dessus et ne démontre pas que l’animal peut porter les charges calculées.

## 4. Forces de van der Waals : des molécules au contact macroscopique

L’adhésion sèche entre une spatule de gecko et du verre ou un semi-conducteur peut faire intervenir des interactions de van der Waals entre molécules. Il faut distinguer les interactions par paires de la géométrie réelle des surfaces ; les équations ci-dessous sont des modèles idéalisés.

### 4.1 Trois contributions aux interactions de van der Waals

Pour deux molécules neutres séparées par $r$, le potentiel de van der Waals regroupe les contributions de Keesom (orientation de dipôles permanents), de Debye (induction) et de London (dispersion) :
$$U_{\mathrm{vdW}}(r)=-\frac{C_{\mathrm{Keesom}}+C_{\mathrm{Debye}}+C_{\mathrm{London}}}{r^6}$$
La contribution de Keesom dépend de l’orientation thermique des dipôles permanents ; celle de Debye, des dipôles induits. La dispersion de London agit aussi entre molécules apolaires grâce à des dipôles instantanés corrélés ; elle est donc pertinente pour la β-kératine apolaire.

### 4.2 Origine quantique de la dispersion de London

Dans le modèle simplifié de London, les nuages électroniques sont représentés par des oscillateurs harmoniques couplés, de fréquences $\omega_i$ et de polarisabilités $\alpha_i$. Le dipôle moyen de l’état fondamental est nul, mais ses fluctuations quantiques ne le sont pas. La théorie des perturbations au second ordre donne le potentiel attractif :
$$U_{\mathrm{London}}(r)=-\frac{3}{2}\frac{\hbar\omega_1\omega_2}{\omega_1+\omega_2}\frac{\alpha_1\alpha_2}{(4\pi\varepsilon_0)^2r^6}$$
Для близких характерных частот $\omega_1\approx\omega_2=\omega_0$ это упрощается до
$$U_{\mathrm{London}}(r)=-\frac{3}{4}\frac{\hbar\omega_0\alpha_1\alpha_2}{(4\pi\varepsilon_0)^2r^6}.$$

### 4.3 Approximation de Hamaker et modèle sphère-plan

En 1937, Hamaker a intégré le potentiel moléculaire par paires sur deux corps macroscopiques. Pour une pointe sphérique de rayon $R$ à distance $D_0\ll R$ d’un plan, on obtient :
$$A_H=\pi^2C\rho_1\rho_2,\quad U_{\mathrm{sphere-plane}}=-\frac{A_HR}{6D_0},\quad |F_{\mathrm{vdW}}|=\frac{A_HR}{6D_0^2},\quad P_{\mathrm{vdW}}=\frac{A_H}{6\pi D_0^3}.$$
Avec $A_H=10^{-19}\,\mathrm{J}$, $R=100\,\mathrm{nm}$ et $D_0=0{,}35\,\mathrm{nm}$, le modèle estime la force à environ $13{,}6\,\mathrm{nN}$. Huber et al. ont mesuré environ $10\,\mathrm{nN}$ pour une spatule individuelle. Les ordres de grandeur concordent, mais le calcul dépend de paramètres supposés et d’une géométrie idéalisée ; ce n’est ni une mesure directe ni une prédiction universelle ([Huber et al. (2005)](https://doi.org/10.1098/rsbl.2004.0254)).

### 4.4 Théorie de Lifshitz et surfaces réelles

La somme par paires de Hamaker ne représente qu’approximativement les effets électromagnétiques à plusieurs corps dans les matériaux denses. La théorie de Casimir-Lifshitz décrit l’interaction des matériaux 1 et 2 à travers le milieu 3 à partir de leur réponse diélectrique. Une approximation optique courante s’écrit :
$$A_{132} \approx \frac{3}{4}k_BT\left(\frac{\varepsilon_1-\varepsilon_3}{\varepsilon_1+\varepsilon_3}\right)\left(\frac{\varepsilon_2-\varepsilon_3}{\varepsilon_2+\varepsilon_3}\right)+\frac{3\hbar\omega_e}{8\sqrt{2}}\frac{(n_1^2-n_3^2)(n_2^2-n_3^2)}{\sqrt{n_1^2+n_3^2}\sqrt{n_2^2+n_3^2}(\sqrt{n_1^2+n_3^2}+\sqrt{n_2^2+n_3^2})}.$$
$\varepsilon_i$ et $n_i$ désignent la réponse diélectrique et l’indice de réfraction des matériaux ; cette approximation simplifie leur dépendance en fréquence. Lors d’un essai à sec, les doigts du gecko ont présenté une adhésion au cisaillement similaire sur GaAs polarisable et sur SiO$_2$ hydrophile. Une adhésion plus faible a été observée sur PTFE sec, mais le seul indice de réfraction n’en établit pas la cause. Un comportement différent a été signalé sur PTFE humide ; ces résultats ne se généralisent donc pas à toute surface et toute humidité.

---

## 5. Le principe de division du contact (« Contact Splitting ») via la mécanique JKR

### 5.1 Dérivation de la force d’arrachement JKR (Johnson, Kendall et Roberts, 1971)

Dans la mécanique de contact de Hertz, l’adhésion de surface est ignorée : une sphère élastique de rayon $R$, soumise à une charge compressive $P$, forme un contact de rayon $a_{\text{Hertz}}=(3RP/4E^*)^{1/3}$, mais ne peut supporter une charge de traction. En 1971, Johnson, Kendall et Roberts ont intégré le travail thermodynamique d’adhésion $W_{\text{ad}}=\gamma_1+\gamma_2-\gamma_{12}$ à la théorie du contact élastique. Le module effectif vaut $E^*=\left((1-\nu_1^2)/E_1+(1-\nu_2^2)/E_2\right)^{-1}$.

L’énergie totale réunit la déformation élastique, le potentiel de la charge appliquée et l’énergie de surface gagnée lors de la formation d’une aire de contact $\pi a^2$ : $U_S=-\pi a^2W_{\text{ad}}$. La minimisation de l’énergie totale par rapport au rayon de contact donne l’équation d’équilibre JKR :

$$a^3 = \frac{3 R}{4 E^*} \left( P + 3\pi W_{\text{ad}} R + \sqrt{6\pi W_{\text{ad}} R P + (3\pi W_{\text{ad}} R)^2} \right)$$

Même sans charge extérieure ($P=0$), l’énergie de surface crée un contact fini, $a_0=(9\pi W_{\text{ad}}R^2/2E^*)^{1/3}$. Quand la traction augmente ($P<0$), la solution devient instable lorsque le discriminant de la racine atteint zéro :

$$6\pi W_{\text{ad}}RP_{\text{crit}}+(3\pi W_{\text{ad}}R)^2=0 \implies P_{\text{crit}}=-\frac{3}{2}\pi W_{\text{ad}}R$$

La force maximale d’arrachement d’un contact hémisphérique est donc $F_{\text{JKR}}^{(1)}=\frac{3}{2}\pi W_{\text{ad}}R$. Dans la limite DMT, applicable à des contacts plus rigides et de plus petit rayon, le coefficient devient $2\pi W_{\text{ad}}R$. JKR et DMT prédisent une dépendance linéaire au rayon ; dans le régime intermédiaire de Maugis–Dugdale, le coefficient varie. Il ne faut donc pas étendre la même loi d’échelle sans vérifier que les contacts restent dans le même régime.

### 5.2 Dérivation de l’amplification $\sqrt{N}$ par division du contact

Considérons un coussinet hémisphérique de rayon apparent $R_0$ et d’aire projetée $A_0=\pi R_0^2$. Sa force d’arrachement JKR vaut $F_{\text{JKR}}^{(1)}=\frac{3}{2}\pi W_{\text{ad}}R_0$. Si la même aire est divisée en $N$ sous-contacts hémisphériques semblables de rayon $r_N$, tout en conservant la fraction d’occupation de surface :

$$N\pi r_N^2=\pi R_0^2 \implies r_N=\frac{R_0}{\sqrt{N}}$$

La force de chaque sous-contact devient $f_i=\frac{3}{2}\pi W_{\text{ad}}r_N=F_{\text{JKR}}^{(1)}/\sqrt{N}$. Si les $N$ sous-contacts agissent en parallèle et se partagent la charge, la force totale idéale est :

$$F_{\text{total}}(N)=Nf_i=\sqrt{N}\,F_{\text{JKR}}^{(1)}$$

Dans ce modèle idéal, diviser le contact en $10^9$ éléments multiplie donc la force par $\sqrt{10^9}\approx31\,623$. Géométriquement, le périmètre total passe de $2\pi R_0$ à $N\,2\pi r_N=\sqrt{N}\,2\pi R_0$. Cette déduction suppose une aire apparente et des conditions de surface comparables ; elle ne garantit pas que tous les contacts réels portent simultanément une charge ni que le facteur subsiste lorsque les contacts changent de régime mécanique.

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

L’équation de Kendall (1975) décrit le pelage d’un film élastique générique d’un substrat rigide, en tenant compte de son extension :

$$\left(\frac{F_{\text{peel}}}{b}\right)^2\frac{1}{2dE}+\frac{F_{\text{peel}}}{b}(1-\cos\theta)=R(\dot{c})$$

Dans cette équation, $R(\dot{c})$ désigne l’énergie de rupture interfaciale par unité de surface à la vitesse de fissure $\dot{c}$ ; elle n’est pas identique au travail thermodynamique d’adhésion et peut dépendre de cette vitesse.


Il s’agit d’un modèle général de film, qui ne constitue pas à lui seul un modèle validé du détachement des doigts du gecko.

Autumn et al. (2006) ont mesuré des réseaux de sétules isolés et les doigts de geckos vivants. L’angle moyen de détachement était de $25.5\pm0.2^\circ$ pour un doigt vivant ($N=181$), de $24.6\pm0.9^\circ$ pour les réseaux isolés et de $30.0\pm0.27^\circ$ pour les sétules isolées. L’adhésion augmentait avec la force de cisaillement, tandis que l’angle restait presque constant dans la plage de forces testée. Les auteurs ont donc rejeté le modèle macroscopique de pelage d’un ruban pour les doigts du gecko et proposé l’adhésion frictionnelle. L’hyperextension digitale est un mouvement de libération observé, mais ne prouve pas que l’équation de Kendall prédit la force ou la durée du détachement.

## 7. Auto-nettoyage à sec et applications biomimétiques (Robotique spatiale NASA JPL)

1. <strong>Auto-nettoyage par contact (Hansen & Autumn, 2005)</strong> : L’étude a utilisé des microsphères de silice-alumine de rayon moyen $2{,}5\,\mu\text{m}$. Après huit contacts simulés, les doigts vivants ont récupéré en moyenne $35{,}65\%$ de la force perdue par contamination (écart-type $34{,}09\%$), soit assez pour soutenir le poids du gecko avec un doigt. Les réseaux de sétules isolés ont récupéré $51{,}00\%$ de la force perdue après quatre contacts. L’explication énergétique du transfert vers une surface propre repose sur des hypothèses concernant les constantes de Hamaker et les écarts de séparation, non mesurés.
2. <strong>Préhenseurs de NASA JPL inspirés du gecko et essais d’Astrobee sur l’ISS</strong> : Le projet du JPL décrit des essais sur plus de 30 types de surfaces de véhicules spatiaux et dans une chambre à vide froide. Un rapport du JPL de 2014 précise une température de −60 °C pour un essai en enceinte thermique sous vide, sans indiquer de pourcentage de performance conservée. En 2021, la NASA a signalé un autre essai de l’adhésif avec Astrobee à bord de l’ISS ([projet JPL](https://www-robotics.jpl.nasa.gov/what-we-do/research-tasks/gecko-like-adhesives-for-orbital-debris-applications/), [rapport JPL de 2014](https://www.jpl.nasa.gov/news/gecko-grippers-get-a-microgravity-test-flight/), [rapport NASA sur Astrobee](https://www.nasa.gov/image-article/sticking-around-astrobee-tests-gecko-inspired-adhesives-space/)).

## 8. Conclusion : l’adhésion du gecko à plusieurs échelles

L’adhésion du gecko associe forces intermoléculaires, structures hiérarchisées, mécanique du contact et mouvements pendant la marche. Les expériences en conditions sèches étayent une contribution importante des interactions de van der Waals, sans démontrer que la rugosité, l’humidité ou d’autres facteurs environnementaux sont négligeables dans tous les cas.

Avec des paramètres supposés, le modèle de Hamaker sphère-plan donne une estimation illustrative d’environ 13,6 nN pour une spatule. Huber et al. ont mesuré par AFM environ 10 nN pour une spatule individuelle : l’accord porte sur l’ordre de grandeur, sans montrer que le modèle reproduit le contact réel. Le module effectif mesuré d’un réseau de sétules varie selon la direction de charge ; les 100 kPa de Dahlquist sont un repère empirique pour les adhésifs sensibles à la pression, pas une garantie universelle. Dans un modèle JKR idéalisé à aire totale constante, diviser le contact en N contacts plus petits donne une force proportionnelle à √N, sans prouver que toutes les spatules réelles portent simultanément la charge ni fixer la charge maximale de l’animal. Les expériences ont observé une adhésion frictionnelle dépendant du cisaillement, l’hyperextension des doigts lors du détachement et l’auto-nettoyage par contact dans des conditions précises. L’équation de Kendall est un modèle général, pas une loi mesurée de la force ou du temps de détachement du gecko.
## References

1. Aristotle (c. 350 BCE). *Historia Animalium* (*History of Animals*), Book IX, Part 9.
2. Dellit, W.-D. (1934). "Zur Anatomie und Physiologie der Geckozehe." *Jenaische Zeitschrift für Naturwissenschaft*, 68, 613–656.
3. Ruibal, R., & Ernst, V. (1965). "The structure of the digital setae of lizards." *Journal of Morphology*, 117(3), 271–293.
4. London, F. (1930). "Zur Theorie und Systematik der Molekularkräfte." *Zeitschrift für Physik*, 63(3–4), 245–279.
5. Hamaker, H. C. (1937). "The London–van der Waals attraction between spherical particles." *Physica*, 4(10), 1058–1072.
6. Lifshitz, E. M. (1956). "The theory of molecular attractive forces between solids." *Soviet Physics JETP*, 2(1), 73–83.
7. Dahlquist, C. A. (1966). "Tack." In *Adhesion: Fundamentals and Practice* (pp. 143–151). McLaren and Sons, London.
8. Johnson, K. L., Kendall, K., & Roberts, A. D. (1971). "Surface energy and the contact of elastic solids." *Proceedings of the Royal Society of London. A. Mathematical and Physical Sciences*, 324(1558), 301–313.
9. Kendall, K. (1971). "The adhesion and surface energy of elastic solids." *Journal of Physics D: Applied Physics*, 4(8), 1186–1195. https://doi.org/10.1088/0022-3727/4/8/320.
10. Autumn, K., Liang, Y. A., Hsieh, S. T., Zesch, W., Chan, W. P., Kenny, T. W., Fearing, R., & Full, R. J. (2000). "Adhesive force of a single gecko foot-hair." *Nature*, 405(6787), 681–685.
11. Autumn, K., Sitti, M., Liang, Y. A., Peattie, A. M., Hansen, W. R., Sponberg, S., Kenny, T. W., Fearing, R., Israelachvili, J. N., & Full, R. J. (2002). "Evidence for van der Waals adhesion in gecko setae." *Proceedings of the National Academy of Sciences (PNAS)*, 99(19), 12252–12256.
12. Arzt, E., Gorb, S., & Spolenak, R. (2003). "From micro to nano contacts in biological attachment devices." *Proceedings of the National Academy of Sciences (PNAS)*, 100(19), 10603–10606.
13. Geim, A. K., Dubonos, S. V., Grigorieva, I. V., Novoselov, K. S., Zhukov, A. A., & Shapoval, S. Y. (2003). "Microfabricated adhesive mimicking gecko foot-hair." *Nature Materials*, 2(7), 461–463.
14. Gao, H., & Yao, H. (2004). "Shape insensitive optimal adhesion of nanoscale fibrillar structures." *Proceedings of the National Academy of Sciences (PNAS)*, 101(21), 7851–7856.
15. Hansen, W. R., & Autumn, K. (2005). "Evidence for self-cleaning in gecko setae." *Proceedings of the National Academy of Sciences (PNAS)*, 102(2), 385–389.
16. Huber, G., Mantz, H., Spolenak, R., Mecke, K., Jacobs, K., Gorb, S. N., & Arzt, E. (2005). "Evidence for capillarity contributions to gecko adhesion from single spatula nanomechanical measurements." *Proceedings of the National Academy of Sciences (PNAS)*, 102(45), 16293–16296.
17. Autumn, K., Dittmore, A., Santos, D., Spenko, M., & Cutkosky, M. (2006). "Frictional adhesion: a new angle on gecko attachment." *Journal of Experimental Biology*, 209(18), 3569–3579.
18. Qu, L., Dai, L., Stone, M., Xia, Z., & Wang, Z. L. (2008). "Carbon nanotube arrays with strong shear binding-on and easy normal lifting-off." *Science*, 322(5899), 238–242.
19. Hawkes, E. W., Eason, E. V., Christensen, D. L., & Cutkosky, M. R. (2015). "Human climbing with efficiently scaled gecko-inspired dry adhesives." *Journal of the Royal Society Interface*, 12(102), 20140675. https://doi.org/10.1098/rsif.2014.0675.
20. Jiang, H., Hawkes, E. W., Fuller, C., Estrada, M. A., Suresh, S. A., Abcouwer, N., Han, A. K., Wang, S., Ploch, C. J., Parness, A., & Cutkosky, M. R. (2017). "Actuation-controlled gecko adhesive grippers for robotic manipulation on orbital debris." *Science Robotics*, 2(7), eaan4545.
21. Irschick, D. J., Austin, C. C., Petren, K., Fisher, R. N., Losos, J. B., & Ellers, O. (1996). "A comparative analysis of clinging ability among pad-bearing lizards." *Biological Journal of the Linnean Society*, 59(1), 21–35. https://doi.org/10.1111/j.1095-8312.1996.tb01451.x.
22. Yao, H., & Gao, H. (2006). "Mechanics of robust and releasable adhesion in biology: Bottom–up designed hierarchical structures of gecko." *Journal of the Mechanics and Physics of Solids*, 54(6), 1120–1146. https://doi.org/10.1016/j.jmps.2006.01.002.
23. Maugis, D. (1992). "Adhesion of spheres: The JKR-DMT transition using a Dugdale model." *Journal of Colloid and Interface Science*, 150(1), 243–269. https://doi.org/10.1016/0021-9797(92)90285-T.
24. Kendall, K. (1975). "Thin-film peeling—the elastic term." *Journal of Physics D: Applied Physics*, 8(13), 1449–1452. https://doi.org/10.1088/0022-3727/8/13/005.
25. Huber, G., Gorb, S. N., Spolenak, R., & Arzt, E. (2005). “Resolving the nanoscale adhesion of individual gecko spatulae by atomic force microscopy.” *Biology Letters*, 1(1), 2–4. https://doi.org/10.1098/rsbl.2004.0254.
26. Stark, A. Y., Dryden, D. M., Olderman, J., Peterson, K. A., Niewiarowski, P. H., French, R. H., & Dhinojwala, A. (2015). “Adhesive interactions of geckos with wet and dry fluoropolymer substrates.” *Journal of the Royal Society Interface*, 12(108), 20150464. https://doi.org/10.1098/rsif.2015.0464.
