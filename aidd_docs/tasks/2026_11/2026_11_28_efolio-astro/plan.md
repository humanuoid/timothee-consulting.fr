---
objective: "Reset du socle : efolio en Astro statique (FR/EN) servi par Apache o2switch, contenu markdown dans un dépôt privé dédié (GitHub + working copy sur o2switch), édité par Timothée via un dashboard 100 % custom sur admin.timothee-consulting.fr (formulaires générés depuis les schémas Zod + preview iframe SSR de la page en brouillon). Auth = OAuth GitHub (provider users : collaborateurs du repo contenu). Sauvegarde = commit local + push GitHub + rebuild immédiat. Déploiement code : push SSH local → post-receive → build."
status: pending
---

# Plan: efolio Astro + Keystatic (reset du socle Symfony)

Source : challenge du 2026-11-28 — décision de reset actée. Vérifié en session SSH sur o2switch le 2026-11-28 : `curl -sI https://api.github.com` → HTTP 200, donc Keystatic en mode GitHub est viable en prod. Règle directionnelle corrigée : o2switch sait joindre GitHub (clone/pull/API) ; c'est l'inverse qui est impossible (GitHub ne peut pas se connecter à o2switch : pas de webhook/deploy entrant). Besoin métier : Timothée autonome sur le contenu via un dashboard simple (édition + prévisualisation, pas une copie de Sulu).

## Phases

| #   | Phase                                                        | File                  | Depends on |
| --- | ------------------------------------------------------------ | --------------------- | ---------- |
| 1   | Nouveau dépôt privé + socle Astro + CI                       | [`phase-1.md`](./phase-1.md) | none       |
| 2   | Déploiement front statique o2switch (bare + post-receive)    | [`phase-2.md`](./phase-2.md) | 1          |
| 3   | Dashboard custom sur `admin.` (auth OAuth GitHub, éditeur Zod, preview SSR) | [`phase-3.md`](./phase-3.md) | 1          |
| 4   | Sauvegarde instantanée : commit local + push GitHub + rebuild | [`phase-4.md`](./phase-4.md) | 2, 3       |
| 5   | Modèle de contenu efolio (collections, blocs, schémas Zod)   | [`phase-5.md`](./phase-5.md) | 3          |
| 6   | Site public FR/EN + design (direction B)                     | [`phase-6.md`](./phase-6.md) | 5          |
| 7   | Brouillons, publication, historique (git)                    | [`phase-7.md`](./phase-7.md) | 5, 6       |
| 8   | Médias (upload dans le repo, alt obligatoire)                | [`phase-8.md`](./phase-8.md) | 5          |
| 9   | Contact (endpoint API + SMTP o2switch)                       | [`phase-9.md`](./phase-9.md) | 3          |
| 10  | Sécurité backoffice + contenu réel + prod + mémoire projet   | [`phase-10.md`](./phase-10.md) | 2–9      |

## External sources (vérifiées le 2026-11-28)

| URL | What it settled |
| --- | --- |
| https://www.npmjs.com/package/astro | Astro 7.4.13 (2026-11-18) = version courante à épingler |
| https://www.npmjs.com/package/@keystatic/astro | v6.0.0, intégration officielle Keystatic pour Astro |
| https://docs.astro.build/en/guides/cms/keystatic/ | Ajouter `@keystatic/astro` + un adapter SSR pour déployer |
| https://keystatic.com/docs/installation-astro | `keystatic.config.ts`, route `/keystatic` |
| https://keystatic.com/docs/github-mode | `storage: { kind: 'github', repo: { owner, name } }`, OAuth via GitHub App, callback `https://<site>/api/keystatic/github/oauth/callback` |
| https://docs.astro.build/en/guides/content-collections/ | Schémas Zod, `draft: true` exclu du build en production |
| https://docs.astro.build/en/guides/internationalization/ | Routing i18n natif, préfixe `/en/`, hreflang |
| https://docs.cpanel.net/cpanel/software/application-manager | « Setup Node.js App » = Phusion Passenger : process persistant, restart auto si crash, variables d'env |
| https://faq.o2switch.fr/cpanel/logiciels/hebergement-nodejs-multi-version | Node 6 → 24 sélectionnable (ea-nodejs22 dispo) |
| https://faq.o2switch.fr/guides/nodejs/utiliser-binaire-nodejs-npm-yarn | Binaires `node`/`npm` utilisables en SSH pour les builds |
| https://faq.o2switch.fr/cpanel/outils-avances/tache-planifiee-cron | Cron cPanel pour le pull/rebuild du contenu |
| https://faq.o2switch.fr/cpanel/securite/bloqueur-adresse-ip et https://faq.o2switch.fr/cpanel/o2switch/tiger-protect-waf | WAF Tiger Protect + blocage IP / `.git` en 403 |

## Impact

