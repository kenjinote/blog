---
title: "Différence essentielle entre XSS et CSRF et mesures de défense modernes"
description: "Comment les deux principales vulnérabilités des applications Web sont-elles exploitées ?"
slug: cross-site-scripting-xss-csrf-security
categories:
  - software-development
  - security
tags:
  - tech
  - security
  - xss
  - csrf
  - web-security
image: eyecatch.jpg
date: 2026-09-27T23:49:42+09:00
lastmod: 2026-12-26T15:30:00+09:00
---

## Introduction

Dans les applications Web modernes, la sécurité n'est pas simplement une fonctionnalité supplémentaire, mais l'un des éléments les plus importants qui forment la base du système. Parmi elles, **XSS (Cross-Site Scripting)** et **CSRF (Cross-Site Request Forgery)** sont des vulnérabilités graves qui ont une longue histoire et qui sont encore découvertes dans de nombreuses applications Web. Bien qu'elles soient souvent confondues, leurs mécanismes d'attaque et leurs mesures de défense sont fondamentalement différents.

Dans cet article, nous clarifierons la différence essentielle entre XSS et CSRF, comment les attaquants exploitent ces vulnérabilités, et détaillerons les mesures de défense modernes que les développeurs doivent implémenter, tout en intégrant l'évolution historique.

---

## 1. Au cœur du XSS (Cross-Site Scripting)

Le XSS est une technique d'attaque où un attaquant injecte un script malveillant (principalement du JavaScript) dans une page Web et le fait exécuter sur les navigateurs d'autres utilisateurs qui visitent cette page. L'essence de cette attaque réside dans le fait que "des données non fiables sont interprétées comme du code exécutable sans passer par un traitement approprié".

### Les 3 principaux types de XSS

Le XSS peut être décrit selon la façon dont les données sont stockées ou réfléchies et selon le lieu où elles sont interprétées de manière dangereuse. Ces catégories ne sont pas exclusives : des données stockées ou réfléchies peuvent aussi être traitées dangereusement côté client.

#### 1. Stored XSS (XSS stocké)
Le XSS stocké peut toucher plusieurs visiteurs. Le script malveillant est enregistré côté serveur, par exemple dans une base de données ou un système de fichiers. Quand un utilisateur consulte une page contenant ces données, le script est envoyé au navigateur et exécuté. Sa gravité dépend des privilèges et du contexte d’exécution.
*   **Emplacements typiques :** Sections de commentaires, forums, profils d'utilisateurs, fonctionnalités d'évaluation, etc.
*   **Menaces :** L'étendue de l'impact est très large, et tous les utilisateurs qui ouvrent la page peuvent en être victimes.

#### 2. Reflected XSS (XSS réfléchi)
Le Reflected XSS se produit lorsque le script malveillant n'est pas stocké sur le serveur, mais est envoyé dans le cadre de la requête (comme les paramètres d'URL ou les données de formulaire) et est "réfléchi" tel quel dans la réponse du serveur.
*   **Emplacements typiques :** Pages de résultats de recherche, affichage de messages d'erreur, transmission de données entre les étapes, etc.
*   **Méthode d'attaque :** L'attaquant fait cliquer l'utilisateur sur une URL contenant des paramètres malveillants (en utilisant des e-mails de phishing ou des réseaux sociaux) pour accomplir l'attaque.

#### 3. DOM-based XSS
Le XSS basé sur le DOM apparaît lorsque le JavaScript côté client traite des données non fiables dans un puits dangereux (sink). Les données peuvent aussi avoir transité par un serveur ; le point déterminant est que le traitement dangereux se produit côté client.
*   **Mécanisme :** Se produit lorsque le JavaScript de l'application lit des données à partir de sources contrôlables par l'attaquant telles que `window.location` ou `document.referrer`, et les passe directement à des points d'exécution dangereux (sinks) comme `innerHTML` ou `eval()`.
*   **Menaces :** Il ne laisse souvent aucune trace dans les journaux du serveur, ce qui le rend parfois difficile à détecter par des WAF (Web Application Firewall) et autres.

### Dommages causés par le XSS et méthodes d'exécution de scripts en contexte

