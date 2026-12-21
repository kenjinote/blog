---
title: "Warum Geckos kopfüber an Glasdecken laufen können: Van-der-Waals-Kräfte, hierarchische Nano-Setae und Kontaktmechanik"
description: "Eine umfassende physikalische Analyse der trockenen biologischen Adhäsion beim Tokeh-Gecko (Gekko gecko): von Aristoteles und Kellar Autumns experimenteller Widerlegung der sieben klassischen Hypothesen über Fritz Londons Quantendispersionskräfte, Hamaker-Lifshitz-Elektrodynamik und die 7-stufige Seta-Spatula-Hierarchie bis zur JKR-Kontaktaufspaltung und Kendalls Schälmechanik."
slug: "gecko-adhesion-van-der-waals-forces-hierarchical-setae-contact-mechanics"
date: "2026-10-18T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
  - "Wissenschaft"
tags:
  - "Biophysics"
  - "Biomimetics"
  - "Contact Mechanics"
  - "Intermolecular Forces"
  - "Physics"
math: true
draft: false
---
## 1. Von einem antiken Vergleich zur modernen Adhäsionsmechanik

In Buch IX, Kapitel 9 der *Historia Animalium* beschreibt Aristoteles (384–322 v. Chr.), wie ein Specht kopfüber einen Baum hinauf- und hinunterläuft, und vergleicht ihn mit einer Gecko-Eidechse. Das Subjekt ist der Specht; die Passage beschreibt nicht direkt, wie ein Gecko kopfüber läuft. Hier wird sie als antiker Vergleich angeführt ([englische Übersetzung, Buch IX, Kapitel 9](https://penelope.uchicago.edu/aristotle/histanimals9.html)).

Der Tokeh (*Gekko gecko*) ist eine große Geckoart; die Körpergröße unterscheidet sich je nach Geschlecht und Individuum. Eine Messstudie zum senkrechten Klettern einer anderen Art, *Hemidactylus garnotii*, berichtet eine Höchstgeschwindigkeit von $0,77\,	ext{m/s}$ und eine Schrittfrequenz von $15\,	ext{Hz}$. Eine weitere Studie nennt typische Schrittintervalle von etwa $20\,	ext{ms}$. Geschwindigkeit und Gangart variieren nach Art und Bedingungen; die Werte gelten nicht allgemein ([senkrechtes Klettern](https://pubmed.ncbi.nlm.nih.gov/16391348/), [Zehenadhäsion und -ablösung](https://pmc.ncbi.nlm.nih.gov/articles/PMC1748224/)).

Gecko-Zehen haften trocken mithilfe keratinhaltiger Setae und nicht durch Flüssigkleber. Die häufig zitierte Schätzung von etwa $130\,\text{kgf}$ setzt voraus, dass rund 6,5 Millionen Setae eines Tokehs gleichzeitig ihre maximale Kraft entfalten. Das ist eine theoretische Hochrechnung und kein Nachweis, dass ein Gecko diese Last tatsächlich tragen kann; die reale Kraft hängt davon ab, wie viele Setae Kontakt haben und wie sie ausgerichtet sind ([Autumn & Peattie, 2002](https://academic.oup.com/icb/article-abstract/42/6/1081/698253)).

Wie können Geckos senkrechte Flächen erklimmen und schnell zwischen Haften und Ablösen wechseln? Im Folgenden werden Van-der-Waals-Kräfte, Kontaktmechanik und Zehenbewegungen betrachtet; theoretische Kraftschätzungen werden dabei von beobachteter Leistung unterschieden.

## 2. Adhäsionshypothesen im Licht experimenteller Befunde

Zur Erklärung der Geckohaftung wurden unter anderem Saugnäpfe, Sekrete, einfache Reibung, mechanische Verzahnung, elektrostatische Kräfte und Kapillarkräfte vorgeschlagen. Die Studien von 2000 und 2002 prüften bestimmte Vorhersagen. Sie bewiesen nicht, dass andere Kräfte unter allen Oberflächen-, Feuchte- und Bewegungsbedingungen keinerlei Beitrag leisten.

2000 erzeugte eine passend ausgerichtete und senkrecht vorgespannte einzelne Seta nach einer Verschiebung von etwa 5 μm eine mittlere maximale Adhäsionskraft von 194 ± 25 μN (n=28). Die Kraft wurde auch an einer glatten Sensorfläche gemessen; die Ergebnisse sind mit intermolekularer Adhäsion vereinbar. Eine für das ganze Tier berechnete Kraft unter der Annahme, dass sich alle Setae gleichzeitig maximal anheften, ist eine Extrapolation und keine am Gecko nachgewiesene Kraft. Ein möglicher mechanischer Beitrag auf anderen Oberflächen wird damit nicht vollständig ausgeschlossen ([Autumn et al., 2000](https://pubmed.ncbi.nlm.nih.gov/10864324/)).

2002 verglichen Forschende lebende Tokeh-Zehen und isolierte Setae auf stark polarisierbaren Substraten. Die Scherspannung der Zehen betrug auf stark hydrophobem GaAs 0,213 ± 0,007 N/mm² und auf Si 0,218 ± 0,008 N/mm²; der Unterschied war nicht signifikant (P > 0,5). Das spricht dagegen, dass kapillare Wasserbrücken notwendig sind, und stützt unter den geprüften Bedingungen die Van-der-Waals-Adhäsion. Sekundäre Feuchteeffekte werden dadurch nicht ausgeschlossen ([Autumn et al., 2002](https://pmc.ncbi.nlm.nih.gov/articles/PMC129431/)).

Nach diesen Befunden erklären weder Saugnäpfe noch Reibung allein die beobachtete Haftung; Sekrete sind als Hauptmechanismus nicht belegt. Auch elektrostatische Anziehung oder Kapillarbrücken sind nicht als notwendige Erklärung gestützt. Reibung kann zugleich mit Adhäsion wirken; die Versuche zeigen nicht, dass mechanische Verzahnung auf rauen Flächen oder Feuchteeffekte immer null sind. Sie stützen einen wesentlichen Beitrag der Van-der-Waals-Wechselwirkungen zur trockenen Haftung unter den geprüften Bedingungen.

## 3. Die 7-stufige hierarchische Architektur und das Dahlquist-Kriterium

Da Van-der-Waals-Kräfte nur über Abstände von $D_0 \approx 0{,}3\text{–}0{,}4\,\text{nm}$ wirken, verhindert die natürliche Oberflächenrauheit bei einer menschlichen Hand fast jeden molekularen Kontakt. Der Gecko überwindet diese Barriere durch eine 7-stufige Hierarchie:

```mermaid
flowchart TD
    L1["Stufe 1: Tokeh-Gecko (Gekko gecko)"] --> L2["Stufe 2: 4 Füße mit 20 Zehen (Digits)<br/>Fähig zum distalen Aufrollen (Digitale Hyperextension)"]
    L2 --> L3["Stufe 3: Subdigitale Haftlamellen (Scansors / Lamellae)<br/>15–20 Lamellen pro Zeh | Gesamtfläche A₀ ≈ 220 mm² (2,2 cm²)"]
    L3 --> L4["Stufe 4: Keratin-Setae (Mikroborsten-Array)<br/>Länge L ≈ 100 μm, Durchmesser d ≈ 4,2 μm | Dichte ~ 14.000/mm² (~ 2–3 Mio. Setae gesamt)"]
    L4 --> L5["Stufe 5: Hierarchische Verzweigungen (Branches)<br/>Mehrstufige Bifurkation in 1–2 μm dünne Äste"]
    L5 --> L6["Stufe 6: Nano-Spatulae (Dreieckige Endplättchen)<br/>100–1.000 Spatulae pro Seta (~ 1–2 Milliarden gesamt!) | Breite ~ 200 nm, Dicke ~ 5 nm"]
    L6 --> L7["Stufe 7: β-Keratin-Molekülketten & Quantendipole<br/>Kontakt im Abstand D₀ ≈ 0,35 nm über London-Dispersionskräfte"]
```

### 3.1 Von Lamellen über Setae bis zu Spatulae

Jeder Zeh trägt ungefähr 15–20 überlappende Lamellen; die sichtbare Gesamtfläche der Haftpolster an vier Füßen beträgt etwa $220\,\text{mm}^2$. Blutgefüllte Gefäßsinus und ein seitliches Sehnennetz helfen dem Polster, Unebenheiten im Millimeterbereich nachzufahren.

Auf den Lamellen sitzen dichte Reihen von β-Keratin-Setae. Sie sind etwa $30$–$130\,\mu\text{m}$ lang und $4{,}2$–$5\,\mu\text{m}$ dick; die geschätzte Dichte beträgt rund 14.000 pro $\text{mm}^2$. Autumn et al. (2000) schätzten etwa 500.000 Setae pro Fuß, also ungefähr $2\times10^6$ an vier Füßen. Fläche mal Dichte ergibt grob $3{,}08\times10^6$; die Gesamtzahl hängt von der Zählmethode ab.

Jede Seta verzweigt sich mehrfach und endet in etwa 100–1.000 Spatulae. Eine Endlamelle ist ungefähr $200\,\text{nm}$ breit und $5$–$10\,\text{nm}$ dick; ihr Stiel ist etwa $0{,}5\,\mu\text{m}$ lang. Für vier Füße werden insgesamt etwa $2\times10^8$ bis $2\times10^9$ Spatulae geschätzt. Das sind Studienwerte, keine feste Zahl für jedes Tier.

### 3.2 Effektiver Elastizitätsmodul und Dahlquist-Kriterium: Modell und Messwerte

Das Dahlquist-Kriterium ist eine empirische Richtlinie für Haftklebstoffe: Ein Young-Modul von etwa 100 kPa oder weniger bei Raumtemperatur und 1 Hz wird mit Klebrigkeit verbunden. Es ist weder ein allgemeines Naturgesetz noch ein direkter Test der Geckohaftung.

Ein vereinfachtes Modell behandelt eine geneigte zylindrische Seta als Kragträger und das Array als Kontinuumsschicht:

$$E_{\mathrm{eff}} = \frac{3\pi}{4\sin\alpha_0} E_{\mathrm{bulk}} \left(\frac{r}{L}\right)^2 \left(\frac{r}{s}\right)^2$$

Mit E_bulk=2 GPa, r=2,1 μm, L=100 μm, s=8,5 μm und α₀=45° ergibt sich etwa 179 kPa. Das ist eine idealisierte Schätzung, kein Messwert. Autumn et al. (2006) maßen isolierte Seta-Arrays: 83 ± 4,0 kPa bei senkrechter Kompression, 86 ± 4,4 kPa bei +45° entlang der natürlichen Zugrichtung und 110 ± 4,7 kPa bei −45° entgegen dieser Richtung. Die Arrays verhielten sich elastisch und richtungsabhängig, nicht wie viskoelastisches Haftklebeband. Eine vollständige Erfüllung des Kriteriums in jeder Richtung ist damit nicht belegt ([Autumn et al., 2006](https://pubmed.ncbi.nlm.nih.gov/16943496/)).

### 3.3 Quantitatives Kraftbudget: von der einzelnen Spatula zu theoretischen Grenzen für das Tier

Huber et al. (2005) maßen mit einem Rasterkraftmikroskop eine Abreißkraft von ungefähr $10\,\text{nN}$ für eine einzelne Spatula. In ihrer Nature-Studie von 2000 verwendeten Autumn et al. einen mikrogefertigten piezoresistiven Zwei-Achsen-MEMS-Biegebalkensensor, um die Kräfte einer isolierten Gecko-Seta zu messen:

- Unter üblichen Kontaktbedingungen wird die Abreiß- beziehungsweise Adhäsionskraft einer Seta mit etwa $40\,\mu\text{N}$ angegeben; eine Seta trägt ungefähr 100–1.000 Spatulae.
- Im Kraftversuch erhielt die Seta eine maximale normale Vorlast von etwa $15\,\mu\text{N}$ und wurde anschließend rund $5\,\mu\text{m}$ parallel zur Oberfläche gezogen. Unter diesen Bedingungen betrug die gemessene maximale Scherkraft $194\pm25\,\mu\text{N}$, also ungefähr $200\,\mu\text{N}$.

Hochrechnungen auf das ganze Tier sind hypothetische Obergrenzen, keine gemessenen Traglasten. Bei $2\times10^6$ Setae und $40\,\mu\text{N}$ je Seta ergibt die Multiplikation $80\,\text{N}$ (etwa $8{,}2\,\text{kgf}$). Mit der maximalen Scherkraft von rund $200\,\mu\text{N}$ ergeben sich je nach Zählung unterschiedliche Werte: $2\times10^6$ Setae entsprechen $400\,\text{N}$ (etwa $41\,\text{kgf}$); die grobe Rechnung aus $220\,\text{mm}^2\times14.000$ Setae/$\text{mm}^2$ ergibt $3{,}08\times10^6$ Setae und $616\,\text{N}$ (etwa $63\,\text{kgf}$). Autumn und Peattie (2002) nannten separat eine Schätzung von $6{,}5\times10^6$ Setae, entsprechend $1.300\,\text{N}$ (etwa $133\,\text{kgf}$). Alle diese Rechnungen setzen voraus, dass jede Seta gleichzeitig und ideal ausgerichtet Kontakt hat.

Als getrennten In-vivo-Vergleich berichteten Irschick et al. (1996) für *Gekko gecko* auf einer nahezu senkrechten Fläche eine mittlere Haftkraft von $20{,}04\pm1{,}33\,\text{N}$. Bei ihrem Versuch standen beide Vorderfüße auf der Kraftmessplatte, während das Tier nach unten gezogen wurde; der Wert ist keine Messung mit allen vier Füßen. Die mittlere Körpermasse der Tokay-Stichprobe betrug $43{,}4\pm1{,}48\,\text{g}$. Dieser Messwert ist von den theoretischen Obergrenzen zu unterscheiden und belegt nicht, dass das Tier die dort berechneten Lasten tragen kann.

## 4. Van-der-Waals-Kräfte: von Molekülen zum makroskopischen Kontakt

Die trockene Haftung zwischen Geckospatula und einer Glas- oder Halbleiteroberfläche kann durch intermolekulare Van-der-Waals-Wechselwirkungen mitgetragen werden. Paarwechselwirkungen und reale Oberflächengeometrie müssen dabei getrennt betrachtet werden; die folgenden Formeln sind idealisierte Modelle.

### 4.1 Drei Beiträge zur Van-der-Waals-Wechselwirkung

Zwischen neutralen Molekülen im Abstand $r$ fasst man die Keesom-Wechselwirkung permanenter Dipole, die Debye-Induktion und die London-Dispersionswechselwirkung zu einem Potential mit $r^{-6}$-Abhängigkeit zusammen:
$$U_{\mathrm{vdW}}(r)=-\frac{C_{\mathrm{Keesom}}+C_{\mathrm{Debye}}+C_{\mathrm{London}}}{r^6}$$
Keesom hängt von thermischer Ausrichtung permanenter Dipole ab, Debye von induzierten Dipolen. London-Dispersion entsteht auch bei unpolaren Molekülen durch korrelierte momentane Dipole; für unpolares β-Keratin ist sie deshalb besonders relevant.

### 4.2 Quantenmechanischer Ursprung der London-Dispersion

Im vereinfachten London-Modell werden Elektronenwolken als gekoppelte harmonische Oszillatoren mit Frequenzen $\omega_i$ und Polarisierbarkeiten $\alpha_i$ behandelt. Der mittlere Dipol im Grundzustand ist null, seine Quantenfluktuationen verschwinden jedoch nicht. Störungstheorie zweiter Ordnung ergibt das attraktive Potential:
$$U_{\mathrm{London}}(r)=-\frac{3}{2}\frac{\hbar\omega_1\omega_2}{\omega_1+\omega_2}\frac{\alpha_1\alpha_2}{(4\pi\varepsilon_0)^2r^6}$$
Для близких характерных частот $\omega_1\approx\omega_2=\omega_0$ это упрощается до
$$U_{\mathrm{London}}(r)=-\frac{3}{4}\frac{\hbar\omega_0\alpha_1\alpha_2}{(4\pi\varepsilon_0)^2r^6}.$$

### 4.3 Hamaker-Näherung und Kugel-Ebene-Modell

Hamaker integrierte 1937 das molekulare Paarpotential über zwei makroskopische Körper. Für eine kugelförmige Spitze mit Radius $R$ im Abstand $D_0\ll R$ von einer ebenen Fläche folgt:
$$A_H=\pi^2C\rho_1\rho_2,\quad U_{\mathrm{sphere-plane}}=-\frac{A_HR}{6D_0},\quad |F_{\mathrm{vdW}}|=\frac{A_HR}{6D_0^2},\quad P_{\mathrm{vdW}}=\frac{A_H}{6\pi D_0^3}.$$
Mit $A_H=10^{-19}\,\mathrm{J}$, $R=100\,\mathrm{nm}$ und $D_0=0{,}35\,\mathrm{nm}$ ergibt das Modell etwa $13{,}6\,\mathrm{nN}$. Huber et al. maßen für eine einzelne Spatula etwa $10\,\mathrm{nN}$. Die Größenordnung stimmt überein, doch die Rechnung hängt von angenommenen Materialwerten und der idealisierten Kontaktform ab und ist keine direkte Messung oder universelle Vorhersage ([Huber et al. (2005)](https://doi.org/10.1098/rsbl.2004.0254)).

### 4.4 Lifshitz-Theorie und reale Oberflächen

Die paarweise Hamaker-Summe erfasst elektromagnetische Vielteilcheneffekte in dichten Materialien nur näherungsweise. Die Casimir-Lifshitz-Theorie beschreibt die Wechselwirkung der Materialien 1 und 2 durch Medium 3 mithilfe ihrer dielektrischen Antwort. Eine gebräuchliche optische Näherung lautet:
$$A_{132} \approx \frac{3}{4}k_BT\left(\frac{\varepsilon_1-\varepsilon_3}{\varepsilon_1+\varepsilon_3}\right)\left(\frac{\varepsilon_2-\varepsilon_3}{\varepsilon_2+\varepsilon_3}\right)+\frac{3\hbar\omega_e}{8\sqrt{2}}\frac{(n_1^2-n_3^2)(n_2^2-n_3^2)}{\sqrt{n_1^2+n_3^2}\sqrt{n_2^2+n_3^2}(\sqrt{n_1^2+n_3^2}+\sqrt{n_2^2+n_3^2})}.$$
$\varepsilon_i$ und $n_i$ bezeichnen die Dielektrizitätsfunktion beziehungsweise den Brechungsindex der Materialien; die Näherung reduziert ihre Frequenzabhängigkeit. In einem Trockenversuch hafteten Geckozehen ähnlich an polarisierbarem GaAs und hydrophilem SiO$_2$. Auf trockenem PTFE wurde schwächere Haftung beobachtet, aber der niedrige Brechungsindex allein beweist nicht die Ursache. Auf nassem PTFE wurde anderes Verhalten berichtet; die Ergebnisse gelten daher nicht für jede Oberfläche und Feuchte.

---

## 5. Das Prinzip der Kontaktaufspaltung („Contact Splitting“) nach der JKR-Kontaktmechanik

### 5.1 Herleitung der JKR-Abreißkraft (Johnson, Kendall und Roberts, 1971)

In der Hertz’schen Kontakttheorie wird die Oberflächenadhäsion vernachlässigt: Eine elastische Kugel mit Radius $R$ bildet unter einer Drucklast $P$ einen Kontakt mit Radius $a_{\text{Hertz}}=(3RP/4E^*)^{1/3}$, kann aber keine Zuglast tragen. Johnson, Kendall und Roberts integrierten 1971 die thermodynamische Adhäsionsarbeit $W_{\text{ad}}=\gamma_1+\gamma_2-\gamma_{12}$ in die elastische Kontakttheorie. Der effektive Modul ist $E^*=\left((1-\nu_1^2)/E_1+(1-\nu_2^2)/E_2\right)^{-1}$.

Die Gesamtenergie setzt sich aus elastischer Verformung, dem Potential der aufgebrachten Last und der beim Kontakt über die Fläche $\pi a^2$ gewonnenen Oberflächenenergie $U_S=-\pi a^2W_{\text{ad}}$ zusammen. Die Minimierung der Gesamtenergie nach dem Kontaktradius ergibt die JKR-Gleichgewichtsbedingung:

$$a^3 = \frac{3 R}{4 E^*} \left( P + 3\pi W_{\text{ad}} R + \sqrt{6\pi W_{\text{ad}} R P + (3\pi W_{\text{ad}} R)^2} \right)$$

Auch ohne äußere Last ($P=0$) erzeugt die Oberflächenenergie einen endlichen Kontakt, $a_0=(9\pi W_{\text{ad}}R^2/2E^*)^{1/3}$. Bei zunehmender Zuglast ($P<0$) wird die Lösung instabil, wenn die Diskriminante unter der Wurzel null erreicht:

$$6\pi W_{\text{ad}}RP_{\text{crit}}+(3\pi W_{\text{ad}}R)^2=0 \implies P_{\text{crit}}=-\frac{3}{2}\pi W_{\text{ad}}R$$

Damit beträgt die maximale Abreißkraft eines halbkugelförmigen Kontakts $F_{\text{JKR}}^{(1)}=\frac{3}{2}\pi W_{\text{ad}}R$. Im DMT-Grenzfall für steifere Kontakte mit kleinerem Radius lautet der Koeffizient $2\pi W_{\text{ad}}R$. JKR und DMT sagen beide eine lineare Abhängigkeit vom Radius voraus; im Zwischenbereich nach Maugis–Dugdale ändert sich der Koeffizient. Das Skalierungsgesetz darf daher nur angewendet werden, wenn die Kontakte im selben Regime bleiben.

### 5.2 Herleitung der $\sqrt{N}$-Verstärkung durch Kontaktaufspaltung

Eine einzelne halbkugelförmige Kontaktfläche mit scheinbarem Radius $R_0$ und projizierter Fläche $A_0=\pi R_0^2$ hat die JKR-Abreißkraft $F_{\text{JKR}}^{(1)}=\frac{3}{2}\pi W_{\text{ad}}R_0$. Wird dieselbe Fläche bei konstanter Flächenbelegung in $N$ ähnliche Unterkontakte mit Radius $r_N$ geteilt, gilt:

$$N\pi r_N^2=\pi R_0^2 \implies r_N=\frac{R_0}{\sqrt{N}}$$

Die Abreißkraft eines einzelnen Unterkontakts sinkt auf $f_i=\frac{3}{2}\pi W_{\text{ad}}r_N=F_{\text{JKR}}^{(1)}/\sqrt{N}$. Wirken die $N$ Kontakte parallel und teilen sich die Last, ergibt sich idealisiert:

$$F_{\text{total}}(N)=Nf_i=\sqrt{N}\,F_{\text{JKR}}^{(1)}$$

Im idealen Modell steigert eine Aufteilung in $10^9$ Kontakte die Kraft somit um den Faktor $\sqrt{10^9}\approx31.623$. Geometrisch wächst der gesamte Kontaktumfang von $2\pi R_0$ auf $N\,2\pi r_N=\sqrt{N}\,2\pi R_0$. Die Herleitung setzt vergleichbare scheinbare Fläche und Oberflächenbedingungen voraus. Sie belegt weder gleichzeitige Lastaufnahme aller realen Kontakte noch die Gültigkeit des Faktors beim Wechsel des Kontaktregimes.

### 5.3 Allometrische Skalierung in vergleichenden Haftstrukturen

Bei isometrischer geometrischer Skalierung wächst die Körpermasse $m$ mit dem Kubus einer charakteristischen Länge $L$ ($m\propto L^3$), die Fläche des Haftpolsters dagegen mit $A_0\propto L^2\propto m^{2/3}$. Damit die ideale JKR-Kraft ($F_{\text{total}}\propto\sqrt{N}R_0$) mit dem Körpergewicht Schritt hält, ist $N\propto m^{4/3}$ erforderlich. Die Flächendichte der Endkontakte $\rho_A=N/A_0$ skaliert dann wie folgt:

$$\rho_A\propto m^{2/3},\qquad d_{\text{tip}}\propto\rho_A^{-1/2}\propto m^{-1/3}$$

Arzt, Gorb und Spolenak (2003) verglichen die Dichte terminaler Elemente in haarförmigen Haftstrukturen verschiedener Tiergruppen. Die veröffentlichte Regression lautete $\log N_A=13.8+0.699\log m$ (mit $m$ in kg, $N_A$ in $\text{m}^{-2}$ und $R=0.919$) und liegt nahe an der theoretischen Steigung $2/3$. Die Arbeit berichtet keine Messungen an 300 Arten; es handelt sich um einen Trend der Vergleichsstichprobe, nicht um ein universelles Gesetz. Für die untersuchten Tiere wurden Durchmesser terminaler Elemente von $0.2$ bis $5.0\,\mu\text{m}$ angegeben. Das Modell verknüpft Masse und Kontaktdichte unter seinen Annahmen, beweist aber keinen konkreten Evolutionspfad.

---

### 5.4 Defektunempfindlichkeit und Anpassung an fraktal-raue Oberflächen

Eine weitere Unterteilung bis zu Kontaktradien im Nanometerbereich ($r_N \approx 50\text{–}100\,\text{nm}$) hat drei bruchmechanische Aspekte über das idealisierte $\sqrt{N}$-Gesetz hinaus.

1. **Tabor-Parameter und JKR–DMT-Übergang.** Das Adhäsionsverhalten elastischer Kugeln wird durch den dimensionslosen Tabor-Parameter beschrieben:

$$
\mu_T = \left( \frac{R W_{\text{ad}}^2}{E^{*2} D_0^3} \right)^{1/3}
$$

Weiche makroskopische Kugeln ($\mu_T \gg 5$) liegen nahe am JKR-Grenzfall; harte nanoskalige Spitzen ($\mu_T \ll 0{,}1$) nahe am DMT-Grenzfall. Das idealisierte $\sqrt{N}$-Gesetz gilt bei unveränderter projizierter Gesamtfläche und gleichen Oberflächenbedingungen nur, wenn alle Teilkontakte im selben Modellregime bleiben. Im Übergangsbereich nach Maugis–Dugdale hängt der Koeffizient vom Übergangsparameter ab, der sich auch mit der Kontaktgröße ändern kann. Daher ist kein einheitlicher Koeffizient und kein universelles $\sqrt{N}$-Gesetz über alle Regime hinweg garantiert.

2. **Geringere Formempfindlichkeit und Defektunempfindlichkeit (Gao & Yao, 2004).** An makroskopischen Kontakten konzentrieren sich Spannungen an Rissspitzen; dadurch kann ein Riss schon deutlich unter der theoretischen Adhäsionsfestigkeit $\sigma_{\text{th}} \approx W_{\text{ad}}/D_0 \approx 20\text{–}100\,\text{MPa}$ fortschreiten. Gao und Yao untersuchten die Formempfindlichkeit zylindrischer Fasern. Ihr Modell ergibt für den kritischen Radius:

$$
r \le r_{\text{crit}} = \frac{8}{\pi} \frac{E^* W_{\text{ad}}}{\sigma_{\text{th}}^2}
$$

Mit $E^* \approx 2\,\text{GPa}$, $W_{\text{ad}} \approx 30\,\text{mJ/m}^2$ und $\sigma_{\text{th}} \approx 30\,\text{MPa}$ ergibt sich:

$$
r_{\text{crit}} \approx \frac{8}{\pi} \frac{(2 \times 10^9\,\text{Pa})(0.03\,\text{J/m}^2)}{(3 \times 10^7\,\text{Pa})^2} \approx 1.7 \times 10^{-7}\,\text{m} = 170\,\text{nm} \quad (d_{\text{crit}} \approx 340\,\text{nm})
$$

Das ist ein modellabhängiges Beispiel. Die berichtete Spatula-Breite von $100\text{–}200\,\text{nm}$ ist eine Breite, keine mit dem kritischen Radius direkt vergleichbare Größe. Das Modell sagt eine Annäherung der Haftfestigkeiten ideal geformter und fehlerbehafteter Spitzen nahe der kritischen Größe voraus; es beweist weder Rissfreiheit bei allen realen Spatulae noch eine evolutionäre Anpassung an diesen Wert.

3. **Hierarchische Anpassung an raue Oberflächen und Fehlertoleranz.** Ein Teil natürlicher Oberflächen kann über einen begrenzten Messbereich durch ein selbstaffines Leistungsspektrum angenähert werden:

$$
C(q) \propto q^{-2(1+H)}
$$

Der Exponent $H$ hängt von Material und Messbereich ab. Das hierarchische Fasermodell von Yao und Gao (2006) sagt unter seinen Annahmen höhere Fehlertoleranz über mehrere Rauheitsskalen voraus. Faserbruch begrenzt jedoch, bis zu welcher Größe diese Toleranz erhalten bleibt. Das Modell belegt daher weder, dass sich das Ablösen einer realen Spatula nie auf Nachbarkontakte auswirkt, noch, dass ein Versagen des gesamten Haftsystems ausgeschlossen ist.

## 6. Gerichtete Adhäsion und Ablösen des Zehenpolsters

Kendalls (1975) Gleichung beschreibt das Schälen eines allgemeinen elastischen Films von einem starren Substrat und berücksichtigt dessen Dehnung:

$$\left(\frac{F_{\text{peel}}}{b}\right)^2\frac{1}{2dE}+\frac{F_{\text{peel}}}{b}(1-\cos\theta)=R(\dot{c})$$

In dieser Gleichung bezeichnet $R(\dot{c})$ die Grenzflächen-Bruchenergie pro Fläche bei der Rissgeschwindigkeit $\dot{c}$. Sie ist nicht mit der thermodynamischen Adhäsionsarbeit gleichzusetzen und kann von der Rissgeschwindigkeit abhängen.


Dies ist ein allgemeines Filmmodell und für sich kein bestätigtes Modell zum Ablösen eines Geckozehs.

Autumn et al. (2006) maßen isolierte Setae-Arrays und Zehen lebender Geckos. Der mittlere Ablösewinkel betrug $25.5\pm0.2^\circ$ am lebenden Zeh ($N=181$), $24.6\pm0.9^\circ$ an isolierten Arrays und $30.0\pm0.27^\circ$ an einzelnen Setae. Die Adhäsion nahm mit der Scherkraft zu, während der Ablösewinkel im untersuchten Kraftbereich nahezu konstant blieb. Die Autoren verwarfen daher das makroskopische Klebeband-Schälmodell für Geckozehen und beschrieben Reibungsadhäsion. Zehenhyperextension ist eine beobachtete Ablösebewegung, belegt aber nicht, dass Kendalls Gleichung Ablösekraft oder Ablösezeit des Geckos vorhersagt.

## 7. Trockene Selbstreinigung und Biomimetik (Von Stickybot bis zu NASA-Weltraumgreifern)

1. <strong>Trockene Kontakt-Selbstreinigung (Hansen & Autumn, 2005)</strong>: Die Studie verwendete Silikat-Aluminat-Kügelchen mit einem mittleren Radius von $2{,}5\,\mu\text{m}$. Nach acht simulierten Kontakten gewannen lebende Zehen im Mittel $35{,}65\%$ der durch Verschmutzung verlorenen Kraft zurück (SD $34{,}09\%$), genug, damit eine Zehe das Körpergewicht tragen konnte. Isolierte Seta-Arrays gewannen nach vier Kontakten im Mittel $51{,}00\%$ der verlorenen Kraft zurück. Der Energietransfer zum sauberen Substrat ist ein Modell unter Annahmen zu Hamaker-Konstanten und Spaltweiten; letztere wurden nicht gemessen.
2. <strong>NASA-JPL-Gecko-Greifer und Astrobee-Tests auf der ISS</strong>: Das JPL-Projekt nennt mehr als 30 Raumfahrzeugoberflächen und Tests in einer kalten Vakuumkammer. Ein JPL-Bericht von 2014 gibt für den thermischen Vakuumtest −60 °C an, aber keine Quote zur erhaltenen Leistung. NASA berichtete 2021 über einen separaten Test der gecko-inspirierten Hafttechnik mit Astrobee auf der ISS ([JPL-Projekt](https://www-robotics.jpl.nasa.gov/what-we-do/research-tasks/gecko-like-adhesives-for-orbital-debris-applications/), [JPL-Bericht von 2014](https://www.jpl.nasa.gov/news/gecko-grippers-get-a-microgravity-test-flight/), [NASA-Bericht zum Astrobee-Test](https://www.nasa.gov/image-article/sticking-around-astrobee-tests-gecko-inspired-adhesives-space/)).

## 8. Fazit: Geckohaftung über mehrere Größenskalen

Die Haftung von Geckos verbindet zwischenmolekulare Kräfte, hierarchische Strukturen, Kontaktmechanik und Bewegungen beim Laufen. Versuche unter trockenen Bedingungen stützen einen wichtigen Beitrag der Van-der-Waals-Wechselwirkungen. Sie zeigen nicht, dass Rauheit, Feuchtigkeit oder andere Umwelteinflüsse unter allen Bedingungen vernachlässigbar sind.

Mit angenommenen Parametern liefert ein Kugel-Ebene-Hamaker-Modell für eine einzelne Spatula einen beispielhaften Schätzwert von etwa 13,6 nN. Huber et al. berichteten für eine einzelne Spatula eine AFM-Haftkraft von etwa 10 nN. Das stimmt in der Größenordnung überein, belegt aber keine Übereinstimmung von Modell und tatsächlicher Kontaktgeometrie oder Umgebung. Der gemessene effektive Modul eines Seta-Arrays hängt von der Belastungsrichtung ab; Dahlquists etwa 100 kPa sind ein empirischer Richtwert für Haftklebstoffe, keine universelle Kontaktbedingung. Im idealisierten JKR-Modell mit gleichbleibender Gesamtfläche wächst die Abzugskraft bei Aufteilung in N Kontakte proportional zu √N. Das belegt weder gleichzeitige Lastaufnahme durch alle realen Spatulae noch eine maximale Traglast. Versuche zeigten scherkraftabhängige Reibungsadhäsion, Zehenhyperextension beim Ablösen und Kontakt-Selbstreinigung unter bestimmten Bedingungen. Kendalls Dünnfilm-Schälgleichung ist ein allgemeines Modell, kein Messgesetz für Ablösekraft oder Ablösezeit des Geckos.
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
