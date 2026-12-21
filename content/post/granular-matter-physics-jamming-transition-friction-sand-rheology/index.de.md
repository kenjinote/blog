---
title: "Ist Sand ein Festkörper oder eine Flüssigkeit? Die seltsame Physik der granularen Materie und der Jamming-Übergang"
date: 2026-10-14T01:00:00+09:00
slug: "granular-matter-physics-jamming-transition-friction-sand-rheology"
image: "eyecatch.jpg"
math: true
draft: false
categories:
  - "Wissenschaft"
  - "Physik"
tags:
  - "Granulare Materie"
  - "Jamming-Übergang"
  - "Kraftketten"
  - "Sanduhr"
  - "Dilatanz"
  - "Nichtlineare Physik"
---

Nimmt man eine Handvoll trockenen Sand am Strand auf, rinnen die feinen Körner wie Wasser geschmeidig durch die Finger. Häuft man denselben Sand jedoch zu einem Hügel auf und tritt darauf, trägt er das volle Körpergewicht eines Erwachsenen so starr wie eine massive Betonplatte. Schüttet man Sand in einen Trichter oder eine Sanduhr, fließt er wie eine Flüssigkeit – doch im Gegensatz zu Wasser, dessen Ausflussgeschwindigkeit mit sinkendem Füllstand abnimmt, rieselt die Sanduhr vom ersten bis zum letzten Korn mit absolut konstanter Rate. Schüttelt man einen Behälter mit gemischten Nüssen, sinken die schweren Paranüsse nicht etwa nach unten, sondern steigen wie von Geisterhand an die Oberfläche.

Sand, Getreide, Kaffeepulver, Schotter, pharmazeutische Pellets und der Regolith auf fernen Asteroiden – all diese gigantischen Ansammlungen makroskopischer, diskreter Partikel bezeichnet die Physik als <strong>granulare Materie (Granular Matter)</strong>.

Granulare Medien lassen sich in keinen der drei klassischen Aggregatzustände (fest, flüssig, gasförmig) sauber einordnen. Da die potenzielle Gravitationsenergie der einzelnen Körner um viele Billionen Male größer ist als die thermische Energie ($k_B T$), und da mechanische Energie durch Reibung und inelastische Stöße irreversibel dissipiert wird, handelt es sich um athermische Nichtgleichgewichtssysteme. Der Nobelpreisträger Pierre-Gilles de Gennes nannte granulare Materie treffend den „vierten Aggregatzustand“.

In dieser Abhandlung untersuchen wir die kontraintuitive Physik granularer Systeme: vom Janssen-Effekt über Kraftketten, Reynolds-Dilatanz, das Beverloo-Gesetz bis hin zum universellen Jamming-Übergang und der selbstorganisierten Kritizität.

---

## 1. Der vierte Aggregatzustand: Athermische Natur und Dissipation

### 1.1 Thermische Fluktuationen sind auf der Korngrößenskala vernachlässigbar

In der Thermodynamik molekularer Fluide und Kontinua wie Wasser und Luft ist die thermische Energie $k_B T$ proportional zur absoluten Temperatur $T$. Bei Raumtemperatur ($300\,\text{K}$) beträgt $k_B T$ etwa $4.14 \times 10^{-21}\,\text{J}$; $k_B$ ist die Boltzmann-Konstante. Diese Energie treibt die Brownsche Bewegung der Moleküle an und ermöglicht unter anderem Diffusion.

Betrachten wir ein gewöhnliches Quarzsandkorn mit dem Durchmesser $d = 1\,\text{mm}$ und der Dichte $\rho = 2.5 \times 10^3\,\text{kg/m}^3$. Seine Masse $m$ beträgt:
$$m = \frac{\pi}{6} \rho d^3 \approx \frac{3.1416}{6} \times (2500) \times (10^{-3})^3 \approx 1.31 \times 10^{-6}\,\text{kg} = 1.31\,\text{mg}$$

