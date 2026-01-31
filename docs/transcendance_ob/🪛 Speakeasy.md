
# 🪛Cest quoi ?🪛
`speakeasy` est une **librairie Node.js** pour générer et vérifier des **codes [[⏳TOTP Time-based One-Time Password]]

```ts
import speakeasy from "speakeasy";
```


voir flow du 2FA
# ==COMMENT CA MARCHE ==

# 🪛 GENERER LE SECRET 🪛

(`speakeasy.generateSecret()`).

exemple :
```ts 
  const secret = speakeasy.generateSecret({
    name: `Transcendance_Capybara (${user.email})`,
    length: 20,
  });

```


name :  Le **nom** sert uniquement à l’affichage dans l’application Authenticator.
dans Google Authenticator, tu verras :
```less
Transcendance_Capybara (alice@example.com)
```
*Cela permet à l’utilisateur de savoir **quel compte correspond à ce QR code** s’il a plusieurs comptes configurés dans l’app.*

length: définit la **longueur du secret généré**Plus le secret est long, plus il est sécurisé.
`20` est une valeur standard et sûre pour générer des codes TOTP fiables.

# 🪛 STOCKER LE SECRET 🪛 

**Bonne pratique** :
Stocke le secret **en clair dans la DB**, mais **protégé** :
DB sécurisée, accès restreint.        
Pas dans le frontend ou les logs.

Pour valider un code TOTP, le serveur doit **connaître le secret exact**, car il calcule le code attendu à partir de ce secret et de l’heure.
On le stock en .base32 car **Base32** est le format standard utilisé par **Google Authenticator** et les autres apps TOTP
```ts
user.twoFASecret = secret.base32;
```

Si tu hashais le secret (comme un mot de passe avec bcrypt), tu **ne pourrais plus le récupérer** pour vérifier le code.

# 🪛 VERIFIER LE SECRET 🪛
 `(speakeasy.totp.verify())`
 
exemple :
```ts
const verified = speakeasy.totp.verify({
  secret: user.twoFASecret, // secret stocké en base
  encoding: "base32",
  token: userInputCode, // code entré par l'utilisateur
  window: 1, // tolérance pour horloge légèrement décalée
});

if (!verified) {
	 return reply.status(401).send({ message: "Code 2FA invalide" });
}

```
 -> utilise le **secret** et l’heure actuelle pour générer le code attendu.
Si le code entré par l’utilisateur correspond au code attendu → validation réussie.

🔑 **Idée clé** : le secret partagé + l’heure actuelle suffit à générer exactement le même code côté serveur et côté app, donc le serveur peut vérifier le code sans jamais l’envoyer à l’utilisateur.

### **Comment fonctionne  window dans speakeasy**
window = nombre d’**intervalles TOTP supplémentaires** que tu acceptes.
Par défaut, chaque code TOTP est **valable 30 secondes** (intervalle).
Ici, `window: 1` signifie :
- On accepte le **code de l’intervalle actuel** (0)
- le **code de l’intervalle précédent** (-1)
-  le **code de l’intervalle suivant** (+1)
- 
⚡ Concrètement, avec un intervalle de 30 secondes et `window: 1` → **code accepté pendant 90 secondes** (30s avant + 30s actuel + 30s après).
### **Risques de mettre une window trop grande**
- Si tu acceptes beaucoup d’intervalles, tu prolonges **la fenêtre de validité du code** → ça diminue légèrement la sécurité, car un code volé peut être utilisé plus longtemps.
- Pour un MVP ou usage normal : `window: 1` ou `window: 2` suffit, ça reste sûr.