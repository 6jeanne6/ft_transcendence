# 🧩Cest quoi ?

Un **QR code** est une image contenant des données encodées (texte, URL, secret, etc.) que l’on peut scanner avec un appareil pour récupérer rapidement ces informations.
 ```ts
 import QRCode from "qrcode";
 ```

voir flow du 2FA

# 🧩 Génération du QR code sur NodeJS

`speakeasy` avec `speakeasy.generateSecret()` fournit une URL au format **otpauth://** :
```ts
secret.otpauth_url
```

exemple de format **otpauth://**:
```text
otpauth://totp/MonApp:alice@example.com?secret=JBSWY3DPEHPK3PXP&issuer=MonApp

```
- **Explication :**
    - `otpauth://totp/` → indique que c’est un TOTP.
    - `MonApp:alice@example.com` → nom de l’utilisateur et de l’application.
    - `secret=…` → le secret généré pour l’utilisateur (base32).
    - `issuer=MonApp` → nom de l’application, affiché dans l’app TOTP.


On convertit cette URL en **QR code** avec `qrcode.toDataURL()`.

exemple:
```ts
const qrCodeDataURL = await QRCode.toDataURL(secret.otpauth_url!);
```
`toDataURL()` renvoie une **chaîne Base64 préfixée**, appelée **data URL**
```text
data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAUA...
```
 Ici :
- `data:image/png;base64,` → indique que c’est une image PNG encodée en Base64
- La suite → les **données de l’image encodées en texte**

---
# 🧩 Envoyer le QR code à la SPA:
 ```ts

  reply.send({
    message: "Scannez ce QR code avec votre application Authenticator",
    qrCode: qrCodeDataURL,
  });

```

# 🧩Afficher le QR code sur le front revient a afficher une image :
```html
<img :src="qrCodeDataURL" alt="Scannez ce QR code">
```