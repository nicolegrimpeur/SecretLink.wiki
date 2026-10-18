# Utiliser SecretLink

## Partager un secret sans compte

Sur la page d'accueil, saisir le secret (64 caractères au plus : au-delà, le texte est conservé mais la création est bloquée) et cliquer sur **Créer**. Le lien obtenu est valable **7 jours** et ne peut être ouvert qu'une fois.

## Créer un compte

1. **Créer un compte** : e-mail, mot de passe (8 caractères minimum), acceptation des conditions.
2. Scanner le QR code avec une application d'authentification (Google Authenticator, Aegis…) et saisir le code à 6 chiffres.
3. **Conserver les 8 codes de récupération** affichés : ils ne seront plus jamais montrés. Chacun remplace une fois le code TOTP.
4. Se connecter : mot de passe, puis code TOTP (ou un code de récupération). « Se souvenir de cet appareil » évite le code sur ce navigateur pendant 30 jours.

Les codes de récupération se régénèrent depuis **Mon compte** ; les anciens sont alors invalidés.

## Gérer ses liens

Page **Liens**, onglet **Création** :

| Mode | Usage |
|---|---|
| Création rapide | Un secret, identifiant horodaté généré, 7 jours. |
| Création unitaire | `item_id` (votre identifiant : e-mail du destinataire, n° de dossier…), secret (4096 caractères), durée en jours (0 à 365, décimales acceptées, **0 = sans expiration**), passphrase facultative (8 caractères minimum). |
| Import CSV | Une ligne par lien : `item_id,secret,ttl_days,passphrase` (séparateur `,` ou `;`, en-tête facultatif). `ttl_days` vide = sans expiration. |

Un même `item_id` ne peut avoir qu'**un lien actif à la fois** : le recréer renvoie `duplicate_item_id` tant que le précédent n'est pas utilisé, supprimé ou expiré.

Onglet **Statut** : liste des liens (actif, utilisé, supprimé, expiré), recherche, tri, export CSV, suppression. Le lien lui-même n'est plus récupérable après sa création : on gère les liens par leur `item_id`.

## Ouvrir un lien

Le destinataire ouvre le lien, coche l'acquittement puis clique sur **Afficher le secret**. Rien n'est consommé avant ce clic : un aperçu de messagerie ou un antivirus qui suit le lien ne le brûle pas.

Un lien déjà ouvert, supprimé ou expiré affiche « Lien invalide ou expiré ».

## Protéger un lien par passphrase

Avec une passphrase, le secret est **chiffré dans le navigateur** avant l'envoi : le serveur ne le voit jamais. À l'ouverture, la page demande la passphrase et déchiffre localement. Une passphrase erronée ne consomme pas le lien.

La passphrase se transmet au destinataire **par un autre canal** que le lien.

## Automatiser par l'API

1. **Mon compte → Tokens** : créer un PAT avec les scopes nécessaires (`links:write` pour créer, `links:read` pour lister, `links:delete` pour supprimer). Le token n'est affiché qu'une fois.
2. Créer des liens :

```bash
curl -X POST https://secret.nicob.ovh/api/links/bulk \
  -H "Authorization: Bearer <PAT>" \
  -H "Content-Type: application/json" \
  -d '[{"item_id":"bob@example.com","secret":"mot-de-passe-wifi","ttl_days":3}]'
```

Chaque résultat `created` contient un `link_url` à transmettre tel quel au destinataire.

3. Suivre et supprimer :

```bash
curl https://secret.nicob.ovh/api/links/status -H "Authorization: Bearer <PAT>"
curl -X DELETE https://secret.nicob.ovh/api/links/by-item/bob%40example.com -H "Authorization: Bearer <PAT>"
```

Référence complète : [[API]], [[API Liens]], et la [[Collection Postman]].
