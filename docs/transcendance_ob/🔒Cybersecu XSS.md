
# 🛑 Attaques XSS (Cross-Site Scripting)

Les attaques **XSS** permettent à un attaquant d’injecter du **code JavaScript malveillant** dans une page web vue par d’autres utilisateurs.  
Ce code s’exécute **dans le navigateur de la victime**, avec les mêmes droits que le site.

---

## 1️⃣ Types d’attaques XSS

### 🔹 XSS Stocké (Stored XSS)
- Le code malveillant est **enregistré en base de données** ou sur le serveur.
- Chaque utilisateur qui charge la page exécute ce script.    

**Exemple :**
```html
<!-- Un utilisateur poste un commentaire -->
<script>alert("Hacked !")</script>

```
Quand la page affiche les commentaires sans filtrage → tous les visiteurs exécutent ce script.

---

### 🔹 XSS Réfléchi (Reflected XSS)
- Le script est injecté dans l’URL ou un paramètre de requête.
- Le serveur le renvoie directement dans la réponse sans validation.

**Exemple :**
```
https://site.com/search?q=<script>alert("XSS")</script>

```
Si le site affiche `q` sans échapper → le script s’exécute.

### XSS DOM-Based

- L’injection ne passe pas par le serveur.
- Le script est injecté directement dans la page via le **JavaScript du front**
**Exemple :**
```js
// Vulnérable : insère l’input utilisateur directement dans le DOM
document.getElementById("result").innerHTML = location.search;

```

## 2️⃣ Conséquences d’un XSS

- Vol de cookies/session → usurpation d’identité.
- Modification de l’interface → phishing, faux formulaires.
- Redirection vers un site malveillant.
- Téléchargement de scripts supplémentaires (cheval de Troie JS).


## 3️⃣ Contre-mesures

### 🔹 Échapper les données
Toujours échapper les caractères spéciaux (`<`, `>`, `"`, `'`) avant de les injecter dans le HTML.

### 🔹 Utiliser `HttpOnly` pour les cookies
Empêche le JS malveillant d’accéder aux cookies sensibles.

### 🔹 CSP (Content Security Policy)
Limiter les scripts exécutables aux sources de confiance.  
Exemple de header:

```http
Content-Security-Policy: default-src 'self'

```

### 🔹 Ne jamais utiliser `innerHTML` directement
Utiliser `textContent` ou des API DOM sécurisées. *a detailler*

## 4️⃣ Résumé visue

| Type XSS      | Injection se fait…              | Exemple                 |
| ------------- | ------------------------------- | ----------------------- |
| **Stocké**    | Dans la DB / contenu persistant | Commentaire `<script>`  |
| **Réfléchi**  | Dans l’URL ou paramètre         | `/search?q=<script>`    |
| **DOM-Based** | Directement dans le JS du front | `innerHTML = userInput` |
