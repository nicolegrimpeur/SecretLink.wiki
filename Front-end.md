# Front-end

SPA Angular (composants standalone) + Ionic, dans `client/`. Servie par nginx sous `/`, elle appelle l'API en relatif sous `/api` (`environment.apiBaseUrl`).

## Principes à respecter

- **Zoneless** (`provideZonelessChangeDetection()` dans `main.ts`, pas de zone.js) et **OnPush** partout. Conséquence : un état affiché dans un template doit être un **signal** (`signal`, `computed`). Un champ ordinaire modifié après un `await` ne rafraîchit pas la vue, sans erreur visible. La règle ESLint `prefer-on-push-component-change-detection` interdit de revenir à la détection par défaut.
- Formulaires réactifs et `[(ngModel)]` fonctionnent tels quels (`[(ngModel)]="monSignal"` écrit dans le signal).
- Au démarrage, `provideAppInitializer` appelle `AuthService.me()` : la session est restaurée avant le premier rendu, sans redirection parasite.
- CSRF : l'intercepteur XSRF d'Angular, actif par défaut, renvoie le cookie `XSRF-TOKEN` en en-tête `X-XSRF-TOKEN` sur les requêtes qui modifient.

## Structure (`src/app/`)

| Dossier | Contenu |
|---|---|
| `core/` | services d'API : `auth.ts` (session, MFA, compte), `links.ts`, `pat.ts` |
| `pages/` | une page par route, modales dans `modal/` (MFA, création de PAT) |
| `shared/` | guards, intercepteur de session expirée, modèles, `services/` (crypto, traduction des erreurs, stockage, toasts, version), `components/layout` |

## Routes

| Route | Accès | Page |
|---|---|---|
| `/` | public | accueil, lien anonyme |
| `/redeem/:token` | public | ouverture d'un lien |
| `/auth` | invités (`guestGuard` renvoie un connecté vers `/dashboard`) | connexion, inscription |
| `/legal`, `/privacy` | public | contenu |
| `/dashboard` | connecté (`authGuard`) | compteurs de liens et de tokens |
| `/links` | connecté | création, import CSV, statut (`?tab=status`) |
| `/account` | connecté | mot de passe, PAT, codes de récupération, purge, suppression |

Toute autre route affiche la page « introuvable » (`NotFoundPage`), servie en `404` par nginx. Une route ajoutée doit aussi l'être dans `client/nginx/nginx.conf` (voir [[Architecture]]). Le `LayoutComponent` encadre toutes les pages (en-tête, menu, bandeau cookies).

**Référencement** : `index.html` porte la description et les balises Open Graph de l'accueil. Chaque route peut définir `title` (suffixé par « - SecretLink ») et `data.description` ; `PageMetaStrategy` (`shared/services/page-meta.ts`) les applique, avec repli sur les valeurs d'`index.html`.

## Parcours sensibles

- **Inscription** : `generateMfaSetup(email)` → modale `MfaSetupComponent` (QR code, code TOTP) → `signup(...)` → affichage des codes de récupération. Aucune session n'est ouverte : retour à la connexion.
- **Connexion** : `login()` ; si `mfa_required`, modale `MfaVerifyComponent` (TOTP ou code de récupération, « se souvenir de cet appareil »).
- **Redeem** : aucun appel au chargement ; l'API n'est appelée qu'après la case d'acquittement et le clic. Sur `PASSPHRASE_REQUIRED`, la page demande la passphrase.

## Services utiles

- **`CryptoService`** : chiffrement de bout en bout (WebCrypto). Clé dérivée de la passphrase (PBKDF2-SHA-256, 250 000 itérations, sel 16 octets), AES-256-GCM (IV 12 octets). Format : `enc:<sel_b64>:<iv_b64>:<chiffré_b64>`. `hashPassphrase()` donne le SHA-256 hexadécimal envoyé comme `passphrase_hash` / `pass`.
- **`sessionExpiredInterceptor`** : sur un `401` alors que l'utilisateur était connecté, vide la session locale et renvoie vers `/auth`. Exceptions : `INVALID_CURRENT_PASSWORD`, et les requêtes portant un en-tête `Authorization`.
- **`apiErrorText()`** : traduit le `code` d'erreur de l'API en message français, avec surcharges par écran. Ne jamais afficher le `message` brut de l'API.
- **`StorageService`** : préférences locales (Capacitor Preferences) - consentement cookies, filtres.
- **`AppVersionService`** : version affichée, lue dans `client/package.json`.

Les liens partagés affichés sont toujours le `link_url` renvoyé par l'API, jamais reconstruits côté front.

## Outillage

- Tests unitaires : Vitest via le builder `@angular/build:unit-test` (jsdom). Voir [[Tests et usine]].
- Lint : ESLint en configuration plate (`client/eslint.config.mjs`). Voir [[Développement local]].
