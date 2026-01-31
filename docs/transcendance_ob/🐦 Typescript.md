[[🐦 Typescript asynchrone]]
[[🐦 Typescript Promise]]


## 🔗  Tout est objet

En C++ :

- Tu as des **types primitifs** (int, float, char…) et des **objets** (classes, structs).

En TypeScript (et JavaScript) :

- Même les choses “simples” comme `string`, `number`, `boolean` sont traitées **comme des objets**.
- Tu peux appeler des méthodes dessus :

```ts
let s: string = "Hello";
console.log(s.toUpperCase()); // "HELLO"
```
📌 **Différence** : en C++ `int` n’a pas de méthodes, ici oui (via leur "wrapper object").



## ⚖️ `==` vs `===`

C++ → tu connais bien `==`.  
TypeScript → il existe **deux égalités** :

|Opérateur|Signification|Exemple|
|---|---|---|
|`==`|Comparaison avec **conversion de type implicite**|`"5" == 5 → true`|
|`===`|Comparaison stricte (type + valeur)|`"5" === 5 → false`|

## . Typage TypeScript

En C++ : tu déclares toujours le type (`int x = 5;`).  
En TypeScript : tu peux aussi le faire, mais c’est **optionnel** grâce à l’inférence.

```ts
let x: number = 5;   // explicite
let y = 10;          // inféré comme "number"
```

Les objets ont des **interfaces** (un peu comme des structs + contrats) :
```ts
interface User {
  id: number;
  name: string;
}

let u: User = { id: 1, name: "Alice" };
```

## 🛡️ Choses importantes à prendre en compte

- 🔹 **Toujours typer ton code** (ça évite 90% des bugs JavaScript).
- 🔹 Utilise `===` au lieu de `==`.
- 🔹 Comprends bien l’**asynchrone** (async/await, Promises).
- 🔹 Les exceptions existent (`try/catch`).
- 🔹 Les objets et fonctions sont **first-class** (tu peux les passer comme variables).
- 🔹 Fais attention au `null` et `undefined` → souvent source d’erreurs.
