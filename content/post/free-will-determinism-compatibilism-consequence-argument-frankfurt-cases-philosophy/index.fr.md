---
title: "Si tout est déterminé par les lois de la physique, l'être humain a-t-il un « libre arbitre » ? Déterminisme, compatibilisme et responsabilité morale"
description: "Analyse approfondie du libre arbitre et de la responsabilité morale en métaphysique analytique et neurophilosophie : le démon de Laplace et le déterminisme causal, l'argument de la conséquence de Peter van Inwagen, l'indéterminisme quantique et l'argument de la chance, l'argument de base de Galen Strawson, David Hume et les cas de Harry Frankfurt, les attitudes réactives de P.F. Strawson et le potentiel de préparation de Benjamin Libet."
slug: "free-will-determinism-compatibilism-consequence-argument-frankfurt-cases-philosophy"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Philosophie"
tags:
  - "Free Will"
  - "Metaphysics"
  - "Ethics"
  - "Philosophy of Action"
  - "Philosophy"
math: true
draft: false
---

## 1. Introduction : Le trilemme classique du déterminisme causal, du libre arbitre et de la responsabilité morale

Lorsque vous faites défiler cette page ou prenez votre tasse de café, vous pouvez éprouver le <strong>sentiment d’agentivité (Sense of Agency)</strong> : l’impression que votre manière d’agir dépend de vous et que d’autres possibilités s’offraient. Cette expérience intervient dans les débats sur l’éloge, le blâme et la responsabilité morale ; certaines justifications philosophiques de la peine s’y réfèrent. Mais soutenir que toute condamnation présuppose une capacité métaphysique d’agir autrement est une position philosophique, et non une description générale de tous les systèmes juridiques.

Pourtant, dès que nous considérons l'être humain à travers le prisme des sciences de la nature, cette intuition se heurte de plein fouet à la structure causale de l'univers physique. La contraction de vos fibres musculaires résulte de potentiels d'action neuronaux déclenchés par la libération de neurotransmetteurs dans le cortex préfrontal et les ganglions de la base — autant d'événements régis par les équations de l'électrodynamique, de la thermodynamique et de la mécanique quantique. Dès 1674, <strong>On estime qu’un cerveau humain moyen contient environ $10^{26}$ atomes ([estimation du nombre d’atomes dans un cerveau humain moyen](https://pmc.ncbi.nlm.nih.gov/articles/PMC8017709/)). Baruch Spinoza</strong> (Lettre 58) comparait l'illusion humaine du libre arbitre à une <strong>pierre lancée dans les airs</strong> qui deviendrait soudainement consciente : consciente de son effort pour continuer son mouvement mais ignorante de la main qui l'a lancée, elle se croirait parfaitement libre. (Texte primaire : [lettre 58 de Spinoza, en anglais](https://www.earlymoderntexts.com/assets/pdfs/spinoza1661part3.pdf).)

### Le démon de Laplace et la formalisation modale du déterminisme

En 1814, dans son *Essai philosophique sur les probabilités*, <strong>Pierre-Simon Laplace</strong> formula l'expérience de pensée du <strong>démon de Laplace</strong> : une intelligence qui connaîtrait à un instant donné toutes les forces qui animent la nature et la position de tous les êtres qui la composent embrasserait dans une même formule les mouvements des plus grands corps de l'univers et ceux du plus léger atome ; rien ne serait incertain pour elle, et l'avenir comme le passé serait présent à ses yeux.

En métaphysique analytique contemporaine, le <strong>déterminisme causal</strong> se définit formellement en logique modale. Soit $P_0$ une proposition vraie décrivant l'état microphysique complet de l'univers à un instant $t_0$ du passé lointain (par exemple il y a un milliard d'années), soit $L$ la conjonction de toutes les lois fondamentales de la nature, et soit $P$ une proposition vraie décrivant une action humaine à un instant ultérieur $t$ (ex. : *« Vous lèverez la main droite à l'instant $t$ »*). Le déterminisme affirme l'implication stricte suivante :

$$\Box \bigl( (P_0 \land L) \to P \bigr)$$