| Category | Verdict and evidence | Handled in |
| --- | --- | --- |
| runtime | o2switch OK : Node ≤ 24 + Passenger (cPanel), build en SSH, cron cPanel, `api.github.com` → HTTP 200 confirmé en SSH le 2026-11-28 | 2, 3, 4 |
| regression | le code Symfony (phases 1–2 du plan 2026_11_11) est archivé, pas supprimé ; `aidd_docs/memory/` à réécrire (plus de BDD, Redis, Messenger, 2FA custom) | 1, 10 |
| architecture | plus de couches DDD PHP : structure Astro standard (`src/content`, `src/pages`, `src/components`) + Keystatic ; un seul repo privé | 1, 5 |
| documentation | `aidd_docs/memory/*` : gotcha « o2switch ne joint pas GitHub » corrigé (faux), règle réelle = pas de connexion entrante GitHub → o2switch | 10 |

## Rules

| Rule | Why it applies |
| ---- | -------------- |
| Zéro ressource externe à l'exécution (JS, CSS, fonts) : tout servi localement, CSP `script-src 'self'` ; seul `connect-src` vers `admin.` autorisé pour le formulaire de contact | Décision verrouillée du projet, maintenue |
| Contenu = markdown uniquement, jamais de HTML brut stocké | XSS éliminé au rendu (Astro échappe) |
| `alt_text` obligatoire sur tout média (schéma Zod) | Accessibilité, spec §6 |
| Node 22 LTS épinglé (`.nvmrc` + `engines`), un seul gestionnaire de paquets : **npm** | KISS, reproductibilité |
| Tests avant commit : `astro check` + `vitest` + `biome check` + build, tous en CI | Équivalent Node de l'ancien Pest/mago/PHPStan |
| Une phase par session ; valider avant tout commit et push | Règles de session |
| Commits conventional en anglais ; docs, plan et échanges en français | vcs.md |
| Pas de monorepo, pas de micro-services : un repo, un build statique (public), une app Node (admin) | Décision utilisateur |

## Decisions

| Decision | Why |
| -------- | --- |
| Reset = **deux nouveaux dépôts GitHub privés** (ancien repo Symfony archivé/renommé) : repo `code` (Astro + dashboard) et repo `contenu` (markdown + médias) ; `aidd_docs/` repris dans le repo code | Privé car les brouillons (`draft: true`) ne doivent pas être publics. Séparation code/contenu : Timothée n'a des droits que sur le contenu ; un commit de contenu ne déclenche pas la CI du code |
| **Stockage du contenu = fichiers markdown dans le repo `contenu` privé**, avec working copy `~/content/` sur o2switch où le dashboard écrit. Pas de BDD | Un site statique n'a pas besoin de BDD ; git couvre stockage, historique (commit = version), brouillons, backup (push GitHub). Zéro synchro à maintenir |
| Astro 7.4.x + `@astrojs/node` (standalone) ; Node 22 LTS | Versions courantes vérifiées 2026-11-28 ; 22 LTS plus sûr que 24 sur mutualisé Passenger. Plus de Keystatic : dashboard 100 % custom |
| Dashboard 100 % custom (décision 2026-11-29) : formulaires générés depuis les schémas Zod, liste ordonnée des blocs, split-view avec iframe preview | Keystatic n'a pas de preview de la page réelle (issue #1447 ouverte) ; le moteur Zod suffit à générer formulaire + validation + preview |
| Auth = **OAuth GitHub custom** : login GitHub, vérification via l'API que le user est collaborateur du repo `contenu`, session cookie HttpOnly ; zéro mot de passe stocké | GitHub = provider users (décision utilisateur) ; 2FA GitHub obligatoire ; sous-domaine `admin.` isolé + WAF o2switch |
| Déploiement **code** : push SSH depuis la machine du proprio → repo bare o2switch → post-receive → `npm ci && build` + restart Passenger | Déployable uniquement depuis la machine du proprio (GitHub ne peut pas se connecter à o2switch) |
| **Sauvegarde = publication instantanée** : POST → validation Zod → écriture `.md` dans `~/content` → `git commit` (auteur = login GitHub de l'éditeur) → `git push` (deploy key write sur repo contenu, backup) → rebuild Astro (~10–30 s) → swap atomique `dist/`. Cron de rattrapage toutes les 5 min pour les push échoués | Plus de cron pull de contenu ; latence de publication ~30 s au lieu de ≤ 3 min |
| Front public = 100 % statique (docroot Apache → `dist/`) ; admin = app Node sur `admin.timothee-consulting.fr` (Passenger) | Le public ne dépend d'aucun process : site up même si l'admin tombe |
| L'app admin expose aussi `/api/contact` (rate limit + honeypot + SMTP o2switch synchrone) | Un seul process Node |
| Brouillon = `draft: true` dans le frontmatter (exclu du build) ; publication = flip + sauvegarde ; historique/restauration = git (revert dans le repo contenu) | Natif Astro, zéro code custom |
| Preview = route SSR `/preview/[...slug]` sur l'app admin (`prerender = false`), servie dans une iframe du dashboard ; même layout/CSS que le public, `no-store`/`noindex`, protégée par la session | Fidèle à 100 %, sans rebuild ; protégée car sur `admin.` derrière auth |
| i18n : FR par défaut, EN en `/en/`, contenus `*.fr.md` / `*.en.md`, hreflang généré au build | Natif Astro |
| Pas de Redis | Le statique servi par Apache est déjà optimal |
