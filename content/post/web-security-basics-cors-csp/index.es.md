---
title: "Fundamentos de Seguridad Web y Tendencias Actuales: Desde XSS, CSRF hasta CORS, CSP"
description: "Medidas de seguridad para proteger las aplicaciones web de amenazas. Cubre de forma exhaustiva desde los clásicos XSS y CSRF hasta las tecnologías modernas esenciales como CORS, CSP y SameSite Cookie."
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

# Introducción
Las aplicaciones web han seguido evolucionando, transformándose de simples visores de documentos a sistemas empresariales avanzados y plataformas de entretenimiento. Como resultado, los datos que manejan las aplicaciones web son cada vez más confidenciales, convirtiéndolas en blancos fáciles para los ciberataques.

Este artículo explica XSS y CSRF, el uso de CORS para compartir respuestas entre orígenes en el navegador, el control de recursos mediante CSP y la función de las cookies SameSite. Estos mecanismos tienen propósitos distintos: CORS no es un mecanismo de autorización ni una defensa contra CSRF. Los ejemplos y diagramas muestran su alcance y sus límites.

---

# 1. Vulnerabilidades Clásicas que Aún son una Amenaza en la Actualidad

Las vulnerabilidades relacionadas con la **inyección** y las **deficiencias en el control de acceso** han existido desde hace mucho tiempo en la historia de las aplicaciones web y siguen siendo habituales en el [OWASP](https://kenji.blog/es/p/web-application-vulnerability-owasp-top-10/) Top 10. Aquí profundizaremos en sus representantes más destacados: Cross-Site Scripting (XSS) y Cross-Site Request Forgery (CSRF).

## 1.1 Cross-Site Scripting (XSS)

Una vulnerabilidad XSS permite que una entrada no confiable ejecute código en el navegador con los permisos del sitio. El código puede leer datos accesibles a la página o actuar en nombre del usuario. No puede leer directamente el valor de una cookie HttpOnly, aunque puede enviar solicitudes autenticadas.

### 1.1.1 Tipos de XSS

El XSS se clasifica principalmente en los siguientes tres tipos:

1.  **Reflected XSS (XSS Reflejado)**
    El atacante induce al usuario a abrir un enlace con una entrada. La aplicación refleja esa entrada en HTML sin codificarla según el contexto, lo que permite ejecutar código en el navegador.
2.  **Stored XSS (XSS Almacenado)**
    La entrada del usuario se almacena y después se emite como HTML inseguro, lo que puede ejecutar código en los navegadores de quienes visitan la página. El alcance depende de la función y de cómo se genere la salida.
3.  **DOM-based XSS (XSS basado en DOM)**
    Ocurre cuando JavaScript del cliente pasa una entrada, como una URL, a un destino DOM peligroso sin procesarla de forma segura. Puede ocurrir sin que intervenga una respuesta del servidor.

### 1.1.2 Flujo de Ataque de XSS (Ejemplo de Stored XSS)

El siguiente diagrama muestra el flujo de ataque del Stored XSS.

```mermaid
sequenceDiagram
    participant Attacker as "Atacante"
    participant Server as "Servidor Vulnerable"
    participant Victim as "Víctima"

    Attacker->>Server: "Publica un comentario con un script malicioso"
    Note over Server: "Guarda el script en la BD"
    Server-->>Attacker: "Publicación completada"
    Victim->>Server: "Solicita la página de lista de comentarios"
    Server-->>Victim: "Responde HTML con el script malicioso"
    Note over Victim: "El navegador ejecuta el script"
    Note over Victim: "El código no necesariamente puede leer una Cookie HttpOnly<br>pero sí puede enviar solicitudes autenticadas"
    Victim->>Attacker: "Puede enviar datos legibles de la página o resultados de acciones"
```

### 1.1.3 Ejemplos de Código Específicos y Medidas Defensivas para [XSS](https://kenji.blog/es/p/web-application-vulnerability-owasp-top-10/)

**Ejemplo de código vulnerable (Node.js / Express)**

```javascript
app.get('/search', (req, res) => {
    const query = req.query.q;
    // Vulnerable a XSS porque emite la entrada del usuario como HTML sin modificar
    res.send(`<h1>Resultados de búsqueda: ${query}</h1>`);
});
```

Enviar este valor no lo ejecuta por sí solo. Hay una vulnerabilidad XSS si la aplicación inserta el valor del usuario en HTML sin codificarlo según el contexto de salida.

**Medida Defensiva: Proceso de Escape**

La base para prevenir el [XSS](https://kenji.blog/es/p/web-application-vulnerability-owasp-top-10/) es desinfectar (escapar) la entrada del usuario para que no sea interpretada como HTML. En particular, los 5 caracteres especiales `<`, `>`, `&`, `"`, `'` se convierten en entidades HTML.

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
    res.send(`<h1>Resultados de búsqueda: ${query}</h1>`);
});
```

Este ejemplo solo sirve para mostrar texto en el cuerpo HTML; los atributos, JavaScript, CSS y las URL requieren un tratamiento adecuado a cada contexto. React y Vue.js codifican la salida normal de las plantillas, pero eso no vuelve seguros automáticamente `dangerouslySetInnerHTML`, `v-html`, las operaciones DOM inseguras ni las dependencias vulnerables. El escape también es distinto de la validación de entrada y la sanitización HTML.

---

## 1.2 Cross-Site Request Forgery ([CSRF](https://kenji.blog/es/p/web-application-vulnerability-owasp-top-10/))

Cross-Site Request Forgery (CSRF) aprovecha el envío automático de credenciales como las cookies para inducir al navegador a enviar solicitudes no deseadas que cambian el estado de un sitio de confianza. Que el ataque tenga éxito depende de la autenticación y del diseño de la aplicación.

### 1.2.1 Flujo de Ataque de CSRF

```mermaid
sequenceDiagram
    participant Victim as "Víctima"
    participant BankServer as "Sitio Bancario (Autenticado)"
    participant AttackerSite as "Sitio Trampa del Atacante"

    Victim->>BankServer: "Iniciar sesión"
    BankServer-->>Victim: "Otorga Cookie de sesión"
    Victim->>AttackerSite: "Visita el sitio trampa"
    Note over AttackerSite: "Contiene scripts o formularios<br>que envían automáticamente<br>solicitudes de transferencia fraudulentas"
    AttackerSite->>BankServer: "Solicitud de transferencia (La Cookie de la Víctima se añade automáticamente)"
    BankServer-->>Victim: "Respuesta de la transferencia"
    Note over AttackerSite: "SOP impide que el sitio trampa lea la respuesta entre orígenes"
