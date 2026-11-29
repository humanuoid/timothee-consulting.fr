# Deployment

## Environnements

- local : Node 22 (`npm ci && npm run dev`) → http://localhost:4321
- prod public : `https://timothee-consulting.fr` — docroot Apache o2switch → `~/app/dist/` (statique)
- prod admin : `https://admin.timothee-consulting.fr` — app Node Passenger (cPanel « Setup Node.js App », Node 22, startup `dist/server/entry.mjs`, restart auto)

## Deux flux de déploiement

| Flux | Déclencheur | Pipeline |
| ---- | ----------- | -------- |
| **code** | push SSH depuis la machine du propriétaire | repo bare o2switch → post-receive → `npm ci && npm run build && npm run build:admin` → `touch tmp/restart.txt` (Passenger) |
| **contenu** | sauvegarde dans le dashboard | validation Zod → fichier dans `~/content` → `git commit` (auteur = login GitHub) → `git push` → rebuild → swap atomique `dist.new` → `dist` (~30 s) |

- **Interdit** : webhook/déploiement GitHub → o2switch (GitHub ne peut pas se connecter à o2switch). o2switch joint GitHub sans problème (vérifié : `curl -sI https://api.github.com` → 200 le 2026-11-28).
- Cron cPanel toutes les 5 min : rattrapage des push contenu échoués + health.
- SSH : IP de la machine du propriétaire en liste blanche (outil pare-feu o2switch).

## Rollback

- Code : re-push du commit précédent (post-receive rebuild).
- Contenu : `git revert <commit>` dans `~/content` + push + rebuild.

## Monitoring

- `GET /health` sur `admin.` : JSON { node, contentHEAD, lastBuild, lastPushOK } ; ping quotidien GitHub Actions (repo `code`) + 200 sur la page d'accueil publique.
- Logs : `~/logs/deploy.log`, `~/logs/content.log`.
