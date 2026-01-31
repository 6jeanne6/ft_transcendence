# 1. Créer plusieurs pages sur React classique
Dans `App.tsx`.
![[Pasted image 20250925161444.png]]
Donc là on renseigne qu'on a des pages dans les `< >` séparés par des `|` et que la premiere page à load est `("home")` 

![[Pasted image 20250925160957.png]]
En dessous dans le `return` on envoie notre page
Donc dans des `{ }` on indique notre `page === nom de la page &&` et dans des  `( )` le html de la page en elle même

- `onClick={() => .... }` une fonction de React qui trigger qqch quand tu cliques dessus
- `setPage(" nom de la page ")` va trigger le changement de page

Pour écrire les pages suivantes on suit le même modèle et on mets tout ça dans le `return`
# 2. Init React Router
Package : `npm install react-router-dom`

Dans notre `App.tsx`
```tsx
import { Routes, Route, Link } from "react-router-dom";
import HomePage from "./pages/HomePage";
import CommentsPage from "./pages/CommentsPage";

export default function App() {
  return (
    <div className="container">
      {/* Routes */}
      <Routes>
        <Route path="/" element={<HomePage />} />
        <Route path="/comments" element={<CommentsPage />} />
      </Routes>
    </div>
  );
}
```
On y précise les routes
##### a. Comment il sait quel page charger par défaut ?
Quand tu ouvres ton site (par ex. `http://localhost:5173/`), l’URL est `/`.  
Donc React Router regarde les `<Route>` que tu as déclarées et trouve celle qui correspond à `/`.
```ts
  <Route path="/" element={<HomePage />} />
```
- `/` charge `<HomePage />` → c’est donc ta **page par défaut**.
##### b. React Router ne recharge pas !
- Tu cliques sur `<Link to="/comments">Commentaires</Link>` ou tu fais `navigate("/comments")`.
- **Aucune requête HTTP** n’est envoyée au serveur.
- React Router intercepte l’événement et change juste l’URL **dans l’historique du navigateur** (via l’API History de JavaScript).
- Ensuite, React Router **rend un autre composant React** (celui lié à `/comments`).
- Le DOM reste en place, React ne modifie que la partie concernée.
👉 Résultat : **pas de rechargement**, l’état React reste intact.

###### 1 .🔎 Comment tu sais que ça ne recharge pas ?
Plusieurs indices très concrets :
1. **Aucune requête HTML** ne part vers ton backend quand tu changes de page (ouvre l’onglet _Network_ dans les devtools → tu ne verras pas de `GET /comments` qui renvoie du HTML).
2. Tu gardes ton **état React** :
    - Exemple : tu tapes du texte dans un champ, tu changes de "page" avec React Router, tu reviens → ton texte est toujours là (alors que sur un vrai reload, tout serait perdu).
3. La navigation est **instantanée** (pas de flash blanc, pas de "chargement" de page complète)

###### 2. Euh mais le champ texte il disparaissait la
Tu as un champ contrôlé en React :
```tsx
<input
  type="text"
  value={texte}
  onChange={(e) => setTexte(e.target.value)}
/>
```    
- Ici, la valeur du champ dépend d’un **state React** : `const [texte, setTexte] = useState("")`.
- Quand tu navigues vers une autre page (`/` → `HomePage`), le composant `CommentsPage` **est démonté** (React le retire du DOM et détruit son state).
- Quand tu reviens sur `/comments`, React **recrée** `CommentsPage` → donc `useState("")` est rappelé, et ton champ revient à sa valeur initiale (vide).
👉 Donc ce n’est pas un rechargement de la page (SPA = pas de requête HTTP), c’est juste que React a démonté ton composant.

###### 3. Solution appliquée pour garder le champ text
**Lifter le state** → au lieu de garder `texte` dans `CommentsPage`, tu le remontes dans `App.tsx` pour qu’il survive aux changements de pages.
Dans nos routes :
```tsx
const [texte, setTexte] = useState("");
<Route path="/comments" element={<CommentsPage texte={texte} setTexte={setTexte} />} />
```


