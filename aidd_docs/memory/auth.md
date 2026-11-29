# Auth

## Provider users : OAuth GitHub (custom, pas de CMS)

- GitHub OAuth App dédiée, callback `https://admin.timothee-consulting.fr/api/auth/callback`.
- Au callback : échange du code → token → vérification via l'API GitHub que le user est **collaborateur du repo privé `contenu`** (`GET /repos/{owner}/contenu/collaborators/{username}`). Non-collaborateur = refusé (403).
- Aucun mot de passe stocké nulle part. **2FA GitHub obligatoire** sur les comptes (Emmanuel admin, Timothée éditeur) — imposée côté GitHub.

## Session

- Session cookie **HttpOnly, Secure, SameSite=Lax**, signée côté serveur (secret en env sur o2switch). Stockage session en mémoire du process (2 users, suffisant).
- Middleware : toutes les routes de `admin.` exigent la session, sauf `/login` et `/api/auth/*`.
- Rate limit sur `/login`, `/api/auth/*` et toutes les API (`/api/save`, `/api/publish`, `/api/upload`, `/api/contact`…). CSRF token sur chaque POST.

## Sécurité périmétrique

- `admin.` non indexé (robots.txt `Disallow`), WAF o2switch (Tiger Protect : `.git` en 403, règles par défaut), HTTPS Let's Encrypt, headers (CSP, HSTS, X-Content-Type-Options).
- Le site public (statique) est isolé de l'admin : aucun process Node exposé côté public.
