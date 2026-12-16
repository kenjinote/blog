---
title: "Elektronenmikroskopie (TEM/SEM): Physik der Elektronenstrahlen und praktische Auflösung"
description: "Einführung in Elektronenwellenlängen, Quellen, elektromagnetische Linsen, Aberrationen, SEM/TEM-Kontrast und Kryo-Elektronenmikroskopie – einschließlich praktischer Grenzen."
slug: "electron-microscopy-tem-sem-imaging-physics"
date: "2026-10-03T05:00:00+09:00"
categories: ["engineering", "physics"]
tags: ["microscopy", "electron-microscopy", "nanotechnology", "quantum-physics"]
image: "eyecatch.jpg"
---

# Einleitung: Was Elektronenmikroskope sichtbar machen

Die Beugung begrenzt die Auflösung optischer Mikroskope: Wellenlänge des sichtbaren Lichts und Objektivapertur bestimmen, welche räumlichen Details ins Bild übertragen werden können. Elektronenmikroskope nutzen Elektronenwellen mit deutlich kürzerer Wellenlänge, doch diese allein bestimmt nicht die praktische Auflösung. Auch Elektronenquelle, Linsenaberrationen, Probendicke und -stabilität, Strahlenschäden, Detektor und Bildverarbeitung spielen eine Rolle.

Dieser Artikel stellt Rasterelektronenmikroskopie (REM/SEM), Transmissionselektronenmikroskopie (TEM), STEM und Kryo-Elektronenmikroskopie (Kryo-EM) vor. Er behandelt de-Broglie-Wellenlängen, Elektronenquellen, elektromagnetische Linsen, Bildkontrast und Auflösungsgrenzen. Informationen auf atomarer Skala wurden unter bestimmten Geräte- und Probenbedingungen berichtet; sie sind nicht für jedes Instrument und jede Probe garantiert.

## Kapitel 1: Die Grenzen optischer Mikroskope und der Sprung von de Broglie: Der Beginn der Wellennatur und der Quantenmechanik

### 1.1 Die Abbe-Beugungsgrenze: Die physikalischen Einschränkungen von Lichtwellen und Raumfrequenzen
Bei der optischen Bildgebung verbirgt sich hinter dem Vorgang des "Sehens eines Objekts" der Prozess der räumlichen Fourier-Transformation, bei der die durch das Objekt gestreute und gebeugte Lichtwellenfront mithilfe eines Linsensystems rekonstruiert wird. Der deutsche Physiker Ernst Abbe formulierte 1873 den Abbildungsmechanismus des Mikroskops als Beugungsphänomen. Wenn eine ebene Welle der Wellenlänge $\lambda$ auf ein Objekt (z. B. ein Beugungsgitter mit der Periode $d$) trifft, wird das Licht in verschiedene Winkel $\theta$ gebeugt. Die Mindestbedingung für die Abbildung ist, dass neben der geradlinigen nullten Ordnung auch mindestens eine Welle der ersten Ordnung in die Pupille (Blende) der Objektivlinse gelangt und Interferenz verursacht.

In der Grundgleichung der Beugung $d \sin \theta = n\lambda$ wird die Auflösung durch den maximalen Winkel bestimmt, den die Linse erfassen kann (bezogen auf die numerische Apertur $NA = n \sin \theta$), wenn man die Beugung erster Ordnung ($n=1$) betrachtet. Die Formel für die Abbe-Beugungsgrenze lautet:

$$ d = \frac{\lambda}{2NA} $$

Hierbei ist $d$ die Auflösung (der kleinste Abstand, der als zwei Punkte unterschieden werden kann), $\lambda$ die Wellenlänge des verwendeten Lichts und $NA$ die numerische Apertur (Numerical Aperture) der Objektivlinse. Strenger gesagt wird die Auflösung $\delta$ basierend auf dem Radius des Airy-Scheibchens einer kreisförmigen Blende gemäß dem Rayleigh-Kriterium als $\delta = 0.61 \frac{\lambda}{NA}$ ausgedrückt. Diese Kriterien beschreiben die beugungsbegrenzte Auflösung unter unterschiedlichen Annahmen. Beide skalieren mit der Wellenlänge $\lambda$ und umgekehrt mit der numerischen Apertur $NA$; der konkrete Wert hängt vom Auflösungskriterium und den Abbildungsbedingungen ab.

In normaler Luft (Brechungsindex $n \approx 1$) liegt $NA$ unter 1; bei Ölimmersion sind etwa 1,4 ein typischer oberer Richtwert. Mit 400 nm und $NA=1{,}4$ ergibt $d=\lambda/(2NA)$ rund 143 nm, während das Rayleigh-Kriterium $0{,}61\lambda/NA$ rund 174 nm ergibt. Dies sind Schätzwerte nach unterschiedlichen Auflösungskriterien; 200 nm ergibt sich für diese Eingaben nicht. Viren sind unterschiedlich groß, und ihre optische Nachweisbarkeit hängt auch von Färbung, Markierung und Methode ab. Die kurze Elektronenwellenlänge allein bestimmt nicht die praktische Auflösung; Linsenfehler, Quelle, Probe, Detektor und Verarbeitung begrenzen sie ebenfalls.