Lorsqu'un XSS réussit, le script de l'attaquant s'exécute sur le navigateur de l'utilisateur avec la même origine (privilèges) que le site Web. Cela entraîne les dommages graves suivants :

1.  **Détournement de session (Session Hijacking) :** Si un cookie d’authentification ne possède pas `HttpOnly`, l’attaquant peut voler son identifiant de session via `document.cookie`. Même avec `HttpOnly`, le XSS peut encore envoyer des requêtes authentifiées au nom de l’utilisateur.
2.  **Exécution d'opérations non autorisées :** Fait exécuter en arrière-plan n'importe quelle opération dans l'application (changement de mot de passe, transfert d'argent, envoi de messages, etc.) avec les privilèges de l'utilisateur.
3.  **Hameçonnage (Phishing) :** Dessine un faux formulaire de connexion sur le DOM pour voler directement les informations d'authentification de l'utilisateur.
4.  **Distribution de logiciels malveillants :** Dans les campagnes qui exploitent aussi des vulnérabilités non corrigées du navigateur, une redirection vers un contenu malveillant peut contribuer à une infection.

### Mesures de défense modernes contre le XSS

Pour prévenir le XSS, une approche de défense en profondeur (Defense in Depth) est indispensable.

#### 1. Traitement d'échappement selon le contexte (Output Encoding)
La mesure la plus fondamentale et importante est le processus d'échappement (encodage) qui convertit les entrées de l'utilisateur en chaînes inoffensives lors de leur affichage sur une page Web. Ce qui est important, c'est de choisir la méthode d'échappement appropriée en fonction du **contexte où les données sont affichées (corps HTML, attributs HTML, dans du JavaScript, dans du CSS, dans une URL, etc.)**. De nombreux frameworks Web modernes (React, Vue, Angular, etc.) effectuent un échappement HTML par défaut, mais la prudence reste de mise.

#### 2. Introduction de la CSP (Content Security Policy)
La CSP limite les scripts et autres ressources que le navigateur peut charger ou exécuter ; elle constitue une couche de défense supplémentaire qui peut réduire l’impact du XSS.
```http
Content-Security-Policy: default-src 'self'; script-src 'self' https://trusted.cdn.com;
```
Cet exemple simplifié utilise une liste d’hôtes autorisés. La CSP est une couche de défense supplémentaire, et non un substitut à l’encodage de sortie adapté au contexte, aux API DOM sûres ou à la désinfection HTML. En production, privilégiez si possible une politique stricte fondée sur des nonces ou des hachages, et limitez soigneusement les hôtes de confiance.

#### 3. Utilisation de l'attribut de Cookie HttpOnly
En ajoutant l'attribut `HttpOnly` aux cookies qui stockent des éléments comme les ID de session, il devient impossible pour le JavaScript (ex: `document.cookie`) d'accéder à ce cookie. Cela n'empêche pas l'occurrence du XSS lui-même, mais c'est une mesure d'atténuation importante qui réduit considérablement le risque de détournement de session par le XSS.


#### 4. API DOM sûres et assainissement du HTML

Pour insérer uniquement du texte brut, utilisez des API DOM telles que `textContent`, qui n’interprètent pas la valeur comme du HTML ; ne transmettez pas de chaînes non fiables à des puits qui analysent le HTML, comme `innerHTML`. Si une fonctionnalité doit accepter du HTML enrichi, assainissez-le avant son insertion dans le DOM avec un outil maintenu tel que DOMPurify. Ne modifiez pas le balisage après l’assainissement et gardez l’outil à jour. Les attributs recevant une URL, comme `href` et `src`, exigent aussi de valider les schémas autorisés : ne comptez pas uniquement sur l’assainissement. Lorsque le navigateur le prend en charge, Trusted Types associé à CSP peut limiter les valeurs acceptées par les puits DOM concernés. Trusted Types n’assainit pas les données lui-même ; la politique doit toujours les valider ou les assainir correctement. Consultez aussi le [guide OWASP de prévention du XSS](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html).

---

## 2. L'essence du CSRF (Cross-Site Request Forgery)

