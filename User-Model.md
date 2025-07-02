<html>
<body>
<!--StartFragment--><h3 data-start="575" data-end="593">📝 Description</h3>
<p data-start="594" data-end="687">Interface représentant un utilisateur de l'application (profil connecté, compte admin, etc.).</p>
<h3 data-start="689" data-end="713">

### 📋 Champs principaux

| Champ             | Type       | Description                                      |
|------------------|------------|--------------------------------------------------|
| `id`             | number     | Identifiant unique de l’utilisateur              |
| `first_name`     | string     | Prénom                                           |
| `last_name`      | string     | Nom de famille                                  |
| `email`          | string     | Adresse email                                   |
| `roles`          | string[]   | Liste des rôles (ex: `ROLE_USER`, `ROLE_ADMIN`) |
| `is_verified`    | boolean    | Utilisateur vérifié ou non                      |
| `is_blocked`     | boolean    | Statut de blocage du compte                     |
| `created_at`     | string     | Date de création (format ISO)                   |
| `updated_at?`    | string     | Date de mise à jour (optionnelle, ISO)          |
| `cgu_accepted_at`| string     | Date d'acceptation des CGU                      |
| `token?`         | string     | Token d’authentification (optionnel)            |
| `password?`      | string     | ⚠️ Utilisé uniquement dans les mocks            |
