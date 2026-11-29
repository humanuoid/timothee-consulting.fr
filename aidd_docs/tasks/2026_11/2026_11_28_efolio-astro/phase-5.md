---
status: pending
---

# Instruction: Modèle de contenu efolio (collections, blocs, schémas Zod)

## Objectif

Définir le modèle de contenu dans Keystatic : une collection `pages` (V1 : page d'accueil unique) avec des **blocs typés** (hero, parcours, compétences, projets, contact, texte riche), chacun avec son schéma Zod strict et son composant Astro. Le markdown reste la source de vérité pour les champs texte.

## Tasks to do

1. **Collection `pages`** (Keystatic) : champs `title`, `slug`, `locale` (fr/en), `draft` (bool, défaut false), `seo` (meta title/description), `blocks` (array ordonnée de blocs).
2. **Blocs** : chaque type de bloc = un objet structuré dans le schéma Zod (ex. `hero` : titre, sous-titre markdown, CTA label+href ; `projets` : liste de projets avec titre, description markdown, lien, image). Pas de HTML brut stocké.
3. **Composants Astro** : un composant par bloc (`src/components/blocks/Hero.astro`, etc.), rendu markdown natif Astro (échappé), résolu par convention de nom à partir du champ `type`.
4. **Rendu** : `src/pages/[...slug].astro` lit la collection, filtre `draft !== true` en prod, rend les blocs dans l'ordre.
5. **Tests** : un test vitest par composant de bloc (rendu attendu) + test que `draft: true` est exclu du build.

## Test acceptance criteria

| # | Critère |
| - | ------- |
| 1 | Chaque bloc a : schéma Zod + composant Astro + test de rendu vert |
| 2 | Un contenu avec `draft: true` n'apparaît pas dans `dist/` ; avec `false`, il apparaît |
| 3 | L'ordre des blocs dans l'éditeur = l'ordre de rendu sur la page |
| 4 | Aucun champ HTML brut dans les schémas (revue du schéma) |
