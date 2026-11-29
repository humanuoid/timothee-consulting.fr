# Ecosystem

```mermaid
flowchart LR
    Human([Emmanuel, propriétaire])
    Editor([Timothée, éditeur])
    Agent([Agent IA OpenCode])
    Code[repo GitHub privé "code": Astro + dashboard]
    Content[repo GitHub privé "contenu": markdown + médias]
    O2["o2switch: Apache sert dist/ (public) + Passenger app admin sur admin. + cron cPanel"]
    CI["GitHub Actions (repo code): biome + astro check + vitest + build"]

    Agent -- "git cli" --> Code
    Human -- "push SSH (machine proprio)" --> O2
    Editor -- "OAuth GitHub" --> Content
    Editor -- "web /admin" --> O2
    O2 -- "écrit ~/content, commit+push" --> Content
    O2 -- "build dist/" --> Code
    Code -- "push" --> CI
```

## Stack exacte

- Node 22 LTS + npm (`.nvmrc`, `engines`) ; Astro 7.4 (front statique + admin SSR via `@astrojs/node`)
- o2switch mutualisé : Apache (docroot → `dist/`), Passenger (cPanel Setup Node.js App, Node 22), cron cPanel, HTTPS Let's Encrypt, WAF Tiger Protect
- Deux dépôts GitHub privés : `code` et `contenu` ; déploiement code par push SSH depuis la machine du propriétaire (GitHub ne peut pas se connecter à o2switch ; l'inverse fonctionne, vérifié 2026-11-28)
- Local : `npm run dev`, pas de Docker
