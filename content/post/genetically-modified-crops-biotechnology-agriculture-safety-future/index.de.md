---
title: "Wissenschaft gentechnisch veränderter Pflanzen und Genom-Editierung: Molekulare Grundlagen, Sicherheitsbewertung, Ökologie, Gesetzgebung und globale Ernährungssicherheit"
slug: "genetically-modified-crops-biotechnology-agriculture-safety-future"
date: "2026-10-04T00:00:00+09:00"
lastmod: "2026-10-04T00:00:00+09:00"
author: "Kenji"
description: "Umfassendes wissenschaftliches Weißbuch über transgene Nutzpflanzen und CRISPR-Cas9-Genom-Editierung. Biochemie von Bt-Toxinen und Glyphosat-Resistenz, Substantielle Äquivalenz, Genfluss, internationale Regulierung und globale Ernährungssicherung bis 2050."
categories: ["biotechnology", "agriculture-science"]
tags: ["gmo", "genetic-engineering", "genome-editing", "crispr-cas9", "food-safety", "sustainable-agriculture", "biosecurity"]
draft: false
eyecatch: "eyecatch.jpg"
image: eyecatch.jpg
---
## Einleitung: Pflanzenbiotechnologie im Überblick

Pflanzen wurden über Jahrtausende durch Auswahl, Kreuzung und landwirtschaftliche Praxis verändert. Die Domestikation veränderte Merkmale und die Häufigkeit genetischer Varianten; sie war jedoch keine gezielte Umschreibung des Genoms im heutigen Sinn, und ihre Ergebnisse unterschieden sich je nach Kultur und Umwelt.

Rekombinante DNA-Techniken und später die Genomeditierung eröffneten unterschiedliche Wege, Merkmale zu untersuchen und zu entwickeln. Das Ergebnis einer Editierung hängt vom Ziel, Werkzeug, der zellulären Reparatur und der Auswahl der Pflanzen ab. Ein gezieltes Verfahren bedeutet nicht, dass jede Veränderung vollkommen präzise oder frei von unbeabsichtigten Effekten ist.

Diese Technologien werfen Fragen zu biologischen Mechanismen, produktspezifischer Sicherheit, Umweltwirkungen, Wirtschaft und Regulierung auf. Wissen allein erklärt öffentliche Einstellungen nicht. Dieser Beitrag behandelt Evidenz, Kontext und Grenzen, ohne Nutzen oder Risiken für alle Produkte zu verallgemeinern.

```mermaid
flowchart TD
    BIO["Überblick"]
    BIO --> M1["Molekulare Mechanismen"]
    BIO --> M2["Produktsicherheit und Umwelt"]
    BIO --> M3["Wirtschaft und Regeln"]
    BIO --> M4["Landwirtschaft und Klima"]
    M1 & M2 & M3 & M4 --> S["Evidenz, Kontext und Grenzen"]
```

---

## Kapitel 1: Züchtungsgeschichte und molekulare Grundlagen der Gentechnik

### 1.1 Domestikation, Kreuzungszüchtung und induzierte Mutationen

