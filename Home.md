# SecretLink

**SecretLink** partage des mots de passe et informations sensibles par **liens à usage unique** : une fois consulté, le secret est détruit.

Instance publique : <https://secret.nicob.ovh>

## Fonctionnalités

- Lien anonyme en un clic, ou liens gérés depuis un compte (identifiant métier, durée de vie, import CSV, suivi).
- Chiffrement systématique côté serveur, et chiffrement **de bout en bout** optionnel par passphrase : le serveur ne voit alors jamais le secret.
- Comptes avec **MFA obligatoire** (TOTP), codes de récupération, appareils de confiance.
- **Personal Access Tokens** à scopes pour l'usage par script.
- Extension navigateur pour générer un lien depuis n'importe quelle page.
- Purge des secrets dès qu'un lien est consommé, supprimé ou expiré.

## Fonctionnement en bref

Un seul domaine sert l'application : nginx sert le front Angular et transmet `/api/*` à l'API Express, qui stocke les secrets chiffrés dans MySQL. Voir [[Architecture]].

| Composant | Technologie |
|---|---|
| Front | Angular + Ionic, servi par nginx |
| API | Node.js, Express, TypeScript |
| Base | MySQL |
| Extension | Chrome, Manifest V3 |
| Déploiement | Docker Compose, images publiées sur GHCR (amd64 et arm64) |

Les versions exactes sont celles des `package.json` et du `.nvmrc` du dépôt.

## Par où commencer

| Je veux… | Page |
|---|---|
| partager un secret, comprendre les parcours | [[Utiliser SecretLink]] |
| appeler l'API depuis un script | [[API]], [[Collection Postman]] |
| héberger ma propre instance | [[Auto-hébergement]] |
| modifier le code | [[Développement local]], [[Architecture]], [[Tests et usine]] |
