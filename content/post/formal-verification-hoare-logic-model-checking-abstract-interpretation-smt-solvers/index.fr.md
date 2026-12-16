---
title: "Comment vérifier qu’un programme respecte des propriétés spécifiées sans l’exécuter ? Vérification formelle et model checking"
description: "De la maxime de Dijkstra et du théorème de Rice à la logique de Floyd-Hoare, aux solveurs SMT Z3, au Model Checking temporel (TLA+), à l'explosion d'Ariane 5, à l'interprétation abstraite de Cousot (connexions de Galois) et aux assistants de preuve (Coq, Lean 4, CompCert, seL4)."
slug: "formal-verification-hoare-logic-model-checking-abstract-interpretation-smt-solvers"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Informatique"
tags:
  - "Formal Verification"
  - "Software Engineering"
  - "Programming Languages"
  - "Logic"
  - "Computer Science"
math: true
draft: false
---

## 1. Limites des tests et indécidabilité : pourquoi réussir 1 000 000 de tests ne suffit pas à prouver la correction

### 1.1 L'aphorisme immortel de Dijkstra et l'explosion combinatoire

Dans ses *Notes on Structured Programming*, publiées en 1970, le lauréat du prix Turing <strong>Edsger W. Dijkstra</strong> a écrit sa célèbre remarque sur les tests. [Source originale (EWD 268)](https://www.cs.utexas.edu/~EWD/transcriptions/EWD02xx/EWD268.html)

> <strong>"Program testing can be used to show the presence of bugs, but never to show their absence!"</strong>
> (Les tests de programmes peuvent servir à montrer la présence de bugs, mais jamais leur absence !)

Des tests finis peuvent établir une propriété sur un domaine d’entrée fini si tous les cas sont vérifiés. Réussir un échantillon non exhaustif ne prouve généralement pas la correction pour toutes les entrées.

Prenons une simple fonction pure `f(x, y)` acceptant deux entiers signés de 64 bits (`int64_t`). Le nombre total de paires d'entrées possibles est :

$$N_{\text{inputs}} = 2^{64} \times 2^{64} = 2^{128} \approx 3,4028 \times 10^{38}$$

Même avec un supercalculateur testant <strong>un milliard ($10^9$) de cas par seconde</strong>, il faudrait environ <strong>$1,08 \times 10^{22}$ années</strong> — soit 780 milliards de fois l'âge de l'univers — pour épuiser toutes les entrées de cette unique fonction ! En présence d'allocations dynamiques sur le tas, de paquets réseau et d'entrelacements (interleavings) non déterministes de threads, l’espace des exécutions peut être non borné ou infini selon le modèle et ses hypothèses.

En 2006, <strong>Joshua Bloch</strong> (Google) révéla un bug resté caché pendant <strong>9 ans</strong> dans la bibliothèque standard Java (`java.util.Arrays.binarySearch`) : le célèbre <strong>bug de dépassement d'entier de la recherche dichotomique</strong> :

```java
public static int binarySearch(int[] a, int key) {
    int low = 0;
    int high = a.length - 1;
    while (low <= high) {
        int mid = (low + high) / 2; // ★ BUG FATAL : dépassement d'entier si low + high >= 2^31 !
        int midVal = a[mid];
        if (midVal < key) low = mid + 1;
        else if (midVal > key) high = mid - 1;
        else return mid;
    }
    return -(low + 1);
}
```

Lorsque la somme `low + high` dépasse la limite d'un entier signé sur 32 bits, Java replie le résultat en complément à deux vers un nombre négatif ; l'addition elle-même ne déclenche pas d'exception. En revanche, ce `mid` négatif peut provoquer une exception `ArrayIndexOutOfBoundsException` lors de l'accès `a[mid]`. [[rapport original de Bloch (2006)]](https://research.google/blog/extra-extra-read-all-about-it-nearly-all-binary-searches-and-mergesorts-are-broken/) ([Spécification du langage Java, §4.2.2](https://docs.oracle.com/javase/specs/jls/se17/html/jls-4.html#jls-4.2.2))

### 1.2 Le problème de l'arrêt de Turing (1936) et le théorème de Rice (1953)

Pourquoi un analyseur général ne peut-il pas décider, pour chaque programme $P$ et chaque entrée, si le programme termine ? Le problème de l’arrêt exclut un décideur exact qui terminerait toujours pour tous les programmes et toutes les entrées. Le théorème de Rice étend cette limite aux propriétés extensionnelles non triviales des fonctions partielles calculées par les programmes :

$$\text{Théorème (Rice, 1953) : Toute propriété extensionnelle non triviale } \mathcal{S} \text{ des fonctions partiellement calculables est indécidable.}$$

([Stanford Encyclopedia of Philosophy: Recursive Functions, §3.2](https://plato.stanford.edu/archives/sum2025/entries/recursive-functions/index.html#Undecidability))

Le théorème de Rice porte sur les propriétés extensionnelles non triviales de la fonction partielle calculée par un programme ; il ne décide pas directement d’événements comme une division par zéro. Démontrer l’indécidabilité d’un événement précis exige une formalisation et une réduction spécifiques. Aucun analyseur général ne peut donc décider toutes les questions d’arrêt et ces propriétés pour tous les programmes Turing-complets. Les outils pratiques limitent les programmes, modèles ou propriétés pris en charge, ou laissent certains cas indéterminés.

### 1.3 Ce que la vérification formelle peut prouver malgré l'indécidabilité

La <strong>vérification formelle</strong> ne décide pas toute propriété de tout programme. Elle établit des preuves pour un modèle et une propriété explicités. Certaines méthodes nécessitent des invariants ou des lemmes fournis par une personne ; un analyseur peut aussi renvoyer une alarme, `unknown` ou un délai dépassé. Lorsqu'une méthode saine établit la sûreté, sa conclusion se limite à la propriété formalisée, au modèle et aux hypothèses retenues. Dans une analyse qui calcule une <strong>sur-approximation saine (Sound Over-Approximation)</strong> $\mathcal{R}_{\text{approx}} \supseteq \mathcal{R}_{\text{exact}}$, on peut alors vérifier que l'ensemble des états d'erreur modélisés $\mathcal{B}$ est disjoint de cette approximation :

$$\mathcal{R}_{\text{approx}} \cap \mathcal{B} = \emptyset \implies \mathcal{R}_{\text{exact}} \cap \mathcal{B} = \emptyset$$

```mermaid
flowchart TD
    A["Questions générales d'accessibilité et de sûreté pour des programmes arbitraires (certaines sont indécidables par réduction depuis l'arrêt)"] --> B["Les 4 Piliers de la Vérification Formelle"]
    B --> C["Pilier 1 : Vérification Déductive (Logique de Hoare & SMT)"]
    B --> D["Pilier 2 : Model Checking (Logique Temporelle & TLA+)"]
    B --> E["Pilier 3 : Interprétation Abstraite (Connexions de Galois & Astrée)"]
    B --> F["Pilier 4 : Assistants de Preuve (Coq / Rocq, Lean 4, Isabelle)"]
    C --> C1["Fournir un invariant I ; Z3 tente de prouver automatiquement les VC dans les théories prises en charge"]
    D --> D1["Modèle de Kripke fini M ; exploration symbolique de l’espace d’états via BDD/SAT/IC3"]
    E --> E1["Sur-approximation automatique R_exact ⊆ γ(a#) prouvant γ(a#) ∩ Bad = ∅"]
    F --> F1["Isomorphisme de Curry-Howard : selon le système, les preuves sont vérifiées par un noyau ou des règles d’inférence de confiance"]
```

---

## 2. Pilier 1 : Vérification déductive — Logique de Floyd-Hoare, plus faible précondition et solveurs SMT

### 2.1 Le triplet de Hoare, les invariants de boucle et les variants

En 1969, <strong>C. A. R. Hoare</strong> fonda la <strong>logique de Floyd-Hoare</strong> autour du <strong>triplet de Hoare</strong> :

$$\{P\}\; C \;\{Q\}$$

- <strong>Correction partielle</strong> : Si la précondition $P$ est vraie avant l'exécution de la commande $C$, et <strong>si $C$ termine</strong>, alors la postcondition $Q$ est vraie après.
- <strong>Correction totale</strong> : Sous la précondition $P$, <strong>$C$ termine obligatoirement</strong> en un nombre fini d'étapes et satisfait $Q$.

Les règles d'inférence fondamentales incluent l'axiome d'affectation $\{\,Q[E/x]\,\}\; x := E \;\{\,Q\,\}$ (avec une substitution qui évite que les variables libres de $E$ soient capturées par des variables liées) et la règle de la boucle `while` munie d'un <strong>invariant de boucle</strong> $I$ et d'un <strong>variant (fonction de rang)</strong> $V \in \mathbb{N}$ strictement décroissant :

$$\frac{\{I \land B \land V = v_0\}\; S \;\{I \land V < v_0\} \qquad (I \land B) \implies V \ge 0}{[I]\; \text{while } B \text{ do } S \;[I \land \neg B]}$$

Grâce au calcul de la <strong>plus faible précondition (Weakest Precondition, $\text{wp}(C, Q)$)</strong> introduit par Dijkstra en 1975, la preuve d'un programme est réduite à des formules logiques appelées <strong>conditions de vérification (VCs)</strong> : $P \implies \text{wp}(C, Q)$.

<strong>Règles de wp en bref.</strong> [texte original EWD 472 (1975)](https://www.cs.utexas.edu/~EWD/transcriptions/EWD04xx/EWD472.html) Le calcul remonte depuis la postcondition souhaitée $Q$:

$$\begin{aligned}
\text{wp}(\text{skip},Q)&=Q\\
\text{wp}(x:=E,Q)&=Q[E/x]\\
\text{wp}(C_1;C_2,Q)&=\text{wp}(C_1,\text{wp}(C_2,Q))\\
\text{wp}(\text{if }B\text{ then }C_1\text{ else }C_2,Q)&=(B\implies\text{wp}(C_1,Q))\land(\neg B\implies\text{wp}(C_2,Q))
\end{aligned}$$

Pour une boucle, il faut un invariant et vérifier son initialisation, sa préservation et la condition à la sortie ; cela établit seulement la correction partielle. La correction totale exige aussi une mesure qui diminue à chaque itération selon un ordre bien fondé. Dans l’exemple Dafny ci-dessous, `decreases high - low` remplit ce rôle. Ces obligations ne rendent pas la vérification de tout programme entièrement automatique.
### Calcul de la précondition la plus faible

Le calcul de la précondition la plus faible (wp) transforme une postcondition $Q$ en le prédicat le plus faible sur l’état initial qui garantit que la commande $C$ se termine en satisfaisant $Q$.

### 2.2 Exemple : spécifier une recherche dichotomique et examiner ses obligations de preuve avec Dafny

Remarque : le type `int` de Dafny désigne les entiers mathématiques non bornés. Cet exemple ne prouve donc pas à lui seul l’absence de débordement des entiers machine. Il faut modéliser, par exemple, `bv32` ou des contraintes de plage explicites. La preuve ne porte que sur la spécification et les hypothèses écrites. L’exemple est illustratif : il a été examiné statiquement, mais n’a pas été exécuté avec Dafny.

```dafny
method BinarySearch(a: array<int>, key: int) returns (index: int)
  requires forall i, j :: 0 <= i < j < a.Length ==> a[i] <= a[j]
  ensures 0 <= index ==> index < a.Length && a[index] == key
  ensures index < 0 ==> forall k :: 0 <= k < a.Length ==> a[k] != key
{
  var low := 0;
  var high := a.Length;
  while low < high
    invariant 0 <= low <= high <= a.Length
    invariant forall i :: 0 <= i < a.Length && !(low <= i < high) ==> a[i] != key
    decreases high - low
  {
    var mid := low + (high - low) / 2; // Dafny int désigne des entiers mathématiques ; modéliser séparément l’overflow machine.
    if a[mid] < key { low := mid + 1; }
    else if key < a[mid] { high := mid; }
    else { return mid; }
  }
  return -1;
}
```

---

### Solveurs SMT et exécution symbolique

Un solveur SMT étend la recherche booléenne SAT à des théories de fond prises en charge, par exemple l’arithmétique linéaire, l’égalité avec fonctions non interprétées, les vecteurs de bits de taille fixe et les tableaux. Dans des architectures comme DPLL(T)/CDCL(T), le moteur SAT coopère avec des solveurs pour ces théories. Si la négation d’une condition de vérification est insatisfaisable (`unsat`), la condition est établie dans la théorie et sous les hypothèses encodées ; `sat` fournit un modèle contradictoire. Le solveur peut aussi répondre `unknown` ou atteindre le délai maximal.

En **exécution symbolique**, l’outil utilise des entrées symboliques. À chaque branche, il ajoute la condition ou sa négation à la condition de chemin et demande au solveur SMT si ce chemin est satisfaisable. Il peut ainsi produire des entrées de test concrètes pour les chemins explorés. Le nombre de chemins peut toutefois croître rapidement : leur exploration exhaustive n’est pas garantie. [Documentation de Z3](https://z3prover.github.io/papers/programmingz3), [présentation de KLEE](https://github.com/klee/klee/blob/master/docs/overview)

## 3. Pilier 2 : Model Checking et logique temporelle — Exploration exhaustive des systèmes distribués

### 3.1 Structures de Kripke et logiques temporelles LTL / CTL

La vérification de modèles temporelle est issue des travaux indépendants de Clarke et Emerson (1981), puis de Queille et Sifakis (1982). Clarke, Emerson et Sifakis ont partagé le prix Turing 2007 pour leurs contributions au développement de cette technique. Leslie Lamport a développé TLA+ et reçu le prix Turing 2013 pour ses contributions aux systèmes distribués et concurrents. Le système est généralement représenté par un modèle fini ou une abstraction finie, et ses propriétés sont exprimées en LTL ou CTL. Les résultats ne concernent que le modèle et les hypothèses encodés. ([Clarke and Lerda, 2007](https://www.cs.cmu.edu/~flerda/publications/clarke07model.pdf); [ACM award announcement](https://www.acm.org/binaries/content/assets/press_releases/turing-award-13b.pdf))

1. <strong>Sûreté (Safety — « Rien de mauvais n'arrive jamais »)</strong> : Exclusion mutuelle :
   $$\text{LTL} : \quad \mathbf{G}\, \neg (\text{crit}_1 \land \text{crit}_2) \qquad \text{CTL} : \quad \mathbf{AG}\, \neg (\text{crit}_1 \land \text{crit}_2)$$
2. <strong>Vivacité (Liveness — « Quelque chose de bon finit toujours par arriver »)</strong> : Absence de famine :
   $$\text{LTL} : \quad \mathbf{G}\, (\text{req}_1 \implies \mathbf{F}\, \text{crit}_1) \qquad \text{CTL} : \quad \mathbf{AG}\, (\text{req}_1 \implies \mathbf{AF}\, \text{crit}_1)$$

Cette formule exprime une exigence de progression, mais ne garantit pas à elle seule que l’implémentation progresse. Si la progression dépend de l’ordonnancement, il faut préciser les hypothèses d’équité pour les actions concernées ; sans elles, le modèle peut autoriser le report indéfini d’un processus activable.

Cette formule de vivacité exprime une exigence de progression dans le modèle, mais ne garantit pas à elle seule que l’implémentation progresse. Si le progrès dépend de l’ordonnanceur, il faut préciser dans le modèle les hypothèses d’équité pertinentes ; sinon, une exécution peut reporter indéfiniment un processus activable.

### 3.2 Automates de Büchi, BDDs, IC3 et le succès de TLA+ chez AWS

Cette approche par automates, illustrée par la <a href="https://spinroot.com/spin/Man/ltl.html">documentation de SPIN</a>, construit un automate de Büchi pour la négation de la propriété LTL, puis son produit synchrone avec le modèle du système et recherche un cycle acceptant atteignable. Un tel cycle représente une trace infinie contre-exemple dans le modèle. Cette description correspond au parcours illustré par SPIN et ne signifie pas que TLC suive la même procédure.


La vérification symbolique peut représenter des ensembles d’états et des transitions, par exemple avec des BDD, puis calculer l’accessibilité sans énumérer chaque état. La taille de cette représentation dépend fortement de la structure du modèle et de l’ordre des variables : les BDD peuvent être compactes, mais aussi croître fortement. Il n’existe donc ni limite générale du nombre d’états ni garantie de performance.

Pour l’algorithme de réplication et de tolérance aux pannes de DynamoDB, l’[article d’AWS](https://lamport.azurewebsites.net/tla/formal-methods-amazon.pdf) rapporte un bug susceptible d’entraîner une perte de données ; la trace contre-exemple la plus courte comportait 35 étapes de haut niveau. Il s’agit d’une trace du modèle, sous ses hypothèses ; cela ne signifie ni que tous les comportements en production ont été modélisés ni que des tests n’auraient pas pu trouver le bug.

---

### Croissance de l’espace d’états : BDD, BMC, k-induction et IC3/PDR

Le nombre d’états possibles peut croître rapidement avec le nombre de processus et de variables. Les **diagrammes de décision binaires (BDD)** représentent les ensembles d’états par des fonctions booléennes. Cette représentation peut être compacte, mais sa taille dépend fortement de la structure du modèle et de l’ordre des variables, et peut elle aussi croître de façon explosive.

La **vérification de modèles bornée (BMC)** déroule la relation de transition jusqu’à la borne $k$ et demande à SAT si un chemin atteint un état erroné dans cette limite. `sat` fournit un contre-exemple ; `unsat` exclut seulement les chemins encodés jusqu’à $k$. Une borne de complétude ou une autre preuve est nécessaire pour établir la sûreté sans borne. La **k-induction** combine un cas de base pour les $k$ premières étapes et une étape inductive sur toute séquence de $k$ états sûrs ; des invariants renforcés peuvent être nécessaires.

**IC3/PDR** vise les propriétés de sûreté et utilise des requêtes SAT pour apprendre progressivement des clauses inductives. Il peut produire un invariant inductif ou un contre-exemple. Ces méthodes sont complémentaires et aucune ne supprime généralement l’explosion de l’espace d’états. [Article sur les BDD](https://people.eecs.berkeley.edu/~russell/classes/cs289/f04/readings/Bryant%3A1986.pdf), [article sur le BMC](https://ix.cs.uoregon.edu/~michal/Classes/04u/fsv/readings/Biere-BMC.pdf), [induction avec SAT](https://www.di.ens.fr/~pouzet/cours/mpri/bib/sheeran-FMCAD00.pdf), [IC3/PDR](https://theory.stanford.edu/~arbrad/papers/IC3.pdf)

## 4. Pilier 3 : Interprétation abstraite et la catastrophe du vol 501 d'Ariane 5

### 4.1 4 juin 1996 : L’échec du vol 501 d’Ariane 5

Selon la commission d’enquête, les informations de guidage et d’attitude ont été perdues environ 37 secondes après l’allumage du moteur principal (environ 30 secondes après le décollage), puis le lanceur s’est désintégré sous l’effet des forces aérodynamiques à H0+39 secondes. Les quatre satellites Cluster ont également été perdus. Le SRI de secours est tombé en panne à H0+36,7 secondes, puis le SRI actif a connu la même défaillance environ 50 millisecondes plus tard. L’ordinateur de bord a pris les informations de diagnostic transmises par le SRI actif pour des données de vol et a commandé de grands mouvements des tuyères.

La chronologie et les conclusions techniques figurent dans le <a href="https://esamultimedia.esa.int/docs/esa-x-1819eng.pdf">rapport original de la commission d’enquête Ariane 501 (PDF en anglais)</a>. Selon le rapport, un module Ada d’alignement hérité d’Ariane 4 est resté actif environ 40 secondes après le décollage en raison d’une exigence antérieure. Lors de la conversion de BH, une valeur liée à la vitesse horizontale, d’un flottant 64 bits en entier signé 16 bits, la plage représentable a été dépassée. Cette conversion n’étant pas protégée contre un Operand Error, celui-ci a déclenché une exception logicielle qui a arrêté le SRI.


### 4.2 Interprétation abstraite (1977) et résultat documenté d’Astrée sur l’Airbus A340

Inventée dès 1977 par les chercheurs français <strong>Patrick Cousot</strong> et <strong>Radhia Cousot</strong>, l'<strong>interprétation abstraite</strong> relie le treillis concret $(\mathcal{C}, \subseteq) = (\mathcal{P}(\Sigma), \subseteq)$ à un treillis abstrait $(\mathcal{A}, \sqsubseteq^\#)$ (intervalles $[a,b]$, octogones $\pm x \pm y \le c$ d'Antoine Miné, polyèdres convexes) par une <strong>connexion de Galois</strong> :

$$(\mathcal{C}, \subseteq) \underset{\alpha}{\overset{\gamma}{\leftrightarrows}} (\mathcal{A}, \sqsubseteq^\#) \quad \text{telle que} \quad \alpha(S) \sqsubseteq^\# a^\# \iff S \subseteq \gamma(a^\#)$$

Pour décrire l’accessibilité, soit $S_0$ l’ensemble des états initiaux et $\operatorname{Post}(S)$ l’ensemble des successeurs de $S$ en une transition. Définissons $F(S)=S_0 \cup \operatorname{Post}(S)$ ; son plus petit point fixe est l’ensemble des états accessibles. Si la transformation abstraite est sûre et si $a^{\#}$ contient les états initiaux et vérifie $F^{\#}(a^{\#}) \sqsubseteq^{\#} a^{\#}$, alors $a^{\#}$ contient tous les états accessibles. Le widening peut aider à calculer en un nombre fini d’étapes un tel post-point fixe sûr, sans garantir qu’il s’agisse du plus petit point fixe abstrait. La précision dépend du domaine et de la configuration de l’analyse.

Soit $\mathcal{B}$ l’ensemble des états erronés définis dans le modèle. Si $\gamma(a^{\#}) \cap \mathcal{B} = \emptyset$, l’analyse établit que ces états sont inaccessibles selon la sémantique et les hypothèses du modèle. Cela n’exclut pas les erreurs hors de ce modèle.

$$S_0 \subseteq \gamma(a^{\#}), \qquad F^{\#}(a^{\#}) \sqsubseteq^{\#} a^{\#} \quad\Longrightarrow\quad \mathcal{R}_{\text{exact}} = \operatorname{lfp} F \subseteq \gamma(a^{\#})$$

```mermaid
flowchart TD
    subgraph Concrete["Domaine Concret C = P(Σ)"]
        S["Ensemble d'états concrets S"] -->|"Transition en un pas Post"| FS["États successeurs Post(S)"]
        LFP_C["États accessibles R_exact = lfp F; F(X)=S₀ ∪ Post(X)"]
    end
    subgraph Abstract["Domaine Abstrait A (Intervalles / Octogones / polyèdres convexes)"]
        A_elem["État abstrait a#"] -->|"Transition abstraite en un pas Post#"| FA["État abstrait suivant Post#(a#)"]
        LFP_A["Post-point fixe abstrait sûr a# avec S₀ ⊆ γ(a#) (éventuellement calculé par widening ∇)"]
    end
    S -->|"Abstraction α(S)"| A_elem
    FA -->|"Concrétisation γ(Post#(a#)) ⊇ Post(γ(a#))"| FS
    LFP_A -->|"Sur-approximation sûre : R_exact ⊆ γ(a#)"| LFP_C
```

L’analyseur statique <strong>Astrée</strong> vise à démontrer l’absence d’erreurs d’exécution définies dans les programmes C pris en charge. Selon les archives du projet, en novembre 2003 Astrée a analysé automatiquement le logiciel primaire de commandes de vol Fly-by-Wire de l’Airbus A340, soit 132 000 lignes de C, et a démontré l’absence d’erreurs d’exécution. L’analyse a duré 1 h 20 sur un PC 32 bits à 2,8 GHz doté de 300 Mo de mémoire. Il s’agissait du premier résultat documenté sans fausse alarme pour un logiciel réactif critique pour la sécurité. Cette conclusion se limite aux erreurs étudiées, au programme analysé et aux hypothèses du modèle ; elle ne signifie pas que le logiciel est exempt de tout défaut. À partir de 2004, Astrée a aussi été étendu aux codes de commandes de vol électriques de la série A380. [Présentation du projet Astrée](https://www.astree.ens.fr/)

---

### 4.3 Domaines numériques abstraits : intervalles, octogones et polyèdres convexes

Les domaines numériques se distinguent par les relations qu’ils préservent entre variables. Le **domaine des intervalles** suit séparément les bornes inférieure et supérieure de chaque variable ; il est simple, mais perd généralement des relations comme $x=y$. Le **domaine des octogones** représente des contraintes de la forme $\pm x_i \pm x_j \le c$. Après `y := x`, il peut donc conserver $x=y$ et déduire $z=0$ pour `z := x - y`. Les **polyèdres convexes** représentent des inégalités linéaires générales et expriment ainsi des relations plus riches.

| Domaine | Forme des contraintes | Compromis principal |
| :--- | :--- | :--- |
| Intervalles | $l_i \le x_i \le u_i$ | Faible coût ; perd les relations entre variables |
| Octogones | $\pm x_i \pm x_j \le c$ | Préserve les relations entre paires ; la fermeture DBM standard coûte $O(n^3)$ pour des contraintes rationnelles/réelles ; un traitement entier de haute précision peut atteindre $O(n^4)$ au pire cas |
| Polyèdres convexes | Inégalités linéaires générales | Grande expressivité ; au pire, le coût peut croître exponentiellement selon la dimension, la représentation et l’opération |

L’analyse statique approxime généralement par excès les états accessibles et peut produire de fausses alertes. Ses conclusions se limitent à la propriété, au modèle et aux hypothèses analysés. [Article sur le domaine des octogones](https://mine.perso.lip6.fr/publi/article-mine-HOSC06.pdf), [sur le coût des polyèdres convexes](https://doi.org/10.1016/j.entcs.2018.03.004)

Pour analyser les boucles, on itère les états abstraits afin d’approcher un point fixe. L’<strong>opérateur widening (∇)</strong> accélère la convergence en extrapolant les suites croissantes et permet d’atteindre un post-point fixe sûr en un nombre fini d’étapes. Le narrowing peut améliorer la précision, mais le résultat dépend des opérateurs et de l’ordre d’itération ; en général, ce n’est pas le plus petit point fixe abstrait. [Article original de Cousot et Cousot (1977)](https://www.di.ens.fr/~cousot/COUSOTpapers/publications.www/CousotCousot-POPL-77-ACM-p238--252-1977.pdf)

Les coûts diffèrent aussi : la fermeture standard d’une matrice de bornes différentielles (DBM) pour les octogones coûte $O(n^3)$ avec des contraintes rationnelles/réelles ; un traitement entier de haute précision peut atteindre $O(n^4)$ au pire cas ; les opérations sur les polyèdres convexes ont une complexité exponentielle au pire cas en fonction de la dimension. Le coût pratique dépend de la représentation et de l’opération.

## 5. Pilier 4 : Assistants de preuve (Coq / Rocq, Lean 4, Isabelle) et synthèse comparative

Le principe de Curry-Howard s’applique directement aux systèmes à types dépendants comme Coq/Rocq et Lean 4 : les propositions correspondent à des types et les preuves à des termes. Isabelle/HOL suit, elle, une architecture d’inférence de style LCF. Les exemples de CompCert et seL4 ci-dessous montrent des propriétés démontrées dans le cadre de spécifications formalisées.

Le langage central de Coq/Rocq est le <strong>Calculus of Inductive Constructions (CIC)</strong> ; le noyau de Lean 4 vérifie une variante du <strong>Calculus of Constructions</strong> enrichie de types inductifs. Tous deux reposent sur la théorie des types dépendants (<a href="https://rocq-prover.org/doc/V9.3.0/refman/language/cic.html">référence Rocq</a> ; <a href="https://lean-lang.org/doc/reference/latest/Elaboration-and-Compilation/#the-kernel">référence du noyau Lean</a>).
1. <strong>CompCert (Xavier Leroy, INRIA)</strong> : compilateur C vérifié en Coq. Lors des essais Csmith (PLDI 2011), aucune erreur de génération de code n’a été trouvée dans le middle-end vérifié de CompCert, tandis que des erreurs ont été détectées dans GCC et LLVM. Il s’agit d’un résultat de test limité à la partie examinée, et non d’une garantie générale d’absence de défauts. En trois ans, l’étude a signalé aux développeurs plus de 325 bogues de compilateur jusque-là inconnus. [Étude Csmith (PLDI 2011)](https://www.flux.utah.edu/paper/yang-pldi11/)
2. <strong>seL4 (Gerwin Klein et al.)</strong> : la preuve initiale a établi que l’implémentation C vérifiée respecte la spécification abstraite. Elle couvrait alors environ 7 500 lignes de C et supposait corrects le compilateur, l’assembleur, le code de démarrage et le matériel. Des preuves binaires et de sécurité ont ensuite été ajoutées pour certaines configurations et plateformes ; elles ne s’appliquent pas indistinctement à chaque version de seL4. [Documentation CompCert](https://compcert.org/doc/), [article seL4 de 2009](https://sel4.systems/Research/pdfs/sel4-formal-verification-os-kernel.pdf), [portée de la vérification](https://sel4.org/Verification/proofs.html), [statistiques des preuves](https://trustworthy.systems/projects/OLD/l4.verified/numbers)

| Paradigme de vérification | Fondement mathématique | Outils & Langages | Automatisation | Applications industrielles | Forces & Compromis |
| :--- | :--- | :--- | :--- | :--- | :--- |
| <strong>1. Vérification déductive</strong> | Logique de Hoare, calcul $\text{wp}$, solveurs SMT | <strong>Dafny</strong>, <strong>Frama-C</strong>, <strong><a href="https://docs.adacore.com/spark2014-docs/html/ug/en/introduction.html">SPARK Ada</a></strong>, <strong>Verus</strong>, <strong>Z3</strong> | Semi-automatique (Invariants + SMT) | Cryptographie, contrôle aérien, <a href="https://www.amazon.science/publications/formally-verified-cloud-scale-authorization">AWS AuthV2 (vérifié avec Dafny)</a> et <a href="https://www.amazon.science/blog/how-we-built-cedar-with-automated-reasoning-and-differential-testing">Cedar</a> (modèle Dafny prouvé ; implémentation Rust testée par différentiation) | Peut démontrer des propriétés fonctionnelles spécifiées par rapport à une spécification formelle ; le résultat dépend de cette spécification et de ses hypothèses, et exige souvent des invariants de boucle. |
| <strong>2. Model Checking</strong> | Structures de Kripke, LTL/CTL, Büchi, BDDs | <strong>TLA+ (TLC)</strong>, <strong>SPIN</strong>, <strong>NuSMV</strong>, <strong>CBMC</strong> | L’exploration est automatisée une fois le modèle fini et la propriété à vérifier spécifiés (<a href="https://spinroot.com/spin/Man/Manual.html">manuel de SPIN</a>) | <strong>AWS S3 & DynamoDB</strong>, Paxos/Raft, processeurs | Peut produire des traces concrètes de contre-exemple dans le modèle analysé ; leur validité pour une implémentation dépend de la correspondance avec le modèle, et l’explosion de l’espace d’états reste une limite. |
| <strong>3. Interprétation abstraite</strong> | Treillis complets, connexions de Galois et approximation de points fixes | <strong>Astrée</strong>, <strong>Polyspace</strong>, <strong>Infer</strong> | Automatisée pour les propriétés prises en charge ; vérifier hypothèses et alarmes | Analyse Astrée des commandes de vol de l’Airbus A340 ; analyses ultérieures de l’A380 | Analyse de grands programmes pour des propriétés de sûreté définies ; l’approximation peut produire de fausses alarmes. |
| <strong>4. Preuve interactive de théorèmes</strong> | Coq/Rocq et Lean 4 : Curry-Howard / théorie des types dépendants<br>Isabelle/HOL : logique d’ordre supérieur (HOL) / inférence de style LCF | <strong>Coq (Rocq)</strong>, <strong>Lean 4</strong>, <strong>Isabelle/HOL</strong>, <strong>Agda</strong>, <strong>F&#42;</strong> | Coq/Rocq et Lean vérifient les termes avec de petits noyaux ; Isabelle/HOL suit le modèle LCF et ses règles d’inférence de confiance | CompCert, propriétés vérifiées de seL4 et la <a href="https://project-everest.github.io/record/">couche d’enregistrement TLS 1.3 (Project Everest)</a> | Garantit une propriété spécifiée sous hypothèses ; coût de preuve élevé. |

Les modèles de langage peuvent proposer du code, des invariants et des étapes de preuve, mais leurs résultats peuvent être erronés. Les outils de vérification ne contrôlent que la propriété formalisée sous les hypothèses indiquées ; une assistance par IA ne dispense donc pas de vérifier la spécification, les hypothèses et la base de confiance.

La vérification initiale de la correction fonctionnelle de seL4 a demandé environ 20 personnes-années de travail de preuve ; le projet estime à environ 25 personnes-années le total pour la conception, la documentation, l’implémentation et la vérification. Ces chiffres propres au projet ne constituent pas une estimation générale de l’effort. [Statistiques de vérification de seL4](https://trustworthy.systems/projects/OLD/l4.verified/numbers) [2009 seL4 proof paper](https://trustworthy.systems/publications/nicta_full_text/3783.pdf)
