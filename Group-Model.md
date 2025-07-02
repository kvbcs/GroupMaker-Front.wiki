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
