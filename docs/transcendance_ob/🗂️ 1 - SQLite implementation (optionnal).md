# I - Introduction
## 1. Implementation
### I. Idée de base
#### a. Un docker par service ? Spoiler : Non
- Contrairement à PostgreSQL ou MySQL, SQLite **n’a pas de serveur** qui écoute un port.
	- C’est juste **un fichier sur ton disque**, par exemple `database.sqlite`.
	- Toutes les opérations (lecture, écriture) se font directement sur ce fichier.
	- SQLite **n’est pas un serveur**, c’est juste un✨**fichier**✨.

- Problème avec un “Docker SQLite” séparé :
	- tu ne peux pas avoir un conteneur “SQLite” indépendant et te connecter à lui via un réseau comme tu le ferais avec PostgreSQL
	- Si tu mets SQLite dans un conteneur à part : **le backend ne pourra pas accéder au fichier**, sauf si tu partages un **volume commun** entre les conteneurs.
	💡 Conclusion : **Docker distinct pour SQLite n’a pas beaucoup de sens**.

- Si tu tiens *absolument* à un conteneur SQLite séparé :
	- Crée un conteneur qui contient juste le fichier SQLite.
	- Monte **le même volume** dans le backend et dans le conteneur SQLite.
	- Mais attention : SQLite **ne supporte pas bien plusieurs processus qui écrivent en même temps sur le même fichier** → tu risques la corruption si tu exposes le fichier à plusieurs conteneurs qui écrivent en parallèle. *-> perso je suis convaincue pour le mettre dans backend directement du coup*

**Solution** : le fichier SQLite dans le backend avec un volume partagé

#### b. Query Builder : ORM  _(Object-Relational Mapping)_
Ici, on a la **flemme** de taper les requêtes SQL à la mano et on a **surtout pas envie** de se tromper, alors on va utiliser un query builder : En gros, c’est une **couche logicielle** qui te permet de manipuler ta base de données (SQL) **comme si c’était des objets** en code.

👉 Sans ORM (SQL brut) :
	`INSERT INTO users (username, email) VALUES ('alice', 'a@a.com');`
	
👉 Avec ORM (Drizzle, TypeORM, Sequelize, etc.) :
	`await db.insert(users).values({ username: "alice", email: "a@a.com" });`
	Note : insert est un `await` donc il faut la mettre dans une fonction `async`
	
Différences :
	- ✅ Pas besoin d’écrire du SQL à la main partout
	- ✅ TypeScript vérifie tes colonnes (tu ne peux pas écrire `emai` au lieu de `email`).
	- ✅ Plus rapide à maintenir dans un gros projet.
⚠️ Mais parfois tu veux garder du SQL brut → c’est toujours possible.
	- ORM (Drizzle, etc.) → sert à **implémenter** cette conception dans ton projet avec du code.
#### c. Pourquoi Drizzle ORM ?
Il existe plein d'ORM disponible en fonction de ce que l'on veut faire, ici je me suis dirigée vers drizzle, car il est compatible avec Node.js
##### c.1. Pourquoi Drizzle ? tout commence avec le module `nodenext` dans le tsconfig.json
C'est quoi un ***module de code*** en TS ? *à ne pas confondre avec **système de module***
	En JavaScript/TypeScript, un module = un fichier qui peut exporter et importer des fonctions, objets ou classes.
	- *math.ts est un module*
	- *main.ts importe ce module*
	*Donc un module = un morceau de code séparé qu’on peut réutiliser.*
	*Exemple :* 
```ts
		// math.ts 
		export function add(a: number, b: number) 
		{   return a + b; }  
		
		// main.ts
		import { add } from "./math.js";
		console.log(add(2, 3)); // 5
```

C'est quoi un ***système de module*** dans tsconfig.json ?
	- Quand tu écris du TypeScript avec `import` et `export`, le compilateur doit transformer ton code en **JavaScript compréhensible** par ton environnement (Node.js, navigateur, etc.).  
	- Le champ `"module"` dans `tsconfig.json` sert à dire **quel système de modules JavaScript utiliser** lors de la compilation.
	- tu dois choisir une valeur pour `"module"` dans ton `tsconfig.json`, sinon TS ne sait pas comment émettre le JS..
	👉 Un **système de module** = la manière dont les fichiers JS s’importent et s’exportent entre eux.
	*Quelques exemple de modules :

| Module   | Description                                                                      |
| -------- | -------------------------------------------------------------------------------- |
| commonjs | Modules classiques Node.js (require / module.exports)                            |
| esnext   | Modules ES modernes (import / export), laisse Node gérer les fichiers .mjs / .js |
| nodenext | Modules ES pour Node.js avec résolution moderne des extensions .ts/.js/.mts/.cts |
	Donc `nodenext` = une **option du système de modules de TS**

