---
title: "Wie entwirft man ein Kartenspiel, bei dem jedes Kartenpaar genau ein Symbol teilt? Die Welt der endlichen Geometrie"
description: "Ein mathematischer Überblick über Dobble und endliche projektive Ebenen: die Fano-Ebene, Galois-Felder, kombinatorische Designs sowie die bewiesene Nichtexistenz der Ordnungen 6 und 10 und die offene Frage zu Ordnung 12."
slug: "finite-projective-planes-fano-plane-combinatorial-design-dobble-mathematics"
date: "2026-10-14T12:00:00+09:00"
lastmod: "2026-12-15"
image: "eyecatch.jpg"
categories:
  - "Mathematik"
tags:
  - "Finite Geometry"
  - "Projective Geometry"
  - "Combinatorics"
  - "Discrete Mathematics"
  - "Mathematics"
math: true
draft: false
---

Wer schon einmal die kleine runde Blechdose des weltweit erfolgreichen Partyspiels <strong>Dobble</strong> (in Nordamerika <strong>Spot It!</strong>) geöffnet hat, kennt das verblüffend einfache Spielprinzip: Auf jeder runden Karte befinden sich <strong>acht verschiedene Symbole</strong>. Deckt man zwei beliebige Karten auf, gilt es so schnell wie möglich das gemeinsame Symbol zu entdecken.

Jeder Spieler bemerkt sofort eine fast magische mathematische Eigenschaft: <strong>Egal welche zwei Karten man aus dem gesamten Stapel zieht – sie haben immer ein gemeinsames Symbol, und zwar immer genau eines!</strong> Es gibt niemals ein Kartenpaar ohne Übereinstimmung und niemals eines mit zwei gemeinsamen Symbolen.

In dieser unscheinbaren Spielzeugdose verbirgt sich ein Juwel der modernen reinen Mathematik: das Zusammenspiel von <strong>endlicher projektiver Geometrie (Finite Projective Geometry)</strong>, <strong>Galois-Feldern ($\mathbb{F}_q$)</strong> und <strong>kombinatorischer Designtheorie</strong>. Sobald man fragt, wie vollständige, ausgewogene Decks für andere Kartengrößen konstruiert werden, begegnet man Eulers Problem der 36 Offiziere, dem Satz von Bruck-Ryser-Chowla, dem Nicht-Existenzbeweis für eine projektive Ebene der Ordnung $10$ und der weiterhin offenen Frage, ob eine Ebene der Ordnung $12$ existiert. Die Regel, dass jedes Kartenpaar genau ein Symbol teilt, allein erfüllt noch nicht alle Axiome einer projektiven Ebene; dafür sind zusätzliche Vollständigkeits- und Symmetriebedingungen nötig.

---

## Kapitel 1: Drei mathematische Rätsel in der Dobble-Dose

Die vollständige projektive Ebene der Ordnung 7, die wir später konstruieren, enthält 57 Karten mit 57 Symbolen. Die paarweise Übereinstimmungsregel allein legt diese Symbolzahl jedoch nicht fest. Die Zahl möglicher 8er-Karten aus einem Vorrat von 57 Symbolen beträgt:

$$\binom{57}{8} = \frac{57 \times 56 \times 55 \times 54 \times 53 \times 52 \times 51 \times 50}{8!} = 1.652.411.475$$

Der Kandidatenvorrat umfasst über <strong>1,65 Milliarden mögliche Karten</strong>. Eine große paarweise kompatible Familie daraus ohne Struktur per Brute Force zusammenzustellen, ist kein praktikabler Ansatz; die algebraische Konstruktion gibt die vollständige Struktur direkt vor. Daraus ergeben sich drei Fragen:
1. <strong>Die vollständige projektive Ebene der Ordnung 7</strong>: Sie enthält <strong>57 Karten und 57 Symbole</strong>. Warum die Verkaufsdose 55 Karten enthält, lässt sich aus den hier verfügbaren Quellen nicht feststellen.
2. <strong>Der algebraische Bauplan</strong>: Wie lassen sich alle 57 Karten ohne jedes Ausprobieren direkt per Formel erzeugen?
3. <strong>Existenz vollständiger projektiver Ebenen</strong>: Warum existieren Ebenen der Ordnungen $2,3,4,5,7$, während für die Ordnungen $6$ und $10$ bewiesen wurde, dass keine projektive Ebene existiert? Diese Aussagen betreffen vollständige projektive Ebenen, nicht beliebige Kartensammlungen mit jeweils genau einer gemeinsamen Figur pro Kartenpaar.

---

## Kapitel 2: Von der euklidischen zur projektiven Geometrie — Fernpunkte und Dualität

### 2.1 Die Ausnahme paralleler Geraden beseitigen

