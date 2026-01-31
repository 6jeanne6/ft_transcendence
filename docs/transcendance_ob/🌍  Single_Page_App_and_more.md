## **🌍 Qu’est-ce qu’une Single Page Application (SPA) ?**

Un **site web classique (multi-page app)** → à chaque fois que tu cliques sur un lien, le navigateur demande une nouvelle page au serveur.
*Exemple : tu cliques sur "Profil", le serveur renvoie une nouvelle page HTML complète.*

Une **SPA (Single Page Application)** → au lieu de recharger toute la page, ton app **charge une seule fois un gros HTML/JS/CSS,** puis :
- la navigation (vers "Profil", "Chat", "Game") est gérée côté JavaScript (par le framework, ex: React/Angular/Vue). 
- **⚠️le serveur envoie seulement des données (✨JSON✨), pas des pages entières.⚠️**
- l’expérience ressemble à une application native (rapide, fluide, sans reload complet)

**⚡ Exemple simple**
**Site classique :**
- Tu vas sur `/profile` → le serveur renvoie **une page HTML entière** avec `<header>`, `<body>`, etc.
- Tu vas sur `/chat` → **encore une page HTML complète**.

**SPA :**
- Tu vas sur `/profile` → le navigateur **reste sur la même page HTML**, mais React affiche ton composant `<Profile />`.
- Le serveur envoie juste les données (`{ username: "bob", score: 42 }`) via une API REST ou WebSocket.
Changer de "page" est en fait juste un **changement d’état dans le frontend**, pas un rechargement complet.

##### 🔑 Qu’est-ce que ça implique pour toi dans Transcendence ?

**Séparation frontend/backend**
- Backend (Fastify/Node.js) = expose une API REST/GraphQL/WebSocket.
- Frontend (React ou autre) = consomme cette API et gère toute l’UI.
**👉 Ton serveur n’envoie pas de HTML complet, mais des ✨JSON✨.**

**Routing côté frontend**
- Tu utilises un routeur JS (ex: React Router) pour gérer `/profile`, `/chat`, `/game`.
- Si tu refresh la page sur `/profile`, il faut que le serveur sache renvoyer quand même ton index.html → puis React reprend le contrôle.


## **Wtf this shit ???**

### I. Routes
#### 1. **C’est quoi une route ?**

Une route, c’est une adresse (URL) qui correspond à une fonctionnalité de ton application.
**👉 Exemple côté backend (Fastify) :**
```js
app.get("/users", async () => {
	return { id: 1, name: "Alice" }, { id: 2, name: "Bob" };
});
```
- La route `/users` → renvoie la liste des utilisateurs.
Si tu vas sur http://localhost:3000/users, tu obtiens du ✨**JSON**✨.

**👉 Exemple côté frontend (React Router) :**
- La route `/profile` → affiche la page Profil.
- La route `/chat` → affiche la page Chat.

#### 2.  **C’est quoi un routeur JS ?**

Dans une SPA (Single Page Application), il n’y a qu’**un seul fichier index.htm**l. Pourtant, tu peux naviguer entre plusieurs "pages" (`/profile`, `/chat`, `/game`).
C’est là qu’intervient un **routeur JS** (comme React Router).
- Il intercepte la navigation (clics sur des liens).
- Il change ce qui s’affiche à l’écran, sans recharger la page.
Le serveur **ne renvoie pas** une nouvelle page HTML → c’est ton JS qui fait tout.

**👉 Exemple React Router :**
```js
import { BrowserRouter, Routes, Route } from "react-router-dom";
import Profile from "./Profile";
import Chat from "./Chat";

function App() {
	  return (
	    <BrowserRouter>
	      <Routes>
	        <Route path="/profile" element={<Profile />} />
	        <Route path="/chat" element={<Chat />} />
	      </Routes>
	    </BrowserRouter>
	  );
	}
```
- `/profile` → montre le composant `<Profile />`
- `/chat` → montre le composant `<Chat />`
⚡ Mais tout ça tourne dans la même page HTML → **pas de rechargement complet**.

##### 1. **Les routeurs JS connus**

Un routeur JS = une librairie qui gère la navigation dans une SPA (Single Page Application).

