

# ☄️ Pong actuellement :
### **Page Pong Start**
- Permet de choisir entre :
    - Jouer contre un invité local
    - Jouer contre l’IA (fonctionnalité à venir)
- Pour le mode invité, saisie d’un alias pour le joueur.
*(saisie proteger sur la longueur et le vide a renforcer )*
###  **Page Pong Jouable**
- Canvas responsive : s’adapte à différentes tailles de fenêtre.
- **Balle** :
    - Accélère à chaque collision avec un paddle.
    - L’angle de rebond dépend de la partie du paddle touchée (haut/milieu/bas).
- **Score** et **alias des joueurs** affichés en temps réel.
- **Condition de victoire** :
    - Partie en 11 points avec un écart minimum de 2 points.
    - Si nécessaire, le premier joueur à 13 points gagne (pour éviter les matches infinis).
- **Bouton “Rejouer”** : réinitialise la balle et les scores à la fin de la partie.

version claire et structurée de l’ordre d’appel des fonctions du jeu:
```
startGame(canvas, t, alias)
│
├─> Initialise les objets du jeu
│     ├─ Paddle1
│     ├─ Paddle2
│     ├─ Ball
│     └─ Score
│
├─> setupKeyboard(paddle1, paddle2, togglePause)  // écoute clavier pour déplacer les paddles et pause
├─> setupResize(canvas, paddle1, paddle2, ball)   // ajuste canvas et objets lors du redimensionnement
│
└─> createGameLoop(canvas, paddle1, paddle2, ball, score, t)
      │
      ├─> Déclare et gère l’état du jeu
      │     ├─ state : "playing" | "paused" | "finished"
      │     ├─ winnerAlias
      │     ├─ togglePause()
      │     └─ resetGame()
      │
      ├─> Gestion du bouton Rejouer
      │     ├─ isHovering
      │     ├─ handleHover() → mousemove
      │     └─ handleClick() → click
      │
      └─> gameLoop()  // fonction récursive avec requestAnimationFrame
            ├─ Met à jour la balle et les paddles si state === "playing"
            ├─ Dessine balle, paddles, score
            ├─ Affiche "Pause" si state === "paused"
            └─ Affiche le gagnant + bouton "Rejouer" si state === "finished"

```
# ☄️ Pong la semaine prochaine : 

->reformatter un bon coup le code
-> implementer le IA oponnent 
->implementer le fait de recuperer le pseudo du joueur et l'afficher sur le jeu
->implementer les tournoi avec le matchmaking
->implementer le match history

# Objectif Pong fini au 10/10 ou 17/10 max ☄️☄️☄️☄️