### 1.2 Die Materiewelle von de Broglie und der quantenmechanische Ansatz
Der Schlüssel zur Überwindung dieser hoffnungslosen Barriere kam aus einer völlig unerwarteten Richtung. Im Jahr 1924 stellte der französische Physiker Louis de Broglie die Hypothese der "Materiewelle (de-Broglie-Welle)" auf: Wenn Licht den Dualismus von Welle und Teilchen besitzt, dann müssen auch Materieteilchen mit Masse, wie Elektronen, Welleneigenschaften aufweisen. In Analogie zu Einsteins Lichtquantenhypothese $E = h\nu$ und $E = mc^2$ aus der speziellen Relativitätstheorie ist die Wellenlänge $\lambda$ der de-Broglie-Welle umgekehrt proportional zum Impuls $p$ des Teilchens (dem Produkt aus Masse $m$ und Geschwindigkeit $v$) und wird mithilfe der Planck-Konstante $h$ wie folgt ausgedrückt:

$$ \lambda = \frac{h}{p} = \frac{h}{mv} $$

Wenn ein Elektron in einem elektrischen Feld mit der Potenzialdifferenz $V$ (Beschleunigungsspannung) beschleunigt wird, beträgt die vom Elektron gewonnene kinetische Energie $E_k = eV$, wobei $e$ die Elementarladung ist. Da das Verhältnis zwischen kinetischer Energie und Impuls im nicht-relativistischen Bereich $E_k = \frac{p^2}{2m}$ lautet, ist der Impuls $p = \sqrt{2meV}$. Setzt man dies in die Formel für die de-Broglie-Wellenlänge ein, so lässt sich die Wellenlänge des Elektrons wie folgt berechnen:

$$ \lambda = \frac{h}{\sqrt{2meV}} $$

### 1.3 Strenge Ableitung von Beschleunigungsspannung und Elektronenwellenlänge mit relativistischer Korrektur
In einem echten Transmissionselektronenmikroskop (TEM) werden extrem hohe Beschleunigungsspannungen von mehreren Dutzend kV bis mehreren tausend kV verwendet. Ein auf 200 kV beschleunigtes Elektron erreicht beispielsweise etwa 70 % der Lichtgeschwindigkeit und bei 300 kV etwa 78 % der Lichtgeschwindigkeit. In diesem ultraschnellen Bereich kann der Effekt der Massenzunahme aufgrund der speziellen Relativitätstheorie (Lorentzfaktor $\gamma = \frac{1}{\sqrt{1 - v^2/c^2}}$) nicht ignoriert werden, und die klassischen mechanischen Formeln würden zu erheblichen Fehlern führen.

Die Gesamtenergie $E$ wird als Summe aus kinetischer Energie $E_k$ und Ruhemasseenergie $m_0 c^2$ ausgedrückt:
$$ E = E_k + m_0 c^2 = eV + m_0 c^2 $$

Andererseits lautet die relativistische Beziehung zwischen Energie und Impuls $p$:
$$ E^2 = (pc)^2 + (m_0 c^2)^2 $$

Eliminiert man die Energie $E$ aus diesen beiden Gleichungen und löst nach dem Impuls $p$ auf:
$$ (eV + m_0 c^2)^2 = (pc)^2 + (m_0 c^2)^2 $$
$$ (eV)^2 + 2eV m_0 c^2 + (m_0 c^2)^2 = (pc)^2 + (m_0 c^2)^2 $$
$$ (pc)^2 = (eV)^2 + 2eV m_0 c^2 $$
$$ p = \frac{1}{c} \sqrt{(eV)^2 + 2eV m_0 c^2} = \sqrt{2m_0 eV \left(1 + \frac{eV}{2m_0 c^2}\right)} $$

Setzt man diesen relativistischen Impuls $p$ in die de-Broglie-Gleichung $\lambda = \frac{h}{p}$ ein, erhält man die Formel für die Elektronenwellenlänge mit relativistischer Korrektur:
$$ \lambda = \frac{h}{\sqrt{2m_0 eV \left(1 + \frac{eV}{2m_0 c^2}\right)}} $$

Setzt man die jeweiligen physikalischen Konstanten (Planck-Konstante $h \approx 6.626 \times 10^{-34} \text{ J s}$, Elektronenruhemasse $m_0 \approx 9.109 \times 10^{-31} \text{ kg}$, Elementarladung $e \approx 1.602 \times 10^{-19} \text{ C}$, Lichtgeschwindigkeit $c \approx 2.998 \times 10^8 \text{ m/s}$) ein und vereinfacht, so kann die Wellenlänge $\lambda$ [nm] in Bezug auf die Beschleunigungsspannung $V$ [Volt] näherungsweise wie folgt berechnet werden:

$$ \lambda \approx \frac{1.226}{\sqrt{V \left(1 + 0.978 \times 10^{-6} V\right)}} \text{ [nm]} $$

Eine Elektronenwellenlänge, die deutlich unter typischen Atomabständen liegt, bildet die Grundlage hochauflösender Abbildung, bedeutet aber nicht, dass Atome dadurch automatisch aufgelöst oder sichtbar werden. Praktische Auflösung und Bilddeutung hängen auch von Linsenfehlern, Probendicke und -stabilität, Strahlenschäden, Detektor und Aufnahmemodus ab.


## Kapitel 2: Elektronenquellen und Elektronenkanonen

Bei Elektronenmikroskopen, die eine ultrahohe Auflösung erreichen, ist es von entscheidender Bedeutung, "wie hell, wie monochromatisch in der Wellenlänge und wie fein gebündelt ein Elektronenstrahl erzeugt werden kann". Bei der Bewertung der Leistung einer Elektronenstrahlquelle (Lichtquelle) sind die folgenden drei physikalischen Kennzahlen äußerst wichtig:

