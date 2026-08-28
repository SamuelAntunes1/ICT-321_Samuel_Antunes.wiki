# Architecture du projet

Le projet est organisé en plusieurs dossiers afin de séparer les différentes responsabilités de l'API.

```text
├── .env
├── .gitignore
├── app.js
├── package-lock.json
├── package.json
├── README.md
├── server.js
│
├── controllers/
│   └── users.js
│
├── docs/
│   ├── IDESetup.md
│   └── ProjectSetup.md
│
├── middleware/
│   └── errorHandler.js
│
└── routes/
    └── users.js
```

## Fichiers principaux

### `app.js`

Configure l'application Express.

Il permet notamment de :

* créer l'application Express ;
* activer le middleware JSON ;
* importer les routes ;
* définir la route principale `/`.

### `server.js`

Démarre le serveur.

Il charge les variables d'environnement et utilise le port défini dans `.env`.

### `.env`

Contient les variables d'environnement utilisées par l'application.

Exemple :

```env
PORT=3000
```

### `.gitignore`

Indique les fichiers et dossiers qui ne doivent pas être envoyés dans le dépôt Git.

## Routes

Le dossier `routes` contient les routes de l'API.

### `routes/users.js`

Contient les routes concernant les utilisateurs.

La route actuelle est :

```http
GET /api/users
```

## Controllers

Le dossier `controllers` contient la logique métier.

### `controllers/users.js`

Contient la fonction permettant de récupérer les utilisateurs.

## Middleware

Le dossier `middleware` est destiné aux traitements intermédiaires de l'API, notamment la gestion des erreurs.

## Docs

Le dossier `docs` contient la documentation technique du projet.
