---
title: "GraphQL vs REST API (Élimination de la sur-récupération et sécurité du typage)"
description: "Les limites des API REST et le développement front-end flexible et au typage sûr apporté par GraphQL."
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

Dans le développement web moderne, le choix de l'architecture API qui relie le back-end au front-end a un impact considérable sur les performances de l'application, l'efficacité du développement et la maintenabilité. L'**API REST**, historiquement adoptée comme norme, s'est largement répandue grâce à ses principes de conception simples et intuitifs. Cependant, avec la sophistication et la complexification du front-end, divers problèmes ont fait surface. Cet article explique en détail et de manière exhaustive les limites rencontrées par l'API REST et l'approche innovante de **GraphQL**, apparu pour les résoudre, du point de vue de l'architecture, de la récupération de données et de la sécurité du typage.

## 1. Principes du style d'architecture de l'API REST et ses limites

**REST** (Representational State Transfer) est un style d'architecture proposé par Roy Fielding en 2000. Il tire pleinement parti des fonctionnalités de base du protocole HTTP et adopte une conception orientée ressources.

### Principaux principes de conception de REST

Lors de la conception d'une API REST, il est idéal de satisfaire aux contraintes suivantes (API RESTful).

1. **Séparation Client-Serveur** (Client-Server) : Sépare les préoccupations liées à l'interface utilisateur de celles liées au stockage des données, permettant à chacun d'évoluer indépendamment.
2. **Sans état** (Stateless) : Le serveur ne conserve pas l'état de la session du client, et chaque requête doit contenir toutes les informations nécessaires pour accomplir son traitement indépendamment.
3. **Mise en cache** (Cacheable) : Pour améliorer l'efficacité du réseau, les réponses du serveur doivent indiquer explicitement si elles peuvent être mises en cache ou non.
4. **Interface uniforme** (Uniform Interface) : Fournit une interface globalement cohérente basée sur des principes tels que l'identification des ressources (URI), la manipulation des ressources via des représentations, des messages auto-descriptifs et HATEOAS (Hypermedia as the Engine of Application State).
5. **Système en couches** (Layered System) : Le client peut communiquer sans se soucier s'il est connecté directement au serveur ou via des proxys ou des équilibreurs de charge intermédiaires.

Grâce à ces principes, REST a construit une base extrêmement solide à l'échelle du Web. Cependant, avec la diversité des appareils modernes et les exigences complexes des interfaces utilisateur, il est confronté aux défis décrits ci-dessous.

REST comporte aussi la contrainte facultative Code-on-Demand : le serveur peut étendre les fonctions du client en lui envoyant du code exécutable.

## 2. Le problème de sur-récupération et sous-récupération

Le sur-fetching et le sous-fetching ne sont pas des conséquences inévitables de REST : leur fréquence dépend de la conception de l’API, notamment des représentations renvoyées par les points de terminaison et de la manière dont les données liées sont exposées. Une API REST peut aussi proposer une sélection de champs ou intégrer des données associées.

### Sur-récupération (Overfetching)

La sur-récupération est le phénomène où le serveur envoie plus de données que ce dont le client a besoin.

Par exemple, supposons qu'il y ait un écran affichant une liste avec seulement le "nom" et "l'image de profil" de l'utilisateur. Lorsqu'on interroge le point de terminaison `/users` avec une API REST, on reçoit souvent un JSON contenant une grande quantité de données qui ne seront pas du tout utilisées sur cet écran, telles que l'[adresse e-mail](https://kenji.blog/fr/p/c-language-pointers-memory-management-stack-heap/), la date de création et les informations détaillées du profil. Dans des environnements où la bande passante est limitée, comme les réseaux mobiles, ce transfert de données inutile est une cause directe de baisse de performances.

### Sous-récupération (Underfetching) et requêtes multiples

