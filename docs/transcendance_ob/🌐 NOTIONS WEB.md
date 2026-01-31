
# 🌍 Notions Web : Routes, HTTP, URL & Config Serveur

## 📌 1. Les **Routes**

Une **route** correspond à un chemin (URL) qu’un serveur reconnaît et associe à une action.

Exemple :

- `/` → page d’accueil
- `/login` → page de connexion
- `/api/users` → récupération des utilisateurs en JSON
    
👉 Dans un serveur (Fastify, Express, Nginx, etc.), on configure des routes pour dire **"si un client demande cette URL, je réponds avec ça"**.

#### Exemple en Fastify :

```ts
fastify.get("/api/users", async (req, reply) => {
return [{ id: 1, name: "Alice" }, { id: 2, name: "Bob" }];
});
```

#### Exemple en Nginx :

```nginx
server {
    listen 80;

    location /api/users {
        root /var/www/html;
        default_type application/json;
        try_files /users.json =404;
    }
}
```

Explication :
Quand on fait GET /api/users, Nginx renvoie le fichier users.json avec le bon type MIME (application/json).
C’est statique : pas de logique dynamique possible.


## 📌 2. Les **Requêtes HTTP**

Une **requête HTTP** est envoyée par le **client (navigateur, application, etc.)** vers le **serveur**.

Elle contient :

- **Méthode HTTP** (ce que le client veut faire)
    
    - `GET` → récupérer une ressource
    - `POST` → envoyer des données
    - `PUT` → modifier une ressource
    - `DELETE` → supprimer une ressource
        
- **URL** (chemin demandé)
- **Headers** (informations supplémentaires : type de contenu, cookies, authentification, etc.)
- **Body** (corps de la requête → utilisé avec `POST`, `PUT` pour envoyer des données, souvent en JSON)
    

Exemple de requête `POST` :
``` pgsql
POST /api/login HTTP/1.1
Host: localhost:3000
Content-Type: application/json
{
  "username": "alice",
  "password": "1234"
}
```



## 📌 3. Les **Réponses HTTP**

Une **réponse HTTP** est ce que le serveur renvoie au client.

Elle contient :

- **Code de statut** (indique le résultat)
    
    - `200 OK` → succès
    - `201 Created` → ressource créée
    - `400 Bad Request` → erreur côté client
    - `401 Unauthorized` → non authentifié
    - `404 Not Found` → ressource inexistante
    - `500 Internal Server Error` → bug serveur
- **Headers** (informations sur la réponse, ex : type de contenu)
- **Body** (données renvoyées → HTML, JSON, fichier, etc.)
    

Exemple de réponse JSON :
```css
HTTP/1.1 200 OK
Content-Type: application/json

{
  "message": "Bienvenue Alice!"
}
```

## 📌 4. Les **URL**

Une URL (Uniform Resource Locator) est l’adresse utilisée pour accéder à une ressource sur le web.

Structure :
```bash
http://example.com:8080/api/users?id=42#section
```
- **http://** → protocole
- **example.com** → nom de domaine (ou IP du serveur)
- **:8080** → port (optionnel, par défaut : 80 pour HTTP, 443 pour HTTPS)
- **/api/users** → chemin (route)
- **?id=42** → query string (paramètres envoyés dans l’URL)
- **#section** → fragment (ancre dans la page, non envoyé au serveur)

👉 Les **routes** côté serveur utilisent la partie chemin `/api/users`.

*paragraph sur les config de server a faire ( vendredi)*
