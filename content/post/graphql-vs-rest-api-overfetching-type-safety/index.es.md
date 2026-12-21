---
title: "GraphQL vs REST API (Resolución de sobrebúsqueda y seguridad de tipos)"
description: "Los límites de la API REST y el enfoque innovador de GraphQL para una recuperación de datos flexible y un desarrollo frontend con seguridad de tipos."
slug: "graphql-vs-rest-api-overfetching-type-safety"
date: "2026-09-22T08:00:00+09:00"
image: "eyecatch.jpg"
categories:
    - "backend"
    - "frontend"
tags:
    - "graphql"
    - "rest-api"
    - "api-design"
    - "typescript"

---

En el desarrollo web moderno, la elección de la arquitectura de la API que conecta el backend y el frontend tiene un impacto profundo en el rendimiento de la aplicación, la eficiencia del desarrollo y la mantenibilidad. La **API REST**, que ha sido adoptada históricamente como el estándar, se ha generalizado gracias a sus principios de diseño simples e intuitivos; sin embargo, con la sofisticación y complejidad de los frontends, han surgido diversos desafíos. En este artículo, explicaremos de forma detallada y exhaustiva los límites a los que se enfrenta la API REST y el enfoque innovador de **GraphQL**, que surgió para resolverlos, desde las perspectivas de la arquitectura, la recuperación de datos (data fetching) y la seguridad de tipos.

## 1. Principios de estilo de arquitectura de la API REST y sus límites

**REST** (Representational State Transfer) es un estilo de arquitectura propuesto por Roy Fielding en el año 2000. Aprovecha al máximo las funciones básicas del protocolo HTTP para realizar un diseño orientado a recursos.

### Principios de diseño principales de REST

Al diseñar una API REST, lo ideal es cumplir con las siguientes restricciones (API RESTful).

1. **Separación Cliente-Servidor** (Client-Server): Separa las preocupaciones relacionadas con la interfaz de usuario de las preocupaciones sobre el almacenamiento de datos, permitiéndoles evolucionar de forma independiente.
2. **Sin estado** (Stateless): El servidor no mantiene el estado de la sesión del cliente, y cada solicitud debe contener toda la información necesaria para completar su procesamiento de forma independiente.
3. **Almacenable en caché** (Cacheable): Para mejorar la eficiencia de la red, las respuestas del servidor deben indicar explícitamente si se pueden almacenar en caché o no.
4. **Interfaz uniforme** (Uniform Interface): Proporciona una interfaz globalmente consistente basada en principios como la identificación de recursos (URI), la manipulación de recursos a través de representaciones, mensajes autodescriptivos y HATEOAS (Hypermedia as the Engine of Application State).
5. **Sistema en capas** (Layered System): El cliente puede comunicarse sin tener que saber si está conectado directamente al servidor o a través de intermediarios como proxies o balanceadores de carga.

Gracias a estos principios, REST ha construido una base muy sólida a la escala de la Web. Sin embargo, en los diversos dispositivos y los requisitos de interfaces de usuario (UI) complejas de la actualidad, se enfrenta a los problemas que se describen a continuación.

REST también incluye la restricción opcional Code-on-Demand, por la que el servidor puede ampliar las funciones del cliente enviando código ejecutable.

## 2. El problema del Overfetching y Underfetching

El overfetching y el underfetching no son consecuencias inevitables de REST; su frecuencia depende del diseño de la API, incluidas las representaciones que devuelven los endpoints y la forma de exponer los datos relacionados. Una API REST también puede ofrecer selección de campos o incluir datos relacionados.

### Overfetching (Sobrebúsqueda)

El overfetching es el fenómeno por el cual el servidor envía más datos de los que el cliente necesita.

