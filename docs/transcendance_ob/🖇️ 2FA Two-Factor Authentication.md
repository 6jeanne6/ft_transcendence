a voir apres a voir pris connaissance de [[🌸  USER ATHENTICATION 🌸 CONNEXION DUN USER 🌸]] et [[🗝️ JWT JASON WEB TOKEN]]
## Rappel :  le 2FA 
Un système d’authentification classique repose sur **1 facteur** 
- `email + mot de passe`
Si ce mot de passe est volé (phishing, XSS, fuite DB…), un attaquant peut se connecter.
Le **2FA ajoute une barrière supplémentaire** :
- Un **OTP (One Time Password)** 

Exemple : tu te connectes avec ton email + mot de passe puis  tu dois entrer un **code à 6 chiffres** généré par une app comme **Google Authenticator**.
Le **2FA intervient juste après la vérification du mot de passe**, mais avant la création de la session.


Plusieurs methodes existent pour le 2FA( autorisees par le sujet):
SMScodes, authenticator apps, or email-based verification.

### **méthode la plus simple pour un transcendance (MVP*)  
*Minimum Viable Product***

Pour **une SPA avec Fastify et Node.js**, la solution la plus simple et robuste à mettre en place est [[📱 Authenticator App (TOTP, type Google Authenticator)]] avec les[[⏳TOTP Time-based One-Time Password]]
- **Pourquoi ?**
    - Gratuit, pas besoin d’envoyer de mails/SMS.
    - Sécurisé et standard.
    - Très simple à intégrer avec speakeasy et les QRcode( voir [[🪛 Speakeasy]] Cest quoi? et [[🧩 QRcode dans Node JS]] Cest quoi ?) 




# 🖇️🖇️🖇️ FLOW  DU 2FA AVEC AUTHENTICATOR APP 🖇️🖇️🖇️



# 🖇️🖇️ AJOUT DE L'OPTION  SUR UN COMPTE:

## Cote front 🌝:
On ajoute un bouton `ACTIVER LA DOUBLE AUTHENTIFICATION` 
par exemple sur notre page Home ( ou ailleurs )

# Cote client 🌐: 
utilisateur clique sur ce bouton
# Cote front 🌝:
On genere une requete POST /2fa/setup vers notre back 

# Cote back 🌚:
on set up une route qui reception cette requete dans notre back
```ts
fastify.post("/2fa/setup", async (request, reply) => { 
// toutes les etapes en dessous }
```

Dans cette route on fait plusieurs choses : 

0️⃣ recuperer et authentifier notre utilisateur
1️⃣ Générer un secret unique pour cet utilisateur avec  [[🪛 Speakeasy]]. (voir GENERER LE SECRET)
2️⃣ Stocker le secret en base de données pour cet utilisateur (voir [[🪛 Speakeasy]] STOCKER LE SECRET )
 3️⃣ Générer un QR code que l'utilisateur scanne avec son app ( voir [[🧩 QRcode dans Node JS]] GENERER LE QR)
4️⃣ Envoyer le QR code(img base 64) à la SPA ([[🧩 QRcode dans Node JS]]) 

# Cote front 🌝:
On affiche le QR code recu dans la SPA via une balise image
```html
<img :src="qrCode" alt="Scannez ce QR code avec Google Authenticator">
```
et un champ texte `ENTRER CODE` et un bouton `ENVOYER`

# Cote client 🌐: 
l'utilisateur scan le QRcode avec Google Authenticator

# Cote app Google 📱 :
Google Authenticator commence à générer **des codes à 6 chiffres** toutes les 30 secondes .

# Cote client 🌐: 
l'utilisateur rentre le code genere par son app et appuie sur `ENVOYER`

# Cote front 🌝:
le bouton `ENVOYER` creer un requete POST /2fa/verify

# Cote back 🌚:
on set up une route /2fa/verify 
```ts
fastify.post("/2fa/verify", async (request: any, reply) => {
// verifie le TOTP }
```
ou on receptionne le code et on ou le verifie (voir [[🪛 Speakeasy]] VERIFIER UN CODE )
Dans le cas ou le code est accepte on set up le 2FA comme enable sur le client 
Sinon on renvoie un code invalide et le client doit recommencer le process


#  🖇️ 🖇️ GESTION DUNE CONNEXION AVEC 2FA ACTIF

-> route /login connexion classique verifie email + mdp
-> user find email + mdp valide verification de 2FAEnable dans la table user 
-> not enable (false) 
	repondre au front user connecte pas de systeme de 2FA appele
-> si enable (true)
# Cote back 🌚:
-> repondre au front ( en JSON) une demande de code TOTP

# Cote front 🌝:
recoie cette demande de code
Afficher un champ texte `ENTRER LE CODE` avec un bouton `ENVOYER`

# Cote client 🌐: 
l'utilisateur ouvre son app Google Authenticator et clic sur le nom de notre site
Utilisateur **n’a plus besoin de QR code**, car l’app Authenticator connaît déjà le secret.

# Cote app Google 📱 :
l'app google lui genere  **un code TOTP à 6 chiffres** qui change toutes les 30 secondes.

# Cote client 🌐: 
l'utilisateur rentre ce code dans le champ et appuie sur envoyer

# Cote front 🌝:
Le bouton envoyer genere une requete POST /login/2fa

# Cote back 🌚:
on set up une route /login/2fa
sur cette route on :
Récupère le secret de l’utilisateur en DB (`user.twoFASecret`).
Vérifie le code TOTP  (voir doc [[🪛 Speakeasy]] VERIFIER LE SECRET)
Si valide → renvoie le JWT final le user est connecte.
Sinon → message d’erreur **“Code 2FA invalide”**.


⚠️**Ne supprimez pas Google Authenticator** avant d’avoir désactivé le 2FA sur votre compte.
⚠️**Le QR code n’est généré qu’une seule fois** lors de la **configuration initiale**.
Si vous changez de téléphone, exportez vos comptes ou réactivez le 2FA sur le nouveau téléphone.
💡L’application fonctionne **hors ligne**, aucun internet n’est nécessaire pour générer les codes.