1. **Helligkeit (Richtstrahlwert, $\beta$)**
Der Richtstrahlwert ist definiert als Stromdichte pro Flächeneinheit und pro Raumwinkeleinheit. Beim Fokussieren des Strahls mit einem Linsensystem ist der Richtstrahlwert gemäß dem Satz von Liouville (Erhaltung des Phasenraumvolumens) eine in idealen Linsensystemen erhaltene Invariante.
$$ \beta = \frac{I}{\pi r^2 \cdot \pi \alpha^2} = \frac{J}{\pi \alpha^2} $$
(Hierbei ist $I$ der Strahlstrom, $r$ der effektive Radius der Lichtquelle, $\alpha$ der halbe Öffnungswinkel des Strahls und $J$ die Stromdichte.)
Da es bei hochauflösenden MINT- oder REM-Verfahren erforderlich ist, mit einer winzigen Sonde ($r$ ist extrem klein) eine ausreichende Signalmenge (großes $I$) zu erhalten, wirkt sich der Richtstrahlwert der Lichtquelle direkt auf die Leistung aus.

2. **Energiebreite (Energy spread, $\Delta E$)**
Die von einer Elektronenkanone emittierten Elektronen besitzen keine einzelne Energie, sondern weisen aufgrund thermischer Energie und des Tunneleffekts eine Energieverteilung auf. Wenn diese Streuung $\Delta E$ groß ist, verursacht dies die chromatische Aberration der später besprochenen elektromagnetischen Linsen und verschlechtert die Auflösung erheblich.

3. **Räumliche Kohärenz (Spatial coherence)**
Je kleiner die Größe der Lichtquelle, desto höher ist die räumliche Kohärenz. Um bei hochauflösenden TEM (HRTEM) oder der Elektronenholographie klare Interferenzstreifen von Elektronenwellen zu erzeugen, ist eine Elektronenstrahlquelle mit hoher räumlicher Kohärenz (ähnlich einer Punktquelle) unerlässlich.

Der Mechanismus der "Elektronenkanone", die Elektronen in das Vakuum emittiert, lässt sich im Wesentlichen in zwei Typen unterteilen: "thermische Emission" und "Feldemission", je nachdem, wie die Elektronen die Potenzialbarriere der Austrittsarbeit des Materials überwinden.

### 2.1 Die Grenzen der thermischen Emission (Thermionic Emission)
Wenn ein Material auf hohe Temperaturen erhitzt wird, erhalten die Elektronen nahe dem Fermi-Niveau eine hohe thermische Energie $kT$ ($k$ ist die Boltzmann-Konstante, $T$ ist die absolute Temperatur). Wenn diese Energie die Austrittsarbeit (Work function, $\Phi$) des Materials übersteigt, können die Elektronen in das Vakuum entweichen. Dies wird als Richardson-Dushman-Effekt bezeichnet, und die emittierte Stromdichte $J$ wird durch die folgende Gleichung beschrieben:

$$ J = A T^2 \exp\left( -\frac{\Phi}{kT} \right) $$
Hierbei ist $A$ die Richardson-Konstante (etwa $1.2 \times 10^6 \text{ A/m}^2\text{K}^2$).

In frühen Elektronenmikroskopen wurden haarnadelförmige Filamente aus Wolfram (W) verwendet. Wolfram hat einen hohen Schmelzpunkt (ca. 3400 K) und wird typischerweise auf etwa 2800 K erhitzt. Da die Austrittsarbeit jedoch mit ca. 4,5 eV hoch ist, sind extrem hohe Temperaturen erforderlich, um genügend Strom zu erhalten. Folglich wird die Streuung der thermischen Energie der Elektronen direkt zur Energiebreite des Elektronenstrahls, die eine große Breite von etwa 1,5 bis 3,0 eV aufweist.
Dieses Problem wurde durch Lanthanhexaborid (LaB6)-Einkristalle verbessert. LaB6 hat eine sehr niedrige Austrittsarbeit von ca. 2,4 eV, wodurch es einen Richtstrahlwert erreichen kann, der mehr als 10-mal höher als der von Wolfram ist ($10^6 \text{ A/cm}^2\cdot\text{sr}$), und zwar bei einer niedrigeren Temperatur (ca. 1800 K). Dennoch ist der Crossover-Durchmesser (virtuelle Lichtquellengröße) des thermischen Emissionstyps naturgemäß mit mehreren Dutzend $\mu\text{m}$ groß, und die räumliche Kohärenz ist gering, was für die Bildgebung im Nanomaßstab unzureichend ist.

### 2.2 Der quantenmechanische Durchbruch von Feldemissionskanonen (Field Emission Gun: FEG)
Es war die Feldemissions-Elektronenkanone (FEG), die den quantenmechanischen Tunneleffekt nutzt, die Helligkeit, Energiemonochromatizität und räumliche Kohärenz drastisch verbesserte.
Eine extrem scharfe Spitze eines Wolfram-Einkristalls mit einem Krümmungsradius von einigen nm bis einigen Dutzend nm wird auf einem stark negativen Potenzial gegenüber der Anode gehalten, und es wird ein starkes elektrisches Feld (in der Größenordnung von $10^9 \text{ V/m}$) angelegt. Dadurch wird die Potenzialbarriere an der Oberfläche extrem dünn, und Elektronen werden durch den quantenmechanischen Tunneleffekt direkt in das Vakuum emittiert, ohne thermische Energie zu benötigen. Dies wird als Fowler-Nordheim-Effekt bezeichnet.

Es gibt hauptsächlich zwei Arten der Feldemission:

