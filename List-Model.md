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
