# API Utilisateurs

Routes `/users`. Authentification, erreurs et quotas : voir [[API]].

## Inscription

L'inscription se fait en deux appels ; elle n'ouvre pas de session.

### `POST /users/mfa/generate` - public

```json
{ "email": "alice@example.com" }
```

**200** `{ "provisioning_uri": "otpauth://totp/…", "secret": "BASE32…" }` - URI à afficher en QR code (issuer `SecretLink`, `SecretLink Dev` hors production).
Erreurs : `409 CONFLICT` (e-mail pris), `429`.

### `POST /users/signup` - public

```json
{ "email": "alice@example.com", "password": "…", "totp_secret": "BASE32…", "totp_code": "123456" }
```

| Champ | Contrainte |
|---|---|
| `email` | e-mail, 320 caractères max |
| `password` | 8 à 128 caractères |
| `totp_secret` | le `secret` de `/mfa/generate` |
| `totp_code` | 6 chiffres, valide pour ce secret |

**201** `{ "user": { … }, "recovery_codes": ["ABCDE-FGHIJ", …] }` - 8 codes, renvoyés **une seule fois**.
Erreurs : `400 VALIDATION_ERROR` (dont code TOTP faux), `409 CONFLICT`, `429`.

## Connexion

### `POST /users/login` - public

```json
{ "email": "alice@example.com", "password": "…" }
```

**200**, deux cas :

- `{ "mfa_required": true, "pre_auth_token": "eyJ…" }` - jeton valable 5 minutes, à passer à `/mfa/verify`. Aucun cookie.
- `{ "mfa_required": false, "user": { … } }` - appareil de confiance reconnu (cookie `tdc`) : cookies `sid` et `XSRF-TOKEN` posés directement.

Erreurs : `401 UNAUTHORIZED` (e-mail inconnu ou mot de passe faux, indistinctement), `429`.

### `POST /users/mfa/verify` - public

```json
{ "pre_auth_token": "eyJ…", "totp_code": "123456", "remember_device": false }
```

Exactement un de `totp_code` ou `recovery_code` (avec ou sans tiret, casse indifférente). Un code de récupération est consommé.

**200** : l'utilisateur ; cookies `sid` et `XSRF-TOKEN`, plus `tdc` si `remember_device: true` (30 jours par défaut).
Erreurs : `400` (aucun ou les deux codes), `401 UNAUTHORIZED` (code ou jeton invalide), `401 PRE_AUTH_EXPIRED` (recommencer au login), `429`.

## Compte - session obligatoire

| Route | Effet | Réponse |
|---|---|---|
| `GET /users/me` | profil `{ id, email, created_at, email_verified_at }` | 200 |
| `POST /users/logout` | efface `sid` et `XSRF-TOKEN` | 204 |
| `POST /users/password` `{ current_password, new_password }` | nouveau mot de passe (8 à 128) ; **toutes les autres sessions sont invalidées**, une nouvelle est émise pour l'appelant | 204 |
| `POST /users/mfa/recovery-codes` | 8 nouveaux codes, les anciens sont invalidés | 200 `{ recovery_codes }` |
| `DELETE /users/me/purge` | supprime les PAT révoqués et les liens terminaux (utilisés, supprimés, expirés) ; conserve le reste | 204 |
| `DELETE /users/me` | supprime le compte et **toutes** ses données, efface les cookies | 204 |

Erreur spécifique : `401 INVALID_CURRENT_PASSWORD` sur `/password` - la session courante reste valide.

## Tokens d'API (PAT) - session obligatoire

### `POST /users/tokens`

```json
{ "label": "import-rh", "scopes": ["links:read", "links:write"] }
```

- `label` facultatif, 128 caractères au plus : vide → `null`, plus long → `400`.
- `scopes` parmi `links:read`, `links:write`, `links:delete` ; absent ou vide → les trois. Scope inconnu → `400`.

**201** :

```json
{
  "token": "…",
  "token_preview": "a1b2c3",
  "pat": { "id": 42, "label": "import-rh", "scopes": ["links:read", "links:write"], "created_at": "…", "revoked_at": null }
}
```

`token` n'est renvoyé **qu'ici** ; `token_preview` en donne les 6 derniers caractères.

### `GET /users/tokens`

**200** : liste des PAT de l'utilisateur, révoqués compris, du plus récent au plus ancien. Le token n'y figure jamais.

### `DELETE /users/tokens/{id}`

**204**, y compris si le PAT était déjà révoqué (la date de révocation d'origine est conservée).
Erreurs : `400` (`id` non entier positif), `404` (inconnu ou appartenant à un autre utilisateur).
