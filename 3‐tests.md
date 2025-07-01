# 🧪 3 - Tests unitaires

## 📦 Outils

- Framework : Jasmine
- Runner : Karma
- Outils Angular : TestBed, `ComponentFixture`, `HttpTestingController`, etc.

---

## 🔍 Tests réalisés

| Composant / Service         | Type de test         | Fichier         | Résultat |
|----------------------------|----------------------|------------------|----------|
| AuthService                | Connexion OK/KO      | `auth.service.spec.ts` | ✅ |
| LoginFormComponent         | Formulaire valide    | `login-form.component.spec.ts` | ✅ |
| SignupModalComponent       | Modale visible       | `signup-modal.component.spec.ts` | ✅ |

---

## ▶️ Lancer les tests

```bash
ng test
