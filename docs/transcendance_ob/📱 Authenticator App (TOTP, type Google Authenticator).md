
**Principe** : L’utilisateur scanne un QR code avec une application comme Google Authenticator, Authy, etc. L’app génère un code à 6 chiffres grace a un secret partage par le server dans le qrcode, le code genere par l'app change toutes les 30 secondes grace a la formule standard **HMAC-SHA1**.

### **Sécurité du format HMAC-SHA1 utilisé par Google Authenticator**

- **HMAC-SHA1** est utilisé par le standard **TOTP (RFC 6238)**.
- Même si SHA1 n’est plus recommandé pour les signatures ou mots de passe, dans le contexte **TOTP** :
    - Le secret reste privé.
    - SHA1 sert uniquement pour générer des codes temporaires de 6 chiffres.
    - C’est largement suffisant pour la sécurité du 2FA classique.
- Si tu veux plus de sécurité, certaines apps supportent **SHA256 ou SHA512**, mais pour un MVP et Google Authenticator standard, **SHA1 est sûr et standard**.