---
status: pending
---

# Instruction: Contact (endpoint API + SMTP o2switch)

## Objectif

Formulaire de contact fonctionnel sans service externe : le front statique poste vers `/api/contact` exposé par l'app admin Node (même process que Keystatic), qui valide, rate-limite et envoie le mail via SMTP o2switch.

## Tasks to do

1. **Endpoint** : route Astro server `src/pages/api/contact.ts` (POST JSON : nom, email, message) — validation Zod, honeypot (champ caché), rate limit par IP (ex. 5 requêtes / 10 min, en mémoire process — suffisant pour un efolio), CORS restreint à `https://timothee-consulting.fr`.
2. **Mail** : envoi synchrone via SMTP o2switch (variables d'env `SMTP_HOST/PORT/USER/PASS`), template texte simple, adresse de réception fixe.
3. **Formulaire front** : composant Astro avec un peu de JS vanilla (fetch POST), états envoi/erreur/succès, `connect-src https://admin.timothee-consulting.fr` dans la CSP.
4. **Tests** : vitest sur la validation + rate limit (handler testé hors réseau).

## Test acceptance criteria

| # | Critère |
| - | ------- |
| 1 | POST valide → 200 + mail reçu (DevMailer/mailpit en local, SMTP o2switch en prod) |
| 2 | Payload invalide (email faux, message vide) → 400 avec erreurs |
| 3 | 6 requêtes rapides depuis une IP → la 6e est 429 |
| 4 | Honeypot rempli → 200 factice, aucun mail envoyé |
