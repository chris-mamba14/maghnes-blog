# Maghnes — Blog de Christian Mamba

Blog personnel moderne construit avec React + Vite.

## Démarrage rapide

```bash
# Installer les dépendances
npm install

# Lancer en développement
npm run dev

# Build de production
npm run build

# Prévisualiser le build
npm run preview
```

## Structure du projet

```
maghnes/
├── public/
│   └── favicon.svg
├── src/
│   ├── components/
│   │   ├── layout/
│   │   │   ├── Header.jsx / .module.css
│   │   │   ├── Footer.jsx / .module.css
│   │   │   └── Layout.jsx / .module.css
│   │   └── ui/
│   │       ├── ArticleCard.jsx / .module.css
│   │       └── SearchBar.jsx / .module.css
│   ├── data/
│   │   └── articles.json          ← Vos articles ici
│   ├── hooks/
│   │   └── useArticles.js         ← Logique de filtrage
│   ├── pages/
│   │   ├── Home.jsx / .module.css
│   │   ├── Articles.jsx / .module.css
│   │   ├── ArticleDetail.jsx / .module.css
│   │   ├── About.jsx / .module.css
│   │   └── NotFound.jsx / .module.css
│   ├── utils/
│   │   └── helpers.js             ← Formatage dates, parsing Markdown
│   ├── App.jsx
│   ├── main.jsx
│   └── index.css                  ← Design tokens globaux
├── index.html
├── vite.config.js
└── package.json
```

## Ajouter un article

Éditez `src/data/articles.json` et ajoutez un objet avec cette structure :

```json
{
  "id": "7",
  "slug": "mon-nouvel-article",
  "title": "Mon nouvel article",
  "excerpt": "Une courte description de 1-2 phrases.",
  "content": "Le contenu complet...\n\n## Une section\n\nUn paragraphe.",
  "category": "Développement",
  "tags": ["react", "javascript"],
  "author": "Christian Mamba",
  "date": "2024-12-01",
  "readTime": 5,
  "featured": false,
  "image": "https://..."
}
```

### Formatage du contenu (Markdown simplifié)

- `## Titre` → `<h2>`
- `### Sous-titre` → `<h3>`
- `**gras**` → `<strong>`
- `*italique*` → `<em>`
- `` `code inline` `` → `<code>`
- ` ``` ` ... ` ``` ` → bloc de code
- `- item` → liste

## Technologies

- **React 18** — UI
- **React Router 6** — Navigation SPA
- **Vite 5** — Build tool
- CSS Modules — Styles scopés
- Données JSON locales — Pas de backend
