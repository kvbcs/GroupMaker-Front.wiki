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