Por ejemplo, supongamos que hay una pantalla que solo muestra una lista con el "nombre" y la "imagen de icono" del usuario. Al llamar al endpoint `/users` en una API REST, a menudo se devuelve un JSON que contiene una gran cantidad de datos que no se utilizan en absoluto en esa pantalla, como la [dirección de correo electrónico](https://kenji.blog/es/p/c-language-pointers-memory-management-stack-heap/), la fecha de creación y la información detallada del perfil. En entornos con ancho de banda limitado, como redes móviles, esta transferencia de datos innecesaria es una causa directa de degradación del rendimiento.

### Underfetching y múltiples solicitudes

Por otro lado, el underfetching es un fenómeno en el que la respuesta de un solo endpoint no proporciona los datos suficientes para construir la UI, lo que requiere solicitudes adicionales.

Por ejemplo, supongamos que en la página de detalles de una publicación de blog se debe mostrar el "cuerpo del artículo", "información del autor" y "lista de comentarios del artículo". En una API REST, a menudo es necesario enviar solicitudes a múltiples endpoints como se muestra a continuación:

1. Obtener los datos del artículo en `/posts/1`
2. Usar el `author_id` obtenido para recuperar la información del autor en `/users/{author_id}`
3. Hacer una solicitud a `/posts/1/comments` para obtener los comentarios del artículo

El ejemplo anterior muestra underfetching y varias solicitudes; no constituye por sí solo un patrón N+1. N+1 suele referirse a una operación que obtiene una lista de N elementos y, después, realiza una consulta de datos relacionados por cada elemento.
## 3. ¿Qué es GraphQL? Su enfoque innovador

**GraphQL** es un lenguaje de consultas para APIs y un entorno de ejecución del lado del servidor para ejecutarlas, desarrollado por Facebook (ahora Meta) en 2012 y de código abierto en 2015.

### Conceptos centrales de GraphQL

1. **Un único endpoint**: En lugar de preparar múltiples URLs (endpoints) para cada recurso como en REST, GraphQL generalmente usa solo un único endpoint, como `/graphql`.
2. **Recuperación de datos declarativa**: El cliente describe exactamente qué estructura de datos necesita como una consulta, y la solicita al servidor. El servidor devuelve un JSON que coincide exactamente con la estructura solicitada.
3. **Fuertemente tipado (Basado en esquemas)**: Las especificaciones de la API están tipadas de manera estricta y definidas mediante GraphQL Schema Definition Language (SDL).

GraphQL permite que el cliente elija los campos y la forma de la respuesta, y solicite datos relacionados en una sola operación. Esto puede reducir los datos sobrantes en las respuestas de la API y los viajes adicionales desde el cliente en algunas pantallas. Sin embargo, no garantiza menos trabajo en el backend ni menos accesos a la base de datos: el diseño de los resolvers y las fuentes de datos todavía puede generar consultas N+1 o trabajo costoso.
## 4. Comparación de arquitecturas (REST vs GraphQL)

El diagrama a continuación ilustra la diferencia en el flujo de peticiones entre REST y GraphQL al obtener el "artículo", "autor" y "comentarios" mencionados anteriormente.

```mermaid
sequenceDiagram
    participant C as "Cliente"
    participant R as "API REST (Múltiples Endpoints)"
    participant G as "API GraphQL (Un Solo Endpoint)"
    participant DB as "Base de Datos"

    Note over C, R: "En el caso de la API REST"
    C->>R: "GET /posts/1"
    R->>DB: "Obtener Post"
    DB-->>R: "Datos del Post"
    R-->>C: "Respuesta (Post)"
    C->>R: "GET /users/123 (Autor)"
    R->>DB: "Obtener Usuario"
    DB-->>R: "Datos del Usuario"
    R-->>C: "Respuesta (Autor)"
    C->>R: "GET /posts/1/comments"
    R->>DB: "Obtener Comentarios"
    DB-->>R: "Datos de los Comentarios"
    R-->>C: "Respuesta (Comentarios)"

    Note over C, G: "En el caso de GraphQL"
    C->>G: "POST /graphql (Consulta para Post, Autor, Comentarios)"
    G->>DB: "Resolver Post"
    G->>DB: "Resolver Autor"
    G->>DB: "Resolver Comentarios"
    DB-->>G: "Todos los datos agregados"
    G-->>C: "Respuesta (Datos solicitados exactamente)"
```

Este diagrama cuenta las solicitudes del cliente a la API. Una única solicitud GraphQL no implica una sola ejecución de resolver ni una sola consulta a la base de datos. Según la implementación, puede activar varias llamadas posteriores, incluidas consultas N+1 si no se usa batching u otra optimización.
## 5. Desarrollo basado en esquemas y comparación de estructuras de datos

Una de las características más importantes de GraphQL es el **desarrollo basado en esquemas** (Schema-Driven Development). Los ingenieros de frontend y backend primero acuerdan y definen un esquema de GraphQL (SDL). Este esquema se convierte en el "contrato", permitiendo a ambas partes avanzar en el desarrollo en paralelo.

### Ejemplo de definición del esquema GraphQL (SDL)

```graphql
# type define un objeto
type User {
  id: ID!
  name: String!
  email: String!
  avatarUrl: String
  posts: [Post!]!
}

type Comment {
  id: ID!
  body: String!
  author: User!
}

type Post {
  id: ID!
  title: String!
  content: String!
  author: User!
  comments: [Comment!]!
}

# Punto de entrada de las consultas
type Query {
  post(id: ID!): Post
  user(id: ID!): User
}
```

(El `!` indica que es obligatorio / no nulo)

### Comparación de solicitud y respuesta

**En el caso de API REST (necesidad de componer múltiples JSONs)**

Respuesta de `/posts/1`:
```json
{
  "id": "1",
  "title": "Introducción a GraphQL",
  "content": "GraphQL es maravilloso...",
  "author_id": "123"
}
```
En este caso, a pesar de que en realidad solo queremos saber el nombre del `author`, REST solo nos proporciona el `author_id`. Esto nos obliga a realizar acciones adicionales, como buscar los detalles del usuario por separado, o preparar endpoints dedicados en el lado del backend que unan forzosamente la información (ej. `/posts/1?include=author`).

**En el caso de GraphQL**

Consulta enviada por el cliente:
```graphql
query GetPostDetails($id: ID!) {
  post(id: $id) {
    id
    title
    content
    author {
      name
    }
    comments {
      body
      author {
        name
      }
    }
  }
}
```

Respuesta del servidor:
```json
{
  "data": {
    "post": {
      "id": "1",
      "title": "Introducción a GraphQL",
      "content": "GraphQL es maravilloso...",
      "author": {
        "name": "Juan Pérez"
      },
      "comments": [
        {
          "body": "¡Me fue de mucha ayuda!",
          "author": {
            "name": "María García"
          }
        }
      ]
    }
  }
}
```
De esta manera, el JSON que coincide perfectamente con la estructura solicitada se devuelve en una sola petición. No se incluye en absoluto ningún campo innecesario (como el email).

## 6. Implementación de Resolvers y el papel del backend

El servidor GraphQL analiza la consulta del cliente y ejecuta funciones llamadas **Resolvers** (Resolutores) que corresponden a cada campo del esquema para recopilar los datos.

Veamos un ejemplo de implementación de resolutores en Node.js (con Apollo Server, por ejemplo).

```typescript
const resolvers = {
  Query: {
    // Resolutor para la consulta post
    post: async (parent, args, context) => {
      return await context.db.Post.findById(args.id);
    },
  },
  Post: {
    // Resolutor del campo author del objeto Post
    author: async (parent, args, context) => {
      // parent contiene los datos del Post padre
      return await context.db.User.findById(parent.author_id);
    },
    comments: async (parent, args, context) => {
      return await context.db.Comment.find({ postId: parent.id });
    }
  },
  Comment: {
    author: async (parent, args, context) => {
      return await context.db.User.findById(parent.author_id);
    }
  }
};
```

La ejecución de GraphQL llama a los resolvers de los campos seleccionados, pero el orden no queda fijado al orden del texto. Los campos hermanos de una query pueden ejecutarse en paralelo, mientras que los campos de nivel superior de una mutation se ejecutan en serie.

## 7. El problema N+1 del backend y su solución (DataLoader)

La implementación de resolutores anterior esconde un defecto crítico de rendimiento. Este es el **problema N+1** del lado del backend.

Por ejemplo, supongamos que se ejecuta una consulta para obtener una lista de 10 artículos y el `author` de cada uno.
1. Se ejecuta 1 consulta para obtener los 10 artículos (`SELECT * FROM posts LIMIT 10`)
2. Para cada artículo, se llama al resolutor `Post.author`.
3. Como resultado, la consulta para buscar al autor se ejecuta 10 veces (`SELECT * FROM users WHERE id = ?` × 10)

Si fueran 100 o 1000 registros, esto supondría una carga inmensa para la base de datos. Para resolver esto, existe un patrón (biblioteca) desarrollado por Facebook llamado **DataLoader**.

### Procesamiento por lotes y almacenamiento en caché con DataLoader



DataLoader pasa a una función de batch las llamadas load acumuladas antes del dispatch. Que esa función haga una sola consulta a la base de datos y qué datos recupere depende de su implementación.

```typescript
import DataLoader from 'dataloader';

// Instanciación de DataLoader. Se define la función por lotes.
const userLoader = new DataLoader(async (userIds) => {
  // Se pasa un arreglo de IDs como [1, 2, 3]
  // Se recuperan todos juntos en una sola consulta IN
  const users = await db.User.find({ id: { $in: userIds } });

  // Es necesario devolver un arreglo que corresponda al orden de userIds
  const userMap = users.reduce((acc, user) => {
    acc[user.id] = user;
    return acc;
  }, {});
  return userIds.map(id => userMap[id] || null);
});

// Uso en el resolutor
const resolvers = {
  Post: {
    author: (parent, args, context) => {
      // Se carga especificando el id, pero internamente se procesa por lotes
      return context.loaders.userLoader.load(parent.author_id);
    }
  }
};
```

Agrupar los identificadores de autores puede convertir la búsqueda relacionada en una consulta `IN`, pero el trabajo real depende de la función de batching y de la fuente de datos. DataLoader mitiga patrones N+1, pero no es un requisito de GraphQL; según el sistema, pueden convenir más los JOIN, las API masivas u otros diseños.

## 8. Tipos en tiempo de compilación con GraphQL Code Generator

El sistema de tipos de GraphQL (esquema) proporciona enormes ventajas para el desarrollo del frontend. Utilizando herramientas como **GraphQL Code Generator**, se pueden generar automáticamente las definiciones de tipos de TypeScript o Custom Hooks para la obtención de datos (en el caso de React) a partir del esquema.

En las API REST también es posible generar tipos desde Swagger (OpenAPI), pero en el caso de GraphQL, la gran ventaja es que se puede generar la definición de tipos exactamente en la "forma especificada por la consulta" del cliente.

1. Se carga el **archivo de esquema** y la **cadena de consulta escrita por el cliente (archivo .graphql)**.
2. GraphQL Code Gen genera el tipo de TypeScript (Interface) que coincide perfectamente con la respuesta de esa consulta.

```typescript
// Ejemplo de uso de Hooks generados automáticamente (Apollo Client)
import { useGetPostDetailsQuery } from '../generated/graphql';

const PostPage = ({ postId }: { postId: string }) => {
  const { data, loading, error } = useGetPostDetailsQuery({
    variables: { id: postId }
  });

  if (loading) return <p>Cargando...</p>;
  if (error) return <p>Error</p>;

  // ¡El tipo de data se infiere estrictamente tal como se especificó en la consulta!
  // Si post existe, title es string; data o el propio post pueden faltar o ser null.
  // Si intentas acceder a un campo no incluido en la consulta (como email, etc.), resultará en un error de compilación de TS
  return (
    <div>
      <h1>{data?.post?.title}</h1>
      <p>Autor: {data?.post?.author.name}</p>
    </div>
  );
};
```

Los tipos generados ayudan durante la compilación a partir del esquema y las operaciones, pero no validan respuestas en tiempo de ejecución. Los valores anulables, los errores de red o del servidor y los archivos desactualizados pueden seguir causando problemas; generar tipos no elimina casi por completo los fallos de ejecución.

## 9. Estrategias avanzadas de caché: Apollo Client y Relay

GraphQL no exige HTTP; el transporte depende de la implementación del servidor y el cliente. El borrador GraphQL-over-HTTP exige POST y permite opcionalmente otros métodos como GET; GET no debe ejecutar mutations. Un endpoint único y el uso frecuente de POST pueden dificultar la caché HTTP, aunque depende del transporte y el despliegue.

En su lugar, el ecosistema de GraphQL ha evolucionado desarrollando potentes librerías de clientes con **caché del lado del cliente** (caché normalizada). Los más representativos son **Apollo Client** y **Relay**.

### ¿Qué es la Caché Normalizada (Normalized Cache)?

Clientes GraphQL inteligentes como Apollo Client no almacenan la [estructura de árbol](https://kenji.blog/es/p/tree-graph-data-structures-search-dfs-bfs-dijkstra/) del JSON recibido como respuesta tal cual, sino que la guardan como un almacén (store) de registros planos.
Cada objeto se guarda (normaliza) utilizando la combinación de `__typename` (nombre del tipo) e `id` (identificador único) como clave (ej. `Post:1`).

Gracias a este mecanismo, se obtienen increíbles beneficios.
Por ejemplo, supongamos que hay una consulta para la "Lista de publicaciones" y otra para los "Detalles de la publicación".
1. El usuario abre la pantalla de "Detalles de la publicación" y edita el título de la publicación (Mutation).
2. El servidor devuelve una respuesta con el nuevo título (`id` y `title`).
3. Apollo Client actualiza automáticamente los datos de `Post:1` en el almacén.
4. En consecuencia, la información del mismo `Post:1` que se estaba mostrando en la pantalla de "Lista de publicaciones" **también se renderiza automáticamente de nuevo y se sincroniza con el estado más reciente**.

Si una mutation devuelve un objeto modificado identificable, Apollo puede actualizar los campos con el mismo identificador de caché y avisar a las consultas que leen esos datos. La pertenencia y el orden de las listas, así como las eliminaciones, no siempre se actualizan automáticamente; puede hacer falta actualizar la caché o volver a consultar.

### Relay: Fragmentos y dependencias de datos por componente

Los fragments de Relay declaran las dependencias de datos de cada componente, y Relay Compiler genera operaciones y artefactos que los incluyen. Esto facilita seguir dependencias y detectar selecciones sin uso, pero no garantiza que al borrar un componente se eliminen automáticamente todos los campos innecesarios; hay que mantener y validar fragments y operaciones.

## 10. ¿Deberías adoptar GraphQL? (Compensaciones y conclusiones)

Hasta aquí se han descrito los poderosos beneficios de GraphQL, pero de ninguna manera es "una bala de plata que siempre es superior a REST".

**Desventajas de GraphQL / Obstáculos para su adopción**
* **Curva de aprendizaje**: Se requiere un cambio de paradigma tanto en el backend como en el frontend, y hay un muro de aprendizaje importante.
* **Implementación compleja en el backend**: Es imprescindible implementar medidas defensivas del lado del servidor, como el diseño de DataLoader para evitar el problema de N+1, la optimización del rendimiento para consultas complejas (solicitudes recursivas de jerarquía profunda) y la limitación de la tasa de peticiones (rate limit) basada en la complejidad de la consulta (Complexity).
* **Excesivo para APIs simples**: En el caso de aplicaciones a pequeña escala donde los requisitos de obtención y actualización de datos son simples, y la complejidad de la UI es baja, la simplicidad de REST es superior.

### Resumen

La API REST sigue siendo una arquitectura excelente y continuará siendo una opción poderosa para APIs públicas y la comunicación entre servicios ([microservicios](https://kenji.blog/es/p/microservices-architecture-bff-api-gateway/)).

GraphQL puede permitir que el cliente elija campos de respuesta y agrupe datos relacionados en una operación; su ecosistema ofrece generación de tipos y cachés normalizadas. Estas capacidades no reducen automáticamente las solicitudes ni el trabajo del backend, no evitan fallos en tiempo de ejecución ni garantizan la coherencia de todas las vistas: depende del diseño de la API y el cliente.

Evaluar cuidadosamente las habilidades del equipo de desarrollo, la complejidad del producto y su escalabilidad futura para seleccionar la arquitectura de API óptima será, sin duda, una de las decisiones más importantes en el desarrollo de software actual.
