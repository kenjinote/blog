---
slug: content-credentials-c2pa-explained
title: "Content Credentials und C2PA: Die Herkunft von AI-Bildern mit Kryptographie beweisen"
description: "C2PA zeichnet Herkunftsbehauptungen auf und macht sie überprüfbar; die Technik beurteilt Inhalte nicht selbst als wahr oder falsch."
categories: ["technology", "security"]
tags: ["tech", "security", "c2pa", "ai"]
date: 2026-09-25T16:29:55+09:00
image: eyecatch.jpg
---

## 1. Hintergrund der Content Authenticity Initiative (CAI) und C2PA

In den letzten Jahren haben Synthesetechnologien für Bilder, Audio und Video durch generative KI rasante Fortschritte gemacht. Während diese technologische Innovation Schöpfern neue Ausdrucksmittel bietet, erleichtert sie auch die Generierung extrem ausgeklügelter Deepfakes, was zu einem gesellschaftlichen Problem geworden ist, das die Integrität des Informationsraums bedroht. Angesichts der Bedenken hinsichtlich der Verbreitung von Fake News, Betrug und der Manipulation der öffentlichen Meinung ist es zu einer dringenden Aufgabe geworden, die Zuverlässigkeit digitaler Inhalte zu gewährleisten.

Um diesem Problem zu begegnen, gründete Adobe 2019 die "Content Authenticity Initiative (CAI)". Die CAI will die Aufzeichnung und Überprüfung der Herkunft erleichtern, statt über den "Wahrheitsgehalt" von Medien zu urteilen. 2021 gründeten Adobe, Arm, Intel, Microsoft und Truepic gemeinsam die "Coalition for Content Provenance and Authenticity (C2PA)", um offene technische Spezifikationen für die Aufzeichnung und Überprüfung von Herkunftsinformationen zu entwickeln. Die CAI unterstützt eine Gemeinschaft und Open-Source-Werkzeuge; die C2PA entwickelt den technischen Standard.

## 2. Erkennung (Detection) vs. Herkunft (Provenance)

Bei den Maßnahmen gegen Deepfakes werden Ansätze im Allgemeinen in zwei Kategorien unterteilt: "Erkennung" und "Herkunftsnachweis".

**Erkennung (Detection)** ist eine Methode, bei der Bildanalysetechnologien und KI-Modelle verwendet werden, um im Nachhinein zu analysieren, ob Inhalte Spuren künstlicher Manipulation (unnatürliche Pixelgrenzen, Lichtreflexionen, die den Gesetzen der Physik widersprechen, usw.) aufweisen. Die Entwicklung der Generierungstechnologien hat jedoch die Form eines "Katz-und-Maus-Spiels" angenommen, das die Erkennungstechnologien ständig übertrifft, und es gilt als mathematisch schwierig, Fakes, die mit unbekannten Algorithmen generiert wurden, zu 100 % zu erkennen.

Der C2PA-Ansatz zur **Aufzeichnung und Überprüfung der Herkunft** signiert Behauptungen und Verarbeitungsschritte, die mit einem Inhalt verknüpft sind, kryptographisch, damit spätere Änderungen erkennbar sind. Eine Signatur hilft, die Integrität der aufgezeichneten Behauptungen und die Berechtigung des Unterzeichners zu überprüfen; sie beweist weder die Wahrheit eines dargestellten Ereignisses noch die Vollständigkeit des Datensatzes. In üblichen Arbeitsabläufen werden diese Informationen als Metadaten mit dem Inhalt verknüpft, die verloren gehen können. Manche Implementierungen kombinieren das mit Wasserzeichen; die Verfahren ersetzen einander nicht zwangsläufig.

## 3. C2PA-Datenstruktur: Manifest Store, Ingredients, Assertions

In den C2PA-Spezifikationen werden die Herkunftsinformationen von Inhalten in einer Datenstruktur namens "Manifest" gekapselt. Wenn mehrere Bearbeitungsverläufe vorliegen, werden diese als "Manifest Store" zusammengefasst.

