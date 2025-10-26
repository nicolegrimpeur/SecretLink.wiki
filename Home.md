# SecretLink

**SecretLink** est une application web permettant de partager des mots de passe ou informations sensibles via des **liens à usage unique**.  
Une fois consulté, le secret est **supprimé définitivement** de la base.

---

## 🧠 Objectif

SecretLink a été conçu pour répondre à un besoin simple :
> “Partager un mot de passe en toute sécurité, sans l’envoyer par mail ou le stocker dans un message.”

---

## ⚙️ Stack technique

- **Front-end** : Angular (standalone) + Ionic  
- **Back-end** : Node.js (Express)  
- **Base de données** : MySQL  
- **Logging & monitoring** : Loki, Grafana, Prometheus  
- **Hébergement** : Serveur personnel auto-hébergé en France  

---

## 📦 Fonctionnalités principales

- Authentification par **session utilisateur**
- Création et gestion de **liens secrets** (usage unique)
- Support des **Personal Access Tokens (PAT)** pour l’usage via scripts/API
- **Suppression automatique** des secrets après consultation
- Tableau de bord et interface claire via **Ionic**
- API REST complète documentée
