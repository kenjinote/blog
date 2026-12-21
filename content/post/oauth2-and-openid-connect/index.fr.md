---
title: "OAuth 2.0 et OpenID Connect : Quelle est la différence entre « Authentification » et « Autorisation »"
description: "Les coulisses de la connexion moderne et le fonctionnement des JWT (JSON Web Token)."
date: 2026-09-27T13:55:42+09:00
slug: oauth2-and-openid-connect
categories: ["technology", "software-development"]
tags: ["tech", "security", "authentication", "authorization", "oauth2"]
image: eyecatch.jpg
---

Il est monnaie courante de voir des boutons tels que « Se connecter avec Google » ou « Se connecter avec X (anciennement Twitter) » lors de l'utilisation de services web. Cependant, étonnamment, peu de développeurs comprennent exactement ce qui se passe en coulisses.

Ce système repose sur deux protocoles standards : **OAuth 2.0** et **OpenID Connect (OIDC)**. La première étape, et la plus importante, pour les comprendre est de bien différencier l'« Authentification » (Authentication) de l'« Autorisation » (Authorization).

Dans cet article, nous allons explorer en profondeur ces concepts, en commençant par la différence entre ces deux termes, puis en examinant le flux d'autorisation d'OAuth 2.0, son contexte historique, les risques liés à l'utilisation d'OAuth pour l'authentification et comment OpenID Connect a été créé pour résoudre ce problème. Enfin, nous détaillerons le fonctionnement des JWT (JSON Web Token), devenus indispensables dans les infrastructures modernes d'authentification et d'autorisation.

## 1. La différence fondamentale entre Authentification (Authentication) et Autorisation (Authorization)

Dans le domaine de la sécurité, l'authentification et l'autorisation sont des concepts totalement distincts. Les confondre peut créer d'importantes failles de sécurité.

### Authentification (Authentication / AuthN)
C'est le processus qui répond à la question **« Qui êtes-vous ? » (Who are you?)**.
Dans le monde réel, cela équivaut à présenter un passeport ou un permis de conduire pour prouver son identité.
Sur un système, cela correspond à la saisie d'un identifiant et d'un mot de passe, à l'authentification biométrique (empreinte digitale ou visage), ou encore à l'authentification multifacteur (MFA) via un smartphone.

### Autorisation (Authorization / AuthZ)
Un passeport peut établir l’identité, mais il ne détermine pas à lui seul si l’on peut entrer dans une salle VIP ou consulter un document confidentiel.
Dans le monde réel, cela consiste à déterminer, que vous ayez un passeport ou non, si « vous avez l'autorisation d'entrer dans cette salle VIP » ou si « vous pouvez consulter ce document confidentiel ».
Sur un système, cela correspond au contrôle d'accès, comme « autoriser la lecture seule pour les utilisateurs normaux, et autoriser également l'écriture/suppression pour les administrateurs ».

### La relation entre les deux
Généralement, **l'autorisation a lieu après l'authentification**. Ce n'est qu'une fois que l'on a déterminé « qui vous êtes » (authentification) que l'on peut juger de « ce qui vous est permis » (autorisation).
Toutefois, ces deux concepts sont indépendants, et il est tout à fait courant de rencontrer des situations où un utilisateur est « correctement authentifié, mais non autorisé à effectuer une action spécifique ».

## 2. La nature d'OAuth 2.0 et son contexte historique

OAuth 2.0 est souvent confondu à tort avec un « protocole de connexion », mais il s'agit fondamentalement d'un **framework d'« Autorisation » (Authorization)**.

### Contexte historique et naissance d'OAuth
Autrefois, lorsqu'un service web souhaitait utiliser les données d'un autre service (par exemple, un service de partage de photos voulant accéder à la liste d'amis d'un réseau social), on demandait souvent à l'utilisateur de saisir directement « l'identifiant et le mot de passe du réseau social », ce qui était une méthode extrêmement dangereuse. C'est ce qu'on appelle l'« anti-pattern du mot de passe ».

L'utilisateur confiait ainsi son mot de passe à une application tierce. Si cette application était malveillante, le compte pouvait être entièrement piraté.

