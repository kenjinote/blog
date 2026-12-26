---
title: "La diferencia esencial entre XSS y CSRF y las defensas modernas"
description: "Cómo se explotan las dos vulnerabilidades más importantes de las aplicaciones web."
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

## Introducción

En las aplicaciones web modernas, la seguridad no es solo una función adicional, sino uno de los elementos más importantes que forman la base del sistema. Entre ellas, **XSS (Cross-Site Scripting)** y **CSRF (Cross-Site Request Forgery)** son vulnerabilidades graves con una larga historia y que aún se descubren en muchas aplicaciones web. A menudo se confunden, pero tanto sus mecanismos de ataque como las defensas contra ellas son fundamentalmente diferentes.

En este artículo, desentrañaremos las diferencias esenciales entre XSS y CSRF, detallando cómo los atacantes explotan estas vulnerabilidades y las defensas modernas que los desarrolladores deben implementar, intercalando su evolución histórica.

---

## 1. Las profundidades de XSS (Cross-Site Scripting)

XSS es una técnica de ataque en la que un atacante inyecta un script malicioso (principalmente JavaScript) en una página web y hace que se ejecute en el navegador de otros usuarios que visitan esa página. La esencia de este ataque radica en que "datos no confiables se interpretan como código ejecutable sin pasar por un procesamiento adecuado".

### Los 3 tipos principales de XSS

El XSS puede clasificarse por cómo se almacenan o reflejan los datos y por dónde se interpretan de forma insegura. Estas categorías no son excluyentes: los datos almacenados o reflejados también pueden procesarse de forma insegura en el cliente.

#### 1. Stored XSS (XSS Almacenado)
El XSS almacenado puede afectar a varios visitantes. El script del atacante se almacena en el servidor, por ejemplo, en una base de datos o un sistema de archivos. Cuando un usuario visita una página que contiene esos datos, el script se envía al navegador y se ejecuta. La gravedad depende de los permisos y del contexto de ejecución.
*   **Lugares típicos de ocurrencia:** Secciones de comentarios, foros, perfiles de usuario, funciones de reseñas, etc.
*   **Amenaza:** El alcance del impacto es muy amplio, y todos los usuarios que abren la página pueden ser víctimas.

#### 2. Reflected XSS (XSS Reflejado)
Reflected XSS ocurre cuando un script malicioso no se guarda en el servidor, sino que se envía como parte de una solicitud (como parámetros de URL o datos de formulario) y se incluye tal cual ("reflejado") en la respuesta del servidor.
*   **Lugares típicos de ocurrencia:** Páginas de resultados de búsqueda, visualización de mensajes de error, paso de datos entre etapas, etc.
*   **Técnica de ataque:** El atacante hace que el ataque tenga éxito engañando al usuario para que haga clic en una URL que contiene parámetros maliciosos (utilizando correos de phishing o redes sociales).

#### 3. DOM-based XSS
El XSS basado en DOM ocurre cuando el JavaScript del cliente procesa datos no confiables mediante un sumidero inseguro. Los datos también pueden haber pasado por un servidor; lo determinante es que el procesamiento inseguro tiene lugar en el cliente.
*   **Mecanismo:** Ocurre cuando el JavaScript de la aplicación lee datos de fuentes controlables por el atacante, como `window.location` o `document.referrer`, y los pasa directamente a sumideros peligrosos (puntos de ejecución) como `innerHTML` o `eval()`.
*   **Amenaza:** A menudo no deja rastro en los registros del servidor y puede ser difícil de detectar mediante WAF (Web Application Firewall) u otros.

### Daños por XSS y tácticas de ejecución de scripts en contexto

Cuando XSS tiene éxito, el script del atacante se ejecuta en el navegador del usuario con el mismo origen (permisos) que el sitio web. Esto resulta en los siguientes daños graves:

1.  **Secuestro de sesión (Session Hijacking):** Si una cookie de autenticación no tiene `HttpOnly`, el atacante puede robar su ID de sesión mediante `document.cookie`. Incluso con `HttpOnly`, el XSS puede enviar solicitudes autenticadas en nombre del usuario.
2.  **Ejecución de operaciones no autorizadas:** Ejecuta en segundo plano cualquier operación dentro de la aplicación (cambio de contraseña, transferencia de dinero, envío de mensajes, etc.) con los privilegios del usuario.
3.  **Phishing:** Dibuja un formulario de inicio de sesión falso en el DOM y roba las credenciales de autenticación del usuario directamente.
4.  **Distribución de malware:** En campañas que también explotan vulnerabilidades del navegador sin corregir, las redirecciones a contenido malicioso pueden contribuir a una infección por malware.

### Defensas modernas contra XSS

Para prevenir XSS, un enfoque de defensa en profundidad (Defense in Depth) es indispensable.

#### 1. Procesamiento de escape según el contexto (Output Encoding)
La medida más básica e importante es el proceso de escape (codificación), que convierte la entrada del usuario en cadenas inofensivas al mostrarla en una página web. Lo importante es seleccionar el método de escape adecuado según el **contexto donde se emiten los datos (cuerpo HTML, atributos HTML, dentro de JavaScript, dentro de CSS, dentro de URL, etc.)**. Muchos marcos de trabajo web modernos (React, Vue, Angular, etc.) realizan escape HTML por defecto, pero aún así se requiere precaución.

