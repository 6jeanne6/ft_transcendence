# Volumes : Bind Mount
###### A. Volumes front 
![[volumes_front.png]]
![[tree_volumes_front.png]]
**Bind mount :**
- **dossier** config/src/ 
- **fichier** index.html

**Attention !** : dans index.html
![[path_index_html.png]]
Il cherche le *main.ts* dans /src/utils/, si on regarde bien, le volume de notre host **/config/src** est monté vers **frontend/src/utils**, c'est donc le bon path pour le *main.ts* !
###### B. Volumes back
![[volumes_back.png]]
![[tree_volumes_back.png]]
**Bind mount :**
- **dossier** data_db/
- **dossier** src/

# Résumé

En gros tu bosses dans les **src/** et tu lies bien les path dans le src et ca mettra tout tout seul dans le docker !