In der gewöhnlichen euklidischen Ebene ($\mathbb{R}^2$) bestimmen zwei verschiedene Punkte genau eine Gerade, aber zwei verschiedene Geraden schneiden sich in genau einem Punkt – <em>außer wenn sie parallel sind</em>. Im 17. und 19. Jahrhundert beseitigten <strong>Girard Desargues (1639)</strong> und <strong>Jean-Victor Poncelet (1822)</strong> diese Ausnahme durch die <strong>projektive Vervollständigung</strong>:
1. Jede Schar paralleler Geraden mit gleicher Steigung $m$ erhält einen gemeinsamen <strong>Fernpunkt (Punkt im Unendlichen) $P_\infty(m)$</strong>; auch die vertikale Richtung besitzt einen Fernpunkt.
2. Alle Fernpunkte $\{P_\infty(m)\}$ liegen gemeinsam auf einer einzigen neuen Gerade, der <strong>Ferngerade $\ell_\infty$</strong> (dem Horizont).

### 2.2 Die Axiome und das Dualitätsprinzip

Damit gilt für eine <strong>projektive Ebene $(\mathcal{P}, \mathcal{L}, \mathcal{I})$</strong> aus Punkten $\mathcal{P}$ und Geraden $\mathcal{L}$ das aus drei Axiomen bestehende System:
- <strong>Axiom P1</strong>: Durch je zwei verschiedene Punkte $P \neq Q$ geht <strong>genau eine</strong> Gerade $\ell$.
- <strong>Axiom P2</strong>: Je zwei verschiedene Geraden $\ell_1 \neq \ell_2$ schneiden sich in <strong>genau einem</strong> Punkt $P$.
- <strong>Axiom P3 (Nicht-Entartung)</strong>: Es existieren mindestens <strong>vier Punkte in allgemeiner Lage</strong>, von denen keine drei auf derselben Gerade liegen.

Vertauscht man die Begriffe „Punkt“ und „Gerade“, gehen P1 und P2 ineinander über (<strong>Dualitätsprinzip</strong>). Übersetzt auf Dobble bedeutet dies:

| Begriff der projektiven Geometrie | Interpretation A (Standard) | Interpretation B (Dual) |
| :--- | :--- | :--- |
| <strong>Punkt $P \in \mathcal{P}$</strong> | <strong>Symbol (Figur)</strong> | <strong>Karte</strong> |
| <strong>Gerade $\ell \in \mathcal{L}$</strong> | <strong>Karte (Teilmenge von Symbolen)</strong> | <strong>Symbol (Menge der Karten, auf denen es liegt)</strong> |
| <strong>Inzidenz $(P, \ell) \in \mathcal{I}$</strong> | Symbol $P$ ist auf Karte $\ell$ gedruckt | Karte $P$ zeigt Symbol $\ell$ |
| <strong>Bedeutung von Axiom P2</strong> | <strong>Je zwei Karten teilen genau ein Symbol</strong> | Je zwei Symbole erscheinen zusammen auf genau einer Karte |
| <strong>Bedeutung von Axiom P1</strong> | Je zwei Symbole erscheinen zusammen auf genau einer Karte | <strong>Je zwei Karten teilen genau ein Symbol</strong> |

```mermaid
flowchart TD
    subgraph Affine["1. Klassische Euklidische / Affine Ebene"]
        A1["Je 2 Punkte bestimmen 1 eindeutige Gerade"]
        A2["Parallele Geraden schneiden sich nie (Ausnahme)"]
    end
    subgraph Completion["2. Projektive Erweiterung (Desargues 1639 & Poncelet 1822)"]
        B1["Füge für jede Parallelschar der Steigung m einen Fernpunkt P_inf(m) hinzu"]
        B2["Verbinde alle Fernpunkte zu einer Ferngerade l_inf"]
    end
    subgraph Projective["3. Axiome der Projektiven Ebene (P, L, I)"]
        C1["Axiom P1: Je 2 Punkte liegen auf genau 1 Gerade"]
        C2["Axiom P2: Je 2 Geraden schneiden sich in genau 1 Punkt"]
        C3["Axiom P3: Es gibt 4 Punkte, von denen keine 3 kollinear sind"]
    end
    subgraph Dobble["4. Übersetzung auf das Kartenspiel Dobble"]
        D1["Punkt P  <--->  Symbol"]
        D2["Gerade l  <--->  Karte (Symbolmenge)"]
        D3["Jedes Kartenpaar schneidet sich in genau einem gemeinsamen Symbol!"]
    end
    Affine --> Completion --> Projective --> Dobble
```

---

## Kapitel 3: Der Abzählsatz für die Ordnung $n$ und die Fano-Ebene $PG(2, 2)$

