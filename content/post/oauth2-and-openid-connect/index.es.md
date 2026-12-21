---
title: "OAuth 2.0 y OpenID Connect: ¿Cuál es la diferencia entre 'Autenticación' y 'Autorización'?"
description: "El detrás de escena del inicio de sesión moderno y cómo funciona JWT (JSON Web Token)."
date: 2026-09-27T13:55:42+09:00
slug: oauth2-and-openid-connect
categories: ["technology", "software-development"]
tags: ["tech", "security", "authentication", "authorization", "oauth2"]
image: eyecatch.jpg
---

Al utilizar servicios web, es muy común ver botones como "Iniciar sesión con Google" o "Iniciar sesión con X (antes Twitter)". Sin embargo, la cantidad de desarrolladores que entienden exactamente qué sucede detrás de escena podría ser sorprendentemente pequeña.

Los que sustentan este mecanismo son dos protocolos estándar: **OAuth 2.0** y **OpenID Connect (OIDC)**. Y el primer paso, y el más importante, para entenderlos es reconocer correctamente la diferencia entre "Autenticación (Authentication)" y "Autorización (Authorization)".

En este artículo, comenzaremos con la diferencia entre estos dos conceptos y profundizaremos en el flujo de autorización de OAuth 2.0, sus antecedentes históricos, los riesgos de desviar OAuth para la autenticación y cómo OpenID Connect nació para resolverlos, hasta llegar al funcionamiento de JWT (JSON Web Token), indispensable en la infraestructura moderna de autenticación y autorización.

## 1. La diferencia fundamental entre Autenticación (Authentication) y Autorización (Authorization)

En el mundo de la seguridad, la autenticación y la autorización son conceptos completamente diferentes. Confundirlos es la causa de importantes vulnerabilidades de seguridad.

### Autenticación (Authentication / AuthN)
Es el proceso de confirmar **"¿Quién eres? (Who are you?)"**.
En el mundo real, equivale al acto de demostrar tu identidad presentando un pasaporte o licencia de conducir.
En el sistema, esto corresponde a ingresar un ID de usuario y una contraseña, la autenticación biométrica (huella dactilar o rostro) o la autenticación multifactor (MFA) usando un teléfono inteligente.

### Autorización (Authorization / AuthZ)
Un pasaporte puede acreditar tu identidad, pero por sí solo no determina si puedes entrar en una sala VIP o consultar un archivo confidencial.
En el mundo real, independientemente de si tienes un pasaporte o no, es el acto de determinar si "tienes permiso para entrar a esta sala VIP" o "si puedes ver este archivo confidencial".
En el sistema, esto corresponde al control de acceso, como "permitir solo lectura a los usuarios generales, y permitir también escritura y eliminación a los administradores".

### Relación entre los dos
Normalmente, **la autorización se realiza después de la autenticación**. Esto se debe a que solo cuando se establece "quién eres (autenticación)", se puede determinar "qué se te permite hacer (autorización)".
Sin embargo, estos dos son conceptos independientes, y es bastante común que ocurra el estado de "estar correctamente autenticado, pero no estar autorizado para una operación específica".

## 2. La esencia de OAuth 2.0 y sus antecedentes históricos

OAuth 2.0 a menudo se malinterpreta como "un protocolo para el inicio de sesión", pero en esencia es **un marco de trabajo para la "Autorización (Authorization)"**.

### Antecedentes históricos y el nacimiento de OAuth
En el pasado, cuando un servicio web quería utilizar los datos de otro servicio (por ejemplo, un servicio para compartir fotos usando la lista de amigos de una red social), se utilizaba un método muy peligroso de pedirle al usuario que ingresara directamente "su ID y contraseña de la red social". A esto se le llama el "antipatrón de la contraseña".

El usuario terminaba entregando su contraseña a una aplicación de terceros, y si esa aplicación tenía intenciones maliciosas, la cuenta podía ser secuestrada por completo.

**OAuth** nació para resolver este problema. La idea básica de OAuth es "en lugar de entregar una contraseña, entregar una 'llave (token de acceso)' con permisos limitados".

### Roles principales de OAuth 2.0 (Personajes)
Para entender OAuth 2.0, es necesario comprender 4 roles.

