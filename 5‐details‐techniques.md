## 🧩 Formulaires réactifs


this.loginForm = this.fb.group({
  email: ['', [Validators.required, Validators.email]],
  password: ['', [Validators.required]]
});

🔁 EventEmitter et Output
Permet la communication enfant → parent :


@Output() openSignup = new EventEmitter<void>();

🔐 Authentification


this.authService.login(email, password).subscribe({
  next: () => this.router.navigate(['/dashboard']),
  error: (err) => this.errorMessage = 'Connexion échouée'
});

🔄 Services

constructor(private authService: AuthService) {}
👉 Utilise l’injection de dépendance (DI) d’Angular.

📡 Appel API

this.http.post(`${API_URL}/login`, { email, password });
[API_URL] : à préciser par l’équipe backend ✏️