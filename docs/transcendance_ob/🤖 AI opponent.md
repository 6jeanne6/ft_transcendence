
🤖 Introduction au module **AI Opponent**

L’objectif de ce module est d’ajouter un **adversaire contrôlé par l’ordinateur** dans ton Pong, de manière à ce qu’il offre une expérience de jeu **crédible, engageante et équilibrée**.

Contrairement à un joueur humain qui contrôle les paddles via le clavier, ton IA devra :

- **Observer le jeu** : prendre en compte la position de la balle et anticiper ses trajectoires.
- **Réagir avec des limites réalistes** : elle ne peut _rafraîchir sa vision du jeu qu’une fois par seconde_. Cela signifie qu’elle ne peut pas suivre pixel par pixel, elle doit **anticiper**.
- **Simuler un joueur humain** : au lieu de téléporter le paddle, ton IA doit **simuler des pressions de touches** (`ArrowUp` / `ArrowDown`), comme un vrai joueur.
- **Être compétitive mais pas invincible** : elle doit parfois se tromper, ou rater la balle, sinon le jeu devient injuste.
- **S’adapter** : l’IA doit rester jouable même si tu modifies les paramètres du jeu (vitesse de la balle, taille du terrain, etc.).
  
  
  ## 🌱 Ce que tu vas devoir explorer

1. **Physique de la balle et prédictions simples**
    - Savoir calculer la trajectoire de la balle (droite + rebonds haut/bas).
    - Estimer **où et quand** la balle va croiser l’axe du paddle de l’IA.
    - Décider si elle doit monter ou descendre en fonction de cette prédiction.
        
2. **Boucle de décision limitée à 1 Hz**
    - Contrairement au joueur humain qui réagit à chaque frame, l’IA n’a droit qu’à **une mise à jour de décision par seconde**.
    - Tu dois gérer un timer (`setInterval`) qui calcule **une nouvelle instruction toutes les 1000ms**.
        
3. **Simulation des touches clavier**
    - Ton IA ne déplace pas directement le paddle.
    - Elle doit envoyer des commandes comme si elle appuyait sur `ArrowUp` ou `ArrowDown`.
    - Exemple : si la balle est prévue plus haut → l’IA “appuie” sur `ArrowUp` pendant quelques frames.

4. **Imperfection volontaire (human-like behavior)**
    - Pour ne pas être imbattable, l’IA peut :
        - introduire un léger **délai de réaction**,
        - avoir une **probabilité d’erreur** (ex: viser un peu à côté),
        - limiter sa vitesse de paddle (ne pas “sauter” instantanément à la bonne position).
            
5. **Stratégie / intelligence**
    - L’IA doit parfois réussir à marquer → donc elle doit **vraiment jouer**.
    - Tu peux commencer simple : suivre la balle verticalement.
    - Ensuite, améliorer :
        - anticiper les rebonds,
        - s’adapter à la vitesse de la balle,


## 🚀 Exemple d’approche progressive

1. **Version 1 : Basique**
    - L’IA suit la position Y de la balle.
2. **Version 2 : Anticipation**
    - L’IA calcule où la balle va atterrir (même après rebonds).
3. **Version 3 : Humain crédible**
    - L’IA ne se met à jour qu’une fois/seconde.
    - Ajout d’erreurs / délai pour qu’elle ne soit pas parfaite.

👉 Donc, pour réaliser ce module, tu vas devoir **creuser** :

- un peu de **maths de trajectoire**,
- la gestion du **timing** en React/JS (`setInterval` vs `requestAnimationFrame`),
- la **simulation de contrôles clavier**,
- et le **game design** (comment doser la difficulté).



# 🤖 IA Basique – Suivre la balle

## 🎯 Objectif

L’IA contrôle le paddle **de droite** (joueur 2).  
Elle doit simplement **monter ou descendre** pour se rapprocher de la balle.  
👉 Pas encore d’anticipation ni d’imperfections, juste “je suis la balle”.

## 📝 Étapes

### 1. Ajouter une variable “IA active”

Dans ton `GameWindow.tsx`, tu veux pouvoir dire si un joueur humain joue, ou si c’est l’IA qui prend le contrôle.
```ts
let isAIEnabled = true; // true = IA joue, false = joueur humain
```
### 2. Décision de l’IA

