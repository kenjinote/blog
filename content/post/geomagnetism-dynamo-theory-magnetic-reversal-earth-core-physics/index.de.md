---
title: "Warum ist die Erde ein riesiger Magnet? Erdmagnetismus, Umpolung und Dynamotheorie"
slug: "geomagnetism-dynamo-theory-magnetic-reversal-earth-core-physics"
date: 2026-10-14T01:00:00+09:00
image: "eyecatch.jpg"
description: "Hinter der schlichten Ausrichtung einer Kompassnadel nach Norden verbirgt sich eines der faszinierendsten Rätsel der Planetenphysik: Wie kann ein Himmelskörper ein globales Magnetfeld aufrechterhalten, dessen Inneres tausende Grad heißer ist als der Curie-Punkt jedes bekannten Dauermagneten? Von William Gilberts De Magnete über die Magnetohydrodynamik (MHD), den Alpha-Omega-Dynamozyklus und das Einfrieren magnetischer Feldlinien bis hin zu fossilen Umpolungen im Chibanium und dem schützenden Schild der Magnetosphäre gegen den Sonnenwind."
categories:
  - "Naturwissenschaften"
  - "Geophysik und Planetenforschung"
  - "Elektrodynamik und Hydrodynamik"
tags:
  - "Erdmagnetismus"
  - "Dynamotheorie"
  - "Magnetohydrodynamik"
  - "Magnetische Umpolung"
  - "Äußerer Erdkern"
  - "Chibanium"
  - "Magnetosphäre"
math: true
draft: false
---

Legen Sie einen gewöhnlichen Kompass auf Ihre flache Hand, so richtet sich die feine Nadel nach kurzem Pendeln ruhig und präzise nach Norden aus. Dieses Phänomen hat über Jahrhunderte Seefahrer über die Weltmeere geleitet und bildet bis heute das Fundament moderner Orientierungssysteme. Wir betrachten es als selbstverständlich: <strong>Die Erde ist ein gigantischer Magnet.</strong>

Doch betrachtet man diesen Umstand aus der Perspektive der Festkörperphysik, stößt man auf ein tiefes Paradoxon: <strong>Warum ist das Erdinnere überhaupt magnetisch?</strong>

