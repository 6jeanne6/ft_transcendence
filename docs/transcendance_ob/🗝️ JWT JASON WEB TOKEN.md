# 🗝️🗝️ Definition

Un **token JWT (JSON Web Token)** est une **alternative aux sessions serveur** pour authentifier un utilisateur dans une SPA ou une API. C’est très courant dans les architectures modernes front/back séparées.


# 🗝️🗝️ Format 
Un JWT est composé de **3 parties**, séparées par des points :
```css
header.payload.signature
```
**Header** (en JSON, encodé en Base64)
```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```
- `alg` = algorithme de signature (ex: HMAC SHA256)
- `typ` = type (toujours JWT)

**Payload** (en JSON, encodé en Base64) 
- Contient les **claims** (informations) sur l’utilisateur :
```json
{
  "sub": "1234567890",  // id de l'utilisateur
  "email": "bob@example.com",
  "exp": 1710000000      // timestamp d'expiration
}
```
**Signature**
- Calculée avec le header + payload + secret du serveur.
- Permet de vérifier que le token **n’a pas été falsifié**.

# 🗝️🗝️Generer un JWT

🔹 Installer les dépendances
Tu as besoin de deux plugins officiels :
fastify/jwt pour signer et vérifier les tokens. 
fastify/cookie pour gérer les cookies (stocker le JWT côté navigateur).
npm install @fastify/jwt @fastify/cookie
npm install -D @types/jsonwebtoken
🔹 Initialiser Fastify avec JWT
```ts
/ 🔑 Clé secrète pour signer les JWT (à mettre dans .env en prod !)
app.register(fastifyJwt, {
  secret: "super-secret-key",
  cookie: {
    cookieName: "accessToken", // nom du cookie JWT
    signed: false              // pas besoin de signature supplémentaire
  }
});

app.register(fastifyCookie, {
  secret: "cookie-secret", // pour les cookies signés si besoin
});
```
🔹Créer une route de login (génération du JWT)
```ts
app.post("/login", async (req, reply) => {
  const { email, password } = req.body as { email: string; password: string };

  // Exemple bidon : en vrai tu dois vérifier avec bcrypt + DB
  if (email !== "test@test.com" || password !== "123456") {
    return reply.code(401).send({ error: "Invalid credentials" });
  }

  // Générer le JWT
  const token = app.jwt.sign(
    { email },                // payload
    { expiresIn: "1h" }       // options (ex: expire dans 1h)
  );

  // Mettre le JWT dans un cookie HttpOnly + Secure
  reply.setCookie("accessToken", token, {
    httpOnly: true,
    secure: true, // ⚠️ nécessaire si HTTPS
    sameSite: "lax",
    path: "/", // met le cookie sur toutes les routes
    maxAge: 3600, // 1h
  });

  return { message: "Logged in" };
});

```



# 🗝️🗝️Verifier/valider un JWT
Tu peux créer une fonction `auth` pour vérifier le JWT sur les routes protégées :

```ts
async function auth(req, reply) {
  try {
    // Vérifie le JWT (depuis le cookie "accessToken")
    await req.jwtVerify();
  } catch (err) {
    return reply.code(401).send({ error: "Unauthorized" });
  }
}

```
🔹 Exemple de route protégée
```ts
app.get("/me", { preHandler: [auth] }, async (req, reply) => {
  // Si on arrive ici, req.user contient le payload du JWT
  return { user: req.user };
});

```


# 🗝️🗝️Invalider un JWT (logout)

rien a faire apart :
### Envoyer un cookie vide
```ts
app.post("/logout", async (req, reply) => {
  reply.clearCookie("accessToken", { path: "/" });
  return { message: "Logged out" };
});

```
Une méthode simple pour le logout côté navigateur ( afin quil arrete de nous renvoyer le token d'authentification dans les prochaines requetes) est de **réécrire le cookie** :

```http
Set-Cookie: accessToken=; Path=/; Expires=Thu, 01 Jan 1970 00:00:00 GMT; HttpOnly; Secure; SameSite=Strict
```
- `accessToken=` → vide le contenu du cookie.
- `Expires=Thu, 01 Jan 1970 00:00:00 GMT` → force le navigateur à considérer le cookie comme expiré.
- `HttpOnly` → interdit l’accès côté JS (sécurité).
- `Secure` → cookie transmis uniquement sur HTTPS.
- `SameSite=Strict` → limite les fuites de cookie cross-site. *(voir doc [[🔒 Cybersecu CSRF]])*
