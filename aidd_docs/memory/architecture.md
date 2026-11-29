# Architecture

## Stack

- **Node 22 LTS + npm** (seul gestionnaire de paquets), épinglé via `.nvmrc` + `engines`
- **Astro 7.4** : front public en statique (`dist/` servi par Apache o2switch) ; app admin en `output: 'server'` + `@astrojs/node` standalone derrière Passenger (cPanel « Setup Node.js App ») sur `admin.timothee-consulting.fr`
- **Deux dépôts GitHub privés** : `code` (ce repo : Astro + dashboard) et `contenu` (markdown + médias). Working copy du contenu sur o2switch : `~/content/`, exposée au build via symlink `src/content → ~/content`
- Pas de base de données, pas de Redis

## Flux

```txt
Dashboard admin (Node SSR, admin.)
  │  sauvegarde = validation Zod → écriture .md dans ~/content → git commit (auteur = login GitHub) → git push (backup) → rebuild Astro → swap atomique dist/
  ▼
Apache o2switch sert dist/ (site public statique)

Preview : route SSR /preview/[...slug] (prerender = false) rend le brouillon avec le même layout que le public
```

## Règles

- **Schémas Zod = source de vérité** : ils génèrent les formulaires du dashboard, valident chaque sauvegarde, et typent les content collections Astro. Un bloc = un schéma + un composant Astro (`src/components/blocks/`), résolu par convention de nom.
- **Contenu = markdown uniquement**, jamais de HTML brut stocké (XSS éliminé au rendu).
- **Brouillon jamais publié** : `draft: true` exclu du build ; la preview passe par `/preview/...` (session requise, `no-store`, `noindex`).
- **Un seul moteur de rendu** : les composants Astro sont partagés entre le public (build) et la preview (SSR) — jamais de rendu dupliqué.
- **Zéro ressource externe à l'exécution** : CSP `script-src 'self'`, fonts/images locales ; seule exception : `connect-src https://admin.` pour le formulaire de contact.
- **Monolithe** : un repo code + un repo contenu, un seul process Node (l'admin). Pas de micro-services, pas de monorepo.
- **Déploiement code uniquement depuis la machine du propriétaire** (push SSH → repo bare o2switch → post-receive → `npm ci && build` + restart Passenger). GitHub ne peut pas se connecter à o2switch (pas de webhook entrant) ; l'inverse est OK (vérifié : `api.github.com` → 200 depuis o2switch le 2026-11-28).
- **alt_text obligatoire** sur tout média (validation Zod).
- Injection d'interfaces là où un port se justifie (accès git, auth) ; sinon KISS.

## Gotchas

- o2switch mutualisé : process Node géré par Passenger (restart auto si crash) ; le public statique ne dépend pas de lui.
- Le build se fait dans `dist.new/` puis swap atomique → le public ne voit jamais un build incomplet.
- Un seul build à la fois (fichier lock) ; les sauvegardes en file d'attente.