### 3.1 Herleitung der Gesamtzahl $N = n^2 + n + 1$

Eine endliche projektive Ebene besitzt eine natürliche Zahl $n \ge 2$, ihre <strong>Ordnung</strong>, sodass jede Gerade genau $n+1$ Punkte enthält und durch jeden Punkt genau $n+1$ Geraden gehen. Die Anzahl der Punkte und die Anzahl der Geraden sind jeweils

$$N = n^2 + n + 1.$$

Warum gilt das? Zunächst enthalten je zwei Geraden gleich viele Punkte: Wähle einen Punkt $O$, der auf keiner der beiden Geraden liegt. Für jeden Punkt $X$ auf der ersten Geraden verbindet eine eindeutige Gerade $OX$ den Punkt $O$ mit $X$; sie trifft die zweite Gerade in genau einem Punkt $Y$. Die Zuordnung $X \mapsto Y$ ist umkehrbar und damit eine Bijektion. Folglich hat jede Gerade dieselbe Punktzahl $k=n+1$. Durch das Dualitätsprinzip gehen auch durch jeden Punkt gleich viele Geraden, nämlich $r=n+1$.

Fixiere nun einen Punkt $P_0$. Die übrigen Punkte verteilen sich eindeutig auf die $n+1$ Geraden durch $P_0$: Jeder andere Punkt $Q$ liegt mit $P_0$ auf genau einer Geraden. Jede dieser Geraden enthält neben $P_0$ noch $n$ Punkte. Also gilt

$$|\mathcal{P}|=1+(n+1)n=n^2+n+1.$$

Durch Dualität hat auch die Geradenmenge dieselbe Größe: $|\mathcal{L}|=|\mathcal{P}|=N$. Für ein vollständiges ebenes Dobble-Modell mit acht Symbolen pro Karte ist $n=8-1=7$, also $N=7^2+7+1=57$. Das ist die Größe dieser vollständigen projektiven Ebene, keine allgemeine Obergrenze für beliebige Kartensammlungen mit der Eigenschaft „genau ein gemeinsames Symbol“.

> <strong>Satz 3.1 (Abzählsatz für endliche projektive Ebenen)</strong>:
> Besitzt eine endliche projektive Ebene die <strong>Ordnung $n \ge 2$</strong>, so enthält jede Gerade genau <strong>$k = n + 1$ Punkte</strong>, durch jeden Punkt gehen genau <strong>$r = n + 1$ Geraden</strong>, und die Gesamtzahl der Punkte sowie der Geraden beträgt:
> $$|\mathcal{P}| = |\mathcal{L}| = N = n^2 + n + 1$$

<strong>Beweisidee</strong>: Fixiert man einen Referenzpunkt $P_0$, so liegt jeder andere Punkt $Q \neq P_0$ wegen Axiom P1 und P2 auf genau einer der $n + 1$ Geraden durch $P_0$. Da jede dieser Geraden neben $P_0$ noch $n$ weitere Punkte enthält, folgt $|\mathcal{P}| = 1 + (n + 1)n = n^2 + n + 1$. Für Dobble ($k = 8 \implies n = 7$) ergibt sich $N = 7^2 + 7 + 1 = 57$ Karten und 57 Symbole.

### Die kleinste endliche Geometrie: Die Fano-Ebene $PG(2, 2)$ ($n = 2$)

Für $n = 2$ ($k = 3$ Symbole pro Karte, $N = 7$ Karten) entdeckte <strong>Gino Fano (1892)</strong> die <strong>Fano-Ebene $PG(2, 2)$</strong>. Ihre 7 Punkte entsprechen den 7 von Null verschiedenen 3-Bit-Vektoren $(x,y,z) \in \mathbb{F}_2^3 \setminus \{\mathbf{0}\}$ (wobei drei Punkte genau dann eine Gerade bilden, wenn ihre bitweise XOR-Summe $u \oplus v \oplus w = \mathbf{0}$ ergibt) oder zyklischen Verschiebungen der <strong>perfekten Differenzmenge $\{1, 2, 4\} \pmod 7$</strong>:

#### Konstruktion A: die sieben von null verschiedenen Vektoren in $\mathbb{F}_2^3$

Im Vektorraum $\mathbb{F}_2^3$ gibt es sieben von null verschiedene Vektoren. Drei Punkte $u,v,w$ liegen genau dann auf einer Geraden, wenn $u \oplus v \oplus w=(0,0,0)$ gilt, also $w=u\oplus v$. Die Addition erfolgt komponentenweise modulo 2, sodass $1+1=0$. Eine konkrete Nummerierung ist:

$$P_1=(0,0,1),\;P_2=(0,1,0),\;P_3=(0,1,1),\;P_4=(1,0,0),\;P_5=(1,0,1),\;P_6=(1,1,0),\;P_7=(1,1,1).$$