Le CSRF est une attaque où un attaquant dirige un utilisateur vers un site piège, forçant l'utilisateur à envoyer des requêtes involontaires à un autre site Web sur lequel il est déjà authentifié (connecté).

Alors que le XSS "fait exécuter un script non autorisé dans le navigateur", le CSRF est fondamentalement différent en ce qu'il "exploite le comportement standard du navigateur (envoi automatique de cookies) pour envoyer une requête non autorisée".

### Le mécanisme du CSRF : L'exploitation de "l'envoi automatique de cookies"

Le navigateur joint automatiquement les cookies lorsque leurs conditions d’envoi sont réunies, y compris pour certaines requêtes déclenchées par des images ou formulaires d’un autre site. Toutefois, `SameSite`, `Secure`, Domain, Path et les restrictions du navigateur peuvent empêcher cet envoi.

**Scénario d’attaque :**

Cet exemple pédagogique suppose une application vulnérable : le cookie d’authentification autorise l’envoi intersite avec `SameSite=None; Secure`, sans validation de jeton CSRF ni contrôle d’Origin. `bank.example` et `attacker.invalid` sont des domaines réservés appartenant à des sites distincts.
L’exemple suppose également que les paramètres et fonctions de confidentialité du navigateur autorisent l’envoi de ce cookie intersite (tiers).
1.  L'utilisateur se connecte au site de la banque (`bank.example`) et reçoit un cookie de session.
2.  L'utilisateur visite le site piège de l'attaquant (`attacker.invalid`) dans un autre onglet.
3.  Le site piège est configuré avec un formulaire caché et un script d'envoi automatique comme suit :
    ```html
    <form action="https://bank.example/transfer" method="POST" id="csrf-form">
        <input type="hidden" name="toAccount" value="ATTACKER_ACCOUNT">
        <input type="hidden" name="amount" value="1000000">
    </form>
    <script>document.getElementById('csrf-form').submit();</script>
    ```
4.  Le navigateur envoie une requête POST à `bank.example`. À ce moment-là, **le cookie de session du site de la banque est automatiquement joint.**
5.  Le serveur de la banque traite cela comme une requête d'un utilisateur légitime puisqu'il contient un cookie de session valide, et le transfert de fonds non autorisé est exécuté.

### Évolution historique des mesures de défense contre le CSRF et meilleures pratiques actuelles

Pour prévenir le CSRF, il est nécessaire de vérifier si la requête "a été envoyée depuis la page légitime prévue".

#### 1. Jetons CSRF (Anti-CSRF Tokens) : Une défense traditionnelle et fiable
La mesure de défense la plus ancienne, la plus largement utilisée et fiable est le jeton CSRF (Synchronizer Token Pattern).
*   Le serveur génère un jeton aléatoire et imprévisible pour chaque session et le stocke côté serveur (dans la session, etc.).
*   Ce jeton est intégré en tant que champ caché dans le formulaire HTML envoyé au client.
*   Lors de la soumission du formulaire, le serveur compare le jeton envoyé avec le jeton stocké côté serveur et traite la requête uniquement s'ils correspondent.
Bien qu'un attaquant puisse forcer l'envoi d'une requête depuis le site piège, il ne peut pas lire la page du site cible pour obtenir le jeton correct (en raison de la Same-Origin Policy), ce qui fait échouer l'attaque.

#### 2. Le modèle Double Submit Cookie
C'est une technique souvent utilisée dans les API qui ne conservent pas d'état (session) côté serveur.
*   Le serveur génère un jeton aléatoire et l'envoie au client sous forme de cookie.
*   Le JavaScript du client lit la valeur de ce cookie et la définit dans l'en-tête de la requête (ex: `X-CSRF-Token`) avant de l'envoyer.
*   Le serveur vérifie si la valeur du jeton dans le cookie et la valeur du jeton dans l'en-tête correspondent.
Les étapes ci-dessus décrivent une simple vérification d’égalité. Il est déconseillé de s’y fier seule lorsqu’un attaquant peut injecter des cookies. Privilégiez la protection intégrée du framework. Avec Double Submit, vérifiez un jeton Signed Double Submit authentifié par HMAC avec un secret du serveur et lié à la session authentifiée courante. Les API utilisant des en-têtes personnalisés doivent aussi éviter d’autoriser un accès CORS avec identifiants à des origines non fiables.