Au lieu de capter les touches `ArrowUp` / `ArrowDown`, ton IA prend une décision automatiquement à chaque frame.
```ts
function updateAI() {
  if (!isAIEnabled) return;

  if (ball.y < paddle2.y) {
    paddle2.y -= 5; // monte
  } else if (ball.y > paddle2.y + paddle2.height) {
    paddle2.y += 5; // descend
  }
}
```

👉 Ici, `5` est la **vitesse du paddle**.  
Elle doit rester la même que celle d’un joueur humain pour respecter la consigne.

### 3. Intégrer l’IA dans ta boucle de jeu

Tu rajoutes `updateAI()` dans ta `gameLoop`.

```ts
function gameLoop() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);

  drawPaddle(paddle1.x, paddle1.y, paddle1.width, paddle1.height);
  drawPaddle(paddle2.x, paddle2.y, paddle2.width, paddle2.height);
  drawBall(ball.x, ball.y, ball.radius);

  updateBall();
  updateAI(); // ⚡ IA prend une décision ici

  requestAnimationFrame(gameLoop);
}
```

## 📊 Résultat attendu

- La balle bouge normalement.
- Le joueur 1 contrôle son paddle (`W/S`).
- Le joueur 2 est remplacé par une IA qui suit bêtement la balle.

⚠️ Inconvénient de cette version :

- L’IA est **trop forte** → elle ne rate jamais tant que la balle n’accélère pas.
- Elle n’anticipe pas, donc elle suit “au pixel” → ça fait robot, pas humain.

## 🚀 Étape suivante

- On va limiter la fréquence de réaction de l’IA (ex: **1 fois par seconde**) et lui ajouter des erreurs pour la rendre **plus crédible**.


# 🤖 IA Version 2 – Décision toutes les 1s

## 🎯 Objectif

- L’IA **observe la balle** une fois par seconde.
- Elle **prévoit** où la balle sera quand elle arrivera dans sa zone.
- Elle ajuste son paddle en conséquence (mais pas pixel-perfect → erreurs humaines possibles).

## 📝 Étapes

### 1. Limiter la fréquence de réaction

👉 L’IA **ne doit pas réagir à chaque frame** (sinon elle serait trop parfaite).  
Au lieu de ça, on lui donne une **réaction toutes les 1000 ms (1s)** avec `setInterval`.
```ts
setInterval(aiDecision, 1000);
```
➡️ Ici, `aiDecision` est une fonction qu’on écrit pour déplacer le paddle de l’IA.  
➡️ Le `1000` = délai en millisecondes → donc ici toutes les 1 seconde.


### 2. Anticiper la position de la balle

On estime **où la balle sera quand elle atteindra la ligne du paddle de droite** :
```ts
function predictBallY(ball, canvasWidth) {
  // Combien de temps avant que la balle arrive au paddle droit
  let timeToReach = (canvasWidth - ball.x) / ball.dx;

  // Position future estimée
  return ball.y + ball.dy * timeToReach;
}
```

### 3. Prendre une décision avec erreur “humaine”

```ts
function aiDecision() {
  if (!isAIEnabled) return;

  // Estimation de la position future de la balle
  const predictedY = predictBallY(ball, canvas.width);

  // Ajout d’une erreur humaine (entre -25 et +25 px)
  const error = (Math.random() - 0.5) * 50;
  const targetY = predictedY + error;

  // Déplacement du paddle vers la cible
  if (targetY < paddle2.y) {
    paddle2.y -= 5; // monte
  } else if (targetY > paddle2.y + paddle2.height) {
    paddle2.y += 5; // descend
  }
}
```

### 4. Boucle du jeu
La boucle **continue de tourner avec `requestAnimationFrame`** pour gérer l’animation fluide.  
L’IA est **mise à jour séparément** toutes les 1000 ms grâce à `setInterval`.

```ts
function gameLoop(ctx: CanvasRenderingContext2D, canvas: HTMLCanvasElement) {
  ctx.clearRect(0, 0, canvas.width, canvas.height);

  drawPaddle(ctx, paddle1);
  drawPaddle(ctx, paddle2);
  drawBall(ctx);
  updateBall(canvas);

  requestAnimationFrame(() => gameLoop(ctx, canvas));
}

// Démarrer le jeu
requestAnimationFrame(() => gameLoop(ctx, canvas));

// Démarrer l’IA toutes les secondes
setInterval(aiDecision, 1000);
```

✅ Résultat :

- **Animation fluide** : via `requestAnimationFrame` (~60 FPS).
- **IA limitée** : via `setInterval` (1 décision / seconde).
- **IA faillible** : grâce à l’erreur aléatoire.