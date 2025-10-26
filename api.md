# SecretLink API

## 🔐 Authentification

Deux modes :
1. **Session utilisateur** (cookie)
    - Utilisée par l’interface Angular/Ionic.
2. **PAT (Personal Access Token)**
    - Pour appels automatisés via API.

---

## 👤 Utilisateurs

### POST /secretLink/users/signup
Crée un nouvel utilisateur.
```json
{
  "email": "alice@example.com",
  "password": "mypassword"
}
````

### POST /secretLink/users/login

Authentifie l’utilisateur et crée une session cookie.

### GET /secretLink/users/me

Retourne les infos utilisateur (email, date de création…).

### POST /secretLink/users/password

Change le mot de passe.

```json
{
  "current_password": "old",
  "new_password": "new"
}
```

### DELETE /secretLink/users/me

Supprime le compte, **les liens**, **les items** et **les PAT** associés.

---

## 🔑 Tokens personnels (PAT)

### POST /secretLink/users/tokens

Crée un PAT avec des permissions.

```json
{
  "label": "bulk-import",
  "scopes": ["links:read", "links:write", "links:delete"]
}
```

Réponse :

```json
{
  "token": "sl_pat_abc123...",
  "label": "bulk-import"
}
```

### GET /secretLink/users/tokens

Liste les tokens actifs.

### DELETE /secretLink/users/tokens/:id

Révoque un PAT.

---

## 🔗 Liens secrets

### POST /secretLink/links

Crée un ou plusieurs liens.

```json
[
  { "item_id": "bob@example.com", "secret": "vpn-BOB", "ttl_days": 7 }
]
```

Réponse :

```json
[
  {
    "item_id": "bob@example.com",
    "link_token": "xyraV6CPHodZpe8x...",
    "expires_at": "2025-10-30T12:00:00Z",
    "status": "created"
  }
]
```

#### ⚙️ Règles :

* `item_id` **unique** par utilisateur pour les liens actifs.
  → Une nouvelle création remplace l’ancienne si l’ancien lien est **supprimé ou expiré**.
* TTL optionnel (`ttl_days`, 0 = illimité)
* Chiffrement AES avec nonce + version de clé

---

### GET /secretLink/links/status

Retourne la liste et l’état des liens :

* `active`, `used`, `deleted`, `expired`

---

### DELETE /secretLink/links/:token

Supprime le lien (`deleted_at` renseigné, secret supprimé).

---

### GET /secretLink/links/redeem/:token

Révèle le secret associé (usage unique).

Réponse :

```json
{
  "item_id": "bob@example.com",
  "secret": "vpn-BOB"
}
```

* Si expiré → `410 Gone`
* Si inexistant → `404 Not Found`
* Si déjà utilisé → `410 Gone`

---

## 🧾 Audits

> Les journaux d’audit sont créés automatiquement lors de :
>
> * la création de lien (`CREATE`)
> * la lecture (`REDEEM`)
> * la suppression (`DELETE`)
> * l’expiration (`EXPIRE`)

Chaque événement contient :

* `owner_user_id`
* `item_id`
* `link_id`
* `event_type`
* `ip_hash` et `user_agent`
* `at` (timestamp)

Les `AUDITS` ne sont pas exposés directement via API (usage interne et monitoring).

---

## Codes d’erreur

| Code | Description            |
| ---- | ---------------------- |
| 400  | Requête invalide       |
| 401  | Non authentifié        |
| 403  | Accès refusé           |
| 404  | Introuvable            |
| 410  | Lien expiré ou utilisé |
| 429  | Trop de requêtes       |
| 500  | Erreur interne         |
