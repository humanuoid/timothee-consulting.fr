# Design

## Site public

- Statique Astro, multi-pages, FR par défaut + EN en `/en/` (routing i18n natif, hreflang au build)
- Direction B : titres de section en serif doré sur anthracite/noir (choix validé sur mockups)
- CSS propre dans `public/assets/site.css`, variables CSS (tokens couleur/typo/espacement) en tête de fichier
- Responsive mobile, WCAG AA (contraste, focus visible), zéro ressource externe (CSP `script-src 'self'`, fonts/images locales)
- Blocs de page (hero, parcours, compétences, projets, contact, texte riche) : composants Astro + schémas Zod, partials cohérents

## Dashboard (`admin.`)

- Split-view façon éditeur moderne : liste ordonnée des blocs + formulaire du bloc sélectionné à gauche, **iframe de preview à droite** (`/preview/...`, rendu SSR fidèle)
- Formulaires générés automatiquement depuis les schémas Zod (un champ Zod = un contrôle de formulaire)
- Autosave du brouillon (debounce), bouton « Publier », historique des versions (git)
- Interface en français, claire pour un non-dev
