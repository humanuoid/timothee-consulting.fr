# Project Brief

## What it is

- Site efolio de Timothée Consulting (`timothee-consulting.fr`) : front **statique Astro** (FR/EN) servi par Apache sur o2switch, et un **dashboard d'édition 100 % custom** sur `admin.timothee-consulting.fr` (app Node/Astro SSR derrière Passenger).
- Le contenu vit en **markdown dans un dépôt git privé dédié** (`contenu`) ; le dashboard édite les fichiers, commit, push, rebuild : publication en ~30 s.
- Brouillons (`draft: true`), preview fidèle en iframe (route SSR `/preview/...`, même layout que le public), historique/restauration via git.

## Why it exists

- Remplacer un WordPress puis un socle Symfony jugés sur-dimensionnés pour un site vitrine : un outil sur mesure, léger, où l'éditeur (Timothée) est autonome via un dashboard simple (formulaires + preview).
- Reset acté le 2026-11-28 (challenge 02-challenge) : Astro + markdown + git, monolithe, pas de micro-services.

## Domain language

| Term | Meaning |
| ---- | ------- |
| Page | Une page du site public, contenu en `pages/<slug>.<locale>.md` dans le repo `contenu` |
| Bloc | Un segment ordonné d'une page (hero, parcours, compétences, projets, contact, texte riche), typé par un schéma Zod |
| Brouillon (draft) | `draft: true` dans le frontmatter : exclu du build public, visible en preview, jamais servi au public |
| Publication | Flip `draft: false` + commit + push + rebuild (~30 s) |
| Version | Un commit git du repo `contenu` ; restauration = `git revert` |
| Aperçu (preview) | Rendu SSR de la page (brouillon inclus) sur `/preview/...` de l'admin, dans une iframe du dashboard |

## Key features

- Dashboard custom sur `admin.` : login OAuth GitHub (provider users = collaborateurs du repo `contenu`), formulaires générés depuis les schémas Zod, liste ordonnée des blocs, split-view preview iframe
- Site public multi-pages statique Astro, FR/EN, zéro ressource externe (CSP), WCAG AA
- Sauvegarde instantanée : validation Zod → fichier → commit (auteur = login GitHub) → push → rebuild atomique de `dist/`
- Médias dans le repo `contenu` (`media/`), `alt` obligatoire (Zod)
- Contact : endpoint `/api/contact` sur l'admin (rate limit + honeypot + SMTP o2switch)
- Pas de BDD, pas de Redis : le statique servi par Apache est déjà optimal
