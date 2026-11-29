---
status: pending
---

# Instruction: Médias (upload dans le repo, alt obligatoire)

## Objectif

Gestion des images/fichiers : upload via Keystatic directement dans le repo (`public/uploads/`), commit git, `alt` obligatoire, images optimisées au build.

## Tasks to do

1. **Media Keystatic** : `public/uploads/` comme dossier média du repo (commité, donc versionné et restaurable comme le contenu).
2. **Schéma** : champ image = objet `{ src, alt }` avec `alt` requis et non vide (validation Zod : `min(1)` + message explicite) — un média sans alt est refusé à la saisie.
3. **Rendu** : composant `<Image>` d'Astro (sharp au build) pour les images du contenu ; tailles responsive automatiques.
4. **Sécurité** : types MIME restreints (images webp/avif/jpg/png, pdf), taille max (ex. 5 Mo), noms de fichiers slugifiés (pas de caractères spéciaux).

## Test acceptance criteria

| # | Critère |
| - | ------- |
| 1 | Upload d'une image sans alt → refusé par le schéma (message clair) |
| 2 | Image avec alt → servie optimisée (webp/avif), `alt` présent dans le HTML rendu |
| 3 | Upload d'un `.exe` ou fichier > 5 Mo → refusé |
| 4 | Le média est commité dans le repo (historique git, restaurable) |