C'est quoi un **module ES** ?
	⚡ **Définition simple** :
		- **Module ES** (aussi appelé **ESM**) = _ECMAScript Modules_, le **système standard de modules en JavaScript** introduit avec **ES6 (2015)**.
		- C’est ce qui te permet d’écrire du code avec `import` et `export`.
*👉 Exemple ESM :*
```ts
// math.ts (module)
export function add(a: number, b: number) {
  return a + b;
}
// app.ts
import { add } from "./math.js";
console.log(add(2, 3)); // 5
```
⚡ Avant (CommonJS, Node historique) :
```js
// math.cjs
module.exports = { add: (a, b) => a + b };

// app.cjs
const { add } = require("./math.cjs");
console.log(add(2, 3));
```

##### c.2. Pourquoi `nodenext` ? Car on utilise Node.js
But : supporter les modules ES dans Node 12+ avec .ts, .mts, .cts et les fichiers .js compilés.   
- Permet de différencier les modules CommonJS (.cjs) et ES (.mjs) automatiquement.
- Pratique pour les projets type: "module" dans package.json (comme dans Drizzle).
- Sans nodenext, Node peut se plaindre d’“Unknown file extension .ts” ou ne pas résoudre correctement les imports.
-> Choisi pour que Node comprenne les modules modernes et les fichiers TypeScript, nécessaire pour Drizzle ORM.
 `module: "nodenext"` → **spécial pour Node.js moderne** (>= 16) :
		il comprend les `import/export` (ESM),
		il sait résoudre correctement `.ts`, `.mts`, `.cts` → donc idéal avec TypeScript + Node.

| module   | Que TypeScript génère                                   | Compatible avec…                 |
| -------- | ------------------------------------------------------- | -------------------------------- |
| nodenext | import / export + résout .ts/.js correctement pour Node | Node moderne + ESM + Drizzle ORM |

En gros, ça dit à TS : “Node, quand tu verras ces fichiers importés, traite-les comme…”.

##### c.3. Pourquoi **Drizzle ORM** finalement ?
Il y a plein d’ORM en Node.js (Prisma, TypeORM, Sequelize…), donc pourquoi Drizzle ?

| Avantages                                        | Description                                                                                                                                                                                              |
| ------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Ultra simple et léger                            | - Pas de “gros runtime magique” : Drizzle compile tes schémas en SQL, donc le code est lisible et transparent.<br>- Pas besoin de générer un client lourd (comme Prisma).                                |
| Typescript first                                 | - Tout est **typé automatiquement** : quand tu fais `db.insert(users).values(...)`, il connaît déjà les colonnes possibles et leurs types.<br>- Pas besoin d’écrire des types en double (schéma + code). |
| Compatibilité Node.js moderne (ESM + TypeScript) | - Justement, Drizzle mise sur `nodenext` et les modules ESM → il colle parfaitement aux projets récents.<br>- Si tu veux un projet Node moderne en TS → Drizzle s’intègre naturellement.                 |
| Migrations faciles                               | - Avec `drizzle-kit`, tu génères et appliques les migrations en CLI.<br>- Pas besoin de te battre avec SQL brut si tu ne veux pas.                                                                       |
| Flexible                                         | - Fonctionne avec SQLite<br>- Tu peux écrire du SQL brut quand tu veux.                                                                                                                                  |

##### c.4. Résumé simple
- Module *(de code)* = un fichier qui peut partager du code avec d’autres fichiers
- **tsconfig.json → module** *(système de module)* = comment transformer ces fichiers pour Node ou le navigateur
- **nodenext** = choisi pour que Node comprenne les modules modernes et les fichiers TypeScript, nécessaire pour Drizzle ORM (manipuler la base comme des objets en code)


### II. Actual Implementation 
#### a. Docker Backend + SQLite
![[docker_back_update.png]]
Une petite update de `debian:bullseye` par `node:20-bullseye`, qu'on peut encore évidemment changer, il contient déjà les packages de Node, npm... et c'est plus léger que debian
On y installe `sqlite3` ce qui sert à pouvoir lire la `database.sqlite` -> donc on peut le rm à la fin
On `COPY` tout le dossier config en excluant ce qu'on ne veut pas dans le `.dockerignore`
#### b. Dockerignore pour éviter de COPY tout
![[dockignore_back.png]]
Ce qui est indiqué dans le `dockerignore` sera totalement ignoré par le Dockerfile donc ici on **ne COPY pas** : 
- `data_db/` car elle va être montée par docker (volume)
- `dist/` car c'est les .ts compilés en .js et le 
- `node_modules/` car il sera généré par `npm install`

