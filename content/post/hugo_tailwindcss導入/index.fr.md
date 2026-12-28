---
Hugo est un générateur de site statique écrit en Go ; Tailwind CSS compose les styles avec des classes utilitaires. Ensemble, ils peuvent générer les styles au moment du build. La durée dépend des pages, templates, images, dépendances et de l’environnement.
slug: 'hugo-tailwind-css-customization-guide'
date: '2026-09-13T03:00:00+09:00'
image: 'img/eyecatch.jpg'
math: true
mermaid: true
categories: ["web", "design", "hugo"]
tags: ["Hugo", "Tailwind CSS", "CSS", "Frontend"]
---

# Introduction : La puissante synergie entre le générateur de site statique Hugo et Tailwind CSS

Hugo est un générateur de site statique écrit en Go ; Tailwind CSS compose les styles avec des classes utilitaires. Ensemble, ils peuvent générer les styles au moment du build. La durée dépend des pages, templates, images, dépendances et de l’environnement.

Hugo est écrit en [Go](https://kenji.blog/fr/p/programming-languages-history-paradigm-evolution/) et peut compiler rapidement de grands sites. La durée réelle dépend toutefois de la structure du site et de l’environnement de build ; le nombre de pages ne suffit pas à garantir une compilation en quelques secondes ou millisecondes. Tailwind CSS permet d’écrire directement dans le HTML des classes utilitaires comme `flex`, `text-center` et `mt-4`, ce qui peut réduire les allers-retours entre fichiers CSS et HTML et faciliter les itérations de conception.

Cet article explique de manière approfondie et détaillée comment intégrer Tailwind CSS à un thème Hugo, et comment construire un pipeline d'assets avancé (Hugo Pipes) en utilisant PostCSS, depuis les bases de l'architecture jusqu'à l'optimisation mathématique des performances.

---
## 1. L'évolution du CSS "utility-first" et l'approche orientée composants

Avant de passer aux instructions d'intégration de Tailwind CSS, il est très utile de comprendre pourquoi nous devrions utiliser Tailwind CSS, ainsi que l'histoire et l'évolution de la philosophie de conception CSS qui se cache derrière.

### Les limites de la conception CSS traditionnelle (BEM et OOCSS)
Autrefois dans le développement Web, l'utilisation de noms de classes sémantiques était considérée comme la meilleure pratique. Par exemple, pour créer un composant de carte, le code HTML et le CSS étaient séparés comme suit :

```html
<div class="card">
  <img class="card__image" src="image.jpg" alt="thumbnail">
  <div class="card__content">
    <h2 class="card__title">Titre</h2>
    <p class="card__description">La description va ici.</p>
  </div>
</div>
```

```css
.card {
  border-radius: 8px;
  box-shadow: 0 4px 6px rgba(0,0,0,0.1);
  background-color: #ffffff;
  overflow: hidden;
}
.card__title {
  font-size: 1.5rem;
  font-weight: bold;
  color: #333333;
}
/* La suite contient d'autres styles détaillés */
```

Une conception basée sur BEM (Block Element Modifier) comme celle-ci fonctionne bien lorsque le projet est de petite taille, mais a tendance à causer les problèmes suivants :

1. **Épuisement et fatigue liés au nommage** : À chaque fois que vous créez un composant similaire, vous devez penser à un nouveau nom de classe (ex. `card-news`, `card-featured`, etc.).
2. **Gonflement du CSS** : Le nombre de lignes de CSS augmente à chaque ajout de fonctionnalité. Le CSS existant est rarement supprimé par peur de ne pas savoir "où il est utilisé", ce qui conduit à l'accumulation de code mort.
3. **Changement de fichier** : séparer HTML et CSS peut obliger à passer d’un fichier à l’autre pendant l’édition. L’impact dépend du projet et du flux de travail.
### Le changement de paradigme avec Tailwind CSS
Tailwind CSS résout ces problèmes en utilisant l'approche de la "combinaison de classes utilitaires". Le composant de carte ci-dessus ressemblerait à ceci si vous utilisiez Tailwind CSS :

```html
<div class="rounded-lg shadow-md bg-white overflow-hidden">
  <img class="w-full h-48 object-cover" src="image.jpg" alt="thumbnail">
  <div class="p-6">
    <h2 class="text-2xl font-bold text-gray-800">Titre</h2>
    <p class="mt-2 text-gray-600">La description va ici.</p>
  </div>
</div>
```

Tailwind v4 analyse les sources déclarées et génère le CSS des classes détectées. Les classes assemblées dynamiquement à partir de fragments de texte peuvent ne pas être détectées.

---

## 2. L'architecture de Hugo Pipes et PostCSS

Hugo Pipes peut exécuter des modules PostCSS avec `resources.PostCSS` et intégrer le résultat à sa chaîne de ressources. Dans Tailwind CSS v4, le module PostCSS se trouve dans le paquet séparé `@tailwindcss/postcss`. Tailwind détecte les classes candidates dans les sources déclarées et génère les règles utilitaires correspondantes. La version 4 gère également les imports et les préfixes de navigateurs.

```mermaid
flowchart TD
    A["CSS source"] --> B["PostCSS parser"]
    B --> C["@tailwindcss/postcss v4"]
    C --> D["Scan registered sources"]
    D --> E["Generate utility CSS"]
    E --> F["Import handling and vendor prefixes"]
    F --> G["Compiled CSS"]
```

## 3. Configuration de l'environnement et prérequis

### Prérequis

Cette chaîne PostCSS nécessite une édition standard récente de Hugo, Node.js (LTS recommandé) et npm. Hugo Extended n’est pas requis pour PostCSS. Si vous utilisez Sass/SCSS, vérifiez les exigences de votre version de Hugo.

### Paquets npm

À la racine du projet (à côté de `hugo.toml`), initialisez npm et installez le module PostCSS de Tailwind v4 ainsi que la CLI appelée par Hugo comme dépendances de développement.

Tailwind CSS v4 utilise des fonctionnalités CSS récentes. Vérifiez les navigateurs pris en charge avant de l’adopter.

```bash
hugo version
node -v
npm -v
npm init -y
npm install -D tailwindcss @tailwindcss/postcss postcss postcss-cli
```

## 4. Création des fichiers de configuration (PostCSS & Tailwind CSS)

### Configuration PostCSS et CSS

Tailwind v4 ne charge pas automatiquement `tailwind.config.js`. Cet exemple déclare les fichiers Markdown, les layouts et les templates du thème Hugo avec des directives CSS `@source`. Les chemins sont relatifs au fichier CSS. Les classes assemblées dynamiquement à partir de fragments de texte peuvent ne pas être détectées ; utilisez des noms complets ou déclarez explicitement leur source.

**File: `assets/css/main.css`**

```css
@import "tailwindcss" source(none);

/* Paths are relative to assets/css/main.css. */
@source "../../content";
@source "../../layouts";
@source "../../themes";
@source "../../assets";

@layer components {
  .btn-primary {
    @apply rounded bg-blue-600 px-4 py-2 font-bold text-white transition-colors hover:bg-blue-700;
  }
}
```

**File: `postcss.config.js`**

```javascript
module.exports = {
  plugins: {
    "@tailwindcss/postcss": {},
  },
};
```

## 5. Construction du pipeline d'assets CSS dans Hugo

Une fois la configuration terminée, nous allons enfin intégrer Tailwind CSS dans le thème Hugo.

### 5-1. Création du fichier CSS point d'entrée

Créez un fichier CSS qui servira de point d'entrée dans le répertoire `assets/css/` (créez-le s'il n'existe pas). Nous le nommerons `main.css`.

**Chemin du fichier : `assets/css/main.css`**

```css
@import "tailwindcss" source(none);

/* Paths are relative to assets/css/main.css. */
@source "../../content";
@source "../../layouts";
@source "../../themes";
@source "../../assets";

@layer components {
  .btn-primary {
    @apply rounded bg-blue-600 px-4 py-2 font-bold text-white transition-colors hover:bg-blue-700;
  }
}
```

### 5-2. Modification du fichier de disposition (head.html)

Ensuite, nous allons écrire le pipeline pour charger le fichier CSS ci-dessus depuis un modèle Hugo et le traiter avec PostCSS. Généralement, vous modifierez le modèle partiel qui définit la balise `<head>` (par exemple, `layouts/partials/head.html`).

**Chemin du fichier : `layouts/partials/head.html`**

```go-html-template
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>{{ .Title }} | {{ .Site.Title }}</title>

  <!-- Récupère assets/css/main.css -->
  {{ $css := resources.Get "css/main.css" }}

  <!-- Process CSS with PostCSS -->
  {{ $css = $css | resources.PostCSS }}

  <!-- Pipeline d'optimisation des assets pour l'environnement de production -->
  {{ if hugo.IsProduction }}
    <!-- 1. Minification (compression) -->
    {{ $css = $css | minify }}
    <!-- 2. Fingerprint (ajout de hachage pour le contournement du cache) -->
    {{ $css = $css | fingerprint "sha512" }}
    <!-- 3. Sortie de la balise avec SRI (Subresource Integrity) -->
    <link rel="stylesheet" href="{{ $css.RelPermalink }}" integrity="{{ $css.Data.Integrity }}" crossorigin="anonymous">
  {{ else }}
    <!-- Dans l'environnement de développement, sortie sans compression (priorité à la vitesse de build) -->
    <link rel="stylesheet" href="{{ $css.RelPermalink }}">
  {{ end }}
</head>
```

#### Explication du pipeline et diagramme Mermaid

Illustrons la série d'étapes de traitement que le code modèle [Go](https://kenji.blog/fr/p/programming-languages-history-paradigm-evolution/) ci-dessus effectue sur le fichier CSS.

```mermaid
flowchart TD
    A["assets/css/main.css"] --> B["Hugo resources.PostCSS"]
    B --> C["Tailwind CSS v4 plugin"]
    C --> D["Scan registered sources"]
    D --> E["Generate utility CSS"]
    E --> F["Minify and fingerprint in production"]
```

1. **`resources.Get`** : Recherche le fichier spécifié dans le répertoire `assets` et le charge en tant qu'objet ressource en mémoire.
2. **`resources.PostCSS`** : Hugo lit la configuration PostCSS du projet et utilise `@tailwindcss/postcss` pour analyser les sources et générer le CSS. Tailwind v4 gère les imports et les préfixes ; Autoprefixer n’est pas nécessaire séparément.
3. **`minify`** : Supprime les espaces blancs et les commentaires inutiles pour minimiser la taille du fichier lors de la compilation pour l'environnement de production (ex. `hugo --environment production`).
4. **`fingerprint`** : Calcule un hachage SHA basé sur le contenu du fichier et l'ajoute au nom du fichier (ex. `main.ab12cd...css`). Cela permet de réaliser un "cache busting" (contournement du cache), s'assurant que le nouveau fichier est chargé lors d'une mise à jour du CSS, tout en utilisant le puissant cache du navigateur.
5. **`integrity`** : Utilise la valeur de hachage calculée par le Fingerprint pour générer un attribut SRI afin de prévenir toute falsification depuis un CDN ou autre.

---
## 6. Analyse mathématique des performances dans l'optimisation CSS

Tailwind génère du CSS à partir des classes détectées, mais il n’existe ni pourcentage de réduction ni taille de sortie universels. Le résultat dépend du thème, du CSS personnalisé, des extensions, des sources analysées et des classes utilisées.

À titre de modèle simplifié, la taille transférée après compression peut s’écrire ainsi. Mesurez le taux de compression avec le CSS et la configuration serveur réels.

$$ S_{wire} \approx S_{css} \times (1 - R_{compress}) $$

Le First Contentful Paint (FCP) dépend du chemin critique : livraison du HTML et du CSS bloquant le rendu, analyse CSS et affichage. HTTP/2 ou HTTP/3, réutilisation des connexions, cache, chargement des feuilles de style et appareils comptent aussi ; une simple somme de RTT n’est donc pas un modèle général précis. Réduire le CSS peut aider le FCP si son transfert constitue un vrai goulot d’étranglement. Mesurez la taille CSS et les Core Web Vitals sur le site publié.

## 7. Démarrage du serveur de développement et vérification du Hot Reload

Une fois toute la configuration terminée, démarrez le serveur de développement Hugo pour vérifier que Tailwind CSS fonctionne correctement.

```bash
hugo server -D
```

Accédez à `http://localhost:1313/` dans votre navigateur et vérifiez que le site s'affiche.
Ouvrez un fichier de contenu Markdown ou un modèle Hugo (les fichiers sous `layouts/`) et essayez d'ajouter une classe.

```html
<!-- Exemple d'application de classes Tailwind pour un test -->
<div class="bg-gradient-to-r from-blue-500 to-purple-600 text-white p-8 rounded-xl shadow-2xl text-center transform transition duration-500 hover:scale-105">
  <h1 class="text-4xl font-extrabold tracking-tight">Tailwind CSS + Hugo est génial !</h1>
  <p class="mt-4 text-lg font-medium">Vérifiez que le rechargement à chaud (hot reload) s'applique instantanément.</p>
</div>
```

Après l’enregistrement, Hugo et PostCSS peuvent détecter les changements, régénérer le CSS et avertir le navigateur via le serveur de développement. La durée dépend des fichiers surveillés, des plugins et de l’environnement ; une mise à jour instantanée ou en quelques millisecondes n’est pas garantie.

### Dépannage : Si les styles ne s'appliquent pas

Si les modifications ne s'appliquent pas, vérifiez les points suivants :

1. **Détection des sources Tailwind v4** : vérifiez les chemins `@source` relatifs à `assets/css/main.css`, le chemin du thème et la présence des noms complets de classes dans les fichiers analysés.
2. **Erreurs PostCSS** : vérifiez que `postcss-cli` et `@tailwindcss/postcss` sont installés et que `postcss.config.js` à la racine est valide.
3. **Effacer le cache Hugo**
   Dans de rares cas, l'ancien CSS peut persister à cause du cache de Hugo. Arrêtez le serveur, démarrez-le avec `hugo server --ignoreCache`, ou essayez de supprimer le répertoire temporaire du système d'exploitation (comme `/tmp/hugo_cache/`).

---

## 8. Build pour l'environnement de production et améliorations avancées

Pour compiler le CSS de production, exécutez `hugo --minify --environment production`. Hugo n’a pas besoin de `NODE_ENV` pour choisir son environnement de production.

### Mettre en forme Markdown avec Typography

Le module Typography peut appliquer des styles par défaut aux titres, paragraphes et autres éléments HTML générés depuis Markdown. Tailwind v4 charge le module avec la directive CSS `@plugin`.

1. Installez-le
   ```bash
   npm install -D @tailwindcss/typography
   ```
2. Ajoutez-le à `assets/css/main.css`
   ```css
   @plugin "@tailwindcss/typography";
   ```
3. Appliquez-le dans un template
   ```go-html-template
   <article class="prose prose-lg prose-blue mx-auto mt-10">
     {{ .Content }}
   </article>
   ```

La classe `prose` met en forme les éléments HTML issus de Markdown. Ajustez le résultat selon le plugin et le thème utilisés.

## 9. Conclusion : La réalisation d'un écosystème front-end hautement maintenable

Tailwind CSS v4 peut générer le CSS d’un site statique via Hugo Pipes et PostCSS. Alignez le module PostCSS, la détection des sources et la chaîne de ressources Hugo. La taille du CSS, les Core Web Vitals et le temps de rebuild varient selon le projet et l’environnement. Vérifiez la détection et le rendu des classes, puis mesurez le site publié.