Zu je zwei verschiedenen Punkten $u,v$ ist der dritte Punkt $w=u\oplus v$ eindeutig bestimmt.

#### Konstruktion B: zyklische Verschiebungen der Differenzmenge $\{1,2,4\} \pmod 7$

Nummeriere die sieben Symbole mit den Restklassen $0,1,2,3,4,5,6$ modulo 7. Die Ausgangskarte enthält $\{1,2,4\}$. Die sechs gerichteten Differenzen ihrer verschiedenen Elemente sind

$$2-1\equiv1,\quad 1-2\equiv6,\quad 4-2\equiv2,\quad 2-4\equiv5,\quad 4-1\equiv3,\quad 1-4\equiv4\pmod7.$$

Jede von null verschiedene Restklasse erscheint genau einmal; eine solche Menge heißt perfekte Differenzmenge. Die übrigen Karten entstehen durch Addition von $1,2,\ldots,6$ modulo 7:

| Kartenname | Zyklischer Shift $\ell_i = \{1+i, 2+i, 4+i\} \pmod 7$ | Die 3 Symbole auf der Karte | Geometrische Rolle im Fano-Diagramm |
| :---: | :---: | :---: | :--- |
| <strong>Karte $\ell_0$</strong> | $+0$ | $\{1, 2, 4\}$ | Äußere Dreiecksseite 1 |
| <strong>Karte $\ell_1$</strong> | $+1$ | $\{2, 3, 5\}$ | Äußere Dreiecksseite 2 |
| <strong>Karte $\ell_2$</strong> | $+2$ | $\{3, 4, 6\}$ | Äußere Dreiecksseite 3 |
| <strong>Karte $\ell_3$</strong> | $+3$ | $\{4, 5, 0\}$ | Seitenhalbierende 1 |
| <strong>Karte $\ell_4$</strong> | $+4$ | $\{5, 6, 1\}$ | Seitenhalbierende 2 |
| <strong>Karte $\ell_5$</strong> | $+5$ | $\{6, 0, 2\}$ | Seitenhalbierende 3 |
| <strong>Karte $\ell_6$</strong> | $+6$ | $\{0, 1, 3\}$ | <strong>Inkreis durch die 3 Seitenmittelpunkte (7. Gerade!)</strong> |

Je zwei verschiedene Karten der Tabelle teilen genau ein Symbol. In der üblichen Zeichnung erscheinen sechs Geraden als Dreiecksseiten und Seitenhalbierende; die siebte Linie durch die drei Seitenmittelpunkte wird als Kreis gezeichnet. „Gerade“ bezeichnet hier eine durch die Axiome bestimmte Punktmenge und muss keine gerade euklidische Strecke sein.

---

## Kapitel 4: Homogene Koordinaten über Galois-Feldern $\mathbb{F}_q$ und das 57-Karten-Dobble ($n = 7$)

### 4.1 Endliche Körper und Primzahlpotenzen

Für eine allgemeine Ordnung $q$ benötigen die Koordinaten Addition, Subtraktion, Multiplikation und Division durch jedes Element außer null. Eine endliche Zahlenmenge mit diesen Körperoperationen heißt <strong>endlicher Körper</strong> oder Galois-Körper $\mathbb{F}_q$.

Ein endlicher Körper mit $q$ Elementen existiert genau dann, wenn

$$q=p^r \quad (p\text{ prim},\;r\ge1).$$

Für jede solche Größe ist der Körper bis auf Isomorphie eindeutig. Ist $q=p$ selbst prim, ist $\mathbb{F}_p$ die übliche Arithmetik modulo $p$; jedes von null verschiedene Element besitzt ein multiplikatives Inverses. Ist $q=p^r$ mit $r\ge2$, ist $\mathbb{F}_q$ im Allgemeinen nicht der Restklassenring $\mathbb{Z}/q\mathbb{Z}$. Zum Beispiel ist $2\cdot2\equiv0\pmod4$, daher kann man modulo 4 nicht durch 2 teilen. Stattdessen lässt sich ein Körper als Polynomrestklassenkörper konstruieren, etwa $\mathbb{F}_4=\mathbb{F}_2[x]/(x^2+x+1)$. Für zusammengesetzte Zahlen, die keine Primzahlpotenzen sind, etwa 6, 10 oder 12, gibt es keinen Körper mit genau dieser Elementzahl.

### 4.2 Homogene Koordinaten und die Ebene $PG(2,q)$

Betrachte $V=\mathbb{F}_q^3$. Von den $q^3$ Vektoren entfernen wir den Nullvektor und identifizieren alle Vektoren, die sich nur durch einen von null verschiedenen Skalar unterscheiden:

