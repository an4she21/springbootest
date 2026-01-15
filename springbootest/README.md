# Spring Boot & React JS - Application de Gestion de Voitures

Application Full Stack développée avec Spring Boot (Backend) et React JS (Frontend) pour la gestion de voitures et leurs propriétaires.

## Structure du Projet

- **Backend**: Spring Boot avec Spring Data JPA, H2 Database
- **Frontend**: React JS avec React Bootstrap

## Prérequis

- Java 17+
- Maven
- Node.js et npm

## Installation et Exécution

### Backend (Spring Boot)

1. Naviguez vers le répertoire racine du projet
2. Exécutez l'application Spring Boot:
```bash
./mvnw spring-boot:run
```

L'application backend sera accessible sur `http://localhost:8080`

### Frontend (React)

1. Naviguez vers le dossier frontend:
```bash
cd frontend
```

2. Installez les dépendances:
```bash
npm install
```

3. Démarrez l'application React:
```bash
npm start
```

L'application frontend sera accessible sur `http://localhost:3000`

## Fonctionnalités

- **Gestion des Voitures**: Ajout, affichage et suppression de voitures
- **Gestion des Propriétaires**: Association des voitures avec leurs propriétaires
- **Interface Utilisateur**: Formulaire d'ajout et liste des voitures avec notifications Toast

## Base de Données

L'application utilise H2 Database (in-memory) pour le développement. La console H2 est accessible sur:
`http://localhost:8080/h2-console`

Configuration dans `application.properties`:
- URL: `jdbc:h2:mem:testbd`
- Username: `sa`
- Password: (vide)

## API REST

### Voitures
- `GET /voitures` - Liste toutes les voitures
- `GET /voitures/{id}` - Récupère une voiture par ID
- `POST /voitures` - Crée une nouvelle voiture
- `PUT /voitures/{id}` - Met à jour une voiture
- `DELETE /voitures/{id}` - Supprime une voiture

### Propriétaires
- `GET /proprietaires` - Liste tous les propriétaires
- `GET /proprietaires/{id}` - Récupère un propriétaire par ID
- `POST /proprietaires` - Crée un nouveau propriétaire

