# Auto-hébergement

SecretLink se déploie avec Docker Compose à partir des images publiées sur GHCR, pour `linux/amd64` et `linux/arm64` (Raspberry Pi 64 bits compris) :

- `ghcr.io/nicolegrimpeur/secretlink-server`
- `ghcr.io/nicolegrimpeur/secretlink-client`

Versions disponibles : [releases du dépôt](https://github.com/nicolegrimpeur/SecretLink/releases).

## Ce que démarre `deploy/docker-compose.yml`

| Service | Rôle |
|---|---|
| `db` | MySQL, données dans le volume externe `secretlink-db-data` |
| `migrate` | applique les migrations de schéma puis s'arrête ; `server` attend qu'il ait réussi |
| `server` | API Express, non exposée |
| `client` | nginx : sert le front et transmet `/api` au serveur - **seul point d'entrée**, port 80 |
| `alloy` | facultatif : expédie les logs vers un Loki sur l'hôte (voir [[Observabilité]]) |

Aucun port n'est publié : un reverse proxy (Traefik, Dokploy…) doit router le domaine vers le service `client`, sur le port 80, et porter le HTTPS.

## Installation

Depuis le dossier `deploy/` d'un clone du dépôt :

```bash
docker volume create secretlink-db-data
cp .env.example .env      # puis renseigner les valeurs ci-dessous
docker compose pull
docker compose up -d
```

## Variables (`deploy/.env`)

| Variable | Obligatoire | Rôle |
|---|---|---|
| `SECRETLINK_TAG` | oui | version des images, sans `v` (ex. `1.2.3`) - jamais `latest` |
| `FRONT_BASE_URL` | oui | origine publique (`https://secret.example.com`) ; sert à construire les liens partagés |
| `MASTER_KEY_V1` | oui | clé de chiffrement des secrets, 64 caractères hexadécimaux (`openssl rand -hex 32`) |
| `SESSION_SECRET` | oui | signature des sessions, 32 caractères min. (`openssl rand -base64 32`) |
| `IP_HMAC_SECRET` | oui | pseudonymisation des IP et e-mails dans les logs, 32 caractères min. |
| `MYSQL_USER`, `MYSQL_PASSWORD` | oui | compte MySQL de l'application (pas `root`) |
| `TRUST_PROXY` | non (2) | nombre de proxys devant le serveur, **nginx compris** - tableau des topologies dans `.env.example` |
| `ALLOWED_EXTENSION_IDS` | non | identifiants d'extension Chrome acceptés ; vide = toutes |
| `ALLOWED_ORIGINS` | non | origines supplémentaires pour des clients sur une autre origine |
| `CLOUDFLARE_IPS` | non | remplace les plages Cloudflare intégrées ; un CIDR invalide bloque le démarrage |
| `LOG_LEVEL` | non (`info`) | niveau de log pino |
| `MAINTENANCE_MODE` | non (0) | `1` ferme l'API (`503`), sauf `/health` |
| `KEY_VERSION` | non (1) | version de clé enregistrée avec chaque lien |

⚠️ **`MASTER_KEY_V1` ne doit jamais changer ni se perdre** : sans elle, aucun secret stocké ne peut plus être déchiffré. La sauvegarder à part.

⚠️ **`TRUST_PROXY`** mal réglé fausse la résolution de l'IP : trop bas, tous les visiteurs partagent un même quota ; trop haut, un client peut forger son IP. Le vérifier après tout changement de topologie (méthode dans `.env.example`).

## Mise à jour et retour arrière

Changer `SECRETLINK_TAG`, puis :

```bash
docker compose pull
docker compose up -d
```

Les migrations s'appliquent seules au démarrage. Revenir en arrière consiste à remettre la version précédente ; une migration déjà appliquée n'est toutefois pas annulée.

### Changement de version de MySQL

La version de MySQL est fixée dans `deploy/docker-compose.db.yml` et suit donc le dépôt. Au premier démarrage sur une série plus récente, MySQL met à niveau le volume en place (quelques secondes, visible dans `docker compose logs db`). **Cette mise à niveau est irréversible** : l'ancienne image ne relit plus le volume.

- Faire un `mysqldump` juste avant (voir [Sauvegarde](#sauvegarde)) : c'est le seul retour arrière possible.
- Ne pas sauter de série LTS : passer par chacune.

## Sauvegarde

À sauvegarder : le volume `secretlink-db-data` (ou un `mysqldump` de la base `secretLink`) **et** `deploy/.env`. L'un sans l'autre ne permet pas de restaurer les secrets.

```bash
docker compose exec -T db sh -c 'mysqldump --single-transaction --set-gtid-purged=OFF --no-tablespaces \
  --loose-skip-masking-policies -u"$MYSQL_USER" -p"$MYSQL_PASSWORD" secretLink' > secretlink-$(date +%F).sql
```

Les options évitent les privilèges globaux que le compte applicatif n'a pas. Restauration : `docker compose exec -T db sh -c 'mysql -u"$MYSQL_USER" -p"$MYSQL_PASSWORD" secretLink' < secretlink-AAAA-MM-JJ.sql`.