#### c. Dépendances pour Drizzle

`"better-sqlite3": "^12.2.0"`
- Librairie **Node.js** pour travailler avec une base SQLite.
- ⚡ Rapide car c’est du **C++ natif** (pas async, mais ultra performant en local).
- Drizzle utilise cette lib comme "driver" pour se connecter à SQLite.  
    👉 Sans ça, Drizzle ne peut pas parler à ta base SQLite.
`"drizzle-orm": "^0.44.5"`
- Le **cœur** de Drizzle.
- ORM = _Object Relational Mapper_ → écrire du SQL avec du **TypeScript**.
 `"drizzle-kit": "^0.31.4"`
- L’**outil CLI** (en ligne de commande) de Drizzle.
- Sert à :
    - Générer les **migrations** à partir du `schema.ts`.
    - Les **appliquer** (`push`) sur ta DB.
    - Visualiser le schéma (`studio`).  
        👉 C’est l’outil qui connecte ton code Drizzle avec ta base réelle.

 `"@types/better-sqlite3": "^7.6.13"`
- Les **types TypeScript** pour `better-sqlite3`.
- Comme `better-sqlite3` est écrit en C++/JS, TypeScript ne connaît pas ses types par défaut.
- Avec ce package, ton éditeur peut te donner de l’**autocomplétion** et vérifier les erreurs.

##### b.1. En savoir plus : `dependencies` vs `devDependencies`

| dependencies                                                                                                                                                                                                               | devDependencies                                                                                                                                                                                                                                                                                                                                  |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| packages nécessaires pour exécuter ton app en production                                                                                                                                                                   | packages nécessaires seulement pendant le développement                                                                                                                                                                                                                                                                                          |
| -> Ils sont installés avec `npm install` **même en prod**<br>*Exemple :    <br>    - `drizzle-orm` → ton app en a besoin pour parler à la base.<br>    - `better-sqlite3` → sans ça, impossible de se connecter à SQLite.* | -> Ils **ne sont pas installés en production**<br>*Exemple :<br>    - `@types/better-sqlite3` → utile seulement pour TypeScript, pas pour ton app.<br>    - `nodemon` → utile pour recharger automatiquement ton serveur quand tu codes.<br>    - `typescript` → nécessaire pour compiler en local, mais pas en prod (on exécute du JS compilé)* |
| 👉 **Sans eux, ton app ne tourne pas.**                                                                                                                                                                                    | 👉 **Ils servent à améliorer le dev, mais pas à exécuter l’app**                                                                                                                                                                                                                                                                                 |

​￼￼￼b.1. En savoir plus : ￼￼dependencies￼￼ vs ￼￼devDependencies￼￼
📝 Résumé simple
- **dependencies** = utilisées **en production**.
- **devDependencies** = utilisées **pendant le développement uniquement**.

##### b.2. En savoir plus : `package.json` vs `package-lock.json`

| package.json                                                                                                                                                                                                | package-lock.json                                                                                                                                                                                        |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Déclare **quelles dépendances ton projet utilise** (avec versions plus ou moins flexibles)                                                                                                                  | Fige **les versions exactes installées** au moment où tu fais `npm install`                                                                                                                              |
| *Exemple :<br>`"dependencies": {   "drizzle-orm": "^0.44.5" }`*<br>- Ici `^0.44.5` veut dire “au moins 0.44.5, mais moins de 1.0.0”.  <br>- Donc ça peut installer 0.44.6, 0.44.7, etc. selon ce qui existe | *Exemple (dans `package-lock.json`) :<br>`"node_modules/drizzle-orm": {   "version": "0.44.5" }`*<br>- Même si une `0.44.6` sort demain, `npm install` reprendra **exactement 0.44.5** si tu as le lock. |
👉 **Sans `package-lock.json`, deux devs peuvent installer des versions différentes** → ton code peut marcher chez toi mais pas en prod .
👉 Si tu copies **seulement `package.json`**, Docker pourra installer des versions différentes à chaque build → risques de bugs imprévisibles.  
👉 Avec les deux, tu garantis une **installation stable et reproductible**.

