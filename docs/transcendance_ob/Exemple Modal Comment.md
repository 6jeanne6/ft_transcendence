### 2. Créer un modal unique
```tsx
type Comment = {
  id: number;
  content: string;
};

type Props = {
  comments: Comment[];
  onClose: () => void;
};

export default function CommentModal({ comments, onClose }: Props) {
  return (
    <div className="modal-backdrop">
      <div className="modal">
        <button className="modal-close" onClick={onClose}>
          &times;
        </button>
        <h2>Commentaires</h2>
        <ul className="comments-list">
          {comments.map((c) => (
            <li key={c.id}>
              ({c.id}) {c.content}
            </li>
          ))}
        </ul>
      </div>
    </div>
  );
}
```
#### a. Déclaration des types
```tsx
type Comment = {
  id: number;
  content: string;
};
```
Ici on crée un **type TypeScript** `Comment` qui décrit à quoi ressemble un commentaire.
Chaque commentaire a :
- `id` → un nombre unique.
- `content` → le texte du commentaire.

```ts
type Props = {
  comments: Comment[];
  onClose: () => void;
};
```
- On définit les **props** (paramètres) que notre modal reçoit.
- `comments: Comment[]` → un tableau de commentaires à afficher.
- `onClose: () => void` → une fonction à appeler quand on veut **fermer** le modal.
- TypeScript nous aide à **s’assurer que les données envoyées sont correctes**.

#### b. Structure HTML/JSX
```tsx
return (
  <div className="modal-backdrop">
    <div className="modal">

```
- `modal-backdrop` → couche **semi-transparente** derrière le modal (pour donner un effet pop-up et bloquer l’interaction avec le reste de la page).
- `modal` → la boîte du modal où on met le contenu visible (titre, liste, bouton).

#### c. Fermer le modal
```tsx
<button className="modal-close" onClick={onClose}>
  &times;
</button>

```
- `<button>` → bouton pour fermer le modal.
- `className="modal-close"` → utile pour le **styling** (souvent un petit X en haut à droite).
- `onClick={onClose}` → quand on clique, on **appelle la fonction** `onClose` passée en prop par le parent, ce qui va mettre `showModal = false`.
- `&times;` → caractère HTML pour le symbole × (croix).
#### d. Lister les commentaires
```tsx
<ul className="comments-list">
  {comments.map((c) => (
    <li key={c.id}>
      ({c.id}) {c.content}
    </li>
  ))}
</ul>
```
- `<ul>` → liste non ordonnée pour afficher les commentaires.
- `comments.map((c) => ...)` → **boucle sur chaque commentaire** du tableau.
- `<li key={c.id}>` → chaque élément de la liste doit avoir un **`key` unique** pour que React puisse bien gérer le DOM.
- Affiche `({c.id}) {c.content}` → exemple : `(1) Super projet !`.
#### e. Utiliser le modal
Dans `CommentsPage.tsx` :
```tsx
export default function CommentsPage({ texte, setTexte }: CommentsPageProps)  {

const [showModal, setShowModal] = useState(false);
const [comments, setComments] = useState<any[]>([]);

    const handleLister = async () => {
        const data = await lister();
        setComments(data);
        setShowModal(true);
    };
/////// .........
	return(
// .......................
			{showModal && (
                <CommentModal
                    comments={comments}
                    onClose={() => setShowModal(false)}
                />
            )}
	);
}
```
👉 Ici :
- Le bouton charge les commentaires.
- On affiche le modal (`showModal = true`).
- On le ferme avec `onClose`.
##### 1️⃣ Le `useState`
`const [comments, setComments] = useState<any[]>([]);`
- Ici on crée un **state React** qui contient un tableau vide au départ.
- `comments` → la **valeur actuelle** du state (ici un tableau de commentaires).
- `setComments` → une **fonction pour modifier ce state**.
- `any[]` → ça veut dire "un tableau de n’importe quoi" (ici, tes objets `{ id, content }`).

Donc au début, `comments = []`. Puis quand tu appelles `setComments([...])`, React relance le rendu avec les nouvelles valeurs.

---
##### 2️⃣ Affichage conditionnel du modal

`{showModal && (   <CommentModal     comments={comments}     onClose={() => setShowModal(false)}   /> )}`
- `showModal && (...)` → c’est du **render conditionnel**.
    - Si `showModal === true`, alors React affiche le modal.
    - Si `showModal === false`, rien n’est affiché.
---

##### 3️⃣ Passage des **props**

`<CommentModal   comments={comments}   onClose={() => setShowModal(false)} />`
- Ici tu **passes des données au composant enfant** `CommentModal`.
- `comments={comments}` → la prop `comments` du modal recevra exactement la valeur du state `comments` du parent.
    - Exemple : si `comments = [{id: 1, content: "salut"}]`, alors `CommentModal` reçoit ça en entrée.
- `onClose={() => setShowModal(false)}` → tu donnes au modal une fonction.
    - Quand on clique sur le bouton `×`, le modal appelle `onClose()`.
    - Ça exécute `setShowModal(false)` → ce qui ferme le modal.
---

##### 4️⃣ En image 🖼️
👉 **Parent (App.tsx)** garde les données :
- `comments` (tableau des commentaires)
- `showModal` (booléen : ouvert/fermé)

👉 **Enfant (CommentModal.tsx)** reçoit :
- `comments` → pour les afficher
- `onClose` → pour fermer quand on clique sur la croix
---

##### 5️⃣ Pourquoi `comments={comments}` ?
C’est simplement :
- à gauche (`comments=`) → le **nom de la prop** attendue par `CommentModal`.
- à droite (`comments`) → la **valeur du state** dans ton parent.
⚡ C’est comme dire : "Je donne mon tableau `comments` au composant enfant, appelle-le aussi `comments` de ton côté".
