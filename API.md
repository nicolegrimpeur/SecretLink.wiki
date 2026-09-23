# API

Concepts communs à toutes les routes. Détail des routes : [[API Utilisateurs]] et [[API Liens]].

## Base URL

`https://<domaine>/api` - pour l'instance publique : `https://secret.nicob.ovh/api`. C'est la variable `base_url` de la [[Collection Postman]].

Les chemins de cette documentation sont relatifs à cette base (`/links/bulk` = `https://<domaine>/api/links/bulk`). nginx retire le préfixe `/api` avant de transmettre au serveur : les logs et le code serveur montrent donc `/links/bulk`.

Corps et réponses en JSON (`Content-Type: application/json`). `/api` sans slash final répond `308` vers `/api/`.

## Authentification

| | Session | PAT (Personal Access Token) |
|---|---|---|
| Obtention | `POST /users/login` puis `POST /users/mfa/verify` | créé depuis **Mon compte → Tokens** (ou `POST /users/tokens`) |
| Transport | cookie `sid` (HttpOnly, `Secure` en production, `SameSite=Lax`, 7 jours) | en-tête `Authorization: Bearer <token>` |
| Routes | toutes | uniquement `/links/bulk`, `/links/status`, `/links/by-item/*` |
| Droits | tous | selon les scopes du token |

- **Scopes** : `links:read` (statut), `links:write` (création), `links:delete` (suppression). Scope manquant → `403 FORBIDDEN`.
- Un PAT envoyé sur `/users/*` est ignoré → `401`.
- Si une requête porte à la fois une session valide et un PAT, **la session l'emporte**.
- Un changement de mot de passe invalide toutes les sessions antérieures.

### Protection CSRF (session uniquement)

Avec la session, le serveur pose aussi un cookie `XSRF-TOKEN` (lisible en JavaScript). Toute requête `POST`/`DELETE` qui porte le cookie `sid` **et** un en-tête `Origin` (donc venant d'un navigateur) doit :

- venir d'une origine autorisée, sinon `403 CSRF_ORIGIN_MISMATCH` ;
- renvoyer la valeur du cookie dans l'en-tête `X-XSRF-TOKEN`, sinon `403 CSRF_TOKEN_INVALID`.

Le front Angular le fait automatiquement. Les appels par PAT, anonymes, ou sans `Origin` (curl, scripts) ne sont pas concernés.

### Routes par type d'accès

| Accès | Routes |
|---|---|
| Public | `POST /users/signup`, `POST /users/login`, `POST /users/mfa/generate`, `POST /users/mfa/verify`, `POST /links`, `GET /links/redeem/{token}`, `GET /health` |
| Session | `GET /users/me`, `POST /users/logout`, `POST /users/password`, `DELETE /users/me/purge`, `DELETE /users/me`, `POST /users/mfa/recovery-codes`, `/users/tokens*` |
| Session ou PAT | `POST /links/bulk`, `GET /links/status`, `DELETE /links/by-item/{item_id}` |

## Dates

ISO 8601 en UTC, précision à la seconde : `2026-08-23T18:04:31.000Z`. Une date absente vaut `null`.

## Erreurs

```json
{ "error": { "code": "VALIDATION_ERROR", "message": "..." } }
```

Le `code` fait partie du contrat ; le `message` est indicatif et ne doit pas être interprété.

| Statut | Codes |
|---|---|
| 400 | `VALIDATION_ERROR` (corps ou paramètres invalides, y compris un corps non JSON), `INVALID_JSON`, `REQUEST_ABORTED`, `BAD_REQUEST` |
| 401 | `UNAUTHORIZED` (pas de session, session invalidée, PAT invalide ou révoqué, identifiants erronés), `INVALID_CURRENT_PASSWORD`, `PRE_AUTH_EXPIRED` |
| 403 | `FORBIDDEN` (scope manquant), `PASSPHRASE_REQUIRED`, `INVALID_PASSPHRASE`, `CORS_ORIGIN_NOT_ALLOWED`, `CSRF_ORIGIN_MISMATCH`, `CSRF_TOKEN_INVALID` |
| 404 | `NOT_FOUND` (ressource ou route inconnue, quelle que soit la méthode) |
| 405 / 409 | `METHOD_NOT_ALLOWED` / `CONFLICT` (e-mail déjà utilisé) |
| 410 | `LINK_GONE` (lien utilisé, supprimé ou expiré) |
| 413 | `PAYLOAD_TOO_LARGE` (corps > 1 Mo) |
| 415 | `UNSUPPORTED_CHARSET` (hors `utf-*`), `UNSUPPORTED_ENCODING`, `UNSUPPORTED_MEDIA_TYPE` |
| 429 | `RATE_LIMITED` |
| 500 | `INTERNAL_SERVER_ERROR` |
| 503 | `MAINTENANCE_MODE` |

## Quotas

Par adresse IP. En-têtes `RateLimit-*` sur chaque réponse, `Retry-After` sur le `429`.

| Routes | Limite |
|---|---|
| `POST /users/login`, `POST /users/mfa/verify` | 10 / 15 min, partagées |
| `POST /users/signup`, `POST /users/mfa/generate` | 5 / heure, partagées (une inscription en consomme 2) |
| `POST /links`, `GET /links/redeem/{token}` | 20 / 15 min, partagées |
| Toutes | 100 / min |

## Routes utilitaires et cas particuliers

- `GET /health` → `{ "status": "ok", "timestamp": "…" }`. Sans authentification, hors quota global et hors maintenance.
- **Maintenance** (`MAINTENANCE_MODE=1`) : tout répond `503 MAINTENANCE_MODE`, sauf `/health`.
- `OPTIONS` (préflight CORS) : `204`, ou `403 CORS_ORIGIN_NOT_ALLOWED` pour une origine non autorisée.