Schulbücher zeigen die Erde manchmal mit einem riesigen Stabmagneten im Inneren. Tatsächlich steigt die Temperatur mit der Tiefe; nahe dem Erdzentrum wird sie auf etwa <strong>5.000 bis 6.000 °C (rund 5.300 bis 6.300 K)</strong> geschätzt und liegt damit in der Größenordnung der Sonnenoberfläche. ([NASA](https://science.nasa.gov/svs/a-guide-to-cosmic-temperatures/))

Alle ferromagnetischen Stoffe (wie Eisen, Nickel oder Kobalt) besitzen eine fundamentale thermische Obergrenze: die <strong>Curie-Temperatur ($T_C$)</strong>. Für reines Eisen liegt dieser Wert bei lediglich <strong>770 °C</strong>. Oberhalb dieser Schwelle zerstört die thermische Bewegung die parallele Ausrichtung der Elektronenspins vollständig; der Ferromagnetismus bricht schlagartig zusammen und geht in gewöhnlichen Paramagnetismus über. 

Das Hauptfeld entsteht durch den Geodynamo im flüssigen, elektrisch leitfähigen äußeren Kern. Magnetisierte Gesteine in der Lithosphäre tragen ebenfalls zu lokalen Anomalien bei; die Tiefe, bis zu der Gesteine magnetisiert bleiben, hängt von Wärmefluss und Mineralbestand ab.

Wie kann ein Planet ohne Dauermagneten seit über 3,5 Milliarden Jahren ein stabiles globales Magnetfeld aufrechterhalten? Und warum hat sich dieses Feld im Laufe der Erdgeschichte hunderte Male <strong>vollständig umgepolt</strong>?

```mermaid
flowchart TD
    subgraph GEODYNAMO_DE ["Physikalische Grundlagen des Geodynamos"]
        direction TB
        HEAT["Thermische Energiequellen im Kern\n- Akkretions- und Restwärme\n- Kristallisationswärme des festen Innenkerns\n- Chemische Entmischung und Auftrieb leichter Elemente"]
        
        OUTER_CORE["Flüssiger äußerer Erdkern\n- Tiefe: 2.900 bis 5.150 km\n- Geschmolzene Eisen-Nickel-Legierung\n- Hohe elektrische Leitfähigkeit σ ~ 10^6 S/m\n- Viskosität vergleichbar mit Wasser!"]
        
        ROTATION["Erdrotation & Corioliskraft\n- Bündelt Konvektionsströme in säulenartige Taylor-Wirbel\n- Verleiht dem Fluss starke Helizität (Schraubenbewegung)"]
        
        MHD_ENGINE["Magnetohydrodynamischer (MHD) Selbsterregungs-Zyklus\n- Induktionsgleichung: ∂B/∂t = ∇ × (u × B) + η ∇^2 B\n- ω-Effekt: Differenzielle Rotation dehnt poloidales Feld in toroidales Feld\n- α-Effekt: Helikale Wirbel verdrehen toroidales Feld und regenerieren den Dipol"]
        
        SHIELD["Kosmischer Schild: Die Magnetosphäre\n- Standoff-Grenze der Magnetopause bei ~10 Erdradien\n- Lorentzkraft lenkt Sonnenwind-Plasma ab\n- Van-Allen-Gürtel & Polarlichter"]

        HEAT --> OUTER_CORE
        OUTER_CORE --> ROTATION
        ROTATION --> MHD_ENGINE
        MHD_ENGINE --> SHIELD
    end
```

---

## 1. Das Ende des Dauermagneten: Gilbert und die Curie-Schwelle

Die wissenschaftliche Erforschung des Erdmagnetismus begann im Jahr 1600 mit dem Werk *De Magnete* des englischen Arztes <strong>William Gilbert</strong>. Anhand eines kugelförmigen Magnetit-Modells („Terrella“) stützte Gilbert die These, dass die Erde selbst wie ein großer Magnet wirkt.

Gilbert argumentierte, dass die Erde wie ein großer Magnet wirkt; seine Terrella-Analogie bestimmte jedoch weder den inneren Aufbau der Erde noch den Entstehungsmechanismus des Feldes. 1895 zeigte der französische Physiker <strong>Pierre Curie</strong>, dass oberhalb der Curie-Temperatur $T_C$ (770 °C bei Eisen) die spontane Magnetisierung verschwindet. Der flüssige äußere Kern ist Tausende Grad heiß und elektrisch leitfähig; dort erzeugt die Bewegung des Metalls das Hauptfeld durch den Geodynamo. Magnetisierte Gesteine der Lithosphäre tragen ebenfalls lokale Anteile zum beobachteten Feld bei.

---

## 2. Der flüssige Erdkern: Ein Ozean aus geschmolzenem Eisen

Seismologische Forschungen zeigen den Aufbau der Erde:
- <strong>Fester Innenkern</strong> (5.150 bis 6.371 km): Eine durch enormen Druck kristallisierte Eisenkugel.
- <strong>Flüssiger Außenkern</strong> (2.900 bis 5.150 km): Eine 2.260 km dicke Schicht aus geschmolzenem Eisen und Nickel.

Unter Drücken von bis zu 3,3 Millionen Atmosphären ist das flüssige Eisen keineswegs zähflüssig. Moderne Experimente belegen, dass seine kinematische Viskosität bei etwa $10^{-6} \, \text{m}^2/\text{s}$ liegt – <strong>es fließt so leicht wie gewöhnliches Leitungswasser</strong>. Der äußere Kern ist ein riesiger, elektrisch hochgradig leitfähiger Ozean aus flüssigem Metall.


Der Vergleich mit Wasser ist nur eine Größenordnung: $10^{-6}\,\mathrm{m^2/s}$ ist eine geschätzte molekulare kinematische Viskosität, keine Messung vor Ort. Der effektive Transport durch Turbulenz kann davon abweichen.
---

## 3. Magnetohydrodynamik und die Dynamotheorie

Bewegt sich eine leitfähige Flüssigkeit in einem Magnetfeld, greifen Hydrodynamik und Elektrodynamik ineinander: der <strong>Geodynamo</strong> entsteht. Die zeitliche Entwicklung des Magnetfeldes gehorcht der <strong>Induktionsgleichung</strong>:

$$\frac{\partial \mathbf{B}}{\partial t} = \nabla \times (\mathbf{u} \times \mathbf{B}) + \eta \nabla^2 \mathbf{B}$$

mit der magnetischen Diffusivität $\eta = \frac{1}{\mu_0 \sigma}$.

Ohne Strömung ($\mathbf{u} = 0$) würde das Erdmagnetfeld durch Ohmsche Verluste in nur <strong>20.000 Jahren</strong> vollständig abklingen. Dass es seit Milliarden Jahren existiert, liegt an der hohen magnetischen Reynolds-Zahl:

$$R_m = \frac{U L}{\eta} \sim 100 \text{ bis } 1000 \gg 1$$

Nach <strong>Alfvéns Theorem der eingefrorenen Feldlinien</strong> sind die magnetischen Feldlinien fest an die Flüssigkeit gekoppelt. Strömungen dehnen und verdrehen die Feldlinien und verstärken das Magnetfeld kontinuierlich.


Die freie Abklingzeit von etwa 20.000 Jahren ist eine Schätzung für angenommene Leitfähigkeit und Erdgeometrie. Induktive Verstärkung hängt von Strömung und Randbedingungen ab; Bewegung allein garantiert keinen selbsterhaltenden Dynamo.
---

## 4. Der $\alpha$-$\omega$-Zyklus: Die Rolle der Erdrotation

Nach Cowlings Theorem kann kein rein achsensymmetrisches Feld aufrechterhalten werden. Die Dynamowirkung verlangt dreidimensionale, helikale Wirbel:

```mermaid
flowchart LR
    subgraph DYNAMO_DE ["Der geschlossene Rückkopplungszyklus des Dynamos"]
        direction TB
        POL_DE["Poloidales Dipolfeld (Nord-Süd)"] -->|Differenzielle Rotation| TOR_DE["ω-Effekt: Erzeugung eines gewaltigen toroidalen Feldes (Ost-West) im Kern"]
        TOR_DE -->|Konvektiver Auftrieb + Corioliskraft| HELIX_DE["Helikale Strömungssäulen (Taylor-Säulen)"]
        HELIX_DE -->|α-Effekt: Verdrillung von Flussschläuchen| POL_DE
    end
```

1. <strong>$\omega$-Effekt:</strong> Scherräume der differenziellen Rotation im Erdkern wickeln das nord-südliche poloidale Feld um die Drehachse auf und erzeugen ein hunderte Gauß starkes <strong>toroidales Feld</strong> im Kerninneren.
2. <strong>$\alpha$-Effekt:</strong> Aufsteigende heiße Metallströme werden durch die <strong>Corioliskraft</strong> der Erdrotation korkenzieherartig verdrillt (Taylor-Säulen). Diese helikalen Wirbel heben und verdrehen toroidale Feldlinien um 90 Grad und regenerieren so das makroskopische <strong>poloidale Dipolfeld</strong>.


Der α–ω-Zyklus ist ein konzeptionelles Bild der mittleren Dynamotheorie. Die tatsächliche Strömung und das Magnetfeld im Kern sind dreidimensional und komplexer; die Corioliskraft dreht nicht einfach jede Feldlinie um einen festen Winkel von 90 Grad. Mehrere Antriebsmodelle werden untersucht, ihre Bedeutung ist weiterhin Gegenstand der Forschung.
---

## 5. Das Geheimnis der Steine: Umpolung und das Chibanium

Kühlt Magma unter die Curie-Temperatur ab, frieren magnetische Minerale die Richtung des damaligen Erdmagnetfeldes dauerhaft ein (<strong>thermoremanente Magnetisierung</strong>).

Der französische Physiker Bernard Brunhes berichtete 1906 über Lava in Frankreich, deren Magnetisierung der heutigen Feldrichtung entgegengesetzt war. 1929 untersuchte der japanische Geophysiker <strong>Motonori Matsuyama</strong> ältere Vulkanite und schloss, dass das Erdmagnetfeld im frühen Quartär umgekehrt gewesen war. Das belegt keine regelmäßige Periodizität der Umpolungen. Die Epoche vor 774.000 bis 2,58 Millionen Jahren heißt heute <strong>Matsuyama-Epoche</strong>. Das symmetrische Muster magnetischer Streifen auf dem Meeresboden bewies in den 1960er Jahren die Plattentektonik.

2020 ratifizierte die IUGS das <strong>Chibanium (Chiba-Zeitalter)</strong>: Ein Sedimentprofil in Chiba (Japan) dokumentiert die letzte Umpolung (Matuyama-Brunhes-Grenze vor 774.000 Jahren) mit unübertroffener zeitlicher Auflösung.

---

## 6. Chaos im Erdkern: Computersimulationen der Umpolung

1995 veröffentlichten Gary Glatzmaier und Paul Roberts eine dreidimensionale, selbstkonsistente Geodynamo-Simulation, in der das Magnetfeld über mehr als 40.000 Jahre erhalten blieb und sich schließlich umkehrte. Das Modell zeigt, dass eine Umpolung ohne äußeren Auslöser entstehen kann; es beweist nicht, dass Umpolungen unvermeidlich sind oder immer auf dieselbe Weise ablaufen.

---

## 7. Der kosmische Schutzschild: Warum die Erde lebt und der Mars starb

Das Erdmagnetfeld beeinflusst die Wechselwirkung des Sonnenwinds mit der oberen Atmosphäre und bildet die <strong>Magnetosphäre</strong>. Für Teilchen mit Ladung $q$, Geschwindigkeit $\mathbf{v}$ und elektrischen sowie magnetischen Feldern $\mathbf{E}$ und $\mathbf{B}$ gilt die Lorentzkraft $\mathbf{F}=q(\mathbf{E}+\mathbf{v}\times\mathbf{B})$. Eingefangene Teilchen bilden die <strong>Van-Allen-Strahlungsgürtel</strong>; Teilchen, die in die Polarregionen gelangen, tragen zu <strong>Polarlichtern</strong> bei.

Auf dem <strong>Mars</strong> gibt es kein globales, der Erde vergleichbares Eigenmagnetfeld. NASA-MAVEN-Messungen zeigen, dass Sonnenwind und Sonnenstrahlung zum Verlust von Atmosphärengasen beitragen. Die Entwicklung der Atmosphäre hat jedoch mehrere Ursachen; die Aussage, der Sonnenwind habe die Meere des Mars einfach ins All gerissen, ist nicht belegt. Teile des Wassers sind wahrscheinlich gefroren oder im Untergrund gespeichert.

Das flüssige Eisenmeer tief unter unseren Füßen ist somit der unsichtbare Lebensretter unseres Planeten.


---

## 8. Vergleich von Planeten und Monden

Der Vergleich zeigt, dass ein Dynamo nicht von einer einzigen Bedingung abhängt. Merkur besitzt ein schwaches globales Feld. Der Mars besitzt heute kein globales Feld, doch Teile seiner Kruste bewahren die Magnetisierung eines alten Feldes. Jupiter hat ein starkes Eigenfeld; Ganymed ist der einzige bekannte Mond mit einem eigenen Magnetfeld.

Auch der Venus fehlt heute ein globales Eigenfeld wie das der Erde. Ihre langsame Rotation allein erklärt dies nicht. Als mögliche Ursachen werden unter anderem das Wachstum eines inneren Kerns, der Wärmefluss durch den Mantel und die Entstehungsgeschichte diskutiert. Die Frage ist offen.

## 9. Heutige Änderungen und die Südatlantische Anomalie

Seit Beginn der Messungen in den 1830er-Jahren ist die mittlere Stärke des Erdmagnetfelds an der Oberfläche um etwa 10 Prozent gesunken. Das Feld kann sich jedoch auch ohne Umpolung ändern. Der Rückgang allein zeigt daher keine unmittelbar bevorstehende Umpolung an. Die Abstände zwischen Umpolungen sind unregelmäßig.

Die Südatlantische Anomalie (SAA) ist ein Gebiet schwächeren Feldes über Teilen Südamerikas und des Südatlantiks. Satelliten können dort stärkerer Strahlung ausgesetzt sein; Veränderungen der SAA belegen jedoch keinen Beginn einer Umpolung. NASA-Beobachtungen zeigen, dass sich ihre Form verändert und sich zwei schwächere Bereiche ausbilden.

Geologische Befunde deuten darauf hin, dass eine Umpolung gewöhnlich Hunderte bis Tausende Jahre dauert. Aus dem heutigen Feld allein lässt sich der Zeitpunkt der nächsten Umpolung nicht vorhersagen. Das Magnetfeld ist ein Teil der Wechselwirkung der Erde mit dem Weltraum, aber nicht der einzige Einfluss auf Atmosphäre und Leben.

Quellen: [USGS](https://www.usgs.gov/faqs/are-we-about-have-a-magnetic-reversal) · [NASA: Südatlantische Anomalie](https://science.nasa.gov/svs/south-atlantic-anomaly-2015-through-2025/) · [NASA: Venus-Studie](https://science.nasa.gov/wp-content/uploads/2023/11/venus-flagship-mission.pdf)

## Schluss: Das veränderliche Erdmagnetfeld

Das Feld, das einen Kompass ausrichtet, ist kein feststehender Dauermagnet. Es entsteht durch bewegte elektrisch leitende Flüssigkeit im äußeren Erdkern und verändert sich mit der Zeit. In Gesteinen gespeicherte Magnetisierung hält Teile dieser Geschichte fest.

Geomagnetismus verbindet das Erdinnere mit der Weltraumumgebung. Für sein Verständnis müssen Messungen, geologische Aufzeichnungen und physikalische Modelle zusammengeführt und gesicherte Erkenntnisse von offenen Fragen getrennt werden.