- **Manifest Store**: Ein Container für Manifeste, die mit einem Asset verknüpft sind. Üblicherweise gilt das letzte Manifest als aktiv. Manifeste, die zu den verwendeten Ingredients gehören, können ebenfalls erhalten bleiben.
- **Manifest**: Eine Sammlung von Informationen über ein einzelnes Erstellungs- oder Bearbeitungsereignis.
- **Assertions**: Einzelne Aussagen über ein Asset, die in einem Manifest enthalten sind. Beispiele sind Angaben zu Werkzeugen oder Kameras, Bearbeitungsaktionen und kryptographische Bindungen an den Inhalt. Welche Angaben aufgezeichnet werden, hängt vom Generator und Arbeitsablauf ab; Ersteller, Standort oder ein KI-Kennzeichen sind nicht zwingend enthalten.
- **Ingredients**: Herkunftsinformationen der während der Bearbeitung verwendeten Materialien (wie z.B. das übergeordnete Bild). Wenn mehrere Bilder kombiniert werden, wird jedes Bild als Ingredient im Manifest aufgezeichnet und bildet einen komplexen Abstammungsbaum.

Der Manifest Store wird im **JUMBF**-Format serialisiert; viele standardisierte Assertions werden gemäß der Spezifikation als CBOR serialisiert. Einige Assertions verwenden JSON oder JSON-LD. Die C2PA-Herkunftsdaten insgesamt werden also nicht ausschließlich in JSON-LD beschrieben.

```mermaid
graph TD
    A["Original Photo (Manifest A)"] -- "Ingredient" --> C["Edited Image (Manifest C)"]
    B["AI Generated Element (Manifest B)"] -- "Ingredient" --> C
    C -- "Published" --> D["Final Content with Manifest Store"]
```

## 4. Kryptographische Bindung: Hashes und Manipulationserkennung

Ein wichtiges Merkmal von C2PA ist, dass Aussagen in einem Manifest kryptographisch an ein Asset gebunden werden. Ein Standardmanifest enthält eine feste Bindung (hard binding), die je nach Dateiformat die Daten oder Struktur des Assets prüft. Hash-Funktionen erkennen Änderungen; sie verhindern eine Manipulation nicht.

Die feste Bindung hasht die relevanten Teile des Assets. Der Claim enthält Verweise auf Assertions und deren Hashes; die Claim Signature signiert den Claim. Die Validierungsdetails hängen vom Dateiformat und Assertion-Typ ab. Ein **Merkle-Baum (Merkle Tree)** ist keine universelle Struktur, die für alle C2PA-Bilder oder Ingredients erforderlich ist; er wird beispielsweise von manchen Hash-Verfahren für BMFF-Medien verwendet.

Werden Daten, die von einer Bindung oder signierten Aussage abgedeckt sind, nach dem Signieren geändert, schlägt die Prüfung der Bindung oder Signatur fehl. Für diese Prüfung ist ein C2PA-fähiger Validator erforderlich; Darstellung und Vertrauensbewertung hängen auch von dessen Implementierung und Konfiguration ab.

## 5. Public-Key-Infrastruktur (PKI) und digitale Signaturen

Zusätzlich zur Gewährleistung der Datenkonsistenz durch Hash-Werte werden digitale Signaturen verwendet, um zu beweisen, dass das Manifest von einer "vertrauenswürdigen Entität (Software, Kameragerät oder Signaturdienst)" erstellt wurde.

C2PA verwendet **X.509-Zertifikate** als Nachweise für Unterzeichner. Zu den von der Spezifikation unterstützten Algorithmen zählen ECDSA, RSA-PSS und Ed25519; die aktuelle Spezifikation umfasst auch den postquanten Signaturalgorithmus ML-DSA. Welche Nachweise und Algorithmen akzeptiert werden, hängt von der Spezifikationsversion und der Richtlinie des Validators ab.

1. **Signaturerstellung**: Der Generator signiert den Claim mit einem privaten Schlüssel. Signieren ist keine Verschlüsselung und verbirgt keine Informationen.
2. **Nachweise**: Mit der Signatur wird ein Nachweis verknüpft, der den öffentlichen Schlüssel des Unterzeichners enthält. Bei X.509-Zertifikaten können auch die Zertifikatskette und Sperrinformationen geprüft werden.
3. **Validierung**: Ein Validator prüft Signatur und Bindung und bewertet den Unterzeichner anhand seiner konfigurierten Vertrauensanker und Richtlinien. C2PA schreibt weder eine universelle Trust List noch eine für alle Validatoren einheitliche Vertrauensrichtlinie vor.

