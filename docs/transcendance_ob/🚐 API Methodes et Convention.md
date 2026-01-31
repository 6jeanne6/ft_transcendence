
**API (Application Programming Interface)** côté web, c’est **une porte d’entrée** par laquelle le **front** (ton client) communique avec ton **back** (ton serveur).

- Le **front** ne va **jamais** directement taper dans la base de données.
- Le **back** reçoit les requêtes HTTP du front → il interagit avec la base (SQLite chez toi) → il renvoie une réponse en JSON au front.
- C’est donc le **back** qui est la “couche intermédiaire” (l’API).
### 🚦 Exemple concret avec ton proxy `/api/`

1. **Le front (React/Node TS)** fait une requête :
``` bash
GET api/user
```
 - (grâce à ton proxy, ça pointe vers le backend Fastify)
2. **Le backend (Fastify)** reçoit la requête sur `/api/users`.
il execute une logique ( exemple recuperer les users de la db)
```ts
const users = await db.select().from(usersTable);
```
il formatte une reponse:
```json
{
  "status": "success",
  "data": [
    { "id": 1, "username": "alice" },
    { "id": 2, "username": "bob" }
  ]
}
```
3. **Le front** reçoit ce JSON et l’affiche dans l’UI.

### ⚡ Résumé : qu’est-ce que “implémenter une API” ?

Implémenter une API REST (ce que vous faites) c’est :

1. **Définir des endpoints** (des routes, ex : `/api/users`, `/api/auth/login`, etc.)
2. **Associer chaque endpoint à une logique métier** (ex : aller chercher un user dans SQLite, vérifier un mot de passe, créer une partie de Pong, etc.)
3. **Toujours répondre en JSON** (standard, facile à consommer par le front).
4. **Respecter les conventions HTTP** (méthodes `GET`, `POST`, `PUT`, `DELETE` ; statuts 200, 404, 500…).


# Conventions Générales

### 1. Format des réponses

- Toutes les réponses sont en **JSON**.
- Structure standardisée :
```json
{
  "status": "success" | "error",
  "data": { ... },
  "message": "Optional message"
}
```
### 2. Codes HTTP

- **200 OK** → succès
- **201 Created** → ressource créée
- **400 Bad Request** → erreur côté client
- **401 Unauthorized** → authentification nécessaire
- **403 Forbidden** → accès interdit
- **404 Not Found** → ressource inexistante
- **500 Internal Server Error** → erreur serveur

### 3. Authentification

- **JWT** (JSON Web Token) dans l’en-tête :
`Authorization: Bearer <token>`
- Refresh token + expiration à gérer côté backend.

## 📖 Endpoints API
### 1 Authentification

- **POST** `/api/auth/register` → création d’un utilisateur
- **POST** `/api/auth/login` → connexion, renvoie un JWT
- **POST** `/api/auth/logout` → invalider le token
- **GET** `/api/auth/me` → récupérer les infos du user courant

### 2 Utilisateurs
- **GET** `/api/users` → liste des utilisateurs
- **GET** /api/users/:id` → détails utilisateur
- **PUT** `/api/users/:id` → mise à jour
- **DELETE** `/api/users/:id` → suppression

### 3 Partie Jeu (Pong / Ladder)

- **POST** `/api/match` → créer une partie
- **GET** `/api/match/:id` → détails d’une partie
- **GET** `/api/ladder` → classement