où $\Box$ désigne la nécessité métaphysique (*« vrai dans tous les mondes possibles »*). Dans tout monde possible partageant exactement le même passé $P_0$ et les mêmes lois $L$ que le monde actuel, la même action $P$ se produit nécessairement. Pour la définition courante et sa formulation en termes d’implication, voir l’article de la Stanford Encyclopedia of Philosophy sur le [déterminisme causal](https://plato.stanford.edu/entries/determinism-causal/).

### Principales positions dans le débat sur le libre arbitre

Cette formulation fait apparaître le trilemme classique du libre arbitre : les trois thèses suivantes semblent plausibles, mais ne peuvent pas être vraies toutes ensemble.
1. <strong>Thèse du déterminisme causal</strong> : tous les événements, y compris les décisions humaines et les mouvements du corps, sont déterminés causalement par l’état passé $P_0$ et les lois de la nature $L$.
2. <strong>Thèse incompatibiliste</strong> : si tous les événements sont déterminés par le passé et les lois, les êtres humains n’ont ni la capacité d’agir autrement ni la qualité de source ultime de leurs actes ; ils n’ont donc pas de libre arbitre.
3. <strong>Thèse de la responsabilité morale</strong> : les êtres humains disposent du libre arbitre pour au moins certains actes et en sont donc moralement responsables, au sens où ils peuvent mériter éloge, blâme ou peine.
Selon les thèses que l’on accepte ou rejette, le débat se répartit entre deux grands courants — incompatibilisme et compatibilisme — et plusieurs positions philosophiques.

```mermaid
flowchart TD
    Q1["Question 1 : Le déterminisme causal et le libre arbitre sont-ils compatibles ?"]
    Q1 -->|"Non (Incompatibilisme)"| Q2["Question 2 : Le libre arbitre existe-t-il (le déterminisme est-il faux) ?"]
    Q1 -->|"Oui (Compatibilisme)"| COMP["Déterminisme souple / Compatibilisme<br/>Hobbes, Hume, Frankfurt, Strawson, Fischer, Dennett"]

    Q2 -->|"Oui, le libre arbitre existe et le déterminisme est faux"| LIB["Libertarianisme métaphysique<br/>Chisholm, Kane, O'Connor"]
    Q2 -->|"Non, libre arbitre et responsabilité ultime sont impossibles"| HARD["Incompatibilisme dur (si le déterminisme est vrai : déterminisme dur)<br/>Pereboom, Galen Strawson"]

    LIB --> LIB1["Libertarianisme de la causalité événementielle<br/>(Robert Kane : Actions auto-formatrices / SFA)"]
    LIB --> LIB2["Libertarianisme de la causalité de l'agent<br/>(Chisholm & O'Connor : Causalité substantielle du Soi)"]

    COMP --> COMP1["Compatibilisme classique (Absence de contrainte externe)<br/>Hobbes, Locke, Hume"]
    COMP --> COMP2["Compatibilisme de la séquence actuelle & hiérarchique<br/>Frankfurt (Volitions de 2nd ordre) & Fischer (Réceptivité aux raisons)"]
    COMP --> COMP3["Compatibilisme interpersonnel des attitudes réactives<br/>P.F. Strawson (Gratitude, ressentiment, communauté morale)"]
```

| Position philosophique | Compatible avec le déterminisme ? | Le libre arbitre existe-t-il ? | La responsabilité morale ultime existe-t-elle ? | Condition centrale de la liberté | Philosophes représentatifs |
| :--- | :---: | :---: | :---: | :--- | :--- |
| <strong>Scepticisme incompatibiliste</strong><br/>(Hard Incompatibilism) | Non | Non | Non (La punition rétributive est injustifiée) | Soutient que l’indéterminisme seul ne fournit pas le contrôle requis pour le libre arbitre ou la responsabilité ultime ; l’auto-origination est un argument, non la définition de cette position. | Baruch Derk Pereboom, Galen Strawson |
| <strong>Libertarianisme</strong><br/>(Libertarianism) | Non | Oui | Oui | Possibilité indéterministe d'agir autrement & source ultime | Roderick Chisholm, Robert Kane, Timothy O'Connor |
| <strong>Compatibilisme classique</strong><br/>(Classical Compatibilism) | Oui | Oui | Oui | Absence de contrainte physique externe ; agir selon ses désirs | Thomas Hobbes, John Locke, David Hume |
| <strong>Compatibilisme contemporain</strong> | Oui | Oui | Oui (Fondée sur la *séquence causale actuelle*) | Harmonie entre désirs du 1er ordre et volitions du 2nd ordre (Frankfurt) ; réceptivité aux raisons (Fischer) | Harry Frankfurt, P.F. Strawson, John Martin Fischer, Daniel Dennett |

Spinoza est un sceptique historique à l’égard du libre arbitre et un nécessitariste radical, mais sa pensée s’écarte de manière importante de la structure du débat moderne. Il n’est donc pas présenté ici comme un représentant direct de l’incompatibilisme dur contemporain ([Stanford Encyclopedia of Philosophy, « Free Will »](https://plato.stanford.edu/entries/freewill/)).

Précision terminologique : le <strong>semi-compatibilisme</strong> de Fischer défend la thèse plus limitée selon laquelle la responsabilité morale peut être compatible avec le déterminisme. Il n’exige pas que la capacité d’agir autrement — ni le libre arbitre entendu en ce sens — soit compatible avec le déterminisme ; il ne tranche donc pas à lui seul la colonne « Le libre arbitre existe-t-il ? ». Voir l’article de la Stanford Encyclopedia of Philosophy sur le <a href="https://plato.stanford.edu/entries/compatibilism/">compatibilisme</a>.

Il faut distinguer le déterminisme dur de l’incompatibilisme dur : le déterministe dur tient le déterminisme pour vrai et incompatible avec le libre arbitre ; l’incompatibiliste dur nie le libre arbitre pertinent ou la responsabilité ultime, que le déterminisme soit vrai ou faux. Ces positions sont liées et se recoupent, mais ne sont pas synonymes. (Voir les entrées de la Stanford Encyclopedia sur les [arguments en faveur de l’incompatibilisme](https://plato.stanford.edu/entries/incompatibilism-arguments/) et le [compatibilisme](https://plato.stanford.edu/entries/compatibilism/).)


---

## 2. L'argument maître de Peter van Inwagen : L'Argument de la Conséquence

Dans *An Essay on Free Will* (1983), <strong>Peter van Inwagen</strong> a formulé <strong>l'Argument de la Conséquence (The Consequence Argument)</strong> :

> *« Si le déterminisme est vrai, alors nos actes sont les conséquences des lois de la nature et d'événements situés dans le passé lointain. Mais ce qui s'est passé avant notre naissance ne dépend pas de nous (not up to us), et ce que sont les lois de la nature ne dépend pas non plus de nous. Par conséquent, les conséquences de ces choses (y compris nos actes présents) ne dépendent pas de nous. »*

### L'opérateur modal $\mathcal{N}$ et les règles d'inférence $\alpha$ et $\beta$

Van Inwagen introduit l'opérateur modal d'impuissance $\mathcal{N} p$ :

$$\mathcal{N} p \iff \text{« La proposition } p \text{ est vraie, et aucun agent humain n'a, ni n'a jamais eu, le moindre choix quant au fait que } p \text{ soit vraie. »}$$

Deux règles d'inférence gouvernent cet opérateur :
1. <strong>Règle $\alpha$ (De la nécessité logique à l'impuissance)</strong> : $\Box p \vdash \mathcal{N} p$. Personne n'a le choix concernant une vérité logiquement nécessaire.
2. <strong>Règle $\beta$ (Transfert de l'impuissance / Transfer of Powerlessness)</strong> : $\mathcal{N} p,\; \mathcal{N}(p \to q) \vdash \mathcal{N} q$. Si personne n'a le choix concernant $p$, ni concernant le fait que $p$ entraîne $q$, alors personne n'a le choix concernant $q$.

### Dérivation formelle en sept étapes

$$\begin{aligned}
1.\quad &\Box \bigl( (P_0 \land L) \to P \bigr) &&\text{[Prémisse 1 : Définition du déterminisme causal]} \\
2.\quad &\Box \bigl( P_0 \to (L \to P) \bigr) &&\text{[De (1) par exportation propositionnelle]} \\
3.\quad &\mathcal{N} \bigl( P_0 \to (L \to P) \bigr) &&\text{[De (2) par application de la Règle } \alpha\text{]} \\
4.\quad &\mathcal{N} P_0 &&\text{[Prémisse 2 : Principe de la fixité du passé lointain]} \\
5.\quad &\mathcal{N} (L \to P) &&\text{[De (3) et (4) par application de la Règle } \beta\text{]} \\
6.\quad &\mathcal{N} L &&\text{[Prémisse 3 : Principe de la fixité des lois de la nature]} \\
7.\quad &\mathcal{N} P &&\text{[De (5) et (6) par application de la Règle } \beta \text{ — C.Q.F.D.]}
\end{aligned}$$

### Réponses compatibilistes : Les « miracles locaux » de David Lewis et la réfutation de la Règle $\beta$

1. <strong>David Lewis (*« Are We Free to Break the Laws? »*, 1981)</strong> : Lewis distingue la capacité au <strong>sens fort</strong> (causer soi-même une violation des lois physiques, ce qui est impossible : $\mathcal{N}_{\text{strong}} L$) et la capacité au <strong>sens faible contrefactuel</strong> : *si* j'avais choisi de ne pas lever la main ($\neg P$), le monde possible le plus proche du nôtre partagerait exactement le même passé $P_0$ jusqu'à une fraction de seconde avant ma décision, où un minuscule <strong>miracle local de divergence</strong> se serait produit dans mes synapses, rendant $L$ fausse dans ce monde contrefactuel ($\neg \mathcal{N}_{\text{weak}} L$).
2. <strong>McKay et Johnson (1996) contre la Règle $\beta$</strong> : Les règles $\alpha$ et $\beta$ impliquent l'<strong>Agglomération</strong> ($\mathcal{N} p, \mathcal{N} q \vdash \mathcal{N}(p \land q)$). Or, si vous choisissez librement de *ne pas* lancer une pièce équilibrée, $\mathcal{N} p$ (*« La pièce ne tombe pas sur pile »*) est vraie et $\mathcal{N} q$ (*« La pièce ne tombe pas sur face »*) est vraie (car même en la lançant, vous ne pourriez garantir ni pile ni face), mais $\mathcal{N}(p \land q)$ (*« La pièce ne tombe ni sur pile ni sur face »*) est <strong>fausse</strong>, puisqu'il vous suffisait de lancer la pièce pour garantir qu'elle tombe sur l'une des deux faces !


**État du débat :** Dans les présentations classiques, la règle $\alpha$ est généralement tenue pour plausible, même si elle a aussi été contestée. La règle $\beta$ constitue le point litigieux central. Le contre-exemple de McKay et Johnson met en cause la combinaison de l’opérateur original $\mathcal{N}$ et de la règle $\beta$ ; il ne réfute pas toutes les versions de l’argument de la conséquence. Van Inwagen a proposé une réparation avec $\mathcal{N}^*$, tandis que Finch et Warfield ont proposé une autre règle, $\beta_2$. Voir la [notice de la Stanford Encyclopedia of Philosophy](https://plato.stanford.edu/entries/incompatibilism-arguments/) pour le débat et les réponses.
---

## 3. L'indéterminisme quantique sauve-t-il le libre arbitre ? L'Argument de la Chance et l'Argument de Base de Strawson

L'indéterminisme de la mécanique quantique et la <strong>règle de Born</strong> ($|\psi\rangle = c_1 |A\rangle + c_2 |B\rangle$ avec $|c_1|^2 + |c_2|^2 = 1$) suffisent-ils à sauver le libre arbitre libertarien ?

### L'Argument de la Chance (The Luck / Mind Argument)

Prenons une expérience de pensée : supposons qu’une fluctuation quantique hypothétique influe sur votre décision morale entre dénoncer une fraude ($A$) et accepter un pot-de-vin ($B$). Si une variation probabiliste, que vos raisons et vos efforts n’expliquent pas, tranchait l’issue, pourrait-on dire que vous contrôlez rationnellement ce choix ? Cela n’affirme pas qu’un tel processus se produise réellement dans le cortex préfrontal. L’<strong>argument du rembobinage (Rollback Argument)</strong> de van Inwagen (2000) et le problème de la <strong>chance inter-mondes (Cross-world Luck)</strong> d’Alfred Mele (2006) demandent si des décisions différentes sous des conditions antérieures identiques peuvent s’expliquer par le contrôle de l’agent. Ces objections restent débattues et ne démontrent pas que tout choix indéterministe échappe au contrôle ([SEP](https://plato.stanford.edu/entries/incompatibilism-theories/)).

### Modèles libertariens et l'Argument de Base de Galen Strawson (1994)

Les libertariens invoquent notamment les <strong>actions auto-formatrices (SFA)</strong> de Robert Kane : dans certains conflits, un effort de volonté indéterminé contribuerait au choix sans le déterminer. En 2024, Kane a révisé son ancienne réponse fondée sur deux efforts simultanés pour proposer des efforts successifs au cours de la délibération. La question de savoir si cela répond à l’objection de la chance reste débattue ([SEP](https://plato.stanford.edu/entries/incompatibilism-theories/)). D’autres défendent la <strong>causalité de l’agent</strong> de Chisholm et O’Connor ($S \xrightarrow{\text{agent-causes}} A$).

Toutefois, <strong>Galen Strawson</strong> a défendu en 1994, dans son <strong>Argument de Base (The Basic Argument)</strong>, l’idée que la responsabilité morale ultime serait impossible, que le déterminisme soit vrai ou faux. Cette conclusion dépend de prémisses philosophiques controversées, et l’argument a suscité critiques et réponses :
1. Lorsque vous agissez ($A$), vous faites ce que vous faites en raison de ce que vous êtes mentalement et caractériellement ($M_1$).
2. Pour être ultimement responsable de $A$, vous devez être ultimement responsable d'être $M_1$.
3. Pour être responsable de $M_1$, vous auriez dû choisir de le devenir à partir de principes antérieurs $M_0$ ; répondre de $M_0$ exigerait à son tour $M_{-1}$, et ainsi de suite, dans une <strong>régression infinie ($A \leftarrow M_1 \leftarrow M_0 \leftarrow M_{-1} \leftarrow \cdots$)</strong>. Selon Strawson, cette réflexion renvoie à des conditions que nous n’avons pas choisies, telles que l’hérédité et les expériences précoces. Il faut un argument supplémentaire pour conclure qu’aucune forme de responsabilité n’existe. Rien ne peut être <strong>*Causa Sui</strong>* (cause de soi-même).

---


**Portée de cette section :** L’exemple quantique-neuronal est hypothétique ; il ne constitue pas une explication établie de la production des choix dans le cerveau. L’argument de la chance soulève une difficulté importante concernant le contrôle dans les choix indéterministes, mais sa conclusion est contestée et reçoit des réponses libertariennes. L’argument de base de Strawson vise la responsabilité morale « ultime » et ne tranche pas tous les sens de la responsabilité. Voir la [discussion de la SEP sur le libre arbitre et la chance](https://plato.stanford.edu/entries/freewill/) et les [critiques et réponses à Strawson](https://plato.stanford.edu/entries/skepticism-moral-responsibility/).
## 4. La révolution compatibiliste : De Hume aux cas de Harry Frankfurt

Hobbes et Hume distinguent la liberté de la contrainte extérieure ; pour Hume, la nécessité causale n’exclut pas le fait d’agir selon sa propre volonté. Hume relie l’imputation d’une action à ses rapports réguliers avec les motifs et le caractère. La manière dont sa doctrine de la nécessité fonde la responsabilité reste interprétée de différentes façons ; elle n’établit pas une thèse générale incontestée selon laquelle le déterminisme suffirait à lui seul. Voir le <a href="https://plato.stanford.edu/entries/hume-freewill/">SEP : Hume on Free Will</a>.

Les positions de Hobbes et de Hume ne sont pas identiques. L’exemple de John Locke, celui d’un homme enfermé dans une pièce sans savoir que la porte est verrouillée, est également devenu important dans les débats ultérieurs sur les possibilités alternatives. Dans la première moitié du XXe siècle, G. E. Moore et A. J. Ayer ont proposé des analyses conditionnelles : dire qu’un agent $S$ aurait pu faire autre chose que $A$ reviendrait, dans une version simplifiée, à dire que s’il avait choisi une autre action, il aurait pu l’accomplir. Ce n’est pas une définition unique faisant consensus.

Ces analyses ont suscité des objections : une personne peut satisfaire le conditionnel « si elle avait choisi autrement, elle aurait pu agir ainsi » tout en étant incapable de former ce choix en raison d’une compulsion. Les exemples d’Austin et Lehrer montrent qu’un simple conditionnel ne décrit pas toujours correctement une capacité d’agir. En outre, l’absence d’obstacle extérieur ne suffit peut-être pas à expliquer comment les compulsions internes influent sur la formation et le contrôle des désirs. Voir le <a href="https://plato.stanford.edu/entries/compatibilism/">SEP : Compatibilism</a>.

### La mise à l’épreuve du Principe des Possibilités Alternatives (PAP) par Harry Frankfurt (1969)

En 1969, dans son article *« Alternate Possibilities and Moral Responsibility »*, <strong>Harry Frankfurt</strong> a mis en question le <strong>Principe des Possibilités Alternatives (PAP : $\text{Resp}(S,A) \implies \Diamond \neg A$)</strong> au moyen de l’expérience de pensée de <strong>Black et Jones</strong> :

La description qui suit est une variante schématique destinée à éclairer l’argument, et non une reconstitution littérale du cas original de Frankfurt. La puce neuronale et les signes neurologiques sont des hypothèses de cette expérience de pensée.

Le PAP a bénéficié d’un soutien historique large, mais jamais universel. Jusqu’au milieu du XXe siècle environ, les deux camps des débats sur le libre arbitre et le déterminisme le tenaient souvent pour acquis. Les incompatibilistes soutenaient que la responsabilité exige de véritables possibilités alternatives et que le déterminisme les exclut ; les compatibilistes classiques défendaient une interprétation conditionnelle de ces possibilités. Frankfurt a avancé que la responsabilité pourrait subsister même si l’agent ne pouvait pas agir autrement, à condition que son cas soit concluant (<a href="https://plato.stanford.edu/entries/alternative-possibilities/">SEP : histoire et débat autour du PAP</a>).

* Le neurochirurgien <strong>Black</strong> veut que <strong>Jones</strong> vote pour le candidat $X$ et implante secrètement une puce dans son cerveau.
* <strong>Protocole contrefactuel</strong> : Si Jones montre le signe neurologique précurseur $T$ indiquant qu'il va voter pour $Y$, la puce s'active et force électroniquement Jones à voter pour $X$. Si Jones montre le signe $\neg T$ et décide de lui-même de voter pour $X$, la puce reste <strong>totalement dormante</strong>.
* <strong>Séquence actuelle</strong> : Jones délibère seul et vote de plein gré pour $X$ ; la puce de Black n'intervient jamais !

```mermaid
flowchart TD
    START["Jones délibère dans l'isoloir<br/>(La puce dormante de Black est implantée dans son cerveau)"]
    START -->|"Séquence causale actuelle :<br/>Jones montre le signe volontaire ¬T"| ACT["La puce reste 100 % dormante (Zéro interférence)"]
    START -.->|"Séquence contrefactuelle :<br/>Si Jones avait montré le signe T vers le candidat Y"| CF["La puce s'active immédiatement et force le vote X"]

    ACT --> VOTE_ACT["Jones vote pour X pour ses propres raisons, après délibération"]
    CF -.-> VOTE_CF["Jones est forcé par la puce à voter pour X"]

    VOTE_ACT --> RESP["Conclusion visée par Frankfurt : une responsabilité pourrait subsister sans possibilités alternatives.<br/>La réussite du cas comme réfutation du PAP reste débattue."]
```

Le cas pose deux questions. <strong>Jones aurait-il pu voter pour quelqu’un d’autre que $X$ ?</strong> Selon l’hypothèse, si Jones s’apprêtait à choisir $Y$, Black interviendrait pour le contraindre à voter pour $X$ ; la question de savoir si ces cas éliminent toutes les possibilités pertinentes reste débattue. <strong>Jones est-il moralement responsable d’avoir voté pour $X$ ?</strong> La réponse proposée par Frankfurt est oui : la puce n’est pas intervenue et Jones a agi pour ses propres raisons, après délibération. Cette intuition et la réussite du cas à exclure les possibilités alternatives sont contestées.

Les cas de Frankfurt attirent l’attention sur la manière dont l’action s’est effectivement produite, mais ils ne règlent à eux seuls ni le débat sur le déterminisme ni ne fondent une théorie générale de la responsabilité reposant uniquement sur la séquence causale effective.

### La défense du dilemme et ses réponses

La <strong>défense du dilemme</strong>, associée à Robert Kane, David Widerker et Carl Ginet, demande si un cas de Frankfurt peut préserver à la fois la responsabilité de Jones et l’absence de possibilités alternatives :

* Si le signe préalable détermine causalement le choix de Jones, les incompatibilistes peuvent contester sa responsabilité ; la présupposer reviendrait à supposer vraie l’une des thèses en débat.
* Si le signe ne détermine pas le choix, Jones semble conserver une véritable possibilité alternative. C’est le second volet du dilemme ; il ne repose pas sur l’affirmation que le dispositif n’aurait pas le temps d’intervenir à la dernière seconde.

Les <strong>cas de blocage</strong> de Mele et Robb et les <strong>cas tampons</strong> de Hunt tentent de fermer les possibilités alternatives sans signe préalable causalement suffisant. Une objection est que le blocage lui-même pourrait déterminer causalement le choix et réintroduire le premier volet du dilemme.

Le <strong>cas d’évasion fiscale</strong> de Derk Pereboom propose une réponse de type tampon. Joe jouit d’une liberté libertarienne et envisage de déclarer une déduction fiscale illégale. Une raison morale forte pourrait le faire changer d’avis, mais son apparition n’est pas déterminée et ne garantirait pas à elle seule qu’il paie l’impôt. Le dispositif de Black doit intervenir s’il détecte une raison morale atteignant une intensité donnée. Dans la séquence effective, aucune raison de ce type n’apparaît : Joe fraude le fisc et le dispositif reste inactif. Ce cas vise à montrer que la responsabilité pourrait subsister même si le dispositif avait empêché l’alternative ; il reste contesté qu’il exclue réellement les alternatives sans que leur absence soit causalement déterminée, et qu’il établisse la responsabilité.

Le <strong>semi-compatibilisme de John Martin Fischer</strong> porte sur la compatibilité de la responsabilité morale avec le déterminisme, et non sur celle de toute forme de liberté. Fischer distingue le <strong>contrôle régulateur</strong> — la capacité d’agir autrement — du <strong>contrôle de guidage</strong>, exercé par le mécanisme de l’agent sensible aux raisons. Cette distinction déplace l’attention vers le processus effectif de l’action, mais ne répond pas à elle seule à toutes les objections visant les cas de Frankfurt. Voir le <a href="https://plato.stanford.edu/entries/alternative-possibilities/">SEP : possibilités alternatives, dilemme et réponses</a>.


<strong>Nuance :</strong> Les cas de Frankfurt ont été proposés comme contre-exemples au PAP, mais la question de savoir s’ils excluent réellement les possibilités alternatives et si la responsabilité subsiste dans ces conditions reste débattue. À eux seuls, ils n’établissent ni la fausseté du PAP ni une théorie où la responsabilité dépend uniquement de la séquence causale effective. La <a href="https://plato.stanford.edu/entries/alternative-possibilities/">Stanford Encyclopedia of Philosophy</a> présente les objections et les réponses.

---

## 5. Volitions hiérarchiques, réceptivité aux raisons, attitudes réactives et neurosciences

1. <strong>La théorie hiérarchique de la volonté de Frankfurt (1971)</strong> :
   Frankfurt distingue les désirs de premier ordre des volitions de second ordre par lesquelles une personne souhaite qu'un désir donné devienne sa volonté effective. Leur accord peut expliquer la liberté de la volonté dans ce modèle, mais il ne tranche pas à lui seul la responsabilité morale ni la possibilité d'agir autrement. La théorie reste discutée.
2. <strong>La réceptivité modérée aux raisons chez Fischer et Ravizza (1998)</strong> :
   Dans leur théorie du contrôle de guidage, le mécanisme effectivement à l'œuvre doit manifester un schéma régulier de reconnaissance des raisons et pouvoir réagir, dans au moins certains cas pertinents, à une raison suffisante par une autre action. Une condition historique d'appropriation du mécanisme s'y ajoute. Ce sont des conditions proposées pour la responsabilité, dont la portée et la suffisance restent débattues ([SEP : Moral Responsibility](https://plato.stanford.edu/entries/moral-responsibility/)).
3. <strong>Les attitudes réactives chez P.F. Strawson (*« Freedom and Resentment »*, 1962)</strong> :
   Strawson examine les liens entre nos pratiques de blâme et d'éloge et les attitudes réactives des relations interpersonnelles. Il souligne leur profond ancrage dans la vie sociale, sans démontrer pour autant que leur abandon serait psychologiquement impossible ni trancher la vérité du déterminisme. Il faut distinguer ce constat de la question pratique de savoir si cet abandon serait souhaitable.
4. <strong>Dennett sur le déterminisme et le fatalisme</strong> :
   Dennett soutient que le déterminisme ne rend pas la délibération et le choix causalement inopérants : raisonner, apprendre et anticiper peuvent contribuer causalement à ce qui arrive. C'est un argument compatibiliste en faveur d'une conception de la liberté, non une preuve incontestée que le déterminisme soit compatible avec toute notion de liberté ou de responsabilité ([SEP : Compatibilism](https://plato.stanford.edu/entries/compatibilism/)).
5. <strong>L'expérience de Libet et le modèle de Schurger (2012)</strong> :
   Dans les moyennes de Libet (1985)](https://www.cambridge.org/core/journals/behavioral-and-brain-sciences/article/abs/div-classtitleunconscious-cerebral-initiative-and-the-role-of-conscious-will-in-voluntary-actiondiv/D215D2A77F1140CD0D8DA6AB93DA5499), le potentiel de préparation précédait d'environ 350 ms le moment W rapporté subjectivement. La tâche portait sur un mouvement simple ; cet intervalle ne prouve pas à lui seul qu'un choix précis était arrêté avant la conscience. Une étude IRMf de 2008 a relevé, pour des choix arbitraires entre deux boutons, une faible information prédictive à peine supérieure au hasard, et non la fixation de chaque décision individuelle plusieurs secondes à l'avance ([Soon et al.](https://doi.org/10.1038/nn.2112)).
   Dans le petit échantillon de Maoz et al. (2019), l'amplitude du RP n'était pas statistiquement différente de zéro lors du choix délibéré d'une association bénéficiaire, alors qu'un RP apparaissait dans la condition arbitraire. Cela indique une différence entre tâches, sans prouver l'absence de RP dans toute décision importante ([étude](https://elifesciences.org/articles/39787)). Schurger et al. ont proposé un modèle d'accumulateur stochastique où la moyenne d'essais alignés sur le mouvement peut faire apparaître un signal antérieur. C'est une explication alternative influente, pas la preuve que le RP n'est que du bruit ni que l'intention consciente coïncide toujours avec le franchissement du seuil ([Schurger et al.](https://pubmed.ncbi.nlm.nih.gov/22869750/)).
---

## 6. Conclusion : Justice pénale et autonomie humaine

Les conclusions du débat sur le libre arbitre dépendent du sens donné à la liberté et à la responsabilité. L’argument de la conséquence demande si l’on peut agir autrement lorsque le déterminisme est vrai ; les arguments de la chance mettent en difficulté certaines théories indéterministes du choix ; l’argument de base de Galen Strawson porte sur la responsabilité morale ultime. Ce sont des arguments distincts et contestés ; ils n’établissent pas l’impossibilité de toute conception de la liberté ou de la responsabilité ([SEP : Free Will](https://plato.stanford.edu/entries/freewill/) ; [SEP : Skepticism About Moral Responsibility](https://plato.stanford.edu/entries/skepticism-moral-responsibility/)).

Des sceptiques de la responsabilité comme Derk Pereboom et Gregg Caruso soutiennent que la peine rétributive ne peut être justifiée par la seule affirmation que les auteurs d’infractions méritent de souffrir. Le modèle de santé publique et de quarantaine de Caruso est une proposition normative alternative qui envisage la protection de la société, la réhabilitation et la modification des conditions sociales pertinentes. L’analogie avec la quarantaine sert à discuter les interventions protectrices ; elle n’assimile pas les personnes à des agents pathogènes. La portée et les garanties du modèle restent débattues ([Caruso, *Rejecting Retributivism*, chap. 6](https://www.cambridge.org/core/books/rejecting-retributivism/public-healthquarantine-model-i/0A8BD1B267B9B5A8616D21ED33418600); [SEP : responsabilité morale](https://plato.stanford.edu/entries/moral-responsibility/)).

Les compatibilistes proposent différentes façons de comprendre comment liberté et responsabilité pourraient exister même si le déterminisme était vrai. Les théories de Frankfurt, de Fischer et Ravizza et de Strawson sont distinctes et aucune n’a clos le débat. La délibération peut faire partie de la chaîne causale d’une action ; reste à savoir si cela satisfait aux conditions requises pour la liberté ou la responsabilité. Expliquer l’action humaine dans l’ordre physique et décider comment traiter les personnes et comment la société doit répondre sont des questions liées, mais distinctes.