Eine akzeptierte Signatur kann zeigen, dass der Claim mit einem Schlüssel signiert wurde, der zu einem Nachweis gehört, und dass abgedeckte Daten seit der Signatur nicht geändert wurden. Sie beweist weder mathematisch die Wahrheit einer Behauptung über ein Produkt oder Aufnahmeverfahren noch, dass die reale Szene genau erfasst wurde.

## 6. Hardwareintegration: Signatur bei der Aufnahme und Schutz der Schlüssel

Nicht nur Signaturen auf Softwareebene (z. B. beim Exportieren aus einer Bildbearbeitungssoftware), sondern auch Implementierungen von C2PA auf Hardwareebene am Erfassungsgerät, dem "Ursprung" der Informationen, werden als wichtig erachtet.

In manchen Aufnahmeabläufen kann ein kompatibles Gerät Herkunftsinformationen zum Aufnahmezeitpunkt signieren. Eine Implementierung kann Schlüssel mit sicherer Hardware oder einer TEE schützen; die C2PA-Spezifikation schreibt jedoch weder eine bestimmte Kamerarchitektur noch eine bestimmte Schlüsselschutzmethode vor.

Eine Signatur zum Aufnahmezeitpunkt kann eine überprüfbare Aussage über den Unterzeichner oder den Aufnahmeablauf liefern. Für sich allein garantiert sie weder, dass die reale Szene genau erfasst wurde, noch dass das Bild später nicht auf anderem Weg bearbeitet wurde.

## 7. Einbettungsmethode: JUMBF (JPEG Universal Metadata Box Format)

Wie werden der generierte Manifest Store und die kryptographische Signatur in der Datei gespeichert? Um eine Vielzahl von Dateiformaten (JPEG, PNG, WebP, MP4 usw.) zu unterstützen, verwendet C2PA **JUMBF (ISO/IEC 19566-5)**, ein standardisiertes Containerformat.

JUMBF ist ein Standard, der hierarchische und erweiterbare Metadaten-Boxen (Boxes) in Binärdaten definiert.
Bei JPEG wird der C2PA Manifest Store beispielsweise als JUMBF in `APP11`-Markersegmenten eingebettet. Software ohne C2PA-Unterstützung erkennt diese Daten möglicherweise nicht; Auswirkungen auf die Anzeige und den Erhalt der Metadaten hängen daher von der Implementierung ab.

## 8. Reale Akzeptanz und Herausforderungen (Real-world Adoption)

Die C2PA-Unterstützung entwickelt sich in Kreativwerkzeugen, Kameras, Validatoren und Verteilungsdiensten weiter. Umfang und für Nutzer sichtbare Hinweise unterscheiden sich je nach Produkt. Dass eine Datei Herkunftsdaten enthält und Plattformen Lesern eine einheitliche Erklärung anzeigen, sind zwei verschiedene Herausforderungen. Die Verbreitung ändert sich; Aussagen zur Unterstützung eines bestimmten Produkts sollten offizielle Informationen und ein Prüfdatum nennen.

Eine Herausforderung ist der Verlust von Metadaten durch Neukomprimierung, Formatkonvertierung oder Datenschutzverarbeitung. Dadurch können Herkunftsinformationen aus der Datei nicht mehr verfügbar sein. Die Verarbeitung unterscheidet sich je nach Dienst; eine Entfernung findet also nicht immer statt. C2PA umfasst Soft Bindings zum Auffinden abgeleiteter Versionen sowie Mechanismen für Verweise auf externe Herkunftsdaten, garantiert aber keine Wiederherstellung der ursprünglichen Herkunft.

## 9. Schwachstellen und Abhilfemaßnahmen (Vulnerabilities and Mitigations)

Obwohl C2PA als kryptographische Technologie robust ist, sind für das Gesamtsystem mehrere Angriffsvektoren vorstellbar.

