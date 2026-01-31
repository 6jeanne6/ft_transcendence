
Ce document décrit les étapes pour implémenter le jeu **Pong** entièrement côté front, en suivant les exigences du projet.  
# 📑 Sommaire

1. [Créer le composant de jeu (React) 🖼️](#1%EF%B8%8F%E2%83%A3-cr%C3%A9er-la-spa-et-le-composant-de-jeu-react-%F0%9F%96%BC%EF%B8%8F)
2.  [Implémenter le jeu Pong 2 joueurs sur le même clavier ⌨️](#2%EF%B8%8F%E2%83%A3-impl%C3%A9menter-le-jeu-pong-2-joueurs-sur-le-m%C3%AAme-clavier-%E2%8C%A8%EF%B8%8F)
3. [Ajouter le système de tournoi 🏆](#3%EF%B8%8F%E2%83%A3-ajouter-le-syst%C3%A8me-de-tournoi-%F0%9F%8F%86)
4. [Gérer le “matchmaking” minimal ⚡](#4%EF%B8%8F%E2%83%A3-g%C3%A9rer-le-matchmaking-minimal-%E2%9A%A1)
5.  [Stocker les scores avec SQLite et Drizzle 💾](#5%EF%B8%8F%E2%83%A3-stocker-les-scores-avec-sqlite-et-drizzle-%F0%9F%92%BE)
6. [Quitter proprement un jeu basé sur `requestAnimationFrame`](#%E2%9A%A1-comment-quitter-proprement-un-jeu-bas%C3%A9-sur-requestanimationframe)

Comment integrer un [[🤖 AI opponent]] ?





## 1️⃣ Créer le composant de jeu (React) 🖼️

**Objectif :** Intégrer une fenêtre de jeu dans la SPA.
### Étapes
1. Créer un composant `GameWindow.tsx`.
Dans ton projet React (SPA), crée le fichier suivant :
```bash
src/components/GameWindow.tsx
```
1. Ajouter un `<canvas>` pour dessiner le jeu.
`<canvas>` = zone de dessin **HTML**
2. Utiliser `useRef` pour accéder au canvas sans que React interfère.
**React ne doit pas ré-render le canvas à chaque frame**, on manipule directement le DOM (Document Object Model)
3. Utiliser `useEffect` pour lancer le **game loop** une fois que le canvas est monté sinon `canvasRef.current` serait `null`.
ctx = context 2D pour dessiner balle, paddles, scores
```tsx
import React, { useEffect, useRef } from "react";

const GameWindow: React.FC = () => {
  // useRef crée une "référence" vers le <canvas>
  const canvasRef = useRef<HTMLCanvasElement>(null);

  useEffect(() => {
    // Une fois que le composant est monté, on peut accéder au canvas
    const canvas = canvasRef.current!;
    const ctx = canvas.getContext("2d")!;

    // Exemple : dessiner un rectangle pour tester
    ctx.fillStyle = "white";
    ctx.fillRect(100, 100, 50, 50);

    // ⚡ Ici tu lanceras ton futur gameLoop (balle + paddles)
  }, []);

  return (
    <canvas
      ref={canvasRef}
      width={800}
      height={600}
      style={{
        backgroundColor: "black",
        display: "block",
        margin: "auto",
      }}
    />
  );
};

export default GameWindow;
```
### Boucle de jeu (`requestAnimationFrame`)
requestAnimationFrame() = boucle fluide pour mettre à jour le canvas

Pour animer le jeu, on utilise une **boucle de jeu** qui se répète à chaque frame (~60 fois par seconde).  
À chaque itération :
1. On **efface le canvas** (`ctx.clearRect`)
2. On **dessine les paddles et la balle**
3. On **met à jour la position de la balle** et gère les collisions
4. On appelle `requestAnimationFrame(gameLoop)` pour la prochaine frame

```ts
function gameLoop() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  drawPaddle(...);
  drawBall(...);
  updateBall();
  requestAnimationFrame(gameLoop);
}
gameLoop();
```
**Astuce :** `requestAnimationFrame` est optimisé par le navigateur pour donner une animation fluide et économe en ressources.

## 2️⃣ Implémenter le jeu Pong 2 joueurs sur le même clavier ⌨️

**Objectif :** Deux joueurs sur le même clavier (`W/S` pour joueur 1, `↑/↓` pour joueur 2).

### Étapes
1. Définir les paddles et la balle :
```ts
const paddle1 = { x: 10, y: 250, width: 10, height: 100, score: 0 };
const paddle2 = { x: 780, y: 250, width: 10, height: 100, score: 0 };
const ball = { x: 400, y: 300, radius: 10, dx: 5, dy: 5 };
```
 2. Dessiner balle et paddles :
 ```ts
 function drawPaddle(x, y, width, height){ ctx.fillRect(x,y,width,height); }
 
function drawBall(x, y, radius){ ctx.beginPath(); ctx.arc(x,y,radius,0,Math.PI*2); ctx.fill(); }
```
3. Gérer le mouvement des paddles :
```ts
document.addEventListener("keydown", (e) => {
  if(e.key === "w") paddle1.y -= 10;
  if(e.key === "s") paddle1.y += 10;
  if(e.key === "ArrowUp") paddle2.y -= 10;
  if(e.key === "ArrowDown") paddle2.y += 10;
});
```
4.Mettre à jour la balle (`dx` = horizontal, `dy` = vertical) et les collisions :
```ts
function updateBall() {
  ball.x += ball.dx;
  ball.y += ball.dy;

  if(ball.y - ball.radius <= 0 || ball.y + ball.radius >= canvas.height) ball.dy *= -1;
  if(checkCollision(ball,paddle1) || checkCollision(ball,paddle2)) ball.dx *= -1;

  if(ball.x - ball.radius <= 0){ paddle2.score++; resetBall(); }
  if(ball.x + ball.radius >= canvas.width){ paddle1.score++; resetBall(); }
}
```
- `dx` et `dy` sont **la vitesse constante de la balle** en pixel.
- Pas d’accélération nécessaire selon la consigne.
-  Collision balle/paddle = vérifier si la balle touche le rectangle du paddle.
```ts
function checkCollision(ball: {x:number,y:number,radius:number}, paddle: {x:number,y:number,width:number,height:number}){
  return (
    ball.x + ball.radius > paddle.x &&
    ball.x - ball.radius < paddle.x + paddle.width &&
    ball.y + ball.radius > paddle.y &&
    ball.y - ball.radius < paddle.y + paddle.height
  );
}
```


## 3️⃣ Ajouter le système de tournoi 🏆

**Objectif :** Permettre à plusieurs joueurs de participer à une série de matchs.

### Étapes simples
1. Créer un tableau de joueurs :
```ts
interface Player { alias: string; score: number; }
let players: Player[] = [];
```

2. Créer une liste de matchs :
```ts
interface Match { player1: Player; player2: Player; }
let matches: Match[] = [];
```

3. Générer les matchs (ordre fixe ou simple rotation) :
```ts
function generateMatches(players: Player[]): Match[] {
  const result: Match[] = [];
  for(let i = 0; i < players.length; i+=2){
    result.push({ player1: players[i], player2: players[i+1] });
  }
  return result;
```
- Le tournoi affiche **qui joue contre qui**.
- Le nombre maximum conseillé : 4 à 8 joueurs (pratique sur un même clavier).

## 4️⃣ Gérer le “matchmaking” minimal ⚡

**Objectif :** Organiser automatiquement les matchs dans le tournoi.

- Dans sa version la plus simple, tu peux juste 
```ts
let matchQueue = generateMatches(players);

function nextMatch() {
  const match = matchQueue.shift();
  if(!match){ alert("Tournoi terminé !"); displayLeaderboard(); return; }
  startGame(match.player1, match.player2);
}
```
- Ce système **annonce le prochain match** et respecte la consigne.
- Tu n’as pas besoin de tirage aléatoire ni de matchmaking complexe.

## 5️⃣ Stocker les scores avec SQLite et Drizzle 💾

**Objectif :** Sauvegarder uniquement le score final de chaque joueur.

### Backend Fastify + Drizzle
```ts
import { sqliteTable, integer, text, timestamp } from "drizzle-orm/sqlite-core";

export const scores = sqliteTable("scores", {
  id: integer("id").primaryKey({ autoincrement: true }),
  alias: text("alias"),
  points: integer("points"),
  timestamp: timestamp("timestamp").defaultNow(),
});

// Route pour enregistrer un score
fastify.post("/score", async (req, reply) => {
  const { alias, points } = req.body as {alias:string, points:number};
  await db.insert(scores).values({ alias, points });
  reply.send({ status: "ok" });
});

// Route pour récupérer le leaderboard
fastify.get("/scores", async () => {
  return await db.select().from(scores).orderBy(scores.points.desc()).limit(10);
});

```
Frontend
```ts
async function getLeaderboard(){
  const res = await fetch("/scores");
  const leaderboard = await res.json();
  renderLeaderboard(leaderboard);
}
```

- **Frontend** → stocke les scores pendant le match
- **Backend** → stocke uniquement le score final (alias + points)

## ⚡ Comment quitter proprement un jeu basé sur `requestAnimationFrame`

### 1. Garder l’ID du `requestAnimationFrame`

Quand tu appelles `requestAnimationFrame(gameLoop)`, ça retourne un **id numérique**.  
Tu peux l’utiliser avec `cancelAnimationFrame(id)` pour stopper la boucle.
```ts
let animationId: number;

function gameLoop() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  // ... dessiner le jeu ...
  animationId = requestAnimationFrame(gameLoop);
}

// démarrer
animationId = requestAnimationFrame(gameLoop);

// arrêter
cancelAnimationFrame(animationId);

```

utilises **React Router**
a developper mais : 
Une **SPA (Single Page Application)** n’interdit pas l’usage de React Router.
- React Router est **justement conçu pour les SPA** : tu restes sur une seule vraie page HTML, mais la librairie gère **quelle partie du front tu affiches** en fonction de l’URL.
- C’est 100% dans l’esprit du projet Transcendence → on te demande d’avoir une application moderne, modulaire et maintenable.
👉 Sans router, tu vas vite te retrouver à bricoler avec des `useState` géants pour simuler des “écrans”. Ça marche, mais ça devient vite **bordélique** si tu rajoutes :

- un écran de tournoi,
- un écran leaderboard,
- une page profil joueur,
- etc.

bouton _Quitter_ dans ton Pong
- Ton composant `GameWindow.tsx` est affiché sur une route `/game`.
- Ta page Home est sur `/`.
- En cliquant sur _Quitter_, tu rediriges vers `/`.

```tsx
import { useNavigate } from "react-router-dom";

const GameWindow: React.FC = () => {
  const navigate = useNavigate();
  let animationId: number;

  useEffect(() => {
    const canvas = canvasRef.current!;
    const ctx = canvas.getContext("2d")!;
    function gameLoop() {
      animationId = requestAnimationFrame(gameLoop);
      // ... update + draw ...
    }
    gameLoop();

    return () => cancelAnimationFrame(animationId);
  }, []);

  function quitGame() {
    cancelAnimationFrame(animationId);
    navigate("/"); // ⬅️ retour vers Home
  }

  return (
    <div>
      <button onClick={quitGame}>Quitter</button>
      <canvas ref={canvasRef} width={800} height={600} />
    </div>
  );
};
```