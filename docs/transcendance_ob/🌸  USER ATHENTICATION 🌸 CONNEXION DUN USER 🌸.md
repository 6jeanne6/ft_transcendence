Rejoint 2 MAJOR modules : 
-> User Management 
 `Users can securely subscribe to the website.
`` Registered users can securely log in.
->Implement Two-Factor Authentication (2FA) and JWT
`Utilize JSON Web Tokens (JWT) as a secure method for authentication and
`authorization, ensuring that user sessions and access to resources are managed securely.
` Ensure that JWT tokens are issued and validated securely to prevent unauthorized access to user accounts and sensitive data`

# Pourquoi  ces 2  modules sont lies ? 🌸
La maniere la plus securise et la plus simple de proposer a nos utilisateurs une authentification securise est le  [[🗝️ JWT JASON WEB TOKEN]] , methode securise pour authentifier une connexion par les cookies.
(ex:user fanfan s'est connecte, son email et son mdp on etait verifier dans la DB , le back sait que cest elle grave a ce token dans les cookies.
(jusqua un temps preciser par nous meme dans le back ou ce token sera expirer et lutilisateur devra de se reconnecter )

🌸🌸 Vous trouverez plus bas un resume plus ou moins technique des etapes securisees ( cest tout l'enjeu) de connexion/ deconnexion et inscription.🌸🌸 

# 🌸 LES ETAPES DUNE CONNEXION :

## 1) FORMULAIRES
le frontend affiche des champs email + mot de passe. 
A proteger des attaques XSS *( voir doc [[🔒Cybersecu XSS]] )*
L’utilisateur tape son mot de passe → c’est en clair dans la mémoire du navigateur
## 2) REQUETE AU BACKEND
le frontend fait `POST /login` avec `{ email, password }` dans le **body**.
-**Oui, c’est en clair dans la requête HTTP**, mais **chiffré par TLS (HTTPS)** → donc personne ne peut l’intercepter en chemin. *( voir doc  [[🔒 Cybersecu TLS & HTTPS]])*
En **local sans HTTPS**, c’est ok pour apprendre, mais en prod : **toujours HTTPS**.****

## 3) VERIFICATION COTE BACKEND 
Le backend cherche l’utilisateur en DB via son `email`.
Il récupère le **hash stocké**( (ex: `bcryptHash`)* *(voir doc [[🔒Cybersecu bcrypt et le "hashage"]])*
Il applique bcrypt.compare(passwordClair, bcryptHash) → qui fait le hachage et compare.
*⚠️ Attention : on ne “rehash” pas soi-même le mot de passe, on utilise une fonction de comparaison (bcrypt.compare).*

## 4)Génération du JWT
Si email + mdp sont bons → le backend crée un JWT signé avec :
sub: id utilisateur
exp: date d’expiration (Exemple : expire dans 15 min ou 1h).
d’autres infos utiles (rôles, email…)* *(voir doc [[🗝️ JWT JASON WEB TOKEN]] format et generation)
## 5) Retour au frontend
Le backend envoie le JWT dans la réponse à /login dans un cookie **HTTPOnly + Secure**  . 
*( voir doc [[🍪 les Cookies HTTP]])*
## 6)Requêtes suivantes
le navigateur va continuer denvoyer automatiquement le token  
Avec un cookie HttpOnly pas besoin de rajouter de headers toi-même 
Tu configures ton fetch avec `credentials: "include"` et basta :
```ts
fetch("/me", {
//tous nos truc body header nianiania 
  credentials: "include"
});

```
Le navigateur mettra le cookie automatiquement dans la requête, en toute sécurité.

7)**Validation côté backend**
Le backend **vérifie la signature et la validité du token**.   *( voir doc [[🗝️ JWT JASON WEB TOKEN]] la validation)*
Si le JWT est valide → il autorise l’accès aux routes protégées.
Sinon → `401 Unauthorized`.


# 🌸 LES ETAPES DE  DECONNEXION 

## 1) Invalider le token côté serveur. 
*(voir doc  [[🗝️ JWT JASON WEB TOKEN]] l'invalidation)*
## 2) Supprimer ou expirer le cookie côté client (navigateur).

## 3) Rediriger l’utilisateur vers la page de login. 
( en l'occurence rappeler le script pour afficher une page de login dans le cas de notre SPA)


# 🌸 LES ETAPES DUNE INSCRIPTION 

## 1) Formulaire d’inscription
Le frontend affiche les champs nécessaires, par exemple : Email Mot de passe Alias
L’utilisateur remplit le formulaire. Le mot de passe est **en clair dans la mémoire du navigateur** jusqu’à l’envoi.

## 2) Requête au backend
Le frontend envoie une requête `POST /signup` avec un body JSON :
```
{
  "email": "user@example.com",
  "password": "monMotDePasse",
  "Alias": "prout"
}

```
⚠️ Le mot de passe est **transmis en clair**, mais si la requête passe par **HTTPS**, il est sécurisé pendant le transit.

## 3) Vérification côté backend
Le backend effectue plusieurs vérifications :
Vérifier que l’email n’existe pas déjà en base.    
Vérifier la validité du mot de passe (longueur, complexité).
vérifier les autres champs (alias deja utilise).
Si les vérifications échouent → retour d’une erreur (ex: `400 Bad Request`).

## 4) Hachage du mot de passe
Le backend **ne stocke jamais le mot de passe en clair**.
Utiliser un algorithme sécurisé comme **bcrypt** :
```ts
const hash = await bcrypt.hash(password, saltRounds);

```
Stocker ensuite le hash dans la base de données. 

## 5) Création de l’utilisateur
Le backend crée un utilisateur dans la base de donnees avec :
 Email
Hash du mot de passe
Autres informations (alias, date de signature des conditions dutilisation rgpd etc.)

## 6) Retour au frontend
Le backend renvoie :
un message de succès (`201 Created`),
Le frontend peut alors rediriger l’utilisateur vers la page de login.