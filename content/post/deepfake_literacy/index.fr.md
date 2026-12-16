---
title: 'Deepfakes et culture informationnelle : méthodes de détection et leurs limites'
slug: 'deepfake-info-literacy'
date: "2026-09-12T12:00:00+09:00"
image: 'img/eyecatch.jpg'
math: true
mermaid: true
categories: ["security", "ai", "society"]
tags: ["Deepfake", "GAN", "C2PA", "Information Literacy"]
description: 'Introduction aux médias synthétiques, aux recherches sur la détection par fréquence et rPPG, aux limites de la criminalistique numérique et au rôle des informations de provenance C2PA.'
---

# Introduction : L'ère où la frontière entre réalité et fiction s'estompe

L’IA générative est aujourd’hui largement utilisée pour créer et modifier du texte, de l’audio, des images et des vidéos. Ces technologies soutiennent la création, mais leur usage abusif comporte aussi des risques, comme des médias synthétiques usurpant l’identité d’une personne ou pris pour des événements réels. Cet article présente la technologie derrière les deepfakes, y compris les médias synthétiques et manipulés, ainsi que les méthodes de détection et leurs limites.

Parmi les usages abusifs figurent les discours usurpés, les escroqueries se faisant passer pour des dirigeants d’entreprise et les images ou vidéos sexuelles non consenties. Les effets, comme la diffusion de fausses informations, varient selon les cas et les contextes ; il ne faut pas supposer que les médias synthétiques ont à eux seuls causé un résultat politique ou social particulier.

Une image ou une vidéo d’apparence réaliste ne suffit pas à établir son origine ni la véracité de ses affirmations. Cet article présente la création des médias synthétiques, les méthodes de criminalistique numérique étudiées et leurs limites, ainsi que le rôle des informations de provenance telles que C2PA, avec des exemples de formules et de code. Le résultat d’un détecteur ne permet pas non plus, à lui seul, de déterminer si un média est authentique.

---

# 1. Les mécanismes de l'IA générative derrière les deepfakes

Pour comprendre les deepfakes, il faut d'abord connaître le fonctionnement de l'IA générative qui en est la base. Actuellement, les deux architectures représentatives utilisées pour la génération d'images et de vidéos en haute définition sont les "GAN" (Generative Adversarial Networks : Réseaux antagonistes génératifs) et les "Diffusion Models" (Modèles de diffusion).

## 1.1 Réseaux antagonistes génératifs (GAN)

Proposés par Ian Goodfellow et ses collègues en 2014, les GAN ont été les éléments déclencheurs de la technologie deepfake. Un GAN est constitué de deux réseaux de neurones jouant les rôles de "faussaire" et de "policier", qui s'affrontent (apprentissage antagoniste) pour générer des données extrêmement réalistes.

- **Générateur (Generator, $G$)** : Prend en entrée un bruit aléatoire (variable latente $z$) et génère des données ressemblant à de vraies (comme des images).
- **Discriminateur (Discriminator, $D$)** : Détermine si les données en entrée sont "réelles" (Real), provenant d'un jeu de données réel, ou "fausses" (Fake), créées par le générateur.

Ces deux réseaux s'entraînent en optimisant une fonction de perte (loss function) formulée comme le jeu minimax (Minimax) suivant.

$$
\min_G \max_D V(D, G) = \mathbb{E}_{x \sim p_{data}(x)}[\log D(x)] + \mathbb{E}_{z \sim p_{z}(z)}[\log(1 - D(G(z)))]
$$

Ici, $x$ représente les données réelles et $z$ une variable latente (bruit). Le discriminateur $D$ maximise l’objectif, tandis que le générateur $G$ cherche à le minimiser pour tromper le discriminateur. Cette équation décrit l’objectif d’entraînement ; elle ne garantit ni la convergence vers un équilibre de Nash ni que les résultats générés seront toujours indiscernables des données réelles.

```mermaid
flowchart LR
    Z["Vecteur latent (Latent Vector Z)"] --> G["Générateur (Generator)"]
    G --> F["Image générée (Fake Image)"]
    R["Image réelle (Real Image)"] --> D["Discriminateur (Discriminator)"]
    F --> D
    D --> O["Jugement vrai/faux (Real/Fake)"]
    O -.->|"Loss Feedback"| G
    O -.->|"Loss Feedback"| D
```