**① Kalte Feldemission (Cold FEG, C-FEG)**
Die Elektronen werden ausschließlich durch ein starkes elektrisches Feld extrahiert, während die Spitze auf Raumtemperatur gehalten wird. Da die Energie der Elektronen auf einen sehr schmalen Bereich um das Fermi-Niveau begrenzt ist, ist die Energiebreite erstaunlich schmal (ca. 0,25 bis 0,3 eV), was den Einfluss chromatischer Aberration minimiert. Da zudem die Größe der Lichtquelle mit wenigen nm extrem klein ist, zeichnet sie sich durch eine ultrahohe Helligkeit (über $10^8 \text{ A/cm}^2\cdot\text{sr}$) und eine extrem hohe räumliche Kohärenz aus. Dank dieser Eigenschaften eignet sie sich ideal für die Elektronenholographie und hochauflösende MINT-Verfahren mit winzigen Sonden. Wenn jedoch Restgasmoleküle an der Spitze adsorbieren, ändert sich die Austrittsarbeit, und der Emissionsstrom wird instabil, weshalb ein Ultrahochvakuum (im Bereich von $10^{-9}$ Pa) und regelmäßiges "Flashing" (Oberflächenreinigung durch kurzzeitiges Erhitzen) erforderlich sind.

**② Schottky-Typ (Schottky FEG, Thermische Feldemission)**
Durch Beschichtung der Oberfläche der Wolfram(100)-Einkristallspitze mit Zirkoniumoxid (ZrO2) wird die Austrittsarbeit drastisch gesenkt (auf ca. 2,7 eV). Die Spitze wird dann auf ca. 1800 K erhitzt, und gleichzeitig wird ein starkes elektrisches Feld angelegt, um Elektronen zu extrahieren. Streng genommen handelt es sich hierbei nicht um den Tunneleffekt, sondern um eine Erweiterung der thermischen Emission unter Nutzung des "Schottky-Effekts", bei dem das elektrische Feld die scheinbare Austrittsarbeit senkt.
Obwohl die Energiebreite etwas breiter ist als bei C-FEG (ca. 0,7 eV), ist die Spitze ständig erhitzt, was die Adsorption von Restgas verhindert und den Emissionsstrom über lange Zeiträume extrem stabil macht. Da der Gesamtstrom, der auf einmal emittiert werden kann, groß ist, wird diese Art weltweit als primäre Lichtquelle für Analysefunktionen wie EDS (Energiedispersive Röntgenspektroskopie) und EELS (Elektronenenergieverlustspektroskopie) sowie für hochauflösende REM/TEM-Geräte eingesetzt.


## Kapitel 3: Elektromagnetische Linsen und Aberrationen

Genauso wie Licht durch Glaslinsen gebrochen wird, übernimmt die "elektromagnetische Linse" die Rolle, Elektronenstrahlen zu biegen und zu fokussieren. In der Elektronenoptik gibt es elektrostatische Linsen, die elektrische Felder verwenden, und magnetische Linsen, die Magnetfelder nutzen. Für die Objektiv- und Kondensorlinsen von Elektronenmikroskopen werden hauptsächlich magnetische Linsen eingesetzt, da diese weniger Aberrationen und eine extrem starke Fokussierungskraft (kurze Brennweite) aufweisen.

### 3.1 Lorentzkraft und Brennweite
Die Grundstruktur einer magnetischen Linse ist eine Spule (Solenoid) aus Kupferdraht, die von einem weichmagnetischen Material (Polschuh) wie reinem Eisen umhüllt ist. Die Polschuhe weisen in der Nähe der optischen Achse einen Spalt von wenigen Millimetern auf, und wenn Gleichstrom durch die Spule fließt, bildet sich entlang der optischen Achse (Z-Achse) ein starkes axialsymmetrisches Streumagnetfeld $B_z$. In den besten Objektivlinsen konzentriert sich ein intensives Magnetfeld von 2 bis 3 Tesla im Spalt.

Wenn ein Elektron (Ladung $-e$, Geschwindigkeit $\mathbf{v}$) in dieses Magnetfeld $\mathbf{B}$ eintritt, erfährt es gemäß der Fleming'schen Linke-Hand-Regel eine Lorentz-Kraft $\mathbf{F} = -e(\mathbf{v} \times \mathbf{B})$.
Ein Elektron, das in einem kleinen Winkel zur optischen Achse eintritt, hat eine Geschwindigkeitskomponente $v_z$ in Richtung der optischen Achse und eine radiale Geschwindigkeitskomponente $v_r$.
1. In der Nähe des Linseneingangs wechselwirken die radiale Geschwindigkeit des Elektrons $v_r$ und das radiale Streumagnetfeld $B_r$, wodurch eine Kraft in azimutaler Richtung ($\theta$-Richtung) entsteht. Folglich beginnt das Elektron sich spiralförmig um die optische Achse zu drehen (Drehgeschwindigkeit $v_\theta$).
2. Anschließend wechselwirken diese Drehgeschwindigkeit $v_\theta$ und das starke axiale Magnetfeld $B_z$ im Zentrum der Linse, wodurch eine Zentripetalkraft (Fokussierungskraft) $F_r = -e v_\theta B_z$ entsteht, die das Elektron kontinuierlich zur optischen Achse zurückzieht.

Durch Lösen der Bewegungsgleichung unter der paraxialen Näherung (die annimmt, dass die Elektronenbahn nah an der optischen Achse liegt), lässt sich die Brennweite $f$ einer dünnen Linse wie folgt ableiten:

$$ \frac{1}{f} = \frac{e}{8m_0 V_r} \int_{-\infty}^{\infty} B_z^2(z) dz $$

