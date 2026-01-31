## 🧵 1. Asynchrone : le monde n’est pas séquentiel

En C/C++ 
- Tu écris ton code → il s’exécute **ligne par ligne**.
- Tu attends la fin d’une fonction avant de continuer.

En JavaScript/TypeScript :

- Beaucoup d’API (I/O, réseau, timers) sont **asynchrones**.
- Tu n’attends pas forcément la fin d’une opération pour passer à la suite
- ⚠️ **Il n’y a qu’un seul thread d’exécution** pour ton code.
- Mais le langage donne l’illusion de l’asynchrone grâce à un **event loop**.
- C’est **non-blocking I/O** : quand tu fais un appel réseau/disk, ton programme ne reste pas bloqué → il donne la main, et reprend quand la réponse arrive.

## 🔄 Le modèle **event loop**

Imagine un **seul thread** qui fait tourner une boucle infinie :
```ts
while (true) {
  prendreUneTâcheDansLaQueue();
  exécuterCetteTâche();
}
```
📌 Quand une tâche asynchrone démarre (ex. lecture réseau) :

1. Le moteur JS délègue cette opération à l’OS ou à une lib (libuv en Node.js, Web APIs dans le navigateur).
2. Quand c’est fini → un **callback** est mis dans la **queue**.
3. L’event loop reprendra ce callback quand le thread est dispo.


## 🖼️ Schéma simplifié
```
+-----------------+
| Call Stack      |   (pile d'exécution)
+-----------------+
        |
        v
+-----------------+
| Event Loop      |   (la boucle qui gère les tâches)
+-----------------+
        |
        v
+-----------------+
| Task Queue      |   (file d'attente des callbacks/promises)
+-----------------+

```

## Exemple : 
```ts
console.log("Début");

setTimeout(() => console.log("Async terminé"), 1000);

console.log("Fin");
```

```
Début
Fin
Async terminé
```

⚡ Ici, la fonction `setTimeout` ne bloque pas le programme. 
- `"Début"` affiché.
- `setTimeout` → l’OS attend 1s en arrière-plan.
- `"Fin"` affiché direct.
- Après 1s, le callback `"Async terminé"` est ajouté à la file.
- L’event loop le prend et l’exécute.

👉 On utilise `async/await` pour écrire du code asynchrone de façon plus lisible :

```ts
function sleep(ms: number) {
  return new Promise(resolve => setTimeout(resolve, ms));
}

async function main() {
  console.log("Début");

  await sleep(1000);  // attend 1 seconde sans bloquer le thread

  console.log("Async terminé");

  console.log("Fin");
}

main();
```

### 🔎 Explications :

- `sleep(ms)` → renvoie une **Promise** qui se résout après `ms` ms.
- `await sleep(1000)` → dit au moteur : _"pause cette fonction, et reprends quand la Promise est résolue"_.
- Le reste du programme n’est **pas bloqué** (contrairement à `std::this_thread::sleep_for` en C++).

🧭 Résultat à l’exécution
```
Début
(1 seconde d’attente)
Async terminé
Fin
```
👉 Ici ça “ressemble” à du **code bloquant**, mais en réalité l’event loop peut exécuter d’autres choses pendant que la Promise attend.

