---
status: pending
---

# Instruction: Dashboard custom sur `admin.` (auth OAuth GitHub, éditeur Zod, preview SSR)

## Objectif

L'application d'administration, 100 % custom (pas de CMS clé en main) : login par OAuth GitHub, éditeur de contenu généré depuis les schémas Zod, preview de la page en iframe. Tournant sur `admin.timothee-consulting.fr` via Passenger.

## Architecture

```
admin.timothee-consulting.fr (Passenger, app Astro server, Node 22)
├── /login, /api/auth/github, /api/auth/callback   → OAuth GitHub + session cookie
├── /                                               → liste des contenus (repo ~/content)
├── /edit/[...slug]                                 → éditeur split-view : formulaires (Zod) + iframe /preview/[...slug]
├── /preview/[...slug]   (prerender=false, SSR)     → rend la page brouillon avec le même layout que le public
└── /api/save, /api/upload, /api/publish, /api/history → actions (écriture ~/content + git)
```

## Tasks to do

1. **Astro server** : `output: 'server'` + `@astrojs/node` standalone ; déploiement Passenger (cPanel Setup Node.js App, sous-domaine `admin.`, startup `dist/server/entry.mjs`, Node 22, env vars).
2. **Auth OAuth GitHub custom** : GitHub OAuth App (callback `https://admin.timothee-consulting.fr/api/auth/callback`) ; au callback, vérifier via l'API GitHub (`GET /repos/{owner}/contenu/collaborators/{username}`) que le user est collaborateur du repo `contenu` privé ; créer une session cookie HttpOnly Secure SameSite (stockage session en mémoire/Redis-less : table en mémoire du process + cookie signé, suffisant pour 2 users). Middleware : toutes les routes sauf `/login` et `/api/auth/*` exigent la session. 2FA GitHub obligatoire (imposé côté GitHub). Rate limit sur `/login` et `/api/auth/*`.
3. **Lecture du contenu** : `~/content` = working copy du repo privé `contenu` (deploy key read sur GitHub) ; `src/content` du projet Astro = symlink vers `~/content/pages` au build.
4. **Éditeur** : les schémas Zod (définis dans `src/schemas/`, partagés front/build) génèrent les formulaires HTML côté serveur pour chaque type de bloc ; liste ordonnée des blocs (boutons haut/bas, KISS, pas de drag & drop V1) ; sauvegarde autosave (debounce 1 s) en brouillon.
5. **Preview** : route `src/pages/preview/[...slug].astro` avec `export const prerender = false` : lit l'entrée (brouillon inclus), rend avec le layout public, headers `Cache-Control: no-store`, `X-Robots-Tag: noindex` ; servie dans une iframe à droite de l'éditeur (split-view), rechargée après chaque sauvegarde.
6. **API** : `POST /api/save` (validation Zod → frontmatter YAML + markdown → fichier dans `~/content` → `git add/commit` auteur = login GitHub de la session) ; `POST /api/publish` (flip `draft: false` + commit) ; `POST /api/upload` (multipart → `~/content/media/`, alt obligatoire) ; `GET /api/history?slug=` (git log du fichier) ; `POST /api/restore` (git revert). CSRF token sur chaque POST. Rate limit sur toutes les API.

## Test acceptance criteria

| # | Critère |
| - | ------- |
| 1 | Login GitHub depuis la prod → session créée ; un compte non-collaborateur du repo `contenu` est refusé (403) |
| 2 | Édition d'un bloc → autosave brouillon → iframe `/preview/...` affiche la page modifiée avec le vrai layout, sans rebuild |
| 3 | `POST /api/save` → fichier écrit dans `~/content`, commit git créé avec le bon auteur |
| 4 | Le site public (phase 2) n'est pas affecté par un crash de l'admin (Passenger restart auto) |
