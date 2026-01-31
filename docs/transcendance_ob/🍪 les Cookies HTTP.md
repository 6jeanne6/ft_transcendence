Les **cookies** sont de petits morceaux de données envoyés par un serveur et stockés par le navigateur.  
Ils sont automatiquement renvoyés au serveur lors de futures requêtes, selon certaines règles.

---

## 1️⃣ Création d’un cookie

Un cookie est créé par le serveur via le header **`Set-Cookie`** :
```http
HTTP/1.1 200 OK
Set-Cookie: sessionId=abc123; Path=/; HttpOnly; Secure; SameSite=Lax

```
Ensuite, le navigateur le stocke et l’ajoute automatiquement dans les futures requêtes correspondantes :
```http
GET /profile HTTP/1.1
Cookie: sessionId=abc123

```

## 2️⃣ Attributs principaux

### 🔹 `Name=Value`

- Contenu du cookie (clé/valeur).
- Exemple : `sessionId=abc123`.

---

### 🔹 `Path`

- Définit les routes pour lesquelles le cookie est envoyé.
- `Path=/` → toutes les routes.
- `Path=/api/` → seulement les routes commençant par `/api/`.

---

### 🔹 `Domain`

- Définit sur quel domaine le cookie est envoyé.
- `Domain=example.com` → envoyé à `example.com` et ses sous-domaines (`api.example.com`).
- Par défaut → domaine exact du serveur qui a créé le cookie.

---

### 🔹 `HttpOnly`

- Rend le cookie **inaccessible en JavaScript** (`document.cookie`).
- Protège contre les attaques **XSS**. *(voir doc Cybersecu)*
- Utilisé pour stocker des tokens sensibles (JWT, session).

---

### 🔹 `Secure`

- Le cookie n’est envoyé **que via HTTPS**.
- Protège contre l’interception en clair.

---

### 🔹 `SameSite`

- Contrôle si le cookie est envoyé lors de requêtes cross-site (utile contre **CSRF**). *(voir doc cybersecu)*
- `Strict` → jamais envoyé en cross-site.
- `Lax` → envoyé sur les navigations normales (clics, GET).
- `None` → toujours envoyé, mais nécessite `Secure`.

---

### 🔹 `Expires` et `Max-Age`

- Définit la durée de vie du cookie.
- `Expires=Wed, 21 Oct 2025 07:28:00 GMT`
- `Max-Age=3600` → 1h.
- Sans ces attributs → cookie de **session** (supprimé à la fermeture du navigateur).    

---

## 3️⃣ Types de cookies

- **Session cookie** → disparaît quand le navigateur se ferme.
- **Persistent cookie** → reste après redémarrage (grâce à `Expires` ou `Max-Age`).
- **Secure/HttpOnly cookie** → protégé contre XSS et sniffing.

---

## 4️⃣ Bonnes pratiques pour la sécurité

- Toujours mettre :
    
    - `HttpOnly` (protection XSS)
    - `Secure` (obligatoire en prod HTTPS)
    - `SameSite=Lax` (par défaut)
- Ne jamais stocker de **mot de passe** dans un cookie.
- Utiliser les cookies pour stocker des  tokens JWT** (pas les infos sensibles directement).

---

## 5️⃣ Exemple complet
```http
Set-Cookie: accessToken=eyJhbGciOi...; 
  Path=/; 
  HttpOnly; 
  Secure; 
  SameSite=Strict; 
  Max-Age=3600

```
- `accessToken=...` → valeur du cookie (ici un JWT).
- `Path=/` → dispo partout.
- `HttpOnly` → pas accessible en JS.
- `Secure` → envoyé seulement en HTTPS.
- `SameSite=Strict` → jamais envoyé si la requête vient d’un autre site.
- `Max-Age=3600` → expire après 1h.
