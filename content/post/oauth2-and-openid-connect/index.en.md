---
title: "OAuth 2.0 and OpenID Connect: What is the Difference Between 'Authentication' and 'Authorization'?"
description: "Behind the scenes of modern login and how JWT (JSON Web Token) works."
date: 2026-09-27T13:55:42+09:00
slug: oauth2-and-openid-connect
categories: ["technology", "software-development"]
tags: ["tech", "security", "authentication", "authorization", "oauth2"]
image: eyecatch.jpg
---

It is an everyday occurrence to see buttons like "Log in with Google" or "Log in with X (formerly Twitter)" when using web services. However, surprisingly few developers accurately understand what is happening behind the scenes.

Supporting this mechanism are two standard protocols: **OAuth 2.0** and **OpenID Connect (OIDC)**. And the most important first step to understanding these is to correctly recognize the difference between "Authentication" and "Authorization".

This article will begin with the difference between these two concepts, and then delve deeply into the OAuth 2.0 authorization flow, its historical background, the risks of repurposing OAuth for authentication and OpenID Connect which was born to solve them, and further, the mechanism of JWT (JSON Web Token) which is essential for modern authentication and authorization infrastructure.

## 1. The Fundamental Difference Between Authentication and Authorization

In the security world, authentication and authorization are entirely different concepts. Confusing them can lead to critical security holes.

### Authentication (AuthN)
This is the process of confirming **"Who are you?"**
In the real world, this is equivalent to presenting a passport or driver's license to prove your identity.
In a system, entering a user ID and password, biometric authentication (fingerprint or face), or multi-factor authentication (MFA) using a smartphone fall into this category.

### Authorization (AuthZ)
A passport can establish identity, but it does not by itself determine whether you may enter a VIP room or view a confidential file.
In the real world, regardless of whether you have a passport, it is the act of judging "Do you have the authority to enter this VIP room?" or "Can you view this confidential file?".
In a system, access controls such as "Allow read-only access to general users, and allow write/delete access to administrators" fall into this category.

### Relationship Between the Two
Usually, **authorization takes place after authentication**. This is because you can only determine "what is permitted for that person (authorization)" after confirming "who you are (authentication)".
However, these two are independent concepts, and the state of being "properly authenticated, but not authorized for a specific operation" happens quite normally.

## 2. The Essence and Historical Background of OAuth 2.0

OAuth 2.0 is often misunderstood as a "protocol for login," but essentially it is a **framework for "Authorization"**.

