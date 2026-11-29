# Installation — setup local from scratch

Projet : site efolio statique Astro + dashboard custom Node pour `timothee-consulting.fr`.

## Prérequis (macOS)

```bash
brew install node@22        # ou nvm ; .nvmrc épingle la version
node -v                     # 22.x
npm -v
```

Un seul gestionnaire de paquets : **npm** (lockfile `package-lock.json` commité).

## Application

```bash
git clone <repo code privé>
cd timothee-consulting.fr
npm ci
npm run dev                 # astro dev → http://localhost:4321 (front + admin en dev)
```

- `.env.example` → `.env` local (jamais commité) : secrets OAuth GitHub (client id/secret), secret de session, SMTP (DevMailer/mailpit en local).
- Le contenu local : cloner le repo `contenu` à côté, symlink `src/content → ../contenu/pages`, ou variable `CONTENT_DIR`.

## Qualité

```bash
npm run check               # biome check + astro check
npm test                    # vitest
npm run build               # build statique → dist/
```

## Arrêt

Pas de Docker/compose (le socle Symfony/compose est supprimé au reset 2026-11-28). Tout tourne en local avec Node.