$$(x,y,z)\sim(\lambda x,\lambda y,\lambda z),\qquad \lambda\in\mathbb{F}_q^\times.$$

Die Äquivalenzklassen $[x:y:z]$ heißen homogene Koordinaten und bilden die Punkte von $PG(2,q)$. Jede Klasse enthält $q-1$ Vektoren, daher

$$|\mathcal{P}|=\frac{q^3-1}{q-1}=q^2+q+1.$$

Für einen nicht überall null gesetzten Koeffiziententripel $[a:b:c]$ ist die Gleichung $ax+by+cz=0$ über $\mathbb{F}_q$ eine Gerade. Skalierung der Gleichung mit einem von null verschiedenen Faktor ändert ihre Lösungsmenge nicht. So gibt es auch $q^2+q+1$ Geraden. Zwei verschiedene zugehörige zweidimensionale Unterräume des dreidimensionalen Raums schneiden sich in einem eindimensionalen Unterraum, also in genau einem projektiven Punkt. Dual dazu bestimmt jedes Paar verschiedener projektiver Punkte eindeutig eine Gerade. Zusammen mit der Existenz von vier Punkten in allgemeiner Lage erfüllt die Konstruktion damit alle Inzidenzaxiome einer projektiven Ebene.

### 4.3 Alle 57 Punkte und Karten für $q=7$

Für $q=7$ rechnen wir in $\mathbb{F}_7=\{0,1,2,3,4,5,6\}$. Die 57 Punkte zerfallen in zwei Gruppen:

#### Die 57 Symbole als projektive Punkte $[x:y:z]$

1. <strong>49 affine Punkte</strong> $P_{x,y}=[x:y:1]$ mit $x,y\in\mathbb{F}_7$.
2. <strong>8 Fernpunkte</strong>: sieben Punkte $I_m=[1:m:0]$ für $m\in\mathbb{F}_7$ sowie $I_\infty=[0:1:0]$.

Auch die 57 Karten (Geraden) entstehen in drei Gruppen:

#### Die 57 Karten als projektive Geraden

- Für jedes $m,b\in\mathbb{F}_7$ gibt es eine der 49 Karten
  $$L_{m,b}=\{P_{x,mx+b}:x\in\mathbb{F}_7\}\cup\{I_m\},$$
  wobei der zweite Index modulo 7 berechnet wird.
- Für jedes $c\in\mathbb{F}_7$ gibt es eine der sieben senkrechten Karten
  $$V_c=\{P_{c,y}:y\in\mathbb{F}_7\}\cup\{I_\infty\}.$$
- Die Karte der Ferngeraden enthält alle Fernpunkte:
  $$L_\infty=\{I_0,I_1,I_2,I_3,I_4,I_5,I_6,I_\infty\}.$$

Damit ergeben sich $49+7+1=57$ Karten mit jeweils acht Symbolen.

Eine weitere Konstruktion folgt aus <strong>Singers Satz (1938)</strong>. Für $q=7$ lautet eine zyklische Differenzmenge mit acht Elementen

$$D=\{0,1,3,13,32,36,43,52\}\pmod{57}.$$

Die 57 Verschiebungen $D+i\pmod{57}$ bilden alle Karten. Die $8\cdot7=56$ gerichteten Differenzen verschiedener Elemente von $D$ sind genau die Restklassen $1$ bis $56$ modulo 57.

### 4.4 Warum enthält das Kaufspiel 55 statt 57 Karten?

Die mathematische Konstruktion liefert 57 Karten, während die hier beschriebene kommerzielle Ausgabe 55 Karten enthält. Die verfügbaren Quellen belegen weder die genaue Zuordnung der Produktkarten zur Standardkonstruktion noch den Grund für die Differenz. Entfernt man in der mathematischen Ebene zwei beliebige Linien, bleibt die Eigenschaft erhalten, dass jedes Paar der verbleibenden Karten genau ein gemeinsames Symbol hat. Die gleichmäßige Häufigkeit aller Symbole und die vollständige Erfassung aller Symbolpaare bleiben dabei jedoch nicht erhalten.

---

## Kapitel 5: Eulers 36 Offiziere, der Satz von Bruck-Ryser-Chowla und die Grenzen bei $n = 10$ und $n = 12$

### 5.1 Blockpläne und Fishers Ungleichung

Eine projektive Ebene der Ordnung $n$ ist ein symmetrischer balancierter unvollständiger Blockplan (BIBD) mit den Parametern

$$v=b=n^2+n+1,\qquad k=r=n+1,\qquad \lambda=1.$$