```

Debido a las especificaciones del navegador, las Cookies asociadas a un dominio específico se envían automáticamente a las solicitudes a ese dominio. [CSRF](https://kenji.blog/es/p/web-application-vulnerability-owasp-top-10/) abusa de este mecanismo.

### 1.2.2 Medidas Defensivas para CSRF

Para prevenir el CSRF, es necesario verificar si la solicitud es realmente una acción intencionada por el usuario.

**1. Uso de Tokens CSRF**

La medida más común es generar una cadena aleatoria y difícil de adivinar (token CSRF) en el lado del servidor e incrustarla como un campo oculto (`hidden`) en un formulario. Al recibir la solicitud, se compara el token guardado en la sesión con el token enviado, y si no coinciden, la solicitud se rechaza.

```html
<!-- Incrustar el token CSRF en el formulario -->
<form action="/transfer" method="POST">
    <input type="hidden" name="csrf_token" value="Cadena aleatoria generada por el servidor">
    <input type="text" name="amount" value="10000">
    <button type="submit">Transferir</button>
</form>
```

**2. Utilización del Atributo SameSite Cookie**

El atributo **SameSite** limita el envío de cookies en algunas solicitudes entre sitios como defensa complementaria. No sustituye los tokens CSRF ni la validación del servidor.

---

# 2. Mecanismos Defensivos que Sustentan la Seguridad Web Moderna

A medida que las aplicaciones web se volvieron más complejas y las SPA (Single Page Applications) basadas en API se convirtieron en la norma, los enfoques clásicos mostraron sus límites. Por ello, surgieron nuevos estándares de manera sucesiva para garantizar la seguridad a nivel de navegador. Aquí explicaremos en detalle **CORS**, **CSP** y **SameSite Cookie**, que son los pilares de la seguridad web moderna.

## 2.1 Intercambio de Recursos de Origen Cruzado (CORS)

La web cuenta desde hace tiempo con un modelo de seguridad sólido llamado **Política del Mismo Origen (Same-Origin Policy: SOP)**. Entre otras cosas, SOP limita que un documento o script de un origen lea respuestas de otro origen. No bloquea de forma general las solicitudes entre orígenes, como los envíos de formularios.

Sin embargo, en la web moderna es habitual que el frontend (por ejemplo, `https://frontend.example.com`) y la API backend (por ejemplo, `https://api.example.com`) tengan orígenes distintos. Según SOP, el script del frontend no puede leer la respuesta de la API salvo que esta lo permita. La solicitud en sí todavía puede enviarse.

