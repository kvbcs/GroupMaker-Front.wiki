🧪 3 - Tests unitaires

---

## 📦 Outils

| Outil             | Description |
|------------------|-------------|
| **Framework**     | Jasmine     |
| **Runner**        | Karma       |
| **Utilitaires Angular** | `TestBed`, `ComponentFixture`, `HttpTestingController`, `fakeAsync`, `tick`, etc. |

---

## 🔍 Tests réalisés

| Composant / Service          | Type de test                         | Fichier                                 | Résultat |
|------------------------------|--------------------------------------|-----------------------------------------|----------|
| `AuthService`                | Connexion OK / KO                    | `auth.service.spec.ts`                  | ✅       |
| `LoginFormComponent`         | Formulaire valide + erreurs          | `login-form.component.spec.ts`          | ✅       |
| `SignupModalComponent`       | Affichage / validation de modale     | `signup-modal.component.spec.ts`        | ✅       |
| `GroupComponent`             | Drag & drop fonctionnel              | `group.component.spec.ts`               | ✅       |
| `SidebarComponent`           | Affichage conditionnel (admin/user)  | `sidebar.component.spec.ts`             | ✅       |
| `UserProfileComponent`       | Affichage et modification des infos  | `user-profile.component.spec.ts`        | ✅       |
| `AdminDashboardComponent`    | Statistiques et suppression user     | `admin-dashboard.component.spec.ts`     | ✅       |
| `HeaderComponent`            | Boutons login/logout visibles        | `header.component.spec.ts`              | ✅       |

---

## ⚠️ À tester prochainement

| Composant                    | Objectif de test                     | Statut      |
|-----------------------------|--------------------------------------|-------------|
| `ListComponent`             | CRUD listes, affichage dynamique     | 🕓 À faire  |
| `DrawHistoryComponent`      | Affichage des tirages validés        | 🕓 À faire  |

---

## ▶️ Lancer les tests

```bash
ng test