1. **Analoges Loch (Analog Hole)**: Der Akt des Anzeigens eines Bildes, das mit einer C2PA-kompatiblen Kamera aufgenommen wurde, auf einem Monitor und das erneute Abfotografieren mit einer anderen Kamera. Oder der Akt des Aufnehmens eines Screenshots eines Bildes mit einer C2PA-Signatur. Dadurch wird die Herkunft unterbrochen.
   * **Abhilfemaßnahme**: Manche Ansätze kombinieren Wasserzeichen mit Soft Bindings. Sie können dabei helfen, mögliche Herkunftsdaten zu finden, garantieren aber weder eine exakte Übereinstimmung noch die Wiederherstellung des ursprünglichen Datensatzes. Wasserzeichen können beim Kopieren oder Konvertieren ebenfalls verloren gehen oder fälschlich erkannt werden.
2. **Kompromittierung von Zertifikaten**: Wenn der zum Signieren verwendete private Schlüssel durchsickert, kann ein böswilliger Akteur gefälschte Herkunftsinformationen hinzufügen, indem er sich als legitimes Tool ausgibt.
   * **Abhilfemaßnahme**: Nachweise gemäß der Vertrauensinfrastruktur auf Sperrung prüfen und Mechanismen zur Validierung des Signaturzeitpunkts verwenden. Methoden und Ergebnisse hängen vom Nachweis, der Trust List und den Richtlinien des Validators ab; nicht alle Validatoren verwenden dieselben Sperrinformationen.
3. **Missbrauch der UI/UX**: Die Ausnutzung der Tatsache, dass Benutzer dem grünen Häkchen (dem Content-Credentials-Symbol) bedingungslos vertrauen, um ein scheinbar korrektes, aber inhaltlich leeres Manifest anzuhängen.
   * **Abhilfemaßnahme**: Viewer sollten die Ergebnisse für Signatur, Bindung und Vertrauensbewertung getrennt anzeigen und eine gültige Signatur nicht als Beweis für die Wahrheit des Inhalts darstellen.

## 10. Zukünftige Spezifikationen und Ausblick (Future Specs)

Die C2PA-Spezifikationen werden laufend weiterentwickelt. Der Status der folgenden Funktionen sollte anhand der Spezifikationsversion und ihrer Implementierungen geprüft werden, statt sie pauschal als Zukunftsvorhaben darzustellen.

- **Soft Binding**: Verfahren wie Perceptual Hashes und Wasserzeichen können ein Manifest mit einer abgeleiteten Version verknüpfen, deren Bits abweichen. Sie ersetzen feste Bindungen (hard bindings) nicht als Integritätsnachweis; mögliche Fehlzuordnungen müssen berücksichtigt werden.
- **Video und Live-Medien**: Spezifikationen für Video und Live-Medien liegen ebenfalls vor. Unterstützte Codecs sowie Funktionen zum Erzeugen und Validieren hängen von der Spezifikationsversion und der Produktimplementierung ab.
- **Datenschutz und Schwärzung (Redaction)**: Ein nachfolgender Claim kann einige Assertions schwärzen. Die verborgenen Informationen sind bei der Validierung normalerweise nicht lesbar; die Schwärzung beweist jedoch weder ihren Inhalt noch ihre Richtigkeit.

## Zusammenfassung

Content Credentials und C2PA entscheiden nicht, ob ein Medium wahr ist. Es sind Spezifikationen, um Herkunftsbehauptungen und Signaturen zu Inhalten aufzuzeichnen und zu validieren. Hashes und digitale Signaturen helfen, die Integrität aufgezeichneter Informationen und die Nachweise der Unterzeichner zu prüfen. Sie garantieren jedoch nicht automatisch, dass der Datensatz korrekt oder vollständig ist oder ein reales Ereignis so stattgefunden hat, wie es dargestellt wird. Nutzer sollten prüfen, was behauptet wird, wer es signiert hat und welche Informationen nicht aufgezeichnet wurden.

## Quellen

- [C2PA Technical Specification 2.5](https://spec.c2pa.org/specifications/specifications/2.5/specs/C2PA_Specification.html)
- [C2PA Content Credentials](https://spec.c2pa.org/specifications/specifications/2.5/specs/ContentCredentials.html)
- [Content Authenticity Initiative: How it works](https://contentauthenticity.org/how-it-works)