**CORS (Cross-Origin Resource Sharing)** permite que un servidor autorice a código del navegador de determinados orígenes a leer una respuesta. No es autorización del lado del servidor ni impide de forma general que se envíen solicitudes simples.

### 2.1.1 Mecanismo de Solicitud de Comprobación Previa (Preflight Request)

Para algunas solicitudes entre orígenes que no cumplen las condiciones de la lista segura, el navegador envía una **solicitud preflight** antes de la solicitud real. Por ejemplo: `PUT`, `DELETE`, encabezados que no están en la lista segura o un tipo de contenido como `application/json`. Un `POST` que cumpla las condiciones de solicitud simple, como un tipo de contenido de formulario, puede enviarse sin preflight. Por eso, CORS no debe tratarse como defensa contra CSRF.

La solicitud preflight utiliza el método `OPTIONS` e incluye los siguientes encabezados:
- `Origin`: El origen de donde proviene la solicitud
- `Access-Control-Request-Method`: El método a utilizar en la solicitud real
- `Access-Control-Request-Headers`: Los encabezados personalizados a utilizar en la solicitud real

```mermaid
sequenceDiagram
    participant Browser as "Navegador"
    participant API as "Servidor API (api.example.com)"

    Note over Browser: "Prepara solicitud POST<br>(Content-Type: application/json)"
    Browser->>API: "[Preflight] OPTIONS /data<br>Origin: https://frontend.example.com<br>Access-Control-Request-Method: POST<br>Access-Control-Request-Headers: Content-Type"
    API-->>Browser: "200 OK<br>Access-Control-Allow-Origin: https://frontend.example.com<br>Access-Control-Allow-Methods: POST, GET, OPTIONS<br>Access-Control-Allow-Headers: Content-Type"
    Note over Browser: "Verificación Preflight exitosa"
    Browser->>API: "[Solicitud Real] POST /data"
    API-->>Browser: "200 OK (Datos)"
```

### 2.1.2 Mejores Prácticas y Rendimiento de la Configuración de CORS

**Configuración Adecuada de `Access-Control-Allow-Origin`**

`Access-Control-Allow-Origin: *` permite compartir la respuesta con cualquier origen si la solicitud no incluye credenciales. En solicitudes con credenciales, como XHR con `withCredentials: true`, no se acepta el comodín: el servidor debe devolver el origen permitido exacto e incluir `Access-Control-Allow-Credentials: true`. Limita adecuadamente los orígenes permitidos.

**Mejora del Rendimiento a través del Caché del Preflight**