Voici les plus connus, selon le framework que tu utilises :
**React**
- React Router *→ le plus utilisé avec React.*
- Next.js Router *→ inclus dans Next.js, orienté SEO et SSR (Server Side Rendering).*
- TanStack Router *→ plus moderne, type-safe, alternative à React Router.*
**Vue.js**
- Vue Router *→ officiel, fonctionne pareil que React Router mais pour Vue.*
**Angular**
- Angular Router *→ intégré directement dans Angular (pas besoin d’installer autre chose).*
**Svelte**
- SvelteKit Router *→ inclus dans le framework SvelteKit.*

👉 Donc React Router n’est pas le seul → mais c’est celui adapté si tu bosses avec React pur.

##### 2. **Comment choisir le bon routeur ?**

Ça dépend de ton contexte et de tes besoins :

**➡️ Si tu utilises React pur**
React Router = choix par défaut (le plus documenté, standard à 42).
- Avantages : énorme communauté, facile à apprendre, fait le job.
 - Inconvénients : un peu verbeux, moins "type-safe" que TanStack Router.

**➡️ Si tu utilises Next.js (React framework)**
Tu n’as pas besoin de React Router → Next.js inclut son propre système de routage basé sur l’arborescence des fichiers (pages/).
Plus simple pour les projets avec SEO, SSR ou SSG.

**➡️ Si tu utilises un autre framework**
Vue.js → Vue Router
Angular → Angular Router
SvelteKit → Router intégré

**🎯 Pour ton projet Transcendence**
👉 Comme tu risques fort d’utiliser React (sans Next.js, sauf si tu veux explorer), le plus simple et efficace est :
**React Router : bien documenté, plein de tutos, largement utilisé à 42.**
C’est le bon choix car tu veux :
- une SPA fluide (pas de rechargement de page),
- plusieurs "pages" (login, profil, chat, jeu Pong),
- un système simple à mettre en place en équipe.

#### 3.  **C’est quoi React ?**

C’est une **librairie JavaScript** créée par Facebook (Meta).
Son but principal : **construire des interfaces utilisateur** (UI) → c’est-à-dire ce que tu vois et cliques dans une application web.
React sert surtout à **faire des applications web modernes et des Single Page Applications (SPA).**
👉 En résumé : React = une boîte à outils pour créer des interfaces web interactives et réactives.

**🔑 Pourquoi utiliser React ?**
- **Composants** : tu découpes ton interface en petits blocs réutilisables.
	*Exemple : un bouton `<Button />`, une barre de navigation `<Navbar />`, une carte utilisateur `<UserCard />`. Tu les composes comme des briques de Lego.*
- **Dynamique** : si les données changent (par ex. un score, un message de chat), l’UI se met à jour automatiquement sans recharger la page.
- **SPA** : React gère la navigation entre les "pages" sans reload complet (grâce à React Router).
- **Écosystème énorme** : des millions de devs l’utilisent → tu trouves toujours de l’aide et des librairies pour aller plus vite.

##### 1. Qu’est-ce que React Router ?

C’est **une librairie de routage** pour React.
*👉 Son rôle : gérer la navigation entre les "pages" dans ton application sans recharger le navigateur.*
Dans un **site classique** : `/profile` charge une nouvelle page HTML depuis le serveur.
Dans une **SPA avec React Router** : `/profile` affiche juste le composant `<Profile />` → même page HTML, navigation instantanée.

**🔎 Décryptons ton code**
###### **a. Importations**
```js
import { BrowserRouter, Routes, Route } from "react-router-dom";
import Profile from "./Profile";
import Chat from "./Chat";
```
- **BrowserRouter** : c’est le contenant principal qui permet à ton app de comprendre l’URL courante (/profile, /chat).
- **Routes** : bloc qui contient toutes tes routes.
- **Route** : définit une correspondance entre un chemin (path) et un composant à afficher.
- **Profile**, **Chat** : ce sont tes composants React (pages de ton app).