Hierbei ist $V_r$ die Beschleunigungsspannung mit relativistischer Korrektur ($V_r = V(1 + \frac{eV}{2m_0 c^2})$).
Diese Formel führt zu einer äußerst wichtigen physikalischen Konsequenz. Da das Magnetfeld $B_z$ im Integral quadriert wird, ist der Integralwert immer positiv, selbst wenn man die Stromrichtung in der Spule umkehrt und so die Richtung des Magnetfeldes ändert. Das bedeutet, dass eine axialsymmetrische elektromagnetische Linse prinzipiell "nur als Konvexlinse (Sammellinse)" fungieren kann. Es ist grundlegend unmöglich, eine Konkavlinse (Zerstreuungslinse) wie in der Optik herzustellen.

### 3.2 Sphärische und chromatische Aberration
Wie optische Linsen können auch elektromagnetische Linsen keine ideale Punktabbildung erreichen und weisen immer "Aberrationen" auf. Zu den wichtigsten Aberrationen gehören:

**Sphärische Aberration (Spherical Aberration, $C_s$)**
Dieses Phänomen tritt auf, wenn Elektronen, die weit von der optischen Achse entfernt in die Linse eintreten (Elektronen mit großen Eintrittswinkeln), stärker gebogen werden als Elektronen nahe der optischen Achse, und so vor dem idealen Brennpunkt fokussiert werden. Der Radius des Unschärfekreises in der Fokusebene, $\Delta r_s$, nimmt rapide proportional zur dritten Potenz des Eintrittswinkels $\alpha$ zu:
$$ \Delta r_s = C_s \alpha^3 $$
Der sphärische Aberrationskoeffizient $C_s$ hat in der Regel einen Wert, der mit der Brennweite $f$ der Linse vergleichbar ist (einige Millimeter). Um die Auflösung durch kürzere Wellenlängen zu erhöhen, muss der Öffnungswinkel $\alpha$ vergrößert werden. Jedoch steht man vor dem Dilemma, dass eine Erhöhung von $\alpha$ zu einem explosiven Anstieg der sphärischen Aberration führt.

**Chromatische Aberration (Chromatic Aberration, $C_c$)**
Wie im vorherigen Kapitel beschrieben, führen Variationen in der Energie der Elektronenstrahlquelle $\Delta E$, Schwankungen der Beschleunigungsspannung $\Delta V$ und Schwankungen des Linsenstroms $\Delta I$ zu einer Streuung im Impuls (Wellenlänge) der Elektronen. Langsamere Elektronen (mit niedrigerer Energie) werden stärker gebogen, während schnellere Elektronen schwächer gebogen werden, was zu Variationen in der Brennweite führt.
$$ \Delta r_c = C_c \alpha \sqrt{\left(\frac{\Delta V}{V}\right)^2 + \left(\frac{2\Delta I}{I}\right)^2 + \left(\frac{\Delta E}{E}\right)^2} $$

### 3.3 Scherzers Theorem und sein Geltungsbereich

Scherzers Theorem gilt für statische, rotationssymmetrische Elektronenlinsen ohne Raumladung: Unter diesen Bedingungen sind ihre sphärischen und chromatischen Aberrationskoeffizienten positiv. Das Theorem beschreibt diese Linsenklasse; es schließt eine Kompensation durch Multipolfelder und zusätzliche Symmetrien nicht aus. Korrektoren können Aberrationen im Gesamtsystem kompensieren, während Quelle, Ausrichtung, Probe und Detektor die praktische Auflösung weiterhin beeinflussen.

## Kapitel 4: Funktionsprinzip des Rasterelektronenmikroskops (REM) und Oberflächenbeobachtung

Elektronenmikroskope werden grob in zwei Arten unterteilt: REM (Rasterelektronenmikroskope), die die Oberflächenstruktur von Materialien beobachten, und TEM (Transmissionselektronenmikroskope), die das Innere von Materialien durchleuchten. Hier erklären wir zunächst die Physik und Mechanismen der Informationsextraktion des REM, das am weitesten verbreitet ist – von der Materialwissenschaft über die Biologie bis zur Halbleiterindustrie.

Das Bildungsprinzip des REM besteht darin, einen extrem fein gebündelten Elektronenstrahl (Sondendurchmesser: wenige nm bis einige zehn nm) zweidimensional (in X-Y-Richtung) über die Probenoberfläche zu rastern (scannen). Dabei werden verschiedene Signale detektiert, die aus der Wechselwirkung zwischen Elektronen und Materie entstehen, und ihre Intensität wird mit der Helligkeit der entsprechenden Pixel auf einem Display synchronisiert, um ein Bild zu erzeugen. Die "Vergrößerung $M$" des REM wird ausschließlich durch das Verhältnis der Scanbreite auf dem Display $W_d$ zur tatsächlichen Scanbreite des Elektronenstrahls auf der Probe $W_s$ bestimmt ($M = W_d / W_s$). Dies ist konzeptionell fundamental verschieden vom TEM, bei dem ein reales Bild durch eine Linse vergrößert wird.

### 4.1 Wechselwirkungsvolumen zwischen Elektronen und Materie (Interaction Volume)
Wenn beschleunigte Primärelektronen (wenige kV bis ca. 30 kV) auf eine feste Probe treffen, durchlaufen sie unzählige Kollisionen (elastische und inelastische Streuung) mit den Kernen und Elektronen der Probenatome. Dabei diffundieren sie tiefer in das Innere, während sie allmählich Energie verlieren. Dieser tropfenförmige (teardrop) Bereich, in dem sich die Elektronen ausbreiten, wird als "Wechselwirkungsvolumen" bezeichnet. Tiefe und Ausdehnung dieses Volumens nehmen mit höherer Beschleunigungsspannung und geringerer Probendichte zu und können bis zu mehrere $\mu\text{m}$ erreichen.
Dabei werden Signale unterschiedlicher Art aus unterschiedlichen Tiefen emittiert.

