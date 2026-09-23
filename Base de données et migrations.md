# Base de données et migrations

MySQL, InnoDB, `utf8mb4`, en UTC. Le schéma est défini **uniquement** par les migrations de `server/migrations/` : c'est la source de vérité, cette page en est un résumé.

## Modèle

```mermaid
erDiagram
    users ||--o{ trusted_devices : ""
    users ||--o{ recovery_codes : ""
    users ||--o{ api_tokens : ""
    users ||--o{ items : ""
    users ||--o{ links : ""
```

Toutes les tables filles référencent `users` en `ON DELETE CASCADE` : supprimer un utilisateur supprime tout le reste. `links` et `items` ne sont liées entre elles que par le couple (`owner_user_id`, `item_id`), sans clé étrangère.

| Table | Rôle | Points à connaître |
|---|---|---|
| `users` | comptes | `email` unique ; `password_hash` (Argon2id) nullable ; secret TOTP chiffré (`totp_secret_cipher`, `totp_secret_nonce`) ; `password_changed_at` invalide les sessions antérieures |
| `trusted_devices` | « se souvenir de cet appareil » | SHA-256 du cookie `tdc` (unique), `expires_at` ; purge des expirés à chaque connexion |
| `recovery_codes` | codes MFA à usage unique | SHA-256 du code normalisé ; `used_at` renseigné à l'usage ; régénération = suppression des anciens |
| `api_tokens` | PAT | SHA-256 du token (unique), `label` nullable, `scopes` en JSON, `revoked_at` |
| `items` | **verrou** d'unicité : un seul lien actif par (`owner_user_id`, `item_id`) | ligne supprimée dès que le lien devient terminal, ce qui libère l'`item_id` |
| `links` | liens et secrets chiffrés | SHA-256 du `link_token` (unique, le token n'est jamais stocké) ; `cipher_text` + `nonce` + `key_version` ; `passphrase_hash` (Argon2id) ; `expires_at` nul = sans expiration |

**Utilisateur anonyme** : la migration initiale crée l'utilisateur `id = 1`, sans mot de passe, propriétaire des liens anonymes (`POST /links`). Il ne peut pas se connecter et ne doit pas être supprimé.

**Cycle de vie d'un lien** : à l'usage, `used_at` est renseigné et `cipher_text` vidé ; à la suppression, `deleted_at` ; à l'expiration, rien n'est marqué mais le secret est purgé. La ligne `links` reste pour le suivi, sans donnée sensible. Détail des purges : [[Sécurité et conformité]].

Les événements (création, lecture, connexion…) ne sont pas en base : ils sont dans les logs ([[Observabilité]]).

## Migrations

### Créer

Un fichier `server/migrations/<horodatage>_<description>.sql`, par exemple `20260910093000_ajout_colonne_x.sql`. Les fichiers s'appliquent dans l'ordre alphabétique de leur nom.

- **Ne jamais modifier une migration déjà appliquée** : elle ne serait pas rejouée. Corriger par une nouvelle migration.
- Le DDL MySQL n'est pas transactionnel : une migration interrompue reste à moitié appliquée. Écrire des instructions rejouables quand c'est possible (`IF NOT EXISTS`…).

### Appliquer

| Contexte | Comment |
|---|---|
| Docker Compose (prod, dev, e2e) | automatique : le service `migrate` passe avant `server` |
| Base locale | `npm run db:migrate` (et `npm run db:migrate:status` pour lister) |
| Tests d'intégration | inclus dans `npm run integration:up` |

Le runner (`server/scripts/migrate.mjs`) lit les mêmes variables `MYSQL_*` que le serveur, attend la base jusqu'à 60 s, prend un verrou MySQL (deux exécutions simultanées ne se marchent pas dessus) et enregistre chaque fichier appliqué dans la table `schema_migrations`.

### Base existante

La migration initiale est en `CREATE TABLE IF NOT EXISTS` : sur une base qui a déjà le schéma, elle ne change rien et est simplement enregistrée comme appliquée.
