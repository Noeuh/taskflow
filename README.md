# TaskFlow

Application web de gestion de projets pour organiser les tâches, suivre leur avancement et prioriser le travail sur une plateforme centralisée, sans multiplier les outils.

>  **Projet en cours de développement** (depuis septembre 2026). Le modèle de données et l'infrastructure sont en place ; l'API REST, l'authentification et l'interface sont en construction.

## Stack technique

| Couche | Technologies |
|--------|--------------|
| Back-end | Java 21, Spring Boot 4.1, Spring Data JPA, Spring Security, Bean Validation, Lombok |
| Base de données | PostgreSQL 17 (via Docker Compose) |
| Front-end | Nuxt / Vue, pnpm |
| Outillage | Docker Compose, scripts PowerShell (`dev.ps1`, `stop.ps1`), Maven Wrapper |

## Avancement

### Fait
- [x] Modèle de données : utilisateurs, projets, tâches
- [x] Statuts de tâche : `TODO`, `IN_PROGRESS`, `DONE`
- [x] Repositories Spring Data JPA (recherche d'un utilisateur par e-mail, projets d'un utilisateur, tâches par statut)
- [x] Création automatique du schéma et horodatage (`created_at`, `updated_at`)
- [x] Configuration par variables d'environnement (`.env`)
- [x] Base PostgreSQL conteneurisée et scripts de démarrage/arrêt de la stack de développement

### En cours / prévu
- [ ] API REST (projets et tâches)
- [ ] Authentification (inscription, connexion, JWT)
- [ ] Interface : connexion, inscription, tableau de bord, liste et détail des projets, création de projet, profil

## Modèle de données

- **User** : nom, e-mail (unique), mot de passe, date de création
- **Project** : nom, description, propriétaire (`User`), dates de création et de mise à jour
- **Task** : titre, description, statut, projet (`Project`), dates de création et de mise à jour

Un utilisateur possède plusieurs projets, et un projet contient plusieurs tâches.

## Installation

### Prérequis

- [JDK 21](https://adoptium.net/)
- [Docker Desktop](https://www.docker.com/products/docker-desktop/)
- [Node.js](https://nodejs.org/) et [pnpm](https://pnpm.io/)
- PowerShell (pour les scripts de démarrage)

### Configuration

1. Clone le dépôt :

   ```bash
   git clone https://github.com/Noeuh/taskflow.git
   cd taskflow
   ```

2. Crée un fichier `.env` à la racine à partir de l'exemple :

   ```bash
   cp .env.example .env
   ```

3. Renseigne les variables. Pour la base fournie par `docker-compose.yml` :

   ```env
   DB_HOST=localhost
   DB_PORT=5432
   DB_NAME=taskflow
   DB_USERNAME=taskflow_user
   DB_PASSWORD=taskflow_pass
   JWT_SECRET=<généré avec : openssl rand -base64 32>
   JWT_EXPIRATION=86400000
   ```

### Lancer le projet

```powershell
.\dev.ps1
```

Le script démarre PostgreSQL (Docker), le back-end Spring Boot et le front-end Nuxt dans des fenêtres séparées :

| Service | URL |
|---------|-----|
| Front-end | http://localhost:3000 |
| Back-end | http://localhost:8080 |
| Base de données | localhost:5432 |

Pour arrêter la base de données :

```powershell
.\stop.ps1
```

## Structure du projet

```
taskflow/
├── taskflow-backend/     # API Spring Boot (entités, repositories)
├── taskflow-frontend/    # Application Nuxt (pages)
├── docker-compose.yml    # PostgreSQL
├── dev.ps1               # Démarre toute la stack de développement
├── stop.ps1              # Arrête la base de données
└── .env.example          # Variables d'environnement à copier dans .env
```

## Auteur

**Noé Joye** : étudiant en cycle préparatoire informatique à CESI (Lille)

- GitHub : [@Noeuh](https://github.com/Noeuh)