### 4.2 Sekundärelektronen (Secondary Electrons: SE) und Topographiekontrast
Wenn Primärelektronen inelastisch an den Valenz- oder freien Elektronen der Probenatome streuen, Energie übertragen und diese Elektronen nach außen schleudern, werden die herausgeschleuderten Elektronen als Sekundärelektronen bezeichnet. Diese Elektronen haben eine extrem niedrige Energie (meist unter 50 eV) und werden, wenn sie tief in der Probe entstehen, wieder absorbiert, bevor sie die Oberfläche erreichen. Daher können nur Sekundärelektronen, die in einer sehr flachen Schicht der Probenoberfläche (ca. 1 bis 10 nm tief) entstehen, in das Vakuum entweichen.
Die Emissionsrate der Sekundärelektronen hängt stark vom Neigungswinkel $\theta$ der Probenoberfläche relativ zum einfallenden Strahl ab und steigt ungefähr proportional zu $\sec \theta$. Insbesondere an Kanten oder Hängen bildet sich das Wechselwirkungsvolumen sehr nah an der Oberfläche, wodurch die Austrittswahrscheinlichkeit sprunghaft ansteigt (Kanteneffekt). Dies erzeugt den für das REM charakteristischen dreidimensionalen und intuitiven topographischen Kontrast der Oberflächenunebenheiten, als würde die Probe "schräg beleuchtet, sodass Schatten entstehen".

### 4.3 Rückstreuelektronen (Backscattered Electrons: BSE) und Materialkontrast
Primärelektronen, die durch das starke Coulombfeld der Atomkerne elastisch (rückwärts) gestreut werden und fast ohne Energieverlust aus der Probe zurückprallen, werden als Rückstreuelektronen bezeichnet. Ihre Entstehungstiefe reicht von einigen zehn nm bis zu mehreren $\mu\text{m}$.
Wie aus dem Streuquerschnitt der quantenmechanischen Rutherford-Streuung abgeleitet werden kann, steigt der Emissionskoeffizient $\eta$ der Rückstreuelektronen monoton und stark abhängig von der Ordnungszahl $Z$ der Probe an. Das bedeutet, dass Bereiche mit schweren Elementen (wie Gold oder Blei) große Mengen an BSE reflektieren, während Bereiche mit leichten Elementen (wie Kohlenstoff oder Aluminium) weniger reflektieren. Dementsprechend erscheinen bei der Betrachtung eines BSE-Bildes Regionen aus schweren Elementen hell und Regionen aus leichten Elementen dunkel, wodurch der "Materialkontrast (Z-Kontrast)" der Probenoberfläche deutlich visualisiert wird.

### 4.4 Charakteristische Röntgenstrahlung und Element-Mapping mittels EDS-Analyse
Wenn Primärelektronen innere Schalenelektronen (z. B. der K-Schale) von Atomen herausschlagen und so Leerstellen erzeugen, gerät das Atom in einen angeregten Zustand. Um diesen instabilen Zustand zu beenden, springen Elektronen aus äußeren Schalen (L- oder M-Schale) in die Leerstellen. Dabei wird die Energiedifferenz der beiden Orbitale als elektromagnetische Strahlung (Röntgenstrahlung) abgegeben. Da diese Energie (oder Wellenlänge) der Röntgenstrahlung für jedes Element einen spezifischen Wert hat, wird sie als "charakteristische Röntgenstrahlung" bezeichnet.
Durch Detektion und Spektroskopie dieser Röntgenstrahlen mit einem energiedispersiven Röntgenspektrometer (EDS: Energy Dispersive X-ray Spectrometer) lassen sich vorhandene Elemente identifizieren. Mit geeigneten Standards, Kalibrierungen und Modellen können auch Konzentrationen geschätzt werden. Elementkarten aus dem Raster hängen in ihrer räumlichen Auflösung vom Wechselwirkungsvolumen und den Messbedingungen ab.


## Kapitel 5: Bildentstehung und Kontrast in TEM und STEM

Das REM nutzt vor allem Signale von der Probenoberfläche, während das TEM Elektronen verwendet, die eine dünne Probe durchdringen und an ihr gestreut werden. Die geeignete TEM-Probendicke hängt von Material, Beschleunigungsspannung und Untersuchungsziel ab; sie ist nicht pauschal auf wenige zehn Nanometer festgelegt. FIB- und Ionenätzen sind Beispiele für Präparationsverfahren.

### 5.1 Abbildungsmechanismus: Hellfeld- und Dunkelfeldbilder
Im TEM wird der durch die Probe transmittierte Elektronenstrahl zunächst durch die Objektivlinse in ihrer hinteren Brennebene (Back Focal Plane) in ein Beugungsmuster (räumliche Fourier-Transformationsbild) geformt. Danach rekombiniert er in der Bildebene zu einem vergrößerten Bild (inverse Fourier-Transformation).
Fügt man in die hintere Brennebene eine "Objektivblende" ein und wählt nur spezifische Elektronenstrahlen zur Abbildung aus, lässt sich ein starker Kontrast basierend auf Beugungsphänomenen erzeugen.

