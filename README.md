# samuel-colin.github.io 🙂

[![pages-build-deployment](https://github.com/samuel-colin/samuel-colin.github.io/actions/workflows/pages/pages-build-deployment/badge.svg?branch=main)](https://github.com/samuel-colin/samuel-colin.github.io/actions/workflows/pages/pages-build-deployment)


## Installation et Configuration

### Prérequis
- Node.js (version 18 ou supérieure)
- npm ou yarn

### Installation des dépendances
```bash
npm install
```

### Lancer le serveur de développement
```bash
npm run dev```

## Articles du blog

Les articles sont des fichiers Markdown placés dans `src/content/blog/`. Chaque fichier doit commencer par ces métadonnées :

```md
---
title: "Titre de l’article"
date: 2026-10-31
description: "Une courte introduction."
---

Le contenu de l’article en Markdown.
```

Le nom du fichier devient le slug de l’article (par exemple `mon-article.md` sera accessible à `/blog/mon-article`). La page `/blog` liste automatiquement les fichiers présents dans ce répertoire. Il suffit de créer un fichier `.md` puis de reconstruire le site pour le publier.