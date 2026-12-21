---
title: "GraphQL vs REST API (Lösung von Overfetching und Typsicherheit)"
description: "Die Grenzen von REST-APIs und das von GraphQL gebotene flexible Data-Fetching sowie die typsichere Frontend-Entwicklung."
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

In der modernen Webentwicklung hat die Wahl der API-Architektur, die Backend und Frontend verbindet, einen enormen Einfluss auf die Leistung der Anwendung, die Entwicklungseffizienz und die Wartbarkeit. Die **REST API**, die sich historisch als Standard etabliert hat, ist aufgrund ihrer einfachen und intuitiven Entwurfsprinzipien weit verbreitet, aber mit der zunehmenden Komplexität und den höheren Anforderungen von Frontends sind verschiedene Herausforderungen offensichtlich geworden. In diesem Artikel werden die Grenzen der REST-API und der innovative Ansatz von **GraphQL**, der zu deren Lösung eingeführt wurde, aus der Perspektive von Architektur, Data-Fetching und Typsicherheit detailliert und gründlich erläutert.

## 1. Architekturprinzipien der REST-API und ihre Grenzen

**REST** (Representational State Transfer) ist ein Architekturstil, der im Jahr 2000 von Roy Fielding vorgeschlagen wurde. Er nutzt die grundlegenden Funktionen des HTTP-Protokolls optimal aus und sorgt für ein ressourcenorientiertes Design.

### Wichtige REST-Entwurfsprinzipien

Beim Entwurf einer REST-API ist es ideal, die folgenden Einschränkungen zu erfüllen (RESTful API).

1. **Client-Server-Trennung** (Client-Server): Die Belange der Benutzeroberfläche und die Belange der Datenspeicherung sind getrennt, sodass sie sich unabhängig voneinander weiterentwickeln können.
2. **Zustandslosigkeit** (Stateless): Der Server speichert den Sitzungsstatus des Clients nicht. Jede Anfrage muss alle Informationen enthalten, die erforderlich sind, um die Verarbeitung unabhängig abzuschließen.
3. **Zwischenspeicherbarkeit** (Cacheable): Um die Netzwerkeffizienz zu erhöhen, müssen Serverantworten explizit angeben, ob sie zwischengespeichert werden können oder nicht.
4. **Einheitliche Schnittstelle** (Uniform Interface): Sie bietet eine durchgängig konsistente Schnittstelle basierend auf Prinzipien wie der Identifikation von Ressourcen (URI), der Manipulation von Ressourcen durch Darstellungen, selbstbeschreibenden Nachrichten und HATEOAS (Hypermedia as the Engine of Application State).
5. **Mehrschichtiges System** (Layered System): Ein Client kann kommunizieren, ohne zu wissen, ob er direkt mit dem Server oder über zwischengeschaltete Proxys oder Load Balancer verbunden ist.

Mit diesen Prinzipien hat REST ein sehr starkes Fundament im Maßstab des Webs geschaffen. Bei den vielfältigen Geräten und komplexen UI-Anforderungen von heute stößt es jedoch auf die im Folgenden beschriebenen Probleme.

REST umfasst außerdem die optionale Einschränkung Code-on-Demand: Ein Server kann die Funktionen eines Clients durch das Senden ausführbaren Codes erweitern.

## 2. Overfetching und Underfetching

Overfetching und Underfetching sind keine zwangsläufigen Eigenschaften von REST. Wie häufig sie auftreten, hängt vom API-Design ab, etwa von den durch Endpunkte gelieferten Darstellungen und davon, wie zugehörige Daten bereitgestellt werden. Auch eine REST-API kann Feldauswahl oder eingebettete verknüpfte Daten anbieten.

### Overfetching

Overfetching ist ein Phänomen, bei dem mehr Daten vom Server gesendet werden, als der Client benötigt.

