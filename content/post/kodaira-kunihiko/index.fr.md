---
title: "Kunihiko Kodaira : Premier médaillé Fields japonais et sa symphonie de géométrie"
description: "Exploration de la vie et de l'œuvre du mathématicien Kunihiko Kodaira, premier médaillé Fields du Japon, des intégrales harmoniques à la théorie des variétés complexes."
slug: "kodaira-kunihiko"
date: "2026-09-20T20:30:00+09:00"
lastmod: "2026-12-15"
image: "eyecatch.jpg"
categories: ["mathematics", "biography"]
tags: ["Kunihiko Kodaira", "Médaille Fields", "Géométrie Complexe"]
---

## 1. Introduction

Kunihiko Kodaira (1915–1997) fut le premier Japonais à recevoir la médaille Fields. Il a profondément marqué la géométrie complexe et algébrique, notamment la classification des surfaces complexes et le théorème de plongement de Kodaira. Cet article résume des faits biographiques documentés et quelques-unes de ses contributions.

## 2. Trajectoire de vie

Né à Tokyo en 1915, Kodaira jouait du piano dès son jeune âge. Il rejoignit l’Institute for Advanced Study de Princeton en 1949, reçut la médaille Fields en 1954 et rentra au Japon en 1967, où il poursuivit ses recherches et son enseignement.

```mermaid
flowchart TD
  A["Entrée à l'Université impériale de Tokyo"] -->|"Spécialisation en physique et mathématiques"| B["Recherche isolée après la Seconde Guerre mondiale"]
  B -->|"Ses articles attirent l'attention de Weyl"| C["Invité à l'Institute for Advanced Study de Princeton"]
  C -->|"Expansion des intégrales harmoniques et géométrie complexe"| D["Reçoit la médaille Fields"]
  D -->|"Université Johns Hopkins, etc."| E["Retour au Japon pour former la génération suivante"]
```

Les travaux de Kodaira sur les formes harmoniques ont contribué au développement de méthodes analytiques pour étudier la géométrie des variétés complexes. Les hypothèses variant selon les théorèmes, l’article ne présente pas ces travaux comme une extension générale aux variétés non compactes ou aux faisceaux arbitraires.

## 3. Principales réalisations mathématiques

Les mathématiques de Kodaira étaient extrêmement géométriques et intuitives.

### 3.1 Expansion des intégrales harmoniques

Les travaux de Kodaira sur les formes harmoniques ont contribué au développement de méthodes analytiques pour étudier la géométrie des variétés complexes. Les hypothèses variant selon les théorèmes, l’article ne présente pas ces travaux comme une extension générale aux variétés non compactes ou aux faisceaux arbitraires.

### 3.2 Théorème de plongement de Kodaira

Le théorème de plongement de Kodaira relie positivité et projectivité : une variété complexe compacte $X$ admet un plongement holomorphe dans un espace projectif si et seulement si elle possède un fibré en droites holomorphe positif. Pour une variété kählérienne compacte, cela équivaut à l’intégralité de sa classe de Kähler. Avec une forme de courbure normalisée par $2\pi$, un fibré positif $L$ vérifie

$$ [\omega_L] = c_1(L)_\mathbb{R} \in H^2(X, \mathbb{R}) $$

Ici, $c_1(L)_\mathbb{R}$ est l’image en cohomologie réelle de la première classe de Chern entière. Il faut distinguer les groupes de coefficients : la classe de la forme différentielle n’appartient pas elle-même à $H^2(X,\mathbb Z)$.

### 3.3 Classification des surfaces complexes et dimension de Kodaira

Kodaira a contribué de manière majeure à la classification des surfaces complexes. Shigeru Iitaka a développé dans les années 1970 la dimension de Kodaira utilisée pour classer les variétés de dimension supérieure ; elle a été nommée en l’honneur de Kodaira. Si $n=\dim X$, sa valeur est $-\infty$ ou l’un des entiers $0,1,\ldots,n$. Une variété est de type général exactement lorsque $\kappa(X)=n$ ; sinon, sa dimension de Kodaira n’est pas nécessairement $-\infty$.

Cette fonction vérifie seulement, à partir d’une dimension de Kodaira connue, si la variété est de type général ; elle ne calcule pas cette dimension :

```python
def is_general_type(kappa: int, dimension: int) -> bool:
    return kappa == dimension
```

### 3.4 Théorie de Kodaira-Spencer

Avec Donald Spencer, il a fondé la théorie de la déformation des structures complexes. Il s'agissait d'une théorie révolutionnaire décrivant les propriétés d'une forme lorsque sa structure est continuellement altérée petit à petit.

## 4. Kodaira en tant qu'éducateur et le "Sens des nombres"

Dans *The Lazy Mathematician’s Notes*, Kodaira décrit une manière de percevoir les objets mathématiques comme un « sens des nombres ». Il s’agit ici d’une conception des mathématiques exprimée dans cet ouvrage, et non d’une affirmation scientifique concernant une faculté générale comparable à la vue ou à l’ouïe.

## 5. Conclusion

Les mathématiques laissées par [Kunihiko Kodaira](https://kenji.blog/fr/p/kodaira-kunihiko/) sont comme une grande symphonie où l'analyse, l'algèbre et la géométrie s'harmonisent magnifiquement. Son approche intuitive et sa profonde perspicacité continuent de fasciner de nombreux mathématiciens aujourd'hui.

## 6. Referencias / References

- [Institute for Advanced Study: Kunihiko Kodaira](https://www.ias.edu/scholars/kunihiko-kodaira)
- [International Mathematical Union: Fields Medal 1954](https://www.mathunion.org/fileadmin/IMU/Prizes/Fields/1954/index.html)
- [MacTutor: Kunihiko Kodaira](https://mathshistory.st-andrews.ac.uk/Biographies/Kodaira/)
- [CiNii Books: Kodaira publication record](https://ci.nii.ac.jp/ncid/BA47847482)
- [Andreas Höring, Kodaira embedding theorem, §4.B](https://math.univ-cotedazur.fr/u/hoering/hodge3/hodge.pdf)
- [Fujino & Reid, The Birational Classification of Algebraic Varieties](https://www.math.kyoto-u.ac.jp/~fujino/Fujino-Reid.pdf)
