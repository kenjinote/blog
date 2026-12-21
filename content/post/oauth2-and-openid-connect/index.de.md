---
title: "OAuth 2.0 und OpenID Connect: Wie unterscheiden sich 'Authentifizierung' und 'Autorisierung'?"
description: "Hinter den Kulissen moderner Logins und wie JWT (JSON Web Token) funktioniert."
date: 2026-09-27T13:55:42+09:00
slug: oauth2-and-openid-connect
categories: ["technology", "software-development"]
tags: ["tech", "security", "authentication", "authorization", "oauth2"]
image: eyecatch.jpg
---

Es ist heutzutage alltäglich, bei der Nutzung von Webdiensten Buttons wie "Mit Google anmelden" oder "Mit X (ehemals Twitter) anmelden" zu sehen. Es gibt jedoch überraschend wenige Entwickler, die genau verstehen, was hinter den Kulissen passiert.

Dieser Mechanismus wird durch zwei Standardprotokolle unterstützt: **OAuth 2.0** und **OpenID Connect (OIDC)**. Der wichtigste erste Schritt, um diese zu verstehen, besteht darin, den Unterschied zwischen "Authentifizierung" (Authentication) und "Autorisierung" (Authorization) richtig zu erkennen.

In diesem Artikel beginnen wir mit dem Unterschied zwischen diesen beiden Konzepten, tauchen tief in den Autorisierungsfluss von OAuth 2.0 und seinen historischen Hintergrund ein und erklären die Risiken der Zweckentfremdung von OAuth zur Authentifizierung. Anschließend betrachten wir die Entstehung von OpenID Connect, das dieses Problem löst, sowie die Funktionsweise von JWT (JSON Web Token), die für moderne Authentifizierungs- und Autorisierungsinfrastrukturen unerlässlich ist.

## 1. Der grundlegende Unterschied zwischen Authentifizierung (Authentication) und Autorisierung (Authorization)

In der Welt der Sicherheit sind Authentifizierung und Autorisierung völlig unterschiedliche Konzepte. Wenn man diese verwechselt, kann dies zu schwerwiegenden Sicherheitslücken führen.

### Authentifizierung (Authentication / AuthN)
Dies ist der Prozess der Überprüfung: **"Wer bist du? (Who are you?)"**.
In der realen Welt entspricht dies der Vorlage eines Reisepasses oder Führerscheins, um die eigene Identität nachzuweisen.
Im Systemumfeld umfasst dies die Eingabe einer Benutzer-ID und eines Passworts, biometrische Authentifizierung (Fingerabdruck oder Gesicht) oder Multi-Faktor-Authentifizierung (MFA) mit einem Smartphone.

### Autorisierung (Authorization / AuthZ)
Ein Reisepass kann die Identität bestätigen, entscheidet aber nicht darüber, ob man einen VIP-Raum betreten oder eine vertrauliche Datei einsehen darf.
In der realen Welt bedeutet dies, unabhängig davon, ob man einen Reisepass hat, zu entscheiden: "Hat diese Person die Berechtigung, diesen VIP-Raum zu betreten?" oder "Darf diese Person dieses vertrauliche Dokument einsehen?".
Im Systemumfeld entspricht dies der Zugriffskontrolle, z. B. "Allgemeine Benutzer haben nur Leserechte, während Administratoren auch Schreib- und Löschrechte haben".

### Die Beziehung der beiden
Normalerweise **erfolgt die Autorisierung nach der Authentifizierung**. Erst wenn "wer du bist" (Authentifizierung) festgestellt wurde, kann entschieden werden, "was dieser Person erlaubt ist" (Autorisierung).
Diese beiden Konzepte sind jedoch unabhängig voneinander. Es kommt häufig vor, dass jemand "korrekt authentifiziert ist, aber für eine bestimmte Aktion nicht autorisiert ist".

## 2. Das Wesen und der historische Hintergrund von OAuth 2.0

