## a. Comment créer une route liée à une page
Avec React Router, une "route" associe une **URL** à un **composant**.  

Tu les définis dans `App.tsx` :
```tsx
import { Routes, Route } from "react-router-dom";
import HomePage from "./pages/HomePage";
import CommentsPage from "./pages/CommentsPage";

export default function App() {
  return (
    <Routes>
      <Route path="/" element={<HomePage />} />       {/* route / */}
      <Route path="/comments" element={<CommentsPage />} /> {/* route /comments */}
    </Routes>
  );
}
```
👉 Ici :
- `http://localhost:5173/` → affiche `HomePage`.
- `http://localhost:5173/comments` → affiche `CommentsPage`.
## b. Changer de page
Deux façons principales :
1. **Avec `<Link>`** (recommandé pour navigation) :
```tsx
import { Link } from "react-router-dom";

<Link to="/comments">Aller aux commentaires</Link>
```

2. **Avec `useNavigate`** (utile dans du code ou des events) :
```tsx
import { useNavigate } from "react-router-dom";

const navigate = useNavigate();
<button onClick={() => navigate("/comments")}>Aller aux commentaires</button>
```
👉 Dans les deux cas, c’est **instantané**, **sans rechargement de page**, car tu es en **SPA**.
## c. Garder un state entre plusieurs pages
Problème classique : un composant est **démonté** quand tu changes de route → son `useState` est perdu.
**Remonter le state dans `App.tsx`** :
```tsx
function App() {
  const [texte, setTexte] = useState(""); // partagé entre pages
  return (
    <Routes>
      <Route path="/comments" element={<CommentsPage texte={texte} setTexte={setTexte} />} />
    </Routes>
  );
}
```
ou
- **Stocker dans localStorage/sessionStorage** (permanent même si tu fermes l’onglet).
## d. et côté back ?
Toujours pareil on renvoie ce dont on a besoin
## e. Créer un modal
### 1. C'est quoi un modal
Un **modal** est une **fenêtre pop-up** au-dessus de ton contenu principal.
- Il "bloque" l’écran tant qu’il est ouvert.
- Utile pour afficher une liste de commentaires, une confirmation, un formulaire, etc.
### 2. Créer un modal réutilisable pour plusieurs choses grace a useState (comme la premiere implementation)
Dans notre Page.tsx :
```tsx
const [showModal, setShowModal] = useState<"signup" | "login" | null>(null);
///....
  {showModal === "login" && (
         <SignModal title={t("SignIn")} onClose={() => setShowModal(null)}>
           <p>Formulaire de connexion ici</p>
       </SignModal>
 )}
```

Dans notre modal.tsx
```tsx
type ModalProps = {
  onClose: () => void;
  title: string;
  children: React.ReactNode; // le contenu qu’on veut afficher
};

export default function SignModal({ onClose, title, children }: ModalProps) {
  return (
    <div className="modal-backdrop">
      <div className="modal">
        <button className="modal-close" onClick={onClose}>
          &times;
        </button>
        <h2>{title}</h2>
        <div className="modal-content">{children}</div>
      </div>
    </div>
  );
}
```
Donc la cest un modal vide quon peut remplir dans notre page

#### a. Les **props** en React
En React, **une prop (property)** c’est comme un **argument de fonction**, mais pour un **composant**.  
Exemple classique :
```tsx
function Bonjour({ name }: { name: string }) {  
 return <h1>Salut {name} !</h1>; }  
 
 // utilisation 
 <Bonjour name="Alice" />
```
➡️ Ici, `name="Alice"` est une **prop** passée au composant.  
➡️ Dans la fonction, on la récupère avec `{ name }`.
#### b. Le cas de ton `SignModal`
Ton composant `SignModal` reçoit **3 props** :
```tsx
type ModalProps = {   onClose: () => void; // une fonction à exécuter pour fermer  
title: string;             // le titre à afficher   
children: React.ReactNode; // du contenu React à insérer dans la modale };
```
- `onClose` → tu lui passes une fonction (souvent `() => setShowModal(null)`).
- `title` → tu lui passes une chaîne, ex `"Connexion"`.
- `children` → c’est spécial : c’est **tout ce que tu mets entre `<SignModal> ... </SignModal>`**.

#### c. C’est quoi `children` exactement ?
`children` est **une prop automatique** fournie par React.  
Exemple :

```tsx
<SignModal title="Connexion" onClose={() => setShowModal(null)}>  
<p>Formulaire de connexion ici</p>
</SignModal>
```

➡️ Ici, tout ce qu’il y a **entre les balises ouvrantes et fermantes** (`<p>Formulaire...</p>`) est passé automatiquement dans la prop `children`.

Donc dans ton `SignModal`, cette partie arrive dans :
`<div className="modal-content">{children}</div>`
et React affiche `<p>Formulaire de connexion ici</p>` à cet endroit.

#### d. Comment "passer des arguments"
- Si tu veux passer du **texte** → utilise une prop classique (`title="..."`).
- Si tu veux passer du **comportement (fonction)** → passe une fonction (`onClose={() => setShowModal(null)}`).
- Si tu veux passer du **contenu complet (boutons, formulaires, etc.)** → tu les mets entre `<SignModal> ... </SignModal>` → c’est la prop `children`.

## f. Où mettre le css
### 1. Pour tous
Si cest un style partagé pour tout le site comme le background, on peut le mettre dans style.css
les petits setup partagé comme le titre, les boutons etc on peut le mettre dans App.css
### 2. Pour les bigs pages
Pour chacune des pages si les elements ne sont pas partagés on peut créer une page css pour chaque page tsx
### 3. Pour les modal
On peut creer un fichier css pour un modal en particulier
### 4. Résumé
En gros il faudrait pouvoir facilement acceder aux css partagés et placer le css particulier dans des fichiers css correspondants à son fichier tsx
## g. Rediriger des url inexistantes
Ajouter une route dans `App.tsx`
```tsx
      {/* Catch-all : toute URL inconnue redirige vers / */}
      <Route path="*" element={<Navigate to="/" replace />} />
```
- `path="*"` → correspond à **toutes les routes non définies** (par ex. `/pouet`, `/test`, `/42`).
- `<Navigate to="/" />` → redirige automatiquement vers `/`.
- L’option `replace` → remplace l’entrée dans l’historique (sinon si tu fais "Retour", tu retomberais sur l’URL invalide).

🔀 Variante : page 404 personnalisée
Tu peux aussi afficher une page "Not Found" au lieu de rediriger :
```tsx
<Route path="*" element={<h2>404 - Page non trouvée</h2>} />
```