Dabei steht $v$ für die Zahl der Punkte, $b$ für die Zahl der Geraden, $k$ für die Punkte auf jeder Geraden, $r$ für die Geraden durch jeden Punkt und $\lambda$ für die Zahl der Geraden, die durch je zwei verschiedene Punkte gehen. Doppelte Zählung der Inzidenzen und der Punktpaare ergibt für jeden BIBD

$$vr=bk,\qquad r(k-1)=\lambda(v-1).$$

Sei $M\in\{0,1\}^{v\times b}$ die Inzidenzmatrix. Dann gilt

$$MM^\top=(r-\lambda)I_v+\lambda J_v,$$

wobei $I_v$ die Einheitsmatrix und $J_v$ die Matrix aus lauter Einsen ist. Für einen nichttrivialen BIBD mit $k<v$ ist $r>\lambda$ und

$$\det(MM^\top)=(r-\lambda)^{v-1}\bigl(r+\lambda(v-1)\bigr)=(r-\lambda)^{v-1}rk>0.$$

Also hat $MM^\top$ Rang $v$. Da $\operatorname{rank}(MM^\top)\le\operatorname{rank}(M)\le\min(v,b)$, folgt Fishers Ungleichung $b\ge v$. Bei einer projektiven Ebene gilt Gleichheit; sie ist somit symmetrisch.

### 5.2 Lateinische Quadrate und Eulers 36 Offiziere

Eulers Problem der 36 Offiziere ordnet 36 Offiziere aus sechs Regimentern und sechs Rängen in einem $6\times6$-Raster so an, dass in jeder Zeile und Spalte jedes Regiment und jeder Rang genau einmal vorkommt. Die beiden Tabellen sind lateinische Quadrate. Zwei lateinische Quadrate heißen orthogonal, wenn beim Übereinanderlegen jedes der 36 Symbolpaare genau einmal erscheint. Eine Familie paarweise orthogonaler lateinischer Quadrate heißt MOLS (mutually orthogonal Latin squares).

Nach dem Äquivalenzsatz von R. C. Bose (1938) existiert eine projektive Ebene der Ordnung $n$ genau dann, wenn es $n-1$ paarweise orthogonale lateinische Quadrate der Ordnung $n$ gibt:

$$\text{projektive Ebene der Ordnung }n\text{ existiert}\iff\text{es gibt }n-1\text{ MOLS der Ordnung }n.$$

Für $n=6$ wären also fünf paarweise orthogonale lateinische Quadrate der Größe $6\times6$ nötig. Eulers Problem der 36 Offiziere fragt nach zwei orthogonalen lateinischen Quadraten der Ordnung 6. Gaston Tarry zeigte 1900, dass es kein solches Paar gibt. Damit ist auch eine projektive Ebene der Ordnung 6 ausgeschlossen. Das Ergebnis betrifft vollständige projektive Ebenen; es schließt nicht beliebige Kartensätze mit 43 Karten und sieben Symbolen aus.

### 5.3 Der Satz von Bruck-Ryser-Chowla

Der Satz von Bruck-Ryser-Chowla (1949) liefert eine notwendige Bedingung: Wenn eine projektive Ebene der Ordnung $n$ existiert und $n\equiv1$ oder $2\pmod4$ gilt, dann muss $n$ als Summe zweier Quadrate darstellbar sein:

$$n=a^2+b^2\qquad(a,b\in\mathbb{Z}).$$

So werden beispielsweise die Ordnungen 6, 14, 21, 22 und 30 ausgeschlossen. Die Bedingung ist notwendig, aber kein allgemeines Existenzkriterium.

### 5.4 Ordnung 10: computerunterstützter Ausschluss

Da $10=1^2+3^2$ ist, entscheidet die Bedingung von Bruck-Ryser-Chowla den Fall $n=10$ nicht. Der Ansatz beruht auf der binären linearen Fehlerkorrekturcode-Theorie: Die Zeilen der $111\times111$-Inzidenzmatrix würden über $\mathbb{F}_2$ einen Code aufspannen. Die MacWilliams-Identitäten schränken dessen Gewichtszähler auf drei unbekannte Anzahlen ein, nämlich für die Gewichte 12, 15 und 16. Frühere Arbeiten schlossen Codewörter dieser Gewichte 15 (1973), 12 (1983) und 16 (1986) aus. Falls eine Ebene der Ordnung 10 existierte, wären nach dem Gewichtszähler 24.675 Codewörter vom Gewicht 19 erforderlich. Lam, Thiel und Swiercz klassifizierten 66 Inzidenztypen der sechs schweren Geraden auf den 19 Punkten; 21 wurden theoretisch ausgeschlossen, die übrigen 45 durch Computersuche. Der Cray-1A-Lauf von 1989 dauerte laut späterer Schätzung etwa 2.000 Stunden.

