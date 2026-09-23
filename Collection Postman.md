# Collection Postman

Le dépôt fournit une collection présentant les routes de base, dans `api/` :

- `SecretLink API.json` - la collection ;
- `SecretLink Environment.json` - l'environnement associé.

Sa version suit celle de l'application.

## Démarrage

1. Importer les deux fichiers dans Postman et sélectionner l'environnement **SecretLink**.
2. Pour une autre instance, remplacer `base_url` (qui inclut `/api`).
3. Créer un PAT depuis l'application (**Mon compte → Tokens**) et le coller dans la variable `pat`.

Les requêtes héritent de l'authentification `Bearer {{pat}}` de la collection, sauf celles qui n'en demandent pas.

## Contenu

| Dossier | Requêtes | Authentification |
|---|---|---|
| 1. Public | health, créer un lien anonyme, révéler un secret | aucune |
| 2. Liens (PAT) | création en masse, statut, suppression | PAT |
| 3. Compte (session navigateur) | connexion, validation MFA, profil, gestion des PAT, déconnexion | cookie de session, géré par Postman |

Le dossier 3 n'est utile que pour gérer son compte hors de l'interface : un PAT suffit pour tout le reste.

## Variables

| Variable | Rôle |
|---|---|
| `base_url` | URL de l'API, préfixe `/api` compris |
| `pat` | token d'API (masqué) |
| `link_token` | à reporter depuis la réponse de création, pour tester la révélation |
| `item_id` | identifiant utilisé par la suppression |
| `email`, `password`, `pre_auth_token`, `totp_code`, `pat_id` | dossier 3 uniquement |

Les variables ne sont pas chaînées automatiquement : reporter à la main `link_token`, `pre_auth_token` ou `pat_id` depuis la réponse précédente.

Détail de chaque route : [[API]], [[API Utilisateurs]], [[API Liens]].
