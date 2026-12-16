---
title: 'Deepfakes und Informationskompetenz: Erkennungsmethoden und ihre Grenzen'
slug: 'deepfake-info-literacy'
date: "2026-09-12T12:00:00+09:00"
image: 'img/eyecatch.jpg'
math: true
mermaid: true
categories: ["security", "ai", "society"]
tags: ["Deepfake", "GAN", "C2PA", "Information Literacy"]
description: 'Ein Überblick über synthetische Medien, Forschung zu Frequenz- und rPPG-Erkennung, die Grenzen forensischer Werkzeuge und die Rolle von C2PA-Herkunftsinformationen.'
---

# Einleitung: Eine Ära, in der die Grenzen zwischen Realität und Fiktion verschwimmen

Generative KI wird heute häufig zum Erstellen und Bearbeiten von Text, Audio, Bildern und Videos eingesetzt. Diese Technologien unterstützen kreative Arbeit, doch ihr Missbrauch birgt auch Risiken, etwa synthetische Medien, die Personen imitieren oder für echte Ereignisse gehalten werden. Dieser Artikel behandelt die Technik hinter „Deepfakes“, darunter synthetische und manipulierte Medien, sowie Erkennungsmethoden und deren Grenzen.

Zu den Missbrauchsbeispielen gehören nachgeahmte Reden, Betrug unter dem Namen von Unternehmensleitungen und nicht einvernehmliche sexuelle Bild- oder Videoinhalte. Auswirkungen wie die Verbreitung falscher Informationen unterscheiden sich je nach Fall und Kontext. Man sollte nicht ohne Weiteres annehmen, synthetische Medien allein hätten ein bestimmtes politisches oder gesellschaftliches Ergebnis verursacht.

Ein realistisch wirkendes Bild oder Video belegt weder seine Herkunft noch die Wahrheit seiner Aussagen. Dieser Artikel erläutert die Herstellung synthetischer Medien, untersuchte forensische Verfahren und ihre Grenzen sowie die Rolle von Herkunftsinformationen wie C2PA, ergänzt durch Formeln und Codebeispiele. Das Ergebnis eines Detektors kann für sich genommen nicht feststellen, ob ein Medium echt ist.

---

# 1. Der Mechanismus der generativen KI, der Deepfakes antreibt

Um Deepfakes zu verstehen, muss man zunächst die Mechanismen der generativen KI kennen, auf der sie basieren. Derzeit sind die beiden repräsentativen Architekturen zur Generierung von hochauflösenden Bildern und Videos "GAN (Generative Adversarial Networks)" und "Diffusion Models (Diffusionsmodelle)".

## 1.1 Generative Adversarial Networks (GAN)

GAN, das 2014 von Ian Goodfellow und anderen vorgeschlagen wurde, war der Auslöser der Deepfake-Technologie. Bei GAN übernehmen zwei neuronale Netze die Rollen eines "Fälschers" und eines "Polizisten", und indem sie miteinander konkurrieren (Adversarial Learning), generieren sie extrem realistische Daten.

- **Generator ($G$)**: Nimmt zufälliges Rauschen (latente Variable $z$) als Eingabe auf und generiert täuschend echte Daten (wie Bilder).
- **Diskriminator ($D$)**: Bestimmt, ob die eingegebenen Daten "echt (Real)" aus einem tatsächlichen Datensatz stammen oder "falsch (Fake)", also vom Generator erstellt wurden.

Diese beiden Netzwerke lernen durch die Optimierung einer Verlustfunktion, die als folgendes Minimax-Spiel formuliert ist:

$$
\min_G \max_D V(D, G) = \mathbb{E}_{x \sim p_{data}(x)}[\log D(x)] + \mathbb{E}_{z \sim p_{z}(z)}[\log(1 - D(G(z)))]
$$

Hier steht $x$ für reale Daten und $z$ für eine latente Variable (Rauschen). Der Diskriminator $D$ maximiert das Ziel, während der Generator $G$ es zu minimieren versucht, um den Diskriminator zu täuschen. Die Gleichung beschreibt das Trainingsziel; sie garantiert weder die Konvergenz zu einem Nash-Gleichgewicht noch, dass generierte Ausgaben stets von echten Daten ununterscheidbar sind.

