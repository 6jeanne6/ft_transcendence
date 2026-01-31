# 🧵 Comment fonctionne une **Promise** en TypeScript

## 🌱 1. Qu’est-ce qu’une Promise ?

Une **Promise** = un **objet** qui représente une opération **asynchrone** qui :

- est **en attente** (_pending_),
- peut réussir → **fulfilled**,
- peut échouer → **rejected**.

C’est comme un **contrat** :  
👉 _"Je te promets qu’un jour, je t’apporterai un résultat ou une erreur."_

## 🔄 2. Cycle de vie d’une Promise

```ts
   +-----------+         +-----------+
   |  Pending  | ----->  | Fulfilled |   (résolue avec une valeur)
   +-----------+         +-----------+
          \
           \
            --->  | Rejected |   (échouée avec une erreur)
                  +----------+
```

## 📦 3. Créer une Promise
```ts
const promise = new Promise<number>((resolve, reject) => {
  // Ici, ton code async
  setTimeout(() => {
    const success = true;

    if (success) {
      resolve(42);   // Succès → on donne la valeur
    } else {
      reject("Erreur !");
    }
  }, 1000);
});
```

## 📌 4. Consommer une Promise (2 manières)

### 1) Avec `.then()` / `.catch()`
```ts
promise
  .then(value => {
    console.log("Résultat:", value);
  })
  .catch(error => {
    console.error("Erreur:", error);
  });
```

2) Avec `async/await`
```ts
async function main() {
  try {
    const value = await promise;
    console.log("Résultat:", value);
  } catch (error) {
    console.error("Erreur:", error);
  }
}
main();
```
## ⚙️ 5. Sous le capot (simplifié)

Quand tu crées une `Promise` :

- Elle démarre en **pending**.
- Tu appelles **resolve()** → passe en **fulfilled**, et la valeur est stockée.
- Tu appelles **reject()** → passe en **rejected**, et l’erreur est stockée.

👉 Quand elle change d’état, les callbacks `.then()` ou `await` sont placés dans la **task queue** pour être exécutés par l’**event loop**.
## 🔑 À retenir

- Une **Promise** ≠ résultat immédiat, mais un **contenant futur**.
- `then/catch` ou `await` permettent de récupérer ce futur résultat.
- Ça tourne sur **un seul thread** grâce à l’**event loop**.

