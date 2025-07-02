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

### 📋 Champs principaux

| Champ            | Type     | Description                                            |
|------------------|----------|--------------------------------------------------------|
| `id`             | number   | Identifiant unique de la liste                         |
| `name`           | string   | Nom de la liste                                        |
| `personAmount`   | number   | Nombre de personnes présentes dans cette liste         |
| `tirageAmount`   | number   | Nombre de tirages effectués sur cette liste            |
| `userId`         | number   | Identifiant de l'utilisateur propriétaire de la liste  |