- **Hellfeldbild (Bright Field Image: BF-Bild)**
Mit der Blende wird nur die direkt transmittierte Welle (die 0-te Ordnung), die nicht gebeugt wurde, zur Bildgebung ausgewählt. Bereiche der Probe, die dick sind, aus schweren Elementen mit starker Streuung bestehen oder Gitterebenen aufweisen, die die Bragg-Bedingung erfüllen und den Elektronenstrahl stark beugen, erscheinen "dunkel", da die Intensität der transmittierten Welle verringert wird. Dies wird als Amplituden- oder Beugungskontrast bezeichnet.

- **Dunkelfeldbild (Dark Field Image: DF-Bild)**
Der geradeaus gehende Strahl wird blockiert, und es wird nur eine spezifische gebeugte Welle (eine Welle, die an einer bestimmten Kristallebene reflektiert wurde) zur Bildgebung ausgewählt. Nur die spezifischen Kristallkörner oder Präzipitate, die diese gebeugte Welle erzeugen, leuchten "hell" vor dem dunklen Hintergrund auf. Dies ist eine äußerst leistungsstarke Methode, um mikroskopische Defekte oder Verzerrungsfelder zu lokalisieren.

### 5.1 Hellfeld- und Dunkelfeldbilder

Im TEM bildet das Objektiv in seiner hinteren Brennebene ein Beugungsmuster und in der Bildebene ein vergrößertes Bild. Im Hellfeld wählt die Objektivblende vor allem den transmittierten Strahl aus; der Kontrast hängt unter anderem von Probendicke, Zusammensetzung und Beugungsbedingungen ab. Im Dunkelfeld wird ein gebeugter Strahl ausgewählt. Bereiche, die diese Beugungsbedingung erfüllen, können hell erscheinen; der Hintergrund ist nicht zwingend vollständig schwarz.

### 5.2 Hochauflösendes TEM (HRTEM) und die Mathematik der Kontrastübertragungsfunktion (CTF)
HRTEM kann unter geeigneten Bedingungen Information auf Gitterebene übertragen; ein Bild ist nicht automatisch eine direkte Karte der Atompositionen. Hier passieren die transmittierte Welle und viele gebeugte Wellen gleichzeitig die Blende und interferieren in der Bildebene miteinander.
Eine Elektronenwelle, die eine dünne Probe durchdringt, erfährt eine Phasenverschiebung durch die atomaren Potenziale (Näherung des schwachen Phasenobjekts). Elektronendetektoren und das menschliche Auge können jedoch nur die "Intensität (Quadrat der Amplitude)" der Welle wahrnehmen; geringfügige Phasenänderungen werden nicht direkt als Kontrast sichtbar (Phasenproblem).

Um dies zu lösen, bedarf es einer exquisiten Kombination aus der sphärischen Aberration $C_s$ der Objektivlinse und einem absichtlichen Defokus $\Delta f$. Linsenaberration und Defokus verursachen künstlich eine Phasenverschiebung $\chi(k)$ in Abhängigkeit von der Raumfrequenz $k$ der Elektronenwelle (der Kehrwert der räumlichen Wellenlänge, $k = 1/d$). Die mathematische Formel, die diese Phasenmodulation beschreibt, ist die "Kontrastübertragungsfunktion (Contrast Transfer Function: CTF)".

Die Phasenverschiebungsfunktion $\chi(k)$ der CTF ist exakt wie folgt gegeben:
$$ \chi(k) = \pi \Delta f \lambda k^2 + \frac{1}{2} \pi C_s \lambda^3 k^4 $$

Der Kontrastanteil der Bildintensität aufgrund der Interferenz zwischen transmittierten und gestreuten Wellen ist proportional zur Sinuskomponente dieser Phasenverschiebung, $\sin(\chi(k))$. Das bedeutet, dass im Raumfrequenzband, in dem $\sin(\chi(k)) \approx \pm 1$ ist, Phasenverschiebungen in Amplitudenverschiebungen umgewandelt werden, wodurch ein hoher Kontrast entsteht.
Die Vorzeichen für den Defokus $\Delta f$ und die sphärische Aberration $C_s$ können entgegengesetzt gesetzt werden (z. B. ein Unterfokus $\Delta f < 0$ für $C_s > 0$). Es gibt eine optimale Defokusbedingung, bei der die CTF eine konstante Phasenverschiebung ($\sin(\chi(k)) \approx -1$) über ein breites Raumfrequenzband beibehält. Dies wird als "Scherzer-Defokus" bezeichnet und ist wie folgt gegeben:

$$ \Delta f_S = -1.2 \sqrt{C_s \lambda} $$

Diese Näherung ist ein Richtwert für ein unkorrigiertes Objektiv und eine schwache Phasenprobe. Gitterfransen entsprechen nicht immer direkt den Atompositionen; die Deutung hängt von Probendicke, Fokus und Restaberrationen ab. Die Punktauflösung (Scherzer-Auflösung) unter diesen Bedingungen ist $d = 0.66 C_s^{1/4} \lambda^{3/4}$.

### 5.3 Rastertransmissionselektronenmikroskop (STEM) und Z-Kontrast mit HAADF
Bei der STEM wird eine dünne Probe mit einer fokussierten Elektronensonde abgerastert; durchgelassene und gestreute Elektronen bilden das Signal. HAADF erfasst hochwinklig gestreute Elektronen innerhalb des Winkelbereichs des Ringdetektors. Hochwinklige elastische und thermisch diffuse Streuung tragen zum Signal bei; die Intensität hängt unter den jeweiligen Bedingungen ungefähr wie $Z^{1.5}$ bis $Z^2$ ab. Das Bild ist kein reiner Z-Kontrast: Probendicke, Kristallorientierung, Strahlführung und Detektorwinkel beeinflussen es ebenfalls. Für leichte Elemente ist HAADF weniger empfindlich und weist Wasserstoff oder Lithium nicht zuverlässig allein nach; andere STEM-Modi oder Spektroskopie können erforderlich sein.

