# 📘 1 - Présentation du projet

## 🎯 Objectif général

Ce projet vise à faciliter la création de groupes d'apprenants répartis équitablement selon divers critères (aléatoire, genre, compétences...).

## 🧩 Contexte

Projet pédagogique réalisé au sein de la formation Simplon CDA.

> 💡 Ce projet fait suite à la V1 et V2 de ShuffleMyTeam, mais la V3 est pensée comme une refonte complète SPA + backend structuré.

---

## 👥 Public cible

Formateurs, coordinateurs pédagogiques, ou toute personne encadrant des promotions d’apprenants.

---

## ⚙️ Technologies utilisées

| Côté | Technologies |
|------|--------------|
| Frontend | Angular 18+, TypeScript, SCSS |
| Backend | PHP, Symfony |
| Base de données | MySQL |

---

## 🧱 Environnement de travail

- **IDE** : Visual Studio Code
- **Versioning** : Git avec GitLab
- **Workflow** : Git Flow allégé (`main`, `dev`, branches par feature)
- **Méthodologie** : Agile simplifiée (daily meeting, Trello, revues de code)
- **Tests** :
  - Front : Jasmine + Karma
  - Back : PHPUnit

### 🔒 Sécurité

- Authentification par JWT (via cookies HttpOnly)
- Gestion des rôles (user, admin)
- Protection CORS, validation stricte des entrées, logs d’erreurs

---

