# API et tests

## Route principale

### GET `/`

Cette route permet de vérifier que le serveur fonctionne.

### Requête

```bash
curl.exe http://localhost:3000
```

### Réponse

```json
{
    "message": "Welcome to the API"
}
```

---

## Utilisateurs

### GET `/api/users`

Cette route permet de récupérer la liste des utilisateurs.

### Requête

```bash
curl.exe http://localhost:3000/api/users
```

### Réponse

```json
[
    {
        "id": 1,
        "name": "Alice"
    }
]
```

## Fonctionnement

La requête suit le chemin suivant :

```text
Client
  │
  │ GET /api/users
  ▼
app.js
  │
  ▼
routes/users.js
  │
  ▼
controllers/users.js
  │
  ▼
getUsers()
  │
  ▼
Réponse JSON
```

Cette séparation permet de ne pas mélanger la définition des routes avec la logique métier.

## Test d'une route inexistante

Une route qui n'existe pas doit retourner le code HTTP :

```text
404 Not Found
```

Exemple :

```bash
curl.exe -i http://localhost:3000/users
```

Le serveur doit retourner une réponse contenant :

```text
HTTP/1.1 404 Not Found
```