## Kapitel 6: Aberrationskorrektur und Kryo-EM

### 6.1 Korrektoren für sphärische Aberration

Scherzers Theorem betrifft statische, rotationssymmetrische Elektronenlinsen ohne Raumladung. Aberrationskorrektoren nutzen Multipolfelder und zusätzliche Symmetrien, um Aberrationen zu kompensieren. Die Bauweisen unterscheiden sich; manche Rose-Haider-Systeme verwenden zwei Hexapolstufen mit Transferoptiken. Die Felder werden so eingestellt, dass bestimmte Aberrationsterme reduziert werden; Restaberrationen und Justierung bleiben relevant.

Für einzelne aberrationskorrigierte TEM/STEM-Geräte wurden unter bestimmten Geräte-, Spannungs-, Proben- und Messbedingungen Werte nahe 0,04 nm berichtet. Das ist kein allgemeiner Wert. Die Interpretation hängt auch von Probendicke, Orientierung, Restaberrationen und Detektor ab. Wasserstoff oder Lithium lassen sich nicht allgemein allein aus HAADF-Bildern nachweisen.

### 6.2 Kryo-Elektronenmikroskopie (Cryo-EM) und 3D-Strukturanalyse von Biomolekülen
Die Kryo-Elektronenmikroskopie (Kryo-EM) ist eine wichtige Methode zur Bestimmung biologischer Makromolekülstrukturen. Für diesen glänzenden Erfolg wurde Jacques Dubochet, Joachim Frank und Richard Henderson 2017 der Nobelpreis für Chemie verliehen.

Biomoleküle wie Proteine und Nukleinsäuren funktionieren in wasserreicher Umgebung. Eine unfixierte Probe verliert im Hochvakuum des Elektronenmikroskops Wasser; der Elektronenstrahl verursacht zudem Strahlenschäden. Cryo-EM mit gefroren-hydratisierten Proben ermöglicht die Untersuchung bei niedriger Temperatur und im Vakuum, garantiert aber keinen vollständig nativen Zustand.

Forschungsarbeiten, darunter die von Dubochet und Kollegen, etablierten das schnelle Einfrieren wässriger biologischer Proben und ihre Abbildung in verglastem statt kristallinem Eis. Die Abkühlrate hängt von Probe, Trägerfilm und Gerät ab; ein einzelner Wert lässt sich nicht verallgemeinern. Tiefe Temperaturen können Bewegung und Schäden begrenzen, beseitigen Strahlenschäden aber nicht und erhalten nicht jede Struktur vollständig.

Bei der Einzelpartikelanalyse (Single-Particle Analysis, SPA) werden Bilder vieler Kopien eines Moleküls in unterschiedlichen Orientierungen klassifiziert und ausgerichtet. Anschließend werden sie rechnergestützt kombiniert, um eine dreidimensionale Struktur zu rekonstruieren. Methode und Algorithmen wurden über längere Zeit von vielen Forschenden entwickelt.

Cryo-EM-Strukturen mit etwa 1,5 Å sind hochauflösende Beispiele für bestimmte Proben, kein typisches Ergebnis. Cryo-EM ist der Röntgenkristallographie nicht pauschal überlegen; beide Methoden ergänzen einander. Verglastes Eis ermöglicht Beobachtungen unter Kryo- und Vakuumbedingungen, garantiert aber keinen vollständig nativen Zustand und verhindert Strahlenschäden nicht.

## Quellen

- [JEOL: SEM basics and signals](https://www.jeol.com/products/science/sem.php)
- [JEOL: TEM bright-field and dark-field images](https://www.jeol.com/words/emterms/20121023.072658.php)
- [JEOL: Scherzer focus and aberration-corrected TEM](https://www.jeol.com/words/emterms/20121023.040959.php)
- [Nellist et al.: HAADF-STEM Z dependence](https://www.nature.com/articles/s41598-018-30941-5)
- [Patwardhan et al. (2026): Single-particle cryo-EM](https://doi.org/10.1017/S0033583526100249)
- [EMDB: Electron Microscopy Data Bank](https://www.ebi.ac.uk/emdb/)

# Fazit: Elektronenmikroskopie und praktische Grenzen

Elektronenmikroskope nutzen Elektronenwellen und elektromagnetische Linsen, um Oberflächen, dünne Proben und biologische Partikel abzubilden. Ihre kurzen Wellenlängen ermöglichen die Übertragung feiner räumlicher Information; die praktische Auflösung hängt aber auch von Linsenaberrationen, Quelle, Probe, Strahlenschäden, Detektor und Datenverarbeitung ab. SEM, TEM, STEM und Kryo-EM liefern unterschiedliche Informationen, die entsprechend der Signalentstehung interpretiert werden müssen.

Ultraschnelle Elektronenmikroskopie, zeitaufgelöste Messungen und rechnergestützte Rekonstruktion entwickeln sich weiter. Ihre Zeitauflösung und die Bedeutung von „4D-EM“ unterscheiden sich je nach Methode; Aussagen über Atombewegungen müssen an ein konkretes Instrument, eine Probe und eine Messung gebunden sein.
