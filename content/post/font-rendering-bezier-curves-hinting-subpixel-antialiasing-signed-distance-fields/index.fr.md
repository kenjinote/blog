---
title: "Pourquoi les petits caractères restent nets et lisibles : Mathématiques du rendu de polices, courbes de Bézier, VM de hinting et antialiasing sous-pixel"
description: "Guide technique du rendu des petits caractères : contours de Bézier, rastérisation, hinting TrueType facultatif, filtres LCD sous-pixel, composition des couleurs et compromis des méthodes SDF/MSDF et GPU."
slug: "font-rendering-bezier-curves-hinting-subpixel-antialiasing-signed-distance-fields"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Informatique"
tags:
  - "Computer Graphics"
  - "Typography"
  - "Computational Geometry"
  - "Signal Processing"
  - "Computer Science"
math: true
draft: false
---

À petite taille, les traits fins peuvent avoir une couverture différente, disparaître ou fusionner selon leur position sur la grille de pixels. Les moteurs combinent, selon la police et l’écran, le traitement des contours, le hinting facultatif et l’anticrénelage afin de trouver un compromis entre lisibilité et fidélité. La taille nominale ne signifie pas que chaque glyphe occupe une cellule carrée de ces dimensions.

Le rendu des polices ne supprime pas les limites de l’échantillonnage. Cet article présente plusieurs méthodes géométriques, de rastérisation et de rendu GPU ; le traitement concret dépend de la police, du moteur, des réglages et de l’écran.



---

## 1. De la tyrannie des bitmaps aux polices vectorielles indépendantes de la résolution

Les premiers systèmes informatiques utilisaient des <strong>polices matricielles (Bitmap Fonts)</strong> stockant chaque glyphe sous forme de matrice binaire $M \in \{0, 1\}^{H \times W}$. Bien que très nettes à leur taille native, elles souffraient d'une <strong>dépendance totale à la résolution</strong> : tout redimensionnement ou rotation produisait d'affreux crénelages, et les bitmaps d'écran à $72\,\text{DPI}$ étaient inutilisables sur les imprimantes laser à $300\,\text{DPI}$ ou les photocomposeuses à $2400\,\text{DPI}$.

La révolution vint des <strong>polices à contours vectoriels (Outline Fonts)</strong> : <strong>PostScript Type 1</strong> (1984) de <strong>John Warnock</strong> et <strong>Chuck Geschke</strong> chez Adobe (courbes de Bézier cubiques), puis <strong>TrueType</strong> (1991, contours quadratiques `glyf` et instructions de hinting facultatives) d’Apple et Microsoft. Un rastériseur compatible peut exécuter ces instructions dans une machine virtuelle à pile. OpenType prend en charge les contours TrueType (`glyf`) et CFF (`CFF`/`CFF2`).

```mermaid
flowchart TD
    A["Fichier de police OpenType<br/>(.ttf ou .otf)"] --> B["① Façonnage du texte<br/>Unicode → glyphes<br/>et positions"]
    B --> C["② Extraire et mettre à l’échelle<br/>les contours : EM → pixels"]
    C --> D["③ Hinting facultatif<br/>Selon la police et le moteur"]
    D --> E["④ Rastériser les courbes<br/>Approximation et règle de remplissage"]
    E --> F["⑤ Couverture des pixels<br/>Niveaux de gris ou LCD"]
    F --> G["⑥ Composition des couleurs<br/>Sortie selon la gestion des couleurs"]
```

---

## 2. Géométrie algorithmique des contours : Polynômes de Bernstein et courbes de Bézier

### Les quatre propriétés fondamentales de la base de Bernstein

Une représentation fonctionnelle $y=f(x)$ ne peut pas décrire directement les tangentes verticales. Les courbes polynomiales paramétriques, comme les courbes de Bézier, le peuvent ; les bases ont des propriétés numériques et éditoriales différentes. <strong>Paul de Casteljau</strong> (Citroën, 1959) et <strong>Pierre Bézier</strong> (Renault, 1962) ont formulé des courbes paramétriques à partir des <strong>polynômes de base de Bernstein</strong> de degré $n$ et de $n+1$ points de contrôle $\mathbf{P}_0, \dots, \mathbf{P}_n \in \mathbb{R}^2$ :

$$\mathbf{B}_n(t) = \sum_{i=0}^{n} B_{i,n}(t)\,\mathbf{P}_i, \qquad B_{i,n}(t) = \binom{n}{i} (1 - t)^{n - i} t^i, \qquad t \in [0, 1]$$

