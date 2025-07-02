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