
Le règlement général sur la protection des données c'est une loi votee en 2016 pour **renforcer et unifier la protection des donnees** pour les individus dans l'Union Europeenne.

Les utilisateurs doivent pouvoir **controler leurs donnees, voir ce qui est stocke, le modifier, le supprimer et etre informe.**

Cette reglemention donne plusieurs droits aux utilisateurs :
1. Droit a l'acces = voir quelles donnees sont collectees
2. Droit a la rectification = modifier les donnees
3. Droit a la suppression/ a l'oubli
4. Droit a la limitation / anonymisation dans certains cas

Concretement pour nous ce qu'on devra faire pour notre site pour qu'elle respecte la reglementation RGPD :

1. Anonymisation des donnees personnelles
	- L'utilisateur peut anonymiser/masquer son nom, son mail, son pseudo, toute donnee qui l'identifie a lui
	- A voir pour les donnees non personnelles comme le score, les parties

-> \A DISCUTER ENSEMBLE/ Creer un bouton anonymiser mes donnees qui change les donnees dans la database ? Genre username -> unknown_user#1234  ou le hacher ? Est-ce redondant avec la partie 3 pour supprimer ? Est-ce que la database fonctionnera correctement si on anonymise les donnees de l'user et qu'on peut plus l'identifier ? Peut-etre on garde son id mais on hache son username ?[[]]

2. Gestion des donnees par l'utilisateur (voir, modifier, supprimer)
	- Depuis son profil l'user peut voir :
		- Les donnees qu'on a sur eux
		- Modifier les informations (ex: pseudo, mail)
		- Supprimer des donnees facultatives (bio, avatar, etc)

-> Une page Mes donnees personnelles avec toutes les informations enregistrees et les boutons "modifier", "supprimer" ?

3. Droit a l'oubli : suppression complete du compte et des donnees
	- L'utilisateur peut supprimer definitivement son compte avec toutes les donnees liees

-> Bouton "Supprimer mon compte definitivement" et ca supprime l'user, ses matchs, ses amis, ses donnees ?

4. Communication claire et accessible sur les droits RGPD
	- Une page "Vie privee/Donnees personnelles" qui explique ce qu'on stocke, pourquoi, comment exercer ses droits (modifier, supprimer, anonymiser)

-> Un lien dans le footer "Donnees personnelles" ou "Vie privee". Le texte doit est lisible, et il faut pouvoir contacter quelqu'un pour des demandes speciales donc mail ou formulaire

*Exemples*

[Sushi Shop](https://www.sushishop.fr/fr/service-client/category-360000693637) met un lien en bas Exercez vos droits sur vos donnees

![[Pasted_image_20250925154112.png]]

Chez [Fnac](https://www.fnac.com/charte_donnees_personnelles) on trouve une rubrique Donnees Personnelles en bas

![[Pasted_image_20250925154252.png]]![[Pasted_image_20250925154409.png]]

Un dernier exemple avec [Ankama Shop](https://www.ankama-shop.com/fr/content/13-politique-de-confidentialite) en bas avec Politique de confidentialite. C'est un pave de texte classique avec des articles et des points.

![[image.png]]




Site utile pour nous aider a respecter la reglementation RGPD : [LegalPlace]https://www.legalplace.fr/guides/politique-de-confidentialite-rgpd/