#### d. drizzle.config.ts
![[config_drizzle.png]]
👉 C’est le **fichier de configuration** utilisé par **Drizzle Kit** (l’outil en ligne de commande de Drizzle).  
Il sert à dire à Drizzle **où trouver ton schéma, où générer les migrations, et comment se connecter à la base de données**.
##### À quoi ça sert ?
- `schema` : Définir **le chemin du schéma TypeScript** (`schema.ts`), qui décrit tes tables avec Drizzle ORM.
- `out` :  Indiquer **où stocker les migrations générées** (par ex. le dossier `./drizzle`).
- `dbCredentials` : Indiquer les **credentials de la base de données** (ex : fichier SQLite, URL Postgres, etc.).
- `dialect` : Définir le **dialecte SQL** (`sqlite`, `postgres`, `mysql`, etc.).
Bref : c’est la “carte d’identité” de ton projet Drizzle.
#### e. Volume persistant pour garder la db
![[back_volume_idee_base.png]]
Pour l'instant on part sur un **bind mount** et non un **volume docker** car cest plus pratique pour le dev et voir les fichiers directements
##### e.1. Idée de base : Volume Docker + bind mount comme dans inception
```yaml
volumes:
  mariadb_data:
    driver: local
    driver_opts:
      type: none
      device: /home/phwang/data/mariadb
      o: bind
```
➡️ Ici tu dis à Docker :
- “Appelle mon volume `mariadb_data`” (volume nommé Docker, donc il vit dans `docker volume ls`).
- “Mais en vrai, stocke les données dans `/home/phwang/data/mariadb` (bind mount déguisé)”.

👉 **Résultat** :
- Tu as les avantages des **volumes Docker** (nommés, Docker gère leur lifecycle).
- Tu as aussi la transparence d’un **bind mount** (tu peux aller voir les fichiers directement dans `/home/phwang/data/mariadb`).

**⚡ Résumé simple**
- **Volume Docker managé** : persistant mais caché (`/var/lib/docker/volumes/...`).
- **Bind mount** : persistant et visible dans un dossier choisi (`./data`, `/home/...`).
- **Ton cas** : un **volume nommé qui pointe vers un bind mount** → le meilleur des deux mondes

**Probleme** : docker ne reconnait pas le path de . mais seulement un path absolu donc solution : garder le bind mount comme on est en dev cest plus pratique

##### e.2. Volume persistant final : Bind Mount
voir [[🗂️ 3 - Project Tree and Where to Work]]
# II - Init une base sqlite, les files
## 1. init.sh
![[initiate_drizzle.png]]
Ce que font les commandes :
```bash
npx drizzle-kit generate --config ./src/drizzle.config.ts
npx drizzle-kit push --config ./src/drizzle.config.ts
```

- `generate` → lit ton schema TypeScript et crée un fichier de migration SQL dans `./drizzle`
- `push` → applique toutes les migrations sur ta base SQLite (`database.sqlite`) → crée les tables si elles n’existent pas.

Une **migration** = un fichier qui décrit **les changements à appliquer à ta base de données** (ajouter une table, modifier une colonne, supprimer un champ, etc.). : drizzle.config.ts
⚠️ Important :
- Ces commandes **modifient la base directement**, donc tu ne veux pas les lancer à chaque démarrage en production sauf si tu veux que la DB se mette à jour automatiquement.
- En dev, c’est pratique pour être sûr que la table existe.

En gros, grâce à ces commandes, le fichier `database.sqlite` est automatiquement crée dans l'`url` indiqué dans `drizzle.config.ts` *(url depuis là où on se situe dans docker donc `WORKDIR`)*.

## 2. schema.ts
![[schema.png]]
C’est **la définition de tes tables** en TypeScript.
*Exemple au dessus*
👉 Ça dit à Drizzle : _“ma table `comments` a ces colonnes et ces types”_.  
⚠️ Mais **ça ne crée pas encore la table dans SQLite** !
Grâce à la migration, le schema est lu et la `database.sqlite` possède les tables du fichier

## 3. db.ts
`db.ts` = c’est ton **fichier de connexion à la base de données**.  
Il sert à :
- ouvrir la base SQLite (ou PostgreSQL, MySQL selon ton projet),
- initialiser **Drizzle ORM** dessus,
- exporter une instance `db` que tu pourras réutiliser partout dans ton code.
👉 Sans `db.ts`, tu devrais rouvrir la base à chaque fois → répétitif et source d’erreurs.

Exemple `db.ts`
`// db.ts import Database from "better-sqlite3"; import { drizzle } from "drizzle-orm/better-sqlite3";  // ouverture du fichier SQLite const sqlite = new Database("./data_db/database.sqlite");  // création de l'instance drizzle export const db = drizzle(sqlite);  console.log("✅ DB initialized");`

👉 Ensuite, dans tes autres fichiers, tu fais juste :
`import { db } from "./db.js";`
et tu peux utiliser `db` directement.

# III - Potentiels problemes techniques à regler
![[might_pb_2.png]]

![[might_pb_1.png]]
lors du build du backend

a voir si on peut regler ca
