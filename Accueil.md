# Game Core Launcher API

Bienvenue sur le Wiki du projet **Game Core Launcher API**.

Cette API REST a pour objectif de fournir une base permettant de gérer différentes ressources liées à un launcher de jeux vidéo.

## Technologies utilisées

* **Node.js** : environnement d'exécution JavaScript côté serveur.
* **Express.js** : framework permettant de créer l'API REST.
* **npm** : gestionnaire de paquets Node.js.
* **MySQL** : système de gestion de base de données.
* **Git / GitHub** : gestion de versions et hébergement du projet.
* **Postman** : tests des différentes routes de l'API.

## Installation

### Prérequis

Avant de lancer le projet, il faut avoir installé :

* Node.js
* npm
* MySQL

### Installation des dépendances

Depuis le dossier du projet :

```bash
npm install
```

Cette commande installe automatiquement les dépendances présentes dans `package.json`.

## Configuration

Les variables d'environnement sont stockées dans un fichier `.env`.

Exemple :

```env
PORT=3033
```

Le fichier `.env` ne doit pas être envoyé sur GitHub.

Un fichier `.env.example` est fourni afin d'indiquer les variables nécessaires à la configuration du projet.

## Lancement de l'API

Pour démarrer le serveur :

```bash
node server.js
```

L'API est alors disponible sur :

```text
http://localhost:3000
```

## Première route

La route principale :

```http
GET /
```

Retourne :

```json
{
    "message": "Welcome to the API"
}
```

## Routes disponibles

### Produits

```http
GET /api/products
```

Cette route permet actuellement de récupérer la liste des produits.

Exemple de réponse :

```json
[
    {
        "id": 1,
        "name": "Produit exemple"
    }
]
```

## Architecture

```text
Game-Core-Launcher-API/
│
├── .env
├── .gitignore
├── app.js
├── package-lock.json
├── package.json
├── server.js
│
├── config/
│   └── database.js
│
├── controllers/
│   └── productController.js
│
├── entities/
│   └── Product.js
│
└── routes/
    ├── router.js
    └── products.js
```

## Organisation du code

Le projet utilise une séparation des responsabilités :

```text
Client
 ↓
Routes
 ↓
Controllers
  ↓
Entities / Database
 ↓
Response
```

Cette organisation permet de rendre le projet plus facile à maintenir et à faire évoluer.
