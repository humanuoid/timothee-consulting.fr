---
status: pending
---

# Instruction: Nouveau dépôt privé + socle Astro + CI

## Objectif

Créer le nouveau projet from scratch : dépôt GitHub **privé** (les brouillons vivent dans le repo), socle Astro 7.4 + TypeScript strict, outillage qualité Node, CI verte. L'ancien dépôt Symfony est archivé/renommé, pas supprimé.

## Tasks to do

1. **Dépôt** : ancien repo GitHub renommé `timothee-consulting.fr-symfony-archive` (ou archivé) ; nouveau repo privé `timothee-consulting.fr`, licence MIT, README en français. Collaborateurs : Emmanuel (admin), Timothée (write). 2FA GitHub obligatoire sur les deux comptes.
2. **Scaffold** : `npm create astro@latest` (7.4.x) en TypeScript strict, sans exemple de blog. `engines: { node: "~22.0" }` + `.nvmrc` (22) dans `package.json`.
3. **Structure** :

```txt
.
├── src/
│   ├── content/            # content collections (config.ts + contenus)
│   ├── components/         # composants Astro des blocs
│   ├── layouts/            # layout principal
│   └── pages/              # routes (index, en/, 404)
├── public/                 # assets statiques + uploads/ (médias)
├── keystatic.config.ts     # config Keystatic (phase 3)
├── astro.config.mjs
└── package.json
```

4. **Collection de départ** : `src/content/config.ts` avec une collection `pages` (schéma Zod : `title`, `slug`, `locale` enum fr/en, `draft` boolean default false, `blocks` array) — le modèle détaillé arrive en phase 5.
5. **Outillage qualité** : Biome (lint + format) épinglé, `vitest` pour les tests unitaires, `astro check` pour le typecheck. Scripts npm : `check` (biome + astro check), `test`, `build`.
6. **CI** `.github/workflows/ci.yaml` : sur chaque push, `npm ci` → `biome check` → `astro check` → `vitest run` → `npm run build`. Une seule job.
7. **Docs** : copier `aidd_docs/` depuis l'ancien dépôt (mémoire à réécrire en phase 10) ; `GUIDELINES.md` à jour.

## Test acceptance criteria

| # | Critère |
| - | ------- |
| 1 | `npm run build` produit `dist/` avec une page minimale FR rendue |
| 2 | CI verte sur le premier push (4 steps) |
| 3 | `git push` depuis la machine locale OK ; dépôt privé confirmé (brouillons non exposés) |
| 4 | Ancien dépôt Symfony archivé, lisible, non supprimé |
