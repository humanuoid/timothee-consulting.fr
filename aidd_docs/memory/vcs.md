# VCS

## Dépôts

- **Deux dépôts GitHub privés** : `code` (ce repo : Astro + dashboard) et `contenu` (markdown + médias, working copy `~/content/` sur o2switch).
- Privés car les brouillons (`draft: true`) vivent dans le repo contenu et ne doivent pas être publics. Le site rendu reste public via le build.
- Licence MIT (`LICENSE`). L'ancien dépôt public Symfony est archivé (historique conservé).

## Branches

- Main branch : `main`
- Format : `type/short-description` (ex. `chore/reset-astro-stack`)
- Types : conventional commits (`feat`, `fix`, `docs`, `chore`, `refactor`, `test`, `ci`)

## Commits

- Convention : conventional commits, message en **anglais**, impératif, sujet ≤ 72 caractères, une concern par commit (commits atomiques).
- Docs, plan et échanges avec l'utilisateur en **français**.
- Valider avant tout commit et push. Une phase par session.
- CI GitHub Actions sur le repo `code` (voir testing.md).
