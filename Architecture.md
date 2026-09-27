# Architecture

## Vue d'ensemble

```
Internet → reverse proxy → client (nginx) ─┬─ /       → fichiers statiques Angular
                                           └─ /api/*  → server:3000 → MySQL
                                                        (préfixe /api retiré)
```

- **Une seule origine** : le front et l'API partagent le domaine, le navigateur ne fait aucune requête cross-origin. `FRONT_BASE_URL` est cette origine ; les liens partagés sont construits à partir d'elle, aucun domaine n'est figé dans le bundle front.
- Le conteneur `server` ne publie aucun port : seul nginx l'atteint.
- CORS ne sert qu'aux clients d'une autre origine : l'extension (`chrome-extension://`) et les clients utilisant une URL absolue.

| Dossier | Contenu |
|---|---|
| `server/` | API Express (TypeScript), migrations SQL (`migrations/`), runner (`scripts/migrate.mjs`), tests d'intégration |
| `client/` | SPA Angular + Ionic, config nginx (`nginx/`) |
| `extension/` | extension Chrome |
| `e2e/` | tests Playwright |
| `deploy/` | fichiers Compose, config Alloy |
| `api/` | collection Postman |
| `scripts/` | outillage du dépôt (synchronisation des versions) |

## nginx (`client/nginx/`)

- `location ^~ /api/` : retire `/api`, transmet à `server:3000`. Le `^~` empêche la règle des assets statiques (regex) de capter une route d'API finissant en `.js`.
- `/api` sans slash → `308` vers `/api/`.
- Résolution DNS Docker à chaque requête (`resolver 127.0.0.11`) : un redéploiement du serveur ne provoque pas de `502`.
- `client_max_body_size 1m`, aligné sur le parseur JSON du serveur.
- En-têtes de sécurité (`security-headers.conf`) inclus sur chaque `location` statique, **jamais sur `/api`** (helmet s'en charge).
- `robots.txt` servi par nginx : pages publiques autorisées, API, `/redeem/` et pages connectées interdites.
- Repli SPA sur la **liste des routes Angular** (à tenir alignée sur `app.routes.ts`) : elles reçoivent `index.html` en `200`. Toute autre URL reçoit `index.html` en `404` (vrai 404 pour les moteurs, page « introuvable » pour l'utilisateur).
- Pages publiques (`/`, `/auth`, `/legal`, `/privacy`) : en-tête `Link: <…>; rel="canonical"` construit depuis l'hôte de la requête, sans paramètres.

## Serveur (`server/src/`)

| Dossier | Rôle |
|---|---|
| `main.ts`, `app.ts` | démarrage, assemblage des middlewares |
| `config/` | variables d'environnement validées par zod (`env.ts`), pool MySQL (`database.ts`), origines autorisées (`origins.ts`) |
| `middleware/` | authentification, session, CSRF, IP client, quotas, gestion d'erreurs |
| `modules/<domaine>/` | `users`, `links`, `tokens` |
| `jobs/` | purge horaire des liens terminaux |
| `shared/` | crypto, dates, logger, types et erreurs |

Chaque module suit le même découpage :

```
*.routes.ts  →  *.controller.ts  →  *.service.ts  →  *.store.ts
 (URL, auth)    (validation zod,     (règles métier)   (SQL, mysql2)
                 réponse HTTP)
```

Les schémas de validation sont dans `*.schema.ts`. Les routes des PAT sont montées dans `user.routes.ts`.

### Ordre des middlewares (`app.ts`)

L'ordre est porteur de sens ; le modifier change les codes de retour.

1. `GET /health` - avant tout le reste : joignable en maintenance, hors quota.
2. `request_id` de corrélation, résolution de l'IP client, log HTTP.
3. helmet, parseur JSON (1 Mo), cookies.
4. CORS.
5. Maintenance (`503`), puis quota global (`429`).
6. Anti-CSRF.
7. Routeurs `/users`, `/links`, puis `404` JSON, puis gestionnaire d'erreurs.

### Erreurs

Un service lève une sous-classe d'`AppError` (`shared/types.ts`) ; `errorHandler` la convertit en enveloppe `{ error: { code, message } }`. Les erreurs non prévues donnent un `500` sans détail (message visible en développement uniquement).

### Ajouter une route

1. Schéma zod dans `<module>.schema.ts`.
2. Requête SQL dans le store, logique dans le service, contrôleur qui valide et répond.
3. Déclaration dans `<module>.routes.ts` avec ses middlewares d'authentification (`sessionAuth`, ou `authEither` + `requireAuth(méthodes, scopes)`).
4. Tests d'intégration dans `server/tests/` (voir [[Tests et usine]]).
5. Mettre à jour [[API Utilisateurs]] ou [[API Liens]] **et** la [[Collection Postman]].

## Front

Voir [[Front-end]].