OAuth 2.0 wird oft fälschlicherweise als "Protokoll für Logins" verstanden, ist aber im Wesentlichen ein **Framework für "Autorisierung" (Authorization)**.

### Historischer Hintergrund und die Entstehung von OAuth
Früher, wenn ein Webdienst die Daten eines anderen Dienstes (z. B. ein Foto-Sharing-Dienst die Freundesliste eines sozialen Netzwerks) nutzen wollte, wurde die sehr gefährliche Methode angewandt, den Benutzer aufzufordern, seine "Social-Media-ID und sein Passwort" direkt einzugeben. Dies wird als "Passwort-Antipattern" bezeichnet.

Der Benutzer übergibt sein Passwort an eine Drittanbieter-App. Wenn diese App böswillige Absichten hat, kann das Konto vollständig übernommen werden.

Um dieses Problem zu lösen, wurde **OAuth** entwickelt. Die Grundidee von OAuth besteht darin, "anstelle der Weitergabe des Passworts einen 'Schlüssel (Access-Token)' mit eingeschränkten Berechtigungen zu übergeben".

### Die Hauptrollen in OAuth 2.0
Um OAuth 2.0 zu verstehen, muss man vier Rollen kennen:

1. **Ressourcenbesitzer (Resource Owner)**: Der Benutzer, der Zugriffsrechte auf die Daten hat.
2. **Client (Client)**: Die Anwendung, die auf die Daten des Benutzers zugreifen möchte (z. B. eine Foto-Druck-App).
3. **Autorisierungsserver (Authorization Server)**: Der Server, der den Benutzer authentifiziert und ein Access-Token an den Client ausgibt (z. B. der Authentifizierungsserver von Google).
4. **Ressourcenserver (Resource Server)**: Der Server, der die Daten des Benutzers speichert, das Access-Token verifiziert und die Daten bereitstellt (z. B. die Google Photo API).

