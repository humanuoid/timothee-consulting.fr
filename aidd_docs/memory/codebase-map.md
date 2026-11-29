# Codebase Map

```mermaid
flowchart TD
    Code[repo privé "code" (ce dépôt)] --> Src[src/]
    Src --> Content[content: symlink vers ~/content (repo privé "contenu")]
    Src --> Pages[pages: routes publiques (statique) + /preview (SSR) + /api admin]
    Src --> Components[components: blocs Astro (hero, parcours, ...)]
    Src --> Schemas[schemas: Zod par type de bloc = formulaires + validation + collections]
    Src --> Lib[lib: auth OAuth, session, opérations git, rebuild]
    Public[public/ + dist/] --> Apache[Apache o2switch sert dist/ = site public]
    Admin[app admin (Passenger, admin.)] --> Dashboard[éditeur split-view + /api/* + /preview]
    Docs[aidd_docs/] --> Memory[memory/] & Tasks[tasks/]
```

## Areas

- `src/content/` : symlink vers la working copy du repo `contenu` (`~/content/pages` en prod)
- `src/pages/` : pages publiques (prerender), `/preview/[...slug].astro` (SSR, `prerender = false`), routes API du dashboard (`/api/save`, `/api/publish`, `/api/upload`, `/api/contact`, `/api/auth/*`)
- `src/components/blocks/` : un composant Astro par type de bloc
- `src/schemas/` : schémas Zod des blocs/pages (partagés formulaires, validation, collections)
- `src/lib/` : auth (OAuth GitHub + session), git (commit/push/revert), build (rebuild + swap)
- `public/` : assets statiques, `uploads/` servis depuis le contenu
- `aidd_docs/` : `memory/` (banque projet) et `tasks/` (plans)

## Entry points

- Front public : build statique → `dist/` servi par Apache
- Admin : app Node standalone (`dist/server/entry.mjs`) derrière Passenger sur `admin.`
- Dev : `npm run dev`
