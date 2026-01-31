# 🎯 CSRF (Cross-Site Request Forgery)

## 1️⃣ Définition simple

Une attaque **CSRF** consiste à **tromper ton navigateur** pour qu’il envoie une requête authentifiée (avec tes cookies) **à ton insu** vers un site où tu es déjà connecté.

👉 L’attaquant **ne vole pas ton cookie** (comme en XSS), mais il **l’exploite** à ta place.
## 2️⃣ Exemple concret

1. Tu es connecté sur `banque.com`, ton cookie `sessionId=abc123` est stocké.
2. L’attaquant t’envoie un lien ou un mail avec une image piégée :
```html
<img src="https://banque.com/virement?to=evil&amount=1000" />
   ```
   3. Ton navigateur, en chargeant l’image, envoie **automatiquement** ta requête HTTP vers `banque.com` :
   ```html
GET /virement?to=evil&amount=1000 HTTP/1.1
Host: banque.com
Cookie: sessionId=abc123   <-- ton cookie de session est ajouté !

   ```
   4. Résultat : un virement est effectué **sans ton consentement**, car la banque voit une requête authentifiée avec ton cookie.

## 3️⃣ Pourquoi c’est possible ?

- Parce que les **cookies sont envoyés automatiquement par le navigateur** dès qu’une requête correspond au domaine (`banque.com`).
- L’attaquant n’a **pas besoin de lire ton cookie**, juste de pousser ton navigateur à faire une requête.

## 4️⃣ Contre-mesures (les défenses)

### 🔹 1. **SameSite cookies**

- Attribut moderne (`SameSite=Lax` ou `Strict`) → empêche les cookies d’être envoyés lors de requêtes cross-site.
- Exemple :
```http
Set-Cookie: sessionId=abc123; HttpOnly; Secure; SameSite=Lax
```
Si tu es sur `evil.com`, ton navigateur **n’enverra pas** ton cookie à `banque.com`.

### 🔹 2. **Token CSRF**

- Le serveur génère un **token unique** (CSRF token) et l’ajoute dans chaque formulaire ou requête.
- Comme l’attaquant ne peut pas deviner ce token, sa requête malveillante échoue.

### 🔹 3. **Double vérification**

- Vérifier que les requêtes sensibles (POST/DELETE) viennent bien du site légitime (ex: via un header `Origin` ou `Referer`).