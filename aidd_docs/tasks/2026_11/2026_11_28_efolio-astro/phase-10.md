---
status: pending
---

# Instruction: Sécurité backoffice + contenu réel + mise en prod + mémoire projet

## Objectif

Durcir le backoffice, charger le contenu réel via le dashboard (épreuve de l'autonomie de Timothée), passer en prod, et réécrire la mémoire projet `aidd_docs/memory/`.

## Tasks to do

1. **Sécurité** : 2FA GitHub obligatoire (Emmanuel + Timothée) ; WAF Tiger Protect actif (`.git` 403, règles par défaut) ; headers sécurité sur admin. (CSP, HSTS, X-Content-Type-Options) via `.htaccess`/config Passenger ; `admin.` non indexé (robots.txt `Disallow`).
2. **Contenu réel** : Timothée saisit le contenu efolio (accueil FR/EN, projets, parcours, compétences, contact) **uniquement via le dashboard**, Emmanuel ne touche pas au contenu. Épreuve du besoin « autonomie ».
3. **Prod** : DNS `timothee-consulting.fr` + `admin.timothee-consulting.fr` pointés sur o2switch (déjà le cas) ; premier déploiement complet ; health check quotidien (GitHub Actions ping `/health` + page d'accueil 200).
4. **Mémoire projet** : réécrire `aidd_docs/memory/` — `architecture.md` (Astro + Keystatic + pipeline, plus de DDD PHP), `deployment.md` (deux flux : code par push SSH local, contenu par cron pull ; gotcha corrigé : o2switch joint GitHub, GitHub ne joint pas o2switch), `database.md` → `content.md` (markdown + git, plus de MariaDB), `auth.md` (OAuth GitHub + 2FA), `testing.md` (vitest + astro check + biome), `ecosystem.md`, `installation.md` (Node 22, npm, pas de Docker/compose PHP), `project-brief.md`, `design.md`, `vcs.md` (repo privé, commits anglais), `codebase-map.md`. Supprimer `coding-assertions.md` PHP ou le remplacer par les règles Node équivalentes.
5. **Nettoyage** : ancien dépôt Symfony archivé (non supprimé) ; CI du nouveau repo verte hebdo (`check:security`-équivalent : `npm audit`).

## Test acceptance criteria

| # | Critère |
| - | ------- |
| 1 | Timothée publie une modification de contenu seul, de bout en bout (login → édition → commit → public ≤ 3 min) |
| 2 | `admin.` : headers de sécurité présents, 2FA GitHub actif, robots.txt bloque l'indexation |
| 3 | Site public : 200, FR/EN, zéro ressource externe, Lighthouse accessibilité 100 |
| 4 | `aidd_docs/memory/` ne mentionne plus Symfony/MariaDB/Redis comme socle actif ; le gotcha GitHub est corrigé |
| 5 | `npm audit` sans vulnérabilité haute/critique en CI |
