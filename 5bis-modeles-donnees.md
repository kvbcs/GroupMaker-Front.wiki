## 🕘 DrawHistoryEntry

```ts
import { Group } from "./group.model";

export interface DrawHistoryEntry {
  id: string;
  date: Date;
  numberOfGroups: number;
  mixAge: boolean;
  mixGender: boolean;
  mixDWWM: boolean;
  mixLevel: boolean;
  groups: Group[];
}
```

### 📝 Description

Représente une entrée d’historique de tirage de groupes. Permet de conserver les résultats d’un tirage aléatoire et les critères appliqués.

---

### 📋 Champs principaux

| Champ              | Type     | Description                                           |
|--------------------|----------|-------------------------------------------------------|
| `id`               | string   | Identifiant unique du tirage                         |
| `date`             | Date     | Date du tirage                                        |
| `numberOfGroups`   | number   | Nombre total de groupes générés                      |
| `mixAge`           | boolean  | Si `true`, les âges ont été équilibrés               |
| `mixGender`        | boolean  | Si `true`, les genres ont été équilibrés             |
| `mixDWWM`          | boolean  | Si `true`, les anciens DWWM ont été répartis         |
| `mixLevel`         | boolean  | Si `true`, les niveaux techniques ont été équilibrés |
| `groups`           | Group[]  | Liste des groupes générés                            |


## 👨‍👩‍👧‍👦 Groupes – Modèle

```ts
// Représente une personne dans un groupe
export interface Person {
  id: string;
  name: string;
  gender?: string;
  age?: number;
  dwwm?: boolean;
  level?: number;
  profile?: string;
  frenchFluency?: number;
}

// Groupe généré ou tiré
export interface Group {
  id?: number;
  name: string;
  members: Person[];
}

// Tirage complet, stocké dans l’historique
export interface GroupDraw {
  id: number;
  date: string;
  listId: number;
  groups: Group[];
  criteria: MixCriteria;
}

// Configuration de génération de groupes
export interface GroupGenerationConfig {
  listId: string;
  numberOfGroups: number;
  mixAge: boolean;
  mixDWWM: boolean;
  mixGender: boolean;
  mixLevel: boolean;
  mixProfile?: boolean;
  mixFrenchFluency?: boolean;
}

// Critères utilisés lors d’un tirage
export interface MixCriteria {
  mixGender: boolean;
  mixFrenchFluency: boolean;
  mixDWWM: boolean;
  mixLevel: boolean;
  mixProfile: boolean;
  mixAge: boolean;
}
```

---

### 🧍 Person (dans un groupe)

| Champ             | Type      | Description                                                |
|-------------------|-----------|------------------------------------------------------------|
| `id`              | string    | Identifiant unique                                         |
| `name`            | string    | Nom de la personne                                         |
| `gender?`         | string    | Genre (optionnel)                                          |
| `age?`            | number    | Âge (optionnel)                                            |
| `dwwm?`           | boolean   | Ancien DWWM ou non                                         |
| `level?`          | number    | Niveau technique (optionnel)                               |
| `profile?`        | string    | Profil (optionnel)                                         |
| `frenchFluency?`  | number    | Aisance en français (optionnel)                            |

---

### 👥 Group

| Champ        | Type        | Description                                 |
|--------------|-------------|---------------------------------------------|
| `id?`        | number       | ID du groupe (si enregistré)                |
| `name`       | string       | Nom du groupe                               |
| `members`    | Person[]     | Membres du groupe                           |

---

### 🎯 GroupDraw (tirage complet)

| Champ       | Type         | Description                                               |
|-------------|--------------|-----------------------------------------------------------|
| `id`        | number        | Identifiant du tirage                                     |
| `date`      | string        | Date du tirage (ISO)                                      |
| `listId`    | number        | ID de la liste utilisée                                   |
| `groups`    | Group[]       | Groupes générés                                          |
| `criteria`  | MixCriteria   | Critères utilisés pour la répartition                     |

---

### ⚙️ GroupGenerationConfig (params de génération)

| Champ                 | Type     | Description                                           |
|-----------------------|----------|-------------------------------------------------------|
| `listId`              | string   | ID de la liste ciblée                                |
| `numberOfGroups`      | number   | Nombre de groupes souhaité                           |
| `mixAge`              | boolean  | Si `true`, équilibre des âges                        |
| `mixDWWM`             | boolean  | Si `true`, équilibre des anciens DWWM                |
| `mixGender`           | boolean  | Si `true`, équilibre des genres                      |
| `mixLevel`            | boolean  | Si `true`, équilibre des niveaux techniques          |
| `mixProfile?`         | boolean  | Si `true`, équilibre des profils (optionnel)         |
| `mixFrenchFluency?`   | boolean  | Si `true`, équilibre de l’aisance en français (opt.) |