Las solicitudes preflight añaden tráfico. `Access-Control-Max-Age` indica cuánto tiempo puede reutilizar el navegador el resultado, sujeto al límite que aplique cada navegador.

```http
Access-Control-Max-Age: 86400
```
(La unidad son segundos. El navegador puede limitar la duración efectiva de la caché.)

**Comparación de Rendimiento (Modelo Matemático)**

Para simplificar, sea $L$ la latencia de ida, $2L$ la latencia de ida y vuelta y $S$ el tiempo de procesamiento del servidor. La estimación no incluye el establecimiento de conexión, los límites de caché del navegador ni la paralelización.

Solicitud normal del mismo origen:
$ T_{normal} = 2L + S $

Solicitud CORS no almacenada en caché (con preflight):
$ T_{cors\_uncached} = 4L + S_{options} + S_{actual} $

El tiempo requerido para una solicitud CORS almacenada en caché se reduce significativamente, haciéndolo casi equivalente al de un acceso normal.

$$
\begin{aligned}
T_{cors\_cached} &= 2L + S_{actual} \\
&\approx T_{normal}
\end{aligned}
$$

En este modelo, almacenar el preflight evita el viaje de ida y vuelta de OPTIONS y su tiempo de procesamiento. El ahorro real depende de la conexión, los límites del navegador y las condiciones de red.

---

## 2.2 Política de Seguridad de Contenido (CSP)

La **Política de Seguridad de Contenido (Content Security Policy: CSP)** es una capa adicional que limita los recursos que el navegador puede cargar o ejecutar. Puede reducir el impacto de XSS, pero no sustituye la codificación de salida según el contexto, las API DOM seguras ni la sanitización HTML cuando sea necesaria.

### 2.2.1 Sintaxis Básica de CSP

El CSP se transmite al navegador a través del encabezado de respuesta HTTP `Content-Security-Policy`.

```http
Content-Security-Policy: default-src 'self'; script-src 'self' https://trusted.cdn.com; img-src *;
```

- `default-src 'self'`: Define el origen propio como fuente alternativa para tipos de recursos sin una directiva de carga más específica.
- `script-src 'self' https://trusted.cdn.com`: Permite la carga de JavaScript solo desde el origen propio y el CDN especificado.
- `img-src *`: Las imágenes se pueden cargar desde cualquier lugar.

### 2.2.2 Reducir el impacto de [XSS](https://kenji.blog/es/p/web-application-vulnerability-owasp-top-10/) al restringir scripts en línea

`script-src` (o `default-src` si falta `script-src`) puede restringir los scripts en línea y los atributos de manejadores de eventos. Los nonce y hash pueden autorizar elementos `<script>` concretos; normalmente conviene quitar los atributos de eventos y usar `addEventListener`. La política del ejemplo no permite ejecución en línea. Siguen siendo posibles los errores de configuración y la intrusión de scripts permitidos, así que CSP no garantiza eliminar XSS.

```mermaid
flowchart TD
    A["El usuario accede a la página"] --> B["El servidor responde con el encabezado CSP"]
    B --> C{"¿Existe un script<br>en línea en el HTML?"}
    C -- "Sí" --> D{"¿Está permitido por CSP<br>(nonce/hash)?"}
    D -- "No" --> E["El navegador bloquea la ejecución del script<br>(Defensa contra ataque XSS)"]
    D -- "Sí" --> F["Ejecución del script"]
    C -- "No" --> G["Proceder a evaluar la carga de scripts externos"]
```

### 2.2.3 Uso de nonce y hash

En los casos en que deba usar scripts en línea a toda costa (por ejemplo, las etiquetas de Google Analytics), se proporcionan formas seguras para permitirlo.

**1. Uso de Nonce (Número Usado Una Vez)**

Para cada respuesta con una política CSP, el servidor genera un nonce nuevo, impredecible y criptográficamente seguro mediante un generador seguro. Lo incluye en el encabezado CSP y en el atributo de cada elemento `<script>` autorizado. Los valores reutilizados o predecibles no son nonces seguros.

