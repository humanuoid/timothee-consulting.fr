---
status: pending
---

# Instruction: Site public FR/EN + design (direction B)

## Objectif

Livrer le site public complet : i18n FR/EN, design direction B (serif doré sur anthracite/noir), responsive mobile, accessibilité WCAG AA, zéro ressource externe.

## Tasks to do

1. **i18n** : routing natif Astro (`i18n.routing` : locales `['fr','en']`, default `fr`, prefix `always` pour en → `/en/…`) ; contenus `src/content/pages/*.fr.md` / `*.en.md` ; hreflang + alternates générés au build ; 404 avec fallback de langue.
2. **Layout** : `src/layouts/Base.astro` (head, meta, hreflang, CSP `script-src 'self'`, fonts locales uniquement), nav dérivée des sections de la page.
3. **Design** : CSS propre dans `public/assets/site.css`, variables CSS (tokens couleur/typo/espacement), direction B : titres de section en serif doré sur fond anthracite. Responsive mobile first. Focus visible, contraste AA.
4. **Pages** : accueil (blocs de la phase 5), page 404, mentions légales (contenu markdown éditable).
5. **Perf** : zéro JS client par défaut (navigation multi-pages Astro), images via `<Image>` d'Astro (optimisées au build), fonts auto-hébergées.

## Test acceptance criteria

| # | Critère |
| - | ------- |
| 1 | `/` rend FR, `/en/` rend EN, hreflang présents dans le `<head>` |
| 2 | Aucune requête externe au chargement (Network devtools : 0 domaine tiers) |
| 3 | Contraste AA vérifié (outil axe/Lighthouse), focus visible au clavier |
| 4 | Lighthouse accessibilité = 100 sur accueil FR et EN |
