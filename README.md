# Projet Fullstack Symfony - Angular

## Description

Ce projet consiste en une application complète de gestion des examens pour les enseignants. L'application utilise un backend basé sur API Platform avec Symfony et un frontend développé en Angular. L'application permet la gestion des examens avec des fonctionnalités telles que l'affichage, la création d'examens, et un tableau de bord dynamique.

## Prérequis

Avant de lancer l'application, assurez-vous d'avoir installé les éléments suivants :

-   **Docker** et **Docker Compose** pour la conteneurisation
-   **Node.js** et **Angular CLI** pour le développement frontend
-   **Symfony** pour le backend API

## Commande Docker Compose

Pour lancer l'application dans un environnement de développement, utilisez la commande suivante :

```bash
docker-compose -f docker-compose.yml -p dev up
```

Cela va démarrer les services suivants :

-   **Backend (API Platform - Symfony)** : API pour la gestion des examens
-   **Frontend (Angular)** : Application frontend pour interagir avec l'API
-   **Base de données (MariaDB)** : Base de données pour stocker les informations des examens

## Architecture du projet

### Backend (Symfony / API Platform)

1. **Création d'une API REST avec API Platform** :

    - **GET /api/exams** : Récupère la liste des examens.
    - **POST /api/exams** : Crée un nouvel examen.

    - **POST /api/signup** : Crée une utilisateurs.
    - **POST /api/signin** : Pour connectez.

2. **Modèle de données** :

    - **id** : Identifiant unique
    - **studentName** : Nom de l'étudiant
    - **location** : Lieu de l'examen (optionnel)
    - **date** : Date de l'examen (requis)
    - **time** : Heure de l'examen (requis)
    - **status** : Statut de l'examen (Confirmé, À organiser, Annulé, En recherche de place)

3. **Base de données** : PostgreSQL pour le stockage des données.

### Frontend (Angular)

1. **Affichage de la liste des examens** :  
   Liste des examens sous forme de tableau avec des colonnes pour le nom de l'étudiant, le lieu, la date, l'heure et le statut (avec des badges colorés).

2. **Ajout d'un nouvel examen** :  
   Formulaire pour ajouter un examen avec des champs pour le nom de l'étudiant, la date, l'heure, le statut.

3. **Page de login** :  
   Authentification avec email et mot de passe.

4. **Design** :  
   Utilisation de Tailwind CSS pour le design.

5. **Mise à jour en temps réel** :  
   Utilisation des signaux Angular pour gérer la liste des examens et afficher les totaux par statut en temps réel.

## Conteneurisation avec Docker

Les services du backend, frontend et de la base de données sont conteneurisés à l'aide de Docker. Le fichier `docker-compose.yml` permet de configurer et de démarrer l'ensemble de l'application avec la commande suivante :

```bash
docker-compose up
```

## Installation et lancement

1. Clonez le repository du projet.
2. Naviguez dans le répertoire du projet.
3. Lancez les services avec Docker Compose :

```bash
docker-compose -f docker-compose.yml -p dev up
```

Cela va construire les images nécessaires et démarrer les services de l'application.

## Structure des dossiers

-   `/backend` : [Code source du backend Symfony](https://github.com/Jehovanie/exam_track_admin.git)
-   `/frontend` : [Code source de l'application Angular](https://github.com/Jehovanie/exam_track_web.git)
-   `/docker` : [Fichiers de configuration Docker](https://github.com/Jehovanie/ExamTrack.git)