Encabezado HTTP:
```http
Content-Security-Policy: script-src 'nonce-{fresh-random-value}';
```

HTML:
```html
<script nonce="{fresh-random-value}">
    console.log("Este script se ejecutará");
</script>
<script>
    alert("El script del atacante será bloqueado");
</script>
```

**2. Uso de Hash**

Calcula el hash (por ejemplo, SHA-256) a partir de los bytes exactos del contenido del script y especifícalo en el encabezado CSP. El valor mostrado es un marcador de formato, no un hash utilizable.

Encabezado HTTP:
```http
Content-Security-Policy: script-src 'sha256-{base64-hash-of-exact-script-bytes}';
```

### 2.2.4 Función de Reporte de Infracciones de CSP

Cuando se infringe una política, el navegador puede enviar un informe al punto de enlace configurado. Estos informes ayudan a detectar infracciones y posibles errores de configuración, pero por sí solos no demuestran un intento de XSS.

```http
Reporting-Endpoints: csp-endpoint="https://example.com/csp-reports"
Content-Security-Policy: default-src 'self'; report-to csp-endpoint
```
La directiva `report-uri` está obsoleta en la especificación actual, aunque puede mantenerse por compatibilidad. Para una configuración nueva, declara el destino con el encabezado `Reporting-Endpoints` y selecciónalo con la directiva CSP `report-to`. No presentes el antiguo encabezado `Report-To` como recomendación actual.

---

## 2.3 Defensa contra [CSRF](https://kenji.blog/es/p/web-application-vulnerability-owasp-top-10/) mediante SameSite Cookie

Las cookies de sesión se envían automáticamente en algunas solicitudes y esto puede contribuir a CSRF. El atributo **SameSite** limita ciertos envíos entre sitios como defensa complementaria; no sustituye a los tokens CSRF ni a otras comprobaciones.

### 2.3.1 Los 3 Modos del Atributo SameSite

Se pueden configurar los siguientes tres valores en el atributo SameSite:

1.  **Strict**
    Normalmente, la Cookie no se envía en solicitudes entre sitios. «Sitio» no equivale a «origen»: la evaluación considera el esquema y el dominio registrable. Esto puede afectar la experiencia al llegar desde un enlace externo.

2.  **Lax**
    Normalmente, la Cookie se omite en subsolicitudes entre sitios y métodos no seguros, pero se envía en navegaciones de nivel superior con métodos seguros como GET. El comportamiento cuando se omite el atributo depende del navegador y algunas implementaciones aplican excepciones temporales; configura SameSite explícitamente.

3.  **None**
    Permite enviar la Cookie en contextos entre sitios. Los navegadores actuales exigen `Secure` con `SameSite=None`.

```http
Set-Cookie: session_id=abc123xyz; SameSite=Strict; Secure; HttpOnly
```

### 2.3.2 Mecanismo de Protección de SameSite = Lax

La siguiente tabla muestra el comportamiento de la Cookie (al tener configurado SameSite=Lax) cuando se envía una solicitud al sitio bancario desde un sitio de otro dominio (sitio trampa).