### Historical Background and the Birth of OAuth
In the past, when a web service wanted to use data from another service (e.g., a photo-sharing service using a social network's friend list), a very dangerous method was used where the user was asked to directly input their "social network ID and password". This is known as the "password anti-pattern".

Users would hand their passwords over to a third-party app, and if that app had malicious intent, the account could be completely hijacked.

To solve this problem, **OAuth** was born. The basic idea of OAuth is "instead of handing over a password, hand over a 'key (access token)' with limited privileges."

### Key Roles (Actors) in OAuth 2.0
To understand OAuth 2.0, you need to grasp four roles:

1. **Resource Owner**: The user who has access rights to the data.
2. **Client**: The application that wants to access the user's data (e.g., a photo printing app).
3. **Authorization Server**: The server that authenticates the user and issues access tokens to the client (e.g., Google's authentication server).
4. **Resource Server**: The server that holds the user's data, verifies the access token, and provides the data (e.g., Google Photo API).

### Authorization Code Flow
Current OAuth 2.0 security guidance recommends the Authorization Code grant with PKCE. PKCE is required for public clients and recommended for confidential clients as well ([RFC 9700](https://www.rfc-editor.org/rfc/rfc9700.html)).

```mermaid
sequenceDiagram
    participant User as Resource Owner (User)
    participant Client as Client (App)
    participant AuthZ as Authorization Server
    participant Resource as Resource Server

    User->>Client: Start using the service
    Client->>User: Redirect to Authorization Server (PKCE code_challenge)
    User->>AuthZ: Login and approve permissions (Consent screen)
    AuthZ->>User: Redirect with Authorization Code
    User->>Client: Pass Authorization Code
    Client->>AuthZ: Exchange the code with `code_verifier` (PKCE); authenticate confidential clients as well
    AuthZ->>Client: Issue Access Token
    Client->>Resource: Present Access Token to request data
    Resource->>Client: Return data
```

The Authorization Code grant sends a short-lived authorization code through the browser, then exchanges it for tokens at the token endpoint. A server-side confidential client performs that exchange in its backend, so the access token does not pass through the browser. Browser-based SPAs and native apps are public clients and receive tokens themselves. A client secret embedded in such an app is not secret; use PKCE and protect tokens from exposure.

## 3. The Risks of Repurposing OAuth for Authentication

As OAuth 2.0 became widespread, more developers thought, "Can't we use this mechanism to implement a login feature without making users manage their ID/passwords?" This was the beginning of so-called "Social Login."

However, as mentioned earlier, OAuth is a protocol for "authorization", not a protocol for "authentication". Repurposing OAuth directly for authentication poses the following serious risks:

### 1. The Misconception That "Holding an Access Token = Being That User"
An access token indicates "the authority to access a specific resource," and it does not prove "who has been authenticated."
There is a risk of a "Token Substitution Attack," where a malicious other client (App B) tries to log in by sending an access token it acquired to a target client (App A).

### 2. Lack of Information About Authentication Events
OAuth 2.0 does not standardize authentication-event claims in access tokens. Their format and attributes depend on the implementation, and a particular token may contain custom authentication data. Do not treat an access token as proof of user authentication. If the application needs the time or method of authentication, use an OIDC ID Token and validate claims such as `auth_time`, `acr`, or `amr` when provided.

## 4. The Birth of OpenID Connect (OIDC)

To fundamentally solve these "problems when using OAuth for authentication," **OpenID Connect (OIDC)** was born.

OIDC was created as an extension specification of OAuth 2.0. In short, it is **"riding an 'authentication certificate' called an ID Token on top of the OAuth 2.0 authorization flow."**

While OAuth 2.0 issues an "access token (hotel room key)", OIDC issues an "ID token (identification card)" in addition to it.

### The Role of the ID Token
OpenID Connect defines the ID Token as a JWT. RFC 7519 specifies the general JWT format, which can be signed, MACed, or encrypted.

## 5. The Mechanism and Verification of JWT (JSON Web Token)
This section explains JWT structure and the checks required when validating an OIDC ID Token.

### The Structure of a JWT
A JWT represents claims in a compact, URL-safe format ([RFC 7519](https://www.rfc-editor.org/rfc/rfc7519.html)). JWS protects integrity with a signature or MAC; JWE encrypts the claims.

For a signed compact JWS, the three parts are:

`Header.Payload.Signature`

The three-part form below is a compact JWS example; compact JWE normally has five parts. Base64URL is encoding, not encryption. A signed JWT payload is readable unless separately encrypted, so do not put secrets in an unencrypted JWT. In OIDC, `sub` identifies a user within an issuer’s namespace and `aud` includes the client ID.

1. **Header**:
   Contains meta-information such as the type of token (JWT) and the algorithm used for the signature (e.g., RS256).
2. **Payload**:
   Contains the actual data (claims). In the case of an OIDC ID token, the following information (standard claims) is included:
   - `iss` (Issuer): The URL of the authorization server that issued the token.
   - `sub` (Subject): The unique identifier of the user.
   - `aud` (Audience): The intended recipient of the token (client ID).
   - `exp` (Expiration Time): The expiration date and time of the token.
   - `iat` (Issued At): The date and time the token was issued.

3. **Signature / authentication tag**: A JWS signature or MAC protects the header and payload against undetected changes; it does not hide their contents. Asymmetric signatures use a private signing key and the corresponding public key for verification; a MAC uses a shared secret.

### The Verification Process of a JWT
Before relying on an ID Token, follow the validation rules in [OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html). In the Authorization Code flow, the specification also permits TLS server validation for a token received directly from the token endpoint in place of signature validation.

1. **Signature and algorithm**: Accept only signing algorithms configured for the issuer and verify with matching issuer key material (for example, a published JWKS key for an asymmetric signature or the configured shared secret for a MAC).
2. **`iss` (Issuer) Verification**: Check whether the token was issued by the expected authorization server.
3. **`aud` (Audience) Verification**: Check whether the token was issued for your application. (To prevent tokens intended for other apps from being reused).
4. **`exp` (Expiration) Verification**: Check whether the token has not expired.

5. **`nonce` check**: If the authentication request sent a `nonce`, confirm that the ID Token contains the same value.

For OIDC, require `aud` to contain your `client_id` and trust additional audiences only when intended; validate `azp` when multiple audiences are present. Require an exact `iss` match and accept only signing algorithms configured for the expected issuer.

## Summary

*   **Authentication (AuthN)** confirms "who", and **Authorization (AuthZ)** controls "what can be done".
*   **OAuth 2.0** is an "authorization" protocol for safely delegating access rights (access tokens) to resources.
*   It is dangerous to use OAuth as is for login (authentication).
*   **OpenID Connect (OIDC)** is an "authentication" protocol that extends OAuth 2.0 to achieve secure login.
*   The **ID Token (JWT)** issued by OIDC proves the result of the user's authentication, and proper verification (signature, `iss`, `aud`, `exp`) is indispensable.

By correctly understanding and implementing these protocols and concepts, you can build applications that are highly convenient for users and secure. In modern web and mobile development, knowledge of OAuth 2.0 and OIDC can now be said to be an essential education.
