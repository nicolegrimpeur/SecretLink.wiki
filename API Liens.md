# API Liens

Routes `/links`. Authentification, erreurs et quotas : voir [[API]].

## `link_url` et redeem

Chaque lien créé renvoie deux valeurs :

- `link_url` (`https://<domaine>/redeem/<link_token>`) : la **page** à transmettre au destinataire. L'ouvrir ne consomme rien.
- `link_token` : à passer à `GET /links/redeem/{link_token}` pour récupérer le secret en JSON (ce que fait la page, ou un script).

Le `link_token` n'est connu qu'à la création : les liens se gèrent ensuite par leur `item_id`.

## `POST /links` - public

Lien anonyme, 7 jours.

```json
{ "secret": "vpn-ALICE" }
```

`secret` : 1 à 64 caractères.

**201** :

```json
{ "result": { "item_id": "", "status": "created", "link_token": "…", "link_url": "https://…/redeem/…", "expires_at": "…", "error": null } }
```

## `POST /links/bulk` - session ou PAT `links:write`

Tableau de 1 à 1000 éléments :

```json
[
  { "item_id": "alice@example.com", "secret": "vpn-ALICE", "ttl_days": 7 },
  { "item_id": "bob@example.com", "secret": "enc:…", "ttl_days": 0.5, "passphrase_hash": "9f86d0…" }
]
```

| Champ | Contrainte |
|---|---|
| `item_id` | 1 à 320 caractères, **votre** identifiant, unique parmi vos liens actifs |
| `secret` | 1 à 4096 caractères. Pour un secret chiffré côté client (`enc:…`, avec `passphrase_hash`), la limite porte sur le clair : le payload peut atteindre 16 454 caractères |
| `ttl_days` | 0 à 365, décimales acceptées ; **absent ou 0 = sans expiration** |
| `passphrase_hash` | facultatif, SHA-256 hexadécimal minuscule de la passphrase (voir [[Sécurité et conformité]]) |

Un tableau invalide (vide, trop long, champ hors contrainte) → `400 VALIDATION_ERROR` pour tout le lot.

**201**, toujours, même si des éléments échouent - chaque résultat, dans l'ordre de la requête, porte son `status` :

```json
{ "results": [
  { "item_id": "alice@example.com", "status": "created", "link_token": "…", "link_url": "…", "expires_at": "…", "error": null },
  { "item_id": "bob@example.com", "status": "duplicate_item_id", "link_token": null, "link_url": null, "expires_at": "…", "error": null }
] }
```

| `status` | Cas |
|---|---|
| `created` | lien créé |
| `duplicate_item_id` | un lien actif existe déjà pour cet `item_id` ; `expires_at` est le sien |
| `invalid_item_id` | `item_id` vide après suppression des espaces ; `error: "Bad payload"` |

Renvoyer le même lot ne crée donc pas de doublon.

## `GET /links/status` - session ou PAT `links:read`

Paramètres facultatifs, en ISO 8601 avec heure et fuseau (`2026-01-01T00:00:00Z`) :

- `since` : `created_at >= since` ;
- `until` : `created_at < until`.

Une date sans heure ou illisible → `400 VALIDATION_ERROR`.

**200** : jusqu'à 10 000 liens, du plus récent au plus ancien. Jamais de secret ni de token.

```json
[ { "item_id": "alice@example.com", "created_at": "…", "expires_at": "…", "used_at": null, "deleted_at": null } ]
```

Statut d'un lien : `deleted_at` renseigné → supprimé ; sinon `used_at` → utilisé ; sinon `expires_at` passé → expiré ; sinon actif.

## `DELETE /links/by-item/{item_id}` - session ou PAT `links:delete`

Supprime le lien non utilisé et non supprimé portant cet `item_id` (expiré compris) et efface son secret. Encoder l'`item_id` dans l'URL (`bob%40example.com`).

**204**. `404` si aucun lien de ce type ne vous appartient.

## `GET /links/redeem/{link_token}` - public

Renvoie le secret **et le détruit**.

- `pass` (query, facultatif) : SHA-256 hexadécimal de la passphrase, pas la passphrase. Vide ou répété = absent.

**200** :

```json
{ "item_id": "alice@example.com", "secret": "vpn-ALICE", "redeemed_at": "…" }
```

Un secret protégé par passphrase arrive encore chiffré (`enc:…`) : c'est au client de le déchiffrer.

| Statut | Cas |
|---|---|
| `403 PASSPHRASE_REQUIRED` | lien protégé, `pass` absent |
| `403 INVALID_PASSPHRASE` | mauvais `pass` - **le lien n'est pas consommé** |
| `404 NOT_FOUND` | token inconnu |
| `410 LINK_GONE` | déjà utilisé, supprimé ou expiré |
| `429 RATE_LIMITED` | quota partagé avec `POST /links` |