```mermaid
flowchart LR
    Z["Latente Variable Z"] --> G["Generator"]
    G --> F["Generiertes Bild (Fake)"]
    R["Echtes Bild (Real)"] --> D["Diskriminator"]
    F --> D
    D --> O["Wahr/Falsch-Bewertung (Real/Fake)"]
    O -.->|"Loss Feedback"| G
    O -.->|"Loss Feedback"| D
```

## 1.2 Diffusionsmodelle (Diffusion Models)

In den letzten Jahren werden Diffusionsmodelle häufig zur Bilderzeugung eingesetzt und kommen in Systemen wie Midjourney und Stable Diffusion zum Einsatz. Die Leistung hängt vom Modell und der jeweiligen Aufgabe ab. Diese Modelle umfassen einen Vorwärtsprozess, der den Daten schrittweise Rauschen hinzufügt, und einen Rückwärtsprozess, der aus Rauschen Daten erzeugt.

Im **Vorwärts-Diffusionsprozess (Forward Process)** wird einem sauberen Bild $x_0$ in jedem Zeitschritt $t$ Gaußsches Rauschen hinzugefügt. Dieser Prozess wird als [Markov-Kette](https://kenji.blog/de/p/markov-chain/) durch die folgende Formel ausgedrückt:


Weitere Grundlagen zu diesen Konzepten: [Gaußsches Rauschen](https://kenji.blog/de/p/gauss/).

$$
q(x_t | x_{t-1}) = \mathcal{N}(x_t; \sqrt{1 - \beta_t} x_{t-1}, \beta_t \mathbf{I})
$$

Hier ist $\beta_t$ ein Planparameter, der die Varianz des Rauschens steuert. Nach ausreichend vielen Schritten $T$ wird $x_T$ zu völlig zufälligem Rauschen.

Im **Rückwärts-Diffusionsprozess (Reverse Process)** lernt ein neuronales Netzwerk (üblicherweise eine U-Net-Architektur), das Rauschen aus dem verrauschten Bild $x_t$ vorherzusagen und den vorherigen Schritt $x_{t-1}$ wiederherzustellen. Durch Kombination dieses Prozesses mit einer Konditionierung (wie einem Text-Prompt) wird es möglich, beliebige Bilder von Null (Rauschen) an zu generieren.

---

# 2. Digitale Forensik: Hinweise in synthetischen und manipulierten Medien

Bei der Erkennung synthetischer und manipulierter Medien werden unter anderem Pixelstatistiken, Frequenzanteile, zeitliche Konsistenz sowie die Synchronität von Audio und Video untersucht. Es gibt kein einzelnes Artefakt, das in jedem generierten Inhalt auftreten muss. Die Erkennungsleistung hängt von Generator, Trainingsdaten, Kompression, Bearbeitung und weiteren Bedingungen ab und kann bei unbekannten Verfahren oder Medien aus der Praxis sinken. NIST nennt die Generalisierung auf unbekannte Generatoren und die Robustheit gegenüber Nachbearbeitung als Herausforderungen.

## 2.1 Frequenzbereichsanalyse und DCT (Diskrete Kosinustransformation)

Die Frequenzanalyse ist eine von mehreren Methoden, die zur Erkennung generierter oder manipulierter Bilder untersucht werden. Einige Erzeugungsmethoden oder Verarbeitungsschritte können Frequenzmuster hervorbringen; diese unterscheiden sich jedoch je nach Modell und Nachbearbeitung und treten nicht bei jedem GAN oder Diffusionsmodell auf. Auch natürliche Bilder enthalten hochfrequente Komponenten.

Häufig wird die **Diskrete Kosinustransformation (Discrete Cosine Transform, DCT)** verwendet, um dies zu erkennen. Die DCT stellt Bilder als Addition von Kosinuswellen unterschiedlicher Frequenzen dar. Die Formel für die 2D-DCT lautet wie folgt:

(Die Normierungsfaktoren sind hier weggelassen.)

$$
X_{k_1, k_2} = \sum_{n_1=0}^{N_1-1} \sum_{n_2=0}^{N_2-1} x_{n_1, n_2} \cos\left[\frac{\pi}{N_1}\left(n_1 + \frac{1}{2}\right)k_1\right] \cos\left[\frac{\pi}{N_2}\left(n_2 + \frac{1}{2}\right)k_2\right]
$$

In einigen Datensätzen unterscheiden sich die Frequenzstatistiken generierter und natürlicher Bilder; das Muster hängt jedoch von den Daten ab und kann sich durch Komprimierung oder Größenänderung verändern. Der folgende Python-Code berechnet die Summe der Absolutwerte hochfrequenter Koeffizienten (ein L1-Merkmal). Er ist kein Detektor und erlaubt keinen direkten Vergleich von Bildern mit unterschiedlicher Größe oder Vorverarbeitung.

```python
import cv2
import numpy as np
import scipy.fftpack

def extract_high_frequency_features(image_path):
    # Bild laden und in Graustufen umwandeln
    img = cv2.imread(image_path, cv2.IMREAD_GRAYSCALE)
    if img is None:
        raise ValueError("Image not found")
    
    # 2D Diskrete Kosinustransformation (DCT) anwenden
    # Zuerst 1D-DCT auf die Zeilen, dann 1D-DCT auf die Spalten anwenden
    dct_result = scipy.fftpack.dct(scipy.fftpack.dct(img.T, norm='ortho').T, norm='ortho')
    
    # Hochfrequente Komponenten extrahieren (niederfrequente Komponenten oben links maskieren und nullen)
    rows, cols = dct_result.shape
    mask = np.ones((rows, cols))
    
    # Im oberen linken Bereich jeweils 10 % der Zeilen und Spalten maskieren (etwa 1 % der Fläche)
    mask[:int(rows*0.1), :int(cols*0.1)] = 0
    
    high_freq_features = dct_result * mask
    
    # Summe der Absolutwerte hochfrequenter Koeffizienten (L1-Merkmal) berechnen
    high_freq_l1 = np.sum(np.abs(high_freq_features))
    
    return high_freq_l1


```

Frequenzmerkmale sind mögliche Hinweise, die zusammen mit weiterer Evidenz bewertet werden können. Das bedeutet nicht, dass jeder Generator ein bestimmtes Muster verfehlt oder ein einfacher Einzelwert generierte Bilder sicher erkennt.

---

# 3. Biologische Signale in Videos: Möglichkeiten und Grenzen von rPPG

Für Videos untersuchen Forschende die Fernphotoplethysmographie (rPPG), die aus Farbänderungen in Gesichtsbereichen ein Pulssignal schätzt, als möglichen ergänzenden Hinweis für die Erkennung.

Änderungen des Blutvolumens mit jedem Herzschlag verursachen kleine Veränderungen des von der Haut reflektierten Lichts. rPPG ist ein Forschungsgebiet, das dieses Signal berührungslos aus Kameraaufnahmen schätzt. Beleuchtung, Kopfbewegungen, Kameraeigenschaften, Kompression und Hautton können die Schätzung beeinflussen; ein einzelner Farbkanal liefert daher nicht immer ein stabiles Pulssignal.

Das Grundmodell der rPPG, basierend auf Lichtabsorption und -reflexion, wird durch das Beer-Lambert-Gesetz wie folgt ausgedrückt:

$$
I(t) = I_0(t) e^{-\left( \mu_{dc} + \mu_{ac}(t) \right) d}
$$

Hier ist $I(t)$ die von der Kamera beobachtete Lichtintensität, $I_0(t)$ die Lichtquellenintensität, $\mu_{dc}$ der Lichtabsorptionskoeffizient aufgrund des statischen Gewebes, $\mu_{ac}(t)$ der dynamische Lichtabsorptionskoeffizient aufgrund von Blutflussänderungen (Herzschlag) und $d$ die optische Weglänge.

Ein Gesichtspulssignal bleibt in einem Gesichtsvideo nicht zwangsläufig als biologisches Signal konsistent; die Ergebnisse hängen von der Manipulationsmethode und den Videobedingungen ab. Ein schwaches rPPG-Signal allein belegt nicht, dass ein Video gefälscht ist. Forschungen haben außerdem Angriffe auf die Pulsschätzung durch periodische digitale Änderungen am Video oder periodische Beleuchtung gezeigt. Bei Bewertungen müssen daher Beleuchtung, Bewegung, Kompression und weitere Bedingungen berücksichtigt werden.

```mermaid
flowchart LR
    V["Eingabevideo (Video Stream)"] --> F["Gesichtserkennung & Tracking (Face Tracking)"]
    F --> R["Extraktion des interessierenden Bereichs (ROI Extraction)"]
    R --> S["Spatial Pooling"]
    S --> B["Bandpassfilter (Bandpass Filter)"]
    B --> H["Herzschlagsignal-Extraktion (Heartbeat Signal)"]
    H --> A["Zusätzliche Bewertung mit weiteren Belegen"]
```

Das folgende Beispiel erstellt eine einfache Farb-Zeitreihe aus einem Video. Es lässt die Verfolgung eines Gesichtsbereichs, die Beleuchtungskorrektur und das Auslesen der tatsächlichen Bildrate aus; es eignet sich weder für medizinische Zwecke noch zur Einstufung eines Mediums als echt oder gefälscht.

```python
import cv2
import numpy as np
from scipy import signal

def extract_rppg_signal(video_path):
    cap = cv2.VideoCapture(video_path)
    green_signals = []
    
    while cap.isOpened():
        ret, frame = cap.read()
        if not ret:
            break
            
        # 1. Gesichtserkennung und ROI (Region of Interest: z. B. Stirn oder Wangen) extrahieren
        # roi = detect_face_and_extract_roi(frame)
        # Zur Vereinfachung verwenden wir hier den mittleren Teil des gesamten Frames als ROI
        h, w = frame.shape[:2]
        roi = frame[int(h*0.3):int(h*0.6), int(w*0.4):int(w*0.6)]
        
# OpenCV frames are BGR-ordered by default; index 1 selects the green channel
# Some rPPG methods use the green channel; signal quality depends on recording conditions
        g_channel = roi[:, :, 1]
        
        # 3. Spatial Pooling (Berechnung des Mittelwerts)
        mean_g = np.mean(g_channel)
        green_signals.append(mean_g)
        
    cap.release()
    
    if len(green_signals) == 0:
        return None
        
    # 4. Rauschunterdrückung durch Bandpassfilter
    # Das menschliche Herzfrequenzband (z.B. 0,7 Hz - 2,5 Hz = 42 - 150 bpm) extrahieren
    fps = 30.0 # Angenommene Bildrate
    nyquist = 0.5 * fps
    low = 0.7 / nyquist
    high = 2.5 / nyquist
    b, a = signal.butter(3, [low, high], btype='bandpass')
    filtered_signal = signal.filtfilt(b, a, green_signals)
    
    return filtered_signal

# Das Frequenzspektrum des extrahierten filtered_signal analysieren,
# Diese Zeitreihe allein darf weder zur Gesundheitsbewertung noch zur Entscheidung verwendet werden, ob ein Video gefälscht ist.
```

---

# 4. Das endlose Katz-und-Maus-Spiel: Adversarial Learning und Umgehungstechniken

Frequenzanalyse und rPPG sind Forschungsansätze, keine universellen Detektoren. Ihre Leistung kann sich mit den Erzeugungsmethoden ändern; auch gewöhnliche Verarbeitung wie Kompression oder Bearbeitung kann Hinweise abschwächen. Angreifer können zudem gezielt Verfahren zur Umgehung von Detektoren einsetzen. Bewertungen sollten daher unbekannte Generatoren und Bedingungen aus der Praxis einbeziehen.

Forschende haben Angriffe untersucht, die von Detektoren verwendete Merkmale abschwächen oder andere Signale hinzufügen. Einen bestimmten Detektor als GAN-Diskriminator einzubauen, ist jedoch kein allgemeines Rezept zur Umgehung der Erkennung. Ob ein Angriff funktioniert, hängt vom Modell, den Daten und dem angegriffenen Detektor ab.

Speth et al. berichteten etwa über Experimente, bei denen die rPPG-Schätzung durch periodische digitale Störungen in Gesichtsvideos oder periodische LED-Beleuchtung getäuscht wurde. Diese Ergebnisse zeigen Angriffe unter bestimmten Bedingungen; sie belegen nicht, dass sich jede rPPG-Methode auf dieselbe Weise überwinden lässt.

Erkennungsergebnisse hängen von den Medien und den Bewertungsbedingungen ab. Passive Erkennung kann nützliche Hinweise liefern, doch ein einzelner Wert sollte nicht als schlüssiger Beweis gelten. Er sollte mit Herkunftsprüfungen und anderen unabhängigen Belegen kombiniert werden.

---

# 5. Herkunftsinformationen und das C2PA-Framework

C2PA (Coalition for Content Provenance and Authenticity) veröffentlicht eine offene Spezifikation zur Aufzeichnung und Überprüfung der Medienherkunft. Sie unterscheidet sich von passiver Erkennung: C2PA behandelt signierte Informationen über Herkunft und Bearbeitungen eines Assets. Herkunftsinformationen allein können nicht belegen, ob der Inhalt selbst wahr ist.

Nach der C2PA-Spezifikation können Angaben zur Herkunft oder zu Änderungen eines Assets in einem Manifest zusammengefasst und mit Hashes und einer digitalen Signatur an das Asset gebunden werden. Welche Informationen enthalten sind, hängt von der Implementierung und den bereitgestellten Angaben ab; der Klarname des Erstellers oder eine vollständige Historie ist nicht immer enthalten. Eine Signatur hilft, die Integrität des Datensatzes und seine Bindung an das Asset zu prüfen, garantiert aber nicht, dass die Angaben im Datensatz wahr sind.

## 5.1 Wie C2PA funktioniert

Hintergrund zu [Public-Key-Kryptografie und digitalen Signaturen](https://kenji.blog/de/p/modern-cryptography-public-key-hash-signature/) finden Sie im verlinkten Beitrag.

C2PA verwendet digitale Signaturen und Inhaltshashes, um Herkunftsinformationen an ein Asset zu binden.

1. **Manifest-Erstellung**: Eine kompatible Kamera oder Software hält bereitgestellte Angaben zur Herkunft oder Bearbeitung in einem C2PA-Manifest fest. Welche Felder enthalten sind, hängt vom Werkzeug und Arbeitsablauf ab.
2. **Kryptografische Signatur**: Hashes und eine [digitale Signatur](https://kenji.blog/de/p/modern-cryptography-public-key-hash-signature/) ermöglichen es einem Prüfwerkzeug, die Bindung zwischen Manifest und Asset zu kontrollieren.
3. **Speicherung und Verknüpfung**: Ein Manifest ist meist in einem Asset eingebettet, kann je nach Format oder Dienst aber auch anderswo gespeichert oder referenziert werden. Metadaten können außerdem entfernt werden.

Ein Prüfwerkzeug kann ein verfügbares Manifest und seine kryptografische Bindung an das Asset kontrollieren und melden, ob Signatur oder Datensatz seit ihrer Erstellung verändert wurden. C2PA-Daten sind optional; sie können entfernt werden oder bei einer Bearbeitung mit nicht kompatibler Software unverändert bleiben. Eine gültige Signatur beweist nicht, dass die Aussagen im Manifest wahr sind.

```mermaid
flowchart TD
    C["Ersteller / Kamera (Creator/Camera)"] --> M["Metadaten-Generierung (Manifest Generation)"]
    M --> S["Signatur und Bindung (Cryptographic Signature)"]
    S --> A["Asset (Asset mit C2PA Manifest)"]
    A --> P["Plattform (Social Media Platform)"]
    P --> V["Validierungsprozess (Validation Process)"]
    V --> U["Anzeige auf dem Benutzerbildschirm (Content Credentials UI)"]
```

## 5.2 Content Credentials prüfen

C2PA-fähige Apps und Prüfwerkzeuge können den Signaturstatus und die aufgezeichnete Herkunft anzeigen. Die Darstellung unterscheidet sich je nach Dienst; es gibt kein einheitliches Abzeichen auf jedem Beitrag in sozialen Netzwerken oder jedem Bild. Das Fehlen von Content Credentials beweist nicht, dass ein Bild gefälscht ist. Herkunftsangaben sind optional; wenn Metadaten entfernt wurden, können Mechanismen für dauerhafte Credentials die zugehörigen Informationen manchmal wieder auffindbar machen.

C2PA erklärt Inhalte nicht automatisch für „echt“. Die Informationen helfen dabei, eine Signatur, den Unterzeichner des Datensatzes und die aufgezeichnete Herkunft einzuschätzen. Allein daraus folgt weder, was ein Bild zeigt, noch ob eine Bildunterschrift oder der Aufnahmezusammenhang wahrheitsgemäß ist.

---

# 6. Informationskompetenz der nächsten Generation: Was wir tun können

Technische Maßnahmen (wie Deepfake-Detektoren und Herkunftsnachweise wie C2PA) sind lediglich eine Infrastruktur zum Schutz der Gesellschaft. Letztendlich sind es unsere menschlichen Gehirne, die entscheiden, ob wir Informationen konsumieren und verbreiten.

Die "Informationskompetenz" der nächsten Generation im KI-Zeitalter bedeutet, die folgende Einstellung einzunehmen:

1. **Vermeiden reflexartiger Verbreitung (Stop and Think)**
   Gerade wenn Sie auf schockierende Bilder oder Wut erregende Inhalte (Informationen, die an Emotionen appellieren) stoßen, sollten Sie innehalten und das Reposten oder Teilen stoppen. Das Hauptziel der Deepfake-Ersteller ist es, menschliche Emotionen zu hacken und Informationen zu verbreiten.
2. **Überprüfen der "Quelle" der Information (Verify the Source)**
   Wurde die Information von einem verlässlichen Nachrichtenmedium veröffentlicht? Falls Herkunftsinformationen vorliegen, sollte man prüfen, wer was aufgezeichnet hat und ob die Signatur verifiziert werden kann, und anschließend unabhängige, verlässliche Quellen vergleichen. Das Fehlen von Herkunftsdaten allein entscheidet nicht über die Echtheit.
3. **Eine gesunde Skepsis, dass "alles eine Fälschung sein könnte" (Healthy Skepticism)**
   Audio, Video und Text lassen sich bearbeiten oder synthetisch erzeugen. Man sollte jedoch nicht pauschal annehmen, alles könne leicht gefälscht werden, sondern Belege und Herkunft jeder einzelnen Behauptung prüfen.

# Fazit

Mit der breiteren Nutzung generativer KI wächst auch die Aufgabe, mit synthetischen und veränderten Medien angemessen umzugehen.

Frequenzanalyse und rPPG-Forschung untersuchen Hinweise unter bestimmten Bedingungen; C2PA liefert Informationen zur Überprüfung der Medienherkunft. Keines dieser Verfahren garantiert für sich genommen die Wahrheit. Wichtig ist, Herkunftsinformationen, Aufzeichnungen, unabhängige Berichte und Primärquellen zu kombinieren sowie bestätigte Fakten von Unsicherheiten zu trennen.

Gerade in einer Zeit, in der die Grenzen zwischen Realität und Fiktion verschwimmen, ist der menschliche "Wille", die Wahrheit zu erkennen, wichtiger denn je.

---

## Quellen

- National Institute of Standards and Technology (NIST), [Understanding the Gaps: A Study on Deepfake Detection Challenges](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=959128).
- C2PA, [C2PA and Content Credentials Explainer](https://spec.c2pa.org/specifications/specifications/2.4/explainer/).
- C2PA, [Frequently Asked Questions](https://c2pa.org/faqs/).
- Speth et al. (2022), [Digital and Physical-World Attacks on Remote Pulse Detection](https://openaccess.thecvf.com/content/WACV2022/papers/Speth_Digital_and_Physical-World_Attacks_on_Remote_Pulse_Detection_WACV_2022_paper.pdf).