Seit Beginn des Ackerbaus haben Menschen Pflanzen nach Merkmalen wie Ertrag, Geschmack und leichterer Ernte ausgewählt. Mais wurde aus Teosinte domestiziert; eine Veränderung am Transkriptionsregulator *tga1* war wichtig dafür, dass zuvor hart umhüllte Körner frei auf dem Kolben liegen. Die Domestikation beruhte jedoch nicht auf einem einzelnen Gen, sondern auf vielen genetischen Veränderungen und fortgesetzter Selektion. ([Wang et al., Nature 2005](https://www.nature.com/articles/nature03863))

Bei Kreuzungen paaren Züchter Elternlinien und wählen gewünschte Merkmale unter den Nachkommen aus. Heterosis, bei der ein F1-Hybrid seine Eltern in bestimmten Merkmalen übertreffen kann, trug bei einigen Kulturen zu Ertragssteigerungen bei. Genübertragung durch Kreuzung ist meist auf kompatible Arten und Zuchtmaterialien beschränkt; weite Kreuzungen und Verfahren wie Embryonenrettung können Barrieren teilweise überwinden. Unerwünschte benachbarte Bereiche können zusammen mit einem Zielgen übertragen werden (Kopplungsschleppen); das ist möglich, aber nicht unvermeidlich, und seine Auflösung dauert nicht stets eine feste Zahl von Jahren.

Mutationszüchtung erzeugt mit Strahlung oder Chemikalien genetische Variation und selektiert daraus nützliche Varianten. Eine bestimmte Mutation wird nicht im Voraus gezielt; Selektion und bei Bedarf Kreuzung und Bewertung gehören zum Verfahren. Das bedeutet keine gleichmäßige Zerstörung des gesamten Genoms: Pflanzen mit unerwünschten Veränderungen können ausgesondert werden. Die FAO/IAEA-Datenbank verzeichnet Mutanten-Sorten, die teilnehmende Länder als offiziell freigegeben gemeldet haben. ([FAO/IAEA Mutant Variety Database](https://nucleus.iaea.org/Sites/Mvd/SitePages/Home.Aspx))

```mermaid
flowchart TD
 WILD["Wildpflanzen"] --> SEL["Domestikation und Selektion: Ernte- und Kornmerkmale"]
 SEL --> CROSS["Kreuzung: Auswahl aus kompatiblem Zuchtmaterial"]
 CROSS --> MUT["Mutationszüchtung: Auswahl induzierter Varianten"]
 MUT --> RDNA["Rekombinante DNA: entworfene DNA-Konstruktion einführen"]
 RDNA --> EDIT["Genomeditierung: Zielstellen ändern; Ergebnisse hängen von der Methode ab"]
```

### 1.2 Werkzeuge der rekombinanten DNA

Die rekombinante DNA-Technik ermöglichte es, DNA-Fragmente in vitro zu verbinden und Moleküle zu erzeugen, die in Zellen repliziert und erhalten werden können. Restriktionsenzyme erkennen und schneiden bestimmte DNA-Sequenzen; Erkennungsstellen und erzeugte Enden variieren, und nicht alle Enzyme erkennen palindromische Sequenzen. DNA-Ligasen verbinden DNA-Enden kovalent; als Cofaktor dienen je nach Enzym ATP oder NAD+. Plasmide und Phagen können DNA als Vektoren in Wirtszellen transportieren, wo sie repliziert oder erhalten wird.

1973 verbanden Stanley Cohen, Annie Chang, Herbert Boyer und Robert Helling in vitro Restriktionsfragmente aus verschiedenen Plasmiden und brachten funktionelle rekombinante Plasmide in *E. coli* ein. Das Experiment zeigte, dass Erbmaterial unterschiedlicher Herkunft kombiniert und in Bakterien erhalten werden kann; es bedeutete nicht, dass bereits eine allgemeine Technik zum exakt geplanten Transfer jedes einzelnen Gens verfügbar war. ([Cohen et al., PNAS 1973](https://pmc.ncbi.nlm.nih.gov/articles/PMC427208/))

### 1.3 DNA-Transfer in Pflanzenzellen: Agrobacterium und Partikelbeschuss

Zwei typische Verfahren zur DNA-Einbringung in Pflanzen sind der Agrobacterium-vermittelte Transfer und der Partikelbeschuss. Verfügbarkeit und Effizienz hängen von Art, Sorte, Gewebe und Protokoll ab.

#### ① Agrobacterium-vermittelte Transformation

Einige *Agrobacterium*-Stämme übertragen T-DNA aus einem Ti-Plasmid in Pflanzenzellen und können Wurzelhalsgallen verursachen. Für die Transformation nutzt man entschärfte Stämme und Vektoren ohne tumorbildende Bereiche; das Zielgen wird zwischen T-DNA-Grenzsequenzen platziert. *vir*-Genprodukte unterstützen Bildung und Transport einzelsträngiger T-DNA. Sie gelangt in den Zellkern und kann zufällig ins Pflanzengenom integrieren; der Mechanismus ist kein einzelner einfacher Weg. ([Gelvin 2012](https://pmc.ncbi.nlm.nih.gov/articles/PMC3355731/), [van Kregten et al. 2016](https://www.nature.com/articles/nplants2016164))

Frühe Arbeiten konzentrierten sich stark auf Zweikeimblättrige. Die Agrobacterium-vermittelte Transformation von Reis wurde jedoch 1994 berichtet; heute wird das Verfahren bei vielen Kulturen einschließlich Einkeimblättriger verwendet. Die Effizienz hängt weiterhin von Sorte und Versuchsbedingungen ab und ist nicht durchweg hoch oder niedrig kopiert. ([Hiei et al. 1994](https://onlinelibrary.wiley.com/doi/10.1046/j.1365-313X.1994.6020271.x))

```mermaid
flowchart LR
AGRO["Verändertes Agrobacterium"] --> TDNA["T-DNA-Bildung und Transfer"]
TDNA --> NUC["Kerneintritt und zufällige Integration"]
NUC --> CALLUS["Gewebekultur und Regeneration"]
CALLUS --> SELECT["Auswahl und Prüfung transformierter Zellen"]
```

#### ② Partikelbeschuss (Genkanone)

Bei diesem physikalischen Verfahren werden DNA-beschichtete Partikel, oft aus Gold oder Wolfram, in Pflanzengewebe beschleunigt. Sanford und Kollegen beschrieben 1987 eine frühe Form. Partikel, Gerät und Bedingungen variieren; ein bestimmter Durchmesser oder Druck ist daher kein allgemeiner Standard. Einbringung und Integration verlaufen unterschiedlich und können komplexe Insertionsstrukturen erzeugen. Das Verfahren wurde auch häufig zur Plastidentransformation, etwa von Chloroplasten, eingesetzt. ([Sanford et al. 1987](https://doi.org/10.1080/02726358708904533), [Ye et al. 1990](https://pubmed.ncbi.nlm.nih.gov/2103474/))

### 1.4 Expressionskassetten
Eine Expressionskassette kann Promotor, codierende Sequenz, Terminator-/RNA-Verarbeitungsregion und Selektionsmarker enthalten. Codonoptimierung garantiert für sich allein keine höhere Expression; Marker können in manchen Konstrukten später entfernt werden, dies ist jedoch nicht für alle Linien üblich.

---

## Kapitel 2: Biochemische Wirkmechanismen transgener Pflanzen

### 2.1 Herbizidtoleranz: Glyphosat und Glufosinat

Herbizidtolerante Kulturen können die Unkrautbekämpfung unter zugelassenen Anwendungsbedingungen vereinfachen. Die Wirkung hängt von Kultur, Unkraut, Produkt und Anwendung ab; wiederholte Nutzung derselben Wirkungsweise kann resistente Unkräuter selektieren.

#### ① Glyphosattoleranz

Glyphosat hemmt EPSPS im Shikimatweg, den Pflanzen und viele Mikroorganismen zur Synthese aromatischer Aminosäuren nutzen. EPSPS verwendet S3P und PEP als Substrate. Glyphosat bindet an der PEP-Bindungsstelle und hemmt kompetitiv gegenüber PEP, aber unkompetitiv gegenüber S3P. Tieren fehlt der Shikimatweg; sie beziehen aromatische Aminosäuren aus der Nahrung. ([Strukturstudie](https://pmc.ncbi.nlm.nih.gov/articles/PMC2665107/))

Roundup-Ready-Kulturen exprimieren CP4-EPSPS aus *Agrobacterium* sp. Stamm CP4. Das Enzym reagiert weniger empfindlich auf Glyphosat und kann seine Aktivität bewahren. Dadurch toleriert die Kultur Glyphosat bei zugelassener Anwendung, ist aber nicht vollständig immun. ([CP4-EPSPS-Studie](https://pmc.ncbi.nlm.nih.gov/articles/PMC6333898/))

```mermaid
flowchart TD
PEP["Phosphoenolpyruvat (PEP)"] & S3P["Shikimat-3-phosphat (S3P)"] --> ENZEPSPS-Enzym
GLY["Glyphosat"] -. "bindet an PEP-Stelle und hemmt" .-> ENZ
ENZ -- "Hemmung stört den Weg" --> ARO["weniger Synthese aromatischer Aminosäuren"]
CP4["eingeführtes CP4-EPSPS"] -- "weniger glyphosatempfindlich" --> BYPASS["Toleranz bei zugelassener Anwendung"]
```

#### ② Glufosinattoleranz

Glufosinat ist mit dem mikrobiellen Phosphinothricin (PPT) verwandt und hemmt die Glutaminsynthetase (GS), die an der pflanzlichen Stickstoffassimilation beteiligt ist. Dadurch können Ammoniak ansteigen und Glutamin sinken. ([EPA-Bewertung zu PAT](https://archive.epa.gov/scipoly/sap/meetings/web/pdf/pipinertenvironmentalriskassessment11-18-05.pdf#page=2))

Die eingeführten Gene *pat* und *bar* codieren PAT. Das Enzym nutzt Acetyl-CoA, um PPT zu N-acetylieren und in ein GS nicht hemmendes Produkt umzuwandeln. *pat* stammt von *Streptomyces viridochromogenes*, *bar* von *S. hygroscopicus*. ([FAO-Bewertung](https://www.fao.org/fileadmin/user_upload/gmfp/docs/A1081-GM-AppR-SD1.pdf#page=10))

### 2.2 Insektenresistenz: Bt-Cry-Proteine

Bt-Pflanzen bilden insektizide Cry-Proteine aus dem Bodenbakterium *Bacillus thuringiensis* und können empfindliche Zielschädlinge bekämpfen. Je nach Kultur, Schädlingsdruck und örtlicher Bewirtschaftung können sie manche Anwendungen chemischer Insektizide verringern. Integrierter Pflanzenschutz, Resistenzmanagement und die Bewertung möglicher Nichtzielwirkungen bleiben erforderlich. ([EPA zu Bt-Pflanzen und Resistenzmanagement](https://www.epa.gov/regulation-biotechnology-under-tsca-and-fifra/insect-resistance-management-bt-plant-incorporated))

Bei einigen Cry-Proteinen wird ein aufgenommenes kristallines Vorläuferprotein im Mitteldarm des Zielinsekts gelöst oder verarbeitet; das aktive Protein wechselwirkt anschließend mit Zelloberflächenbestandteilen. In einer Cry1Ab-Studie förderte die Bindung an einen cadherinähnlichen Rezeptor die proteolytische Spaltung und die Bildung eines oligomeren Vorporus. Porenbildung ist ein repräsentatives Modell; Rezeptoren und Einzelheiten unterscheiden sich nach Cry-Protein und Zielart. Eine Störung der Darmfunktion kann Fressen und Überleben beeinflussen, doch Reaktion und Zeitverlauf gelten nicht für jedes Cry-Protein und Insekt gleichermaßen. ([Primärstudie zu Cry1Ab](https://pubmed.ncbi.nlm.nih.gov/11904158/))

Sicherheit lässt sich nicht mit einer einzelnen Behauptung belegen, etwa dass jedes Protein sofort durch Magensäure abgebaut werde oder Nichtzielorganismen keinerlei relevante Rezeptoren hätten. Jede Kultur und jedes Merkmal werden unter anderem hinsichtlich Toxizität und Allergenität des eingeführten Proteins, Lebensmittelzusammensetzung, Expression, Aufnahme und Umweltexposition sowie relevanter Nichtzielwirkungen bewertet. ([EPA-Leitlinie zur Risikobewertung für Nichtzielarthropoden](https://www.epa.gov/sites/default/files/2015-09/documents/tier-based-testing.pdf))

```mermaid
flowchart TD
 INGEST["Empfindliche Larven fressen Bt-Pflanzengewebe"] --> PROCESS["Cry-Aktivierung variiert je nach Toxin, Insekt und Darmbedingungen"]
 PROCESS --> BIND["Aktives Cry kann an Rezeptoren empfindlicher Insekten binden"]
 BIND --> MODE["Beispielweg: Oligomerbildung und Membranporen"]
 MODE --> EFFECT["Darmstörungen können Fressen und Überleben beeinflussen"]
 MAMMAL["Aufnahme durch Säugetiere: Einzelfallbewertung"]
```

### 2.3 Virusresistenz und Biofortifikation
- **Rainbow- und SunUp-Papaya**: Sie exprimieren ein PRSV-Hüllproteingen und zeigten Resistenz gegen mehrere hawaiianische PRSV-Isolate. Sequenzabhängiges posttranskriptionelles Gene Silencing trägt dazu bei; eine vollständige Resistenz gegen alle Virusvarianten ist damit nicht gemeint.
- **Golden Rice**: Er wurde so entwickelt, dass das Endosperm β-Carotin, eine Provitamin-A-Quelle, bildet. Die verwendete *psy*-Variante unterscheidet sich zwischen frühen Linien und Golden Rice 2; *crtI* stammt aus Bakterien. Eine Sicherheitsbewertung belegt noch keine Wirkung auf Vitamin-A-Mangel in einer Bevölkerung; diese hängt auch von Verzehr und Bioverfügbarkeit ab.

Quellen: [Primary PRSV study](https://www.microbiologyresearch.org/content/journal/jgv/10.1099/0022-1317-82-11-2827); [PRSV review](https://pmc.ncbi.nlm.nih.gov/articles/PMC6640413/).

### 2.4 Biofortifizierung: Golden Rice

Vitamin-A-Mangel ist in Teilen Afrikas und Südostasiens ein Problem der öffentlichen Gesundheit. Im Endosperm von poliertem Reis ist kaum β-Carotin enthalten, ein Provitamin A. Die WHO schätzt, dass jährlich 250.000 bis 500.000 Kinder mit Vitamin-A-Mangel erblinden. ([WHO](https://www.who.int/data/nutrition/nlis/info/vitamin-a-deficiency))

Golden Rice soll β-Carotin im Reisendosperm bilden. Frühe Linien nutzten *psy* aus der Narzisse und *crtI* aus *Pantoea ananatis* (früher *Erwinia uredovora*). Golden Rice 2 verwendete *psy* aus Mais, um mehr Carotinoide zu bilden. CrtI katalysiert Schritte von Phytoen in Richtung Lycopin; körpereigene Reis-Enzyme können Lycopin anschließend in β-Carotin umwandeln. ([Originalstudie](https://pubmed.ncbi.nlm.nih.gov/11880581/), [Studie zu Golden Rice 2](https://www.nature.com/articles/nbt1082))

Der Körper wandelt β-Carotin in Vitamin A um; die verfügbare Menge hängt auch von Zubereitung und Ernährung ab. Health Canada bewertete für GR2E nicht, ob es Vitamin-A-Mangel in einer Zielbevölkerung verringert. Golden Rice ist daher eine mögliche Provitamin-A-Quelle, kein bewiesenes Mittel gegen den Mangel und keine Garantie für eine feste Menge pro Portion. ([GR2E-Bewertung](https://www.canada.ca/en/health-canada/services/food-nutrition/genetically-modified-foods-other-novel-foods/approved-products/golden-rice-gr2e.html))

```mermaid
flowchart LR
GGPP["Geranylgeranyldiphosphat (GGPP)"] -- "psy" --> PHY["Phytoen"]
PHY -- "crtI" --> LYCO["Lycopin"]
LYCO -- "Reis-Enzyme" --> BETA["β-Carotin"]
BETA --> VITA["Vitamin A; Verfügbarkeit hängt von der Ernährung ab"]
```

### 2.5 Trockenheitstoleranz: Mais MON 87460
Der kommerzielle Mais MON 87460 (DroughtGard) exprimiert das *cspB*-Gen aus dem Bodenbakterium *Bacillus subtilis*. Das RNA-bindende CSPB-Protein soll RNA stabilisieren und die Zellfunktion unter Stress unterstützen; der genaue Mechanismus der Trockenheitstoleranz in der Kulturpflanze ist jedoch nicht vollständig geklärt. ([Bewertung der Canadian Food Inspection Agency](https://inspection.canada.ca/en/plant-varieties/plants-novel-traits/approved-under-review/decision-documents/dd2010-82))

In Feldversuchen von 2009 bis 2011 lag der Kornertrag unter Wassermangel im Mittel 6 % über der konventionellen Kontrolle. Dies war mit geringerem Blattwachstum und Wasserverbrauch um den Fadenschiebezeitpunkt sowie Veränderungen bei Kolbenwachstum und Kornzahl verbunden. Bei ausreichender Bewässerung zeigte sich kein konsistenter Unterschied. Auch MON 87460 kann bei Wassermangel Ertragsverluste erleiden, besonders während empfindlicher Phasen wie Blüte und Kornfüllung; eine stets erhaltene Photosynthese oder ein vollständiger Schutz vor Dürreschäden ist nicht belegt. ([Feldstudie](https://pubmed.ncbi.nlm.nih.gov/25210866/))

---

## Kapitel 3: Differenzierung: Klassische GVO vs. CRISPR-Genom-Editierung

## Kapitel 3: Zielgerichtete Genomeditierung
### 3.1 Zielgerichtete Veränderung

„Klassische GVO“ und „Genomeditierung“ sind keine einheitlichen, sich gegenseitig ausschließenden Kategorien. Hier wird eine typische Transformation mit eingeführter DNA von Verfahren unterschieden, die eine ausgewählte Sequenz mit einer zielgerichteten Nuklease verändern. Bei der Transformation lassen sich Insertionsort und Kopienzahl möglicherweise nicht vollständig steuern; die entstandenen Linien werden daher selektiert und charakterisiert. Die Genomeditierung zielt auf einen bestimmten Bereich, doch Reparaturergebnisse variieren; Veränderungen außerhalb des Ziels und größere Veränderungen am Zielort können ebenfalls bewertet werden müssen. ([EFSA-Bewertung genomeditierten Pflanzen](https://www.efsa.europa.eu/en/news/existing-guidance-appropriate-assessment-genome-editing-plants))

| Kriterium | Typische Transformation mit eingeführter DNA | Beispiele gezielter Genomeditierung |
| :--- | :--- | :--- |
| **Entwurf der Veränderung** | Fügt mit eingeführter DNA eine Sequenz oder Eigenschaft hinzu; je nach Methode ist der Insertionsort schwer zu steuern. | Verändert mit einer Nuklease oder einem anderen Werkzeug einen ausgewählten Bereich. SDN-1/2/3 unterscheiden sich bei Vorlage und DNA-Einfügung. |
| **Fremde DNA** | Eingeführte DNA bleibt häufig in der Endlinie; auch Cisgenese mit einem sexuell kompatiblen Spender ist möglich. | Manche Verfahren benötigen keine fremde DNA; Einbringung und Züchtung beeinflussen jedoch, was verbleibt. Die Endlinie ist zu prüfen. |
| **Art der Veränderung** | Insertionsort, Kopienzahl und Expression können zwischen Linien variieren und werden je Linie charakterisiert. | Manche Änderungen sind von einem Typ, der auch natürlich oder durch klassische Züchtung entstehen kann; konkrete Mutation und biologische Wirkung sind dadurch nicht automatisch identisch. |
| **Nachweis und Herkunft** | Bekannte eingeführte Sequenzen oder Insertionsübergänge lassen sich häufig nachweisen. | Die Sequenz allein zeigt bei kleinen Varianten möglicherweise nicht, wie sie entstanden sind. Nachweisbarkeit und Herkunftsbestimmung sind verschieden; Aufzeichnungen und Validierung sind ebenfalls wichtig. |

Ein gezielter Eingriff bedeutet weder, dass jedes Ergebnis vollständig vorhersehbar ist, noch dass das Verfahren Sicherheit garantiert. Bewertet werden sollten Endprodukt und vorgesehene Verwendung.

### 3.2 ZFN, TALEN und CRISPR-Cas
ZFN und TALEN erkennen Zielsequenzen mit Proteinen, CRISPR-Cas mit Guide-RNA. SpCas9 benötigt meist ein PAM wie NGG; andere Cas-Enzyme haben andere Anforderungen.


Diese Nukleasen schneiden ausgewählte DNA-Stellen; die zelluläre DNA-Reparatur erzeugt anschließend die Veränderung. Design, Einbringung, Effizienz und unbeabsichtigte Änderungen müssen je Anwendung bewertet werden; Spezifität ist nicht immer garantiert. Die Studie von 2012 zeigte Cas9 aus einem bakteriellen CRISPR-System als RNA-programmierbares DNA-Schneideenzym.
Quellen: [Jinek et al. (2012)](https://pubmed.ncbi.nlm.nih.gov/22745249/).

### 3.3 SDN-Kategorien und Regulierung

Die SDN-Kategorien beschreiben Entwurfsweisen gezielter Nuklease-Edits, entsprechen aber nicht überall eins zu eins den Rechtskategorien.

| Kategorie | Reparaturvorlage | Typisches Ergebnis | Einordnung |
| :--- | :--- | :--- | :--- |
| **SDN-1** | Keine | Reparatur an der Schnittstelle kann kleine Insertionen oder Deletionen erzeugen. | Die Größe variiert; es ist zu prüfen, ob Einbringungs-DNA in der Endlinie verbleibt. |
| **SDN-2** | Kurze Vorlage | Kleine, an der Vorlage ausgerichtete Sequenzänderung. | Vorlagentyp und Endsequenz prüfen. |
| **SDN-3** | Größeres DNA-Fragment | Einfügung einer DNA-Sequenz an einer gewählten Stelle. | Je nach Herkunft und Entwurf kann das Ergebnis cisgen oder transgen sein. |

Die Regulierung hängt von Rechtsraum, Endprodukt, verbleibender DNA und Verwendung ab. Die EU nahm Regeln für Pflanzen aus gezielter Mutagenese und Cisgenese am 17. Juni 2026 an; sie traten am 16. Juli 2026 in Kraft und gelten ab dem 17. Juli 2028. Bis dahin gelten die bisherigen GVO-Regeln; Umsetzungsakte werden noch vorbereitet. ([EU-Kommission: Gesetzgebung](https://food.ec.europa.eu/plants/new-genomic-techniques/legislation-plants_en))

Japan veröffentlicht Meldungen zu genomeditierten Lebensmitteln, darunter Tomaten mit erhöhtem GABA-Gehalt und Rotbrassen mit größerem essbarem Anteil. Eine Meldung oder Inhaltsstoffänderung belegt für sich keinen gesundheitlichen Nutzen. ([Meldeliste des japanischen Gesundheitsministeriums](https://www.mhlw.go.jp/stf/seisakunitsuite/bunya/kenkou_iryou/shokuhin/bio/genomed/newpage_00010.html))

### 3.4 Basen- und Prime-Editing
Basen-Editoren zielen meist auf C→T- oder A→G-Änderungen ohne beabsichtigten Doppelstrangbruch; Nicking, Begleitänderungen im Editierfenster und Off-Target-Effekte bleiben möglich. Prime-Editing kombiniert Cas9-Nickase, Reverse Transkriptase und pegRNA und kann verschiedene Austausche, Insertionen oder Deletionen erzeugen. Effizienz und Nebenprodukte variieren je nach Organismus und Ziel.

Quellen: [Komor et al. (2016)](https://www.nature.com/articles/nature17946); [Anzalone et al. (2019)](https://pmc.ncbi.nlm.nih.gov/articles/PMC6907074/); [Plant prime-editing review](https://academic.oup.com/jxb/article/75/17/5344/7609109).

### 3.5 Beispiele und Grenzen
Japan veröffentlicht Meldungen zu GABA-Tomaten und genetisch editierten Fischen mit veränderten Wachstums- oder Essanteilsmerkmalen; ein höherer Inhaltsstoff belegt keinen klinischen Nutzen. USDA-APHIS stufte 2016 einen konkret beschriebenen nicht bräunenden Pilz nach den damals von der Behörde verwalteten Pflanzen-Schädlingsregeln als nicht reguliert ein; das ist keine weltweite Sicherheitsfreigabe. Forschung zu weniger Allergenen beweist weder Allergenfreiheit noch Sicherheit für alle Betroffenen; Zöliakie ist keine gewöhnliche Weizenallergie.

Quellen: [USDA-APHIS response](https://www.aphis.usda.gov/sites/default/files/15-321-01_air_response_signed.pdf#page=1).

## Kapitel 4: Globale Anbautrends und sozioökonomische Faktoren
ISAAA berichtet für 2024, dass in 31 Ländern mehr als 20 Biotechnologie-/GM-Kulturen angebaut wurden; die USA meldeten mit 79,9 Mio. ha die größte Fläche. Die Zahl gehört zu einer bestimmten Datenreihe und ist nicht ohne Weiteres mit Schätzungen anderer Definitionen oder Kulturen vergleichbar. ([ISAAA Brief 57](https://isaaa.org/resources/publications/briefs/57/); [ISAAA-Zusammenfassung 2024](https://www.isaaa.org/kc/cropbiotechupdate/article/default.asp?ID=21764))

PG Economics schätzte für 1996–2020 einen kumulierten Einkommenszuwachs der Landwirte von 261,3 Mrd. US-Dollar; 72 % ordnete der Bericht höheren Erträgen/der Produktion und 28 % geringeren Kosten zu. Für denselben Zeitraum schätzte er 748,6 Mio. kg (7,2 %) weniger eingesetzte Wirkstoffe und einen um 17,3 % niedrigeren EIQ-Wert gegenüber einem modellierten konventionellen Vergleich. Das sind Schätzungen nach Methode und Annahmen des Berichts, keine universell gemessenen Wirkungen. Direktsaat ist nicht auf GM-Systeme beschränkt, und Boden- sowie Kohlenstoffeffekte hängen von Standort und Bewirtschaftung ab. ([PG-Economics-Bericht](https://pgeconomics.co.uk/pdf/Globalimpactbiotechcropsfinalreportoctober2022.pdf); [begutachtete Analyse zum Pestizideinsatz](https://pmc.ncbi.nlm.nih.gov/articles/PMC9578716/))

Die Marktkonzentration unterscheidet sich nach Kultur, Land, Jahr und Marktdefinition. Auch die Regeln zur Wiederaussaat geernteten Saatguts hängen von nationalem Recht, Sortenschutz, Patenten und Kaufbedingungen ab; ein einheitliches Verbot für alle Landwirte oder GM-Samen lässt sich daraus nicht ableiten. ([OECD](https://www.oecd.org/en/publications/concentration-in-seed-markets_9789264308367-en.html); [UPOV-FAQ](https://www.upov.int/en/plant-variety-protection/learn/faqs/))

---

## Kapitel 5: Lebensmittelsicherheit und wissenschaftlicher Konsens
**Substantielle Äquivalenz**: Jedes Lebensmittel wird anhand eines geeigneten konventionellen Gegenstücks und seiner beabsichtigten wie unbeabsichtigten Veränderungen fallbezogen bewertet. Der Vergleich ist keine automatische Sicherheitsgarantie.
**Toxizität und Allergenität**: Daten und zusätzliche Prüfungen richten sich nach Produkt und Merkmal. Die Allergenitätsbewertung kombiniert mehrere Hinweise; Sequenzsuche oder Pepsinverdau allein sagen eine Allergie nicht sicher voraus. Eine allgemeine Zwei-Minuten-Abbauregel gibt es nicht.
**Einordnung der Evidenz**: Der Bericht der US National Academies von 2016 fand für damals kommerziell verfügbare GE-Pflanzen keine belastbaren Hinweise auf andere Gesundheitsrisiken als bei konventionellen Pflanzen, verwies aber auf Grenzen bei subtilen oder langfristigen Effekten. Die WHO verlangt eine Einzelfallprüfung und keine pauschale Aussage über alle GM-Lebensmittel.
- **Einordnung häufig zitierter Studien**: Die Royal Society hielt die Pusztai-Kartoffelstudie für methodisch mangelhaft und nicht schlussfolgerungsfähig; die Séralini-Studie wurde 2013 wegen nicht schlüssiger Daten und unzuverlässiger Schlussfolgerungen zurückgezogen. Das belegt weder Betrug noch eine allgemeine Aussage über alle GM-Lebensmittel.

---

## Kapitel 6: Biosicherheit und ökologische Risikobewertung
- **Cartagena-Protokoll**: Das AIA-Verfahren gilt grundsätzlich vor der ersten beabsichtigten grenzüberschreitenden Verbringung eines LMO zur absichtlichen Einführung in die Umwelt des Importstaats. Für Lebensmittel/Futtermittel, Verarbeitung, Transit und geschlossene Verwendung gelten andere Regeln oder Ausnahmen.
- **Nichtzielorganismen**: US-Bewertungen schätzten das Monarchfalter-Risiko durch Pollen bestimmter Bt-Maisereignisse unter den untersuchten Bedingungen als gering oder vernachlässigbar ein. Das ist keine allgemeine Aussage über alle Bt-Pflanzen, Insekten und Regionen.
- **Genfluss**: Kreuzungen hängen von Pflanzenart, kompatiblen Verwandten und Standort ab. Bei Raps wurden Auskreuzung und verwilderte Pflanzen dokumentiert; Häufigkeit und ökologische Folgen sind gesondert zu bewerten. Abstandsregeln sind nicht überall gleich.
- **Resistenzmanagement**: Wiederholter Einsatz ähnlicher Herbizide kann resistente Unkräuter selektieren. Nicht-Bt-Refugien können die Resistenzentwicklung unter bestimmten Annahmen verlangsamen, verhindern sie aber nicht garantiert. Größe und Auflagen unterscheiden sich nach Bt-Merkmal, Schädling und Region.

## Kapitel 7: Regulierungssysteme im Vergleich

### 4.1 ISAAA-Kennzahlen zur Verbreitung

Laut ISAAA-Bericht und Zusammenfassung wurden 2024 in 31 Ländern mehr als 20 Biotech-/GV-Kulturen angebaut. Die USA meldeten mit 79,9 Millionen Hektar die größte Fläche. Der Wert gehört zu einer bestimmten Berichtsreihe für 2024 und ist nicht direkt mit Schätzungen anderer Definitionen oder Kulturpflanzen-Abdeckungen vergleichbar. Die später genannten Flächen und Anteile von 2019 sind historische Werte, keine aktuellen Anbauraten. ([ISAAA Brief 57](https://isaaa.org/resources/publications/briefs/57/), [Zusammenfassung nach Kultur und Land für 2024](https://www.isaaa.org/kc/cropbiotechupdate/article/default.asp?ID=21764))

### 4.2 Führende Anbauländer

Die ISAAA-Zusammenfassung für 2024 nennt nach den USA Brasilien, Argentinien, Indien und Kanada als führende Anbauländer. Anbaufläche, Kulturmix und Anteile müssen einem Jahr und einer Datenreihe zugeordnet werden. Eine Rangfolge belegt weder, dass ein Merkmal für ein Agrarsystem unverzichtbar ist, noch erklärt sie politische Motive. Europa als einheitliches Muster darzustellen, verdeckt Unterschiede zwischen Ländern, Kulturen und zugelassenen Anwendungen. ([ISAAA-Zusammenfassung 2024](https://www.isaaa.org/kc/cropbiotechupdate/article/default.asp?ID=21764))

### 4.3 Produktivität, Wirtschaftlichkeit und konservierende Bodenbearbeitung

Der Bericht von PG Economics schätzt für 1996–2020 einen kumulierten Einkommenszuwachs von 261,3 Mrd. US-Dollar. Davon ordnet er 72 % höheren Erträgen und der Produktion zu, darunter Zweitfrucht-Soja in Südamerika, und 28 % geringeren Kosten. Gegenüber einem modellierten Anbau konventioneller Kulturen schätzt er außerdem 748,6 Mio. kg (7,2 %) weniger Wirkstoffverbrauch und einen um 17,3 % niedrigeren EIQ. Das sind Schätzungen nach Methodik und Annahmen des Berichts, keine universellen Messwerte oder unabhängigen Konsenszahlen. ([PG-Economics-Bericht](https://pgeconomics.co.uk/pdf/Globalimpactbiotechcropsfinalreportoctober2022.pdf), [begutachtete Analyse zum Pestizideinsatz](https://pmc.ncbi.nlm.nih.gov/articles/PMC9578716/))

Herbizidtolerante Kulturen können Unkrautbekämpfung und Bodenbearbeitung beeinflussen. Ob konservierende oder pfluglose Verfahren eingesetzt werden, hängt aber auch von Kultur, Region, Betrieb und Unkrautdruck ab. Pflugloser Anbau ist nicht auf GM-Systeme beschränkt; Kohlenstoff- und Treibhausgasbilanzen hängen von Boden, Klima und Bewirtschaftung ab.

### 4.4 Konzentration im Agrargeschäft und Saatgutsouveränität

Aussagen zur Konzentration auf Saatgut- und Merkmalsmärkten müssen Kultur, Land und Jahr sowie die Einbeziehung von Nachbausaatgut angeben. Eine 2018 veröffentlichte OECD-Analyse, überwiegend auf Daten von 2016 gestützt, fand je nach Kultur und Land unterschiedliche Konzentrationsgrade; Märkte für GM-Merkmale konnten stärker konzentriert sein als Saatgutmärkte. Sie belegt keine aktuelle globale Behauptung, vier Unternehmen kontrollierten den Großteil von Saatgut und Pestiziden. ([OECD](https://www.oecd.org/en/publications/concentration-in-seed-markets_9789264308367-en.html))

Ob Erntegut erneut ausgesät werden darf, hängt von nationalem Recht, Sortenschutz oder Patenten, Kaufbedingungen und Kultur ab. Die UPOV-Ausnahme für Nachbausaatgut ist für Mitgliedstaaten unter bestimmten Bedingungen optional; es gibt keine einheitliche Regel für alle Landwirte oder GM-Saaten. Der US Supreme Court entschied in einem konkreten Fall über die nicht genehmigte Vermehrung patentierten Saatguts. Sorgen um Preise, Auswahl, lokale Sorten und bäuerliche Autonomie sind wichtige politische Themen; GM-Anbau allein bedeutet aber nicht, dass alle jedes Jahr Saatgut und Pestizide bei einem Unternehmen kaufen müssen. ([UPOV-FAQ](https://www.upov.int/en/plant-variety-protection/learn/faqs/), [US-Urteil](https://www.govinfo.gov/content/pkg/USREPORTS-569/pdf/USREPORTS-569-278.pdf))

### 5.1 Substantielle Äquivalenz und Einzelfallbewertung

Die Codex-Leitlinie vergleicht ein Lebensmittel aus einer Pflanze mit rekombinanter DNA mit einem geeigneten konventionellen Gegenstück und berücksichtigt beabsichtigte wie unbeabsichtigte Veränderungen. Der Vergleich ist ein Ausgangspunkt der Sicherheitsbewertung, keine automatische Sicherheitsfeststellung bei Ähnlichkeit und kein Beweis für Nullrisiko. Toxizität, mögliche Allergenität, ernährungsrelevante Bestandteile und Stabilität des eingeführten Erbmaterials werden anhand produktspezifischer Daten beurteilt. ([Codex-Leitlinie](https://www.who.int/docs/default-source/food-safety/food-genetically-modified/cxg-045e.pdf), [WHO-Übersicht](https://www.who.int/news-room/questions-and-answers/item/FAQ-genetically-modified-foods))

### 5.2 Bewertung von Toxizität, Allergenität und Zusammensetzung

Welche Belege und Zusatzprüfungen nötig sind, hängt vom eingeführten Merkmal, der vorgesehenen Verwendung als Lebensmittel und dem vorhandenen Wissen ab. Es gibt keine identische Serie akuter Toxizitätstests für jedes GM-Lebensmittel und keine einheitliche, arzneimittelähnliche Studienfolge.

Eine mögliche Allergenität neu gebildeter Proteine wird anhand mehrerer Hinweise bewertet: Herkunftsorganismus, Ähnlichkeit zu bekannten Allergenen sowie Eigenschaften wie Verdaulichkeit und Hitzestabilität. Sequenzsuchen und Pepsin-Verdauung sind Hinweise, keine allein entscheidenden Allergietests. Eine allgemeine Vorschrift, jedes Protein müsse bei pH 1,2 binnen zwei Minuten vollständig abgebaut sein, gibt es nicht. Nährstoffe sowie relevante pflanzenspezifische toxische oder antinutritive Stoffe werden ebenfalls verglichen. ([Codex-Leitlinie](https://www.who.int/docs/default-source/food-safety/food-genetically-modified/cxg-045e.pdf))

### 5.3 Wissenschaftliche Belege einordnen

Der Bericht der US National Academies von 2016 fand keine belastbaren Belege für unterschiedliche Gesundheitsrisiken zwischen damals kommerziell verfügbaren gentechnisch veränderten und konventionell gezüchteten Kulturen. Zugleich verwies er auf Grenzen bei der Erkennung subtiler oder langfristiger Wirkungen. Die WHO erklärt, dass derzeit vermarktete GM-Lebensmittel Sicherheitsbewertungen bestanden haben, betont aber die Einzelfallprüfung. Daraus folgt keine bedingungslose Sicherheitsgarantie für alle Kulturen und Merkmale. ([National Academies 2016](https://www.nationalacademies.org/news/genetically-engineered-crops-experiences-and-prospects-new-report), [WHO](https://www.who.int/news-room/questions-and-answers/item/FAQ-genetically-modified-foods))

### 5.4 Was die Studien von Pusztai und Séralini zeigen können – und was nicht

Beide Studien werden in Debatten über die Sicherheit von GM-Lebensmitteln zitiert; Ergebnisse und Grenzen sind getrennt darzustellen:
- **Pusztais GM-Kartoffelstudie:** Die Rattenfütterung wurde 1999 als Forschungsbrief in *The Lancet* veröffentlicht. Die Royal Society beanstandete mehrere Aspekte von Planung, Durchführung und Analyse, riet von Schlussfolgerungen ab und fand keine überzeugenden Hinweise auf schädliche Wirkungen der getesteten Kartoffeln. Eine einzelne Studie könne keine allgemeinen Aussagen über GM-Lebensmittel tragen. Die Prüfung belegte weder eine Rücknahme des Artikels noch Proteinmangel als alleinige Erklärung. ([Royal Society](https://royalsociety.org/-/media/policy/publications/1999/10092.pdf#page=1), [PubMed](https://pubmed.ncbi.nlm.nih.gov/10533866/))
- **Séralinis NK603-Maisstudie:** Der Artikel von 2012 berichtete Tumore und Todesfälle bei Ratten nach NK603-Mais und/oder Roundup. Die Zeitschrift zog ihn 2013 zurück, weil die Daten laut Herausgeber nicht schlüssig und die Schlussfolgerungen nicht zuverlässig seien. EFSA hielt die Gruppen für zu klein, um Langzeit-Krebsrisiko oder Sterblichkeit zu beurteilen. Das belegt weder, dass GM-Mais die Tumore verursachte, noch einen Betrug. ([Rücknahmehinweis](https://www.prnewswire.com/news-releases/elsevier-announces-article-retraction-from-journal-food-and-chemical-toxicology-233754901.html), [EFSA](https://www.efsa.europa.eu/en/press/news/121128))

### 6.1 Cartagena-Protokoll und Biodiversität

Das Cartagena-Protokoll schafft einen internationalen Rahmen, um mögliche Auswirkungen des grenzüberschreitenden Transports lebender veränderter Organismen (LMOs) auf die Biodiversität zu behandeln. Das Verfahren der vorherigen Zustimmung nach Inkenntnissetzung gilt grundsätzlich vor der ersten beabsichtigten Verbringung zur absichtlichen Freisetzung in die Umwelt des Einfuhrstaats. Für Lebens- oder Futtermittel, Verarbeitung, Transit und eingeschlossene Nutzung gelten andere Regeln oder Ausnahmen. Nationale Anbau- und Einfuhrkontrollen richten sich nach Kultur, Zweck und Landesrecht. ([Artikel 7](https://www.cbd.int/biosafety/articles.shtml?a=cpb-07), [FAQ](https://bch.cbd.int/protocol/cpb_faq.shtml))

```mermaid
flowchart TD
BIO["Zentrale Fragen der Umwelt-Risikobewertung"]
BIO --> NT["Nichtzielwirkungen und tatsächliche Exposition"]
BIO --> GF["Genfluss über Pollen/Saat und Kreuzbarkeit"]
BIO --> RES["Resistenzentwicklung bei Unkräutern und Schädlingen"]
NT --> MON["Bt-Maispollen: Bewertung nach Merkmal und Region"]
GF --> ISO["Koexistenzmaßnahmen nach Kultur und lokalen Bedingungen"]
RES --> REF["Refugien und weitere Resistenzmaßnahmen"]
```

### 6.2 Nichtzielinsekten: Bt-Maispollen und Monarchfalter

Eine Laborstudie von 1999 berichtete Wirkungen auf Monarchfalterlarven, die mit Bt-Maispollen bestäubte Seidenpflanzen fraßen, und regte weitere Risikoprüfungen an. Spätere US-Forschung zeigte, dass Toxingehalt und Toxizität des Pollens je nach Bt-Event variieren; auch Expositionsmenge und -zeitpunkt unterscheiden sich örtlich. US-Bewertungen wichtiger kommerzieller Events stuften das Populationsrisiko unter den untersuchten Bedingungen als gering oder vernachlässigbar ein. Das bedeutet weder, dass Bt-Pollen für jedes Insekt harmlos ist, noch dass in allen Kulturen und Regionen kein Risiko besteht. ([EPA](https://www3.epa.gov/pesticides/chem_search/reg_actions/pip/regofbtcrops.htm), [National Academies](https://www.nationalacademies.org/read/10258/chapter/7))

Bt-Kulturen können in manchen Anbausystemen den Einsatz breit wirkender Insektizide senken. Die Folgen für Nichtzielorganismen und Biodiversität hängen jedoch von Kultur, Zielschädling, Region, Lebensraum und Alternativen ab; ein allgemeiner Zuwachs der Biodiversität auf allen Betrieben ist damit nicht belegt.

### 6.3 Genfluss und Auskreuzung

Ob Genfluss über Pollen oder Saatgut stattfindet und ob er relevant ist, hängt von der Biologie der Kultur, kreuzbaren Wildverwandten, lokaler Ökologie sowie Anbau und Transport ab. Fehlen kreuzbare Wildverwandte, gibt es keinen Genfluss zu solchen Arten; Pollenfluss zu nicht-GM-Sorten derselben Kultur und Saatgutbeimischung bleiben getrennte Möglichkeiten. Bei Soja ist der regionale Kontext wichtig, da die wilde Verwandte *Glycine soja* auch in Japan vorkommt.

Raps (*Brassica napus*) kann sich mit anderem Kulturraps und einigen Wildverwandten kreuzen; verschüttete Samen können verwilderte Pflanzen begründen. Häufigkeit des Genflusses und ökologische Folgen einer etablierten Herbizidtoleranz sind getrennt zu bewerten. Abstände und Koexistenzmaßnahmen richten sich nach Kultur, Region, Nutzung und Landesrecht; ein allgemeiner gesetzlicher Mindestabstand gilt nicht überall. ([USDA-APHIS-Rapsbewertung](https://www.aphis.usda.gov/sites/default/files/17_32101p_dea.pdf#page=74))

### 6.4 Herbizidresistente Unkräuter und Resistenzmanagement bei Bt

#### ① Herbizidresistente Unkräuter

Wiederholte Nutzung desselben Herbizids oder weniger Wirkmechanismen kann resistente Unkräuter selektieren. Glyphosatresistente Arten wurden in Anbaugebieten glyphosattoleranter Kulturen dokumentiert; bei Palmer-Amaranth zählt eine erhöhte Kopienzahl des EPSPS-Gens zu den Mechanismen. Resistenz hängt von Bekämpfung und Selektionsdruck ab, nicht allein vom Kulturmerkmal. Mehrfach tolerante Kulturen verhindern Resistenz nicht von selbst. Integriertes Unkrautmanagement kombiniert geeignete Wirkmechanismen, Fruchtfolge, Zwischenfrüchte und mechanische Verfahren. ([National Academies 2016](https://www.nationalacademies.org/read/23395/chapter/7))

#### ② Bt-Resistenz und Refugien

Nicht-Bt-Refugien liefern empfindliche Insekten, die sich mit resistenten Tieren aus Bt-Beständen paaren können und so die Ausbreitung bremsen. Ein vereinfachtes Hochdosis-Refugium-Modell setzt unter anderem seltene, rezessive Resistenz, ausreichende Wirkung bei Heterozygoten und Paarung zwischen Refugiumstieren und resistenten Überlebenden voraus. Fallen diese Bedingungen weg oder ändern sich Schädling und Merkmal, ändern sich die Ergebnisse.

Größe, Lage und Kultur im Refugium richten sich nach Schädling, Bt-Merkmal und örtlicher Regelung. Die aktuellen US-EPA-Vorgaben reichen je nach Kultur und Merkmal beispielsweise von 5 % bis 50 %. Ein Refugium verhindert Resistenz nicht dauerhaft garantiert; es ist Teil eines Managements mit geeigneter Planung, Einhaltung und Überwachung. ([EPA-Anforderungen](https://www.epa.gov/regulation-biotechnology-under-tsca-and-fifra/insect-resistance-management-bt-plant-incorporated), [EPA-Papier](https://www.epa.gov/sites/default/files/2018-07/documents/position_paper_07132018.pdf))

### 7.1 USA: Zuständigkeiten der Behörden
Der 1986 geschaffene Coordinated Framework verteilt die Aufsicht nach Verwendungszweck und gesetzlicher Zuständigkeit. USDA-APHIS erfasst bestimmte veränderte Organismen mit möglichen Risiken für die Pflanzengesundheit. Die FDA ist hauptsächlich für die Sicherheit von Lebens- und Futtermitteln zuständig; ihre Beratung zu neuen Pflanzensorten ist freiwillig, und es gibt keine allgemeine FDA-Vorabzulassung für jede neue Sorte. Die EPA reguliert pflanzeneigene Schutzstoffe (PIPs), etwa bestimmte Bt-Proteine, nach dem Pestizidrecht. Das US-System pauschal als rein „produktbasiert“ zu bezeichnen, greift daher zu kurz.

Ein Bundesgericht hob die SECURE-Regel des USDA von 2020 am 2. Dezember 2024 auf. APHIS nahm 2025 Genehmigungs- und damit verbundene Verfahren wieder auf. Die aufgehobene Regel ist daher nicht als geltendes Recht oder als pauschale Ausnahme für SDN-1-Pflanzen darzustellen.

### 7.2 EU: geltendes GMO-Recht und NGT-Verordnung 2026
Das EU-Gentechnikrecht, einschließlich der Richtlinie 2001/18/EG, berücksichtigt auch die Verfahren, mit denen Organismen erzeugt werden. Der Gerichtshof der Europäischen Union entschied 2018, dass Organismen aus neueren Mutageneseverfahren grundsätzlich unter das GMO-Recht fallen; für traditionell verwendete Verfahren mit langer Sicherheitsbilanz gilt eine Ausnahme.

Die Verordnung (EU) 2026/1388 trat am 16. Juli 2026 in Kraft und gilt ab dem 17. Juli 2028. Bis dahin bleiben Pflanzen und daraus hergestellte Lebens- und Futtermittel aus den erfassten gezielten Mutagenese- und Cisgeneseverfahren dem bisherigen GMO-Recht unterstellt. Die neue Verordnung schafft abgestufte Kategorien für bestimmte NGT-Pflanzen; sie befreit nicht bereits jetzt alle SDN-1-Pflanzen.

### 7.3 Japan: getrennte Umwelt-, Lebensmittel- und Kennzeichnungsregeln
Nach Japans Cartagena-Gesetz hängt die Einstufung eines genom-editierten Organismus unter anderem davon ab, ob nach der Bearbeitung außerhalb des Organismus verarbeitete Nukleinsäure verbleibt. Organismen ohne solche verbliebene Nukleinsäure gelten als außerhalb des LMO-Geltungsbereichs dieses Gesetzes. Für Landwirtschaft und Umwelt bitten Behörden Entwickler um Informationen und prüfen diese vor der Veröffentlichung; daraus folgt keine einheitliche gesetzliche Vorabmeldepflicht für jeden genom-editierten Organismus.

Nach dem aktuellen japanischen Verfahren konsultieren Entwickler vor der Meldung die Verbraucherbehörde. Für Produkte, für die eine Meldung erforderlich ist, muss diese vor dem Inverkehrbringen erfolgen. Lebensmittel im Anwendungsbereich der rekombinanten DNA-Technik benötigen eine Sicherheitsprüfung. Die Kennzeichnung ist getrennt geregelt: Als nicht unter die rekombinante DNA-Technik fallend eingestufte genom-editierte Lebensmittel unterliegen nicht der verpflichtenden GVO-Kennzeichnung; zusätzliche Verbraucherinformationen durch Unternehmen sind freiwillig.

Die Regeln können sich ändern; produktspezifische Entscheidungen sind bei den Behörden zu prüfen. Quellen: [APHIS und SECURE](https://www.aphis.usda.gov/biotechnology/court-vacatur-2020-biotechnology-regulations), [FDA](https://www.fda.gov/food/food-new-plant-varieties/programs-food-new-plant-varieties), [EPA](https://www.epa.gov/regulation-biotechnology-under-tsca-and-fifra/overview-plant-incorporated-protectants), [Europäische Kommission](https://food.ec.europa.eu/plants/new-genomic-techniques/legislation-plants_en), [MAFF Japan](https://www.maff.go.jp/j/syouan/nouan/carta/tetuduki/nbt_tetuzuki.html) und [japanische Verbraucherbehörde](https://www.caa.go.jp/policies/policy/standards_evaluation/bio/genome_edited_food/), [CAA genome-editing food labeling](https://www.caa.go.jp/policies/policy/food_labeling/quality/genome/assets/food_labeling_cms201_240401_03.pdf).

---

Quellen: [USDA-APHIS regulations](https://www.aphis.usda.gov/web/biotechnology/regulations).

## Kapitel 8: Verbraucherpsychologie, Kennzeichnung und Wissenschaftskommunikation

### 8.1 Risikowahrnehmung hängt nicht nur von Wahrscheinlichkeit ab
Menschen berücksichtigen auch mögliche Schadensschwere, Freiwilligkeit und Kontrolle, Vertrautheit, Vertrauen in Institutionen sowie die Verteilung von Nutzen und Lasten. Die Forschung zur Risikowahrnehmung beschreibt solche Faktoren; sie belegt nicht, dass Menschen mit Bedenken generell irrational oder voreingenommen sind. Bei gentechnisch veränderten Lebensmitteln sind Sicherheitsbelege zu einem konkreten Produkt von Fragen zu Vertrauen, Ethik und Agrarpolitik zu unterscheiden.

### 8.2 Wertende Sprache und „Ohne Gentechnik“-Angaben
Abwertende Begriffe wie „Frankenfood“ können eine komplexe Technik auf Bilder des Unnatürlichen verengen. Alle Seiten sollten Motive nicht unterstellen und Organisationen oder Unternehmen ohne Belege keines Fehlverhaltens beschuldigen. Eine „Ohne Gentechnik“-Angabe beschreibt ein Produkt nach einem bestimmten Kennzeichnungs- oder Prüfstandard und dessen Zutaten. Sie beweist für sich allein keinen Sicherheitsvorteil.

### 8.3 Freiwillige Kennzeichnung in Japan
Japans freiwillige Kennzeichnungsregeln wurden mit Wirkung zum 1. April 2023 geändert. Bei Soja, Mais und daraus hergestellten Lebensmitteln kann eine geeignete getrennte Erzeugung und Verteilung angegeben werden, wenn unbeabsichtigte Beimischungen höchstens 5 % betragen. Die Angabe „nicht gentechnisch verändert“ erfordert zusätzlich zu den Nachweisen der Trennung eine wissenschaftliche Prüfung, dass die betroffene Soja- oder Maiszutat keine GVO enthält. Die 5%-Regel gilt nicht einheitlich für alle anderen Kulturpflanzen.

### 8.4 Wissenschaft mit Kontext vermitteln
Wissen kann Einstellungen beeinflussen, bestimmt sie aber nicht allein; auch soziale und institutionelle Zusammenhänge sind relevant. Gute Kommunikation lädt zu Fragen ein und erklärt Belege, Grenzen, Unsicherheit, Nutzen und Regulierung, statt anzunehmen, einseitige Information löse alle Bedenken. Ein „Backfire-Effekt“ ist keine allgemeine Regel: In Korrektur-Experimenten stieg die Abhängigkeit von Fehlinformation unter normalen Bedingungen nicht; bei gezielt erzeugter Skepsis waren die Ergebnisse gemischt.

Quellen: [Risikowahrnehmung](https://doi.org/10.1126/science.3563507), [Risiko und Gefühle](https://doi.org/10.1111/j.0272-4332.2004.00433.x), [Wissen und Einstellungen](https://doi.org/10.1177/0963662504042690), [Experimente zu Korrekturen](https://pmc.ncbi.nlm.nih.gov/articles/PMC10317933/) und [japanische Kennzeichnungsregeln](https://www.caa.go.jp/policies/policy/food_labeling/quality/genetically_modified/).

---

## Kapitel 9: Klima, Ernährungssicherheit und Pflanzenforschung

### 9.1 Bevölkerung und Nahrungsmittelnachfrage
Die UN erwarten für 2050 etwa 9,7 Milliarden Menschen. Eine FAO-Prognose von 2017 schätzte, dass zur Deckung der Nachfrage 2050 rund 50 % mehr Nahrung, Futtermittel und Biokraftstoffe als 2012 erzeugt werden müssten. Werte unterscheiden sich je nach Basisjahr und Messgröße; dies ist kein einheitliches Mindestziel für die Produktion.

### 9.2 Klimaauswirkungen auf Kulturpflanzen
Der IPCC bewertet, dass der Klimawandel die Pflanzenproduktion bereits beeinflusst und Extremereignisse wie Hitze und Dürre die Ertragsrisiken erhöhen. Richtung und Ausmaß hängen von Kultur, Region, Entwicklungsphase, Wasser- und Bodenbedingungen sowie Anpassung ab. Eine einzelne Temperaturschwelle beschreibt nicht die Hitzeschäden aller Kulturen; ein fester Anteil versalzener Flächen sollte ebenfalls nicht verallgemeinert werden.

### 9.3 C4-Reis: Ziele und Forschungsstand
Forschende versuchen, biochemische Wege und Blattmerkmale der C4-Photosynthese in C3-Kulturen wie Reis einzubringen. Die vom C4-Reis-Projekt genannten Ertrags- und Wasservorteile sind Ziele oder Prognosen, keine allgemein erreichten Ergebnisse eines fertigen C4-Reises. Es gibt teilweise metabolische und anatomische Prototypen; die stabile Kombination der Merkmale und der Nachweis agronomischer Vorteile im Feld bleiben Herausforderungen.

### 9.4 Stickstoffdünger und biologische Fixierung
Die Ammoniakproduktion verursacht etwa 2 % des weltweiten Endenergieverbrauchs und bildet die Grundlage mineralischer Stickstoffdünger. Ungeeignetes Stickstoffmanagement kann zudem Klima und Wasserqualität belasten. Untersucht werden Symbiosen aus Leguminosen und Rhizobien in Getreide sowie stickstofffixierende Mikroben. Getreide ist dadurch noch nicht düngerunabhängig; Wirkungen mikrobieller Produkte hängen von Kultur, Boden, Klima, Bewirtschaftung und Versuchsanordnung ab.

### 9.5 Anpassung an Dürre und Salz
Merkmale von Spaltöffnungen, Wurzeln und Ionentransport werden züchterisch und gentechnisch untersucht. Toleranz hängt von Umwelt und Entwicklungsphase ab und kann mit Ertrag oder Wachstum in Konflikt stehen. Ein einzelnes Gen macht eine Pflanze nicht automatisch „dürrefest“ oder für Meerwasserbewässerung geeignet; Feldleistung und Umweltwirkungen müssen geprüft werden.

Quellen: [UN-Bevölkerungsprognose](https://www.un.org/en/desa/world-population-reach-8-billion-15-november-2022), [FAO](https://www.fao.org/3/i6583e/i6583e.pdf), [IPCC](https://www.ipcc.ch/report/ar6/wg2/chapter/chapter-5/), [Ziele des C4-Reis-Projekts](https://c4rice.com/project-goal/), [Projektmeldungen](https://c4rice.com/our-news/) und [IEA-Ammoniakbericht](https://www.iea.org/reports/ammonia-technology-roadmap/executive-summary).

---

## Kapitel 10: Forschung zu Genomeditierung und Molecular Farming

### 10.1 De-novo-Domestikation von Wildpflanzen
Forschende haben mit CRISPR mehrere domestikationsbezogene Genorte in Wildtomaten bearbeitet, um Kulturmerkmale hinzuzufügen und nützliche Wildmerkmale teilweise zu erhalten. Zwei Studien von 2018 berichteten veränderte Frucht- und Pflanzenmerkmale; in getesteten Linien blieben auch Krankheitsresistenz oder Salztoleranz erhalten. Das sind Machbarkeitsnachweise an editierten Generationen, keine in einer Generation fertiggestellten Handelssorten, die modernen Tomaten entsprechen. Ertrag, Qualität und Stabilität müssen weiter in Züchtung und Feldversuchen geprüft werden.

### 10.2 Molecular Farming: Proteine aus Pflanzen
Molecular Farming nutzt Pflanzen oder Pflanzenzellen zur Herstellung von Arznei- und Lebensmittelproteinen. Das ist eine mögliche Plattform, aber nicht automatisch schneller oder billiger. Reinigung, gleichbleibende Herstellung, Sicherheits- und Wirksamkeitsprüfung, Zulassung und Skalierung bleiben Herausforderungen.

Kanada ließ 2022 den mit pflanzenbasierten virusähnlichen Partikeln hergestellten COVID-19-Impfstoff Covifenz zu; auf Antrag des Herstellers wurde die Zulassung im März 2023 aufgehoben. Eine Herstellung in Pflanzen bedeutet nicht automatisch dauerhafte Versorgung oder Nutzung. Auch pflanzenproduzierte Antikörper und alternative Lebensmittelproteine müssen produktspezifisch bewertet werden.

Quellen: [De-novo-Domestikation von Tomaten (2018)](https://www.nature.com/articles/nbt.4272), [Genomeditierung von Wildtomaten (2018)](https://www.nature.com/articles/nbt.4273) und [Health Canada: Covifenz-Status](https://covid-vaccine.canada.ca/covifenz/product-details).

---

## Fazit: Synthese aus wissenschaftlicher Vernunft und ökologischer Resilienz

Die Pflanzenbiotechnologie bietet Verfahren, um Merkmale zu untersuchen und zu entwickeln, die mit anderen Züchtungsmethoden schwerer erreichbar sein können. Welche Eigenschaften und Vorteile entstehen, hängt jedoch von Kulturart, Merkmal, Umwelt und Anbaubedingungen ab. Sicherheit und Umweltwirkungen sollten daher für jedes Produkt und seine vorgesehene Verwendung bewertet und nach der Einführung weiter beobachtet werden. Herausforderungen bei Ernährung, Klima und Nachhaltigkeit erfordern eine Kombination aus Pflanzenzüchtung, landwirtschaftlicher Praxis, fairem Zugang und dem Schutz von Ökosystemen.
