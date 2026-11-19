# CI et livraison

## CI (`.github/workflows/ci.yml`)

Déclenchée sur chaque PR vers `master`, sur chaque push dans `master`, et à la main. Aucun secret nécessaire.

| Job | Contenu |
|---|---|
| Détection des changements | décide quels jobs lancer selon les fichiers modifiés |
| Cohérence des versions | `sync-version.mjs --check` - toujours lancé |
| Serveur | typage, lint, build, tests d'intégration |
| Client | lint, build de production, tests unitaires |
| Extension | manifest et syntaxe ; **exige une montée de version** si `extension/` change |
| End-to-end | construit les images, pile complète, Playwright, démarrage de l'image serveur en production |
| Audit | `npm audit` des quatre projets - **informatif, jamais bloquant** |
| `ci-gate` | agrège les jobs précédents (hors audit) : **seul check requis** pour merger |

- Les jobs sont filtrés par chemin : une PR qui ne touche que le client ne lance pas les tests serveur. Un changement de `.github/`, `.nvmrc`, `package.json` racine ou `scripts/` lance tout.
- Le filtrage se fait **au niveau des jobs**, jamais avec `on.paths` : un workflow sauté n'enverrait aucun statut et la PR resterait bloquée.
- `ci-gate` compte un job sauté comme un succès, un job échoué ou annulé comme un échec.
- Sur `master`, tout est lancé sans filtre.
- La CI appelle les mêmes scripts npm qu'en local ([[Tests et usine]]).

**CodeQL** (`codeql.yml`) tourne à côté, en setup avancé, non bloquant. Le *default setup* doit rester désactivé dans Settings → Code security, sinon il annule les exclusions de `.github/codeql/codeql-config.yml`.

## Livrer une version

1. Dans la PR, monter la version à la racine : `npm version patch --no-git-tag-version` (ou `minor` / `major`). Elle se propage à `client`, `server`, `e2e` et à la collection Postman.
2. Merger.

`release.yml`, sur chaque push dans `master` :

1. compare la version du `package.json` racine aux tags : si `vX.Y.Z` existe déjà, ne fait rien ;
2. construit les images serveur et client pour amd64 et arm64, sur des runners natifs, et les pousse par digest ;
3. assemble l'index multi-architecture, vérifie la présence des deux architectures, le tague (`X.Y.Z`, `X.Y`, `sha-…`, `latest`) et publie une attestation de provenance ;
4. crée le tag et la **release GitHub** : notes, zip de l'extension.

Les images sont poussées avant le tag : un build raté ne laisse ni tag ni release, on peut relancer. Un relancement forcé est possible à la main (`workflow_dispatch`, option `force`).

```bash
docker buildx imagetools inspect ghcr.io/nicolegrimpeur/secretlink-server:<version>
```

### Notes de release et labels

Les notes comprennent : les PR regroupées par label, la description de chaque PR, les commits hors PR, les images publiées.

Le regroupement dépend des **labels posés sur les PR** (`.github/release.yml`). Une PR va dans la **première** catégorie dont elle porte un label, dans cet ordre :

| Catégorie | Labels |
|---|---|
| Nouveautés | `feature`, `enhancement` |
| Corrections | `bug`, `fix` |
| Sécurité | `security` |
| Dépendances | `dependencies` |
| Serveur / Client / Extension | `server` / `client` / `extension` |
| Tests et CI | `ci`, `tests` |
| Autres | tout le reste, y compris sans label |

`ignore-for-release` exclut une PR des notes. Les PR de Dependabot (et de tout bot) en sont exclues, description comprise. GitHub limite le corps d'une release à 125 000 caractères : au-delà d'un budget, une description de PR est remplacée par un lien vers la PR.

## Protection de `master` et réglages GitHub

Ruleset sur `master` :

| Réglage | Valeur |
|---|---|
| Pull request obligatoire | oui, **0 approbation** (on ne peut pas approuver sa propre PR) |
| Approbation supplémentaire pour changements non attribués | **non** (même raison) |
| Checks requis | **`ci-gate` seul** |
| Branche à jour avant merge, historique linéaire | oui |
| Force-push et suppression | bloqués |
| Résolution des conversations | obligatoire |
| Contournement | rôle *Repository admin* |

Hors ruleset :

- **Pull Requests** : squash merge uniquement, message *Pull request title and description* (un commit de `master` = une PR).
- **Actions → Workflow permissions** : *Read and write*. C'est un plafond ; en lecture seule, la release échoue à la création du tag.
- **Code security** : activer les alertes Dependabot, le secret scanning et la push protection ; laisser le *default setup* de CodeQL désactivé.

## Dépendances (`.github/dependabot.yml`)

| Écosystème | Rythme | Regroupement |
|---|---|---|
| npm `server` | hebdomadaire | mineures et correctifs ensemble |
| npm `client` | hebdomadaire | Angular, Ionic, puis mineures et correctifs |
| npm `e2e` | mensuel | - |
| GitHub Actions | mensuel | - |
| images Docker : Dockerfiles, fichiers Compose de `deploy/` | mensuel | - |

Ignorés côté client, car à faire à la main avec `ng update` : les majeures d'Angular et d'Ionic, et les versions de TypeScript et Vitest hors des bornes d'Angular. Ces bornes se lisent dans `client/node_modules/@angular/build/package.json` (`peerDependencies`).

Images Docker : les versions sont fixées ; seuls les correctifs sont proposés pour nginx et MySQL.

- **nginx** : la stable suivante (mineure paire, une par an) se fait à la main ; les mineures impaires sont la branche mainline.
- **MySQL** : rester sur la série LTS. Toute autre version (Innovation, LTS suivante) met à niveau le volume sans retour possible, voir [[Auto-hébergement]].
- **Node** : non suivi. Sa majeure se change à la main, ensemble dans `.nvmrc`, les `ARG NODE_VERSION` des Dockerfiles et les `engines` des `package.json`.

⚠️ Une PR qui monte un paquet listé dans `allowScripts` échoue au `npm ci` tant que l'approbation n'est pas mise à jour dans la même PR (voir [[Développement local]]).