**OAuth** a été créé pour résoudre ce problème. L'idée de base d'OAuth est de « fournir une « clé » (jeton d'accès ou access token) dotée de droits limités, plutôt que de donner le mot de passe ».

### Les rôles principaux d'OAuth 2.0
Pour comprendre OAuth 2.0, il faut saisir quatre rôles distincts.

1. **Propriétaire de la ressource (Resource Owner)** : L'utilisateur qui possède les droits d'accès aux données.
2. **Client (Client)** : L'application qui souhaite accéder aux données de l'utilisateur (ex : une application d'impression de photos).
3. **Serveur d'autorisation (Authorization Server)** : Le serveur qui authentifie l'utilisateur et délivre un jeton d'accès au client (ex : le serveur d'authentification de Google).
4. **Serveur de ressources (Resource Server)** : Le serveur qui stocke les données de l'utilisateur, vérifie le jeton d'accès et fournit les données (ex : l'API de Google Photos).

### Flux du code d'autorisation (Authorization Code Flow)
Les recommandations de sécurité OAuth 2.0 actuelles préconisent le flux du code d’autorisation avec PKCE. PKCE est obligatoire pour les clients publics et recommandé aussi pour les clients confidentiels ([RFC 9700](https://www.rfc-editor.org/rfc/rfc9700.html)).

```mermaid
sequenceDiagram
    participant User as Propriétaire de la ressource (User)
    participant Client as Client (App)
    participant AuthZ as Serveur d'autorisation
    participant Resource as Serveur de ressources

    User->>Client: Début d'utilisation du service
    Client->>User: Rediriger vers le serveur d’autorisation (PKCE code_challenge)
    User->>AuthZ: Connexion et approbation des droits (écran de consentement)
    AuthZ->>User: Octroi du code d'autorisation et redirection
    User->>Client: Transmission du code d'autorisation
    Client->>AuthZ: Échanger le code avec `code_verifier` (PKCE) ; authentifier aussi le client s’il est confidentiel
    AuthZ->>Client: Émission du jeton d'accès
    Client->>Resource: Présentation du jeton d'accès pour demander les données
    Resource->>Client: Renvoi des données
```

Le flux du code d’autorisation fait transiter un code de courte durée par le navigateur, puis l’échange contre des jetons au point de terminaison des jetons. Un client confidentiel côté serveur effectue cet échange dans son backend : le jeton d’accès ne passe donc pas par le navigateur. Les SPA dans le navigateur et les applications natives sont des clients publics qui reçoivent les jetons eux-mêmes. Un secret client intégré à ces applications n’est pas secret ; utilisez PKCE et protégez les jetons contre toute exposition.

## 3. Les risques de détourner OAuth pour l'authentification

Avec la popularisation d'OAuth 2.0, de plus en plus de développeurs ont pensé : « En utilisant ce système, ne pourrions-nous pas implémenter une fonctionnalité de connexion sans que l'utilisateur ait à gérer un identifiant/mot de passe ? ». C'est ainsi qu'a commencé le « Social Login ».

Cependant, comme mentionné précédemment, OAuth est un protocole d'« autorisation » et non d'« authentification ». Détourner OAuth pour l'utiliser tel quel comme authentification engendre des risques importants.

### 1. L'idée fausse que « posséder un jeton d'accès = être cet utilisateur »
Un jeton d'accès indique le « droit d'accéder à une ressource spécifique » et ne prouve pas « qui a été authentifié ».
Il existe un risque d'attaque par substitution de jeton (Token Substitution Attack), où un client malveillant (App B) utilise un jeton d'accès qu'il a obtenu et l'envoie à un client cible (App A) pour tenter de s'y connecter.

### 2. Le manque d'informations sur l'événement d'authentification
OAuth 2.0 ne normalise pas les claims relatifs aux événements d’authentification dans les jetons d’accès. Leur format et leurs attributs dépendent de l’implémentation ; un jeton donné peut contenir des données d’authentification propres au fournisseur. Ne considérez donc pas un jeton d’accès comme une preuve d’authentification de l’utilisateur. Si l’application a besoin de l’heure ou de la méthode d’authentification, utilisez un ID Token OIDC et validez les claims `auth_time`, `acr` ou `amr` lorsqu’ils sont présents.

## 4. La naissance d'OpenID Connect (OIDC)

Pour résoudre fondamentalement ces « problèmes liés à l'utilisation d'OAuth pour l'authentification », **OpenID Connect (OIDC)** a vu le jour.

OIDC a été conçu comme une spécification d'extension d'OAuth 2.0. En un mot, il s'agit **d'ajouter un « certificat d'authentification » appelé Jeton d'identité (ID Token) au-dessus du flux d'autorisation d'OAuth 2.0**.

Là où OAuth 2.0 délivre un « jeton d'accès (la clé d'une chambre d'hôtel) », OIDC y ajoute un « jeton d'identité (une pièce d'identité) ».

### Le rôle du jeton d'identité
OpenID Connect définit l’ID Token comme un JWT. La RFC 7519 spécifie le format général des JWT, qui peuvent être signés, protégés par MAC ou chiffrés.

## 5. Le fonctionnement et la vérification des JWT (JSON Web Token)
Cette section présente la structure des JWT et les vérifications nécessaires pour valider un ID Token OIDC.

### Structure d'un JWT
Un JWT représente des claims dans un format compact et sûr pour les URL ([RFC 7519](https://www.rfc-editor.org/rfc/rfc7519.html)). JWS protège l’intégrité par signature ou MAC ; JWE chiffre les claims.

Un JWS compact signé se compose de trois parties, dans cet ordre :

`Header.Payload.Signature`

La forme à trois parties ci-dessous est un exemple de JWS compact ; un JWE compact comporte généralement cinq parties. Base64URL est un encodage, pas un chiffrement. Le payload d’un JWT signé reste lisible s’il n’est pas chiffré séparément : ne mettez pas de secrets dans un JWT non chiffré. En OIDC, `sub` identifie l’utilisateur dans l’espace de noms de l’émetteur et `aud` inclut l’identifiant client.

1. **Header (En-tête)** :
   Il contient des méta-informations telles que le type de jeton (JWT) et l'algorithme utilisé pour la signature (ex : RS256).
2. **Payload (Charge utile)** :
   Il contient les données réelles (revendications ou claims). Dans le cas d'un jeton d'identité OIDC, il inclut les informations suivantes (revendications standards) :
   - `iss` (Issuer) : L'URL du serveur d'autorisation qui a émis le jeton.
   - `sub` (Subject) : L'identifiant unique de l'utilisateur.
   - `aud` (Audience) : Le destinataire du jeton (ID du client).
   - `exp` (Expiration Time) : La date et l'heure d'expiration du jeton.
   - `iat` (Issued At) : La date et l'heure d'émission du jeton.

3. **Signature / balise d’authentification**: Une signature JWS ou un MAC protège le header et le payload contre les modifications non détectées, mais n’en masque pas le contenu. Une signature asymétrique utilise une clé privée pour signer et la clé publique correspondante pour vérifier ; un MAC utilise un secret partagé.

### Le processus de vérification d'un JWT
Avant de faire confiance à un ID Token, suivez les règles de validation d’[OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html). Dans le flux du code d’autorisation, la spécification permet aussi de valider le serveur TLS d’un jeton reçu directement du point de terminaison des jetons au lieu de vérifier sa signature.

1. **Signature et algorithme** : N’acceptez que les algorithmes de signature configurés pour l’émetteur et vérifiez avec la clé correspondante (par exemple, une clé publique JWKS pour une signature asymétrique ou le secret partagé configuré pour un MAC).
2. **Vérification de l'`iss` (Issuer)** : On vérifie que le jeton a bien été émis par le serveur d'autorisation attendu.
3. **Vérification de l'`aud` (Audience)** : On vérifie que le jeton a été émis pour sa propre application. (Pour éviter qu'un jeton destiné à une autre application ne soit réutilisé).
4. **Vérification de l'`exp` (Expiration)** : On vérifie que le jeton n'a pas expiré.

5. **Vérifier `nonce`** : si un `nonce` a été envoyé dans la requête d’authentification, vérifiez que l’ID Token contient la même valeur.

En OIDC, `aud` doit inclure votre `client_id` ; n’acceptez d’autres audiences que si elles sont prévues et vérifiez `azp` s’il y en a plusieurs. `iss` doit correspondre exactement à l’émetteur attendu. N’acceptez que les algorithmes configurés pour cet émetteur.

## Résumé

*   **L'authentification (AuthN)** vérifie « qui vous êtes », et **l'autorisation (AuthZ)** contrôle « ce que vous pouvez faire ».
*   **OAuth 2.0** est un protocole d'« autorisation » permettant de déléguer en toute sécurité le droit d'accès à des ressources (via un jeton d'accès).
*   Il est dangereux d'utiliser OAuth tel quel pour la connexion (l'authentification).
*   **OpenID Connect (OIDC)** est un protocole d'« authentification » qui étend OAuth 2.0 pour permettre une connexion sécurisée.
*   Le **jeton d'identité (JWT)** délivré par OIDC prouve le résultat de l'authentification de l'utilisateur, et sa vérification appropriée (signature, `iss`, `aud`, `exp`) est indispensable.

Comprendre et implémenter correctement ces protocoles et concepts permet de construire des applications à la fois pratiques pour les utilisateurs et hautement sécurisées. Dans le développement web et mobile moderne, la maîtrise d'OAuth 2.0 et d'OIDC est désormais une compétence indispensable.