1. <strong>Non-négativité, partition de l'unité et propriété de l'enveloppe convexe</strong> :
   Pour tout $t \in [0, 1]$, $B_{i,n}(t) \ge 0$, et d'après la formule du binôme de Newton, la somme des poids vaut identiquement $1$ :
   $$\sum_{i=0}^{n} B_{i,n}(t) = \bigl((1 - t) + t\bigr)^n = 1$$
   La courbe $\mathbf{B}_n(t)$ se trouve dans l’<strong>enveloppe convexe</strong> de ses points de contrôle. Cette enveloppe la borne ; son calcul dépend du nombre de points de contrôle.
2. <strong>Invariance affine</strong> :
   Pour toute transformation affine $\Phi(\mathbf{x}) = A\mathbf{x} + \mathbf{b}$, on a $\Phi(\mathbf{B}_n(t)) = \sum B_{i,n}(t)\,\Phi(\mathbf{P}_i)$ : il suffit de transformer les points de contrôle.
3. <strong>Interpolation des extrémités et contrôle des tangentes</strong> :
   $\mathbf{B}_n(0) = \mathbf{P}_0$, $\mathbf{B}_n(1) = \mathbf{P}_n$, avec les vecteurs tangents $\mathbf{B}_n'(0) = n(\mathbf{P}_1 - \mathbf{P}_0)$ et $\mathbf{B}_n'(1) = n(\mathbf{P}_n - \mathbf{P}_{n-1})$.
4. <strong>Propriété de diminution de la variation</strong> :
   Aucune droite ne coupe la courbe de Bézier plus de fois qu'elle ne coupe son polygone de contrôle.

---

### Courbes quadratiques ($n=2$, TrueType) vs. Courbes cubiques ($n=3$, OpenType CFF)

- <strong>Courbes de Bézier quadratiques ($n=2$, table `glyf` TrueType)</strong> :
  $$\mathbf{B}_2(t) = (1-t)^2 \mathbf{P}_0 + 2(1-t)t \mathbf{P}_1 + t^2 \mathbf{P}_2$$
