---
title: "Kurt Gödel : Les théorèmes d'incomplétude et la trajectoire d'un génie mathématique"
description: "Une explication détaillée de la vie de Kurt Gödel, le plus grand logicien du XXe siècle, et des théorèmes d'incomplétude qui ont ébranlé les fondements des mathématiques."
slug: "godel"
date: "2026-09-20T20:20:00+09:00"
image: "eyecatch.jpg"
categories: ["mathematics", "biography"]
tags: ["Kurt Gödel", "Théorèmes d'incomplétude", "Mathématiques", "Logique", "Histoire"]
---

# 1. Introduction : La vie et l’œuvre de Gödel
[Kurt Gödel](https://kenji.blog/fr/p/godel/) fut l’un des grands logiciens du XXe siècle. Les **[théorèmes d’incomplétude](/fr/p/godels-incompleteness-theorems/)** publiés en 1931 ont établi des limites importantes à ce qui peut être démontré dans les systèmes formels capables d’exprimer suffisamment d’arithmétique. Ils ont profondément influencé la logique mathématique et les fondements des mathématiques, sans signifier que la vérité avait disparu des mathématiques ou des sciences.

Les travaux de Gödel ont aussi porté sur la philosophie, l’informatique et la cosmologie. Cet article présente sa vie et ses travaux mathématiques, sa relation avec Albert Einstein et des événements de ses dernières années.


# 2. La crise des mathématiques et le programme de [Hilbert](https://kenji.blog/fr/p/hilbert/)

Pour comprendre le contexte des travaux de Gödel, il faut rappeler les débats de son époque sur les fondements des mathématiques. À la fin du XIXe siècle, la théorie des ensembles de [Georg Cantor](https://kenji.blog/fr/p/cantor/) a apporté de nouvelles perspectives et des outils puissants. Cependant, certaines constructions d’ensembles sans restriction conduisaient à des contradictions, comme le [paradoxe de Russell](/fr/p/russells-paradox/).

Cela illustre le problème des constructions d'ensembles sans restriction ; cela ne signifie pas que les fondements des mathématiques dans leur ensemble reposaient uniquement sur l'intuition. Russell a ensuite traité ce paradoxe parmi les contradictions auxquelles sa théorie des types devait répondre, dans son article de 1908, [Mathematical Logic as Based on the Theory of Types](https://www.jstor.org/stable/2369948).

David Hilbert a proposé un programme visant à formaliser les mathématiques et à démontrer la cohérence de systèmes formels par des méthodes finitistes. La décidabilité et la complétude étaient également des questions centrales des recherches sur les fondements. Il serait toutefois inexact de résumer le programme de Hilbert comme la volonté de démontrer toute proposition vraie à partir des axiomes d’un seul système.

# 3. Jeunesse et philosophie du cercle de Vienne

[Kurt Gödel](https://kenji.blog/fr/p/godel/) est né le 28 avril 1906 à Brünn (aujourd’hui Brno, en République tchèque), alors en Moravie dans l’Empire austro-hongrois. Enfant, sa curiosité lui valut le surnom de « Monsieur Pourquoi » (Herr Warum). Il se remit d’un rhumatisme articulaire aigu à l’âge de six ans ; après avoir lu un livre de médecine à huit ans, il fut convaincu d’avoir le cœur fragile, et resta préoccupé par sa santé toute sa vie.

En 1924, Gödel s’inscrivit à l’Université de Vienne avec l’intention d’étudier la physique. Après avoir suivi les cours de théorie des nombres de Philipp Furtwängler, il se tourna vers les mathématiques. Étudiant, il participa aux réunions du groupe qui allait devenir le Cercle de Vienne et y fut admis en 1926. Le cercle était dirigé par le philosophe Moritz Schlick et comptait notamment Rudolf Carnap parmi ses membres.

Le cercle discutait du langage, du sens, des relations logiques et des fondements des mathématiques, et contribua à la formation du positivisme logique. Gödel ne partageait pas sa position antimétaphysique et défendit plus tard le platonisme mathématique : les objets mathématiques existent objectivement et sont découverts, non créés, par les mathématiciens.

Les sources donnent des années différentes pour l'inscription : un portrait de l'IAS publié en 2006 indique 1923, tandis que l'Université de Vienne et la Stanford Encyclopedia of Philosophy indiquent 1924. Le texte suit ces deux dernières sources.

Sources: [biographie IAS](https://www.ias.edu/kurt-g%C3%B6del-life-work-and-legacy), [profil Université de Vienne](https://geschichte.univie.ac.at/en/persons/kurt-godel), [exposition Cercle de Vienne](https://online-ausstellungen.wienbibliothek.at/wiener-kreis/en/biografien/kurt-goedel-2/), [Stanford Encyclopedia of Philosophy](https://plato.stanford.edu/entries/goedel/).

# 4. Le théorème de complétude de la logique du premier ordre

Gödel a démontré le théorème de complétude de la logique du premier ordre dans sa thèse de doctorat de 1929. Il a publié ce résultat en 1930 sous le titre Die Vollständigkeit der Axiome des logischen Funktionenkalküls. En logique du premier ordre, les quantificateurs lient des variables individuelles et non des variables de prédicat.

Gödel a montré que toute formule logiquement valide de la logique du premier ordre possède une preuve formelle finie. La complétude sémantique de la logique elle-même est différente de la complétude d'une théorie arithmétique. Les théorèmes de 1931 portant sur l'incomplétude concernent des théories formelles capables d'exprimer suffisamment d'arithmétique et satisfaisant aux conditions pertinentes de cohérence et d'axiomatisation effective. L'incomplétude de ces théories ne contredit pas la complétude sémantique de la logique du premier ordre.

Sources: Gödel, [Die Vollständigkeit der Axiome des logischen Funktionenkalküls (1930)](https://link.springer.com/article/10.1007/BF01696781); Gödel, [Über formal unentscheidbare Sätze der Principia Mathematica und verwandter Systeme I (1931)](https://link.springer.com/article/10.1007/BF01700692); [SEP: Gödel, The Completeness Theorem](https://plato.stanford.edu/entries/goedel/#2.1); [SEP: Gödel Incompleteness Theorems](https://plato.stanford.edu/entries/goedel-incompleteness/).

# 5. Le choc du [premier théorème d'incomplétude](https://kenji.blog/fr/p/godels-incompleteness-theorems/) et le codage de Gödel

En 1931, Gödel publia « Sur les propositions formellement indécidables des Principia Mathematica et des systèmes apparentés ». Cet article établit le premier théorème d’incomplétude.

Dans une formulation moderne qui intègre l’amélioration de Rosser, le premier théorème affirme que toute théorie formelle cohérente, effectivement axiomatisée et contenant assez d’arithmétique possède une phrase que la théorie ne peut ni démontrer ni réfuter. Dans son argument de 1931, Gödel supposait la ω-cohérence pour établir l’indépendance de la phrase gödelienne qu’il avait construite. En 1936, Rosser a montré qu’une autre phrase permet d’établir l’indépendance à partir de la seule cohérence. Voir la [Stanford Encyclopedia of Philosophy](https://plato.stanford.edu/entries/goedel-incompleteness/) pour plus de détails.

La relation formalisée utilisée pour construire une phrase gödelienne $G_T$ est souvent résumée ainsi :

$$ G_T \iff \neg \text{Prov}_T( \lceil G_T \rceil ) $$

Ici, $\text{Prov}_T$ est un prédicat arithmétisé de démontrabilité dans la théorie $T$, et $\lceil G_T \rceil$ est le nombre de Gödel de $G_T$. Cette écriture abrège une construction arithmétisée. Plus précisément, le lemme diagonal fournit une phrase dont la relation au prédicat de démontrabilité peut être formalisée dans la théorie.

```mermaid
flowchart TD
    A["Théorie T avec assez d’arithmétique (ω-cohérente)"] -->|"Construction par diagonalisation"| B["Phrase gödelienne G_T"]
    B -->|"Sous les hypothèses de la preuve de 1931"| C["Ni G_T ni sa négation ne sont démontrables dans T"]
    C -->|"Amélioration de Rosser en 1936"| D["Une autre phrase indépendante ne requiert que la cohérence"]
```

La numérotation de Gödel code les symboles, les formules et les preuves par des nombres naturels. Gödel a utilisé la factorisation en nombres premiers, ce qui permet de traiter des relations métamathématiques comme la démontrabilité comme des propriétés arithmétiques des nombres.

Sources : Gödel, [Sur les propositions formellement indécidables des Principia Mathematica et des systèmes apparentés I (1931)](https://link.springer.com/article/10.1007/BF01700692) ; Rosser, [Extensions of Some Theorems of Gödel and Church (1936)](https://doi.org/10.2307/2269028) ; [Stanford Encyclopedia of Philosophy : Gödel’s Incompleteness Theorems](https://plato.stanford.edu/entries/goedel-incompleteness/).

# 6. Le [second théorème d'incomplétude](https://kenji.blog/fr/p/godels-incompleteness-theorems/) et la fin du rêve de [Hilbert](https://kenji.blog/fr/p/hilbert/)

Le second théorème d’incomplétude affirme qu’une théorie formalisée cohérente $F$, contenant assez d’arithmétique, ne peut pas démontrer la phrase standard $\mathrm{Con}(F)$ qui exprime sa propre cohérence, à condition que le prédicat arithmétisé de démontrabilité satisfasse les conditions de dérivabilité requises par le théorème.

$$ F \nvdash \mathrm{Con}(F) $$

Il s’agit d’une affirmation métathéorique : « $F$ ne démontre pas $\mathrm{Con}(F)$. » Le résultat dépend de la formalisation de la démontrabilité et de la phrase de cohérence ; les conditions de dérivabilité sont donc importantes. Dire simplement qu’une théorie serait incohérente si elle démontrait sa propre cohérence omet ces conditions.

Cela limite le programme de Hilbert visant une preuve de cohérence pour l’arithmétique, sans exclure une preuve de la cohérence de $F$ dans une théorie externe plus forte.

Source : [Stanford Encyclopedia of Philosophy : Gödel’s Incompleteness Theorems, §3.2](https://plato.stanford.edu/entries/goedel-incompleteness/#3.2).

# 7. Contributions à l'[hypothèse du continu](https://kenji.blog/fr/p/continuum-hypothesis/) et l'univers constructible (L)

Gödel poursuivit ses recherches en théorie des ensembles après les **théorèmes d’incomplétude**. L’hypothèse du continu (CH), premier problème de Hilbert, affirme qu’aucune cardinalité ne se situe strictement entre l’infini dénombrable $\aleph_0$ et la cardinalité des nombres réels $2^{\aleph_0}$. Elle équivaut à $2^{\aleph_0}=\aleph_1$.

L’univers constructible $L$ est construit par étapes ordinales : à chaque étape successeur, il rassemble les sous-ensembles définissables sur l’étape précédente ; aux étapes limites, il prend l’union des étapes antérieures.

À l’aide de l’univers constructible $L$, Gödel a montré que si ZF est cohérente, le système obtenu en ajoutant l’axiome du choix (AC) et l’hypothèse généralisée du continu (GCH) l’est également. Il s’agit d’un résultat de cohérence relative, et non d’une preuve de CH elle-même.

En 1963, Paul Cohen a utilisé le forcing pour montrer que si ZFC est cohérente, alors ZFC augmenté de la négation de CH l’est aussi. Ensemble, les résultats de Gödel et de Cohen montrent que CH est indépendante de ZFC, sous l’hypothèse de cohérence de ZFC.

Sources primaires: Gödel (1938), [The Consistency of the Axiom of Choice and of the Generalized Continuum-Hypothesis](https://pmc.ncbi.nlm.nih.gov/articles/PMC1077160/); Gödel (1940), [The Consistency of the Continuum Hypothesis](https://press.princeton.edu/books/paperback/9780691079271/consistency-of-the-continuum-hypothesis); Cohen (1963), [The Independence of the Continuum Hypothesis](https://pmc.ncbi.nlm.nih.gov/articles/PMC221287/).

# 8. Exil en Amérique et amitié avec Einstein

Après l’Anschluss de 1938, lorsque l’Allemagne nazie annexa l’Autriche, Gödel craignit d’être mobilisé et demanda un visa pour les États-Unis. Avec son épouse Adele, il partit à la fin de 1939, voyagea par le chemin de fer transsibérien et par bateau, puis arriva à San Francisco le 4 mars 1940. Le couple s’installa à Princeton, où Gödel poursuivit ses travaux à l’Institute for Advanced Study (IAS).

À Princeton, Gödel se lia d’amitié avec Albert Einstein. Ils se rendaient souvent ensemble à l’Institut et en revenaient à pied, discutant en allemand de relativité et de philosophie. La formule célèbre attribuée à Einstein, selon laquelle la seule raison d’aller à l’Institut était de rentrer à pied avec Gödel, n’est pas étayée ici par une source primaire fiable et n’est donc pas reprise.

Sources : [biographie de l’Institute for Advanced Study](https://www.ias.edu/kurt-g%C3%B6del-life-work-and-legacy) et [Stanford Encyclopedia of Philosophy](https://plato.stanford.edu/entries/goedel/).

# 9. La métrique de Gödel : un univers en rotation avec des courbes temporelles fermées

Gödel étudia la relativité générale alors qu’il était, comme Einstein, associé à l’Institute for Advanced Study. En 1949, son article « An Example of a New Type of Cosmological Solutions of Einstein’s Field Equations of Gravitation » parut dans un numéro spécial de Reviews of Modern Physics consacré au 70e anniversaire d’Einstein. Il y présentait une solution exacte décrivant un univers en rotation.

Ce modèle cosmologique présente une rotation globale et une constante cosmologique négative ; il contient des courbes temporelles fermées. Dans cette solution particulière de la relativité générale, des trajets de genre temps peuvent revenir dans leur propre passé. Cela ne montre pas que le voyage dans le temps soit physiquement possible dans notre Univers.

Gödel a relié cette solution à des questions philosophiques sur l’écoulement objectif du temps. La présence de courbes temporelles fermées ne prouve pas, à elle seule, que le temps soit une illusion subjective : il s’agit d’une interprétation philosophique, et non d’une conclusion physique tirée de la seule solution.

```mermaid
flowchart LR
    A["Équations de champ d’Einstein"] -->|"Construction d’une solution avec rotation"| B["Solution d’univers en rotation de Gödel"]
    B -->|"Espace-temps défini par la solution"| C["Il existe des courbes temporelles fermées"]
    C -->|"Dans cette solution"| D["Des trajectoires temporelles peuvent revenir à des événements antérieurs"]
    D -->|"Portée du résultat"| E["La solution seule ne démontre ni ce phénomène dans notre Univers ni un voyage temporel réalisable"]
```

Sources: Gödel, [An Example of a New Type of Cosmological Solutions of Einstein’s Field Equations of Gravitation (1949)](https://journals.aps.org/rmp/abstract/10.1103/RevModPhys.21.447); Ellis and Hájek, [Contributions of K. Gödel to Relativity and Cosmology](https://doi.org/10.1017/9781316716939.004).

# 10. Philosophie et preuve ontologique de l'existence de Dieu

Gödel défendait le platonisme mathématique : il considérait la vérité mathématique comme objective et indépendante de nos définitions ou constructions.

S’inspirant d’arguments associés à Anselme, Leibniz et d’autres penseurs, il a formalisé un argument ontologique en logique modale d’ordre supérieur, à l’aide d’axiomes sur les « propriétés positives ». Sa conclusion formelle est que, sous les prémisses et les principes modaux retenus, un être répondant à la définition d’un être « divin » existe nécessairement.

Cette conclusion dépend des axiomes et des hypothèses modales utilisés. L’acceptabilité de la prémisse de possibilité et de la définition de « propriété positive » constitue une question distincte. Gödel n’a pas publié lui-même cet argument ; un manuscrit datant d’environ 1970 et une version différente préparée par Dana Scott ont été étudiés et publiés par la suite.

Une étude formelle publiée en 2025 indique que les axiomes et définitions de Gödel dans le manuscrit de 1970 sont incohérents tels qu’ils y sont présentés ; elle examine séparément des systèmes modifiés et la variante distincte de Scott.

Sources : [étude des variantes de Gödel et Scott (2025)](https://link.springer.com/article/10.1007/s00605-025-02078-x) et la [Stanford Encyclopedia of Philosophy](https://plato.stanford.edu/entries/ontological-arguments/#Gode).

# 11. L'héritage de [Turing](/fr/p/turing/) et de l'informatique

Les théorèmes d’incomplétude de Gödel font partie du contexte historique de la théorie de la calculabilité. Turing n’a toutefois pas simplement appliqué la logique de Gödel pour inventer la machine de Turing. Il a formulé son propre modèle de calcul et montré, dans son article de 1936, que le Entscheidungsproblem n’a pas de solution générale. Turing a explicitement distingué ce résultat de celui de Gödel sur les propositions indépendantes dans un système formel. À la même époque, Alonzo Church a obtenu un résultat voisin d’indécidabilité à l’aide du lambda-calcul. Voir aussi le [problème de l’arrêt](/fr/p/halting-problem/) et le [lambda-calcul](/fr/p/lambda-calculus-functional-programming/).

Roger Penrose a ensuite développé un argument reliant l’incomplétude à la calculabilité de la pensée humaine. Ses prémisses sont controversées, notamment la cohérence du système formel modélisé et la question de savoir si les humains peuvent reconnaître la vérité de son énoncé de Gödel. Les théorèmes d’incomplétude ne démontrent pas, à eux seuls, que la pensée humaine n’est pas calculable et ne fixent pas une limite précise à l’IA.

Sources : [Turing (1936), *On Computable Numbers*](https://www.cs.virginia.edu/~robins/Turing_Paper_1936.pdf), [Church (1936), *An Unsolvable Problem of Elementary Number Theory*](https://ics.uci.edu/~lopes/teaching/inf212W12/readings/church.pdf) et la [Stanford Encyclopedia of Philosophy](https://plato.stanford.edu/entries/goedel-incompleteness/).

# 12. Dernières années et décès

Après une grave hémorragie due à un ulcère duodénal, Gödel suivit un régime extrêmement strict et perdit beaucoup de poids. Dans ses dernières années, il était convaincu qu’on cherchait à l’empoisonner ; son épouse Adele goûtait donc ses aliments. Après l’hospitalisation d’Adele, Gödel refusa de manger, selon la [biographie de MacTutor](https://mathshistory.st-andrews.ac.uk/Biographies/Godel/). La [biographie de l’Institute for Advanced Study](https://www.ias.edu/kurt-g%C3%B6del-life-work-and-legacy) indique que ses troubles digestifs et, surtout, son refus de s’alimenter ont conduit à sa mort, survenue à Princeton le 14 janvier 1978. Séparément, la [Stanford Encyclopedia of Philosophy](https://plato.stanford.edu/entries/goedel/) rapporte que le certificat de décès mentionnait « starvation and inanition, due to personality disorder ». Il s’agit du compte rendu de ce qui figurait sur le certificat, à distinguer du récit biographique des événements.

# 13. Conclusion : Un éternel chercheur de vérité

Les travaux de Gödel ont précisé les limites de ce qui peut être démontré dans les systèmes formels capables d’exprimer suffisamment d’arithmétique, et ont durablement marqué la logique et les fondements des mathématiques. Son théorème de complétude, ses résultats de cohérence relative en théorie des ensembles, ses travaux sur la relativité générale et ses contributions à la philosophie des mathématiques continuent d’être étudiés dans des domaines distincts.

Pour comprendre ces apports, il faut distinguer les hypothèses de chaque théorème des interprétations philosophiques qui en sont tirées. L’œuvre de Gödel reste un point de départ important pour réfléchir à la puissance et aux limites de la preuve mathématique.
