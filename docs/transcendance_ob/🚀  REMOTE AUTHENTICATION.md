
A CONTINUER APRES AVOIR VU UNE CONNEXION SECURISE  CLASSIQUE 
[[🌸  USER ATHENTICATION 🌸 CONNEXION DUN USER 🌸]]

# 🚀 Comprendre les bases d’OAuth 2.0

## OAuth 2.0 est un **protocole d’autorisation**.
Il est utilisé pour que ton application (ton site SPA + ton backend) puisse demander à un fournisseur externe (ici GitHub) :
`« Est-ce que je peux accéder à certaines infos de l’utilisateur (par ex. son nom, son email) avec son accord ? »`
👉 L’idée principale : l’utilisateur ne donne jamais son mot de passe à ton site.
C’est GitHub qui authentifie l’utilisateur, puis qui dit à ton application :
`« OK, cette personne s’est connectée chez moi, voici un jeton (token) qui prouve qui elle est. »`


# 🚀 🚀 SETUP

Tu dois créer une **OAuth App** sur GitHub (dans [Settings → Developer settings → OAuth Apps](https://github.com/settings/developers)
- C’est là que tu déclares :
    - Le **nom de ton app** (visible par l’utilisateur)
    - L’**URL de callback** (où GitHub redirigera après login 
    →( ex :`http://localhost:3000/callback` pour dev local)
    - Ton **homepage URL** (optionnel en dev, utile en prod)
    - le logo
GitHub te donnera alors :
- un **Client ID** (identifiant public, que tu mets dans tes requêtes côté front),
- un **Client Secret** (clé privée, à garder uniquement côté backend).
**le client secret n’est jamais exposé au front**, il sert uniquement pour sécuriser l’échange de code contre le token côté backend.
Stocker  dans une variables d’environnement est le moyen le plus courant et sécurisé.
 Exemple `.env` (jamais commit dans Git !) :
```env
GITHUB_CLIENT_ID=abc123
GITHUB_CLIENT_SECRET=supersecretkey
JWT_SECRET=uneautrecle
```
Dans ton backend Node/TS, tu peux y accéder via `process.env` :
```ts
const clientId = process.env.GITHUB_CLIENT_ID;
const clientSecret = process.env.GITHUB_CLIENT_SECRET;
```
Avantages : facile à changer entre dev, staging et prod, pas exposé au code source public.


## 🚀🚀  LES ÉTAPES D’UNE CONNEXION AVEC GITHUB (OAuth 2.0)

## 1) Bouton de connexion
Le frontend affiche un bouton **“Se connecter avec GitHub”**.  
Quand l’utilisateur clique, le frontend **redirige** le navigateur vers **GitHub OAuth Authorization URL** :
```http
https://github.com/login/oauth/authorize
  ?client_id=TON_CLIENT_ID
  &redirect_uri=https://backend/callback
  &scope=user:email
  &state=random_string

```
- `client_id` : identifiant Client ID donne par github 
- `redirect_uri` :
*Où doit pointer ton `redirect_uri` ?
👉 **C’est toujours ton backend** qui doit recevoir le callback de GitHub, pas ton front.  
Pourquoi ?
-GitHub t’envoie `code + state`
Tu dois échanger ce `code` contre un **access token GitHub secret** avec ton `client_secret` (⚠️ à ne **jamais** exposer au front).

- `scope` :  détermine **quelles données tu demandes au user GitHub**.  
exemple pour nous  : 
read:user → lire les infos publiques de l’utilisateur / user:email → lire son adresse email principale
- `state` : jeton anti-CSRF (généré côté  back, puis vérifié au retour) *voir doc  [[🪙 Jeton anti-CSRF state]]*

## 2) Consentement utilisateur
L’utilisateur est sur GitHub.  
Il voit : “Autoriser l’application XXX à accéder à vos infos”.  
S’il clique **“Authorize”**, GitHub redirige vers ton back.
*(le backend fait tout l’OAuth puis redirige ensuite vers le front (page succès ou échec).
Ton utilisateur “ne voit” que ton front, mais sous le capot il a fait un aller-retour par le backend.)

## 3) Redirection vers ton backend
GitHub redirige l’utilisateur vers `https://tonback/callback` avec deux paramètres dans l’URL :
```http
http://localhost:3000/auth/github/callback?code=CODE_TEMP&state=XYZ456
```
- `code` : un **code temporaire** (valable 1 minute environ)
- `state` : doit correspondre à celui que tu avais envoyé (voir doc [[🪙 Jeton anti-CSRF state]])
la vérification de state doit être faite **avant toute action côté backend**, sinon l’attaque CSRF n’est pas bloquée.

## 4) Échange du code côté backend
Le backend contacte **GitHub API**  avec son client ID et son client_secret:
```http
POST https://github.com/login/oauth/access_token
  client_id=TON_CLIENT_ID
  client_secret=TON_CLIENT_SECRET // donne par github stocker dans .env
  code=CODE_TEMP
  redirect_uri=...

```
➡️ GitHub renvoie un **access_token GitHub** (par ex. `gho_123abc...`).

## 5) Récupération des infos utilisateur
Avec cet `access_token`, ton **backend** appelle GitHub API pour récupérer les infos du user :
```http
GET https://api.github.com/user
Authorization: Bearer gho_123abc...
```
➡️ GitHub répond avec un JSON (login, email…).
**tu n’as besoin que des infos utilisateur pour créer ou recuperer le compte**, ce token est temporaire et peut être jeté après usage.


## 6) Création ou récupération utilisateur en DB
Côté backend :
- Vérifier si un utilisateur avec cet **email** existe déjà en DB.
Si non → créer un nouvel utilisateur (sans mot de passe, car GitHub gère).
Si oui → récupérer l’utilisateur existant.

## 7) Génération du JWT (local)
plus qua creer le flow de connexion comme dhabitude maintenant que notre user est authentifier
Le backend génère un **JWT interne** (ton propre token, pas celui de GitHub), contenant par ex. :
```json
{
  "sub": "userIdInterne123",
  "provider": "github",
  "exp": "1h"
}
```
➡️ Ce JWT est ensuite renvoyé au frontend dans un **cookie HttpOnly + Secure**. ( comme dhab)

## 8) Utilisation classique du JWT
À partir de maintenant, exactement comme ton flow classique JWT :
- Le navigateur renvoie automatiquement le cookie avec `credentials: "include"`.
- Le backend vérifie la validité du JWT à chaque requête.

# 🚀🚀 LES ÉTAPES DE DÉCONNEXION

(Pareil que dans ton flow JWT classique)
1. Invalider le JWT côté serveur (blacklist ou attendre l’expiration).
2. Supprimer/expirer le cookie côté client.
3. Rediriger l’utilisateur vers la page de login.

# la différence clé :  
Au lieu de vérifier **email + mot de passe**, tu délègues l’authentification à **GitHub**, et ton backend ne fait que **valider + transformer** l’identité GitHub en un **compte local avec JWT**

✅ **Résumé  pour Transcendance**
- Front : bouton GitHub → redirection vers **GitHub**.
- Backend : reçoit le callback, vérifie `state`, échange le `code` contre un **access token GitHub** via **client_secret**.
- Backend : récupère infos utilisateur → crée user local si nécessaire → génère JWT interne.
- Front : reçoit JWT dans cookie HttpOnly, l’utilise pour authentifier toutes les requêtes suivantes.