| Acción del usuario (En el sitio trampa) | Método HTTP | Tipo de Solicitud | Envío de la Cookie | Impacto sobre [CSRF](https://kenji.blog/es/p/web-application-vulnerability-owasp-top-10/) |
| :--- | :--- | :--- | :--- | :--- |
| Clic en enlace (`<a>`) | GET | Navegación de nivel superior | **Se envía** | No cambies estado con GET |
| Envío de formulario (`<form>`) | GET | Navegación de nivel superior | **Se envía** | No cambies estado con GET |
| Envío de formulario (`<form>`) | POST | Navegación de nivel superior | **Normalmente se omite** | Reduce el riesgo CSRF, pero no basta por sí solo |
| Comunicación asíncrona (fetch, XHR) | GET/POST | Subsolicitud entre sitios | **Normalmente se omite** | Considera aparte otros orígenes del mismo sitio |
| Carga de imagen (`<img>`) | GET | Subsolicitud entre sitios | **Normalmente se omite** | No cambies estado con GET |

`SameSite=Lax` suele omitir la cookie en POST entre sitios, pero no elimina CSRF en general. No uses GET para cambiar estado; aplica tokens CSRF o las protecciones del framework y considera también amenazas de otros orígenes del mismo sitio. El comportamiento al omitir SameSite depende del navegador.

---

# 3. Compensaciones en las Medidas de Seguridad

Al implementar medidas de seguridad sólidas, siempre es necesario considerar la compensación entre **conveniencia** y **rendimiento**.

## 3.1 Seguridad vs Conveniencia

Por ejemplo, configurar SameSite como `Strict` limita el envío de algunas cookies desde otros sitios y puede reducir el riesgo de [CSRF](https://kenji.blog/es/p/web-application-vulnerability-owasp-top-10/). No cubre todas las amenazas, incluidas las solicitudes desde otro origen del mismo sitio. También puede afectar a la usabilidad: un usuario que acceda desde un enlace de un correo promocional podría aparecer como no autenticado. Elige `Lax` según las características de la aplicación y considera contraseñas de un solo uso o reautenticación para operaciones críticas.

## 3.2 Seguridad vs Rendimiento

Una CSP configurada adecuadamente añade una capa de defensa, aunque su eficacia depende de la política y del ámbito en que se aplica. Crear y mantener políticas estrictas tiene costes operativos. Además, generar un nonce por solicitud y enviar preflight de CORS puede consumir algunos recursos del servidor y ancho de banda.

En CORS, un valor adecuado de `Access-Control-Max-Age` permite al navegador reutilizar los resultados del preflight y reducir solicitudes de red repetidas. Los navegadores aplican límites propios al tiempo de caché, y el beneficio real depende también del navegador y de las condiciones de red.

---

# 4. Conclusión y Perspectivas Futuras

En este artículo, hemos explicado desde los fundamentos hasta las últimas tecnologías para proteger las aplicaciones web de amenazas.

*   **[XSS](https://kenji.blog/es/p/web-application-vulnerability-owasp-top-10/) y [CSRF](https://kenji.blog/es/p/web-application-vulnerability-owasp-top-10/)**: Vulnerabilidades clásicas que, sin embargo, siguen causando daños letales en la actualidad. La prevención mediante un escape y uso de tokens adecuados es fundamental.
*   **CORS**: Controla qué respuestas entre orígenes puede compartir el navegador; no es autorización ni impide por sí solo que se envíen solicitudes simples.
*   **CSP**: Defensa en capas que puede reducir el impacto de XSS; debe combinarse con codificación de salida según el contexto, API DOM seguras y saneamiento cuando corresponda.
*   **SameSite Cookie**: Limita el envío de cookies entre sitios, pero es una defensa complementaria y no reemplaza los tokens CSRF ni la validación del servidor.

El mundo de la seguridad web evoluciona continuamente. CSP y SameSite ayudan a reducir ciertos riesgos, pero no garantizan por sí solos que una aplicación sea segura.

Los desarrolladores deben reconocer que no hay "balas de plata" y es necesario aplicar rigurosamente un enfoque de **Defensa en Profundidad (Defense in Depth)**, que combina validaciones (validación de entrada), proceso de escape de salidas, configuración adecuada de encabezados HTTP (CSP, CORS, HSTS) y evaluaciones de vulnerabilidad continuas.

Sigamos al tanto de las últimas tendencias y construyamos aplicaciones web más seguras y confiables.

Referencias: [OWASP XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html), [OWASP CSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html), [WHATWG Fetch Standard](https://fetch.spec.whatwg.org/), [W3C Content Security Policy Level 3](https://www.w3.org/TR/CSP3/), [MDN CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS) y [MDN Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies).