###### **b. Structure principale**
```js
function App() {
	return (
  	    <BrowserRouter>
  	      <Routes>
  	        <Route path="/profile" element={<Profile />} />
  	        <Route path="/chat" element={<Chat />} />
  	      </Routes>
  	    </BrowserRouter>
  	  );
}
```
**Comment ça marche ?**
- BrowserRouter → surveille l’URL du navigateur (ex: http://localhost:3000/profile).
- Routes → regarde si une des Route correspond à l’URL.
Si l’URL est `/profile` → il affiche le composant `<Profile />`.
Si l’URL est `/chat` → il affiche le composant `<Chat />`.
👉 Mais : le navigateur ne recharge jamais une nouvelle page → c’est React qui change le contenu affiché.

 **⚡ Exemple concret**
1. L’utilisateur clique sur un bouton "Profil" qui fait un lien vers `/profile`.
2. **BrowserRouter** intercepte ce clic → **empêche le navigateur de recharger la page**.
3. **Routes** détecte que `/profile` correspond à la route définie.
4. **React** affiche `<Profile />` directement → instantané.

**🎨 Résumé visuel**
- URL = `/profile`
*👉 React Router affiche `<Profile />`*
- URL = `/chat` 
*👉 React Router affiche `<Chat />`*

Tout ça → dans **la même page HTML unique** (index.html).

**⚠️ Petit détail important :**
Si tu **rafraîchis** ton navigateur (F5) en étant sur `/profile`, le **serveur doit savoir renvoyer ton index.html** → sinon tu **risques** d’avoir une **erreur** **404** Not Found (parce que le serveur croit que tu demandes une vraie page /profile).
C’est pour ça qu’en prod on configure le serveur (nginx, etc.) pour **toujours renvoyer index.html.**

### II. Autres
#### 1. Qu’est-ce qu’un framework ?

Un framework est un cadre de travail ou une **boîte à outils complète** qui te **guide pour développer une application**.

**🔑 Points clés :**
- **Structure et organisation** : Il te donne une façon organisée de structurer ton projet. *Exemple : dossier src/, routes, composants, etc.*
- **Fonctionnalités prêtes à l’emploi** : Tu n’as pas besoin de tout coder depuis zéro. *Exemples : création de serveur, gestion des routes, sécurité, connexion à une base de données.*
- **Bonne pratique intégrée** : Le framework impose des conventions → ton code est plus propre et standardisé.

**⚡ Exemple concret**
**Sans framework (Node.js pur) :**
```js
const http = require("http");

const server = http.createServer((req, res) => {
	if (req.url === "/") {
	res.writeHead(200);
	res.end("Hello world");
	}
});

server.listen(3000);
```
Tu dois gérer toi-même les routes, les erreurs, les headers…

**Avec framework (Fastify) :**
```js
import Fastify from "fastify";

const app = Fastify();
app.get("/", async () => {
	return { message: "Hello world" };
});

app.listen({ port: 3000 });
```
Fastify te fournit déjà :
- la **gestion** des routes
- la **conversion automatique** JSON
- des **protections** de base

**🔑 Résumé simple**
Framework = boîte à outils + structure + bonnes pratiques.
Il te fait gagner du temps, évite les erreurs, et organise ton code.

#### 2. C’est quoi une API ?

Une API (Application Programming Interface) → c’est une **porte d’entrée que ton backend expose pour que ton frontend** (ou d’autres applis) puisse lui **demander des données**.

**👉 Exemple API REST :**
- `GET /users`→ liste des utilisateurs
- `POST /users` → créer un utilisateur
- `GET /games/1` → infos sur la partie #1

**👉 Exemple côté backend Fastify :**
```ts
app.get("/users", async () => {
  return [{ id: 1, name: "Alice" }];
});
```

**👉 Côté frontend React, tu consommes l’API :**
```ts
async function loadUsers() {
  const res = await fetch("http://localhost:3000/users");
  const users = await res.json();
  console.log(users);
}
```

**⚡ Résumé :**
**API** = le serveur expose des routes spéciales qui renvoient des données (✨JSON✨).
**Frontend** = appelle ces routes pour afficher les infos dans l’UI.


#### 3. C'est quoi les fichiers JSON ?

✨**JSON**✨ = JavaScript Object Notation.*
C’est un **format de données** utilisé pour représenter des objets et des tableaux de manière **lisible**.

**⚡ Exemple simple :**
``` json
{
  "username": "Alice",
  "score": 42,
  "online": true
}
```
- **Format** : **texte**, avec **clefs/valeurs**.
**Lisible** par les humains et **facile** à manipuler par les machines.

###### a. A quoi ça sert ?
- **Échanger des données entre frontend et backend**. *Exemple : le backend renvoie { "score": 42 } au frontend.*
- **Stocker des configurations**. *Exemple : package.json pour npm, tsconfig.json pour TypeScript.*
- **Structurer des objets complexes**. *Exemple : listes d’utilisateurs, parties de jeu, tournois, paramètres.*

###### b. Qui l’envoie et qui le reçoit ?

**1️⃣ Frontend → Backend**
- Le frontend envoie un **objet JSON** pour dire au backend ce que fait l’utilisateur.
*Exemple pour Transcendence (déplacement paddle ou alias joueur) :*
```ts
// Frontend envoie
fetch("/api/player/move", {
  method: "POST",
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify({ direction: "up", alias: "Alice" })
});
```
- Ici, `JSON.stringify` transforme un objet JavaScript en texte ✨**JSON**✨ pour l’envoyer.

**2️⃣ Backend → Frontend**
- Le backend reçoit le ✨**JSON**✨, l’interprète, puis renvoie une réponse ou **met à jour** l’état du jeu.
*Exemple Node.js + Fastify :*
```ts
app.post("/api/player/move", async (request, reply) => {
  const { direction, alias } = request.body; // on lit le JSON
  // logique pour déplacer le paddle...
  return { success: true, newPosition: 42 }; // renvoie JSON au frontend
});
```
- Le frontend reçoit ce ✨**JSON**✨, et peut mettre à jour l’interface ou l’état du jeu.

**3️⃣ Résumé simple du flux**
1. **Frontend** crée un objet JS → **transforme** en ✨**JSON**✨ → **envoie** au **backend**
2. **Backend** lit le ✨**JSON**✨ → **applique** la logique → **renvoie** ✨**JSON**✨ au **frontend**
3. **Frontend** lit le ✨**JSON**✨ → **met à jour** l’UI ou l’état du jeu

*schéma simple mais complet qui illustre comment le frontend et le backend échangent des ✨**JSON**✨ dans Transcendence, avec les conteneurs Docker et la communication en temps réel.*
```
┌───────────────────────────┐
│        Frontend           │
│  (React + TypeScript)     │
│  - Interface Pong         │
│  - Matchmaking UI         │
│  - Formulaire alias       │
└───────────┬───────────────┘
            │ 1. Envoie ✨JSON✨ (POST / WebSocket)
            ▼
┌───────────────────────────┐
│        Backend            │
│  (Node.js + Fastify)      │
│  - API REST               │
│  - WebSocket serveur      │
│  - Gestion logique Pong   │
│  - Tournois / Matchmaking │
│  - Accès DB               │
└───────────┬───────────────┘
            │ 2. Renvoie ✨JSON✨ (réponse / broadcast)
            ▼
┌───────────────────────────┐
│  Base de données          │
│  (SQLite, Docker)     │
│  - Utilisateurs           │
│  - Scores / Parties       │
│  - Tournois               │
└───────────────────────────┘
```
**🔹 Explications étape par étape**

1. **Frontend envoie ✨JSON✨**
*Exemples :*
`{ "alias": "Alice" }` → inscription au tournoi
`{ "action": "move", "direction": "up" }` → déplacement paddle
Transmission via **HTTP POST** ou **WebSocket**.

2. **Backend reçoit ✨JSON✨**
a. Fastify parse le ✨**JSON**✨ (`request.body`)
b. Applique la logique : déplacer paddle, mettre à jour le score, gérer tournoi
c. Interagit avec la **base de données** si nécessaire.        

3. **Backend renvoie ✨JSON✨**
*Exemples :*
`{ "newPosition": 42, "score": 10 }` → mise à jour du paddle
`{ "nextMatch": ["Alice", "Bob"] }` → annonce du tournoi
Frontend reçoit ces ✨**JSON**✨ → met à jour l’UI en temps réel.

4. **Communication Front ↔ Back**
a. HTTP pour requêtes ponctuelles (alias, stats)
b. WebSocket pour jeu en temps réel (positions, score, événement match)

### III. FAQ
#### 1. Est-ce que chaque langage a ses frameworks ?

Oui ✅, quasiment chaque langage populaire a ses frameworks pour simplifier le développement :

| Langage populaires       | Frameworks backend populaires | Frameworks frontend                  |
| ------------------------ | ----------------------------- | ------------------------------------ |
| JavaScript / **Node.js** | Express, **Fastify**, NestJS  | **React**, Vue.js, Angular           |
| Python                   | *Django*, Flask               | React, Vue.js, Angular (JS frontend) |
| Ruby                     | Ruby on Rails                 | React/Vue.js/JS                      |
| Java                     | Spring, Spring Boot           | JS frontend (React/Vue)              |
| PHP                      | Laravel, *Symfony*            | JS frontend (React/Vue)              |

#### 2. Pour le backend, node.js avec le framework fastify, et le front JS avec React ?

Oui ✅, Fastify est un framework Node.js → pour créer ton backend.

**Ton projet Transcendence :**
**Backend → Node.js + Fastify**
- Gérer le serveur, les routes, l’API REST, les websockets.
- Connecter la base de données (PostgreSQL).
- Authentification OAuth/JWT.

**Frontend → JavaScript + React**
- Créer l’interface utilisateur (pages login, profil, chat, Pong).
- Utiliser **React Router** pour la navigation **SPA** (single-page application).
- Consommer l’API fournie par ton backend pour récupérer les données.

#### 3. Est-ce qu'on peut coder tout en TypeScript au lieu de JavaScript ?

Oui ✅ absolument ! Et c’est même fortement recommandé pour un projet comme Transcendence.
###### **a. Pourquoi utiliser TypeScript au lieu de JavaScript**

-  **Typage fort** :  tu déclares le type de tes variables (string, number, User, etc.). *Exemple : `let score: number = 42;` → impossible d’y mettre "hello" par erreur.*
- **Moins de bugs** : beaucoup d’erreurs classiques sont détectées à la compilation, avant même de lancer ton code.
- **Autocomplétion et documentation** : ton éditeur (VSCode) te suggère automatiquement les fonctions et types.
- **Lisibilité et maintenance** : dans un projet de plusieurs fichiers ou plusieurs développeurs, ça aide à comprendre ce que chaque variable contient. 
- **Interopérabilité** : TypeScript se compile en JavaScript → tout ce que tu écris en TS fonctionne partout où JS fonctionne.

**TypeScript pour le backend**
Fastify fonctionne très bien avec TypeScript.
Tu peux typer :
- les requêtes et réponses (ex: request.params, request.body).
- les modèles de données (ex: User, Game).

**TypeScript pour le frontend**
React fonctionne parfaitement avec TypeScript (TSX).
Tu peux typer :
- les props des composants
- le state
- les retours d’API

 ###### **b. 📄 Qu’est-ce que tsconfig.json ?**
 
C’est un **fichier de configuration** pour **TypeScript**.
Il indique au compilateur **TypeScript** comment transformer ton code .ts ou .tsx en JavaScript.
*En gros : il dit à TypeScript quoi compiler et comment le compiler.*

**🔑 À quoi ça sert ?**
1. **Définir les fichiers à compiler**. *Exemple : tu veux compiler tout ce qui est dans `src/` mais pas `node_modules/`.*
2. **Configurer les options de compilation**
    - Version de JavaScript cible (`ES2020`, `ESNext`, etc.)
    - Module utilisé (`commonjs`, `ESNext`, etc.)
    - Activer le **strict typing** (`"strict": true`) pour détecter plus d’erreurs
    - Définir le dossier de sortie (`outDir`) pour le code compilé
3. **Activer des fonctionnalités avancées**
    - Support JSX/TSX pour React
    - Résolution des modules
    - Décoration, décorateurs, imports relatifs, etc.
    
###### Pourquoi c’est important ?

Sans `tsconfig.json`, TypeScript utilise des **paramètres par défaut**, ce qui peut entraîner :
- des bugs silencieux
- des problèmes de compatibilité avec Node.js ou React
- des fichiers JS mal générés
Avec `tsconfig.json`, tu contrôles **exactement comment ton projet est compilé**, et tu peux activer les règles strictes pour éviter des bugs.