#### 3. Attribut de Cookie SameSite : Une défense puissante par les navigateurs modernes
L’attribut `SameSite` contrôle l’envoi intersite des cookies et constitue une couche de défense. Dans les applications généralistes, combinez-le avec des jetons CSRF ou une validation d’Origin plutôt que de les remplacer.

*   `SameSite=Strict`: Les cookies ne sont envoyés dans aucune requête cross-site, y compris les navigations de niveau supérieur comme les clics sur des liens. C'est le plus sûr, mais cela peut affecter l'expérience utilisateur (UX), car l'état de connexion n'est pas maintenu lors du suivi de liens depuis d'autres sites.
*   `SameSite=Lax` : les cookies ne sont pas envoyés avec les requêtes intersites, comme le chargement d’images ou les requêtes POST, mais le sont lors des navigations de premier niveau utilisant une méthode sûre, comme un clic sur un lien GET. Cela peut bloquer la plupart des attaques CSRF par formulaire POST malveillant intersite, mais ne protège pas les points de terminaison GET qui modifient l’état. Lorsque l’attribut est omis, certains navigateurs appliquent Lax par défaut. Avec cette valeur par défaut uniquement, le cookie peut aussi être envoyé dans une requête POST intersite pendant environ deux minutes après sa création. Définissez SameSite explicitement au lieu de dépendre de la valeur par défaut ; l’exception de deux minutes ne s’applique pas à un attribut `SameSite=Lax` explicite.
*   `SameSite=None` : Supprime la restriction SameSite sur l’envoi intersite et exige `Secure`. Les autres conditions d’envoi et restrictions du navigateur restent applicables.

SameSite distingue les sites, pas les origines : des sous-domaines frères d’un même domaine enregistrable peuvent être considérés comme appartenant au même site. Lax ne protège pas non plus une route qui modifie l’état par GET. Utilisez des méthodes HTTP appropriées pour les changements d’état et une validation CSRF côté serveur. Le comportement Lax par défaut pouvant comporter des exceptions, définissez explicitement les attributs nécessaires.

---

## Corrélation entre XSS et CSRF et conclusion

Le diagramme suivant montre la différence dans le flux des attaques.

```mermaid
graph TD
    subgraph XSS Attack
        A["Attaquant"] -- "Injection de script malveillant" --> B["Serveur Web"]
        B -- "Page contenant le script" --> C["Navigateur de la victime"]
        C -- "Vol de l’ID de session (sans HttpOnly)" --> A
    end

    subgraph CSRF Attack
        D["Victime"] -- "Connexion" --> E["Serveur Web"]
        D -- "Visite" --> F["Site piège de l'attaquant"]
        F -- "Requête forcée avec Cookie" --> E
    end
```

Le XSS et le CSRF sont des vulnérabilités différentes, mais **si le XSS est présent, la plupart des mesures contre le CSRF sont invalidées**. En effet, les scripts exécutés via le XSS fonctionnent à l'intérieur de la page légitime, ce qui leur permet de lire les jetons CSRF ou d'envoyer des requêtes depuis la même origine.

Par conséquent, pour garantir la sécurité d'une application Web, il est nécessaire de construire une base solide en neutralisant d'abord complètement le XSS (échappement approprié et CSP), puis en implémentant les mesures contre le CSRF (Cookie SameSite et jetons CSRF).

Il est important que les développeurs ne fassent pas aveuglément confiance aux fonctionnalités de sécurité fournies par les frameworks, mais comprennent les mécanismes essentiels de ces vulnérabilités et conçoivent des défenses aux niveaux appropriés.

## Références

- [OWASP: XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [OWASP: CSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
- [OWASP: DOM based XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html)
- [OWASP: Content Security Policy Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html)
- [MDN: Cross-site request forgery (CSRF)](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/CSRF)
- [MDN: Set-Cookie header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie)
