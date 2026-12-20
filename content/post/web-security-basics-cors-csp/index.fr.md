---
title: "Principes de base et tendances de la sécurité Web : De XSS et CSRF à CORS et CSP"
description: "Mesures de sécurité pour protéger les applications Web contre les menaces. De XSS et CSRF classiques aux technologies modernes essentielles comme CORS, CSP et SameSite Cookie, expliquées en détail."
slug: "web-security-basics-cors-csp"
date: 2026-09-20T17:10:00+09:00
image: eyecatch.jpg
categories:
  - "security"
  - "web-development"
tags:
  - "xss"
  - "csrf"
  - "cors"
  - "csp"

---

# Introduction
Les applications Web ont continué à évoluer, passant de simples visionneuses de documents à des systèmes d'entreprise très avancés et des plateformes de divertissement. Par conséquent, les données traitées par les applications Web deviennent de plus en plus sensibles et constituent souvent la cible de cyberattaques.

Dans cet article, nous expliquerons de manière exhaustive et détaillée depuis les vulnérabilités classiques et toujours redoutables comme le [XSS](https://kenji.blog/fr/p/web-application-vulnerability-owasp-top-10/) et le [CSRF](https://kenji.blog/fr/p/web-application-vulnerability-owasp-top-10/), qui sont les bases de la sécurité Web, jusqu'aux mécanismes de défense modernes essentiels au développement Web tels que le CORS, la CSP, et le SameSite Cookie. De plus, nous utiliserons des exemples de code concrets et des diagrammes Mermaid pour expliquer comment ces technologies fonctionnent ensemble pour construire des applications Web robustes.

---

# 1. Vulnérabilités classiques et toujours menaçantes

Dans l'histoire des applications Web, les vulnérabilités liées aux **injections** et aux **défauts de contrôle d'accès** existent depuis longtemps et figurent toujours régulièrement dans le Top 10 de l'[OWASP](https://kenji.blog/fr/p/web-application-vulnerability-owasp-top-10/). Ici, nous allons approfondir les cas représentatifs, à savoir le Cross-Site Scripting (XSS) et le Cross-Site Request Forgery (CSRF).

## 1.1 Cross-Site Scripting (XSS)

Une vulnérabilité XSS permet à une entrée non fiable d'exécuter du code dans le navigateur avec les droits du site. Ce code peut lire les données accessibles à la page ou agir au nom de l'utilisateur. Il ne peut pas lire directement la valeur d'un cookie HttpOnly, mais peut envoyer des requêtes authentifiées.

### 1.1.1 Types de XSS

Le XSS est principalement classé en trois catégories :

1.  **Reflected XSS (XSS réfléchi)**
    L'attaquant incite l'utilisateur à ouvrir un lien contenant une entrée. L'application reflète cette entrée dans du HTML sans encodage adapté au contexte, ce qui permet l'exécution de code dans le navigateur.
2.  **Stored XSS (XSS stocké)**
    Une entrée utilisateur est enregistrée puis rendue sous forme de HTML non sûr ; du code peut alors s'exécuter dans le navigateur des visiteurs. La portée dépend de la fonctionnalité et de la méthode de sortie.
3.  **DOM-based XSS**
    Elle apparaît lorsque le JavaScript côté client transmet une entrée, telle qu'une URL, à une destination DOM dangereuse sans traitement sûr. Une réponse du serveur n'est pas toujours nécessaire.

### 1.1.2 [Flux](https://kenji.blog/fr/p/state-management-history-redux-context-recoil-zustand/) d'attaque XSS (Exemple de Stored XSS)

Le diagramme suivant montre le flux d'attaque du Stored XSS.

```mermaid
sequenceDiagram
    participant Attacker as "Attaquant"
    participant Server as "Serveur vulnérable"
    participant Victim as "Victime"

    Attacker->>Server: "Poste un commentaire contenant un script malveillant"
    Note over Server: "Sauvegarde le script dans la BD"
    Server-->>Attacker: "Poste terminé"
    Victim->>Server: "Demande la page de la liste des commentaires"
    Server-->>Victim: "Répond avec du HTML contenant le script malveillant"
    Note over Victim: "Le navigateur exécute le script"
    Note over Victim: "Le code ne peut pas forcément lire directement un cookie HttpOnly<br>mais peut envoyer des requêtes authentifiées"
    Victim->>Attacker: "Des données lisibles de la page ou des résultats d'action peuvent être envoyés"
```

### 1.1.3 Exemples de code spécifiques et mesures de défense contre [XSS](https://kenji.blog/fr/p/web-application-vulnerability-owasp-top-10/)

**Exemple de code vulnérable (Node.js / Express)**

```javascript
app.get('/search', (req, res) => {
    const query = req.query.q;
    // Les entrées de l'utilisateur sont directement affichées en HTML, donc vulnérables au XSS
    res.send(`<h1>Résultat de la recherche : ${query}</h1>`);
});
```

La simple transmission de cette valeur ne l'exécute pas. Il y a une vulnérabilité XSS si l'application insère la valeur de l'utilisateur dans le HTML sans encodage adapté au contexte de sortie.

**Mesure de défense : Échappement**

La base pour prévenir le [XSS](https://kenji.blog/fr/p/web-application-vulnerability-owasp-top-10/) est de neutraliser (échapper) les entrées de l'utilisateur afin qu'elles ne soient pas interprétées comme du HTML. En particulier, les 5 caractères spéciaux `<`, `>`, `&`, `"`, `'` sont convertis en entités HTML.

```javascript
function escapeHTML(str) {
    return str.replace(/[&<>'"]/g, function(match) {
        const escapeMap = {
            '&': '&amp;',
            '<': '&lt;',
            '>': '&gt;',
            "'": '&#39;',
            '"': '&quot;'
        };
        return escapeMap[match];
    });
}

app.get('/search', (req, res) => {
    const query = escapeHTML(req.query.q);
    res.send(`<h1>Résultat de la recherche : ${query}</h1>`);
});
```

Cet exemple ne concerne que l'affichage de texte dans le corps HTML ; les attributs, JavaScript, CSS et URL exigent un traitement adapté à leur contexte. React et Vue.js encodent les sorties ordinaires des modèles, mais cela ne sécurise pas automatiquement `dangerouslySetInnerHTML`, `v-html`, les opérations DOM dangereuses ni les dépendances vulnérables. L'échappement diffère aussi de la validation des entrées et de l'assainissement HTML.

---

## 1.2 Cross-Site Request Forgery ([CSRF](https://kenji.blog/fr/p/web-application-vulnerability-owasp-top-10/))

Le Cross-Site Request Forgery (CSRF) exploite l'envoi automatique d'identifiants comme les cookies pour inciter le navigateur à envoyer une requête non désirée qui modifie l'état d'un site de confiance. La réussite dépend du mode d'authentification et de la conception de l'application.

### 1.2.1 [Flux](https://kenji.blog/fr/p/state-management-history-redux-context-recoil-zustand/) d'attaque CSRF

```mermaid
sequenceDiagram
    participant Victim as "Victime"
    participant BankServer as "Site bancaire (authentifié)"
    participant AttackerSite as "Site piège de l'attaquant"

    Victim->>BankServer: "Connexion"
    BankServer-->>Victim: "Attribue un Cookie de session"
    Victim->>AttackerSite: "Visite le site piège"
    Note over AttackerSite: "Script ou formulaire intégré<br>qui envoie automatiquement une fausse requête de transfert"
    AttackerSite->>BankServer: "Requête de transfert (Le Cookie de la victime est joint automatiquement)"
    BankServer-->>Victim: "Réponse du transfert"
    Note over AttackerSite: "La SOP empêche le site piège de lire la réponse inter-origines"
```

Selon les spécifications du navigateur, les requêtes adressées à un domaine spécifique sont automatiquement accompagnées des Cookies associés à ce domaine. Le [CSRF](https://kenji.blog/fr/p/web-application-vulnerability-owasp-top-10/) exploite ce mécanisme.

### 1.2.2 Mesures de défense contre le CSRF

Pour prévenir le CSRF, il est nécessaire de vérifier si la requête résulte réellement d'une action voulue par l'utilisateur.

**1. Utilisation de jetons CSRF**

La méthode la plus courante consiste à générer côté serveur une chaîne aléatoire difficile à deviner (jeton CSRF) et à l'intégrer en tant que champ caché (`hidden`) dans le formulaire. Lors de la réception de la requête, le jeton enregistré dans la session est comparé à celui envoyé, et la requête est rejetée s'ils ne correspondent pas.

```html
<!-- Intégration du jeton CSRF dans le formulaire -->
<form action="/transfer" method="POST">
    <input type="hidden" name="csrf_token" value="Chaîne aléatoire générée par le serveur">
    <input type="text" name="amount" value="10000">
    <button type="submit">Transférer</button>
</form>
```

**2. Utilisation de l'attribut SameSite Cookie**

L'attribut **SameSite** limite l'envoi de cookies pour certaines requêtes intersites comme défense complémentaire. Il ne remplace ni les jetons CSRF ni la validation côté serveur.

---

# 2. Mécanismes de défense soutenant la sécurité Web moderne

À mesure que les applications Web se sont complexifiées et que les SPA (Single Page Applications) basées sur des API sont devenues la norme, les limites des mesures classiques sont apparues. De nouvelles normes sont alors apparues successivement pour garantir la sécurité au niveau du navigateur. Nous expliquerons ici en détail **CORS**, **CSP** et le **SameSite Cookie**, qui sont les piliers de la sécurité Web moderne.

## 2.1 Cross-Origin Resource Sharing (CORS)

Le Web dispose depuis longtemps d'un modèle de sécurité robuste appelé **politique de même origine (Same-Origin Policy : SOP)**. La SOP limite notamment la lecture, par un document ou un script d'une origine, des réponses d'une autre origine. Elle ne bloque pas uniformément les requêtes inter-origines, comme les soumissions de formulaires.

Cependant, il est courant que le front-end (par exemple `https://frontend.example.com`) et l'API back-end (par exemple `https://api.example.com`) aient des origines différentes. Selon la SOP, le script du front-end ne peut pas lire la réponse de l'API si celle-ci ne l'autorise pas. La requête elle-même peut néanmoins être envoyée.

**CORS (Cross-Origin Resource Sharing)** permet à un serveur d'autoriser le code du navigateur provenant de certaines origines à lire une réponse. CORS n'est pas une autorisation côté serveur et n'empêche pas de manière générale l'envoi de requêtes simples.

### 2.1.1 Le fonctionnement des requêtes Preflight (Preflight Request)

Pour certaines requêtes inter-origines qui ne respectent pas les conditions de la liste d'autorisation, le navigateur envoie une **requête Preflight** avant la requête réelle. C'est le cas, par exemple, de `PUT`, `DELETE`, d'en-têtes non autorisés ou d'un type de contenu comme `application/json`. Un `POST` conforme aux conditions d'une requête simple, par exemple avec un type de contenu de formulaire, peut être envoyé sans Preflight. CORS ne doit donc pas être considéré comme une protection contre le CSRF.

La requête Preflight utilise la méthode `OPTIONS` et inclut les en-têtes suivants :
- `Origin` : L'origine de la requête
- `Access-Control-Request-Method` : La méthode utilisée dans la requête réelle
- `Access-Control-Request-Headers` : Les en-têtes personnalisés utilisés dans la requête réelle

```mermaid
sequenceDiagram
    participant Browser as "Navigateur"
    participant API as "Serveur API (api.example.com)"

    Note over Browser: "Prépare la requête POST<br>(Content-Type: application/json)"
    Browser->>API: "[Preflight] OPTIONS /data<br>Origin: https://frontend.example.com<br>Access-Control-Request-Method: POST<br>Access-Control-Request-Headers: Content-Type"
    API-->>Browser: "200 OK<br>Access-Control-Allow-Origin: https://frontend.example.com<br>Access-Control-Allow-Methods: POST, GET, OPTIONS<br>Access-Control-Allow-Headers: Content-Type"
    Note over Browser: "Validation Preflight réussie"
    Browser->>API: "[Requête réelle] POST /data"
    API-->>Browser: "200 OK (Données)"
```

### 2.1.2 Bonnes pratiques et performances de configuration CORS

**Configuration appropriée de `Access-Control-Allow-Origin`**

`Access-Control-Allow-Origin: *` autorise le partage de la réponse avec toute origine si la requête n'inclut pas d'identifiants. Pour une requête avec identifiants, par exemple XHR avec `withCredentials: true`, le joker n'est pas accepté : le serveur doit renvoyer l'origine autorisée exacte et définir `Access-Control-Allow-Credentials: true`. Limitez convenablement les origines autorisées.

**Amélioration des performances par la mise en cache de Preflight**

Les requêtes Preflight ajoutent du trafic. `Access-Control-Max-Age` indique pendant combien de temps le navigateur peut réutiliser le résultat, sous réserve de sa limite propre.

```http
Access-Control-Max-Age: 86400
```
(L'unité est la seconde. Le navigateur peut limiter la durée effective du cache.)

**Comparaison des performances (Modèle mathématique)**

Pour simplifier, $L$ représente la latence dans un sens, $2L$ l'aller-retour et $S$ le temps de traitement du serveur. Cette estimation exclut l'établissement de la connexion, les limites de cache du navigateur et le parallélisme.

Requête classique de même origine :
$ T_{normal} = 2L + S $

Requête CORS non mise en cache (avec Preflight) :
$ T_{cors\_uncached} = 4L + S_{options} + S_{actual} $

Le temps nécessaire pour une requête CORS mise en cache est considérablement réduit et devient presque équivalent à un accès normal.

$$
\begin{aligned}
T_{cors\_cached} &= 2L + S_{actual} \\\\
&\approx T_{normal}
\end{aligned}
$$

Dans ce modèle, la mise en cache du Preflight évite l'aller-retour OPTIONS et son temps de traitement. Le gain réel dépend de la connexion, des limites du navigateur et des conditions réseau.

---

## 2.2 Content Security Policy (CSP)

La **Content Security Policy (CSP)** est une couche de défense supplémentaire qui limite les ressources que le navigateur peut charger ou exécuter. Elle peut réduire l'impact du XSS, mais ne remplace pas l'encodage de sortie adapté au contexte, les API DOM sûres ni l'assainissement HTML si nécessaire.

### 2.2.1 Syntaxe de base de la CSP

La CSP est transmise au navigateur via l'en-tête de réponse HTTP `Content-Security-Policy`.

```http
Content-Security-Policy: default-src 'self'; script-src 'self' https://trusted.cdn.com; img-src *;
```

- `default-src 'self'` : Définit sa propre origine comme source de repli pour les types de ressources sans directive de chargement plus précise.
- `script-src 'self' https://trusted.cdn.com` : Autorise le chargement de JavaScript uniquement à partir de sa propre origine et du CDN spécifié.
- `img-src *` : Les images peuvent être chargées de n'importe où.

### 2.2.2 Réduire l'impact du [XSS](https://kenji.blog/fr/p/web-application-vulnerability-owasp-top-10/) en limitant les scripts en ligne

`script-src` (ou `default-src` si `script-src` est absent) peut limiter les scripts en ligne et les attributs de gestionnaires d'événements. Les nonces et les hashes peuvent autoriser des éléments `<script>` précis ; il vaut généralement mieux supprimer les attributs d'événements et utiliser `addEventListener`. La politique de l'exemple n'autorise pas l'exécution en ligne. Des erreurs de configuration ou la compromission de scripts autorisés restent possibles : la CSP ne garantit donc pas l'élimination du XSS.

```mermaid
flowchart TD
    A["L'utilisateur accède à la page"] --> B["Le serveur répond avec l'en-tête CSP"]
    B --> C{"Y a-t-il un script<br>en ligne dans le HTML ?"}
    C -- "Oui" --> D{"Est-ce autorisé<br>par la CSP (nonce/hash) ?"}
    D -- "Non" --> E["Le navigateur bloque l'exécution du script<br>(défend contre l'attaque XSS)"]
    D -- "Oui" --> F["Exécution du script"]
    C -- "Non" --> G["Passe à l'évaluation du chargement des scripts externes"]
```

### 2.2.3 Utilisation de nonce et de hash

S'il est absolument nécessaire d'utiliser des scripts en ligne (ex : tags Google Analytics), des méthodes d'autorisation sécurisées sont disponibles.

**1. Utilisation d'un Nonce (Nombre utilisé une seule fois)**

Pour chaque réponse contenant une politique CSP, le serveur génère un nonce neuf, imprévisible et cryptographiquement sûr. Il l'indique dans l'en-tête CSP et dans l'attribut de chaque élément `<script>` autorisé. Les valeurs réutilisées ou prévisibles ne sont pas des nonces sûrs.

En-tête HTTP :
```http
Content-Security-Policy: script-src 'nonce-{fresh-random-value}';
```

HTML :
```html
<script nonce="{fresh-random-value}">
    console.log("Ce script sera exécuté");
</script>
<script>
    alert("Le script de l'attaquant sera bloqué");
</script>
```

**2. Utilisation d'un Hash (Hachage)**

Le hash (par exemple SHA-256) est calculé à partir des octets exacts du contenu du script et indiqué dans l'en-tête CSP. La valeur affichée est un marqueur de format, pas un hash utilisable tel quel.

En-tête HTTP :
```http
Content-Security-Policy: script-src 'sha256-{base64-hash-of-exact-script-bytes}';
```

### 2.2.4 Fonction de rapport des violations CSP

Lorsqu'une violation de politique se produit, le navigateur peut envoyer un rapport au point de terminaison configuré. Ces rapports aident à repérer les violations et les erreurs de configuration possibles, mais ne prouvent pas à eux seuls une tentative de XSS.

```http
Reporting-Endpoints: csp-endpoint="https://example.com/csp-reports"
Content-Security-Policy: default-src 'self'; report-to csp-endpoint
```
La directive `report-uri` est obsolète dans la spécification actuelle, mais peut être conservée pour la compatibilité. Pour une nouvelle configuration, déclarez la destination avec l'en-tête `Reporting-Endpoints` et sélectionnez son nom avec la directive CSP `report-to`. Ne présentez pas l'ancien en-tête `Report-To` comme recommandation actuelle.

---

## 2.3 SameSite Cookie pour la défense contre le [CSRF](https://kenji.blog/fr/p/web-application-vulnerability-owasp-top-10/)

Avec une authentification par cookie, l'envoi automatique des cookies avec certaines requêtes intersites peut contribuer au CSRF. L'attribut **SameSite** limite une partie de ces envois comme mesure complémentaire, sans remplacer les jetons CSRF ni les autres protections appropriées.

### 2.3.1 Les 3 modes de l'attribut SameSite

L'attribut SameSite peut être configuré avec les trois valeurs suivantes :

1.  **Strict**
    Le cookie n'est généralement pas envoyé avec les requêtes intersites. « Site » ne signifie pas « origine » : l'évaluation tient compte du schéma et du domaine enregistrable. Cela peut affecter l'expérience après l'arrivée depuis un lien externe.

2.  **Lax**
    Le cookie est généralement omis pour les sous-requêtes intersites et les méthodes non sûres, mais envoyé pour les navigations de premier niveau utilisant une méthode sûre comme GET. Le comportement en l'absence d'attribut varie selon le navigateur et certaines implémentations appliquent une exception temporaire ; configurez SameSite explicitement.

3.  **None**
    Autorise l'envoi du cookie dans les contextes intersites. Les navigateurs actuels exigent `Secure` avec `SameSite=None`.

```http
Set-Cookie: session_id=abc123xyz; SameSite=Strict; Secure; HttpOnly
```

### 2.3.2 Le mécanisme de protection SameSite = Lax

Le tableau suivant montre le comportement du Cookie (lorsque `SameSite=Lax` est défini) lorsqu'une requête est envoyée à un site bancaire à partir d'un site d'un autre domaine (site piège).

| Opération de l'utilisateur (sur le site piège) | Méthode HTTP | Type de requête | Envoi du Cookie | Impact sur le [CSRF](https://kenji.blog/fr/p/web-application-vulnerability-owasp-top-10/) |
| :--- | :--- | :--- | :--- | :--- |
| Clic sur un lien (`<a>`) | GET | Navigation de premier niveau | **Envoyé** | GET ne doit pas modifier l'état |
| Soumission de formulaire (`<form>`) | GET | Navigation de premier niveau | **Envoyé** | GET ne doit pas modifier l'état |
| Soumission de formulaire (`<form>`) | POST | Navigation de premier niveau | **Généralement omis** | Réduit le risque CSRF, sans constituer une protection complète |
| Communication asynchrone (fetch, XHR) | GET/POST | Sous-requête intersite | **Généralement omis** | Tenir compte séparément des autres origines du même site |
| Chargement d'image (`<img>`) | GET | Sous-requête intersite | **Généralement omis** | Ne pas modifier l'état avec GET |

`SameSite=Lax` omet généralement le cookie dans les POST intersites, mais n'élimine pas le CSRF en général. N'utilisez pas GET pour modifier l'état ; appliquez des jetons CSRF ou les protections du framework et prenez aussi en compte les menaces provenant d'autres origines du même site. Le comportement par défaut en l'absence de SameSite dépend du navigateur.

---

# 3. Les compromis des mesures de sécurité

Lors de l'introduction de mesures de sécurité solides, il faut toujours prendre en compte le compromis entre **confort d'utilisation (utilisabilité)** et **performances**.

## 3.1 Sécurité vs Confort d'utilisation

Par exemple, régler SameSite sur `Strict` limite l'envoi de certains cookies depuis d'autres sites et peut réduire le risque de [CSRF](https://kenji.blog/fr/p/web-application-vulnerability-owasp-top-10/). Cela ne couvre pas toutes les menaces, notamment les requêtes provenant d'une autre origine du même site. Ce réglage peut aussi nuire à l'ergonomie : un utilisateur arrivant depuis un lien promotionnel peut être considéré comme non connecté. Choisissez `Lax` selon les caractéristiques de l'application et envisagez des mots de passe à usage unique ou une réauthentification pour les opérations importantes.

## 3.2 Sécurité vs Performances

Une CSP correctement configurée ajoute une couche de défense, mais son efficacité dépend de la politique et de son périmètre d'application. La création et la maintenance de politiques strictes ont un coût opérationnel. De plus, générer un nonce pour chaque requête et envoyer des preflight CORS peut consommer une partie des ressources du serveur et de la bande passante.

Pour CORS, une valeur appropriée de `Access-Control-Max-Age` permet au navigateur de réutiliser les résultats des preflight et de réduire les requêtes réseau répétées. Les navigateurs appliquent leurs propres limites de durée, et le bénéfice réel dépend aussi du navigateur et des conditions réseau.

---

# 4. Conclusion et perspectives d'avenir

Dans cet article, nous avons expliqué les connaissances de base et les technologies récentes pour protéger les applications Web contre les menaces.

*   **[XSS](https://kenji.blog/fr/p/web-application-vulnerability-owasp-top-10/) et [CSRF](https://kenji.blog/fr/p/web-application-vulnerability-owasp-top-10/)** : Bien qu'anciennes, ce sont des vulnérabilités qui causent encore des dommages fatals aujourd'hui. L'échappement approprié et la défense par jetons sont fondamentaux.
*   **CORS** : Contrôle les réponses inter-origines que le navigateur peut partager ; ce n'est ni une autorisation ni un blocage des requêtes simples.
*   **CSP** : Une défense en profondeur qui peut réduire l'impact du XSS ; elle doit compléter l'encodage de sortie selon le contexte, les API DOM sûres et l'assainissement si nécessaire.
*   **SameSite Cookie** : Limite l'envoi de cookies intersites, mais reste une défense complémentaire et ne remplace pas les jetons CSRF ni la validation côté serveur.

La sécurité Web évolue continuellement. CSP et SameSite réduisent certains risques, mais ne garantissent pas à eux seuls la sécurité d'une application.

Les développeurs doivent reconnaître qu'il n'y a pas de « remède miracle », et appliquer scrupuleusement une approche de **Défense en profondeur (Defense in Depth)** combinant la validation des entrées, l'échappement des sorties, la configuration adéquate des en-têtes HTTP (CSP, CORS, HSTS, etc.), et des évaluations de vulnérabilité continues.

Continuons à suivre les dernières tendances pour construire des applications Web plus sûres et plus fiables.

Références : [OWASP XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html), [OWASP CSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html), [WHATWG Fetch Standard](https://fetch.spec.whatwg.org/), [W3C Content Security Policy Level 3](https://www.w3.org/TR/CSP3/), [MDN CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS) et [MDN Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies).