Die SAT-basierte Aufarbeitung von 2021 stellte für die Computersuche Zertifikate bereit, die Dritte mit einem Prüfprogramm kontrollieren können. Sie berichtete zugleich Abweichungen zwischen den Fallzahlen der Suche von 1989 und der unabhängigen Überprüfung von 2011. Die Autoren hielten ausdrücklich fest, dass ihre Gesamtaussage kein vollständig formal verifizierter Beweis ist: Einige zugrunde liegende theoretische Ergebnisse und Skripte waren nicht formal verifiziert. Der Ausschluss betrifft projektive Ebenen, nicht alle Kartensammlungen mit 111 Karten.

Für Ordnung 12 gilt $12\equiv0\pmod4$, sodass diese notwendige Bedingung nicht greift. Ob eine projektive Ebene der Ordnung 12 existiert, ist weiterhin offen. Daraus folgt nicht, dass beliebige Kartensammlungen mit 157 Karten und 13 Symbolen unmöglich wären.

```mermaid
flowchart TD
    Start["Frage: Existiert eine endliche projektive Ebene der Ordnung n?<br/>(k = n + 1 Punkte pro Linie; N = n^2 + n + 1 Punkte und Linien)"]
    CheckPP{"Ist n eine Primzahlpotenz?<br/>n = p^r (p prim, r >= 1)"}
    ConstructGF["[EXISTIERT — JA]<br/>Konstruiere PG(2, q) über dem Galois-Feld F_q!<br/>Beispiele: n=2 (7 Karten), n=3 (13), n=4 (21), n=5 (31),<br/>n=7 (Dobble: 57 Karten), n=8 (73), n=9 (91)"]
    CheckBRC{"Gilt n ≡ 1 oder 2 (mod 4)?"}
    CheckSumSq{"Ist n Summe zweier Quadratzahlen?<br/>n = a^2 + b^2"}
    RejectBRC["[KEINE PROJEKTIVE EBENE]<br/>Durch Bruck-Ryser-Chowla ausgeschlossen.<br/>Beispiele: n=6 (auch durch Tarry), n=14, 21, 22, 30..."]
    Case10{"Ist n = 10?<br/>(10 = 1^2 + 3^2)"}
    Reject10["[KEINE PROJEKTIVE EBENE]<br/>Lam, Thiel & Swiercz (1989); SAT-Zertifikate von 2021 sind prüfbar.<br/>Die Gesamtaussage ist nicht vollständig formal verifiziert.<br/>Gilt nicht für beliebige 111-Karten-Decks."]
    OpenProblem["[UNGELÖSTES OFFENES PROBLEM]<br/>Frontlinie der Primzahlpotenz-Vermutung (PPC)!<br/>Kleinste offene Ordnung: n = 12 (13 Symbole, 157 Karten),<br/>gefolgt von n = 15, 18, 20, 24, 26..."]

    Start --> CheckPP
    CheckPP -- "Ja" --> ConstructGF
    CheckPP -- "Nein (n = 6, 10, 12, 14...)" --> CheckBRC
    CheckBRC -- "Ja" --> CheckSumSq
    CheckSumSq -- "Nein" --> RejectBRC
    CheckSumSq -- "Ja (n = 10, 18, 26...)" --> Case10
    Case10 -- "Ja" --> Reject10
    Case10 -- "Nein" --> OpenProblem
    CheckBRC -- "Nein (n ≡ 0, 3 mod 4)" --> OpenProblem
```

### 5.5 Bekannter Status für die Ordnungen 2 bis 14