## 1.2 Modèles de diffusion (Diffusion Models)

Ces dernières années, les modèles de diffusion sont largement utilisés pour générer des images et sont présents dans des systèmes comme Midjourney et Stable Diffusion. Les performances varient selon le modèle et la tâche. Ces modèles comprennent un processus direct, qui ajoute progressivement du bruit aux données, et un processus inverse, qui génère des données à partir du bruit.

Dans le **processus de diffusion vers l'avant (Forward Process)**, un [bruit gaussien](https://kenji.blog/fr/p/gauss/) est ajouté à une image nette $x_0$ à chaque pas de temps $t$. Ce processus est représenté sous la forme d'une [chaîne de Markov](https://kenji.blog/fr/p/markov-chain/) par l'équation suivante.

$$
q(x_t | x_{t-1}) = \mathcal{N}(x_t; \sqrt{1 - \beta_t} x_{t-1}, \beta_t \mathbf{I})
$$

Ici, $\beta_t$ est un paramètre de planification contrôlant la variance du bruit. Après un nombre suffisant d'étapes $T$, $x_T$ devient un bruit aléatoire complet.

Dans le **processus de diffusion inverse (Reverse Process)**, un réseau de neurones (généralement une architecture U-Net) apprend à prédire le bruit à partir de l'image bruitée $x_t$ et à restaurer l'étape précédente $x_{t-1}$. En combinant ce processus avec un conditionnement (comme une invite textuelle), il devient possible de générer n'importe quelle image à partir de zéro (du bruit).

---

# 2. Criminalistique numérique : indices dans les médias synthétiques et manipulés

La recherche sur la détection des médias synthétiques et manipulés étudie notamment les statistiques des pixels, les composantes fréquentielles, la cohérence temporelle et la synchronisation audio-vidéo. Il n’existe pas d’artefact unique qui doive apparaître dans tout contenu généré. Les performances dépendent du générateur, des données d’entraînement, de la compression, des modifications et d’autres conditions ; elles peuvent diminuer face à des méthodes inconnues ou à des médias réels. Le NIST cite la généralisation à des générateurs inconnus et la résistance au post-traitement parmi les défis.

## 2.1 Analyse du domaine fréquentiel et DCT (Transformée en cosinus discrète)

L’analyse fréquentielle fait partie des méthodes étudiées pour détecter les images générées ou manipulées. Certaines méthodes de génération ou étapes de traitement peuvent produire des motifs fréquentiels, mais ceux-ci varient selon le modèle et le traitement ultérieur et ne sont pas présents dans tous les GAN ou modèles de diffusion. Les images naturelles contiennent également des composantes à haute fréquence.

Pour détecter cela, on utilise couramment la **Transformée en cosinus discrète (Discrete Cosine Transform, DCT)**. La DCT représente une image comme la somme d'ondes cosinusoïdales de différentes fréquences. L'équation de la DCT bidimensionnelle est la suivante.

(Les facteurs de normalisation sont omis ici.)

$$
X_{k_1, k_2} = \sum_{n_1=0}^{N_1-1} \sum_{n_2=0}^{N_2-1} x_{n_1, n_2} \cos\left[\frac{\pi}{N_1}\left(n_1 + \frac{1}{2}\right)k_1\right] \cos\left[\frac{\pi}{N_2}\left(n_2 + \frac{1}{2}\right)k_2\right]
$$

Dans certains jeux de données, les statistiques fréquentielles diffèrent entre images générées et naturelles, mais le motif dépend des données et peut changer avec la compression ou le redimensionnement. Le code Python ci-dessous calcule la somme des valeurs absolues des coefficients de haute fréquence (une caractéristique L1). Ce n’est pas un détecteur et les valeurs d’images de tailles ou de prétraitements différents ne sont pas directement comparables.

```python
import cv2
import numpy as np
import scipy.fftpack

def extract_high_frequency_features(image_path):
    # Chargement de l'image et conversion en niveaux de gris
    img = cv2.imread(image_path, cv2.IMREAD_GRAYSCALE)
    if img is None:
        raise ValueError("Image non trouvée")
    
    # Application de la transformée en cosinus discrète 2D (DCT)
    # On applique d'abord une DCT 1D sur les lignes, puis sur les colonnes
    dct_result = scipy.fftpack.dct(scipy.fftpack.dct(img.T, norm='ortho').T, norm='ortho')
    
    # Extraction des composantes à haute fréquence (masquage à zéro des basses fréquences en haut à gauche)
    rows, cols = dct_result.shape
    mask = np.ones((rows, cols))
    
    # Masquer les 10 % supérieurs des lignes et des colonnes (environ 1 % de la surface)
    mask[:int(rows*0.1), :int(cols*0.1)] = 0
    
    high_freq_features = dct_result * mask
    
    # Calculer la somme des valeurs absolues des coefficients de haute fréquence (caractéristique L1)
    high_freq_l1 = np.sum(np.abs(high_freq_features))
    
    return high_freq_l1


```

Les caractéristiques fréquentielles constituent des indices possibles à évaluer avec d’autres éléments. Cela ne signifie pas que tous les générateurs omettent un motif donné ni qu’une valeur simple permet d’identifier les images générées.

---

# 3. Signaux biologiques dans les vidéos : possibilités et limites de la rPPG

Pour la vidéo, des chercheurs étudient la photopléthysmographie à distance (rPPG), qui estime un signal de pouls à partir des variations de couleur de zones du visage, comme indice complémentaire possible pour la détection.

Les variations du volume sanguin à chaque battement entraînent de faibles changements de la lumière réfléchie par la peau. La rPPG est un domaine de recherche qui estime ce signal à partir d’une vidéo de caméra sans contact. L’éclairage, les mouvements de la tête, les caractéristiques de la caméra, la compression et la couleur de peau peuvent influer sur l’estimation ; un seul canal couleur ne fournit donc pas toujours un signal de pouls stable.

Le modèle de base de la rPPG, fondé sur l'absorption et la réflexion de la lumière, s'exprime selon la loi de Beer-Lambert de la manière suivante.

$$
I(t) = I_0(t) e^{-\left( \mu_{dc} + \mu_{ac}(t) \right) d}
$$

Ici, $I(t)$ est l'intensité lumineuse observée par la caméra, $I_0(t)$ l'intensité de la source lumineuse, $\mu_{dc}$ le coefficient d'absorption lumineuse des tissus statiques, $\mu_{ac}(t)$ le coefficient d'absorption dynamique dû aux variations du flux sanguin (battement cardiaque), et $d$ la longueur du trajet optique.

Un signal de pouls du visage n’est pas nécessairement conservé comme signal biologique cohérent dans une vidéo ; les résultats varient selon la méthode de manipulation et les conditions de prise de vue. Un signal rPPG faible ne suffit pas à établir qu’une vidéo est fausse. Des travaux ont également montré des attaques contre l’estimation du pouls au moyen de modifications numériques périodiques de la vidéo ou d’un éclairage périodique. Les évaluations doivent donc tenir compte de l’éclairage, du mouvement, de la compression et d’autres conditions.

```mermaid
flowchart LR
    V["Flux vidéo d'entrée (Video Stream)"] --> F["Détection et suivi de visage (Face Tracking)"]
    F --> R["Extraction de la région d'intérêt (ROI Extraction)"]
    R --> S["Regroupement spatial (Spatial Pooling)"]
    S --> B["Filtre passe-bande (Bandpass Filter)"]
    B --> H["Signal de battement cardiaque (Heartbeat Signal)"]
    H --> A["Évaluation complémentaire avec d’autres éléments"]
```

L’exemple ci-dessous crée une simple série temporelle de couleur à partir d’une vidéo. Il omet le suivi de la zone du visage, la correction de l’éclairage et la lecture de la fréquence réelle des images de la caméra ; il ne convient ni à un usage médical ni à la classification d’un média comme authentique ou faux.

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
            
        # 1. Détection de visage et extraction de la ROI (Région d'intérêt : par exemple le front ou les joues)
        # roi = detect_face_and_extract_roi(frame)
        # Ici, pour simplifier, la partie centrale de toute l'image est utilisée comme ROI
        h, w = frame.shape[:2]
        roi = frame[int(h*0.3):int(h*0.6), int(w*0.4):int(w*0.6)]
        
# OpenCV utilise BGR par défaut ; l’indice 1 sélectionne le canal vert
# Certaines méthodes rPPG utilisent le canal vert ; la qualité du signal dépend des conditions de captation
        g_channel = roi[:, :, 1]
        
        # 3. Regroupement spatial (calcul de la valeur moyenne)
        mean_g = np.mean(g_channel)
        green_signals.append(mean_g)
        
    cap.release()
    
    if len(green_signals) == 0:
        return None
        
    # 4. Suppression du bruit avec un filtre passe-bande
    # Extraction de la bande de fréquence cardiaque humaine (ex: 0.7Hz à 2.5Hz = 42 à 150 bpm)
    fps = 30.0 # Fréquence d'images hypothétique
    nyquist = 0.5 * fps
    low = 0.7 / nyquist
    high = 2.5 / nyquist
    b, a = signal.butter(3, [low, high], btype='bandpass')
    filtered_signal = signal.filtfilt(b, a, green_signals)
    
    return filtered_signal

# Cette série temporelle ne doit pas être utilisée seule pour évaluer la santé ou décider si une vidéo est fausse.
# Les évaluations de recherche utilisent plusieurs signaux et conditions, y compris des données inconnues et les taux de faux positifs.
```

---

# 4. Le jeu du chat et de la souris sans fin : Apprentissage antagoniste et techniques d'évasion

L’analyse fréquentielle et la rPPG sont des méthodes de recherche, pas des détecteurs universels. Leurs performances peuvent varier selon la méthode de génération, et des traitements courants comme la compression ou le montage peuvent affaiblir les indices. Des attaquants peuvent aussi essayer des traitements conçus pour contourner les détecteurs ; les évaluations devraient donc inclure des générateurs inconnus et des conditions réelles.

Des recherches portent sur des attaques qui affaiblissent les caractéristiques utilisées par les détecteurs ou ajoutent d’autres signaux. Cependant, intégrer un détecteur particulier comme discriminateur d’un GAN n’est pas une recette générale pour contourner la détection. La réussite d’une attaque dépend du modèle, des données et du détecteur visé.

Par exemple, Speth et ses coauteurs ont décrit des expériences trompant l’estimation rPPG par des perturbations numériques périodiques dans des vidéos de visage ou un éclairage LED périodique. Ces résultats montrent des attaques dans des conditions précises ; ils ne démontrent pas que toutes les méthodes rPPG peuvent être trompées de la même façon.

Les résultats de détection dépendent des médias et des conditions d’évaluation. La détection passive peut fournir des indices utiles, mais un score isolé ne doit pas être traité comme une preuve concluante ; il convient de le combiner avec des vérifications de provenance et d’autres éléments indépendants.

---

# 5. Informations de provenance et cadre C2PA

C2PA (Coalition for Content Provenance and Authenticity) publie une spécification ouverte pour enregistrer et vérifier la provenance des médias. Elle diffère de la détection passive : C2PA traite des informations signées sur l’origine et les modifications d’un actif. Les informations de provenance ne suffisent pas à établir que le contenu lui-même est vrai.

Selon la spécification C2PA, les déclarations sur l’origine ou les modifications d’un actif peuvent être rassemblées dans un manifeste et liées à l’actif par des hachages et une signature numérique. Les informations incluses dépendent de l’implémentation et des déclarations fournies ; l’identité réelle du créateur ou un historique complet ne sont pas toujours présents. Une signature aide à vérifier l’intégrité de l’enregistrement et son lien avec l’actif, mais ne garantit pas que les déclarations soient vraies.

## 5.1 Le fonctionnement de la C2PA

Pour approfondir, consultez cette introduction à la [cryptographie à clé publique et aux signatures numériques](https://kenji.blog/fr/p/modern-cryptography-public-key-hash-signature/).

C2PA utilise des signatures numériques et des hachages de contenu pour lier les informations de provenance à un actif.

1. **Création du manifeste** : un appareil ou logiciel compatible consigne dans un manifeste C2PA les déclarations fournies sur l’origine ou les modifications. Les champs varient selon l’outil et le flux de travail.
2. **Signature cryptographique** : les hachages et une [signature numérique](https://kenji.blog/fr/p/modern-cryptography-public-key-hash-signature/) permettent à un outil de vérification de contrôler le lien entre le manifeste et l’actif.
3. **Stockage et référence** : le manifeste est généralement intégré à l’actif, mais peut aussi être stocké ou référencé ailleurs selon le format ou le service. Les métadonnées peuvent également être supprimées.

Un outil de vérification peut contrôler un manifeste disponible et son lien cryptographique avec l’actif, puis indiquer si la signature ou l’enregistrement a changé depuis sa création. Les données C2PA sont facultatives ; elles peuvent être supprimées ou ne pas être mises à jour si l’actif est modifié avec un outil incompatible. Une signature valide ne prouve pas que les déclarations du manifeste sont vraies.

```mermaid
flowchart TD
    C["Créateur / Caméra (Creator/Camera)"] --> M["Génération du manifeste (Manifest Generation)"]
    M --> S["Signature et liaison (Cryptographic Signature)"]
    S --> A["Actif avec manifeste C2PA (Asset with C2PA Manifest)"]
    A --> P["Plateforme de réseau social (Social Media Platform)"]
    P --> V["Processus de validation (Validation Process)"]
    V --> U["Affichage sur l'interface utilisateur (Content Credentials UI)"]
```

## 5.2 Consulter les Content Credentials

Les applications et outils de vérification compatibles avec C2PA peuvent afficher l’état de la signature et la provenance enregistrée. L’affichage dépend du service ; il n’existe pas de badge universel sur chaque publication de réseau social ou chaque image. L’absence de Content Credentials ne prouve pas qu’une image est fausse. La provenance est facultative et, si les métadonnées sont supprimées, des mécanismes de credentials durables peuvent parfois aider à retrouver l’enregistrement associé.

C2PA ne certifie pas automatiquement qu’un contenu est « authentique ». Il fournit des informations pour évaluer une signature, l’auteur de l’enregistrement et la provenance consignée. La provenance seule ne permet pas d’établir ce que montre une image, l’exactitude d’une légende ou la véracité du contexte d’enregistrement.

---

# 6. La littératie de l'information de nouvelle génération : Ce que nous pouvons faire

Les mesures techniques (détecteurs de deepfakes et preuves de provenance comme la C2PA) ne sont finalement que des infrastructures destinées à protéger la société. En fin de compte, c'est notre cerveau humain qui décide de consommer et de diffuser, ou non, l'information.

La "littératie de l'information" de nouvelle génération à l'ère de l'IA consiste à adopter les attitudes suivantes :

1. **Éviter la diffusion par réflexe (Stop and Think)**
   Face à des images choquantes ou à des contenus qui suscitent la colère, prenez le temps de vérifier leur contexte avant de les partager. Certaines campagnes cherchent à provoquer une réaction émotionnelle pour élargir leur diffusion, mais les motivations varient selon les cas.
2. **Vérifier la "source" de l'information (Verify the Source)**
   L’information a-t-elle été publiée par un média fiable ? Si des informations de provenance sont disponibles, vérifiez qui a consigné quoi et si la signature peut être validée, puis recoupez avec des sources indépendantes et fiables. Ne jugez pas l’authenticité uniquement par l’absence de ces données.
3. **Un scepticisme sain partant du principe que "tout pourrait être faux" (Healthy Skepticism)**
   L’audio, la vidéo et le texte peuvent être modifiés ou synthétisés, mais il ne faut pas supposer que tout peut être facilement falsifié ; évaluez les preuves et la source de chaque affirmation.

# Conclusion

À mesure que l’IA générative se diffuse, il faut aussi prendre en compte les risques liés aux médias synthétiques et manipulés.

L’analyse fréquentielle et la recherche sur la rPPG étudient des indices dans certaines conditions, tandis que C2PA fournit des informations pour vérifier la provenance des médias. Aucune de ces méthodes ne garantit à elle seule la vérité. Il est utile de combiner les informations de source, les enregistrements, des comptes rendus indépendants et des sources primaires, en distinguant les faits établis des incertitudes.

C'est précisément parce que nous vivons à une époque où la frontière entre réalité et fiction s'estompe que la "volonté" humaine de discerner la vérité est plus importante que jamais.

---

## Références

- National Institute of Standards and Technology (NIST), [Understanding the Gaps: A Study on Deepfake Detection Challenges](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=959128).
- C2PA, [C2PA and Content Credentials Explainer](https://spec.c2pa.org/specifications/specifications/2.4/explainer/).
- C2PA, [Frequently Asked Questions](https://c2pa.org/faqs/).
- Speth et al. (2022), [Digital and Physical-World Attacks on Remote Pulse Detection](https://openaccess.thecvf.com/content/WACV2022/papers/Speth_Digital_and_Physical-World_Attacks_on_Remote_Pulse_Detection_WACV_2022_paper.pdf).
