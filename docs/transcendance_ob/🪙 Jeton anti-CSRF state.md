
Le `state` est un **token aléatoire** que **ton app génère  dans le backend avant de rediriger vers GitHub**.
Il sert a vérifier que **la réponse reçue vient bien d’une requête initiée par ton appli**, et pas d’un attaquant qui essaierait d’injecter un code OAuth à ta place.
le frontend n’a jamais besoin de lire ou stocker ce `state`

## 🔑 Génération :  
En Node/TypeScript, tu peux utiliser :
```ts
import crypto from "crypto";

const state = crypto.randomBytes(32).toString("hex");
```

## 📦  stocker le `state` 
### Tu stockes le `state` dans un **cookie HttpOnly signé**
Avec Fastify tu as un plugin : [`@fastify/cookie`](https://github.com/fastify/fastify-cookie)

```ts
reply
  .setCookie("oauth_state", state, {
    path: "/",
    httpOnly: true,
    secure: true, // ⚠️ obligatoire en prod HTTPS
    sameSite: "lax", // ou strict si ton flow supporte
    signed: true, // ⚠️ la magie : Fastify signe automatiquement le cookie
    maxAge: 5 * 60, // expire en 5 min
  });
```
- `httpOnly: true` → le JS du frontend ne peut pas lire le cookie.
- `secure: true` → il ne sera envoyé qu’en HTTPS.
- `signed: true` → Fastify rajoute une **signature cryptographique** (via une clé secrète que tu définis dans la config du plugin).

## Dans la redirection OAuth, tu passes le même `state` :
```ts
const githubAuthUrl = `https://github.com/login/oauth/authorize?client_id=${clientId}&redirect_uri=${redirectUri}&scope=${scope}&state=${state}`;
reply.redirect(githubAuthUrl);\
```


# GitHub redirige vers ton callback
Exemple d’URL de retour :
```http
http://localhost:3000/auth/github/callback?code=abc123&state=XYZ456

```
### Ton backend vérifie le `state`

Au moment de traiter `/auth/github/callback`, tu récupères :
- le `state` venant de GitHub (dans l’URL query string)
- le `state` stocké dans ton cookie signé
Fastify déchiffre/signe automatiquement le cookie pour toi :
```ts
app.get("/auth/github/callback", async (req, reply) => {
  // Récupère "code" et "state" depuis la query string de l'URL
  // et renomme "state" en "stateFromGitHub" pour plus de clarté
  const { code, state: stateFromGitHub } = req.query as { code: string; state: string };

  // Récupère le cookie "oauth_state" et vérifie sa signature
  // Fastify signe les cookies pour éviter les modifications côté client
  const stateFromCookie = req.unsignCookie(req.cookies.oauth_state);

  // Vérifie si la signature du cookie est invalide
  if (!stateFromCookie.valid) {
    // Si la signature est invalide, renvoie un 401 Unauthorized
    return reply.status(401).send({ error: "Invalid state signature" });
  }

  // Vérifie que la valeur du state du cookie correspond à celle renvoyée par GitHub
  // Cela protège contre les attaques CSRF
  if (stateFromCookie.value !== stateFromGitHub) {
    // Si les valeurs ne correspondent pas, renvoie un 401 Unauthorized
    return reply.status(401).send({ error: "State mismatch (CSRF detected)" });
  }

  // ✅ Ici le state est valide
});
```