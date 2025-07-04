## 🧩 **Formulaires réactifs**


this.loginForm = this.fb.group({
  email: ['', [Validators.required, Validators.email]],
  password: ['', [Validators.required]]
});

## 🔁** EventEmitter et Output**
Permet la communication enfant → parent :


@Output() openSignup = new EventEmitter<void>();

## 🔐 **Authentification**


this.authService.login(email, password).subscribe({
  next: () => this.router.navigate(['/dashboard']),
  error: (err) => this.errorMessage = 'Connexion échouée'
});

## 🔄 **Services**

constructor(private authService: AuthService) {}
👉 Utilise l’injection de dépendance (DI) d’Angular.

## 📡 **Appel API**

this.http.post(`${API_URL}/login`, { email, password });
[API_URL] : à préciser par l’équipe backend ✏️

## 🧩 **Formulaires réactifs**
Création d’un formulaire réactif via FormBuilder :

ts
Copier
Modifier
this.loginForm = this.fb.group({
  email: ['', [Validators.required, Validators.email]],
  password: ['', [Validators.required]]
});
✅ Avantages : 

Validation en temps réel

Récupération simple des valeurs via .value

Intégration facile avec les services (onSubmit → appel API)

## 🔁 **EventEmitter et @Output()**
Permet la communication composant enfant → composant parent :

ts
Copier
Modifier
@Output() openSignup = new EventEmitter<void>();

// Utilisation dans le template enfant
<button (click)="openSignup.emit()">Créer un compte</button>
➡️ Le parent peut écouter cet événement :

html
Copier
Modifier
<app-login-form (openSignup)="openSignupModal()"></app-login-form>

## 🔐 **Authentification**
Appel de l’API pour se connecter :

ts
Copier
Modifier
this.authService.login(email, password).subscribe({
  next: () => this.router.navigate(['/dashboard']),
  error: (err) => this.errorMessage = 'Connexion échouée'
});

## 🧠** Gestion dans AuthService :**

Appel API POST /login

Stockage du token JWT dans localStorage

Possibilité de créer un guard (AuthGuard) pour sécuriser les routes

## 🔄 **Services Angular**
Les services sont injectés grâce au système de dépendance (DI) d’Angular :

ts
Copier
Modifier
constructor(private authService: AuthService) {}
✅ Avantages :

Réutilisation du service dans plusieurs composants

Gestion centralisée des appels API

Logique métier encapsulée

## 📡 **Appels API**
Exemple d'appel pour se connecter :

ts
Copier
Modifier
this.http.post(`${API_URL}/login`, {
  email,
  password
});
📌 Remarques :

API_URL est une constante configurable (à mettre dans environment.ts)

Les routes exactes sont définies par l’équipe backend

On peut ajouter un HttpInterceptor pour injecter automatiquement le token

✏️ À personnaliser avec l’équipe backend
🔑 Format du token retourné à la connexion 

📬 URL de l’API (http://localhost:3000/api/... ou autre)

📂 Endpoints pour :

GET /user/me

POST /groups/:id/share

GET /groups/shared-with-me

etc.