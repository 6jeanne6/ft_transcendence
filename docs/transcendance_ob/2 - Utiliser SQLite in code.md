# 1. ajouter une table
![[schema.png]]
Pour ajouter une table dans notre `database.sqlite` on ajoutera son "modèle" dans schema.ts
pour ajouter on utilise la fonction `sqliteTable` 
👉 **Clés importantes** :
- `sqliteTable("nom_table", {...})` → crée une table.
- Chaque propriété (`id`, `username`, etc.) correspond à une **colonne**.
- Le premier paramètre (`"id"`, `"username"`, …) est le **nom de la colonne dans SQLite**.
### Import des helpers
Dans `schema.ts`, tu utilises les **helpers fournis par Drizzle** pour décrire chaque colonne de ta table :
```ts
import { sqliteTable, integer, text, real } from "drizzle-orm/sqlite-core";
```
### 📌 Quelques types de colonnes (SQLite)

| Type Drizzle     | Description                            | Exemple d’usage  |
| ---------------- | -------------------------------------- | ---------------- |
| `integer("col")` | Entier (`INTEGER`)                     | ID, âge          |
| `text("col")`    | Texte (`TEXT`)                         | Nom, email       |
| `real("col")`    | Nombre flottant (`REAL`)               | Prix, balance    |
| `blob("col")`    | Données binaires (`BLOB`)              | Images, fichiers |
| `numeric("col")` | Nombre décimal / monétaire (`NUMERIC`) | Montant précis   |
| `boolean("col")` | Booléen (souvent stocké comme `0/1`)   | `is_active`      |

### 📌 Quelques options possibles sur les colonnes
Tu peux chaîner des méthodes pour ajouter des contraintes :

| Méthode                          | Description                        |
| -------------------------------- | ---------------------------------- |
| `.primaryKey()`                  | Définit la clé primaire            |
| `.primaryKey({ autoIncrement })` | Auto-incrément (utile pour `id`)   |
| `.notNull()`                     | La colonne ne peut pas être `NULL` |
| `.default(value)`                | Définit une valeur par défaut      |
| `.unique()`                      | Empêche les doublons               |
# 2. ajouter une donnée
## a. exemple général
Une fois la table déclarée dans `schema.ts`, tu peux insérer des données comme ceci :
```ts
import { db } from "./db.js";   
// ta connexion 
import { users } from "./schema.js";  
// ta table 

async function main() {   
	await db.insert(users).values({     
		username: "alice",     
		email: "a@a.com",   
	});    
	console.log("✅ Utilisateur ajouté !"); 
}  

main();
```

⚡ Bonus : tu peux aussi insérer plusieurs en une fois :
```ts
await db.insert(users).values([   
	{ username: "bob", email: "b@b.com" },   
	{ username: "charlie", email: "c@c.com" } 
]);
```

## b. dans notre code
```ts
fastify.post('/comment', async (request: FastifyRequest, reply: FastifyReply) => {
  console.log(request.body);

  const body = request.body as { texte: string };
  // Insert dans la DB
  const result = await db.insert(comments).values({
    content: body.texte,
  }).returning();

  return reply.code(200).send(result[0]);
});
```
###### 1. `const body = request.body as { texte: string };`
👉 Ici, `request.body` est ce que ton front envoie dans le `fetch(..., { body: JSON.stringify(...) })`.
- **En JavaScript pur**, `request.body` est juste un objet (par exemple : `{ texte: "coucou" }`).
- **En TypeScript**, comme TS aime avoir des types, il ne sait pas à quoi ressemble `request.body`.  
    → Du coup, on lui dit explicitement : `as { texte: string }`
    Ça veut dire **“considère que c’est un objet avec une clé `texte` qui est une string”**.
    
⚠️ On ne peut pas dire directement que `body` est une `string`, parce que ce n’est pas `"coucou"` tout seul qu’on reçoit, mais un **objet** contenant cette string.
Exemple :
- Front envoie : `{ "texte": "Hello" }`
- Donc `request.body` est `{ texte: "Hello" }` (un objet).
- Pour accéder à la valeur, tu dois faire `body.texte`.

###### 2. `db.insert(comments).values({ content: body.texte })`
- `db.insert(comments)` → on insère dans la table `comments`.
- `.values({ content: body.texte })` → on donne les valeurs à insérer :
    `{ content: "Hello" }`
Ici `content` est le **nom de la colonne de ta table**, et `body.texte` est la valeur envoyée par le front.

###### 3. `.returning()`

