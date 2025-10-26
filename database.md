# Modèle de données

```mermaid
erDiagram
    USERS {
        bigint id
        varchar(320) email
        varbinary(255) password_hash
        datetime password_changed_at
        datetime email_verified_at
        datetime created_at
        datetime updated_at
    }

    API_TOKENS {
        bigint id
        bigint user_id
        char(64) token_hash
        varchar(128) label
        json scopes
        datetime created_at
        datetime revoked_at
    }

    AUDITS {
        bigint id
        bigint owner_user_id
        varchar(320) item_id
        bigint link_id
        enum event_type
        char(64) ip_hash
        varchar(512) user_agent
        datetime at
    }

    ITEMS {
        bigint id
        bigint owner_user_id
        varchar(320) item_id
        datetime created_at
    }

    LINKS {
        bigint id
        bigint owner_user_id
        varchar(320) item_id
        char(43) link_token
        longblob cipher_text
        varbinary(12) nonce
        int key_version
        datetime created_at
        datetime expires_at
        datetime used_at
        datetime deleted_at
    }

    API_TOKENS }o--|| USERS : "user_id → id"
    AUDITS }o--|| ITEMS : "item_id → id"
    AUDITS }o--|| LINKS : "link_id → id"
    AUDITS }o--|| USERS : "owner_user_id → id"
    ITEMS }o--|| USERS : "owner_user_id → id"
    LINKS }o--|| USERS : "owner_user_id → id"
    LINKS }o--|| ITEMS : "item_id → id"
````

---

## 📖 Description des tables

### 🧍 `USERS`

Contient les comptes utilisateurs.

| Champ                       | Type           | Description                                 |
| --------------------------- | -------------- |---------------------------------------------|
| `id`                        | bigint         | Identifiant unique                          |
| `email`                     | varchar(320)   | Adresse e-mail (unique)                     |
| `password_hash`             | varbinary(255) | Hash du mot de passe (argon2id)             |
| `password_changed_at`       | datetime       | Date du dernier changement de mot de passe  |
| `email_verified_at`         | datetime       | Vérification d’adresse e-mail (si utilisée) |
| `created_at` / `updated_at` | datetime       | Métadonnées de création et mise à jour      |

---

### 🔑 `API_TOKENS`

Stocke les **Personal Access Tokens (PAT)**.

| Champ        | Type         | Description                                               |
| ------------ | ------------ | --------------------------------------------------------- |
| `user_id`    | bigint       | Lien vers `USERS`                                         |
| `token_hash` | char(64)     | Empreinte SHA256 du PAT                                   |
| `label`      | varchar(128) | Nom donné par l’utilisateur                               |
| `scopes`     | JSON         | Liste des permissions (`links:read`, `links:write`, etc.) |
| `revoked_at` | datetime     | Si renseigné, token révoqué                               |

> ⚠️ Les tokens **ne sont jamais stockés en clair**.

---

### 📦 `ITEMS`

Table d’indexation logique des “identifiants métiers” (`item_id`), généralement des adresses e-mail de destinataires.

| Champ           | Type         | Description                                          |
| --------------- | ------------ | ---------------------------------------------------- |
| `owner_user_id` | bigint       | Propriétaire du lien (créateur)                      |
| `item_id`       | varchar(320) | Identifiant unique du secret (ex: `bob@example.com`) |
| `created_at`    | datetime     | Date de création                                     |

> Un `item_id` ne peut exister qu’une fois par utilisateur pour un lien actif.
> Lorsqu’un lien est supprimé ou expiré, un nouveau peut être créé pour le même `item_id`.

---

### 🕵️ `AUDITS`

Journalisation des actions liées aux liens : création, lecture, suppression, etc.

| Champ           | Type         | Description                                                     |
| --------------- | ------------ | --------------------------------------------------------------- |
| `owner_user_id` | bigint       | Utilisateur propriétaire du lien                                |
| `item_id`       | varchar(320) | Identifiant du secret                                           |
| `link_id`       | bigint       | Référence vers la table `LINKS`                                 |
| `event_type`    | enum         | Type d’événement (`CREATE`, `REDEEM`, `DELETE`, `EXPIRE`, etc.) |
| `ip_hash`       | char(64)     | Hash de l’adresse IP pour respect de la vie privée              |
| `user_agent`    | varchar(512) | Chaîne user-agent du navigateur client                          |
| `at`            | datetime     | Date/heure de l’événement                                       |

> Ces journaux permettent un audit minimal sans compromettre les données sensibles.

---

### 🔗 `LINKS`

Table centrale du service.

| Champ           | Type          | Description                                            |
| --------------- | ------------- | ------------------------------------------------------ |
| `owner_user_id` | bigint        | Créateur du lien                                       |
| `item_id`       | varchar(320)  | Identifiant du secret lié (clé étrangère vers `ITEMS`) |
| `link_token`    | char(43)      | Jeton unique utilisé dans l’URL                        |
| `cipher_text`   | longblob      | Secret chiffré                                         |
| `nonce`         | varbinary(12) | IV utilisé pour le chiffrement                         |
| `key_version`   | int           | Version de la clé utilisée pour chiffrer               |
| `expires_at`    | datetime      | Expiration du lien                                     |
| `used_at`       | datetime      | Lecture du secret                                      |
| `deleted_at`    | datetime      | Suppression ou révocation du lien                      |

> Une fois un lien “redeemed”, le champ `cipher_text` est supprimé et `used_at` renseigné.
> Les liens expirés sont marqués `deleted_at` mais conservés pour audit.

---

## 🧩 Relations entre tables

| Relation             | Description                                               |
| -------------------- | --------------------------------------------------------- |
| `USERS → API_TOKENS` | Un utilisateur peut avoir plusieurs PAT                   |
| `USERS → ITEMS`      | Un utilisateur crée plusieurs `ITEMS`                     |
| `ITEMS → LINKS`      | Un `ITEM` peut être lié à plusieurs `LINKS` (historiques) |
| `LINKS → AUDITS`     | Chaque lien génère plusieurs événements d’audit           |
| `USERS → AUDITS`     | Traçabilité des actions d’un utilisateur                  |
