
# TLS 🔒📨

TLS est ce qui se cache derrière le **HTTPS** (HTTP sécurisé).  
Quand tu vas sur un site en `https://`, le navigateur et le serveur utilisent TLS pour établir une connexion sécurisée.
C’est un protocole qui permet de chiffrer et d’authentifier les communications sur un réseau.

en gros ca garantie : 
- 🔒 **Confidentialité** : les données échangées sont chiffrées (personne ne peut les lire si elles sont interceptées).
- ✅ **Intégrité** : on s’assure que les données n’ont pas été modifiées pendant le transport.
- 🪪 **Authentification** : on peut vérifier l’identité du serveur (et parfois du client) grâce aux certificats numériques.

# Par rapport au projet ? 🔒📨

En dev avec notre server vite nous pouvons ne pas passer par https et rester en local
-> pas de fuite sensible vu que tout est transmis en locale

En prod notre serverweb sera Nginx nous devrons donc set up TLS sur notre config Nginx ( deja fait sur inception)
-> configurer Nginx sur le port 443
->ouvrir le port 443 dans le conteneur et l'host
-> creer notre selsigned certificat
->ajouter le nom de notre site au local host etant donne quon hebergera pas vraiment sur le DNS public notre futur site



*pour la curiosite* mais en vrai osef...
# Fonctionnement de TLS : *le HANDSHAKE*🔒📨

### 1. **Hello messages**
- Le **client** (ton navigateur par ex.) envoie un **ClientHello** :
    - les versions de TLS qu’il supporte,
	- les suites cryptographiques (algorithmes de chiffrement et de signature),
	- un nombre aléatoire.
- Le **serveur** répond avec un **ServerHello** :
    - la version TLS choisie,
    - la suite cryptographique choisie,
    - un autre nombre aléatoire.
Ces deux nombres aléatoires serviront plus tard à générer les clés de session.

### 2. **Authentification du serveur**
- Le serveur envoie son **certificat X.509** (généralement signé par une Autorité de Certification comme Let’s Encrypt ou DigiCert, selsigned pour notre cas de transcendance parce quon va pas paye wesh).
- Le client vérifie ce certificat :
    - est-il valide ?
    - correspond-il bien au nom de domaine ?
    - a-t-il été signé par une autorité de confiance ?
(Si ce n’est pas le cas → alerte de sécurité dans ton navigateur 🔔, le fameux warning avec le bouton accept the risk & continue).

### 3. **Échange de clés**
C’est ici que client et serveur s’accordent sur une **clé de session symétrique**.
- Selon l’algorithme choisi, cela peut être :
    - un **RSA key exchange** (aujourd’hui déprécié),
    - ou un **Diffie–Hellman (DH ou ECDH)** qui permet de générer une clé partagée sans jamais l’envoyer.
Résultat : les deux parties calculent la même clé secrète de session 🔑.

### 4. **Fin du handshake**
- Le client envoie un message chiffré pour dire : _« J’ai fini le handshake, j’utilise cette clé»
- Le serveur envoie la même chose de son côté.


Dès cet instant, toute la communication est :
- **chiffrée** avec la clé de session,
- **authentifiée** (signatures/empreintes permettent de détecter toute modification).