Angenommen, es gibt einen Bildschirm, der nur den „Namen“ und das „Profilbild“ eines Benutzers in einer Liste anzeigt. Wenn Sie den Endpunkt `/users` in einer REST-API aufrufen, erhalten Sie oft ein JSON-Objekt, das eine große Menge an Daten enthält, die auf diesem Bildschirm überhaupt nicht verwendet werden, wie z. B. [E-Mail-Adresse](https://kenji.blog/de/p/c-language-pointers-memory-management-stack-heap/), Erstellungsdatum und detaillierte Profilinformationen. In Umgebungen mit begrenzter Bandbreite, wie z. B. bei mobilen Verbindungen, ist diese unnötige Datenübertragung eine direkte Ursache für Leistungseinbußen.

### Underfetching und mehrere Anfragen

Underfetching ist hingegen ein Phänomen, bei dem die Antwort von einem einzigen Endpunkt nicht genügend Daten liefert, um die Benutzeroberfläche aufzubauen, wodurch zusätzliche Anfragen erforderlich werden.

Angenommen, Sie müssen den „Text des Artikels“, „Informationen zum Autor“ und eine „Liste der Kommentare zum Artikel“ auf der Detailseite eines bestimmten Blogartikels anzeigen. Bei REST-APIs ist es oft erforderlich, Anfragen an mehrere Endpunkte wie folgt zu senden:

1. Rufen Sie die Artikeldaten mit `/posts/1` ab.
2. Rufen Sie die Autoreninformationen mit `/users/{author_id}` ab, wobei Sie die abgerufene `author_id` verwenden.
3. Senden Sie eine Anfrage an `/posts/1/comments`, um die Kommentare des Artikels abzurufen.

Das obige Beispiel zeigt Underfetching und mehrere Anfragen, ist aber für sich genommen kein N+1-Muster. N+1 bezeichnet üblicherweise einen Vorgang, der eine Liste mit N Einträgen abruft, gefolgt von je einem Abruf zugehöriger Daten für jeden Eintrag.
## 3. Was ist GraphQL? Sein innovativer Ansatz

**GraphQL** ist eine Abfragesprache (Query Language) für APIs und eine serverseitige Laufzeitumgebung zur Ausführung, die 2012 von Facebook (jetzt Meta) entwickelt und 2015 als Open Source veröffentlicht wurde.

### Kernkonzepte von GraphQL

1. **Einziger Endpunkt**: Anstatt wie bei REST mehrere URLs (Endpunkte) für jede Ressource bereitzustellen, verwendet GraphQL normalerweise nur einen einzigen Endpunkt, wie z. B. `/graphql`.
2. **Deklaratives Data-Fetching**: Der Client beschreibt genau als Anfrage (Query), welche Datenstruktur benötigt wird, und fordert diese beim Server an. Der Server gibt ein JSON zurück, das exakt mit der angeforderten Struktur übereinstimmt.
3. **Starke Typisierung (Schema-gesteuert)**: Die API-Spezifikationen werden durch die GraphQL Schema Definition Language (SDL) strikt typisiert und definiert.

Mit GraphQL können Clients die Felder und die Form der Antwort auswählen sowie verknüpfte Daten in einer Operation anfordern. Das kann überflüssige Felder in API-Antworten und zusätzliche Client-Roundtrips für manche Ansichten verringern. Weniger Backend-Arbeit oder Datenbankzugriffe sind dadurch jedoch nicht garantiert: Die Gestaltung von Resolvern und Datenquellen kann weiterhin N+1-Abfragen oder aufwendige Verarbeitung verursachen.
## 4. Vergleich der Architekturen (REST vs. GraphQL)

Das folgende Diagramm zeigt den Unterschied im Request-Flow zwischen REST und GraphQL, wenn der oben erwähnte „Artikel“, „Autor“ und „Kommentare“ abgerufen werden.

```mermaid
sequenceDiagram
    participant C as "Client"
    participant R as "REST API (Multiple Endpoints)"
    participant G as "GraphQL API (Single Endpoint)"
    participant DB as "Database"

    Note over C, R: "Bei REST API"
    C->>R: "GET /posts/1"
    R->>DB: "Fetch Post"
    DB-->>R: "Post Data"
    R-->>C: "Response (Post)"
    C->>R: "GET /users/123 (Author)"
    R->>DB: "Fetch User"
    DB-->>R: "User Data"
    R-->>C: "Response (Author)"
    C->>R: "GET /posts/1/comments"
    R->>DB: "Fetch Comments"
    DB-->>R: "Comments Data"
    R-->>C: "Response (Comments)"

    Note over C, G: "Bei GraphQL"
    C->>G: "POST /graphql (Query for Post, Author, Comments)"
    G->>DB: "Resolve Post"
    G->>DB: "Resolve Author"
    G->>DB: "Resolve Comments"
    DB-->>G: "All Data Aggregated"
    G-->>C: "Response (Exactly Requested Data)"
```

Dieses Diagramm zählt Anfragen vom Client an die API. Eine einzelne GraphQL-Anfrage bedeutet nicht, dass nur ein Resolver oder Datenbankaufruf erfolgt. Je nach Implementierung können mehrere nachgelagerte Aufrufe entstehen, einschließlich N+1-Abfragen, wenn keine Batchverarbeitung oder andere Optimierung eingesetzt wird.
## 5. Schema-gesteuerte Entwicklung und Vergleich von Datenstrukturen

Eines der größten Merkmale von GraphQL ist die **Schema-gesteuerte Entwicklung** (Schema-Driven Development). Frontend- und Backend-Ingenieure vereinbaren und definieren zunächst ein GraphQL-Schema (SDL). Dieses Schema dient als „Vertrag“, sodass beide Seiten parallel entwickeln können.

### Beispiel für eine GraphQL-Schemadefinition (SDL)

```graphql
# type definiert ein Objekt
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

# Einstiegspunkt für Abfragen
type Query {
  post(id: ID!): Post
  user(id: ID!): User
}
```

(`!` zeigt an, dass das Feld erforderlich und nicht-null ist)

### Vergleich von Request und Response

**Bei REST API (Erfordert die Kombination mehrerer JSON-Objekte)**

Antwort von `/posts/1`:
```json
{
  "id": "1",
  "title": "Einführung in GraphQL",
  "content": "GraphQL ist großartig...",
  "author_id": "123"
}
```
Zu diesem Zeitpunkt möchten wir eigentlich nur den Namen des `author` wissen, aber bei REST erhalten wir nur `author_id`. Wir müssen zusätzliche Maßnahmen ergreifen, z. B. separate Benutzerdetails abrufen oder einen speziellen Endpunkt (z. B. `/posts/1?include=author`) bereitstellen, der die Daten auf der Serverseite erzwungenermaßen kombiniert.

**Bei GraphQL**

Vom Client gesendete Abfrage:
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

Antwort vom Server:
```json
{
  "data": {
    "post": {
      "id": "1",
      "title": "Einführung in GraphQL",
      "content": "GraphQL ist großartig...",
      "author": {
        "name": "Taro Yamada"
      },
      "comments": [
        {
          "body": "Das war sehr hilfreich!",
          "author": {
            "name": "Hanako Sato"
          }
        }
      ]
    }
  }
}
```
Auf diese Weise wird ein JSON-Objekt, das exakt der angeforderten Struktur entspricht, in einer einzigen Anfrage zurückgegeben. Unnötige Felder (wie email) sind überhaupt nicht enthalten.

## 6. Implementierung von Resolvern und die Rolle des Backends

Der GraphQL-Server analysiert die Abfragen (Queries) der Clients und sammelt Daten, indem er Funktionen namens **Resolver** (Resolver) ausführt, die jedem Feld im Schema entsprechen.

Schauen wir uns ein Beispiel für die Implementierung eines Resolvers in Node.js (z. B. Apollo Server) an.

```typescript
const resolvers = {
  Query: {
    // Resolver für die post-Abfrage
    post: async (parent, args, context) => {
      return await context.db.Post.findById(args.id);
    },
  },
  Post: {
    // Resolver für das author-Feld des Post-Objekts
    author: async (parent, args, context) => {
      // parent enthält die übergeordneten Post-Daten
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

Bei der GraphQL-Ausführung werden Resolver für ausgewählte Felder aufgerufen, ihre Reihenfolge ist jedoch nicht an die Reihenfolge im Quelltext gebunden. Geschwisterfelder einer Query können parallel laufen; die obersten Mutation-Felder werden seriell ausgeführt.

## 7. Das N+1-Problem im Backend und seine Lösung (DataLoader)

Die zuvor erwähnte Resolver-Implementierung birgt einen gravierenden Leistungsfehler. Dies ist das serverseitige **N+1-Problem**.

Angenommen, Sie führen eine Abfrage aus, um eine Liste von 10 Artikeln und den jeweiligen `author` abzurufen.
1. Die Abfrage zum Abrufen von 10 Artikeln wird einmal ausgeführt (`SELECT * FROM posts LIMIT 10`).
2. Der Resolver `Post.author` wird für jeden Artikel aufgerufen.
3. Infolgedessen wird die Abfrage zum Abrufen des Autors 10 Mal ausgeführt (`SELECT * FROM users WHERE id = ?` × 10).

Wenn es 100 oder 1000 Artikel gibt, entsteht eine enorme Belastung für die Datenbank. Dies wird durch das **DataLoader**-Muster (Bibliothek) gelöst, das von Facebook entwickelt wurde.

### Stapelverarbeitung (Batching) und Caching mit DataLoader



DataLoader übergibt die bis zum Dispatch gesammelten load-Aufrufe an eine Batch-Funktion. Ob diese eine Datenbankabfrage ausführt und welche Daten sie lädt, hängt von ihrer Implementierung ab.

```typescript
import DataLoader from 'dataloader';

// Instanziierung von DataLoader. Definieren der Batch-Funktion.
const userLoader = new DataLoader(async (userIds) => {
  // Ein Array von IDs wie [1, 2, 3] wird übergeben
  // Gebündeltes Abrufen mit einer einzigen IN-Abfrage
  const users = await db.User.find({ id: { $in: userIds } });

  // Es muss ein Array zurückgegeben werden, das der Reihenfolge der userIds entspricht
  const userMap = users.reduce((acc, user) => {
    acc[user.id] = user;
    return acc;
  }, {});
  return userIds.map(id => userMap[id] || null);
});

// Verwendung im Resolver
const resolvers = {
  Post: {
    author: (parent, args, context) => {
      // Lädt durch Angabe der ID, aber im Hintergrund wird es in Stapeln (Batches) verarbeitet
      return context.loaders.userLoader.load(parent.author_id);
    }
  }
};
```

Das Bündeln der Autoren-IDs kann eine einzige `IN`-Abfrage ermöglichen; der tatsächliche Datenbankaufwand hängt jedoch von Batch-Funktion und Datenquelle ab. DataLoader ist eine verbreitete Möglichkeit, N+1-Muster zu mindern, aber keine GraphQL-Anforderung. Joins, Bulk-APIs oder andere Ansätze können je nach System besser passen.

## 8. Typhilfe zur Kompilierzeit mit GraphQL Code Generator

Das Typsystem (Schema) von GraphQL bietet immense Vorteile für die Frontend-Entwicklung. Durch die Verwendung von Tools wie **GraphQL Code Generator** können TypeScript-Typdefinitionen und benutzerdefinierte Hooks (z. B. für React) zum Abrufen von Daten automatisch aus dem Schema generiert werden.

Bei REST-APIs ist es auch möglich, Typen aus Swagger (OpenAPI) zu generieren, aber GraphQL ist weit überlegen, da es Typdefinitionen generieren kann, die exakt der vom Client „in der Abfrage angegebenen Form“ entsprechen.

1. Lesen Sie die **Schemadatei** und den **vom Client geschriebenen Abfrage-String (.graphql-Datei)** ein.
2. Der GraphQL Code Gen generiert TypeScript-Typen (Interfaces), die exakt mit der Antwort für diese Abfrage übereinstimmen.

```typescript
// Anwendungsbeispiel der automatisch generierten Hooks (Apollo Client)
import { useGetPostDetailsQuery } from '../generated/graphql';

const PostPage = ({ postId }: { postId: string }) => {
  const { data, loading, error } = useGetPostDetailsQuery({
    variables: { id: postId }
  });

  if (loading) return <p>Loading...</p>;
  if (error) return <p>Error</p>;

  // Der Typ von data wird streng gemäß den Angaben in der Abfrage abgeleitet!
  // Wenn post vorhanden ist, ist title vom Typ string; data oder post können fehlen/null sein.
  // Der Versuch, auf Felder zuzugreifen, die nicht in der Abfrage enthalten sind (wie email), führt zu einem TS-Kompilierungsfehler
  return (
    <div>
      <h1>{data?.post?.title}</h1>
      <p>Author: {data?.post?.author.name}</p>
    </div>
  );
};
```

Generierte Typen unterstützen die statische Prüfung anhand von Schema und Operationen, validieren Antworten aber nicht zur Laufzeit. Nullable Werte, Netzwerk- oder Serverfehler und veraltete generierte Dateien können weiterhin Probleme verursachen. Codegenerierung allein verhindert Laufzeitfehler daher nicht nahezu vollständig.

## 9. Fortgeschrittene Caching-Strategien: Apollo Client und Relay

GraphQL schreibt HTTP nicht vor; das Transportverhalten hängt von Server und Client ab. Der GraphQL-over-HTTP-Entwurf verlangt POST-Unterstützung und erlaubt andere Methoden wie GET optional; GET darf keine Mutationen ausführen. Ein einzelner Endpunkt und häufige POST-Nutzung können gewöhnliches HTTP-Caching erschweren, abhängig von Transport und Bereitstellung.

Stattdessen haben sich im GraphQL-Ökosystem Client-Bibliotheken entwickelt, die mit starken **clientseitigen Caches** (normalisierten Caches) ausgestattet sind. Prominente Beispiele sind **Apollo Client** und **Relay**.

### Was ist ein normalisierter Cache (Normalized Cache)?

Intelligente GraphQL-Clients wie Apollo Client speichern die als Antwort empfangene [JSON-Baumstruktur](https://kenji.blog/de/p/tree-graph-data-structures-search-dfs-bfs-dijkstra/) nicht unverändert, sondern als Speicher (Store) flacher Datensätze.
Jedes Objekt wird unter einer Kombination aus `__typename` (Typname) und `id` (eindeutiger Identifikator) als Schlüssel gespeichert (normalisiert) (z. B. `Post:1`).

Dieser Mechanismus bringt erstaunliche Vorteile mit sich.
Angenommen, es gibt eine Abfrage für die „Liste von Beiträgen“ und eine Abfrage für die „Beitragsdetails“.
1. Ein Benutzer öffnet den Bildschirm „Beitragsdetails“ und bearbeitet den Titel des Beitrags (Mutation).
2. Der Server sendet eine Antwort mit dem neuen Titel zurück (`id` und `title`).
3. Apollo Client aktualisiert automatisch die Daten von `Post:1` in seinem Speicher.
4. Folglich werden auch die gleichen `Post:1`-Informationen, die auf dem Bildschirm „Liste von Beiträgen“ angezeigt wurden, **automatisch neu gerendert und mit dem aktuellen Status synchronisiert**.

Gibt eine Mutation ein identifizierbares geändertes Objekt zurück, kann Apollo Felder unter derselben Cache-ID aktualisieren und Abfragen benachrichtigen, die diese Daten lesen. Listenmitgliedschaft, Reihenfolge und Löschungen werden dadurch nicht unbedingt automatisch angepasst; ein explizites Cache-Update oder erneutes Abrufen kann nötig sein.

### Relay - Fragmente und Datenabhängigkeiten auf Komponentenebene

Relay-Fragmente deklarieren Datenabhängigkeiten auf Komponentenebene; der Relay Compiler erzeugt Operationen und Artefakte mit diesen Fragmenten. So lassen sich Abhängigkeiten leichter verfolgen und ungenutzte Felder besser erkennen. Es ist jedoch nicht garantiert, dass nach dem Entfernen einer Komponente jedes ungenutzte Feld automatisch verschwindet; Fragmente und Operationen müssen gepflegt und geprüft werden.

## 10. Sollten Sie GraphQL einführen? (Kompromisse und Fazit)

Wir haben bisher die starken Vorteile von GraphQL dargelegt, aber es ist keine „Silberkugel, die immer besser ist als REST“.

**Nachteile von GraphQL / Hürden bei der Einführung**
* **Lernkosten (Learning Curve)**: Es erfordert einen Paradigmenwechsel sowohl im Backend als auch im Frontend, was mit einer gewissen Einarbeitungszeit verbunden ist.
* **Komplexe Backend-Implementierung**: Defensive serverseitige Implementierungen sind unerlässlich, wie z. B. die DataLoader-Architektur zur Vermeidung des N+1-Problems, Leistungsoptimierung für komplexe Abfragen (rekursive, tief verschachtelte Anfragen) und Ratenbegrenzung (Rate Limiting) basierend auf der Komplexität (Complexity) von Abfragen.
* **Übertrieben für einfache APIs**: Bei kleinen Anwendungen mit einfachen Anforderungen an die Datenaktualisierung und -abfrage und geringer UI-Komplexität überwiegt die Einfachheit von REST.

### Fazit

Die REST-API ist nach wie vor eine hervorragende Architektur und bleibt eine starke Option für öffentliche APIs und die Kommunikation zwischen Diensten ([Microservices](https://kenji.blog/de/p/microservices-architecture-bff-api-gateway/)).

GraphQL kann Clients die Auswahl von Antwortfeldern und das Bündeln verwandter Daten in einer Operation ermöglichen; außerdem bietet das Ökosystem Codegenerierung und normalisierte Caches. Netzwerk- oder Backend-Aufwand, Laufzeitfehler und die Konsistenz aller Ansichten verbessern sich dadurch nicht automatisch, sondern hängen vom API- und Client-Design ab.

Eine sorgfältige Bewertung der Fähigkeiten des Entwicklungsteams, der Komplexität des Produkts und der zukünftigen Skalierbarkeit zur Auswahl der optimalen API-Architektur ist eine der wichtigsten Entscheidungen in der modernen Softwareentwicklung.
