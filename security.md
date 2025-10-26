
# Sécurité et conformité

## 🔒 Chiffrement et confidentialité

- Les **secrets** sont chiffrés via AES-GCM 256 avant stockage :
    - Données : `cipher_text`
    - Nonce : `nonce`
    - Version de clé : `key_version`
- Supprimés immédiatement après lecture ou expiration.
- Les **mots de passe** sont hachés avec `argon2id`.
- Les **tokens personnels (PAT)** sont stockés sous forme d’empreinte (`SHA256`).

---

## 🧩 Gestion des identifiants (`ITEMS`)

- Chaque utilisateur peut enregistrer un ou plusieurs `item_id` (ex: email destinataire).
- Un `item_id` ne peut être associé **qu’à un seul lien actif**.
- Si un lien est **utilisé**, **supprimé** ou **expiré**, un nouvel identifiant peut être recréé pour le même `item_id`.

---

## 🕵️ Audit et traçabilité

- Chaque action (création, lecture, suppression) génère un enregistrement dans `AUDITS`.
- Aucune donnée sensible (mot de passe, secret, IP brute) n’est stockée.
- Les IP sont **hachées (SHA256)** avec sel, pour anonymisation.
- Le `user_agent` est conservé à des fins statistiques / de diagnostic.

Exemple de log d’audit :
```json
{
  "event_type": "REDEEM",
  "owner_user_id": 2,
  "item_id": "bob@example.com",
  "ip_hash": "c6d8...b91a",
  "at": "2025-10-18T10:21:34Z"
}
````

---

## 🧱 Sécurisation applicative

* Cookies : `HttpOnly`, `Secure`, `SameSite=Lax`
* CORS : restreint à `BASE_URL`
* Headers :

    * `helmet` activé
    * `X-Frame-Options: SAMEORIGIN`
    * `X-Content-Type-Options: nosniff`
    * `Strict-Transport-Security` (HSTS)

---

## 🧮 Logs et monitoring

* **pino** pour les logs applicatifs (JSON)
* Envoi automatique vers **Loki**
* Visualisation dans **Grafana**
* Aucune donnée sensible loggée

---

## 🧹 Nettoyage et suppression

* Lors de la suppression d’un utilisateur :
    * Suppression des **PAT**, **ITEMS**, **LINKS** et **AUDITS**
* Les secrets supprimés ou expirés sont purgés périodiquement (script cron optionnel)
* Audit conservé pour diagnostic non intrusif
