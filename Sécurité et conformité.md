# Sécurité et conformité

## Chiffrement des secrets

**Côté serveur, toujours** : AES-256-GCM avec `MASTER_KEY_V1`, nonce aléatoire de 12 octets. L'AAD lie le chiffré à son lien - `item_id:…|key_version:…|link_token:…|owner_user_id:…` : un chiffré recopié sur un autre lien ne se déchiffre pas. Seule `MASTER_KEY_V1` est utilisée ; `key_version` est enregistrée avec chaque lien.

**Côté navigateur, avec une passphrase** (bout en bout) :

```mermaid
sequenceDiagram
  participant F as Front
  participant S as Serveur
  F->>F: chiffre le secret (PBKDF2 + AES-GCM) → enc:…
  F->>S: POST /links/bulk (secret=enc:…, passphrase_hash=SHA-256(passphrase))
  S->>S: rechiffre (MASTER_KEY_V1), stocke Argon2id(passphrase_hash)
  F->>S: GET /links/redeem/{token}?pass=SHA-256(passphrase)
  S->>S: vérifie Argon2id, déchiffre → enc:…
  S->>F: secret=enc:…
  F->>F: déchiffre avec la passphrase
```

Le serveur ne voit jamais ni le secret ni la passphrase. Une fuite de la base ne suffit pas : il faut aussi `MASTER_KEY_V1`, et la passphrase pour les secrets chiffrés côté navigateur. Paramètres de chiffrement : [[Front-end]].

## Empreintes stockées

| Donnée | Stockage |
|---|---|
| Mot de passe | Argon2id |
| `passphrase_hash` reçu | Argon2id (sur le SHA-256 envoyé par le client) |
| PAT, cookie d'appareil de confiance, codes de récupération, `link_token` | SHA-256 |
| Secret TOTP | AES-256-GCM (`MASTER_KEY_V1`, AAD `totp:user_id:<id>`) |

## Sessions et MFA

- **Session** : JWT HS256 signé avec `SESSION_SECRET`, audience `session`, 7 jours, dans le cookie `sid`.
- **Pre-auth token** : JWT d'audience `pre-auth`, 5 minutes, renvoyé par `/users/login` après le mot de passe. Il n'ouvre **aucune** route : seul `/users/mfa/verify` l'accepte, et une session n'y est pas acceptée à sa place.
- Toute session émise avant le dernier changement de mot de passe est refusée.
- **TOTP** RFC 6238 (`otplib`), MFA obligatoire à chaque connexion hors appareil de confiance.
- **Codes de récupération** : 8 codes `XXXXX-XXXXX`, sans caractères ambigus, à usage unique.

| Cookie | Contenu | Attributs |
|---|---|---|
| `sid` | session | HttpOnly, `Secure` en production, `SameSite=Lax` |
| `XSRF-TOKEN` | jeton anti-CSRF | **lisible en JS** (le front le renvoie), `Secure` en production, `SameSite=Lax` |
| `tdc` | appareil de confiance, 32 octets aléatoires | HttpOnly, `Secure` en production, `SameSite=Lax`, 30 jours par défaut |

## Anti-CSRF (`middleware/csrf.ts`)

Concerne uniquement les requêtes `POST`/`DELETE` portant le cookie `sid` :

1. l'en-tête `Origin` doit être une origine autorisée → sinon `403 CSRF_ORIGIN_MISMATCH` ;
2. l'en-tête `X-XSRF-TOKEN` doit égaler le cookie `XSRF-TOKEN` → sinon `403 CSRF_TOKEN_INVALID`.

Exemptions, qu'un navigateur ne peut pas produire pour une attaque : pas de cookie `sid` (PAT, anonyme, inscription, connexion), pas d'en-tête `Origin` (curl, scripts), origine d'extension autorisée. Il n'existe pas de réglage pour désactiver la protection.

## CORS et origines autorisées

`config/origins.ts` est la source unique, commune à CORS et à l'anti-CSRF :

- `ALLOWED_ORIGINS` (vide = origines intégrées par défaut), plus toujours `FRONT_BASE_URL` ;
- origines `chrome-extension://` : toutes, ou seulement celles de `ALLOWED_EXTENSION_IDS` si renseigné. Épingler l'identifiant réduit la confiance déclarée, sans plus : une extension disposant d'un `host_permissions` sur l'API contourne CORS de toute façon.

Origine refusée → `403 CORS_ORIGIN_NOT_ALLOWED`. Le front web, servi sur la même origine, n'est pas concerné.

## En-têtes HTTP

- **nginx** (pages statiques) : CSP stricte avec `connect-src 'self'`, `X-Frame-Options: DENY`, `nosniff`, `Referrer-Policy`, `Permissions-Policy`, COOP. HSTS est porté par le reverse proxy.
- **helmet** (API) : CSP `default-src 'none'`, `frame-ancestors 'none'`, `Referrer-Policy: no-referrer`, CORP `same-site`, COOP `same-origin`. `/health` passe avant helmet.

Les deux jeux ne se superposent jamais : nginx n'ajoute rien sous `/api`.

## IP client

Sert aux quotas et au `ip_hash` des logs.

- Lue dans `X-Forwarded-For` selon `TRUST_PROXY` : nombre de proxys devant le serveur, **nginx compris** (2 en production derrière Cloudflare et Traefik, 1 en compose de dev, 0 en exposition directe ou derrière le proxy Angular). Détail dans `deploy/.env.example`.
- `CF-Connecting-IP` n'est retenu que si le pair appartient à une plage Cloudflare (intégrées, ou `CLOUDFLARE_IPS`) : un client ne peut pas le forger.

## Quotas

Tableau des limites : [[API]]. Stockage en mémoire, par processus : un déploiement à plusieurs instances demanderait un stockage partagé.

## Purge des secrets

| Moment | Effet |
|---|---|
| Redeem réussi | `used_at`, `cipher_text` et `passphrase_hash` effacés, `item_id` libéré |
| Suppression d'un lien | `deleted_at`, `cipher_text` effacé, `item_id` libéré |
| Redeem d'un lien expiré | secret effacé, `item_id` libéré, puis `410` |
| `GET /links/status` | purge des liens terminaux de l'utilisateur |
| Tâche planifiée | au démarrage puis toutes les heures : tous les liens terminaux, anonymes compris |

La ligne `links` est conservée pour le suivi, sans donnée sensible.

**Aperçus de liens** : `link_url` pointe vers une page qui ne récupère le secret qu'après une action explicite du destinataire. Un aperçu de messagerie ou un antivirus qui suit l'URL ne consomme donc pas le lien. Le `robots.txt` interdit en plus `/redeem/`.

## Autres mesures

- Validation zod de toutes les entrées (`*.schema.ts`) ; les clés inconnues sont ignorées.
- Scopes des PAT limités à `links:*`.
- Image serveur exécutée en utilisateur non privilégié (`node`), avec sonde `HEALTHCHECK` sur `/health`.
- Aucune donnée personnelle en clair dans les logs ([[Observabilité]]).
