# Extension navigateur

Extension Chrome (Manifest V3) qui crée un lien SecretLink depuis n'importe quelle page.

## Installation

- **Chrome Web Store** : [SecretLink](https://chromewebstore.google.com/detail/dbneilgepekkiaabbjdmhmakojcenpel).
- **Depuis les sources** : `chrome://extensions` → mode développeur → **Charger l'extension non empaquetée** → dossier `extension/` du dépôt.

Chaque release GitHub joint aussi l'extension zippée (`secretlink-extension-<version>.zip`).

## Fonctionnement

- Utilise la **session du site** : il faut être connecté à SecretLink dans le même navigateur. Sinon, le popup propose d'ouvrir le site.
- Crée le lien par `POST /api/links/bulk`, avec un `item_id` horodaté (`AAAA-MM-JJ HH-MM-SS`) et une durée de 0 à 365 jours (0 = sans expiration).
- Affiche et copie le `link_url` renvoyé par l'API.

L'extension n'a aucune permission en dehors de l'accès à l'instance déclarée dans `host_permissions`.

## Instance auto-hébergée

Modifier les deux endroits qui désignent l'instance, puis charger l'extension non empaquetée :

- `FRONT_URL` dans `extension/popup.js` ;
- `host_permissions` dans `extension/manifest.json`.

Côté serveur, `ALLOWED_EXTENSION_IDS` restreint les extensions acceptées à l'identifiant publié ; vide, toute extension `chrome-extension://` est acceptée. Voir [[Sécurité et conformité]].

## Version

L'extension a sa **propre version** (`version` de `manifest.json`), indépendante de celle de l'application : le Chrome Web Store exige des versions strictement croissantes. La CI refuse une modification de `extension/` sans montée de cette version.