### Autorisierungscode-Fluss (Authorization Code Flow)
Die aktuellen OAuth-2.0-Sicherheitsempfehlungen raten zum Authorization-Code-Grant mit PKCE. PKCE ist für öffentliche Clients verpflichtend und wird auch für vertrauliche Clients empfohlen ([RFC 9700](https://www.rfc-editor.org/rfc/rfc9700.html)).

```mermaid
sequenceDiagram
    participant User as Ressourcenbesitzer(User)
    participant Client as Client(App)
    participant AuthZ as Autorisierungsserver
    participant Resource as Ressourcenserver

    User->>Client: Nutzung des Dienstes starten
    Client->>User: Weiterleitung zum Autorisierungsserver (PKCE code_challenge)
    User->>AuthZ: Login und Genehmigung von Berechtigungen (Zustimmungsbildschirm)
    AuthZ->>User: Weiterleitung mit Autorisierungscode
    User->>Client: Autorisierungscode übergeben
    Client->>AuthZ: Code zusammen mit `code_verifier` (PKCE) eintauschen; vertrauliche Clients zusätzlich authentifizieren
    AuthZ->>Client: Access-Token ausstellen
    Client->>Resource: Datenanforderung mit Access-Token
    Resource->>Client: Daten zurückgeben
```

Beim Authorization-Code-Grant wird ein kurzlebiger Autorisierungscode über den Browser übertragen und anschließend am Token-Endpunkt gegen Tokens eingetauscht. Ein serverseitiger vertraulicher Client führt den Austausch im Backend aus; das Access-Token läuft dabei nicht durch den Browser. Browser-SPAs und native Apps sind öffentliche Clients und erhalten Tokens selbst. Ein in eine solche App eingebettetes Client-Secret ist nicht geheim; verwenden Sie PKCE und schützen Sie die Tokens vor Offenlegung.

## 3. Die Risiken der Zweckentfremdung von OAuth zur Authentifizierung

Mit der zunehmenden Verbreitung von OAuth 2.0 dachten viele Entwickler: "Wenn wir diesen Mechanismus nutzen, können wir eine Login-Funktion implementieren, ohne dass Benutzer IDs/Passwörter verwalten müssen, oder?". Das war der Beginn des sogenannten "Social Login".

Wie bereits erwähnt, ist OAuth jedoch ein Protokoll für "Autorisierung" und nicht für "Authentifizierung". Wenn man OAuth direkt für die Authentifizierung zweckentfremdet, entstehen folgende schwerwiegende Risiken:

### 1. Das Missverständnis: "Ein Access-Token zu haben = dieser Benutzer zu sein"
Ein Access-Token zeigt "die Berechtigung für den Zugriff auf eine bestimmte Ressource" an und beweist nicht, "wer authentifiziert wurde".
Es besteht die Gefahr von Angriffen wie der "Token Substitution Attack", bei der ein böswilliger Client (App B) ein erworbenes Access-Token an einen Ziel-Client (App A) sendet, um einen Login zu versuchen.

### 2. Fehlende Informationen über das Authentifizierungsereignis
OAuth 2.0 standardisiert keine Claims zu Authentifizierungsereignissen in Access-Tokens. Format und Attribute hängen von der Implementierung ab; ein bestimmtes Token kann eigene Authentifizierungsdaten enthalten. Behandeln Sie ein Access-Token daher nicht als Nachweis einer Benutzerauthentifizierung. Benötigt die Anwendung Zeitpunkt oder Methode der Anmeldung, verwenden und prüfen Sie ein OIDC-ID-Token mit Claims wie `auth_time`, `acr` oder `amr`, sofern vorhanden.

## 4. Die Entstehung von OpenID Connect (OIDC)

Um diese "Probleme bei der Verwendung von OAuth zur Authentifizierung" grundlegend zu lösen, wurde **OpenID Connect (OIDC)** entwickelt.

OIDC ist eine Erweiterungsspezifikation von OAuth 2.0. Kurz gesagt: **"OIDC fügt dem Autorisierungsfluss von OAuth 2.0 ein ID-Token als 'Authentifizierungsnachweis' hinzu"**.

Während OAuth 2.0 ein "Access-Token (Zimmerschlüssel im Hotel)" ausstellt, stellt OIDC zusätzlich ein "ID-Token (Ausweisdokument)" aus.

### Die Rolle des ID-Tokens
OpenID Connect definiert das ID-Token als JWT. RFC 7519 legt das allgemeine JWT-Format fest, das signiert, per MAC geschützt oder verschlüsselt werden kann.

## 5. Die Funktionsweise und Verifizierung von JWT (JSON Web Token)
Dieser Abschnitt erläutert den Aufbau von JWTs und die erforderlichen Prüfungen eines OIDC-ID-Tokens.

### Die Struktur von JWT
Ein JWT stellt Claims in einem kompakten, URL-sicheren Format dar ([RFC 7519](https://www.rfc-editor.org/rfc/rfc7519.html)). JWS schützt die Integrität durch Signatur oder MAC; JWE verschlüsselt die Claims.

Ein signiertes kompaktes JWS besteht in dieser Reihenfolge aus drei Teilen:

`Header.Payload.Signature`

Die unten gezeigte Form mit drei Teilen ist ein kompaktes JWS-Beispiel; ein kompaktes JWE hat normalerweise fünf Teile. Base64URL ist eine Kodierung, keine Verschlüsselung. Der Payload eines signierten JWT ist lesbar, sofern er nicht zusätzlich verschlüsselt wurde; unverschlüsselte JWTs sollten daher keine Geheimnisse enthalten. In OIDC identifiziert `sub` den Benutzer innerhalb des Issuers, und `aud` enthält die Client-ID.

1. **Header (Header)**:
   Enthält Metainformationen wie den Token-Typ (JWT) und den für die Signatur verwendeten Algorithmus (z. B. RS256).
2. **Payload (Payload)**:
   Enthält die eigentlichen Daten (Claims). Bei einem OIDC-ID-Token sind typischerweise folgende Informationen (Standard-Claims) enthalten:
   - `iss` (Issuer): Die URL des Autorisierungsservers, der das Token ausgestellt hat.
   - `sub` (Subject): Die eindeutige Kennung des Benutzers.
   - `aud` (Audience): Der Empfänger des Tokens (Client-ID).
   - `exp` (Expiration Time): Das Ablaufdatum des Tokens.
   - `iat` (Issued At): Das Ausstellungsdatum des Tokens.

3. **Signatur / Authentifizierungstag**: Eine JWS-Signatur oder ein MAC schützt Header und Payload vor unbemerkten Änderungen, verbirgt ihren Inhalt aber nicht. Asymmetrische Signaturen verwenden einen privaten Signaturschlüssel und den passenden öffentlichen Schlüssel zur Prüfung; ein MAC verwendet ein gemeinsames Geheimnis.

### Der Verifizierungsprozess von JWT
Bevor Sie einem ID-Token vertrauen, befolgen Sie die Prüfregeln in [OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html). Im Authorization-Code-Flow erlaubt die Spezifikation bei einem direkt vom Token-Endpunkt empfangenen Token auch die TLS-Serverprüfung anstelle der Signaturprüfung.

1. **Signatur und Algorithmus**: Akzeptieren Sie nur für den Issuer konfigurierte Signaturalgorithmen und prüfen Sie mit dem passenden Issuer-Schlüssel (etwa einem veröffentlichten JWKS-Schlüssel für asymmetrische Signaturen oder dem eingerichteten gemeinsamen Geheimnis für MAC).
2. **Überprüfung von `iss` (Issuer)**: Überprüfen Sie, ob das Token von dem erwarteten Autorisierungsserver ausgestellt wurde.
3. **Überprüfung von `aud` (Audience)**: Überprüfen Sie, ob das Token für Ihre eigene Anwendung ausgestellt wurde (um zu verhindern, dass Tokens, die für andere Apps bestimmt sind, wiederverwendet werden).
4. **Überprüfung von `exp` (Expiration)**: Stellen Sie sicher, dass das Token nicht abgelaufen ist.

5. **`nonce` prüfen**: Wurde in der Authentifizierungsanfrage ein `nonce` gesendet, muss derselbe Wert im ID-Token geprüft werden.

Bei OIDC muss `aud` die eigene `client_id` enthalten; zusätzliche Audiences sind nur zu akzeptieren, wenn sie erwartet werden. Bei mehreren Audiences ist `azp` zu prüfen. `iss` muss exakt dem erwarteten Issuer entsprechen. Akzeptieren Sie nur für diesen Issuer konfigurierte Signaturalgorithmen.

## Zusammenfassung

*   **Authentifizierung (AuthN)** überprüft, "wer jemand ist", während **Autorisierung (AuthZ)** kontrolliert, "was jemand darf".
*   **OAuth 2.0** ist ein "Autorisierungs"-Protokoll zur sicheren Delegierung von Zugriffsrechten (Access-Token) auf Ressourcen.
*   Es ist gefährlich, OAuth unverändert für den Login (Authentifizierung) zu verwenden.
*   **OpenID Connect (OIDC)** erweitert OAuth 2.0 und ist ein "Authentifizierungs"-Protokoll zur Realisierung sicherer Logins.
*   Das von OIDC ausgestellte **ID-Token (JWT)** beweist das Authentifizierungsergebnis des Benutzers und eine angemessene Verifizierung (Signatur, `iss`, `aud`, `exp`) ist unerlässlich.

Wenn Sie diese Protokolle und Konzepte richtig verstehen und implementieren, können Sie Anwendungen entwickeln, die für Benutzer bequem und gleichzeitig sicher sind. In der modernen Web- und Mobile-Entwicklung ist das Wissen über OAuth 2.0 und OIDC eine unverzichtbare Voraussetzung.
