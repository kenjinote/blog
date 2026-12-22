---
title: "Princípios Básicos e Tendências Recentes de Segurança na Web: De XSS e CSRF até CORS e CSP"
description: "Medidas de segurança para proteger aplicações Web contra ameaças. Cobrimos de forma abrangente desde as vulnerabilidades clássicas como XSS e CSRF até tecnologias essenciais modernas como CORS, CSP e SameSite Cookie."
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

# Introdução
As aplicações Web continuam a evoluir, transformando-se de meros visualizadores de documentos em sistemas de negócios avançados e plataformas de entretenimento. Consequentemente, os dados manipulados pelas aplicações Web tornaram-se cada vez mais confidenciais e mais suscetíveis a ataques cibernéticos.

Neste artigo, explicaremos de forma abrangente e detalhada desde as vulnerabilidades clássicas que continuam a causar estragos hoje, como [XSS](https://kenji.blog/pt/p/web-application-vulnerability-owasp-top-10/) e [CSRF](https://kenji.blog/pt/p/web-application-vulnerability-owasp-top-10/) (a base da segurança na Web), até os mais recentes mecanismos de defesa essenciais no desenvolvimento Web moderno, como CORS, CSP e SameSite Cookie. Além disso, usaremos exemplos de código específicos e diagramas Mermaid para explicar claramente como essas tecnologias trabalham em conjunto para construir aplicações Web robustas.

---

# 1. Vulnerabilidades Clássicas que Continuam a ser Ameaças Modernas

Vulnerabilidades relacionadas a **injeção** e **falhas de controle de acesso** existem há muito tempo na história das aplicações Web e continuam a aparecer frequentemente no [OWASP](https://kenji.blog/pt/p/web-application-vulnerability-owasp-top-10/) Top 10. Aqui, aprofundaremos nas mais representativas: Cross-Site Scripting (XSS) e Cross-Site Request Forgery (CSRF).

## 1.1 Cross-Site Scripting (XSS)

Uma vulnerabilidade XSS permite que uma entrada não confiável execute código no navegador com os privilégios do site. O código pode ler dados disponíveis à página ou agir em nome do usuário. Ele não pode ler diretamente o valor de um cookie HttpOnly, mas pode enviar solicitações autenticadas.

### 1.1.1 Tipos de XSS

O XSS é classificado principalmente em três tipos:

1.  **Reflected XSS (XSS Refletido)**
    O invasor induz o usuário a abrir um link com uma entrada. A aplicação reflete essa entrada no HTML sem codificação adequada ao contexto, permitindo a execução de código no navegador.
2.  **Stored XSS (XSS Armazenado)**
    A entrada do usuário é armazenada e depois exibida como HTML inseguro; assim, código pode ser executado nos navegadores dos visitantes. O alcance depende do recurso e da forma de saída.
3.  **DOM-based XSS**
    Ocorre quando o JavaScript do cliente passa uma entrada, como uma URL, a um destino DOM perigoso sem processá-la com segurança. Pode ocorrer sem resposta do servidor.

### 1.1.2 Fluxo de Ataque XSS (Exemplo de Stored XSS)

O diagrama a seguir ilustra o fluxo de um ataque de Stored XSS.

```mermaid
sequenceDiagram
    participant Attacker as "Atacante"
    participant Server as "Servidor Vulnerável"
    participant Victim as "Vítima"

    Attacker->>Server: "Publica comentário contendo script malicioso"
    Note over Server: "Salva o script no BD"
    Server-->>Attacker: "Publicação concluída"
    Victim->>Server: "Solicita página de lista de comentários"
    Server-->>Victim: "Responde HTML contendo script malicioso"
    Note over Victim: "Navegador executa o script"
    Note over Victim: "O código pode não conseguir ler diretamente um Cookie HttpOnly<br>mas pode enviar solicitações autenticadas"
    Victim->>Attacker: "Dados legíveis da página ou resultados de ações podem ser enviados"
```

### 1.1.3 Exemplo Prático de Código e Medidas de Defesa contra [XSS](https://kenji.blog/pt/p/web-application-vulnerability-owasp-top-10/)

**Exemplo de código vulnerável (Node.js / Express)**

```javascript
app.get('/search', (req, res) => {
    const query = req.query.q;
    // Vulnerável a XSS pois a entrada do usuário é exibida no HTML como está
    res.send(`<h1>Resultados da busca: ${query}</h1>`);
});
```

Enviar esse valor, por si só, não executa o script. Há uma vulnerabilidade XSS se a aplicação inserir o valor do usuário no HTML sem codificação adequada ao contexto de saída.

**Medida de Defesa: Escapamento (Escaping)**

Para prevenir [XSS](https://kenji.blog/pt/p/web-application-vulnerability-owasp-top-10/), codifique os dados controlados pelo usuário conforme o contexto de saída. Ao inserir texto no corpo HTML, converta `<`, `>`, `&`, `"` e `'` em entidades HTML para que não sejam interpretados como marcação.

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
    res.send(`<h1>Resultados da busca: ${query}</h1>`);
});
```

Este exemplo se aplica apenas à saída de texto no corpo HTML; atributos, JavaScript, CSS e URLs exigem tratamento adequado a cada contexto. React e Vue.js codificam saídas normais de modelos, mas isso não torna automaticamente seguros `dangerouslySetInnerHTML`, `v-html`, operações DOM inseguras ou dependências vulneráveis. Escape também é diferente de validação de entrada e sanitização HTML.

---

## 1.2 Cross-Site Request Forgery ([CSRF](https://kenji.blog/pt/p/web-application-vulnerability-owasp-top-10/))

Cross-Site Request Forgery (CSRF) explora o envio automático de credenciais, como cookies, para induzir o navegador a enviar solicitações indesejadas que alteram o estado de um site confiável. O sucesso do ataque depende do método de autenticação e do projeto da aplicação.

### 1.2.1 Fluxo de Ataque CSRF

```mermaid
sequenceDiagram
    participant Victim as "Vítima"
    participant BankServer as "Site do Banco (Autenticado)"
    participant AttackerSite as "Site Armadilha do Atacante"

    Victim->>BankServer: "Login"
    BankServer-->>Victim: "Concede Cookie de sessão"
    Victim->>AttackerSite: "Visita site armadilha"
    Note over AttackerSite: "Contém script ou formulário embutido<br>que envia automaticamente uma solicitação de transferência fraudulenta"
    AttackerSite->>BankServer: "Solicitação de transferência (Cookie da Vítima é anexado automaticamente)"
    BankServer-->>Victim: "Resposta da transferência"
    Note over AttackerSite: "A SOP impede o site armadilha de ler a resposta entre origens"
```

Devido à especificação do navegador, solicitações para um domínio específico enviarão automaticamente os Cookies associados a esse domínio. O [CSRF](https://kenji.blog/pt/p/web-application-vulnerability-owasp-top-10/) explora esse mecanismo.

### 1.2.2 Medidas de Defesa contra CSRF

Para evitar o CSRF, é necessário verificar se a solicitação é realmente proveniente de uma ação intencional do usuário.

**1. Uso de Token CSRF**

A medida mais comum é gerar uma string aleatória e difícil de adivinhar (token CSRF) no servidor e embuti-la como um campo oculto (`hidden`) no formulário. Ao receber a solicitação, o token salvo na sessão e o token enviado são comparados; se não corresponderem, a solicitação é rejeitada.

```html
<!-- Embutindo o token CSRF no formulário -->
<form action="/transfer" method="POST">
    <input type="hidden" name="csrf_token" value="string_aleatoria_gerada_pelo_servidor">
    <input type="text" name="amount" value="10000">
    <button type="submit">Transferir</button>
</form>
```

**2. Utilização do Atributo SameSite Cookie**

O atributo **SameSite** limita o envio de cookies em algumas solicitações entre sites como defesa complementar. Ele não substitui tokens CSRF nem a validação no servidor.

---

# 2. Mecanismos de Defesa que Sustentam a Segurança Web Moderna

À medida que as aplicações Web ficam mais complexas e as SPAs (Single Page Applications) baseadas em API se difundem, também ganham importância os controles do navegador sobre o compartilhamento de respostas e o carregamento de recursos. Aqui explicamos as funções de **CORS**, **CSP** e dos Cookies **SameSite**, além dos ataques que esses mecanismos não impedem por si sós.

## 2.1 Compartilhamento de Recursos de Origem Cruzada (CORS)

A Web conta há muito tempo com um modelo de segurança robusto chamado **Same-Origin Policy (SOP - Política de Mesma Origem)**. Entre outras coisas, a SOP limita a leitura de respostas de outra origem por um documento ou script. Ela não bloqueia de forma geral solicitações entre origens, como envios de formulários.

No entanto, é comum que o front-end (por exemplo, `https://frontend.example.com`) e a API de back-end (por exemplo, `https://api.example.com`) tenham origens diferentes. Pela SOP, o script do front-end não pode ler a resposta da API se ela não permitir. A solicitação em si ainda pode ser enviada.

O **CORS (Cross-Origin Resource Sharing)** permite que um servidor autorize código do navegador de origens selecionadas a ler uma resposta. Não é autorização no servidor e não impede de forma geral o envio de solicitações simples.

### 2.1.1 O Mecanismo de Solicitação Preflight (Preflight Request)

Para algumas solicitações entre origens que não atendem às condições da lista segura, o navegador envia uma **solicitação preflight** antes da solicitação real. Exemplos incluem `PUT`, `DELETE`, cabeçalhos fora da lista segura e um tipo de conteúdo como `application/json`. Um `POST` que atende às condições de solicitação simples, como um tipo de conteúdo de formulário, pode ser enviado sem preflight. Portanto, CORS não deve ser tratado como defesa contra CSRF.

A solicitação preflight usa o método `OPTIONS` e inclui os seguintes cabeçalhos:
- `Origin`: A origem da solicitação.
- `Access-Control-Request-Method`: O método que será usado na solicitação real.
- `Access-Control-Request-Headers`: Os cabeçalhos personalizados que serão usados na solicitação real.

```mermaid
sequenceDiagram
    participant Browser as "Navegador"
    participant API as "Servidor API (api.example.com)"

    Note over Browser: "Prepara solicitação POST<br>(Content-Type: application/json)"
    Browser->>API: "[Preflight] OPTIONS /data<br>Origin: https://frontend.example.com<br>Access-Control-Request-Method: POST<br>Access-Control-Request-Headers: Content-Type"
    API-->>Browser: "200 OK<br>Access-Control-Allow-Origin: https://frontend.example.com<br>Access-Control-Allow-Methods: POST, GET, OPTIONS<br>Access-Control-Allow-Headers: Content-Type"
    Note over Browser: "Verificação Preflight bem-sucedida"
    Browser->>API: "[Actual Request] POST /data"
    API-->>Browser: "200 OK (Dados)"
```

### 2.1.2 Melhores Práticas e Desempenho na Configuração do CORS

**Configuração Adequada de `Access-Control-Allow-Origin`**

`Access-Control-Allow-Origin: *` permite compartilhar a resposta com qualquer origem em solicitações sem credenciais. Em solicitações com credenciais, como XHR com `withCredentials: true`, o curinga não é aceito: o servidor deve retornar a origem permitida exata e definir `Access-Control-Allow-Credentials: true`. Limite adequadamente as origens permitidas.

**Melhoria de Desempenho através de Cache Preflight**

Solicitações preflight acrescentam tráfego. `Access-Control-Max-Age` indica por quanto tempo o navegador pode reutilizar o resultado, sujeito ao limite aplicado por cada navegador.

```http
Access-Control-Max-Age: 86400
```
(A unidade é segundos. O navegador pode limitar a duração efetiva do cache.)

**Comparação de Desempenho (Modelo Matemático)**

Neste modelo simplificado, $L$ é a latência de ida, $2L$ o tempo de ida e volta e $S$ o processamento do servidor. A estimativa não inclui estabelecimento da conexão, limites de cache do navegador nem paralelismo.

Solicitação normal da mesma origem:
$$ T_{normal} = 2L + S $$

Solicitação CORS sem cache (com preflight):
$$ T_{cors\_uncached} = 4L + S_{options} + S_{actual} $$

Para uma solicitação com preflight em cache, a estimativa simplificada de tempo é:

$$
\begin{aligned}
T_{cors\_cached} &= 2L + S_{actual} \\
&\approx T_{normal}
\end{aligned}
$$

Neste modelo, armazenar o preflight evita a ida e volta de OPTIONS e seu tempo de processamento. A economia real depende da conexão, dos limites do navegador e das condições da rede.

---

## 2.2 Política de Segurança de Conteúdo (CSP)

A **Content Security Policy (CSP - Política de Segurança de Conteúdo)** é uma camada adicional que limita os recursos que o navegador pode carregar ou executar. Ela pode reduzir o impacto de XSS, mas não substitui a codificação de saída conforme o contexto, APIs DOM seguras nem a sanitização de HTML quando necessária.

### 2.2.1 Sintaxe Básica do CSP

A CSP é transmitida ao navegador através do cabeçalho de resposta HTTP `Content-Security-Policy`.

```http
Content-Security-Policy: default-src 'self'; script-src 'self' https://trusted.cdn.com; img-src *;
```

- `default-src 'self'`: Define a própria origem como fonte alternativa para tipos de recursos sem uma diretiva de busca mais específica.
- `script-src 'self' https://trusted.cdn.com`: Permite o carregamento de JavaScript apenas da própria origem e do CDN especificado.
- `img-src *`: Imagens podem ser carregadas de qualquer lugar.

### 2.2.2 Reduzir o impacto do [XSS](https://kenji.blog/pt/p/web-application-vulnerability-owasp-top-10/) ao restringir scripts inline

`script-src` (ou `default-src` se `script-src` estiver ausente) pode restringir scripts inline e atributos de manipuladores de eventos. Nonces e hashes podem autorizar elementos `<script>` específicos; em geral, remova atributos de eventos e use `addEventListener`. A política de exemplo não permite execução inline. Erros de configuração e comprometimento de scripts autorizados continuam possíveis, portanto a CSP não garante eliminar XSS.

```mermaid
flowchart TD
    A["Usuário acessa a página"] --> B["Servidor responde com cabeçalho CSP"]
    B --> C{"Existe script<br>inline no HTML?"}
    C -->|"Sim"| D{"Permitido pelo CSP<br>(nonce/hash)?"}
    D -->|"Não"| E["O navegador bloqueia a execução do script não autorizado<br>(pode reduzir o impacto do XSS)"]
    D -->|"Sim"| F["Executa o script"]
    C -->|"Não"| G["Vai para a verificação de carregamento de script externo"]
```

### 2.2.3 Uso de Nonce e Hash

Se o uso de scripts inline for absolutamente necessário (ex: tag do Google Analytics), existem métodos fornecidos para permiti-los com segurança.

**1. Uso de Nonce**

Para cada resposta com uma política CSP, o servidor gera um nonce novo, imprevisível e criptograficamente seguro. Ele é incluído no cabeçalho CSP e no atributo de cada elemento `<script>` permitido. Valores reutilizados ou previsíveis não são nonces seguros.

Cabeçalho HTTP:
```http
Content-Security-Policy: script-src 'nonce-{fresh-random-value}';
```

HTML:
```html
<script nonce="{fresh-random-value}">
    console.log("Este script será executado");
</script>
<script>
    alert("O script do invasor será bloqueado");
</script>
```

**2. Uso de Hash**

O hash (por exemplo, SHA-256) é calculado a partir dos bytes exatos do conteúdo do script e incluído no cabeçalho CSP. O valor mostrado é um marcador de formato, não um hash utilizável diretamente.

Cabeçalho HTTP:
```http
Content-Security-Policy: script-src 'sha256-{base64-hash-of-exact-script-bytes}';
```

### 2.2.4 Função de Relatório de Violação de CSP

Quando ocorre uma violação de política, o navegador pode enviar um relatório ao endpoint configurado. Esses relatórios ajudam a identificar violações e possíveis erros de configuração, mas não comprovam por si só uma tentativa de XSS.

```http
Reporting-Endpoints: csp-endpoint="https://example.com/csp-reports"
Content-Security-Policy: default-src 'self'; report-to csp-endpoint
```
A diretiva `report-uri` está obsoleta na especificação atual, mas pode ser mantida por compatibilidade. Em novas configurações, declare o destino com o cabeçalho `Reporting-Endpoints` e selecione seu nome com a diretiva CSP `report-to`. Não apresente o antigo cabeçalho `Report-To` como recomendação atual.

---

## 2.3 Defesa contra [CSRF](https://kenji.blog/pt/p/web-application-vulnerability-owasp-top-10/) através de SameSite Cookie

Na autenticação baseada em Cookies, o envio automático de Cookies em algumas solicitações cross-site pode contribuir para o CSRF. O atributo **SameSite** limita parte desses envios como medida complementar, mas não substitui tokens CSRF nem outras proteções adequadas.

### 2.3.1 Os Três Modos do Atributo SameSite

O atributo SameSite pode ser configurado com um dos três valores a seguir:

1.  **Strict**
    O cookie normalmente não é enviado em solicitações entre sites. “Site” não é o mesmo que “origem”; a avaliação considera o esquema e o domínio registrável. Isso pode afetar a experiência ao chegar por um link externo.

2.  **Lax**
    O cookie normalmente é omitido em subsolicitações entre sites e métodos não seguros, mas é enviado em navegações de nível superior com métodos seguros, como GET. O comportamento quando o atributo é omitido varia entre navegadores; algumas implementações têm uma exceção temporária. Configure SameSite explicitamente.

3.  **None**
    Permite o envio do cookie em contextos entre sites. Os navegadores atuais exigem `Secure` com `SameSite=None`.

```http
Set-Cookie: session_id=abc123xyz; SameSite=Strict; Secure; HttpOnly
```

### 2.3.2 O Mecanismo de Proteção do SameSite = Lax

A tabela a seguir mostra o comportamento do Cookie (quando configurado como SameSite=Lax) ao enviar uma solicitação de um site de domínio diferente (site armadilha) para o site do banco.

| Ação do Usuário (No site armadilha) | Método HTTP | Tipo de Solicitação | Envio do Cookie | Impacto do [CSRF](https://kenji.blog/pt/p/web-application-vulnerability-owasp-top-10/) |
| :--- | :--- | :--- | :--- | :--- |
| Clique em link (`<a>`) | GET | Navegação de nível superior | **Enviado** | GET não deve alterar o estado |
| Envio de formulário (`<form>`) | GET | Navegação de nível superior | **Enviado** | GET não deve alterar o estado |
| Envio de formulário (`<form>`) | POST | Navegação de nível superior | **Normalmente omitido** | Reduz o risco de CSRF, mas não é uma defesa completa |
| Comunicação assíncrona (fetch, XHR) | GET/POST | Subsolicitação entre sites | **Normalmente omitido** | Considere separadamente outras origens do mesmo site |
| Carregamento de imagem (`<img>`) | GET | Subsolicitação entre sites | **Normalmente omitido** | Não altere estado com GET |

`SameSite=Lax` normalmente omite o cookie em POSTs entre sites, mas não elimina o CSRF em geral. Não altere estado com GET; use tokens CSRF ou as proteções da estrutura e considere também ameaças de outras origens do mesmo site. O comportamento quando o atributo é omitido depende do navegador.

---

# 3. Os Trade-offs das Medidas de Segurança

Ao introduzir medidas de segurança robustas, é preciso sempre considerar o trade-off entre **conveniência** e **desempenho**.

## 3.1 Segurança vs Conveniência

Por exemplo, definir SameSite como `Strict` limita o envio de alguns Cookies a partir de outros sites e pode reduzir o risco de [CSRF](https://kenji.blog/pt/p/web-application-vulnerability-owasp-top-10/). Isso não cobre todas as ameaças, inclusive solicitações de outra origem do mesmo site. Também pode afetar a usabilidade: quem acessar pelo link de um e-mail promocional talvez seja tratado como desconectado. Escolha `Lax` conforme as características da aplicação e considere senhas de uso único ou [reautenticação](https://kenji.blog/pt/p/oauth2-oidc-authentication-authorization-difference/) para operações importantes.

## 3.2 Segurança vs Desempenho

Quando configurada adequadamente, a CSP acrescenta uma camada de defesa, mas sua eficácia depende da política e do escopo em que é aplicada. Criar e manter políticas rigorosas tem custos operacionais. Gerar um nonce por solicitação e enviar preflights do CORS também pode consumir alguns recursos do servidor e largura de banda.

No CORS, um valor adequado de `Access-Control-Max-Age` permite que o navegador reutilize resultados de preflight e reduza solicitações de rede repetidas. Os navegadores impõem limites próprios à duração do cache, e o benefício real também depende do navegador e das condições da rede.

---

# 4. Conclusão e Perspectivas Futuras

Neste artigo, explicamos desde o conhecimento básico até as tecnologias mais recentes para proteger aplicações Web contra ameaças.

*   **[XSS](https://kenji.blog/pt/p/web-application-vulnerability-owasp-top-10/) e [CSRF](https://kenji.blog/pt/p/web-application-vulnerability-owasp-top-10/)**: Vulnerabilidades clássicas que ainda causam danos fatais hoje. A defesa por meio de escape adequado e tokens é fundamental.
*   **CORS**: Controla quais respostas entre origens o navegador compartilha com scripts. Não é um mecanismo de autorização e, por si só, não impede o envio de solicitações simples.
*   **CSP**: Uma camada adicional de defesa que pode reduzir o impacto do XSS; combine-a com codificação de saída conforme o contexto e APIs DOM seguras.
*   **SameSite Cookie**: Limita o envio de cookies entre sites, mas não substitui tokens CSRF nem verificações no servidor.

O mundo da segurança Web é um jogo constante de gato e rato. Mesmo quando os fornecedores de navegadores oferecem mecanismos de defesa fortes (CSP ou SameSite), os invasores inventam novos métodos de desvio (como DOM Clobbering e CSS Injection).

Os desenvolvedores devem reconhecer que não existe uma "bala de prata" e implementar rigorosamente uma abordagem de **Defesa em Profundidade (Defense in Depth)** que combine a validação de dados de entrada, escape de saída, configuração adequada de cabeçalhos HTTP (CSP, CORS, HSTS, etc.) e diagnósticos contínuos de vulnerabilidades.

Vamos nos manter atualizados sobre as últimas tendências e continuar construindo aplicações Web mais seguras e confiáveis.

Referências: [OWASP XSS Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html), [OWASP CSRF Prevention](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html), [WHATWG Fetch Standard](https://fetch.spec.whatwg.org/), [W3C Content Security Policy Level 3](https://www.w3.org/TR/CSP3/), [MDN CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS) e [MDN Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Cookies).
