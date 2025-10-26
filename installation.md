# Installation & configuration

## Prérequis
- Node.js ≥ 20
- MySQL ≥ 8
- npm ou pnpm

---

## 1) Cloner et installer

```bash
git clone https://github.com/nicolegrimpeur/SecretLink.git
cd SecretLink
npm install
````

---

## 2) Base de données

Crée la base et l’utilisateur MySQL :

```sql
CREATE DATABASE secretLink CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
CREATE USER 'secretlink'@'localhost' IDENTIFIED BY 'motdepasse';
GRANT ALL PRIVILEGES ON secretLink.* TO 'secretlink'@'localhost';
FLUSH PRIVILEGES;
```

> La base utilise `utf8mb4_0900_ai_ci` et MySQL 8 ; le dump contient toutes les **tables**, **index**, **clés étrangères** et **valeurs par défaut** nécessaires.

### Importer le schéma

Depuis la racine du projet (où se trouve `/sql/secretLink.sql`) :

```bash
mysql -u secretlink -p secretLink < sql/secretLink.sql
```

Ce dump crée notamment :

* `api_tokens` (FK vers `users`, **ON DELETE CASCADE**) ; empreinte `token_hash` unique.
* `items` (unicité `(owner_user_id, item_id)` ; FK vers `users` en **CASCADE**).
* `links` (token unique, index statut/expiration ; FK vers `users` en **CASCADE**).
* `audits` (FK `owner_user_id` en **CASCADE**, FK `link_id` **SET NULL**, ENUM `event_type`).

> Ces contraintes garantissent :
>
> * Un seul `item_id` actif par utilisateur (évite les doublons).
> * La suppression d’un **user** entraîne la suppression automatique des **tokens/items/links**.
> * Les audits conservent l’historique même si le lien est supprimé (FK `link_id` en `SET NULL`).

---

## 3) Configuration applicative

Copie `.env.example` → `.env`, puis renseigne les différentes variables.

---

## 4) Démarrage

### Back-end

```bash
npm run start
```

### Front-end (Angular/Ionic)

```bash
npm run start
```

---

## 5) Création du premier compte

Deux options :

* **Depuis l’UI** : page d’inscription (`/auth`).
* **Via API** (Postman / curl) : `POST /secretLink/users/signup`.

> Les mots de passe sont **hachés** côté serveur ; aucun utilisateur ni secret n’est fourni dans le dump.

---

## 6) Logs & monitoring (optionnel mais recommandé)

* **pino → Loki** pour logs applicatifs.
* **Grafana / Prometheus** pour la supervision (CPU, RAM, disque, température).