D'autre part, la sous-récupération est le phénomène où la réponse d'un seul point de terminaison ne fournit pas suffisamment de données pour construire l'interface utilisateur, nécessitant ainsi des requêtes supplémentaires.

Par exemple, supposons que sur la page de détails d'un article de blog, vous deviez afficher "le corps de l'article", "les informations de l'auteur" et "la liste des commentaires sur l'article". Avec une API REST, il est souvent nécessaire d'envoyer des requêtes à plusieurs points de terminaison comme suit.

1. Récupérer les données de l'article via `/posts/1`
2. Utiliser le `author_id` récupéré pour obtenir les informations de l'auteur via `/users/{author_id}`
3. Envoyer une requête à `/posts/1/comments` pour obtenir les commentaires de l'article

L’exemple ci-dessus illustre le sous-fetching et plusieurs requêtes ; il ne constitue pas à lui seul un schéma N+1. N+1 désigne généralement une opération qui récupère une liste de N éléments, puis effectue une requête de données associées pour chacun d’eux.
## 3. Qu'est-ce que GraphQL ? Son approche innovante

**GraphQL** est un langage de requête pour les API développé par Facebook (aujourd'hui Meta) en 2012 et rendu open source en 2015, ainsi qu'un environnement d'exécution côté serveur pour l'exécuter.

### Concepts de base de GraphQL

1. **Point de terminaison unique** : Au lieu de fournir plusieurs URL (points de terminaison) par ressource comme dans REST, GraphQL utilise généralement un seul point de terminaison, `/graphql`.
2. **Récupération déclarative des données** : En cas d’exécution réussie, l’objet `data` suit la forme de la requête sélectionnée ; la nullabilité du schéma et les erreurs peuvent toutefois produire des valeurs null ou des données partielles accompagnées de `errors`.
3. **Typage fort (piloté par le schéma)** : Les spécifications de l'API sont strictement typées et définies par le GraphQL Schema Definition Language (SDL).

GraphQL permet au client de choisir les champs et la forme de la réponse, ainsi que de demander des données liées dans une seule opération. Cela peut réduire les champs superflus dans les réponses de l’API et les allers-retours supplémentaires du client pour certains écrans. Cela ne garantit toutefois pas une baisse du travail côté serveur ni du nombre d’accès à la base de données : la conception des résolveurs et des sources de données peut encore entraîner des requêtes N+1 ou un traitement coûteux.

## 4. Comparaison d'architecture (REST vs GraphQL)

Le schéma suivant illustre la différence de flux de requêtes entre REST et GraphQL lors de la récupération de "l'article", "l'auteur" et "les commentaires" mentionnés précédemment.

```mermaid
sequenceDiagram
    participant C as "Client"
    participant R as "API REST (Points de terminaison multiples)"
    participant G as "API GraphQL (Point de terminaison unique)"
    participant DB as "Base de données"

    Note over C, R: "Cas de l'API REST"
    C->>R: "GET /posts/1"
    R->>DB: "Récupérer l'article"
    DB-->>R: "Données de l'article"
    R-->>C: "Réponse (Article)"
    C->>R: "GET /users/123 (Auteur)"
    R->>DB: "Récupérer l'utilisateur"
    DB-->>R: "Données de l'utilisateur"
    R-->>C: "Réponse (Auteur)"
    C->>R: "GET /posts/1/comments"
    R->>DB: "Récupérer les commentaires"
    DB-->>R: "Données des commentaires"
    R-->>C: "Réponse (Commentaires)"

    Note over C, G: "Cas de GraphQL"
    C->>G: "POST /graphql (Requête pour Article, Auteur, Commentaires)"
    G->>DB: "Résoudre l'article"
    G->>DB: "Résoudre l'auteur"
    G->>DB: "Résoudre les commentaires"
    DB-->>G: "Toutes les données agrégées"
    G-->>C: "Réponse (Exactement les données demandées)"
```

Ce schéma compte les requêtes du client vers l’API. Une seule requête GraphQL ne signifie pas un seul appel de résolveur ni une seule requête à la base de données. Selon l’implémentation, plusieurs appels en aval peuvent être déclenchés, y compris des requêtes N+1 en l’absence de regroupement ou d’une autre optimisation.
## 5. Comparaison du développement piloté par le schéma et de la structure des données

L'une des plus grandes caractéristiques de GraphQL est le **développement piloté par le schéma** (Schema-Driven Development). Les ingénieurs front-end et back-end se mettent d'abord d'accord sur et définissent le schéma GraphQL (SDL). Ce schéma devient un "contrat", permettant aux deux parties de procéder au développement en parallèle.

### Exemple de définition de schéma GraphQL (SDL)

```graphql
# type définit un objet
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

# Point d'entrée des requêtes
type Query {
  post(id: ID!): Post
  user(id: ID!): User
}
```

(`!` indique qu'il est obligatoire / non-null)

### Comparaison des requêtes et réponses

**Dans le cas de l'API REST (nécessite de combiner plusieurs JSON)**

Réponse de `/posts/1` :
```json
{
  "id": "1",
  "title": "Introduction à GraphQL",
  "content": "GraphQL est formidable...",
  "author_id": "123"
}
```
Dans cet exemple, la réponse de `/posts/1` ne contient que `author_id`. Si le client a seulement besoin du nom de `author`, il doit récupérer les détails de l’utilisateur séparément ou utiliser un point de terminaison dédié qui regroupe les données associées côté serveur (par exemple : `/posts/1?include=author`).

**Dans le cas de GraphQL**

Requête envoyée par le client :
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

En cas de succès, `data` suit les champs sélectionnés et n’inclut pas les champs non demandés. La nullabilité et les erreurs d’exécution peuvent néanmoins modifier les valeurs ou la réponse entière.

## 6. Implémentation des résolveurs et rôle du back-end

Le serveur GraphQL analyse la requête du client et exécute des fonctions appelées **résolveurs** (Resolver) correspondant à chaque champ du schéma pour collecter les données.

Voyons un exemple d'implémentation de résolveur en Node.js (avec Apollo Server, etc.).

```typescript
const resolvers = {
  Query: {
    // Résolveur pour la requête post
    post: async (parent, args, context) => {
      return await context.db.Post.findById(args.id);
    },
  },
  Post: {
    // Résolveur du champ author de l'objet Post
    author: async (parent, args, context) => {
      // parent contient les données Post parentes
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

L’exécution de GraphQL appelle les résolveurs des champs sélectionnés, sans imposer l’ordre du texte source. Les champs frères d’une query peuvent être exécutés en parallèle, tandis que les champs de premier niveau d’une mutation sont exécutés en série.

## 7. Le problème N+1 du back-end et sa solution (DataLoader)

L'implémentation des résolveurs vue précédemment cache un grave défaut de performance. C'est le **problème N+1** côté back-end.

Par exemple, supposons que l'on exécute une requête pour obtenir une liste de 10 articles et récupérer le `author` pour chacun d'eux.
1. La requête pour obtenir 10 articles est exécutée une fois (`SELECT * FROM posts LIMIT 10`)
2. Le résolveur `Post.author` est appelé pour chaque article.
3. En conséquence, la requête pour récupérer l'auteur est exécutée 10 fois (`SELECT * FROM users WHERE id = ?` × 10)

Si on a 100 ou 1000 éléments, cela met une charge énorme sur la base de données. Ce qui résout ce problème est le modèle (bibliothèque) **DataLoader** développé par Facebook.

### Traitement par lots et mise en cache avec DataLoader



DataLoader transmet à une fonction de regroupement les appels load réunis avant le dispatch. Le fait qu’elle exécute une seule requête en base et les données récupérées dépendent de son implémentation.

```typescript
import DataLoader from 'dataloader';

// Instanciation de DataLoader. Définition de la fonction de lot.
const userLoader = new DataLoader(async (userIds) => {
  // Un tableau d'identifiants comme [1, 2, 3] est passé
  // Récupérer tout en une fois avec une seule requête IN
  const users = await db.User.find({ id: { $in: userIds } });

  // Il est nécessaire de renvoyer un tableau correspondant à l'ordre de userIds
  const userMap = users.reduce((acc, user) => {
    acc[user.id] = user;
    return acc;
  }, {});
  return userIds.map(id => userMap[id] || null);
});

// Utilisation dans un résolveur
const resolvers = {
  Post: {
    author: (parent, args, context) => {
      // Le charger en spécifiant l'id, mais il sera traité par lots en arrière-plan
      return context.loaders.userLoader.load(parent.author_id);
    }
  }
};
```

Regrouper les identifiants des auteurs peut ramener la recherche associée à une requête `IN`, mais le travail réel dépend de la fonction de regroupement et de la source de données. DataLoader atténue couramment les schémas N+1 sans être une exigence GraphQL ; des jointures, des API groupées ou d’autres conceptions peuvent mieux convenir. DataLoader mémorisant les valeurs dans une instance, les loaders sont généralement créés pour chaque requête. Ne partagez pas une instance entre utilisateurs ou requêtes lorsque les données sont propres à l’utilisateur.

## 8. Vérification des types à la compilation avec GraphQL Code Generator

Les plugins ou presets configurés de Codegen lisent le schéma et les documents d’opération afin de générer les types TypeScript des opérations. Des hooks React peuvent aussi être générés, mais cela nécessite un plugin ou preset client compatible.

Les outils OpenAPI peuvent aussi générer des types client pour REST. GraphQL Codegen peut déduire les types de résultat des opérations à partir du schéma et des champs sélectionnés, ce qui peut fournir des types plus précis champ par champ. Cela dépend de l’exactitude du schéma et de la configuration, pas de GraphQL seul.

1. Charger le **fichier de schéma** et la **chaîne de requête écrite par le client (fichier .graphql)**.
2. Le type généré reflète les champs sélectionnés et leur nullabilité dans le schéma.

```typescript
  // Exemple supposant une configuration Codegen avec le plugin typescript-react-apollo
import { useGetPostDetailsQuery } from '../generated/graphql';

const PostPage = ({ postId }: { postId: string }) => {
  const { data, loading, error } = useGetPostDetailsQuery({
    variables: { id: postId }
  });

  if (loading) return <p>Chargement...</p>;
  if (error) return <p>Erreur</p>;

  // Le type de data est inféré de manière stricte comme spécifié dans la requête !
  // Si post existe, title est de type string ; data ou post peut être absent ou null.
  // Si on essaie d'accéder à un champ non inclus dans la requête (comme email), cela produira une erreur de compilation TS
  return (
    <div>
      <h1>{data?.post?.title}</h1>
      <p>Auteur : {data?.post?.author.name}</p>
    </div>
  );
};
```

Les types générés aident à la compilation à partir du schéma et des opérations, mais ne valident pas les réponses à l’exécution. Les valeurs nullables, les erreurs réseau ou serveur et les fichiers générés désynchronisés peuvent encore poser problème ; la génération de types ne permet donc pas d’éviter presque toutes les erreurs d’exécution.
## 9. Stratégies de cache avancées : Apollo Client et Relay

GraphQL n’impose pas HTTP ; le transport dépend du serveur et du client. Le projet GraphQL-over-HTTP exige POST et autorise éventuellement d’autres méthodes telles que GET ; GET ne doit pas exécuter de mutation. Un point de terminaison unique et l’usage fréquent de POST peuvent compliquer le cache HTTP habituel, selon le transport et le déploiement.

À la place, l'écosystème GraphQL a vu l'évolution de bibliothèques clientes dotées d'un **cache côté client** puissant (cache normalisé). Les plus représentatives sont **Apollo Client** et **Relay**.

### Qu'est-ce que le cache normalisé (Normalized Cache) ?

Les clients GraphQL intelligents comme Apollo Client ne sauvegardent pas l'[arborescence JSON](https://kenji.blog/fr/p/tree-graph-data-structures-search-dfs-bfs-dijkstra/) reçue en réponse telle quelle, mais la sauvegardent en tant que magasin d'enregistrements plats.
Par défaut, Apollo Client construit l’identifiant de cache d’un objet à partir de `__typename` et de son champ `id` ou `_id` (par exemple, `Post:1`). La configuration `keyFields` propre à un type peut modifier cette identification.

Ce mécanisme offre des avantages étonnants.
Par exemple, supposons qu'il y ait une requête "liste des articles" et une requête "détails de l'article".
1. L'utilisateur ouvre l'écran "détails de l'article" et modifie le titre de l'article (Mutation).
2. Le serveur renvoie une réponse avec le nouveau titre (`id` et `title`).
3. Apollo Client met à jour automatiquement les données de `Post:1` dans le magasin.
4. Ainsi, les informations du même `Post:1` affiché sur l'écran "liste des articles" **sont automatiquement re-rendues et synchronisées avec le dernier état**.

Lorsqu’une mutation renvoie un objet modifié identifiable, Apollo peut mettre à jour les champs associés au même identifiant de cache et notifier les requêtes qui lisent ces données. Les listes, leur ordre et les suppressions ne sont toutefois pas nécessairement mis à jour automatiquement ; une mise à jour explicite ou une nouvelle requête peut être nécessaire.

### Relay - Fragments et dépendances de données par composant

Les fragments Relay déclarent les dépendances de données de chaque composant, et le Relay Compiler génère des opérations et artefacts qui les incluent. Cela facilite le suivi des dépendances et le repérage des sélections inutilisées, sans garantir que tout champ inutile soit automatiquement supprimé après la suppression d’un composant ; les fragments et opérations doivent être entretenus et vérifiés.

## 10. Faut-il adopter GraphQL ? (Compromis et conclusion)

Bien que nous ayons décrit les puissants avantages de GraphQL jusqu'à présent, il ne s'agit en aucun cas d'une "balle d'argent toujours supérieure à REST".

**Inconvénients / Obstacles à l'adoption de GraphQL**
* **Coût d'apprentissage** : Un changement de paradigme est requis pour le back-end et le front-end, impliquant une courbe d'apprentissage.
* **Implémentation complexe du back-end** : Des implémentations défensives côté serveur sont indispensables, telles que la conception de DataLoader pour éviter le problème N+1, le réglage des performances pour les requêtes complexes (requêtes récursives et hiérarchiques profondes), ou la limitation de taux basée sur la complexité des requêtes (Complexity).
* **Excessif pour des API simples** : Pour les applications à petite échelle avec des exigences simples de mise à jour et de récupération de données, et une faible complexité d'interface utilisateur, la simplicité de REST l'emporte.

### Résumé

L'API REST reste une excellente architecture et continue d'être un choix solide pour les API publiques ou les communications entre services ([microservices](https://kenji.blog/fr/p/microservices-architecture-bff-api-gateway/)).

GraphQL peut permettre au client de choisir les champs de réponse et de regrouper des données liées dans une opération ; son écosystème propose aussi la génération de types et des caches normalisés. Ces fonctions ne réduisent pas automatiquement les requêtes ou le travail serveur, n’empêchent pas les erreurs d’exécution et ne garantissent pas la cohérence de toutes les vues : cela dépend de la conception de l’API et du client.

L'évaluation prudente des compétences de l'équipe de développement, de la complexité du produit et de l'évolutivité future pour sélectionner l'architecture d'API optimale restera l'une des décisions les plus critiques dans le développement logiciel moderne.
