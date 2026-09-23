# Observabilité

Le serveur écrit des logs JSON (pino) sur la sortie standard. En production, **Grafana Alloy** les collecte et les envoie à **Loki** ; on les consulte dans Grafana. Aucun événement n'est stocké en base.

```
secretlink-server (stdout JSON) → Alloy (socket Docker) → Loki (hôte, port 3100) → Grafana
```

## Pipeline Alloy (`deploy/alloy/config.alloy`)

- Découvre les conteneurs `secretlink-server` et `secretlink-client`, labels `container` et `service`.
- Extrait du JSON et promeut en labels : `level`, `context`, `event`.
- Ajoute `log_type` selon le contenu de la ligne : `http` si elle contient `"req":`, `app` si elle contient `"event":`. Les autres lignes (démarrage, erreurs, tâche planifiée) n'ont pas de `log_type`.
- Conserve la ligne JSON complète : `| json` fonctionne dans LogQL.

## Deux types de logs

| `log_type` | Contenu |
|---|---|
| `http` | une ligne par requête : `method`, `url` assainie (sans query string, segments de jeton remplacés par `[redacted]`), `statusCode`, `responseTime`, `request_id`, `ip_hash`. Aucun en-tête. `/health` n'est pas journalisé. |
| `app` | événements métier : `event`, `context`, `request_id`, `ip_hash`, `user_agent`, identifiant utilisateur et champs propres à l'événement |

`request_id` est commun à toutes les lignes d'une même requête (log HTTP et événements) : c'est la clé de corrélation. Il est interne et n'apparaît dans aucune réponse.

## Événements

| Événement | Champs spécifiques |
|---|---|
| `LINK_CREATED`, `LINK_REDEEMED`, `LINK_DELETED` | `owner_user_id`, `link_id` (jamais l'`item_id`, souvent un e-mail) |
| `USER_SIGNUP` | `email_hash` |
| `USER_LOGIN` | `email_hash`, `mfa_required` |
| `USER_MFA_VERIFIED`, `USER_LOGOUT`, `USER_PASSWORD_CHANGED`, `USER_RECOVERY_CODES_REGENERATED`, `USER_DATA_PURGED`, `USER_DELETED` | `user_id` |
| `PAT_CREATED` | `user_id`, `token_id`, `label`, `scopes` |
| `PAT_REVOKED` | `user_id`, `token_id` |
| `AUTH_SESSION_FAILED` (niveau debug) | session refusée avant essai d'un PAT |
| `CF_PEER_NOT_RECOGNISED` | `CF-Connecting-IP` reçu d'un pair hors des plages Cloudflare : usurpation ignorée, ou plages à mettre à jour via `CLOUDFLARE_IPS`. Émis une fois par pair. |

## Données personnelles

Ni IP ni e-mail en clair : `ip_hash` et `email_hash` sont des HMAC-SHA256 avec `IP_HMAC_SECRET` (impossible à inverser par force brute sans ce secret). L'IP hachée est celle du visiteur, résolue selon `TRUST_PROXY` et Cloudflare ([[Sécurité et conformité]]). Pour retrouver le hash de sa propre IP : `Get-IpHash.ps1`, à la racine du dépôt.

## Requêtes LogQL utiles

```logql
{container="secretlink-server", log_type="app", event="LINK_CREATED"} | json
{container="secretlink-server", log_type="http"} | json | res_statusCode >= 500
{container="secretlink-server", log_type="http"} | json | res_statusCode = 429
{container="secretlink-server"} | json | request_id = "<id>"
{container="secretlink-server"} | json | ip_hash = "<hash>"
```
