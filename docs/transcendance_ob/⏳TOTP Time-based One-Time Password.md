**TOTP** signifie **Time-based One-Time Password**, c’est-à-dire **mot de passe à usage unique basé sur le temps**.
### ⏳ **Principe**
- Un **secret** est stocké côté serveur et côté application (partagé via le QRcode).
- L’application génère un **code à 6 chiffres** avec ce secret qui change toutes les **30 secondes**.
- Le serveur peut vérifier ce code car il connaît le secret et l’heure actuelle.

### ⏳ **Exemple**
1. Serveur et app ont le même secret : `JBSWY3DPEHPK3PXP`
2. À l’instant `12:00:00`, l’app affiche `123456`
3. À `12:00:30`, l’app affiche `654321`
4. Chaque code n’est valable que **pendant 30 secondes**.
5. Le serveur valide le code avec le même secret et le timestamp.


### **⏳ Avantages**
- Très sécurisé : le code change tout le temps.
- Ne nécessite pas d’Internet ni de SMS.
- Standardisé (ca marche avec pleins d'app Google Authenticator, Authy, etc.)
