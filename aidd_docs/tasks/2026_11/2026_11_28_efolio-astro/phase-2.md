---
status: pending
---

# Instruction: Déploiement front statique sur o2switch (bare + post-receive)

## Objectif

Pipeline de déploiement du **code** : push SSH depuis la machine du proprio → repo bare sur o2switch → hook `post-receive` → build → docroot servi par Apache. Valide que le build Node tourne sur l'hébergement (Node 22 dispo en SSH).

## Tasks to do

1. **Repo bare o2switch** : `~/git/timothee-consulting.fr.git` (bare), working copy dans `~/www/` (hors docroot public ou docroot = sous-dossier). Hook `post-receive` :
   ```sh
   #!/bin/sh
   cd ~/www/app && git pull && npm ci && npm run build
   ```
2. **Accès privé** : le repo GitHub est privé → `git pull` depuis o2switch a besoin d'un credential : deploy key **lecture seule** enregistrée sur le repo GitHub, ou PAT read-only stocké en credential helper sur o2switch (jamais commité). Tester `git pull` en SSH.
3. **Repo contenu** : créer le deuxième repo privé GitHub `timothee-consulting-content` (markdown + médias) ; cloner sa working copy dans `~/content/` sur o2switch (deploy key read) ; au build, `src/content` du projet = symlink vers `~/content/pages`. Deploy key **write** sur ce repo pour les push de sauvegarde (phase 4).
3. **Docroot** : faire pointer le domaine `timothee-consulting.fr` (cPanel) sur `~/www/app/dist/` ; HTTPS Let's Encrypt auto. Tiger Protect : bloquer `.git`, `.env*` (403).
4. **Whitelist SSH** : IP de la machine du proprio déjà en liste blanche (outil pare-feu o2switch) — vérifier.
5. ** Premier déploiement manuel** : cloner le repo sur o2switch, `npm ci && npm run build`, vérifier `curl -sk https://timothee-consulting.fr`.

## Test acceptance criteria

| # | Critère |
| - | ------- |
| 1 | Push local → `post-receive` → site public à jour en < 2 min, sans action manuelle sur le serveur |
| 2 | `curl -sk https://timothee-consulting.fr` → 200, HTML de la page minimale, certificat valide |
| 3 | `curl -sk https://timothee-consulting.fr/.git/config` → 403 (Tiger Protect) |
| 4 | Aucun clone depuis GitHub n'est fait au déploiement (le pull du contenu arrive en phase 4 ; ici seul le code vient du push local) |
