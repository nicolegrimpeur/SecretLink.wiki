# Développement local

## Prérequis

- **Node.js** : la version du fichier `.nvmrc` (`nvm use`). Les `engines` des `package.json` la vérifient.
- **Docker** et Docker Compose.

Le dépôt contient quatre projets npm **indépendants** (pas de workspaces), chacun avec son lockfile : la racine (scripts d'orchestration), `server/`, `client/`, `e2e/`. Installer ceux dont on a besoin :

```bash
npm ci && npm --prefix server ci && npm --prefix client ci && npm --prefix e2e ci
```

**Scripts d'installation** : npm n'exécute que ceux approuvés dans la clé `allowScripts` des `package.json`, **par version**. Après la montée d'un paquet listé (argon2, esbuild…), `npm ci` échoue tant que l'approbation n'est pas refaite (`npm install-scripts approve`), à committer avec la montée.

## Stack complète sous Docker

Construite depuis les sources, avec les ports publiés : `80` (application), `3000` (API en direct), `3306` (MySQL).

```bash
cd deploy
cp .env.example .env        # puis renseigner les secrets
docker compose -f docker-compose-dev.yml up --build
```

Compose lit `deploy/.env` tout seul. Pour ce compose, mettre `TRUST_PROXY=1` dans `.env` (la valeur d'exemple, `2`, correspond à la production). Variables : [[Auto-hébergement]].

## Sans Docker

**Serveur** : créer `server/.env` avec les variables de [[Auto-hébergement]], plus `MYSQL_HOST=localhost`, `MYSQL_DB=secretLink` et `TRUST_PROXY=0`. Une base : celle du compose de dev, ou `npm run integration:up` (MySQL jetable sur le port 3307).

```bash
npm run db:migrate           # à la racine : applique les migrations
cd server
npm run build
npx tsc -w                   # dans un terminal
npm run dev                  # dans un autre : relance à chaque compilation
```

**Client** : `npm start` dans `client/` → <http://localhost:8100>. Le proxy de développement (`client/proxy.conf.json`) envoie `/api` vers `http://localhost:3000`, comme nginx en production.

## Qualité du code

| | Client | Serveur |
|---|---|---|
| Lint | `npm run lint` - ESLint, config plate `eslint.config.mjs` (règles Angular, OnPush obligatoire) | `npm run lint` - oxlint en mode type-aware (`.oxlintrc.json`) |
| Types | vérifiés par le build | `npm run typecheck`, `npm run typecheck:tests` |

Le serveur utilise le compilateur TypeScript natif (réécrit en Go), dont typescript-eslint ne sait pas se servir : d'où oxlint, dont le moteur type-aware (tsgolint) repose sur ce compilateur. Le client reste sur la version de TypeScript imposée par Angular.

Les tests : [[Tests et usine]].

## Versions

La version de l'application est celle du `package.json` racine. Pour la changer, à la racine :

```bash
npm version patch --no-git-tag-version   # ou minor / major
```

Le hook synchronise `client`, `server`, `e2e` et la collection Postman, et les ajoute à l'index. Pas de tag local : c'est la release qui le crée ([[CI et livraison]]).