C’est une méthode propre à Drizzle (et à SQL en général, genre PostgreSQL).
- Sans `returning()`, la requête insère mais **ne renvoie rien**.
- Avec `.returning()`, tu demandes à Drizzle de te **renvoyer l’élément inséré** (dans SQLite, ça te renvoie toutes les colonnes de la ligne que tu viens d’insérer).

Exemple :
`const result = await db.insert(comments).values({ content: "Hello" }).returning();`
→ `result` pourrait être :
`[   {     "id": 1,     "content": "Hello"   } ]`

---

###### 4. `result[0]`
Comme tu vois, `result` est un **tableau** (parce qu’en théorie, on pourrait insérer plusieurs lignes en une seule requête).  
Mais dans ton cas, tu insères **une seule ligne**, donc `result[0]` est **le premier (et seul) objet inséré**.

# 3. Récupérer une donnée
```ts
fastify.get('/comment', async (request: FastifyRequest, reply: FastifyReply) => {
  const result = await db.select().from(comments);
  
  return reply.code(200).send(result);
});
```
on converti la commande sql en drizzle donc ici en gros juste on met la table comment dans result
# 4. Afficher la donnée récupérée
```ts
      <ul id="comment-list"></ul>   <!-- ici on affichera -->
```
dans `app.innerHTML` ajout de `ul id comment-list`

ensuite dans la fonction lister :
```ts
export function lister() {
  console.log('je vais lister les COMMENTAIRES:')
  fetch('/api/comment')
    .then(res => res.json())
    .then((data: { id: number; content: string }[]) => {
      const list = document.querySelector<HTMLUListElement>('#comment-list')!;
      list.innerHTML = ""; // on vide avant de réafficher

      data.forEach(comment => {
        const li = document.createElement("li");
        li.textContent = `(${comment.id}) ${comment.content}`;
        list.appendChild(li);
      });
    });
}
```

###### 1. **Bonne pratique du fetch**
- Pour les **GET simples** → juste `fetch('/api/comment')`.
- Pour les **POST/PUT/DELETE** → préciser `method` et `headers` (surtout `Content-Type: application/json` si tu envoies du JSON).

###### 2. **Explication des éléments du code**
- `<HTMLUListElement>` → c’est **du TypeScript**, ça dit : _“je m’attends à ce que ce soit une `<ul>` (une liste HTML)”_.  
    → Ça t’aide après car l’autocomplétion VSCode saura que `list` a les méthodes propres à une `<ul>`.
    
- Le `!` à la fin → c’est l’**opérateur non-null assertion** en TypeScript.  
    Ça veut dire : _“je suis sûr que cet élément existe, fais-moi confiance”_.  
    (Sinon TS râle parce que `querySelector` peut retourner `null` si l’élément n’existe pas.)
	👉 Résultat : tu as une variable `list` qui pointe vers ton `<ul>` vide dans le HTML.

- `innerHTML` → c’est le contenu HTML d’un élément. Ici, on le met à `""` → donc on **vide la liste** avant de la remplir avec les nouveaux commentaires. Sinon, chaque appel ajouterait les commentaires à la suite, et tu aurais des doublons.

- `data.forEach(...)` → on parcourt tous les commentaires renvoyés par ton back (donc un tableau d’objets { id, content }).

- `document.createElement("li")` → on crée un nouvel élément `<li>` en mémoire.

- `li.textContent = ...` → on définit le texte qui sera affiché. Exemple : (1) Mon commentaire.

- `list.appendChild(li)` → on ajoute ce `<li>` dans ton `<ul id="comment-list">`

- `document.createElement("li")`
	👉 Ici tu demandes au navigateur de **créer un élément DOM** de type `<li>`.  
	Ce n’est pas une string, c’est un **vrai objet DOM** (un nœud que tu peux manipuler en JS).
	
# 5. Détruire une donnée
```ts
fastify.delete('/comment/:id', async (request, reply) => {
  const { id } = request.params as { id: string };

  await db.delete(comments).where(eq(comments.id, Number(id)));

  return reply.code(200).send({ message: "Commentaire supprimé" });
});
```
apparemment supprimer une donnée ressemblerait à ca

# 6. voir la base dans le docker ou depuis le volume partagé
Rentrer dans un docker : `docker exec -it nomdudocker bash`
1. Lancer SQLite : `sqlite3 database.sqlite`
2. Voir toutes les tables : `.tables`
3. Voir la structure d’une table : `.schema users`
4. Voir le contenu d’une table : `SELECT * FROM users;`
5.  Limiter le nombre de résultats : `SELECT * FROM users LIMIT 5;`
6.  Compter les lignes : `SELECT COUNT(*) FROM users;`
7.  Quitter SQLite : `.exit
