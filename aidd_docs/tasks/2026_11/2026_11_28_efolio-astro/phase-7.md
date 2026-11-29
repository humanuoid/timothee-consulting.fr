---
status: pending
---

# Instruction: Brouillons, preview, publication, historique

## Objectif

Le flux éditorial complet et autonome pour Timothée : brouillon non publié, preview fidèle en iframe, publication en un clic (~30 s), restauration d'une ancienne version.

## Tasks to do

1. **Brouillon** : `draft: true` dans le frontmatter → exclu du build public (filtre `draft !== true`). Autosave du dashboard écrit toujours en brouillon ; la preview lit le brouillon.
2. **Preview** : route SSR `/preview/[...slug]` sur `admin.` (`prerender = false`), iframe dans l'éditeur (split-view), rechargée après chaque autosave. Même layout/CSS que le public, `no-store`, `noindex`, session requise.
3. **Publication** : bouton « Publier » → `draft: false` + commit + push + rebuild → public à jour ≤ 60 s.
4. **Historique** : `git log` du repo `contenu` exposé dans le dashboard (`/api/history?slug=`) ; restauration = `git revert <commit>` + push + rebuild.

## Test acceptance criteria

| # | Critère |
| - | ------- |
| 1 | Contenu en `draft: true` : invisible sur le public, visible dans l'iframe de preview avec le vrai rendu |
| 2 | Clic « Publier » → public à jour ≤ 60 s |
| 3 | Revert d'un commit → ancienne version de nouveau en ligne ≤ 60 s |
| 4 | Timothée exécute seul le flux brouillon → preview → publication → restauration (preuve d'autonomie) |
