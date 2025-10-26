# Architecture technique

```mermaid
graph TD
  A[Client Angular/Ionic] -->|HTTPS + cookie-session| B[API Express/Node.js]
  B --> C[(MySQL)]
  B --> D[Loki / Prometheus]
  D --> E[Grafana]

  subgraph "SecretLink Backend"
    B
    C
  end
````

---

## 🧩 Description générale

### Front-end

* Application **Angular standalone + Ionic**
* Authentification par **session** (cookie sécurisé)
* Pages principales :

    * Home → présentation du service
    * Dashboard → résumé de l’activité
    * Links → création / suppression de liens
    * Account → gestion du compte et des tokens
    * Redeem → affichage du secret à usage unique
* Utilisation du **HttpInterceptor** avec `withCredentials`
* Séparation claire entre authentification (session) et PAT (API scripts)

---

### Back-end

* **Node.js / Express**
* Architecture modulaire :

    * `controllers/` : logique des routes
    * `stores/` : accès base MySQL
    * `middlewares/` : authentification, erreurs, sécurité
* Sécurisation :

    * `helmet`, `pino`, `bcrypt`
    * Cookies `HttpOnly` + `SameSite=Lax`
    * Chiffrement AES pour les secrets

---

### Base de données (MySQL)

#### Tables principales

| Table        | Rôle                                                             |
| ------------ | ---------------------------------------------------------------- |
| `USERS`      | Comptes utilisateurs                                             |
| `API_TOKENS` | Tokens personnels (PAT)                                          |
| `ITEMS`      | Identifiants “métier” uniques par utilisateur (ex. emails)       |
| `LINKS`      | Secrets chiffrés, supprimés après usage                          |
| `AUDITS`     | Journal des actions (création, lecture, suppression, expiration) |

#### Relations clés

```mermaid
erDiagram
    USERS ||--o{ API_TOKENS : owns
    USERS ||--o{ ITEMS : owns
    ITEMS ||--o{ LINKS : "historique de liens"
    LINKS ||--o{ AUDITS : "journal des événements"
```

---

### Logs & monitoring

* **Loki** : stockage centralisé des logs (via `pino`)
* **Grafana / Prometheus** : supervision du serveur et des services (CPU, mémoire, température…)
* **Audit interne** (`AUDITS`) : journalisation métier (sans données sensibles)

---

### Sécurité intégrée

* Secrets chiffrés et supprimés après lecture
* IP anonymisées (`ip_hash`)
* Tokens et mots de passe hachés
* Pas de persistance inutile : les données inactives ne sont conservées que pour audit