Die gravitative potenzielle Energie $\Delta E_g$, die nötig ist, um das Korn um eine Höhe gleich seinem Durchmesser ($h = 1\,\text{mm}$) anzuheben, beträgt:
$$\Delta E_g = m g h = (1.31 \times 10^{-6}\,\text{kg}) \times (9.8\,\text{m/s}^2) \times (10^{-3}\,\text{m}) \approx 1.28 \times 10^{-8}\,\text{J}$$

Das Verhältnis dieser Energie zur thermischen Energie lautet:
$$\frac{\Delta E_g}{k_B T} \approx \frac{1.28 \times 10^{-8}}{4.14 \times 10^{-21}} \approx 3.1 \times 10^{12}$$

Dieser Vergleich zeigt, dass thermische Fluktuationen bei etwa 1 mm großen Körnern für Umlagerungen auf der Korngrößenskala normalerweise vernachlässigbar sind. Das bedeutet nicht, dass die thermodynamische Temperatur oder jede als „effektive Temperatur“ bezeichnete Größe dem absoluten Nullpunkt entspricht. In angetriebenen Granulatsystemen kann eine Granulattemperatur beispielsweise Geschwindigkeitsfluktuationen beschreiben; ihre Bedeutung und ihr Wert hängen vom Zustand und von der Definition ab ([Baldassarri et al. (2005)](https://arxiv.org/abs/cond-mat/0501488); [Bi et al. (2015)](https://arxiv.org/abs/1404.1854)).

```mermaid
flowchart TD
    subgraph ThermodynamischerVergleich["Molekulare Systeme und granulare Materie"]
        Molekular["Molekulare Systeme (Wasser und Gase)<br>Thermische Energie k_B T ≫ Gravitation<br>Spontane Brownsche Bewegung und Entropie"]
        Granular["Granulare Materie (Sand und Körner)<br>Gravitation mgh ≫ k_B T (Verhältnis 10^12)<br>Thermische Umlagerung auf Korngröße vernachlässigbar"]
    end
    Molekular --> Gleichgewicht["Gleichgewichtsthermodynamik"]
    Granular --> Nichtgleichgewicht["Nichtgleichgewicht, Reibungsdissipation und metastabiles Verklemmen"]
```

### 1.2 Energiedissipation bei inelastischen Stößen

Bei Stößen trockener Körner wird häufig ein Teil der kinetischen Energie durch Reibung oder Kornverformung dissipiert. Ein vereinfachtes Stoßmodell beschreibt dies mit einem Rückprallkoeffizienten $e<1$. Dieser hängt jedoch vom Material und von den Stoßbedingungen ab; ein einzelner Wert gilt nicht für alle Systeme oder Stöße.

In einem granularen Gas ohne Energiezufuhr von außen nehmen die Geschwindigkeitsfluktuationen bei wiederholten Stößen ab. Unter bestimmten Bedingungen können sich Körner zu Clustern zusammenlagern; daraus folgt jedoch keine zwangsläufige Erstarrung in endlicher Zeit. Durch Vibration oder Scherung angetriebene Systeme können einen Nichtgleichgewichtszustand aufrechterhalten, wenn Energiezufuhr und Dissipation einander ausgleichen ([Experiment zur frei abkühlenden granularen Gasphase](https://arxiv.org/abs/0803.3567)).

---

## 2. Das Janssen-Modell: Spannungssättigung im Silo und Annahmen

### 2.1 Unterschied zum hydrostatischen Druck

In einer ruhenden Flüssigkeit der Dichte $\rho_f$ beträgt der Überdruck in der Tiefe $z$ $P(z)=\rho_f g z$. Granulares Material kann sich anders verhalten, weil Reibung an der zylindrischen Silowand einen Teil der Last trägt. Janssens Modell von 1895 ist eine Idealisierung der Sättigung der vertikalen Spannung im Silo.

### 2.2 Kräftegleichgewicht und Modellannahmen

Die Tiefe $z$ wird von der freien Oberfläche nach unten gemessen; der Siloradius ist $R$. Für Schüttdichte $\rho_b$, vertikale Spannung $\sigma_v$ und Wandschubspannung $\tau_w$ ergibt das Kräftegleichgewicht einer dünnen horizontalen Schicht
$$\frac{d\sigma_v}{dz}=\rho_b g-\frac{2}{R}\tau_w.$$
Das Janssen-Modell nimmt ausreichend mobilisierte Wandreibung, $\tau_w=\mu_w\sigma_h$, und ein konstantes Spannungsverhältnis $K=\sigma_h/\sigma_v$ an. Dabei sind $\mu_w$ der Wandreibungskoeffizient und $\sigma_h$ die horizontale Spannung. Dies sind Modellannahmen; Verhältnis und Reibungszustand können sich in realen Silos mit der Tiefe ändern.

Mit $\lambda=R/(2K\mu_w)$ und der Randbedingung $\sigma_v(0)=0$ an der freien Oberfläche folgt
$$\sigma_v(z)=\rho_b g\lambda\left(1-e^{-z/\lambda}\right).$$
Das Idealmodell sagt nahe der Oberfläche $\sigma_v\approx\rho_bgz$ und in großer Tiefe eine Annäherung an $\rho_b g\lambda$ voraus. Messwerte können von der einfachen Exponentialform abweichen (siehe diesen [Kommentar zu Janssens Originalarbeit](https://arxiv.org/abs/cond-mat/0511618)). Die Gleichung allein erklärt keine nahezu füllhöhenunabhängige Sanduhr-Austragsrate: Der Ausfluss hängt auch von Öffnungs- und Korngröße, Reibung und Fließzustand ab; der Bodendruck allein erklärt die beobachtete Rate nicht (siehe diese [Studie zum Sanduhrfluss](https://arxiv.org/abs/2104.08186)).
## 3. Kraftketten: ungleichmäßige Lastübertragung in granularen Materialien

### 3.1 Kraftnetzwerke in photoelastischen Experimenten

Kontaktkräfte in granularen Materialien verteilen sich nicht notwendigerweise gleichmäßig auf alle Körner. Experimente mit nahezu zweidimensionalen Packungen photoelastischer Partikel zeigen Lasten, die sich an einigen Kontakten in verzweigten, kettenartigen Netzwerken konzentrieren. Diese Muster heißen Kraftketten oder Kraftnetzwerke. Ihre Struktur hängt von Partikelanordnung, Reibung, Belastung und Beobachtungsskala ab; einzelne Kontaktkräfte sind nicht dasselbe wie das makroskopische Spannungsfeld.

### 3.2 Verteilung der Kontaktkräfte

Eine Kontaktkraft lässt sich als $f=F/\langle F\rangle$ normieren. In vielen ruhenden granularen Packungen wurde für große Kräfte ein annähernd exponentieller Verteilungsschwanz beobachtet. Der Bereich kleiner Kräfte und die genaue Verteilung hängen von Material, Packung, Reibung, Randbedingungen und Messverfahren ab. Form und Abklingrate sind daher keine universellen Konstanten für jedes Granulatsystem; schwache Kontakte tragen zudem nicht gar keine Last.

### 3.3 Neuordnung der Lastpfade

Ändern sich Belastung oder Randbedingungen, können sich Kontaktnetz und starke Kraftpfade neu ordnen. Lokale Kontaktänderungen können die Gesamtreaktion beeinflussen. Kraftketten sind jedoch keine einfachen schlanken Säulen mit einer universellen Knickregel, und die Bewegung eines festgelegten kleinen Kornanteils löst nicht zwangsläufig einen Kollaps aus. Bodenverflüssigung und Hangversagen hängen von mehreren Faktoren ab, darunter Porenwasserdruck, Dichte, Entwässerung und Kräfte zwischen den Körnern.

Beispiele für photoelastische Messungen und Kraftnetzwerkstatistik finden sich bei [Kollmer und Daniels (2017)](https://arxiv.org/abs/1703.09169). Die Unterscheidung zwischen Kornkräften und grob gemittelter Spannung behandeln [Goldenberg und Goldhirsch (2003)](https://arxiv.org/abs/cond-mat/0308603).
## 4. Reynolds-Dilatanz: Volumenänderung unter Scherung

### 4.1 Warum nasser Sand kurzzeitig hell und trocken wirken kann

Ein Schritt auf gesättigtem Sand nahe der Wasserlinie kann eine vorübergehend helle, trocken wirkende Stelle hinterlassen. Wenn sich dichter Sand unter Scherung ausdehnt, nimmt der Porenraum zu und der lokale Wasserdruck sinkt. Wasser strömt dann aus benachbartem gesättigtem Sand in die neu entstandenen Poren; bis es dort ankommt, kann die Oberfläche trocken aussehen. Setzen sich die Körner und kehrt Wasser zurück, ändert sich der Eindruck. Das bekannte Beispiel hängt von Sättigung und Entwässerungsbedingungen ab.

### 4.2 Dichte Packung unter Scherung

Partikel können sich nicht überlappen. Wird eine dichte, reibende Kornpackung geschert, können Körner über Nachbarn hinaufgleiten und dadurch das Packungsvolumen vergrößern. Das ist Reynolds-Dilatanz. Eine lockere Packung kann sich unter Scherung dagegen verdichten. Ob sich ein Material ausdehnt oder zusammenzieht, hängt von Anfangsdichte, Einspannungsdruck, Kornform und Spannungspfad ab.

### 4.3 Kritischer Zustand und Scherfestigkeit

Im kritischen Zustand der Bodenmechanik läuft die weitere Scherung bei konstantem Volumen und stabiler Spannung ab; die Dilatanzrate nähert sich null. Die Dichte in diesem Zustand hängt von Einspannungsdruck und Material ab. Dichte Sande können sich zu Beginn der Scherung ausdehnen und eine Spitzenscherfestigkeit erreichen. Die Beziehung zwischen Spannung und Dilatanz hängt jedoch von Material, Dichte, Spannungspfad und Stoffmodell ab und lässt sich nicht durch eine einzige allgemeingültige Gleichung beschreiben.

Zur vorübergehenden Austrocknung nassen Strandsands und zum Wettbewerb zwischen Dilatanz und strömungsbedingter Verdichtung siehe [Kabla und Senden (2009)](https://doi.org/10.1103/PhysRevLett.102.228301). Ein Beispiel für formabhängiges Scherverhalten bietet diese Studie zur [quasistatischen Rheologie](https://arxiv.org/abs/0805.0178).
## 5. Das Beverloo-Gesetz und der Ausfluss granularer Stoffe

Bei einer idealisierten Flüssigkeit, die durch eine kleine Öffnung abläuft, hängt die Austrittsgeschwindigkeit nach Torricelli, $v=\sqrt{2gH}$, von der Füllhöhe $H$ ab. Ein stationärer granularer Ausfluss durch eine ausreichend große Öffnung kann dagegen nur schwach von der Füllhöhe abhängen. Das bedeutet nicht, dass der Durchfluss unter allen Bedingungen vollkommen konstant ist: Partikeleigenschaften, Öffnungsform, Wandreibung, Packung und Übergangsvorgänge spielen ebenfalls eine Rolle.

Für den dreidimensionalen Ausfluss durch eine kreisförmige Öffnung beschreibt das Beverloo-Gesetz den beobachteten Massenstrom empirisch:

$$W = C \rho_b g^{1/2} (D - k d)^{5/2}$$

Dabei ist $W$ der Massenstrom, $\rho_b$ die Schüttdichte, $g$ die Erdbeschleunigung, $D$ der Öffnungsdurchmesser und $d$ ein repräsentativer Partikeldurchmesser. Die dimensionslosen Koeffizienten $C$ und $k$ hängen von Partikeln, Öffnung und Fließbedingungen ab; sie sind keine universellen Konstanten. Diese Form wird vor allem für hinreichend große kreisförmige Öffnungen ohne anhaltende Verstopfung verwendet. Für andere Öffnungsformen, etwa Schlitze, muss derselbe Exponent nicht gelten.

Die Skalierung $D^{5/2}$ ist damit vereinbar, dass eine wirksame Fläche von der Größenordnung $D^2$ mit einer charakteristischen Geschwindigkeit von der Größenordnung $\sqrt{gD}$ multipliziert wird, die sich aus Schwerkraft und Öffnungsmaßstab abschätzen lässt. Dieses dimensionsbasierte Argument begründet die Skalierung, beweist aber keinen eindeutigen mikroskopischen Fließmechanismus. Der Term $(D-kd)$ ist eine empirische Korrektur für endliche Partikelgröße. Der „leere Ring“ ist ein Anschauungsbild für diese Korrektur und setzt keine klar abgegrenzte tatsächlich leere Zone voraus ([Beverloo, Leniger und van de Velde (1961)](https://doi.org/10.1016/0009-2509(61)85030-6)).

Wird die Öffnung im Verhältnis zu den Partikeln klein, können vorübergehende oder dauerhafte Bögen entstehen und den Ausfluss blockieren. Die Verstopfungswahrscheinlichkeit hängt nicht allein vom Größenverhältnis ab, sondern auch von Partikelform und -reibung, Öffnungsgeometrie, Verformbarkeit und Erschütterungen. Daher gibt es keinen einzigen universellen kritischen Wert für $D/d$ ([Wang et al. (2021)](https://arxiv.org/abs/2102.00958)).

---
## 6. Jamming-Übergang: Modelle und Gültigkeitsbereich

Jamming bezeichnet, dass eine ungeordnete Teilchenanordnung ohne Kristallisation Spannung tragen und der Strömung widerstehen kann. Liu und Nagel schlugen ein konzeptionelles Phasendiagramm mit Dichte, Spannung und Temperatur als Achsen vor, um Jamming in Granulaten, Kolloiden, Schäumen und Emulsionen zu vergleichen. Das Diagramm ist ein Vergleichsrahmen; es belegt weder einen gemeinsamen Mechanismus noch denselben thermodynamischen Phasenübergang für alle Systeme. Sand bei Raumtemperatur als $T=0$ zu behandeln, ist eine athermale Modellgrenze, in der thermische Fluktuationen vernachlässigt werden ([Liu und Nagel (1998)](https://www.nature.com/articles/23819)).

„Punkt J“ bezeichnet eine Jamming-Grenze für abstoßende Teilchen im Grenzfall verschwindender Temperatur und äußerer Spannung. Bei dreidimensionalen, reibungsfreien und nahezu monodispersen Kugeln kann eine übliche Präparation eine Grenzpackungsdichte nahe $0{,}64$ ergeben. Der Wert hängt jedoch von Größenverteilung und Präparation ab; „random close packing“ (RCP) hat keine eindeutige universelle Definition. Bei reibenden Kugelpackungen ändern sich Jamming-Dichte und mittlere Kontaktzahl mit Reibung und Präparationsgeschichte; die Kontaktzahl ist nicht immer sechs ([O’Hern et al. (2003)](https://doi.org/10.1103/PhysRevE.68.011306); [Silbert (2010)](https://doi.org/10.1039/C001973A); [Kamien und Liu (2007)](https://arxiv.org/abs/cond-mat/0701343)).

Die Koordinationszahl $Z$ ist die mittlere Zahl der Kontakte pro Teilchen. An der idealen Jamming-Grenze reibungsfreier Kugeln ergibt die Zählung mechanischer Zwangsbedingungen im thermodynamischen Grenzfall den isostatischen Wert $Z_c=2D$, wobei $D$ die Raumdimension ist; in drei Dimensionen gilt $Z_c=6$. Das ist keine unverändert gültige Regel für jede reibende Packung oder jedes endliche System. Potenzgesetze für Kontaktzahl und elastische Moduli nahe dem Jamming hängen außerdem vom Wechselwirkungspotential, der Präparation und der Messgröße ab. Exponenten und Sprünge der Moduli sind daher nicht als universelle Konstanten darzustellen ([O’Hern et al. (2003)](https://doi.org/10.1103/PhysRevE.68.011306)).

---

## 7. Vibrationsbedingte Entmischung: der Paranuss-Effekt

In einem vibrierenden Gemisch können sich große Partikel oberhalb kleinerer sammeln. Dieses Entmischungsmuster heißt Paranuss-Effekt. Große oder schwere Partikel steigen jedoch nicht immer auf. Die Richtung hängt von Vibrationsstärke und -frequenz, Dichte, Form und Reibung der Partikel sowie der Behältergeometrie ab.

Vorgeschlagene Mechanismen sind das Einsickern kleiner Partikel in vibrationsbedingt geöffnete Zwischenräume, auftriebsähnliche Effekte durch Partikelbewegung und eine von Behälterwänden angetriebene Granularkonvektion. Sie können konkurrieren oder gemeinsam wirken; ihre Bedeutung hängt von den Bedingungen ab. Eine stets gemeinsame Wirkung zweier Mechanismen oder eine dauerhafte Festlegung großer Partikel an der Oberfläche ist nicht allgemein zu erwarten ([Knight et al. (1993)](https://doi.org/10.1103/PhysRevLett.70.3728)).

Unter bestimmten Bedingungen wandern große Partikel nach unten: der umgekehrte Paranuss-Effekt. Eine Änderung der Vibration kann die Entmischungsrichtung sogar bei derselben Mischung umkehren ([Huerta und Ruiz-Suárez (2003)](https://doi.org/10.1103/PhysRevLett.90.014302); [Ellenberger et al. (2006)](https://doi.org/10.1016/j.powtec.2006.03.012)).

---

## 8. Lawinen, Böschungswinkel und selbstorganisierte Kritikalität (SOC)

### 8.1 Neigung zwischen Ruhe und Fließen

Eine körnige Böschung kann durch Reibung und Verzahnung bis zu einer bestimmten Neigung ruhen und bei weiterer Neigung ins Rutschen geraten. Während der Bewegung kann sie bei einer kleineren Neigung wieder zum Stillstand kommen. Bezeichnungen und Messwerte für Start- und Stoppwinkel hängen unter anderem von Korngrößenverteilung, Feuchtigkeit, Behälter, Probenvorbereitung und Versuchsbedingungen ab. Es gibt daher keinen festen Winkelwert, der für jeden Sand gilt.

### 8.2 Das BTW-Sandhaufenmodell und selbstorganisierte Kritikalität

Das 1987 von Bak, Tang und Wiesenfeld vorgeschlagene Sandhaufenmodell ist ein bekanntes Gittermodell zur Untersuchung selbstorganisierter Kritikalität (SOC). Körner werden langsam auf ein Gitter gegeben. Überschreitet die lokale Höhe einen Schwellenwert, werden Körner auf benachbarte Plätze verteilt. Überschreitungen an weiteren Plätzen können eine Lawine auslösen. In Modellen mit Kornverlust am Rand wechseln sich langsame Zufuhr und Entspannung durch Lawinen ab.

Je nach Modellannahmen kann die Verteilung der Lawinengrößen einen Bereich mit Potenzgesetzverhalten zeigen. Exponenten und Verteilung hängen jedoch von Modell, Dimension und Randbedingungen ab. SOC ist kein allgemein bestätigtes Gesetz, das alle komplexen Phänomene wie Erdbeben oder Marktschwankungen erklärt. Die Einordnung eines realen Systems erfordert eigene Beobachtungen und Prüfungen. Zum ursprünglichen Modell siehe [Bak, Tang und Wiesenfeld (1987)](https://doi.org/10.1103/PhysRevLett.59.381).

## 9. Technische Anwendungen und Planetenerkundung

Granularmechanik ist für die Verarbeitung von Pulvern und Partikeln sowie für Erd- und Planetenwissenschaften relevant. Fließen, Entmischung, Verdichtung und Verstopfung hängen von Material, Anlagengeometrie, Feuchtigkeit und Betriebsbedingungen ab. Deshalb werden Experimente, numerische Modelle und Felddaten gemeinsam ausgewertet.

| Bereich | Beispiele für Probleme mit granularen Materialien |
|---|---|
| Pharmazeutische und chemische Verfahrenstechnik | Pulverfluss, Entmischung beim Mischen, Verdichtung und gleichmäßige Dosierung |
| Bauwesen und Gefahrenvorsorge | Bewegung und Ablagerung bei Murgängen, Hangrutschungen und Lawinen |
| Bau- und Werkstoffe | Korngrößenverteilung und Packung von Zuschlagstoffen sowie Fließen und Formen von Pulvern und Betonbestandteilen |
| Bergbau, Lagerung und Transport | Transport von Bruchmaterial, Austrag aus Silos und Trichtern sowie Brückenbildung und Verstopfung |
| Planetenwissenschaft | Regolithbewegung, Einschläge und Probenahme bei geringer Schwerkraft |

### 9.1 Der Asteroid Ryugu und die Regolithmechanik

Hayabusa2 setzte im Februar 2019 erstmals auf dem Asteroiden Ryugu auf und sammelte Oberflächenmaterial. Im April aktivierte die Mission den Small Carry-on Impactor (SCI), der einen künstlichen Krater erzeugte. Bei einer zweiten Landung im Juli wurde Material aus dem Untergrund gesammelt. Es handelte sich um getrennte Vorgänge ([JAXA: erste Landung](https://www.isas.jaxa.jp/en/topics/002051.html); [JAXA: künstlicher SCI-Krater](https://www.isas.jaxa.jp/en/topics/002146.html)).

Beobachtungen der Sonde zeigen eine von Felsblöcken bedeckte Oberfläche und eine hohe Porosität, was mit einem rubble-pile-artigen Aufbau vereinbar ist. Wegen der sehr schwachen Schwerkraft an der Oberfläche unterscheiden sich die relativen Beiträge von Gravitation, Kornkontakten, Stößen und Kohäsion von denen auf der Erde. Welche Kräfte überwiegen, hängt von Korngröße, Oberflächenzustand und Bewegung ab. Siehe [Watanabe et al. (2019)](https://doi.org/10.1126/science.aav8032) zur Form und inneren Struktur Ryugus sowie [Arakawa et al. (2020)](https://doi.org/10.1126/science.aaz1701) zum Einschlagsexperiment.

---

## 10. Fazit: Granulare Materialien reagieren je nach Zustand unterschiedlich

Im Ruhezustand trägt Sand Lasten über ein Netzwerk von Kontakten. Beim Fließen ordnen sich die Körner neu; bei starker Anregung stoßen sie wiederholt zusammen. Die Beschreibungen festkörperartig, flüssigkeitsartig und gasartig erfassen jeweils Aspekte des Verhaltens. Granulare Materie ist jedoch ein Nichtgleichgewichtssystem, dessen Reaktion sich mit den Bedingungen ändert.

Kornform und Packung, Reibung, unelastische Stöße und äußere Anregung spielen dabei eine Rolle. Um Sandhaufen, Silos oder Asteroidenoberflächen zu verstehen, müssen die jeweiligen Bedingungen bestimmt und Modelle mit Beobachtungen verglichen werden.