---

### 🧮 MixCriteria (critères réellement appliqués)

| Champ                 | Type     | Description                                 |
|-----------------------|----------|---------------------------------------------|
| `mixGender`           | boolean  | Genre réparti équitablement                 |
| `mixFrenchFluency`    | boolean  | Aisance en français équilibrée              |
| `mixDWWM`             | boolean  | Anciens DWWM répartis                       |
| `mixLevel`            | boolean  | Niveaux techniques équilibrés               |
| `mixProfile`          | boolean  | Profils répartis                            |
| `mixAge`              | boolean  | Tranches d’âges équilibrées                 |

## 🗂️ List

```ts
import { Person } from './person';
import { GroupDraw } from './group.model';

export interface List {
  id: number;
  name: string;
  description: string;
  slug: string;
  user_id: number;       // correspond à `id_user` en DB
  is_private: boolean;   // pour filtrer les vues
  people: Person[];      // personnes de la liste
  draws: GroupDraw[];    // historique des tirages
}
```

### 📝 Description

Représente une liste d'utilisateurs (personnes) appartenant à un utilisateur. Elle peut être utilisée pour créer des groupes via des tirages.

---

### 📋 Champs principaux

| Champ         | Type          | Description                                                       |
|---------------|---------------|-------------------------------------------------------------------|
| `id`          | number        | Identifiant unique de la liste                                   |
| `name`        | string        | Nom de la liste                                                   |
| `description` | string        | Description facultative de la liste                              |
| `slug`        | string        | Slug unique (identifiant textuel pour les routes)                |
| `user_id`     | number        | Identifiant de l’utilisateur propriétaire de la liste (`id_user`)|
| `is_private`  | boolean       | Si `true`, la liste est visible uniquement par son propriétaire   |
| `people`      | Person[]      | Tableau des personnes associées à la liste                       |
| `draws`       | GroupDraw[]   | Historique des tirages réalisés sur cette liste                  |


## 📊 ListStats

```ts
export interface ListStats {
  id: number;
  name: string;
  personAmount: number;
  tirageAmount: number;
  userId: number;
}
```

### 📝 Description

Représente des statistiques sur une liste, à destination des administrateurs. Permet de visualiser le nombre de personnes et de tirages associés à chaque liste.

---

<html>
<body>
<!--StartFragment--><h3 data-start="651" data-end="669">📝 Description</h3>
<p data-start="671" data-end="781">Représente une personne appartenant à une liste. Utilisée dans les groupes, les tirages et les fiches profils.</p>
<hr data-start="783" data-end="786">
<h3 data-start="788" data-end="812">## 👥 Person

```ts
export enum Gender {
  MALE = 'masculin',
  FEMALE = 'féminin',
  NOT_SPECIFIED = 'ne se prononce pas',
}

export enum Profile {
  SHY = 'timide',
  RESERVED = 'réservé',
  COMFORTABLE = "à l'aise",
}

export interface Person {
  id: number;
  first_name: string;
  last_name: string;
  age: number;
  gender: Gender;
  french_level: number;     // 0 < N < 5
  tech_level: number;       // 0 < N < 5
  dwwm: boolean;
  profile: Profile;
  slug: string;
  liste_id: number;
}
```

### 📝 Description

Représente une personne appartenant à une liste. Utilisée dans les groupes, les tirages et les fiches profils.

---

### 📋 Champs principaux

| Champ            | Type      | Description                                                |
|------------------|-----------|------------------------------------------------------------|
| `id`             | number    | Identifiant unique de la personne                          |
| `first_name`     | string    | Prénom                                                     |
| `last_name`      | string    | Nom de famille                                             |
| `age`            | number    | Âge de la personne                                         |
| `gender`         | Gender    | Genre (`masculin`, `féminin`, `ne se prononce pas`)        |
| `french_level`   | number    | Niveau de français (entre 1 et 4)                          |
| `tech_level`     | number    | Niveau technique (entre 1 et 4)                            |
| `dwwm`           | boolean   | Ancien élève DWWM (`true` ou `false`)                      |
| `profile`        | Profile   | Profil (`timide`, `réservé`, `à l'aise`)                   |
| `slug`           | string    | Identifiant textuel unique                                 |
| `liste_id`       | number    | ID de la liste à laquelle appartient la personne           |

---

### 🧠 Enums associés

#### `Gender`

| Valeur           | Affichage            |
|------------------|----------------------|
| `MALE`           | `masculin`           |
| `FEMALE`         | `féminin`            |
| `NOT_SPECIFIED`  | `ne se prononce pas` |

#### `Profile`

| Valeur         | Affichage   |
|----------------|-------------|
| `SHY`          | `timide`    |
| `RESERVED`     | `réservé`   |
| `COMFORTABLE`  | `à l'aise`  |

</body>
</html>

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