#### 2. Introducción de CSP (Content Security Policy)
CSP limita mediante encabezados de respuesta HTTP los recursos que el navegador puede cargar y ejecutar, y constituye una capa de defensa contra XSS.
```http
Content-Security-Policy: default-src 'self'; script-src 'self' https://trusted.cdn.com;
```
Este es un ejemplo simplificado con una lista de hosts permitidos. CSP es una capa de defensa adicional, no sustituye la codificación de salida según el contexto, las API DOM seguras ni la sanitización de HTML. En producción, prioriza cuando sea viable una política estricta con nonces o hashes y limita cuidadosamente los hosts de confianza.

#### 3. Uso del atributo HttpOnly en Cookies
Al agregar el atributo `HttpOnly` a la Cookie que almacena el ID de sesión, etc., el JavaScript (ej. `document.cookie`) ya no podrá acceder a esa Cookie. Esto no evita que ocurra el XSS en sí, pero es una medida de mitigación importante que reduce significativamente el riesgo de secuestro de sesión por XSS.


#### 4. API DOM seguros y saneamiento de HTML

Si solo necesitas insertar texto sin formato, usa API del DOM como `textContent`, que no interpretan el valor como HTML; no pases cadenas no confiables a destinos que analizan HTML, como `innerHTML`. Si una función debe aceptar HTML enriquecido, sánalo antes de insertarlo en el DOM con una biblioteca mantenida como DOMPurify. No modifiques después el marcado saneado y mantén la biblioteca actualizada. Los atributos que reciben URL, como `href` y `src`, también requieren validar los esquemas permitidos; no dependas solo del saneamiento. Cuando el navegador lo admita, Trusted Types junto con CSP puede limitar los valores aceptados por los destinos DOM cubiertos. Trusted Types no sanea datos por sí mismo: la política debe validarlos o sanearlos correctamente. Consulta también la [guía de prevención de XSS de OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html).

---

## 2. La esencia de CSRF (Cross-Site Request Forgery)

CSRF es un ataque en el que un atacante atrae a un usuario a un sitio trampa y lo obliga a enviar solicitudes no deseadas a otro sitio web en el que el usuario ya está autenticado (ha iniciado sesión).

Mientras que XSS "ejecuta scripts maliciosos dentro del navegador", CSRF es fundamentalmente diferente en el sentido de que "abusa del comportamiento estándar del navegador (el envío automático de Cookies) para forzar el envío de solicitudes maliciosas".

### El mecanismo de CSRF: Abuso del "envío automático de Cookies"

El navegador adjunta automáticamente las cookies cuando se cumplen sus condiciones de envío, incluso en algunas solicitudes activadas por imágenes o formularios de otro sitio. Sin embargo, `SameSite`, `Secure`, Domain, Path y las restricciones del navegador pueden impedir su envío.

**Escenario de ataque:**

Este ejemplo didáctico supone una aplicación vulnerable: la cookie de autenticación permite el envío entre sitios mediante `SameSite=None; Secure`, y no hay validación de tokens CSRF ni comprobaciones de Origin. `bank.example` y `attacker.invalid` son dominios reservados de sitios distintos.
El ejemplo también supone que la configuración y las funciones de privacidad del navegador permiten enviar esta cookie entre sitios (de terceros).
1.  El usuario inicia sesión en el sitio del banco (`bank.example`) y recibe una Cookie de sesión.
2.  El usuario ve el sitio trampa del atacante (`attacker.invalid`) en otra pestaña.
3.  El sitio trampa tiene configurado el siguiente formulario oculto y script de envío automático.
    ```html
    <form action="https://bank.example/transfer" method="POST" id="csrf-form">
        <input type="hidden" name="toAccount" value="ATTACKER_ACCOUNT">
        <input type="hidden" name="amount" value="1000000">
    </form>
    <script>document.getElementById('csrf-form').submit();</script>
    ```
4.  El navegador envía una solicitud POST a `bank.example`. En este momento, **la Cookie de sesión del sitio del banco se adjunta automáticamente.**
5.  El servidor del banco procesa la solicitud como si proviniera de un usuario legítimo porque contiene la Cookie de sesión legítima, y se ejecuta la transferencia no autorizada.

### Evolución histórica de las defensas contra CSRF y prácticas más recientes

Para prevenir CSRF, es necesario verificar si la solicitud "fue enviada desde una página legítima prevista".

#### 1. Tokens CSRF (Anti-CSRF Tokens): Defensa tradicional y segura
La defensa segura más antigua y ampliamente utilizada es el token CSRF (Synchronizer Token Pattern).
*   El servidor genera un token aleatorio e impredecible para cada sesión y lo guarda en el lado del servidor (como en la sesión).
*   Este token se incrusta como un campo oculto (hidden) en el formulario HTML que se envía al cliente.
*   Al enviar el formulario, el servidor compara el token enviado con el token guardado en el servidor y procesa la solicitud solo si coinciden.
Aunque el atacante puede forzar el envío de una solicitud desde el sitio trampa, no puede leer la página del sitio objetivo para obtener el token correcto (debido a la política del mismo origen, Same-Origin Policy), por lo que el ataque fracasa.

