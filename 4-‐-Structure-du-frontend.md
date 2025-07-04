🗂 4 - Structure du frontend

---

## 📁 Arborescence réelle (simplifiée)

```plaintext
src/
└── app/
    ├── adminpage/            ← Interface dédiée admin
    ├── auth/                 ← Connexion / inscription
    ├── core/                 ← Services, guards, utils partagés
    ├── DrawHistory/          ← Composant historique des tirages
    ├── Groups/               ← Gestion des groupes (création, affichage, drag & drop)
    ├── layout/               ← Header, sidebar, structure globale
    ├── legal/                ← CGU, mentions légales
    ├── ListsPage/            ← Liste principale avec CRUD personnes + tirages
    ├── mocks/                ← Données de test temporaires
    ├── models/               ← Interfaces TypeScript (User, Person, Group, etc.)
    ├── ProfilePage/          ← Page de profil utilisateur
    └── shared/
        └── footer/           ← Composant footer réutilisable


---

## 🧱 Organisation des dossiers

| Dossier             | Rôle |
|---------------------|------|
| features/           | Composants métier réutilisables |
| core/services/      | Services globaux (authentification) |
| pages/              | Vues SPA (routées) |
| shared/             | [À créer si besoin] Composants ou pipes partagés |

---

## 🧭 Routing de l'application

Le routing utilise la **structure nested** avec layout authentifié (`AuthenticatedLayoutComponent`) pour regrouper les vues réservées aux utilisateurs connectés.

---

### 🔓 Routes publiques (anonyme)

```ts
{
  path: '',
  component: HomePageComponent,
  canActivate: [NoAuthGuard]
}
{
  path: '',
  component: AuthenticatedLayoutComponent,
  canActivate: [AuthGuard],
  children: [
    { path: 'lists', component: ListsUserComponent },
    { path: 'lists/:slug', component: ListDetailComponent },
    { path: 'list-preview/:slug', component: ListPreviewComponent },
    { path: 'profile', component: ProfileComponent },
    { path: 'draw-history', component: DrawHistoryComponent },
    { path: 'admin/users', component: UsersComponent },
    { path: 'admin/stats', component: StatsComponent },
    { path: 'legal', component: MentionsLegalesComponent },
    { path: 'groups', component: GroupPageComponent },
  ]
}

🔒 Guards utilisés
AuthGuard : bloque les accès non authentifiés

NoAuthGuard : empêche les utilisateurs connectés d'accéder à / (page d'accueil publique)