1. **Propietario del Recurso (Resource Owner)**: El usuario que tiene derecho a acceder a los datos.
2. **Cliente (Client)**: La aplicación que desea acceder a los datos del usuario (por ejemplo, una aplicación para imprimir fotos).
3. **Servidor de Autorización (Authorization Server)**: El servidor que autentica al usuario y emite el token de acceso al cliente (por ejemplo, el servidor de autenticación de Google).
4. **Servidor de Recursos (Resource Server)**: El servidor que retiene los datos del usuario, verifica el token de acceso y proporciona los datos (por ejemplo, Google Photo API).

### Flujo de Código de Autorización (Authorization Code Flow)
Las recomendaciones actuales de seguridad de OAuth 2.0 aconsejan usar el flujo de código de autorización con PKCE. PKCE es obligatorio para los clientes públicos y también se recomienda para los confidenciales ([RFC 9700](https://www.rfc-editor.org/rfc/rfc9700.html)).

```mermaid
sequenceDiagram
    participant User as Propietario del Recurso(User)
    participant Client as Cliente(App)
    participant AuthZ as Servidor de Autorización
    participant Resource as Servidor de Recursos

    User->>Client: Inicia uso del servicio
    Client->>User: Redirigir al servidor de autorización (PKCE code_challenge)
    User->>AuthZ: Inicio de sesión y aprobación de permisos (pantalla de consentimiento)
    AuthZ->>User: Redirección otorgando el código de autorización
    User->>Client: Entrega el código de autorización
    Client->>AuthZ: Canjear el código con `code_verifier` (PKCE); autenticar también al cliente si es confidencial
    AuthZ->>Client: Emite el token de acceso
    Client->>Resource: Solicita datos presentando el token de acceso
    Resource->>Client: Devuelve los datos
```

El flujo de código de autorización envía por el navegador un código de corta duración y luego lo canjea por tokens en el endpoint de tokens. Un cliente confidencial del lado del servidor realiza el canje en el backend, por lo que el token de acceso no pasa por el navegador. Las SPA en navegador y las aplicaciones nativas son clientes públicos que reciben los tokens directamente. Un client secret incluido en esas aplicaciones no es secreto; usa PKCE y protege los tokens contra su exposición.

## 3. Riesgos de desviar OAuth para la Autenticación

A medida que OAuth 2.0 se popularizó, más desarrolladores pensaron: "¿No podemos usar este mecanismo para implementar una función de inicio de sesión sin que el usuario administre un ID/contraseña?". Este fue el comienzo del llamado "inicio de sesión social".

Sin embargo, como se mencionó anteriormente, OAuth es un protocolo de "autorización" y no de "autenticación". Desviar OAuth tal cual para la autenticación conlleva los siguientes riesgos graves.

### 1. El malentendido de "tener un token de acceso = ser ese usuario"
El token de acceso indica "el permiso para acceder a un recurso específico", pero no prueba "quién fue autenticado".
Existe el riesgo de un "Ataque de Sustitución de Token (Token Substitution Attack)", en el cual un cliente malicioso (App B) envía el token de acceso que obtuvo al cliente objetivo (App A) para intentar iniciar sesión.

### 2. Falta de información sobre el evento de autenticación
OAuth 2.0 no estandariza claims sobre eventos de autenticación en los tokens de acceso. El formato y los atributos dependen de la implementación, y un token concreto puede incluir datos de autenticación propios. Por eso, no trates un token de acceso como prueba de autenticación del usuario. Si la aplicación necesita la hora o el método de autenticación, usa un ID Token de OIDC y valida claims como `auth_time`, `acr` o `amr` cuando estén presentes.

## 4. El nacimiento de OpenID Connect (OIDC)

Para resolver fundamentalmente estos "problemas al usar OAuth para la autenticación", nació **OpenID Connect (OIDC)**.

OIDC se creó como una extensión de la especificación de OAuth 2.0. En pocas palabras, es **"agregar un 'certificado de autenticación' llamado ID Token sobre el flujo de autorización de OAuth 2.0"**.

Mientras que OAuth 2.0 emite un "token de acceso (llave de la habitación del hotel)", OIDC emite adicionalmente un "ID Token (documento de identidad)".

### El rol del ID Token
OpenID Connect define el ID Token como un JWT. RFC 7519 especifica el formato general de JWT, que puede firmarse, protegerse con MAC o cifrarse.

## 5. El mecanismo y verificación de JWT (JSON Web Token)
Esta sección explica la estructura de JWT y las comprobaciones necesarias al validar un ID Token de OIDC.

### Estructura de JWT
Un JWT representa claims en un formato compacto y seguro para URL ([RFC 7519](https://www.rfc-editor.org/rfc/rfc7519.html)). JWS protege la integridad mediante firma o MAC; JWE cifra los claims.

Un JWS compacto firmado consta de estas tres partes, en este orden:

`Header.Payload.Signature`

La forma de tres partes siguiente es un ejemplo de JWS compacto; un JWE compacto suele tener cinco partes. Base64URL es codificación, no cifrado. El payload de un JWT firmado se puede leer si no se cifra aparte, así que no incluyas secretos en un JWT sin cifrar. En OIDC, `sub` identifica al usuario dentro del ámbito del emisor y `aud` incluye el ID del cliente.

1. **Header (Encabezado)**:
   Contiene metainformación como el tipo de token (JWT) y el algoritmo utilizado para la firma (por ejemplo, RS256).
2. **Payload (Carga útil)**:
   Contiene los datos reales (claims o reclamaciones). En el caso del ID Token de OIDC, incluye la siguiente información (claims estándar):
   - `iss` (Issuer): La URL del servidor de autorización que emitió el token.
   - `sub` (Subject): El identificador único del usuario.
   - `aud` (Audience): El destinatario del token (ID del cliente).
   - `exp` (Expiration Time): La fecha y hora de vencimiento del token.
   - `iat` (Issued At): La fecha y hora en que se emitió el token.

3. **Firma / etiqueta de autenticación**: Una firma JWS o un MAC protegen el encabezado y el payload frente a cambios no detectados, pero no ocultan su contenido. Las firmas asimétricas usan una clave privada para firmar y la clave pública correspondiente para verificar; un MAC usa un secreto compartido.

### Proceso de verificación de JWT
Antes de confiar en un ID Token, sigue las reglas de validación de [OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html). En el flujo de código de autorización, la especificación también permite validar el servidor TLS para un token recibido directamente del endpoint de tokens en lugar de validar la firma.

1. **Firma y algoritmo**: Acepta solo los algoritmos de firma configurados para el emisor y verifica con la clave correspondiente de ese emisor (por ejemplo, una clave pública de JWKS para una firma asimétrica o el secreto compartido configurado para MAC).
2. **Confirmación del `iss` (Issuer)**: Se verifica si el token fue emitido por el servidor de autorización esperado.
3. **Confirmación del `aud` (Audience)**: Se verifica si el token fue emitido para su propia aplicación. (Para evitar que se reutilicen tokens destinados a otras aplicaciones).
4. **Confirmación de la `exp` (Expiration)**: Se verifica si el token no ha expirado.

5. **Comprobar `nonce`**: Si la solicitud de autenticación envió un `nonce`, confirma que el ID Token contiene el mismo valor.

En OIDC, `aud` debe incluir tu `client_id`; confía en audiencias adicionales solo cuando estén previstas y valida `azp` si hay varias. Exige que `iss` coincida exactamente con el emisor esperado y acepta solo algoritmos configurados para ese emisor.

## Resumen

*   **Autenticación (AuthN)** confirma "quién es", y **Autorización (AuthZ)** controla "qué puede hacer".
*   **OAuth 2.0** es un protocolo de "autorización" para delegar de forma segura los derechos de acceso (token de acceso) a los recursos.
*   Usar OAuth tal cual para iniciar sesión (autenticación) es peligroso.
*   **OpenID Connect (OIDC)** es un protocolo de "autenticación" que extiende OAuth 2.0 para lograr inicios de sesión seguros.
*   El **ID Token (JWT)** emitido por OIDC prueba el resultado de la autenticación del usuario, y la verificación adecuada (firma, `iss`, `aud`, `exp`) es indispensable.

Al comprender e implementar correctamente estos protocolos y conceptos, se pueden construir aplicaciones seguras y altamente convenientes para los usuarios. En el desarrollo moderno de aplicaciones web y móviles, el conocimiento de OAuth 2.0 y OIDC es ahora una cultura general indispensable.
