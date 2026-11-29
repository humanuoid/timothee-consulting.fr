# Testing

## Strategy

- **vitest** : tests unitaires (schémas Zod, rendu des blocs, helpers git/auth).
- **`astro check`** : typecheck TypeScript strict du projet.
- **Biome** : lint + format (remplace mago/PHPStan côté style).
- CI GitHub Actions sur chaque push du repo `code` : `npm ci` → `biome check` → `astro check` → `vitest run` → `npm run build`.

## Conventions

- Tests dans `tests/` (miroir de `src/`), un test par composant de bloc (rendu attendu) + test « `draft: true` exclu du build ».
- Tests avant commit ; valider avant push.
- Pas de framework E2E lourd en V1 ; l'acceptance se fait dans le navigateur (dashboard + public).
