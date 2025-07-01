## 🗂 Arborescence (simplifiée)

src/
├── app/
│ ├── features/
│ │ ├── login-form/
│ │ └── signup-modal/
│ ├── core/
│ │ └── services/auth.service.ts
│ └── pages/
│ └── home/

yaml
Copier
Modifier

---

## 🧱 Organisation des dossiers

| Dossier             | Rôle |
|---------------------|------|
| features/           | Composants métier réutilisables |
| core/services/      | Services globaux (authentification) |
| pages/              | Vues SPA (routées) |
| shared/             | [À créer si besoin] Composants ou pipes partagés |

---

## 📌 Gestion du routing

const routes: Routes = [
  { path: '', component: HomePageComponent },
  // ...
];