#### 2. Patrón Double Submit Cookie
Es una técnica frecuentemente utilizada en APIs y otros donde el servidor no mantiene un estado (sesión).
*   El servidor genera un token aleatorio y lo envía al cliente como una Cookie.
*   El JavaScript del cliente lee el valor de esa Cookie y lo establece en el encabezado de la solicitud (ej. `X-CSRF-Token`) para enviarlo.
*   El servidor verifica si el valor del token en la Cookie y el valor del token en el encabezado coinciden.
Los pasos anteriores describen una comprobación simple de igualdad. No se recomienda depender solo de ella si un atacante puede inyectar cookies. Es preferible la protección integrada del framework. Si se usa Double Submit, debe verificarse un token Signed Double Submit autenticado mediante HMAC con un secreto del servidor y vinculado a la sesión autenticada actual. Las API con encabezados personalizados tampoco deben permitir CORS con credenciales a orígenes no confiables.

#### 3. Atributo SameSite Cookie: Potente defensa de los navegadores modernos
El atributo `SameSite` controla el envío de cookies entre sitios y constituye una capa de defensa. En aplicaciones de uso general debe combinarse con tokens CSRF o validación de Origin, en lugar de sustituirlos.

*   `SameSite=Strict`: Las Cookies no se envían en ninguna solicitud entre sitios, incluida la navegación de nivel superior, como al hacer clic en enlaces. Es el más seguro, pero puede afectar la experiencia del usuario (UX), ya que el estado de inicio de sesión no se mantiene al usar enlaces de otros sitios.
*   `SameSite=Lax`: Las cookies no se envían en solicitudes entre sitios, como la carga de imágenes o las solicitudes POST, pero sí en navegaciones de nivel superior con métodos seguros, como al hacer clic en un enlace GET. Esto puede bloquear la mayoría de los ataques CSRF mediante formularios POST maliciosos entre sitios, pero no protege los endpoints GET que cambian el estado. Si se omite el atributo, algunos navegadores aplican Lax de forma predeterminada. Solo con ese valor predeterminado, puede enviarse la cookie en una solicitud POST entre sitios durante unos dos minutos después de establecerla. Especifique SameSite explícitamente en vez de depender del valor predeterminado; la excepción de dos minutos no se aplica a un atributo `SameSite=Lax` explícito.
*   `SameSite=None`: Elimina la restricción de SameSite para el envío entre sitios y requiere `Secure`. Siguen aplicándose las demás condiciones de envío y las restricciones del navegador.

SameSite distingue sitios, no orígenes: los subdominios hermanos del mismo dominio registrable pueden considerarse del mismo sitio. Lax tampoco protege un endpoint que cambia el estado mediante GET. Deben usarse métodos HTTP apropiados para los cambios de estado junto con validación CSRF en el servidor. Como el comportamiento Lax predeterminado puede tener excepciones, deben establecerse explícitamente los atributos necesarios.

---

## Correlación entre XSS y CSRF y conclusión

El siguiente diagrama muestra la diferencia en el flujo de los ataques.

```mermaid
graph TD
    subgraph XSS Attack
        A["Atacante"] -- "Inyección de script malicioso" --> B["Servidor web"]
        B -- "Página con el script" --> C["Navegador de la víctima"]
        C -- "Robo del ID de sesión (sin HttpOnly)" --> A
    end

    subgraph CSRF Attack
        D["Víctima"] -- "Inicio de sesión" --> E["Servidor web"]
        D -- "Visita" --> F["Sitio trampa del atacante"]
        F -- "Solicitud forzada (con Cookie)" --> E
    end
```

XSS y CSRF son vulnerabilidades diferentes, pero **si existe XSS, la mayoría de las medidas contra CSRF se vuelven ineficaces**. Esto se debe a que el script ejecutado por XSS se está ejecutando dentro de la página legítima, lo que le permite leer tokens CSRF y enviar solicitudes desde el mismo origen.

Por lo tanto, para garantizar la seguridad de una aplicación web, primero se debe contener el XSS de manera exhaustiva (escape adecuado y CSP), y sobre esa base, implementar las defensas contra CSRF (Cookies SameSite y tokens CSRF), lo que requiere la construcción de una base sólida.

Es importante que los desarrolladores no confíen ciegamente en las funciones de seguridad que proporcionan los marcos de trabajo, sino que comprendan el mecanismo esencial de estas vulnerabilidades y diseñen defensas en las capas adecuadas.

## Referencias

- [OWASP: XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [OWASP: CSRF Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
- [OWASP: DOM based XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/DOM_based_XSS_Prevention_Cheat_Sheet.html)
- [OWASP: Content Security Policy Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html)
- [MDN: Cross-site request forgery (CSRF)](https://developer.mozilla.org/en-US/docs/Web/Security/Attacks/CSRF)
- [MDN: Set-Cookie header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Set-Cookie)