| Ordnung $n$ | Symbole pro Karte $k = n+1$ | Karten & Symbole $N = n^2+n+1$ | Existenz? | Mathematische Konstruktion bzw. Nichtexistenzbeweis |
| :---: | :---: | :---: | :---: | :--- |
| <strong>$n = 2$</strong> | $3$ | <strong>$7$</strong> | <strong>Ja (eindeutig)</strong> | Primzahl $2$: kleinste projektive Ebene <strong>Fano-Ebene $PG(2, 2)$</strong> |
| <strong>$n = 3, 4, 5$</strong> | $4, 5, 6$ | <strong>$13, 21, 31$</strong> | <strong>Ja (eindeutig)</strong> | Primzahlpotenzen $3, 2^2, 5$: $PG(2, q)$ über $\mathbb{F}_q$ |
| <strong>$n = 6$</strong> | $7$ | $43$ | <strong>Keine Ebene</strong> | $6 \equiv 2 \pmod 4$, $6 \neq a^2+b^2$. <strong>Eulers 36 Offiziere / Tarry (1900) / Bruck-Ryser (1949)</strong> |
| <strong>$n = 7$</strong> | <strong>$8$</strong> | <strong>$57$</strong> | <strong>Ja (eindeutig)</strong> | Primzahl $7$: $PG(2, 7)$ über $\mathbb{F}_7$. Das kommerzielle Spiel hat laut Fachartikel 55 Karten; der Grund ist hier nicht belegt. |
| <strong>$n = 8, 9$</strong> | $9, 10$ | <strong>$73, 91$</strong> | <strong>Ja ($1$ bzw. $4$ Typen)</strong> | Primzahlpotenzen $2^3, 3^2$: für $n=9$ existieren neben $PG(2,9)$ auch 3 nicht-Desarguessche Ebenen |
| <strong>$n = 10$</strong> | $11$ | $111$ | <strong>Keine Ebene</strong> | $10 = 1^2+3^2$; durch Lam et al. (1989) ausgeschlossen. Die SAT-Arbeit von 2021 veröffentlichte prüfbare Zertifikate, bezeichnete den Gesamtbeweis aber nicht als vollständig formal verifiziert. |
| <strong>$n = 11, 13$</strong> | $12, 14$ | <strong>$133, 183$</strong> | <strong>Ja</strong> | Primzahlen $11, 13$: $PG(2, 11)$ und $PG(2, 13)$ |
| <strong>$n = 12$</strong> | $13$ | $157$ | <strong>[Offenes Problem]</strong> | $12 \equiv 0 \pmod 4$: Bruck-Ryser-Chowla nicht anwendbar. <strong>Kleinste ungelöste Ordnung!</strong> |
| <strong>$n = 14$</strong> | $15$ | $211$ | <strong>Nein (unmöglich)</strong> | $14 \equiv 2 \pmod 4$ und $14 \neq a^2+b^2$. <strong>Ausgeschlossen durch Bruck-Ryser-Chowla</strong> |

Die Nichtexistenzaussagen in dieser Tabelle gelten für vollständige projektive Ebenen. Aus ihnen folgt keine Nichtexistenz beliebiger Kartenfamilien mit paarweise genau einem gemeinsamen Symbol.

## Schluss: Mathematik in einer Spielzeugdose

Wenn Kinder und Erwachsene am Spieltisch zwei runde Karten vergleichen und das gemeinsame Schneemann-Symbol entdecken, begegnen sie einer Idee aus der projektiven Geometrie: den Fernpunkten und der Ferngeraden. Auch die Symmetrien des endlichen Körpers $\mathbb{F}_7$ liegen der vollständigen mathematischen Konstruktion zugrunde.

Die Regel, dass sich je zwei Karten in genau einem Symbol treffen, erinnert an eine endliche projektive Ebene. Die vollständige symmetrische Struktur darf jedoch nicht ohne weitere Belege mit dem kommerziellen 55-Karten-Deck gleichgesetzt werden. Die Abzählformel, die algebraische Konstruktion und die Nichtexistenzresultate zeigen, wie eng dieses Kartenrätsel mit endlicher Geometrie und Kombinatorik verbunden ist.

## Quellen

- J.-C. Canonne, M. Fratu, L. Vermeiren, and E. Cartignies, “Spot It! Mathematics through computer vision”, *J3eA* 21:2028 (2022), [DOI](https://doi.org/10.1051/j3ea/20222028).
- L. Lovász, *Combinatorial Problems and Exercises*, Vorlesungsunterlagen zu projektiven Ebenen, [University of Chicago](https://people.cs.uchicago.edu/~laci/DMmaxi.pdf).
- D. Betten, “The problem of Euler/Tarry revisited”, Beiträge zur Algebra und Geometrie / Contributions to Algebra and Geometry 62, 815–821 (2021), [DOI](https://doi.org/10.1007/s13366-020-00547-y).
- C. W. H. Lam, „The search for a finite projective plane of order 10“, [Canadian Journal of Mathematics (1989)](https://doi.org/10.4153/CJM-1989-049-4).
- A. Bright et al., „A SAT-Based Resolution of Lam’s Problem“, [AAAI (2021)](https://cdn.aaai.org/ojs/16483/16483-13-19977-1-2-20210518.pdf); [Prüfzertifikatdaten](https://zenodo.org/records/4310317).
- R. H. Bruck, „Some results in the theory of finite projective planes“, Hintergrund zum Satz von Bruck–Ryser–Chowla, [SFU](https://www.cecm.sfu.ca/organics/papers/lam/paper/html/node2.html).
- D. Jungnickel, „Finite Fields and Their Applications to Combinatorics“, *Handbook of Finite Fields*, [Kapitel-PDF](https://cpb-us-w2.wpmucdn.com/sites.udel.edu/dist/d/5653/files/2017/02/RamanujanChapterHFiniteFields-wog9la.pdf).
- „The existence of a projective plane of order 12 is open“, [TheoremDB](https://theoremdb.org/records/pp12-claim-open-status/).