Dans le format TrueType `glyf`, le milieu de deux points de contrôle hors courbe consécutifs est traité comme un point implicite sur la courbe. Ses coordonnées n’ont donc pas à être stockées séparément ; le gain réel dépend de la police et de son encodage.
- <strong>Courbes de Bézier cubiques ($n=3$, PostScript / table `CFF` OpenType)</strong> :
  $$\mathbf{B}_3(t) = (1-t)^3 \mathbf{P}_0 + 3(1-t)^2 t \mathbf{P}_1 + 3(1-t)t^2 \mathbf{P}_2 + t^3 \mathbf{P}_3$$
  La dérivée seconde d'une courbe quadratique étant constante ($\mathbf{B}_2''(t) = \text{const}$), un segment quadratique unique ne peut jamais contenir de <strong>point d'inflexion</strong> (comme l'épine dorsale de la lettre « `S` »). La courbe cubique possède une dérivée seconde linéaire en $t$, permettant de représenter des inflexions en un seul segment et d'ajuster indépendamment la courbure $G^2$ aux deux extrémités.

| Caractéristique | Bézier quadratique ($n=2$, TrueType `glyf`) | Bézier cubique ($n=3$, OpenType `CFF`) |
| :--- | :--- | :--- |
| <strong>Équation paramétrique $\mathbf{B}(t)$</strong> | $(1-t)^2\mathbf{P}_0 + 2(1-t)t\mathbf{P}_1 + t^2\mathbf{P}_2$ | $(1-t)^3\mathbf{P}_0 + 3(1-t)^2t\mathbf{P}_1 + 3(1-t)t^2\mathbf{P}_2 + t^3\mathbf{P}_3$ |
| <strong>Points d'inflexion par segment</strong> | $0$ (arc de parabole, signe de courbure constant) | Jusqu'à $2$ (représente un « `S` » en 1 seul segment) |
| <strong>Degrés de liberté (tangentes fixes)</strong> | $0$ ($\mathbf{P}_1$ verrouillé à l'intersection des tangentes) | $2$ (longueurs des poignées ajustant la courbure $G^2$) |
| <strong>Stratégie de compression binaire</strong> | Milieux implicites $\mathbf{M} = \frac{1}{2}(\mathbf{P}_1 + \mathbf{P}_2)$ | Sous-routines CFF CharString à pile et deltas |

L’<strong>algorithme de De Casteljau</strong> calcule les subdivisions par interpolations répétées. À $t=\frac{1}{2}$, chaque étape est une moyenne ; avec des coordonnées entières, un décalage à droite nécessite une règle d’arrondi. La <strong>formule de Wang</strong> permet d’estimer le nombre de segments pour une tolérance géométrique donnée :

$$N = \left\lceil \sqrt{ \frac{n(n-1)}{8\tau} \max_{0 \le i \le n-2} \|\mathbf{P}_{i+2} - 2\mathbf{P}_{i+1} + \mathbf{P}_i\| } \right\rceil$$

La formule suppose que les points de contrôle et la tolérance $\tau$ utilisent la même unité. Les moteurs emploient des méthodes d’aplatissement diverses ; elle n’implique pas qu’ils évitent tous la récursion.

---

## 3. Rastérisation par ligne de balayage : Indice d'enroulement et intégration trapézoïdale

### Règle pair-impair vs. Règle de l'indice d'enroulement non nul

La <strong>règle pair-impair (Even-Odd)</strong> compte les croisements de contour modulo deux. Une région entourée par des contours superposés peut ainsi être classée à l’extérieur ; l’apparition d’une ouverture visible dépend de la construction de la forme et de la règle de remplissage choisie. La <strong>règle de l’indice d’enroulement non nul</strong> additionne les croisements signés et remplit les points dont l’indice n’est pas nul.

$$w(P)=\frac{1}{2\pi}\oint_{\partial\Gamma}d\theta, \qquad w(P)=\sum_{\text{crossings}}\operatorname{sgn}(\Delta y), \qquad \text{rempli si }w(P)\ne0$$

Les contours de même orientation additionnent leurs contributions dans les zones de chevauchement. L’orientation concrète et le résultat dépendent du format et du dessin ; cette règle ne détermine pas à elle seule le comportement d’une police variable.

### Estimation de l’aire des contours approximés

Certains rastériseurs accumulent des contributions d’aire signées du contour déjà approximé, puis reconstruisent les valeurs par ligne à l’aide d’une somme préfixe. Pour un segment dans une colonne de pixels, avec un déplacement vertical signé $\Delta y$ et une position horizontale moyenne normalisée $\bar{x}$, les contributions peuvent être écrites ainsi :

$$\text{delta\_area}[i] \mathrel{+}= (1-\bar{x})\Delta y, \qquad \text{delta\_cover}[i+1] \mathrel{+}= \Delta y$$

Le calcul d’aire porte sur cette géométrie linéaire. L’approximation des courbes de Bézier et les arrondis numériques restent des sources d’erreur ; les implémentations et la conversion en couverture de pixel diffèrent. Cela ne garantit ni l’aire exacte de la courbe initiale ni une quantification fixe à 256 niveaux.



---

## 4. Hinting TrueType facultatif et machine virtuelle

Comme exemple simplifié, un trait de $0,8$ pixel de largeur peut tomber presque dans une colonne ou chevaucher une limite de pixel et se répartir entre deux. La couverture concrète dépend de la police et du rastériseur.

Les contours TrueType peuvent inclure des instructions facultatives. Leur exécution dépend des tables de la police et du rastériseur ; toutes les polices TrueType ne contiennent pas de bytecode de hinting.

Les systèmes et bibliothèques combinent différemment hinting, anticrénelage en niveaux de gris, positionnement sous-pixel et filtres LCD. Le comportement varie selon la version, la police, les réglages et l’écran ; une étiquette de système ne décrit pas une chaîne de rendu unique.



---

## 5. Rendu LCD sous-pixel et composition des couleurs

Certains écrans LCD ont des bandes RGB régulières. Sur les écrans compatibles, le rendu sous-pixel peut positionner plus finement les bords des glyphes dans la direction horizontale. Il ne triple pas la résolution horizontale générale de l’écran ; la géométrie du panneau, le filtrage et les conditions d’observation interviennent.

Les couvertures sous-pixel non filtrées peuvent produire des franges colorées. Les filtres LCD sont des compromis propres aux implémentations, et non un noyau ClearType universel. FreeType propose des filtres configurables ; son filtre par défaut `FT_LCD_FILTER_DEFAULT` utilise cinq coefficients $\frac{1}{256}[8,77,86,77,8]$.

La composition des couleurs dépend de l’espace colorimétrique et de la chaîne de rendu. La fonction de transfert sRGB est définie par morceaux ; une loi de puissance avec $\gamma\approx2.2$ n’est qu’une approximation. Pour composer en lumière linéaire, on décode les couleurs, applique la couverture, puis recode le résultat pour la sortie :

$$C_{\mathrm{out},c}=T_{\mathrm{sRGB}}\!\left(\alpha_c T_{\mathrm{sRGB}}^{-1}(C_{\mathrm{fg},c})+(1-\alpha_c)T_{\mathrm{sRGB}}^{-1}(C_{\mathrm{bg},c})\right), \quad c\in\{R,G,B\}$$

Avec du noir et du blanc et une couverture de $0{,}5$, la moyenne directe des valeurs sRGB codées donne $0{,}5$ ; la moyenne en lumière linéaire, recodée en sRGB, donne environ $0{,}735$. La chaîne utilisée dépend du moteur ; l’épaisseur apparente ne s’explique pas par une cause gamma unique.



---

## 6. L'ère du GPU : SDF, MSDF (`msdfgen`) et évaluation directe de Bézier (`Slug`)

```mermaid
flowchart TD
    subgraph CPU["Rastérisation CPU (FreeType / DirectWrite)"]
        C1["Contours et hinting facultatif"] --> C2["Rastérisation et estimation de couverture ; méthodes variables"]
        C2 --> C3["Bitmap ou cache de glyphes<br/>Un changement d’échelle peut demander une nouvelle rastérisation"]
    end
    subgraph MSDF["Champs de distance GPU (Valve SDF / Chlumský MSDF)"]
        S1["Précalcul hors-ligne du champ de distance signée"] --> S2["MSDF : Coloration RGB des arêtes pour préserver les coins"]
S2 --> S3["d = median(r, g, b), puis lissage du bord<br/>Angles mieux préservés ; qualité limitée par la résolution"]
    end
    subgraph Slug["Shaders GPU Bézier directs (Eric Lengyel 'Slug' / 'Vello')"]
        G1["Slug : contours vectoriels directement sur GPU"] --> G2["Qualité et performances dépendent de l’implémentation"]
        V1["Vello : projet indépendant de rendu 2D"]
    end
```

Pour le rendu 3D temps réel, <strong>Chris Green (Valve, 2007)</strong> a présenté une méthode de <strong>champs de distance signée (SDF)</strong> qui stocke la distance euclidienne $d(\mathbf{p})$ au contour. La méthode <strong>MSDF</strong> de <strong>Viktor Chlumský</strong> code des groupes d’arêtes dans les canaux RGB et utilise la médiane pour améliorer la reconstruction des coins. Le résultat dépend toujours de la résolution, de la coloration des arêtes et de l’interpolation :

$$d_{\text{MSDF}} = \operatorname{median}(r, g, b) = \max\Bigl(\min(r, g),\; \min\bigl(\max(r, g),\; b\bigr)\Bigr)$$

`Slug`, d’Eric Lengyel, affiche des contours vectoriels directement sur le GPU sans atlas de glyphes précalculé. `Vello` est un projet indépendant de rendu 2D, d’architecture différente. La qualité et les performances dépendent de l’implémentation et de la scène ; aucun résultat sans artefact n’est garanti dans tous les cas.
## Références

- [Microsoft OpenType: TrueType fundamentals](https://learn.microsoft.com/en-us/typography/opentype/spec/ttch01)
- [Microsoft: ClearType antialiasing and supported LCD layout](https://learn.microsoft.com/en-us/windows/win32/gdi/cleartype-antialiasing)
- [FreeType API: LCD subpixel rendering and filter weights](https://freetype.org/freetype2/docs/reference/ft2-lcd_rendering.html)
- [Chlumský, Sloup, and Šimeček: Improved Corners with Multi-Channel Signed Distance Fields (2018)](https://dcgi.fel.cvut.cz/en/publications/2018/sloup-cgf-msdf/)
- [Lengyel: GPU-Centered Font Rendering Directly from Glyph Outlines (JCGT, 2017)](https://jcgt.org/published/0006/02/02/)
- [Lengyel: A Decade of Slug (2026)](https://terathon.com/blog/decade-slug.html)
- [Vello renderer architecture](https://github.com/linebender/vello/blob/main/ARCHITECTURE.md)
- [W3C CSS Color 4 : sRGB et lumière linéaire](https://www.w3.org/TR/css-color-4/)
- [Khronos : définition GLSL de `smoothstep`](https://registry.khronos.org/OpenGL/specs/gl/GLSLangSpec.1.20.pdf)
