

*CORS (**Cross-Origin Resource Sharing**) est un mécanisme de sécurité des navigateurs qui **empêche un site web d’accéder à des ressources sur un autre domaine ou port** sans autorisation explicite. 
Par exemple, si ton frontend tourne sur `http://localhost:5173` et ton backend sur `http://localhost:3000`, une requête fetch normale serait bloquée par le navigateur. 
Ton frontend tourne sur http://localhost:5173
Ton backend tourne sur http://localhost:3000

Même si les deux sont sur localhost, le port compte dans l’origine. Donc :
Origine du frontend : http://localhost:5173
Origine du backend : http://localhost:3000
Le navigateur considère que ce sont deux origines différentes. Si tu écris simplement :
```js
fetch('http://localhost:3000/data')
  .then(res => res.json())
  .then(data => console.log(data));
```
Pour autoriser cette communication, le serveur backend doit envoyer des **en-têtes CORS** (`Access-Control-Allow-Origin`) indiquant quels domaines peuvent accéder à ses ressources. Sans ça, le navigateur refuse la requête pour protéger l’utilisateur.
#### exemple : 
- Ton **navigateur** est un client au restaurant.
- Le **frontend** (ton site web) est comme toi en train de passer commande.
- Le **backend** (serveur avec les données) est la cuisine.
### 🔹 Sans CORS
Ton navigateur est comme un client **interdit d’aller dans la cuisine d’un autre restaurant** pour récupérer sa commande. Même si la cuisine existe (`http://localhost:3000`), le navigateur refuse de prendre ce qu’elle donne si la commande vient d’un autre “restaurant” (`http://localhost:5173`), pour protéger le client (toi) de recevoir quelque chose de dangereux.

### 🔹Avec CORS
Le serveur backend envoie un **avis officiel** (“tu peux venir chercher ton plat depuis ce restaurant”) via les en-têtes `Access-Control-Allow-Origin`.  
C’est comme si la cuisine mettait un panneau disant :

“Oui, le client du restaurant voisin peut récupérer sa commande ici.”
Le navigateur voit ce panneau et autorise le frontend à recevoir les données.

![[cors.png]]
