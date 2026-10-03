# Tests et usine

## Les trois niveaux

| Niveau | Ce qui est testé | Où | Infrastructure | Commande |
|---|---|---|---|---|
| Unitaire | composants et services Angular, isolés | `client/src/**/*.spec.ts` | aucune (Vitest + jsdom) | `npm run test:unit` |
| Intégration | l'API contre une vraie base : routes, codes de retour, SQL | `server/tests/` | MySQL seul (`deploy/docker-compose.integration.yml`) | `npm run test:integration` |
| End-to-end | l'application assemblée dans un navigateur | `e2e/tests/` | pile complète (`deploy/docker-compose.e2e.yml`) | `npm run test:e2e` |

Chaque niveau qui a besoin d'infrastructure a sa paire `<niveau>:up` / `<niveau>:down`.

## L'usine

À la racine :

```bash
npm run usine        # versions → base de test → intégration → unitaires → arrêt de la base
npm run usine:full   # usine, puis la pile e2e et les tests end-to-end
```

C'est la même chaîne que la CI. Si l'usine échoue, la base de test **reste démarrée** pour l'inspection :

```bash
docker exec secretlink-integration-db-1 mysql -ulink -pcipass secretLink -e "SELECT * FROM links"
npm run integration:down
```

Boucles de développement : `npm --prefix server run test:watch`, `npm --prefix client run test:watch`.

## Intégration (serveur)

- Ce niveau **fige le contrat de l'API** : chaque route et chaque code de retour y est vérifié. Un changement de contrat doit s'y voir.
- Base : MySQL jetable sur le port 3307, données en mémoire, migrations appliquées par `integration:up`.
- `server/.env.test` est committé : valeurs jetables, qui l'emportent sur un `server/.env` local. **Ne jamais y recopier une valeur réelle** : les tests vident les tables.
- Les fichiers de test s'exécutent un par un : les limiteurs de débit sont partagés au sein du processus. Chaque test utilise une IP différente pour avoir son propre quota.
- Les tests de changement de mot de passe attendent le changement de seconde : les dates de session sont à la seconde.

## Unitaire (client)

Builder `@angular/build:unit-test` avec Vitest ; aucun fichier d'amorçage. `client/vitest.config.mts` ne sert qu'à faire résoudre Ionic par Vite (import de répertoire refusé par Node).

## End-to-end

```bash
npm run e2e:up      # construit les images et monte la pile
npm run test:e2e
npm run e2e:down
```

- Ne rejoue pas le contrat de l'API. Vérifie ce que seule la pile assemblée prouve : routage nginx (SPA, `/api`, en-têtes), parcours du lien à usage unique avec et sans passphrase, inscription et connexion MFA complètes.
- Les données sont préparées par l'API (`e2e/helpers/api.ts`) ; seul le parcours à tester passe par le navigateur.
- Le serveur tourne en `NODE_ENV=test` : en production, le cookie `Secure` serait refusé sur `http://`.
- ⚠️ **Budget d'inscriptions** : 5 par heure et par IP, et tous les tests partagent la même IP. La suite en consomme 2 (jusqu'à 4 avec les reprises en CI). Tout nouveau scénario qui crée un compte entame ce budget. `docker compose -f deploy/docker-compose.e2e.yml restart server` remet les compteurs à zéro.

Diagnostic : traces, captures et vidéos conservées en cas d'échec (`npx playwright show-trace …`, `npm --prefix e2e run report`). Détails dans `e2e/README.md`.
