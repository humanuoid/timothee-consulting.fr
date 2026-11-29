# Content (stockage)

## Où vit le contenu

- **Dépôt git privé `contenu` sur GitHub** : `pages/<slug>.<locale>.md` + `media/`. C'est le stockage, l'historique et le backup — aucune base de données.
- **Working copy sur o2switch** : `~/content/` (clone du repo privé, deploy key read). Le dashboard y écrit ; chaque sauvegarde = `git commit` (auteur = login GitHub de l'éditeur) + `git push` (deploy key write côté serveur, backup GitHub).
- **Au build** : `src/content` du projet Astro est un symlink vers `~/content/pages` (posé par le script de build/déploiement).
- Cron cPanel toutes les 5 min : rattrapage des push GitHub échoués (`git push` si commits en avance).

## Modèle

- Frontmatter d'une page, validé par schéma Zod : `title`, `slug`, `locale` (fr/en), `draft` (bool, défaut false), `seo` (meta title/description), `blocks[]` (liste ordonnée de blocs typés).
- Un bloc = `{ type: 'hero' | 'parcours' | ... , ...champs }` ; schéma Zod par type dans `src/schemas/`.
- Markdown pour tout champ texte ; jamais de HTML brut.

## Brouillon / publication / historique

- `draft: true` → exclu du build public (`draft !== true`), visible en preview SSR.
- Publication = flip `draft: false` + commit + push + rebuild (~30 s).
- Historique = `git log` du repo `contenu` (exposé dans le dashboard) ; restauration = `git revert <commit>` + rebuild.

## Médias

- `media/` dans le repo `contenu`, upload via le dashboard (`POST /api/upload`, multipart).
- Champ image = `{ src, alt }`, `alt` requis non vide (Zod) ; types MIME restreints, taille max 5 Mo, noms slugifiés.
- Rendu via le composant `<Image>` d'Astro (optimisation au build).
