---
status: pending
---

# Instruction: Sauvegarde instantanée — commit local + push GitHub + rebuild

## Objectif

Une sauvegarde dans le dashboard = contenu persisté, versionné, back-upé et publié en ~30 s, sans action manuelle. Plus de cron pull : le serveur pousse vers GitHub et rebuild lui-même.

## Tasks to do

1. **Chaîne de sauvegarde** (déclenchée par `POST /api/save` / `/api/publish`) :
   ```sh
   cd ~/content && git add -A && git -c user.name="<login github>" commit -m "chore(content): <slug>" && git push origin main
   cd ~/app && npm run build --prefix ~/app   # build dans dist.new, puis swap atomique dist.new → dist
   ```
   Le push GitHub utilise une **deploy key en écriture** enregistrée sur le repo `contenu` (ou un PAT write:contents) stockée sur o2switch, jamais dans le repo code.
2. **Swap atomique** : build dans `~/app/dist.new`, puis `mv dist dist.old && mv dist.new dist && rm -rf dist.old` → le public ne voit jamais un build incomplet.
3. **Cron de rattrapage** (cPanel, toutes les 5 min) : si `~/content` a des commits non poussés (`git cherry` ou compteur ahead) → `git push`. Log dans `~/logs/content.log`.
4. **Verrou de concurrence** : un seul build à la fois (fichier lock `~/app/.building`) ; les sauvegardes pendant un build sont mises en file (queue en mémoire, exécutées à la suite).
5. **Health** : `/health` sur admin. → JSON { node, contentHEAD, lastBuild, lastPushOK } ; ping quotidien GitHub Actions.

## Test acceptance criteria

| # | Critère |
| - | ------- |
| 1 | Sauvegarde depuis le dashboard → public à jour en ≤ 60 s, zéro action manuelle |
| 2 | Commit créé dans `~/content` avec l'auteur = login GitHub de l'éditeur ; visible sur GitHub après le push |
| 3 | GitHub indisponible → commit local conservé, push rejoué par le cron de rattrapage, site toujours à jour |
| 4 | Deux sauvegardes rapprochées → builds sérialisés (lock), aucune corruption de `dist/` |
| 5 | `/health` répond 200 avec le HEAD du contenu courant |
