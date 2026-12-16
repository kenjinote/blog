---
title: "Programmation dynamique et équation de Bellman"
slug: dynamic-programming-bellman-equation
description: "Introduction aux sous-problèmes, à la récurrence du sac à dos 0-1 et aux équations de Bellman. Les contraintes de capacité et les transitions stochastiques sont explicitées ; l’itération de la valeur est distinguée du Q-learning."
categories: ["computer-science", "algorithms"]
tags: ["tech", "algorithm", "dynamic-programming", "math", "computer-science"]
image: "eyecatch.jpg"
date: "2026-09-27T14:05:08+09:00"
---

## Principe de la programmation dynamique

La programmation dynamique (DP) représente un problème par des états et sous-problèmes, mémorise les valeurs calculées et les réutilise. Elle peut battre la force brute, sans être automatiquement efficace partout. Le coût dépend du nombre d’états, de leurs transitions et de la taille des entrées.

La sous-structure optimale et le chevauchement des sous-problèmes indiquent souvent que la DP peut aider. Ce sont des critères de diagnostic, pas une liste universelle de conditions strictes. La récursion naïve de Fibonacci est exponentielle ; la mémoïsation ou l’itération prend $O(n)$.

## Histoire et nom

Richard Bellman étudia les décisions en plusieurs étapes et développa la programmation dynamique au début des années 1950. Dans son autobiographie, il raconta avoir choisi ce nom dans un climat hostile à la recherche mathématique. C’est un souvenir autobiographique, pas la confirmation indépendante de chaque détail. « Programming » signifie ici planification ou optimisation, pas écriture de code.

## Mémoïsation et tabulation

La mémoïsation descendante part de l’état demandé, résout récursivement ses dépendances et met chaque résultat en cache. Elle peut éviter les états inaccessibles, mais la profondeur de récursion et la taille du cache comptent.

La tabulation ascendante remplit une table dans l’ordre où les dépendances sont déjà calculées. Elle évite les appels récursifs et explicite les états nécessaires. On peut parfois réduire la mémoire si chaque étape dépend de peu de valeurs antérieures ; retrouver un chemin ou les choix peut toutefois nécessiter la table complète.

## Exemple : sac à dos 0-1

Pour des objets de poids $w_i$ et de valeur $v_i$, on maximise la valeur sans dépasser la capacité $W$ ; chaque objet est pris au plus une fois. Pour des capacités entières, notons $D_i(c)$ la meilleure valeur parmi les $i$ premiers objets avec une capacité maximale $c$. Le cas de base est $D_0(c)=0$.

Si l’objet $i$ ne tient pas, on ne peut pas le prendre. Sinon, on compare les options « ne pas prendre » et « prendre » :

$$
D_i(c)=\begin{cases}
D_{i-1}(c), & c<w_i,\\
\max\{D_{i-1}(c),\ v_i+D_{i-1}(c-w_i)\}, & c\ge w_i.
\end{cases}
$$

La condition évite une capacité négative et la réutilisation d’un objet. La table complète demande $O(nW)$ en temps et en espace. Comme le coût dépend de la valeur numérique de $W$, et non seulement de son nombre de bits, la complexité est pseudo-polynomiale.

## Équations de Bellman

Une équation de Bellman sépare la valeur optimale en récompense immédiate et valeur optimale de l’état suivant. Pour un problème infini actualisé avec une transition déterministe $f(s,a)$, sous des hypothèses de bornitude appropriées, une forme est :

$$
V^*(s)=\max_{a\in A(s)}\{r(s,a)+\gamma V^*(f(s,a))\},\qquad 0\le\gamma<1.
$$

$A(s)$ désigne les actions possibles, $r$ la récompense immédiate et $\gamma$ l’actualisation. Un horizon fini et les états terminaux nécessitent aussi des valeurs limites explicites, souvent avec un indice temporel.

Dans un processus décisionnel de Markov (MDP) à transitions aléatoires, on prend l’espérance sur les états suivants :

$$
V^*(s)=\max_{a\in A(s)}\sum_{s'}P(s'\mid s,a)\bigl[r(s,a,s')+\gamma V^*(s')\bigr].
$$

L’équation de Bellman d’espérance pour une politique fixe $\pi$ prend l’espérance sur les actions suivant $\pi(a\mid s)$ au lieu de maximiser. Ces équations répondent à des questions différentes.

## Itération de la valeur et Q-learning

Pour un MDP fini actualisé dont le modèle est connu, l’itération de la valeur applique plusieurs fois l’opérateur d’optimalité de Bellman. Q-learning est une méthode sans modèle qui met à jour les valeurs d’action à partir de transitions observées $(s,a,r,s')$. Une mise à jour courante est :

$$
Q(s,a)\leftarrow Q(s,a)+\alpha\bigl[r+\gamma\max_{a'}Q(s',a')-Q(s,a)\bigr].
$$

Les deux méthodes sont liées à l’optimalité de Bellman, mais ne font pas le même calcul. La convergence dépend notamment de l’exploration et du taux d’apprentissage ; les grands problèmes utilisent souvent des approximations de fonction.

## À retenir

La DP définit états, cas de base et transitions, puis réutilise les sous-problèmes nécessaires. Les équations de Bellman expriment récursivement les décisions successives par une fonction de valeur. Une formulation correcte précise actions, transitions, horizon, récompenses et actualisation.

## References

- [https://pubsonline.informs.org/doi/10.1287/opre.50.1.48.17791](https://pubsonline.informs.org/doi/10.1287/opre.50.1.48.17791)
- [https://www.cs.umd.edu/class/spring2025/cmsc451-0101/Lects/cmsc451-spring25-lects.pdf](https://www.cs.umd.edu/class/spring2025/cmsc451-0101/Lects/cmsc451-spring25-lects.pdf)
- [https://ocw.mit.edu/courses/6-231-dynamic-programming-and-stochastic-control-fall-2015/pages/lecture-notes/](https://ocw.mit.edu/courses/6-231-dynamic-programming-and-stochastic-control-fall-2015/pages/lecture-notes/)
