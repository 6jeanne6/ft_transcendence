
## 🚀 Node.js

Node.js est un environnement d’exécution JavaScript côté serveur.  
Il permet :
- d’exécuter du code JS hors du navigateur,
- de construire des serveurs HTTP,
- de gérer des dépendances via **npm**.
👉 Dans notre projet, Node.js est la base sur laquelle tournent le **backend (Fastify)** et le **serveur de développement (Vite)**.

#### 🛠️Installation :
```bash
//Télécharge le script, et tout de suite exécute-le avec bash sans le stocker sur disque
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/master/install.sh | bash
//Recharge ton shell
source ~/.zshrc
//Installe la version de Node souhaitée (par ex. la dernière LTS)
nvm install --lts

```

## ⚡ Fastify

⚡ Fastify est un framework web pour Node.js. 
Il est conçu pour être :
- **très rapide** (optimisé en perfs),
- **facile à utiliser**,
- avec un système de plugins modulaire.

Exemple minimal d’un serveur Fastify :

```ts
import Fastify from "fastify";

const fastify = Fastify({ logger: true });

fastify.get("/ping", async (request, reply) => {
  return { pong: "it works!" };
});

fastify.listen({ port: 3000 });
```

👉 Dans notre projet :

Fastify gère les routes API (ex: /api/user).
Il répond avec du JSON au frontend.
Il est branché sur une DB SQLite.

#### 🛠️Installation :
```bash
//Verifie que Node.js est install
node -v
npm -v
//installer fastify
npm install fastify
```


## 🔄 Nodemon

Nodemon est un outil qui redémarre automatiquement le serveur Node.js dès qu’un fichier est modifié.  
Très utile en dev pour ne pas relancer manuellement le serveur.

Exemple :
```bash
npx nodemon backend/server.ts
```

👉 Dans notre projet :
- Nodemon est utilisé pour redémarrer le backend automatiquement.

#### 🛠️Installation :
```bash
npm install --save-dev nodemon
```
Puis ajoute dans ton fichier package.json cote back :

```json
"scripts": {
  "dev": "nodemon server.js"
}
```

## ⚡ Vite (en DEV)

Vite est un **bundler* et serveur web** ultra rapide.  
*Un bundler (ou empaqueteur en français) est un outil qui prend ton code source (souvent réparti dans plusieurs fichiers), le transforme et le regroupe en un ou plusieurs fichiers finaux, lisibles par le navigateur*

En dev, il :
- lance un serveur local (`localhost:5173`),
- fait office de **reverse proxy** :
    - `/` → sert le frontend (HTML, CSS, TS),
    - `/api/...` → redirige vers le backend (`localhost:3000`),
- recharge automatiquement la page.
    
👉 Dans notre projet :
- Vite permet de développer rapidement sans recharger la page à chaque changement.
    
#### 🛠️Installation :
```bash
cd frontend
npm create vite@latest
```
Tu vas avoir un prompt interactif : 
Nom du projet : frontend 
Framework : Vanilla
Variant: Typescript
```bash
npm install
```
a l'interieur du fichier vite.config.js on a pour l'instant :
```js
export default {

// config options
	server: {
		proxy: {
			'/api': {
				target: 'http://localhost:3000/',
				changeOrigin: true,
				rewrite: (path) => path.replace(/^\/api/, ''),
			}
		}
	}
}
```
Ce code configure le serveur de développement de Vite pour créer un **proxy** : toutes les requêtes front vers `/api/...` sont redirigées vers `http://localhost:3000/...` (le backend), avec `changeOrigin: true` pour éviter les problèmes de CORS*, et la fonction `rewrite` supprime le préfixe `/api` avant d’envoyer la requête, ce qui permet de développer le front et le back séparément sans modifier le code backend ni gérer les CORS.

*CORS voir doc *[[CORS]]
## 🌐 NGINX (en PROD)

En prod, on n’utilise pas Vite mais NGINX.
Rôle de NGINX :
Servir les fichiers statiques du frontend (build du SPA).
Faire le reverse proxy vers le backend.
Assurer la stabilité et la sécurité (TLS, gestion de la charge, etc.).
*Installation a voir en temps voulu*

# 🛠️ Commandes de base

### 📦 Installer les dépendances

```bash
npm install
```

### ▶️ Lancer le backend (Fastify + Nodemon)

```bash 
cd backend
npm run dev
```
### ▶️ Lancer le frontend (Vite)

```bash
cd frontend 
npm run dev
```


*environnement a  automatiser au plus vite grace au docker et a docker docker-compose 


*paragraphe sur les fichiers package.JSON a venir (vendredi)*
