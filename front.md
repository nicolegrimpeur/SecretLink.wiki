# Front-end (Angular + Ionic)

## 🧱 Aperçu général

L’application front-end de **SecretLink** est développée avec :
- **Angular 20 (standalone)** — sans `NgModule`
- **Ionic Framework** pour la mise en page et la compatibilité mobile
- **TypeScript (mais transpile en JS pur si besoin)**
- Architecture **SPA (Single Page Application)** servie sous `/secret/`

L’objectif du front est de :
- Permettre la création, la gestion et le suivi des liens secrets
- Gérer les comptes et les tokens d’accès (PAT)
- Permettre la lecture unique d’un lien (page *Redeem*)
- Fournir un dashboard clair et un front autonome pour les utilisateurs finaux

---

## 📁 Structure du projet

```text
src/
├── app/
│   ├── pages/
│   │   ├── home/               → page d’accueil / présentation
│   │   ├── dashboard/          → aperçu de l’activité et statistiques
│   │   ├── links/              → création et suivi des liens
│   │   ├── account/            → gestion du compte + PAT
│   │   ├── auth/               → inscription / connexion
│   │   └── redeem/             → lecture du secret
│   │
│   ├── shared/
│   │   ├── auth-guard.ts       → protège les routes nécessitant une session
│   │   ├── auth.interceptor.ts → ajoute `withCredentials` aux requêtes
│   │   ├── auth.service.ts     → gestion de session et de l’état utilisateur
│   │   ├── models/             → interfaces TypeScript (Link, Token, User…)
│   │   └── components/
│   │        └── layout/        → barre de navigation principale
│   │
│   ├── environments/
│   │   └── environment.ts      → configuration API (`apiBaseUrl`, etc.)
│   └── main.ts                 → bootstrap + AppInitializer
│
├── theme/                      → styles globaux Ionic (variables.scss)
└── index.html
````

---

## 🌐 Routage Angular

Déclaré dans `app.routes.ts` :

| Chemin           | Composant               | Auth requise | Description                   |
| ---------------- | ----------------------- | ------------ | ----------------------------- |
| `/home`          | HomePage                | ❌            | Présentation du service       |
| `/auth`          | AuthPage                | ❌            | Login / Inscription           |
| `/dashboard`     | DashboardPage           | ✅            | Vue d’ensemble                |
| `/links`         | LinksPage               | ✅            | Création et gestion des liens |
| `/account`       | AccountPage             | ✅            | Gestion utilisateur et PAT    |
| `/secret/redeem` | RedeemPage              | ❌            | Lecture du secret via lien    |
| `**`             | redirectTo `/dashboard` | ✅            | Redirection par défaut        |

> L’authGuard empêche l’accès aux routes protégées si la session est absente.

---

## 🔐 Authentification

### Session

* Auth basée sur **cookie de session sécurisé**
* Cookie `HttpOnly`, `Secure`, `SameSite=Lax`
* Appel initial `/me` au chargement (dans `AppInitializer`) :

  ```ts
  provideAppInitializer(() => inject(AuthService).me().catch(() => null))
  ```

  → Ne redirige pas vers `/auth` si non connecté.

### Personal Access Tokens (PAT)

* Utilisés uniquement dans les appels API (bulk, automatisation).
* Gestion possible uniquement depuis `/account`.
* Les liens et API peuvent fonctionner avec **PAT ou session**.

---

## 🧭 Comportement global

### AuthGuard

Vérifie la session avant de charger les pages protégées :

```ts
if (!auth.isAuthenticated()) router.navigate(['/auth']);
```

---

## 📄 Pages principales

### 🏠 HomePage

Présente le concept de SecretLink : partage sécurisé, usage unique, open source, hébergement local.
Bouton “Commencer” redirige vers `/auth` ou `/dashboard` selon l’état de session.

---

### 📊 DashboardPage

Page d’accueil après connexion :

* Statistiques rapides :
    * Liens actifs / utilisés / expirés / supprimés
    * Tokens actifs
* Actions rapides :
    * Créer un lien
    * Gérer ses tokens
* Données récupérées via :

  ```http
  GET /secretLink/links
  ```

---

### 🔗 LinksPage

Interface de gestion complète :

* **Création unitaire**
    * `item_id`, `secret`, `ttl_days`
    * Bouton pour copier le lien
* **Création en bulk**
    * Coller un CSV (ou importer)
    * Option de PAT (inline)
    * Clé d’**idempotence** (`bulk-<timestamp>`)
* **Statut**
    * Liste filtrable (active / utilisée / expirée / supprimée)
    * Export CSV
    * Recherche par identifiant

> La suppression d’un lien met `deleted_at` sans effacement total.

---

### 👤 AccountPage

Page de gestion utilisateur :

* Changement de mot de passe
* Liste et création de **PAT**
    * Label + scopes (`links:read`, `write`, `delete`)
    * Révocation immédiate
* Modal pour créer un token
* Affiche la date de création / révocation
* Purge / suppression du compte

---

### 🔑 RedeemPage

Page publique accessible via lien :
`https://<domain>/secret/redeem?token=<TOKEN>`

Fonctionnement :

1. Récupère le token via `ActivatedRoute`
2. Appel à :
   ```
   GET /secretLink/links/redeem/<token>
   ```
3. Affiche le secret s’il est valide
   → Le secret est supprimé côté serveur après lecture.
4. Sinon, message d’erreur :
    * `404` → lien inexistant
    * `410` → expiré ou déjà utilisé
    * `429` → trop de tentatives

---

## 🧠 Services & State

### AuthService

* `user` : signal contenant l’utilisateur courant
* `loaded` : indique si `/me` a été appelé
* Méthodes :

    * `me()` → récupère `/users/me`
    * `login()`, `logout()`
    * `isAuthenticated()`
    * `ensureSession()`

---

## 💡 Composants partagés

### LayoutComponent

* Barre supérieure (titre + navigation)
* Liens : Dashboard / Links / Tokens / Account
* Menu utilisateur avec logout
* Icônes Lucide + boutons Ionic

---

## 🎨 UI et styles

* Basé sur **Tailwind-like classes** via Ionic
* Icônes : `ionicons` (sync-outline, link-outline, key-outline, etc.)

---

## 🧹 Sécurité côté front

* Pas de stockage local de secrets (`localStorage`/`sessionStorage`).
* Aucune donnée sensible dans les logs console.

---

## 🔄 Déploiement du front

Le build Angular est **servi statiquement** par le backend Express sur `/secret/` (modifiable) :

---

### 🚀 En résumé

Le front SecretLink est une **application Angular/Ionic standalone** :

* Sécurisée par cookies de session
* Complètement découplée du back via REST
* Composée de pages modulaires (`Home`, `Dashboard`, `Links`, `Account`, `Redeem`)
